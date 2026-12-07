# Full reconciliation: design and acceptance

Use for a first exhaustive migration, or when rebuilding a reconciler that runs but no longer shrinks memory. One routine pass is not a full migration.

## Steps

1. **Pin the baseline.** Exact snapshots of both stores, their limits, the hashes of owner skills and references, helper or plugin versions, the effective schedule and tool capabilities, and any open or partial receipts. Keep private pre-images with owner-only permissions; never inspect and overwrite the same path in one unchecked step.
2. **Map the existing system before changing it.** Every behaviour, disposition, load-path proof, receipt guard, rollback path, output status and capability. Write down the invariants the candidate must keep and the smallest tests that tell a correct run from a destructive false pass.
3. **Cover everything.** Decompose every entry in both stores into atomic claims and keep reviewed-entry and claim counts tied to the snapshot. Call the pass exhaustive only when coverage matches the snapshot.
4. **Classify claims independently.** Keep numbers, negation, named entities, corrections, provenance and scope intact. Retire only fully accounted claims; keep the ambiguous remainder exact.
5. **Stage new rules, keep their sources.** A behaviour-changing skill rule is staged for owner approval; its source claim stays in memory until approval **and** activation are verified, and a later fresh-snapshot run removes it. Deduplicate proposals by rule and destination, not by run id, and never consume queue records another owner created.
6. **Apply only guarded, snapshot-bound actions.** Check path aliasing (an output must never replace its read-only input), complete coverage, and snapshot hashes and modification times right before apply; read destinations back before retiring sources. No fuzzy deletion and no relaxed anchors to hit a size target.
7. **Test the candidate against the live baseline.** Verify real registered schemas and effective least-privilege capabilities, not version strings. Use isolated fixtures for: both stores together, safe reductions beside pending claims, mixed entries, an omitted claim, altered value, negation or scope, pending-only retention, repeated-run proposal dedupe, changed source or destination, competing writes, late failure with compensation, and path aliasing. Repeat a realistic success and confirm it is idempotent.
8. **Accept on real data.** Install through the approved route and read it back. Run a fresh reconciliation on the current stores, check both post-images and the real count and character reductions, look at every remaining pressure point, then run once more and confirm no duplicate proposals and no repeated destructive operations.

Report coverage counts, before and after sizes, actual removals, destinations reused, pending migrations still retained, and blockers.

## Pitfalls

- A created task or card is not proof that work started: check that a worker is actually running with the right profile, workspace and limits.
- Close the loop: one owner, a bounded review budget, a return channel that reaches the user, and a final acceptance on real data.
- A commission to rebuild is not a commission to install live. Keep offline candidate, reviewed integration, approval-gated rule migration and live installation as separate steps.
- A green helper test suite cannot show that every rule survived, every live entry was reviewed or memory actually shrank; prove each at its own layer.
