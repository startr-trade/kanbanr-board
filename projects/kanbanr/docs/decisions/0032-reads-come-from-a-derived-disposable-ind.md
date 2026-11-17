---
id: ADR-0032
status: accepted
date: 2026-11-17
deciders:
- Venkatraman B
affects:
- FTR-077
- MNT-014
driven_by:
- FTR-077/R-1
- FTR-077/R-7
quality:
- Performance efficiency
- Reliability
zachman:
- what
- how
- where
layer: logical
decided: 2026-11-17
decided_origin: terminal
---

# Reads come from a derived, disposable index; the board's files and git stay the only truth

## Context

Reads assemble facts from the board's YAML and markdown, its git history, sidecars and activity logs on every request. History questions walk every commit each time ([MNT-014](/p/kanbanr/feature/MNT-014)), so reads slow down as the board grows: 1.5 s for `kanbanr board` on 10,639 commits. [DEF-081](/p/kanbanr/feature/DEF-081)'s memo serves a GET once per board revision, but a busy board commits every ~25 s, so most reads start cold. The person wants screens to render at once ([FTR-077/R-7](/p/kanbanr/feature/FTR-077)). The charter rules out a database and requires that raw data is never discarded and every summary is derived ([charter](/p/kanbanr/charter)).

## Decision

We will answer reads from a local index derived from the board: built outside the board's git, never committed or shared, keyed by the commit it reflects and extended commit by commit; one writer updates it (the CLI after its commit, the server on a new HEAD) and readers sit beside it without waiting. Whenever the index is in doubt (schema change, rewritten history, uncommitted changes, an unreadable file) a read is answered from the files and the index is rebuilt. The files and git stay the only truth; deleting the index changes no answer.

## Alternatives considered

- **A database as the system of record.** Fast, but breaks the charter (plain files in git, no database), makes the board unreadable without kanbanr and loses git as the sharing and access boundary.
- **Only the in-memory memo (DEF-081).** Already built; helps an idle board, but every commit empties it and the next read walks history again.
- **Packing the git repository.** Measured on a copy: no difference. The cost is the walk, not git's storage.
- **SQLite vs redb.** Both atomic and embeddable. redb is pure Rust (no C build, one binary kept) and is already used the same way by katalogr; SQLite adds SQL that kanbanr's key lookups do not need. To be settled by the FTR-077 spike.

## Consequences

**Gains.** Reads cost the same however long the history grows; screens render from precomputed answers; the CLI gets the same speed as the monitor.

**Costs.** A second representation to keep equal to the files (paid for by equality tests); a one-time background build per board and per binary schema change; a few MB of disk per board.

## Compliance

`index::tests::deleting_the_index_changes_no_answer`, `index::tests::index_answers_equal_file_answers_over_random_histories`, `index::tests::killed_mid_update_recovers`, `index::tests::a_reset_or_rebase_rebuilds`, `index::perf::page_reads_flat_across_history_length` ([FTR-077](/p/kanbanr/feature/FTR-077)).
