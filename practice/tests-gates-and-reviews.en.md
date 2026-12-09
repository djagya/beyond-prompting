# Tests, Gates and Reviews: Keeping Agent-Built Code Honest

**Practice notes from repeated use, not a guarantee of how any tool or platform behaves.**

This page is for people who run AI agents that build, test and review code, and for those agents. Each section gives one rule, the incident or measurement behind it, and checks you can apply. The numbers come from one operator's own runs. They show the size of the failure, not a benchmark. For the [gate](glossary.en.md#gate) basics (a negative control, a failure class that returns) see [Operating Loops §7](operating-loops.en.md#7-make-failures-legible-and-gates-falsifiable). CI-specific traps are in [Operating Hermes with a Coding Agent §4](../hermes/coding-agent-operator.en.md#4-ci-discipline).

## 1. Give review rounds a finish line

**Write a short done-when list and a round budget before round 1, and let a finding block only when the change breaks the done-when list or is reachably worse than the base.**

Why:

- In one measured stretch, six of 37 lanes (a lane is one piece of work from build through review to fix) held 155 of 277 review rounds. The longest ran 39. Each round a reviewer found one more narrow case, the builder patched that path, and the next round found its neighbour. 59 review files marked their own findings as unreachable on the live host. Those findings still drove "fix first" rounds.
- A later study of six lanes (82 rounds) put about 30 of them down to one cause: no finish line. Open questions ("can any ...") let each round's reviewers widen the threat model. Checkpoints at round 5 were written faithfully and never changed course. All 9 progress reports to the owner at round 10 or later chose one more round.
- A guard lane had a budget of 8 rounds and merged at round 37. One final review's two blocking findings said "the base refuses this shape, the change allows it". Nobody had run the base. When a builder did, the base allowed both shapes. The final then had 0 blocking findings.
- What closed a class was deleting a second copy of state or a moment in time, not another generator. One lane built a new test generator in each of five rounds and the class returned each time. It stopped when the next round deleted the wait. A free-text heuristic that nobody had asked for cost two final reviews; an approach review said delete it (net -43 lines) and the next final was clean. A fresh reviewer who got only the goal and the constraints said a nine-round, 8,400-line lane had the wrong approach in about six minutes.
- An outside controlled study of multi-turn language-model review (30 artifacts, 150 injected errors) found 62% more false positives and precision falling from 0.30 to 0.20 in later rounds ([arXiv 2603.16244](https://arxiv.org/abs/2603.16244)). It tested reviewer and author question-and-answer, not fix rounds, so read it as a hint, not as proof.

How:

1. Before round 1, write 3 to 6 lines: the named cases, and the hard limits that bound the rest (a fee cap, a switch that is off, a price gate). Set a round budget: 8, or 12 for the riskiest work. Put the list in every review brief; a pointer to a notes file is not enough.
2. Ask reviewers one question: does this break the done-when list, or make anything reachably worse than the base? Never ask an open "can any ...".
3. Rate a finding Medium or higher only when you can name how it happens: your own code produces that state, a specific outside input causes it, or a crash or restart leaves it behind. If nothing can reach the state, it is Low.
4. Sort every Medium or worse in writing, one line each, against the list and the base. Run the case on the base first. A gap the base also has does not block unless the done-when list names it; otherwise log it as a follow-up.
5. The second time a finding class returns (the same mechanism or invariant, not just the same broad topic), stop fixing case by case. Ask a fresh reviewer who gets only the goal, the done-when list and the owner's decisions, with no lane history. It answers one of three: **keep** (build one mechanism, or tests of the class where the rule lives), **change** (one redesign that deletes the second copy), or **split** (merge what passed a full review; the rest becomes the next lane).
6. Past the budget, carry on only while each final review finds fewer blocking findings than the one before. At twice the budget, stop fixing: a fresh simplify review decides what to keep and what to cut. Merge the last head that passed a full final review and still meets the list. The rest continues as its own lane.
7. A reviewer's "simpler fix" that deletes a filter or a guard is a behaviour change. Ask what else the filtered value carries, and pin each such rule with a named test. One such suggestion removed a fail-closed rule; the next round's reviewer found it with a probe.
8. Keep each reviewed change to one build lane. A design covering four build lanes ran 18 rounds and five final reviews (14, 4, 2, 5 and 6 Medium findings) without converging.

## 2. Lock reviewers out of each other's results

**Put each reviewer's result where the other reviewers cannot read it, and enforce that with the environment. A request not to look does not hold.**

Why:

- Two reviewers wrote their results into one scratch folder that both could read. The second review returned the same single finding, the same identifier and the same phrase as the first. It counted as an independent second opinion.
- A later check of 67 reviewed rounds (141 High findings) confirmed that every result file was readable by every reviewer. In one round a reviewer's log says it read the other review "to cross-check" and then took over two High findings; both reviewers were credited with them. Of the 67 rounds, 45 were fix-check rounds, and their briefs carried earlier findings. One reviewer read others' results in 36 of 64 sessions.
- The leak did not explain the agreement figures. All three reviewers found the same 31% of High findings in fresh first-look rounds (22 rounds, 70 findings) and in later rounds (45 rounds, 71 findings). Any ranking of the reviewers by their share of findings fell within a few points of error, so none was kept.
- Agreement between reviewers is not recall. There was no answer key. "Any two reviewers find 88 to 90%" equals 100% minus the third reviewer's solo share, so it follows from the definition. A finding counted as "confirmed" when two reviewers found it (115 of 121 High findings, after matching the same finding across reviewers), which is circular. Overlap also measures what reviewers all miss. Each reviewer found about a tenth of the High findings nobody else found; that is the reason to have several.

How:

1. Write each reviewer's result to a private location, never inside a folder you share as input. Deny reads of it in each reviewer's sandbox or permission layer until every review of the round is done.
2. A first-look review brief carries only the diff, the done-when list and the owner's decisions. It carries no earlier findings, no result paths, and no mechanism you suspect.
3. A fix check names the findings it must confirm. Say in its brief that it is not an independent review, and do not count it as one.
4. Treat an empty or verdict-only result (11 bytes, exit 0) as a failed review, not a completed one.
5. Give each parallel reviewer its own folder (`scratch/<name>/`) and have it write helper files only there. Two reviewers that shared a folder overwrote each other's checkouts and ran each other's scripts.
6. Run tests on an export of the reviewed commit (`git archive <sha>`), not in a worktree where a builder keeps editing. Otherwise the result describes code that is not the reviewed commit.
7. Do not read overlap as recall. Judge a reviewer by what it found alone that was later confirmed. Which changes get several reviewers is in [CI discipline](../hermes/coding-agent-operator.en.md#4-ci-discipline), item 4.

## 3. A gate needs positive evidence

**A gate passes only when you can show that the right checks ran on the right commit, never because no failure was printed.**

Why:

- A remote gate ran 114 of about 3,440 tests and exited 0. An array was passed unquoted under a different shell, so only the first module ran. It was found by reading the test count, not the exit code.
- A suite ended silently at 0: 471 of 748 checks ran. A function it called now ended with an exit call and nothing caught it. The gate read the exit code as a pass for two rounds.
- A summary said "0 failed" for a file that failed once and passed on retry.
- The same merge-chain fault came back three times in 11 days. Twice a PR was merged on zero registered checks: the watch printed "no checks reported" and exited 1 at once, and the chain went on to merge. Once a red watch was printed but not read before the merge ran. Pinning the merge to the head commit does not help; it pins the commit, not the check state. A required check skipped on draft PRs counted as passing, and three PRs merged on it.
- A waiter returned at once with "0" because an exit file from the previous run was still there. The log showed the new run only half done.
- Twice in one evening a gate ran in a worktree that was edited while it ran. A green written for that commit could have covered files changed after the tests read them. Each restart cost 15 to 25 minutes of gate time.

How:

1. **Count.** The summary prints a test count. Compare it with the last count for the same gate or test set; a lower count is a failure (a targeted run is compared only with earlier runs of that same set). A retried failure shows in the summary.
2. **Check rows.** At least one check is registered, and every row is `pass` or `skipping`. A skipped required check is never green for the head you are about to merge. A skip is acceptable only while the PR is still a draft; after you mark it ready, wait for a run on that head (the workflow needs the `ready_for_review` trigger, see [CI discipline](../hermes/coding-agent-operator.en.md#4-ci-discipline), item 5). "No checks reported", or a non-zero exit from the watch, means not green. After you open a PR, wait in a bounded loop until rows exist.
3. **Fresh result.** Delete any old result or exit file as the first step. The waiter checks that the result file is newer than the run start and that the log names this commit.
4. **Pinned commit and tree.** Record the commit and `git status --porcelain` at the start. Refuse a green if either differs at the end. Pin the merge to the head, after the checks are read.
5. **Same steps as CI.** Run every step of CI's test job, not only the tests ([CI discipline](../hermes/coding-agent-operator.en.md#4-ci-discipline), item 2). Best, CI calls the same script, so there is one list.
6. **A negative control.** Run the gate once on a known-bad head and see it fail ([Operating Loops §7](operating-loops.en.md#7-make-failures-legible-and-gates-falsifiable); [CI discipline](../hermes/coding-agent-operator.en.md#4-ci-discipline), item 3).

## 4. Fence tests from live and shared state

**Fence tests from live and shared state with the environment: a missing network, a copy of the data, a throwaway repo. A rule in a brief or in chat does not hold.**

Why:

- A test suite restarted a live service five times. Tests mocked two service managers but not the one in use, so real stop and restart commands ran. Full runs (32 parallel test processes, about 39,000 tests) also wrote fake service slots into the real service folder and cut two active agents. A rule said in chat failed once. It held only after it went into the permission layer. A worktree or a temporary home does not isolate a live service.
- A test of a git guard proved that the guard refused `remote remove`. The proof ran on a copy of the tool with the guard switched off, so the command really ran. The shared repository lost its `origin` section twice in half an hour. Every worktree shares that config, so every push from every worktree failed for about 20 minutes. The first fix did not restore the state it had damaged.
- A builder's test wrapper ran a script with no output argument. The script wrote its default output, the live served file. The served page was wrong for about a minute.
- A test that was supposed to run offline fell back to a live provider and pulled 344 MB in 2,398 calls, about 400 seconds per run. One dropped connection changed the result. It flaked in CI twice over 10 days, each time costing a 26-minute rerun, and looked like a timing race. After the fix: 0 calls, about 12 seconds.
- The temp folder held about 219,000 entries. One test leaked 308 folders in two hours.

How:

1. Block the network by default. A fixture makes `socket.connect` raise unless a test is marked `network`. Try it in one repo first and count what it catches.
2. Copy or snapshot shared state (config, service folders, data files). Have the gate compare git config and remotes before and after the suite.
3. No default path may point at live data. Make the default output of any script a temp path, or make the live path need an explicit flag that only the live caller passes. A test passes its own temp path.
4. Test a git guard in a throwaway repo, red proof included. A red proof turns the guard off on purpose, so the probe must be harmless by itself. When a test damages shared state, the fix repairs the state too.
5. Run tests on a live host only in an isolated runner with no production paths, or skip the mutating tests there. Deny the suite command in the permission layer; do not rely on a recogniser that spots dangerous shell forms. One such recogniser kept missing wrappers.
6. Tests write only inside a temp folder and delete it afterwards. Count entries in the temp folder before and after the suite.

## 5. Gate by touched files for speed, run everything before release

**While you work, run the tests that read the files you touched. Before a release, run the full suite on the combined result.**

Why:

- Three merges each left the main branch red on a repo-wide guard the targeted set did not include: a stale generated block in an architecture doc, a fixture reader, a list of allowed broad exception handlers.
- A docs-only change merged on its own tests. A guard that reads the index file wanted a row for every research page. Main went red and nobody saw it for about two hours. The coordinator's own direct commits broke main twice in the same way: a rules-file line over the size budget, and a missing scoreboard row.
- A brief told a builder to run tests with a glob. The change edited a workflow file, and the test that reads it was somewhere else. The gate passed and a reviewer found the check would fail on every PR.
- Five reviewed lanes, each green alone, gave 57 failures when merged together. An allowlist union lost two entries. One lane's frozen golden file met another lane's new counter.

How:

1. For a config or workflow file, the gate list is every test that reads it: search every test path for the file's bare name, for example `git grep -lF ci.yml -- tests/ '*test*'`, not a glob. Adjust the paths to your repo's layout, and search by the bare file name because tests often build paths in pieces.
2. Keep a named set of repo-wide guards (generated docs, size budgets, allowlists, fixture indexes). Every run includes it, including docs-only changes, rules-file edits and the coordinator's own commits. A builder runs it again after merging the base branch in, before reporting.
3. When several green branches go out together, merge them first on an integration branch. Run the full suite once on the result. Main sees the result only when it is green.
4. Prefer behaviour tests to tests that pin source text (`inspect.getsource`). Those break silently when the code moves.
5. Treat a targeted run as a speed tool inside one lane. It is never the last word before a release.

## 6. Keep changes small and tested

**Take the smallest design that solves the real problem, and test each rule where it lives.**

- **Smallest design.** Before adding a mechanism, flag, file or layer, check whether changing or deleting existing code does the job. When a new mechanism replaces old ones, delete the old ones in the same change. When the same kind of bug comes back, fix the cause or simplify the design instead of stacking another guard, retry or special case (§1, item 5). The [simplify-system](../skills/simplify-system/SKILL.md) skill is the review procedure. Every build report says what it removed and the net line count.
- **Test each rule where it lives.** Unit tests sit next to the parser, reader or decision function that owns the rule, with named cases. Test an outside call (an API, a database, a file) at its connector: an answer, an error, a slow answer and a hang. Keep integration tests few and fast, one per plausible path.
- **A bug gets a named test** on the unit that owns the rule it broke. A new test counts only after it has failed once on the code before the fix.
- **No real timers in tests.** Inject the clock or use a zero timeout, unless the test is about real time itself.
- **After fixing a job, run it once on the real host.** Green tests on the fix are not enough. Every new cron job or check writes a last-ran stamp as the last step of a successful unit of work, and something outside the job reads it, so the stamp proves the work and not just the loop ([circuit breaker and heartbeat](../skills/runtime-automation-governance/SKILL.md#7-give-every-background-loop-a-circuit-breaker)). Trust it only after you have seen it go red on the broken state. The heartbeat for Hermes host jobs is in [Operations](../hermes/operations.en.md).
- **Before removing a job, cron or file,** search every repository for readers of its name and output.

## 7. Five one-line traps

- **A detached remote command outlives your timeout.** A query started with `systemd-run`, `nohup` or `docker exec -d` kept running for 17 hours after the caller's call timed out. Its open read transaction blocked every checkpoint of the write-ahead log, which grew to 20 GB. Put the bound on the host (`timeout`, a runtime limit).
- **Two sessions releasing from one shared checkout need a real lock.** Both picked the same free version number, twice in 24 hours. "Wait while the other release runs" is not a lock, and a message misses a session that is not in the thread. Take an exclusive lock before the version is chosen.
- **Pin the clock in date-dependent tests.** One test used the real clock between two yearly limits and would have turned CI red for every PR on 1 January. A per-year table mapped every later year to the newest entry. When a test file joins a gate, run it once with the clock set past the next boundary, and add a test that fails when the current year has no entry.
- **`merge=union` on an index file duplicates every edited line.** A branch that edited its own index line across rounds had five copies of it after a rebase, and nothing failed. Add a check that each key appears once.
- **A timing test that fails under load depends on the real clock; it is not a flake.** Three commit gates failed at machine load 12 to 44 on tests unrelated to the change, and each passed alone. Give such tests a stubbed clock, or run the real-time ones nightly.

Keep the rules that prevent a failure you can name in your own setup. Re-measure the numbers above on your own runs before you quote them.
