---
title: The monitor
items:
- DEF-081
- FTR-045
adrs:
- ADR-0005
- ADR-0009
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

The compact index (`monitorindex.rs`) is built from `load_meta`, so it reads no specs. An item card
(`IndexItem`) holds these fields:

- code, title, kind, status, milestone, sprint, release, priority, assignee, team, labels and
  depends_on;
- the goal ids and requirement ids from its definition;
- `done`/`total` across its todo-lists;
- `created_at` to the whole second, which gives the board its newest-first order.

Empty options and lists are left out. T7 cut the index down to the fields the pages read. It has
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
  - for `reads_code_repo` routes, the code repository's HEAD and `unix_secs / 30`
    (`CODE_BUCKET_SECS`).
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

The watcher still sends `changed` as before. For each changed path it also does two things:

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
| Board | the index (cards, config, sprints), readiness, the chosen sprint's report, activity |
| Milestones, Milestone | the index, readiness |
| Charter | the charter, the index (goal counts from `items[].goals`), lessons |
| Status | `features?status=` |
| Item | `features/{code}`, the index (known dependencies, `cadence.releases`), and its panels' own reads (scopes, drift, lessons, meta, releases, activity) |
| Workflow | `config`, and its own reads (diagram, process, gates, sprints, releases, git model, guards) |
| Docs, Doc | their own reads |
| Review, Releases | their own group and tab slices, as [FTR-038](/p/kanbanr/feature/FTR-038) and [FTR-041](/p/kanbanr/feature/FTR-041) rebuilt them; the diagram checks, briefs and prepared records still re-read on the project's live tick |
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

- **The worker.** `Background::start(st, runner, repos)` spawns one worker on the daemon's runtime,
  for the `(project, repo)` pairs it is given: today the project and code repository the daemon was
  started in (`AppState.code_repo`, from the folder's `.kanbanr` marker). A list of boards
  ([FTR-040](/p/kanbanr/feature/FTR-040)) gives none. `DriftRunner` is the seam: the daemon's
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
