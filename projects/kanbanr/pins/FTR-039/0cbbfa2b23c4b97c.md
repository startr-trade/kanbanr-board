# A manual check is only for a person's judgement: a rule kanbanr enforces

**Why.** The person, 15 Nov 2026: "kanbanr must not force users to manually verify test results (unless its usability like walkthroughs right?). Purpose of kanbanr is to help facilitate better agentic ai development and here man-in-the-loop must not become the bottleneck." On that day the board held 79 open manual tests on 44 live items, 55 of them on Completed items. By their wording only a handful need a person's judgement. The rest check files, lists, checksums, pushes or pages that a unit or integration test or a walkthrough run ([FTR-037](/p/kanbanr/feature/FTR-037)) can observe. For example, SPK-002 has 12 manual tests, among them `sha256sum -c` over a manifest and a byte-for-byte re-derive. They were written as manual because nothing could automate them at the time, and nothing in kanbanr stopped that. Before this, the rule "at most one manual test per item, only for a person's judgement" lived in Claude's memory, not in the tool.

**The decision (15 Nov 2026).**
1. **The rule, enforced by kanbanr.** A manual test becomes a *judgement* test. It must say what only a person can judge (wording, usability, whether a result answers its question). An item has at most one. `feature define` refuses a second one, and refuses one whose text names something a run can observe (a file, a list, a checksum, a push, a page's text), naming the kind to use instead (unit, integration, walkthrough). A judgement test never holds an item back from Completed. It is asked once per release, among the person's grouped decisions ([FTR-038](/p/kanbanr/feature/FTR-038)), or at the moment the person sees the thing in a walkthrough.
2. **One pass over the backlog.** Claude takes each of the 79 open manual tests and does one of three things:
   - replaces it with the automated or walkthrough test that proves it, then builds and runs that test;
   - keeps it as the item's one judgement test;
   - retires it as covered, naming the test that covers it.

   The person confirms the pass as one grouped decision. A definition change that touches only its tests, never a requirement's text, is confirmed as a group, without re-approving 44 items one by one. How that is recorded so that G-2 still holds (every item records how it is verified, and who agreed) is a design question.

   **Split out on 16 Nov 2026** (the person's decision, A-S2): the pass is its own chore, the judgement-pass chore (filed from this item on 16 Nov 2026, "The judgement pass over the board's open manual tests"), which stays in v0.8.0. This item keeps the rule and the tests-only marker the pass's confirmation needs.

**Planned:** v0.8.0 (SP-004), first in the sprint beside FTR-033. Data: `/tmp` census of 15 Nov (79 tests: about 14 a run can observe, 10 a page check can observe, about 54 testable, 1 plainly a judgement).

(Counted again on 16 Nov 2026, read-only: 75 open manual tests on 41 items, 30 of those items Completed, 10 Planned and 1 In Progress; 265 manual tests in all, 190 of them green. The design's draft census is `FTR-039.census.tsv` beside this proposal.)

## Design

**Decided (16 Nov 2026, the person): the judgement pass is split into its own chore, which stays in v0.8.0** (A-S2, answer 1). Reason: the rule (T1–T6, about 8 agent-hours) can be approved and shipped on its own, and the pass's tasks come from a census the person reads first, so they cannot be named in this Design. The chore depends on T1–T5 of this item being in the installed kanbanr. This changes the person's 15 Nov decision, which had both in one item; the item's title drops "and one pass that clears the backlog", and the pass's requirement and its manual test move to the chore.

**Decided (16 Nov 2026, the person): the vocabularies are constants in `judgement.rs`, and there is no escape flag** (Q1 a, B-42). Reason: a refusal that misjudges a wording costs seconds to reword, and a wrong refusal is fixed by a code change to the constants. Pack data ([FTR-033](/p/kanbanr/feature/FTR-033)) can follow later. Recorded in R-2.

**Decided (16 Nov 2026, the person): the stored kind stays `manual`, called a "judgement test" in every text** (Q2 a, B-42). Reason: no migration; capture, the stale sweep and older binaries are unchanged, and an older binary would treat a new kind `judgement` as automated. Recorded in R-1.

**Decided (16 Nov 2026, the person): DOC-010's guide sentence and test are replaced, not kept with a new body** (Q4 a, A-K7). Reason: a name that says the opposite of what it checks breaks L-5. T6 replaces the sentence and writes `test_guides.ProcessTests.every_sprint_guide_says_a_judgement_check_never_holds_an_item` (full form, B-41); DOC-010's old test is deleted and its tracked test returns to planned under the stale-test sweep. At this item's docs-folded, [DOC-010](/p/kanbanr/feature/DOC-010)'s R-2 is corrected (correct-then-check, DEF-050) to: "THE SYSTEM SHALL say in the agile and scrum guides that a judgement check never holds an item: the person is asked it at the release's cut, among the requirements accepted untested, or in a walkthrough, and clicks Passed under Manual checks on the Review page once judged", with that one test. The new test belongs to DOC-010's R-2 only, so no name is claimed by two items (conflicts.md X5).

**Decided (16 Nov 2026, the person): the rule is recorded as an ADR, "A manual test is a judgement and never holds an item"** (Q5, A-ADR-3), proposed as ADR-0023 (adr-numbers.md). Reason: it changes what the item gate means for every process. T6 records it as proposed; the person accepts it on the Review page (accepting an ADR is not delegated).

**Decided (16 Nov 2026, the person): the confirmation route is the existing approval, in [FTR-038](/p/kanbanr/feature/FTR-038)'s Approve group with select-all** (Q6 a, B-42). Reason: no new prepared kind, route or Review UI, and FTR-038 is in the same sprint. This item supplies the `tests_only` marker and the approval's `scope`; the chore uses them.

**Decided (16 Nov 2026, the person): an approval that predates parts (FTR-018) is no baseline, so its item shows in the Approve group without the tests-only pill and its approval records no scope** (Q7, B-42). Reason: without parts no change can be told to be tests-only. Recorded in R-5.


**What exists.** At `main` (981eec4):
- A test's kind is free text on `TestRef.kind` (`models.rs:893-920`), and `manual` is special in four places:
  - `evidence::plan_capture` skips it (`evidence.rs:446`).
  - `evidence::is_unsearchable` keeps it out of the stale-test sweep (`:483`).
  - `manual.rs` keeps a person's results as files, and `manual::waiting` lists the open ones.
  - `readiness::open_manual_tests` (`readiness.rs:1926`) names them as a note.
- The item gate's `Check::TestsGreen` (`readiness.rs:1818-1838`) reports "not proven" for a requirement with tests, none green, and at least one with an empty `at`. A requirement whose only test is manual therefore holds every gate that asks for `tests_green`, Completed included. `Store::finish` uses the same check (`store.rs:2436-2453`). That is why 30 Completed items carry open manual tests: they were finished with recorded overrides (DEF-043) or before the gate existed.
- At a cut, `releases::untested` (`releases.rs:2893`) lists every requirement of the release's items with no green test whose tests are not all after the cut, manual-only ones included. The cut's `UntestedAccepted` condition asks the person to accept them. This is the once-per-release question the decision asks for, and it already exists.
- A definition write goes through `Store::set_feature_definition_on` (`store.rs:1071`): previous definition, doc paths, ids, carried approvals, then `check_test_stages`. That is the one place every definition write passes (`feature define`, batch, server).
- An approval stores `parts` (FTR-018, `models.rs:497-524`). `FeatureDefinition::part_changes()` (`:680`) lists the added, changed and removed part keys, and a test's key is `requirements/<id>/tests/<name>`. `approve_feature_as` (`store.rs:1232`) appends an `ApprovalEvent` with `verdict: approved`.
- The review queue (`review.rs`, `pending`) includes finished items whose approval is Lapsed or Extended (DEF-013, `review.rs:313-320`). After the pass every edited item shows up there, Completed ones included. [FTR-038](/p/kanbanr/feature/FTR-038) groups that queue by decision with select-all, so the "Approve" group with all selected is the person's one grouped decision, with each item still getting its own verdict at its own revision (FTR-038's rule).
- `models::definition_template("docs")` offers `kind: manual` for "a doc check".
- The agile and scrum guides say "**A manual check comes before docs-folded.**" (`docs/guide/guides/agile-with-claude.md:100`, `scrum-with-claude.md:104`), held by DOC-010's `ProcessTests.every_sprint_guide_says_a_manual_check_comes_before_docs_folded`.

**Where.**
- `api/crates/kanbanr-core/src/judgement.rs` (new).
- `store.rs`: `set_feature_definition_on`, `approve_feature_as`.
- `readiness.rs`: `TestsGreen`, `open_manual_tests` text.
- `models.rs`: `tests_only_change`, `ApprovalEvent.scope`, `definition_template`.
- `review.rs`: `ReviewEntry.tests_only`.
- `doctor.rs`.
- `openapi.rs`, `docs/guide/reference/openapi.json`, `web/src/types.ts` (fields only).
- `api/crates/kanbanr-cli/src/main.rs`: `feature show` and `check` texts.
- `skill/kanbanr/SKILL.md`; `docs/guide/guides/agile-with-claude.md`, `scrum-with-claude.md`; `scripts/tests/test_guides.py`.
- `CHANGELOG.md`; board docs `design/data-model.md` and `notes/feature-definition-method.md`.
- The ADR "A manual test is a judgement and never holds an item" (proposed ADR-0023), recorded by T6.

**Schema.** No bump.
- The kind stays the string `manual` (Q2), so older binaries, capture and the stale sweep behave as now.
- `ApprovalEvent` gains `scope: String` (`#[serde(default, skip_serializing_if = "String::is_empty")]`, value `tests` or empty). An older binary keeps it in `extra`. Approvals are excluded from `content_rev`, so nothing lapses.
- `ReviewEntry` gains `tests_only: bool` (default false, skipped when false). An older monitor ignores it.

**Public signatures** (`judgement.rs`).
- `pub const PREFIX: &str = "manual:";`
- `pub const OBSERVABLE: &[(&str, &str)]`: whole-word phrases (lower case) that only a run should check, each with the kind to name:
  - `("checksum", "integration")`, `("checksums", "integration")`, `("sha256", "integration")`, `("sha256sum", "integration")`, `("byte-for-byte", "integration")`
  - `("exit code", "integration")`, `("exits", "integration")`, `("prints", "unit or integration")`, `("returns", "unit or integration")`, `("exists", "unit or integration")`, `("is listed", "unit or integration")`, `("lists", "unit or integration")`
  - `("is pushed", "walkthrough")`, `("pushed", "walkthrough")`, `("pushes", "walkthrough")`, `("is tagged", "walkthrough")`
  - `("page shows", "a web check or walkthrough")`, `("page lists", "a web check or walkthrough")`, `("button", "a web check or walkthrough")`
- `pub const JUDGED: &[&str]`: whole-word phrases a judgement names: `reads`, `read`, `wording`, `clear`, `clearly`, `understand`, `understands`, `understandable`, `confusing`, `usable`, `usability`, `judges`, `judge`, `answers`, `makes sense`, `helpful`, `convincing`, `trust`, `natural`, `prefer`, `feels`, `readable`, `looks right`.
- `pub fn is_judgement(t: &TestRef) -> bool`: `t.kind.trim().eq_ignore_ascii_case("manual")`.
- `#[derive(Debug, Clone, PartialEq, Serialize)] pub enum Finding { TooMany { tests: Vec<String> }, NoPrefix { test: String }, Observable { test: String, word: String, kind: String }, NoJudgement { test: String } }` with `pub fn message(&self) -> String`, for example "'manual: sha256sum -c passes' names 'sha256sum', which a run can check: make it an integration test".
- `pub fn assess(name: &str) -> Option<Finding>`, checked in order:
  1. no `PREFIX` (trimmed, case-insensitive) → `NoPrefix`;
  2. the text after the prefix, lower-cased, holds an `OBSERVABLE` phrase as whole words (word boundaries are non-alphanumeric, `-` part of a word, L-23) → `Observable` with the first one;
  3. no `JUDGED` phrase → `NoJudgement`;
  4. else `None`.
- `pub fn findings(def: &FeatureDefinition) -> Vec<Finding>`: `TooMany` when more than one manual test, then `assess` of each.
- `pub fn check_write(previous: Option<&FeatureDefinition>, def: &FeatureDefinition) -> Result<()>`:
  - The "new" manual tests are `def`'s manual tests whose name is not the name of a manual test anywhere in `previous`. That covers a renamed test and a test whose kind became manual.
  - With none new, `Ok(())`: existing tests are left until they are touched.
  - Otherwise `Err(CoreError::Unsupported(..))` when `def` has more than one manual test (the `TooMany` message plus "keep one judgement test; make the others unit, integration or walkthrough tests"), or when any new one has an `assess` finding (its message).
- `models.rs`: `impl FeatureDefinition { pub fn tests_only_change(&self) -> bool }`: `part_changes()` is `Some(c)`, and every key in `c.added ∪ c.changed ∪ c.removed` has the form `requirements/<x>/tests/<…>`.
- `models::ApprovalEvent.scope: String`.
- `review::ReviewEntry.tests_only: bool`.

**Behaviour.**
- `set_feature_definition_on`: after MNT-009's `canonicalise_iso` (MNT-009 lands in wave 1, so it is built) and before `check_test_stages`, call `crate::judgement::check_write(previous.as_ref(), def)?`.
- `Check::TestsGreen`: the condition becomes `!r.tests.is_empty() && !r.tests.iter().any(green) && r.tests.iter().any(|t| t.at.trim().is_empty() && !judgement::is_judgement(t))`. A requirement whose only open tests are judgement or later-checked tests no longer holds the gate. A requirement with a judgement test and a planned unit test still waits for the unit test.
- `open_manual_tests` keeps its rows. `kanbanr check` prints them as `judgement test open: R-n: <name> (asked at the release's cut, or in a walkthrough)` instead of `manual test not run: …`.
- `releases::untested` is unchanged. A manual-only requirement already appears, and R-4's test pins that.
- `approve_feature_as`: `scope = if definition.tests_only_change() { "tests" } else { "" }`, computed before the new approval replaces the old.
- `review::pending` sets `tests_only = definition.tests_only_change()` on Lapsed and Added entries.
- `feature show` prints "Approved by X on D via monitor (tests only)" when the standing approval's latest event has `scope: tests`.
- `doctor`: one warning per item with findings, "<CODE> has manual tests that break the judgement rule: <messages>", for items in any status. `kanbanr check <CODE>` prints the same as a note.
- `definition_template("docs")`: the test becomes `name: "<a doc check in the project's test runner>"`, `kind: unit`. No template contains `kind: manual`.
- Guides: "**A manual check comes before docs-folded.**" and its paragraph become "**A judgement check never holds an item.** When only a person can judge a requirement, Claude writes it as the item's one judgement test. You are asked it at the release's cut, among the requirements you accept untested, or when you see the thing in a walkthrough; click **Passed** under **Manual checks** on the Review page when you have judged it." The stage tables' "**Passed** … **Manual checks**" mention in the Review and Done rows is removed (Q4).

**The pass** is the judgement-pass chore (filed from this item on 16 Nov 2026, "The judgement pass over the board's open manual tests"). It edits only tests on the 41 items, which this item's T1–T5 make possible: `check_write` refuses a pass edit that would break the rule, `tests_only_change()` tells each edit apart, and FTR-038's Approve group confirms them, each item with its own `approved` event and `scope: tests`. That is how G-2 holds: every item still records how it is verified (its tests), who agreed (the event), and that the agreement was to a tests-only change (the scope).

**Concurrency and failure handling.** A refused definition write changes nothing, as every refusal now.

**Configuration.** The vocabularies are constants in `judgement.rs`, chosen from the census's wording (decided, Q1). There is no flag to let a refused write through.

**Dependencies, security, performance.** No new crate. `assess` is a few word scans per manual test per write.

**Monitor / CLI / skill / docs.**
- Monitor: the `tests_only` field only. FTR-038 shows it as a pill in the Approve group (its look is FTR-038's). The Review page's "Manual checks" list is unchanged; FTR-038's design lists judgement tests there.
- CLI: the refusal messages, the check note, and "(tests only)".
- Skill (`SKILL.md:1133-1171`, `:1588`):
  - The judgement rule: at most one per item, named `manual: …`, saying what the person judges.
  - Anything a run can observe is unit, integration or walkthrough.
  - `feature define` refuses otherwise.
  - A judgement test never holds an item; it is asked at the cut.
  - The check note's new wording.
- Guides and `test_guides.py` as above.
- `docs/guide/using/with-claude.md` "Manual checks" paragraph if it says a manual check holds an item.
- Board docs: `design/data-model.md` (`ApprovalEvent.scope`, the rule) and `notes/feature-definition-method.md` (the test-kind guidance).

**Test plan.**

| Requirement | Tests | Proves |
|---|---|---|
| R-1 | `judgement::tests::a_second_manual_test_is_refused`; `…an_item_that_already_had_two_keeps_them_until_one_is_added_or_renamed`; `local_mode::feature_define_refuses_a_second_manual_test` | a definition with two manual tests, one new, is refused naming both; a previous definition with two, rewritten with both unchanged, passes; renaming one of them is refused; through `kanbanr feature define` on a temp board, exit non-zero and the item unchanged |
| R-2 | `…observable_wording_is_refused_with_the_kind_to_use`; `…a_manual_test_must_say_what_the_person_judges`; `…a_test_that_says_what_a_person_judges_is_accepted` | "manual: sha256sum -c passes over the manifest" → Observable sha256sum, integration; "manual: the tag is pushed" → walkthrough; "release notes exist" without a prefix → NoPrefix; "manual: the page is fine" → NoJudgement; "manual: the person judges whether the Releases page reads clearly to a newcomer" → accepted; whole words only ("readme" is not "read", "pushedness" is not "pushed") |
| R-3 | `readiness::tests::a_judgement_test_never_holds_an_items_gate`; `local_mode::finish_completes_an_item_whose_only_open_test_is_a_judgement_test` | a requirement with only a planned manual test passes `TestsGreen`; with a manual and a planned unit test it does not; `kanbanr finish` on a temp board completes the item without `--unapproved` or an override, and `check` prints the judgement note |
| R-4 | `releases::tests::an_open_judgement_test_is_asked_at_the_cut` | at a cut, the manual-only requirement is in `untested`; with its judgement green it is not; already true at main, so this test pins it (not red first; said so in its doc comment) |
| R-5 | `models::tests::a_change_to_tests_only_is_told_apart`; `review::tests::a_tests_only_change_is_marked_on_its_review_entry`; `store::tests::approving_a_tests_only_change_records_its_scope` | adding, renaming, re-kinding or removing tests is tests-only, and a requirement text edit or an added requirement is not; a baseline without parts is not; a finished item edited in tests only appears Lapsed or Added with `tests_only: true`; approving it appends an event with `scope: tests`, and a later full change approved gives `scope: ""` |
| R-6 | `judgement::tests::findings_name_an_item_with_two_manual_tests_or_observable_wording`; `doctor::tests::doctor_reports_manual_tests_that_break_the_judgement_rule` | the findings list; one doctor warning per offending item, none for a clean one, as a warning, never an error |
| R-7 | `models::tests::no_definition_template_offers_a_manual_test` | no template from `definition_template(kind)` for the five kinds contains `kind: manual` |

Each new test is seen red first (L-24), except R-4's, which pins existing behaviour. The guide test `test_guides.ProcessTests.every_sprint_guide_says_a_judgement_check_never_holds_an_item` is written by T6 and tracked under DOC-010's corrected R-2 (decided above). This item has no manual test: nothing in the rule needs a person's judgement that a test cannot observe.

**ADRs.**
- [ADR-0015](/p/kanbanr/docs/file/decisions/0015-a-verdict-pins-what-it-covered-growth-wa.md): parts tell a tests-only change apart, and the hash still lapses it.
- [ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md): the grouped approval is the person's, on the monitor.
- [ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md): the judgement-pass chore's record is the prepared evidence for its grouped approval.
- New: "A manual test is a judgement and never holds an item" (proposed ADR-0023; the number is assigned by `kanbanr adr new`, adr-numbers.md). Its text is in this wave's ADR folder (`0023-a-manual-test-is-a-judgement-and-never-holds-an-item.md`); T6 records it as proposed, and the person accepts it.

**Open questions.** None. Q1–Q7 are decided above (Q3 is the split).

### Implementation tasks
Wave 3, slot S4, merge 4 (waves.md). Predecessors: [MNT-009](/p/kanbanr/feature/MNT-009) (wave 1; `store.rs::set_feature_definition_on`, conflicts.md X21), [DOC-011](/p/kanbanr/feature/DOC-011) (wave 1; `test_guides.py`, X24), [MNT-002](/p/kanbanr/feature/MNT-002) M1–M4 (`docs/guide`), and the `releases.rs` chain through [DEF-078](/p/kanbanr/feature/DEF-078) (X2: this item is its seventh holder; T3 adds a test in `releases.rs` only). Successors: [FTR-038](/p/kanbanr/feature/FTR-038) T5–T9 (shows T4's `tests_only` pill; wave 3 merge 8), [FTR-041](/p/kanbanr/feature/FTR-041) T1 (next in the `releases.rs` chain), [DEF-089](/p/kanbanr/feature/DEF-089) (next in slot S4), and the judgement-pass chore (wave 5, needs T1–T5 installed). If FTR-038 is ready early, T4 can be built alone first (waves.md "further splits").

- **T1** `api/crates/kanbanr-core/src/judgement.rs` (new; `pub mod judgement;` in `lib.rs`): `PREFIX`, `OBSERVABLE`, `JUDGED`, `is_judgement`, `Finding` with `message`, `assess`, `findings` and `check_write`, exactly as in "Public signatures". Tests `judgement::tests::a_second_manual_test_is_refused`, `…an_item_that_already_had_two_keeps_them_until_one_is_added_or_renamed` (R-1), `…observable_wording_is_refused_with_the_kind_to_use`, `…a_manual_test_must_say_what_the_person_judges`, `…a_test_that_says_what_a_person_judges_is_accepted` (R-2) and `…findings_name_an_item_with_two_manual_tests_or_observable_wording` (R-6). Depends on —. [sonnet]
- **T2** `store.rs` `set_feature_definition_on`: the `check_write` call, placed after MNT-009's `canonicalise_iso` and before `check_test_stages`. Test `local_mode::feature_define_refuses_a_second_manual_test` (R-1). Depends on T1. [haiku]
- **T3** `readiness.rs` `Check::TestsGreen` and the check note text (in `main.rs`'s `check` printing, `manual test not run` → `judgement test open: … (asked at the release's cut, or in a walkthrough)`). Tests `readiness::tests::a_judgement_test_never_holds_an_items_gate` (R-3), `local_mode::finish_completes_an_item_whose_only_open_test_is_a_judgement_test` (R-3) and `releases::tests::an_open_judgement_test_is_asked_at_the_cut` (R-4). Check that every existing test asserting a manual-only requirement holds a gate is updated, naming each one in the commit. Depends on T1. [sonnet]
- **T4** `models.rs` `tests_only_change`, `ApprovalEvent.scope`; `store.rs` `approve_feature_as` sets it; `review.rs` `ReviewEntry.tests_only`; `openapi.rs` and the regenerated `docs/guide/reference/openapi.json`; `web/src/types.ts` field `tests_only?: boolean` on the review entry and `scope?: string` on the approval event; `main.rs` `feature show` "(tests only)". Tests `models::tests::a_change_to_tests_only_is_told_apart`, `review::tests::a_tests_only_change_is_marked_on_its_review_entry` and `store::tests::approving_a_tests_only_change_records_its_scope` (R-5). Depends on —. [sonnet]
- **T5** `doctor.rs`: the warning; `main.rs` `check`: the findings note; `models.rs` `definition_template("docs")`. Tests `doctor::tests::doctor_reports_manual_tests_that_break_the_judgement_rule` (R-6) and `models::tests::no_definition_template_offers_a_manual_test` (R-7). Depends on T1. [haiku]
- **T6** Skill, guides, docs, changelog.
  - `skill/kanbanr/SKILL.md` (the manual-test paragraphs at about lines 1133-1171 and 1588, the `prepare test` example at 1490 keeps its `manual: looks right` form).
  - `docs/guide/guides/agile-with-claude.md:100` and `scrum-with-claude.md:104`: the paragraph text in "Behaviour", and the stage-table rows.
  - `scripts/tests/test_guides.py`: delete DOC-010's `ProcessTests.every_sprint_guide_says_a_manual_check_comes_before_docs_folded`; add `ProcessTests.every_sprint_guide_says_a_judgement_check_never_holds_an_item(self) -> None` (docstring "DOC-010 R-2 (corrected by FTR-039): every sprint guide says a judgement check never holds an item."), looping agile and scrum under `self.subTest(guide=name)` and asserting `flat(read(...))` contains "A judgement check never holds an item." and "at the release's cut". It prints as `test_guides.ProcessTests.every_sprint_guide_says_a_judgement_check_never_holds_an_item` under `python3 -m unittest discover -s scripts/tests -v`; seen red before the guide edits.
  - The ADR: `kanbanr adr new "A manual test is a judgement and never holds an item"` with the Context, Decision, Alternatives and Consequences of the wave's ADR draft, `--zachman How,Who --layer logical`, affects FTR-039, DEF-043, DEF-003, FTR-037, FTR-038, driven by FTR-039/R-1, R-3, R-4; status proposed. Check that `kanbanr adr list` shows it proposed.
  - At docs-folded, the coordinator corrects DOC-010's R-2 to the text decided above and points it at the new test (not this task's build; named here so it is not forgotten).
  - `docs/guide/using/with-claude.md`: `grep -n -i "manual check"`; any sentence saying a manual check holds an item or comes before docs-folded is replaced by the guide paragraph's first two sentences; if none does, no edit.
  - Board docs `design/data-model.md` and `notes/feature-definition-method.md`.
  - `CHANGELOG.md` `### Changed`: "- **A manual test is a judgement test (FTR-039).** An item has at most one, named `manual: …` and saying what a person judges; `feature define` refuses a second one or one a run could check, naming the kind to use. A judgement test never holds an item back from Completed: it is asked at the release's cut. An approval of a change to tests only is marked so on the Review page and recorded with that scope."
  - Then `tools/docs/sync.sh` (L-38).
  Depends on T2–T5. [haiku]


### Affects docs
- /p/kanbanr/docs/file/design/data-model.md — `ApprovalEvent.scope`; the judgement rule on `TestRef.kind`
- /p/kanbanr/docs/file/notes/feature-definition-method.md — the test-kind guidance
- /p/kanbanr/feature/DOC-010 — its manual-check sentence and test are replaced; R-2 corrected at docs-folded (decided, Q4)
- The ADR "A manual test is a judgement and never holds an item" (proposed ADR-0023) — new
- /p/kanbanr/feature/FTR-038 — its Approve group is the grouped confirmation (used by the judgement-pass chore); its Manual checks group lists judgement tests
- /p/kanbanr/feature/FTR-037 — walkthrough tests take the observable checks
- /p/kanbanr/feature/DEF-043 and /p/kanbanr/feature/DEF-003 — the item gate and the open-manual note this changes
- Repository: `skill/kanbanr/SKILL.md`, `docs/guide/guides/agile-with-claude.md`, `docs/guide/guides/scrum-with-claude.md`, `docs/guide/using/with-claude.md`, `docs/guide/reference/openapi.json`, `CHANGELOG.md`