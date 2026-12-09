# Beyond Prompting

**English** · [Русский](README.ru.md)

Field notes and working methods for getting real, checked results from AI agents: clear outcomes, verification, authority limits and reusable skills. It is written for people who already use agents such as Claude Code, Codex or Hermes and want practice they can apply, for Hermes operators who need a setup and a security baseline, and for agents that are handed this repository.

The methods come from long, daily work with a customized [Hermes Agent](https://hermes-agent.nousresearch.com/). The general practice applies to any tool-using agent; a separate Hermes section covers setup, operations and hardening.

**Independent publication by Danil. This is not official Nous Research or Hermes Agent documentation and is not endorsed by Nous Research.**

## Start here

- **You want the ideas.** Read [Beyond Prompting: Operational Literacy](readings/beyond-prompting.en.md), then pick from the catalogue below.
- **You want your agent to adopt the practice.** Give it the [agent entry guide](practice/agent-start.en.md) ([RU](practice/agent-start.ru.md)). It has a read-only adoption prompt, the route list, fallbacks for missing capabilities and test cases. Your agent should read only the route it needs, not load the whole collection into its system prompt.
- **You run Hermes.** Start with [Hardening Hermes Agent](hermes/hardening.md), or with [Reference Setup](hermes/setup-reference.en.md) for a new install.
- **A term is unclear.** See the [glossary](practice/glossary.en.md).

What has and has not been checked is in [VALIDATION.md](VALIDATION.md); what changed, in [CHANGELOG.md](CHANGELOG.md).

## Catalogue

Scope: **Portable** works with any agent; **Hermes** is specific to Hermes Agent. RU marks a Russian version.

| Document | What it gives you | For | Scope | Languages |
| --- | --- | --- | --- | --- |
| **Readings** | | | | |
| [Beyond Prompting](readings/beyond-prompting.en.md) | What an experienced AI user should learn next: outcomes, verification, tools, workflows, authority, skills. | People | Portable | EN, [RU](readings/beyond-prompting.ru.md) |
| [From Capability to Authority](readings/principles-from-hermes-in-practice.en.md) | Nine principles from operating a long-running agent, with sources. | People | Portable | EN, [RU](readings/principles-from-hermes-in-practice.ru.md) |
| [Single Agent by Default](readings/single-agent-by-default.en.md) | A research-based test for when delegation is worth its coordination cost. | People | Portable | EN, [RU](readings/single-agent-by-default.ru.md) |
| **Practice** | | | | |
| [Agent entry guide](practice/agent-start.en.md) | Adoption prompt, route list, capability fallbacks and synthetic test cases. | Agents | Portable | EN, [RU](practice/agent-start.ru.md) |
| [Operating Loops](practice/operating-loops.en.md) | Contracts for delegation, continuation, corrections, acceptance, ambiguous outcomes and failure states. | People, agents | Portable | EN, [RU](practice/operating-loops.ru.md) |
| [Efficient Controllers](practice/efficient-controllers.en.md) | Cut needless model calls with event gates, small current state and prompt cache, without losing ownership of the outcome. | People | Portable | EN, [RU](practice/efficient-controllers.ru.md) |
| [Tests, Gates and Reviews](practice/tests-gates-and-reviews.en.md) | Review rounds with a finish line, locked-out reviewers, gates that need positive evidence, fenced tests, targeted and full runs, and five one-line traps. | People, agents | Portable | EN, [RU](practice/tests-gates-and-reviews.ru.md) |
| [Reviewing Other People's Repositories](practice/reviewing-other-repos.en.md) | Two independent passes, an adversarial pass and evidence for every claim before you post. | People | Portable | EN, [RU](practice/reviewing-other-repos.ru.md) |
| [Weekly Learning Extraction](practice/weekly-learning-extraction.en.md) | Turn a week of sessions into checked lessons and small, authorized fixes. | People | Portable | EN, [RU](practice/weekly-learning-extraction.ru.md) |
| [Glossary](practice/glossary.en.md) | The working terms of these guides in plain words. | People, agents | Portable | EN, [RU](practice/glossary.ru.md) |
| **Hermes** | | | | |
| [Hardening Hermes Agent](hermes/hardening.md) | Security and operations baseline: authority, profiles, secrets, tools, approvals, gateway, MCP, unattended jobs, recovery, updates, acceptance tests. | Operators | Hermes | EN |
| [Reference Setup](hermes/setup-reference.en.md) | From an empty host to a running, digest-pinned Docker install; handing a setup to someone else. | Operators | Hermes | EN, [RU](hermes/setup-reference.ru.md) |
| [Operations](hermes/operations.en.md) | Keeping it healthy for months: checks, red flags, upgrade and rollback, state store, backups, alerts. | Operators | Hermes | EN, [RU](hermes/operations.ru.md) |
| [Identity, Memory and Context](hermes/identity-memory-context.en.md) | What goes in SOUL, architecture notes, memory, skills and notes; size caps; a self-editing identity in Git. | Operators | Hermes | EN, [RU](hermes/identity-memory-context.ru.md) |
| [Operating Hermes with a Coding Agent](hermes/coding-agent-operator.en.md) | The working contract for a coding agent that maintains a Hermes deployment. | Operators, coding agents | Hermes | EN, [RU](hermes/coding-agent-operator.ru.md) |
| [The Hermes Fork, in Plain Words](hermes/fork.en.md) | What Danil's fork changes compared with upstream, what it costs and when stock upstream is enough. | Operators | Hermes | EN, [RU](hermes/fork.ru.md) |
| [Local Speech-to-Text](hermes/local-speech-to-text.en.md) | Why one setup moved from Whisper to Parakeet for noisy voice notes, and how to repeat the test. | Operators | Hermes | EN, [RU](hermes/local-speech-to-text.ru.md) |
| **Skills** | | | | |
| [contribution-review](skills/contribution-review/SKILL.md) | Check every technical claim before you post a review, PR, issue or comment to someone else's repository. | Agents | Portable | EN |
| [public-contribution-integrity](skills/public-contribution-integrity/SKILL.md) | Gate any public push, PR, issue, comment or release for provenance, privacy and exact publication. | Agents | Portable | EN |
| [simplify-system](skills/simplify-system/SKILL.md) | Read-only review of one overgrown behaviour toward one source of truth and one decision path. | Agents | Portable | EN |
| [archive-gated-destructive-cleanup](skills/archive-gated-destructive-cleanup/SKILL.md) | Classify, archive and verify before any bulk delete. | Agents | Portable | EN |
| [weekly-learning-extraction](skills/weekly-learning-extraction/SKILL.md) | Extract lessons from a week of sessions and propose minimal fixes. | Agents | Portable | EN |
| [runtime-automation-governance](skills/runtime-automation-governance/SKILL.md) | Check cron jobs, hooks, plugins and services for real capability, scheduling, ownership and alert paths. | Agents | Portable, Hermes examples | EN |
| [memory-skill-boundary-hygiene](skills/memory-skill-boundary-hygiene/SKILL.md) | Keep always-loaded memory small and move facts to their proper owners. | Agents | Portable, Hermes examples | EN |
| [live-state-store-maintenance](skills/live-state-store-maintenance/SKILL.md) | Diagnose, back up, repair and shrink a live SQLite session store without corrupting it. | Agents | Portable, Hermes examples | EN |
| [hermes-hardening](skills/hermes-hardening/SKILL.md) | The agent procedure for the hardening guide: assess, plan, apply, verify. | Agents | Hermes | EN |
| **Templates** | | | | |
| [SOUL.template.md](templates/SOUL.template.md) | Skeleton for an agent's identity file. | Operators | Hermes | EN |
| [ARCHITECTURE.template.md](templates/ARCHITECTURE.template.md) | Skeleton for an agent's channels, routing and ownership notes. | Operators | Hermes | EN |
| [compose.example.yaml](templates/compose.example.yaml) | Annotated Docker Compose example for the reference setup. | Operators | Hermes | EN |

## Using the skills

Each skill is a folder with a `SKILL.md` file in the open [Agent Skills](https://agentskills.io/specification) format. You can read a skill as a document without installing it. Installing one is a persistent change to your agent: read it first, and install it only when you mean to. An agent needs an explicit mandate to install one. Check that your agent's installer supports the syntax below on your version, and never bypass its scan or confirmation.

### Hermes

```bash
hermes skills install djagya/beyond-prompting/skills/hermes-hardening
```

Replace `hermes-hardening` with any skill name from the catalogue. Start the hardening skill with a read-only assessment:

```text
/hermes-hardening Assess this Hermes deployment. Do not change state.
```

Installing or reading the repository makes the procedure available; it does **not** authorize deployment changes.

### Claude Code

Copy the skill folder to `~/.claude/skills/<name>/` for all your projects, or to `.claude/skills/<name>/` inside one project ([Claude Code skills docs](https://code.claude.com/docs/en/skills)):

```bash
git clone https://github.com/djagya/beyond-prompting.git
mkdir -p ~/.claude/skills
cp -R beyond-prompting/skills/contribution-review ~/.claude/skills/
```

Claude Code then uses the skill when a task matches its description, or you call it with `/contribution-review`.

### Codex and other agents

Codex reads skills from `~/.agents/skills/<name>/` for your user and from `.agents/skills/<name>/` in a repository ([Codex skills docs](https://developers.openai.com/codex/skills)). For any other agent that supports Agent Skills, copy the folder into your agent's skills directory.

### This repository as project context

To use the whole repository as context, clone it and work inside the checkout, so a compatible agent finds the root [`AGENTS.md`](AGENTS.md). The repository follows two open conventions: [`AGENTS.md`](https://agents.md/) for project instructions and [`SKILL.md`](https://agentskills.io/specification) for procedures, written along the Agent Skills [best practices for skill creators](https://agentskills.io/skill-creation/best-practices). A bare repository URL is reference material, not permission to act; agents should default to a read-only assessment when the requested action is unclear.

## License

All prose (readings, guides and the root documents) is licensed under [CC BY 4.0](LICENSE): reuse and adapt it with credit to Danil and a link to this repository. The validation script, agent skills and templates are under the [MIT License](LICENSE-CODE), so you can copy them into your own setup.

## Contributing

Corrections, counter-examples and reports from your own setup are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md); contributions follow the same license terms. Report security problems privately as described in [SECURITY.md](SECURITY.md).

## Authorship and provenance

Danil and Sera developed these materials from their shared record of practice. Sera, a customized Hermes-based AI assistant, assisted with synthesis, drafting, translation, editing, and procedural validation. Danil is responsible for the published text.

The labels **selection before canonization** and **Semantic Ownership Inversion** name patterns observed in this practice. No claim of first discovery or priority is made. The underlying methods also draw on established assurance-case, distributed-systems, software-architecture, and AI-security practice, cited in the readings.
