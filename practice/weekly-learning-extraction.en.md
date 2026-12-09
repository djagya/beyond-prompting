# Weekly Learning Extraction

**Independent field guide; not official Hermes or Nous Research documentation.**

A persistent assistant piles up successful work, corrections, failed attempts and unfinished handoffs. A weekly review can turn that record into reusable improvements. The useful output is not a diary of finished tasks. It is a small set of lessons, checked against the procedures and executable surfaces that shape the next run.

## Start with this request

```text
Review our sessions with activity during the last seven days, including
sessions that started earlier and continued within the window.

Extract general, valuable lessons from repeated corrections, failures,
successes and avoidable user intervention. Be initiative-driven, but do
not modify anything: no memory, skills, files, jobs, tasks or settings.

Use primary messages and adjacent responses. Distinguish my decisions
from your proposals and generated notifications. Collapse copies only
when transport identity or lineage proves replay; identical text or
timestamps are not enough. Keep identical human corrections that were
sent independently. Apply the window to message timestamps, not session
creation. A user-role record does not prove human authorship.
State unresolved provenance, the exact window, coverage and limitations.

For each important lesson, provide:
- the observed pattern and supporting source locators;
- the reusable principle, with its applicability and exceptions;
- whether it is already covered by an existing rule;
- the smallest useful improvement and how we could verify it.

Keep private incident evidence out of anything intended for sharing.
Do not turn every observation into a new rule or task.
```

The tools may still create caches, even in a read-only review. Tell these side effects apart from deliberate changes to the user's operating state. Do not promise that the tooling writes no bytes at all.

## Review activity, not just session creation dates

Fix the time window and the timezone before you select anything. Include old sessions that contain new messages in that window. Always tell human authorship apart from the record's role. Where the transport cannot establish authorship, report the uncertainty. Separate substantive human messages from scheduled reports, task notifications and transport metadata.

Search results and the first and last messages of a session help you find a conversation. They do not prove a decision. Before you say the user accepted, corrected or finished something, read the original message and the exchange around it.

When you make numerical claims, count the coverage with a program. If the session backend does not expose the activity range you need, say so. Do not present a partial search as a complete census of the week.

## Extract patterns without inventing consensus

Useful questions include:

- Which correction did the user have to repeat?
- Did a working implementation fail at integration or delivery?
- Was an access blocker declared before an existing route was checked?
- Did the delivered format differ from the requested artifact?
- Did a benchmark prove less than the final claim suggested?
- Which successful method deserves reuse?
- Which accepted user choice closed an obsolete subgoal?

One severe failure can justify a lesson. A repeated pattern makes it stronger. Record the observation, the inference and the proposal separately. Do not reinterpret a user's stated emotion or goal just to make the analysis more interesting.

## Audit the owners before proposing edits

After the review, use a separate request:

```text
Inspect the related skills and executable surfaces read-only.
For each lesson, distinguish:
1. a missing rule;
2. an existing adequate rule that was not applied;
3. conflicting current instructions;
4. a routing, capability, code or configuration defect;
5. a historical issue that has already been fixed.

Propose a minimal ordered plan with exact targets, dependencies,
acceptance tests, rollback and remaining uncertainties. Do not apply it.
Use bounded subagents only for independently verifiable lanes.
```

The surface at fault might be a skill, a profile boundary, a task specification, a controller prompt, a helper implementation, a project acceptance contract, or a mismatch between source and deployment. A skill edit cannot repair every kind of defect.

Prefer the owners that already exist. Do not add a new universal workflow, watcher or supervisor when a local correction is enough. Treat reports from child agents as leads. The controller checks every consequential finding against current primary sources.

## Apply only after an implementation mandate

An approval such as "implement the reviewed plan" can delegate reversible work inside the scope. It does not authorize unrelated publication, purchases, real payments, credential exposure or weaker safety controls. Preview the exact targets, scope, recovery and material failure modes. Keep any gates the environment requires for a specific action.

Re-read the targets before you edit. Replace requirements that are no longer current. Do not append instructions that contradict them. Reconcile the affected source and deployed surfaces. Do not rewrite historical evidence, and do not resume paused jobs automatically.

## Verify the real outcome

Use the narrowest proof that fits:

- native read-back and an exact diff for configuration or contract changes;
- safe read-only API requests for access routes;
- isolated synthetic scenarios for payment boundaries;
- actual retrieval-to-answer cases for memory;
- rendered artifacts and reader tasks for document usability;
- a natural controller wake and final delivery for continuation.

A check that a source string exists proves only that the text exists. A fresh-context LLM canary proves behavior only in its own scenario. Neither is production acceptance. Report the checks you did not run and the blockers explicitly. Never count prepared tests as passed tests.

A lesson that is only a line of text decays. After a lesson becomes a one-line rule in an always-loaded file, count its new breaks over the next two weeks from the same sources as the review. A rule that is broken twice moves to a check that runs: a hook, a test or a field in a brief template. Keep a line that nobody had an occasion to break, and re-read it later. In one trial, four of ten new one-line rules were broken at least twice within about two weeks (counted by one reader from incident titles, so a floor).

To test a change to always-loaded text, replay probes built from the real corrections people made, weighted by how often each kind occurs. One probe set had about 20 of 30 probes on tone, which was about 6% of the owner's real corrections, while the largest class (37%) had one probe. Give the judge the same context as the agent. Require a stored case that fails without the change: a proposed rule replayed on three stored failures passed 0 of 3 and was not installed.

By default, source locators belong in a private evidence report. When sharing is authorized, write a separate generic summary with no private locators, account identifiers or internal topology. Do not publish or save it automatically.

## Keep the useful lesson, not the whole week

Put reusable procedures in the skill that already owns them. Put project decisions in project state. Put only facts that truly span sessions and concern the person in bounded memory. Identity changes need their own approval. Keep private evidence private, and publish only generic examples.

The review succeeds when the next relevant task needs less repeated correction and returns a better verified result. Writing more rules is not success.

## Related material

- [Reusable agent procedure](../skills/weekly-learning-extraction/SKILL.md)
- [Operating Loops](operating-loops.en.md)
- [Single Agent by Default](../readings/single-agent-by-default.en.md)
- [Official Hermes documentation](https://hermes-agent.nousresearch.com/docs/)
