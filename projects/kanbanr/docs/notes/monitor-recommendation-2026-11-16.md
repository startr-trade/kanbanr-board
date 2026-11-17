---
refs:
- G-1
- G-3
- G-4
- G-5
- G-7
---

# The monitor: a recommendation to redesign it for deciding and planning (16 Nov 2026)

> **For the person, to decide.** This note makes the case for redesigning the web monitor so that a solo developer uses it to decide and plan, and is convinced enough to recommend kanbanr to others. Nothing here is built or filed yet. The numbers come from two studies made the same day:
> - the **benchmark** of 11 PM tools and 8 ALM tools ([notes/monitor-benchmark-2026-11-16.md](/p/kanbanr/docs/file/notes/monitor-benchmark-2026-11-16.md));
> - the **UI audit** of every page on this board, with timings ([notes/monitor-ui-audit-2026-11-16.md](/p/kanbanr/docs/file/notes/monitor-ui-audit-2026-11-16.md)).
>
> The audit's counts are as of its run (363 items, 1,091 requirements, 1,669 tests, 20 ADRs, 12 releases). Some have moved since; v0.6.1, for example, has shipped.

The person's words this answers:

- "I would like to use these pages to make decisions and plan items. Please optimize the look-and-feel as well as contents appropriately for more adoption rate (I need to be convinced before recommending to others)."
- "We have designs, adrs, documentation, guides, retros, releases as well. They are just too hidden. Zachman tracability, TOGAF dimensions of the same, EARS the amount of test cases, statistics on the project requirements, defects, chores etc. ... reflect on what we have and represent it to its fullest potential."
- "The pages are slow because it loads everything. The redesign must load just enough data."
- Releases newest first; Review grouped by decision; one Plan page with Current, Planned and Past.

---

## 1. The verdict in five lines

1. **kanbanr holds more than any lightweight tool, and shows less than most.** It is the only tool in the benchmark with why-this-line, drift on design docs and ADRs, and a git audit trail of the whole project. Yet 12 of the 43 kinds of data it holds have no page at all.
2. **Against the field, its screens are behind on the basics.** It has no "what needs me now", no keyboard, no search, no overview and no coverage view. Linear, Jira and Xray each have these.
3. **The first change: load just enough.** Every project page fetches the whole 4 MB board, uncompressed, two or three times. That is 8–12 MB a view, and Review takes 3–5 s.
4. **The second change: land on a Project Overview** that leads with "Needs you" and "Now", then shows how rich the board is, in numbers that each link to their list.
5. **The third change: make the evidence and the architecture into views**, not files two clicks deep. These are requirements and tests with coverage buckets, the trace, the ADR register and the Zachman/TOGAF matrix. Planning from the pages then becomes a request the person makes and Claude carries out.

---

## 2. What kanbanr has that others don't, and what the monitor must show to prove it

The benchmark checked each claim against public docs (benchmark §5 and §8b).

