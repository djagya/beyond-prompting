# Glossary

The working terms these guides rely on, in plain words. Each entry links to the place that explains it in depth, where there is one. The Russian version also lists the one Russian rendering used for each term.

## Acceptance

Proof that a result does the owner's job in the form they asked for: the facts are right, the person can do what they wanted, and the form keeps the intent. A tool reporting success is not acceptance. See [Operating Loops §5](operating-loops.en.md#5-accept-the-users-job-in-the-requested-form).

## Ambiguous outcome

An outside action whose result is unknown, for example a send that timed out with no reply. It is not a failure: inspect the target before you repeat anything. See [Operating Loops §6](operating-loops.en.md#6-keep-evidence-and-delivery-connected).

## Blast radius

Everything one action can damage if it goes wrong. A wider blast radius needs a narrower mandate and a tested way back.

## Candidate

The exact revision being checked or released. Evidence gathered on another revision does not count for it.

## Canonization

Turning a generated option into accepted current state. **Selection before canonization** means a person, or a bounded rule they delegated, picks among options before any of them becomes canonical. See [From Capability to Authority §1](../readings/principles-from-hermes-in-practice.en.md#1-capability-is-not-authority).

## Canonical source

The one place that holds the current value of a fact. Copies point to it instead of repeating it.

## Checkpoint and handoff

A short written state that lets the next owner continue without your context: what is current, the exact candidate, the next action and the authority boundary.

## Controller

The one agent that owns a task's outcome. It plans, integrates, keeps outside authority and verifies the final result. One controller is enough for most work; see [Single Agent by Default](../readings/single-agent-by-default.en.md).

## Done-when list

Three to six lines written before the first review round: the named cases, plus the hard limits that bound the rest. A finding blocks only if the change breaks that list or is reachably worse than the base. See [Tests, Gates and Reviews §1](tests-gates-and-reviews.en.md#1-give-review-rounds-a-finish-line).

## Fix check

A review round whose job is to confirm that listed findings are closed. Its brief names those findings, so it is not an independent review. See [Tests, Gates and Reviews §2](tests-gates-and-reviews.en.md#2-lock-reviewers-out-of-each-others-results).

## Fork build

The build of [Danil's Hermes fork](../hermes/fork.en.md) that the reference deployment runs. Text marked "on the fork build used here" may not hold on stock upstream Hermes.

## Gate

A check that must pass before work moves on: a test run, a size guard, a review or an approval. A gate counts only after it has failed once on a known-bad input (a **negative control**). See [Operating Loops §7](operating-loops.en.md#7-make-failures-legible-and-gates-falsifiable).

## Home

Two meanings. **One home per fact:** each fact lives in one file or store, and the others link to it. **Hermes home** (`$HERMES_HOME`): a profile's data directory with its config, memory, skills and sessions.

## Idempotent

Safe to repeat: a second identical call has no extra effect, often thanks to an idempotency key the caller sends.

## Mandate

What the owner has authorized: which targets, which actions, within which limits. A request to read, review or prepare is not a mandate to change anything.

## Operator and runtime agent

The **runtime agent** is the agent running in the deployment (for example Hermes). The **operator** is the person, or the coding agent, who maintains that deployment. See [Operating Hermes with a Coding Agent](../hermes/coding-agent-operator.en.md).

## Owner

The person the agent works for, who makes the decisions that are theirs to make. Also used for the one place or component that holds a piece of current state.

## Profile

In Hermes, a separate home with its own config, secrets, memory and sessions. Profiles isolate Hermes state, not operating-system access. See [Hardening §5](../hermes/hardening.md#5-separate-trust-zones-with-profilesand-know-their-limit).

## Progressive disclosure

How skills stay cheap: the agent first sees only a skill's name and description, loads the body when it is relevant, and opens supporting files only when needed.

## Read-back

Reading the target after a write to confirm its actual state, instead of trusting the write's response.

## Receipt

A record from the target or provider that an action happened, such as a message ID, a payment ID or a commit hash.

## Reference deployment

The one long-running, self-hosted Hermes deployment the Hermes guides describe. Its behaviour is stated as behaviour; it is not a universal recipe.

## Semantic owner

The component that decides what something means (when a delivery is complete, what counts as new) as opposed to the transport that only moves it. **Semantic Ownership Inversion** is when the transport starts owning that meaning. See [From Capability to Authority §3](../readings/principles-from-hermes-in-practice.en.md#3-prevent-semantic-ownership-inversion).

## Skill

A reusable procedure in a folder with a `SKILL.md` file, in the open [Agent Skills](https://agentskills.io/specification) format. The agent loads it when the task matches its description.

## Standing mandate

A mandate that holds while the owner is away, such as a scheduled job: its purpose, tools, limits and delivery target are fixed in advance. See [Hardening §12](../hermes/hardening.md#12-design-autonomous-jobs-as-standing-mandates).

## Sweep

A scheduled check that walks a list of health rows (disk, backup age, memory caps, policy keys) and turns red on any of them.

## Worker

An agent or subagent that a controller gives one bounded task. It reports back with evidence; it does not own the final result.
