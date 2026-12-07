# Contributing

Thank you for reading closely enough to want to improve this. Corrections, counter-examples and reports of what did or did not work in your own setup are the most useful contributions.

## Ways to help

- **Open an issue** for a factual error, a broken command or link, a claim that no longer holds on current Hermes, or a translation problem. Say what you checked and on which version or date.
- **Open a pull request** for a small, focused fix. For a new guide, skill or a larger rewrite, open an issue first so we can agree on scope.
- **Report a security problem privately**: see [SECURITY.md](SECURITY.md).

## Rules for changes

The full rules for humans and agents are in [AGENTS.md](AGENTS.md). In short:

- **Keep examples generic.** No private paths, hostnames, addresses, account or chat IDs, session IDs, client names, tracker keys or credentials, in files or in commit messages.
- **Cite version-sensitive behaviour.** Link the official Hermes documentation or name the build you tested. Label your own synthesis as practice, not as an official guarantee.
- **Don't hard-code live values.** Describe how to read a release, digest or version on the target instead of writing "currently X".
- **Keep the twins in step.** Every `*.en.md` file in `readings/`, `practice/` and `hermes/` has a `.ru.md` twin with the same headings, and `README.md` has `README.ru.md`. Change both in the same commit. If you can't write Russian, say so in the PR so the Russian text can be added before merge.
- **Put each thing in its place.** Essays go in `readings/`, portable guides in `practice/`, Hermes-specific guides in `hermes/`, reusable agent procedures in `skills/`, fill-in starter files in `templates/`. State each rule in one place and link to it.
- **Note notable changes** in [CHANGELOG.md](CHANGELOG.md).

## Before you open a pull request

```bash
uv run scripts/validate.py   # links and anchors, skill frontmatter, EN/RU headings, private-identifier patterns
git diff --check             # whitespace in uncommitted changes
```

`uv` ([install](https://docs.astral.sh/uv/getting-started/installation/)) reads the script header and fetches PyYAML. Without `uv`, install PyYAML yourself and run `python3 scripts/validate.py`.

CI runs the validator and checks whitespace across the whole tree. These checks prove structure only, not that the content is right, so also read every changed file in its final form.

## License of contributions

By contributing, you agree that your contribution is licensed under the same terms as the file you change: [CC BY 4.0](LICENSE) for prose, [MIT](LICENSE-CODE) for `scripts/`, `skills/` and `templates/`.
