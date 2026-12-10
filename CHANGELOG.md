# Changelog

Notable changes to this collection, newest first. Each entry says what changed and what was checked. Git history has the full detail.

## 2026-12-09

- **Hardening checklist says when each control applies.** In the [control checklist](skills/hermes-hardening/references/control-checklist.md) every control applies, except section G (only where jobs can run, counting configured and enabled surfaces, not only running ones). A control whose risk is read as absent is `pass` with that reading cited, not `not_applicable`; HRD-027, HRD-034 and HRD-053 say which config object they are about. HRD-010 now covers every Hermes service process, not only the gateway, and HRD-025 counts the `memory` toolset as omitted only when the agent has no shell, since a shell can write the memory file. HRD-066 (state-store backups) moves to section A, because it applies always. One new rule, stated once in the checklist and pointed to from step 4 of the skill: both `pass` for an absent risk and `not_applicable` need the fact, read on the target and cited, and a fact the assessor cannot read makes the control `needs_decision`, never `pass` or `not_applicable`. HRD-021 also says that a credential issued for one bounded task is revoked when the dependent outcome is confirmed, and local copies are destroyed after use. Checked with `scripts/validate.py`, `git diff --check` and independent reviews. Skill version 0.3.1 to 0.4.0.
- **Control-registry branch stays unmerged.** The research branch `research/real-world-controls-v1` (a machine-readable control registry with version ranges and an evaluator) is kept on GitHub as research and not merged. It duplicated the checklist, and its fixed version ranges were placeholders that rejected real builds (a fork suffix, a newer release) and would go stale. Its two useful ideas, when a control applies and unknown is never not-applicable, were ported into the checklist.
- **New practice page: [Tests, Gates and Reviews](practice/tests-gates-and-reviews.en.md).** Five lessons, each with the rule, a generalized incident or measurement with its numbers, and checks to apply: review rounds need a finish line; reviewers must be locked out of each other's results; a gate needs positive evidence; tests are fenced from live and shared state by the environment; a targeted gate is for speed and the full suite runs before release. It ends with five one-line traps. The one outside citation (a study of multi-turn review) was checked to resolve. The numbers are one operator's own measurements, labelled as such. The Russian twin follows the glossary table; the glossary gained "done-when list" and "fix check", and its Russian table gained seven renderings.
- **One home for a returning finding class.** [Tests, Gates and Reviews §1](practice/tests-gates-and-reviews.en.md#1-give-review-rounds-a-finish-line), item 5 holds the rule; Operating Loops §7 and the coding-agent guide §4 link to it. The agent entry guide has a route to the new page, and the Russian glossary maps pytest fixtures separately from test data.
- **Moved out of the coding-agent guide.** The portable rules of [§14](hermes/coding-agent-operator.en.md#14-keep-changes-small-and-tested) (smallest design, tests where the rule lives, a named test per bug, no real timers, run a fixed job once on the real host with a heartbeat, search readers before removing) now live in the new page, section 6. §14 keeps its heading and two Hermes-specific lines and links there. Nothing was dropped.

## 2026-12-07

- **Hermes facts re-checked.** Every dated or version-sensitive claim in `hermes/` was checked against upstream `main`, the fork's newest release branch and the official docs on 2026-12-07. Fixed: gateway service slots live under `/run/hermes-service` (`/run/service` on images before v0.23); on images with the exec shim the image's `hermes` command drops to the runtime user on its own, while other `docker exec` commands stay root; `docker compose run --rm hermes setup` passes the subcommand to `hermes`; uid 10000 is the image default, not a recent change; `browser.auto_local_for_private_urls` defaults to true upstream, not only in the fork's seed; `gateway.standalone` is a temporary compatibility setting; `hermes gateway stop`/`restart` list live work and ask y/N unless given `--interrupt` or `-y`, and refuse without a terminal; the pause-flag healthcheck is the fork's; the s6 images drop privileges with `s6-setuidgid`; project-context discovery walks up to the git root. On the [fork page](hermes/fork.en.md), deny rules inside `eval` and `env -S` are now listed as landed upstream, upstream's Telegram button numbering and 1Password reads are described as they are today, and the dated PR counts are replaced by a link and a `gh` command.
- **Coding-agent operator guide.** The [guide](hermes/coding-agent-operator.en.md) now matches how the coding agents work: draft PR, local gate with CI's exact commands, independent reviews from other model families for consequential changes, merge pinned to the head, read-back after deploy, decisions recorded in the repo, keep-it-simple and test-shape rules, no lock across a network call, and one-file handoffs. The agent proposes a permission allow rule to the owner and never adds one to clear a blocked command. The CI-once-per-head rule now says it holds only if the workflow skips draft PRs.
- **Hermes guides in plain language.** All guides in `hermes/` were rewritten in short sentences, with no rule, condition, number, command or caveat dropped; code blocks, checklists and links were compared with the previous text. The Russian twins were rewritten from the new English text and follow the glossary table. English headings are unchanged. The coding-agent guide gained §14 and §15. Russian headings and anchors that changed: `setup-reference.ru.md` title, `#8-начальная-базовая-конфигурация` and `#13-передача-установки-другому-человеку`; `operations.ru.md` `#4-регламент-обновления-установки-из-образа`, `#5-уход-за-хранилищем-состояния`, `#7-цепочка-поставок-и-дисциплина-релизов-форка` and `#8-гигиена-диска-и-временных-файлов`.

- **Plain language.** The practice guides were rewritten in short, plain sentences, with no rule, condition or link dropped. Repeated disclaimers inside pages were cut. A table in the [Russian glossary](practice/glossary.ru.md) gives one Russian rendering per term; the Russian files in `practice/`, `readings/` and `hermes/` follow it. Some Russian headings changed with the terms, so a few Russian section anchors are new; English headings and anchors are unchanged.
- **Restructure.** Guides are split into portable practice ([`practice/`](practice/)) and a Hermes section ([`hermes/`](hermes/)). The README is now a front door with one catalogue and has a Russian twin. A [glossary](practice/glossary.en.md) defines the working terms. Rules that were repeated in several files now have one home each. The setup-patterns hub was folded into Operating Loops and removed. Validation history moved from prose into this changelog.
- **Licenses.** Prose is under CC BY 4.0 ([LICENSE](LICENSE)); scripts, skills and templates are under MIT ([LICENSE-CODE](LICENSE-CODE)).
- **Contributor docs and CI.** Added [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). CI runs the validator and a whitespace check on every pull request and push to `main`. The validator also checks `#anchors` in relative links.
- **Russian fixes.** Wording in the Russian twins was corrected against the English text.
- **Skill sync.** All nine skills were synced with the versions the reference deployment and Claude Code run, and share one frontmatter shape.

Moved paths (GitHub does not redirect old links):

| Old path | New path |
|---|---|
| `guides/agent-start.*`, `operating-loops.*`, `efficient-controllers.*`, `reviewing-other-repos.*`, `weekly-learning-extraction.*` | `practice/<same name>` |
| `guides/hermes-hardening.md` | `hermes/hardening.md` |
| `guides/hermes-fork.*` | `hermes/fork.*` |
| `guides/setup-reference.*`, `operations.*`, `identity-memory-context.*`, `coding-agent-operator.*`, `local-speech-to-text.*` | `hermes/<same name>` |
| `guides/setup-patterns.*` | folded into `practice/operating-loops.*` |
| `guides/validation.md` | `VALIDATION.md` |

## 2026-11-20

Re-check against the fork's release branch and current upstream `main`. Retired settings, changed defaults, the web UI's retirement, the upgrade runbook mechanics and the fork comparison were updated. The plain-language fork guide was added, and portable lessons were added on alerts, heartbeats, recurring findings, speech-to-text fallback, code run as root and payment evidence. No live runtime test was run.

## 2026-10 (later)

- Added the efficient controllers guide (2026-10-17), the local speech-to-text guide (2026-10-18), the guide and skill for reviewing other people's repositories (2026-10-24) and the simplify-system skill (2026-10-29).

## 2026-10-02

- **Second review pass.** Re-checked backend approval scope, image-owned updates, `browser.restrict_evaluate` / `browser_exec` and lifecycle-canary isolation against cached official Security, Docker and Browser pages and local CLI help. No live retrieval or runtime test.
- **Field lessons.** Folded operational lessons from a private deployment's maintenance docs, retrospectives and operator sessions into the hardening guide and the new setup, operations, identity and coding-agent guides and skills. Incidents were generalized and private identifiers removed.
- **Sync to the reference deployment.** Re-aligned those texts with the reference deployment's canonical docs, configuration, deploy scripts and health checks, and dropped the earlier "documented vs observed" framing. The hardening baseline was compared key by key with that deployment's tracked configuration and its deploy-time policy assertion. Where the cached official documentation disagreed (for example the multiplexed gateway, or a managed config seed that is not a lock on the fork build), the reference behaviour is stated. No live runtime test.

## 2026-10-01

- **Maintenance pass.** Read all tracked files. The main research theses were kept. The Gao token-cost statement was made qualitative because its prose ranges do not describe every row of its own Table 3. Selected official documentation and native CLI help were checked; local fork help is not upstream installation proof.
- Added weekly learning extraction, setup patterns and the portable agent entry guide. The validator now rejects incomplete skill frontmatter.

## 2026-08

- First publication: the Beyond Prompting reading, the hardening guide and skill (2026-08-27), and the single-agent delegation reading (2026-08-28).
