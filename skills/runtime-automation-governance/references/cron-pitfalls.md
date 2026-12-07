# Cron pitfalls — failure, symptom, fix

Operational practice for recent Hermes builds, stated as the scheduler code behaves. Defaults move between releases; check the scheduler source or CLI help on your build before relying on one.

| Pitfall | Symptom | Fix |
|---|---|---|
| Interval measured from previous finish | `every 1m` watchdog fires every ~1–2 min, drifts | Use wall-clock cron (`* * * * *`); verify spacing of two natural runs |
| `once` + repeat count | Job fires once and completes | Use an interval schedule with a repeat count; check `next_run_at` advances |
| Missed-run catch-up (`cron.catch_up_missed`, default true) | Burst of runs after downtime or upgrade | Set it false where bursts are harmful (this install: false everywhere); sparse named-profile configs inherit upstream defaults for missing keys, so set it per profile and assert it on deploy |
| Unpinned model | Cron spend or behaviour changes after a chat-model switch | Set `cron.model` / `cron.model_provider`, or pin per job |
| Completed one-shot sweep (seven-day retention) | Registry or audit shows a "missing" job | Treat the sweep as normal lifecycle; regenerate registries from the live store |
| Global MCP added to jobs (`no_mcp` sentinel) | Cron job calls a write-capable MCP tool it was never given | Add `no_mcp`; verify resolved tool names |
| Toolsets not settable by `cron edit` (build used here) | Edit ignores or lacks a toolset flag | Use the agent tool's update path, or the single-field atomic edit in SKILL.md step 6 |
| Dangerous command in cron (`approvals.cron_mode: deny`) | Run ends blocked / `pending_approval` | Report as policy blocker; split compound commands; never wait for an approver |
| Approval-gated memory/skill writes in cron | Writes staged forever; job "succeeds" but nothing persists | Keep memory writes ungated and omit the `memory` toolset where writes are forbidden; review the staged skill queue on a schedule |
| Script given as an absolute path or outside the scripts directory | Job rejected or script not found | `script:` is a basename resolved under `$HERMES_HOME/scripts/`; ship a real file there through the apply step |
| Script-only (`no_agent`) failure labelled as provider failure | Alert blames the model provider for a script timeout | Check `no_agent` first; read the saved script output before touching provider routing. In the classifier, branch on `no_agent` before provider keyword checks: a token such as `timeout=360s` in script output must stay a script failure; pin that with a regression test |
| MCP stdio self-check fails while in-process evaluation passes | Script's own gate is green, its MCP self-check red | An MCP stdio child inherits a small safe environment, not the parent's; forward only the named non-secret keys it needs, never the full environment, and reproduce the exact child call before changing thresholds |
| Scheduler timezone with daylight saving | A "daily 08:00 UTC" job drifts an hour twice a year | Without a per-job timezone: schedule two local-hour ticks (for a UTC+1/+2 zone, `0 9,10 * * *`), gate on the UTC hour, dedupe per day; test winter, summer and both transition dates; never change the global timezone for one job |
| Parallel exact-file removals | A deletion guard (if your setup has one) denies the batch | Remove one literal path per command, sequentially; if denied, stop the batch and record what remains |
| Secrets in script env | Script cannot see provider keys | Cron script env is sanitized; pass only what the script needs through its own secret path |
| Zero-content agent turns | Cost from frequent polls that find nothing | Monitor mode (`monitor_script`, hash-suppressed) or the `wakeAgent: false` gate, or `no_agent` script-only jobs |
| Overlapping runs | Two runs of the same job mutate shared state | Hold a non-blocking lock in the script; skip with `WARN` when held |
| Silent loop death | Background sync stops for hours, nobody notices | Consecutive-failure counter + page after N; check the page actually lands |
| Supervisor "down" treated as a lock | A watchdog revives the writer mid-maintenance | Hold every restart source, wait for graceful exit, re-prove quiescence just before apply; release the hold and verify exactly one owner afterwards |
| Stored job treated as reboot persistence | Jobs never fire after a host restart | Verify the supervisor that starts the scheduler, not the job file |
| Alert target broken | Delivery log shows "chat not found" or no home channel | End-to-end alert test after every channel/token/profile change |
| Gateway crash in a multiplexed install | Every profile's jobs stop together | Watch the default gateway's memory and PID headroom; alert on it, not per profile |

## Monitor-mode pattern

Before adding a reactor daemon, cursor database or poller:

1. write a deterministic `monitor_script` that projects only decision-relevant state (status, current run, bounded failure state) — no timestamps, heartbeats or comments: the scheduler hashes the **exact** output bytes, so unstable output wakes the agent every tick;
2. unchanged output suppresses the agent run and delivery; a changed output injects a bounded diff into the prompt; a script failure is an error, never a change, and leaves the stored hash alone;
3. include a coarse liveness bucket if periodic reasoning is still wanted;
4. fail closed (wake and alert) when an expected input is missing or ambiguous;
5. prove the cycle: baseline → unchanged (no model turn) → relevant change (model turn).

When a script decides on its own whether to wake the agent, the lighter gate is `{"wakeAgent": false}` on its last stdout line.

Monitor mode in front of a confirmed-delivery relay:

- Seed the baseline through the scheduler's own monitor check, not by hashing raw stdout: the runner strips and redacts output before hashing, so a trailing newline alone can cause a first unwanted wake. Re-read the job after committing the hash.
- The hash is committed before the model runs, so a failed model run can consume a change. Where retry matters, keep the existing pending spool and consumer acknowledgement; add a retry generation to the projection while an item stays unconfirmed, and freeze it after confirmation so the acknowledgement itself does not wake the agent.
- Pass retry markers through the real normalizer and redactor: numeric markers can collapse under masking; use a non-secret alphabetic one and prove distinct outputs.
- Failed, unavailable or partial source evidence is unknown, never an empty "no change".
- Test through the installed script without the delivery path: no change returns silence, and a healthy source heartbeat is checked too, so a repeated broken-source fallback is not read as a live success.

## Once-per-event watchers

- Look at persisted repeat counters before blaming the scheduler or transport.
- Migrate already-emitted legacy entries without replaying them; keep seen ids across temporary search omissions or mailbox moves.
- Bound the seen history only against a proven replay horizon; arbitrary eviction turns old events into new ones.
- Test first emission, unchanged replay, a genuinely new event, legacy state, and render or state-write failure against isolated state, then healthy silence against the real read-only provider.
- Writing state before stdout prevents script replay but cannot prove downstream receipt; do not claim end-to-end exactly-once.

## Bounded condition-only checks

For a finite, commissioned check ("alert if this file is older than N hours, for the next two weeks"):

- prefer absolute-time native one-shots with one repeat and `no_agent`; print only the authorized alert text and nothing when healthy;
- route the job's own engine errors locally where the build supports it, so they do not become extra notifications;
- classify not-found, auth, transport and malformed metadata separately; test the exact age boundary; use the file's modified time, never the observation time;
- reserve a durable per-check claim before printing the alert, keep it across restart and pause, and never retry an uncertain send;
- verify fixture silence, stale and missing cases, read-error silence and replay suppression without consuming a future check or sending a real message.

## Temporary verification helpers

Run and remove ad-hoc verifier scripts in separate commands. Remove one literal path per command (no wildcards, recursion, substitution or chaining) and verify absence. Do not generalize this to arbitrary temp-directory deletion.
