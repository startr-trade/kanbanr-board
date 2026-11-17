# Architecture overview

![kanbanr architecture](architecture.png)

kanbanr is **one binary**. The `kanbanr` CLI is the main writer — it edits a git-backed `data/`
folder directly (driven by a Claude skill). `kanbanr serve` runs a view daemon (localhost, no
accounts) over the same folder, serving the React monitor + an SSE stream. The monitor is read-only
unless it is started with `--allow-writes`; then it takes the person's own decisions (approvals,
sign-offs and the cut) and nothing else, through the same `dispatch` router
([DEF-024](/p/kanbanr/feature/DEF-024), [FTR-024](/p/kanbanr/feature/FTR-024),
[ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md)).

The workspace (`api/Cargo.toml`) has five crates:

- **kanbanr-core** — the engine: YAML/markdown store, the `dispatch` router, vendored-libgit2
  commits, the per-project activity changelog, validation, and export.
- **kanbanr-cli** — the `kanbanr` command.
- **kanbanr-server** — the monitor's daemon: HTTP routes, the SSE stream (`changed` and, since
  [DEF-081](/p/kanbanr/feature/DEF-081), `slices`), the write guard, gzip on the wire, and a read
  memo that answers each GET once per board revision with an ETag (see
  [the monitor](/p/kanbanr/docs/file/design/components/monitor.md)).
- **mermaid-lint** — a standalone Mermaid checker, published on its own.
- **ears-classifier** — a standalone EARS requirement classifier and ISO 25010 vocabulary,
  published on its own.
- **Sharing** is delegated to git remotes (e.g. GitHub) — kanbanr has no accounts of its own.
- **Repository layout** ([MNT-002](/p/kanbanr/feature/MNT-002)): `api/` is the Rust workspace, `web/` the monitor, `skill/kanbanr/` the skill; `docs/guide/` is the product guide, the mdBook's source (it was `docs/src/` until v0.8.0; published pages keep their URLs); `docs/system/` holds the system representation (component docs as built, views, `katalogr-query` blocks) and is not a chapter of the book.

The image above is stored as a binary asset in the data folder (`design/architecture.png`) and
served by the view daemon — markdown image embedding works for any local diagram or screenshot.



- **Where decisions are taken** ([FTR-028](/p/kanbanr/feature/FTR-028), [ADR-0019](/p/kanbanr/docs/file/decisions/0019-decisions-are-taken-where-the-project-ch.md)): on the monitor by default, or delegated by the person for chosen sign-offs, each delegated decision reviewed afterwards.
- **Walkthroughs** (`kanbanr walkthrough run <runbook>`, [FTR-037](/p/kanbanr/feature/FTR-037), [ADR-0020](/p/kanbanr/docs/file/decisions/0020-a-walkthrough-s-scripted-person-acts-onl.md)): a guide's runbook, a board doc under `walkthroughs/`, is driven headlessly through a Claude Code session on a scratch project inside a fence; a scripted person takes each step's decision on the scratch board through the monitor's own write routes; everything is captured under a manifest, and the run's checks are prepared on this board as one batch the person confirms with one click. `kanbanr-cli`'s `walkthrough/` modules; see [the component](/p/kanbanr/docs/file/design/components/walkthrough.md).
- **The monitor's data layer** ([DEF-081](/p/kanbanr/feature/DEF-081)): pages read a compact index
  and their own slices (`/index`, `/config`, `/features/{code}`, `/features?status=`) through one
  shared client cache. The cache re-reads only what a `slices` event names. See
  [the component](/p/kanbanr/docs/file/design/components/monitor.md).
- **Plans in agent-hours** ([FTR-060](/p/kanbanr/feature/FTR-060), [FTR-061](/p/kanbanr/feature/FTR-061), [ADR-0030](/p/kanbanr/docs/file/decisions/0030-agent-work-is-planned-in-agent-hour.md)): tasks carry their dependencies, files and estimates; `kanbanr ready --tasks --lanes N` proposes conflict-free lanes and a build scope can cover one task; `kanbanr plan` and the Flow panel forecast in hours from now, bounded by build slots, and show a date only where a person set one. See [the task graph](/p/kanbanr/docs/file/design/components/task-graph.md) and [the plan and its forecast](/p/kanbanr/docs/file/design/components/plan-forecast.md).
- **Builds on one machine** ([FTR-062](/p/kanbanr/feature/FTR-062), [ADR-0031](/p/kanbanr/docs/file/decisions/0031-kanbanr-co-ordinates-builds-on-one.md)): `kanbanr build` gives agents' builds slots from a priority queue, a per-project compiler cache shared across worktrees, a cached monitor bundle, checks chosen by what changed and a merge queue that integrates one checked batch at a time; its state is machine-local, never on the board. See [build coordination](/p/kanbanr/docs/file/design/components/build-coordination.md).

