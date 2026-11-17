# kanbanr monitor: UX, IA and visual-design critique before v0.8.0

Reviewer role: senior information architect and UX/visual designer. Read-only: no code, git or board changes. No decision buttons were pressed.

Evidence: screenshots in `the sitting screenshots folder `. They were taken with headless Chromium through playwright-core, because the snap Chromium `--virtual-time-budget` captures stalled and one returned "Failed to fetch", in `overview-long.png`. The board is `kanbanr` on 8083 at 459e440. The scratch board is `recipe-notes` on 8090. Captures:

- 1440-wide viewport shots, plus full-page shots of long pages.
- Three 390-wide shots: `m-overview`, `m-board`, `m-review`.
- Three dark-mode shots: `dark-overview`, `dark-board`, `dark-review`.

Source read: `web/src/ui/tokens.css`, `ui.css`, `styles.css`, `pages/board/board.css`, `nav.ts`, `reviewGroups.ts` and `pages/review/*`, all in the `line` worktree. The contrast numbers were computed by `palette.py`, which sits beside this file.

---

## 1. Verdict

**Yes, the effort has gone almost entirely into function and truth, and very little into presentation.**

Every screen is correct to a fault. It says exactly what the data says, in full sentences, with the requirement or ID that justifies it. None of the screens is *designed*: no screen decides what matters most, what can wait, or what can be hidden.

The problem is not missing CSS polish. The token file is decent: a 5-step type scale, a 6-step spacing scale, two radii, contrast-checked colours and a gallery. The problem is that **each page is a transcript of its spec**. Requirements are written as sentences, so pages render as sentences. Everything the spec mentions gets equal visual weight. Modern products feel polished because they:

- subtract (one primary thing per screen, the rest behind disclosure);
- align (a shared grid, equal control heights, fixed columns);
- use icons and position, not prose, to carry routine meaning.

The monitor does none of these consistently.

### Root causes

**1. No hierarchy decision per page. Everything is shown at once, at the same weight.**

- `overview-full.png`: a 3230 px page with eleven sections. 25 stat tiles of equal size, including "4 refactor" and "3 spike", carry the same weight as "47 manual checks waiting on you".
- `plan.png`: a full-width paragraph lists "455 tasks have no estimate" with every task ID, about 40 lines of IDs.
- `feature.png`: one item page is **25,953 px tall**.

**2. Prose is used where structure, icons or position should carry meaning.**

- `review-docs.png`: every row starts with "Claude settles N texts first: ask Claude to check them." and ends with "Records the docs-folded sign-off, pinned to the definition and spec as shown". The same sentence repeats 36 times.
- `review-adr.png`: "Keep: it stands. Undo: it is withdrawn" repeats on 81 rows.
- `review-manual.png`: "Do the check, then press Passed or Failed in the row." repeats on every row, but the row shows no Passed or Failed button.
- `workflow.png`: CLI incantations such as `kanbanr config method design --off` sit inline in cards meant for a person who has been told to talk to Claude, not to type commands.

**3. No layout grid and no fixed columns, so nothing lines up** (audit in §4.1).

- `releases.png`: the release stepper starts at a different x on every row (914, 680, 530, 1018 and 1069 px) because it follows the title.
- `review-docs.png`: titles start at x = 60, 368, 371 or 378 depending on the note's length.
- `overview.png`: the five Needs-you tiles are of different widths inside equal tracks, so the gaps are uneven.

**4. The vocabulary is internal, and it changes with the project's process.**

- "Sign off docs-folded", "Delegated decisions", "Ratify", "approval lapsed", "Holding v0.8.0", "Heavy", "Claude settles 3 texts first", "warning untyped", "error defects escaped".
- The kanbanr board names its groups Manual checks and Delegated decisions. The recipe-notes board names the same groups Ratify and Delegations (`r-review.png`).
- The nav puts Charter under "Records" and Workflow under "Architecture". A newcomer cannot predict where anything is.

**5. Components exist but are not enforced, and icons are almost absent.**

- `styles.css` has **338 px literals** and **11 distinct border-radius values**: 4, 6, 8, 10, 12, 20, 50%, `--r-1`, `--r-2`, `--radius` (10 px) and 0. It also has about 30 distinct padding pairs and gaps of 6, 8, 10 and 12 px beside the `--sp-*` scale.
- The token file still carries 9 legacy aliases: `--panel`, `--muted`, `--good`, `--wip` and so on.
- The whole TSX tree uses about 25 glyph characters (→ ▾ ⚠ ✓ ☾ ☀) and 6 SVG files. Status, kind, decision type, agent and person carry no icons at all, so every distinction falls to words or colour.
- Control heights differ on the same toolbar (§4.1).

The owner's bar is pixel alignment and finesse, as in good admin templates. The gap there is real and fixable in a bounded way. Sections 4 and 6 give the concrete grid, control sizes and palette.

---

## 2. Information architecture

### 2.1 Navigation today (`nav.ts`, every screenshot's header)

The top bar reads: `Projects · Portfolio / kanbanr · Overview · Work▾ · Plan▾ · Architecture▾ · Records▾ · [Needs you 92] · v0.7.0 · 754c03aca48f · ☾`

- **Work▾** holds Board, Review, Items and Milestones. Review is the page where the person decides. It sits second inside a dropdown labelled "Work", and it duplicates the "Needs you" button. Two routes to the most important page, and neither is called "Review".
- **Plan▾** holds Plan and Releases. "Plan" sits inside "Plan". Milestones, a planning object, sits under Work instead.
- **Architecture▾** holds Workflow and Baseline. Workflow is process configuration, not architecture. ADRs, the real architecture records, are not in this menu: they are a folder in Docs.
- **Records▾** holds Charter, Docs and Catalog. Charter carries purpose, goals, non-goals and stakeholders. It is the project's *why*, not a record.
- **Evidence** is reserved and empty.
- `Projects · Portfolio` share one bar with project pages. The breadcrumb divider "/" is a faint glyph between them. On a one-project install, Projects redirects to the project.
- Version and commit hash take prime header space; they are footer information.
- At 390 px the theme toggle wraps to a second header row (`m-board.png`).

### 2.2 Proposed structure

