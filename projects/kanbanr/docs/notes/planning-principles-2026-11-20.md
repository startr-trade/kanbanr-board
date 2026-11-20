# Planning principles: accelerated engineering without losing focus

The person, 20 Nov 2026: "My intent is accelerated software engineering without losing focus. Optimize my reflections and evolve them as necessary. Views must not be so narrow minded on dates (human based software engineering did that for too many years and we are evolving)."

These principles evolve the person's requests of the same day ([FTR-088](/p/kanbanr/feature/FTR-088), [FTR-089](/p/kanbanr/feature/FTR-089), [FTR-090](/p/kanbanr/feature/FTR-090), [FTR-091](/p/kanbanr/feature/FTR-091)) and frame their designs. They are proposals for the person to correct.

## 1. The work graph is the plan; time is a projection of it

The plan is the graph of tasks and items with their links, effort and file footprints. Everything else is computed from it. Agent-hours, the critical path and how much can run at once are the native measures. A calendar date is one projection of that graph, used where the outside world needs a date, never the frame every view starts from.

## 2. Two kinds of dates, never mixed

- **Commitments**: a date the person sets because something outside depends on it (a release promised, a demo). Few, explicit, shown as set.
- **Forecasts**: a date computed from the graph and the capacity. Shown as a forecast with its basis (lanes, hours a day), recomputed as work lands.

No view asks for a date the work does not need.

## 3. What bounds speed is named, not hidden

In agentic work the bounds are, in order of how often they bite: **the person's attention** (decisions waiting, sittings), **conflicts** (two tasks writing the same files), **build capacity** (slots, compile time), then **the critical path**. Views lead with whichever bound is binding now, with its number: "12 decisions wait on you", "3 tasks blocked on one file", "builds are the bottleneck: 2 slots busy, 4 queued".

## 4. Focus is a budget

Acceleration fails when too much is open at once. Each view keeps the open set small and visible: work in progress per lane, open decisions for the person, the number of open threads in a release. Adding work shows what it pushes out.

## 5. Flow over schedule

Views show flow: what entered, what left, what is stuck and for how long, and the throughput of the last cycles in tasks and agent-hours. A schedule is drawn when it helps a decision, from the same graph.

## 6. The person decides, the system computes

The person states intent, priorities, commitments and judgements. kanbanr computes order, lanes, forecasts and the binding bound, and Claude carries out the edits the person asks for in conversation.

## 7. Evolve by measurement

Batch sizes, hours a day, lane counts and forecasts are calibrated from our own sprints' actuals (recorded per task), not assumed.