## Positions and views

- **Positions and views** ([FTR-003](/p/kanbanr/feature/FTR-003), built on [SPK-001](/p/kanbanr/feature/SPK-001)'s proof; [ADR-0014](/p/kanbanr/docs/file/decisions/0014-code-intelligence-is-linked-by-a-contrac.md), decision 4): `kanbanr-core`'s `position.rs` and `views.rs`. A **position** is one repository's commit plus a SHA-256 of its uncommitted changes (`PositionRef { repo, commit, dirty }`; text `<commit>`, `<commit>+<dirty>` or `none+<dirty>`; chain decision CD-2 of katalogr FEAT-043, computed byte for byte against the shared file `fixtures/contract/position-v1.json`). It is read with git plumbing and repository-form blob ids (git's to-git conversion through libgit2's filter list, [DEF-066](/p/kanbanr/feature/DEF-066)) hashed in-process on up to four threads, never `git status`; `repo` is the board's project id. A **view** is a function of its position, the board's HEAD commit and the project's facts revision alone, so two exact answers to one question are byte-identical (`answer_bytes` is the one serialisation the CLI's `--json`, the daemon's body and every comparison use); only an exact answer carries a **view ID** (`v1-` and 32 hex digits, CD-3), whose facts part is `facts_version(git::head_commit(board) or "none", facts_rev)`. The facts revision is `""` until [FTR-005](/p/kanbanr/feature/FTR-005)'s record exists; the binary's version takes no part. Surfaces: `kanbanr position [--json]` (no board needed), `kanbanr view docs [--root R] [--max-nodes N] [--at P] [--json]`, `GET /projects/{p}/position` → `PositionAnswer`, `GET /projects/{p}/views/docs?root&max-nodes&at` → `ViewAnswer`; both routes are in the published OpenAPI document and in the daemon's `reads_code_repo`; `dispatch::only_params` refuses any other query key (400). `--at` (or `at=`) is a position text, not a pick ([FTR-004](/p/kanbanr/feature/FTR-004)'s picks come later): a clean commit is answered from the repository's objects with nothing checked out, a dirty position only while the checkout is still at it; any other position is `CoreError::PositionUnavailable`, exit 6 and HTTP 409, naming the position the checkout holds (`available: []` and "no checkout on this machine" from a daemon started without a repository). If an uncommitted file changes while a view is read, the position is read once more; failing that the answer is `exact: false` with no ID and the warning "the checkout changed while the view was read; try again". Nothing is drawn in the monitor yet; the routes exist for FTR-004's picker and [FTR-016](/p/kanbanr/feature/FTR-016)'s views, which also takes `views::snapshot_warning` for katalogr's imported-snapshot case. Two facts of the reading: a submodule's gitlink is skipped, so its own state does not move the position (a committed pointer change does); each working file is compared in its repository form (`core.autocrlf`, `core.eol`, the `text`, `eol`, `crlf` and `ident` attributes; `kanbanr-core`'s `repoform.rs`, the only `unsafe` code of the read), so a checkout whose line endings git converts reads clean, as katalogr reads it, and a file whose raw bytes already hash to its HEAD blob is never converted, so LF positions are unchanged. Known limits against katalogr's gix pipeline: `working-tree-encoding` is not applied; under `text=auto`/autocrlf a file whose index blob holds a lone CR (and no CRLF) is not converted; driver filters (`filter=<name>`, LFS) are never run, as in katalogr; a repository libgit2 cannot open converts nothing. Budgets (R-10; a release-build figure, asserted only under `cfg(not(debug_assertions))` and at twice the budget when the load average is above 4): one read of a clean checkout of 10,001 tracked files, median 110.7 ms of three warm reads at load about 7 (SPK-001 measured 141.8 ms on a busier machine) against 200 ms, and 46.8 ms on four threads since [DEF-066](/p/kanbanr/feature/DEF-066) (15 Nov 2026, load about 6.9); the same checkout with every file checked out CRLF under `core.autocrlf=true`, median 177.9 ms (load about 6.9) against 300 ms ([DEF-066](/p/kanbanr/feature/DEF-066) R-5, `read_position_10k_crlf_files_within_budget`); a view ID 5.9 µs (median of 1,000) against 100 µs; a debug build (224 ms) prints and asserts nothing. No stat cache. Outside the 1.0 promise until the katalogr contract has been used.


