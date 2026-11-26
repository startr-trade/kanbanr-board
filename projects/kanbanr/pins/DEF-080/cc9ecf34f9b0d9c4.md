# git history reads return nothing when libgit2 cannot open a repository, so delegation checks read as not granted

**Why.** Found designing [FTR-030](/p/kanbanr/feature/FTR-030) (16 Nov 2026). `git::file_history` returns an empty list when libgit2 cannot read a repository, for example one owned by another user (git's safe.directory rule). Callers then quietly read "no history", and a granted delegation reads as not granted. It should be an error that names the repository and the reason, or at least a warning.

## Design

**What exists.**
- `api/crates/kanbanr-core/src/git.rs`:
  - `pub fn file_history(dir: &Path, rel: &str) -> Vec<FileVersion>` (line 963). `pub fn file_versions(dir: &Path, rel: &str) -> Vec<String>` (line 914).
  - Both call `Repository::discover(dir)` and return `Vec::new()` on any error: from `discover`, from `revwalk`, from `push_head` (which includes an unborn HEAD) and from `set_sorting`.
  - Both iterate `walk.flatten()`, so a revwalk item that fails (a shallow or partial clone missing a parent) is dropped silently. The history then looks shorter than it is.
- `file_history` has one caller: `decisions::granted_through_kanbanr(store, p, id) -> bool` (`decisions.rs:805`). In turn that is called by:
  - `decisions::view`, which sets `DelegationView.not_granted_through_kanbanr` (`decisions.rs:1233`);
  - `write.rs:679`, which refuses a Claude verdict with "… was not granted through kanbanr: … changed outside it, or the grant was written into the file by hand";
  - the tests at `decisions.rs:2338-2366`.
- `file_versions` has one caller: `releases::notes_templates` (`releases.rs:4149`), which reads earlier notes templates from `config.yaml`'s history.
- `git::is_clean` (line 209) returns `Ok(())` when the repository cannot be opened, so `granted_through_kanbanr` passes its dirty check and then fails on the empty history.
- The web Review page shows "not granted through kanbanr: nothing is taken under it" from `not_granted_through_kanbanr` (`web/src/pages/review/DecisionsHere.tsx`). The type is in `web/src/types.ts:1156`.
- git2 0.21 (vendored libgit2) reports the owner check as `git2::ErrorCode::Owner`.
- Out of scope: `DocHistory` already answers `None` (unknown) when it cannot open the repository (`git.rs`, `Opened::Failed`), which is not a silent "no". The `Option`-returning helpers (`head_commit` and others) are not history reads.

**Where.**
- `api/crates/kanbanr-core/src/git.rs`: new types and a new open function; two signatures change.
- `api/crates/kanbanr-core/src/decisions.rs`: a three-valued provenance; `DelegationView` gains one field.
- `api/crates/kanbanr-core/src/write.rs`: the refusal text.
- `api/crates/kanbanr-core/src/releases.rs`: `notes_templates` falls back.
- `api/crates/kanbanr-cli/src/main.rs`: `decisions show` prints the new field.
- `web/src/types.ts`, `web/src/pages/review/DecisionsHere.tsx`, and a new check script, `web/scripts/check-grant-unverifiable.mjs`, with its `package.json` script and a `ci.yml` step.
- `docs/guide/reference/openapi.json`, regenerated.
- Docs and the changelog.

No new crate, route or file on the board.

**Schema.** No board change. One additive API field:
- `DelegationView.grant_unverifiable: Option<String>`, with `#[serde(default, skip_serializing_if = "Option::is_none")]`.
- An older monitor ignores it. An older CLI reading a newer daemon ignores it.
- `not_granted_through_kanbanr` keeps its meaning (written by hand, or not committed) and is false when the history cannot be read.

**Public signatures** (`git.rs`):
```rust
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum HistoryReason {
    NotARepository,
    OwnedByAnotherUser,
    Incomplete(String),   // libgit2's message for the commit it could not read
    Other(String),        // libgit2's message
}
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct HistoryError { pub repo: PathBuf, pub reason: HistoryReason }
impl std::fmt::Display for HistoryError { … }   // "cannot read the git history of <repo>: <reason text>"
impl HistoryError { pub fn reason_text(&self) -> String; } // the reason alone, no path (for pages served to others)
impl std::error::Error for HistoryError {}
pub fn reason_of(e: &git2::Error) -> HistoryReason;
pub fn open_history(dir: &Path) -> Result<Repository, HistoryError>;
pub fn file_history(dir: &Path, rel: &str) -> Result<Vec<FileVersion>, HistoryError>;
pub fn file_versions(dir: &Path, rel: &str) -> Result<Vec<String>, HistoryError>;
pub fn warn_once(key: &str, text: &str);
```
- `reason_of` maps libgit2 errors to reasons:
  - `ErrorCode::Owner` becomes `OwnedByAnotherUser`;
  - `ErrorCode::NotFound` with class `Repository` becomes `NotARepository`;
  - anything else becomes `Other(e.message())`.
- `open_history` runs `Repository::discover(dir)`. On error it returns `HistoryError { repo: dir, reason: reason_of(&e) }`. It is the one place the reason is classified.
- The reason texts, verbatim:
  - `NotARepository`: `it is not a git repository`.
  - `OwnedByAnotherUser`: `it is owned by another user, and git refuses such a repository (its safe.directory rule); run kanbanr as the folder's owner, or trust it with git config --global --add safe.directory <repo>`.
  - `Incomplete(m)`: `its history is incomplete (a shallow or partial clone?): <m>`.
  - `Other(m)`: `<m>`.
- `file_history` and `file_versions`:
  - open with `open_history`;
  - `revwalk()` and `set_sorting` errors become `Other`;
  - `push_head()` with `ErrorCode::UnbornBranch` (no commits yet) returns `Ok(vec![])`, and any other error becomes `Other`;
  - each walk item that is `Err(e)`, and each `find_commit` that fails, stops the walk with `Incomplete(e.message())`;
  - otherwise they behave as today: a path absent from a commit is skipped, and so are non-UTF-8 blobs.

  `HistoryError.repo` is the repository's workdir when it opened (`repo.workdir()`), else the `dir` given.
- `warn_once` writes `note: <text>` to stderr once per `key` per process, through a `static SEEN: OnceLock<Mutex<HashSet<String>>>`. It uses the same pattern as [FTR-030](/p/kanbanr/feature/FTR-030) T1's index note; if that lands first, reuse its helper instead.

**Decisions** (`decisions.rs`):
```rust
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum Provenance { ThroughKanbanr, Elsewhere, Unverifiable(String) }
pub fn grant_provenance(store: &Store, p: &str, id: &str) -> Provenance;
pub fn granted_through_kanbanr(store: &Store, p: &str, id: &str) -> bool; // == ThroughKanbanr
```
- `grant_provenance` makes today's checks in today's order. A dirty `decisions.yaml` gives `Elsewhere`.
- When `file_history` returns `Err(e)`, the result is `Unverifiable(e.to_string())`, which names the repository.
- The rest is as today: no grant found in the history, or a first grant commit without a `Kanbanr-Origin: monitor|terminal` line, gives `Elsewhere`; else `ThroughKanbanr`.
- `granted_through_kanbanr` keeps its signature, so existing callers and tests are unchanged in meaning: an unverifiable grant is not honoured. It fails closed.
- `decisions::view` sets `not_granted_through_kanbanr = granted && matches!(prov, Elsewhere)` and `grant_unverifiable = granted.then(|| …Unverifiable(r) => r)`. It computes `grant_provenance` once per delegation.

**Write refusal** (`write.rs:679`). The bool call is replaced by `match decisions::grant_provenance(store, &p, &named)`:
- `Elsewhere`: today's message, unchanged.
- `Unverifiable(why)`: `Err(refuse(format!("{named} could not be checked: {why}. Nothing is taken under it until kanbanr can read the board's history.")))`.

**Release notes** (`releases.rs:notes_templates`). On `Err(e)` from `file_versions`, call `git::warn_once(&format!("notes-history:{}", e.repo.display()), &format!("{e}; using today's notes template only"))` and return `vec![current]`. Today's answer when the history is readable is unchanged.

**Concurrency and failure handling.**
- The reads stay read-only. `warn_once` takes a mutex, and on a poisoned lock it prints anyway.
- Nothing is retried: the error is the answer, and the person fixes the ownership.

**Configuration.** None.

**Dependencies, security, performance.**
- No new crate.
- Security: still fail closed. An unreadable history never honours a grant, but now says why.
- `grant_unverifiable` carries a server path in the monitor's delegations panel, which is the person's own monitor. On a hosted read-only site ([FTR-040](/p/kanbanr/feature/FTR-040)), `/api/boards` uses `reason_text()` without the path. The decisions route is served there too, and it names the checkout path inside the container (`/boards/<name>`), which reveals nothing of the host.
- Performance: unchanged. One `discover` per read, as today.

**Monitor / CLI / skill / docs.**
- *Review page, delegations panel* (`pages/review/DecisionsHere.tsx`, beside the `not_granted_through_kanbanr` branch). When `g.grant_unverifiable` is set, show ` · <strong>can't be checked</strong>: {g.grant_unverifiable}; nothing is taken under it until it can`. The wording is the one the person chose (Decided, below).
- *`kanbanr decisions show`*: under the delegation, `  can't be checked: <reason>`. With `--json`, the field passes through.
- *Docs*:
  - `docs/guide/using/with-claude.md`, the delegations section: one paragraph on "can't be checked", what causes it (most often a board folder owned by another user, under git's safe.directory rule) and the fix.
  - `docs/guide/using/the-monitor.md`: the panel's new line.
- *CHANGELOG*, Fixed: "A delegation whose grant cannot be checked, because the board's git history cannot be read (for example a folder owned by another user), now says so and why, instead of reading as not granted through kanbanr (DEF-080)."
- *Skill*: no change. The refusal message is self-explanatory.

**Test plan.**

| Requirement | Tests | What each proves |
|---|---|---|
| R-1 history reads name the repository and reason | `git::tests::file_history_names_the_folder_and_says_it_is_not_a_repository` | On a plain temp folder (under `std::env::temp_dir()`, L-41), `file_history` and `file_versions` are `Err` with that folder as `repo`, `NotARepository`, and Display containing "is not a git repository". |
| R-1 | `git::tests::an_owner_refusal_is_named_as_another_users_repository` | `reason_of(&git2::Error::new(ErrorCode::Owner, ErrorClass::Config, "x"))` is `OwnedByAnotherUser`, and the text names safe.directory and the repository. Owner is not faked on disk, since that needs another user. |
| R-1 | `git::tests::a_repository_with_no_commits_has_an_empty_history` | After `git init` with no commit, both reads give `Ok(vec![])`: the empty case (L-29). |
| R-1 | `git::tests::a_walk_that_cannot_read_a_commit_is_reported_incomplete` | In a repository of two commits, deleting the first commit's loose object file under `.git/objects` makes `file_history` `Err(Incomplete(_))`, not a one-entry list. |
| R-2 provenance is three-valued | `decisions::tests::an_unreadable_history_reads_as_unverifiable_not_as_not_granted` | Grant DLG-002 through kanbanr, as the existing test does, then rename the board's `.git` to `.git-away`. `grant_provenance` is `Unverifiable(…)` naming the folder; `view` gives `not_granted_through_kanbanr == false` and `grant_unverifiable` set. Put back, it is `ThroughKanbanr`. |
| R-2 Claude's verdict is refused, naming why | `decisions::tests::a_verdict_under_a_grant_whose_history_cannot_be_read_is_refused_naming_the_reason` | The same setup: `write(…, {"delegation": "DLG-002"}, Origin::Conversation)` is `Refused` containing "could not be checked" and "is not a git repository". |
| R-2 the page says it | `web::check_review_page_says_a_grant_cannot_be_checked_and_why` | `web/scripts/check-grant-unverifiable.mjs` asserts that `pages/review/DecisionsHere.tsx` renders `grant_unverifiable` with "can't be checked", that `types.ts` declares the field, and that the panel does not also say "not granted through kanbanr" for it. It uses the same static style as `check-read-only.mjs`, and prints the name. |
| R-4 fail closed (the person's constraint) | `decisions::tests::a_verdict_under_a_grant_whose_history_cannot_be_read_is_refused_naming_the_reason` | The unverifiable grant never lets Claude's verdict through. |
| R-3 notes templates fall back | `releases::tests::notes_templates_fall_back_to_todays_when_the_history_cannot_be_read` | With a template configured and `.git` moved away, `notes_templates` returns exactly today's template, and does not panic. |

**ADRs.**
- [ADR-0019](/p/kanbanr/docs/file/decisions/0019-decisions-are-taken-where-the-project-ch.md) (delegations): provenance still fails closed.
- [ADR-0004](/p/kanbanr/docs/file/decisions/0004-a-guardrail-that-cannot-run-steps-aside.md) does **not** apply. A provenance check that cannot run refuses rather than steps aside, because stepping aside would let Claude decide unchecked. T6 adds one compliance line to ADR-0004 saying so (adr-numbers.md, "Amendments and notes"): "Provenance of a delegation is not a guardrail: when the board's history cannot be read it fails closed and says why ([DEF-080](/p/kanbanr/feature/DEF-080))." No new ADR.

**Decided (16 Nov 2026, the person): fail closed, and say why** (decisions.md B-31). A grant whose provenance cannot be checked is never honoured; Claude's verdict under it is refused naming the reason. The reason: provenance decides whether a person's agreement exists ([ADR-0019](/p/kanbanr/docs/file/decisions/0019-decisions-are-taken-where-the-project-ch.md)), and stepping aside would reopen the hand-written-grant hole (G-3). Recorded as constraint R-4 in the definition.

**Decided (16 Nov 2026, the person): the panel's line reads " · **can't be checked**: <reason>; nothing is taken under it until it can"**, with the reason (repository and the safe.directory fix) in the text, not a tooltip (B-31). The reason: it puts the fix in front of the person. `web::check_review_page_says_a_grant_cannot_be_checked_and_why` asserts the literal "can't be checked".

**Decided (16 Nov 2026, the person): the other `Option`-returning git helpers stay as they are** (`head_commit`, `identity` and the rest; B-31). Their callers already read `None` as "unknown". A follow-up is filed only if one is found reading `None` as "no".

**Open questions.** None.

### Implementation tasks
Wave 3, slot S4, merge 1 (waves.md). Predecessors: none among the SP-004 items; read every docs path as `docs/guide/…` ([MNT-002](/p/kanbanr/feature/MNT-002) lands first, conflicts.md X7). DEF-080 T1 owns `git::warn_once` (X12): [FTR-030](/p/kanbanr/feature/FTR-030) T1 and [FTR-040](/p/kanbanr/feature/FTR-040) T1/T3 call it and `open_history`, and build after T1 (the `git.rs` chain DEF-080 T1 → FTR-040 T1 → FTR-059 → FTR-030 T1, X24). T5 merges on `ReviewPage.tsx` after [DEF-076](/p/kanbanr/feature/DEF-076) and before [DEF-089](/p/kanbanr/feature/DEF-089) T5 and [FTR-038](/p/kanbanr/feature/FTR-038) (X4); if it misses FTR-038 T6's move it targets the moved component.

- **T1** `api/crates/kanbanr-core/src/git.rs`: `HistoryReason`, `HistoryError` (with Display and `reason_text`), `reason_of`, `open_history`, `warn_once`. `file_history` and `file_versions` return `Result` as specified. Tests `git::tests::file_history_names_the_folder_and_says_it_is_not_a_repository`, `git::tests::an_owner_refusal_is_named_as_another_users_repository`, `git::tests::a_repository_with_no_commits_has_an_empty_history` and `git::tests::a_walk_that_cannot_read_a_commit_is_reported_incomplete` (R-1). Depends on —. [sonnet]
- **T2** `api/crates/kanbanr-core/src/releases.rs:notes_templates`: the fallback with `warn_once`. Test `releases::tests::notes_templates_fall_back_to_todays_when_the_history_cannot_be_read` (R-3). Depends on T1. [haiku]
- **T3** `api/crates/kanbanr-core/src/decisions.rs`: `Provenance` and `grant_provenance`; `granted_through_kanbanr` re-expressed on top of it; `DelegationView.grant_unverifiable`; `view` as specified. `api/crates/kanbanr-core/src/write.rs:679`: the `match` and the new message. Tests `decisions::tests::an_unreadable_history_reads_as_unverifiable_not_as_not_granted` and `decisions::tests::a_verdict_under_a_grant_whose_history_cannot_be_read_is_refused_naming_the_reason` (R-2); the existing provenance tests must still pass. Depends on T1. [sonnet]
- **T4** `api/crates/kanbanr-cli/src/main.rs`, `decisions show` text output: the `can't be checked:` line. Regenerate `docs/guide/reference/openapi.json` (`cargo run -p kanbanr-core --features schema --example openapi`); `server::contract_matches_openapi` (in `api/crates/kanbanr-server/tests/contract.rs`) must pass. Depends on T3. [haiku]
- **T5** `web/src/types.ts` (`grant_unverifiable?: string` on the delegation view) and `web/src/pages/review/DecisionsHere.tsx` (the line above). `web/scripts/check-grant-unverifiable.mjs` (new), `"check:grant-unverifiable"` in `web/package.json`, a `.github/workflows/ci.yml` web-job step `run: npm run check:grant-unverifiable`, and that step's `LOCAL` classification in `scripts/ci_local.py` PLAN. Test `web::check_review_page_says_a_grant_cannot_be_checked_and_why` (R-2). Depends on T3. [haiku]
- **T6** Docs and changelog. Depends on T3, T5. [haiku]
  - The paragraph in `docs/guide/using/with-claude.md` and the line in `docs/guide/using/the-monitor.md`.
  - The CHANGELOG Fixed line.
  - The one compliance line on board doc `decisions/0004-a-guardrail-that-cannot-run-steps-aside.md` (text above), recorded through the board's doc command at docs-folded.
  - Run `tools/docs/sync.sh`.

### Affects docs
- Repository docs: `docs/guide/using/with-claude.md` ("can't be checked" and its fix), `docs/guide/using/the-monitor.md` (the delegations panel line), `docs/guide/reference/openapi.json` (the new field), `CHANGELOG.md`, `docs/guide/project/changelog.md`.
- [ADR-0004](/p/kanbanr/docs/file/decisions/0004-a-guardrail-that-cannot-run-steps-aside.md): the compliance line that provenance fails closed and is not a guardrail.
- Items: [FTR-028](/p/kanbanr/feature/FTR-028), the delegations whose R-2 this restores. [FTR-030](/p/kanbanr/feature/FTR-030), whose "What exists" names this defect. [FTR-040](/p/kanbanr/feature/FTR-040), whose `/api/boards` reports `reason_text()` per board.