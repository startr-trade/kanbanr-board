# A shared position, and a view ID

## Why
kanbanr and katalogr must answer for the same position, committed or uncommitted, or their views cannot be compared.

## Scope
Position is a commit plus a hash of uncommitted changes. A view is computed from position, board and the project's facts, gives the same bytes every time, and has an ID. No AI, clocks or live data at view time.

Requirements and the design come at the design stage; nothing here is approved yet. Raised by the maintainer in the design discussion of 3 Nov 2026.

## Agreed with katalogr (4 Nov 2026)

The maintainer agreed the position and view ID in [katalogr FEAT-043](/p/katalogr/feature/FEAT-043)'s chain decisions, CD-2 and CD-3.

- **Position:** the bytes CD-2 defines. Both repositories keep the same test cases: clean, edited, deleted, untracked and staged only.
- **View ID:** CD-3's format. Each tool decides what goes in its facts part: for kanbanr, the board commit and the profile (the project's facts record of [FTR-005](/p/kanbanr/feature/FTR-005), as it is named since 15 Nov 2026).
- **Tool versions don't count:** this replaces "tool versions" in the scope above. A format number covers a change to the output, so an upgrade that changes nothing keeps the ID.

## Position from an imported snapshot (5 Nov 2026)

katalogr reports the maintainer's decision for [katalogr FEAT-097](/p/katalogr/feature/FEAT-097), which is designed but not built: a repo with no checkout on this machine, answered from an imported snapshot, counts as exact, with a warning. The snapshot's recorded commit is that repo's position, so its `dirty` is null. `position-v1.json` doesn't change. This item's design must say how kanbanr shows that warning.

## Design

Status: **proposed** (14 Nov 2026). Builds on [SPK-001](/p/kanbanr/feature/SPK-001)'s result: the tasks marked **waits for SPK-001** take its finding (the reading of git, the measured cost, the submodule answer) as their input and are not started before the result doc exists.

