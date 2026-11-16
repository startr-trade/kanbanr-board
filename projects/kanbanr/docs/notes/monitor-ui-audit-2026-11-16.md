# Web monitor audit, as it stands (16 Nov 2026)

This audit is read-only. Nothing was clicked, and nothing was written to the board or the code. The monitor ran on localhost:8083 with writes enabled. The source read was `.claude/worktrees/main/web/src`, and the board was kanbanr's own: 363 items, 1,091 requirements, 1,669 tests, 20 ADRs and 12 releases.

**Method.** Each page was loaded in headless Chromium through the DevTools protocol, with a fresh profile per page and a cold cache.
- **Timing:** the time from navigation to the end of the last request, taken once the network had been idle for 1.5 s. The live `/events` stream is excluded. There are two samples per page.
- **Sizes:** bytes on the wire for each request.
- **Page facts:** the DOM was queried for headings, buttons, unlabelled inputs, item links, font sizes and page height.
- **Screenshots:** full-page captures taken as tiles after the network went idle, then stitched together. They are in `ui-audit/<page>.png`.
- **Route checks:** each `/api` route was also timed with `curl`.

The screenshots show the board's commit identity in activity rows and approvals. Crop that before sharing them outside.

---

## 0. The single biggest finding: every project page loads the whole board, two or three times

`GET /api/projects/kanbanr` returns **4.05 MB**: every item with its full spec, definition, requirements, tests, todo-lists and history. The response is not compressed and sends no cache header. Three things fetch it, independently, on every project page:

1. **The App shell** (`App.tsx`) fetches it only to read `config.cadence.releases`, so it knows whether to show the Releases tab.
2. **The page itself**, even where it needs only milestones (Schedule, Milestones) or nothing at all (Docs, Gantt).
3. **`useBoardIndex`**, which every `Markdown` block uses to link references. It refetches when its copy is more than 5 s old.

So the Feature, Workflow and Charter pages each pull about **12 MB**, and most other project pages about **8 MB**. `useAsync` has no shared cache, and every SSE `changed` tick refetches it all again. A single CLI write while a page is open moves another 4–12 MB.

The Releases page also calls `/releases/<v>/plan` once for every unshipped release, each taking 1.3–2.9 s. `/prepared?state=open` (83 KB) takes 1.4–3.0 s and blocks both Review and Releases.

---

## 1. Page by page

Each page is described under five headings: **what it is for**, **what it shows**, **what it loads**, **what a person can do**, and **problems**.

### Home `/`
- **For:** choosing a project.
- **Shows:** one tile per project, with its description, a pill per state with counts, "Open dashboard →", a Documentation link and the item total.
- **Loads:** `/projects`, 0.7 KB in 160 ms. This is the one lean page.
- **Can do:** open a project, a state list or the docs.
- **Problems:**
  - With one project, the home page is an extra click that says almost nothing.
  - Nothing here says what needs the person: decisions waiting, a release at candidate, red tests, or doctor errors.
  - The state pills are all the same weight, and the no-op states (zero counts) take as much room as Completed 292.
  - The page fills 900 px and leaves about 70% of the screen empty.

### Board `/p/:project`
- **For:** the kanban view of the running sprint.
- **Shows:**
  - a sprint header card with a burndown, a sprint picker, a per-page select and a filter box;
  - three columns, 10 cards per page with a pager;
  - "Other states" pills;
  - "Recent activity" (12 rows).
- **Loads:** 8.1 MB (the project twice), plus readiness at 0.3–0.6 s, activity and sprints. 0.56–1.0 s.
- **Can do:** filter, pick a sprint, page through a column, open a card or a state.
- **Problems:**
  - **The default sprint filter hides how big the board is.** It shows Planned 5 · In Progress 23 · Completed 1 on a board of 363, and nothing says the view is filtered. Home says Completed 292.
  - **The burndown is empty.** "0 of 0 days done", "29 unestimated", a flat line at 0. Only 2 of 363 items carry an estimate, so the chart is noise on this board.
  - **The card hints are cryptic.** "In Progress needs 3, 1 yours", "Completed needs 1" and "ready to complete" do not say what is needed. A plain "no definition" pill sits beside them.
  - **Recent activity is raw log text.** Rows read "edit feature FTR-043" with no title and no link, and every row carries the person's name.
  - **Paging per column** (1/3) hides 13 of the 23 In-Progress items behind a pager.
  - **The page has no h2 for the columns.** Its headings are just "kanbanr" (the h1) and "Recent activity".
  - **On mobile** the three columns stack, so Completed sits about 3,700 px down.

### Feature `/p/:project/feature/:code` (FTR-037, DEF-066)
- **For:** everything about one item.
- **Shows:**
  - the title with chips for status, milestone, release, tasks and kind;
  - Export .md / .json;
  - the Definition: the statement, goal chips, the approval, a "Withdraw approval" button, Sign-offs with History;
  - Zachman what/how/where/when/who/why as six cards;
  - Requirements, each with its EARS kind chip and its tests with kind and state;
  - Lessons, then the Specification as markdown, which brings a **second h1**;
  - Todo-lists, Agents, Activity.
- **Loads:** **12.3 MB** in 13 requests (the project 3×, plus adrs at 88 KB and scopes at 77 KB). 0.96–1.5 s. The page is **12,200–12,600 px** tall.
- **Can do:** export, withdraw an approval, withdraw a sign-off, copy text. With writes enabled the withdraw buttons are live and sit inline with no grouping.
- **Problems:**
  - **The page has no summary up top.** Nothing says "34 requirements, 31 green, 2 red, 1 manual open; design-review signed; docs-folded missing". The evidence is only countable by scrolling through it.
  - **The order is backwards for a reader.** Definition and requirements come first. The Why, Scope and Design live in the spec, below about 6,000 px of tests.
  - **The page has two h1s:** the item title and the spec's own title.
  - **No page index or tabs** for Definition, Requirements, Spec, Design, Tasks and Activity.
  - **Facts the item has but the page does not show:**
    - the ADRs that affect the item, which `/adrs` already returns;
    - the docs in `affects_docs` as a list (they appear only as links inside the spec);
    - its readiness (`/features/<c>/readiness` exists and the page does not call it);
    - its dependencies and dependents;
    - its sprint, its cycle time, and the trace from goal to requirement to test to commit.
  - **Test names in monospace with no wrapping** run very wide. 60 text nodes are under 12 px.
  - **The withdraw buttons are styled as warnings** (outlined amber) but sit beside the approval text. On a writes-enabled monitor one click is a real verdict.

