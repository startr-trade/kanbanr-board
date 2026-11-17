# v0.8.0 sitting: the person's walkthrough

The judgement checks [v0.8.0](/p/kanbanr/releases) still needs from the person, one per item, in the order that needs the fewest switches. Each check is recorded on the Review page: open **Manual tests**, find the item, press **Passed** or **Failed**, and add a note when something reads wrong. A failed check is a finding, not a blocker on the others: carry on and Claude files it.

Monitors (the sprint build, restarted 17 Nov 2026):

| Board | Address |
|---|---|
| kanbanr (this board) | http://127.0.0.1:8083 |
| scratch board for Part B | http://127.0.0.1:8090 |
| two-board site (FTR-040) | http://127.0.0.1:8091 |

## Part A: this board, reading only (about 16 checks)

Open each page cold (a new tab, nothing loaded before) and judge it before reading anything else.

| # | Item | Open | Judge |
|---|---|---|---|
| A1 | [FTR-048](/p/kanbanr/feature/FTR-048) | `/p/kanbanr` (Overview) | It tells you what needs you and where the work stands; every tile opens the list it counts |
| A2 | [FTR-078](/p/kanbanr/feature/FTR-078) | `/p/kanbanr/board` | From the lanes and cards alone you can say where the work stands |
| A3 | [DEF-106](/p/kanbanr/feature/DEF-106) | `/p/kanbanr/review` | The decision groups appear at once and the counts fill in afterwards; the page never goes blank |
| A4 | [FTR-043](/p/kanbanr/feature/FTR-043) | `/p/kanbanr/plan`, Current tab | What is happening now reads at a glance |
| A5 | [FTR-076](/p/kanbanr/feature/FTR-076) | `/p/kanbanr/charter` | It reads as encouragement, not as a form |
| A6 | [FTR-041](/p/kanbanr/feature/FTR-041) | `/p/kanbanr/releases`, open v0.8.0 | Its next step, its stage and its items read at a glance, without wrapping |
| A7 | [FTR-004](/p/kanbanr/feature/FTR-004) | any doc under `/p/kanbanr/docs`, then pick an earlier position (a release or an item) | The banner's wording tells you, without explanation, which version you are reading and how to return to the current one |
| A8 | [FTR-046](/p/kanbanr/feature/FTR-046), [DEF-082](/p/kanbanr/feature/DEF-082) | `/ui` (the gallery), in light and then dark | It reads as one system in both themes, each component clear at a glance; the corrected colours and sizes read as intended |
| A9 | [FTR-047](/p/kanbanr/feature/FTR-047) | any page; then the browser's device toolbar at 390 px wide | The six areas and their pages are where you expect them; at 390 px the nav folds behind one ≡ control and the Needs-you badge and theme toggle stay in view |
| A10 | [MNT-001](/p/kanbanr/feature/MNT-001) | the item | The renames and the pre-method decision recorded there are right |
| A11 | [DEF-075](/p/kanbanr/feature/DEF-075) | the skill's `docs_updated` row and the definition template (`kanbanr feature define --template`) | A reader knows to ask before the move, and where the answer goes |
| A12 | [FTR-040](/p/kanbanr/feature/FTR-040) | http://127.0.0.1:8091 (kanbanr and katalogr boards together) | Without help you can tell which board each project comes from, and how recent each board is |

## Part B: the scratch board (about 8 checks)

The scratch board at http://127.0.0.1:8090 is staged by Claude with what these checks need: three items waiting for approval, two ratifications prepared as one batch, an approval lapsed by a test-only edit, and a doc with a katalogr query block. Your decisions there touch nothing on this board.

| # | Item | Do | Judge |
|---|---|---|---|
| B1 | [FTR-038](/p/kanbanr/feature/FTR-038) | Review page | It opens on the largest group, a row opens to its evidence, three items are approved with one action, and no item is read twice |
| B2 | [DEF-111](/p/kanbanr/feature/DEF-111) | Review → Approve group | The tests-only rows are plain by their pill, and "Select tests only (N)" picks exactly them |
| B3 | [FTR-055](/p/kanbanr/feature/FTR-055) | Review page | The two ratifications read as one batch, the page asks first, and one confirmation ratifies both |
| B4 | [FTR-016](/p/kanbanr/feature/FTR-016) | the staged doc | The structure block reads as one figure: diagram, position, exact or not, source |

Then, in a **new** Claude Code session (so it loads the sprint build's skill and hooks) in the scratch project folder Claude names, say *start using kanbanr for this project*:

| # | Item | Judge |
|---|---|---|
| B5 | [FTR-033](/p/kanbanr/feature/FTR-033) | Setup asks the open setup areas once, and its plan shows where each answer is recorded |
| B6 | [FTR-005](/p/kanbanr/feature/FTR-005) | The Catalog page reads as the list of what this project must document, not a form; setup asked the project facts once; the plan drafts a source for each applying row, gaps first |
| B7 | [FTR-006](/p/kanbanr/feature/FTR-006) | The Review page's acceptance card tells you what accepting the system baseline commits you to; the first build waits until you accept, then proceeds |
| B8 | [FTR-035](/p/kanbanr/feature/FTR-035) | Switch the project to conversation mode, approve an item in Claude's question: the question was clear and the approval shows on the item with no monitor click |
| B9 | [FTR-049](/p/kanbanr/feature/FTR-049) | A planning decision made on the Plan page reads as pending, then as landed once Claude carries it out; a declined one says why. Would you recommend planning this way? |

## Part C: needs you outside the monitor

| # | Item | What |
|---|---|---|
| C1 | [MNT-011](/p/kanbanr/feature/MNT-011) | After Claude prepares them: in one grouped approval, each reclassified test is proven by the test that replaces or covers it |
| C2 | [MNT-012](/p/kanbanr/feature/MNT-012) | Give Claude your pattern file of names that must never appear; Claude runs the privacy pass and you judge its hit list and summary |
| C3 | [FTR-030](/p/kanbanr/feature/FTR-030) | Follow "Hosting a read-only monitor" for your site on your own cluster and read its boards through your ingress |

## After the sitting

ADR accepts (0026, 0027, 0033; 0032 stays proposed), the docs-folded sign-offs once Claude's text pass is done, push main, and the cut.
