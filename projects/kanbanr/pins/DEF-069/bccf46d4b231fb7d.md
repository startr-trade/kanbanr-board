# doctor warns that a chore has no Design section, though the chore path has none

**Why.** In walkthrough run togaf-v070-preview-2 (15 Nov 2026; triage RC7), `kanbanr doctor` warned that the README chore had no Design section (`doctor.rs` around lines 384-400). The guide and the chore path ([FTR-019](/p/kanbanr/feature/FTR-019)) give a chore no design stage. The warning sends the person, or the walkthrough's truth check, after a problem that isn't one. doctor should judge a chore by its own path.

## Reproduced (15 Nov 2026)

`kanbanr doctor`, run with the v0.7.0 preview binary (5166c18a) on a copy of the run's board under the system temp folder, prints "project FEAT-003: the spec has no 'Design' section — add it as a heading, with its content". FEAT-003 is `kind: chore` at Implementation. The board's config carries the togaf chore path, `stages: [Vision, Implementation, Migration, Operations]` with `method_off: [design, design-review]`, and the role gate `"@build"` requires `spec_sections: [Design]` and the `design-review` sign-off. `effective_gates()` merges that role gate into Implementation (the build-role stage).

## Design

**What exists.** A kind's path ([FTR-019](/p/kanbanr/feature/FTR-019)) lists, in `KindPath::method_off` (`api/crates/kanbanr-core/src/config.rs:830-841`), the method parts not asked of that kind. `method::strip_gate` (`method.rs:189-210`) removes those parts from a gate: `design` drops `spec_sections: [Design]` and `Check::SpecSections`, `design-review` drops that sign-off, and so on. Two places already judge a stripped copy of the gate:
- the move check (`store.rs:1981-1986`);
- `readiness::next_gates` (`readiness.rs:895-902`), which `immediate_next_gate` and so doctor's "Later stages will ask" counts use.

doctor's own current-stage check, `current_stage_gaps` (`doctor.rs:384-408`), does not. It takes `project.config.effective_gates().get(&feature.status)` filtered by `applies_to(kind)` (`:391-397`) and evaluates that gate's `requires` and `warns` unstripped. So a chore at its build stage is warned about the Design section its path leaves out. The same omission hits every built-in chore path, because each passes the build-role stage that the `@build` gate lands on: togaf Implementation, agile Develop, scrum In Progress, design-control Design. `doctor_relevant` (`:374-381`) already hides sign-offs from doctor, so `design-review` never showed. Only the Design section did.

**Where.** `api/crates/kanbanr-core/src/config.rs` (`ProjectConfig::gate_for_kind`, plus a unit test in `config::tests`); `api/crates/kanbanr-core/src/doctor.rs` (`current_stage_gaps`, plus two tests in `doctor::tests`); `CHANGELOG.md`; at docs-folded, the board's [design/process-as-configuration.md](/p/kanbanr/docs/file/design/process-as-configuration.md) section 7. No CLI, server, monitor, skill or schema change.

**Schema.** None.

**Public signatures.**
```rust
// config.rs, impl ProjectConfig
/// The gate an item of `kind` is judged against at `status` (FTR-019, DEF-069): the effective
/// gate, if it applies to the kind, with the method parts the kind's path leaves out removed by
/// `method::strip_gate`. None when the status has no gate for the kind.
pub fn gate_for_kind(&self, status: &str, kind: Option<&str>) -> Option<Gate>
```
Body: `let mut gate = self.effective_gates().get(status).filter(|g| g.applies_to(kind)).cloned()?; if let Some(path) = self.path_for(kind) { crate::method::strip_gate(&mut gate, &path.method_off); } Some(gate)`.

**The rule.** In `current_stage_gaps`, replace lines 391-397 (`let gates = …; let Some(gate) = gates.get(&feature.status).filter(…) else { return Vec::new(); };`) with `let Some(gate) = project.config.gate_for_kind(&feature.status, feature.kind.as_deref()) else { return Vec::new(); };`. The rest is unchanged: `evaluate_entering` over `gate.requires`, then `gate.warns`, then `retain(doctor_relevant)`. A kind with no path, which covers every feature on the built-in processes, gets the same gate as today, so nothing changes for it (FTR-019 R-3).

`strip_gate` removes from `requires` only. That is what the move check does, so doctor and the move now agree. A process that puts the Design section under `warns` would still be warned, by both doctor and the move. No built-in process does (Q2).

**Data formats and algorithms.** None new. It reuses `path_for`, `strip_gate` and `applies_to`.

**Concurrency and failure handling.** It is a pure read of the loaded config. A kind with no path gets an unchanged gate. A path whose `method_off` is empty strips nothing.

**Configuration.** None.

**Dependencies, security, performance.** No new crate. `effective_gates()` was already called once per item by `current_stage_gaps`, and it still is. Budget: no measurable change to `kanbanr doctor` on the kanbanr board (the builder runs it before and after, and records both times in the task note).