### Review `/p/:project/review`
- **For:** the person's decisions.
- **Shows:**
  - "Decisions here": the mode select with a Change button, then Delegations and "Delegated decisions to review";
  - "No definitions are waiting for agreement";
  - **Manual checks: 80 cards in one column**, each with a requirement, a "Check:" line, and a **filled blue "Passed"** button beside "Failed" and "Add a note";
  - proposed ADRs, when there are any.
- **Loads:** 4.3 MB, of which `/prepared` takes 2.9 s and `/decisions` 1.6 s. **3.0–5.0 s** to settle. 17,200 px tall on desktop and **26,900 px on mobile**. **178 buttons.**
- **Can do:** change the decision mode, mark a check passed or failed, add a note, and approve, ratify, sign off or plan into a release when items are waiting.
- **Problems:**
  - **Before the slow reads finish, the page says "Nothing is waiting for agreement".** The first screenshot, taken at 7 s with a cold cache, showed exactly that, while 80 checks and 86 prepared records were still loading. The page reports empty before it has its data.
  - **80 identical cards, with no grouping, filter or count per item.** Several cards are one item's requirements in a row (FEAT-150 R-1, R-2).
  - **"Passed" is the filled primary button on every card.** With writes on, it is a one-click verdict, sitting 2 px from the next card's.
  - **"Decisions here"** puts mode configuration (rarely changed) above the work.
  - **The mode `<select>` has a visible "Mode" label but a disabled "Change" button.** Nothing says why it is disabled.
  - **Most cards carry no prepared evidence.** The 86 prepared records are matched to rows, but most cards show none, so the person cannot tell what Claude has already prepared.

### Releases `/p/:project/releases`
- **For:** the release pipeline and its notes.
- **Shows:** a 4-column grid of release tiles **in the order they were added** (v0.3.0, v0.2.1, v0.4.0, v0.5.0, v0.6.0, v0.7.0, v0.5.1, …). Each tile holds:
  - state and stage chips, the shipped date, and "n/n finished";
  - every item as a wrapped bullet line;
  - "Release notes" as a `details`;
  - the stage button: "Promote to candidate" ×5 and "Promote to main".
- **Loads:** 8.2 MB in 11 requests, including **6 × `/releases/<v>/plan` at 1.3–2.9 s each**. **3.0–3.8 s** to settle. 6,500 px tall on desktop, 12,400 px on mobile. 156 item links.
- **Can do:** promote, record a gate result, edit notes, remove a release, and confirm or reject prepared records.
- **Problems:**
  - **The candidate that needs the person (v0.6.1) is the last tile.**
  - **Shipped releases fill the first screen.**
  - **Item titles wrap in 230 px tiles.**
  - **Five identical "Promote to candidate" buttons**, with no "what this does" visible unless the tile is expanded.
  - **Stage history is only in a tooltip.**
  - **Tile heights vary from 1 to 53 items**, so the grid leaves large holes.
  - **The tab is hidden until the shell's 4 MB fetch returns,** because it depends on `usesReleases`. In the 7 s cold screenshot the Releases tab was missing from the navigation.

### Workflow `/p/:project/workflow`
- **For:** how the project is configured.
- **Shows:**
  - a Mermaid stage diagram, small, with gate notes as tiny boxes;
  - Stages as cards with gate chips;
  - Cadence (Sprints, Releases);
  - Git model, led by an amber box: "git doctor finds 134 problems";
  - Guard rails as cards (Method, Commits, Diagrams, Coverage, Pushing, Agent scopes).
- **Loads:** **12.4 MB** in 15 requests: the project 3× and `/git/model` twice. `/git/doctor` is 32 KB in 0.68 s. 1.5–2.1 s.
- **Can do:** read only.
- **Problems:**
  - **The diagram is unreadable at 1440 px.** Edges cross, and the labels are about 7 px after scaling.
  - **Every CLI hint is shown inline as code.** This includes `kanbanr config cadence --sprint-length <days>` beside the value. It reads as a manual, not a status.
  - **"134 problems" sits in the middle of the page** with no link to a list. Only 3 of them are shown.
  - **No sprint, release or git-flow diagram, and nothing about where the project is now.** These gaps are FTR-042's own list.

### Gantt `/p/:project/gantt`
- **For:** the schedule.
- **Shows:** one Mermaid gantt chart.
  - **393 lines** in 11 milestone sections.
  - Rows are labelled `kanbanr/FEAT-001`: the project prefix on every row, and **no titles**.
  - 25 undated items are stacked on 2026-06-12.
  - A today line.
- **Loads:** `/gantt` (24.5 KB, 0.3–0.4 s) plus 8 MB of project data that the page does not need, through `Markdown`'s index. 11,200 px tall.
- **Can do:** nothing. There is no zoom, no window and no filter.
- **Problems:**
  - **The sprints and releases are the last two sections**, below every item row (as FTR-043 records), so the timeline is never seen.
  - **Most rows are zero-width ticks**, since items have no start or estimate.

### Schedule `/p/:project/schedule`
- **For:** milestones grouped by the status of their items.
- **Shows:** three cards (Planned, In Progress, Completed). Each lists its milestones with a count chip and "needs MS-…".
- **Loads:** 8.1 MB (the project twice) to draw about 20 links. 0.34–0.47 s.
- **Problems:**
  - **Every milestone appears in two or three cards** (MS-004 is in all three), so the page answers no planning question: no dates, no progress bar, no target.
  - **"Schedule" names a page with no dates on it.**

