# Efficient Controllers: Events, State and Prompt Cache

A method for cutting needless model work without cutting a [controller's](glossary.en.md#controller) responsibility for the outcome it was given.

**Independent practice notes, not official Hermes documentation or a verified deployment recipe.** The design and the acceptance scenarios below are a proposed engineering contract. They show no measured savings, and they do not authorize changing a running system.

## 1. Preserve the job before optimizing its cost

A controller may own an outcome. Then it does more than process task-status notifications. It must notice stalled progress, incomplete acceptance and work that no longer serves the agreed goal. If you replace it with a handler for status changes, inference gets cheaper, but that responsibility quietly disappears.

Separate three kinds of work:

- **Event response:** a worker finishes, a requirement changes, an expected check completes or a specific deadline arrives.
- **Semantic review:** judge whether an active project is making useful progress, including problems that produce no formal event.
- **Useful execution:** carry an available integration or acceptance action to a point where it can be verified.

An illustrative policy: start processing material events within five minutes, and detect stagnation that gives no signal within an hour. The owner chooses these targets. They are not universal defaults or platform guarantees. Count overload, source failures, scheduling delay and a controller that is busy with its own useful run as degradation, and keep them in the measurements. Integration may legitimately take longer than the event-response target.

Useful work should end at a logical boundary. Waiting for a worker, CI, access or a human decision should usually happen outside a model run. A small fixed call budget is not a substitute for this rule. Keep a separate runaway safeguard.

## 2. Cache is not controller memory

Provider prompt caching reuses computation for repeated input that qualifies. It does not decide which project facts are current, and it keeps no durable record of handled events.

Keep these four apart:

- **Authoritative sources:** accepted requirements, native task state, exact candidate identities and evidence.
- **Compact decision state:** the current reading of the situation, the pending work, and the references needed for the next decision.
- **Conversation history:** a record of earlier exchanges, including explanations that may no longer be current.
- **Provider cache:** an optimization of speed and cost. What it covers and how it is billed depends on the provider.

Summed input tokens count the repeated context of each successive call. They do not measure one history that keeps growing. Measure total input, cache-read input, uncached input, cache write and output separately. A high cache-hit ratio does not show that a run was worthwhile, and neither does a silent final response. Subscription quota use is a separate question.

Keep stable instructions and tool definitions deterministic within one configuration version. Where the platform allows it, put changing observations after the stable material. Check where the platform really assembles the per-run material. If injected observations come before the job text inside a volatile instruction, then standing rules written into the job text are volatile too. Cacheable standing material belongs in the platform's stable prefix facility. Do not keep obsolete instructions just to preserve cache hits. Do not change past messages in the middle of a run. Do not send keep-warm requests unless you have shown a need.

## 3. Put a cheap gate before inference

The simplest design is often an existing scheduler, a cheap observation step and one controller run only when a decision is due:

1. Read explicitly allowed sources.
2. Look for a material change, a wait check that is due, a semantic-review deadline or a permitted recovery attempt.
3. If none applies, exit before inference.
4. Otherwise give one controller the wake reason, the compact state and the relevant changes.
5. Take a bounded action or record an explicit wait.
6. Save the source revision you considered and the result of the decision.

A frequent scheduler tick does not have to mean frequent inference. A model reply that says "nothing changed" has already paid the model cost.

Before you add a daemon, a scheduler or a cursor database, prefer the native claims, execution history, monitor suppression and incident handling. Inspect what these facilities exactly do. Do not treat them as proof of an application-level delivery protocol.

For Hermes, read the current [Scheduled Tasks documentation](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron/). Fresh scheduled sessions, available monitor features, continuity injection and durable per-job facilities depend on the target build. Confirm the installed interface and source before you rely on behaviour that depends on the version. No command in this guide installs or changes them.

### Material signals, not directory churn

For each source, define an entry in a source manifest: a locator, the authoritative owner, the rule for what counts as a material revision, the read capability and what happens on failure.

Include only what the delegated outcome needs:

- active requirements and accepted corrections;
- relevant task ownership, dependencies, handoffs and terminal outcomes;
- selected acceptance records and exact candidate or artifact identities;
- specific external operations you are already waiting for;
- named wait deadlines and resumption conditions.

Do not let heartbeats, read timestamps, incidental logs and the controller's own administrative updates count as wake reasons on their own. But do not exclude a changed requirement or a substantive handoff just because the task status did not change. Hashing every comment is noisy. Ignoring all comment content can miss authoritative changes. Pick the sources that actually carry requirements.

An unavailable source is unknown or an error, not unchanged. Hold the action that depends on it. Do not automatically freeze unrelated authorized work. Show each source's availability as a stable part of the gate output, one that changes only when availability changes. Then one dead source neither floods the model with repeated wakes nor silently freezes every independent stream. Retry or escalate through a bounded path that already exists in operations, not through a flood of model calls.

### Separate event and review clocks

Coalesce the events that pile up for the same project. Keep arrivals that come during an active run, and do not start a second writer beside it.

A semantic-review deadline is separate from event polling. A small event pass must not postpone it, unless that pass did the review. When you set the deadline, leave time for queueing and analysis. Check the natural scheduler cadence. An interval setting alone does not prove wall-clock timing.

A finite mandate that is complete should not restart because a timer expired. A known human hold does not justify asking the same question again and again. Explicit ongoing maintenance duties keep their own conditions.

## 4. Keep a small current-state contract

The compact state is an index of the current decision. It is not a second source of truth and not a prose archive.

Useful fields include:

- format version and controller identity;
- mandate revision and references to the authoritative sources;
- explicit mode: active, waiting or finite-complete;
- the last source revisions considered;
- accepted results, with exact evidence references;
- active owners and dependencies;
- named waits: their targets, next checks and resumption conditions;
- pending wake or recovery ticket;
- last completed semantic review;
- the next permitted action, or the exact reason there is none.

Reuse an existing durable per-job facility where its behaviour fits. Keep evidence payloads elsewhere. Moving a large previous report into a scratchpad that is injected automatically on every run is not an optimization.

An atomic write to one record prevents mixed fields. It does not give you compare-and-set, fencing or exclusive ownership. Before you depend on it, prove the actual single-writer path, including recovery and late processes. If the facility you have cannot give a property you need, choose a supported alternative, or explicitly commission a narrow change to the platform.

State that is missing, corrupt, incompatible or silently dropped must be rebuilt from authoritative sources before any later change that depends on it. It is not evidence that the project is empty or done. Rebuild terminal modes from authoritative records, such as an acceptance receipt or a mandate revision, never from the absence of state. If you cannot determine the mode, treat it as unknown: do not revive finished work, do not re-ask a known human hold, and escalate once.

A previous run's answer may help continuity, but it is not a current-state record. Remove that input only after you have shown that the replacement gives equivalent continuity and recovery.

## 5. Observed does not mean handled

A monitor can remember a changed payload before the model has processed it successfully. That may be a deliberate platform policy to avoid endless re-alerts. It does not mean the controller has made its business decision.

Distinguish:

- **Observed revision:** what the cheap checker saw.
- **Pending ticket:** what still needs a decision or reconciliation.
- **Handled revision:** the specific snapshot for which a durable decision exists.

A required protocol:

1. Capture the source revision and the wake reason, without marking them handled.
2. Let the native observation bookkeeping move forward, without clearing the application's pending work.
3. Process the captured revision under valid ownership and authority.
4. After a durable result, acknowledge that revision. An explicit, justified wait counts as a result. It does not have to mean the project is complete.
5. Keep later arrivals pending. Do not acknowledge a future snapshot you have not captured.
6. If processing fails before acknowledgment, keep the work pending and allow a bounded retry when it is eligible. An unchanged monitor hash must not suppress recovery forever.
7. Before you repeat an ambiguous external action, reconcile its exact target and any existing receipt. A missing acknowledgment does not prove the action did not happen. Before you issue a non-idempotent effect, record its intended target and an idempotency key. Then a successor can reconcile an effect whose identifier could not be known in advance.

Retry eligibility, deadlines and limits must be durable and part of the execution lifecycle. Do not change an attempt number on every idle tick just to force a new hash. Pending work must survive a crash before the model's first write. There are two candidate ways to do this. One derives pending work by comparing the observed source revisions with the handled checkpoint. The other uses a compatible delivery journal, owned by the observer and saved before the native observation commits. A lost or corrupt delivery journal must not count as handled: rebuild pending work from the authoritative sources and the checkpoint. Base retry eligibility on lifecycle events, such as a failed execution, that change once per failure and never once per idle tick. Where this is physically stored is still something you must prove. It is no reason to invent another storage service. A pending/handled protocol needs proof under crashes, concurrency and recovery. Naming these fields is not that proof.

Acknowledgments, review timestamps and intent writes must not create new wake events. Checkpoint content belongs in the decision context, not in the wake fingerprint. If the native monitor hashes the whole gate output, do not write a controller-written checkpoint revision into that output. Keep state-read failures distinguishable through stable health classes instead. Prove both paths on the target build: the wake, and the absence of an extra wake.

## 6. Bound runs by progress, not arbitrary smallness

Normal stopping points include a verified completed action, a worker handoff, an external wait, a real gate on authority or capability, and a used-up permitted recovery path.

A controller may continue a related useful integration without restarting, instead of stopping only to meet a tiny budget. A long run is a diagnostic signal, not proof of waste.

A runaway safeguard should notice repeated actions against unchanged inputs and targets with no new demonstrated progress. Keep a platform-level call budget as a high, last-resort ceiling, not as a normal boundary for a pass. Detect loops with progress signatures recorded in the controller's own state. New source evidence invalidates the prior decision it concerns, not every safety limit.

Before you repeat a verification suite, find out what invalidated the old evidence, and whether its candidate and environment still match. An administrative "unverified" label alone does not prove the code changed. Investigate a reproducible mismatch between evidence and feedback at its owner. Do not silently disable verification gates.

## 7. Define proof before rollout

These are acceptance obligations, not reported test results:

- Unchanged observations suppress inference until a real deadline.
- Heartbeats do not wake the model. A changed handoff or requirement at the same task status does.
- A specific external check can wake the waiting controller without a change on the task board.
- Source failures stay visible without causing endless inference.
- A crash after the observation commit but before the model finishes leaves pending work that can be recovered.
- A crash after an external effect but before acknowledgment does not duplicate that effect.
- Arrivals during processing survive the acknowledgment of the earlier snapshot.
- Coalescing and recovery keep one active writer, and protect against late stale writers.
- Missing or invalid compact state cannot unlock actions that depend on it.
- Restarts, clock boundaries and queues do not hide overdue reviews.
- A constant stream of real events cannot starve semantic review forever.
- Completed work and known human holds do not turn into automatic new work.
- Unchanged, compatible evidence is not re-created only for an administrative marker.

First use synthetic fixtures and saved observations. Include a deliberately broken ordering as a negative control. Then compare a read-only shadow gate with events that people classified as material by hand. A shadow gate must not become a second controller with write authority.

A live pilot needs an explicit mutation mandate, one chosen controller, source coverage, a preserved rollback, and an observed cycle from no change to a real change. Watch natural fires and actual continuation, not only a successful configuration write. Roll out further only after acceptance.

Measure wake reasons, useful actions, avoidable repeats, the time per event from material change to detection and to the start of processing, pending-event age, review age, the time until blocked dependent actions are actually unblocked, recovery outcomes, and tokens by category. Do not predict a percentage of savings from an earlier high-volume window unless project activity is comparable and you have a classified baseline.

Measure the waste before you optimize it. Sample what the run actually spent: draw a few hundred wakes at random, mark each as needing action or not, name the class of every no-action wake, and fix the largest class first. Read what each wake costs as well as how many there are. In one measured week the first idea was to quiet background wakes. A random sample of 200 found that 98 of 100 hand-backs and 62 of 100 notifications needed the session, and the one class over 10% (routine monitor lines, 23% of notifications) already had an owner. What made wakes dear was the context each one re-read, a median of about 300k tokens, not their number. A rule against large file reads would have reached about 1.6% of spend: results over 40k characters were 8% of the context cost, and the rest was spread over every result size. Both ideas were dropped. Where measurement did find waste, it was in controllers that woke the model on a timer: 89 to 94% of about 1,700 weekly ticks ended silent. A script check before inference then made 173 of the first 190 passes need no model session. The new hourly auditor took 44% of the calls until it moved to every sixth hour, so a watcher needs its own budget. Give a trial enough time too: a one-day reading called a cache change neutral, and a review of 192 subagent runs then found a net loss of about 6%.

Use null with a reason when authoritative event timestamps are not available. Report arrivals during a busy run separately. Intervals between starts cannot stand in for event latency or unblock latency. Do not claim latency targets were preserved when the measurements needed to show it are missing.

## 8. Rollback and evidence boundaries

Before a pilot, preserve the prior behavioural configuration, the exact executable source and a compatible state. Do not overwrite newer scheduler bookkeeping with an old snapshot of the whole file.

Quiesce or fence the active owner. Keep the handles of pending external effects. Reconcile the real outcomes. Restore a compatible configuration and state. Decide explicitly what happens to the new compact state: archive it out of band and remove it, or keep it with a translation the restored controller understands. Convert work that is still pending into an input the restored configuration will actually see. Going back to an old monitor with an incompatible hash or checkpoint can swallow work instead of recovering it.

Keep the canonical source, the deployed runtime, mutable state and proof artifacts apart. Do not present a local candidate as a live deployment, or a simulation as runtime acceptance.

This method comes from the same practice as [Operating Loops](operating-loops.en.md) and [Runtime Automation Governance](../skills/runtime-automation-governance/SKILL.md). It adds no authority beyond the owner's explicit mandate.