Use a **left side nav**, collapsible to icons, with the project switcher at its top. This is the dominant pattern in modern work tools. It scales to the coming Evidence area without dropdowns, and on mobile it becomes a drawer or bottom bar.

| Area | Pages | One job |
|---|---|---|
| **Home** (was Overview) | — | "Is anything waiting on me, and is the work on track?" Answer in one screen, without scrolling. |
| **Inbox** (was Review and Needs you, merged) | groups as sub-entries with counts | Take decisions. The only page with decision buttons. |
| **Board** | — | Where each item stands right now, by lane. |
| **Items** | Items, Milestones | Find any item and slice the backlog. |
| **Plan** | Timeline (was Plan), Releases | What is next and when, including what ships in which release. |
| **Project** | Charter (Goals), Workflow (Process), Baseline, ADRs | Why the project exists and the rules it runs by. |
| **Docs** | Docs, Catalog | Read the written record. |
| *(later)* **Evidence** | — | Proof: tests, coverage, trace. |

"Needs you" should be the Inbox entry's badge, not a second button. Version and commit go to the footer or an About popover.

### 2.3 Overlaps today

| Content | Appears on |
|---|---|
| Sprint progress | Overview "Now", Board sprint card, Plan bottom bar |
| Milestones progress | Overview "Now" bars (unlabelled), Milestones page, Portfolio rollups |
| Goals table | Overview, Charter (twice, with different columns) |
| Recent activity | Overview "Activity", Board "Recent activity" (different formats: bullets vs table) |
| Decisions | Overview "Claude decided…", Overview "Recent decisions and ADRs", Review "Delegated decisions" |
| Release state | Overview "Releases", Releases page, Workflow "Cadence → Releases" list, Charter "The way travelled" |

Rule: each fact gets **one owner page**. Other pages show at most a one-line summary that links to the owner. The Overview should be summaries only. The Board should drop the activity table and link to Activity. The Workflow should drop its release list.

### 2.4 Jargon a newcomer will not understand

| Term (where) | Problem | Suggested |
|---|---|---|
| "Sign off docs-folded" (Review tab, Overview tile) | Internal gate name | "Docs updated?", with a sub-label naming the gate |
| "Delegated decisions" / "Delegations" | Same group, two names across projects | "Decided by Claude", named the same in every project |
| "Ratify" (recipe-notes) / "Manual checks" (kanbanr) | Same concept, two names | "Checks only you can do" |
| "Decisions here: delegated mode" (Review header) | A mode name with no meaning to the person | A status chip, "Claude may decide: approvals, design sign-off", that opens the explanation |
| "Holding v0.8.0 · 24 items, 24 checks" | "Holding" is ambiguous | "Blocking v0.8.0: 24 checks" |
| "warning untyped" / "error red tests" / "error defects escaped" (stat tiles) | The tone word is read aloud as text; it was added as a non-colour cue (StatTile.tsx:23) | An icon (⚠ or ⨯) plus the plain label "untyped items", with the icon's accessible name "warning" |
| "Heavy" / "Filling" (lane insight) | Opaque | A sentence is fine, but drop the pill. Write "WIP is 2.5× last sprint's throughput." |
| "approval lapsed" / "never approved" | OK, but shown twice (known) | Once, as a pill with an icon |
| "0 of 0 days done" | Meaningless when nothing is estimated | Hide it and show "73 items not estimated" (known) |
| "Closest to next stage" (Order select) | Unclear | "Nearly done first" |
| "Read at main @ 981eec4 / item code, commit or position" (Docs) | Power-user control in the page title | Move it into a "Version" popover; default to latest |
| DLG-001, SC-404, R-11, TL-001/T7 | Internal IDs used as primary labels | Show the title; keep the ID as secondary mono text |

---

## 3. Per screen

### Overview (`overview.png`, `overview-full.png`, `r-overview.png`, `dark-overview.png`, `m-overview.png`)

**Works**

- Needs-you leads the page.
- The "Claude decided since you last looked" list is the right idea.
- Dark mode is consistent.

**Fails**

- The Needs-you tiles are of uneven widths on a 5-track grid with uneven gaps. The fifth tile, "3 more in Needs you", has no left accent, so it reads as a different component.
- Ten "new" pills repeat with ten identical ✓ marks. "DLG-001" is meaningless here.
- **The Milestones bars have no milestone names.** Six bars read only "Done 31 · Open 1". This is misleading and useless as shown.
- "What the board holds" has 25 equal tiles. "85 warning untyped" wraps alone onto a second row. In Flow, the "Ask Claude for the flow report. Copy" prompt hangs *outside and below* tiles 2 and 3, which makes tile 1 look taller.
- Goals are repeated from the Charter.
- "Recent decisions and ADRs" is a timeline with one dot labelled "DEF-113 +7" in a 900 px empty band, beside a bullet list. That is the overprinted blob from today's sitting in another form.
- Activity is a raw bulleted list.
- The header line "as of 459e440, 11/18/2026, 12:16:54 AM" uses a US date format, while the rest of the page uses "17 Nov".
- At 390 px the page lays out at **431 px**, which causes horizontal scroll. The goals table squeezes titles to one word per line.

**Change**

- Make the page a 12-column dashboard in three bands.
  - **Band 1, Needs you:** one row of 4 to 5 *action cards* of equal width. Each has an icon, a count, a plain label and a one-line "oldest: 3 d" note, and the whole card is clickable.
  - **Band 2, On track?:** the sprint card, the release card and a named milestones list. Each milestone gets its name, a bar, "31/32" and its due date.
  - **Band 3, Recent:** a merged feed of decisions and activity with avatars (Person or Claude), grouped by day, at most 8 rows.
- Move "What the board holds" to the Items page or an Insights page.
- Drop the goals table here; it lives on the Charter.
- Overlaps FTR-074, which covers the dashboard principles for Home.

### Board (`board.png`, `board-full.png`, `r-board.png`, `dark-board.png`, `m-board.png`)

**Works**

- The lane group idea: waiting on you, ready, blocked, building.
- The count pills in the lane headers.
- The "Show as table" escape hatch.

**Fails**

