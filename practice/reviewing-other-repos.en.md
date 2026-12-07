# Reviewing and Contributing to Other People's Repositories with Agents

**Practice notes from one owner's agents. The procedure is our own, not a GitHub, forge or project policy.**

An agent can read a pull request, run its tests and draft a review in minutes. That speed is the risk. A confident, wrong review costs more than no review. It misleads the author, it can get merged as a "reviewed" fix, and it spends the trust you have with the maintainers. The same holds for your own pull requests, issues and technical comments in a repository you do not own.

This guide gives one procedure for anything an agent posts to another project. It has four parts: two independent passes, an adversarial pass on your own draft, a scope and a piece of evidence for every claim, and a re-check right before posting. The agent version is the [contribution review skill](../skills/contribution-review/SKILL.md). Privacy, provenance and the exact publication step are a separate [gate](glossary.en.md#gate): [public contribution integrity](../skills/public-contribution-integrity/SKILL.md).

## 1. The case that prompted it

Observed in practice, details removed.

An agent reviewed a pull request in a multi-provider LLM tool. It found a real bug: a background worker dropped a corrected endpoint URL that the main process had repaired. The agent checked the bug on one provider and saw that it only showed up when the stored URL was stale. It wrote: "mostly pre-existing, an edge case, does not block this PR". The owner's session reworded the draft and posted it.

A day later another contributor showed that the bug broke every job on a different provider. That provider never stores an endpoint URL. The tool builds it at runtime from a region. The worker received an empty value and fell back to a default region. The finding was right. The rating was wrong.

The code reading was not what went wrong. These were:

- **Scope.** The agent probed one provider, and the claim covered all providers.
- **A severity word without evidence.** "Edge case" and "does not block" were claims, and nothing checked them.
- **One pass.** The same agent wrote the draft and judged it. Nobody tried to prove it wrong.
- **The last step only edited style.** The session that talks to the owner polished the text and did not re-test it.

## 2. Every claim has a scope and evidence

Write each claim with its scope: the providers, platforms, configs or code paths it covers. Attach one piece of evidence:

- a `path:line` at an exact commit SHA, with the SHA written in the text, because a force-push can leave links pointing at a commit that is no longer on the PR;
- a command that was run, with its output;
- a test run, with the pass and fail counts.

A claim wider than its evidence is a guess. Narrow it, or say "not checked".

Severity and frequency words are claims too: "edge case", "rare", "pre-existing", "only when", "never", "all", "does not block". For "only when X", list every way the input reaches that code, and show that each one needs X.

For your own pull request, "reproduced on main" means a test or command that fails on the target's default branch and passes with your fix. Show both runs.

## 3. Two independent passes

Run two reviewer agents on the same commit. Do not show either one the other's draft. Merge the findings yourself. Settle each disagreement with a command or a code read, not a vote.

When the code branches by provider, backend, platform or config, each reviewer lists the variants from the code itself (every resolver, adapter or handler in the dispatch). Then it checks the claim on each variant, or limits the claim to the variants it checked. This step would have caught the case above.

Two agents on the same model are two contexts, not two opinions from different models. That is still useful, because each reads the code without the other's framing. Where a wrong "looks fine" costs money or security, use different model families, not only fresh contexts. Never let a family review its own build. In the reference deployment, money, security and merge reviews run in three families, and a middle round gets one review of the diff. Say in your notes which families ran.

## 4. An adversarial pass on your own draft

A third agent reads only the merged draft and the code, not the reviewers' notes. Its job is to prove you wrong. For each claim it:

1. restates the claim as a testable sentence;
2. finds the strongest counter-case, such as another provider, a value that is missing rather than wrong, another operating system, a newer head commit, the fallback path or a concurrent caller;
3. runs or reads the code to settle it;
4. marks the claim: proven, narrowed, softened to a question, or dropped.

It names at least one counter-case for each severity claim. "No counter-case found" must list the cases it tried. Apply every mark before you go on.

The "missing rather than wrong" case deserves its own line. Reviewers test bad values. Bugs often live where a value was never set.

## 5. Tone and content

- Lead with what the pull request gets right.
- For each finding: the failure scenario, the `path:line`, and a suggested fix.
- Ask about impact you did not prove, for example: "Does this also affect providers that build their endpoint at runtime?"
- Do not ask the author for work you did not show is needed.
- Keep private names, internal agent names, private paths, hosts and secrets out of the text.
- For your own pull requests, follow the target's contribution guide and test rules. Some projects ban tests that read source or config files, so read the rules before you write tests. Search open and merged issues and pull requests first, and link the related ones.

## 6. Re-verify right before posting

A draft goes stale while you work on it.

1. Fetch the current head commit. If it moved, re-run the affected checks, or do not post.
2. Read the comments and reviews added since the draft. Drop the points someone already raised or fixed.
3. Fetch the default branch and check that the files you touch did not change since your base.
4. Search for duplicates beyond a phrase. List open pull requests that touch the same files and read their diffs. Search with broad terms and with the error text a user would paste. Check your own past reviews and comments on the repository, where you may already have asked another PR for this change. A phrase search once missed that three of seven planned fixes duplicated open PRs.

## 7. The final gate

Post only when every line below is true:

- Every claim has a scope and evidence.
- Two independent passes ran, and their disagreements were settled by evidence.
- The adversarial pass ran, and its marks were applied.
- Each severity word has a counter-case check behind it.
- Guesses are labelled, or written as questions.
- The head commit has not changed since the last check, and no new comment made a point stale.
- The owner approved posting this exact text, or a standing approval covers it.

Keep the drafts, both pass outputs, the adversarial marks and the command logs with the work item. When someone corrects you, thank them. Confirm the correction or dispute it with evidence. Then add the check your procedure missed.

## 8. Adapting it

- **One agent only.** Run the passes in fresh sessions, and give the adversarial session only the draft and the code. This is weaker than separate agents, but far better than one pass.
- **No test environment.** Reading the code still settles many claims. Label the rest "not checked", or turn them into questions.
- **Small comments.** A "thanks" or "rebased" comment needs none of this. Any comment that states how code behaves needs all of it.
- **Cost.** The passes take a few minutes of agent time. One wrong review posted in the owner's name costs much more.
