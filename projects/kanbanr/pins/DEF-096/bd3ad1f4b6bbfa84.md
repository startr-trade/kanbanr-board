# kanbanr git tidy leaves the branches of items that reached the line through a release

## What happens

On 16 Nov 2026, after v0.7.0 shipped and SP-003 closed, `kanbanr git tidy --yes` deleted 147 merged branches. It then reported "no merged branches to delete", but 14 more were left: fix/DEF-061, DEF-063, DEF-066, DEF-067, DEF-068, DEF-069, DEF-073, DEF-074, DEF-083, DEF-084, and feat/DOC-010, FTR-003, FTR-037, SPK-001. Each item is Completed, and `git merge-base --is-ancestor <branch> sprint/SP-004` holds for every one. They were removed by hand with `git branch -d`. All 14 are v0.7.0 items whose branches were merged into `release/v0.7.0`, not into a sprint line, and reached main and the new sprint only through the release.

## Cause (found at design, 16 Nov 2026)

The release path was not the cause. Other v0.7.0 items merged into `release/v0.7.0` the same way (DEF-049, DEF-057) were deleted. What the 14 have in common is that each had a build scope still in force: SC-122 to SC-125, SC-130 and SC-135 to SC-143, one per item, with its branch, and expiries between 17:54Z on 16 Nov and 11:10Z on 17 Nov, all still ahead when tidy ran. `tidy_scan` gives every non-revoked, non-expired scope's branches to `tidy_candidates` as `live_scope_branches`, which skips them before asking anything else. Nothing revokes a build scope when its item is Completed or its release is cut. The coordinator revoked the 14 by hand on 16 Nov.

## Fix

- A live scope holds its branches against `git tidy` only while the item it was issued for is unfinished. A finished item's merged branch is listed even if its scope is still in force, and the listing names the scope so it can be revoked.
- Tests: an item branch merged into a release branch that main then took is listed and deleted; an unmerged one is still kept; a live scope on unfinished work still holds its branch.

Requirements are in the definition; the design follows.

## Design

**What exists.** `gitdrift::tidy_candidates(project, releases, model, facts, checked_out, live_scope_branches)` (`api/crates/kanbanr-core/src/gitdrift.rs:336-405`) skips main, the integration branch, `sprint/*`, `release/*`, `spike/*`, checked-out branches, and any branch in `live_scope_branches`. That skip runs first, before the item is looked at. It then lists a `worktree-agent-*` branch merged into main, and an item branch whose item `gitmodel::is_finished` and which is merged into `line_for(item)` or into main. `tidy_scan` (`:408-431`) builds `live_scope_branches` from every scope whose state is not Revoked or Expired, taking both `agent_branch` and `branch`. `tidy_run` (`:454-477`) re-scans and deletes through `coderepo::delete_merged_branch`, which refuses an unmerged or checked-out branch. `Scope` (`agentscope.rs:149-190`) has `id`, `role`, `item`, `branch`, `agent_branch`, `worktree`, and `state(now)`. That state was correct here: the scopes had not expired.

