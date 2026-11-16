---
id: ADR-0030
status: accepted
date: 2026-11-16
deciders:
- Venkatraman B
affects:
- FTR-061
- FTR-060
- FTR-043
driven_by:
- FTR-061/R-1
- FTR-061/R-2
- FTR-061/R-7
zachman:
- how
- when
layer: logical
decided: 2026-11-16
decided_origin: monitor
---

# Agent work is planned in agent-hours over its task graph; a calendar date is only ever one a person set

Rests on [ADR-0002](/p/kanbanr/docs/file/decisions/0002-the-traceability-view-is-derived-never-s.md). Built in
[FTR-061](/p/kanbanr/feature/FTR-061); [FTR-060](/p/kanbanr/feature/FTR-060) provides the task graph.
Proposed; `kanbanr adr new` assigns the number when it is recorded.

## Context

kanbanr inherited calendar planning from human team practice: sprints with a capacity in days,
items with `estimate_days`, a Gantt on a calendar. For work agents build, what bounds the time is
different: the total work, the critical path through the task graph (the least time however many
agents run), how many tasks can run at once without editing the same files, and the build capacity
they share. On 16 Nov 2026 the person rejected quoting the v0.8.0 sprint in calendar days.

## Decision

- Work is sized in agent-hours on tasks. A plan reports total and remaining agent-hours, the
  critical path and its length, and the widest conflict-free parallelism.
- A forecast is "hours from now" for a stated number of lanes and build slots, from a
  deterministic schedule that starts critical-path tasks first.
- The only dates in a plan are those a person set (a sprint's dates, a release's target), shown as
  set by the person. kanbanr never converts hours into a date.
- Unestimated tasks and items without tasks are named, never sized by guess.
- Day-based fields (`estimate_days`, sprint capacity in days, the Gantt) keep working.

## Consequences

- A plan says how much more parallelism would help: lanes against the critical-path floor.
- Nobody reads a promise date out of a forecast.
- Estimates improve from recorded actuals per kind of task, not from opinion.

## Alternatives considered

- Convert hours to dates at an assumed rate of agent working hours: rejected, it hides the
  assumption the person ruled out.
- Remove dates from plans entirely: rejected, a release target is a person's decision and stays
  visible.

## Compliance

`forecast::tests::a_forecast_is_in_hours_and_names_only_dates_a_person_set` and
`web::check_plan_flow_quotes_no_calendar_days`.
