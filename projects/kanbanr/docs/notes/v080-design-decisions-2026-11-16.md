# v0.8.0 design wave: the decisions (16 Nov 2026)

The design wave for sprint SP-004 (v0.8.0) produced the decisions below. The person's answers come first; the full list, with every option and recommendation, follows.


1. **Cut line (A-S1): "Keep everything".** Nothing moves to v0.9.0. All 54 SP-004 items are built in v0.8.0, including FTR-049, FTR-056, FTR-006, FTR-035, FTR-039's pass, MNT-001's board pass, SPK-004, FTR-030 and FTR-040, FTR-043's portfolio section and FTR-048's Items page. The person accepted that the sprint runs about 4.5 days over (v0.8.0 around 9 Dec 2026).
2. **Monitor look (A-L1 to A-L6): "Take the recommended look".** Every style row takes the recommendation in decisions.md. Record each as the person's choice, with its reason, as a constraint in the item's definition where "choices are requirements" applies.
3. **The rest: "Accept all recommendations".** Every other (a) decision (A-C1 to A-C5, A-P1 to A-P4, A-S2, the ADR rows, A-K1 to A-K7) and every (b) decision takes the recommendation in decisions.md.
   - A-S2: FTR-039's judgement pass is split into its own chore, which stays in v0.8.0 (answer 1).
   - A-C2 applies, because FTR-056 stays: aliases on each item, no schema bump.
   - The 6 "only if deferred items stay" decisions now apply, because everything stays. Take their recommendations too.
   - ADRs: written as proposed ADRs for the person to accept on the Review page. Accepting an ADR is not delegated.
   - Re-approvals: corrected definitions are re-approved by Claude under DLG-001.

---


Sources: every `*.questions.md` and `*.review.md` in `designs/A1`–`F`, plus `A1.shared-api.md`, `A2.shared.md` and `B/files.md`. Questions that appear in several files are merged, and each entry names every item it affects.

**Marks.**
- **(a)** needs the person: look or style, scope, a contract or data format, accepting an ADR, or anything that changes the meaning of an approved definition.
- **(b)** routine: the agents' recommendation can be taken as written. The coordinator records it as the design's choice, and as a constraint where "choices are requirements" applies.

**Counts.**
- **(a): 29 firm,** plus 6 that arise only if the items effort.md recommends deferring stay in v0.8.0.
- **(b): 56.**

**Suggested sittings for the (a) list.**
1. **Style** (A-L1 to A-L6). It blocks FTR-046 T1, the tokens, at the start of wave 2.
2. **Scope, contracts and process** (A-S1, A-S2, A-C1 to A-C5, A-P1 to A-P4). A-S1 and A-P1 first.
3. **ADRs and re-approvals** (A-ADR-1 to A-ADR-6, A-K1 to A-K7). One Review sitting, as the F reviews ask.

---

## 1. Monitor look and style — all (a)

These are the person's by the brief ("never decide the look yourself"). Each choice becomes a token value or a constraint on the item, with the person's reasoning recorded. None changes build cost unless noted.

### A-L1 (a). Type scale
- **Items:** [FTR-046](/p/kanbanr/feature/FTR-046) Q1. It also feeds [DEF-082](/p/kanbanr/feature/DEF-082) (13 px floor) and every page item.
- **Question:** which five-step scale, with 13 px the smallest?
- **Options:**
  - A: 13/14/16/18/22 px, closest to today;
  - B: 13/15/17/20/24, pages about 7% taller;
  - C: a 1.2 ratio, 13 to 27 px.
- **Recommendation:** A.

### A-L2 (a). Colour values: the severity palette and the contrast fixes
- **Items:** FTR-046 Q4, DEF-082 Q1. The two files agree on the shared values: warn `#875f00` and ok `#177233` in light.
- **Question:** which hex values for error, warn, ok and info, the light `--todo`, the dark `--todo`, and the dark filled accent?
- **Options:**
  - A: the computed set. Error `#b3262f`/`#ff7b72`; light `--todo` `#616b78`; dark `--todo` `#959daa`; the dark filled accent keeps `#5b8cff` with dark text `#0f1115` on it (5.97:1). Pills use the fg colour at 12% opacity.
  - B: Primer's functional colours, or reuse `--muted`. This loses the third grey step.
  - C: a palette the person supplies (brand).
- **Cost:** none. `web::check_contrast_pairs` holds whatever is chosen to 4.5:1.
- **Recommendation:** A for every row.

