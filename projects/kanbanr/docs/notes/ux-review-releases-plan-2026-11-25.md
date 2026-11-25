# UX review: what the Releases and Plan pages should show (25 Nov 2026)

Reviewer: UX agent. Inputs: the person's four statements of 25 Nov (quoted in [FTR-116](/p/kanbanr/feature/FTR-116) and [FTR-117](/p/kanbanr/feature/FTR-117)), the v0.8.0 specs and the shipped code in the `line` worktree (ReleasesPage, ReleaseBody, ReleaseActions, PlanPage, FlowPanel). Principles applied: [FTR-074](/p/kanbanr/feature/FTR-074) (simple on top, detail one click away, quiet when well, every number a door), the planning principles note (work graph is the plan, a date is a projection, lead with the bound that binds), agent-hours not calendar days, dates only where the person sets one.

## 1. Who comes, with what question

The reader is one developer with agents. Two visits matter.
- **Releases page.** The person is cutting or preparing a release. Questions, in order: which release needs me now; what is left in it and what blocks it; what is my next step and may I take it; what shipped last. The page answers "what ships", so it is organised by release and its stages.
- **Plan page.** The person is checking where the work is going. Questions: what binds now (my attention, file conflicts, build slots, the critical path); how many agent-hours are done, running and left; what finishes when, in hours from now; which release or sprint does that put at risk. The page answers "how fast and in what order", so it is organised by the work graph.
- **Board** already answers "what needs me next" per item (lanes and groups, [FTR-078](/p/kanbanr/feature/FTR-078)). **Home/Now** ([FTR-074](/p/kanbanr/feature/FTR-074), [FTR-068](/p/kanbanr/feature/FTR-068)) answers "what binds today". Releases and Plan must not restate these; they link to them.

Why both pages are confusing today: both open on the same three tabs (Current, Planned, Past) and both list sprints and releases, so the person cannot tell which page to use. Releases shows items in a table with the raw status; Plan shows a dated timeline that an agent-driven project cannot fill.

## 2. Releases page

