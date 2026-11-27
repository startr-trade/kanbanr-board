---
title: The monitor
items:
- DEF-081
- DEF-104
- DEF-106
- DEF-109
- FTR-006
- FTR-016
- FTR-045
- FTR-046
- FTR-047
- FTR-048
- FTR-049
- FTR-056
- FTR-076
- FTR-078
adrs:
- ADR-0005
- ADR-0009
- ADR-0026
- ADR-0027
covers:
- how
- where
---

# The monitor

The monitor is the React app in `web/`. It is built into the binary and served by `kanbanr serve`
(`kanbanr-server`). This doc describes it as built. Each monitor item extends it. It starts with
the data layer ([DEF-081](/p/kanbanr/feature/DEF-081)), which every page reads through.

## The data layer

A page reads only what it shows. It never reads the whole project (`GET /projects/{p}`, 4 MB on
this board). Four parts make this work: the read routes, the daemon's memo, the `slices` event and
the client cache.

### Read routes (kanbanr-core)

`dispatch.rs` answers four GET routes for the monitor. All four are in the public OpenAPI
document and the contract test.

| Route | Built by | What it holds |
|---|---|---|
| `/projects/{p}/index` | `monitorindex::compact` | the compact index: every item as a card, the milestones, sprints, releases, ADR ids and paths, doc paths, goal ids, and the part of the config the shell needs |
| `/projects/{p}/config` | `store.load_meta(p).config` | the whole `ProjectConfig`, under the API v1 stability promise ([ADR-0012](/p/kanbanr/docs/file/decisions/0012-stability-what-1-0-keeps-compatible.md)) |
| `/projects/{p}/features/{code}` | `Store::load_feature` | one item with its spec; it reads only that item's two files and finds the status through `index.yaml`, or scans the status folders when the index is missing or stale |
| `/projects/{p}/features?status=&milestone=` | `load_meta`, filtered | items without specs |

Two more reads belong to the pages that follow. `GET /projects/{p}/review/outline`
(`reviewgroups::outline`, [DEF-106](/p/kanbanr/feature/DEF-106)) answers every decision group the
process's config can have, in page order, from the config alone (no item loaded; cold under 100 ms).
`GET /projects/{p}/readiness` gained, per item, `updated_at`, `req_proven`/`req_total` and the task in
progress (`doing`), and per next stage `checks` (the stage's missing checks counted in five families)
and `delegated` (the gaps a delegation holds, [DEF-104](/p/kanbanr/feature/DEF-104)); the Board and
the Needs you count read them.

The compact index (`monitorindex.rs`) is built from `load_meta`, so it reads no specs. An item card
(`IndexItem`) holds these fields:

- code, title, kind, status, milestone, sprint, release, priority, assignee, team, labels and
  depends_on;
- the goal ids and requirement ids from its definition;
- `done`/`total` across its todo-lists;
- `created_at` to the whole second, which gives the board its newest-first order;
- `entered_on`, the day the item entered its current status ([FTR-078](/p/kanbanr/feature/FTR-078));
- `aliases`, the item's earlier codes ([FTR-056](/p/kanbanr/feature/FTR-056)).

The index also holds `flow`, each displayed lane's moves in and out by day over the last 28 days
(`monitorindex::lane_flow`, `FLOW_WINDOW_DAYS`; only days on which something moved), which the Board
counts its own last seven days from. Empty options and lists are left out. T7 cut the index down to the fields the pages read. It has
no `updated_at`, no ADR title or status, and no goal statement. Each milestone carries its
`description`, because the milestone pages show it. On this board (414 items, 17 Nov 2026) the
index is 130.8 KB raw and 23.3 KB gzipped.

### The memo (kanbanr-server `memo.rs`)

An axum middleware on the `/api` router. It handles GET only and skips the event streams and
`drift/latest`.

- **Stamp.** Each request's canonical key (path plus sorted query, `fetch` dropped) gets a
  `Stamp`. The stamp is made of:
  - the project's generation (`Generations`, bumped by the watcher and by `run_write`);
  - the board's HEAD, read through `store_for` (the one seam [FTR-040](/p/kanbanr/feature/FTR-040)
    changes);
  - the UTC day;
  - how many granted delegations have ended (`decisions::ended_granted`), so one that lapses
    mid-day changes the stamp at once ([DEF-106](/p/kanbanr/feature/DEF-106));
  - for `reads_code_repo` routes, the code repository's fingerprint (`coderepo::fingerprint`: HEAD,
    every ref, and the working tree's status with each changed file's size and modification time).
    `Memo::code_state` keeps a fingerprint for `CODE_RECHECK_SECS` (30) and takes a fresh one after
    that, with no lock held while it is computed.
  - There is no time in the stamp. A body stays valid for as long as nothing it was computed from
    has changed, so a read that takes longer than 30 s is still kept, and an uncommitted edit in the
    code repository is seen within 30 s. (The old `unix_secs / 30` bucket is gone; a 58 s Review
    summary was never kept under it.)
- **ETag.** The ETag is `W/"<fnv1a64 of boot id and the stamp>"`. The random boot id means a
  restarted daemon never matches an old ETag.