**Monitor / CLI / skill / docs.** doctor's output loses the false warning, and the monitor's doctor view follows because it calls the same function. The skill and the guide already say "A chore has no Design section" (`skill/kanbanr/SKILL.md`; guide l.177), so neither changes. *CHANGELOG.md* `[Unreleased]` → `### Fixed`: "`kanbanr doctor` judges an item at its current stage by its kind's path, as the move does: a chore is no longer warned that it has no Design section (DEF-069)." At docs-folded, in [design/process-as-configuration.md](/p/kanbanr/docs/file/design/process-as-configuration.md) section 7, change the **Questions** bullet's "in the move check and in `next_gates` alike" to "in the move check, in `next_gates` and in doctor's current-stage check alike (`ProjectConfig::gate_for_kind`)".

**Test plan.**

| Requirement | Tests | Proves |
|---|---|---|
| R-1 | `config::tests::gate_for_kind_strips_what_the_path_leaves_out` | with `config_of("togaf")`: `gate_for_kind("Implementation", Some("chore"))` has no `spec_sections` condition naming Design and no `design-review` sign-off, and still has `tests_named` and `approved`; `gate_for_kind("Implementation", None)` has the `spec_sections: [Design]` condition and the `design-review` sign-off; `gate_for_kind("Implementation", Some("Chore "))` equals the chore one (kind case and space); `gate_for_kind("No Such", Some("chore"))` is None |
| R-1, R-2 | `doctor::tests::a_chore_is_judged_by_its_own_path` | for each preset `togaf`, `agile`, `scrum`, `design-control`: a fresh store under `std::env::temp_dir()` (L-41), `init_project("demo", preset(p).into_config("demo"))`, a milestone and the fixture's charter. A chore (`add_feature_of_kind(…, Some("chore"))`) with a definition (statement, goal G-1, one EARS requirement with no test) and a spec with no Design heading is moved with `store.move_feature` along its path's stages up to the stage holding `Role::Build` (asserting that stage is on the path). Then `run_project` has no issue for the chore whose message contains "'Design' section" (R-1), and does have one for it containing "has no test" (R-2: the stage's own `tests_named` still warned) |
| R-2 | `doctor::tests::a_feature_at_the_build_stage_still_needs_its_design` | togaf: a feature with the same definition and spec, moved Vision → Business Arch → System Design → Implementation, still gets "the spec has no 'Design' section" from `run_project` (the regression guard: a kind with no path is judged as before) |
| all | the existing `doctor::tests::*` and `readiness::tests::next_gates_for_a_chore_follow_its_path` | unchanged behaviour elsewhere |

No manual test.

**ADRs.** Rests on [ADR-0010](/p/kanbanr/docs/file/decisions/0010-process-is-configuration-kanbanr-owns-th.md) (the process is configuration: the path is data, and every surface reads the same rule) and [ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md) (doctor reads). No new ADR.

**Decided by the person (15 Nov 2026).** Q1: doctor's docs-declared check for a custom path is a follow-up for v0.8.0, not part of this item. Q2: `warns` is not stripped.

**Open questions.** None.

### Implementation tasks
- **T1** `api/crates/kanbanr-core/src/config.rs`: `ProjectConfig::gate_for_kind` as specified, next to `path_for` (`:1729`). Test `config::tests::gate_for_kind_strips_what_the_path_leaves_out` (R-1), using `config_of`. Depends on —. [haiku]
- **T2** `api/crates/kanbanr-core/src/doctor.rs:391-397`: `current_stage_gaps` uses `gate_for_kind`. Tests `doctor::tests::a_chore_is_judged_by_its_own_path` (R-1, R-2) and `doctor::tests::a_feature_at_the_build_stage_still_needs_its_design` (R-2), each building its own store as the test plan says (a helper `preset_board(p: &str) -> (Store, PathBuf)` in `doctor::tests` may be shared by both). Time `kanbanr doctor` on the kanbanr board with the debug binary before and after, and record both in the task note. All `doctor::tests` green. Depends on T1. [sonnet]
- **T3** Changelog: the `CHANGELOG.md` Fixed line, then `tools/docs/sync.sh` and commit the mirrored chapter (L-38). At docs-folded, the sentence in [design/process-as-configuration.md](/p/kanbanr/docs/file/design/process-as-configuration.md) section 7. Depends on T2. [haiku]

### Affects docs
- /p/kanbanr/docs/file/design/process-as-configuration.md — section 7's Questions bullet: doctor's current-stage check strips the path's parts too
- /p/kanbanr/feature/FTR-019 — R-4 now holds for doctor as well as for the move and `next_gates`
- /p/kanbanr/docs/file/walkthroughs/togaf.md — its end-of-run "doctor clean" check loses this warning (the other three, RC7 ii–iv, are not this item's)
- Repository docs: `CHANGELOG.md`