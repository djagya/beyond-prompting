# Validation and Compatibility

This is an independent reference collection, not a tested universal deployment bundle.

## Repository checks

From a local checkout, with [uv](https://docs.astral.sh/uv/) (it reads the script's inline dependency list and runs it in a throwaway environment):

```bash
uv run scripts/validate.py
git diff --check
```

Without uv, use Python 3.9+ with PyYAML installed: `python scripts/validate.py`. CI runs both checks on every pull request and every push to `main`.

The validator performs no network calls or target writes. It enumerates documentation, verifies relative links, checks skill frontmatter and self-contained skill references, compares heading counts of EN/RU twins, and scans public text for selected private-identifier patterns. `git diff --check` checks whitespace separately. These checks do not prove semantic correctness, secret absence, safe runtime behavior or production acceptance. Do not install dependencies silently to run a read-only check.

## Adoption checks

Use the synthetic cases in the [English](practice/agent-start.en.md) or [Russian](practice/agent-start.ru.md) entry guide. A fresh-context response is a behavioral canary, not a live security assessment. Preserve the exact package revision, scenario and observed decision privately when judging it. Verify target-specific execution only after the correct mandate, with disposable resources where writes may occur.

## Compatibility boundaries

- The readings and operating contracts are portable practice, not upstream guarantees.
- Hardening CLI/config examples state what the reference deployment runs and asserts. On another build, check the target's `--help` and resolved config first, and the [official security documentation](https://hermes-agent.nousresearch.com/docs/user-guide/security) as a secondary reference, before application.
- `hermes backup --quick` is critical-state only; full backup may have automatic retention deletion. Project and external state require their own protection.
- Unattended API/webhook sessions have a separate `approvals.unattended_mode` (default `deny`); a build without it needs an explicitly verified alternative boundary.
- Skill installation is optional. Read procedures directly when the host lacks a compatible installer. Inspect the exact source and installer behavior before admitting executable extensions.
- Dangerous-command checks are skipped on container/sandbox terminal backends; `approvals.*` settings are evidence of enforcement only for the effective backend actually in use. The reference deployment runs the `local` backend inside a hardened container.
- `hermes update` is the Git/source route; image-owned installs refuse it and are updated by replacing a pinned image.
- The linked fork evolves independently; no claim that its default branch matches a deployed build or that all changes remain absent upstream is made.
- Every `*.en.md` file in `readings/`, `practice/` and `hermes/` has a `.ru.md` twin with the same heading structure, and `README.md` has `README.ru.md`. Files without a language suffix (`hermes/hardening.md`, the other root documents, skills and templates) are English only.
- For this collection, the reference deployment's current practice is authoritative: one Docker deployment that tracks a fork, as its own configuration, deploy scripts and health checks define it. Its behaviour is stated as behaviour (for example implicit MCP attachment to cron jobs, named-profile default inheritance, the multiplexed gateway, list-typed `config set` values, the `ARCHITECTURE.md` prompt slot, secret-manager budgets). The official documentation is a secondary reference: where it disagrees with the reference, the reference's behaviour is stated. Behaviour that depends on the fork is marked *on the fork build used here*. On stock upstream, verify version-sensitive statements on your build; each section carries at most one such caveat.
- `templates/compose.example.yaml` is an annotated example, not a tested deployment bundle; its sizing values come from one host.

## What has not been checked

- No live runtime test backs the Hermes guides. They state what one reference deployment runs, checked against its configuration, deploy scripts and health checks, the fork's release branch and the official documentation on the dates in the [changelog](CHANGELOG.md).
- No foreign agent deployment, skill installation, backup restore, credential rotation, provider write-denial test or production hardening has been run from this repository.
- Local fork CLI help is not proof of upstream installation behaviour.
- A link may be structurally valid while retrieval is blocked or its content later changes.

Record unresolved checks; never replace them with a fabricated PASS. What changed in each review pass is in the [changelog](CHANGELOG.md).