- **Answering a request.** In order:
  1. An `If-None-Match` equal to the current ETag gets a 304.
  2. A kept body at the current stamp is served from memory.
  3. Otherwise the request takes a per-key single-flight lock and looks in the memo again. It then
     runs the route and keeps a 200's body under the stamp taken *before* the route ran. A change
     that lands during the computation therefore misses next time.
- **Headers.** Every 200 and 304 carries `ETag` and `Cache-Control: no-cache`.
- **Limits.** The memo is an LRU of up to 64 MB (`MEMO_CAP_BYTES`). A body over a quarter of the
  cap is served but not kept. A body over 16 MB, or of unknown length, is streamed and not kept.

Compression: `tower_http`'s `CompressionLayer` (gzip only) sits just inside the guard, so it covers
the API and the monitor's files. Built assets under `/assets/` are sent with
`Cache-Control: public, max-age=31536000, immutable`.

### The `slices` event (kanbanr-server `watcher.rs`, `routes.rs`)

The watcher still sends `changed` as before. It skips an event that only says a folder was
modified (`counts`): Windows reports a folder so when a file in it is created or renamed, and that
file's own event carries the real tags, so a write never turns into `*`
([DEF-129](/p/kanbanr/feature/DEF-129)). A folder's creation, removal or rename still counts. For each
changed path it also does two things:

- it bumps that project's generation at once, in the notify callback, so the memo misses at once;
- it forwards `(project, tags_for(rel))` to a tokio task.

The task gathers each project's tags for 150 ms (`COALESCE_MS`) from that project's first event,
then sends one `Slices { project, gen, tags }`. `tags_for` matches whole path components:

- `features/<S>/<CODE>.yaml` → `item:<CODE>` and `items`;
- a spec → `spec:<CODE>`;
- `docs/<path>` → `doc:<path>` and `docs`, plus `adrs` under `decisions/`;
- the named board files → their own tag;
- temporaries → nothing;
- anything else → `*`.

A write the monitor makes (`run_write`) bumps the generation and then sends `*`.

`project_events` and `all_events` merge both broadcasts, so each stream sends `changed` and
`slices`.

### The client cache (web `src/data/`)

- **`cache.ts`.** One `DataCache` per page load, keyed by URL. Each entry holds data, error, tags,
  `stale`, the read in flight, subscribers, `loaded` and `epoch`. `fetch` shares the read in
  flight. `invalidate(project, tags)` marks stale every entry of that project whose tags match
  (`tagsMatch`; `*` matches everything). The pure function `queryState` keeps `loading` (no data
  yet) apart from `refreshing` (stale data still on screen).
- **`live.ts`.** One `EventSource` per project, counted by reference. Each `slices` event
  invalidates its tags. A `changed` event with no `slices` within 1 s invalidates `*`; this covers
  older daemons and lagged streams. The stream is closed when the last subscriber leaves, and the
  project's entries are then marked stale.
- **`useQuery.ts`.** `useQuery(project, url, tags)` holds the stream open while mounted, and
  re-reads its entry when the entry goes stale. The browser revalidates, so an unchanged slice
  comes back as a 304.
- **`urls.ts`.** Every URL is spelled in one place, with the `TAGS` each read depends on.
  `check:api-types` checks the reads made through `urls.*` against `openapi.json`.

### Who reads what

| Part | Reads |
|---|---|
| Shell (`App.tsx`, `nav.ts`) | the index (`config.cadence` decides the conditional entries) |
| Link index (`useBoardIndex`) | the index (item codes and requirement ids, milestones, ADR paths, goal ids, docs, codes) |
| Board | the index (cards, config, sprints, flow), readiness, `scopes`, `critical-path`, the chosen sprint's report, activity |
| Milestones, Milestone | the index, readiness |
| Charter | the charter, the index (goal counts from `items[].goals`), lessons |
| Status | `features?status=` |
| Item | `features/{code}`, the index (known dependencies, earlier codes, `cadence.releases`), and its panels' own reads (scopes, drift, lessons, meta, releases, activity, the review queue for its changed views) |
| Workflow | `config`, and its own reads (diagram, process, gates, sprints, releases, git model, guards) |
| Docs, Doc | their own reads; a Doc also asks the daemon for its `katalogr-query` blocks (`docs/views?path=`) |
| Review | `review/outline`, `review/summary` and its group and row slices, `prepared`, `decisions`, `catalog/baseline` for its own group, each through `useQuery` ([DEF-106](/p/kanbanr/feature/DEF-106)); only `meta` goes through `useAsync` |
| Releases | its group and tab slices, as [FTR-041](/p/kanbanr/feature/FTR-041) rebuilt them |
| Plan | its tab summary and row slices, the `planning` decisions (pending, declined) and the index (open sprints and planned releases as targets) |
| Home, Portfolio | root reads (all projects), on the root `/events` stream through `useLiveTick`: the cache holds only per-project streams and skips root URLs, so no page opens a second per-project `EventSource` |

Every other read goes through `useQuery` with a `urls`/`TAGS` entry (T10, T11); a read of the code
repository is tagged `*`, so it re-reads on any board change. Schedule and Gantt are gone
([FTR-043](/p/kanbanr/feature/FTR-043)).

`check:whole-board` (`web::check_pages_never_fetch_the_whole_board`) fails if the shell, the
link index, a component or a page calls `api.getProject(` or builds a
`/projects/${…}` URL with no sub-path; its exempt list is empty.