### A-L3 (a). Page width and row density
- **Items:** FTR-046 Q3, [FTR-038](/p/kanbanr/feature/FTR-038) Q2 (rows). It also affects FTR-041, FTR-043 and FTR-048.
- **Question:** does the 1,200 px cap go, and are rows single-line?
- **Options:**
  - width: no cap with 80ch prose (A), a 1,440 px cap (B), or keep 1,200 px (C);
  - rows: single-line 36 px rows with pills (a), or two-line cards as today (b).
- **Recommendation:** A + a. The audit measured Review at 17,200 px, and single-line rows are what cut that.

### A-L4 (a). Tabs and the navigation
- **Items:** FTR-046 Q2 and [FTR-047](/p/kanbanr/feature/FTR-047) Q1, Q2 and Q3. It also decides where [FTR-005](/p/kanbanr/feature/FTR-005)'s Catalog and [FTR-033](/p/kanbanr/feature/FTR-033)'s Baseline entries go (see A-L6).
- **Questions:**
  - in-page tab style;
  - the desktop style of an area;
  - where Review sits;
  - how an area with one page renders.
- **Options:**
  - tabs: an underline with a 2 px accent bar, or a filled pill (needs `--on-accent` at 4.5:1);
  - areas: a menu button per area, two rows (about +40 px of height), or a left sidebar (about −220 px of width);
  - Review: under Work, top-level, or only through Needs you;
  - a one-page area: a link with the area's name, the page's name, or a one-entry menu.
