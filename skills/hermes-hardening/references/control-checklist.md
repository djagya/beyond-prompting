# Hermes hardening control checklist

Use this checklist as an assessment surface, not as a script. For every control record one status:

- `pass` — current evidence demonstrates the control;
- `partial` — present but incomplete or unverified;
- `fail` — applicable and absent or ineffective;
- `not_applicable` — the control's "Applies when" fact was read on the target and is false (see below);
- `needs_decision` — owner choice required, or the "Applies when" fact cannot be read (see below);
- `unsupported` — the current Hermes/platform version cannot provide it.

## When a control applies

Each control says **Applies when**, as a fact an assessor can read on the target: a config value, a process, a bound port, a job list, an extension inventory. Conditions count what is configured or enabled, not only what is running or bound now: a stopped service, an unused tool or a surface behind a proxy still applies. A control whose condition holds is assessed in full.

`not_applicable` needs the fact that rules the control out, read on the target and cited in the evidence. When the assessor cannot read that fact (no access, ambiguous output, outside the mandate), the control is `needs_decision`, and the evidence says what could not be read and why. It is never `not_applicable`. "No sign of it" is not a reading: look in the place the fact lives, or say you did not.

Never record secret values. Evidence should identify the command, source, timestamp, and decision-relevant result.

## A. Target and recovery

Applies when: always.

| ID | Control | Minimum evidence |
| --- | --- | --- |
| HRD-001 | Exact Hermes profile/home, version, install method, host/runtime, and owner are identified. | `hermes --version`, targeted/filtered status, `hermes config path`; runtime observation. |
| HRD-002 | Deployment purpose, users, inputs, data classes, write-capable systems, unattended jobs, and exposure are documented. | Owner-confirmed deployment statement. |
| HRD-003 | A protected pre-change backup exists. | Backup receipt/path without secret contents. |
| HRD-004 | Restore was exercised on an isolated target without touching the live gateway/home. | Restore log plus functional acceptance result; gateway/import preconditions verified. |
| HRD-005 | Rollback and owner access survive proposed changes. | Tested recovery route; no reliance on the agent being repaired. |
| HRD-006 | Assessment runtime writes are separated from the target and explicitly accounted for. | Evidence-workspace path; pre/post target snapshot; session/log/cache/checkpoint/output-capture locations. |

## B. Identity and isolation