| kanbanr has | Elsewhere | Verdict | What the monitor must show |
|---|---|---|---|
| **Why this line**: code → requirement → item → goal | Nothing does it. Jira's dev panel stops at issue → commit. | **Unique** | A Trace view: pick a goal, item, requirement or file, and see the tree with its gaps marked. Today the board has no `/trace` route and no page. |
| **Drift on design docs and ADRs** | Polarion, codebeamer, DOORS and Helix flag *suspect links* between requirements. None does it for design docs or ADRs. | **Unique** | Drifted docs in one Health list, each with the upstream change as a diff and two buttons: "still right" and "needs correction". Today drift takes 48.7 s and no page reads it. |
| **A git audit trail of the whole project** | Log4brains takes ADR metadata from git. The ALM tools keep database audit logs. | **Unique** for the whole project in plain files | Every record shows its commit, and a release shows "since candidate": what was added, changed or removed, from the git tag (Tuleap's baseline, at no cost). |
| **Prepared evidence that the person confirms** | Jira Plans' "Review changes" diff; Azure DevOps' per-check results | **Partly unique.** No tool has an agent assemble the evidence and the person confirm it in a batch. | Each waiting decision shows its evidence inline, as checks with ✓ or ✗, selectable within its group ([FTR-038](/p/kanbanr/feature/FTR-038)). |
| **Requirement → test → release traceability** | Xray, Zephyr, Azure Test Plans and every ALM tool | **Not unique**, but unique among lightweight tools. Linear, GitHub Projects, Shortcut, Plane, Taiga, YouTrack and Focalboard have none. | Coverage per requirement in Xray's buckets: proven, failing, not run, and **uncovered** always listed (the gap Zephyr is criticised for). Roll-ups per item, milestone, release and goal. |
| **An AI agent as an actor** | Linear delegates issues to agents, and its agents draft updates and release notes. Height tried "AI-first" and shut down in Sep 2025. | **No longer unique** | The difference is **Claude as the only writer and the person as the only decider**. The monitor shows it: every record says who decided and where ([ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md), [ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md), [ADR-0019](/p/kanbanr/docs/file/decisions/0019-decisions-are-taken-where-the-project-ch.md)). The page's only writes are the person's decisions. |

**The pitch this supports**, for someone the person recommends kanbanr to: *"Your agent keeps the plan, the reasons and the evidence in git. You open one page and see what needs you, decide it in a click, and can trace any line of code to why it exists."* Today the monitor shows the first half of that sentence only if you know where to look.

---

## 3. The data the board holds and the monitor hides

From the audit's inventory (audit §7). Depth is clicks from the Board.

| Data | On this board | Shown today |
|---|---|---|
| Requirement coverage (proven by green) | 922 of 1,091 (85%) | **Nowhere**. `/report` computes it in 0.3 s and no page reads it. |
| Stale evidence (green at an earlier revision) | 443 requirements | **Nowhere** |
| Tests by state and kind | 1,669: green 1,325, planned 276, **red 68**; unit 1,001, integration 370, manual 265, e2e 26, walkthrough 7 | One item at a time, 2 clicks deep. No roll-up and no red list. |
| EARS kinds | 1,054 functional, 37 NFR | A chip per requirement. No counts. |
| Quality (ISO 25010) | 29 requirements tagged | One item at a time. Its casing is split ("Performance efficiency" / "Performance Efficiency"). |
| Traceability, why-this-line | every item | **Nowhere** |
| Drift on docs and ADRs | 37 KB of findings, 48.7 s to compute | **Nowhere** |
| Doctor and git doctor | 86 issues (22 errors); 134 git problems | Doctor nowhere; git doctor shows 3 of 134 |
| Items by kind | feature 96, defect 80 + bug 62, chore 19, docs 14, refactor 4, spike 3, **untyped 85** | A chip per card. No counts, no filter. |
| Defects escaped | 37 of 54 (69%) | **Nowhere** |
| Cycle time, rework | p50 38 min, p90 1.1 d, max 13.1 d; rework 8 | **Nowhere** |
| ADRs as a register | 20 accepted, with status, affects, Zachman and layer | File names in a folder, 3 clicks deep |
| Zachman across ADRs and docs | ADRs answer how 13, where 8, who 7, what 5, **when 2, why 1** (casing also split) | **Nowhere**. Per item only (285 of 285 answer all six). |
| TOGAF layer | ADRs: logical 11, conceptual 4, physical 3, none 2. **Items have no layer or phase field.** | **Nowhere**. For items, the data doesn't exist yet. |
| Component docs' front matter | 1 (`items`, `adrs`, `covers`) | Printed as raw text |
| Retros | 6 written; derived facts for every milestone and sprint | Files 3 clicks deep. The `/retro` facts are unused. |
| Lessons | 46 | All 46 at the bottom of the Charter, at 12 px, with no filter |
| Guides (the mdBook) | 64 pages | **Nowhere** |
| Goals with the items serving them | G-5 171, G-0 108, G-3 75, G-6 56, G-2 50, G-1 44, G-4 33, G-7 11 | "N items", not linked, with no measure status |
| Started unapproved (G-3's measure) | 47 | Per item only |
| Waiting for the person | 80 manual checks, 86 prepared records, a release at candidate | Spread across Review and Releases. Review says "nothing waiting" until its 3–5 s reads finish. |

**In one line:** of 43 kinds of data, 12 have no page, about 15 more are shown one item at a time, and the 311-byte project report that sums them up is read by no page.

---

## 4. The proposed information architecture

The aim: **someone landing on a project sees what needs them, what is happening now and how much the board holds, on one screen.** Every number drills down to its list. Every decision is one or two keys away.

### 4.1 The shell

- **Grouped navigation**, in six areas instead of 9 flat tabs:
  - **Overview** (new, the landing page);
  - **Work**: Board, Items, Milestones;
  - **Plan**: the Plan page ([FTR-043](/p/kanbanr/feature/FTR-043)) and Releases ([FTR-041](/p/kanbanr/feature/FTR-041));
  - **Evidence**: Requirements & Tests, Trace, Quality, Flow & Defects;
  - **Architecture**: ADRs, Components, Zachman/TOGAF, Workflow ([FTR-042](/p/kanbanr/feature/FTR-042)), Health;
  - **Records**: Charter, Docs, Guides, Retros, Lessons.
- **A "Needs you" badge** with one count, read from a small `/attention` route. Clicking it opens a drawer that lists, by kind, what is waiting. Each line links to the exact group or release.
- **A command palette** (⌘K, Ctrl-K or `/`) that finds items, requirements, ADRs, docs, goals and milestones, and runs page actions. It reads the same compact index that replaces the 4 MB fetch.
- **Mobile:** the area menu collapses to one button, with the Needs-you badge always visible. Today the tab bar clips at "Schedu" at 390 px, and Gantt, Releases, Workflow and Docs can't be reached.

```
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│ kanbanr ▾ │ Overview  Work ▾  Plan ▾  Evidence ▾  Architecture ▾  Records ▾ │ ⌘K Search… │ ● Needs you 5 │ ☾ │
└──────────────────────────────────────────────────────────────────────────────────────────┘
                                                                     ┌─ Needs you ──────────────┐
                                                                     │ Decisions                │
                                                                     │   Approve 3      Review › │
                                                                     │   Docs-folded 7  Review › │
                                                                     │   Judgement checks 2  ›   │
                                                                     │ Releases                 │
                                                                     │   v0.7.0 at candidate  › │
                                                                     │ Health                   │
                                                                     │   Doctor errors 22     › │
                                                                     │   Red tests 68         › │
                                                                     │ Records                  │
                                                                     │   Retro due: SP-003    › │
                                                                     └──────────────────────────┘
Mobile (390 px):  ┌ ≡  kanbanr · Overview          ● 5 ┐   ≡ opens the six areas as a list
```

The drawer's counts are illustrative, apart from doctor errors (22) and red tests (68).

### 4.2 The Project Overview: the landing page

In the order the benchmark recommends (benchmark §7): what is waiting, then now, then health, then the record. It comes from one `/overview` read under 50 ms. Everything is derived, and every number is a link.

1. **Needs you**: up to five action cards, each with a count, one line on what it is, and where it goes.
2. **Now**: the running sprint (days left, done against committed, a burn-up), the release in flight as a stage stepper, and the milestones in progress as progress bars. This is the single "now" object every leading tool gives (Linear's current cycle, Jira's active sprint).
3. **What the board holds**: stat tiles for items by kind, requirements by EARS kind, tests by state, coverage, flow and defects, architecture, and records.
4. **Why**: the charter goals, each with its items done against open and its requirements proven.
5. **Recent decisions and ADRs**: a short timeline of the last ADRs, verdicts and releases, written in words ("FTR-043 *One Plan page…* approved"), never raw log lines.
6. **Trends**, behind a disclosure: cycle time p50/p85, cumulative flow, the defect trend. One click away, not on the first screen.

A status note at the top, drafted by Claude and dated, follows OpenProject's "project status" model: the person sees when it was last true.

```
┌ Overview · kanbanr ─────────────────────────────────────────── live · as of <rev>, <time> ┐
│ "SP-003 closes Friday; v0.7.0's walkthrough defects are the last gate." — Claude, <date>  │
├ NEEDS YOU ────────────────────────────────────────────────────────────────────────────────┤
│ ┌ v0.7.0 ─────────┐ ┌ Checks 80 ──────┐ ┌ Prepared 86 ────┐ ┌ Doctor 22 ─────┐ ┌ Git 134 ──┐ │
│ │ at candidate    │ │ judgement tests │ │ ready to confirm│ │ errors (red)   │ │ findings  │ │
│ │ Promote → main ›│ │ Review ›        │ │ Review ›        │ │ Health ›       │ │ Health ›  │ │
│ └─────────────────┘ └─────────────────┘ └─────────────────┘ └────────────────┘ └───────────┘ │
├ NOW ─────────────────────────┬──────────────────────────────┬─────────────────────────────────┤
│ Sprint SP-003  ·  n days left│ Release v0.7.0               │ Milestones                      │
│ d of c done   ▁▂▃▄▆ burn-up  │ ● candidate ─ ○ main ─ ○ prod│ MS-010 ██████░░░░  n%           │
│ Plan ›                       │ 28 items · f finished      › │ MS-011 ███░░░░░░░  n%         › │
├ WHAT THE BOARD HOLDS ────────┴──────────────────────────────┴─────────────────────────────────┤
│ Items 363        Requirements 1,091   Tests 1,669           Coverage 85%      Flow            │
│ feature 96       EARS 1,054           ███████████▒▒▒░        proven 922        p50 38 min      │
│ defect 142       NFR 37               green 1,325            stale 443         p90 1.1 d       │
│ chore 19 docs 14 ISO 25010 29         planned 276  red 68    uncovered ›       escaped 69% ▲   │
│ ⚠ untyped 85 ›                                                                                │
│ Architecture: 20 ADRs ▮▮▮▯▯▯ Zachman · 5 design docs · 1 component   Records: 6 retros ·       │
│ 46 lessons · 64 guide pages · 12 releases                                                     │
├ WHY ─────────────────────────────────────────────┬ RECENT ────────────────────────────────────┤
│ G-5 low friction    171 items ▓▓▓▓▓▓▓░  proven n% │ ADR-0020 accepted                          │
│ G-0 operable        108 items ▓▓▓▓▓▓░░            │ v0.6.1 shipped                             │
│ G-3 reasoning first  75 items ▓▓▓▓▓░░░  47 started│ FTR-043 approved                           │
│ …                                  unapproved ›   │ …                              Activity ›  │
└───────────────────────────────────────────────────┴────────────────────────────────────────────┘
```

The `n`, `d`, `c` and `f` values are placeholders, and v0.7.0's stage and the status note are illustrative (v0.7.0 is not yet at candidate). The rest are the audit's counts.

### 4.3 The item page: a summary band and tabs

Today it is 12,200–12,600 px tall, has two h1s, puts the Why and the Design about 6,000 px below the tests, and does not show readiness, the ADRs that affect it, its dependencies or its trace. It loads 12.3 MB.

- **A summary band** that answers "where is this, and what does it need?" without scrolling: status, sprint, release, milestone; readiness in plain words ("can move to Completed once docs-folded is signed"); requirements proven (e.g. 31 of 34), tests by state as one bar; approval and sign-off pills; the goals served, linked; and the one action that is the person's, if any.
- **Tabs**, each with a count, each its own slice: Why & Design · Requirements & Evidence · Zachman · Architecture (ADRs affecting it, `affects_docs`, component docs) · Plan (dependencies, dependents, critical path, history as a timeline) · Tasks · Lessons · Activity.
- **One h1.** The spec's own title is demoted.
- **Withdraw buttons** move behind a "Change a decision" control. On a page with writes on, one stray click is a real verdict today.

```
┌ FTR-043 · One Plan page joins the Gantt and the Schedule … ─────────────────────────────┐
│ Planned · SP-004 · v0.8.0 · MS-004      Serves G-5 G-1      Approved ✓  Design-review ○  │
│ Requirements 0/9 proven  ▒▒▒▒▒▒▒▒▒ planned     Ready: needs a Design before In Progress │
│                                              [ Plan into … ▾ ]   [ Change a decision ▾ ] │
├──────────────────────────────────────────────────────────────────────────────────────────┤
│ Why & Design │ Requirements 9 │ Zachman │ Architecture 3 │ Plan │ Tasks 0 │ Lessons 2 │ Activity │
├──────────────────────────────────────────────────────────────────────────────────────────┤
│ (the open tab only; the others load when opened)                                        │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

### 4.4 The Evidence and Architecture views

Each is a sortable, filterable table or a matrix over data the board already computes. None invents data. Where data is missing, the view says so and names the item that adds it.

**Evidence**

- **Requirements & Tests.** Every requirement: item, ID, EARS kind, ISO 25010 tag, tests by kind, state, last checked revision. Coverage buckets as filter tabs: *Proven · Failing · Not run · Stale · Uncovered*. Uncovered is always shown, even when zero. Roll-ups per milestone, release and goal. This is where "1,669 tests" lands.
- **Trace.** Pick a goal, item, requirement or file; see goal → item → requirement → test → commit as a tree, with gaps marked red. It needs a new `/trace/:id` route over `kanbanr trace` and `kanbanr why`.
- **Quality (ISO 25010).** Characteristics as rows, with their requirements, scenarios and tests. The tag casing is normalised first.
- **Flow & Defects.** Throughput, the cycle-time distribution, rework; defects by origin with escape rate (69% today, in red) and cost; velocity per sprint, which says plainly when estimates are missing (2 of 363 items carry one).
- **Retros.** One row per milestone and sprint: the derived facts (scope growth, defects, evidence, estimates) beside the written retro, and "retro due" where none is written.
- **Lessons.** Filter by tag, confidence and source item. The item page shows "lessons for this item".

**Architecture**

- **ADR register.** ID, title, status, date, TOGAF layer, Zachman columns, affects (linked), driven by (linked). Opens to the body. A proposed ADR links to its Review group. Backstage's ADR tab and Log4brains' timeline are the models.
- **Components.** The component docs, with front matter parsed into chips (items, ADRs, covers) and a "described as built?" state from drift. kanbanr's own monitor has no component doc yet; this redesign should add `design/components/monitor.md`.
- **Zachman / TOGAF matrix.** Rows are the six interrogatives. Columns count the items, ADRs and component docs answering each cell, so gaps show. A TOGAF layer filter works on ADRs today. **Items have no TOGAF layer or phase field.** That is a data-model decision, raised separately; the UI must not invent it.
- **Health.** Doctor, git doctor and drift in one triage list, by severity, red for errors. Drift appears with the time it was computed (see §7).
- **Guides.** The 64 mdBook pages, read through [FTR-004](/p/kanbanr/feature/FTR-004)'s repository-doc route, with search.
- **Workflow**: [FTR-042](/p/kanbanr/feature/FTR-042)'s generated diagrams, each marking where the project is now.

```
Requirements & Tests                      [ Proven 922 │ Failing n │ Not run n │ Stale 443 │ Uncovered n ]
Filter: kind ▾  ISO ▾  milestone ▾  release ▾  goal ▾   ⌕ code or text           Export CSV
┌──────────┬──────┬──────────┬─────────────┬────────────────────────┬─────────┬───────────┐
│ Item     │ Req  │ EARS     │ ISO 25010   │ Tests (u/i/m/e2e/w)    │ State   │ Checked   │
├──────────┼──────┼──────────┼─────────────┼────────────────────────┼─────────┼───────────┤
│ FTR-030 ›│ R-3  │ state    │ —           │ 2 / 2 / 0 / 0 / 0      │ planned │ —         │
│ DEF-066 ›│ R-1  │ unwanted │ Reliability │ 3 / 1 / 0 / 0 / 0      │ ● green │ <rev>     │
└──────────┴──────┴──────────┴─────────────┴────────────────────────┴─────────┴───────────┘

Zachman / TOGAF                 layer: [ all ▾ ]          ADR counts are from this board today
┌────────┬──────────────┬────────┬─────────────────┐
│        │ Items (285)  │ ADRs   │ Component docs  │
├────────┼──────────────┼────────┼─────────────────┤
│ What   │ 285          │ 5      │ 0               │
│ How    │ 285          │ 13     │ 1               │
│ Where  │ 285          │ 8      │ 1               │
│ Who    │ 285          │ 7      │ 1               │
│ When   │ 285          │ 2  ⚠   │ 0  ⚠            │
│ Why    │ 285          │ 1  ⚠   │ 0  ⚠            │
└────────┴──────────────┴────────┴─────────────────┘   ⚠ cell → the list behind it
```

### 4.5 How FTR-038, 041, 042 and 043 fit

| Item | Its place | What it shares | What the audit adds to it |
|---|---|---|---|
| [FTR-038](/p/kanbanr/feature/FTR-038) Review | Reached from Needs you; groups are the drawer's lines | Tabs with counts, accordion rows, sortable table, filter, ask-first confirm | Keep **loading** apart from **empty**: today the page says "nothing waiting" before its 3–5 s reads finish. One key per verdict (§6). |
| [FTR-041](/p/kanbanr/feature/FTR-041) Releases | Plan area; the Overview's "release in flight" links to it | Tabs, accordions, stage stepper, table | "Since candidate" baseline diff from the git tag. Coverage buckets per release. |
| [FTR-042](/p/kanbanr/feature/FTR-042) Workflow | Architecture area | Diagram frame, severity pills | Git doctor's 134 findings link to Health rather than sitting inline. CLI hints move behind a "how to change this" disclosure. |
| [FTR-043](/p/kanbanr/feature/FTR-043) Plan | Plan area; absorbs Gantt, Schedule and the Milestones list | Tabs, accordions, timeline | Milestone progress bars, dates and linked item codes; pending planning requests drawn on their rows (§5). |

All four already carry the "load only what is shown" rules. The audit's point is that those rules alone don't help while the shell and the markdown index still pull 4 MB on every page. So the data layer comes first (§9).

---

## 5. Planning on the pages: a design option for the person to decide

The person wants to plan on these pages: "plan FTR-044 into SP-004", "move DEF-076 to v0.9.0". Three constraints bound it:
- the CLI is the single writer, and the monitor's write path is reserved for the person's verdicts ([ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md));
- ADR-0016 says `release plan` and `sprint close` are *not* verdicts: planning is Claude's to carry out;
- after a candidate, scope is frozen, and new work goes to the next release.

### The options

| | **A. "Ask Claude" link** | **B. A planning decision, recorded like a verdict; Claude carries it out** | **C. The page applies the move itself** |
|---|---|---|---|
| What happens | The action copies a prepared sentence ("Plan FTR-044 into SP-004") for the person to paste to Claude. | The action records the person's planning decision on the board, stamped as the page's, in one commit. The page shows it as **pending**. Claude sees it at the start of its next turn or session, checks it (dependencies, frozen scope, sprint dates), runs `release plan` / `sprint plan` naming the decision, and the pending mark clears. If Claude can't, it records why, and the page shows "declined: v0.7.0 is at candidate; scope is frozen". | The page calls `release plan` itself; the move is done at once. |
| Single writer | Yes; nothing is written | Yes. The monitor records only the person's decision, as it does for verdicts. Plan state is still written by Claude alone. | **No.** The page becomes a second writer of plan state, racing Claude's own writes. |
| Durable (G-1) | **No.** The intent lives in a transcript until acted on. | Yes. A new session sees the pending decisions in `kanbanr board`. | Yes |
| Who decided is on record (G-3) | Only in the conversation | Yes: the decision names the person and the page, and Claude's change names the decision | Yes, but no check ran before it |
| Claude's checks | Yes, when it acts | Yes, before the change | **Skipped**: frozen scope, dependencies and capacity are not checked |
| Latency | Until the person pastes | Until Claude's next turn; seconds in an open session | Instant |
| Cost to build | ~0.5 agent-day | ~2.5 agent-days, plus an ADR | ~1.5 agent-days, plus reversing part of ADR-0016 |
| On a hosted read-only site ([FTR-030](/p/kanbanr/feature/FTR-030), [FTR-040](/p/kanbanr/feature/FTR-040)) | Hidden | Hidden; pending decisions are shown read-only | Hidden |

### Recommendation: B

B keeps the line the project has already drawn: **the person decides, Claude writes.** It turns a planning wish into a durable, reviewable record, the mirror image of [ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md) (Claude prepares, the person confirms): here the person decides and Claude carries it out. It also gives the Plan page something honest to draw: a dashed "pending" chip on the target sprint or release row until it lands.

The trade-offs to accept:
- **It is not instant.** The move lands at Claude's next turn. In practice the person is talking to Claude while planning, so this is seconds. With no session open, the pending chip says so.
- **A new record kind.** It needs an ADR ("A planning decision is the person's, recorded on the monitor; Claude carries it out") and a guard, so Claude never records one itself.
- **Declines must be clear.** A declined request says why and offers the nearest valid move ("v0.8.0 instead?") as a new request.

The shape:
- Actions: a planning action on selected rows of the Plan page and of a release's item table on the Releases page (not on the Board, which offers no move, and not on the item page), with one target per press, as Review does with one decision per group. A drag on the Plan timeline drafts the same request; it never moves anything by itself.
- Delegating planning is not built: there is no `planning` verdict in a delegation, so each planning decision is the person's ([FTR-049](/p/kanbanr/feature/FTR-049)).

```mermaid
sequenceDiagram
    participant P as Person (monitor)
    participant B as Board (git)
    participant C as Claude (CLI)
    P->>B: "Plan FTR-044 into SP-004": planning decision, origin monitor, one commit
    B-->>P: Plan page shows FTR-044 as pending on SP-004
    C->>B: reads pending decisions (next turn / session start)
    C->>C: checks dependencies, frozen scope, sprint dates
    alt the move is valid
        C->>B: sprint plan FTR-044 SP-004, naming the decision
        B-->>P: pending clears, FTR-044 sits in SP-004
    else the move is refused
        C->>B: records the decline, its reason and the nearest valid move
        B-->>P: the reason, and a one-click new request
    end
```

---

### As built (17 Nov 2026)

Option B was built in [FTR-049](/p/kanbanr/feature/FTR-049) and recorded as
[ADR-0026](/p/kanbanr/docs/file/decisions/0026-a-planning-decision-is-the-persons.md): a page records
`PD-n` as the person's, Claude checks it and carries it out with `--decision PD-n` or declines it
with the nearest valid move. Two differences from the sketch above: the drag source is the item's
row in an opened Plan row and the drop targets are the Plan page's sprint and release rows, not the
timeline's bars; and the date warning fires when an item is due before the sprint ends or the
release's target. The which-release button on the Review page still plans directly.

## 6. Look and feel

**Fixes from the audit**
- **Contrast:** `--todo` fails WCAG AA (3.1:1 light, 3.8:1 dark); white on the dark accent is 3.2:1, on the filled tab and the Passed button. Both move to ≥ 4.5:1.
- **Type:** 12 different font sizes in px and rem, and 11 px text on Board, Feature and Milestone. Use a five-step scale in rem, with 13 px the smallest, for chips too.
- **Density:** pages are near empty (900 px) or huge (Review 17,200 px, 26,900 on mobile). Use single-line rows with properties as pills, in the manner of Linear and GitHub's table. Every page gets a fold-level summary.
- **Colour means something:** red for red tests, escaped defects and doctor errors. Today red is never used, so they look neutral.
- **Width:** the 1,200 px cap goes, so tables get the width and titles don't wrap.
- **Focus and structure:** inputs regain a focus outline; one h1 per page; headings on rows and columns; the live dot gets a text label; emoji icons are hidden from screen readers.
- **Danger is not primary:** "Passed" is a filled primary button on all 80 cards today. Verdict buttons are neutral until a row is selected, and they always ask first.

**Shared components** (one set, used by every page; the audit counts 17 one-off components on Review alone):

| Component | Used by |
|---|---|
| Tabs with counts | Review, Releases, Plan, item page, Evidence |
| Accordion row | Review, Releases, Plan, Retros |
| Sortable, filterable table, with state in the URL and CSV export | Requirements & Tests, ADRs, Lessons, Releases, Board list |
| Stat tile (number, label, link, optional spark) | Overview, Flow & Defects |
| Progress bar (stacked: proven, failing, not run) | Milestones, goals, releases, items |
| Severity pill (info, warn, **error**) | Health, Review, item band |
| Matrix (rows × columns, cells link to lists) | Zachman/TOGAF, Quality, coverage per release |
| Timeline (today line, bands, diamonds, pending chips) | Plan, Recent decisions, item history |
| Stage stepper | Releases, Overview, Workflow |
| Empty, loading and error states | Everywhere |

**Empty states say "Ask Claude to…"**, with a sentence the person can copy, because the person talks to Claude and doesn't type commands:
- Plan, with nothing dated: "Nothing has dates yet. Ask Claude to plan the next sprint."
- Flow, with no estimates: "Velocity needs estimates; 2 of 363 items have one. Ask Claude to estimate SP-004."
- Retros: "No retro for SP-002. Ask Claude to write it from the facts below."

CLI syntax appears only in a "for the terminal" disclosure, never inline as it does on Workflow today.

**Keyboard** (Linear's model, benchmark §4):
- `⌘K` / `Ctrl-K` / `/` opens the palette; `?` lists the keys.
- `g o` Overview, `g r` Review, `g p` Plan, `g e` Evidence, `g a` Architecture.
- `j` / `k` to move, `x` to select, `Enter` to open the evidence.
- One key per verdict in Review's open group: `a` the group's action (approve, ratify, sign off), `s` send back. Each still asks first and names the items.

**Shareable URLs.** Tab, group, filters, sort, open rows and the Plan window all live in the query string (`/p/kanbanr/review?group=docs-folded#DEF-066`). Claude can hand the person a link to exactly the decision it is asking for, and a reviewer on the hosted site can be sent to one release.

---

## 7. Speed: load just enough

### 7.1 The data layer

| Today (audit §0, §4) | Proposed |
|---|---|
| `GET /api/projects/kanbanr` is **4.05 MB**, uncompressed, no cache header | A compact **`/index`** of codes, titles, kinds, statuses, milestones, releases, sprints, ADR and doc titles: **about 40 KB**. The shell, the palette and the markdown link index read it. Requirement text for search loads only when the palette asks. |
| Fetched by the shell (to read one config flag), the page and `useBoardIndex`: **2–3× per page, 8–12 MB** | **One shared client cache** keyed by route, so every component asks the cache, never the network, for data it already holds |
| Each SSE `changed` tick refetches it all: **4–12 MB per CLI write** | **Live updates by slice.** The event names what changed (item codes, doc paths, config), and only open slices that contain it are re-read. |
| No compression | **gzip or brotli** on every JSON response (the assets are already gzipped under [ADR-0009](/p/kanbanr/docs/file/decisions/0009-the-monitor-ships-inside-the-binary-gzip.md)) |
| No caching | **ETag** from the board revision, with `no-cache` revalidation: an unchanged slice costs a 304. The daemon memoises each route per board revision. |
| Pages draw their whole body at once | **Counts first:** `/overview`, `/attention` and each page's summary read return counts only. **Slices per tab** (`?scope=current|planned|past`, `?group=`). **Bodies on demand** when an accordion opens. |
| Releases makes 6 sequential `/plan` calls of 1.3–2.9 s; `/prepared` takes 1.4–3.0 s | Plans and prepared records are part of the slice they serve, computed once per board revision |

### 7.2 Drift in the background

`/drift` takes **48.7 s** today, so no page can call it. It should run in the daemon after a board or code change (debounced), keep its last result per revision, and serve it in under 50 ms, labelled "as of <rev>, <time>" and "recomputing…" while a newer run is going. Overview and Health show the count from the last finished run. The result is derived, so it can be rebuilt at any time; nothing raw is lost.

### 7.3 Budgets

Measured on this board, cold cache, by the same headless method as the audit:

| Read | Budget | Today |
|---|---|---|
| A summary (`/overview`, `/attention`, a page's counts) | **< 50 ms** | n/a; pages pull 4 MB in 0.12 s on the server, then parse 8–12 MB in the browser |
| A tab's slice | **< 150 ms** | Review's reads take 3–5 s |
| First useful draw | **< 300 ms** | 0.56–5.0 s settle, with a false "empty" before |
| API bytes per page view | **≤ 150 KB** compressed (new) | 4–12 MB |
| A live update | **re-reads only open slices** (new) | 4–12 MB |

The charter's "no query engine or pagination for tens of thousands of items" still holds. This scopes reads to the screen; it doesn't page through data.

---

## 8. What not to copy

From the benchmark (§6, §10), each ruled out by the charter or by kanbanr's own model:

- **Inline editing and drag-to-reschedule as writes** (Linear, GitHub Projects, YouTrack). They break single-writer. A drag can at most draft a planning request (§5).
- **A real-time multi-user sync engine** (Linear's local replica and websocket sync). kanbanr's data is already local; speed comes from loading less and caching, not from syncing.
- **Server-side planning sandboxes** (Jira Plans). Git branches already are the sandbox.
- **Approver roles, N-of-M approvals, reviewer rotations, triage on-call** (Jira Service Management, GitHub environments, Linear). The bar is one person.
- **E-signatures with credential re-entry, Part 11 signature objects, audit report packs** (Polarion, Jama, Helix). The person's commit is the evidence; certification is out of scope.
- **Streams, change sets, variants and product lines** (DOORS/ELM, Polarion). They duplicate git and aim at enterprise scale.
- **Composable widget dashboards and report scripting** (Azure DevOps, Polarion LiveReports). One opinionated, derived Overview instead.
- **Licence tiers that hide discipline behind "advanced"** (Jira Premium, Linear Business, OpenProject Enterprise). Every view ships to everyone.
- **Team capacity and per-member workload** (Jira Plans). There is one developer. At most, show Claude's queue beside the person's.
- **Portfolio scenarios and cross-team plans.** Enterprise PM is out of scope.
- **"AI-first" at the cost of being the system of record** (Height, shut down Sep 2025). The record is the product; Claude is how it stays current.

---

## 9. Delivery plan

The person wants the monitor redesign in v0.8.0. v0.8.0 already holds **24 items** on the board (`release list`, 16 Nov), including the practice profile ([FTR-033](/p/kanbanr/feature/FTR-033)), the content catalog ([FTR-005](/p/kanbanr/feature/FTR-005)), the design baseline ([FTR-006](/p/kanbanr/feature/FTR-006)), the katalogr link ([FTR-016](/p/kanbanr/feature/FTR-016)), docs at a position ([FTR-004](/p/kanbanr/feature/FTR-004)) and hosting ([FTR-030](/p/kanbanr/feature/FTR-030), [FTR-040](/p/kanbanr/feature/FTR-040)). SP-004 runs 21 Nov – 4 Dec. v0.9.0 (target 18 Dec) holds the system atlas ([FTR-014](/p/kanbanr/feature/FTR-014)), design review in context ([FTR-007](/p/kanbanr/feature/FTR-007)), why's full history ([FTR-010](/p/kanbanr/feature/FTR-010)) and framework evidence ([FTR-029](/p/kanbanr/feature/FTR-029)). Those are the natural neighbours of the Evidence and Architecture views.

### The order

```mermaid
flowchart LR
    A[1 · Data layer<br/>new DEF] --> C[2 · Shared components<br/>+ tokens + a11y]
    B[1b · Background drift] --> F
    A --> E[2 · Grouped + mobile nav]
    C --> F[3 · Overview + Needs you]
    C --> R38[4 · FTR-038 Review]
    C --> R41[4 · FTR-041 Releases]
    C --> R42[4 · FTR-042 Workflow]
    C --> R43[4 · FTR-043 Plan]
    R43 --> G[4 · Planning decisions]
    F --> H[5 · Item page band]
    A --> I[5 · Command palette]
    H --> J[6 · Evidence views]
    J --> K[6 · Architecture views]
    classDef next fill:#eee,stroke:#999,stroke-dasharray: 4 3
    class H,I next
    class J,K next
```

1. **The data layer first.** The 4 MB fetch slows every page, the four redesigned ones included, so it is a defect, not polish. Without it, every new view inherits 8–12 MB.
2. **Then the shared components, the tokens and the accessibility fixes**, so that four page builds don't each invent their own tabs. This keeps to at most four builds in parallel.
3. **Then the Overview and Needs you**, the landing page and the one-screen pitch.
4. **Then the four page items** in parallel, followed by planning decisions on the Plan page.
5. **Then the item page band and the palette.** If SP-004 is full, they open v0.9.0.
6. **Then Evidence and Architecture**, in v0.9.0, built beside the atlas.

### Proposed new items

The codes come when Claude files them. Sizes are agent-days of build and test after the Design is agreed, and are estimates.

| # | Proposed item | One-line scope | Size | Release |
|---|---|---|---|---|
| N1 | **DEF: every project page fetches the whole board, uncompressed, two or three times** (the data layer) | `/index` (~40 KB) for the shell and link index; per-page summary reads; gzip and ETag on JSON; daemon memo per board revision; one shared client cache by route; SSE events that name what changed; loading kept apart from empty | 2.5 | v0.8.0, first |
| N2 | **Drift is computed in the background** | Debounced daemon job after board or code changes; last result per revision, served < 50 ms with its age; "recomputing" state | 1 | v0.8.0 |
| N3 | **Shared monitor components and design tokens** | Tabs with counts, accordion, sortable table, stat tile, progress bar, severity pill, matrix, timeline, stage stepper, empty/loading/error states; a five-step type scale; red severity | 2 | v0.8.0 |
| N4 | **DEF: the monitor fails basic accessibility** | Contrast ≥ 4.5:1 for `--todo` and the dark accent; 13 px minimum; focus outline on inputs; one h1; headings on rows; labels; live-dot text; emoji hidden | 1 | v0.8.0 |
| N5 | **Grouped navigation and mobile navigation** | Six areas with menus; a collapsed menu at narrow widths with the Needs-you badge always visible; nothing clipped | 1 | v0.8.0 |
| N6 | **The Project Overview and Needs you** | `/overview` and `/attention`; the landing page in §4.2's order; the badge and drawer in the shell; Claude's dated status note; humanised recent activity | 3 | v0.8.0 |
| N7 | **Planning decisions from the pages** (option B, if chosen) | "Plan into…" on the item page and selected rows; the decision recorded as the person's with origin monitor; pending chips; Claude carries it out or declines with a reason; an ADR and a guard | 2.5 | v0.8.0 |
| N8 | **The item page: a summary band and tabs** | Band (status, readiness, proven, pills, goals, the person's one action); tabs as slices; one h1; withdraw behind "Change a decision"; ADRs, affects_docs, dependencies shown | 2 | v0.8.0 if room, else v0.9.0 first |
| N9 | **A command palette and keyboard shortcuts** | ⌘K/`/` over the index; `g` jumps; `j/k/x/Enter`; `?` help. Review's verdict keys belong to FTR-038 | 1.5 | v0.8.0 if room, else v0.9.0 |
| N10 | **The Evidence views** | Requirements & Tests with coverage buckets and roll-ups; Trace with a new `/trace/:id`; Quality; Flow & Defects; Retros with facts; Lessons with filters | 5 | v0.9.0 |
| N11 | **The Architecture views** | ADR register; Components with parsed front matter and drift state; the Zachman/TOGAF matrix; Health (doctor, git doctor, drift); Guides through FTR-004; the monitor's own component doc | 4 | v0.9.0, with FTR-014 |
| N12 | **Chore: normalise ISO 25010 tags and ADR Zachman casing** | One pass, plus a check that refuses mixed casing | 0.5 | v0.8.0 |

**An open question for the person, not for a build agent:** should items carry a TOGAF layer and phase? The data doesn't exist today, and the matrix can't show what isn't recorded. It is a data-model decision that fits [FTR-006](/p/kanbanr/feature/FTR-006) (design at several levels) or [FTR-014](/p/kanbanr/feature/FTR-014). Until it is decided, the matrix filters by layer for ADRs only, and says so.

### What it adds up to

| | Agent-days (estimate) |
|---|---|
| New items for v0.8.0 (N1–N7, N12) | 13.5 |
| The four page items (FTR-038 ~3, FTR-041 ~2, FTR-042 ~3, FTR-043 ~3; not yet designed) | ~11 |
| **v0.8.0 monitor work** | **~24.5**, plus N8 and N9 (3.5) if room |
| v0.9.0 (N10, N11) | 9 |

**The honest risk.** That is about 24 agent-days on top of 24 items, in a two-week sprint already carrying FTR-033. With four builds in parallel the critical chain (N1 → N3 → the page items → N7) is about 10–11 working days, so it fits only if little else slips. If v0.8.0 must keep its dates, the lever is **[FTR-042](/p/kanbanr/feature/FTR-042) (Workflow diagrams), which moves to v0.9.0** beside the atlas that reuses them. That saves about 3 days, and N8 and N9 slip with it. The person decides which.

---

## 10. How we'll know it worked

Every measure is derived from raw data the board already keeps (verdict records, history, the walkthrough's captures), so nothing new is logged just to measure.

| Measure | How it's taken | Today | Target |
|---|---|---|---|
| **Time to the first decision** | Walkthrough: open the project cold → first verdict recorded | Review settles in 3–5 s and first says "nothing waiting"; Board → Review → scroll | **< 30 s** from landing, ≤ 3 clicks or keys |
| **Decisions per visit** | Verdict records with origin monitor, grouped into visits by time gap | One click per decision, ungrouped | Higher with each release; a batch of one group is one press |
| **Page weight** | Bytes on the wire per page view, cold, by the audit's method | 4–12 MB | **≤ 150 KB** compressed |
| **First useful draw** | The same method | 0.56–5.0 s | **< 300 ms**; summary < 50 ms; tab < 150 ms |
| **Share of data surfaced** | The audit's 43-row inventory, re-run | 12 with no page; ~15 per item only | **≤ 5 with no page after v0.8.0** (guides, cross-item Zachman, TOGAF, trace, component front matter); **0 after v0.9.0** |
| **Planning on the pages** | Planning decisions recorded, and how many Claude declined | 0 (not possible) | Most planning done from the pages; every decline has a reason |
| **Recommendation readiness** | The person's own judgement, once per release | "I need to be convinced" | The person would show the Overview to someone else |

**One walkthrough step per screen**, added to the release walkthrough ([FTR-037](/p/kanbanr/feature/FTR-037)'s runs), each checking that the page is useful, not merely present:

1. **Overview:** Needs you lists every waiting kind with the right counts; Now shows the active sprint and release; every stat tile opens its list; the API weight is under budget.
2. **Needs-you drawer:** each line opens the exact group or release; the count matches Review.
3. **Review:** loading is shown as loading, never as empty; the largest group opens; `j/k/x/a` decide a group with one confirmation.
4. **Releases:** newest first; the release needing the person is open; the stage stepper is right.
5. **Plan:** Current shows today; a planning decision shows pending, then lands or is declined with a reason.
6. **Item page:** the band answers "what does it need?"; one h1; each tab loads alone.
7. **Requirements & Tests:** the buckets add up to 1,091 (or the count on the day); Uncovered is listed.
8. **Trace:** a goal reaches a commit; a gap shows red.
9. **ADR register and Zachman/TOGAF matrix:** 20 ADRs with status and layer; the "why" and "when" gaps show.
10. **Health:** doctor errors are red; drift shows its age and doesn't block the page.
11. **Mobile (390 px):** every area can be reached; nothing is clipped.
12. **Keyboard and contrast:** every screen works by keyboard alone, and no text is below 4.5:1.

A manual judgement test stays only where a person's eye is the test ([FTR-039](/p/kanbanr/feature/FTR-039)'s rule): one per item, for "does this screen help me decide?"

---

### Affects docs

- [design/overview.md](/p/kanbanr/docs/file/design/overview.md)
- [design/data-flow.md](/p/kanbanr/docs/file/design/data-flow.md): the monitor's reads become index, summary and slice routes
- [design/components/](/p/kanbanr/docs/file/design/components/walkthrough.md): a new `monitor.md` component doc, to be written
- [decisions/0016-verdicts-are-taken-on-the-monitor-never.md](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md): a planning decision, if option B is chosen, sits beside verdicts
- [decisions/0009-the-monitor-ships-inside-the-binary-gzip.md](/p/kanbanr/docs/file/decisions/0009-the-monitor-ships-inside-the-binary-gzip.md): compression extends to API responses

Items: [FTR-038](/p/kanbanr/feature/FTR-038) · [FTR-041](/p/kanbanr/feature/FTR-041) · [FTR-042](/p/kanbanr/feature/FTR-042) · [FTR-043](/p/kanbanr/feature/FTR-043) · [FTR-039](/p/kanbanr/feature/FTR-039) · [FTR-030](/p/kanbanr/feature/FTR-030) · [FTR-040](/p/kanbanr/feature/FTR-040) · [FTR-004](/p/kanbanr/feature/FTR-004) · [FTR-014](/p/kanbanr/feature/FTR-014) · [DEF-034](/p/kanbanr/feature/DEF-034) · [DEF-071](/p/kanbanr/feature/DEF-071) · [DEF-076](/p/kanbanr/feature/DEF-076)

