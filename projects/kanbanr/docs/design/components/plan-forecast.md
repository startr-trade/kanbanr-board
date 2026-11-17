---
title: The plan and its forecast
items:
- FTR-061
adrs:
- ADR-0002
- ADR-0030
covers:
- how
- when
- what
---

# The plan and its forecast

Built in [FTR-061](/p/kanbanr/feature/FTR-061). `kanbanr plan` and the Plan page's Flow panel show
remaining work and its critical path in agent-hours, what runs, what is ready and what each blocked
task waits on, and a forecast for several lane counts bounded by build slots. A forecast is hours
from now, never a date: the only dates shown are those a person set (a running sprint's last day, a
release's `target`), labelled so and compared with nothing
([ADR-0030](/p/kanbanr/docs/file/decisions/0030-agent-work-is-planned-in-agent-hour.md)). The plan
is derived on each read and never stored
([ADR-0002](/p/kanbanr/docs/file/decisions/0002-the-traceability-view-is-derived-never-s.md)). It
reads [the task graph](/p/kanbanr/docs/file/design/components/task-graph.md)
([FTR-060](/p/kanbanr/feature/FTR-060)) and the task log, and a task's build actuals come from
[FTR-062](/p/kanbanr/feature/FTR-062)'s machine-local build log.

## Where it lives

| Module | What it does |
|---|---|
| `kanbanr-core/src/tasklog.rs` | `FOLDER` (`tasklog`), `TaskEvent` (`at`, item, todo, task, `from`, `to`, and when reported `tokens`, `cost_usd`, `model`, `build: BuildTotals { runs, red, run_ms, wait_ms }`), `append`, `read_all`, `actuals` (per `CODE/TL/T`: agent time, build and wait time, rework, red builds, tokens, cost, running since), `kind_of`, `KindRatio` and `ratios(project, …)`, which pairs only tasks of that project and skips tasks with no recorded actual |
| `kanbanr-core/src/forecast.rs` | `PlanScope` (sprint, release, milestone, open; `default_for` takes the running sprint, else open; `label`), `ForecastOptions`, `default_options`, the pure `simulate`, and `plan`, which answers a `FlowPlan` |
| `kanbanr-core/src/store.rs` | `set_task_state_on` queues a `TaskEvent` (no event for a state set to what it is) that `flush` appends in the same board commit as the task write; `set_task_state_reporting` with `TaskReport` carries tokens, cost, model and build totals |
| `kanbanr-core/src/sprints.rs` | `Sprint.lanes`, `Sprint.build_slots` (each omitted when none) and `extra`; `sprint add|edit --lanes --build-slots` (0 clears; refused on a started sprint) |
| `kanbanr-core/src/dispatch.rs` | `GET /projects/{p}/plan/flow?scope=…&lanes=1,4,8&slots=2&build_share=0.25`; the task PUT body's `tokens`, `cost_usd`, `model`, `build` |
| `kanbanr-cli/src/main.rs` | `kanbanr plan [--sprint|--release|--milestone|--open] [--lanes] [--slots] [--build-share] [--actuals] [--json]`; `task state … completed [--tokens] [--cost-usd] [--model]`, which sends the build log's totals for the task since its last In progress; `sprint show`'s capacity line |
| `web/src/planFlow.ts`, `web/src/pages/plan/FlowPanel.tsx` | the Flow panel at the top of the Plan page's Current tab, read through `useQuery` with tags `items`, `sprints`, `releases`, `tasklog`; the watcher tags `tasklog/` files `tasklog` |

## The rules

- **Scope.** Every task of every item in the scope, plus the open tasks they depend on outside it
  (`outside`: simulated, not counted). An item with no tasks is listed in `untasked_items`.
- **Weights.** Completed 0; an open task its `estimate_h`, else 1.0 and named in `unestimated`; a
  running task `max(estimate − elapsed, 0.25)`, `over` when elapsed passes the estimate.
- **Simulation.** Deterministic list scheduling: running tasks hold lanes first; at each event the
  ready tasks start, by (`chain_h`, id), when no write overlaps a running one (append-only files
  excluded) and at most one unknown-footprint task per item runs. `widest` is the most at once.
- **Build slots bound the lanes.** With `S` slots and build share `b`, the effective lanes are
  `min(n, max(1, floor(S / b)))`. The share is the median measured over completed tasks once five
  have build actuals; until then 0.25, shown as "assumed". `finish_h` is never below the critical
  path's length. Lanes default to `[1, 4, 8]` plus the sprint's own; slots to the sprint's, else the
  build config's effective slots, else 2.
- **Kind of task**, for estimate-to-actual ratios, comes from its written files: core, cli, server,
  web, docs, ci, other.

## Budget

The plan with four forecasts on 3,000 tasks: 300 ms in a release build, 900 ms in a debug build
(`forecast::tests::the_plan_stays_within_budget_on_3000_tasks`). The budget covers the plan's
computation over loaded meta; the board read is measured and printed apart.
