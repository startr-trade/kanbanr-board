# Build bench, v0.8.0 (17 Nov 2026)

`kanbanr build bench` ([FTR-062](/p/kanbanr/feature/FTR-062) T8), run once on the 12-vCPU build
machine against the sprint line, one heavy job at a time. Each scenario runs twice: "before" is plain
`cargo` with the environment as it was; "after" goes through `build_env` and the project's own
sccache server with base directories. The `slots` scenario starts three `task` checks at once under
2 slots × 5 jobs and under 3 slots × 3 jobs. Times are wall-clock, from the build log's rows.

## Rows

| Scenario | Command | Run (s) | Queued (ms) | Exit | Cache hits / misses | MemAvailable (MiB) | At (UTC) |
|---|---|---|---|---|---|---|---|
| cold/before | `cargo check --locked -p kanbanr-core` | 90.4 | 0 | 0 | — | 23132 | 2026-11-17T04:37:35 |
| warm/before | `cargo check --locked -p kanbanr-core` | 12.0 | 0 | 0 | — | 22567 | 2026-11-17T04:39:05 |
| task/before | `cargo test --locked -p kanbanr-core --lib models::` | 113.9 | 0 | 0 | — | 22454 | 2026-11-17T04:39:17 |
| cold/after | `cargo check --locked -p kanbanr-core` | 97.3 | 0 | 0 | 69 / 1467 | 23350 | 2026-11-17T04:41:12 |
| warm/after | `cargo check --locked -p kanbanr-core` | 11.6 | 0 | 0 | 0 / 1 | 22982 | 2026-11-17T04:42:50 |
| task/after | `cargo test --locked -p kanbanr-core --lib models::` | 121.2 | 0 | 0 | 104 / 1415 | 22727 | 2026-11-17T04:43:01 |
| slots/2x5 | `cargo test --locked -p kanbanr-core --lib models::` | 156.7 | 0 | 0 | — | 23388 | 2026-11-17T04:45:07 |
| slots/2x5 | `cargo test --locked -p kanbanr-core --lib models::` | 155.3 | 250 | 0 | — | 23364 | 2026-11-17T04:45:07 |
| slots/2x5 | `cargo test --locked -p kanbanr-core --lib models::` | 111.0 | 155716 | 0 | — | 21475 | 2026-11-17T04:45:07 |
| slots/3x3 | `cargo test --locked -p kanbanr-core --lib models::` | 227.5 | 0 | 0 | — | 23065 | 2026-11-17T04:49:38 |
| slots/3x3 | `cargo test --locked -p kanbanr-core --lib models::` | 227.3 | 0 | 0 | — | 23065 | 2026-11-17T04:49:38 |
| slots/3x3 | `cargo test --locked -p kanbanr-core --lib models::` | 226.9 | 250 | 0 | — | 23120 | 2026-11-17T04:49:38 |

## What the rows say

- **Slots.** Under 2 × 5 the three concurrent task checks took a median of 156.7 s (the third waited
  155.7 s for a slot, then ran in 111.0 s); under 3 × 3 the median was 227.3 s. The Design's rule
  (switch to 3 jobs a slot only if 3 × 3 is at least 10 % faster) keeps the shipped default:
  `jobs_per_slot` 5, `reserve_cpus` 2, 2 slots on this machine.
- **Cache.** The cold check went from 90.4 s to 97.3 s with the project's cache server, its first
  run (69 hits, 1,467 misses): the server's cache was empty. The warm check was the same before and
  after (12.0 s, 11.6 s). The task check took 113.9 s before and 121.2 s after (104 hits, 1,415
  misses). One run per scenario; the gain the base directories make across worktrees shows on a
  second worktree's cold build, which this run did not measure.
- **Memory.** `MemAvailable` stayed between 21.5 and 23.4 GiB at every start, so `reserve_mem_gib`
  6 never held a build.

## Raw rows

The build log's rows for the run, as `kanbanr build log --json` printed them (bench rows only):

