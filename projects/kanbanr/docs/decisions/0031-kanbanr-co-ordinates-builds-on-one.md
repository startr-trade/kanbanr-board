---
id: ADR-0031
status: accepted
date: 2026-11-16
deciders:
- Venkatraman B
affects:
- FTR-062
- FTR-061
driven_by:
- FTR-062/R-1
- FTR-062/R-3
- FTR-062/R-8
zachman:
- where
- how
layer: physical
decided: 2026-11-16
decided_origin: monitor
---

# kanbanr co-ordinates builds on one machine; build state stays off the board

Rests on the charter's non-goals ([charter](/p/kanbanr/charter): no horizontal scaling) and
[ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md). Built in
[FTR-062](/p/kanbanr/feature/FTR-062). Proposed; `kanbanr adr new` assigns the number when it is
recorded.

## Context

Several build agents work one repository at once on one machine. Measured on 16 Nov 2026, a cold
`cargo check -p kanbanr-core` in a new worktree took 95 s, most of it the vendored C build, and the
machine-wide compiler cache served 104 of 1,577 compilations, because its keys hold each
worktree's paths. Builds ran through a scratch wrapper with two fixed slots, and every check ran
the full suite.

## Decision

- kanbanr runs a project's builds through slots it holds as file locks in the machine's cache
  folder, served by priority (critical-path tasks first), with CPU and memory kept free.
- Each project has its own compiler-cache server whose base directories are its checkouts, so a
  build in one worktree serves the others.
- Checks are chosen by what changed and the tier: a task, a merge into an item, or a merge into the
  line (the full suite); the release gate is unchanged.
- A merge queue moves a target branch only after the merged result passes its check, and never
  pushes.
- Slots, tickets, caches, the queue and the build log live on the machine (its cache folder and
  the repository's git directory), never on the board. Only a task's build totals reach the board,
  through its task log ([FTR-061](/p/kanbanr/feature/FTR-061)).
- No remote cache, build farm or cross-machine scheduling.

## Consequences

- The board's history stays one commit per decision or state change, not per build.
- A second machine starts cold; deleting every cache loses no record.
- Windows and macOS keep slots, caches and the queue, without the load and memory waits.

## Alternatives considered

- A remote or shared network cache: out of scope (one machine).
- Build rows on the board: a commit per build buries the board's history.
- Leave co-ordination to scratch scripts: what this replaces; nothing records waits and runs.

## Compliance

`buildplan::tests::default_slots_leave_two_vcpus_free` and
`local_mode::the_merge_queue_refuses_a_red_or_conflicting_branch_and_leaves_the_line`.