- **The sprint card takes the first 330 px.** Its burndown is a flat zero line with "0 of 0 days" (known).
- The card's pills mix three tones (grey, blue and amber) with no legend.
- Lanes are not row-aligned. "Last 7 days" sits at y = 585 in Planned and Completed but at y = 678 in In Progress.
- The legend buttons wrap 2+2+1.
- The Waiting group header is truncated ("Waiting on you ·…") while its meta line is cut ("In Progres").
- Each card is about 200 px tall: code, kind, title, bar, "Done 2", "Next: …", a 5-step stepper whose labels wrap ("Tests green" takes two lines), "What is left", the milestone, and "Requirements proven 2 of 2". About 3 cards fit in a viewport.
- **Completed shows as an active lane** (known). Planned shows a large "Nothing here." box while the sprint has 125 items out.
- The "Other states" chips look like filters but are links.
- The Recent activity table at the bottom duplicates the Overview.
- At 390 px the Planned lane is clipped at the right edge, and the header controls stack unevenly.

**Change**

- Collapse the sprint card into a one-line header strip: "SP-004 · 16 Nov → 4 Dec · 18 days left · 0/73 done". Put the burndown in a popover, and show it only when estimates exist.
- Make cards compact, in two densities:
  - **Compact (default, about 72 px):** a kind icon, the code, a two-line title, a mini progress ring, and a "next: Docs" chip.
  - **Comfortable:** today's content.
- Turn the stepper into a single "next gate" chip on the card. Keep the full stepper on the item page.
- Give each lane a fixed header block of equal height across lanes.
- Treat Completed as a done column (collapsed, counts only), or hide it, according to the config.
- Mobile: one lane at a time, chosen by a segmented control.

### Review (`review*.png`, `r-review.png`, `m-review.png`, `dark-review.png`)

**Shared header**

- "A yes is recorded as the person's name." The intent is right, but it is a line of prose. Put the identity in the toolbar as an avatar chip: "Deciding as (initials)".
- "Decisions here: delegated mode" is an opaque disclosure.
- Tab order is fixed, but **the default tab is "the largest group"** (reviewGroups/ReviewPage.tsx:53). Opening /review on kanbanr landed on Delegated decisions (81), not Approve. The landing changes as counts change. It should open on the most urgent group (release-blocking first), or remember the last one.
- An unknown `?group=` value falls back silently to another group: `review-adr.png` shows `?group=adrs` rendering Delegated decisions.
- Each group's help sentence sits on a white band that is full width, while the rows below sit on grey. That is two surfaces for one panel.
- The select-all checkbox is at x = 32 while the row checkboxes are at x = 40.

**Approve** (`review-approve.png`)

- Clean.
- The second line, "Records your approval of the definition as shown (rev `1b205f0`)", shows raw backticks (markdown not rendered) and repeats on every row.
- The right-side "never approved" text is grey, with no icon.
- Proposed: drop the repeated second line and put a one-line summary of the definition there instead. Show "never approved" or "lapsed" as one pill with an icon, once (known: lapsed shows twice).

**Sign off docs-folded** (`review-docs.png`)

- Every row is prefixed by "Claude settles N texts first: ask Claude to check them." That pushes the title to a variable x, and its checkbox is disabled.
- Right-side chips are clipped by "open": "SP-0(", "SF" (rows DEF-075, DEF-090, DEF-091). This is broken rendering.
- Proposed: a **status column** of fixed width (about 160 px) holding the icon and "3 texts to settle". A greyed checkbox carries the explanation in a tooltip. The title always starts at the same x.

**Manual checks** (`review-manual.png`)

- The group header repeats the item title, and the row repeats it again, truncated.
- The requirement text is clipped mid-word against "open".
- "Do the check, then press Passed or Failed in the row" appears where no Passed or Failed button is visible (known: FTR-082).
- **"Select all" shows fully checked while only 12 of 47 rows are selected** (the prepared ones, preselected by `reviewGroups.ts:127`). The primary "Confirm 12" button acts on rows below the fold.
  - The checkbox state is misleading: it must be indeterminate.
  - Whether to preselect at all is an owner decision (§7).
- The group's purpose is unclear (known: DEF-113).
- Proposed:
  - One row per check, not per item, under item sub-headings.
  - Visible inline **Passed** and **Failed** buttons on the row.
  - A pill filter, "Prepared / Not prepared / Release-blocking" (FTR-080).
  - Retired checks behind a toggle (FTR-081).

**Delegated decisions** (`review.png` / `review-adr.png` as rendered)

- The same item appears 2 to 3 times, once per decision: DEF-076 three times, DEF-081 three times.
- Every row repeats "Keep: it stands. Undo: it is withdrawn".
- The meta "approve under DLG-001 on 2026-11-17" is right-aligned prose of variable length.
- Proposed:
  - Group by item, with the decisions shown as chips inside the row ("approved ✓", "design sign-off ✓").
  - "Keep" and "Undo" as row actions on hover or focus.
  - A batch Keep that is reachable but secondary.

**Proposed ADRs**

- Same row pattern.
- It needs a one-line ADR context and a link to the ADR body.

### Plan (`plan.png`)

**Works**

- The Current/Planned/Past tabs.
- The flow numbers.

**Fails**

- It is a wall of bullets. Each task line runs to two or three lines of file paths: "DEF-076/TL-001/T4 T4: openapi.rs: nothing changes there…".
- **Raw markdown** appears: "[FTR-037](/p/kanbanr/feature/FTR-037)" in DEF-034's line.
- "Blocked · 3" is shown as nested bullets.
- "Forecast, in hours from now" is a centred mini-table at a different indent.
- **The 455 unestimated task IDs are dumped as one paragraph.**
- The timeline at the bottom repeats "SP-004 · Sprint 4" twice.

**Change**

- Present it as a table or Gantt: task title, item, state, estimate and a critical-path flag, with a 1-line title and details on expand.
- Replace the dump with "455 tasks have no estimate — show". A link filters the table.
- Render markdown in task titles.
- Bring the timeline to the top.

### Charter (`charter.png`)

**Works**

- Purpose, goals, the way travelled, non-goals, stakeholders and constraints: the right content.
- The goal sparklines.

**Fails**

- The goal chips wrap ("G-" over "1").
- The Proven column wraps "Not yet proven 34" over three lines.
- The goal table has an empty "Horizon" column.
- There are eight small-multiple charts with the same y-axis label "303".
- The lessons list is a 10-row accordion of tags.
- The purpose paragraph is held to a narrow column while the rest of the page runs full width, so the measures are inconsistent.