**Where.** `api/crates/kanbanr-core/src/gitdrift.rs` (`ScopeHold`, `tidy_candidates`, `tidy_scan`, `TidyCandidate.held_by`, tests); `api/crates/kanbanr-cli/src/main.rs` (the tidy listing's line); `api/crates/kanbanr-cli/tests/local_mode.rs`; `skill/kanbanr/SKILL.md`; `docs/guide/reference/cli.md`; `CHANGELOG.md`. No new file, route, dependency or stored data.

**Schema.** No stored change. `TidyCandidate` gains `held_by: Option<String>` (the scope id), `#[serde(skip_serializing_if = "Option::is_none")]`. It is an additive response field.

**Public signatures.**
```rust
// gitdrift.rs
/// A live scope's claim on a branch, for tidy (DEF-096).
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ScopeHold { pub scope: String, pub item: String }

/// As today, but `live_scopes` maps each branch a live scope holds to that scope. A held branch is
/// skipped while the scope's item is unfinished, or has no item on the board; when the item is
/// finished the hold is ignored and a listed candidate carries `held_by`.
pub fn tidy_candidates(
    project: &Project,
    releases: &[Release],
    model: &GitModel,
    facts: &DriftFacts,
    checked_out: &dyn Fn(&str) -> bool,
    live_scopes: &BTreeMap<String, ScopeHold>,
) -> Vec<TidyCandidate>
```

**The rule.** In `tidy_candidates`, the `live_scope_branches.contains(branch)` skip becomes:
```
let hold = live_scopes.get(branch);
let hold_ignored = hold.is_some_and(|h| project.features.iter()
    .any(|f| f.code == h.item && gitmodel::is_finished(config, &f.status)));
if hold.is_some() && !hold_ignored { continue; }
```
The rest of the function is unchanged, so a finished item's branch must still be merged, and an agent branch must still be merged into main. Each pushed candidate gets `held_by: hold.filter(|_| hold_ignored).map(|h| h.scope.clone())`. A checked-out branch is still skipped first, so a live scope whose worktree still exists keeps its branch whatever its item's status (the `checked_out` closure, `coderepo::worktree_of`). `tidy_scan` builds the map from the same live scopes as today, inserting `agent_branch` and `branch` (when `Some`) with `ScopeHold { scope: s.id, item: s.item }`.

**Decided (16 Nov 2026, the person; B-25).** Tidy does not revoke the scope. Neither the Completed move nor the cut revokes scopes either: that would be a new write side effect on two hot paths, and the skill already says to revoke a scope once the agent's work is reviewed. The listing names the scope instead, so Claude revokes it in the same step.

**Data formats and algorithms.** None new.

**Concurrency and failure handling.** `tidy_run` re-scans before deleting, as today, and deletes only through `delete_merged_branch`, which refuses unmerged and checked-out branches. A scope claimed in a worktree that still exists is protected by the checked-out test.

**Configuration.** None.

**Dependencies, security, performance.** No new crate, and no extra git call: the item lookup is in memory.

**Monitor / CLI / skill / docs.**
- CLI tidy listing (the `git tidy` printer in `main.rs`): after a candidate's line, when `held_by` is set: `  (scope {id} is still in force for {item}, which is finished: revoke it with kanbanr scope revoke {id} --reason "{item} finished")`. With `--yes`, the same note follows the deleted line.
- Skill, the post-cut tidy paragraph (about l.1012): "If tidy names a scope still in force for a finished item, revoke it (`kanbanr scope revoke …`) after the tidy."
- `docs/guide/reference/cli.md`, the `git tidy` row: "a finished item's merged branch is listed even while a scope issued for it is in force, and the scope is named".
- `CHANGELOG.md` `### Fixed`: "`kanbanr git tidy` lists a finished item's merged branch even while an agent scope issued for that item is still in force, and names the scope to revoke (DEF-096)."

**Test plan.**

| Requirement | Tests | Proves |
|---|---|---|
| R-1 | `gitdrift::tests::a_finished_items_branch_held_only_by_its_own_scope_is_listed` | with the module's `project`/`facts` helpers: FEAT-001 Completed, `feat/FEAT-001-x` merged into main, `live_scopes = {feat/FEAT-001-x: ScopeHold{SC-1, FEAT-001}}`: listed with `held_by == Some("SC-1")`; the same with an agent branch `worktree-agent-a` held by SC-2 for FEAT-001 and merged into main: listed, `held_by == Some("SC-2")`. Written first and seen failing (today both are skipped) |
| R-1 | `local_mode::git_tidy_names_the_scope_left_on_a_finished_item` | a temp git-model board (L-41; `togaf_scratch`, `git_model_board`, as `git_tidy_deletes_merged_branches_after_one_confirmation_and_keeps_unmerged_ones`): a scope issued for FEAT-001 (`scope issue`, not claimed, so no worktree), FEAT-001 finished and merged; `kanbanr git tidy` prints the branch and `scope SC-` with `revoke`; `--yes` deletes it, and afterwards `kanbanr scope list --json` still shows the scope in force (tidy never revokes; R-4) |
| R-2 | `gitdrift::tests::a_live_scope_on_unfinished_work_still_holds_its_branch` | FEAT-003 In Progress, its branch merged into main, held by SC-3 for FEAT-003: not listed; a hold whose item is not on the board: not listed; FEAT-001 Completed and merged but `checked_out` true: not listed |
| R-4 | `local_mode::git_tidy_names_the_scope_left_on_a_finished_item` | (the same test) the scope is not revoked by tidy; and the existing cut and move tests are unchanged, since neither writes a scope |
| R-3 | `gitdrift::tests::an_item_branch_merged_through_a_release_is_listed` | FEAT-001 Completed and planned into a shipped release `v1`; `release/v1` and main both contain `feat/FEAT-001-x` (`merged_into_main` holds it); `model.line` is a sprint branch that also contains it: listed, with `into` the sprint line or main. `feat/FEAT-002-y` is Completed and in no merged set: not listed |
| all | `gitdrift::tests::tidy_lists_finished_merged_item_branches_and_merged_agent_branches_only` (existing, adjusted to the map: `worktree-agent-live` held for an unfinished or absent item, so still excluded) | the exclusions are unchanged |

No manual test.

**ADRs.** Rests on [ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md) (the listing reads; it does not revoke). No new ADR.

**Decided (16 Nov 2026, the person).**
- B-25 (Q1): a hold by a scope whose item is finished is ignored; the branch is listed and the scope is named. Expired and revoked scopes already hold nothing.
- B-25 (Q2): option A, nothing revokes a build scope automatically, neither the Completed move nor the cut, because a write on two hot paths would be new behaviour and an agent may still be finishing docs-folded follow-ups under its scope; tidy names the scope and the skill's "revoke the scope once reviewed" stands (constraint R-4).
- B-30: the `violates:` id DEF-051/R-1 is confirmed to exist.

**Open questions.** None.

### Implementation tasks
- **T1** `api/crates/kanbanr-core/src/gitdrift.rs`: `ScopeHold`; `TidyCandidate.held_by`; the new `tidy_candidates` parameter and rule; `tidy_scan` builds the map. Tests `gitdrift::tests::a_finished_items_branch_held_only_by_its_own_scope_is_listed` (R-1), `gitdrift::tests::a_live_scope_on_unfinished_work_still_holds_its_branch` (R-2), `gitdrift::tests::an_item_branch_merged_through_a_release_is_listed` (R-3); adjust `tidy_lists_finished_merged_item_branches_and_merged_agent_branches_only` to the map type, with the same expectations. Depends on —. [sonnet] Wave 1 (S4, merge 15, after FTR-055 on the same slot); predecessor items: —.
- **T2** `api/crates/kanbanr-cli/src/main.rs`: the `git tidy` printer adds the `held_by` line. Test `local_mode::git_tidy_names_the_scope_left_on_a_finished_item` (R-1). Depends on T1. [haiku] Wave 1 (S4, merge 15, after FTR-055 on the same slot); predecessor items: —.
- **T3** Skill, docs, changelog: `skill/kanbanr/SKILL.md` (the tidy paragraph), `docs/guide/reference/cli.md` (the `git tidy` row), `CHANGELOG.md` Fixed line; `tools/docs/sync.sh`, commit the mirror (L-38). Depends on T2. [haiku] Wave 1 (S4, merge 15, after FTR-055 on the same slot); predecessor items: —.

### Affects docs
- /p/kanbanr/feature/DEF-051 — R-1's "never a branch a live scope holds" now means a live scope on unfinished work
- /p/kanbanr/feature/FEAT-214 — unchanged: read only; scopes keep their own states and revocation
- Repository docs: `skill/kanbanr/SKILL.md`, `docs/guide/reference/cli.md`, `CHANGELOG.md`