### Milestones `/p/:project/milestones`
- **For:** the list of milestones.
- **Shows:** one card per milestone, with **every item listed** as code, title and status chip.
- **Loads:** 8.1 MB. 0.4–0.56 s. **12,700 px tall.**
- **Problems:**
  - **The item codes are not links.** The page has 0 links to items.
  - **No progress bar per milestone, no counts in the header, no dates and no collapse.** Completed milestones with 31 items each fill the screen.

### Milestone `/p/:project/milestone/:code` (MS-011)
- **For:** one milestone.
- **Shows:** the title, "Depends on", and the items as cards (26). A readiness hint on each card.
- **Loads:** 8.1 MB plus readiness. 0.6–0.8 s.
- **Problems:**
  - **No progress, burn-up, dates, linked release, retro link or goals served.** 52 text nodes are under 12 px.

### Charter `/p/:project/charter`
- **For:** why the project exists.
- **Shows:**
  - Purpose and Vision;
  - **Goals as cards**, each with its measure and "N items";
  - Non-goals, Stakeholders, Constraints;
  - **Lessons, 46 cards in full.**
- **Loads:** **12.3 MB.** The project is loaded 3×: once by the page, which only counts the items serving each goal, and twice by the index. 0.6–0.7 s. 7,700 px tall.
- **Problems:**
  - **"171 items" on G-5 is not a link,** and there is no breakdown of items open versus done, or requirements proven.
  - **The goals are measured by a "Measure:" sentence, but nothing shows whether the measure is met.**
  - **The 46 lessons**, the most actionable data on the page, are at the bottom, at 12 px, with no filter by tag.

### Docs `/p/:project/docs` and Doc `/docs/file/*`
- **For:** the board's documentation.
- **Shows:**
  - **Docs:** 9 folder tiles (Decisions 20, Design 5, Drafts 1, Guides 1, Notes 8, Proposals 1, Releases 6, Retros 6, Walkthroughs 2), each with an emoji folder icon and "0 folders, 20 docs".
  - **Doc:** rendered markdown with Mermaid, and links resolved to items and docs.
- **Loads:**
  - **Docs:** 4 MB, although the page needs 5.5 KB.
  - **Doc:** 8.2 MB, for 6.8 KB of markdown.
  - Both take 0.27–0.44 s.
- **Problems:**
  - **A folder of ADRs shows file names, not the ADR's status, affects or Zachman columns,** although `/adrs` returns all of it.
  - **Retros and release notes are buried two clicks deep, as plain files.**
  - **A component doc's YAML front matter** (`items`, `adrs`, `covers` in `design/components/walkthrough.md`) is not parsed by `Markdown`, so it renders as text.
  - **There is no search across docs.**
  - **The repository mdBook** (64 pages under `docs/src`) is not reachable from the monitor at all.

### Portfolio `/portfolio`
- **For:** the view across projects.
- **Shows:** "Rollups 87%", with a bar per milestone, and a cross-project board (Not started 31 · In progress 37 · Done 292) with a per-page select.
- **Loads:** 86 KB. 0.28–0.36 s. **This is the only project-level page that loads a lean summary.**
- **Problems:**
  - **Its column names and counts disagree with the Board's:** In progress 37 here against 23 on the Board, and Not started 31 against Planned 44.
  - **The rollup bars have no axis and no labels** beyond the percentage inside each bar.

### Status `/p/:project/state/:state`
- **For:** every item in one state.
- **Shows:** item cards with task badges.
- **Loads:** 8.1 MB. 0.34–0.45 s.
- **Problems:**
  - **This is the only unfiltered item list, and it has no filter, sort or kind breakdown.**

---

## 2. Across the pages

### Navigation
- **The tab bar runs to 9 tabs plus Projects and Portfolio,** with nothing grouping them. Plan (Milestones, Schedule, Gantt), Govern (Review, Workflow, Charter) and Records (Docs) sit side by side.
- **On a 390 px screen the tab bar is clipped at "Schedu"** with no scroll cue. Gantt, Releases, Workflow and Docs cannot be found.
- **There is no global "what needs me now".** Review has no count badge in the tab. Nothing on Home or the Board says that 80 manual checks, a candidate release and 134 git-doctor findings are waiting.
- **There is no search** beyond the Board's filter. There is no command palette and no keyboard shortcut.
- **Many cross-links are missing:**
  - Milestones → items;
  - Charter goal → its items;
  - Schedule → dates;
  - the Releases tile → its retro;
  - ADR → the items it affects.
- **Empty states:**
  - **Home and Review explain themselves well in prose.**
  - **But Review states its empty state before its data has loaded** (see Review above).
  - **The Board's empty column shows "—".**
  - **Gantt has no empty state.** On a board without dates it draws a stacked tick chart.

### Accessibility basics
- **Headings:**
  - Most pages have one h1. Feature has **two**.
  - The Board has no h2 for its columns.
  - Review's manual cards have no headings, so 80 cards cannot be navigated by heading.