**Pills: Current, Planned, Past** (replacing FTR-041's Current, Planned, Released tabs; same URL param, `tab=`). Open on Current when a release is at a stage, else Planned. Each pill carries its count.
- **Current:** releases at a stage and not shipped. Normally one tile, shown larger (the full tile below plus the stage stepper).
- **Planned:** releases at no stage, lowest version first (the next one to ship leads). Minimal tiles.
- **Past:** shipped or superseded, newest first. Minimal tiles, paged by "show older" after the first six.

**Tile, five facts in order** (minimal tile = facts 1 to 3 and the next step):
1. Version and name.
2. State and stage in one pill ("Stage: candidate", "Planned", "Shipped 14 Nov").
3. Items count with a lane strip: a segmented bar by the Board's rollup (Finished, Building, Ready to move, Blocked or stalled, Waiting on you, Needs definition), each segment a number. This is the rollup the person asked for, in its smallest form.
4. Target (only if the person set one) and, for Current, the stage stepper with date and person of the last stage.
5. The next step: its button and one-line effect, or why it is disabled (R-3 of FTR-041, kept).
Past tiles replace 3 and 4 with "finished N, carried M, superseded by vX".
Tile actions: only the next-step button. Everything else lives on the release page.

**Release page** (`/p/kanbanr/release/<VERSION>`), one screen, top to bottom:
1. Header: version, name, state, target, stage stepper, next-step widget (promote, cut, tag) with its effect and its blocking reason shown once.
2. What binds this release: the blockers in one sentence, each a link (items Blocked or stalled, gates red, sign-offs missing, CI not run). Quiet when none.
3. Items by Board lane: same groups, same order and same pills as [FTR-078](/p/kanbanr/feature/FTR-078) R-3, each group with its count, open for Waiting on you, Ready to move, Agent on it and Blocked or stalled, closed for Building and Finished. Each row: code (link), title, lane pill, tests green of named, sign-off pills, carried-to. The old sortable full table stays as a "Table view" toggle, not the default.
4. Gates and stages: the stage gates and their results, the CI and tag panel (open on demand).
5. Notes: the release notes section (the existing ReleaseNotesSection).
6. Actions widgets: plan items in or out, remove, carry over, supersede, each with what it needs and why disabled. These are today's ReleaseActions, moved from the accordion header.
Past releases show sections 1, 3 (Finished and Carried only), 4 and 5; no action widgets.

**FTR-041 content, keep, move or go**
- Keep: three-way split (renamed), counts, newest-first rule, URL state, per-release lazy reads, next-step button and its reason, notes, CI and tag panels, sign-off pills.
- Move: the item table and the action buttons go from the accordion body to the release page; the stage stepper goes from every header to Current tiles and the release page.
- Go: accordions (tiles replace them), the "Released" label (now Past), the status column as a plain status (the lane pill replaces it everywhere a release lists items).

## 3. Plan page

**Opens on the work graph in agent-hours** for a project whose items carry no dates. Reason: it is the only view such a project can fill truthfully, and it answers the person's question (what binds, what is left, what is on the critical path) without inventing dates. From top to bottom:
1. The bound that binds now, one sentence with its number (owned by [FTR-068](/p/kanbanr/feature/FTR-068), reused here as a link, not rebuilt).
2. Flow strip: agent-hours done, running, left; critical path length and its next task; forecast "N agent-hours from now at 4 lanes" (today's FlowPanel, [FTR-061](/p/kanbanr/feature/FTR-061)).
3. The work graph for the open scope (the running sprint, else the release in progress): tasks as bars on an agent-hours axis, dependency arrows, critical path highlighted, set sprint ends and release targets as the only marked dates.
4. Scope switch: Sprint, Release, Whole plan.
Past and Planned tabs go. A past sprint's planned versus delivered is a Burndown/Report link from the sprint, and the release record is the Releases page's Past pill.

**What the dated Gantt keeps.** Chosen from the project's data, not a setting: when items carry start or target dates, the same view gains a calendar axis (switch "agent-hours | calendar"), set dates drawn solid, forecasts hatched. Milestones appear as bands. A project with no dates never sees the calendar switch's empty state.

**What moves out so pages do not repeat**
- Release rows, targets and stages: to the Releases page. Plan shows a release only as a marker on the graph, linking to its tile.
- Sprint list and sprint planning: stays on the sprint pages and the Board's sprint filter; Plan draws the running sprint only.
- "What needs me": Board and Now.
- Milestone items by status (FTR-043 R-4): Board lanes filtered by milestone.

## 4. Overlap table

Owner marked **OWN**; a dot means it consumes or shows it; blank means not in scope. Sources: the item specs read for this review.

| Capability | 089 | 117 | 068 | 043 | 116 | 061 | 088 | 090 |
|---|---|---|---|---|---|---|---|---|
| Gantt calendar axis (set dates, forecast apart) | OWN | . | | built, replaced | | | | . |
| Agent-hours axis timeline | OWN | . | | | | . | | |
| Open view on work graph for dateless project | . | OWN | | | | | | |
| Critical path computed | | | . | . | | OWN | . | |
| Critical path highlighted on a chart | OWN | . | . | built | | | | |
| Burn, forecast in hours from now | | . | . | | | OWN | | |
| Status "where is the sprint" (done, running, left) | | . | OWN | | | . | | |
| Bound that binds now | | . | OWN | | | | | |
| Dependency drawing (arrows, lags) | OWN | . | | | | | . | |
| Link types, lags, constraints (data model) | | | | | | | OWN | |
| Task effort in h or d, calculated dates | | | | | | | | OWN |
| Board-wide tasks table | | | | | | | | OWN |
| Release roadmap (tiles, stages) | | . | | built, replaced | OWN | | | |
| Sprint strip / running sprint band | . | OWN | | built | | | | |
| Planned vs delivered (past) | | | | built | OWN (Past tiles) | | | |
| Milestone rows | . | | | built | | | | |
| Milestone tiles and pills (Current, Planned, Done) | | | | built as list (FTR-031) | OWN | | | |
| Milestone page with items by lane | | | | | OWN | | | |
| Milestone dependency DAG drawn | | | | | OWN (small, on milestone page) | | . | |
| Milestone as band or marker on the graph | . | OWN | | built | | | | |

Real overlaps: 089 and 117 both specify the Plan page's main chart and both open on the work graph in agent-hours; 117 and 068 both lead with the bound; 043 and 116 both list releases; 061's Flow panel is the first half of 117's view. Items 088 and 090 are data-model and table work with no page conflict.

## 5. Verdict on FTR-089

**Merge FTR-089 into FTR-117.** Both specify one chart on one page with one default (the work graph in agent-hours, calendar as a switch), and the person's own words (20 Nov and 25 Nov) describe the same complaint: a dated Gantt that draws one red line. Keeping both guarantees two designs of one view; a merged item has one design and one page test. The data work stays separate in [FTR-088](/p/kanbanr/feature/FTR-088) and [FTR-090](/p/kanbanr/feature/FTR-090).

Requirements by theme (FTR-089 has no numbered R-ids yet, so by bullet):
- Move to FTR-117: the calendar | agent-hours switch on the Plan timeline; the agent-hours schedule from estimates, links and lanes; calendar mapping by stated capacity shown as forecast apart from set dates; bars with dependency arrows for all four link types, lags and critical path; sprint, milestone and release bands and markers; constraint markers; the UI bar ([FTR-083](/p/kanbanr/feature/FTR-083)) at 1440 and 390 px.
- Goes elsewhere: "and dashboards" on both axes goes to [FTR-068](/p/kanbanr/feature/FTR-068) and [FTR-074](/p/kanbanr/feature/FTR-074) (Now and Home stay in hours, no switch needed); task and item rollups of effort to [FTR-090](/p/kanbanr/feature/FTR-090).
- Dropped: a separate Gantt page ("its own page, or both" open question): the answer is the Plan page only; drawing every task on expand is kept as an open detail inside 117.

## 5b. Milestones page (the person: "milestones can have similar treatment of releases")

**Today.** MilestonesPage is one long list of cards, newest first, each with name, a "depends on" line and a bare list of its items with raw status chips. MilestonePage shows a Depends on list and the items as tiles. No state, no progress, no lanes. [FTR-116](/p/kanbanr/feature/FTR-116) already names the Milestones page in its scope.

**Pills: Current, Planned, Done.** Same pattern and URL param as Releases, so the two pages feel alike. Current: a milestone with at least one item past Planned and not all finished (work is going on). Planned: no item started, including milestones blocked by an unfinished dependency. Done: every item finished or carried out. Use "Done", not "Past", because a milestone is closed by outcome, not by time. Open on Current, else Planned.

**Tile, in order** (minimal tile = 1 to 3):
1. Code and name (goal-level wording, one line).
2. Progress: items finished of total and the same lane strip as a release tile (Finished, Building, Ready to move, Blocked or stalled, Waiting on you, Needs definition).
3. State pill with the single reason that matters ("Blocked by MS-007", "3 items Waiting on you", "Ready: 4 items Ready to move").
4. Agent-hours left on its critical path (from [FTR-061](/p/kanbanr/feature/FTR-061)), never a date; a date only if a release target is set on one of its releases, shown as "ships in v0.9.0".
5. Dependencies in one line: "after MS-007, MS-009" and "unlocks MS-011", each a link.
Done tiles keep 1, 2 and "finished in v0.8.0, v0.8.1" (the releases that carried its items).

**Milestone page** (`/p/kanbanr/milestone/<CODE>`), top to bottom:
1. Header: code, name, goal text, state, progress.
2. What binds it: the first unfinished dependency or blocked item, one sentence, links.
3. Dependencies: a small DAG, direct upstream and downstream milestones only, each node with its state pill; the full graph stays on the Plan page (milestone bands) and [FTR-088](/p/kanbanr/feature/FTR-088) owns link semantics.
4. Items by Board lane, the same component as the release page (same groups, order and pills).
5. Releases: which releases carry its items and how many each, linking to the Releases tiles. This is the milestone's version of the release page's "milestones" view and the only place the two cross.
Actions: few, because the CLI writes. Widgets only for "plan these Ready items into a release" and "open the blocking item"; no promote or cut.

**How it differs from a release tile.** A release is what ships: it has stages, gates, notes, a tag and a next-step button, and its items are a snapshot to cut. A milestone is a goal-level grouping: it has dependencies on other milestones, no stages and no tag, and its items may ship across several releases. So the release tile's stepper, next-step button and CI panel have no milestone counterpart; the milestone tile's dependency line and "ships in" line have no release counterpart.

**Shared component: yes, for the parts that are the same.** One `PillTabs` (pills with counts and URL param), one `ScopeTile` shell (title line, state pill, lane strip, one reason line, one footer slot), and one `ItemsByLane` section serve both pages. The footer slot holds the next step for a release and the dependency line for a milestone; the release page adds Gates and Notes sections, the milestone page adds the DAG and Releases sections. Do not share the page bodies. This also is where the lane strip is written once, from the Board's rollup ([FTR-078](/p/kanbanr/feature/FTR-078)).

**Fifth question for the person (added by this scope).** Is "Done" for a milestone computed (all items finished) or set by the person? Recommended: computed, with a person's "close with carried items" only if items were deliberately carried out; a goal-level marker that needs a manual click will drift.

## 6. Open questions for the person (four on the pages, one on milestones in section 5b)

1. **Does the Plan page lose its Current, Planned and Past tabs?** Recommended: yes. Its scope switch (Sprint, Release, Whole plan) replaces them, and Past moves to the Releases page and sprint reports. Otherwise the two pages keep repeating each other.
2. **Is the Plan page's first view the work graph in agent-hours, with the bound that binds on top?** Recommended: yes; the release roadmap is the Releases page, and the burn is the strip above the graph.
3. **May the release page's default item view be Board lanes, with the old sortable table behind a toggle?** Recommended: yes, since the lane is what the person asked for; the table remains for sorting and export.
4. **Should a Past tile show only the minimal facts and open a read-only release page?** Recommended: yes; Past releases offer no action widgets, only items finished and carried, gates and notes.

## Notes for the design stage
- FTR-116's title and request section still mention "Planned and Released" pills; the later line and its Wanted section say Current, Planned, Past. The title should say Past.
- FTR-041 and FTR-043 are In Progress for v0.8.0; the changes above are v0.9.0 work and leave them as built.
