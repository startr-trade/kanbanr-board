# The Review page groups waiting decisions by the decision, and the person selects within one group

**Why.** The person, 15 Nov 2026, on whether the Review page lets them tick several pending items and confirm them in one action: "A UI to fix current problem is not a solution. There has to be a design sense to it."

Today the page lists waiting items one by one, each with its own buttons. [FTR-037](/p/kanbanr/feature/FTR-037) added "Confirm all N" for a batch Claude prepared, but that is Claude's grouping, not the person's choice. With a backlog (eight katalogr ratifications from [DEF-064](/p/kanbanr/feature/DEF-064)'s case alone), clearing them takes many separate clicks.

**The design the person set out (15 Nov 2026).**
- **Group by decision.** Waiting items are grouped by the decision they need: approve, ratify, sign off docs-folded, sign off design-review, sign off a release gate, and any other button-based action. A group is defined by its action, not by the batch Claude prepared and not by item.
- **Groups as tabs or accordions.** Each decision group is a tab or an accordion section.
- **Select inside one group only.** Select and select-all work only within a group, so one confirmation applies one decision to the items the person chose. No selection mixes decisions.

**Bearing on other items (to settle in the design).**
- [FTR-037](/p/kanbanr/feature/FTR-037)'s batch bar ("Confirm all N" / "Reject all N" over a batch Claude composed) gives way to, or sits inside, the per-group selection. A batch's records land in their decision groups, pre-selected at most.
- [DEF-064](/p/kanbanr/feature/DEF-064)'s ratify (one ratification closes every override waiting on that item) is the ratify group's action.
- Each selected item still gets its own verdict record, stamped as the page's (origin monitor, [ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md)), at its own revision. One press, one commit.
- [DEF-034](/p/kanbanr/feature/DEF-034)'s ask-first confirmation applies to the group's action.

**Planned:** v0.8.0 (SP-004), designed in the next design sitting. Filed at the person's request, relayed from the katalogr session.

**Design suggestions the person asked for (16 Nov 2026).** The person, on [FTR-041](/p/kanbanr/feature/FTR-041)'s suggestions for the Releases page: "I like your suggestions upgrade the review page design as well to make it better appropriately." For the design stage, keeping the person's three rules (group by decision, tabs or accordions, select within one group only):
- **Groups:**
  - Approve; Ratify; Design-review; Docs-folded; Release sign-off;
  - Manual checks: judgement tests only, after [FTR-039](/p/kanbanr/feature/FTR-039);
  - Delegated decisions to review: Keep or Undo;
  - Prepared records, each landing in its decision's group;
  - Proposed ADRs: Accept or Reject.
- **Tabs carry counts**, e.g. "Approve 3 · Docs-folded 7 · Manual 2". The page opens on the largest group that is not empty, or on a group passed in the URL. An empty group is hidden.
- **Each row is one item:**
  - the code (linked), the title at full width, and what is being decided;
  - the evidence, inline: a prepared record's fields and sources, a definition's diff since the last approval, or the texts that were settled;
  - a one-line "what this click records".

  The row opens, accordion-style, to show the full evidence. It never needs another page.
- **Selection:**
  - a checkbox per row, and select-all in the group's header;
  - the group's one button names the action and the count ("Approve 5");
  - the button asks first, naming the selected items ([DEF-034](/p/kanbanr/feature/DEF-034) R-3's pattern);
  - each item still gets its own verdict record, at its own revision, stamped as the page's.

  A batch Claude prepared ([FTR-037](/p/kanbanr/feature/FTR-037)) arrives selected in its group. The person can untick any of it, so the selection is always the person's.
- **A row that cannot be decided** is shown disabled, with one sentence on what is missing and who provides it ([DEF-064](/p/kanbanr/feature/DEF-064) R-3). It cannot be selected.
- **Stale or lapsed** rows carry a pill ("spec changed since sign-off", "approval lapsed") with the diff one click away. [DEF-072](/p/kanbanr/feature/DEF-072) keeps test-only changes from producing these at all.
- **A filter box** searches the group by code or title. Rows can be sorted by age, release or sprint, and each row shows its release and sprint chips.
- **The tab and the open rows are in the URL** (`?group=docs-folded#DEF-066`), so Claude can hand the person a link to exactly the decision it is asking for.
- **Narrow screens:** the evidence column moves into the opened row.
- **Shared components** with FTR-041's Releases page: tabs with counts, accordion rows, a sortable table and a filter.

**Load only what is shown (the person, 16 Nov 2026):** "The pages are slow because it loads everything. The redesign must load just enough data (current, planned and past?)" This applies to all four redesigned pages ([FTR-038](/p/kanbanr/feature/FTR-038), [FTR-041](/p/kanbanr/feature/FTR-041), [FTR-042](/p/kanbanr/feature/FTR-042), [FTR-043](/p/kanbanr/feature/FTR-043)).
- **Counts first.** The page opens on one small read, `GET /projects/{p}/review/outline`, which names every group the process can have, in the page's order; the tabs are drawn from it at once, and the counts then fill in from the summary read (`GET …/review/summary`), with what needs the person. The default tab comes from the counts.
- **One tab at a time.** Each route takes the tab it serves (`?scope=current|planned|past`, or a review group) and returns only that slice.
- **Bodies on demand.** An accordion's body (its item table, notes, CI panel, release plan or diagram detail) is fetched only when it is opened, and is cached until the board changes.
- **Live updates by slice.** A live update re-reads only the open slices, not the whole board.
- **A budget per read**, measured on this board: the summary read under 50 ms, and a tab's slice under 150 ms. The page's first draw should show something useful within 300 ms.

This scopes the reads to what is on screen. It is not pagination, and the charter's "no query engine for tens of thousands of items" still holds.

## Design

**Decisions (16 Nov 2026).** The person took the recommended look and accepted every recommendation:
- Decided (16 Nov 2026, the person): **every group action asks first, a prepared batch included.** The first press turns the group header into the question naming the selected items; the second press records. A selection that is exactly one prepared batch still reads "Confirm all N" and still goes through FTR-037's batch route in one commit, after the same question. [FTR-037](/p/kanbanr/feature/FTR-037) R-5's "the whole batch with one click" is read as "one action, nothing typed", and its approved text is not edited. Why: on 16 Nov the wrong release was promoted by one press, which argues for asking every time (decisions.md A-P1, option (a)). Recorded in R-3 and R-5.
- Decided (16 Nov 2026, the person): **rows are single-line, 36 px, with properties as pills; the group's action bar is sticky at the top of the open group** (A-L3 rows (a), A-L5 action bar (a)). Why: the audit measured Review at 17,200 px, and single-line rows are what cut it; a bar at the group's top stays beside the selection it acts on. Recorded as R-9.
- Decided (16 Nov 2026, the person): **each row's header is a heading** (FTR-046's `AccordionRow`), which delivers [DEF-082](/p/kanbanr/feature/DEF-082)'s card headings on this page (B-5). Recorded as R-10.
- Decided (16 Nov 2026, the person): **actions that need a reason or the person's own observation stay in the opened row**: ADR Reject (a reason per ADR), Passed/Failed on a manual check with nothing prepared, and Undo with a reason. The group button takes only actions that need nothing typed; the delegated group gets a second group button, "Undo N", with no reason (B-17). Recorded as R-11.
- Decided (16 Nov 2026, the person): **Review's keyboard keys** (`j`/`k`, `x`, `a`, Enter) are left to the palette-and-keys item (N9), not built here (B-17).
- Decided (16 Nov 2026, the person): **the `which-release` group keeps [FEAT-185](/p/kanbanr/feature/FEAT-185)'s direct plan** for v0.8.0; [FTR-049](/p/kanbanr/feature/FTR-049) does not turn it into a planning decision (B-17, FTR-049 Q1 (a)).
- Decided (16 Nov 2026, the person): **this item owns `reviewgroups::summary`.** The keys are A1's eight (`approve`, `ratify`, `design-review`, `docs-folded`, `release-signoff`, `manual`, `delegated`, `adr`) plus `which-release`, `delegation` and `signoff-<name>`; `GroupCount` gains `action`, `ready` and `prepared` (B-11, conflicts.md X19). [FTR-048](/p/kanbanr/feature/FTR-048) maps every group generically.

**Cross-item rules (conflicts.md).**
- **X4, the page order.** `ReviewPage.tsx` is edited in this order: DEF-090 → DEF-076 → DEF-080 T5 → DEF-089 T5 → FTR-038 (T5, T6 move the code into `pages/review/*`) → FTR-057 T3; then [FTR-035](/p/kanbanr/feature/FTR-035), [FTR-006](/p/kanbanr/feature/FTR-006) and [FTR-056](/p/kanbanr/feature/FTR-056). A small edit that misses T6's move targets the moved component (`review/GroupView.tsx` or `PreparedPanel.tsx`). FTR-006 and FTR-056 add their cards as groups through `reviewgroups` (keys `system-baseline` and `recode`), each appending its key to `group_keys` and the group order after `adr`; neither adds a page-level panel.
- **X5, test names.** FTR-037's `web::check_review_page_offers_one_click_for_a_batch` stays FTR-037's: T7 keeps printing it from `check-review-batch.mjs`, asserting "one action, nothing typed" (the batch posts `confirmPreparedBatch` once). This item's own batch test is `web::check_review_batch_selection_confirms_the_batch_after_asking` (R-5), and its ask-first test is `web::check_review_group_action_asks_first_naming_the_items` (R-3).
- **The whole-board fetch.** [DEF-081](/p/kanbanr/feature/DEF-081) leaves `ReviewPage.tsx` on `getProject` for this item to remove (B-3); T5 removes it and its exempt entry in `check-whole-board.mjs`.
- **X14, `origin.rs`.** Order DEF-034 T6 (no new variant) → FTR-038 T3 (`GroupDecision`) → FTR-033 P4 (`AcceptBaseline`) → the other items' variants. T3 adds one variant ("+1") and its tests assert through `Verdict::ALL.len()`, never a fixed count. `GroupDecision` is refused to Claude in every mode, and each op it expands into is judged by `judge` as the person, so it can carry only verdicts the person-only rules allow; in particular it never carries FTR-033's baseline acceptance under a delegation.
- **DEF-034's ask-first component.** DEF-034 T4 writes `web/src/components/AskFirst.tsx` (`{label, ask, onConfirm, disabled}`); T5 here uses it rather than its own state (decisions.md B-53).
- **FTR-039.** FTR-039 T4 (`tests_only` on the review entry) lands before T5 here. A judgement-test approval is confirmed through the existing approval in this item's Approve group, and an approval without parts shows no pill (B-42).

**What exists.**
- **The page.** `web/src/pages/ReviewPage.tsx` (1,564 lines) makes six reads on every live tick: `getPendingReviews` (`GET /projects/{p}/review`, `review::pending`, `review.rs:276`), `getPrepared`, `getAdrs`, `getDecisions`, `getManualTests` (`manual::waiting`, `manual.rs:180`) and `getMeta`. It renders five unrelated sections one after another:
  - `DecisionsHere`: mode, proposed and granted delegations, delegated decisions to keep or undo;
  - one `Brief` per `ReviewEntry`, each `<details>` with its own buttons;
  - one `BatchBar` per prepared batch (FTR-037, `batches()` in `web/src/prepared.ts`);
  - `ManualChecks`;
  - `DecisionBrief` per proposed ADR.
- **Which verdict an item waits for** follows from `ReviewEntry.approval` (`ApprovalKind`, `review.rs:13`):
  - `missing`, `lapsed` and `added` → approve;
  - `unratified` → ratify;
  - `signoff` → the sign-offs in `signoffs_needed`;
  - `spec_changed` → signing again;
  - `release` → which release (FEAT-185). The `release_choices` question can also sit beside any other approval kind.
- **Writes.**
  - Each button posts one route: `POST …/approve`, `…/ratify`, `…/signoff/{name}`, `…/prepared/{id}/confirm`, `…/adrs/{id}/accept`, `…/decisions/reviews`, `…/decisions/delegations/{id}/grant`, `…/releases/{v}/plan`.
  - Each route commits once.
  - The one multi-verdict write is `write::confirm_batch` (`write.rs:471`). It guards with `origin::verdict_refusal`, expands every open record with `prepared::expand` before writing anything, then dispatches each verdict through `judge` and `dispatch::dispatch_in`, with one activity entry and one `git::commit_local`.
- **Blocked Approve or Ratify.** `diagramCheck.ts`'s `approveBlocker` and `blockedSentence` (DEF-064 R-3) give the sentence. The diagram check is pele's parse in the browser (`useDiagramCheck`, `ReviewPage.tsx:949`).

**Where.**
- **Core.**
  - `api/crates/kanbanr-core/src/reviewgroups.rs` (new), `lib.rs` (`pub mod reviewgroups;`).
  - `review.rs`: `pub fn entry` is split out of `pending`; `ReviewEntry` gains three fields.
  - `write.rs`: `apply_verdict_ops`, extracted from `confirm_batch`, and `decide_group`.
  - `origin.rs`: `Verdict::GroupDecision`, the route mapping.
  - `dispatch.rs`: three read routes.
  - `openapi.rs` (`PUBLIC`).
- **Server.**
  - `api/crates/kanbanr-server/src/background.rs`: `warm_routes` gains `/projects/{p}/review/summary`.
  - `api/crates/kanbanr-server/tests/review_groups.rs` (new).
- **Web.**
  - `web/src/reviewGroups.ts` (new, pure).
  - `web/src/pages/ReviewPage.tsx` (rewritten as the shell).
  - `web/src/pages/review/GroupView.tsx`, `ReviewRow.tsx`, `EntryEvidence.tsx` (the body of today's `Brief`), `AdrEvidence.tsx` (today's `DecisionBrief` body), `DelegationEvidence.tsx`, `DecisionsHere.tsx` (moved), `ManualEvidence.tsx` (today's `ManualCheck` body) — all new.
  - `web/src/data/urls.ts`, `web/src/api.ts`, `web/src/types.ts`.
  - `web/scripts/check-review-groups.mjs` (new), `web/scripts/check-review-batch.mjs` (updated), `web/package.json`, `.github/workflows/ci.yml`, `scripts/ci_local.py`.
- **Docs.** `docs/guide/reference/openapi.json` (regenerated), `docs/guide/reference/http-api.md`, `docs/guide/using/the-monitor.md`, `skill/kanbanr/SKILL.md`, `CHANGELOG.md`.

No new crate. No new npm dependency: the UI kit and data layer are A1's.

**Schema.**
- **No board-file change.** Every group decision writes the verdict records the single routes write today.
- **`ReviewEntry` gains three fields.** All are additive: `#[serde(default, skip_serializing_if = "String::is_empty")]`, and documented in openapi.json.
  - `release` is the item's release;
  - `sprint` is its sprint;
  - `changed_at` is the item's `updated_at`.
- **Compatibility.** An older monitor ignores them. `GET /projects/{p}/review` is unchanged apart from those fields, so `kanbanr review` and older pages keep working.

**Public signatures.**
- `reviewgroups.rs`:
  - `pub struct GroupCount { pub key: String, pub label: String, pub count: usize, pub action: String, pub ready: usize, pub prepared: usize }`:
    - `count` is the rows in the group;
    - `ready` is the rows that can be decided now;
    - `prepared` is the rows with an open prepared record;
    - `action` is the button's verb ("Approve", "Ratify", "Sign off", "Plan into", "Confirm", "Grant", "Keep", "Accept").
  - `pub fn summary(store: &Store, p: &str, repo: Option<&Path>) -> Result<Vec<GroupCount>>` — every non-empty group, in the fixed order below. This is the signature A1 section 6 asked for, plus the three fields.
  - `pub struct ReviewRow { pub key: String, pub code: String, pub title: String, pub what: String, pub records: String, pub release: String, pub sprint: String, pub changed_at: String, pub blocked: String, pub pills: Vec<String>, pub prepared: String, pub batch: String, pub rev: String, pub spec_rev: String, pub signoff: String, pub requirement: String, pub test: String }`:
    - `blocked` is empty when the row can be decided; else it holds one sentence;
    - `prepared` is the open record's id;
    - `batch` is its batch;
    - `rev`, `spec_rev`, `signoff`, `requirement` and `test` are what the group decision sends back.
  - `pub struct GroupSlice { pub key: String, pub label: String, pub action: String, pub rows: Vec<ReviewRow>, pub choices: Vec<String> }`. `choices` holds the planned releases, for `which-release` only.
  - `pub fn slice(store: &Store, p: &str, key: &str, repo: Option<&Path>) -> Result<GroupSlice>` — one group's rows, default order:
    1. rows of the release in flight first (a release with a stage, not shipped or superseded);
    2. then planned releases by `releases::version_key` ascending;
    3. then no release;
    4. then by code.

    An unknown key is `CoreError::NotFound`.
  - `pub struct RowEvidence { pub entry: Option<ReviewEntry>, pub manual: Option<ManualWaiting>, pub adr: Option<Adr>, pub delegated: Option<DelegatedDecision>, pub delegation: Option<DelegationView>, pub prepared: Option<PreparedView> }`.
  - `pub fn evidence(store: &Store, p: &str, key: &str, row: &str, repo: Option<&Path>) -> Result<RowEvidence>` — one row's full evidence. For an item row it calls `review::entry`, never `pending`.
  - `pub struct GroupDecision { pub group: String, pub action: String, pub by: String, pub target: String, pub reason: String, pub items: Vec<DecisionItem> }`:
    - `action` is the group's action, or `undo` for the delegated group's second button, or `reject` to turn down selected prepared records;
    - `target` is the release, for `which-release`.
  - `pub struct DecisionItem { pub key: String, pub code: String, pub rev: String, pub spec_rev: String, pub signoff: String, pub requirement: String, pub test: String, pub prepared: String }`.
  - `pub struct VerdictOp { pub key: String, pub method: String, pub path: String, pub body: Value, pub resolution: Option<prepared::Resolution> }`.
  - `pub fn ops(store: &Store, p: &str, d: &GroupDecision, origin: Origin) -> Result<Vec<VerdictOp>>` — each item becomes its own route. With `prepared` set, it is `prepared::expand(store, p, &item.prepared, body, origin)`, so the record resolves. Otherwise it is the single route the page posts today, with `{by, rev, spec_rev}` as those routes take them. It refuses with `CoreError::Unsupported` when:
    - `items` is empty;
    - an item is not in group `d.group` at this revision (it says which, so the page can re-read);
    - two ops map to different `origin::verdict_of_route` verdicts. A prepared expansion counts as the verdict it expands into.
  - `pub fn decide_route(method: &str, path: &str) -> Option<String>` — `Some(project)` for `POST /projects/{p}/review/decide`.
- `review.rs`: `pub fn entry(store: &Store, p: &str, code: &str, repo: Option<&Path>) -> Result<Option<ReviewEntry>>`. This is the body of `pending`'s `filter_map`, moved into `fn entry_for(project, charter, ctx, gates, release_choices, f)`, which `pending` and `entry` both call. Behaviour is unchanged, and the existing `review::tests` prove it.
- `write.rs`:
  - `fn apply_verdict_ops(store, data_dir, policy, project, path, ops: Vec<VerdictOp>, repo, sender, scope, origin, message: String) -> Result<Applied, WriteError>` — `confirm_batch`'s loop from `let mut results` to the commit, unchanged. `confirm_batch` becomes "build ops from `open_in_batch`, then `apply_verdict_ops`".
  - `fn decide_group(...)` — guard `origin::verdict_refusal(Verdict::GroupDecision, Taker::of_origin(origin), &DecisionContext::monitor_mode())`, then `reviewgroups::ops`, then `apply_verdict_ops` with message `decide <group>: <action> (<done> of <n>)`.
  - `run`/`apply_as` route to it before dispatch, as `prepared::batch_route` routes to `confirm_batch` (`write.rs:277`).
- `origin.rs`:
  - `Verdict::GroupDecision` is added to `ALL` (one more than before; tests use `ALL.len()`).
  - `verdict_of_route` maps `("POST", ["projects", _, "review", "decide"]) => Verdict::GroupDecision`.
  - `is_verdict_route` is true for it.
  - `verdict_refusal` refuses it to `Taker::Claude` in every mode. Each expanded op is still judged by `judge`, so a delegation never covers a group decision as a whole.
- `dispatch.rs`, read routes, each a plain core route so DEF-081's memo applies:
  - `GET /projects/{p}/review/summary` → `ser(&reviewgroups::summary(store, p, repo)?)`;
  - `GET /projects/{p}/review/groups/{key}` → `ser(&reviewgroups::slice(store, p, &percent_decode(key), repo)?)`;
  - `GET /projects/{p}/review/groups/{key}/rows/{row}` → `ser(&reviewgroups::evidence(..)?)`.
  - `POST /projects/{p}/review/decide` without the write path answers `CoreError::Unsupported("a group decision is taken through the write path, which records each verdict as the person")`, as the prepared-batch route does.
- Web, `reviewGroups.ts` (pure):
  - `export function groupTabs(groups: GroupCount[]): TabDef[]` — label `"${label} ${count}"`; a group with `count === 0` is `hidden`.
  - `export function defaultGroup(groups: GroupCount[], requested: string | null): string` — `pickTab(groupTabs(groups), requested)`.
  - `export interface Selection { group: string; keys: Set<string> }`.
  - `export function select(sel: Selection, group: string, key: string, on: boolean, rows: ReviewRow[]): Selection` — returns `sel` unchanged when `group !== sel.group` or the row is blocked. Opening another group starts an empty selection.
  - `export function selectAll(sel: Selection, rows: ReviewRow[], on: boolean): Selection` — every row with `blocked === ""` and no pending diagram check.
  - `export function preselected(slice: GroupSlice): Selection` — the rows with `prepared !== ""` and no block.
  - `export function actionLabel(slice: GroupSlice, sel: Selection): string`:
    - `"Approve 5"`, `"Sign off docs-folded 3"`, `"Plan 2 into v0.8.0"`;
    - `"Confirm all N"` when the selection is exactly every open record of one batch, and nothing else is selected.
  - `export function askText(slice, sel, rows): string` — `"Approve FTR-041, FTR-043 and DEF-071?"`. With more than 6 items it names the first 5 and "and N more".
  - `export function decisionBody(slice, sel, rows, by, target): GroupDecision`.
  - `export function batchOf(slice, sel): string | null` — the batch name when the selection is exactly one batch, which the page posts to the existing batch route (`api.confirmPreparedBatch`) to keep FTR-037 R-5's one batch commit.
- `api.ts`:
  - `getReviewSummary(p)`, `getReviewGroup(p, key)`, `getReviewRow(p, key, row)`, `decideGroup(p, body)` (POST `/review/decide`);
  - `urls.reviewSummary(p)`, `urls.reviewGroup(p, key)`, `urls.reviewRow(p, key, row)` in `data/urls.ts`.

**Data formats and algorithms.**

The group of a waiting decision is decided by `reviewgroups::group_keys(entry: &ReviewEntry) -> Vec<String>` (private, unit-tested). An item can sit in two groups (an approval and a which-release question). That is two decisions, and it is shown in both.

| Source | Group key | Label | Row `what` | Row `records` |
|---|---|---|---|---|
| `approval` ∈ {missing, lapsed, added} | `approve` | Approve | "never approved" / "approval lapsed" / "added since approval" | "Records your approval of the definition as shown (rev `abc1234`)" |
| `approval == unratified` | `ratify` | Ratify | "<status> without agreement: N override(s)" | "Records a ratification; it closes the N override(s) Claude made" |
| `approval ∈ {signoff, spec_changed}`, for each name in `signoffs_needed` (and the spec-changed name) | the name (`design-review`, `docs-folded`), `release-signoff` for `release`, `signoff-<name>` for any other | Sign off <name> | "waiting on <name>" / "spec changed since sign-off" | "Records the <name> sign-off, pinned to the definition and spec as shown" |
| `release_choices` is `Some` | `which-release` | Which release | "ready for release: which one?" | "Plans it into <v> (`kanbanr release plan`)" |
| `manual::waiting` rows | `manual` | Manual checks | "<R-n>: <test>" | "Records the prepared result as you" |
| `decisions.delegations` with state proposed | `delegation` | Delegations | "<verdicts> for <scope> until <date>" | "Grants <DLG-n>: Claude may take these verdicts" |
| `decisions.to_review` | `delegated` | Delegated decisions | "<verdict> under <DLG-n> on <date>" | "Keep: it stands. Undo: it is withdrawn" |
| proposed ADRs (`adr::list`, status proposed) | `adr` | Proposed ADRs | "proposed <date>" | "Records <ADR-n> as accepted" |

Fixed order of groups, as built: `system-baseline` first (shown while the baseline awaits its first acceptance), then approve, ratify, the sign-off groups in the order the process names them (`config.effective_gates()` order), which-release, manual, delegation, delegated, adr, and `recode` last.

`blocked`, one sentence, always naming who provides what is missing:
- **docs-folded with texts left** (`docsFoldedOffer` today): "Claude settles N text(s) first: ask Claude to check them." This rule moves to core as `review::docs_folded_left(entry) -> usize`, the twin of `textsToCheck.ts`.
- **ratify with no prepared ratification**, where DEF-064's rule requires one: DEF-064's sentence.
- **manual with no prepared record:** "Do the check, then press Passed or Failed in the row." The row keeps its own Passed/Failed and is not selectable for Confirm. In the "Shipped without a judgement" section its checkbox selects it for Retire only ([DEF-113](/p/kanbanr/feature/DEF-113)). A manual check is the person's own observation, so only a prepared result is taken in bulk.
- **manual not due** ([DEF-076](/p/kanbanr/feature/DEF-076)): its sentence. These rows are not counted.
- **adr with unanswered sections:** "Answer <sections> first: ask Claude to fill them."
- **a conversation-mode project:** every item group is blocked with "Decisions are taken in the conversation in this project".

The diagram check stays in the browser:
- For the approve and ratify groups, the page runs `useDiagramCheck` for each row of the open group.
- A row is selectable only once its check has finished clean. Until then the checkbox is disabled with "checking diagrams…".

Pills:
- "approval lapsed" (lapsed); "spec changed since sign-off" (spec_changed); "added since approval" (added);
- "finished" when `entry.finished`;
- "prepared" when there is a record;
- "batch <name>" when it is in one.

URL:
- `?group=<key>` uses `Tabs` with `param: "group"`.
- The open rows are `useOpenRows()`'s hash list (`#DEF-066` or `#DEF-066,FTR-041`).
- The filter and sort use `DataTable`'s `stateKey: "r"` (`?r.q=`, `?r.sort=`, `?r.dir=`).
- The selection is not in the URL: a link never carries a pending decision.

A group decision, on the second press:
1. The page sends `{group, action, by: who, target, items}`. Each item carries the `rev`/`spec_rev` the slice showed.
2. `ops` re-reads the group at the current revision. An item no longer in it is refused by name ("FTR-041 is no longer waiting for approval; the page re-reads"), and nothing is written.
3. `apply_verdict_ops` dispatches each op. A verdict the board refuses (a lapsed rev, a duplicate) is reported in that item's `error`, and the rest still go through, exactly as `confirm_batch` does today.
4. The answer is `{group, action, results: [{key, made?, error?}]}`.
5. The page shows one outcome line per item under the group header ("approved 4 of 5; FTR-043: the definition changed since you read it") and re-reads the summary and the open slice.

**Concurrency and failure handling.**
- **Under the write lock.** One request is one lock, one commit, as `confirm_batch` is. Two presses in two tabs are serialised by the lock. The second finds its items no longer waiting and is refused whole.
- **Pinned revisions.** Each verdict is pinned to the `rev`/`spec_rev` the person saw. A definition edited between read and press is refused for that item alone (FEAT-159's rule).
- **The page during a call.** The button is disabled from the first press until the answer arrives ([DEF-090](/p/kanbanr/feature/DEF-090)'s `guardInFlight`). A live update during the call re-reads, but the selection is kept, minus keys no longer in the slice.
- **A slice that cannot be read** shows `ErrorState` with a retry. It never shows as empty.

**Configuration.** None. Group order follows the process's gates. The budgets are the person's (16 Nov): 50 ms for the summary and 150 ms for a slice.

**Dependencies, security, performance.**
- **No new crate.**
- **Trust.**
  - The write route is the person's alone (`Verdict::GroupDecision`, refused to Claude by the PreToolUse hook and by core's `apply_as`).
  - Each op is judged and stamped as the single routes are.
  - A request cannot name a route: `ops` builds every path from the group key and the item's code. Nothing in the body is used as a path.
  - At most 200 items per request, refused above that. This is a guard, not a page size.
- **Performance.**
  - **Summary.** `reviewgroups::summary` is `review::pending` + `manual::waiting` + `decisions::view` + `adr::list`, counted. It is memoised per board revision by DEF-081 and warmed by FTR-045's `warm_routes`, so the first open after a change still meets 50 ms.
  - **Cold cost.** About today's `/review` (3–5 s on this board, from the audit), paid once per revision in the background.
  - **Slices.** A slice filters the same memoised inputs. A row's evidence is `review::entry` for one item.
  - **Measured** by `review_groups::the_summary_and_a_group_slice_meet_their_budgets` on a generated 400-item board under `temp_dir` (L-41): the median of 20 warm reads.

**Monitor / CLI / skill / docs.**
- **Monitor.**
  - **Page head.** `<h1>Review</h1>` and the live dot. Then a one-line "A yes is recorded as <who>" or the read-only sentence (kept from today). Then the `Tabs` row of groups with counts.
  - **Below the tabs,** the open group's header:
    - the group's sentence ("Approving records agreement pinned to the definition below…", kept from today's text);
    - select-all;
    - the filter box;
    - the sort (Release, Last changed, Sprint, Code);
    - the one action button, neutral until something is selected (audit: danger is not primary);
    - for the delegated group, a second button, "Undo N";
    - for selected prepared rows, "Reject N prepared".
  - **The header is sticky** (R-9): `.review-group-head { position: sticky; top: 0; z-index: 1; background: var(--surface) }`, so select-all, the filter and the action button stay in view while the rows scroll.
  - **Rows** are `AccordionRow`s (R-10): one line, 36 px (`--row-h`), the title truncated with an ellipsis. The header is a heading: code (linked), title at full width, `what`, pills, release and sprint chips; the `records` line sits under the heading in `--fs-1` muted text and is the only second line. The body is the row's evidence (`EntryEvidence` and the others), fetched on open.
  - **The ask-first step**, for every group action including a batch (R-3, R-5). The first press turns the header into the question (`askText`) with a button of the same label and Cancel, through DEF-034 T4's `AskFirst` component. There is no form and no browser dialog. The second press sends.
  - **Read-only.** On a read-only monitor there are no checkboxes. Each row's body has a `CopyText` "for the terminal" with the command (today's `<code>` lines).
  - **"Decisions here"** (mode and granted delegations) moves to a collapsed `Section` above the tabs. Its proposed delegations and delegated decisions become the `delegation` and `delegated` groups.
  - **`BatchBar` is removed.** A batch's records sit preselected in their groups (FTR-037 R-5, see below).
- **CLI.** Unchanged. `kanbanr review` still reads `GET /review`.
- **Skill.** In the "decisions wait on the person" part of `skill/kanbanr/SKILL.md`, one sentence: "When you ask the person for a decision, link the group: `/p/<project>/review?group=<key>#<CODE>`; the keys are approve, ratify, design-review, docs-folded, release-signoff, which-release, manual, delegation, delegated, adr."
- **Docs.**
  - `docs/guide/using/the-monitor.md`: the Review section is rewritten (groups, selection, ask first, URL, read-only). "Manual checks", "Prepared by Claude" and "Decisions here" are updated to say where each now sits.
  - `docs/guide/reference/http-api.md`: the four routes.
  - `docs/guide/reference/openapi.json`: regenerated with `cargo run -p kanbanr-core --features schema --example openapi`.

**Test plan.**

| Requirement | Tests | What each proves |
|---|---|---|
| R-1 | `reviewgroups::tests::waiting_decisions_are_grouped_by_the_decision_they_need` | A fixture board, under `temp_dir`, with one item of each approval kind, a docs-folded sign-off, a manual test, a proposed delegation, a delegated decision and a proposed ADR. `summary` returns each key once, in the fixed order, with the right counts; an item with an approval and a which-release question is in both groups; an empty group is absent. |
| R-1 | `review_groups::the_summary_counts_each_group_and_hides_the_empty_ones` | Through the daemon: `GET /review/summary` matches `summary`, and an emptied group disappears after the next write. |
| R-1 | `web::check_review_tabs_carry_counts_and_open_the_largest_group` | `groupTabs` labels and `hidden`; `defaultGroup` honours `?group=`, falls back to the largest, and ignores a hidden requested group. |
| R-2 | `web::check_review_selection_stays_within_one_group` | `select` ignores a key from another group; `selectAll` takes only unblocked, checked rows; switching groups empties the selection; `actionLabel` names the action and the count. |
| R-2 | `web::check_review_undecidable_row_says_why_and_cannot_be_selected` | A row with `blocked` renders its sentence and a disabled checkbox (through `render.mjs`). `select` refuses it. |
| R-3 | `write::tests::a_group_decision_records_one_verdict_per_item_in_one_commit` | Three approvals in one `decide_group`: three approval records, each at its own rev, with origin monitor; exactly one new board commit; one refused (stale rev) item reported while the other two land. |
| R-3 | `review_groups::a_group_decision_from_the_monitor_records_each_verdict_as_the_person` | End to end through `POST /review/decide` on a write-enabled daemon. |
| R-3 | `web::check_review_group_action_asks_first_naming_the_items` | `askText` wording, with the five-names-and-more rule; the page source arms on the first press and posts `api.decideGroup` only on the second. |
| R-3 | `manual: the grouped Review page lets the person clear a backlog of one decision without reading any item twice` | The person's judgement, once, on a real backlog. |
| R-4 | `review_groups::a_group_decision_that_mixes_decisions_or_comes_from_claude_is_refused` | An approve request holding a sign-off item → 400, nothing written. The same request with `CLAUDECODE` set (origin conversation) → refused. |
| R-4 | `origin::tests::a_group_decision_is_a_verdict_refused_to_claude` | `verdict_of_route`, `is_verdict_route`, and `verdict_refusal` in each mode. |
| R-5 | `web::check_review_prepared_rows_arrive_selected` | `preselected` takes the prepared, unblocked rows; unticking one keeps the rest. |
| R-5 | `web::check_review_batch_selection_confirms_the_batch_after_asking` | The selection equal to one batch reads "Confirm all N"; the first press shows the question naming the batch's items and posts nothing; the second posts `api.confirmPreparedBatch(project, batch, who)` once; "Reject all N" likewise; nothing typed. |
| (FTR-037 R-5, kept) | `web::check_review_page_offers_one_click_for_a_batch` | FTR-037's check, printed by the same script: the batch is one action with nothing typed, posting the batch route once. Its evidence stays FTR-037's (conflicts.md X5). |
| R-9 | `web::check_review_rows_are_single_line_and_the_action_bar_is_sticky` | The CSS: `.review-group-head` is `position: sticky; top: 0`; rendered `ReviewRow` uses `AccordionRow` with no second line beyond the `records` line, and its properties render as pills. |
| R-10 | `web::check_review_rows_are_headed` | Rendered `GroupView` with three rows: each row's title is inside an `h3` (the `AccordionRow` heading); the page has one `h1`. |
| R-11 | `web::check_review_reasoned_actions_stay_in_the_row` | `actionLabel` never offers ADR Reject or manual Passed/Failed as a group action; the delegated slice offers "Keep N" and "Undo N"; the rendered ADR body has Reject with a reason box and an unprepared manual body has its own Passed and Failed. |
| R-6 | `web::check_review_url_names_the_group_and_open_rows` | `?group=docs-folded#DEF-066` opens that tab and row; a changed filter writes `r.q`. |
| R-7 | `review_groups::a_rows_evidence_is_read_alone` | `GET /review/groups/approve/rows/FTR-1` returns that entry and calls `review::entry`, not `pending`: a 400-item board answers it faster than the summary did cold. |
| R-7 | `walkthrough: the Review page opens on the largest group, a row opens to its evidence, and three items are approved with one confirmation` | A step in the agile runbook ([FTR-037](/p/kanbanr/feature/FTR-037)): `press` and `expect.page`. |
| R-8 | `review_groups::the_summary_and_a_group_slice_meet_their_budgets` | The median of 20 warm reads: under 50 ms and 150 ms. |

**ADRs.**
- [ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md): every verdict is the person's, taken on the monitor.
- [ADR-0015](/p/kanbanr/docs/file/decisions/0015-a-verdict-pins-what-it-covered-growth-wa.md): each verdict pins its own revision.
- [ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md): prepared records are evidence, preselected but never decided.
- [ADR-0019](/p/kanbanr/docs/file/decisions/0019-decisions-are-taken-where-the-project-ch.md): conversation mode and delegations.
- [ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md): the summary only reads.
- No new ADR: a group decision is N verdicts through the existing routes.

**Open questions.** None. The person answered Q1–Q5 on 16 Nov 2026 (see Decisions above).

### Implementation tasks
**Wave and order (waves.md).** T1–T4 are wave 3, merge 3, slot S2. T5–T9 are wave 3, merge 8, slot S2. Predecessors: [DEF-034](/p/kanbanr/feature/DEF-034) (T1 `version_key`, T4 `AskFirst`, T6 `origin.rs`), [DEF-090](/p/kanbanr/feature/DEF-090), [DEF-076](/p/kanbanr/feature/DEF-076), [DEF-081](/p/kanbanr/feature/DEF-081), [FTR-046](/p/kanbanr/feature/FTR-046), [FTR-045](/p/kanbanr/feature/FTR-045); for T5, also [FTR-039](/p/kanbanr/feature/FTR-039) T4, [DEF-089](/p/kanbanr/feature/DEF-089) T5 and [DEF-080](/p/kanbanr/feature/DEF-080) T5 (the page order, X4). T8 also needs the "press twice on one page" harness chore under FTR-037's runbook harness, filed before DEF-034 T7 (B-53). Successors: FTR-057 (T1 core after T1 here; T3 after T5–T7), FTR-048 T3 (`summary`), FTR-033 P4 (`origin.rs`), FTR-006 and FTR-056 (their groups).

- **T1** `api/crates/kanbanr-core/src/review.rs`, `reviewgroups.rs` (new), `lib.rs`:
  - `review::entry`, with `entry_for` extracted from `pending`;
  - `ReviewEntry.{release, sprint, changed_at}`;
  - `review::docs_folded_left`;
  - in `reviewgroups`: `GroupCount`, `ReviewRow`, `GroupSlice`, `RowEvidence`, `summary`, `slice`, `evidence`, and the private `group_keys` and `blocked_sentence`, per the tables above;
  - `slice`'s default order uses `releases::version_key` (DEF-034 T1).

  Tests: `reviewgroups::tests::waiting_decisions_are_grouped_by_the_decision_they_need` (R-1). The existing `review::tests` stay green. Depends on DEF-034 T1, and DEF-076 T1 for `opens_at`. [sonnet]
- **T2** `dispatch.rs` (three GET routes), `openapi.rs` (`PUBLIC` entries for the three reads), `docs/guide/reference/openapi.json` (regenerated), `api/crates/kanbanr-server/src/background.rs` (`warm_routes` + `/projects/{p}/review/summary`), `api/crates/kanbanr-server/tests/review_groups.rs` (new: a 400-item generated board helper under `temp_dir`). Tests:
  - `review_groups::the_summary_counts_each_group_and_hides_the_empty_ones` (R-1);
  - `review_groups::a_rows_evidence_is_read_alone` (R-7);
  - `review_groups::the_summary_and_a_group_slice_meet_their_budgets` (R-8).

  Depends on T1, DEF-081 T1–T4 (memo), and FTR-045 (`warm_routes`). [sonnet]
- **T3** `write.rs` (`apply_verdict_ops` extracted from `confirm_batch`, `decide_group`, routing before dispatch), `origin.rs` (`Verdict::GroupDecision` added to `ALL` (+1; assert through `ALL.len()`, X14), `verdict_of_route`, `is_verdict_route`, `verdict_refusal`), `reviewgroups.rs` (`GroupDecision`, `DecisionItem`, `VerdictOp`, `ops`, `decide_route`), `dispatch.rs` (the POST arm refusing outside the write path). Tests:
  - `write::tests::a_group_decision_records_one_verdict_per_item_in_one_commit` (R-3);
  - `origin::tests::a_group_decision_is_a_verdict_refused_to_claude` (R-4), with `CLAUDECODE` set as the sibling tests do;
  - `review_groups::a_group_decision_from_the_monitor_records_each_verdict_as_the_person` (R-3);
  - `review_groups::a_group_decision_that_mixes_decisions_or_comes_from_claude_is_refused` (R-4).

  FTR-037's `prepared::tests` and `kanbanr-server/tests/prepared.rs` stay green. Depends on T1, and DEF-034 T6 (which adds the undo verdict to `origin.rs` first). [sonnet]
- **T4** `web/src/types.ts` (`GroupCount`, `ReviewRow`, `GroupSlice`, `RowEvidence`, `GroupDecision`; `PendingReview.{release, sprint, changed_at}`), `web/src/api.ts`, `web/src/data/urls.ts`, `web/src/reviewGroups.ts` (new: `groupTabs`, `defaultGroup`, `select`, `selectAll`, `preselected`, `actionLabel`, `askText`, `decisionBody`, `batchOf`), `web/scripts/check-review-groups.mjs` (new; prints each name below), `web/package.json` (`check:review-groups`), `.github/workflows/ci.yml` (a web job step, "The Review page groups decisions"), `scripts/ci_local.py` (PLAN). Tests:
  - `web::check_review_tabs_carry_counts_and_open_the_largest_group` (R-1);
  - `web::check_review_selection_stays_within_one_group` (R-2);
  - `web::check_review_prepared_rows_arrive_selected` (R-5);
  - `web::check_review_url_names_the_group_and_open_rows` (R-6), the pure parts.

  `check:api-types` must pass. Depends on T2. [haiku]
- **T5** `web/src/pages/ReviewPage.tsx` (rewritten as the shell): `useQuery` on `urls.reviewSummary` with A1's Review tags, `Tabs param="group"`, the identity and read-only lines, and `DecisionsHere` in a collapsed `Section`. `web/src/pages/review/GroupView.tsx` (new):
  - `useQuery` on the group slice;
  - the header (sticky, R-9), with select-all, `DataTable`-style filter and sort, the action button, the ask-first state through `AskFirst` (DEF-034 T4) for every action, and the per-item outcome lines;
  - `AccordionRow` per row (a heading, R-10), with `select` from `reviewGroups.ts`;
  - `guardInFlight` (DEF-090) on the send.

  `web/src/pages/review/ReviewRow.tsx` (new: the single-line header and the pills). `web/src/styles.css`: `.review-group-head` sticky, tokens only. Tests:
  - `web::check_review_group_action_asks_first_naming_the_items` (R-3);
  - `web::check_review_undecidable_row_says_why_and_cannot_be_selected` (R-2);
  - `web::check_review_rows_are_single_line_and_the_action_bar_is_sticky` (R-9);
  - `web::check_review_rows_are_headed` (R-10);
  - the rendering part of `web::check_review_url_names_the_group_and_open_rows` (R-6).

  All are in `check-review-groups.mjs`, through `render.mjs`. The page no longer calls `api.getProject`: remove `ReviewPage.tsx` from `web/scripts/check-whole-board.mjs`'s exempt list (DEF-081, B-3), and `web::check_pages_never_fetch_the_whole_board` must pass. Depends on T4, FTR-046 (ui kit), DEF-090, DEF-034 T4 and FTR-039 T4. [sonnet]
- **T6** `web/src/pages/review/EntryEvidence.tsx`, `ManualEvidence.tsx`, `AdrEvidence.tsx`, `DelegationEvidence.tsx`, `DecisionsHere.tsx` (new). These move today's `Brief` body (Changes, SpecDiff, drift flags, settled texts, diagram problems, `PreparedPanel`s), `ManualCheck`, `DecisionBrief`, the proposed-delegation panel and `DecisionsHere` out of `ReviewPage.tsx` without changing what they render. Each is fetched through `urls.reviewRow` on open. A row's own Passed/Failed (manual, unprepared), Reject-with-reason (ADR) and Undo-with-reason (delegated) stay inside its body (R-11). Tests: `web::check_review_reasoned_actions_stay_in_the_row` (R-11, added to `check-review-groups.mjs`); the existing `web::review_blocked`, `web::texts_to_check`, `web::manual_tests` and `web::prepared` checks (scripts `check-review-blocked.mjs`, `check-texts-to-check.mjs`, `check-manual-tests.mjs`, `check-prepared.mjs`, the four that read `ReviewPage.tsx`) keep passing with their source paths updated (R-7). Depends on T5. [sonnet]
- **T7** `web/src/pages/review/GroupView.tsx` (the batch path: `batchOf` → `api.confirmPreparedBatch` / `rejectPreparedBatch`, on the second press of the same ask-first step), `web/src/pages/ReviewPage.tsx` (`BatchBar` removed), `web/scripts/check-review-batch.mjs` (rewritten to the new structure). It prints two names: `web::check_review_batch_selection_confirms_the_batch_after_asking` (R-5, this item's) and FTR-037's `web::check_review_page_offers_one_click_for_a_batch`, whose assertion stays "one action, nothing typed, one batch post" (X5). Depends on T5. [haiku]
- **T8** The walkthrough step: in the agile runbook (`walkthroughs/agile.md`, a board doc of FTR-037), a step whose `check:` names `walkthrough: the Review page opens on the largest group, a row opens to its evidence, and three items are approved with one confirmation` (R-7). It uses `press` twice on one page, through the "press twice on one page" harness step (B-53). Depends on T7 and that chore. [haiku]
- **T9** Skill, docs, changelog:
  - `skill/kanbanr/SKILL.md`: the group-link sentence;
  - `docs/guide/using/the-monitor.md`: Review rewritten; "Manual checks", "Prepared by Claude" and "Decisions here" pointed at their groups;
  - `docs/guide/reference/http-api.md`: four routes;
  - `CHANGELOG.md` Added: "The Review page groups waiting decisions by the decision they need, as tabs with counts; the person selects within one group and records that decision for all of them with one confirmation, one verdict per item in one commit (FTR-038).";
  - run `tools/docs/sync.sh` (L-38).

  Depends on T8. [haiku]

### Affects docs
- /p/kanbanr/docs/file/design/data-flow.md — the Review page's reads become summary, slice and row routes, and a group decision is one write that expands into N verdicts
- /p/kanbanr/docs/file/design/overview.md — the monitor's Review page as a set of decision groups
- /p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md — unchanged rule; a group decision is listed among the person's verdict routes
- /p/kanbanr/feature/FTR-037 — R-5's batch bar now lives inside the groups
- /p/kanbanr/feature/DEF-064 — R-3's sentence is a row's `blocked`
- /p/kanbanr/feature/FTR-048 — the Needs-you count reads `reviewgroups::summary`
- /p/kanbanr/feature/FTR-057 — renders inside the Manual group
- Repository docs: `docs/guide/using/the-monitor.md`, `docs/guide/reference/http-api.md`, `docs/guide/reference/openapi.json`, `skill/kanbanr/SKILL.md`, `CHANGELOG.md`