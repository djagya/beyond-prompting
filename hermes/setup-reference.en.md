# Reference Setup: Bringing Up a Self-Hosted Hermes

This is a concrete path to bring up one person's Hermes Agent on a home server or a small VPS, from a digest-pinned Docker image. It is the setup behind this collection, with the private parts removed. It is written for an operator doing this for the first time, and for the coding agent helping them.

The text describes what that deployment runs and what its scripts enforce. It runs a fork build of Hermes. Where a behaviour belongs to that build, the text says "on the fork build used here". On stock upstream, check each section once against the [official docs](https://hermes-agent.nousresearch.com/docs/) for your version. Read the [hardening guide](hardening.md) before or right after this one.

## 1. What you are building

```text
phone / laptop --(private network, e.g. a tailnet)--> host
host:
  private ingress (e.g. Tailscale Serve, HTTPS + identity) --> 127.0.0.1:<port>
  SSH: private network only
  ops repo (git): compose.yaml, scripts/, hermes/identity/ --apply--> data dir
  docker: hermes container (pinned image, s6) = gateway + cron for every profile
          bind mount: ./data/hermes (gitignored) --> $HERMES_HOME
  optional sidecars (loopback only or no port at all): speech-to-text (internal
          network only), log viewer, isolated browser containers + controller
  in-container extras (supervised): observability collector/dashboard behind its
          own private-network node, memory sidecar on a local socket
  host cron: identity publish (runtime -> git), encrypted backup --> off-site
          repository (keys host-only)
```

One container, one data directory, one gateway. All mutable state lives in the mounted directory. Two gateways must never share it. That one gateway serves every profile (multiplexing, §8). Chat is the main interface, and nothing listens on a public port. Git holds the definition. The data directory holds what the agent changes at runtime.

**Source (git) install instead of Docker.** Run `hermes setup`, then `hermes gateway install`. That registers a systemd user service (launchd on macOS), and state lives in `~/.hermes`. The uid remap, capability and cgroup rows below do not apply. These still do: a dedicated unprivileged OS user, a stop timeout long enough to let running work finish, and the exposure, secrets and backup rules. A source install upgrades with `hermes update`. An image install refuses `hermes update` and upgrades by moving the pin.

## 2. Prerequisites

- [ ] A Linux host that stays on. 4+ GB RAM for chat-only use; plan 16+ GB if the agent will drive browsers.
- [ ] Docker Engine with the compose plugin, installed from Docker's own packages.
- [ ] A private network for admin access, such as Tailscale, WireGuard, or a VPN you already run.
- [ ] A model provider account. Cap its spending on the provider's side.
- [ ] A chat platform bot (Telegram, Discord, Slack…) and **your own** user ID, which goes on its allowlist.
- [ ] A private git remote for the ops repo, and a dedicated deploy key for the host. Only the job that publishes the agent's edits gets a read-write key.
- [ ] Off-site storage for encrypted backups, plus a password manager for the backup passphrase.
- [ ] Host basics: automatic security updates, SSH key-only login, firewall default-deny inbound.

## 3. Repository layout

Keep a **private ops repo** that describes the box:

```text
ops-repo/
├── compose.yaml            # from templates/compose.example.yaml
├── .env.example            # variable names only; the real .env stays on the host
├── scripts/                # deploy, apply/publish identity, backup, health sweep
├── hermes/identity/        # git-tracked identity: SOUL.md, ARCHITECTURE.md,
│                           #   config.yaml, skills/, hooks/, plugins/,
│                           #   scripts/ (cron adapters), services/ (launchers),
│                           #   cron/jobs.json (seed only)
├── hermes/release.yaml     # operator-only release manifest (tag, digest)
├── supply-chain/           # watch policy and one SBOM per pinned image
├── docs/                   # why each decision was made; maintenance checklist
├── .scratch/               # gitignored: one-off helpers, worktrees, logs
└── data/                   # gitignored: data/hermes is the live $HERMES_HOME
```

Rules that prevent most confusion:

- **Your laptop checkout is a dev clone, not the runtime.** An empty `docker ps` on the laptop says nothing about the box. "Deploy" means running the deploy script **on the host**, over the private SSH path.
- **A laptop `data/` is stale.** Never read it as live state, and never deploy from it.
- **Deploy through a script.** Never run `docker compose up` or `restart` on the gateway by hand. The script applies identity, pulls git, recreates the container if needed, re-links supervised services, checks the policy, and probes the result. It also refuses to deploy a commit whose CI is red or unfinished. The one exception is a skip-CI commit from the host's own publish job.

This repository does not ship these scripts. They are yours to write, and the rules above say what each must do.

## 4. Compose essentials

Start from [`templates/compose.example.yaml`](../templates/compose.example.yaml). Every non-obvious line in it has a one-line reason. These matter most:

| Setting | Why |
| --- | --- |
| `image: <registry>/hermes-agent:<tag>@sha256:<digest>` | A digest is a review checkpoint. Without one, `docker compose pull` can silently move you to a new release. Move the pin in a reviewed commit, together with its SBOM. |
| `user: "0:0"`, no `entrypoint` override, `HERMES_UID/GID` = host owner of the data dir | The image's init runs as root to remap the `hermes` user and fix ownership, then drops privileges. The image's `hermes` user is uid 10000 unless you set `HERMES_UID`. Matching the host uid keeps the agent's files and the host scripts' files (backup, git) under one owner. |
| No `no-new-privileges`; `cap_drop: ALL` + seven re-adds | `no-new-privileges` breaks the setuid remap. Dropping every capability and adding back the seven that the remap and service stop need is the safer trade. If the container stops booting after a new image, suspect this block first. |
| `command: ["gateway", "run"]` | Starts the gateway under the image's supervisor. A one-off `docker compose run` replaces this command. The image passes a first argument that is not a program to `hermes`, so `docker compose run --rm hermes setup` runs `hermes setup`. The full path `/opt/hermes/.venv/bin/hermes` also works. |
| `working_dir` | Relative paths and project-context discovery start here. If it is a vault or repo with its own agent rules, shield it with a non-empty `.hermes.md` ([identity guide §5](identity-memory-context.en.md#5-project-context-precedence-and-the-hijack-shield)). |
| `HERMES_WRITE_SAFE_ROOT` | By default, the file-write tools may write only under `$HERMES_HOME`. List every root the agent may write (workspace, `/tmp`). Set it in compose: the image's own ENV beats `$HERMES_HOME/.env`. |
| `PATH` | Image binaries first, then an overlay `bin` dir under the data home for tools the image lacks, then system paths. This matches the image's login-shell profile. An overlay copy of a system tool still wins. Detect such shadows with a check rather than by reordering. |
| Ports `127.0.0.1:…` only | Docker-published ports bypass ufw (see §5). |
| `shm_size`, `ulimits.nofile`, `deploy…pids`, memory + `memswap_limit` | Browsers and MCP servers exhaust the defaults. A pids cap stops a fork storm without starving normal work. A running container keeps the limits it was created with until the next recreate. |
| `S6_*_GRACETIME` and `stop_grace_period` | The gateways run as dynamic s6 services. By default, s6-overlay kills leftover processes (SIGKILL) 3 s after SIGTERM. 150 s for each `S6_*_GRACETIME` covers finishing running work, plus slack. `stop_grace_period` (360 s here) must be longer than both. A SIGKILL in the middle of a write is how the SQLite session store gets corrupted. |
| Seccomp + AppArmor for the sandbox | With `cap_drop: ALL`, Bubblewrap needs a seccomp profile that adds only the namespace syscalls. On Ubuntu 24.04 it also needs `apparmor:unconfined` and the host's unprivileged-userns sysctl. Never use `seccomp=unconfined` or `privileged`. |
| `healthcheck` | For observation only: Docker never restarts an unhealthy container. Give it a long `start_period` (30 min here), so first-boot migrations stay `starting`. |
| No volume on `/opt/hermes` | The image owns its code. A durable fix ships as a new image digest, not as files copied into a running container. |
| One gateway per data directory | A second container from the same image (for example a dashboard sidecar) starts a second gateway on the same bot token. Dropped messages then look like "voice is broken". |
| Web UI sidecar (if you run one) without `depends_on` | With `depends_on: hermes`, every `compose up webui` also recreated the gateway. The UI sends chat through the gateway and just shows errors until the gateway answers. |
| Docker-socket tools | A `:ro` socket mount protects nothing. The API behind it is read-write, which means host root. Turn actions off, require auth, bind to loopback, or use a read-only socket proxy. |

Run browsers in separate containers, not in the gateway's cgroup. Put them on a network that they share only with their controller. A leaked tab should not be able to kill the gateway, and a renderer breakout should have no route to the gateway API.

## 5. Network exposure

1. **Bind every published port to `127.0.0.1`.** Docker inserts its NAT rules before ufw sees the packet, so `ufw deny` does not protect a port published on `0.0.0.0`.
2. **Expose admin UIs through authenticated private ingress.** Tailscale Serve is one example: HTTPS, reachable only from your private network, with identity attached. Add the app's own password as a second layer.
3. **SSH only over the private network**, keys only, no root login. In sshd the first match wins. A cloud-init drop-in with `PasswordAuthentication yes` beats a later file, so name yours `00-…`. A socket-activated sshd keeps its old config until `ssh.service` restarts.
4. **The API server** stays off unless a client needs it, for example an operator tool or a companion service on the compose network. Then it listens on `0.0.0.0` inside the container, so the compose network and the published port reach it. It requires a key, and the host publishes it on loopback only. The remaining risk: any container on that compose network that holds the key can drive the agent.
5. Verify from **outside**: scan the host's public and LAN addresses from another machine. A bind address in compose is not evidence ([hardening §10](hardening.md#10-secure-gateway-access-and-exposed-services)).

## 6. Secrets layout

| Secret | Where it lives | Never |
| --- | --- | --- |
| Provider keys, bot tokens | `$HERMES_HOME/.env` on the host, mode 600 | in git, chat, or `config.yaml` |
| Secrets a subprocess or skill needs | ops-repo `.env` on the host → compose `environment:` passthrough | `hermes config set my.custom_key <secret>`: only recognised keys go to `.env`. A custom key lands in `config.yaml` in **plaintext**, and the identity publish then mirrors that file into git |
| Webhook secrets in config | `${ENV}` interpolation in the config leaf | a literal value |
| Backup repository password and keys | a host-only file, mode 600, **not mounted into any container** | readable by the agent: an agent that can read the keys can also prune your backups |

Notes:

- **Stripping env vars is not a boundary.** The agent's shells run as the same OS user that can read `.env`. The real limit is scoping on the provider's side: read-only or per-resource tokens and spending caps. Test any claim that "the agent can't reach X".
- **If you use a secret manager, budget its read rate.** Every pull reads each mapped secret, and every home pulls on its own: the default home, each named profile, and each CLI process, including the ones the agent starts from its terminal. Once the budget is spent, every read fails. A boot then comes up with no messaging tokens while health stays green. The design that holds:
  - a long cache TTL (6 h here) in every home;
  - on a throttled re-pull, keep the last good values and back off; never empty the scope;
  - one account-wide backoff marker at the first rate-limit response;
  - child shells read only the gateway's cache;
  - the upgrade refuses while the budget is spent;
  - the health sweep reports the remaining budget.

  A rotated secret then needs the cache file removed before the restart.
- Run a secret scanner such as gitleaks on **every** push. That includes automated commits that skip CI: scan them on the host before they push.
- Never paste a secret into a chat with any agent. If one gets pasted, rotate it.

## 7. Bring-up, step by step

```bash
# On the host, inside the ops repo checkout
mkdir -p data/hermes && chmod 700 data/hermes
cp .env.example .env && chmod 600 .env           # fill in compose-level values
./scripts/apply-identity.sh                      # SOUL, ARCHITECTURE, config, skills… BEFORE first start
docker compose run --rm hermes \
  /opt/hermes/.venv/bin/hermes setup             # wizard: provider, keys, chat platform
./scripts/deploy.sh                              # first start and every later one
./scripts/hermes-cli.sh config get approvals.cron_mode
```

- Apply the identity first, so the image's seeded defaults don't win.
- You need the wizard only while `$HERMES_HOME/.env` is missing. Run it while no gateway is running.
- On images with the exec shim, the image's `hermes` command drops to the runtime user when you start it as root. Any other command you run with `docker exec` runs as **root**. Files it writes into the data dir are then root-owned and break host jobs (publish, backup). Use a small wrapper (`hermes-cli.sh` above) that runs `docker exec -u hermes <container> /opt/hermes/.venv/bin/hermes "$@"`, and add `-u hermes` to any other command you run in the container.

## 8. Initial config baseline

Apply the approval baseline from [hardening §8](hardening.md#8-configure-approvals-as-guardrails-not-theatre). Then set the **install-policy trio** and the other leaves this deployment pins:

```bash
# hermes = your CLI wrapper (runs as the runtime user)
hermes config set skills.write_approval true     # skill edits stage for your review
hermes config set memory.write_approval false    # memory writes apply directly
hermes config set approvals.cron_mode deny       # cron never self-approves dangerous shell
hermes config set browser.auto_local_for_private_urls false
hermes config set security.allow_private_urls false
hermes config set cron.catch_up_missed false     # a gateway that was down does not replay missed runs
```

The gateway reads `config.yaml` only at boot. After a change, restart the gateway service in place: `docker exec -u hermes <container> s6-svc -r /run/hermes-service/gateway-default` (`/run/service` on images before v0.23). Do not recreate the container for it. A recreate wipes the runtime service directories. The boot step rebuilds the gateway slots, but every service you linked yourself must be linked again.

Why each one:

- **`memory.write_approval: false`**: `true` stages every write under `pending/` for an operator. A cron job has no operator, so its memory writes never complete. To keep one job from writing memory, leave the `memory` toolset off **that job**.
- **`skills.write_approval: true`**: skills are procedures that run later with authority, so they get the slower, reviewed path.
- **`approvals.cron_mode: deny`**: in an unattended job, a dangerous command is blocked and reported, not approved automatically. This is a different switch from the staging queue. It is the recommended baseline, and named profiles keep it. The main home of this deployment runs `approve` instead, on purpose. That is a recorded owner decision, so the owner's own controllers can run their scripts unattended. The deploy asserts the expected value for each home.
- **`browser.auto_local_for_private_urls: false`**: with `true` (the upstream default), a private URL is *routed* to a local browser instead of rejected, and `security.allow_private_urls` does not cover that path.

**Named profiles** (`hermes profile create <name>`) are sparse. A missing leaf comes from **upstream defaults, not from your default profile**. Upstream defaults `cron.catch_up_missed`, `gateway.auto_multiplex_migration` and `browser.auto_local_for_private_urls` to true. So pin every safety leaf in every profile (a "seed shield"). Insert the leaves with a script that stamps the live files, not by hand. Assert all of them on each deploy and upgrade:

```bash
for p in default work; do
  for k in skills.write_approval memory.write_approval approvals.cron_mode \
           browser.auto_local_for_private_urls cron.catch_up_missed \
           gateway.auto_multiplex_migration; do
    printf '%s %s = ' "$p" "$k"; hermes -p "$p" config get "$k"
  done
done
```

**One gateway serves every profile.** Upstream retired `gateway.multiplex_profiles: false`. The gateway rewrites it to `true` at boot and says so once, and the per-profile gateway slots stay down. Pinning `false` in git only makes the mirrored config disagree. What changes:

- each profile's secrets resolve strictly in its own scope, with no fallback to the process environment;
- one cron scheduler runs every profile's jobs;
- a crash, restart or cgroup limit on the default gateway takes every profile's cron down together.

A profile that must still run its own gateway can set `gateway.standalone: true` in its own config. Upstream calls this a temporary compatibility setting and plans to remove it. Read the [multi-profile gateway docs](https://hermes-agent.nousresearch.com/docs/user-guide/multi-profile-gateways) for your version.

The policy is **asserted, not locked**. The agent's uid can write `config.yaml`, and the publish job mirrors it into git, so a self-edit can flip a leaf. Make the deploy script read the effective values back after every start and fail on a mismatch. List-typed keys: older `hermes config set` builds stored a JSON list as a YAML string, and a deny list read as a string matched every command (deny-all). Use `hermes config edit` or a YAML list for list keys, and read them back.

On the fork build used here, the image bakes a managed config seed for the trio. It fills only the leaves that the user config leaves out: `config set` wins, and `config unset` lets the seed show through. Upstream documents its managed scope as a lock. Check which one your build has, and keep the deploy assertion either way.

**Voice notes.** If the owner sends voice messages from noisy places, test speech-to-text on their own recordings before you settle on a model. This setup moved from local Whisper to Parakeet in a sidecar that keeps the model loaded. The numbers and the design are in [Local Speech-to-Text](local-speech-to-text.en.md).

## 9. Identity in git

Write `SOUL.md` and `ARCHITECTURE.md` from [`templates/SOUL.template.md`](../templates/SOUL.template.md) and [`templates/ARCHITECTURE.template.md`](../templates/ARCHITECTURE.template.md). Keep them in `hermes/identity/`, and apply them to the data directory additively. `SOUL.md` loads from `$HERMES_HOME` on every build. The `ARCHITECTURE.md` slot is a feature of the fork build used here, so verify that your version loads it. Slot order, size caps, two-way sync with a self-editing agent and the project-context hijack are in [Identity, Memory and Context](identity-memory-context.en.md). Cron jobs and memory are runtime state, so they do **not** deploy through git.

## 10. Backups

1. Run the backup from **host cron**, not Hermes cron, so it still runs while Hermes is down.
2. Use an encrypted, deduplicating tool such as restic. Keep its keys host-only (§6). Let the nightly job print `forget --prune --dry-run` only; a real prune waits for an operator. Deny prune commands to the agent (`approvals.deny` such as `*restic*forget*`). Set the bucket lifecycle to keep only the latest object version.
3. **Never copy a live SQLite file directly, and never open the live WAL with the host's `sqlite3`.** A host SQLite inside the WAL-reset bug window can corrupt it (fixed in 3.51.3+, backports 3.50.7 / 3.44.6). Copy the database with the image's own SQLite, in a one-shot helper container from the same digest: `--network none`, read-only, `--cap-drop ALL`, and an explicit `--entrypoint`. The image's default entrypoint is the supervisor, which would start a second gateway. Stage the copy outside the data bind mount, run `PRAGMA quick_check` on it, and only then promote it as the good copy. When the check fails, the rest of the tree still uploads, but no new "good database" tag is added.
4. Exclude what can be downloaded or rebuilt again: package caches, logs, snapshots, scratch, worktrees, installed dependencies. Keep what holds history or secrets. Mark disposable cache dirs with a `CACHEDIR.TAG` and back up with `--exclude-caches`. An excluded directory named `cache` can still hold the only copy of something, so exclusion is not a licence to delete. Keep test fixtures and experimental databases **out of** the data directory entirely. List loop-mounted volumes (such as persistent browser profiles) as backup roots of their own.
5. Before each upgrade, take a full consistent snapshot as its own step ([Operations §4](operations.en.md#4-upgrade-runbook-image-installs)).
6. **"Backup ran" is not "restorable".** Check the repository structure weekly, and restore into a scratch directory once a quarter. The day-to-day cadence is in [Operations](operations.en.md).

## 11. First-week acceptance checklist

Probe behaviour, not status. A green `/health` has been seen next to a dead MCP server, a config file that failed to parse and fell back to defaults, a missing bot token, and an exhausted provider balance.

- [ ] **Authorized chat**: you message the bot and get a sensible reply.
- [ ] **Unauthorized chat**: a second account messages the bot and gets nothing or a pairing refusal, and the attempt shows in the logs.
- [ ] **Exposure**: an external port scan shows nothing new, and admin UIs answer only over the private network.
- [ ] **Cron canary**: one harmless job (for example "reply with the date") fires on schedule, delivers to the right chat, and shows the expected toolset. The scheduler adds every globally enabled MCP server to a job unless the job carries the literal `no_mcp` sentinel. Check the effective tool list, not the stored one.
- [ ] **Policy**: the loop in §8 prints the expected values for every profile.
- [ ] **Config load**: this boot's log shows no "failed to process config.yaml, falling back" warning.
- [ ] **MCP**: `hermes mcp list` / `hermes mcp test <name>` succeeds for each enabled server, run through the wrapper.
- [ ] **Secrets**: `git log -p` and the image contain no secret, and `.env` files are mode 600.
- [ ] **Clean stop**: `docker compose stop hermes` finishes within the grace period, with no SIGKILL in the logs.
- [ ] **Backup restore**: the first snapshot restores to scratch, and its database passes `quick_check`.
- [ ] **Alert path**: one deliberate failure reaches you end to end. An alert channel that has never fired is unproven.

Record the results in the ops repo. The broader acceptance list is [hardening §16](hardening.md#16-acceptance-tests).

## 12. Failure → symptom → fix

| Failure | Symptom | Fix |
| --- | --- | --- |
| Port published on `0.0.0.0` | UI reachable from the LAN or internet despite ufw | Bind `127.0.0.1`, use private ingress |
| Second gateway on the same token | Polling "Conflict" errors, dropped audio or messages | One gateway per data dir; remove the sidecar |
| `no-new-privileges` or non-root `user:` | Container fails at init, ownership errors | Start as root, rely on the image's drop |
| `docker exec` as root | Root-owned files in the data dir; host publish or backup fails | `chown` back to the runtime uid; use the wrapper |
| `config.yaml` repaired while running | Agent still silent or still on fallback values | Restart the gateway service in place; don't recreate |
| SIGKILL on stop | DB "malformed" errors, long full-text index rebuild on next boot | Longer grace; stop, copy, repair the **copy** |
| Process cap hit | "can't start new thread" | Recreate the container through the deploy script (restarting the service does not free leftover processes); move browsers out |

## 13. Handing a setup to someone else

To set this up for a family member or friend:

**Give them:** the ops-repo *structure*, the compose example, scripts, the generic templates, this guide, and the [coding-agent operator guide](coding-agent-operator.en.md) for the agent that will maintain it.

**They must own:**

- their own host, private network, provider account and spending cap;
- their own bot and allowlist, plus every secret, created fresh by them and never sent through your chat;
- their own `SOUL.md`, written about *their* assistant, not a copy of yours;
- their own backup repository and passphrase;
- the decisions: what the agent may do unattended and what it must ask about.

**Never copy across:** your `memories/`, sessions or `state.db`, `.env`, auth or OAuth token files, cron jobs that mention your accounts, or skills that encode your private workflows. Copy generic skills only after reading them. Their agent starts empty and learns *them*.

Day-to-day operation (updates, health checks, cron discipline, incidents) is in [Operations](operations.en.md).