**What exists.** After SPK-001: `api/crates/kanbanr-core/src/position.rs` (`PositionRef` with `text`, `parse`, `at_commit`, `is_clean`, `short`; `PositionError`, `WorkingState`, `blob_id`, `dirty_hash`, `read_position`, `read_at`, `tree_at`, `ViewQuery`, `VIEW_FORMAT`, `view_id`, `is_view_id`), `views.rs` (`VIEW_SCHEMA`, `facts_version`, `ViewAnswer` with a typed `ViewGraph`, `docs_view`, `answer_bytes`, `proof`), `coderepo::git_raw`, the shared file `fixtures/contract/position-v1.json` and its tests, and the example binary nobody ships. None of it is reachable from the CLI, the daemon or the monitor. Elsewhere (checked against main, v0.6.0): the CLI resolves the code repository with `scm::repo_root()` (`api/crates/kanbanr-cli/src/scm.rs`) and the project with `require_project(cli)`; a read command that needs the repository goes through `Backend::get_in(path, repo)` (`api/crates/kanbanr-cli/src/backend.rs`), which calls `dispatch::dispatch_in(store, "GET", path, None, repo)` in-process and today flattens the `CoreError` into `anyhow!(e.to_string())`; the CLI has no HTTP read mode (its `ureq` serves webhooks and self-update), so the daemon is the monitor's, never the CLI's; `command_access` classes each command (`Access::{Read, Core, Hook, Outside}`); `real_main` returns an `ExitCode` and commands that need a particular code call `std::process::exit` themselves (`git doctor` exits 1 that way); `dispatch.rs` has `query_param(query, key)` for a route's query string (the `drift` route is the model of a read route that takes `repo`); the daemon's `read_passthrough` serves every core GET route and hands the repository it was started in to the routes `reads_code_repo` lists (on main: `git/model`, `git/doctor`, `guards`, a release's `plan` and `notes`, `review`, `readiness`, `features/{c}/readiness`, `drift`, `features/{c}/drift`); its `core_err` answers every `CoreError` with `e.status()` and the Display text as a plain body; `CoreError::status()` in `error.rs` is the one HTTP mapping (`Unsupported` 400, `Git` 409, `Refused` 409; there is no `Usage` variant); `openapi.rs` describes the read routes with `schemars` under the `schema` feature and CI runs `cargo run --locked -p kanbanr-core --features schema --example openapi -- --check`; `git.rs` reads the board repository through libgit2 (`Repository::open`, `identity`, `is_clean`, `ahead_of_remotes`, `file_history`), with no HEAD reader yet; `coderepo::changed_paths` (DEF-031) is the existing precedent for a `-z` listing.

**Where.**
- `api/crates/kanbanr-core/src/position.rs`: `exact`/`--at` resolution added; the module becomes public API of the crate.
- `api/crates/kanbanr-core/src/views.rs`: `docs_view_live`, warnings, the retry.
- `api/crates/kanbanr-core/src/git.rs`: `head_commit`.
- `api/crates/kanbanr-core/src/error.rs`: `CoreError::PositionUnavailable` and its `status()` arm (409).
- `api/crates/kanbanr-core/src/dispatch.rs`: `GET /projects/{p}/position`, `GET /projects/{p}/views/docs`, and `only_params` beside `query_param`.
- `api/crates/kanbanr-core/src/openapi.rs`: the two routes and their schemas; `docs/guide/reference/openapi.json` regenerated.
- `api/crates/kanbanr-server/src/routes.rs`: `reads_code_repo` lists the two routes; nothing else (`core_err` already answers with `status()`).
- `api/crates/kanbanr-cli/src/backend.rs`: `get_in` keeps the typed error (`anyhow::Error::new(e)`; Display unchanged) so the CLI can tell one `CoreError` from another.
- `api/crates/kanbanr-cli/src/main.rs`: `Command::Position`, `Command::View`, exit 6.
- `api/crates/kanbanr-core/examples/spike_view.rs`, `tools/spike/view-at-a-position.sh`: removed; the proof runs on the shipped commands as the integration test `local_mode::cli_position_and_view_docs_repeat_at_main_a_branch_and_uncommitted` (`views::proof` stays, called by that test and by nothing shipped).
- `docs/guide/reference/cli.md`, `docs/guide/reference/http-api.md`, `docs/guide/architecture/overview.md`, `docs/guide/project/stability.md`, `docs/guide/using/living-docs.md`, `skill/kanbanr/SKILL.md`, `CHANGELOG.md`.
- Board docs: `design/overview.md`, `design/data-flow.md`, `design/data-model.md`, `decisions/0014-…`.

**Schema.** No board file changes; no schema bump. The answer shapes are new wire types under the read API's schema 1, additive. An older monitor never asks for them, and the CLI reads in-process, so no version pairing arises. The shared file keeps katalogr's `format: 1`.

**Public signatures.** (SPK-001's, unchanged, are not repeated.)
```rust
// position.rs
/// What `kanbanr position --json` prints and GET /projects/{p}/position returns.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
#[cfg_attr(feature = "schema", derive(schemars::JsonSchema))]
pub struct PositionAnswer {
    pub schema: u32,                 // 1
    pub live: PositionRef,
    pub text: String,                // live.text()
    pub changed: Vec<ChangedPath>,   // the dirty part, sorted by path
}
pub struct ChangedPath { pub path: String, #[serde(skip_serializing_if = "Option::is_none")] pub blob: Option<String> }
/// The live position of the work tree `root` is in, named `repo`.
pub fn position_answer(root: &Path, repo: &str) -> Result<PositionAnswer>;
/// What a read answers for: the live checkout, or a clean commit read from objects.
pub enum Resolved { Live(WorkingState), Commit(WorkingState) }
/// Resolve `at` against the checkout: None → live; equal to the live position → live; a clean
/// position whose commit exists here → Commit (dirty None, changed empty); otherwise
/// Err(CoreError::PositionUnavailable { wanted, available: vec![live position] }).
/// Bad text → Err(CoreError::Unsupported(PositionError's message)), which is already a 400.
pub fn resolve_position(root: &Path, repo: &str, at: Option<&str>) -> Result<Resolved>;

// views.rs
/// A view at the live checkout or at `--at`: reads the position, builds the view, and if an
/// uncommitted file changed under it, reads the position once more and tries again; after that
/// it answers `exact: false`, no `view_id`, with the warning
/// "the checkout changed while the view was read; try again".
pub fn docs_view_live(root: &Path, repo: &str, facts: &str, at: Option<&str>, docs_root: &str, max_nodes: usize) -> Result<ViewAnswer>;
/// The facts part for a project: the board's HEAD commit (or "none") and the project's facts
/// revision (`facts::content_rev`, "" while FTR-005's record is absent), through `facts_version`.
pub fn project_facts(store: &Store, project: &str) -> String;
/// The one text for katalogr FEAT-097's case, used by FTR-016 when it forwards a katalogr answer:
/// "<repo> has no checkout on this machine: its position is the imported snapshot's commit
/// <commit>; uncommitted changes there cannot be seen". Prefixed "katalogr: " when forwarded.
pub fn snapshot_warning(repo: &str, commit: &str) -> String;

// git.rs
/// The board repository's HEAD commit, 40 hex; None when the folder is not a repository or has no
/// commit yet.
pub fn head_commit(dir: &Path) -> Option<String>;

// error.rs
pub enum CoreError { /* existing */
    /// No checkout or object store here holds the position asked for (exit 6, HTTP 409).
    /// Display: "position <wanted> is not here: this checkout is at <available text>", or
    /// "… : no checkout on this machine" when `available` is empty. `status()` → 409.
    PositionUnavailable { wanted: String, available: Vec<PositionRef> },
}

// dispatch.rs
/// Refuses a query string holding a key outside `allowed`, as CoreError::Unsupported naming it.
pub(crate) fn only_params(query: Option<&str>, allowed: &[&str]) -> Result<()>;
```

**Data formats and algorithms.**

*Position text and JSON:* CD-2's, as SPK-001 built them. The repository's name in the JSON form and the ID is the board's project id (`p` in a route, `require_project` in the CLI); `kanbanr position` with no board falls back to the folder name and says so on stderr (`repo: named after the folder; no board here`).

*Facts (F):* `facts_version(head_commit(data_dir).unwrap_or("none"), facts_rev)`, where `facts_rev` is `facts::load(store, p)` → `Facts::content_rev()` when [FTR-005](/p/kanbanr/feature/FTR-005)'s `projects/<id>/facts.yaml` exists and "" otherwise (FTR-005 builds before this item, so `project_facts` reads it from the start). The binary's version, the OpenAPI version and the schema number never enter.

*`--at`:* a CD-2 position text (not a pick: [FTR-004](/p/kanbanr/feature/FTR-004)'s `--at` on its repository-doc surfaces takes a pick such as `main`, an item or a release, whose grammar accepts a position text as its last rule; `view docs --at` taking a pick is a follow-up after both land). Parse with the project's repo name; equal to the live position → answer live (exact, since the live read is the reference); `dirty == None` and `coderepo::rev_parse(root, commit)` succeeds → `Resolved::Commit` with `changed` empty, every read through `read_at` goes to objects, nothing is checked out, and the answer is exact; otherwise `PositionUnavailable`. A dirty position is answerable only by the checkout still in that state, since old uncommitted bytes cannot be rebuilt: the same rule as katalogr's.

*Exact and the ID:* a view is exact when every byte it read came through `read_at` without `position moved`. `docs_view_live` reads the position, builds the view, and on `position moved` reads the position again and builds once more; a second failure answers `exact: false`, `view_id: None`, `positions: [the last position read]`, `warnings: ["the checkout changed while the view was read; try again"]`. The ID is computed only for an exact answer (CD-4).

*The answer bytes:* `answer_bytes` is the one serialisation used by the CLI's `--json`, the daemon's body and every byte comparison; the text form of the CLI is derived from it and never compared.

*`PositionUnavailable`:* the CLI prints the variant's Display text (`position <wanted> is not here: this checkout is at <available text>`) and exits 6; with `--json` it prints `{"error":"position-unavailable","wanted":"<text>","available":[{repo,commit,dirty}]}` instead (katalogr's shape), built in the CLI from the variant's fields. The daemon answers 409 with the Display text as its body, as `core_err` does for every core error; a JSON error body for the daemon is not part of this item. A bad `--at` text is parsed in the CLI with `PositionRef::parse` before any call, printed as `bad position: …` and exits 2; the route validates it again and answers 400.

*Warnings:* `ViewAnswer.warnings` is a list of plain sentences; the CLI prints each as `warning: <text>` on stderr in text mode and leaves them in the JSON in `--json` mode; the daemon returns them in the body; the monitor, when [FTR-004](/p/kanbanr/feature/FTR-004) draws a view, shows each under the provenance line ("exact at `<position text>`") as plain text with no icon. The imported-snapshot case: kanbanr's own views always read a checkout, so kanbanr never produces that warning itself; a daemon started with no repository answers `PositionUnavailable` with `available: []` and the message "no checkout on this machine: a view needs the code repository, or a saved snapshot ([FTR-016](/p/kanbanr/feature/FTR-016))". When [FTR-016](/p/kanbanr/feature/FTR-016) forwards a katalogr answer whose `exact` is true for a repo with no root there, it appends `snapshot_warning(repo, commit)` prefixed `katalogr: ` so the person sees which tool is speaking; `snapshot_warning` and the display rule are built here so FTR-016 only calls them.

*CLI text forms.* `kanbanr position`:
```
<position text>
repo:    <name>
branch:  <branch or (detached)>
commit:  <40 hex, or none (no commit yet)>
changed: <n> uncommitted path(s)
  M a.txt            <- blob 5ea2ed41…
  D src/b.txt
  A new.txt          <- blob …
```
(`M` for a tracked path whose bytes differ, `D` deleted, `A` not in HEAD; the first 20, then `… and <k> more`). `kanbanr view docs`: the Mermaid, then `view: <id>` or `not exact (<warning>)`, and `at: <position text>`.

*Routes.* `GET /projects/{p}/position` → `PositionAnswer`; `GET /projects/{p}/views/docs?root=docs&max-nodes=60&at=<text>` → `answer_bytes`, media type `application/json`. Both need the repository: `reads_code_repo` gains `["projects", _, "position"]` and `["projects", _, "views", _]`; without one the dispatch error is the existing "run it from the project folder" shape (`CoreError::Unsupported`). Query parameters other than `root`, `max-nodes` and `at` are refused by `only_params` as `CoreError::Unsupported` (400), so a misspelt argument cannot silently become a default (L-22).

**Concurrency and failure handling.** Reads only; no board write, no lock. git failures carry git's stderr (`CoreError::Git`, 409 through the daemon as today). A missing repository, a bad `at`, and an unavailable position are three distinct errors with three distinct exits (1, 2, 6). The daemon's codes come from `CoreError::status()` alone: `PositionUnavailable` 409 (new arm), `Unsupported` 400 (existing). Nothing retries git; the only retry is the one position re-read in `docs_view_live`.

**Configuration.** No setting. `max-nodes` 60 and `root` `docs` are the view's defaults, as in SPK-001; the budget is the number SPK-001's result sets (proposed 200 ms warm at 10k files; 100 µs per ID). A stat cache is not part of this item: if the budget is missed, that is reported for a decision ([SPK-001](/p/kanbanr/feature/SPK-001) Q5), not worked around here.

**Dependencies, security, performance.** No crate beyond SPK-001's `sha2`. Trusted input: the person's repository and board; `at` text is validated to 40/64 lower-case hex before it reaches git, so no argument injection is possible (and `rev_parse` passes it as one argument, never through a shell). A position reveals hashes only; `available` lists positions, never a root. A view holds repo-relative paths only; the test checks the body for the scratch root and the temporary directory. Budgets measured by `position::tests::read_position_10k_files_within_budget` (a release-build figure: SPK-001 measured 141.8 ms release and 224.1 ms debug at 10,000 files, so the budget is asserted only under `cfg(not(debug_assertions))`, and as budget × 2 under a recorded load above 4 so a busy CI box does not fail it for being busy; a debug build prints the number and asserts nothing) and `position::tests::view_id_under_100_microseconds` (1,000 IDs, median).

**Monitor / CLI / skill / docs.**
- *Monitor:* nothing drawn and nothing in `web/` in this item; the routes exist for [FTR-004](/p/kanbanr/feature/FTR-004)'s picker and [FTR-016](/p/kanbanr/feature/FTR-016)'s views. `web/scripts/check-api-types.mjs` checks only the routes `web/src/api.ts` calls, so a route the monitor does not call yet needs no TypeScript type.
- *CLI:* `kanbanr position [--json]`, `kanbanr view docs [--root R] [--max-nodes N] [--at P] [--json]`; both `Read` in `command_access`; exit 6 for an unavailable position, 2 for bad text.
- *Skill:* one short section "Positions and views" in `skill/kanbanr/SKILL.md`'s command reference: what a position is, that an ID appears only on an exact answer, that `--at` takes a commit position from any branch with nothing checked out, and that a dirty position is answerable only while the checkout is at it.
- *Docs:* `reference/cli.md` (the two commands), `reference/http-api.md` (the two routes, 409, the `PositionUnavailable` shape), `architecture/overview.md` (a "Positions and views" paragraph under Components, with the measured numbers and two facts of SPK-001's result: a submodule's own state does not move the position, because gitlinks are skipped as katalogr's code skips them, while a committed pointer change does; and a checkout whose filters change the bytes (`core.autocrlf`, `text=auto`) reads dirty wherever the raw worktree bytes differ from the blob, even where `git status` says clean, so on such a checkout a view is exact only at the live position), `project/stability.md` ("Not covered": positions, view IDs and the katalogr contract until used, as ADR-0014 says), `using/living-docs.md` (a view is exact at a position; what the ID means). `CHANGELOG.md` under Unreleased, Added: "**A shared position and a view ID (FTR-003).** `kanbanr position` prints the checkout's position (commit plus a hash of uncommitted changes), computed byte for byte as katalogr computes it; `kanbanr view docs` is the first view answered for a position, with an ID that repeats whenever the position, the board and the question repeat." Then `tools/docs/sync.sh` (L-38).

**Test plan.**

| Requirement | Tests | What each proves |
|---|---|---|
| R-1 | `position::tests::text_roundtrip`, `position::tests::bad_text_is_error` (unit) | the three forms, JSON, and katalogr's twelve bad texts |
| R-1 | `local_mode::cli_view_refuses_a_bad_at_text_with_exit_2` (integration) | `--at zz` exits 2 with "bad position" |
| R-2 | `position::tests::hash_matches_spec_vector` (unit); `edit_changes_hash`, `staging_alone_changes_nothing`, `untracked_counts_ignored_does_not`, `deleted_uses_dash`, `revert_to_head_is_clean`, `mode_change_does_not_count` (`#[cfg(unix)]`), `unborn_head_has_no_commit` (integration) | each CD-2 rule on a scratch repository under the temporary directory |
| R-3 | `position::tests::shared_file_cases_match` (integration), `shared_file_covers_required_cases` (unit) | every case exact, twice; the file is plain data with the required names |
| R-4 | `position::tests::view_id_matches_the_shared_vector` (unit) | `v1-096ec1a42f3e9b74ae0f0348152caeb2` for katalogr's vector |
| R-4 | `views::tests::id_changes_with_position_question_and_facts` (integration) | one repository: an edit, a commit, another `max-nodes`, another board commit each change the ID; repeating any state repeats it |
| R-4 | `views::tests::facts_cover_board_commit_and_facts_record_not_the_binary` (unit) | `facts_version` depends on both inputs and on nothing else; a changed facts record changes F; `CARGO_PKG_VERSION` is absent from the inputs by construction (the test calls it with the same inputs and compares against a fixed hex) |
| R-5 | `views::tests::docs_view_repeats_byte_for_byte` (integration) | two `answer_bytes` at one position and board commit are equal |
| R-5 | `views::tests::docs_view_body_holds_no_clock_host_or_absolute_path` (integration) | the body contains neither the scratch root, the temporary directory, the host name, nor a date of this year |
| R-6 | `views::tests::at_a_clean_commit_answers_from_objects` (integration) | `--at <main's commit>` while a branch with other content is checked out: the view shows main's docs, HEAD and the index are unchanged, the answer is exact with an ID equal to the one computed when main was checked out |
| R-6 | `views::tests::at_the_live_dirty_position_answers` (integration) | `--at <live dirty text>` answers exact |
| R-6 | `views::tests::at_an_unavailable_position_lists_the_live_one` (integration) | an old dirty text and an unknown commit both give `PositionUnavailable` naming the live position |
| R-6 | `local_mode::cli_view_at_an_unknown_position_exits_6` (integration) | exit 6, the message, and the JSON shape with `--json` |
| R-7 | `views::tests::a_file_changed_during_the_read_gives_no_id` (integration) | with a hook that edits an uncommitted doc between the position read and the file read (a test-only callback on `docs_view_live`), the answer is not exact, has no ID and carries the warning; without the hook it is exact |
| R-7 | `views::tests::id_only_when_exact` (unit) | an answer with `exact: false` serialises with no `view_id` key |
| R-8 | `local_mode::cli_position_prints_the_checkout_position_without_a_board` (integration) | in a scratch repository with no board: the text form, the `repo:` fallback note, `--json` equals `PositionAnswer` |
| R-8 | `local_mode::cli_view_docs_prints_mermaid_and_the_id` (integration) | with a scratch board and repository: Mermaid passes `mermaid_lint`, `view:` line present, `--json` equals `answer_bytes` |
| R-8 | `view_daemon::the_daemon_serves_the_position_and_the_docs_view` (integration) | `kanbanr serve` started in the scratch repository answers both routes with the same bytes the CLI prints; `at=` of an unavailable position is 409 |
| R-8 | `local_mode::cli_position_and_view_docs_repeat_at_main_a_branch_and_uncommitted` (integration) | SPK-001's proof on the shipped commands: `kanbanr position` and `kanbanr view docs --json` at main, at a branch and live with an uncommitted edit, each twice, in a scratch repository and board under `temp_dir`: three distinct positions and IDs, each pair byte-identical |
| R-9 | `views::tests::warnings_travel_with_the_answer` (unit) | `warnings` round-trips through `answer_bytes` and is absent when empty; `snapshot_warning` gives the fixed text |
| R-9 | `local_mode::cli_view_prints_warnings_on_stderr_and_in_json` (integration) | the not-exact answer's warning appears as `warning:` on stderr in text mode and in `warnings` in JSON |
| R-10 | `position::tests::read_position_10k_files_within_budget`, `position::tests::view_id_under_100_microseconds` (integration) | the budgets, with the load average printed |
| R-11 | `server::contract_matches_openapi` (integration, existing) | the regenerated document matches what the daemon serves, new routes included |

Names are what the runner prints: `position::tests::…` and `views::tests::…` are `#[cfg(test)] mod tests` in `kanbanr-core`; `local_mode::…` and `view_daemon::…` are in `api/crates/kanbanr-cli/tests/`; `server::…` in `api/crates/kanbanr-server/tests/contract.rs`. Every scratch repository and board is under `std::env::temp_dir()` and asserted to be the test's own before any write (L-41); paths are compared resolved (L-46).

**ADRs.** Rests on [ADR-0014](/p/kanbanr/docs/file/decisions/0014-code-intelligence-is-linked-by-a-contrac.md) (decision 4, "Answer for one position"), [ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md) (these are reads), and katalogr's [FEAT-043](/p/katalogr/feature/FEAT-043) chain decisions CD-2 to CD-5, which katalogr records in its ADR-0031. One amendment to ADR-0014 is proposed, drafted in the questions file: kanbanr's facts part, the repo name, exit 6/409, and that kanbanr reads a position through git plumbing and raw blob ids, never `git status`.

**Decided (15 Nov 2026).** The item ships the `docs` view (`kanbanr view docs`, `GET /projects/{p}/views/docs`), not only the position and the ID (Q1 a). A position nobody holds is exit 6 and HTTP 409, naming the position held (Q2 a). F is the SHA-256 of the board's HEAD commit and the project's facts revision (Q3 a); the second input is "" while no facts record exists (Q4 a). ADR-0014 is amended by a dated paragraph (the draft in the questions file), not a new ADR (Q5 a). T1 and T7 wait for SPK-001's result doc and the person's reading of it (Q6). Nothing is drawn in the monitor (Q7 a). No stat cache (Q9). The daemon's message for a missing repository stands as written (Q10). `--at` here is a position text; a pick is FTR-004's grammar. R-8's `walkthrough:` test is an integration test on the shipped commands: the [FTR-037](/p/kanbanr/feature/FTR-037) harness has no step that compares a command's output, so the walkthrough would never have been recorded; `tools/walkthroughs/` is not created. Build order: after [SPK-001](/p/kanbanr/feature/SPK-001) and [FTR-005](/p/kanbanr/feature/FTR-005) (whose `facts::load` `project_facts` reads); before [FTR-004](/p/kanbanr/feature/FTR-004) and [FTR-016](/p/kanbanr/feature/FTR-016), which call `PositionRef`, `read_position`, `blob_id` and `is_view_id`.

**Open questions.** For the person: the budget value for R-10 is SPK-001's Q5 (200 ms proposed; set from the result doc).


**Answered by the person (15 Nov 2026).** No person question was left on this item after the review; the cross-design resolutions (position signatures canonical here) stand.


**As built (15 Nov 2026).** `views::project_facts` passes `""` as the facts revision until [FTR-005](/p/kanbanr/feature/FTR-005) lands and wires `facts::load(...).content_rev()` into it (one line, FTR-005 T1). The repository docs this item wrote live under `docs/src/…`; [MNT-002](/p/kanbanr/feature/MNT-002) renames that folder to `docs/guide/…` later, so this Design's `docs/guide/…` paths describe the state after MNT-002. A monitor started outside any checkout answers 409 with "no checkout on this machine: a view needs the code repository (start `kanbanr serve` from the project folder) or a saved snapshot (FTR-016)".

### Implementation tasks
- **T1** `src/position.rs`, `src/error.rs`: `PositionAnswer`, `ChangedPath`, `position_answer`, `Resolved`, `resolve_position`, `CoreError::PositionUnavailable` (Display as the CLI text above). Tests `views::tests::at_a_clean_commit_answers_from_objects`, `views::tests::at_the_live_dirty_position_answers`, `views::tests::at_an_unavailable_position_lists_the_live_one` (R-6; the `docs_view_live` parts of them come with T3), `position::tests::text_roundtrip`, `position::tests::bad_text_is_error` (R-1, carried from SPK-001). Depends on SPK-001 T1–T4. **Waits for SPK-001's finding** on Q3 (the reading of git) and Q4 (submodules): take the module as the result doc says. [sonnet]
- **T2** `src/git.rs`, `src/views.rs`: `head_commit` (libgit2), `project_facts` (reads `facts::load` from [FTR-005](/p/kanbanr/feature/FTR-005)), `snapshot_warning`; `facts_version` as in SPK-001. Tests `views::tests::facts_cover_board_commit_and_facts_record_not_the_binary` (R-4), `views::tests::warnings_travel_with_the_answer` (R-9), `views::tests::id_only_when_exact` (R-7). Depends on SPK-001 T5. [haiku]
- **T3** `src/views.rs`: `docs_view_live` with the one retry and the not-exact answer; a `#[cfg(test)]` hook between the position read and the file reads for the test. Tests `views::tests::a_file_changed_during_the_read_gives_no_id` (R-7), `views::tests::docs_view_repeats_byte_for_byte`, `views::tests::docs_view_body_holds_no_clock_host_or_absolute_path` (R-5), `views::tests::id_changes_with_position_question_and_facts` (R-4). Depends on T1, T2. [sonnet]
- **T4** `src/dispatch.rs`, `src/error.rs`, `kanbanr-server/src/routes.rs`: the two GET routes (query parameters `root`, `max-nodes`, `at` through `query_param`; `only_params` refuses any other key); `CoreError::PositionUnavailable` with its Display and the `status()` arm `PositionUnavailable { .. } => 409`; `reads_code_repo` lists the two routes; `core_err` is untouched. Tests `view_daemon::the_daemon_serves_the_position_and_the_docs_view` (R-8). Depends on T3. [sonnet]
- **T5** `kanbanr-cli/src/backend.rs`, `kanbanr-cli/src/main.rs`: `Backend::get_in` maps its error with `anyhow::Error::new` instead of `anyhow!(e.to_string())` (same text, typed); `Command::Position { }` and `Command::View { op: String /* only "docs" */, root, max_nodes, at }` under `Access::Read`; `position` calls `position::position_answer` directly (no board needed, like `where`), naming the repo from the project when a board is found; `view` parses `--at` with `PositionRef::parse` first (exit 2 on a bad text), then goes through `client.get_in("/projects/{p}/views/docs?…", repo)`; text forms as above; on an error that `downcast_ref::<CoreError>()`s to `PositionUnavailable`, print the text (or the JSON shape with `--json`) and `std::process::exit(6)`, as `git doctor` exits 1. Tests `local_mode::cli_position_prints_the_checkout_position_without_a_board`, `local_mode::cli_view_docs_prints_mermaid_and_the_id` (R-8), `local_mode::cli_view_at_an_unknown_position_exits_6` (R-6), `local_mode::cli_view_refuses_a_bad_at_text_with_exit_2` (R-1), `local_mode::cli_view_prints_warnings_on_stderr_and_in_json` (R-9). Depends on T4. [sonnet]
- **T6** `src/openapi.rs`, `docs/guide/reference/openapi.json`: the two routes, `PositionAnswer`, `ViewAnswer`, the 409 answer; regenerate with `cargo run --locked -p kanbanr-core --features schema --example openapi` (CI runs the same with `-- --check`). No `web/` change. Tests `server::contract_matches_openapi` (R-11). Depends on T4. [haiku]
- **T7** `src/position.rs`: `position::tests::read_position_10k_files_within_budget` (budget from SPK-001's result, 200 ms; asserts only in a release build, `cfg(not(debug_assertions))`, and budget × 2 when the recorded load average is above 4; a debug build prints the number without asserting), `position::tests::view_id_under_100_microseconds` (R-10); record the numbers and the load in `design/overview.md`'s component text (T9). Depends on SPK-001 T7. **Waits for SPK-001's finding** on Q5 (the budget value). [haiku]
- **T8** Remove `examples/spike_view.rs` and `tools/spike/view-at-a-position.sh` (keep `views::proof` and its test); `api/crates/kanbanr-cli/tests/local_mode.rs`: `cli_position_and_view_docs_repeat_at_main_a_branch_and_uncommitted` (R-8) as the Test plan says, under `std::env::temp_dir()` (L-41), paths compared resolved (L-46). Depends on T5. [haiku]
- **T9** Skill, docs, changelog: `skill/kanbanr/SKILL.md` ("Positions and views" in the command reference), `docs/guide/reference/cli.md`, `docs/guide/reference/http-api.md`, `docs/guide/architecture/overview.md`, `docs/guide/project/stability.md`, `docs/guide/using/living-docs.md`; board docs `design/overview.md` (component "Positions and views" with the numbers), `design/data-flow.md` (a view request), `design/data-model.md` (`PositionRef`, `ViewAnswer`), and the ADR-0014 amendment once approved; the CHANGELOG line above; `tools/docs/sync.sh`. Depends on T5, T6, T7, T8. [sonnet]

### Affects docs
- /p/kanbanr/docs/file/design/overview.md — a new component, "Positions and views", with the measured budgets
- /p/kanbanr/docs/file/design/data-flow.md — how a view request flows from CLI or daemon through position, objects and the ID
- /p/kanbanr/docs/file/design/data-model.md — `PositionRef`, `PositionAnswer`, `ViewAnswer` as wire types
- /p/kanbanr/docs/file/decisions/0014-code-intelligence-is-linked-by-a-contrac.md — the amendment (facts part, repo name, exit 6/409, git plumbing not status) and its compliance line "A view repeated at the same position gives the same ID"
- /p/kanbanr/feature/SPK-001 — whose result this item takes as input
- /p/kanbanr/feature/FTR-004, /p/kanbanr/feature/FTR-016, /p/kanbanr/feature/FTR-005 — which build on the routes, the warnings and the facts revision