# kanbanr prepare ratify (and the other prepare commands) take --batch, so a backlog of ratifications is one click

## Why

[DEF-064](/p/kanbanr/feature/DEF-064) planned that Claude prepares the eight katalogr ratifications as one batch for the person to confirm with one click. Core accepts a `batch` on any prepared record and the Review page groups any kind, but only `kanbanr prepare test` takes `--batch`. On 16 Nov 2026 the person chose to confirm the eight one at a time in v0.7.0 and move batching here.

## Scope

- `--batch <name>` on `kanbanr prepare ratify`, `prepare signoff`, `prepare gate` and `prepare promotion`, written to the record as `prepare test` does.
- Tests: a ratification prepared with `--batch` appears on the Review page in its decision's group, preselected, and is confirmed with the batch selection's one action, "Confirm all N".

Requirements are in the definition; the design follows.

## Design

**What exists.**
- Core: `prepared::prepare` reads `body.batch` for any kind (`api/crates/kanbanr-core/src/prepared.rs:901-930`). It refuses a name over `MAX_LABEL` or one with a slash or whitespace, and writes it to `Prepared.batch`.
- The batch confirm (`write.rs:477-560`, `POST …/prepared/batch/{batch}/confirm`) expands each open record of the batch through `prepared::expand`, whatever its kind, judges it, dispatches its verdict and resolves it, all in one commit. Claude is refused (`origin::verdict_refusal`).
- The Review page (as built): `BatchBar` is gone. `batches()` (`web/src/prepared.ts`) still groups every open record with a batch, of any kind, and each prepared record appears in its decision's group (`web/src/pages/review/GroupView.tsx`), preselected; a batch selection reads "Confirm all N".
- CLI: only `PrepareCmd::Test` has `batch: Option<String>` (`api/crates/kanbanr-cli/src/main.rs:1524-1527`), sent as `body["batch"]` (`:11208-11210`). `Signoff`, `Promotion`, `Gate` and `Ratify` (`:1414-1478`) do not take it.

So this item is CLI-only, plus a core test that proves a ratification batch is confirmed.

**Where.** `api/crates/kanbanr-cli/src/main.rs` (four `PrepareCmd` variants, `run_prepare`); `api/crates/kanbanr-cli/tests/local_mode.rs` (one test); `api/crates/kanbanr-core/src/prepared.rs` (one test in `prepared::tests`); `skill/kanbanr/SKILL.md`; `docs/guide/reference/cli.md`; `CHANGELOG.md`. No core, server, monitor or schema change. `prepare text` takes no batch: it is not a decision the person confirms; the docs-folded sign-off takes it.

**Schema.** None. `batch` already exists on `Prepared`.

**Public signatures.** No new public function. On each of `PrepareCmd::Signoff`, `Promotion`, `Gate` and `Ratify`, add, with the same doc comment as `Test`'s:
```rust
/// The batch this record belongs to (FTR-037, FTR-055): records prepared together, which the
/// Review page confirms in one action. No slash or whitespace.
#[arg(long, value_name = "NAME")]
batch: Option<String>,
```
In `run_prepare`, after `let mut body = body;` (`:11227`), set `body["batch"]` from the command's `batch` when it is `Some`. Do this through a small accessor `fn batch_of(cmd: &PrepareCmd) -> Option<&String>` that matches the five variants that have it, so `Test`'s existing insertion moves there too and there is one place.

**Behaviour.** The output line is unchanged ("prepared … waiting for the person on …"), with ` in batch {name}` appended when a batch is given. A bad name is refused by core with its existing message.

**Concurrency and failure handling; configuration; dependencies.** None new.

**Monitor / CLI / skill / docs.**
- Skill: in the prepare section (about l.1552-1555), each of the four lines gets `[--batch NAME]`. In the ratification paragraph (about l.653): "Several ratifications waiting? Prepare them with one `--batch <name>`, so the person confirms them in one action on the Review page."
- `docs/guide/reference/cli.md`: the four `prepare` rows gain `[--batch NAME]`.
- `CHANGELOG.md` `### Added`: "`kanbanr prepare signoff`, `promotion`, `gate` and `ratify` take `--batch`, so the person confirms several prepared decisions in one action (FTR-055)."

