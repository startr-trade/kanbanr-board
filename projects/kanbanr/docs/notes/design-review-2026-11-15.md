# Design review — the v0.7/v0.8 wave (15 Nov 2026)

Twelve drafts reviewed against the charter, ADR-0012/0014/0016/0018/0019, the design brief, the house rules and main at v0.6.0 (6a973c6, the read-only worktree). [FTR-037](/p/kanbanr/feature/FTR-037) (the walkthrough harness) is fixed context and owns **ADR-0020**. Staged files: `designs/staged/<CODE>.definition.yaml` and `designs/staged/<CODE>.spec.md` for the twelve items; every YAML parses. The drafters' questions files are unchanged.

## 1. Cross-design findings and resolutions

23 conflicts or overlaps. 20 are resolved in the staged files by designer decision; 3 are carried to the person with a recommendation (marked **→ person**).

| # | Finding | Resolution |
|---|---|---|
| 1 | **ADR-0020 claimed five times**: FTR-037 (on the board), FTR-005, FTR-033, FTR-035; FTR-006 claimed 0021. | Numbered in build order: ADR-0020 FTR-037 (fixed), **0021 FTR-005**, **0022 FTR-033**, **0023 FTR-006**, **0024 FTR-035**. FTR-003 amends ADR-0014 with a dated paragraph, no number. |
| 2 | **"profile" named twice.** [FTR-033](/p/kanbanr/feature/FTR-033) (approved: "practice profile", "the CLI's profile commands") and [FTR-005](/p/kanbanr/feature/FTR-005) ("project profile") both wanted `profile.rs`, `projects/<id>/profile.yaml`, `kanbanr profile …` and `GET /projects/{p}/profile`. | FTR-033 keeps every `profile` identifier. FTR-005's record becomes **the project's facts**: `facts.rs`, `facts.yaml`, `kanbanr facts [show\|set\|vocabulary]`, `GET/PUT /projects/{p}/facts`, `suggested_facts`, `Facts::content_rev`. FTR-003's view-ID facts part takes that revision (the "profile hash" of the drafts). **→ person** confirms the word (FTR-005 Q2 below); the item's title follows. |
| 3 | **"baseline" named twice.** FTR-033 (engineering baseline) and [FTR-006](/p/kanbanr/feature/FTR-006) (system baseline) both wanted `baseline.rs`, `kanbanr baseline …`, `GET /projects/{p}/baseline`, `Verdict::AcceptBaseline`, `Context.baseline`, `baseline_gaps`, `check-baseline.mjs`, `web::baseline`, `prepare baseline`. | FTR-033 keeps the plain names. FTR-006 is the system baseline in every identifier: `systembaseline.rs`, `system-baseline.yaml`, **`kanbanr catalog baseline [init\|accept]`** (it pins the catalog's system rows), `kanbanr prepare system-baseline`, `GET/POST /projects/{p}/catalog/baseline[/init\|/accept]`, `Verdict::AcceptSystemBaseline`, `Check::SystemBaselineAccepted` (`system_baseline_accepted`), `Part::SystemBaseline` (`system-baseline`), `Context.system_baseline`, `web::system_baseline`, test names `systembaseline::tests::…`. |
| 4 | **The stack is asked twice at setup**: FTR-005's facts (languages, runtimes, production, parts, data) and FTR-033's `project-kind`, `stack`, `runs-where` areas. Each drafter wanted the other to consume its answers. | FTR-005's facts are set first (they are multi-valued; FTR-033's areas are one option each and record constraints with ADRs, a different purpose). FTR-033's `Detect` gains `Fact { fact, any }`, and those three areas' options carry `{fact: …}` entries first, so the person confirms a prefilled answer rather than answering twice. Setup order: board, process, cadence, CI, identity, charter, **d. Facts** (FTR-005), **e. Engineering baseline** (FTR-033), **f. Catalog** and the system baseline (FTR-005, FTR-006); `project::setup_questions` gains entries in that order after the charter's. |
| 5 | **Position signatures differ.** SPK-001/FTR-003: `position::PositionRef { repo, commit: Option, dirty: Option }`, `read_position(root, repo) -> WorkingState`, `read_at`, `tree_at`, `blob_id`. FTR-004 assumed `Position { commit: String, dirty }`, `of_worktree`, `at_commit`, `short`, `is_clean`. FTR-016 assumed `Position`, `position::current(repo)`, and defined its own `PositionRef`, `ViewQuery`, `ViewAnswer` and `is_view_id`. | SPK-001's `position.rs` is canonical and gains `PositionRef::at_commit`, `is_clean`, `short` and `is_view_id` (its T1). FTR-004 uses `PositionRef` (repo = project id), `read_position` for the working tree, `at_commit` for the rest, `position::blob_id` for disk reads. FTR-016 re-exports `position::{PositionRef, ViewQuery}`, calls `position::is_view_id` and `read_position(repo, p)`, and names katalogr's answer `KatalogrView` so `ViewAnswer` is kanbanr's own type only. All "if FTR-003 is not merged" stand-ins removed: FTR-003 builds first. |
| 6 | **Route and module clash**: FTR-003 `GET /projects/{p}/position` (live position) vs FTR-004 `GET /projects/{p}/position?at=<pick>` (resolve); FTR-004's module `positions.rs` beside FTR-003's `position.rs`. | FTR-004: module **`picks.rs`**; routes `GET /projects/{p}/positions` (the picks) and **`GET /projects/{p}/positions/resolve?at=<pick>`**. |
| 7 | **`--at` means two things**: a CD-2 position text (FTR-003 `view docs --at`, `views/docs?at=`) and a pick (FTR-004 `doc show --at`, `repo-docs?at=`). | Kept, stated in both: FTR-004's pick grammar accepts a position text as its last rule, so a commit position is a valid pick; `view docs --at <pick>` is a follow-up after both land. |
| 8 | **`docs/src` paths** in nine designs built after [MNT-002](/p/kanbanr/feature/MNT-002) renames it to `docs/guide`. | MNT-002 builds first; every staged file of an item after it says `docs/guide/…` (FTR-004 already did). FTR-033's approved `where` dimension still says `docs/src/using` (approved text; not changed). |
| 9 | **`walkthrough:` tests the harness cannot record.** FTR-037's steps are `say`, `decide` (through write routes), `push`, `expect` (board files, refs, CI) and `check` on a decision step; there is no "run a command and compare output" and no page read or button press. SPK-001 R-5, FTR-003 R-8, FTR-004 R-8, FTR-016 R-10, DEF-034 R-3 and FTR-005 R-10 assumed one or the other. | SPK-001 R-5 → integration test `views::tests::the_proof_table_shows_three_positions_each_repeating` over a new `views::proof` (the script keeps printing the transcript); FTR-003 R-8 → `local_mode::cli_position_and_view_docs_repeat_at_main_a_branch_and_uncommitted` (no `tools/walkthroughs/`). FTR-004, FTR-016, DEF-034 and FTR-005 keep their `walkthrough:` tests as steps of the togaf or agile runbook, planned until the harness can read a page or press a button: **→ person** (X1 below). FTR-006 R-10 is a `decide` step the harness records as designed. |
| 10 | **DEF-034 and DEF-049 edit the same closure** (`button_for` in `work_out`); FTR-016 appends a notes section at ship time, which DEF-049 moved to `settle_tagged` for a tag stage. | DEF-034 T3 builds after DEF-049 merges and keeps `Ship {version}` / `Waiting for the tag workflow`. FTR-016 T6 appends in `ship_release` and checks `settle_tagged` reaches it. FTR-016 and DEF-034 never meet (undo refuses a tagged release). |
| 11 | **FTR-004 and FTR-016 edit the same files**: `Markdown.tsx`, `DocPage.tsx`, `doctor.rs`, `dispatch.rs`, `reads_code_repo`, `openapi.rs`. | FTR-004 first; FTR-016 rebases (`Markdown` gains two props, `at` and `resolveViews`). |
| 12 | **MNT-002 and MNT-007 edit the same pipeline files** (`ci.yml`, `release.yml`, Makefile, Dockerfile, `scripts/ci_local.py`, `web/package.json`). | MNT-002 first; MNT-007 rebases. |
| 13 | **Two ways to add a Design-stage check**: FTR-006 added `design_sections` through `Part::Design` (every preset's content rev moves, every board sees "process changed"); FTR-033 judged `baseline` wherever a gate asks for the Design section, with no preset change. | Both use FTR-033's rule (`method::asks_design`, made `pub`). `Part::Design` is unchanged. FTR-006's `system_baseline_accepted` still needs a gate entry and so a method part: **→ person** on default-on through the presets (FTR-006 Q4 below). |
| 14 | **Absolute counts** (`GATEABLE` 21 in FTR-033, 22 in FTR-006; `Verdict::ALL` 18 in both). | Relative in both: `GATEABLE` + 1 (FTR-033) + 2 (FTR-006) = 23; `Verdict::ALL` + 1 + 1 = 19; `Part::ALL` 6. |
| 15 | **Setup interview letters** disagree: FTR-005 "group c. Process gains d." (on main c is Charter), FTR-033 "step d. Baseline", FTR-006 "after the catalog". | As row 4: d. Facts, e. Engineering baseline, f. Catalog (+ system baseline). |
| 16 | **Integration test names**: the brief says `file::name`; FTR-033's drafter used bare names because `cargo test` prints integration tests without their file and the capture hook matches names exactly (correct observation). | Convention kept: `file::name`. [MNT-007](/p/kanbanr/feature/MNT-007) T3 makes `evidence::parse_results` prefix cargo test's bare integration names from the `Running tests/<file>.rs` header, read nextest's binary id, and read unittest's `-v` lines as `test_file.Class.name`; the Python steps run with `-v`. FTR-033's three bare names are prefixed `local_mode::` (its tests were already renamed by the drafter; same re-approval). |
| 17 | **MNT-001's board pass** re-runs the suite under the capture hook; it needs MNT-007 T3 first or the nextest/integration names are not captured. | MNT-001 T6 depends on MNT-007 T3; `classify` reads `file::name` under `tests/`. |
| 18 | **FTR-035 and FTR-037 both hook AskUserQuestion.** The harness answers through a PreToolUse `updatedInput`; FTR-035's hook refuses a pass for exactly that payload (by design). Both spike the payload. | FTR-037 W1 runs first; FTR-035 T1 reuses its finding. The manual test stays; the negative walkthrough test becomes a task on FTR-037 later (FTR-035 Q6). |
| 19 | **FTR-037's route table** (`every_monitor_write_path_has_a_row`) must gain the write paths FTR-033 (`acceptBaseline`, `withdrawBaseline`) and FTR-006 (`acceptSystemBaseline`) add to `api.ts`. | Said in FTR-033 P8 and FTR-006 T7. |
| 20 | **`Signoff` and the sign-off store functions** gain trailing parameters in FTR-004 (`position`, `docs_read`) and FTR-035 (`heard`). | Both additive; the later item rebases; said in both. |
| 21 | **Stale references**: FTR-016 said `releases.rs` has no `board_and_repo` fixture (it does, line 4753); MNT-001 placed `TestRef` at `models.rs:630-651` (it is 889); FTR-005 named the setup group wrongly. | Corrected in the staged specs. |
| 22 | FTR-005's `view-id` protection "set in force by FTR-003". | FTR-003 gives the ID; wiring it to a catalog row is a follow-up; the text now says so. |
| 23 | FTR-003 defines `snapshot_warning` for FTR-016 to show, but FTR-016's `BlockView` had no field for it. | `BlockView.warnings: Vec<String>`, shown under the caption; the web check covers it. |

Also noted, no change needed: FTR-016 asks katalogr at the live position; asking at FTR-004's picked position is a follow-up (the scope says "current position"). FTR-033's hook file guard covers `baseline.yaml` and `profile.yaml`; FTR-006 adds `system-baseline.yaml`; `facts.yaml` and `catalog.yaml` stay unguarded (a team may edit the catalog by hand; FTR-005 says an invalid one is a reported state).

## 2. Build order

At most four builds in parallel. Hours are the drafters' estimates; my view where it differs.

| Wave | Item | Depends on | Hours | View |
|---|---|---|---|---|
| 1 | [FTR-037](/p/kanbanr/feature/FTR-037) | — (fixed; W1 spike first) | its own | the wave's walkthrough steps and FTR-035's spike wait on it |
| 1 | [MNT-002](/p/kanbanr/feature/MNT-002) | — | 8 | M6's board config change is the person's call (Q) |
| 1 | [SPK-001](/p/kanbanr/feature/SPK-001) | — | 8 | ends with the person reading the result doc |
| 1 | [FTR-005](/p/kanbanr/feature/FTR-005) | — | 16 | T1 (`facts.rs`) early: FTR-003 and FTR-033 read it |
| 2 | [FTR-003](/p/kanbanr/feature/FTR-003) | SPK-001 result read; FTR-005 T1 | 14 | fine |
| 2 | [MNT-007](/p/kanbanr/feature/MNT-007) | MNT-002 | 11–14 | T3 before MNT-001 T6 |
| 2 | [FTR-033](/p/kanbanr/feature/FTR-033) | FTR-005 (T1 for `Detect::Fact`); FTR-037 for the route row | 50 | plausible: the starter profile's 22 areas are the bulk; build P1–P4, P8 then P5–P7, P9 |
| 2 | [DEF-034](/p/kanbanr/feature/DEF-034) | [DEF-049](/p/kanbanr/feature/DEF-049) merged | 7–9 | fine |
| 3 | [FTR-004](/p/kanbanr/feature/FTR-004) | FTR-003, MNT-002 | 17 | T8 (picker, two pages, Markdown rewrite, check script) reads like 6 h, not 4: ~19 |
| 3 | [FTR-006](/p/kanbanr/feature/FTR-006) | FTR-005 T3, FTR-033 (shared `readiness.rs`, `origin.rs`, `decisions.rs`, setup) | 19 | fine |
| 3 | [FTR-035](/p/kanbanr/feature/FTR-035) | FTR-037 W1 | 12 | fine |
| 3 | [MNT-001](/p/kanbanr/feature/MNT-001) | MNT-007 T3; the person's answers for T7 | 12–15 | T6/T7 wait on three person answers |
| 4 | [FTR-016](/p/kanbanr/feature/FTR-016) | FTR-003, FTR-004, DEF-049 | 20 | fine |

Total about 196–203 agent-hours for the twelve, plus FTR-037. ADRs land in this order: 0021 (FTR-005, wave 1), 0022 (FTR-033, wave 2), 0023 (FTR-006, wave 3), 0024 (FTR-035, wave 3).

## 3. Per-design checklists

Legend: Def = definition shape (statement, goals, six dimensions, EARS, exact test names, one manual test at most); Design = the brief's sections; Tasks = buildable by a low-cost agent with no decision left; Docs = Affects docs with live links; Refs = code references spot-checked on main (which); Stale = stale or wrong text found (and fixed in the staged file unless noted).

**SPK-001**
| Def | Design | Tasks | Docs | Refs | Stale |
|---|---|---|---|---|---|
| complete; 7 R, one manual (R-7); R-5 now integration | complete; the proof as `views::proof` added | 8 tasks, tiers set; T1 gains `at_commit`/`short`/`is_clean`/`is_view_id` | 2 links, live | `coderepo::{git, run, rev_parse, read_blob, commit_files, is_clean, changed_paths, scratch_repo}` ✓; `hash::{canonical_json, stable_hash}` ✓; `diagrams::blocks(file, doc, markdown)` ✓; `git2 0.21` only, `sha2` in the lockfile not declared ✓; `openapi` example ✓; `error.rs` has `Git(String)`, no `Usage` ✓ | none; "profile hash" → facts revision |

**FTR-003**
| Def | Design | Tasks | Docs | Refs | Stale |
|---|---|---|---|---|---|
| complete; 11 R, no manual; R-8 walkthrough → integration | complete | 9 tasks; T1/T7 wait for SPK-001's result | 7 links, live | `Backend::get_in` flattens to `anyhow!(e.to_string())` at backend.rs:139 ✓; `CoreError::status()` (Unsupported 400, Refused 409) ✓; `reads_code_repo` list ✓; `dispatch::query_param` ✓; `git.rs` has no HEAD reader ✓; `command_access` four classes ✓; CI `--locked … --example openapi -- --check` ✓ | scope line "tool versions" already corrected by the drafter; `facts_cover_…_profile_…` test renamed |

**FTR-016**
| Def | Design | Tasks | Docs | Refs | Stale |
|---|---|---|---|---|---|
| complete; 12 R, one manual (R-6) | complete; `KatalogrView`, `BlockView.warnings` added | 9 tasks; stand-ins removed | 9 links, live | `promote_with`/`PromoteOptions {expect_tip, fetch, origin, accept_untested}` ✓; `tag_release`, `cut_as`, `ReleasePlan.warnings` ✓; `Store::{read_doc, write_doc, write_doc_bytes, read_doc_bytes, doc_tree, list_docs}` ✓; `with_diagram_warnings`, `print_diagram_warnings` ✓; `run`/`run_with`, `run_serve` ✓; `openapi::public_routes` ✓; `Markdown.tsx` mermaid pass + `safeSvg` ✓; origin guard env vars ✓; ci.yml:239 step name ✓ | "no `board_and_repo` fixture" wrong (it exists) — fixed; a draft-vs-draft `PositionRef` copy — fixed |

**FTR-004**
| Def | Design | Tasks | Docs | Refs | Stale |
|---|---|---|---|---|---|
| complete; 9 R, one manual (R-3); `web::position` is one script named for five requirements (acceptable; cases are named in the plan) | complete; `picks.rs`, `/positions/resolve` | 9 tasks; T8 under-estimated | 4 live links + repo paths | `docsbuilt::{repository_docs, linked_board_docs, evaluate}` ✓ (`repository_unbuilt` private) ✓; `gitmodel::{move_item, sprint_close}`, `Merged.sha` ✓; `sprints::close` records `closed_at` only ✓; `Store::{signoff_feature_pinned_as, move_feature_gated_in_as}` ✓; `Signoff.branch_heads` ✓; `refs::{doc_key, find}`, `target_ref` private ✓; `releaseprep::check_repo_path` ✓; dispatch sign-off route ~1248 ✓; main.rs:8525 doctor `get_in` ✓; `scm::parse_refs` ✓; `doctor::run_project` has no `_in` form ✓ | none |

**MNT-002**
| Def | Design | Tasks | Docs | Refs | Stale |
|---|---|---|---|---|---|
| complete; 5 R, no manual; Python names in unittest id form | complete | 7 tasks | 1 live link + repo paths | `book.toml` `src = "src"`, `edit-url-template …/docs/{path}` ✓; 40 files name `docs/src` ✓; `include_str!` at routes.rs:27, contract.rs:353/360, main.rs:12129/12131, readiness.rs:3168 ✓; `docdrift::OPENAPI` ✓; `work_prepare`, `notes_templates`, `record_notes_path` private fns ✓; `git::file_versions` ✓ | the scope's count corrected by the drafter (127 refs, 40 files) |

**FTR-005**
| Def | Design | Tasks | Docs | Refs | Stale |
|---|---|---|---|---|---|
| complete; 12 R, one manual (R-10); renamed to facts | complete; setup order and skill group fixed | 9 tasks | 2 live links + repo paths | `charter.rs` side file + `load`/`save` ✓; `project::{setup_questions, suggested_description}` ✓ (the charter entry exists; facts go after it); `trace::COLUMNS`, `trace::zachman` ✓; `coverage::Snapshot` ✓; `docs::{split_front_matter, front_list}` ✓; `method::Part` (5) and `is_on` ✓; routes in `web/src/main.tsx`, tabs in `App.tsx` ✓ | "group c. Process" (c is Charter) — fixed; `view-id` protection text — fixed |

**FTR-006**
| Def | Design | Tasks | Docs | Refs | Stale |
|---|---|---|---|---|---|
| complete; 11 R, one manual (R-10); identifiers renamed | complete; `design_sections` judged where Design is asked | 8 tasks | 3 live links + repo paths | `readiness::GATEABLE` is 20, `DocsCover` pattern, `Context` fields, `reads_spec`, `evaluate_entering`, `signoffs_held` ✓; `method::Part` ALL 5/GATES 4, `add`/`remove`/`present`/`status` ✓; `origin::Verdict::ALL` 17, `ManualTest` branch ✓; `prepared::{KindSpec, RevOf, KINDS, State::Stale}` ✓; `decisions::is_person_only` ✓; `review::{ReviewEntry, SpecBrief, pending}` ✓; `config::{Gate.kinds, KindPath}` ✓ | counts stated absolutely — made relative |

**FTR-033** (approved definition)
| Def | Design | Tasks | Docs | Refs | Stale |
|---|---|---|---|---|---|
| approved wording kept; two manual tests (the person's call); tests renamed by the drafter and now `local_mode::`-prefixed (lapses the approval; person Q) | complete and large; `Detect::Fact` added | 10 tasks, tiers set | 4 live links + repo paths | `library::{personal_dir, pick, resolve, listing, list, behind, copy_in, drift, diff}` ✓; `Store::{processes_dir, list_processes, board_process, save_process, process_drift}` ✓; `config::{versioned, check_process_name, preset, ProcessSource, ProcessHeader, WorkflowFile::content_rev, Library}` ✓; `decisions::{propose, grant, revoke, person_stamp (private), granted_through_kanbanr, Stamp, Waiting, Place}` ✓; `adr::{create, decide_as, supersede, render, list, missing_sections}` ✓; `docdrift::{name_on_line (private), NameKind, scan}` ✓; `ProcessCmd` 725, `run_process_list` 6139, `run_process_drift` 6340, action table 2118 ✓; SKILL.md 624–638 ✓; session-start `process status --if-changed` ✓; togaf guide line 118 ✓ | the approved `where` says `docs/src/using` (folder renamed by MNT-002; approved text left) |

**FTR-035** (approved definition)
| Def | Design | Tasks | Docs | Refs | Stale |
|---|---|---|---|---|---|
| approved wording kept; tests refined (lapses approval, as the drafter said); one manual test | complete | 9 tasks | 5 live links + repo paths | decisions.rs 39/426/467/479/968/1030 ✓; ReviewPage.tsx 75–76/239–240/297/450–451 ✓; `origin::verdict_refusal` 255 ✓; write.rs `judge` 425, body rewrite 302–320, trailers 396–403 ✓; models.rs 301/450/493 ✓; store.rs 1232/1299/1521 ✓; `CLI_HOOKS` three rows ✓; main.rs `hook_stdin` 3983, `apply_hook_board` 3998, `verdict_refusal` 4276, `run_capture` 5839, `run_docs_guard` ~3291 ✓; `agentscope::Caller::of_hook` 857 ✓ | `apply_hook_board` list "about line 3976" → 3998 (minor; fixed in T1) |

**DEF-034**
| Def | Design | Tasks | Docs | Refs | Stale |
|---|---|---|---|---|---|
| complete; 5 R, no manual, one walkthrough (planned until the harness can press a button) | complete | 8 tasks | 2 live links + items | `report_all` 160, `load` 199, `returned_steps` 861, `button_for` 2599–2613, `entered_stages` 2920 ✓; `self_update::version_key` 426 ✓; `Undo::DeleteBranch`, `Direction::{Back, Again}` ✓; asserts 5171/7576/7584 `Promote to main` ✓; `window.confirm` on Remove, `onPromote`, `asking` ✓; `releaseAction.confirm` ✓; `coderepo::{delete_branch, commits_between, remote_branches_containing, upstream_of, worktree_of, tag_exists, create_branch_from}` ✓ | "the JSON export" already corrected by the drafter |

**MNT-007**
| Def | Design | Tasks | Docs | Refs | Stale |
|---|---|---|---|---|---|
| complete; 9 R, no manual; R-4 widened to cargo-test integration and unittest names | complete; practices table | 8 tasks (T0 measures) | 2 live links + items + repo paths | ci.yml triggers/concurrency 16–25, `dtolnay … # stable` 49, rust-cache 54–57, Test 122–123, TLS 302–306, supply-chain 526–531 ✓; release.yml gate 66, matrix 132–145, toolchain 152/344/630, cache 156–158, build-push 563/593, no concurrency ✓; Makefile 45–46/51–53/73 ✓; Dockerfile `rust:1.98-slim-trixie`, toolchain `1.98.1`, `rust-version = "1.89"` ✓; `canonicalize` at atomic.rs:38, git.rs:795/818/984–985, self_update.rs:266 ✓; `without_verbatim_prefix` ✓; `ci_local.py` `sh` 216, `lint_workflows` 370, no `flock`/`systemd-run` ✓; `cargo-nextest`, `flock`, `systemd-run` installed ✓ | the spec's "already in place" list corrected by the drafter (no build lock today) |

**MNT-001**
| Def | Design | Tasks | Docs | Refs | Stale |
|---|---|---|---|---|---|
| complete; 9 R, one manual (R-9) | complete | 8 tasks; T6/T7 wait on the person | 1 live link + items + repo paths | `plan_capture` 55, `plan_stale_tests` 137 ✓; `run_tests` 5168, `test_exists` 5224, `walk_for` 5245, `project_head_rev` 5828, `run_doctor` 8513 ✓; `manual::waiting` 175 ✓; `report::run` 70, `stale_evidence` 137 ✓; `retro.rs` 293–298 comment ✓; `doctor::run_project` 157 ✓; `charter.adopted_at` 45 ✓; `parse_results` reads `test NAME ... ok`, `PASS NAME`, `✓ NAME` ✓ | `TestRef` at models.rs:889, not 630–651 — fixed |

## 4. The person's questions

Cross-design:
1. **X1 (FTR-037, affects FTR-004 R-8, FTR-016 R-10, DEF-034 R-3, FTR-005 R-10).** The harness has no step that reads a monitor page or presses a button; four designs name `walkthrough:` tests that need one. Options: (a) add to FTR-037 (W2/W4) an `expect: {page: {url, contains}}` check and a `press: {page, button}` step through the headless browser it already uses for screenshots; (b) leave those tests planned until a later harness item, with the pure-function and integration tests carrying the requirements meanwhile. Recommendation: (a) for the page check (small; it also gives the runbooks a way to check what a guide shows), (b) for button presses.

SPK-001:
2. The position budget: 200 ms warm at 10,000 files is proposed for FTR-003's R-10; the spike measures and the person sets the number when reading the result doc (recommendation: accept the measured median if under 200 ms; otherwise git2 throughout before any cache).

FTR-016:
3. Which docs the release snapshot covers in v0.8.0: the board's docs only (recommended) or also the code repository's `docs/system` at the tip (two runs, merged indexes; suggested as a follow-up).
4. Does shipping this link in v0.8.0 count as the katalogr contract having been "used" for the 1.0 promise (ADR-0014), or does the exclusion stay until a release has saved a snapshot in anger (recommended: stays).

FTR-004:
5. The link form the skill asks for from now on: repository docs under Affects docs as links (recommended: opened at the item, checked by doctor) or backticks, unchecked.
6. The board doc banner wording ("board doc · one record, the same at every position").

MNT-002:
7. Is `docs/system` published in the book (recommended: no).
8. Do the five architecture chapters move to `docs/system` now (recommended: no; later, with redirects).
9. Who changes the board's release-prepare config (three paths): Claude in the build as its own commit (recommended) or the person.

FTR-005:
10. The starter catalog's 21 rows: confirm, trim or add (`observability` and `timeline` least certain; recommended: ship all 21).
11. Confirm the record's word, "the project's facts" (`facts.yaml`, `kanbanr facts`), chosen because FTR-033's approved definition owns "profile"; or pick another (for example "stack"). The item's title follows.

FTR-006:
12. A pinned source that changes after acceptance: warn (recommended) or block the build gate.
13. Is accepting the system baseline delegable to Claude: person-only in every mode (recommended) or a delegation selector.
14. Does the first-build rule hold defects too (recommended: yes).
15. Default-on for new projects through the built-in presets: the `system-baseline` method part changes every preset's content, so existing boards see a "process has a newer version" notice and adopting it turns the gate on. Options: presets carry it, with the notice naming what adopting adds (recommended); or presets unchanged and the setup plan runs `kanbanr catalog baseline init` for new projects.

FTR-033:
16. Two manual tests against the one-manual-test rule: keep both as approved, or at the next definition decision make R-2's a `walkthrough:` test the harness can count (recommended), keeping R-1's manual.
17. The test renames (placeholders to runner names, now `local_mode::`-prefixed) lapse the 12 Nov approval: approve again in the same sitting as the design review.
18. Existing charter constraints stay, listed on the Baseline page under "Also in the charter", with a one-time offer to re-record technical ones as entries (recommended), or a one-off migration.

FTR-035:
19. Should the guards also refuse Claude edits to Claude Code's settings files (closes the cheapest pre-answer path; may refuse a legitimate settings edit) (recommended: yes, plus a `hooks status` warning when a PreToolUse hook on AskUserQuestion is registered).
20. Keep the one manual test (recommended) and add the negative walkthrough test as a task on FTR-037 later.

DEF-034:
21. How far `release undo` may go: newest stage only, refused once tagged, main moved or branch on a remote, branch deleted only when every commit is kanbanr's (recommended); also reset main; or no command.
22. Wording: `Promote v0.6.0 to candidate`, `Confirm production for v0.6.0`, `Move v0.6.0 back to candidate`, the question `… ?`, **Cancel**.

MNT-007:
23. The release waits for the dependency tier before building (+6–8 min per release; recommended: yes).
24. Include the new MSRV check in the tier (recommended) or file a follow-up.

MNT-001:
25. The 46 finished items with no definition, all pre-charter: leave them, listed (recommended); one-sentence statements; or close them.
26. Test renames lapse approvals: apply per item in one batch and re-approve in one Review sitting (recommended); exempt names from `content_rev`; or leave and return to planned.
27. Results still red after the re-run: file one defect per red that names a shipped requirement (recommended).

Twenty-seven questions. Everything else in the twelve questions files is resolved in the staged files (the Decided paragraphs list each resolution).

## 5. What changed in each staged file

Every spec: the `**Open questions.**` paragraph is replaced by a `**Decided (15 Nov 2026).**` paragraph listing each resolution (the drafter's recommendation unless the table above says otherwise) and an `**Open questions.**` paragraph holding the person's questions only. Items built after MNT-002 say `docs/guide/…` where the draft said `docs/src/…`.

- **SPK-001** — definition: R-5's test is `views::tests::the_proof_table_shows_three_positions_each_repeating` (integration); `what`/`where` name the proof table. Spec: `PositionRef::{at_commit, is_clean, short}` and `is_view_id` added to the signatures and T1; `facts_version(board_commit, facts_rev)`; `views::proof` and its types added; T6 and the R-5 row rewritten; the proof script keeps printing the transcript.
- **FTR-003** — definition: "profile" → the project's facts revision in `what`, `how`, R-4, R-5; test `facts_cover_board_commit_and_facts_record_not_the_binary`; R-8's walkthrough → `local_mode::cli_position_and_view_docs_repeat_at_main_a_branch_and_uncommitted`; `docs/guide`. Spec: the same; `project_facts` reads `facts::load`; `--at` is a position text (FTR-004's is a pick); T2, T8 and the test plan rows rewritten; no `tools/walkthroughs/`.
- **FTR-016** — definition: `docs/guide`. Spec: `KatalogrView`; `PositionRef`/`ViewQuery` re-exported from `position`; `is_view_id` from `position`; the position from `read_position`; `BlockView.warnings` with FTR-003's `snapshot_warning`; the ship-time section also on DEF-049's settle path; `board_and_repo` fixture restored; stand-ins removed; the walkthrough test is a runbook step; T3, T4, T6, T8 adjusted.
- **FTR-004** — definition: `picks::` test names, `PositionRef`, `picks.rs`. Spec: module `picks.rs`; routes `/positions` and `/positions/resolve`; `PositionRef`, `read_position`, `at_commit`, `position::blob_id`; the pick grammar's last rule; the sign-off functions' trailing parameters shared with FTR-035; T1, T5, T9 adjusted; the walkthrough test is a runbook step.
- **MNT-002** — definition unchanged. Spec: M1 verifies the `edit-url-template` fix; Decided paragraph.
- **FTR-005** — definition and spec: "project profile" → the project's facts (`facts.rs`, `facts.yaml`, `kanbanr facts`, `/facts`, `suggested_facts`, `Facts`, `facts_rev`, test names); R-3 and R-11 wording; the setup group letters (d. Facts, f. Catalog) and `setup_questions` order; FTR-033 reads the facts through `Detect::Fact`; `view-id` protection text; ADR-0021; the walkthrough test is a runbook step; `docs/guide`.
- **FTR-006** — definition and spec: every identifier to the system-baseline form (row 3 above), R-1, R-3, R-4, R-5, R-11 texts and every test name; `design_sections` judged where the Design section is asked, `Part::Design` unchanged, the `@build` fragment carries `system_baseline_accepted` only; counts relative; the hook's file guard covers `system-baseline.yaml`; FTR-037's route table row; ADR-0021/0023 numbering; `docs/guide`.
- **FTR-033** — definition: the three integration tests prefixed `local_mode::` (header comment says why); approved wording untouched. Spec: `Detect::Fact` and the `{fact: …}` entries on `project-kind`, `stack`, `runs-where`; `ask` takes `facts`; setup step **e. Engineering baseline** after FTR-005's facts; `setup_questions` order; counts relative; FTR-037's route rows; ADR-0020 → **ADR-0022** throughout; P2, P7, P9 adjusted; `docs/guide`.
- **FTR-035** — definition: `docs/guide`. Spec: ADR-0020 → **ADR-0024**; T1 reuses FTR-037 W1's spike and names the right `apply_hook_board` line; Decided paragraph (passes deleted, under the git dir, explicit `--pass`, verbatim question).
- **DEF-034** — definition: `docs/guide`. Spec: R-3 row and T7 say the step goes into the agile runbook and why it stays planned; DEF-049 ordering; Decided paragraph.
- **MNT-007** — definition: R-4 widened to cargo test's integration binaries and unittest `-v` lines, one test added (`evidence::tests::cargo_test_integration_and_unittest_output_are_read_as_the_boards_test_names`); `docs/guide`. Spec: `parse_results` behaviour for both, the Python steps run `-v`; T3 adjusted; Decided paragraph (make cross measured then skipped, release cache key, layer cache, explicit toolchain, cap default, no nightly).
- **MNT-001** — definition: `docs/guide`. Spec: `TestRef` line fixed; `classify` reads `file::name` under `tests/`; T6 after MNT-007 T3; Decided paragraph.

Not changed anywhere: the approved statements, goals, dimensions and requirement texts of FTR-033 and FTR-035; the Why and Scope sections of every item beyond what the drafters had already corrected; the drafters' questions files.


## 6. Answers (15 Nov 2026)

The person accepted the 24 recommendations as a block. The three structural questions: X1 — FTR-037 ships both the page check and the button press in its first version (through `chromiumoxide`: the person chose `headless_chrome` here, then the same day `chromiumoxide`, after `headless_chrome` proved to need a GPL-3.0 build dependency), so the four walkthrough tests can be recorded by the first runs; FTR-006 Q15 — the `system-baseline` part ships in the built-in presets, with the process-update notice naming what adopting adds; FTR-005 Q11 — the record is "the project's facts" and the item's title follows. Each item's spec carries its answers under "Answered by the person".

## Addendum (15 Nov 2026, after FTR-003 built)

FTR-003 built in the first wave, after SPK-001 and before FTR-005 and MNT-002. Its repository docs are under `docs/src/…` (MNT-002 renames them with everything else). `views::project_facts(store, project)` computes `facts_version(head_commit(board) or "none", "")`: the facts revision is `""` until [FTR-005](/p/kanbanr/feature/FTR-005) lands, and FTR-005 wires `facts::load(store, id)` → `Facts::content_rev()` into that function (one line; the view ID of every project with a facts record changes once, as the Design intends).
