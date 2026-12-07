# Growth, retention and backup verification

Practice, not an official guarantee. Table and column names differ by version; inspect your schema first.

## Measure before choosing a lever

Read-only, on a copy:

```sql
SELECT name, SUM(pgsize)/1048576.0 AS mib
FROM dbstat GROUP BY name ORDER BY mib DESC LIMIT 20;   -- needs SQLITE_ENABLE_DBSTAT_VTAB
SELECT COUNT(*) FROM messages;
SELECT strftime('%Y-%m', timestamp, 'unixepoch') AS month, COUNT(*)
FROM messages GROUP BY month;                           -- adjust to your timestamp type
```

Also estimate duplication: count rows whose (session, role, tool call id, content) repeat. On long-running agents with context compaction, compaction can re-insert carried rows, so the same content appears several times — in practice this dominated growth (multiples of the canonical rows) while age-based pruning would have freed almost nothing.

Report the split: canonical rows, duplicate copies, provider/blob columns, FTS indexes, free pages.

## Levers, least destructive first

1. `hermes sessions optimize` — merges FTS segments and vacuums; no session data changes. On the agent's own live store, run it only in an operator window with every writer stopped.
2. `hermes sessions optimize-storage` — migrates the FTS layout to a compact form. Run it in its own storage window: verified snapshot → stop every writer → baseline integrity/counts → migrate → integrity, counts and search proof → start. Close that window before an image upgrade; never combine the two in one rollback domain. Compaction is not permission to prune rows.
3. Archive-then-prune (below).
4. Remove redundant archived compaction copies in place, offline, in one exclusive transaction: write every removed row to a checksummed archive and verify it before the delete; keep one canonical copy per call; before COMMIT, prove each session's surviving rows are byte-identical to before and that the full-text index still matches its content table; otherwise roll back. Ship a restore that puts rows back under their original ids. On one long-running install this removed about a third of the store with no session lost. It rewrites history rows, so it needs the owner's approval and a verified snapshot (practice, not an official Hermes procedure).

## Archive-then-prune

Use when the live store should hold only recent history but the full history must stay minable. On the install described here no prune has run: until the prune runs, session rows are kept (built-in auto-prune off, long retention).

1. Pick cutoff `T`.
2. Export every session whose last activity is before `T`. The lossless archive is the native, re-importable `hermes sessions export`. A deduplicated mining archive is optional and is a reading copy, never the only copy: idempotent upsert keyed by the original message id; one row per conversation item, keeping the fullest tool output; every dropped source row id mapped to its kept row so existing locators still resolve; provider blobs dropped, inline images hashed.
3. **Verify per session that every source message id resolves in the archive.** Refuse step 4 on any miss.
4. Prune with the native command (`hermes sessions prune --older-than … --dry-run` first, then for real).
5. Keep the archive in the backup set.

The built-in auto-prune deletes directly with no archive hook: keep it **off** and assert that in your deploy/upgrade evidence.

## Backup canary

- Stage the store with the service's own engine (backup API or a stopped copy) into a staging directory outside the service's memory accounting.
- `PRAGMA quick_check` the staged file.
- Only a passing check earns the "good" tag; a failing one uploads untagged and prints `WARN`.
- Never let host SQLite open the live WAL file during backup.
- Hermes' quick pre-update snapshot skips files over 1 GiB; do not treat it as a copy of a large session store.
- Stage with a one-shot helper container from the same image digest (no pull), so the engine matches the writer and the staging file is not charged to the gateway's memory limit. A tagged success removes the local staging file; the offsite copy is the backup.
- Very large live `quick_check` scans can hang a small host; above roughly 1 GiB, skip the live pragma and rely on staged-copy checks.
- Quarterly: restore the latest tagged copy into a scratch location, open it with the service's engine, run a real search.

## Keep the data home clean

- Test fixtures, experimental databases and forensic copies live outside the data home.
- Maintain backup exclude lists for scratch paths and a test proving the excludes match.
- Treat every full-store copy as leased: record purpose, size, integrity evidence and a delete-after condition; delete it in the same task once that condition holds.

## Checkpoint stores that will not shrink

Rollback/checkpoint stores (for example a bare-git checkpoint store with per-project refs) are recovery history; the working directories are authoritative. Keep the two apart when explaining any deletion.

- A broken ref (target object missing): keep a small forensic receipt of that ref and its metadata, prove the object is absent, confirm the repair cannot touch the project's working directory, remove only that ref/metadata unit, re-run the native integrity check, then the native prune. Dangling objects before GC are normal; missing referenced objects are not.
- A cap that does not converge: measure after **one** native prune. If size barely moves, a retention floor (for example one checkpoint per root) probably exceeds the cap; stop repeating the command and choose explicitly between whole-root eviction, fewer roots, a larger cap or an approved reset. Newer hard-cap implementations evict whole roots and report whether the cap was met (non-zero exit when not); if such a run reports success while measured bytes stay above the cap, treat it as a product defect or a concurrent-writer race, not normal retention. Cap semantics are version-sensitive: read the deployed source.
- A reset uses the native clear command after authorization, never a raw recursive delete, and removes rollback history, not project files. If the store regrows fast, fix why transient directories become checkpoint roots instead of disabling checkpoints globally.
