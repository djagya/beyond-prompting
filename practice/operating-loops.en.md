# Operating Loops: From Delegation to Delivery

**Practice notes from repeated use, not a guarantee of how any platform behaves.**

These contracts go with [weekly learning extraction](weekly-learning-extraction.en.md). Put them in whatever already owns the workflow. Do not add another [controller](glossary.en.md#controller) or a permanent instruction layer for them.

## 1. Give one owner a coherent result

By default the controller does the work itself. Delegate only when a branch of the work is bounded, independent and checkable, and worth the cost of coordinating it (see [Single Agent by Default](../readings/single-agent-by-default.en.md)). Then give one capable worker the whole result, including building it and checking it. The controller keeps four things: architecture, shared state, live authority over outside systems, and final acceptance of the integrated result. Add a second reviewer only when the review tests a different, material way to fail, brings specialist skill, or is justified as independent. Do not add a generic reviewer after every task.

A useful task contract:

```text
Outcome and requested form:
Existing source/owner and fixed constraints:
Authorized targets/actions; forbidden targets/actions:
Known material edge cases:
Capabilities required and available:
Acceptance evidence and explicitly untested layers:
Recovery boundary:
Handoff artifact, next owner and next action:
```

State the invariants and the known edge cases. Do not dictate every keystroke to a strong worker. Keep each task small enough to verify as a whole, but do not split work only to create more handoffs. Do not name particular models. Pick the cheapest route that reliably meets the risk and the reasoning the task needs. Cheap scheduling does not mean cheap architectural judgment.

## 2. Check the critical capability before dispatch

Match the task to the real limits: network, storage, tools, authentication, runtime and output. Do not match it to a role label. Before you commission a large collection or integration, run a safe probe of the critical path.

Probe for usefulness and real input shapes too, before you harden anything. Review rounds bound the number of fixes, not their value. Before round one of a build:

- run a newcomer trial on a stub or demo with real inputs that a user can actually obtain;
- for every input, say how a user other than the owner gets it, or that they cannot;
- list each open design decision as decided by the owner or defaulted, and put the defaulted ones to the owner;
- probe each read shape on the live system, and print values on several real rows, not only key names. Then make the fakes reproduce those shapes.

Before the final rounds, ask whether each part is worth its lines to a user, not only whether it is correct. One open-source tool went through 21 build and review rounds before anyone asked. A newcomer trial then found that its core already existed elsewhere, that the part nobody else offered was small, that an audit could not fire on the default input format, and that nobody but the owner could feed it data. The one design decision about data readers had been defaulted without asking the owner, and that default removed the piece that made the tool usable. In another project, ten review rounds passed an import that stopped itself on its first live trial, because the fake service never produced two answer shapes the real one does. Reviewers cannot find what the fake never does.

If a worker has no authenticated access, the authorized controller keeps that action and passes the worker a bounded result without secrets. Never hand over credentials or widen permissions for convenience. Keep each credential tied to its origin and pass it only through the native secret mechanism. Before you declare a blocker, look at the approved APIs and helpers you already have, at account access, and at routes that worked before. Keep the security boundaries. One failed browser or RPC path does not prove the outcome is impossible. Likewise, a signed-out browser does not prove an API route is unavailable, and a configured credential does not prove access works.

Error text is part of the agent's interface, because the agent acts on the words it is given. Once a gate refusal was labelled as a permission popup. The agent retried for many hours and moved to new session names to get around it. Make every message name the real cause, the next action and when to stop. In the skill that consumes the message, escalate after two identical failures and keep one session name per task.

## 3. Continue until the authorized boundary

Whoever owns the process keeps going while a next step is ready and inside the scope. Do not stop after one step just because that is all the wake-up asked for. Stop when:

- the requested outcome is verified and delivered;
- a real blocker needs a named decision or a missing capability;
- external work you commissioned is still pending;
- the runtime budget is used up and a durable checkpoint is saved.

A checkpoint names the current state, the exact candidate, the next owner and action, and the authority boundary. Write it only to a place the mandate allows. For read-only work, put findings and source locators in your reply instead of writing into the target. Never put private evidence in a public checkout. When evidence is partial or truncated, record the denominator (the total there was to cover), what was covered, and how to get the rest. A notification is a wake-up signal, not the current truth: check the authoritative target once, discard events that are already superseded, and do not replay mutations that completed. Use the system's own job, service and recovery mechanisms before adding another watcher. Do not busy-poll CI or child workers.

Finishing the implementation phase is not release acceptance. When CI belongs to the controller, hand over the durable candidate and your own checks. When the worker's own completion contract requires CI, keep that gate until evidence for the exact candidate arrives. A test receipt for a different revision does not clear the release barrier.

## 4. Propagate corrections to every active owner

A user correction may affect configuration, task bodies, profile descriptions, controller prompts, skills and project current-state records. Find every active place it touches, replace the requirement it supersedes, and check that they agree. The source, the deployed copy and the loaded process are separate layers of evidence.

Do not rewrite historical evidence into current instructions, and do not let a historical summary compete with a later user correction. Sort paused and retired items separately: a correction does not authorize reactivating them. Keep one canonical current value per owner. Change a private identity only through its own approval path.

When an operator or coding agent changes something the runtime agent tracks, tell the runtime agent with a labelled note through a channel it authenticates, instead of editing its records. For example, send `Operator note:` in an authenticated API session, with a one-shot run as the fallback. Ask it to verify each item before closing its own tasks, and to reply with what it closed and what it kept.

## 5. Accept the user's job in the requested form

A request for a document is not permission to modify the website. A visual timeline is not met by a wall of prose. A layout must show that things fit in space, not only that they are wired together. A dashboard that shows zero failures means nothing if the pipeline that feeds it is idle. For access routes, run an actual safe probe. For answers about time, give dated evidence.

Define acceptance by three separate questions. Are the facts correct? Can the user do what they meant to do? Does the form keep what they asked for? For metrics, show the measurements that are unavailable, and show the denominators. Do not turn missing observations into zeros. Record which checks you did not run.

## 6. Keep evidence and delivery connected

A handoff names the source and version or the retrieval date, the scope tested, where the artifact is, what is uncertain, and who owns what remains. The controller verifies the claims that matter and returns the useful synthesis to the request that started the work. A task-status notification is not the result that was promised.

A status report is a list of claims. Give each line its source, when you read it, whether the figure was measured or estimated, and the last step the item reached: decided, built, merged, deployed or effective. A merge is not a deployment, and a deployment is not a setting that takes effect. Before you send the report, re-check every line fresh against the record, not against your earlier summary. When the report drives a decision, have a second reader do the check.

In one case a controller answered "what is left" after 38 tool calls. Asked to re-verify, it answered again after 27 more and corrected nine lines. The model, session, tools and data were the same; only the claim-by-claim check was new. The first answer had said nothing merged that day was live when four releases were, with no read-back on the host. It had called an estimated upper bound "measured" and conditional gains "settled", given a registry's state as the live state, and typed a time anchor from memory that was 20 minutes off. The lines had come from a compaction summary, decision texts and task titles, not from reading the record line by line. One wrong line went into a running builder's brief and cost three commits before the re-check. Older cases are the same shape: a rebuilt subsystem sat on a branch with 36 commits until the owner asked why the old problem persisted.

A handoff is a status report that outlives the session. Build it from the record and audit it against the record: see [Operating Hermes with a Coding Agent §15](../hermes/coding-agent-operator.en.md#15-hand-work-over-in-one-file).

An ambiguous outcome is unknown, not failed. Suppose a non-idempotent action (send, payment, publication, import, resource creation) timed out or lost its response. First look at the exact target, the provider receipt or the log. Repeat the action only when you have proof it was not applied, or when you use a documented idempotency key. Otherwise report a blocker with the evidence you collected.

Do not repeat an unsafe action just to get fresher evidence. Reuse valid evidence for an unchanged exact candidate. Refresh facts that can change when the next decision depends on them. A request to prove a patch does not imply a deployment, purchase, send or negative write test.

## 7. Make failures legible and gates falsifiable

For every component that manages itself (browser slots, background loops, sync jobs), sort each failure state into one of two classes:

- **auto-recover**: transient infrastructure trouble such as a lost supervisor, a restart or a hang. Recover after a short grace window.
- **needs-human**: auth, policy, credentials, conflicting edits, corrupt state.

Whatever its class, page a person when a failure stays stuck past a bound (about 30 minutes). Keep failure history outside the component that fails: container logs vanish when the container is recreated, and the next investigation needs the timestamps.

An expected, allowlisted failure prints `WARN` and exits 0. A red signal that people usually ignore teaches everyone to ignore exit codes. Background loops need a circuit breaker: after N consecutive failures they page instead of failing silently. A heartbeat must prove the work, not the loop: it reports the last successful unit of work. An acknowledgement must either expire or name an owner with a fix, and it covers only the failure it was given for, not later, different ones. The procedure and the alert-path test are in [Runtime Automation Governance §7 and §8](../skills/runtime-automation-governance/SKILL.md#7-give-every-background-loop-a-circuit-breaker).

The second time the same class of finding comes back, stop fixing case by case. Each fix that adds a retry for one failure shape leaves the next shape still raising alarms. Build one mechanism instead, or one whole-input test that also injects failed, slow and timed-out calls, and let that test hold the class.

Every verification [gate](glossary.en.md#gate) needs a negative control: run it once on a known-bad input and watch it fail. A gate that has never failed is unproven. One gate reported PASS for months because its script exited 0 before it reached the check.

## Compact continuation check

```text
What is current, and what evidence ties it to this candidate?
What ready step remains inside the mandate?
Can I do it safely now, or is outside work really pending?
If I stop: which owner and action reopens progress?
Has the requested artifact, and the result the decision needs, reached the user?
```

Test these in your own environment, starting with one recurring workflow. Keep a new rule only when it measurably improves reliability, user intervention, latency or cost.