**Change**

- Use `white-space: nowrap` on ID chips.
- Drop empty columns.
- Show one combined "requirements proven by release" chart with a series selector, or keep the small multiples on a shared axis with a single label.
- Move Lessons to its own page or tab.

### Releases (`releases.png`)

**Works**

- The Planned/Released tabs.
- The per-release accordion.
- The stepper concept.

**Fails**

- The stepper's x position wanders on each row.
- The error "docs/src/SUMMARY.md does not exist on release/v1.1.0 — nothing was changed" is shown **twice**, beside the disabled button and again under "Needs:".
- The top Filter is an unstyled native input (about 20 px tall). The inner Filter is styled (30 px), so two filter styles sit on one page.
- A disabled "Promote v1.1.0 to candidate" sits beside a "Move to v0.8.0" control.
- The order is v1.1.0 first and the in-flight v0.8.0 last.

**Change**

- Use a fixed grid row: version | title | status pill | progress | stepper in a fixed column.
- Put the in-flight release first.
- Show one "blocked because…" callout with an icon.
- Use one filter style.

### Items (`items.png`)

**Works**

- The full filter set.
- Export.

**Fails**

- **The Code column wraps "FEAT-/074"**, which doubles every row's height.
- Eight native selects of different widths.
- The "Requirements proven" header is left-aligned over right-aligned values.
- "0 of 0" and "0" fill the cells instead of a dash.
- There is no row hover state and no sticky header.

**Change**

- `nowrap` the code column and set a min-width.
- Turn the filters into pill multi-selects ("Kind: any ▾"), all 32 px tall.
- Right-align numeric headers.
- Show "—" for not applicable.
- Use 36 px rows (the `--row-h` token exists but is not applied here).
- Make the header sticky.

### Item page (`feature-top.png`, `feature.png` 25,953 px)

**Works**

- The status pills.
- The 5W cards are a strong summary.

**Fails**

- A two-line H1 holding the full title.
- The "Live" dot floats mid-right, unaligned with anything.
- The "Withdraw" button is jammed against ")" with no gap.
- The approval history is shown twice: the pill, then two list lines.
- The page then runs to 26,000 px.
- FTR-050 (a summary band plus tabs) is already filed for this.

**Change**

- Use a summary band: title, status, gate stepper, primary actions on the right.
- Add tabs: Definition · Requirements & tests · Tasks · Docs · History.
- Use a sticky mini-header on scroll.

### Docs (`docs.png`, `docpage.png`)

**Works**

- The folder cards.
- The doc page renders Mermaid well, at a readable measure.

**Fails**

- The folder cards use an emoji folder (📁) as the only icon in the app, and their heights vary.
- "0 folders, 33 docs" is noise.
- The "Read at" control dominates the header.
- On the doc page, prose sits in the left half of a full-width card, with the right half empty.
- There is no table of contents and no "used by items" list.
- A bad path shows raw "404 Not Found: document 'notes' not found" in red, with no way back (`docpage` first capture).

**Change**

- Use a two-column doc layout: content and a right rail with a TOC, linked items and ADRs.
- Make the folder cards a list with counts.
- Give the 404 an empty state with a link back to Docs.

### Workflow (`workflow.png`)

**Works**

- Guard rails as cards.
- The git doctor warning.

**Fails**

- The diagram is a 470 px thumbnail with unreadable 6 px labels.
- The Stages cards are 200 px wide in a 1400 px page.
- CLI commands appear in every card.
- Chips are blue or grey with no stated meaning.
- The Git model section is a key-value list of different widths.

**Change**

- Show the diagram full width, zoomable.
- Lay out Stages as columns that mirror the board lanes.
- Move the CLI commands behind a "How to change" disclosure; the person asks Claude.
- Give each chip a legend, or give it an icon.

### Projects / Portfolio (`projects.png`, `portfolio.png`)

- Projects redirects to the only project. That is fine, but the nav still shows "Projects" as if it were a page.
- Portfolio:
  - The percentage labels sit on dark blue bars.
  - The milestone names are truncated at 140 px ("P4 — Reasoning, evidence and tracea…").
  - A "Now" timeline holds a single bar.
  - The cross-project board is three 1000 px-tall columns of cards, each repeating "kanbanr".
- Change: hide Portfolio with one project, or show a project grid. Drop the per-card project name when there is one project.

### Component gallery (`ui.png`)

- It is good that it exists: both themes, tokens with contrast values.
- It shows the drift, though. The token list has 44 names, about 9 of them aliases. The gallery's components are cleaner than the pages, which hand-roll their own (see the padding and radius inventory). This should become the enforced kit (FTR-046).

---

## 4. Visual design system

### 4.1 Alignment audit (the owner's bar: pixel alignment)

Today there is no layout grid. Pages are flex or grid per section, with ad-hoc widths. Concrete misalignments:

