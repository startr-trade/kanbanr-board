---
title: Build coordination
items:
- FTR-062
adrs:
- ADR-0031
covers:
- how
- where
- when
---

# Build coordination

Built in [FTR-062](/p/kanbanr/feature/FTR-062). Several agents build on one machine
([ADR-0031](/p/kanbanr/docs/file/decisions/0031-kanbanr-co-ordinates-builds-on-one.md)): kanbanr
gives each build a slot from a priority queue that serves critical-path tasks first, runs a
per-project sccache server whose base directories let worktrees share the vendored C build, keeps a
content-keyed cache of the built monitor, chooses checks by what a change touches, and integrates
queued branches one checked batch at a time. One machine and one developer only: no build farm and
no remote cache (the charter). CI on GitHub is unchanged, and the release gate stays `make ci` once
per release.

## Where it lives

| Module | What it does |
|---|---|
| `kanbanr-core/src/buildplan.rs` | pure: `BuildConfig::effective` and `effective_slots` ([FTR-061](/p/kanbanr/feature/FTR-061) reads it), `machine_dir`, `repo_dir`, `Priority` and ticket names, `may_take_slot`, `BuildRow`, `append_row`, `read_rows`, `task_totals`, `build_env`, `base_dirs`, `needs_restart`, `parse_base_dirs`, `web_key`, `Tier`, `CrateInfo` (with `has_lib`) and `workspace_from_metadata`, `affected`, the queue's `QueueEntry`, `next_batch` and `split_red`; `CARGO_DIR` is `api` |
| `kanbanr-cli/src/buildrun.rs` | slots, tickets and waiting, spawning a command with the build environment, the sccache server (`ensure_cache_server`), the web cache, `check`, `bench` |
| `kanbanr-cli/src/mergequeue.rs` | `queue add|list|remove|run` |
| `kanbanr-core/src/config.rs`, `dispatch.rs` | `ProjectConfig.build` (every field optional, absent by default); `PUT /projects/{p}/config/build` |
| `kanbanr-cli/src/main.rs` | `kanbanr build run|status|log|stats|web|affected|check|queue|bench` and `kanbanr config build` |

`kanbanr build` is classed Read in the command guard (it writes only machine state, and agents
must run it), except `build queue run`, which is Outside: an agent scope must not move a line or
main. `queue add`, `list` and `remove` touch only the local queue file. The one new direct
dependency is `libc` in `kanbanr-cli` on Unix (already in the dependency tree), for closing
inherited descriptors.

## Where its state lives

Never on the board. Machine state under `$KANBANR_BUILD_DIR`, else the platform cache folder
(`~/.cache/kanbanr/build` on Linux): `slots/slot-<n>.lock` with a holder `.json` beside each,
`queue/<prio>-<arrival-ns>-<pid>.ticket` (written as `.new`, then renamed; arrival times strictly
increase), `web/<key>/dist/`, `sccache/<project>-<hash8>/`. Repository state inside the git
directory, never committed: `<git-common-dir>/kanbanr/builds/<YYYY-MM-DD>.jsonl` (one `BuildRow`
per line, never trimmed), `queue.yaml`, `queue.lock`, `queue-logs/`. A task's build totals reach the
board only through [FTR-061](/p/kanbanr/feature/FTR-061)'s task log, when the task completes.

## The rules

- **Slots.** `jobs_per_slot` 5 and `reserve_cpus` 2 give 2 slots on 12 vCPUs; `max_load` is
  vCPUs − reserve; `reserve_mem_gib` 6. A build writes and locks its ticket, waits (one stderr line)
  until its rank among live tickets is below the free slots, a slot lock is taken and, on Linux,
  load and `MemAvailable` allow; then it runs with `CARGO_BUILD_JOBS` and the test-thread variables
  set to the slot's jobs. A ticket that can be locked is stale and is removed by whoever finds it.
  The row is appended before the slot is released; a command that cannot start exits 127. The load
  and memory waits are Linux-only; `build status` says so elsewhere. The bench kept 5 jobs a slot:
  three concurrent task checks took a median of 156.7 s under 2 × 5 against 227.3 s under 3 × 3
  ([the bench](/p/kanbanr/docs/file/notes/build-bench-v0.8.0.md)).
- **The cache server.** One sccache server per project (its port from the main checkout's path, its
  cache under `sccache/<project>-<hash8>`, 10 GiB), started with the main checkout and every
  worktree as base directories, and restarted only when every other slot is free (else deferred,
  with a note). Every sccache call carries the project's settings. Every child it starts closes
  descriptors from 3 up, so the server never holds the slot lock of the build that started it
  (`buildrun::tests::the_cache_server_holds_no_lock_of_the_build_that_started_it`). The linker is
  the toolchain's own; mold only when configured (`--linker mold`, Linux).
- **The web cache.** `web_key` hashes the web sources' paths (relative to `web/`) and bytes and the
  Node version; a kept bundle for the current sources goes to the build, else `npm ci` (when needed)
  and `npm run build` run through a slot and the result is renamed into place.
- **Affected checks**, cheapest first: the full set at the Line tier, or at any tier when a
  toolchain file, a lockfile, a `build.rs` (by name, anywhere) or the nextest config changed;
  changed crates and their dependents at the Merge tier; at the Task tier fmt and clippy for the
  changed crates, `cargo check --tests` for their dependents, and per changed module `--lib <m>::`
  (a crate with a library) or `--bin <bin> <m>::` (a binary-only crate), per changed `tests/<f>.rs`
  its `--test`, and `--test '*'` for `tests/common/` or `tests/fixtures/`. Web, docs and script
  checks follow their folders. Nothing changed means no checks; the Line tier skips the cargo
  checks when the repository has no `api/` ("no Rust workspace").
- **The merge queue.** `queue run` holds `queue.lock`; it takes the next batch (by priority, then
  arrival; up to 4 with the same target), merges each branch onto the target's current tip with
  `git merge-tree`/`commit-tree` (a conflict refuses that entry, naming the files), checks the
  result in a detached `.claude/worktrees/mq-<id>` worktree at the Line or Merge tier, and on green,
  with the target unmoved, moves it through `kanbanr move` into the integrate stage (git model on)
  or a fast-forward. A target that moved sends the batch back to the queue; a red batch is split and
  each branch checked alone. One log per batch. It never pushes, stops on an unexpected
  fast-forward failure, and always removes its worktree. `remove` refuses an entry that is
  Checking or Merged.

## Budget

A free slot adds under 200 ms (`buildrun::tests::a_free_slot_adds_under_200_ms`); `web_key` over a
200-file fixture under 50 ms, median of five.