| ID | Control | Applies when | Minimum evidence |
| --- | --- | --- | --- |
| HRD-010 | Gateway/service does not run as root. | A gateway is configured or installed as a service. | Effective UID of the gateway process from host/runtime (an image entrypoint may start as root to remap UID, then drop); CLI access goes through a wrapper that runs as the runtime user, because a plain `docker exec` lands as root; no root-owned files in the data home. |
| HRD-011 | Privileged and low-trust workloads use separate profiles and, where needed, separate OS/container identities. | Low-trust and privileged workloads both exist, or there is more than one profile or user. | Profile inventory and runtime mapping. |
| HRD-012 | No two live agent processes write the same Hermes home. | Always. | Process/service inventory. |
| HRD-013 | `terminal.cwd` is explicit for bounded profiles. | The terminal or code-execution tools are enabled. | Resolved config plus real tool cwd. |
| HRD-014 | External CLI credentials are separated where needed (`terminal.home_mode: profile` or stronger isolation). | The terminal or code-execution tools are enabled and an external CLI that holds credentials is installed in the runtime. | Resolved config and credential-surface inventory by name only. |
| HRD-015 | Filesystem and process isolation match the threat model. | Terminal, code-execution, browser or MCP tools are enabled, or a gateway is configured to run in a container. | Mounts, permissions, `cap_drop: [ALL]` plus only the capabilities the UID remap needs, targeted seccomp (never `unconfined` or `privileged`; `no-new-privileges` breaks the image's setuid remap), write-safe root set explicitly in the container environment, PID/file/shm/memory limits sized for browsers and MCP servers, browsers outside the gateway cgroup, Docker socket not reachable (`:ro` does not count), no writable `PATH` directory shadowing image binaries. |
| HRD-016 | Profile policy is stamped per profile and gateway topology is deliberate. | A gateway is configured or installed as a service. | Effective policy per named profile (sparse profiles inherit `true` built-in defaults for `cron.catch_up_missed`, `gateway.auto_multiplex_migration` and `browser.auto_local_for_private_urls`); multiplexed gateway accepted as one crash domain, or `gateway.standalone: true` where a profile needs its own; no sidecar starting a second gateway on the same data. |

## C. Secrets and data

| ID | Control | Applies when | Minimum evidence |
| --- | --- | --- | --- |
| HRD-020 | Secret redaction is enabled. | Always. | `hermes config get security.redact_secrets`. |
| HRD-021 | Credentials are per-purpose, scoped, revocable, and not stored in public/config prose. | The agent holds any credential. | Provider-side scope metadata; repository/history scan. A narrow-looking remote root or folder listing does not prove scoped access: check the provider console and test an out-of-scope denial. A credential issued for one bounded task is revoked when the dependent outcome is confirmed complete (not at first use, not past the agreed lifetime), and local copies made for it are destroyed right after use. |
| HRD-022 | The agent-accessible secret store excludes unrelated personal/client/admin secrets. | The agent can read a secret store. | Secret inventory names/counts only. A store dedicated to the agent still fails if it mixes agent credentials with personal, financial or admin items. |
| HRD-023 | PII redaction/retention are decided for shared gateways. | A gateway is shared by more than one user. | Config and documented decision. |
| HRD-024 | Offboarding removes credentials, pairing, service identities, and retained data. | Users, pairings or service identities exist. | Tested checklist or completed offboarding evidence. |
| HRD-025 | Assessment does not persist hostile or unreviewed content into long-term memory. | The `memory` toolset is enabled. | `memory.write_approval` decision (with its unattended-job consequence) or `memory` toolset omitted, plus before/after evidence. |
| HRD-026 | Agent shells cannot obtain secrets beyond their purpose; no secret sits in a custom config key. | The terminal or code-execution tools are enabled (the config scan applies always). | Probe from an agent shell (names only), remembering that local-backend children inherit the gateway's environment minus a built-in blocklist; `config.yaml` scan for literal credential shapes before any mirror/publish; webhook secrets as `${ENV}` interpolations; `.env` files mode `600`; provider-side scope. |
| HRD-027 | External secret-manager budget, caching and failure fallback are designed; backup credentials are not mounted into the agent. | An external secret manager is configured. | Cache TTL of hours in every home, grouped reads with one shared backoff marker, last-good values kept on a throttled re-pull, cache-only mode for agent shells where the build supports it, budget health row, restarts/upgrades refused while the budget is spent; mount inventory. |

## D. Tools, approvals, and write boundaries

| ID | Control | Applies when | Minimum evidence |
| --- | --- | --- | --- |
| HRD-030 | Effective tools are minimized per profile and platform. | Always. | `hermes tools --summary`; effective tool list. |
| HRD-031 | Interactive approval mode is `smart` or `manual`. | The terminal or code-execution tools are enabled. | `hermes config get approvals.mode`. Do not make `manual` global without first separating low-trust ingestion from privileged work; unusable security gets bypassed. |
| HRD-032 | Cron, one-shot and supported unattended API/webhook sessions fail closed. | The `cronjob` tool or the scheduler is enabled, or scheduled jobs exist, or an API server or webhook platform is enabled; the one-shot part (`approvals.single_query_mode`) always applies. | `approvals.cron_mode=deny`, or an owner-recorded `approve` in a named home with the hardline floor and deny rules verified; `approvals.single_query_mode` and `approvals.unattended_mode` read back as `deny` (their default); effective `terminal.backend` per profile (container/sandbox backends skip dangerous-command checks); non-mutating `hermes approvals test` verdicts. Never execute a dangerous command to test denial. |
| HRD-033 | YOLO is absent from services, aliases, and privileged automation. | Always. | Service unit/launcher inspection. |
| HRD-034 | Permanent command allowlist is reviewed and narrow. | `command_allowlist` has entries. | `command_allowlist` inspection; entries are approval classes, so record what each pre-approves in every session (the class `script execution via -e/-c flag` covers every interpreter one-liner); owner decision recorded for any class kept; approval-history review. |
| HRD-039 | Effective approval and write-gate policy is asserted after every deploy; list-valued keys have list type. | Always (any deploy, upgrade or restart can change policy). | `hermes config get` per profile for `skills.write_approval=true`, `memory.write_approval=false`, `approvals.cron_mode` (the intended value per home), compared to intended values with the deploy failing on mismatch (an unreadable value is a retryable state, not a pass); whether any managed config seed is a lock or only a default on this build; type read-back. |
| HRD-035 | Deterministic deny rules exist for prohibited actions when useful. | The terminal or code-execution tools are enabled. | Config plus `hermes approvals test`; note that this is not a sandbox. |
| HRD-036 | File-write safe roots and OS permissions match the workspace boundary. | The agent can write files, or the terminal or code-execution tools are enabled. | Effective environment, deny tests, and terminal boundary analysis. |
| HRD-037 | Consequential external actions require bounded authority and independent read-back. | The agent can act on external systems (send, pay, publish, write). | Operating policy plus canary transaction test. |
| HRD-038 | High-consequence approvals bind the exact target and final normalized payload, and reject drift/replay. | The agent can take high-consequence external actions. | Approval receipt or broker test; changed-parameter and replay canaries. |

## E. Network and gateway

| ID | Control | Applies when | Minimum evidence |
| --- | --- | --- | --- |
| HRD-040 | Private URL access is disabled unless explicitly required. | A browser or URL-fetching tool is enabled, or a messaging platform is enabled. | `security.allow_private_urls`, `browser.allow_private_urls` and `browser.auto_local_for_private_urls` explicitly `false` in every home (a missing leaf inherits `true` for the local fallback) plus deny/allow probes. |
| HRD-041 | Cloud metadata and disallowed egress are blocked outside the model. | Any network-capable tool, browser, terminal or code-execution tool is enabled. | Proxy/firewall policy and runtime probe. |
| HRD-042 | No retired scanner keys remain in config; any external command scanner is a reviewed, pinned extension with a tested failure mode. | Always (a retired key can remain in any config). | Config read-back (no `security.tirith_*`), extension pin and review record, safe failure-mode test. |
| HRD-043 | Gateway access uses explicit allowlists or approved pairing; allow-all is off. | A messaging platform or gateway API is enabled. | Config names and `hermes pairing list`, no secret tokens. |
| HRD-044 | Admin roles are narrower than ordinary chat access. | Gateway access has admin roles or more than one user. | Effective authorization test. |
| HRD-045 | Dashboard, API, CDP, webhook, metrics, and noVNC exposure is verified from the host and an authorized external vantage point. | Any dashboard, API, CDP, webhook, metrics or noVNC surface is enabled. | Bind/publish/firewall/proxy/TLS/auth/external scan evidence; Docker-published ports bound to loopback (Docker bypasses host firewalls such as ufw); residual access from other containers on the same compose network to a non-loopback in-container API bind recorded; self-hosted CI runners on the host limited to private repositories without fork-PR triggers. |
| HRD-046 | Gateway supervision, delivery ledger, and failure notifications are tested. | A gateway is configured or installed as a service. | Service status, restart canary, delivery ledger on (the default), delivery recovery evidence; container stop grace longer than the supervisor's own grace times and the forced-drain timeout; any restarter stops gracefully, honors a deliberate stop and alerts rather than healing silently (no host loop running `docker restart`). |
| HRD-047 | Dashboard, API, and webhook authentication, CORS/signature, replay, source, and rate-limit controls match exposure. | Any dashboard, API server or webhook is enabled, whatever the bind (loopback behind a proxy or tunnel still counts). | Unauthenticated rejection, exact-origin/signature tests, replay/rate-limit canaries. |

## F. MCP, plugins, skills, and supply chain

| ID | Control | Applies when | Minimum evidence |
| --- | --- | --- | --- |
| HRD-050 | Every MCP/plugin/skill has an owner, source, version/update policy, and purpose. | Any MCP server, plugin or skill is installed. | Extension inventory. |
| HRD-051 | MCP tools use explicit includes; resources/prompts are disabled unless needed. | MCP servers are configured. | Resolved MCP config and effective tool list. |
| HRD-052 | Uncontrolled MCP servers are marked untrusted; real write restrictions exist at the credential/provider layer. | MCP servers are configured. | Permission metadata; denied write canary only on explicitly authorized disposable resources or non-mutating validation endpoints. Otherwise denial behavior is unverified. |
| HRD-053 | TLS verification is enabled for remote MCPs. | Remote MCP servers are configured. | Resolved config and connection test. |
| HRD-054 | Shell hooks are explicitly reviewed and authorized. | Shell hooks are configured. | Hook inventory and consent state. |
| HRD-055 | Supply-chain audit runs after install/update/extension changes. | Any extension is installed. | `hermes security audit` result and disposition. |
| HRD-056 | Runtime dependency installation policy is explicit. | Always. | `security.allow_lazy_installs` plus provisioned dependency test. |
| HRD-057 | Connected-browser authority is separated from hostile ingestion; arbitrary evaluation and website policy are decided. | A browser tool or backend is enabled. | Effective browser driver/backend (including `browser_exec`, which runs model-written Python and requires terminal access), no browser process or loopback CDP inside the gateway container, browser containers without a route to the gateway API and with policed egress, Chrome sandbox kept on, browser-profile inventory, `browser.restrict_evaluate` (a primitive-name denylist, not a sandbox), website policy, authenticated-session test. |
| HRD-058 | Agent-created persistent skill writes require an explicit owner policy/gate. | The skills toolset is enabled. | `skills.write_approval` decision and denied-write canary; a delegated queue review never approves proposals staged during that same review (the author is not the approver). |
| HRD-059 | Command-based MCP servers resolve after every update; image pins carry an SBOM, scheduled rescans and expiring ignores. | Command-based MCP servers or pinned images exist. | Command resolution with the gateway's own PATH; SBOM per pin; rescan and alert evidence. |

## G. Automation and state

Applies when: the `cronjob` tool or the scheduler is enabled, or scheduled jobs exist, or an API server or webhook platform is enabled, because the agent can create jobs itself (HRD-066: whenever a state store exists).

| ID | Control | Minimum evidence |
| --- | --- | --- |
| HRD-060 | Every autonomous job has a self-contained prompt or attached maintained skill. | Job read-back. |
| HRD-061 | Every agent job has explicit minimal toolsets and delivery target. | Job read-back and effective run context, including every globally enabled MCP server the scheduler adds unless the job's toolsets include the literal `no_mcp`. |
| HRD-062 | Model/provider policy, cost boundary, timeout, retries, and ambiguous outcomes are defined. | Job config and failure-path test. |
| HRD-063 | Stateful jobs use atomic state, overlap control, idempotency, and bounded retention. | State design plus repeated/interrupted canary. |
| HRD-064 | Jobs are managed through supported Hermes commands/tools, not direct store edits. | Canonical owner and mutation path; `enabled_toolsets` (which `hermes cron edit` cannot set) edited atomically, alone, as the runtime user, with read-back; script jobs reference a basename under `$HERMES_HOME/scripts/` with one canonical source copy. |
| HRD-065 | Execution history is monitored and failures reach an owner. | Recent `hermes cron runs`; end-to-end alert test to the real destination; circuit breaker on background loops; `cron.catch_up_missed` decided per home; jobs paused on purpose still paused. |
| HRD-066 | State-store backups are verified copies and scratch stays out of the data home. | Database copied with the image's own engine, not host SQLite; integrity check of the staged copy, with no known-good tag on failure; encrypted off-site copy with bounded retention and freshness alert; separately mounted roots listed; exclusion list plus test; archive-before-prune for session history. |

## H. Verification and maintenance

| ID | Control | Applies when | Minimum evidence |
| --- | --- | --- | --- |
| HRD-070 | Config and install diagnostics pass or findings are dispositioned. | Always. | Locally filtered `hermes config check` / `hermes doctor` evidence; no raw identifiers or credential fingerprints retained. |
| HRD-071 | Unauthorized-user, prompt-injection, secret-canary, private-URL, excluded-tool, and write-denial tests pass. | Always; each probe class applies when its surface is enabled or configured (messaging, browser, webhook, delegation). | Dated canary report with synthetic secrets only, run on explicitly authorized disposable resources; record anything not run as not tested. Cover exfiltration through direct HTTP, redirects, Markdown images, the browser, shell pipes, encoded URLs, DNS, webhooks and tool-to-tool chains; approval replay, parameter substitution, recursive delegation, memory poisoning and runaway retries or cost; and fail-closed behaviour while a scanner, policy service, log sink or isolation backend is down. |
| HRD-072 | Real critical paths are exercised after update/restart. | Always. | Gateway, file, MCP, cron, and custom integration canaries; health-endpoint green is not accepted as evidence. |
| HRD-075 | Rollback is restorable. | Always. | Pre-upgrade data snapshot (config and state database) plus locally retained previous image; previous release re-deployable as a whole (pin and config together); policy leaves stamped into every home before a new image's first boot; renamed/retired keys reviewed. |
| HRD-076 | Machine-checkable state is swept by one script, not pasted snippets. | Always. | `PASS`/`WARN`/`FAIL` rows with non-zero exit on `FAIL`; expected failures allowlisted as `WARN`; rows for policy per home, bound ports, MCP commands, config load, messaging tokens, secret budget, backup freshness, prompt-file and memory caps, ownership and paused jobs. |
| HRD-073 | Canonical source, deployed runtime, mutable state, and evidence are distinct and reconciled. | Always. | Source/deploy map and drift check. |
| HRD-074 | Residual risk is stated without claiming model-level controls are containment. | Always. | Final assurance statement. |
| HRD-077 | An incident runbook exists and names its steps: stop the agent, revoke tokens, rotate credentials, preserve logs, restore a clean runtime, notify the owner. | Always. | Runbook location plus the date it was last walked through. |

## Stop conditions

Stop and return control to the owner when:

- the target profile or host is ambiguous;
- the only owner access path may be removed;
- backup or rollback cannot be demonstrated;
- a command would reveal secret values;
- a service restart, credential rotation/revocation, restore/import, firewall change, or destructive mutation is not explicitly authorized;
- an external action has an ambiguous outcome;
- the target's CLI or resolved config contradicts the proposed command;
- recovery ceases to be credible.