- **Recommendation:** an underline; a menu button per area (revisit the sidebar for v0.9.0's views); Review under Work, as the second entry; a link with the area's name.

### A-L5 (a). Page-specific looks
- **Items:**
  - FTR-038 Q2: the action bar;
  - [FTR-041](/p/kanbanr/feature/FTR-041) Q1: the stepper and the header;
  - [FTR-043](/p/kanbanr/feature/FTR-043) Q1: the timeline;
  - [FTR-040](/p/kanbanr/feature/FTR-040) Q5: the home page board groups and the external-dependency chip.
- **Question:** how each page's main element reads.
- **Options and recommendation:**
  - Review action bar: (a) sticky at the group's top, or (b) floating at the bottom. Recommended: **(a)**.
  - Releases: the stepper as (a) dots, (b) pills or (c) text; the header on (a) one line or (b) two. Recommended: **stepper (a), header (b)**.
  - Plan: bands (a) thin or (b) tall with progress; releases as (a) a diamond lane or (b) vertical markers; today as (a) a line or (b) a band. Recommended: **bands (b), releases (a), today (a)**.
  - Home: (a) a heading per board, (b) tabs or (c) a chip per tile; the external dependency as (i) a chip with text or (ii) a new chip style. Recommended: **(a) and (i)**, which need no new tokens.

### A-L6 (a). Small placements and labels (one sitting; each defaults to the recommendation)

| Item | Choice | Recommendation |
|---|---|---|
| [DEF-082](/p/kanbanr/feature/DEF-082) Q2 | Visible text by the live dot | "Live", and "Reconnecting…" on error (B, a tooltip only, fails WCAG 1.4.1) |
| [DEF-075](/p/kanbanr/feature/DEF-075) Q2 | How "changes no docs" shows on the item page | A plain line under Affects docs, not a chip |
| [DEF-077](/p/kanbanr/feature/DEF-077) Q3 | Label for an implied release check | "(implied)", as the CLI says |
| [DEF-095](/p/kanbanr/feature/DEF-095) Q3 | The panel for prepared records no form shows: place and title | Inside each release's entry (under FTR-041: the accordion body), titled "Prepared, not required" |
| [DEF-089](/p/kanbanr/feature/DEF-089) Q1 | How the check id shows | A plain field row, "Check MT-6", and "(checks MT-1, MT-4)" in the batch summary |
| [FTR-058](/p/kanbanr/feature/FTR-058) Q3 | Duration on the item page | Muted "· 4 ms" after the test name |
| FTR-005, FTR-033 (F reviews) | Where Catalog and Baseline sit in FTR-047's areas | Catalog under Records, Baseline under Architecture (coordinator's proposal; neither review chose) |
| [FTR-004](/p/kanbanr/feature/FTR-004) review | Where the position picker sits, and how it looks | In the Docs page header, as a `Tabs`-style select from FTR-046 (coordinator's proposal) |
| [FTR-016](/p/kanbanr/feature/FTR-016) review | How a katalogr figure looks | FTR-046 tokens, a `Section` with the position and source line under it (coordinator's proposal) |
| [FTR-056](/p/kanbanr/feature/FTR-056) Q5, only if kept | The recode card | (a) a from→to table with the count, or (b) grouped by prefix |
| [FTR-006](/p/kanbanr/feature/FTR-006) review, only if kept | Where the system-baseline acceptance card sits in FTR-038's groups | Its own group, keyed `system-baseline` |

---

## 2. Contracts and data formats

### A-C1 (a). Is `GET /projects/{p}/config` public?
- **Items:** [DEF-081](/p/kanbanr/feature/DEF-081) Q5. It is used by FTR-047, FTR-041 and the Workflow page.
- **Question:** does the full `ProjectConfig` shape go under the API v1 stability promise ([ADR-0012](/p/kanbanr/docs/file/decisions/0012-stability-what-1-0-keeps-compatible.md))?
- **Options:**
  - A, public in OpenAPI: covered by the contract test, and the config shape is frozen at 1.0;
  - B, served but undescribed: free to change.
- **Recommendation:** A. The config is already visible through `GET /projects/{p}`.

### A-C2 (a, only if FTR-056 stays). The code-alias format, which is the katalogr contract
- **Items:** [FTR-056](/p/kanbanr/feature/FTR-056) Q2 and Q1. It also affects [FTR-016](/p/kanbanr/feature/FTR-016) (contract list) and DEF-081 (`IndexItem.aliases`).
- **Question:** do aliases live on each item, or in one table per project? And is there no schema bump?
- **Options:**
  - aliases on each item, with no bump: a 0.7.0 counter could reuse a retired number until every machine runs 0.8.0;
  - an `aliases.yaml` per project: a second source, and a new file kind for katalogr;
  - bump to schema 6 for an aliased project: locks a 0.7.0 monitor out.
- **Recommendation:** aliases on each item, no bump. katalogr's side is filed against this format.

### A-C3 (a). FTR-033's proposed rules, which settle its Design's self-contradictions
- **Items:** [FTR-033](/p/kanbanr/feature/FTR-033) (review and design-update, "(proposed)"). It also affects FTR-005 and FTR-006.
- **Question:** confirm the pack model the build follows:
  1. packs, not one profile. The applied copies are at `projects/<id>/packs/<name>.yaml`, replacing `profile.yaml`;
  2. ten starter files under `profiles/starter/`, not one `starter.yaml` or eight;
  3. `adds.gate` validated against readiness checks, with release-stage gates carried by `adds.release_gates`. These are written as an additive `ReleaseGate.gates: Vec<StageGate>`, never as `gate_passed(<gate>)`, which would break 0.7 readers;
  4. one recommended option per area (the `dashboards` and `supply-chain` rows are fixed to one each);
  5. `Answer.options: Vec<String>` replaces `Answer.option`.
- **Options:** confirm all five, or name the one to change. A change after build is a data migration.
- **Recommendation:** confirm all five. The pack spec's other questions (Q1–Q24 apart from Q4, Q5, Q8, Q10, Q20 and Q21) wait for [FTR-044](/p/kanbanr/feature/FTR-044) in v0.9.0.

### A-C4 (a). How "changes no docs" is recorded, and whether it blocks
- **Items:** [DEF-075](/p/kanbanr/feature/DEF-075) Q1 and Q4. It also affects DEF-070 (the same doctor function) and FTR-054's runbooks (new warnings in `kanbanr check`).
- **Question:** a new definition field `affects_no_docs: "<why>"`, outside the approved content, which warns and never blocks?
- **Options:**
  - field names: `affects_no_docs`, `changes_no_docs` or `no_docs`;
  - alternatives to a field: a `[none]` sentinel in `affects_docs` (every reader would need to special-case it), or reusing `exempt` (too broad);
  - at the move: block or warn. Blocking makes the field mandatory for every doc-free item.
- **Recommendation:** `affects_no_docs`, warn only. Recorded as a constraint.

### A-C5 (a). Does `make ci` record test results on the real board?
- **Items:** [FTR-058](/p/kanbanr/feature/FTR-058) Q6 (R-10). It also affects [MNT-010](/p/kanbanr/feature/MNT-010) (kept runs) and [MNT-001](/p/kanbanr/feature/MNT-001) (reconciliation).
- **Question:** after a clean run, may `make ci` commit "record N test result(s)" and their durations to the board at HEAD, as it already records the `local` gate?
- **Options:**
  - yes: one board commit per clean `make ci`, and the release gate's ~1,214 results reach the board;
  - no: results reach the board only through capture of builders' runs.
- **Recommendation:** yes. This is new board-writing behaviour on the release gate, so it is the person's call.

---

## 3. Process and scope rules

### A-P1 (a). Does every Review group action ask first, a prepared batch included?
- **Items:** FTR-038 Q1. It also affects [FTR-037](/p/kanbanr/feature/FTR-037) R-5 (approved: "the whole batch with one click"), [FTR-057](/p/kanbanr/feature/FTR-057) R-4, [FTR-055](/p/kanbanr/feature/FTR-055) and [DEF-034](/p/kanbanr/feature/DEF-034) R-3. It also decides the test name in conflicts.md X5.
- **Options:**
  - (a) ask first for everything, two presses. FTR-037 R-5's text is read as "one action";
  - (b) one press when the selection is exactly one prepared batch. This is an extra rule to learn;
  - (c) as (a), and edit FTR-037 R-5's text. This lapses a Completed item's approval.
- **Recommendation:** (a). The 16 Nov wrong-release promotion argues for asking every time.

### A-P2 (a). Can a planned item integrate into its own open release without a DEF-019 reason?
- **Items:** DEF-077 Q1 (R-3). It also affects [DEF-019](/p/kanbanr/feature/DEF-019) R-5 (approved) and [DEF-078](/p/kanbanr/feature/DEF-078) (redraft on the same merge).
- **Options:**
  - A: no reason when the move merges into the item's own untagged release branch. A few lines of code. On this board, though, the item reads Completed before its release ships;
  - B: keep the reason and spell out `--override` in the fix text. Every patch costs a bypass and a ratification;
  - C: a separate integrate command. New scope.
- **Recommendation:** A. It narrows how DEF-019's approved rule applies, so it is the person's. If B is chosen, R-3 and T3 are dropped.

### A-P3 (a). When does a manual check open, and does core refuse it everywhere?
- **Items:** [DEF-076](/p/kanbanr/feature/DEF-076) Q1 and Q2. The item itself calls this "the person's judgement". It also affects FTR-038 (`opens_at`), FTR-057 and [FTR-039](/p/kanbanr/feature/FTR-039).
- **Options:**
  - stage:
    - (a) from the build stage on;
    - (b) only after Build. This deadlocks until FTR-039 ships;
    - (c) the integrate role. Most boards would get no rule;
  - surface:
    - (a) core refuses on every surface;
    - (b) the page hides only;
    - (c) a warning.
- **Recommendation:** stage (a), core refuses everywhere (a).

### A-P4 (a). Scope the designs add beyond the item's text (one decision per row; each defaults to its recommendation)

| Item | Addition | Cost | Recommendation |
|---|---|---|---|
| [FTR-048](/p/kanbanr/feature/FTR-048) Q1 | A Work → Items page, so every Overview number links somewhere | +0.5 d (T1, T8); can be split into its own item before FTR-048 | Add it (A) |
| FTR-048 Q6 | Redirect `/` to the only project's Overview when there is one project | 0.1 d. HomePage is also edited by FTR-040 (X8) | Yes, and only when one project on one board |
| [FTR-043](/p/kanbanr/feature/FTR-043) Q3 | The portfolio "Now" section in v0.8.0 | 3 h | Build it now (a); split it out if A-S1 cuts deeper |
| [DEF-082](/p/kanbanr/feature/DEF-082) scope note | Also fix the live dot, emoji read aloud and the unlabelled Board filter (R-6, T6) | 0.1 d | Keep them |
| [DEF-090](/p/kanbanr/feature/DEF-090) | Also fix the rejected sign-off/ratification panel in `Brief` that stays on screen | inside T3 | Keep it in DEF-090 |
| [DEF-078](/p/kanbanr/feature/DEF-078) Q3 | Redraft an untouched patch draft on merge and on prepare, not only warn | R-2, T4, T6 (~2 h) | Keep it |
| [DEF-095](/p/kanbanr/feature/DEF-095) Q4 | The panel also lists prepared promotion records for another stage | none extra | Keep it (the spec's "any open prepared record") |
| [DEF-087](/p/kanbanr/feature/DEF-087) Q2 and Q3 | MT-7 over a span (`since: "6.1"`), and a lint warning for `press` steps (R-4) | 1 line, plus a small lint | Keep both |
| [MNT-009](/p/kanbanr/feature/MNT-009) Q4 | A doctor warning for an ADR naming an unknown Zachman column | one line in T4 | Yes |

### B-50 (b). MNT-002's board-config switch (demoted from (a))
- **Items:** [MNT-002](/p/kanbanr/feature/MNT-002) review ("new risk").
- **Rule:** M6b, the board's release-prepare paths changing to `docs/guide/…`, runs only once a binary carrying M5 is installed, and after any pending v0.7.x patch is prepared.
- **Who acts:** the coordinator does this "with the person's knowledge", as the design already says. It is a sequencing rule with no option to choose.

---

## 4. Splits and deferrals

### A-S1 (a). The v0.8.0 cut line
- **Items:** all of SP-004. See effort.md.
- **Question:** what moves to v0.9.0? The sprint holds about 539 agent-hours, about 674 with coordination, against about 528 usable.
- **Recommendation:** move these to v0.9.0:
  - [FTR-049](/p/kanbanr/feature/FTR-049);
  - [FTR-056](/p/kanbanr/feature/FTR-056);
  - [FTR-006](/p/kanbanr/feature/FTR-006);
  - [FTR-035](/p/kanbanr/feature/FTR-035);
  - the FTR-039 pass (A-S2);
  - [MNT-001](/p/kanbanr/feature/MNT-001)'s board pass (T6, T7);
  - [SPK-004](/p/kanbanr/feature/SPK-004). It is superseded by [FTR-054](/p/kanbanr/feature/FTR-054), which runs both guides and confirms the v0.6.0 checks as one batch. Close it as superseded, or move it.

  The second tier, if wave 2 slips more than two days:
  - [FTR-030](/p/kanbanr/feature/FTR-030) with [FTR-040](/p/kanbanr/feature/FTR-040). The person put them in v0.8.0 on 16 Nov, so moving them needs the person explicitly;
  - FTR-043's portfolio section;
  - FTR-048's Items page, as its own item.
- **Cost of each deferral:** in effort.md.

### A-S2 (a). Split FTR-039's judgement pass into its own chore
- **Items:** FTR-039 Q3. It also affects MNT-001 (its board pass waits for the pass) and [DOC-010](/p/kanbanr/feature/DOC-010).
- **Options:**
  - (a) split. The rule ships (T1–T6, about 8 h); the pass (P0–Pn, about 17 h) becomes a chore whose census the person reads first;
  - (b) keep both, as the 15 Nov decision wrote it. About 25 h, and its last tasks cannot be named until P0.
- **Recommendation:** (a). This changes the person's 15 Nov decision, so it is theirs. With A-S1 the chore goes to v0.9.0.

### Routine splits (b)
- **B-14:** [FTR-045](/p/kanbanr/feature/FTR-045) Q3. File "drift loads the board once" as its own measured item, and keep FTR-045 background-only.
- **B-33:** FTR-040 Q2 and Q3. The README and docs-home links become a docs item after FTR-030 deploys. The privacy pass of both boards becomes a chore confirmed by the person before the ingress host is published.
- **B-40:** FTR-059 Q5. Keep it as one item, built in two lanes (T1–T3 + T8, and T4–T7).
- **B-43:** FTR-058. Split T8 (the monitor) only if wave 4 is late.
- **B-51:** FTR-033. Build in W1 (core and routes) and W2 (CLI, page, texts, docs), with P11 folded in. `profile save --from-url` goes to FTR-044.
- **B-53:** DEF-034 T7. File a small chore under FTR-037's harness, "press twice on one page", before T7. It serves the DEF-034, FTR-038 and FTR-049 walkthroughs.

---

## 5. ADRs to accept — (a)

Numbers are in adr-numbers.md. Each is accepted, rejected, or folded into its item's Design without an ADR.

| Id | Item | ADR (title) | Recommendation |
|---|---|---|---|
| A-ADR-1 | FTR-033 | A project's engineering baseline is board data, built from a practice profile and accepted by the person as a whole | Accept |
| A-ADR-2 | FTR-005 | What a project documents is a catalog by question and perspective; notations and sources follow it | Accept |
| A-ADR-3 | FTR-039 Q5 | A manual test is a judgement and never holds an item | Accept |
| A-ADR-4 | FTR-059 Q4 | kanbanr's rules never depend on being the only hook | Accept |
| A-ADR-5 | FTR-030 | A hosted site follows each board by fast-forward pulls in place | Accept |
| A-ADR-6 | FTR-040 Q6 | Amend [ADR-0007](/p/kanbanr/docs/file/decisions/0007-a-data-folder-is-the-sharing-boundary.md): one read-only server may present several folders side by side, never resolving across them | Amend, with no new ADR |
| (only if kept) | FTR-049 Q4 | A planning decision is the person's, recorded on the monitor; Claude carries it out | Accept with the item |
| (only if kept) | FTR-056 Q7 | A code names one item for ever | Accept with the item |
| (only if kept) | FTR-006 | Design at three levels; the system level is accepted once before the first build | Accept with the item |
| (only if kept) | FTR-035 | A decision taken in the conversation is the person's answer, carried by a one-time pass | Accept with the item |

Proposed and not recommended (b): DEF-092's marker ADR (B-20), DEF-077's implied-checks ADR (B-21), and FTR-045's cache ADR (B-13).

---

## 6. Definition corrections that lapse an approval — (a)

All of these can go to the person in one Review sitting, with the texts settled first ("settle texts before correcting"). Each is a re-approval of an approved item.

| Id | Item | Correction | Why |
|---|---|---|---|
| A-K1 | [FTR-006](/p/kanbanr/feature/FTR-006) | Undo the doubled rename in the What line and R-1/R-4/R-5 ("system_system_baseline_accepted", "catalog catalog baseline init"). Keep the approved test name `readiness::tests::system_system_baseline_accepted_gate` as it is | The definition's sentences are false. It can wait for v0.9.0 if FTR-006 moves |
| A-K2 | [MNT-002](/p/kanbanr/feature/MNT-002) | The count "127 in 40" becomes "135 in 45". R-2's test `contract::contract_matches_openapi` becomes `server::contract_matches_openapi`, the name the runner prints | False count; the test name would never capture |
| A-K3 | [MNT-001](/p/kanbanr/feature/MNT-001) | Split R-9's manual test into a `walkthrough:` test (the counts) and a short `manual:` test (judging the renames) | FTR-039's one-judgement rule |
| A-K4 | [MNT-007](/p/kanbanr/feature/MNT-007) | Drop R-4 and gap 4. They move to MNT-010 (the pipeline half) and FTR-058 (the capture half), which keep MNT-007's four test names. Renumber the todo ids (T1 = Design T0) | As designed, T3 builds a nextest reader that reads nothing (nextest 0.9.151 prints a counter). It also double-claims tests (X5, X6). Option B: leave MNT-007 as approved and make MNT-010 only the delta; MNT-010 then waits for MNT-007's second wave |
| A-K5 | [FTR-033](/p/kanbanr/feature/FTR-033) | Already agreed by the person: R-2's manual test becomes `walkthrough:` (Q16), and the new tests join R-1, R-3 and R-5 (Q17). Recommended: Where says "the Baseline page"; R-1 says "the detected option, or else the recommended one, first"; the Scope's "each accepted answer can add or remove catalog rows" moves to a follow-up item | Two manual tests; sentences at odds with the Design; scope no task builds |
| A-K6 | [FTR-016](/p/kanbanr/feature/FTR-016) | Where: fixtures at the repository root's `fixtures/contract/`, not `api/crates/kanbanr-core/fixtures/contract/` | False sentence |
| A-K7 | [DOC-010](/p/kanbanr/feature/DOC-010), via FTR-039 Q4 | R-2's "a manual check comes before docs-folded" becomes false. Replace its test with `test_guides.ProcessTests.every_sprint_guide_says_a_judgement_check_never_holds_an_item`, corrected at FTR-039's docs-folded | The sentence becomes false. Option (b), keeping the old name with a new body, breaks L-5 |
| (only if kept) | FTR-035 | Add `hooks::tests::status_warns_of_a_pre_tool_use_hook_on_ask_user_question_but_not_the_walkthroughs` under R-2, and confirm the `hooks status` wording for `kanbanr walkthrough answer` | Otherwise the Q19 warning has no test |
| (only if A-P1 = c) | FTR-037 | R-5: "one click" becomes "one action" | — |
| (only if FTR-049 Q1 = b) | FEAT-185 | Make "In release vX" a planning decision | — |

Routine (b), with no definition change: FEAT-184 R-2 stays as worded and its reading is recorded at DEF-078's docs-folded (B-26). FTR-035's and FTR-016's Where lines name `docs/guide`, which become true once MNT-002 lands first.

---

## 7. Routine decisions (b): take the recommendation

| Id | Items | Question | Recommendation (cost) |
|---|---|---|---|
| B-1 | DEF-081 Q1 | Brotli too? | gzip only; no new crate |
| B-2 | DEF-081 Q2 | How stale may a code-repository read be? | HEAD + a 30 s bucket (`CODE_BUCKET_SECS`) |
| B-3 | DEF-081 Q3 | Move Review/Releases off the whole-board fetch here? | No: FTR-038 and FTR-041 do it. If either slips, its swap joins that item's first task |
| B-4 | DEF-081 Q4 | Index size | NFR ≤ 120 KB raw / ≤ 25 KB gzip |
| B-5 | DEF-082 Q3 | Review's card headings | Through FTR-038/FTR-057's `AccordionRow`; the coordinator adds the rule to their definitions. DEF-082's walkthrough is green only after them |
| B-6 | DEF-082 Q4 | ISO tag | `Interaction capability` |
| B-7 | FTR-046 Q5 | Gallery route | `/ui`, unlinked, in every build (~3 KB) |
| B-8 | FTR-048 Q2 | What the badge counts | Only the person's decisions (R-2) |
| B-9 | FTR-048 Q3 | Where the Board moves | Overview at `/p/{p}`, Board at `/p/{p}/board` |
| B-10 | FTR-048 Q4, Q5, Q8, Q9 | Flow tiles, status note, bug vs defect, wording | Flow tiles have no link and an "Ask Claude" sentence; no status note or Trends; kinds as recorded; wording checked by the one manual test |
| B-11 | FTR-048 Q7, FTR-038 | Who builds `reviewgroups::summary` | FTR-038. Keys: A1's eight + `which-release`, `delegation`, `signoff-<name>`. GroupCount gains `action`, `ready`, `prepared` |
| B-12 | FTR-045 Q2 | Drift on a hosted monitor | "unavailable", said on the page; `--code-repo` noted on FTR-030 |
| B-13 | FTR-045 Q1 | Keep the last result across restarts? | In memory only; no ADR |
| B-14 | FTR-045 Q3, Q4 | Faster run; warming owner | Background only; file "drift loads the board once"; warming stays in FTR-045 |
| B-15 | DEF-071 Q1, Q2 | Which branches a promotion adopts; root cause | Only an exact-tip branch. Ask the katalogr session which binary its monitor ran (an information request) |
| B-16 | DEF-090 | A failed call; a second press | Hide the form, show "Try again"; drop the second press |
| B-17 | FTR-038 Q3, Q4, Q5; FTR-049 Q1 | Per-row actions; keys; the which-release action | ADR Reject, an unprepared manual check and Undo with a reason stay per row; keys go to N9; keep FEAT-185's direct plan for v0.8.0 |
| B-18 | FTR-041 Q2, Q3 | Plans read; filter scope | Plans for Current and open releases only; the filter covers open releases' tables |
| B-19 | FTR-043 Q2, Q4, risk | Window; milestone placement; history gaps | Fixed 4-week window (max 6); place a milestone by its releases' targets, else undated; finished items without transitions fall back to `created_at..updated_at` |
| B-20 | DEF-092 Q1, Q2 | ADR for the marker convention; fake blocks | A paragraph in `design/data-flow.md` linked from katalogr MNT-001; accept and document the fake-block risk |
| B-21 | DEF-077 Q2 | ADR for implied release checks | The drafted paragraph in `design/process-as-configuration.md` |
| B-22 | FTR-057 Q1, Q2 | "The next planned" release; several in flight | Lowest version with items; one "Holding v<V>" section each, newest first |
| B-23 | DEF-072 Q1, Q2 | Which paths are tests | A built-in folder/name rule now, an override later (constraint: "a project-specific override waits until a project needs one"); `check-*.mjs` count as shipped |
| B-24 | DEF-095 Q1, Q2 | Warn or refuse `prepare gate`; superseded or stale | Warn and record (constraint); `Stale` with a reason |
| B-25 | DEF-096 Q1, Q2 | Finished-item scope holds; auto-revoke | Ignore finished-item holds and name the scope; no auto-revoke (A) |
| B-26 | DEF-078 Q1, Q2 | Parent-line wording; FEAT-184 R-2 | "Patch of v0.6.0. Everything in [v0.6.0](v0.6.0.md) is included; this patch adds:" (b), as a literal in R-1's test; leave FEAT-184's text |
| B-27 | DEF-088 notes 1–2 | Other-version headings; silent repair on prepare | Leave both |
| B-28 | DEF-091, DEF-070 | Fast-forward limitation; how the test sets a path | Accept and document; set it through `ProjectConfig`'s kind path |
| B-29 | FTR-055 notes | `--batch` on gate and promotion | Allowed; no batch for `prepare text` |
| B-30 | DEF-070, -072, -075, -077, -088, -091, -096, -097 | Confirm the `violates:` ids | All named requirements exist: FTR-019/R-4, DEF-046/R-1, FEAT-180/R-4, FTR-021/R-1, DEF-019/R-5, DEF-044/R-1, DEF-033/R-2, DEF-051/R-1, DEF-060/R-1. Wording fit not re-read; the coordinator glances at each. DEF-097 is not in DLG-001: add it |
| B-31 | DEF-080 Q1–Q3 | Fail closed; the panel's wording; other helpers | Fail closed, with a one-line note on ADR-0004; the proposed "can't be checked: <reason>…" line; leave the other `Option` helpers |
| B-32 | DEF-079 Q1, Q2 | Exempt `/healthz`? violates | No: send `Host: localhost`; no `violates` |
| B-33 | FTR-040 Q1–Q4 | Live server or static; links; privacy; global reads | Live server; links and the privacy pass are their own items; `?board=` defaults to the first board |
| B-34 | DEF-086 Q1 | New test or extend DEF-084's | A new test (one item per test name) |
| B-35 | DEF-087 Q1 | MT-6's span | Ends at 3.3, `since: "2.1"` |
| B-36 | DEF-089 Q2, Q3 | Must `--rev` resolve; when to refuse | Accept as given and record it; refuse before the session starts |
| B-37 | DEF-093 Q1–Q3 | Budget; command name; "unchanged" | 8000 bytes (`KANBANR_SESSION_BUDGET`, floor 2000; the person may know the real limit); `kanbanr recover`; same sections, order and headings when it fits |
| B-38 | DEF-097 Q1 | A tracked `settings.local.json` | Keep the warning (no `--no-index`) |
| B-39 | FTR-054 Q1–Q3 | One batch across two runs; where its tests hang; MT-9/10 | `walkthrough prepare --batch <name> <run>…`; the tests go to DEF-089 as R-4 and to DEF-087 R-3 (both unapproved, so no lapse); keep MT-9/MT-10 |
| B-40 | FTR-059 Q1–Q3, Q5 | Wrapper rule; hook managers; condensed runs; split | A fixed wrapper list named in R-3; name both fixes with no per-manager code; notice whenever the run was condensed (R-10 reworded before approval); one item |
| B-41 | DOC-011 Q1, Q2 | Test-name form; with-claude.md | The full `test_guides.ProcessTests.…` form; file a defect for DOC-010's module-less names; leave `with-claude.md` out |
| B-42 | FTR-039 Q1, Q2, Q6, Q7 | Vocabulary; stored kind; confirmation route; pre-parts approvals | Constants in `judgement.rs`, no escape flag; keep `kind: manual`; the existing approval in FTR-038's Approve group; approvals without parts show no pill |
| B-43 | FTR-058 Q1, Q2, Q4, Q5 | Which tests a run file keeps; JUnit reader; noise; report view | Tracked tests only; a bounded hand-written reader (no crate); no threshold; leave the view to the Evidence pages |
| B-44 | MNT-009 Q1–Q3 | Stored tags; the ADR rewrite path; "Portability" | Leave the 8 stored tags (no lapse); `kanbanr doc add --file` once; Flexibility at the next redefinition |
| B-45 | MNT-010 Q2–Q5 | Pin nextest; terminate-after; retention; capture gap | Pin `0.9.151`; no terminate-after; never prune; `KANBANR_TEST_RUNNER=cargo` during the sprint |
| B-46 | FTR-004 review | Corrections | Read through `position::read_at`/`tree_at`; `picks::Picked`; `Sprint.extra`; `PositionUnavailable` (exit 6, HTTP 409). Apply the design update |
| B-47 | FTR-005 review | Corrections | T1 names the `views.rs` wiring and its test; `katalogr:structure`, not `katalogr:map` (also in FTR-006); T4 updates the two count tests; the ADR is named by title |
| B-48 | FTR-016 review | Corrections | Copy the 9-op contract from katalogr `int/contract` eaec943 and record the commit; 5 call sites of `print_diagram_warnings`; 4 `run_with` callers |
| B-49 | MNT-001 review | Corrections | `GitLocator` moves to kanbanr-core so the doctor route carries the warning; the dependency is named by capability ("capture reads nextest and integration-binary prefixes"); its 10 red tests with no revision go back to planned |
| B-50 | MNT-002 | Board-config switch timing | See §3 |
| B-51 | FTR-033 | Waves; URL import | W1/W2; `--from-url` goes to FTR-044 |
| B-52 | FTR-035 T1 (if kept) | The spike | Build the fixture from a recorded `toolUseResult` in a local transcript, with placeholders; confirm it in T9 |
| B-53 | DEF-034 review | Corrections | Find asserts with `rg '"Promote to'`; docs paths `docs/src` (or `docs/guide` after MNT-002); add `("POST", [.., "releases", _, "undo"]) => Verdict::Promote` to `origin::verdict_of_route`; T4 writes `web/src/components/AskFirst.tsx` for reuse; the harness chore (§4) |
| B-54 | FTR-005, FTR-006, FTR-030 | Their specs' older "Open questions" paragraphs (2, 4 and 8) | Settled by the 15/16 Nov approvals ("the Design follows each recommendation"); a "settled at approval" note at docs-folded |
| B-55 | FTR-049 Q2, Q3 (if kept) | Delegated planning; the person in a terminal | Out of scope; allowed |
| B-56 | FTR-056 Q3, Q4, Q6 (if kept) | Numbering; may Claude recode; split | Continue each prefix's counter; never Claude; split T7/T8 if tight |
