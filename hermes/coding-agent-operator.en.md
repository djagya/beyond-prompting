# Operating Hermes with a Coding Agent

**Independent field guide; practice from one long-running deployment, not official Hermes or Nous Research documentation.**

Many operators keep their Hermes setup in a private ops repository: compose file, identity, scripts, docs. They maintain it with a coding agent such as Claude Code, Codex or Cursor. That puts two agents on one system. This guide is the working contract that kept that arrangement safe and fast: what the coding agent may do, how it proves its work, and how it stays out of the runtime agent's way.

Placeholders: `<box>` is the host that runs Hermes, `<ops-repo>` its checkout of the ops repository, `./scripts/deploy.sh` your deploy script. Adapt the names; keep the rules.

## 1. Two agents, one system

| | Coding agent | Hermes (runtime agent) |
|---|---|---|
| Role | The operator's hands on the repo and the host | A long-running agent with its own identity, memory and jobs |
| Writes | Repo files, commits, PRs, deploys run under the operator's mandate | Its own memory, skills, cron jobs and notes inside its data home |
| Session | Bounded: one task, then it exits | Continuous: chats, cron runs, background work |

Rules that follow from this:

- **Neither edits behind the other's back.** The coding agent does not rewrite Hermes' memory or skills on the host to "fix" behaviour. It asks Hermes to do it, or it changes the git-owned source and deploys. Hermes does not edit the ops repo's scripts. Its self-edits come back through the publish path you built for them (see [Identity, Memory and Context](identity-memory-context.en.md)).
- **Coordinate through durable channels.** A fix that belongs to another session goes to that session. Each session works in its own worktree and branch and never edits another session's files. If Hermes publishes into the same repo, tell it to rebase; don't resolve its conflict yourself.
- **Hermes is a user of your work.** An agent reads the error messages, skills and scripts you ship. Write them for that reader ([Operating Loops §2](../practice/operating-loops.en.md#2-check-the-critical-capability-before-dispatch)).

## 2. The checkout is a dev clone, not the runtime

The laptop checkout is the source of truth for *code*. The live container, its data directory and its logs exist only on `<box>`. The most common coding-agent mistake is to read local state as runtime state.

- An empty `docker ps` on the laptop means "Docker is not running here", not "the stack is down".
- A local `data/` directory (often left over from testing a sync script) is stale. Never read it for runtime facts. Never edit it and expect Hermes to see the change.
- "Restart / update / deploy Hermes" means running the deploy script **on the box**, not `docker compose up` on the laptop. Local compose is only for debugging compose syntax or an image build.
- Reach the box only over your private network (for example Tailscale), never a public IP or LAN address.
- Run the Hermes CLI through a wrapper that runs as the runtime user. On images with the exec shim, the image's `hermes` command drops to that user on its own, but any other `docker exec` command runs as root. Its root-owned files break the host's publish and backup jobs.

Paste this into the ops repo's root `AGENTS.md` (or `CLAUDE.md`) and adjust:

```markdown
## Orientation: this checkout is dev, not runtime

- The live Hermes runs on <box>. This checkout never runs it.
- Empty `docker ps` or a failing `docker info` here says nothing about the stack.
- Treat ./data/ as nonexistent: gitignored and stale. Never read it for runtime
  state, never edit it, never deploy from it. The live data dir is on <box>.
- "Deploy / restart / update Hermes" means `./scripts/deploy.sh` run on <box>
  over SSH. Never `docker compose pull/up/restart` hermes by hand, here or
  there: that skips the deploy guards and drops supervised service links.
- Box access: private network only (`ssh <box>` via the tailnet). Never the
  public or LAN address. If the host name is ambiguous, ask. If SSH prints an
  approval URL (check mode), wait for the owner to approve it, then reuse the
  connection (ControlMaster) so later commands do not re-prompt.
- A quoted remote command does not receive a local heredoc. Use
  `ssh <box> "docker exec -i <container> bash -s" <<'EOF' ... EOF`; a pipe or
  command after the closing quote runs locally. `ssh -t` keeps remote output
  in order.
- Hermes CLI only via `./scripts/hermes-cli.sh` (runs as the runtime user);
  never `docker exec` as root.
- Runtime memory, cron jobs and live config change on <box>, not via git.

## Working on the repo

- Work in your own worktree and branch. Open a draft PR, run the local gate
  (the CI test job's commands: tests, lint, type checks) and get the reviews
  the change needs. Then mark it ready and merge. Push unmerged work the same
  day; no local-only commits. Commit the task scope only (Conventional
  Commits), never secrets, data/ or scratch, and state the branch and commit.
- Before editing hermes/identity/, `git pull` first: the box's publish job
  commits Hermes' own edits there.
- Helper scripts stay inside this checkout: .scratch/ (gitignored) for
  one-offs, scripts/ for keepers. Never /tmp, on the laptop or the box.
- Bash orchestrates (docker, git, ssh); structured-data logic is a tested
  Python module. A one-line `python3 -c` is fine; a heredoc program is not.
- A change to compose, scripts or host config updates its doc in the same
  commit.
- Merged is not live: after a deploy, read the running version back on <box>.
```

Why: an agent that believes the stack is down "fixes" it locally, or deploys stale data over live state.

## 3. Mandate: what the agent finishes alone

Write the mandate down once, in the repo, so the agent does not ask at every gate. Keep it in a file every agent reads, such as the root `AGENTS.md` or a decision log. A rule that lives only in one agent's memory is invisible to the next agent.

**Delegate end to end** (practice that worked): the coding agent carries the whole operation once the owner approves it. That means branch, gate, reviews, merge, image build and publish, pin, deploy, read-back and cleanup. It does not hand the owner commands to run. For a step the owner already approved, it sets up the login, stored session or script that the next run needs, so the next run needs no help, and says what it set up. An allow rule is different: the agent proposes it to the owner (narrow, named, approved once) and never adds one itself to clear a command that a permission check blocked. Before costly work or anything with an outside effect, it restates the deliverable in one line: what will be made, in what form, where it goes. The owner's go-ahead covers that stated goal and nothing wider.

**Keep with the owner**: policy and security posture (approval modes, allowlists, exposure), network topology, credential creation and rotation, money, anything public or outward-facing, irreversible deletion, and retiring an upstream setting the owner chose. Ask with short lettered options, a recommendation and the real effect of each, in plain words. Record the answer with the owner's exact words in the repo's decision log, and change the rule it affects in place.

**Decisions are not relayed.** An instruction the owner gave during an incident is not a standing decision; confirm it still holds before you build on it. A decision another agent reports ("the owner decided X") needs the owner's own confirmation, unless the decision log already holds the owner's quoted words. An answer that names no decision ("yes", "the second one") gets a one-line confirmation that names it, before any step with an outside effect.

**Permission brakes are features.** When the coding agent's permission system blocks a command, the agent stops and reports it. It does not rephrase the command to slip past the check, and it does not route it through another session. It says in one line what was blocked and the one thing that would unblock it.

**Review before merge, even for your own fork.** Independent read-only reviewers once found real bugs in an image that was already built and pinned, and it did not ship. A pin is a review checkpoint, not proof of review.

## 4. CI discipline

CI is the last gate, not the bug finder. The working order for every change:

1. **Draft PR first.** Open the PR as a draft as soon as the change passes its own tests. Then start the final gate and the reviews at the same time. While it is a draft, the local gate and the reviews are the checks, provided the workflow skips draft PRs (see item 5).
2. **Run the gate locally.** Run CI's exact commands, copied from the workflow file: the full test suite, or at least every test the change affects, plus every other step of the CI test job (lint, format, type checks). `ruff check` passing while CI runs `ruff format --check` left `main` red. "Similar" commands are different commands. Compare failures with a run on the base branch and fix what the change caused.
3. **Prove the gate can fail (negative control).** Run it once on a known-bad head and see a non-zero exit. A local gate reported PASS for months because a child process in `ssh <box> bash -s` read the rest of the script from stdin. Bash hit EOF and exited 0 before the check ran. Redirect such children from `/dev/null`. Never pipe a gate into `tail`, `head` or `grep`: the pipe hides its exit status. Send the output to a log file and test the exit status on its own line.
4. **Independent reviews.** One reviewer for a routine change. For consequential changes (money, security, the final review before a merge), use reviewers from several model families, and never let a model review its own build. A finding class that comes back a second time means the approach needs a rethink, not another patch.
5. **Ready, then CI, then merge.** Mark the PR ready only when the gate passed and the reviews have no blocking finding. Let CI run once on that head (this holds only if the workflow skips draft PRs and lists `ready_for_review` in its `pull_request` types; GitHub runs `pull_request` workflows on drafts by default and does not rerun them when a PR is marked ready), and watch it until it is green or you know why it is red; don't stack pushes on an unknown result. Merge only when every check is green on the head, and pin the merge to that commit (for example `gh pr merge --match-head-commit <sha>`). A PR that changes CI or deploy files opens ready, because only CI can test it. On a private repo, each CI job bills at least a minute; frequent pushes to CI to discover failures burned most of one fork's CI minutes on a single PR.
6. **Merged is not live.** After the merge, deploy, then read back the running version or digest on the box. Only then report it as running. Uncommitted or unpushed work is not done. Remove the worktree and the merged branch in the same turn.
7. **Disable irrelevant workflows in a fork** (upstream release, docs deploy, issue bots), so red signals mean something.
8. **Know the traps** (GitHub Actions shown; check your CI):

| Trap | Symptom | Fix |
|---|---|---|
| A skip-CI token (`[skip ci]`) quoted anywhere in the commit message | The fix itself never ran CI | Never write the token in a subject or body unless you mean it |
| Empty commit to retrigger a path-filtered workflow | Nothing runs: no files changed | Re-run the workflow, or change a file in the filtered path |
| Bot publish commits use skip-CI | Secrets in automated commits go unscanned | Run a secret scan (for example gitleaks) on every push, including skip-CI ones |
| Deploy from a red `main` | Broken scripts reach the box | Deploy script refuses unless the deployed commit has green CI, allowing skip-CI only for known bot prefixes |
| A bot that publishes agent-written *code* uses skip-CI | `main` looks untested and the deploy gate refuses the next deploy | Skip-CI only for bot commits whose content the deploy already gates (identity, evidence files); code publishes run CI |
| Many CI jobs per push on a private repo | Each job bills at least a minute; frequent bot pushes exhaust the quota | One job with in-job lanes keyed on the diff, `paths-ignore` for bot-only files, cancel-in-progress, a job timeout |

The deploy gate that refuses red CI caught real issues, including bot commits outside the allowlisted prefixes that had never been tested.

## 5. One worktree per session

Shared checkouts collide. Another editor's uncommitted edits end up in your commit, or another agent session switches the branch and your commit lands on the wrong one.

- Give each coding-agent session its own `git worktree`, inside the repo's ignored scratch area, not `/tmp`. Keep one-off helper scripts and logs in that scratch area too, and keepers in `scripts/`.
- Before editing files Hermes also publishes (its identity tree), `git pull` first.
- Before committing, check `git branch --show-current` and `git status`. Stage paths explicitly.
- Before merging another agent's branch, diff it against current `main` for silent reverts: files outside its scope changed or deleted, an older copy of a rules file, a lower test count. CI stays green on a revert.
- Remove a finished worktree with `git worktree remove` on a clean tree, never `rm -rf`. Delete the merged branch locally and on the remote in the same turn. Keep any branch with unmerged commits until the owner says to drop it.
- On the box, leave no uncommitted work: a dirty tree stalls Hermes' own publish job and the deploy. To persist one identity change on the box without racing the publish job, commit only the identity path and push.
- On the box, never `git stash pop` after a pathspec `stash push` that printed "No local changes to save". It pops the *top* stash, possibly someone else's, and can drop conflict markers into live config. Check `git stash list` first.

## 6. Secrets never travel through chat

- Never paste passwords, tokens or recovery codes into the agent conversation. If one was pasted, treat it as leaked: the owner rotates it.
- Read a secret from the password manager once and cache it in a mode-`600` file outside any repo. Reuse it from there without printing it. The cached copy goes stale when the owner rotates the secret: re-read and replace it then, and delete it when the work ends (see [Reference Setup §6](setup-reference.en.md#6-secrets-layout) for the rotation case).
- Pass a secret to a command through stdin or an env var loaded from a file, never as an argument. Arguments show up in process lists and shell history.
- Prefer device-flow or browser logins that the owner completes, so the agent never sees the credential.
- Never `hermes config set` a custom key that holds a secret. Unrecognised keys land in `config.yaml` in plaintext, and the publish job mirrors that file into git. A secret a subprocess needs goes into the host's compose `.env` and an `environment:` passthrough.
- Do not trust regex redaction of command output. A `sed` substitution without the global flag replaced only the first match on a line and leaked a token printed later on it. Better: never print the value.

## 7. Background watchers

Long waits (an idle gate, a build, a reboot) belong in background jobs. They need hygiene.

- Run each long command in the background, with its output in a log that ends with an `EXIT=<status>` line. Wait for it in bounded steps, and don't poll every few seconds. Don't chain `sleep N; cmd` to wait.
- Give each watcher an exit condition and a timeout. Stop stale watchers before starting new ones.
- Kill a process by the PID you recorded when you started it. `pgrep -f deploy` matches its own wrapper's command line, so "wait until deploy is gone" never ends; one loop ran for 40 hours. Use a PID file, `pgrep -x`, or the `[d]eploy` bracket trick.
- Compare times in one clock. Host and container may log in different time zones.
- Run anything that may cut your SSH session (host package upgrades that restart Docker or the VPN) detached on the host, as a supervised unit with a log file. Then re-run the deploy.
- Never hold a lock (a file lock, a database transaction) across a network call, SSH or a subprocess. Read under the lock, release it, make the call, then lock again and re-check before you write.

## 8. Report status in one stable shape

Verify before you assert. Check a cause or a state on the system of record (the CI log, the host, git history) before you report it, and label anything unchecked as a guess. Lead with what is blocked or undecided, because the owner reads asynchronously. End every status update with the same three blocks, in this order:

```text
Needs you: <decision or action> — why only you, what unblocks
Running:   <item> — what it waits on, how you will know
Done:      <item> — evidence (commit, run, check output, read-back)
```

Carry the *Needs you* list forward in every update until each item is cleared. A decision request buried in prose is a decision nobody makes. A *Done* item that changed a running system names its read-back, not just its merge. Before you send it, re-check each line as a claim with its source and the last step it reached ([Operating Loops §6](../practice/operating-loops.en.md#6-keep-evidence-and-delivery-connected)).

## 9. Batch restarts; fix what the user sees

- **One restart per window.** Merge every pending change first, then run one upgrade or deploy. Each restart of a busy agent costs a wait for idle (one to ten hours in practice) and a fresh pre-upgrade snapshot.
- **Fix the visible surface, not just the metadata.** A version was corrected in the build metadata while the branch name still carried the old one. Every report kept showing the wrong version, and the owner had to ask twice. Check what the user reads: names, titles, messages, dashboards.

## 10. Tell the runtime agent what changed

After a change that affects Hermes (a fixed bug it reported, a new skill, a retired job), tell it through a channel it authenticates. Don't edit its records. The reference uses the gateway's API over the private network: one API session per workstream, the real context in the first message, and a request for a receipt. A scripted one-shot run is the fallback when the API is down:

```bash
ssh <box> 'cd <ops-repo> && ./scripts/hermes-cli.sh -z "$(cat)"' < note.txt
```

`hermes -z` is the scripted one-shot mode: one prompt in, only the reply out. `hermes-cli.sh` stands for your wrapper that runs the CLI inside the container as the runtime user. The prompt travels on stdin, so there are no quoting problems.

Two practice lessons. Expect the runtime agent to refuse decisions you relay on the owner's behalf ("the owner decided X"). A change only it can make needs the owner's own message to it, so give the owner one ready-to-send line instead. And send a very long note in parts: one failed twice at the model provider while each half passed.

Start the note with `Operator note (from the coding agent):` and list the changes. Ask Hermes to verify each one itself before closing its own tasks, and to reply with what it closed and what it kept. In one run it closed four items and kept five, with reasons; a note alone would have closed all nine.

## 11. Audits: fan out read-only, rank once

A periodic audit is one of the cases where parallel agents earn their cost ([Single Agent by Default](../readings/single-agent-by-default.en.md)): the branches are independent, read-only and breadth-first.

- Split by surface, for example: repo, box, CI and supply chain, the runtime agent's identity (SOUL, memory, skills).
- Each auditor is read-only and reports findings as *confirmed* (with evidence) or *plausible* (with the check that would confirm it).
- The controller removes duplicates and produces **one ranked list**. Fixes then happen in the single main session, not in the auditors.

## 12. Mine the runtime agent's own history

The runtime agent's sessions are the best bug report you have: real tool calls, real errors, real retries.

1. Export a window of sessions (`hermes sessions export <file>`; verify on your version), or query the session store read-only from a copy.
2. **Remove compaction copies first.** Context compaction can store the same tool rows several times. Counting them raw inflates every rate.
3. Count outcomes per tool: calls, successes, error classes, retry loops.
4. Split the fixes. **Agent-behaviour fixes** (skill text, error messages) go to the agent's skills. **Code fixes** go to the repo. A misleading error message is both.

A sweep like this found a lease cache that ignored identity (sensitive calls ran in a research browser), leases never released at session end, and an error message that caused hours of retries.

## 13. Close every window with learnings

A maintenance window is not done when the deploy is green. Before closing it:

- Encode each fix first, as a script guard, test or check. Use prose only for what cannot be encoded. An *expected* failure is allowlisted and prints WARN; it never exits non-zero.
- Update the canonical doc that owns each fact (setup rationale, operator manual, health checks). One home per fact; the others link to it.
- Keep live state out of canonical docs: no pins, digests, commit SHAs, job ids, "N-1 is…" or "until <date>". Point at the file or command that proves it. Never cite a gitignored scratch path from a tracked doc, and avoid version or stage names that expire.
- Write a short dated retrospective (what bit, what was fixed, what was left). It stays unchanged after the session. Fold its durable items into canon in the same commit.
- Sweep for docs the change made stale.

The weekly version of this loop is [Weekly Learning Extraction](../practice/weekly-learning-extraction.en.md). The health-check side is in [Operations](operations.en.md).

## 14. Keep changes small and tested

- **Take the smallest design that solves the real problem.** Before adding a mechanism, flag, file or layer, check whether changing or deleting existing code does the job. When a new mechanism replaces old ones, delete the old ones in the same change. When the same kind of bug comes back, fix the cause or simplify the design; don't stack another guard, retry or special case. The [simplify-system](../skills/simplify-system/SKILL.md) skill is the review procedure. Every build report says what it removed and the net line count.
- **Test each rule where it lives.** Unit tests sit next to the parser, reader or decision function that owns the rule, with named cases. An outside call (an API, a database, a file) is tested at its connector: an answer, an error, a slow answer and a hang. Keep integration tests few and fast, one per plausible path.
- **A bug gets a named test** on the unit that owns the rule it broke. A new test counts only after it has failed once on the code before the fix.
- **No real timers in tests.** Inject the clock or use a zero timeout, unless the test is about real time itself.
- **After fixing a job, run it once on the real host.** Green tests on the fix are not enough. Every new cron or check gets a last-ran heartbeat that something else reads, and must be seen going red on the broken state before you trust it.
- **Before removing a job, cron or file,** search every repo for readers of its name and output.

## 15. Hand work over in one file

When a session ends with work left, or one agent hands a task to another, write one self-contained file for the receiving agent: the current state, the blocker, the exact next commands, and what not to touch. Keep it in the repo's ignored scratch area, not in a temporary folder that gets wiped. Write it fresh for each handover; don't append to an old one. Build it from the record, not from the recent conversation: the open items on the task list, the decisions answered but not yet carried out, the jobs the session started or left running, and the owner's open asks and offers. A file written from the last few hours of talk drops what came earlier. Copy the full text of any choice the owner has not yet answered (what each option does, cost, your recommendation) into the file, and never point back to chat the next session cannot see. Before you hand over, audit the file against the record: mark each item in it done, tracked, lost or moot, and add what is lost. For a long session, read its transcript in slices for this. The receiver re-checks every claim in it on the branch and host that will ship the change, whoever wrote it. Live state the earlier session may have left half-done (a running job, a stopped service) is checked before anything is built on it.

A handoff for a very long session once left out finished work that came after its main thread, and several jobs the session had left "running". An audit that read the transcript in slices against the task list and the main branch found 28 items that both the handoff and the task list had missed. They included an owner-approved setting never applied, a high-impact risk with no decision posted, a live unattended job whose security check never ran, and six checks promised "after the release" that lived only on a results page. In another case a handoff kept one-line labels for three options the owner had been offered, and "I reminded the owner" in place of the options. The resumed session passed the thin version on, and the owner had to ask again.

## Session contract (paste into your coding agent)

```text
You operate a Hermes deployment through this repo. Rules for this session:
- This checkout is dev. Runtime lives on <box>; reach it only via `ssh <box>`
  over the private network. Never trust ./data/ or local docker state.
- Deploy = ./scripts/deploy.sh on <box>. Never compose up/restart by hand.
  Hermes CLI only through the wrapper that runs as the runtime user.
- git pull before editing the identity tree (Hermes publishes into it).
  Check branch and status before each commit. Helper scripts stay in the repo's ignored scratch dir, never /tmp.
  Infra changes update their doc in the same commit.
- Mandate: once I approve a change, carry it through: branch, gate, reviews,
  merge, publish, pin, deploy, read-back, cleanup. Restate the deliverable in
  one line before costly or outward work. Ask me for policy, security
  posture, topology, credentials, money, public posts and irreversible
  deletion, as lettered options with a recommendation. Record my answers in
  the repo's decision log. If a permission check blocks you, stop and say
  what would unblock it; do not work around it.
- Change flow: own worktree, draft PR, local gate with CI's exact commands
  (never piped into tail/grep), independent reviews (other model families
  for consequential changes), then ready, CI, merge pinned to the head.
  Never write a skip-CI token in a commit message you want tested.
- Smallest design that works; delete what it replaces. A bug gets a named
  test that failed before the fix.
- Verify on the system of record before you assert; label guesses.
  Merged is not live: read back the running version after a deploy.
- Never ask me to paste secrets. Pass secrets via stdin; never print them.
- Never hold a lock across a network call or a subprocess.
- Do not edit Hermes' memory, skills or jobs behind its back. Change git-owned
  source and deploy, or send it a labelled one-shot operator note and ask it
  to verify before closing its own items.
- Batch changes into one restart; wait for the agent to be idle first.
- Report as Needs you / Running / Done, blocked items first. Carry Needs-you
  until cleared.
- Close the window: encode fixes, update canonical docs (one home per fact,
  no live pins or ids in prose), write a dated retro. Hand unfinished work
  over in one self-contained file.
```

These are practice-derived rules from one deployment. Keep the ones that prevent a failure you can name in your own setup.
