# Changelog

Notable changes to this collection, newest first. Each entry says what changed and what was checked. Git history has the full detail.

## 2026-12-09

- **Lessons from operating incidents.** Ten lessons, each as a rule, a generalized incident or measurement with its numbers, and a few checks, added to the guide that already owns the rule. [Operating Loops](practice/operating-loops.en.md): status reports as claims with source, time and last step reached (§6); usefulness and real input shapes before hardening (§2); a one-line link for heartbeats and acknowledged alerts (§7). [Operating Hermes](hermes/operations.en.md): the heartbeat stamp is written as the last step of successful work (an idle check counts, a failed or quota-blocked run does not), and an acknowledgement expires or names an owner and covers one failure (§9). [Runtime Automation Governance](skills/runtime-automation-governance/SKILL.md): a heartbeat proves the work, and an acknowledgement must not mute later failures (§7, §8). [Principles](readings/principles-from-hermes-in-practice.en.md): which model answered (§5), approving concrete items and irreversible batches (§7), deny-lists fail open (§8), always-loaded rules decay (§9). [Start Here](practice/agent-start.en.md): three canary lines (start, middle, end) prove the instruction file reaches each agent, since some loaders drop the middle. [Operating Hermes with a Coding Agent](hermes/coding-agent-operator.en.md): handoffs built from the record and audited against it (§15). [Weekly Learning Extraction](practice/weekly-learning-extraction.en.md): checks for rule decay and probe sets that match real corrections. [Efficient Controllers](practice/efficient-controllers.en.md): measure the waste before optimizing (§7). The Russian twins changed in the same commit with the same headings, and the Russian glossary table gained rows for canary line, denylist, fallback, proxy signal, fake (rendered «имитация», keeping «заглушка» for stub) and newcomer trial. Checked with `scripts/validate.py` and `git diff --check`.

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