| # | Screenshot | Misalignment |
|---|---|---|
| A1 | overview.png | The five Needs-you tiles have widths of about 128, 150, 128, 128 and 143 px inside equal 235 px tracks, so the gaps run 107 to 85 px. The 5th tile lacks the left accent bar. |
| A2 | overview-full.png | The Flow tiles' "Ask Claude… Copy" sits outside the card, below tiles 2 and 3, so tile bottoms are at three different y values. "85 warning untyped" wraps alone to row 2. |
| A3 | overview.png | Now band: the Sprint card (96 px), the Releases dashed box (114 px) and the Milestones list (about 240 px) have ragged bottoms. The dashed border differs from the solid one beside it. |
| A4 | board.png | Toolbar: the Sprint select (28 px, radius 4), the Order select (28 px) and the Filter input (34 px, radius 8) are three heights and two radii on one line. |
| A5 | board.png / board-full.png | Lane bodies have no shared row structure: "Last 7 days" sits at y = 585 in Planned and Completed and y = 678 in In Progress. The stepper sub-labels sit at two baselines because "Tests green" wraps. |
| A6 | review.png | The select-all checkbox is at x = 32 and the row checkboxes at x = 40. The help band is white on a grey page, flush with the tabs but not with the rows. |
| A7 | review-docs.png | Titles start at x = 60, 368, 371 or 378 (the note's length varies). Right chips are clipped ("SP-0(", "SF") under "open". |
| A8 | review-manual.png | The item title is repeated in the group header (x = 41) and in the row (x = 401). The requirement text is cut mid-word by "open". |
| A9 | releases.png | The stepper's x is 914, 680, 530, 1018 or 1069 per release. The top filter is 20 px tall and the inner one 30 px. The "Needs:" message repeats. |
| A10 | items.png | Code wraps to 2 lines. The numeric header is left-aligned over right-aligned values. Eight selects of different widths, plus a filter row with a different label style. |
| A11 | charter.png | The goal chip wraps ("G-/1"). The Proven column wraps to 3 lines. The purpose paragraph measure (about 600 px) differs from the 80ch prose token used elsewhere. |
| A12 | feature-top.png | "Live" is centred on the 2-line H1. The Export buttons are offset from the pill row. "Withdraw" touches ")" with no gap. |
| A13 | plan.png | The forecast table is indented at x = 22 against the page edge at 14. "SP-004 · Sprint 4" appears twice on the timeline row. |
| A14 | workflow.png | The Stages cards are 200 px wide, so two-thirds of the row is empty. The diagram is boxed at 470 px. |
| A15 | m-overview.png / m-board.png / m-review.png | Content is 431 px wide on a 390 px viewport. The Planned lane and the row disclosures are clipped. The theme toggle wraps to a second header row. |
| A16 | docs.png | The folder cards are unequal in height in a row (190 vs 190 vs 190, but the content baselines differ). The emoji icon baseline differs from the text. |

**Proposed alignment rules**

- **Grid:** a 12-column grid with a 24 px gutter, 24 px page padding (`--page-pad` already exists), and content max 1440 px with centring above that. Prose is held to 72ch, in a column of 8 out of 12 with a right rail.
- **Vertical rhythm:** a 4 px base unit. Every margin and padding is a multiple of 4. Section gap is 32, block gap 16, inline gap 8. Line heights are 20 for 13 and 14 px text, 24 for 16, and 28 for 18 and 22.
- **Control heights:**
  - 32 px for buttons, inputs, selects and pill filters, all `--r-2`.
  - 24 px for chips and pills.
  - 36 px table rows (`--row-h` exists; apply it).
  - Checkboxes are 16 px, centred on the row's first-line midline.
- **Icon/text:** 16 px icons with a 6 px gap beside 14 px text. Icons are vertically centred on cap height (`align-items: center` with the icon `flex: none`).
- **Fixed columns** for every list of decisions or releases: checkbox 32 | status 160 | title 1fr | meta 200 | actions 120. Truncate with an ellipsis and a tooltip; never let text push a column.
- **Card edges:** cards in a row stretch to equal height (`align-items: stretch`). Captions or actions belonging to a card live inside it.
- Enforce all of this through the kit's `Toolbar`, `DataTable`, `Card` and `ListRow` components, plus a lint (the existing check-ui-tokens.mjs, extended) that fails on px literals outside tokens.css.

### 4.2 Type

The scale is fine (13/14/16/18/22). The faults are use, not scale:

- Too much text is set at 13 px muted.
- Bold is used for both headings and item titles in lists, so titles compete with section headings (review-manual.png).
- The H1 is only 22 px, and the item-page H1 runs two lines.

Proposed:

- Add a 28 px display size for Home or page titles only.
- Weights: 600 for headings, 500 for list titles, 400 for body.
- Codes in mono at 13 px, `--text-muted`, never bold.
- Use tabular-nums in all number columns and stat tiles.

### 4.3 Colour system sized to need, WCAG AAA

**Roles the widgets actually require (counted from the screens):**

- **Surfaces, 3:** page bg, surface (cards, panels), raised or alt (table stripes, help bands).
- **Lines, 2:** decorative border, control edge (3:1).
- **Text, 2:** primary, secondary. A third grey is not needed; hierarchy comes from size and weight.
- **Semantic hues, 5:**
  - **error**: failed, red tests, escaped defects, blocked.
  - **warn**: stale, stalled, lapsed, untyped.
  - **ok**: done, passed, proven.
  - **accent/info**: links, focus, selection, "waiting on you", primary button, in progress.
  - **agent**: Claude's actions, delegated decisions, prepared results. This is new: today Claude's acts and the person's look the same.
- **Neutral status, 0 extra:** not started or planned uses secondary text.

Each hue needs 3 tones: **text** (on surfaces and on its own pill), **pill bg** (12% tint) and **mark** (bars, dots, chart lines, borders, at 3:1 or more). Lanes, decision kinds and chart series map onto these 5 hues and neutral; none needs a sixth hue. Board lanes use neutral, accent and ok. Decision kinds are distinguished by icon, not colour. Progress uses ok against neutral. Burndown uses accent for actual and secondary for ideal.

**Total: 7 neutral + 5 × 3 hue + 1 on-accent = 23 tokens, against 44 names today.**

Hue placement, in OKLCH at equal chroma and equal lightness per theme: red 25°, amber 75°, green 150°, blue 260°, violet 305°. The steps are 50°, 75°, 110°, 45° and 80°. They are as even as the fixed semantics allow (red, amber and green are conventional). The teal and cyan gap is deliberate: it is too close to both green and blue to be safe. Equal L means no status shouts louder than another.

**Current tokens fail AAA** (computed by palette.py). All pass AA; none of the coloured or muted text reaches 7:1:

| Theme | Token | On surface | On surface-2 | On its 12% pill |
|---|---|---|---|---|
| light | text-muted #5a6573 | 5.93 | 5.23 | — |
| light | accent #2f5fe0 | 5.48 | 4.83 | 4.63 |
| light | ok #177233 | 6.02 | 5.31 | 5.06 |
| light | warn #875f00 | 5.73 | 5.05 | 4.86 |
| light | error #b3262f | 6.49 | 5.73 | 5.34 |
| light | border-strong #8c8f94 | 3.24 | **2.86** (below 3:1) | — |
| dark | text-muted #9aa3b2 | 6.84 | 6.33 | — |
| dark | accent #5b8cff | 5.51 | 5.09 | 4.65 |
| dark | ok/warn/error | 6.85–6.90 | 6.34–6.38 | 5.69–5.74 |
| dark | border-strong #62666e | 3.02 | **2.79** (below 3:1) | — |

**Proposed palette.** Every text tone is at least 7:1 against bg, surface, surface-2 *and* its own pill. Every mark is at least 3:1 against all surfaces.

Light theme (bg #f6f7f9, surface #ffffff, surface-2 #eef1f5):

| Role | Text | vs surface | vs surface-2 | Pill bg | text vs pill | Mark (≥3:1) |
|---|---|---|---|---|---|---|
| text | #14171d | 17.95 | 15.84 | — | — | — |
| text-2 (secondary) | #3f4752 | 9.40 | 8.30 | — | — | — |
| border-strong / control edge | #7c828b | 3.87 | 3.42 | — | — | — |
| error | #892a29 | 8.65 | 7.64 | #f1e5e5 | 7.04 | #d36d67 |
| warn | #753e00 | 8.59 | 7.58 | #eee8e0 | 7.06 | #ba7f15 |
| ok | #00591b | 8.59 | 7.58 | #e0ebe4 | 7.02 | #439c5b |
| accent / info / link / focus | #1e4a93 | 8.55 | 7.55 | #e4e9f2 | 7.02 | #5c8bda |
| agent (Claude) | #623989 | 8.52 | 7.52 | #ece7f1 | 7.00 | #a279cf |
| on-accent (filled primary button, text #fff on #1e4a93) | — | 8.55 | — | — | — | — |

Dark theme (bg #0f1115, surface #171a21, surface-2 #1d212b):

| Role | Text | vs surface | vs surface-2 | Pill bg | text vs pill | Mark (≥3:1) |
|---|---|---|---|---|---|---|
| text | #eef0f4 | 15.26 | 14.11 | — | — | — |
| text-2 | #b8bfcb | 9.41 | 8.70 | — | — | — |
| border-strong | #6b717c | 3.55 | 3.28 | — | — | — |
| error | #ff9f97 | 8.84 | 8.17 | #332a2f | 7.04 | #aa4f4a |
| warn | #e7af5c | 8.86 | 8.19 | #302c28 | 7.04 | #946000 |
| ok | #79ca8b | 8.82 | 8.15 | #232f2e | 7.01 | #267a40 |
| accent | #8cbbff | 8.84 | 8.18 | #252d3c | 7.02 | #416bb0 |
| agent | #cfa9fb | 8.89 | 8.22 | #2d2b3b | 7.05 | #7f5aa6 |
| on-accent (text #0f1115 on #8cbbff) | — | 9.60 | — | — | — | — |

Notes:

- Focus ring: 2 px of the accent *text* tone with a 2 px offset (8.5:1 or more against the surface).
- The decorative `--border` stays at about 1.3:1 and is never the only edge of a control.
- Red and green marks at equal lightness are confusable for deuteranopes. Every bar segment and dot must also carry a label, icon or pattern (next list).
- The light marks are lighter than the text tones by design. Use the text tone wherever a mark must be read as text.

**Where colour alone carries meaning today:**

1. Progress bars on the Overview Milestones, the Goals tables, the Charter and the Board cards. Green and grey with a dot legend is OK on cards, but the Overview milestone bars have no names at all.
2. The Board LaneBar segments (blue, green, amber, grey). Tiny glyphs (●▶❚◖) help, but they are 8 px and unlabelled in the bar itself.
3. The Board sprint-card pills: grey vs blue ("0 of 0 days done") vs amber ("73 unestimated"), with no meaning stated.
4. The Overview Needs-you tiles' blue left accent (present on 4 of 5, absent on "3 more"), and the StatTile tone borders. The tone word compensates, at the cost of the "warning untyped" wording.
5. The Workflow chips: blue vs grey, with no legend.
6. Links in tables and rows ("open", item codes) are blue with no underline. They are distinguishable only by colour (WCAG 1.4.1 asks for 3:1 against surrounding text plus a non-colour cue on focus or hover).
7. The StageStepper: filled vs hollow circles (shape helps) plus blue vs grey.
8. The Portfolio rollup bars: the percentage sits *inside* dark-blue bars in dark text.

### 4.4 Icons

There are effectively none. Adopt one outline icon set (16 and 20 px, 1.5 px stroke) for:

- item kind (feature, defect, chore, spike, docs);
- status (planned, in progress, done, blocked);
- decision kind (approve, sign-off, manual check, ADR, delegated);
- actor (person, Claude);
- nav areas;
- action buttons (export, copy, filter).

This replaces most of the repeated sentences.

### 4.5 Density, tables vs cards

- Lists of more than 10 things (Review, Items, Plan tasks, Activity) should be tables or list rows at 36 px.
- Cards are only for the Board and Home summaries.
- Today the Review rows are about 50 px with two lines each, and the Board cards are about 200 px.
- Offer a density toggle (compact or comfortable), stored per browser.

### 4.6 Empty, loading and error states

- Empty: "Nothing here." in a large dashed box (board.png Planned), with no guidance.
- Error: a raw "Failed to fetch" (overview-long.png) and a raw "404 Not Found: document 'notes' not found".
- Proposed:
  - One `EmptyState`: an icon, a one-line reason, and one next action ("Ask Claude to plan the sprint" with Copy, which exists already in the gallery).
  - One `ErrorState`: plain words, retry, and details folded away.
  - **Skeletons** in place of "Loading…" text, sized to the final layout so nothing jumps.

### 4.7 Charts

- The burndown is a flat zero line when nothing is estimated (hide it).
- The decision timeline is one overprinted point in a wide band (replace it with a day-grouped feed).
- The eight goal charts all say "303" on the axis (use a shared axis label).
- The Workflow diagram is unreadable at its size.
- Rule: no chart unless at least 2 non-zero points exist. Otherwise show the number and a sentence.

### 4.8 Dark mode

- It is consistent and well implemented (`dark-*.png`).
- The current dark coloured text is about 6.9:1; the table above lifts it to AAA.
- The white "help band" on Review becomes a lighter dark band. That is fine, but the band should be removed in both themes (A6).

### 4.9 Mobile at 390

- Broken: the content is 431 px wide and scrolls horizontally (`m-overview.png`). The board lane is clipped (`m-board.png`). Review rows overflow and the disclosure sits off-screen (`m-review.png`). The header wraps.
- Needs:
  - a bottom tab bar (Home, Inbox, Board, More);
  - one lane at a time;
  - Review rows stacked as two-line rows with an action sheet;
  - tables reflowed to cards.
- This is FTR-047's scope.

---

## 5. Interaction

- **Decision flow on Review.** Today: select, then a group action, then ask first, then confirm. Problems:
  - The selection state is invisible or misleading. Select all reads checked at 12/47.
  - The primary button acts on rows off-screen.
  - Per-row actions are hidden until a row is opened (Passed and Failed, known).
  - Proposed:
    - Per-row inline actions are always visible on desktop, and on hover or focus for secondary ones.
    - A **selection bar** appears at the bottom when 1 or more rows are selected: "12 selected (3 hidden by filter) · Confirm · Reject · Clear".
    - Ask first is a modal that lists the items.
- **Feedback after actions.** Use a toast: "Confirmed 12 checks · Undo" (10 s). Undo maps to the existing withdraw. Today the rows just disappear on the next refresh, and the person cannot tell what happened.
- **Keyboard.**
  - j/k to move, x to select, a/p/f for approve, passed and failed (each still asks first), / to filter, g h / g b / g r to go to pages.
  - A **command palette** (Ctrl-K) for navigation and item lookup by code or title. FTR-051 is filed.
- **Filters.**
  - Replace free-text Filter boxes and native selects with **pill multi-select filters**: "Release: v0.8.0 ×", "Kind: defect, bug", "Prepared: yes".
  - Show the result count in the pill bar, and keep it in the URL.
  - Apply the same component on Review (FTR-080), Items, Releases and Board.
- **Row actions visible vs hidden.** Make the primary verb visible and the rest in an overflow menu (⋯). Never place destructive actions next to "open" without spacing.
- **Progressive disclosure.**
  - Help sentences go behind an ⓘ per group, shown once until dismissed.
  - The CLI commands on Workflow go behind "How to change this".
  - The detail of a Board card goes to the item page.
  - The 455-ID lists go behind "show".

---

## 6. Prioritised improvements

**Effort** is in agent-hours of build, including tests, excluding review. **Must** means v0.8.0 must-fix, for broken, misleading or unsafe output only, since the release is at its gate. **Later** means v0.9.0 or after.

| ID | Problem | Change | Screens | Impact | Effort | Risk | Release |
|---|---|---|---|---|---|---|---|
| UX-1 | Overview milestone bars have no names | Name each bar (milestone title, done/total) | Overview | H | 0.5 | L | **Must** |
| UX-2 | Manual checks "Select all" shows checked at 12/47; Confirm acts on off-screen rows | Indeterminate checkbox; label "12 of 47 selected"; selection bar | Review | H | 1.5 | M | **Must** (the indeterminate state at least); preselection is §7 Q1 |
| UX-3 | Review row right-side chips clipped or overlapped by "open"; requirement text cut mid-word | Fixed meta column with ellipsis and tooltip | Review (docs-folded, manual) | M | 1 | L | **Must** (broken rendering) |
| UX-4 | Plan shows raw markdown links and a 455-ID paragraph | Render markdown in task titles; collapse the list to "455 tasks — show" | Plan | M | 1 | L | **Must** |
| UX-5 | Releases repeats the blocking message twice; two filter styles | Show it once; use the kit filter | Releases | L | 0.5 | L | **Must** (misleading duplicate) |
| UX-6 | Unknown `?group=` silently opens another group; default tab is the "largest" | Unknown key: notice plus first group. Default: the release-blocking group, or the last opened | Review | M | 1 | L | Later (v0.9.0) |
| UX-7 | Known sitting defects: arrow line, Select all crash, filter-hidden count, "0 of 0 days", Completed lane, lapsed twice, timeline blob | Fix as filed | Review, Board, Overview | H | (filed) | — | **Must**, as already triaged |
| UX-8 | 390 px overflow and clipping | Fix overflow (min-width:0 on flex children, wrap toolbars); bottom tab bar later | All | M | 2 (overflow) + 6 (bottom bar, lane switcher) | M | Overflow: Must only if v0.8.0 claims 390 support; otherwise FTR-047 |
| UX-9 | No grid; uneven tiles, toolbars and columns | 12-column grid, 4 px rhythm, 32 px controls, fixed list columns; lint for px literals | All | H | 10 | M | Later |
| UX-10 | Colours fail AAA; colour-only meanings; no agent colour | Adopt the 23-token palette in §4.3; label every bar segment; underline links on hover and focus | All | H | 5 | M (visual churn) | Later |
| UX-11 | No icons; repeated prose per row | Icon set; replace repeated row sentences with icons and tooltips; per-group ⓘ help | Review, Board, Overview, Workflow | H | 8 | L | Later |
| UX-12 | Review rows: duplicates per item, title twice, Passed/Failed hidden | Group rows by item; inline Passed/Failed; pill filters; retired toggle | Review | H | 10 | M | Later (FTR-080, FTR-081, FTR-082) |
| UX-13 | No feedback after decisions | Toast with Undo; selection bar | Review, Item | H | 4 | M | Later |
| UX-14 | Overview is 3230 px of equal-weight tiles | Three-band dashboard; move "What the board holds" to Items or Insights; merge decisions and activity into one feed | Overview | H | 8 | M | Later (FTR-074) |
| UX-15 | Board cards about 200 px; sprint card 330 px | Compact cards; one-line sprint strip; burndown only with estimates | Board | H | 8 | M | Later (FTR-075 if it covers Board, else new) |
| UX-16 | Nav naming and placement (Work, Records, Architecture; Review hidden; Needs you duplicated) | Side nav with Home / Inbox / Board / Items / Plan / Project / Docs | All | H | 8 | M (muscle memory, docs and guides) | Later (FTR-047) |
| UX-17 | Item page 26,000 px | Summary band plus tabs | Item | M | 6 | L | Later (FTR-050) |
| UX-18 | Items table: code wraps, header misaligned, native selects | nowrap codes, right-aligned numeric headers, pill filters, sticky header | Items | M | 3 | L | Later; the nowrap alone is 0.2 h, so take it now if cheap |
| UX-19 | Raw error and 404 strings; "Nothing here." | Kit EmptyState, ErrorState and skeletons used everywhere | All | M | 4 | L | Later (FTR-046) |
| UX-20 | Group names differ by process (Ratify vs Manual checks; Delegations vs Delegated decisions); jargon | One glossary of person-facing labels; process names as secondary text | Review, Overview | M | 3 | L (pack data) | Later |
| UX-21 | Workflow: tiny diagram, CLI in cards | Full-width zoomable diagram; commands behind disclosure | Workflow | L | 3 | L | Later |
| UX-22 | Charter: wrapping chips, empty columns, eight identical axes | nowrap, drop empty columns, shared axis | Charter | L | 2 | L | Later |
| UX-23 | Command palette and keyboard | Ctrl-K palette; j/k/x and decision keys | All | M | 8 | L | Later (FTR-051) |
| UX-24 | Docs: no TOC or rail; emoji folder | Two-column doc with TOC and linked items | Docs | L | 3 | L | Later |

**v0.8.0 must-fix total:** UX-1 to UX-5 come to about 4.5 agent-hours, plus UX-7 as already filed. Everything else is v0.9.0 or later. That is consistent with "a candidate's scope is frozen": UX-1 to UX-5 are defects in shipped v0.8.0 screens, not new scope.

### Proposed board items

**W1. Design foundation: grid, rhythm, AAA palette, icons** (UX-9, UX-10, UX-11, UX-19). Extends FTR-046.

- Scope:
  - A 12-column grid, 4 px rhythm and control-height tokens.
  - Replace the 44 colour names with the 23 roles in §4.3. Light and dark both meet AAA for text, and every non-text part reaches 3:1.
  - Add one icon set and kit `EmptyState`, `ErrorState`, `Skeleton`, `Toolbar`, `ListRow` and `PillFilter` components.
  - Extend the token lint to fail on px literals, hex values and radii outside tokens.css.
- Acceptance:
  - The lint passes with zero exceptions in styles.css.
  - The gallery shows every role with its contrast number, and each number meets its threshold.
  - Every status shown in colour also has an icon or word.
  - A screenshot set of the 10 main pages shows no misalignment from the §4.1 table.

**W2. Review as an inbox** (UX-2 rest, UX-6, UX-12, UX-13, UX-20). Overlaps FTR-080, FTR-081 and FTR-082.

- Scope:
  - Rows grouped by item, with decisions as chips.
  - Inline Passed and Failed buttons.
  - Pill multi-select filters per group.
  - A retired-checks toggle.
  - A selection bar with a hidden-row count.
  - Toasts with Undo.
  - Consistent group names across processes.
  - Default group by urgency.
  - Keyboard: j/k/x and the decision keys, still asking first.
- Acceptance:
  - A person can confirm 12 prepared checks and undo one, without opening any row.
  - No item appears in two rows of one group.
  - Every group is named identically on both boards.
  - The selection count always equals what the action will send.

**W3. Home and Board that answer at a glance** (UX-14, UX-15). Overlaps FTR-074 and FTR-075.

- Scope:
  - A three-band Home with action cards, a named milestone list and one merged feed.
  - "What the board holds" moves out of Home.
  - Board: compact cards, a one-line sprint strip, lane headers of equal structure, Completed handled by config, and a density toggle.
- Acceptance:
  - At 1440×900, Home's Needs-you band and the on-track band are fully visible without scrolling.
  - The Board shows at least 8 cards per lane above the fold in compact density.
  - No chart renders with fewer than 2 non-zero points.

**W4. Navigation and mobile** (UX-8, UX-16, UX-23). Overlaps FTR-047 and FTR-051.

- Scope:
  - A side nav with the areas in §2.2.
  - Needs you becomes the Inbox badge.
  - Version moves to the footer.
  - A 390 px layout with a bottom tab bar, a lane switcher and stacked Review rows.
  - A Ctrl-K palette.
- Acceptance:
  - No page scrolls horizontally at 390 px.
  - Each fact has one owner page, the others linking to it (§2.3).
  - A newcomer test: given 5 tasks ("approve an item", "find why FTR-078 exists", "see what ships next" and so on), the person finds each in 2 clicks or fewer.

**W5. Long pages made readable** (UX-4 rest, UX-17, UX-18, UX-21, UX-22, UX-24). Overlaps FTR-050.

- Scope:
  - The item page gets a summary band and tabs.
  - Plan becomes a task table with a timeline on top.
  - Items table fixes.
  - The Workflow diagram goes full width, with commands folded.
  - Charter cleanup.
  - Doc pages get a TOC rail.
- Acceptance:
  - No page exceeds 3 viewport heights before any disclosure is opened.
  - No ID chip wraps.
  - Numeric columns are right-aligned, header included.

---

## 7. Open questions for the owner

1. **Preselection of prepared manual results.** Today the 12 prepared rows are selected on load and "Confirm 12" is the primary button. Do you want that convenience? Or must selection always start empty, so a confirm is never one click on unseen rows?
2. **Side nav or top bar?** A side nav costs the most muscle memory and guide rewrites, and gains the most structure. Do you accept that churn for v0.9.0?
3. **Naming.** May person-facing labels (Inbox, "Decided by Claude", "Checks only you can do", "Docs updated?") differ from process vocabulary, which stays as secondary text? Or must the UI use the pack's terms verbatim? This touches the "choices as requirements" principle: the labels could live in pack data.
4. **AAA everywhere, or AAA for text and AA for marks?** The proposed palette darkens all coloured text in light mode noticeably (for example #1e4a93 for links instead of #2f5fe0). Is that the look you want?
5. **An agent colour.** Should Claude's actions get their own hue (violet in the proposal)? Or should the person and Claude be distinguished only by icon and avatar?
6. **Density default:** compact or comfortable?
7. **Overview content.** Is "What the board holds" (25 tiles) something you look at daily (keep it on Home), or occasionally (move it to Items or an Insights page)?
8. **Icon set:** draw an in-house set, or take an open-licence outline set? That also affects the one-binary size budget.
9. **390 px in v0.8.0.** Does v0.8.0 promise mobile? If it does, the overflow fix (UX-8, about 2 h) becomes a must-fix.