```json
[
  {
    "at": "2026-11-17T04:37:35.197366345Z",
    "worktree": ".claude/worktrees/bench-1",
    "branch": "",
    "task": null,
    "scope": null,
    "kind": "bench",
    "tier": null,
    "cmd": [
      "cargo",
      "check",
      "--locked",
      "-p",
      "kanbanr-core"
    ],
    "slot": 0,
    "queued_ms": 0,
    "run_ms": 90402,
    "exit": 0,
    "cache_hits": null,
    "cache_misses": null,
    "mem_available_mib": 23132,
    "note": "cold/before"
  },
  {
    "at": "2026-11-17T04:39:05.610110592Z",
    "worktree": ".claude/worktrees/bench-1",
    "branch": "",
    "task": null,
    "scope": null,
    "kind": "bench",
    "tier": null,
    "cmd": [
      "cargo",
      "check",
      "--locked",
      "-p",
      "kanbanr-core"
    ],
    "slot": 0,
    "queued_ms": 0,
    "run_ms": 11966,
    "exit": 0,
    "cache_hits": null,
    "cache_misses": null,
    "mem_available_mib": 22567,
    "note": "warm/before"
  },
  {
    "at": "2026-11-17T04:39:17.576863941Z",
    "worktree": ".claude/worktrees/bench-1",
    "branch": "",
    "task": null,
    "scope": null,
    "kind": "bench",
    "tier": null,
    "cmd": [
      "cargo",
      "test",
      "--locked",
      "-p",
      "kanbanr-core",
      "--lib",
      "models::"
    ],
    "slot": 0,
    "queued_ms": 0,
    "run_ms": 113861,
    "exit": 0,
    "cache_hits": null,
    "cache_misses": null,
    "mem_available_mib": 22454,
    "note": "task/before"
  },
  {
    "at": "2026-11-17T04:41:12.868535677Z",
    "worktree": ".claude/worktrees/bench-2",
    "branch": "",
    "task": null,
    "scope": null,
    "kind": "bench",
    "tier": null,
    "cmd": [
      "cargo",
      "check",
      "--locked",
      "-p",
      "kanbanr-core"
    ],
    "slot": 0,
    "queued_ms": 0,
    "run_ms": 97286,
    "exit": 0,
    "cache_hits": 69,
    "cache_misses": 1467,
    "mem_available_mib": 23350,
    "note": "cold/after"
  },
  {
    "at": "2026-11-17T04:42:50.208429373Z",
    "worktree": ".claude/worktrees/bench-2",
    "branch": "",
    "task": null,
    "scope": null,
    "kind": "bench",
    "tier": null,
    "cmd": [
      "cargo",
      "check",
      "--locked",
      "-p",
      "kanbanr-core"
    ],
    "slot": 0,
    "queued_ms": 0,
    "run_ms": 11566,
    "exit": 0,
    "cache_hits": 0,
    "cache_misses": 1,
    "mem_available_mib": 22982,
    "note": "warm/after"
  },
  {
    "at": "2026-11-17T04:43:01.823820812Z",
    "worktree": ".claude/worktrees/bench-2",
    "branch": "",
    "task": null,
    "scope": null,
    "kind": "bench",
    "tier": null,
    "cmd": [
      "cargo",
      "test",
      "--locked",
      "-p",
      "kanbanr-core",
      "--lib",
      "models::"
    ],
    "slot": 0,
    "queued_ms": 0,
    "run_ms": 121218,
    "exit": 0,
    "cache_hits": 104,
    "cache_misses": 1415,
    "mem_available_mib": 22727,
    "note": "task/after"
  },
  {
    "at": "2026-11-17T04:45:07.229181873Z",
    "worktree": ".claude/worktrees/bench-3",
    "branch": "",
    "task": null,
    "scope": null,
    "kind": "bench",
    "tier": null,
    "cmd": [
      "cargo",
      "test",
      "--locked",
      "-p",
      "kanbanr-core",
      "--lib",
      "models::"
    ],
    "slot": 1,
    "queued_ms": 0,
    "run_ms": 156738,
    "exit": 0,
    "cache_hits": null,
    "cache_misses": null,
    "mem_available_mib": 23388,
    "note": "slots/2x5"
  },
  {
    "at": "2026-11-17T04:45:07.229181863Z",
    "worktree": ".claude/worktrees/bench-4",
    "branch": "",
    "task": null,
    "scope": null,
    "kind": "bench",
    "tier": null,
    "cmd": [
      "cargo",
      "test",
      "--locked",
      "-p",
      "kanbanr-core",
      "--lib",
      "models::"
    ],
    "slot": 0,
    "queued_ms": 250,
    "run_ms": 155343,
    "exit": 0,
    "cache_hits": null,
    "cache_misses": null,
    "mem_available_mib": 23364,
    "note": "slots/2x5"
  },
  {
    "at": "2026-11-17T04:45:07.22921103Z",
    "worktree": ".claude/worktrees/bench-5",
    "branch": "",
    "task": null,
    "scope": null,
    "kind": "bench",
    "tier": null,
    "cmd": [
      "cargo",
      "test",
      "--locked",
      "-p",
      "kanbanr-core",
      "--lib",
      "models::"
    ],
    "slot": 0,
    "queued_ms": 155716,
    "run_ms": 111049,
    "exit": 0,
    "cache_hits": null,
    "cache_misses": null,
    "mem_available_mib": 21475,
    "note": "slots/2x5"
  },
  {
    "at": "2026-11-17T04:49:38.109626447Z",
    "worktree": ".claude/worktrees/bench-6",
    "branch": "",
    "task": null,
    "scope": null,
    "kind": "bench",
    "tier": null,
    "cmd": [
      "cargo",
      "test",
      "--locked",
      "-p",
      "kanbanr-core",
      "--lib",
      "models::"
    ],
    "slot": 0,
    "queued_ms": 0,
    "run_ms": 227505,
    "exit": 0,
    "cache_hits": null,
    "cache_misses": null,
    "mem_available_mib": 23065,
    "note": "slots/3x3"
  },
  {
    "at": "2026-11-17T04:49:38.109626429Z",
    "worktree": ".claude/worktrees/bench-7",
    "branch": "",
    "task": null,
    "scope": null,
    "kind": "bench",
    "tier": null,
    "cmd": [
      "cargo",
      "test",
      "--locked",
      "-p",
      "kanbanr-core",
      "--lib",
      "models::"
    ],
    "slot": 1,
    "queued_ms": 0,
    "run_ms": 227307,
    "exit": 0,
    "cache_hits": null,
    "cache_misses": null,
    "mem_available_mib": 23065,
    "note": "slots/3x3"
  },
  {
    "at": "2026-11-17T04:49:38.109633176Z",
    "worktree": ".claude/worktrees/bench-8",
    "branch": "",
    "task": null,
    "scope": null,
    "kind": "bench",
    "tier": null,
    "cmd": [
      "cargo",
      "test",
      "--locked",
      "-p",
      "kanbanr-core",
      "--lib",
      "models::"
    ],
    "slot": 2,
    "queued_ms": 250,
    "run_ms": 226901,
    "exit": 0,
    "cache_hits": null,
    "cache_misses": null,
    "mem_available_mib": 23120,
    "note": "slots/3x3"
  }
]
```