- **Contrast (WCAG AA, 4.5:1 for body text):**
  - `--muted` passes in both themes (light 5.5, dark 7.4).
  - The light `--todo` (#8a93a0 on white) is **3.1**, and the dark `--todo` is **3.8**: both **fail** for text.
  - White on the dark accent is **3.2**, which **fails** for the filled tab and the Passed button text in dark mode.
- **Font sizes:** 11 px text appears on the Board (35 nodes), Feature (36–60) and Milestone (52). Chips and hints are 11–12 px across the app. The CSS uses 12 different `font-size` values, mixing px and rem.
- **Focus:** `:focus-visible` outlines are defined for links, buttons, inputs, tabs and cards. But the search, `select`, `.reason` and `.review-reason` inputs set `outline: none` and rely on a border colour change only.
- **Labels:**
  - The Board has one unlabelled input (the filter, which has a placeholder only).
  - The theme toggle is a bare "☾" glyph. It has an aria-label, which was not checked. The pager uses "‹" and "›".
  - Emoji icons ("📄", folder emoji) are not hidden from screen readers.
- **Live updates:** the green LiveDot is shown by colour alone.

### Visual design
- **System:** one stylesheet (648 lines), tokens for colour, and the light theme by default.
- **Consistency:**
  - Page heads are consistent (h1 plus LiveDot).
  - Everything else is page-specific: tiles on Home, Releases and Docs; cards on the Board and Review; tables only on Workflow.
  - 16 of the class names used by Review and Releases have no rule in `styles.css`.
- **Density:** pages are either near empty (Home, Docs, Schedule: 900 px) or enormous. Review is 17,200 px, Milestones 12,700, Feature 12,200–12,600 and Gantt 11,200. No page has a fold-level summary.
- **Colour:** status is carried by chips in muted grey with small text. Green, amber and blue are used for meaning, but red never is: red tests, escaped defects and doctor errors all look the same as neutral chips.
- **Width:** content is capped at 1200 px, except the Board, so a 1440 screen loses 240 px while Releases wraps titles in 230 px tiles.

---

## 3. Top 15 problems, ranked

1. **[all project pages] The whole board (4 MB, uncompressed) is fetched 2–3× per page and again on every live tick.** That is 8–12 MB per page view, while the redesign budget is 50 ms per summary read.
2. **[global] There is no "what needs me now".** 80 manual checks, 86 prepared records, a candidate release (v0.6.1), 134 git-doctor findings, 86 doctor issues (22 errors) and 32 open items without a definition are each hidden on a different page or not shown at all.
3. **[Review] The page says "Nothing is waiting" before its 3–5 s reads finish.** Then it shows 80 ungrouped cards with a primary "Passed" button on each, 178 buttons in all, at 17,000–27,000 px.
4. **[Releases] Releases appear in the order they were added.** The candidate needing action is last, items wrap in 230 px tiles, and 6 sequential plan reads take 1.3–2.9 s each, so the page takes 3–4 s.
5. **[Feature] There is no summary of the item's evidence.** The Why and Design come after about 6,000 px of tests. There are two h1s. Readiness, the ADRs that affect the item, its dependencies and its trace are not shown.
6. **[Board] The default sprint filter shows 29 of 363 items with no notice.** The burndown is empty because nothing is estimated, and the card hints are cryptic.
7. **[Docs/Doc] ADRs, retros, release notes, designs and lessons are files in folders, two clicks deep.** Their structured data (ADR status, affects, Zachman, layer; retro facts; doc front matter) is never shown.
8. **[global] Data the board computes has no page at all:**
   - the flow report: cycle time p50 38 min, p90 1.1 d; 37 of 54 defects escaped (69%); 922 of 1,091 requirements proven;
   - requirement coverage;
   - the critical path, the dependency graph, `ready` and `blocked`;
   - doctor, drift and trace.
9. **[Gantt] 393 rows with no titles, undated items stacked on one day, and the sprints and releases at the bottom.** Unusable, as FTR-043 records.
10. **[Milestones/Schedule] A 12,700 px list whose item codes are not links, and a "Schedule" with no dates.** Every milestone appears in 2–3 groups, and no page shows a milestone's progress.
11. **[mobile] The tab bar clips at "Schedu"** with no way to reach Gantt, Releases, Workflow or Docs. Review is 27,000 px long.
12. **[Charter] The goals show an item count with no link, no proven or open split, and no answer to their own "Measure".** The 46 lessons sit at the bottom.
13. **[Workflow] The stage diagram is unreadable at desktop width.** CLI syntax is inlined into every value, and "134 problems" has no list. There are no sprint, release or branch diagrams.
14. **[a11y] Contrast fails for `--todo` (3.1 light, 3.8 dark) and for white on the dark accent (3.2).** Text of 11–12 px is everywhere. Inputs use `outline: none`. There are no headings on Review's cards.
15. **[global] There is no search, command palette or keyboard shortcut,** and the Board's per-column filter is the only filter. The Portfolio and the Board count the same states differently (In progress 37 against 23).

---

## 4. Timing and data table

The load times are from two cold-cache samples on localhost, with no network throttling. Real latency over a remote link would be dominated by the MB column.

| Page | Load ms (s1 / s2) | KB loaded (API) | API calls | Board fetches (4 MB each) | Item links shown | Page height px | Buttons |
|---|---|---|---|---|---|---|---|
| Home | 162 / 166 | 1 | 1 | 0 | 0 | 900 | 1 |
| Board | 1013 / 561 | 8,125 | 6 | 2 | 16 | 2,342 | 3 |
| Feature FTR-037 | 1205 / 960 | 12,354 | 13 | 3 | 9 | 12,228 | 4 |
| Feature DEF-066 | 1500 / 1034 | 12,343 | 13 | 3 | 7 | 12,581 | 6 |
| Review | 3051 / 5012 | 4,268 | 7 | 1 | 45 | 17,197 | 178 |
| Releases | 3801 / 2996 | 8,201 | 11 | 2 | 156 | 6,527 | 7 |
| Workflow | 1465 / 2145 | 12,357 | 15 | 3 | 0 | 5,143 | 1 |
| Gantt | 899 / 765 | 8,229 | 6 | 2 | 0 (about 370 rows) | 11,246 | 1 |
| Schedule | 337 / 467 | 8,106 | 2 | 2 | 0 (about 20 milestone links) | 956 | 1 |
| Milestones | 563 / 378 | 8,106 | 2 | 2 | 0 (363 items listed, not linked) | 12,742 | 1 |
| Milestone MS-011 | 772 / 611 | 8,120 | 3 | 2 | 26 | 1,306 | 1 |
| Charter | 691 / 600 | 12,288 | 8 | 3 | 0 | 7,716 | 1 |
| Docs | 268 / 284 | 4,058 | 2 | 1 | 0 (9 folders) | 900 | 1 |
| Doc (design/overview) | 444 / 422 | 8,232 | 7 | 2 | 11 | 1,605 | 1 |
| Portfolio | 283 / 358 | 86 | 2 | 0 | 75 | 3,219 | 7 |
| Status (In Progress) | 341 / 445 | 8,106 | 2 | 2 | 23 | 4,579 | 1 |
| Board, 390 wide | 607 / 693 | 8,125 | 6 | 2 | 16 | 3,706 | 3 |
| Review, 390 wide | 1616 / 2019 | 4,268 | 7 | 1 | 45 | 26,930 | 178 |
| Releases, 390 wide | 1782 / 1661 | 8,201 | 11 | 2 | 156 | 12,426 | 7 |

The project's routes, timed with `curl` (time in seconds, size in bytes):

| Route | Time | Size | Notes |
|---|---|---|---|
| `/projects/kanbanr` | 0.12 | 4,149,946 | |
| `/prepared?state=open` | 1.36 | 85,253 | |
| `/decisions` | 0.49 | 74 | |
| `/review` | 0.38 | 2 | |
| `/readiness` | 0.29 | 14,909 | |
| `/gantt` | 0.30 | 24,971 | |
| `/git/doctor` | 0.45 | 32,788 | |
| `/adrs` | 0.003 | 90,058 | |
| `/scopes` | 0.08 | 78,695 | |
| `/manual-tests` | 0.09 | 44,062 | |
| `/lessons` | 0.002 | 26,224 | |
| `/report` | 0.31 | 311 | |
| `/retro` | 0.27 | 32,753 | |
| `/critical-path` | 0.26 | 30,706 | |
| `/doctor` | 0.71 | 13,506 | |
| `/drift` | **48.7** | 37,080 | |
| `/export` | 0.11 | 3,624,178 | |

No page calls `/report`, `/retro`, `/critical-path`, `/doctor`, `/drift` or `/export`.

---

## 5. Shared components and one-offs

- **Used by all 15 pages:** `Loading`, `ErrorBox`, `LiveDot` (from `components/bits.tsx`), the `useAsync` and `useLiveTick` hooks, and the App shell.
- **Shared by a few pages:**
  - `Markdown` (with Mermaid and the board-reference index) on 7 pages;
  - `FeatureCard` on the Board and Milestone only;
  - `TaskBadge` on Feature and Status;
  - `PreparedPanel` on Review and Releases;
  - `FeatureBadges` on Feature only;
  - `Burndown` on the Board only.
- **One-offs:**
  - **Review: 17 local components in 1,431 lines,** including `Brief`, `ManualChecks`, `DecisionsHere` and the delegation lists.
  - Releases: 6 in 933 lines. Feature: 8 in 660. Workflow: 8 in 402.
  - Schedule, Milestones, Status and Gantt hand-roll their own lists with different markup (`ms-card`, `sched-card`, the `status-*` classes).
- **Missing primitives** that the redesign items all need: tabs with counts, an accordion row, a sortable and filterable table, a stat tile, a progress bar, a timeline, a pill system with a severity scale (red included), a page section index, and a shared data cache keyed by route and invalidated by SSE.

---

## 6. What FTR-038, FTR-041, FTR-042 and FTR-043 already address

**What they cover:**
- **FTR-038 (Review):**
  - decision groups as tabs with counts, opening on the largest group;
  - selection within a group, with an ask-first confirmation;
  - inline evidence in accordion rows, and disabled rows that say why;
  - stale and lapsed pills, a filter and sort, and the state in the URL;
  - narrow-screen layout, and components shared with Releases.
  - This covers problem 3, apart from the false empty state.
- **FTR-041 (Releases):** Current, Planned and Released tabs; newest first; accordions with a full-width item table; the next-step button and a stage stepper in the header; tag, CI and notes on demand; the URL state; mobile columns. This covers problem 4.
- **FTR-042 (Workflow):** generated item-flow, sprint-cycle, release-pipeline, git-model and guard-rail diagrams, each marking where the project is now, with stage counts. This covers problem 13.
- **FTR-043 (Plan):** one Plan page replaces Gantt and Schedule. It has Current, Planned and Past tabs, a window around today, sprints and releases as rows, and items drawn in their sprint's dates. This covers problem 9 and half of problem 10.
- **All four (load only what is shown):**
  - a counts-first summary read;
  - one slice per tab, and bodies fetched on demand;
  - live updates per slice;
  - a budget of 50 ms for the summary, 150 ms for a slice and 300 ms to first draw.
  - This addresses problem 1 **for those four pages only**.

**What none of them covers:**
- **The shell's and `useBoardIndex`'s 4 MB fetches.** Every page pays them, the redesigned four included, unless the shell and the reference index move to a small `/summary` or `/index` route. Response compression (gzip) and ETag or caching are also missing.
- **A global "needs me now"** (problem 2): an inbox or badge in the shell, and a project overview on landing.
- **The Feature page** (problem 5), **Board** (problem 6), **Charter** (problem 12), **Milestones and the Milestone page** (problem 10, the parts that are not the Plan), **Docs and Doc** (problem 7), **Status** and **Portfolio** (problem 15's count mismatch).
- **A home for the data that has no page** (problem 8): the report, coverage, retros, ADRs as a register, lessons, doctor, drift, trace, critical path and ready/blocked.
- **Search, a command palette and shortcuts** (problem 15).
- **Navigation on mobile** (problem 11), and grouping of the tabs.
- **The accessibility fixes** (problem 14): contrast tokens, a minimum font size, focus on inputs, heading structure.
- **A design-system pass:** type scale, spacing, a red severity colour, and the 16 unstyled classes.
- **Review's false empty state while loading.** It is not in FTR-038; the loading and empty states need to be separate.

---

## 7. Inventory: everything kanbanr knows about a project, and where the monitor shows it

This was added at the person's request. **Depth** is the number of clicks from the project's Board. **Richness** is how much of the data the monitor actually shows: none, thin, partial or full. The counts are from this board on 16 Nov 2026.

| # | Data | Source (file / CLI / route) | Count on this board | Shown on | Depth | Richness |
|---|---|---|---|---|---|---|
| 1 | Item **Design** sections | spec markdown `## Design` (`/projects/:p` → `specification`) | 157 items have one | Feature (inside the spec, below the requirements) | 2 + scroll about 6,000 px | Partial: rendered, but not findable or listable; no "items lacking a Design" |
| 2 | Design docs (board) | `docs/design/*.md` (`/docs`, `/docs/content`) | 5 + `design/components/` | Docs → Design → doc | 3 | Thin: a file list |
| 3 | **Component docs and their front matter** (`items`, `adrs`, `covers`) | `docs/design/components/*.md` | 1 (walkthrough) | Doc page; front matter not parsed | 4 | None for the front matter |
| 4 | **ADRs** (status, date, deciders, affects, driven_by, zachman, layer, decided_origin) | `kanbanr adr list`, `/adrs` (88 KB, already loaded by 3 pages) | 20 accepted | Docs → Decisions (files); Review only when one is proposed | 3 | Thin: no register, no status, affects, Zachman or layer columns, no link from an item to its ADRs |
| 5 | Board docs and notes (notes, proposals, drafts, walkthroughs) | `docs/**` (`/docs`) | 8 + 1 + 1 + 2 | Docs folders | 2–3 | Thin: no dates, no search, no "linked from" |
| 6 | **Repository guides (the mdBook)** | `docs/src/**` (64 pages) in the code repository | 64 | **Nowhere** (FTR-004, planned, reads repository docs at a position) | — | None |
| 7 | **Retros** | `kanbanr retro`, `/retro` (32 KB of facts: scope growth, defects, cycle time, rework, evidence, estimates), `docs/retros/*.md` | 6 written; facts for every milestone and sprint | Docs → Retros (written files only); `/retro` unused | 3 | Thin: no facts view, no "retro due" |
| 8 | Releases and notes | `/releases`, `/releases/:v/notes`, `docs/releases/*.md` | 12 releases, 6 notes | Releases page; Docs → Releases | 1–3 | Partial: notes duplicated in two places |
| 9 | **Lessons** (confidence, tags, source item) | `kanbanr lessons`, `/lessons`, `/lessons?for=` | 46 | Charter (bottom, all 46); Feature (per item) | 1 + scroll; 2 | Partial: no filter by tag, no "lessons for what I am about to do" |
| 10 | **Zachman per item** (what, how, where, when, who, why) | `definition.zachman` | 285 of 285 defined items, all six answered | Feature (six cards); Review brief | 2 | Full per item; **nothing across items** (no matrix, no gaps) |
| 11 | **Zachman per ADR** (`zachman`) and per component doc (`covers`) | `/adrs`, doc front matter | 20 ADRs, 1 doc | **Nowhere** | — | None: no coverage grid of ADRs and docs against the six columns |
| 12 | **TOGAF layer** | ADR `layer` (e.g. logical); items have **no** TOGAF layer or phase field; the process is not TOGAF here (`config.method` only carries `chosen_at`) | 20 ADRs | **Nowhere** | — | None. The item-level TOGAF layer and phase **does not exist as data** yet: a gap in the data model, not only in the UI |
| 13 | **EARS requirement kinds** | `definition.requirements[].kind` | 1,054 functional, 37 nfr | Feature (a chip per requirement) | 2 | Thin: no counts per project, milestone or release |
| 14 | **Quality (ISO 25010) tags** | `requirements[].iso25010`, `scenario`, `violates` | 29 requirements: Reliability 8, Performance efficiency 6+2, Compatibility 5, … | Feature, Review | 2 | Thin: no quality view. The data has a casing split ("Performance efficiency" and "Performance Efficiency") |
| 15 | **Tests per requirement by kind and state** | `requirements[].tests[]` (`kind`, `state`, `checked_rev`) | 1,669 tests: green 1,325, planned 276, red 68; unit 1,001, integration 370, manual 265, e2e 26, walkthrough 7 | Feature (per requirement); Review (manual only) | 2 | Partial per item; **no project, milestone or release roll-up, no red list** |
| 16 | **Requirement coverage** (proven by green) | `kanbanr report`, `/report` | 922 of 1,091 (85%) | **Nowhere** | — | None |
| 17 | Stale evidence (green at an earlier revision) | `kanbanr report` | 443 requirements | **Nowhere** | — | None |
| 18 | **Traceability** (goal → item → requirement → test → commit; `why file:line`) | `kanbanr trace`, `kanbanr why`, commit trailers | every item | **Nowhere** (no `/trace` route; `/graph` and `/critical-path` unused) | — | None |
| 19 | **Drift flags** (docs naming what work changed) | `kanbanr drift`, `/drift` (**48.7 s**) | 37 KB of findings | **Nowhere** (the drift in Feature and Review is the spec-changed-since-sign-off kind) | — | None |
| 20 | Texts to settle and lapsed approvals | `/review`, readiness | 0 pending today | Review | 1 | Partial |
| 21 | Doctor (integrity) | `kanbanr doctor`, `/doctor` | 86 issues: 22 errors, 64 warnings (e.g. 32 open items without a definition) | **Nowhere** | — | None |
| 22 | Git doctor | `/git/doctor` | 134 problems | Workflow (3 shown, the rest via CLI) | 1 + scroll | Thin |
| 23 | **Kinds and counts** (feature, defect or bug, chore, docs, spike, refactor) | item `kind` + `config.codes` | feature 96, defect 80 + bug 62, chore 19, docs 14, refactor 4, spike 3, **85 untyped legacy** | a chip on each card | 1 | Thin: no counts anywhere, no filter by kind except typing into the Board's filter |
| 24 | Defects: cost, origin, **escaped** | `kanbanr defect`, `/report` | 54 defects, **37 escaped (69%)** | **Nowhere** | — | None |
| 25 | **Cycle time** and throughput, rework | `kanbanr report` (from history) | p50 38 min, p90 1.1 d, max 13.1 d; rework 8 | **Nowhere** | — | None |
| 26 | Item history (moves, with who and when) | `history[]` | 535 entries | Feature → Activity | 2 | Partial: no timeline |
| 27 | **Sprint burndown** | `/sprints/:s` | 6 sprints (2 closed, 1 active, 3 planned) | Board header (active or picked sprint) | 1 | Thin: empty when nothing is estimated (2 of 363 are); no velocity (the report says 0.0 for SP-001 and SP-002); no past sprints |
| 28 | Milestones and dependencies | `/projects/:p` → milestones | 11 | Milestones, Milestone, Schedule | 1–2 | Thin: no progress or dates |
| 29 | Critical path and dependency graph; ready and blocked | `/critical-path`, `/graph`, `/ready`, `/blocked` | 30 KB, 58 KB | Gantt highlights only | 1 | Thin |
| 30 | **Delegations and decisions mode** | `kanbanr decisions`, `/decisions` | mode monitor; 0 delegations | Review ("Decisions here") | 1 | Full, but placed above the work |
| 31 | **Prepared records** | `/prepared` | 86 open | Review (on matching rows), Releases | 1 | Partial: no list of prepared records |
| 32 | Manual tests waiting | `/manual-tests` | 80 | Review | 1 | Full but ungrouped |
| 33 | Gates (config) and gate results (CI) | `/gates`, `/gate-results` | 5 gates, 0 results | Workflow; Releases panel | 1 | Partial |
| 34 | **Git model facts** (topology, lines, protected branches, branch names, automation) | `/git/model` | — | Workflow | 1 | Full as text, no diagram (FTR-042) |
| 35 | Guard rails | `/guards` | 6 groups | Workflow | 1 | Full as text |
| 36 | Agent scopes | `/scopes`, `/scopes/drift` | 77 KB | Feature → Agents; Workflow | 1–2 | Partial |
| 37 | **Charter goals with the items serving each** | `/charter` plus `definition.goals` | G-5 171, G-0 108, G-3 75, G-6 56, G-2 50, G-1 44, G-4 33, G-7 11 | Charter ("N items", not linked) | 1 | Thin: no item list, no done or open split, no measure status |
| 38 | Approvals and sign-offs history (origin, revision) | `definition.approvals`, `signoffs` | 269 approved, 136 with sign-offs | Feature | 2 | Full per item; no register |
| 39 | Started unapproved (G-3 measure) | `definition.started_unapproved` | 47 | Feature only | 2 | Thin: a G-3 measure with no roll-up |
| 40 | Todo-lists and tasks | `todo_lists` | 1,467 tasks | Feature; a task chip on cards | 1–2 | Partial |
| 41 | Sources and mirrors (imports, GitHub) | `sources` | — | Feature | 2 | Partial |
| 42 | Activity log | `/activity` | — | Board (12 rows), Feature | 1 | Thin: raw messages |
| 43 | Export (md, json) | `/features/:c/export`, `/export` | — | Feature buttons | 2 | Full |

**In short:** of these 43 kinds of data, **12 have no page at all.** Those 12 are:
- the mdBook guides;
- Zachman across ADRs and docs;
- the TOGAF layer;
- requirement coverage;
- stale evidence;
- traceability;
- drift;
- doctor;
- the defect escape rate;
- cycle time;
- the critical path (except as a highlight on the Gantt);
- component-doc front matter.

About 15 more are shown only one item at a time, 2 clicks deep: EARS kinds, quality, tests, Zachman, approvals, history and others. Nothing turns them into project numbers. **The board computes a project-level report (`/report`, 311 bytes, 0.3 s) that no page reads.**

---

## 8. Proposed information architecture

**The aim:** someone landing on a project sees how much the board holds, and what needs them, on one screen. Every number drills down to its list.

### Shell (every page)
- **Group the tabs** into five areas:
  - **Overview** (new, the landing page);
  - **Work** (Board, Items, Milestones);
  - **Plan** (FTR-043's Plan, plus Releases);
  - **Evidence** (Requirements & Tests, Quality, Trace);
  - **Architecture** (ADRs, Components, Zachman/TOGAF, Workflow);
  - **Records** (Docs, Guides, Retros, Lessons, Charter).
- **Mobile:** a menu, or a horizontally scrollable bar with a fade cue.
- **A "Needs you" badge** in the shell, with a count from one small `/projects/:p/attention` read. Clicking it opens a drawer listing:
  - decisions waiting (by FTR-038 group);
  - releases at a stage;
  - red tests;
  - doctor errors;
  - lessons due for review;
  - retros due.
- **A command palette (⌘K or /)** that searches item codes and titles, ADRs, docs, goals and requirements. It is built from one compact index route (codes, titles, kinds, statuses: about 40 KB rather than 4 MB). The same index replaces `useBoardIndex`'s 4 MB fetch.
- **Shortcuts:**
  - `g o` Overview, `g b` Board, `g r` Review, `g p` Plan;
  - `?` lists all shortcuts.
- **Data:** one cached store keyed by route and invalidated per slice by SSE; compressed responses; ETag.

### Project Overview (new; replaces the Board as the landing page)
This is a single screen at 1440×900. It is built from one `/projects/:p/overview` read that joins `/report`, `/coverage`, counts and attention, under 50 ms.
- **Row 1, "Needs you":** up to 5 action cards, each with a count and a one-line "what it is", linking to its Review group or release. The candidate v0.6.1, manual checks 80, prepared 86, doctor errors 22, git-doctor findings 134.
- **Row 2, "Now":**
  - the running sprint, with days left, done/committed and a small burn-up;
  - the release in flight, as a stage stepper;
  - the milestones in progress, as progress bars.
- **Row 3, "How rich the board is":** stat tiles, each a link.
  - Items by kind: feature 96 · defect 142 · chore 19 · docs 14 · spike 3, plus an "untyped 85" warning.
  - Requirements: 1,091, of which 1,054 functional (EARS) and 37 quality, with ISO 25010 tags.
  - Tests: 1,669, with a stacked bar of green, planned and red, and unit, integration, manual, e2e and walkthrough counts.
  - Coverage: 85% proven, 443 stale.
  - Flow: cycle time p50 38 min, p90 1.1 d; rework 8; defects escaped 37 of 54 (69%), in red.
  - Architecture: 20 ADRs (with a mini Zachman heat-strip), 5 design docs, 1 component doc.
  - Records: 6 retros, 6 release notes, 46 lessons, 64 guide pages.
- **Row 4, "Why":** the charter goals as a compact list, each with its items as done/open and its requirements proven, linking to the Goal view.
- **Row 5:** recent activity, humanised ("FTR-043 *One Plan page…* edited"), 8 rows.

### Pages that deserve their own place
- **Requirements & Tests** (Evidence):
  - a table of every requirement: item, ID, EARS kind, ISO tag, test count by kind, state, last checked revision;
  - filters for red, planned, stale, manual, walkthrough and no test;
  - roll-ups per milestone, release and goal;
  - this is where "1,669 tests" lands.
- **Trace:**
  - pick a goal, an item, a requirement or a file;
  - the page shows `kanbanr trace` and `why` as a tree from goal to item to requirement to test to commit, with gaps marked;
  - it needs a `/trace/:id` route (none exists today).
- **ADR register** (Architecture):
  - a sortable table: ID, title, status, date, layer, Zachman columns, affects (linked), driven_by (linked);
  - opens to the ADR body;
  - a proposed ADR links to its FTR-038 group.
- **Components:**
  - the component docs, with their front matter parsed into chips: items, ADRs, covers;
  - a "described as built?" state from drift.
- **Zachman / TOGAF matrix:**
  - rows are what, how, where, who, when and why;
  - the columns show the count of items, ADRs and component docs answering each cell, so gaps are visible;
  - there is a TOGAF layer filter (ADR `layer` today);
  - **the item-level TOGAF layer and phase needs a data field first.** Raise it as a separate item; the UI should not invent it.
- **Quality:** the ISO 25010 characteristics, with their requirements, scenarios and tests. The data needs its casing normalised first.
- **Flow & Defects:**
  - the report over time: throughput, cycle-time distribution and rework;
  - defects by origin, with escape rate and cost;
  - velocity per sprint;
  - a link to each retro's facts (`/retro?sprint=`).
- **Retros:** a list per milestone and sprint, showing the derived facts (scope growth, defects, evidence, estimates) beside the written narrative; "retro due" flags.
- **Lessons:** a filterable list (tag, confidence, source item), with "for the item I am on" linked from the Feature page.
- **Health:** doctor, git doctor and drift in one triage list with severity (red for errors).
  - Drift runs in the background: its route takes 48.7 s, so it needs caching or an async job rather than a page read.
- **Guides:** the mdBook pages, read through FTR-004's repository-doc route, with search.

### The item (Feature) page
- **A summary band at the top:**
  - status, release, sprint and milestone;
  - readiness ("can move to Completed: needs docs-folded");
  - requirements proven (e.g. 31/34), tests by state, approvals and sign-offs as pills;
  - the goals served, linked.
- **Tabs or anchors:** Why & Design (from the spec), Requirements & Evidence, Zachman, Architecture (the ADRs affecting the item, its `affects_docs`, its component docs), Plan (dependencies, dependents, the critical path, history as a timeline), Tasks, Lessons, Activity.
- **One h1.** The spec's own h1 is demoted.
- **Decision buttons** (withdraw) move behind an explicit "Change a decision" control.

### Board, Milestones, Charter and Docs
- **The Board:**
  - a visible filter bar: sprint, kind, milestone, "only mine to decide";
  - a notice when a filter hides items ("showing 29 of 363 · clear");
  - no per-column paging at this size (virtualise instead);
  - plain-language readiness hints.
- **Milestones** fold into the Plan (FTR-043). Each milestone gets a progress bar, dates, its release, its retro and its goals; its item codes are links.
- **The Charter** becomes the "Why" record. Goals link to a Goal view (the trace from a goal) with their measure and its current value where the data gives one: G-2 from doctor, G-3 from started_unapproved, G-4 from coverage.
- **Docs** stays as the file browser. ADRs, retros, release notes, lessons and component docs are reached through their own structured views, with Docs as the fallback.

### Order of build (fits the wave plan)
1. **Data layer first:**
   - compressed responses;
   - a slim `/index` route for the shell and the markdown index;
   - `/overview` and `/attention` reads;
   - a shared cache.
   
   Without this, every new view inherits the 8–12 MB cost.
2. **The shared primitives** FTR-038, 041, 042 and 043 already call for, plus a stat tile, a progress bar, a severity pill (red) and a matrix.
3. **The Overview and the "Needs you" badge,** followed by the command palette.
4. **The Feature page's summary band and tabs.**
5. **The Evidence views** (Requirements & Tests, Trace), then the **Architecture views** (the ADR register, the Zachman matrix, Components), then **Flow & Defects** and **Retros**.

**Items to raise** (not created; this audit writes nothing):
- the shell and index fetch, and compression;
- the Overview and "Needs you";
- search and the command palette;
- the Feature page redesign;
- the Evidence and Trace views, including a `/trace` route;
- the ADR register and Zachman/TOGAF matrix, plus a decision on an item-level TOGAF field;
- the Flow & Defects and Retros views;
- Health, including async drift;
- accessibility tokens and minimum sizes;
- Review's empty state while loading.