**Test plan.**

| Requirement | Tests | Proves |
|---|---|---|
| R-1 | `local_mode::every_prepare_command_takes_a_batch` | a temp board (L-41) set up as `prepare_gate_records_a_prepared_result_and_list_shows_it` (releases on, a code repository): `prepare gate ci --passed --commit <sha> --batch wave-1`, `prepare ratify <CODE> --reason r --source s --batch wave-1` (an item overridden once so a bypass exists), `prepare signoff <CODE> docs-folded --note n --source s --batch wave-1`, and `prepare promotion <V> --checked c --source s --batch wave-1`, each run once; `prepare list --json` shows each record with `"batch": "wave-1"`; `--batch "a b"` is refused |
| R-3 | `local_mode::every_prepare_command_takes_a_batch` | (the same test) `kanbanr prepare text … --batch wave-1` is refused by the argument parser as an unexpected argument |
| R-2 | `prepared::tests::a_batch_of_ratifications_is_confirmed_in_one_action` | as `a_batch_of_results_is_confirmed_or_rejected_at_once`: two items, each moved past a gate with an override by Claude (so each has an open bypass), and two ratification records prepared with `batch: "ratify-1"`; the person's `POST …/prepared/batch/ratify-1/confirm` through the write path ratifies both items, in one board commit, and resolves both records; Claude's confirm of the batch is refused |
| R-2 | `walkthrough: two ratifications prepared with --batch show as one batch on the Review page and are ratified by its one confirmation after the page asks first` | the scripted run observes the monitor |

No manual test.

**ADRs.** Rests on [ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md) and [ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md) (the batch is still the person's verdict, taken on the monitor). No new ADR.

**Decided (16 Nov 2026, the person).**
- B-29: `--batch` is allowed on `prepare gate` and `prepare promotion` too, as the spec says ("the other prepare commands"); such records also appear in their decision's group on the Review page, preselected. `prepare text` takes no batch: it is not the person's decision (constraint R-3).
- A-P1: every Review group action asks first, a prepared batch included (two presses: the action, then the confirmation naming the items). The Scope's and title's "one click" are read as "one action", as [FTR-037](/p/kanbanr/feature/FTR-037) R-5's are; the test names say "one action" and "one confirmation after the page asks first", so no name says the opposite of what it checks (L-5). The ask-first step itself is built by [FTR-038](/p/kanbanr/feature/FTR-038); this item adds no page code.

**Open questions.** None.

### Implementation tasks
- **T1** `api/crates/kanbanr-cli/src/main.rs`: `batch` on `Signoff`, `Promotion`, `Gate` and `Ratify`; `batch_of`; `run_prepare` sets `body["batch"]` once for all five; the output's ` in batch {name}`. Test `local_mode::every_prepare_command_takes_a_batch` (R-1). Depends on —. [haiku] Wave 1 (S4, merge 15, before DEF-096 on the same slot); predecessor items: —.
- **T2** `api/crates/kanbanr-core/src/prepared.rs`: test `prepared::tests::a_batch_of_ratifications_is_confirmed_in_one_action` (R-2). If it fails, the failure is a defect in the batch confirm: stop and report it, and do not widen this item. Depends on —. [sonnet] Wave 1 (S4, merge 15, before DEF-096 on the same slot); predecessor items: —.
- **T3** Skill, docs, changelog: `skill/kanbanr/SKILL.md` (the prepare lines and the ratification paragraph), `docs/guide/reference/cli.md` (the four rows), `CHANGELOG.md` Added line; `tools/docs/sync.sh`, commit the mirror (L-38). Depends on T1. [haiku] Wave 1 (S4, merge 15, before DEF-096 on the same slot); predecessor items: —.

### Affects docs
- /p/kanbanr/feature/FTR-037 — unchanged: read only; its batch is now offered by every prepare command the person confirms
- /p/kanbanr/feature/DEF-064 — the batched ratification it planned is now possible
- Repository docs: `skill/kanbanr/SKILL.md`, `docs/guide/reference/cli.md`, `CHANGELOG.md`