# Security

## Reporting

Please report privately through GitHub: **Security → Report a vulnerability** on this repository. Don't open a public issue for:

- a secret, credential or private identifier that slipped into a file or the Git history;
- guidance in this repository that would weaken a deployment if followed, such as an unsafe default, a hardening step that fails open, or a command that exposes more than it says.

You should get an answer within a week. Confirmed problems are fixed in the files and, for a leaked value, by rotating it. Leaked history is rewritten only when rotation cannot contain the exposure.

## Scope

This repository holds documentation, agent skills, templates and one validation script. It does not ship Hermes Agent or any service. Report vulnerabilities in Hermes itself to [the upstream project](https://github.com/NousResearch/hermes-agent/security). For [Danil's fork](https://github.com/djagya/hermes-agent), report privately here and say it concerns the fork.