### Budgets and measurements

| Read | Budget | Measured |
|---|---|---|
| `/index` | ≤ 120 KB raw, ≤ 25 KB gzip (R-10, asserted on a generated 400-item board, which passes: 5,973 B gzip) | this board after T7 (414 items, debug): 130,845 B raw (over), 23,283 B gzip; p95 warm 42 ms |
| a page's read set | ≤ 150 KB gzip | this board's Status page (In Progress) with the shell's index: 131,324 + 23,283 = 154.6 KB gzip (over) |
| summary reads, p95 warm | < 50 ms | `tools/bench/monitor-reads.sh` |
| a slice, p95 | < 150 ms | `tools/bench/monitor-reads.sh` |

The real board's figures are recorded as evidence; R-10's budgets are tested on the generated
board. Where the real board is over a budget (the index raw, a page's read set), the figure above
is the measurement, not a revised budget.

## Background work ([FTR-045](/p/kanbanr/feature/FTR-045))

The daemon computes drift in the background, so no page waits for it. `kanbanr-server/src/background.rs`:

- **The worker.** `Background::start(st, runner, repos)` spawns one worker on the daemon's runtime.
  It warms every project the served boards hold (`served_projects`: each board's project ids, the
  first board winning a repeated id, a board that cannot list its projects skipped silently), each
  due at start with no repository ([DEF-109](/p/kanbanr/feature/DEF-109)). `repos` is the folder
  marker's `(project, repo)` pair (`AppState.code_repo`) and feeds drift only: it sets the code
  repository on that project's entry when a board holds it, and a marker project no board holds is
  dropped, so no `warm …: project not found` warning is printed. A repository-less project is
  re-warmed on its `slices` events too (`poke` ignores only projects not in the map), and the HEAD
  poll reads only entries with a repository. ([FTR-040](/p/kanbanr/feature/FTR-040) gives the list
  of boards.) `DriftRunner` is the seam: the daemon's
  `CoreRunner` calls `docdrift::report(store, p, None, None, Some(repo))`, tests pass a fake.
- **Triggers.** `poke(p)` sets the project's run due 2 s later (`DEBOUNCE_MS`), extended by every
  poke; a `slices` event for the project pokes it (one tagged only `drift` does not, so a pass never
  triggers itself; a lagged stream pokes every project); the code repository's HEAD is read every
  30 s (`HEAD_POLL_SECS`) and a new commit pokes; at start every listed project is due at once.
  `poke` ignores an unknown project.
- **A pass**, on a blocking thread, one at a time per project: first it warms the summary reads in
  `warm_routes(p)` into the memo (the index, and the Review, Overview, attention, Plan, Releases and
  Charter progress summaries), skipping any already warm and logging a failure once; then, with a
  code repository, it reads the board and code HEADs, runs drift and keeps the result with its
  `AsOf { board_rev, code_rev, finished_at, took_ms }`. A failure keeps the last result and records
  the error and its time. A change during a pass queues one more pass, which starts at once. A
  finished run sends `Slices { project, tags: ["drift"] }`; a failed one sends nothing.
- **The route.** `GET /projects/{p}/drift/latest[?flags=false]` answers `Latest` without blocking:
  `state` (`fresh`, `stale` while a run is due, queued or going, `computing` before the first
  result, `unavailable` without a code repository, `failed` with no result), `as_of`,
  `recomputing`, `count`, the `report` unless `flags=false`, `reason` and `failed_at`. It answers 503
  before the worker is set and 404 for an unknown project. The memo never keeps it
  (`memo::tests::drift_latest_is_never_memoised`): a pass changes neither the generation nor the
  board HEAD.
- **Kept in memory only.** No cache file is written, inside or outside the board
  ([ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md)); a
  restarted daemon answers `computing` until its first run finishes.
- **On the page.** `web/src/driftAge.ts`: `driftLabel` ("as of 3f2a1c9, 4 min ago",
  "… · recomputing…", "computing…", "Drift unavailable: this monitor has no code repository",
  "failed 2 min ago: <reason>"), `driftTitle` ("board <rev7>", for the title attribute) and `ago`.
  Read through `urls.driftLatest` with the tag `drift`. FTR-048's Overview reads the count.

## UI kit

Built in [FTR-046](/p/kanbanr/feature/FTR-046). The monitor's shared components and design tokens,
in `web/src/ui/`. Pages import everything from `web/src/ui/index.ts`. The kit migrates no page:
each page item adopts it as it rebuilds its page ([FTR-038](/p/kanbanr/feature/FTR-038),
[FTR-041](/p/kanbanr/feature/FTR-041), [FTR-043](/p/kanbanr/feature/FTR-043),
[FTR-047](/p/kanbanr/feature/FTR-047), [FTR-048](/p/kanbanr/feature/FTR-048)). It ships in the
same bundle, so [ADR-0009](/p/kanbanr/docs/file/decisions/0009-the-monitor-ships-inside-the-binary-gzip.md)
still holds. It added about 11.6 KB gzip of JS and 1.7 KB gzip of CSS, against a 20 KB budget.

**Shape.** Each component is a thin `.tsx` over a pure `.ts` model. The node checks import the
models directly and render the components through `web/scripts/lib/render.mjs`: Vite's
`ssrLoadModule`, `react-dom/server` inside a `MemoryRouter`, and `jsdom`. No dependency was added.

**Tokens** (`tokens.css`, imported first by `styles.css`). A theme is selected on `:root` and on
any `[data-theme]` element, so a nested wrapper can show the other theme.
- Type: `--fs-1` to `--fs-5` are 13 / 14 / 16 / 18 / 22 px (R-9).
- Space: `--sp-1` to `--sp-6` are 0.25 to 2 rem. Radius: `--r-1` is 4 px and `--r-2` is 8 px.
- Layout: `--page-max: none`, `--page-pad: 24px` and `--row-h: 36px` (R-11). Markdown (specs, docs,
  notes) fills the content width: the 80-character measure was removed on 25 Nov 2026 by the person's
  decision (FTR-046 T10).
- Colour: `--bg --surface --surface-2 --border --border-strong --text --text-muted --text-subtle
  --accent --accent-strong --on-accent --on-accent-strong`.
- Severity: `--ok --warn --error`, with `--info` = `--accent`. Each `--<tone>-fg` comes with a
  `--<tone>-bg` that is the fg at 12% over `--surface` (R-10).
- The old names (`--panel`, `--muted`, `--todo`, `--good`, …) are aliases of the new ones.
- `ui/contrast.ts` ([DEF-082](/p/kanbanr/feature/DEF-082)) parses the file. The contrast check
  and the gallery both measure with it.

**Components and their props** (A1 shared API §7):

| Component | Props | Model |
|---|---|---|
| `Tabs` | `tabs: TabDef[]`, `param` (default `tab`), `defaultKey`, `label`, `children(key)` | `tabs.ts` `pickTab`, `visibleTabs` |
| `AccordionRow` | `id`, `level`, `title`, `meta`, `actions`, `open`/`onToggle`, `select`, `children()` | `urlState.ts` `useOpenRows`, `parseOpen`, `writeOpen` |
| `DataTable` | `rows`, `columns: Column[]`, `rowKey`, `stateKey`, `csvName`, `caption`, `empty`, `filterPlaceholder`, `selectable` | `table.ts` `sortRows`, `filterRows`, `toCsv` |
| `StatTile` | `label`, `value`, `to`, `sub`, `tone`, `spark` | `sparkPoints` |
| `ProgressBar` | `segments: Segment[]`, `total`, `label`, `to` | `progress.ts` `percentages` |
| `SeverityPill` | `tone`, `children`, `title` | `tone.ts` `TONE_WORD` |
| `Matrix` | `rows`, `cols`, `cell(r, c)`, `caption` | — |
| `Timeline` | `from`, `to`, `today`, `lanes: Lane[]` (bands with `progress`, `pending`, `to_url`; marks `diamond` or `dot`), `caption` | `timeline.ts` `scale`, `clampWindow` |
| `StageStepper` | `stages: Step[]`, `label` | `stepper.ts` `stepsFromStages` |
| `LoadingState`, `ErrorState`, `Empty` | `label`; `error`, `retry`; `title`, `ask`, `children` | — |
| `Section` | `title`, `level`, `id`, `actions`, `children` | — |
| `CopyText` | `text`, `label` | — |

`useUrlState` keeps a page's state in the query string. Writes use `replace`, and the hash is kept.
`pickTab` never selects a disabled tab (a requested, preferred or largest tab that is disabled falls
through like a hidden one); when every tab is disabled the first keeps `tabIndex=0`, so the tab list
stays reachable by keyboard. `parseOpen` splits a plain hash on commas too (`#DEF-066,FTR-041` is two
rows), and `#open=a,b` still works.

**Rules every page keeps.**
- Tokens only. No hex colour, `rgb()` or px font size in the kit's CSS, and every `var()` must be
  defined in `tokens.css` (`check:ui-tokens`, R-7).
- One `<h1>` per page, and every card or row header is a heading. An accordion row's toggle is a
  button inside an `h2` to `h4`.
- Tone is shown in text as well as colour. A pill whose text does not name its tone gets a hidden
  `TONE_WORD`. A warn or error tile shows the word. A matrix cell shows ⚠ and the word. The
  stepper says "done", "now" and "next", and the progress bar is named segment by segment with a
  legend.
- Rows are one line of `--row-h`, with properties as pills on that line.
- In-page tabs are underlined: a 2 px `--accent` bar and `--text` text, never a filled pill (R-12).
- Controls are `.btn` (with `.ui-btn`), so a control still looks like one (FEAT-076).
- `outline: none` is allowed only under `:focus:not(:focus-visible)`, and no text is under 13 px
  (DEF-082's checks).

**The three states.** `LoadingState` (`role=status`), `ErrorState` (`role=alert`) and `Empty` never
render together. A page picks one from `useQuery`'s `loading` and `error`. `Empty` can offer an
"Ask your agent to …" sentence with a Copy button.

**The gallery.** `/ui` (`web/src/pages/UiGalleryPage.tsx`) is routed in every build and linked
from nowhere. It draws every component exported from `index.ts` with `ui/fixtures.ts`: the
current theme beside the other one, in a nested `data-theme` wrapper. It also lists the type
scale, the spacing scale and every colour token with its hex value and its contrast on
`--surface`. Fixture dates are fixed, so a walkthrough can compare screenshots.
`check:ui-gallery` checks four things: every exported component appears in the gallery, `/ui` has
no build-mode condition, the gallery renders with one h1 and two theme columns without repeated
ids, and the layout tokens hold (R-8, R-11).

**Checks.** `check:ui-tokens`, `check:ui-render`, `check:ui-tabs`, `check:ui-accordion`,
`check:ui-table`, `check:ui-figures`, `check:ui-charts` and `check:ui-gallery`. Each is a CI step
in `ci.yml` and an entry in `scripts/ci_local.py`.

## Shell and navigation

The shell is built from data. `web/src/nav.ts` holds `NAV`, the project's pages grouped into six areas: Overview, Work, Plan, Evidence, Architecture and Records ([FTR-047](/p/kanbanr/feature/FTR-047)). `App.tsx` renders whatever the table says, so a page item adds its `NavEntry` to `nav.ts` and never edits `App.tsx`.

**The table as built in v0.8.0** (later page items added their entries to it):
- Overview: Overview (`/p/{p}`, [FTR-048](/p/kanbanr/feature/FTR-048)).
- Work: Board (`/p/{p}/board`, also active on `/feature/` and `/state/`), Review (second, R-7), Items, Milestones (also `/milestone/`).
- Plan: Plan (also `/schedule` and `/gantt`, which redirect to it, [FTR-043](/p/kanbanr/feature/FTR-043)), Releases (shown only when the index says `config.cadence.releases`).
- Architecture: Workflow, Baseline ([FTR-033](/p/kanbanr/feature/FTR-033)).
- Records: Charter, Docs (also `/docs/` and `/repo`), Catalog ([FTR-005](/p/kanbanr/feature/FTR-005)).
- Evidence has no entries yet, so it is hidden.

**Functions** (pure, imported directly by node checks):
- `visibleAreas(nav, ix)` drops an entry whose `when` is false. While the index is `null`, it also drops any entry that has a `when`. It then drops areas left with no entries.
- `activeEntry(nav, project, pathname)` strips `/p/{p}`, and the longest matching prefix wins. Prefixes come from each entry's own path and its `match` list, compared on whole path segments (L-23). An entry at exactly `/p/{p}` matches only that page. Outside a project it returns `null`.
- `hereLabel` returns the active page's label, shown beside the mobile button.

**Menu state.** `web/src/navState.ts` `navReducer`:
- `toggle` opens one area and closes the others.
- `escape` closes and returns focus to the area's button, or to the mobile toggle.
- `navigate` and `outside` close with no focus return.
- `toggle-mobile` flips the phone panel.

The component adds a document `pointerdown` listener (outside click) and a `keydown` listener (Escape) while a menu is open.

**Rendering.** One `<nav class="nav">`, with the same DOM at every width:
- **Above 720 px:** the bar is one line. An area with several pages is a `button.nav-area[aria-expanded][aria-controls]` with a `ul.nav-menu` under it. An area with one page is a plain link named for the area (R-8). The current area gets `.current`, and the current link gets `aria-current="page"`.
- **At 720 px and below:** `.nav-areas` is hidden behind one `button.nav-toggle` (≡, `aria-controls="nav-areas"`), with the here label beside it. When open, the panel lists every area as an `h2.nav-heading` with all its links, plus "All projects" (Projects, Portfolio). CSS only reorders the global nav.
- `NeedsYouBadge` (`components/NeedsYou.tsx`, the count of what needs the person, [FTR-048](/p/kanbanr/feature/FTR-048)) and `ThemeToggle` sit outside `.nav-areas`.

**Checks.**
- `check:nav` (`web/scripts/check-nav.mjs`) covers R-1 to R-8.
- `check:ui` (`check-affordance.mjs`) reads each `NAV` entry as a shell destination, together with the remaining literal links in `App.tsx`, so the FEAT-083 rule (each destination offered once) still covers the shell.

## Overview and Needs you ([FTR-048](/p/kanbanr/feature/FTR-048))

The project's landing page, `/p/{p}`, is the Overview; the Board moved to `/p/{p}/board`. Three core
reads, each one GET over `load_meta`, memoised per board revision and warmed by the background pass:

- **`GET /projects/{p}/attention`** (`attention.rs`): the lines that need the person, in order.
  Decisions: every non-empty Review group from `reviewgroups::summary`, linked to
  `/p/{p}/review?group=<key>`. Releases: each release at a stage, or tagged and waiting for its
  workflow. Health: red tests (linked to `/p/{p}/items?evidence=red`), doctor errors and, with a
  repository and the git model, git doctor findings, each with an "Ask your agent to…" sentence where
  nothing links. Records: each milestone whose retro is due. `total` counts only the person's own
  lines (the decisions and releases); a read error gives a line of its own with count 0.
- **`GET /projects/{p}/overview`** (`overview.rs`): the attention above, then Now (the running
  sprint with its days left and committed and done items, the releases in flight as stage steps,
  the milestones in progress), Holds (items by kind, requirements by EARS kind and pattern, tests
  by state and kind, coverage and flow copied from `report::run`, architecture and records counts),
  goals in charter order with their done and open items, and recent activity in words
  (`activity::humanise`).
- **`GET /projects/{p}/items?kind=&status=&milestone=&goal=&sprint=&release=&evidence=`**
  (`items.rs`): the Items page's rows. `evidence=stale` compares each item's green tests with the
  code repository's HEAD (the route is in `reads_code_repo`; without a repository nothing is stale),
  and the Overview's stale count counts distinct items. An unknown key or value is 400.

On the page: `OverviewPage.tsx` draws tiles, steppers and progress from FTR-046's kit, with every
link spelled once in `overviewLinks.ts`; the Work area reads Board, Review, Items, Milestones. The
shell's `NeedsYouBadge` reads `/attention` ("Needs you: no decisions waiting", "1 decision
waiting") and opens `NeedsYouDrawer`, which adds drift from `drift/latest` as a Health line when a
fresh or stale result has flags, and says "Nothing needs you right now." when empty. Every empty
state offers an "Ask your agent to…" sentence.

### Needs you in delegated mode ([DEF-104](/p/kanbanr/feature/DEF-104))

In delegated mode a sign-off or approval a granted, unexpired delegation covers is Claude's, not the
person's. One rule, `decisions::holder`, decides it for `decisions::waiting`, the card, the queue and
the session-start summary (mode `Delegated`, a grant in force, no open override on a ratify). Core
adds `NextStage.delegated` (`DelegatedGap`: the check, the sign-off's name, the delegation and its
end), subtracts the held gaps from `for_you`, and gives `ReviewEntry.held`/`claudes`,
`ReviewRow.held_by`/`held_until`, `GroupCount.held` and `Attention.delegated` (in force, `decided`
with `decided_total`, `holds`, `ending`). `TAGS.readiness` gained `decisions`. A delegation granted
outside kanbanr counts as Claude holding the decision, as `waiting` has always treated it.

- **The card.** `cardText.ts` `nextStageHint(n, now)` says "waiting on you" only for the person's
  gaps, and `delegatedHints` adds one line per delegation: "design review: the agent, under DLG-001",
  linked to the delegation (`to.delegation`). A gap whose delegation ended since the read
  (`liveDelegated`) is the person's again at once. `FeatureCard` became a stretched-link `<article>`
  (`.card-link::after`) so the delegation can be its own link.
- **Needs you** (`needsYouState.ts` `needsYouParts`, drawn by `DelegatedParts.tsx`, shared by the
  drawer and the Overview). Without a delegation in force it is the four sections as before. With
  one it reads in three parts, then Health and Records, uncounted: Yours (the badge counts only
  these, with an ending line first), "The agent decided, since you last looked" (`decidedParts`; ten
  shown, `DECIDED_SHOWN`, then the earlier ones), and "The agent holds" (`heldWords`: "DLG-001: 4 design
  reviews, 2 approvals · until 4 Dec"). When Yours is empty it says "Nothing needs you — the agent is
  working under DLG-001". `endingWords` lists a delegation that ends within 72 hours
  (`ENDING_SOON_HOURS`), was revoked, or ended in the last 72 hours, and how many decisions return.
  "Since you last looked" is the browser's `localStorage` key `seenKey(project)`
  (`kanbanr-needs-you-seen:<project>`), written after `SEEN_AFTER_MS` (10 s) on the page.
- **The Review page.** A group of only what Claude holds stays listed with count 0 and
  " · N the agent's" on its tab (`groupTabs`); a held row is shown last, not counted, and still
  selectable. `DecisionsHere` lists "Holds now: 4 design reviews, 2 approvals" per granted
  delegation (parsed from `Waiting.what`; a typed verdict field is a later follow-up).
- **The kit.** `Step.word` lets the stepper say "Agent holds" for a step whose open gaps are all
  held ([FTR-078](/p/kanbanr/feature/FTR-078)'s Board card uses it).
- **Checks.** `web::check_card_shows_delegated_gaps_as_claudes`,
  `web::check_needs_you_leaves_out_delegated_gaps`,
  `web::check_needs_you_in_delegated_mode_reads_yours_decided_held`,
  `web::check_needs_you_warns_when_a_delegation_ends_soon`, and
  `local_mode::session_start_counts_only_the_persons_decisions`.

## The Board ([FTR-078](/p/kanbanr/feature/FTR-078))

The Board, `/p/{p}/board`, groups each lane by what its items need next and has no pager. It reads
the index (with `flow` and each item's `entered_on`), `readiness`, `scopes` and `critical-path`; no
route was added. Scopes and the critical path only add a card fact, so a failure of either leaves the
fact out.

**The model** (`web/src/boardModel.ts`, pure, imported by the page, its components and
`scripts/check-board.mjs`; every rule and constant of the Board lives here).

- **Lanes.** `laneKinds(config)`: a terminal displayed status is `finished`, the first other
  displayed status is `start`, the rest are `active`.
- **Groups.** `groupOf` puts each item in the first group whose rule it meets. Start lane: Waiting on
  you, Ready to start, Needs definition or design, Waiting on another item. Active lane: Waiting on
  you, Ready to move, An agent is on it now, Blocked or stalled (blocked, or no change in
  `IDLE_DAYS` = 7), Building. "Waiting on you" is `nextStageHint(...).kind === "waiting"`, so the
  group and the card hint cannot disagree. While readiness loads there is no Ready group. The
  finished lane has one group: the window `finishedWindow` picks (the chosen sprint, else the active
  sprint, else the release in progress, else the last 14 days), with the rest in one line linked to
  the Releases page, or to Items where there are no releases.
- **Order.** `closeness`: fewest checks missing, fewest open tasks, longest in the stage, then code;
  `newest` and `priority` replace it for every group.
- **The lane header.** `flowCounts` counts the last seven days (today and six before, UTC) from
  `flow`; `flowText` says "Last 7 days: 12 in · 8 out · oldest 23 days (FTR-012)". `laneInsight`
  gives at most one line, the first rule that holds: idle (at least `IDLE_MIN` 3 and 10% of the lane
  with no change in seven days), WIP (the lane holds 2× what the last closed sprint finished),
  filling (in ≥ 5 and ≥ 2× out), ready (3 or more), and on the finished lane the pace line.
- **The card.** `cardFact` gives at most one fact, in order: on the critical path, waiting on a named
  open item, an agent on it (with its task), longer in its stage than the lane's usual (at least
  7 days and 2× the median), changed since you last looked, requirements proven of total. The card
  also says "Next: X · N checks left" in words by family, names the milestone (name only, 60
  characters at most), and explains every badge.

**The page** (`BoardPage.tsx`, `pages/board/` `LaneHeader`, `LaneBar`, `LaneGroups`, `BoardCard`,
`BoardRow`, `board.css`). Each group is a heading holding a disclosure button; Waiting on you, Ready,
An agent and Blocked are open and drawn as full cards, the others closed and drawn as one-line rows.
A closed group shows its count and its oldest item, an open one scrolls inside a labelled region. A
lane's stacked bar (`ProgressBar`) is an image named in words with a legend whose entries filter, and
a "Show as table" view. Open groups (`open`, `shut`), the bar's filter (`only`) and the order (`sort`,
`b` prefix) live in the URL (`useOpenRows`, `useUrlState`). When the person last looked is the
`localStorage` key `kanbanr-board-seen:<project>`, written after 10 s and on `pagehide`, never on the
board. Every card and row is a link to its item; the Board offers no move, approval or sign-off
(`web::standalone_is_read_only`). `olderDaemonNotice` says once that a daemon without the fields does
not report them; the items are still grouped.

**Budgets as measured.** Warm `/readiness` 35.9 ms against 50; `boardLanes` 1 ms against 20; on a
realistic 450-item fixture the Board renders 937 elements in 5 ms (limit 2,500 elements, 250 ms). A
board with every item in an attention group draws several thousand elements: the person has the
open question whether to cap it.

## Review page reads ([DEF-106](/p/kanbanr/feature/DEF-106))

The Review page draws at once and fills in. `ReviewPage.tsx` reads `review/outline` (config only),
and `reviewTabs(outline, summary)` draws one tab per group the process can have with its count
pending; when `review/summary` answers, `groupTabs` takes over and hides the groups with nothing
waiting. Every read of the page goes through `useQuery`, so a URL already in flight is never started
twice, and the page opens no event stream of its own (only `meta` still uses `useAsync`).
`useQuery` and `queryState` also return `since`, the start of the read in flight, and
`WorkingState` (`ui/States.tsx`; model `ui/working.ts`) says "Reading what is waiting…" and, after
`WORKING_AFTER_MS` (1 s), the elapsed time ("12 s", then "M min N s"), redrawn each second, while the
last answer stays on screen. A screen reader hears it at 10, 30 and 60 s and each minute after
(`announcedSeconds`).

In core, the queue is computed once per revision and shared (`reviewgroups::summary_with_holds_shared`,
a four-slot snapshot keyed by `ReviewRev`: the board's HEAD, a hash of its uncommitted files, the code
repository's fingerprint, the UTC day and how many delegations have ended); the summary, the groups'
rows, `/review`, `/attention` and `/overview` use it, and the docs-folded drift flags, settled texts
and grant provenance come from one shared, rename-aware walk of the board's history
(`git::PathHistory`; [MNT-014](/p/kanbanr/feature/MNT-014) extends the walk by `H0..HEAD` instead of
walking again). A board without a code repository keeps no snapshot cache. The cold summary on this
board went from about 58 s to under the 3 s budget.

## Review groups of the Review page

- **System baseline** ([FTR-006](/p/kanbanr/feature/FTR-006)). The acceptance is its own group, key
  `system-baseline` (`systemBaselineView.GROUP_KEY`), never a page panel. It is shown only while the
  baseline awaits its first acceptance or an acceptance is prepared. Its row
  (`SystemBaselineEvidence.tsx`) reads `GET …/catalog/baseline` (`SystemBaselineReview`: the state,
  the prepared record) for that row alone, lists each system row with where it stands (pinned, not
  pinned and kept by its own tool, or no source yet), lets the person edit the prepared note, and
  accepts it as they saw it (`acceptSystemBaseline(project, by, note, prepared, rev)`; `rev` is the
  pins' hash the card showed, so a source that changed since is refused). A read-only monitor shows
  the command `kanbanr catalog baseline accept` in place of the button (`cardFor`). The Catalog page
  draws a chip per row (`catalogChip`: pinned, changed since a date, not pinned, awaiting); a
  design-review entry says "Changes the system baseline: …" (`entryRowsLine`), and the Item page's
  "Views changed" chips link each changed row on the Catalog (`viewsChanged`, `catalogRowHref`). Tag
  `systemBaseline` is `*`. The built-in processes now refuse a new project's first build until the
  baseline is accepted. Check: `web::system_baseline` (`check-system-baseline.mjs`).
- **Recode** ([FTR-056](/p/kanbanr/feature/FTR-056)). The group `recode` is the prepared bulk
  recode. Its row (`RecodeEvidence.tsx`) parses the printed plan the prepared record holds
  (`fields.plan`, the text `kanbanr feature recode` prints) into a from → to table with the rename
  count in its heading, scrolling within the row; Confirm is the group's.

## Renamed items ([FTR-056](/p/kanbanr/feature/FTR-056))

A rename keeps the old code as an alias ([ADR-0027](/p/kanbanr/docs/file/decisions/0027-a-code-names-one-item-for-ever.md)),
and the compact index carries each item's `aliases`. `web/src/aliases.ts` `currentCode(items, code)`
(pure; a current code wins over an alias, as the server's `aliases::find` has it) lets
`FeaturePage` redirect `/p/{p}/feature/<old code>` to the current code with `<Navigate replace>`,
keeping the hash. Before the index has loaded nothing is redirected and the item page reads as
before.

## Docs and Releases: system views ([FTR-016](/p/kanbanr/feature/FTR-016))

A doc's fenced `katalogr-query` blocks are drawn from what the daemon asked of katalogr. `DocPage`
calls `api.getDocViews` once per doc (`docs/views?path=`, a code-repository read of the checkout's
live position); `Markdown.tsx` pairs each block with the daemon's answer (`docViews.ts`
`pairBlocks`, `webViewFor`) and draws a figure (`figureElement`: the diagram after `safeSvg`, the
position line "katalogr view structure · at 0123456 (clean) · exact · view v1-0123…cdef", the source),
or one plain sentence saying why not (`saidFor`; absent, too old, no view). The page never blanks a
block and nothing needs katalogr running. `GET /projects/{p}/katalogr` gives the link's own state.
The Releases page's release body adds a "System views" line (`snapshotLine`): for a saved snapshot
how many blocks and views, at which commit, in which folder (linked), and every repository it names,
to check before pushing a public board; for a skipped one the reason. A block has no `stale` flag
yet, so a lagging one says "not exact" only.

## Planning on the pages ([FTR-049](/p/kanbanr/feature/FTR-049))

The person's planning decisions are recorded from the Plan page and a release's item table; Claude
carries them out or declines. `POST /projects/{p}/planning` records one (`api.recordPlanning`; the
origin is stamped by the daemon, never taken from the body; the route is in the write-route table the read-only guard uses), `GET …/planning?state=` lists them, `GET …/planning/{id}/check` assesses one against
frozen scope, dependencies, capacity and dates, and `POST …/planning/{id}/decline` records Claude's
decline ([ADR-0026](/p/kanbanr/docs/file/decisions/0026-a-planning-decision-is-the-persons.md)).
`planning.ts` holds the pure part (the question, the button's words, the request a target or a drop
makes, pending decisions keyed by lane and by item, `dropRequest`, `nearestRequest`, `nearestLabel`). `PlanningAction` asks
first (`AskFirst`), drops a press while the call is in flight, and shows "pending: the agent carries it
out at its next turn". The drag source is an item's table row in an opened Plan row and the drop
targets are the Plan page's sprint and release rows (not the Timeline bars, which are the kit's);
targets come from the compact index (open sprints, planned releases with no stage); out-of-sprint
decisions are listed only per item. A pending decision is a tag `planning`; the watcher maps
`planning/*` to it. A read-only monitor offers none of it.

## The Charter page ([FTR-076](/p/kanbanr/feature/FTR-076))

The Charter page reads `/charter` and one derived read, `GET /projects/{p}/charter/progress`
(`charterview.rs`, `charter_progress`, warmed by the background pass; it writes nothing). The answer:
`goals` (the Overview's own `goal_facts`, so the two pages cannot disagree), `route` (shipped
releases by ship date, then the next stop: in flight first, then by target, then by version),
`marks` (items per goal and release, the set `/items?goal=&release=` lists), `series` (per goal, the
items shipped by each release and their requirements proven, as tested today), `lessons` (in force,
retired, the eight largest tag themes plus "other tags" and "untagged", cycles between releases or
by month without releases, and every lesson row with the items and retros that cite it as a whole
token), the five latest `wins` and every `finished` item that serves a goal. An older daemon answers
404 and the page draws the charter tables alone, saying progress needs a newer kanbanr.

The page, in order: Purpose and vision with the day the charter was adopted; "Since you last
looked" (the last-visit time is kept in the browser's `localStorage`, never on the board); Goals as
a table with a proven bar and a trend; "The way travelled" as a `StageStepper` of releases with the
next one drawn as "next" and its target only if a person set one; one `GrowthChart` per goal on a
shared scale; Lessons, a growth chart of cycles and one accordion per theme; Recent wins; and the
non-goals, stakeholders and constraints. `GrowthChart` (`ui/growth.ts`, `ui/GrowthChart.tsx`) joined
the kit, with a "Show as table" view; data marks are `--accent` only. Read budget: the progress read
4.3 KB gzipped against 24 KB, warm median 5.9 ms against 50 ms.




