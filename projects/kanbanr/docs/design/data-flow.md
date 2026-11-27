# Data flow

How a change moves through kanbanr — rendered live from a Mermaid code block:

```mermaid
flowchart LR
  C["Claude (skill)"] --> CLI["kanbanr CLI<br/>(main writer)"]
  CLI -->|commit| D[("data/ git repo<br/>YAML + markdown")]
  D -->|push / pull| R["git remote<br/>(sharing)"]
  D -->|read| S["kanbanr serve<br/>read-only by default"]
  S --> UI["React monitor<br/>+ SSE"]
  UI -.->|"person's decisions<br/>(--allow-writes only)"| S
  S -.->|write via dispatch| D
```

Diagrams can be authored as Mermaid (above) **or** embedded as images (see the Overview), so any
tool that exports PNG/SVG works too.

## How an item reaches its end status

A project that works in releases has two ways an item can end up in its end status (Operations,
Released, Done). Only one of them is the item's own work.

```mermaid
flowchart TD
  T["last task done<br/>or sign-off recorded<br/>or a batch tick"] --> A["auto-advance"]
  A --> H{"planned into a release<br/>that is not Shipped?"}
  H -->|no| E["end status<br/>(through its gate)"]
  H -->|yes| W["stays where it is<br/>the reason is reported"]
  W -.->|waits for| R
  P["release promote<br/>to the cut stage"] --> TG["tag_release<br/>tagged, not shipped"]
  TG --> C["stages after the tag<br/>each confirmed by a person"]
  C --> S["last stage entered"]
  P -->|"no stage after the tag"| S
  S --> R["ship_release<br/>Shipped, notes written"]
  R --> M["items move to the end status<br/>(move_feature_for_cut)"]
```

- **An item is held for the cut** ([DEF-019](/p/kanbanr/feature/DEF-019)) when the project has
  releases on and the item's `release` names a release that exists and is not `Shipped`.
  `Store::auto_advance_on` never moves a held item to an end status, whichever way its last task
  or sign-off arrives. It says why: "all tasks are done, but it stays in Implementation: it is
  planned into v0.6.0, which has not been cut". The hold is in the core and covers every process.
  `graph::waits_for_cut` is the one rule; `readiness::Context.unshipped_releases` is the set it
  reads, filled from the releases file when releases are on. A releases file that cannot be read
  gives an empty set, so the item finishes as it did before.
- **A person's own move** to an end status of a held item (`move`, `finish`, a batch move) is
  refused unless a reason is given. The reason is recorded on the move (`override_reason`) like a
  gate override. The cut is exempt: `ship_release` moves items through
  `Store::move_feature_for_cut`, which passes the same gate but not the hold. So is the move that
  integrates the item into its own release ([DEF-077](/p/kanbanr/feature/DEF-077)): when
  `gitmodel::integrates_into_release` holds (the move merges the item's branch into the branch of
  the untagged release it is planned into), `Store::gated_move_on` asks no reason, and no bypass is
  recorded. That merge is what makes the release ready for the stage that moves main, which asks
  `items_merged` implicitly under the git model
  ([Process as configuration](/p/kanbanr/docs/file/design/process-as-configuration.md)).
- **The cut is not always the end** ([FTR-026](/p/kanbanr/feature/FTR-026)). Entering the stage
  that holds the `tag` action tags the release (`releases::tag_release` sets `tagged_at` and
  `tag_commit`) and ships nothing. The release stays `Planned`, so its items stay held. Each stage
  after the tag is confirmed by a person, with an optional note, and entering the last stage ships
  the release (`ship_release`): its items move to their end status, its notes are written and its
  state becomes `Shipped`. With no stage after the tag the cut stage is last, so the tag ships at
  once. A move that enters both does both.
- **The tag's result is a board fact.** A person records whether their CI passed on the tagged
  commit (`kanbanr gate record`); kanbanr never reads a CI server. The newest result for the tag
  commit recorded since `tagged_at` decides whether the stage after the tag can be entered. If it
  failed, `release add <V> --patch-of <parent> --from-failed-tag` files a defect, plans it and the tagged release's items
  into a patch release branched from the tag, and marks the tagged release `superseded_by` the
  patch. The tag stays in git.
- **Nothing is rewritten on read.** An item already in its end status stays there, and the cut ships
  it as it always did.

Items: [DEF-019](/p/kanbanr/feature/DEF-019), [FTR-026](/p/kanbanr/feature/FTR-026). The gate
results are described in [Process as configuration](/p/kanbanr/docs/file/design/process-as-configuration.md).

## Who runs the forward merge

A fix made on `release/<V>` is also needed on the line of integration. The forward merge brings it
there ([FEAT-190](/p/kanbanr/feature/FEAT-190)). kanbanr does not do it by itself: every merge
stays one command with its own output. It names the step for Claude, not the person
([DEF-045](/p/kanbanr/feature/DEF-045)).

```mermaid
flowchart LR
  M["move into the integrate stage<br/>of a release item, or a cut"] --> N["forward_next:<br/>one sentence"]
  D["kanbanr git doctor<br/>(drift warning)"] --> N
  N --> C["Claude runs<br/>kanbanr git forward V"]
  C --> L["local merge into the line<br/>nothing pushed"]
```

- `gitmodel::forward_step(version, line)` words it: "next, for Claude: bring release/V into LINE
  with `kanbanr git forward V` - a local merge, nothing is pushed; a conflict stops it with
  nothing changed". The move reply carries it as `forward_next` beside `forward_needed`; the cut
  carries it when it leaves commits the line lacks; the drift warning uses it too.
- Claude forwards right after a fix lands on a release and right after a cut. The person is not
  asked to run it. A conflict stops the forward with nothing changed and is reported to the person.
- A forward is not a verdict, so the monitor's rule is unchanged
  ([ADR 0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md)).

## What Promote to candidate writes on the release branch

The prepare action that makes `release/<V>` ([FEAT-212](/p/kanbanr/feature/FEAT-212)) commits the version,
the dated changelog heading and draft notes on the branch. Since [DEF-044](/p/kanbanr/feature/DEF-044) it
also fills the version's changelog section:

- **What goes in.** An empty `## [N]` section is filled from the items that ship, under fixed
  headings: a defect or bug goes under Fixed, a chore under Changed, the rest under Added. An empty
  `[Unreleased]` heading is kept above it.
- **Nothing to put in.** When nothing ships, the section is not written and the action says why. The
  release's `prepared` check counts an empty section as not prepared.
- **Changed later.** `kanbanr release notes <V> --changelog FILE` (or the `changelog` field of the notes
  route) commits the section together with the notes, in one commit on the release branch, so filling
  or rewording it needs no fix item.
- **On the monitor.** The Releases page shows the section read-only beside the notes, or says there is
  none. Claude rewrites it when asked.

**A patch's draft notes** ([DEF-078](/p/kanbanr/feature/DEF-078)). A patch's notes list only its own
items, under "## What this patch adds", after one line that names and links its parent: `Patch of
v0.6.0. Everything in [v0.6.0](v0.6.0.md) is included; this patch adds:` (no link when the parent's
notes path is unknown). The link is `releaseprep::relative_link` from the notes file to the parent's
recorded `notes_path` (or the template expanded for the parent; for the board doc, the parent's
`notes_doc`). The parent's items are never listed.

- **An untouched draft is drafted again.** `releases::draft_codes` reads the codes of a draft and
  rebuilds it with `notes` at its own `_Released …._` date; only an exact match is an untouched
  draft, so any hand edit, or a later edit of an item's statement or requirements, reads as notes
  written by hand, which are never rewritten. A draft is stale when its codes differ from what
  `cut_preview` says would ship.
- **On merge.** `gitmodel::move_item`, after `send_back`, calls `releases::redraft_notes` for a real
  merge into the release: one commit onto the release branch without a checkout ("Release {V}: draft
  notes again", "Drafted from {codes} after {code} merged."), refused when the branch is checked out
  in a worktree. `Moved.notes_redrafted` carries the path and the move prints "draft notes on
  {branch} drafted again ({path})"; a failure leaves the move and the merge in place and says to
  prepare the release again.
- **On prepare.** `work_prepare` replaces a stale untouched draft ("draft notes again"); a current
  draft or hand-written notes are kept.
- **In the plan.** A forward promotion into the stage that moves main, or the cut, warns when the
  draft is stale: "the draft notes on {branch} name …, but … would ship (missing: …; no longer
  shipping: …): they are drafted again when an item merges, or when the release is prepared again".
  The plan only reads ([ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md)).

**Preparing again ([DEF-057](/p/kanbanr/feature/DEF-057)).** The plan a candidate release gets back also carries `again` when `release-prepare`'s configuration changed after the release entered candidate and a prepare step would write a file again (the same rule core already used for `Direction::Again`): the Releases page then offers **Promote to candidate again** under the primary button, and `kanbanr release promote <V> --plan` prints `again: <steps>`. A step that is a no-op is not offered, so the second button appears only when there is something to rewrite.

## When the docs-folded sign-off is offered

An item's documents are built before a person is asked to confirm them
([DEF-033](/p/kanbanr/feature/DEF-033), [DEF-046](/p/kanbanr/feature/DEF-046)), and the sign-off
lapses when the code moves on after it. The answer is computed per request, from the board, the
item's spec and the code repository. Only the branch tips a sign-off recorded are stored.

```mermaid
flowchart LR
  K["every task Completed"] --> H{"built and folded?"}
  B["board docs in affects_docs or linked<br/>under Affects docs, changed since<br/>stage entry"] --> H
  R["repository docs in the Design's<br/>Affects docs, changed on the branch"] --> H
  H -->|yes| O["Review page and check<br/>offer docs-folded"]
  H -->|no| N["held: signoffs_held names<br/>what is still unbuilt"]
  O --> S["signed: the item's branch tips<br/>are recorded"]
  S --> L{"a branch tip differs<br/>from the record?"}
  L -->|yes| A["lapsed: asked again once<br/>built and folded"]
  L -->|no| G["sign-off stands"]
```

**Held while unbuilt.** `docsbuilt::evaluate` holds the offer, and the sign-off route refuses it,
while any of these is true. Each is named in the same sentence by the route, the Review page and
`kanbanr check` ("not built and folded").

- A task on any of the item's todo-lists is not Completed ("task T2 is not complete", or "writes docs
  and is not complete" for a task that names a listed document, a path under `docs/` or a top-level
  file such as `CHANGELOG.md`). An item with no tasks and no listed documents is held with "it has no
  tasks, so nothing shows any work was done".
- A board doc in `affects_docs`, or linked under the spec's `Affects docs` as a page of this board's
  docs (`/p/<project>/docs/file/<path>`, any `#fragment` or `?query` cut), has not changed since the
  item entered its stage. A link to another project, an item or a milestone is not a doc. A linked
  doc that is not on the board is named as such.
- A repository doc the Design lists under `Affects docs` has not been written for the item
  ([DEF-091](/p/kanbanr/feature/DEF-091), [DEF-105](/p/kanbanr/feature/DEF-105)). A doc counts as
  written when **either** source shows it:
  1. *The branch diff* (`coderepo::changed_since_fork`): for a branch the line does not contain, the
     three-dot diff against the line; for a merged branch, the diff from the merge base of the branch
     and the line as it stood just before the merge commit that brought it in (the oldest commit on
     the line's first-parent history that descends from the branch), so a merged item keeps the answer
     it had, through a chain of lines (release, main, the next sprint line). A branch whose tip is on
     the line's first-parent history (a fast-forward, or no commits of its own) changed nothing.
  2. *The item's own commits* (`docsbuilt::refs_touched`): one `git log --all --no-merges -M` over the
     commits whose `Refs:` trailer names the item or one of its earlier codes
     ([FTR-056](/p/kanbanr/feature/FTR-056)), committed at or after the item first entered the build
     status (`docsbuilt::build_started_at`, else its creation time), listing the paths they touched. This is what
     keeps a doc written in an earlier merged wave, or on another branch of the item, reading as built
     once the branch tip has moved to a sprint merge. Another item's commits never count: a catch-up
     merge brings commits whose trailers name other items, and a Refs commit dated before the build
     stage does not count either.

  A listed path is first resolved (`docsbuilt::resolve`): one `git ls-tree` per line and branch; a name
  missing from every tree is looked up in one `git log --diff-filter=R` of the line
  (`renames_on`, followed forward up to 16 steps by `moved_to`), so a doc moved since the Design
  named it (`docs/src/x.md` to `docs/guide/x.md`) is judged at its path today, shown as "`<path>`
  (listed as `<listed>`)". A name that is no file in any tree is held with its own sentence ("is not
  a file in the code repository: not written yet, or Affects docs names it wrongly"), kind Repository,
  never read as "not changed". The same resolution names the docs `docs_read_at` pins and the set
  `moved_on` lapses on. The cost is one Refs log and at most one rename log per item. Any git error
  holds the sign-off with "cannot be compared with …" or "the code repository's history could not be
  read for <CODE>'s commits", as before.

The `docs_updated` gate still reads `affects_docs` only, so no move that passed before is refused by
the links. Only the offer reads them. The rules are in
[Process as configuration](/p/kanbanr/docs/file/design/process-as-configuration.md).

**It lapses when the branch moves on with shipped work.** A `docs-folded` sign-off given with the
code repository records `branch_heads`, the full tip of each of the item's branches
(`docsbuilt::branch_heads`). A later reading compares tips, never commit times
(`docsbuilt::moved_on`). A branch whose tip differs is judged by what changed since the recorded tip
([DEF-072](/p/kanbanr/feature/DEF-072)):

- a branch that is new since the sign-off, or a reading without the code repository, lapses it;
- a branch whose recorded tip is not an ancestor of its tip lapses it as "{b} was rewritten after
  sign-off 'docs-folded' was given" (`coderepo::changed_between` answers None);
- otherwise the files changed from the recorded tip to the tip (`git diff --name-only`, every commit
  since the sign-off judged together) lapse it when any one `docsbuilt::lapses_signoff`: a repository
  doc the item names (`docsbuilt::named_repository_docs`, the same set `evaluate` lists), or any path
  that is neither a test file (`docdrift::is_test_path`) nor documentation (`is_documentation`;
  lockfiles count as shipped). The reason names the first such file: "{b} changed {path} after
  sign-off 'docs-folded' was given";
- a commit that changes only tests, or docs the item does not name, leaves it standing. The recorded
  tips are not rewritten, so the next reading judges every commit since the sign-off again.

A test file is told by a built-in rule with no configuration: a folder component (case-insensitive)
of `tests`, `test`, `__tests__`, `spec`, `specs`, `testdata`, `fixtures` or `e2e`, or a file name
matching `*_test.*`, `*.test.*`, `*.spec.*`, `*_spec.*`, `test_*.py` or `conftest.py`. Components are
matched whole, never as substrings, so `latest.rs` and `contest/` are shipped; so are the monitor's
`web/scripts/check-*.mjs`. Once a tip has moved, a failure to read what changed lapses the sign-off,
the safe direction; branches that cannot be read at all leave it standing (below).
Then, once lapsed:

- `next_gates` asks for `docs-folded` again with the gap "sign-off 'docs-folded' lapsed", and the
  Review entry carries `signoff_lapsed`, which the Review page shows above the sign-off. The offer
  itself still waits for the item to be built and folded.
- `kanbanr check` and a gated move read the same lapse through `signoff_gaps_in`. A move made through
  the code repository (`gitmodel::move_item`) is refused until the sign-off is given again. A move
  made without it (the release cut, a batch, an automatic advance) cannot see the lapse and judges as
  before.
- A lapsed sign-off is given again like a first one; the new record holds the new tips.
- No lapse is shown, and the sign-off stands, when the record holds no tips (an older kanbanr, or
  given without the repository), when the repository cannot be read, or for a recorded branch that
  has since been deleted.

**Texts to check are Claude's** ([DEF-039](/p/kanbanr/feature/DEF-039)). When the drift check flags texts
that name what the item changed, Claude settles each one with a `text-check` prepared record. The
Review entry and `kanbanr check` list only the texts still left, and say Claude settles them; the
sign-off button is offered once none is left, and what Claude settled shows collapsed as "Checked by
Claude (N)". Signing records those settlements in the sign-off's `checked` list. A text check lasts as
long as the text it checked, not as long as the item's file ([DEF-102](/p/kanbanr/feature/DEF-102);
see the drift section below).

**One history walk per board HEAD** ([MNT-014](/p/kanbanr/feature/MNT-014),
[DEF-106](/p/kanbanr/feature/DEF-106)). Every history question this path asks of the board's git
repository (when a flagged text last changed, a doc's versions, whether a doc changed since a
baseline time, the versions of a delegation file for its provenance, a baseline revision's
provenance) is answered from one shared `git::PathHistory`, built by one
`git log --raw -M --no-abbrev` and kept process-wide for the last four (git dir, HEAD) pairs
(`PATH_HISTORY_SLOTS`), single-flight per key. A new commit does not walk again: when the kept HEAD is
an ancestor of the new one, the walk is **extended** by `H0..HEAD` only (`path_history_extends_of`
counts these, `path_history_walks_of` the full walks); a rewritten or reset HEAD walks in full. A
history with merges is not linear (`is_linear`); `DocHistory`, `file_history` and `file_versions` then
fall back to the libgit2 walks they used before (`file_history_walk`, `file_versions_walk`), so
answers are the same either way, and the shared walk's own `last_change` and `versions` leave merge
records out. The working-tree side of a judgement is still read per call, so a doc written a moment
ago is seen. `kanbanr check` over many docs-folded items builds one drift context for the lot
(`docdrift::drift_ctx` and `flags_for_item_in`: one board load, one index, one read of the docs, one
status, one prepared read, one code log attributing every item's commits by trailer), instead of one
per item. On a 10,000-commit generated board a cold board read takes about 0.18 s, a warm one under
15 ms and one after a single commit under 20 ms; the walk counts are asserted in tests.

## How a test run becomes evidence ([DEF-061](/p/kanbanr/feature/DEF-061))

The capture hook (`kanbanr capture`, a PostToolUse hook on Bash) reads a run's output through `evidence::parse_results`, a fixed chain of readers, each owning one runner's line shape and stating its token boundary: `read_unittest` first (unittest `-v`'s `method (module.Class.method) ... ok|FAIL|ERROR|unexpected success`, Python 3.10's `method (module.Class)` form too, recorded as `module.Class.method`; skipped and expected failure record nothing; a line of only `method (module.Class.method)` or `method (module.Class)` is a docstring head, completed by a verdict on the very next line; a subtest's `(params) ... FAIL` turns its test red; it comes before `read_cargo` because a method may be named `test`), then `read_cargo` (cargo test's `test name ... ok|FAILED`), `read_pytest` (`-v` node ids with `PASSED|FAILED|ERROR`; skipped and expected failures record nothing), `read_playwright` (the list reporter's `✓|✘  n [project] › file:line:col › titles (duration)`, recorded under both `file › titles` and `titles`), then `read_marked` (lines that start with `✓`, `×`, `PASS`, `FAIL`, Vitest 5's trailing `Nms` duration dropped). A name seen twice keeps the failure. The chain is the insertion point for later runners: `read_nextest` ([FTR-058](/p/kanbanr/feature/FTR-058), [MNT-007](/p/kanbanr/feature/MNT-007)) sits after `read_unittest` and before `read_cargo`, and `READABLE_RUNNERS` names "cargo nextest". Each reading becomes a `kanbanr test … green|red` record at the run's commit; a test of kind `manual` is never recorded by the hook (DEF-040). When a run's output yields no reading at all and one of the run's simple commands runs tests (its runner named by `evidence::test_runner` from that command's words, heredoc bodies set aside), the hook answers PostToolUse with `additionalContext` from `evidence::unread_run_notice`: nothing was recorded, the runner it saw, and the forms it reads (`READABLE_RUNNERS`). A run with any reading gets no notice. It writes nothing and never blocks ([DEF-068](/p/kanbanr/feature/DEF-068)).

## How drift between the code and its texts is found

When an item's code changes, the texts that describe it may no longer be right
([FTR-013](/p/kanbanr/feature/FTR-013)). `docdrift.rs` finds them; it reads and never writes.

```mermaid
flowchart LR
  C["commits whose Refs: trailer<br/>names the item"] --> N["changed names:<br/>functions, types, flags, routes, files"]
  L["linked texts: affects_docs, a doc's<br/>items front matter, an ADR's affects,<br/>links in a doc, linked items' specs"] --> F{"names a changed name<br/>and last changed earlier?"}
  N --> F
  F -->|yes| X["flag, with its lines"]
  X --> R["docs-folded Review entry:<br/>Still right, or a correction's code"]
  X --> M["kanbanr move's merge output"]
  X --> D["kanbanr drift and its two routes"]
```

- Names come from the diff, by pattern; documentation files contribute none, and generic words are
  dropped. A name only in a code span is not matched in prose.
- The same board and history give the same flags. `kanbanr drift` looks back to the latest shipped
  release's tag date, else 60 days; `--item` with no `--since` reads all of that item's history.
- **The sign-off records what was checked.** Signing `docs-folded` needs each flagged text marked
  `still_right` or `corrected` with the code of a correction item; the monitor does not file that
  item, Claude does when asked. Without a code repository the check is skipped and the Review entry
  says so.
- The two drift routes are internal, not in the published OpenAPI: like `git/doctor`, they refuse
  without a code repository.
- **A text check is keyed on the text** ([DEF-102](/p/kanbanr/feature/DEF-102) R-8, R-9). A `Flag`
  carries `target_hash`, `hash::stable_hash` of exactly the text it scans (an item's specification, or
  the doc's text), and `changed_at` reads an item's spec file alone when it exists, so "when the text
  last changed" no longer includes the item's YAML (tasks, tests, history, status). `prepare text`
  writes `covers.text_hash` beside the display-only `text_changed_at`. `prepared::settles` holds while
  `covers.text_hash` equals the flag's `target_hash`, whatever is written to the target's tasks, tests
  or status, and across a status move that renames the files; an edit of the text reopens it, and so
  does a newer commit or edit that names it (the `commits` and `edits` rules are unchanged). A record
  made before hashes were recorded falls back to the time: it settles while
  `covers.text_changed_at` is not earlier than the flag's `target_changed_at`.
- **Earlier codes reach the same item.** The `Refs:` grep that attributes commits to an item matches
  every code the item has had, and attributes the commit to its current code
  ([FTR-056](/p/kanbanr/feature/FTR-056); below).

## How a decision's evidence is prepared and confirmed

Claude fills in the evidence; the person takes the decision
([FTR-034](/p/kanbanr/feature/FTR-034), [ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md)). Preparing changes no gate and no verdict.

```mermaid
flowchart TD
  P["kanbanr prepare<br/>signoff / promotion / gate / ratify"] --> W["prepared/&lt;id&gt;.yaml<br/>written once, by Claude"]
  W --> L["GET prepared:<br/>open, stale or superseded"]
  L --> M["monitor panel, filled in<br/>beside the decision's one button"]
  M -->|Confirm, or Edit then Confirm| G{"origin::verdict_refusal<br/>(ConfirmPrepared, taker)"}
  G -->|Claude| X["refused"]
  G -->|person| E["prepared::expand:<br/>the verdict's own request"]
  E --> V["the verdict's own route,<br/>as the person, every check made"]
  V --> R["prepared/&lt;id&gt;.resolved.yaml<br/>confirmed, with each field changed"]
  M -->|Reject| J["prepared/&lt;id&gt;.resolved.yaml<br/>rejected, nothing else changes"]
```

- **Prepare.** `kanbanr prepare` (`signoff`, `promotion`, `gate`, `ratify`) posts to
  `POST /projects/{p}/prepared`. `prepared::prepare` checks the kind, the subject, the fields' names
  and types, and that there is at least one source. It then checks the kind's own rules: the item
  and sign-off exist; a release exists and has not shipped; a gate name and a 40-character commit;
  a bypass still to ratify. It writes the file and prints the page where it waits. The front end stamps the
  record's `origin`, and `by` is `Claude` when that origin is `conversation`.
- **Show.** `GET /projects/{p}/prepared` lists records with their derived state, newest first. A
  record is shown only while it is open: `prepared::still_waiting` asks the board whether the
  decision still waits as it was prepared (the sign-off not given, the definition or the release tip
  unchanged, no newer gate result for the commit, the release not yet at that stage). The Review and
  Releases pages show the panel in place of the plain form, or, for a promotion, in place of the main
  button. Each record also names the command a person types in their own terminal instead.
- **Confirm.** `POST /projects/{p}/prepared/{id}/confirm` goes through `write::apply_as`, never
  `dispatch`. There the guard runs first, then `prepared::expand` turns the record, with any edits
  (only the kind's editable fields, each kept as a change), into the body of the verdict's own route:
  sign-off, ratify, gate result or promote. That request is then stamped and run as any direct
  verdict is, so every check of that route still applies and the verdict is the person's, by the
  board's identity. The answer is then written as `prepared/<id>.resolved.yaml`, in the same commit.
  A repeat that records nothing (`already_recorded`) writes no answer. If writing the answer fails,
  the verdict stands, the answer says so in `warnings`, and the record reads stale.
- **Reject.** `POST /projects/{p}/prepared/{id}/reject` with `{by, reason?}` writes the answer and
  nothing else. The record is kept.
- **Newer and stale.** A newer open record for the same kind and subject marks the older one
  `superseded`. A decision taken another way, or one that moved on, makes the record `stale`. Neither
  is rewritten or removed.

### The one guard on who may take a verdict

`kanbanr_core::origin::verdict_refusal(verdict, taker, ctx)` is the one place that decides whether a
taker may take a verdict. `origin::verdict_of_command` names the verdict a command line would record,
`origin::verdict_of_route` the verdict a route records, and `Taker::of_origin` names the taker:
`conversation` and `delegated` are Claude, `monitor` and `terminal` are the person.

`ctx` is the `DecisionContext` ([FTR-028](/p/kanbanr/feature/FTR-028)): the project's `decisions.yaml` (mode and delegations), the
project, the route with its body, the front end's own origin label and the time. Without it every
verdict is the person's, and Claude is refused all of them: that is the hook's view, which reads no
board. With it, the guard applies the table below (`decisions::authorize`, a private helper of the
guard, not a second entry point).

- **The hook** asks it, with no context, for the command a Claude session runs (the PreToolUse guard),
  and keeps its message's page address. It is the early, friendly refusal. It also refuses the
  commands, file edits and monitor-token use that would get around the guard: `decisions mode`,
  `grant` and `review`; unsetting `CLAUDECODE` or `KANBANR_CALLER`; any use of the monitor's page
  token; any write to `decisions.yaml`. An agent under a scope is refused `--under`: only the
  coordinator acts under a delegation.
- **The write path is the authority.** `write::apply_as` asks it with the context, for every verdict
  route and every person-only route, under the board's write lock. A revoke and a delegated verdict
  are therefore ordered, and a verdict that loses to a revoke is refused. A manual test's result is
  refused to Claude through the tests route and through `batch`; a `batch` carries no delegation, so
  each approval in it is judged as a direct one.
- **The manual test refusal** (DEF-040) is a case in the guard: never Claude's, in any mode, and no
  delegation covers it.
  It covers the retire route too ([DEF-113](/p/kanbanr/feature/DEF-113)):
  `POST /projects/{p}/features/{code}/tests/{requirement}/{test}/retire` on a manual test is
  `Verdict::ManualTest` in `origin::guarded_verdict`, so an agent's retirement is refused in every
  mode and under every delegation, and the person's goes through. The route is in
  `origin::stamps_origin`'s list, so its result says where it was made; it is not in
  `verdict_of_route`. An agent prepares a retirement instead (`kanbanr prepare test … --retired
  --note …`), and the person confirms it.
- **Verdict routes.** `origin::is_verdict_route` names the verdict routes, the two prepared answer
  routes, `POST /projects/{p}/gate-results` and the person-only decisions routes;
  `origin::stamps_origin` adds `POST .../prepared`, whose body is stamped but is not a verdict.

**Who may take what**

| Origin | `monitor` mode | `delegated` mode |
|---|---|---|
| monitor | allowed | allowed |
| terminal | allowed | allowed |
| conversation, no `--under` | refused | refused; the message names a delegation that covers it, if any |
| conversation, `--under DLG-n` | refused ("not in delegated mode") | allowed if DLG-n covers it; recorded as `delegated`, by `Claude` |
| terminal or monitor, with `--under` | refused ("`--under` is Claude's") | refused, the same |

`conversation` mode is built ([FTR-035](/p/kanbanr/feature/FTR-035); the conversation rows are explained in the next section). There, a monitor click on an item verdict is refused, and Claude's verdict is allowed only with a one-time pass from the person's answer to a tagged question.

The **person-only routes** are the mode, a grant, a review, and the answer to a prepared record
(confirm, reject). They accept the monitor and the terminal in every mode, so the person cannot lock
themselves out, and refuse Claude always. A delegation covers an item verdict only while it is
granted, not ended or revoked, and the verdict, the item's status, code, kind and milestone all match
its non-empty selectors.

**From proposal to review**

1. **Propose.** Claude (or setup, with `decisions defaults`) records a delegation. It is inert. The
   defaults cover forward moves only: a delegation's `steps` are the statuses with a move into a
   later status whose gate asks for the sign-off, and a move back into the gate is left out (decided
   by the maintainer, 13 Nov 2026).
2. **Grant.** The person grants it on the Review page or in their own terminal, with the `rev` they
   saw. Only a grant that kanbanr wrote in a committed file is honoured.
3. **Take under it.** Claude runs `approve`, `ratify` or `signoff` with `--under DLG-n`. The guard
   checks the delegation; the write path then rewrites the body (`origin: delegated`, `by: Claude`,
   `delegation: DLG-n`) before dispatch and adds the commit trailers.
4. **Keep or undo.** The decision is on the Review page's list of delegated decisions. Keeping records
   a review. Undoing runs the existing withdrawal as the person, with the reason "undone on review of
   a delegated decision", then records the review, both in one commit.

**When an item has moved back.** Claude asks the person before deciding or changing anything for an
item that has moved to an earlier stage, even when a delegation would cover it. This is the skill's
rule, not a check in the guard: the default delegations do not name the step a back-move leaves
from, so they do not cover it, but a wider delegation the person grants can.

**Switching mode.** Setting the mode appends to `modes` and answers with everything waiting for a
decision, each with its place: `monitor` (with the Review page address), or `delegated` (with the
delegation that covers it). A repeat of the standing mode records nothing and still lists them.

**What this guarantees, and what it does not.** Claude runs the CLI as the same operating-system user
as the person, and can read every file they can. kanbanr has no accounts
([ADR-0001](/p/kanbanr/docs/file/decisions/0001-no-accounts.md)); the origin is an honest label, not
authentication.

- Warned, never blocked: `kanbanr release promote --plan` lists each delegated decision on an item
  planned into the release that is not yet kept or undone, and the Releases page shows the same
  lines beside its promote button (`releases::delegated_waiting`, run when the plan is worked out).
  The promotion still goes ahead. Nothing is listed when the decisions file cannot be read.
- Guaranteed: no kanbanr command or route run from a Claude session can change the mode, grant a
  delegation or review a decision, whatever front end it uses. A delegated verdict is always recorded
  as `delegated`, names its delegation and is listed for review.
- Guarded by the hooks, when installed: unsetting `CLAUDECODE`, editing `decisions.yaml`, and using
  the monitor's page token with a tool such as `curl`. These are scans of the command's words
  ([ADR-0004](/p/kanbanr/docs/file/decisions/0004-a-guardrail-that-cannot-run-steps-aside.md)).
- Detected afterwards: `--under` from a terminal origin is refused as a sign the environment was
  altered; a grant kanbanr did not write is not honoured; every delegated decision waits for review.
- Not guaranteed: that a `terminal` verdict was typed by the person, or that a process running as the
  same user never forges a commit. This keeps Claude to its delegations by kanbanr's own commands and
  hooks and makes each departure visible. It is not a security boundary against a hostile process.

Why: [ADR-0019](/p/kanbanr/docs/file/decisions/0019-decisions-are-taken-where-the-project-ch.md), which amends [ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md). The write guard below stays the boundary for the monitor.

## Drift's background path ([FTR-045](/p/kanbanr/feature/FTR-045))

The board-wide drift report takes tens of seconds on this board, so the monitor never computes it
on a request. The daemon's background worker runs it after a debounce of 2 s from the last
`slices` event for the project, or when the code repository's HEAD moves (read every 30 s), and at
start. **What it warms** ([DEF-109](/p/kanbanr/feature/DEF-109)): every project of every board the
daemon serves (`background::served_projects`; the first board wins a repeated id, a board that cannot
list its projects contributes none), each due at start; the folder marker's (project, repo) pair only
gives the repository for drift, and only when a board holds that project. A marker project no board
holds is dropped, so no warm-up warning names a project the board lacks. A project with no
repository warms and ends with drift "unavailable". Each pass first warms the project's summary reads into the memo, then runs drift and keeps
the result in memory with the board and code revisions it was computed at. `GET
/projects/{p}/drift/latest` answers that result, and whether it is fresh, stale, still computing,
unavailable (no code repository) or failed, without waiting; the memo never keeps it. A finished
run sends a `slices` event tagged `drift`, so open pages re-read. Nothing is written: a restarted
daemon answers "computing" until its first run. Per-item drift and `kanbanr drift` stay on demand.
See [the monitor](/p/kanbanr/docs/file/design/components/monitor.md).

## How a board file is written

Every write to a board file goes through one function, `atomic::write` ([DEF-025](/p/kanbanr/feature/DEF-025)). It works in four steps:
1. It writes the new text to a temporary file beside the target, named `.<name>.<random>.tmp`.
2. It flushes that file to disk.
3. It renames it over the target, which replaces the file in one step.
4. It flushes the folder.

A reader therefore sees either the old file or the new one, never half of either. A crash or a kill partway through leaves at most a stray temporary file:
- reading the board ignores it;
- git ignores it, through the board's `.gitignore`;
- `kanbanr doctor` names any that are over an hour old, and deletes nothing.

The flush costs about 18 ms a file on ext4. A test guards the rule: it fails if any write to board data takes another path, apart from a named list of exceptions that don't write board data, such as the lock file.

## How a board write is committed, or undone ([DEF-102](/p/kanbanr/feature/DEF-102))

`atomic::write` keeps one file whole. A board **write** is several files and one commit, and it is
reported as done only when that commit exists ([ADR-0033](/p/kanbanr/docs/file/decisions/0033-a-board-write-is-committed-or-undone.md)).
Every recording write (`write::apply_as`, and `apply_verdict_ops` around its one commit) takes these steps:

```mermaid
flowchart TD
  L["1. lock: with_lock_for, bounded wait<br/>(holder = pid, op, since, in the holder file)"] --> R["2. writejournal::recover<br/>a dead write's journal"]
  R --> S["3. scope checks, identity"]
  S --> J["4. before = changed_paths; journal begin<br/>(pid, op, HEAD, dirty_before)"]
  J --> X["5. dispatch"]
  X -->|"fails"| U["restore_to_head(changed - before); end journal; error"]
  X --> A["6. pass, prepared, activity, events, writer stamp"]
  A --> M["7. message names changes made outside kanbanr"]
  M --> C["8. commit_or_restore -> git::commit_write"]
  C -->|"cannot commit"| U2["restore own paths; end journal;<br/>NotCommitted: nothing was changed"]
  C --> E["9. journal end"]
  E --> P["10. push policy, event delivery"]
```

- **The lock is bounded.** `with_lock_for(data_dir, wait, op, f)` polls `try_lock_exclusive` on
  `.kanbanr.lock` every 50 ms for `LOCK_WAIT` (120 s, `KANBANR_LOCK_WAIT_SECS`), then returns
  `WriteError::Busy` (HTTP 503) naming the holder ("pid 1234, `PUT …`, since 23:18:27Z", read from the
  holder file, or "a kanbanr process" when there is none) and saying nothing was changed. The OS drops
  the flock on a death, so a dead holder never blocks. The holder record is written after the lock is
  taken, to `write::holder_path`: `<git dir>/kanbanr-lock-holder.json` beside the journal (or
  `.kanbanr.lock.holder` in a data dir that is not a git repository), and removed on release; the
  lock file itself is never written or removed. Not in the lock file, because on Windows a locked
  file cannot be read by another process ([DEF-129](/p/kanbanr/feature/DEF-129)). `with_lock` (migrate, sync, push) keeps its signature and
  maps `Busy` to `WouldBlock`.
- **The journal** is `<git dir>/kanbanr-write.json` (`writejournal::Journal`: version, pid, start
  time, HEAD before, the paths already dirty before, and the method and path of the operation, never a
  body). It lives in the git directory, so `git status` never sees it and a scoped agent is never
  refused for it; `begin` writes it with `atomic::write`. A body, a secret or a person's text is never in it.
- **Recovery runs first, under the lock, before the scope checks.** `recover` finds a journal left by
  a write that died: if HEAD moved, the write had committed, so it clears the journal
  (`Committed`); otherwise it puts back every path that is changed now and was not dirty before
  (`restore_to_head`), removes leftover temporary files and clears the journal (`RolledBack`). The next
  write's answer says so ("an earlier write (`<op>`) stopped before its commit; its changes were put
  back: <paths>"), as a warning and on stderr. A path that was dirty before the dead write is left as it was.
- **The commit** is `git::commit_write`, not the old `commit_local` (which swallowed every error as
  `false`; it remains for tests and helpers). It stages everything, builds the tree and commits on the
  current HEAD: `Ok(None)` when the tree equals HEAD's. A locked index, `HEAD.lock` or ref lock is
  retried with 10 ms doubling to a 200 ms cap until `COMMIT_WAIT` (5 s, `KANBANR_COMMIT_WAIT_MS`),
  then `CommitError::Locked` names the lock file; a HEAD that moved under it is re-read and
  restaged within the same wait; any other error is `Git`. Stale lock files left by a crashed git are
  never removed by kanbanr.
- **A write that cannot commit changes nothing.** `commit_or_restore` puts back exactly the paths this
  write changed (`changed_paths` now minus the `before` list), ends the journal and returns
  `WriteError::NotCommitted` (503): "nothing was changed: the board's commit could not be made (…).
  Run the command again"; the CLI prints it and exits 1. A dispatch that fails halfway restores the
  same way. `restore_to_head` puts a path back with HEAD's exact bytes, git's filters off, so
  `core.autocrlf` (Git for Windows' default) never turns kanbanr's LF into CRLF and leaves the board
  showing a change ([DEF-129](/p/kanbanr/feature/DEF-129)); it deletes a file HEAD lacks (and an empty
  folder kanbanr made), and refuses a path outside the board. With a locked index it puts files
  back only when the index already matches HEAD (`index_matches`). If the restore itself fails the
  message says the next write will put them back, and the journal is kept.
- **Changes made outside kanbanr.** A scoped write on a board with such changes is refused as before
  (`git::is_clean`). An unscoped write commits them with its own files and says so: the commit body
  gains "Also committed, changed outside this write: …", and the answer's `warnings` the same.
- **Readers take no git lock.** `coderepo::run_with` sets `GIT_OPTIONAL_LOCKS=0` on every git
  command kanbanr runs, so a `git status` of a read never takes or rewrites the board's index
  (extending [ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md) to git's index).
- **Other callers.** `backend::write_doc_asset_locked` takes the same steps; `migrate` records
  `committed` from `commit_write` and, on an error, restores and reports it in `MigrationReport.problem`
  so the migration can be rerun. `architecture::BOARD_COMMIT_CALLS` also allows `commit_write(`.
  Writes to the code repository (release promotion) are outside the journal.
- **Debug fault points.** In a debug build `KANBANR_FAULT=<step>` aborts the process at
  `locked`, `journal`, `files`, `activity`, `staged`, `committed` or `done`, which is how the tests
  show a killed write is committed once or not at all.

## How the monitor reads the board ([DEF-081](/p/kanbanr/feature/DEF-081))

```mermaid
flowchart LR
  CLI["kanbanr CLI"] -->|atomic write| B[("board files")]
  B -->|notify| W["watcher<br/>tags_for, 150 ms"]
  W -->|bump gen| G["Generations"]
  W -->|changed + slices| SSE["/events streams"]
  P["page (useQuery)"] -->|GET, If-None-Match| M["memo layer<br/>stamp → ETag"]
  M -->|miss| D["dispatch<br/>index / config / feature / features"]
  D -->|load_meta / load_feature| B
  M -->|200 gzip or 304| P
  G --> M
  SSE -->|tags| C["client cache<br/>invalidate(tags)"]
  C -->|stale| P
```

A page asks the shared client cache for each URL it shows. The cache sends at most one request
per URL. The daemon's memo answers from memory while the stamp is unchanged. The stamp is the
project's generation, the board HEAD, the day and, for code-repository reads, the repository's
**fingerprint** (`coderepo::fingerprint`: HEAD, every ref and the working-tree status with each
changed file's size and modification time), re-read at most every 30 s per repository
(`Memo::code_state`, `CODE_RECHECK_SECS`) and with no time component, so an uncommitted edit shows
within 30 s and a body is otherwise kept for as long as nothing changed
([DEF-106](/p/kanbanr/feature/DEF-106)). A Review read's stamp also carries how many granted
delegations have ended, so a grant that lapses mid-day shows at once. The browser sends the ETag back, so an unchanged read is a 304 with no body.

When the CLI writes a file, the watcher does two things:

- it bumps the project's generation at once, so the next request misses the memo;
- 150 ms after the first change of the burst, it sends one `slices` event naming the tags of every
  changed path.

The client cache marks stale only the entries whose tags match. Mounted pages re-read those
entries; everything else stays as it is. A `changed` event with no `slices` within 1 s marks
everything stale.

Nothing on this path writes. The memo, the generations and the index are derived and in memory
([ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md)).

## How the board's lanes know their flow ([FTR-078](/p/kanbanr/feature/FTR-078))

The Board's lane headers say how many items came in and went out lately and how long the oldest
has waited. Two derived fields in the compact index carry it; nothing is stored (ADR-0005) and no
route is added.

- **`IndexItem.entered_on`** (`monitorindex::entered_on`): the `YYYY-MM-DD` of the last history
  move whose `to` is the item's current status and whose `from` differs; else its creation day;
  empty (and left out of the answer) when that time does not start with a date.
- **`CompactIndex.flow`** (`monitorindex::lane_flow`): one `LaneFlow { status, days }` per displayed
  status, each day `FlowDay { day, entered, left }`, ascending, only days on which something moved.
  A move counts once, `entered` on its `to` lane and `left` on its `from` lane; moves from a status
  to itself and moves with no date are skipped. The window is `FLOW_WINDOW_DAYS` = 28 days, today
  included, counted when the index is built from `now_rfc3339()`'s date. The days are absolute, so
  the monitor counts its own last 7 from them (`boardModel.ts`).

Surfaces: `GET /api/projects/{project}/index`. Affects docs: [the monitor component](/p/kanbanr/docs/file/design/components/monitor.md).

## Who holds a decision, and what "needs you" counts in delegated mode ([DEF-104](/p/kanbanr/feature/DEF-104))

`decisions::holder(d, verdict, item, now)` is the one rule for "Claude holds this". It is `None`
unless the mode is `delegated`; `None` for a ratify while the item has open overrides (DEF-043,
never delegable); otherwise the first delegation in file order that `covers` the verdict (granted,
unexpired, names the verdict, every selector matches). It does not check how the grant was
recorded. `waiting` places a covered verdict with Claude (`Place::Delegated`, naming the
delegation), `readiness` leaves its gap out of the person's count, and `review` marks the entry
as held, all through this function, so they cannot disagree.

`attention::attention` returns `Attention.delegated: Option<DelegatedAttention>`, present only in
`delegated` mode while a delegation is in force or one has an ending line. It splits what waits in
three:

- **Yours.** `Attention.total` counts only the person's own lines (`yours`). While a delegation is
  in force the Review page's `delegated` group is shown but `yours` is false, so Claude's verdicts
  are checked, not counted.
- **Decided, to keep or undo.** `decided`: the verdicts Claude recorded under a delegation
  (`decisions::to_review`, `origin: delegated` approvals, ratifications and sign-offs) that the
  person has not yet kept or undone, newest first, at most `DECIDED_MAX` = 50, with `decided_total`.
  That is the "since you last looked" list: a kept or undone decision leaves it.
- **Held.** `holds`: per delegation in force, the decisions it still holds by verdict, in the
  delegation's own `verdicts` order, zero counts left out. `ending`: delegations ending within
  `ENDING_SOON_HOURS` = 72, or ended or revoked within them, with `returns`, how many decisions
  come back to the person; `in_force` lists the delegations in force.

When a delegation ends or is revoked its verdicts are the person's again (DEF-104 R-2): they leave
`holds` and count in `total`. Surfaces: the Needs-you badge and drawer, the Overview's action
cards, the Review page. Affects docs: [the monitor component](/p/kanbanr/docs/file/design/components/monitor.md).

## How several agents take an item's tasks ([FTR-060](/p/kanbanr/feature/FTR-060))

```mermaid
flowchart LR
  D["Design's Implementation tasks"] -->|todo from-design --apply| T[("todo-list tasks<br/>depends_on, writes, estimate_h")]
  T --> G["TaskGraph::build<br/>refs, implicit item edges"]
  S[("scopes.yaml<br/>live task scopes")] --> G
  G -->|readiness, lanes| R["ready --tasks --lanes N"]
  R -->|one per lane| I["scope issue build CODE --task Tn"]
  I --> B["task branch<br/>item-branch--tl-001-tn"]
  B -->|commits| F["footprints<br/>scope drift, git doctor"]
```

After the Design is approved, `kanbanr todo from-design <CODE> --apply` mirrors its tasks, with
their dependencies, files and estimates, into the todo-list in one commit. `kanbanr ready --tasks`
(`GET /projects/{p}/ready/tasks`) builds the task graph from `load_meta` and the live scopes and
answers running, ready and waiting tasks with each reason; `--lanes N` proposes up to N tasks that
can start together, critical path first, with no two writing the same files. Each lane gets a
build scope for its one task (`--task T<n>`) on its own branch from the item branch's tip, and may
set only that task's state. While the work goes on, `scope drift` and `git doctor` compare each
task's commits with its declared files. Nothing on the read side writes; the graph is derived each
time. The rules are in [the task graph](/p/kanbanr/docs/file/design/components/task-graph.md).

## How the Review page reads and decides in groups ([FTR-038](/p/kanbanr/feature/FTR-038))

The Review page opens on counts alone and reads more only as the person opens it:

- `GET /projects/{p}/review/summary` (`reviewgroups::summary`): every non-empty group with its
  count, how many can be decided now, how many have a prepared record, and its action verb. The
  groups, in a fixed order: Approve, Ratify, one per sign-off name in the process's gate order,
  Which release, Manual checks, Delegations, Delegated decisions, Proposed ADRs, then groups other
  items register (system baseline, recode). An item waiting on two decisions sits in both groups.
  A manual check that is not yet due is not counted.
- `GET /projects/{p}/review/groups/{key}` (`slice`): the open group's rows, the release in flight
  first, then planned releases by version, then none, then by code. Each row says what it waits
  on, what deciding records, its pills, and `blocked`: one sentence naming who provides what is
  missing (Claude settling texts, a prepared ratification, the person's own manual check, a
  proposed ADR's sections, a project whose decisions are taken in the conversation). The slice
  also carries each batch's waiting total, so the page knows when a selection is a whole batch.
- `GET /projects/{p}/review/groups/{key}/rows/{row}` (`evidence`): one row's full evidence, read
  when the row is opened. It reads only that item's files, the project's config and its milestones
  (`review::entry` through `Store::load_one`), never the whole project, so a row opens at once on a
  large board; an earlier code of a renamed item falls back to the full load
  ([DEF-128](/p/kanbanr/feature/DEF-128)).

All three are core GETs in `reads_code_repo`, memoised per board revision; the summary is warmed by
the background pass. **One snapshot per revision** ([DEF-106](/p/kanbanr/feature/DEF-106)): the
summary, every slice, the attention read, the decisions' waiting list and the queue all read one
`reviewgroups::Board` kept per (board, project) (`shared`, `SHARED_SLOTS = 4`), valid for a
`ReviewRev` of board HEAD, a hash of the project's uncommitted files (with size and modification
time), the code repository's fingerprint, the UTC day and the count of delegations that have ended.
Computing holds a per-key lock, so concurrent callers at one revision compute once, and an error is
not kept. Inside it the queue's docs-folded items share one drift context and the shared path
history above, `decisions::view_parts` replaces the full view (its `waiting` list reads the same
snapshot, `queue_shared`), and board loads are cut to a few per cold build (`Store::loads()` counts
them for tests and the bench). The cold summary measures within its 3 s budget on a board shaped like
this one; a warm one answers in tens of milliseconds. A new read, `GET /projects/{p}/review/outline`
(`reviewgroups::outline`), answers the groups the process can have from the configuration alone,
with no item loaded, so the page draws its tabs at once with "…" in place of counts and fills them
as the summary arrives; an older daemon answers it 404 and the page draws tabs when the summary
does. The page reads only through the shared client cache (no live tick, no second read of a URL in
flight), records when a read started (`QueryState.since`) and shows "Counting what is waiting… · N s"
once a read takes more than a second. A **group decision** is one `POST /projects/{p}/review/decide` through the
write path: `reviewgroups::ops` turns each selected item into its own verdict route (a prepared
record through `prepared::expand`, so it resolves), judging blocks with the code repository exactly
as the page does, and refuses an empty selection, more than 200 items, an item no longer in the
group at this revision, or ops of different verdicts. `write::apply_verdict_ops` applies them in
one board commit, "decide <group>: <action> (<done> of <n>)". `Verdict::GroupDecision` is the
person's: refused to Claude in every mode, and each expanded op is still judged on its own, so a
delegation never covers a group as a whole
([ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md)). A
selection that is exactly one prepared batch, wholly in the open group, goes to the batch route
instead, keeping its one batch commit. Every action asks first; the button reads "Approve 5",
"Confirm all N (checks …)" for a batch. The diagram check stays in the browser: an approve or
ratify row is selectable only once its diagrams have drawn clean.

**Manual checks, by release** ([DEF-113](/p/kanbanr/feature/DEF-113)). The manual slice also carries
`shipped`, the releases that have shipped (`manual::shipped`); other groups' slices carry none. The
page splits the rows into the holding release, "Shipped without a judgement", "Later releases" and
"Not planned", then "Not due yet". A check of a shipped release that no one will judge is closed by
the group's Retire action: `reviewgroups::ops` with action `retire` and one reason turns each
selected row into a POST retire op, refusing a blank reason, a row of the holding release, a row not
due and a row with a prepared record. `manual::retire` keeps one result file per check, with
`state: retired`, the reason as its note, `by`, `at` and `origin`. The test's own state stays
`planned` or `red`, so readiness and the evidence report still count it as not proven, while
`manual::waiting_in` no longer lists it, until a newer red result lists it again.

## How the Overview is read ([FTR-048](/p/kanbanr/feature/FTR-048))

The Overview (`/p/{p}`) reads `GET /projects/{p}/overview`, which embeds the attention lines, and the
shell's Needs-you badge reads `GET /projects/{p}/attention`; the Items page reads `GET
/projects/{p}/items` with its filters. Each is computed from `load_meta` (no specs), with coverage and
flow taken from `report::run` rather than recomputed, memoised per board revision, and warmed by the
background pass so the first open after a change is served from memory. Drift comes separately from
`drift/latest`. Nothing on this path writes. See
[the monitor](/p/kanbanr/docs/file/design/components/monitor.md).

## How a planning decision travels ([FTR-049](/p/kanbanr/feature/FTR-049))

A planning action on a page (Plan into, Move to…, Take out of the sprint, or dragging an item's row
in an opened Plan row onto a sprint or release row) asks first, then posts `POST
/projects/{p}/planning` through the write path: `planning::record` validates and writes
`planning/PD-n.yaml` as the person's, and changes no plan state. Recording one is refused to Claude
in every mode, by the hook and by core. Claude finds pending decisions in `kanbanr board`, the
Overview's Needs-you drawer and the Plan page's rows, reads `kanbanr planning check PD-n`
(`GET …/planning/{id}/check`: problems that decline it, such as a frozen release or a closed
sprint; warnings it judges, such as a dependency planned later, capacity, or an item due before
the sprint ends or the release's target; the nearest valid move), and then either carries it out
with `sprint plan|unplan … --decision PD-n` or `release plan … --decision PD-n`, which writes the
plan change and the `carried` outcome in one commit, or declines it with `kanbanr planning decline`
(`POST …/planning/{id}/decline`), a reason and the nearest move, which the page offers as a one-press
new request. A decision whose items, action or target differ from the command is refused. See
[ADR-0026](/p/kanbanr/docs/file/decisions/0026-a-planning-decision-is-the-persons.md).

## How the Charter page's progress is read ([FTR-076](/p/kanbanr/feature/FTR-076))

`GET /projects/{p}/charter/progress` is derived on each read from `charter.yaml`, `releases.yaml`,
`lessons.yaml` and the items with their specs, through one `store.load`; it is memoised per board
revision, warmed by the background pass, and re-read by the page on the tags `charter`, `items`,
`releases`, `lessons`, `sprints` and `milestones`. A missing releases or lessons file reads as empty; an unreadable one is
an error. Nothing is stored. See [the monitor](/p/kanbanr/docs/file/design/components/monitor.md).

## How the plan is read ([FTR-061](/p/kanbanr/feature/FTR-061))

`kanbanr plan` and the Plan page's Flow panel read `GET /projects/{p}/plan/flow`, which
`forecast::plan` answers from the task graph ([FTR-060](/p/kanbanr/feature/FTR-060)), the sprints and
releases, and the task log (`tasklog/`). The task log is written by the task write itself:
`set_task_state_on` queues an event and `flush` appends it in the same commit, with any tokens,
cost, model and build totals the agent reported (`task state … completed --tokens --cost-usd
--model`; the CLI adds the build log's totals for the task since it went In progress). Nothing is
stored from the plan: it is simulated on each read, memoised per board revision like any core GET,
and the watcher tags a `tasklog/` change `tasklog` so the panel re-reads. Forecasts are hours from
now; the only dates in the answer are a running sprint's end and a release's `target`, both set by
a person. The rules are in
[the plan and its forecast](/p/kanbanr/docs/file/design/components/plan-forecast.md).

## How builds share the machine ([FTR-062](/p/kanbanr/feature/FTR-062))

Beside the board's writes, agents' builds go through `kanbanr build run -- <cmd>`: a ticket in the
machine's queue (critical-path tasks first), a slot lock, the build environment and the project's
sccache server, then one row appended to the repository's build log
(`<git-common-dir>/kanbanr/builds/<day>.jsonl`), never to the board. `kanbanr build check` picks the
checks a change needs. A finished branch is queued with `kanbanr build queue add`; `queue run`
merges a batch onto the target's tip in its own worktree, checks it, and moves the target through
`kanbanr move` (the git model's integrate merge) or a fast-forward; it never pushes. When a task
completes, the CLI copies its build totals into the board's task log
([FTR-061](/p/kanbanr/feature/FTR-061)). The rules are in
[build coordination](/p/kanbanr/docs/file/design/components/build-coordination.md).

## Who may write, and through which path

A write reaches the board by one of two paths, and each has its own question about who is asking.

- **Through the CLI**, the single writer. Whether a scope governs the process depends on who is
  calling ([DEF-027](/p/kanbanr/feature/DEF-027)).
- **Through the monitor**, only when it was started with `--allow-writes`. Whether it may start,
  and which pages may write, is set at start ([DEF-026](/p/kanbanr/feature/DEF-026)).

### The monitor's write path

```mermaid
flowchart TD
  S["kanbanr serve --allow-writes<br/>or review --ui"] --> B{"bind is loopback?"}
  B -->|yes| G
  B -->|no| A{"--allow-remote-writes or<br/>KANBANR_ALLOW_REMOTE_WRITES?"}
  A -->|no| X["refuses to start<br/>(before anything binds)"]
  A -->|yes| W["starts with a WARNING"]
  W --> G["write guard on every request"]
  G --> H{"Host answered for?"}
  H -->|no| R1["refused"]
  H -->|yes| T{"token matches?"}
  T -->|no| R1
  T -->|yes| O{"Origin is http://host<br/>or in KANBANR_ALLOWED_ORIGINS?"}
  O -->|no| R1
  O -->|yes| OK["write goes through dispatch"]
```

- **Start-up refuses a reachable address.** With writes on, `origin::bind_refusal` refuses a bind
  that is not loopback (`127.0.0.0/8`, `::1`, `localhost`) unless the person accepts it with
  `--allow-remote-writes` or `KANBANR_ALLOW_REMOTE_WRITES=1`. Names other than `localhost` are
  never resolved, so they count as reachable. The refusal is raised in `kanbanr_server::run_with`
  before the monitor creates a folder, watches or binds, and `kanbanr serve` exits non-zero with the
  text. A read-only monitor starts on any address as before, and the flag without `--allow-writes`
  does nothing. `kanbanr review --ui` has no flag, so a reachable `KANBANR_BIND` is refused there
  unless the variable is set. When the person did accept, the monitor prints a WARNING naming how.
  Why: the page, and with it the write token, goes to anyone who can load it
  ([ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md)).
- **A write must come from the monitor's own page.** The guard (`origin.rs`, from
  [DEF-024](/p/kanbanr/feature/DEF-024)) needs an answered Host, the page's token, and an Origin
  that is `http://<host>`. `KANBANR_ALLOWED_ORIGINS` adds full origins (a comma-separated list of
  `http://` or `https://` origins with no path) so a monitor behind a TLS-terminating proxy can take
  writes. Nothing is inferred from the request: `X-Forwarded-Proto` is never trusted. A named origin
  widens only the Origin comparison; the Host check and the token still apply. The hosts the proxy
  sends go in `KANBANR_ALLOWED_HOSTS`. The proxy must authenticate: the token shows a write came
  from the monitor's page, not who the person is.
- **Both settings are read once, at start.** A bad `KANBANR_ALLOW_REMOTE_WRITES` or
  `KANBANR_ALLOWED_ORIGINS` value stops the start and the message names the value. The start line
  lists `writes accepted from:` each answered host and each named origin. The token is never logged.

### The CLI's write path: who is calling

A scope governs the agent it was issued to. It never governs the coordinator or the person, wherever
their shell stands. `agentscope::Caller` says who is calling:

| Caller | How it is known | Governed by a scope? |
|---|---|---|
| `Person` | A process with no `CLAUDECODE` in its environment (a terminal the person opened) | No |
| `Coordinator` | A hook call (Bash guard, docs guard, capture) whose payload has no `agent_id` | No |
| `Agent` | A hook call whose payload has an `agent_id` | Yes |
| `Session` | A process inside Claude Code that is not a hook (a `kanbanr` command, a git hook) | Yes, as before |

```mermaid
flowchart TD
  C["a command, hook call or commit"] --> Q{"caller"}
  Q -->|"Person / Coordinator"| U["unscoped: runs"]
  Q -->|Session| S{"scope in the worktree"}
  Q -->|Agent| S
  S -->|live| L["Scoped: boundaries apply"]
  S -->|"revoked or expired"| D{"caller"}
  D -->|Session| U
  D -->|Agent| N["every tool call denied"]
  S -->|"agent-* worktree, no pointer"| P["refused: claim or ask for a scope"]
```

- **Resolution takes the caller.** `agentscope::resolve` and `resolve_with` return `Unscoped` for a
  caller scopes do not govern. A revoked or expired scope stops its own agent: its next tool call is
  denied by the Bash guard through `agentscope::dead_scope`. It frees every other shell, so revoking
  a scope no longer traps the coordinator in the agent's folder. A live scope, and an `agent-*`
  worktree with no pointer, are refused as before. A board inside the temporary directory that holds
  no scope is not governed (`is_governed_board`).
- **Tidy and a scope left in force** ([DEF-096](/p/kanbanr/feature/DEF-096)). `kanbanr git tidy`
  (`gitdrift::tidy_candidates`) skips a branch a live scope holds (`ScopeHold { scope, item }`,
  built by `tidy_scan` from every scope not Revoked or Expired) only while the scope's item is
  unfinished or not on the board. Once the item is finished the hold is ignored: its merged branch,
  or its agent branch merged into main, is listed with `held_by`, and the CLI adds "(scope {id} is
  still in force for {item}, which is finished: revoke it with kanbanr scope revoke {id} --reason
  "{item} finished")". Tidy never revokes a scope, and neither does the Completed move or the cut;
  a branch still checked out in a worktree is skipped first, whatever its item's status.
- **The CLI's own gate** (`outside_core_refusal`, `git::agent_pusher`, the push check) refuses
  `hooks install`, `identity`, `claude sync` and a push only for a governed caller, so the person's
  terminal in an agent worktree works.
- **The Bash guard decides by caller** (`bash_guard_decision`). An `Agent` is held to its scope's
  boundaries, and stopped outright when its scope is dead. A `Coordinator` is not scope-checked but
  is kept out of agent worktrees: a `kanbanr` or `git` command that would run inside one is denied
  with the way out ("`cd` to the project folder, look inside with `git -C <path>`"), and so is a
  top-level `cd` or `pushd` into one. A command that only leaves, a subshell and `git -C <path>` pass.
  An agent may not set or unset `CLAUDECODE` or `KANBANR_CALLER`. The docs guard skips its agent
  block for the coordinator. The refusal texts for a dead or unbound scope end with a sentence for a
  reader who is not the agent.
- **An agent may work on a temporary board** ([DEF-015](/p/kanbanr/feature/DEF-015)). One rule decides what that is: `agentscope::is_temporary_board` names a board inside the temporary directory (`$TMPDIR`, else `/tmp`, the directory itself included) that holds no scopes. The guard, the CLI and the brief all use it. A real board, or a copy that holds scopes, is still refused, and a board whose `projects` folder can't be read counts as governed, so the check fails closed. The guard resolves `$TMPDIR` in a command, and refuses a command that sets `TMPDIR`, `KANBANR_DATA_DIR` or `KANBANR_PROJECT` itself.
- **A scope bound to a worktree has no claim step** ([DEF-023](/p/kanbanr/feature/DEF-023)). Its brief says it is already bound and names the worktree and, for a build scope, the branch.
- **The capture hook finds its board from the project folder.** It uses `CLAUDE_PROJECT_DIR`, then
  the payload's `cwd`, then the process folder, and reads the `.kanbanr` marker there for the data
  folder and project. Flags and `KANBANR_DATA_DIR` / `KANBANR_PROJECT` still win. The revision
  stamped on evidence is still the `cwd`'s HEAD. The coordinator's run records every tracked test
  result, unscoped and not "by the agent". An agent's run records only its scope's own item, and
  nothing once its scope is dead (`capture_plan`).
- **Issuing needs the hooks that tell callers apart.** `scope issue` refuses unless the Bash guard,
  the Write/Edit guard and the capture hook are registered (`hooks::identifying_hooks_registered`,
  sent as `claude_hooks_ready`). Without them a revoked scope would stop nobody.
- **The limit.** The distinction rests on `CLAUDECODE` and the payload's `agent_id`, which an agent
  could forge from a shell it controls. This is a fence against accidents, not a hostile agent. Where
  Claude Code does not send `agent_id`, a sub-agent's calls read as the coordinator's; the CLI and git
  hook refusals for commits, board writes and pushes do not depend on it.

Items: [DEF-026](/p/kanbanr/feature/DEF-026), [DEF-027](/p/kanbanr/feature/DEF-027). Why a guard
steps aside when it cannot tell: [ADR-0004](/p/kanbanr/docs/file/decisions/0004-a-guardrail-that-cannot-run-steps-aside.md).

## When a Claude override is ratified, and what the cut does with untested work ([DEF-043](/p/kanbanr/feature/DEF-043))

A move past a gate with `--override` is Claude's to make and the person's to answer. Until they
do, the board shows it and the release waits.

```mermaid
flowchart TD
  M["move with --override"] --> O["front end stamps origin<br/>on the move and batch routes"]
  O --> H["Transition: override, origin"]
  H --> Q{"origin conversation or delegated,<br/>no ratified event after it?"}
  Q -->|no| N["nothing to ask<br/>(person's own, or no origin)"]
  Q -->|yes| P["open override"]
  P --> R["Review page asks;<br/>bypass gap 'override not ratified'"]
  P --> S["ship_to refuses:<br/>cut preview 'does not ship',<br/>Promote to main waits"]
  R -->|"person ratifies"| C["ratified event closes it"]
  C --> N
  U["release cut"] --> L{"a shipping requirement<br/>with tests, none green?"}
  L -->|no| K["cut"]
  L -->|yes| A{"person accepts exactly<br/>that list?"}
  A -->|no| X["refused: names the list"]
  A -->|yes| K
  K --> Z["StageChange.accepted_untested;<br/>notes: Not verified in this release"]
```

- **The origin is stamped, not asked.** `origin::from_body` names where a move came from, as for a
  verdict. The move and batch routes now take it, and `move_feature_gated_as` writes it on the
  history entry only when there is an override.
- **Open means unanswered.** `readiness::open_overrides` lists the entries with an override reason
  and origin `conversation` or `delegated`, made after the newest approval event whose verdict is
  `ratified`. An entry with no origin is never open, so an older board gains no queue. The
  person's own override from the terminal or the monitor is their decision already.
- **It is asked and it holds.** The Review queue entry gains `overrides` and reads as unratified
  while any is open, even on an item that is live or finished. The `bypass` check gives a gap for
  each, on an agreed item (an unagreed one is asked by "started without approval"). `ship_to` refuses
  an item with one, so the cut preview and the plan's finished and merged checks hold the release.
  Ratifying closes them all and the item ships.
- **The cut asks about untested work.** `releases::untested` lists what ships with tests and none
  green. The plan's `untested_accepted` holds until the person accepts exactly that list, and
  `cut_as` refuses otherwise. Tests that wait for a stage after the cut are not on it. The
  acceptance goes on the `StageChange` and the notes. Earlier stages hold on `later_tests_green`
  instead, for tests checked there or before.
- **Verdicts stay the person's.** The acceptance is part of the person's cut, so no decision record
  changes ([ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md),
  [ADR-0017](/p/kanbanr/docs/file/decisions/0017-shipping-is-recorded-as-the-user-s-confi.md)).

Item: [DEF-043](/p/kanbanr/feature/DEF-043). The checks are in [Process as configuration](/p/kanbanr/docs/file/design/process-as-configuration.md); the keys in [Data model](/p/kanbanr/docs/file/design/data-model.md).

## How a decision is taken in the conversation ([FTR-035](/p/kanbanr/feature/FTR-035))

In `conversation` mode ([ADR-0029](/p/kanbanr/docs/file/decisions/0029-a-decision-taken-in-the-conversatio.md)) the person decides an item's verdict by answering a question Claude asks in the session; the answer is carried to the write path as a one-time **pass** that a hook makes, never as anything Claude says.

```mermaid
flowchart LR
  Q["kanbanr decisions question<br/>prints the tagged question"] --> A["Claude asks it<br/>(AskUserQuestion)"]
  A --> M["PreToolUse hook:<br/>kanbanr decisions asked<br/>marks it, or refuses one<br/>the agent answered itself"]
  M --> P["the person answers"]
  P --> H["PostToolUse hook:<br/>kanbanr decisions heard"]
  H -->|"approving option, valid tag"| S["passes::issue: writes<br/>.git/kanbanr/passes/P-id.json<br/>(15 min)"]
  H -->|"anything else"| N["context line: nothing recorded"]
  S --> C["Claude runs the verdict command<br/>--rev REV --pass P-id"]
  C --> G["write::judge: origin::verdict_refusal<br/>-> decisions::authorize -> Heard"]
  G --> W["apply_as: body gains heard,<br/>commit trailer Kanbanr-Pass,<br/>pass consumed in the lock"]
```

- **The question** is printed by `kanbanr decisions question <approve|ratify|signoff> <CODE> [<name>]`
  (refused outside conversation mode, or when nothing could be decided): text, header and two
  options (the approving label and "Not yet"), ending in a tag
  `[kanbanr approve <CODE> --rev <REV> --project <P>]` that is the command the pass stands in for.
  `passes::parse_tag` accepts only that exact token grammar in the last bracket group.
- **The marker** ([DEF-126](/p/kanbanr/feature/DEF-126)): `kanbanr decisions asked`, a PreToolUse
  `CLI_HOOKS` row on `AskUserQuestion`, sees the agent's call before the question is shown
  (`passes::seen`). A tagged question the agent already answered is denied there; any other tagged
  question leaves a one-time marker, `<git dir>/kanbanr/passes/asked/<tool_use_id>.json`, holding the
  questions as asked. The marker is needed because Claude Code also writes the person's own choice
  into the PostToolUse payload's `tool_input.answers`, so that field no longer tells who answered,
  and the session transcript records the call only after the answer hook has run.
- **The hook** (`kanbanr decisions heard`, PostToolUse on `AskUserQuestion`) reads the payload and
  `passes::listen(payload, marker)` judges it purely, with the marker `passes::take_marker` found and
  removed for the payload's `tool_use_id`. It hears nothing when the payload is not a PostToolUse on
  AskUserQuestion, comes from a sub-agent (`agent_id`), or has no marker holding that question (a
  question answered by a hook, as a walkthrough run answers, never makes a pass); for a tagged
  question it says why in one line. For each single-select tagged
  question, the answer is `Answered` when its trimmed text equals the verdict's approving label and
  that label was among the options; any other answer is `Declined`. As built, when one payload holds
  both kinds only the approved ones are acted on; a payload with no approval reports each declined
  one ("nothing is recorded, nothing is pending"). The hook never blocks and never exits non-zero.
- **The pass** is a file in the board's **git directory** (`<git dir>/kanbanr/passes/<id>.json`),
  not board data: `git status` and `is_clean` never see it and no commit carries it. `passes::issue`
  refuses quietly (answering with the reason) when the mode is not conversation, the item does not
  exist, the sign-off name is not one a gate asks for, there is nothing to ratify, the tag's rev
  differs from the definition's `content_rev()`, or the question is over 2,000 characters. It stores
  project, code, verdict, rev, the question and answer, tool-use and session ids, and a 15-minute expiry.
- **Taking it.** The verdict command carries `--pass <id>`. Under the board lock `write::judge` loads the
  named pass (unexpired) into the `DecisionContext`, and `decisions::authorize`'s conversation rows
  accept it only if the project is in conversation mode and the pass names this project, code and
  verdict and the body's `--rev` equals the pass's. `apply_as` stamps the body with `heard` (question,
  answer, pass id, when heard, tool-use and session ids), keeps `origin: conversation` with the
  person's commit identity as `by`, adds the `Kanbanr-Pass` trailer beside `Kanbanr-Origin`, and
  consumes the pass inside the lock, also when the answer was already recorded; a failed removal is
  a warning, never a failed verdict. `Store::approve_feature_as`, `ratify_feature_as` and the two
  sign-off functions take `heard` as a trailing argument.
- **Leaving the mode** drops every pass of the project (`passes::clear`). The Bash guard refuses
  `decisions heard` for every caller and any non-reader command naming `kanbanr/passes`; `--pass` is
  the coordinator's, like `--under`; the Write guard refuses a pass file and Claude Code's settings
  files (a registered PreToolUse hook could pre-answer a question). `hooks status` warns of a
  PreToolUse hook on `AskUserQuestion` other than the walkthrough's. A verdict refused in conversation mode points to
  `decisions question` instead of the Review page. The person-only routes still accept the monitor
  and terminal in every mode.

## How an earlier code still reaches its item ([FTR-056](/p/kanbanr/feature/FTR-056))

A rename keeps the old code in the item's `aliases` (a list in the item file, mirrored in
`index.yaml` rows), and a code names one item for ever ([ADR-0027](/p/kanbanr/docs/file/decisions/0027-a-code-names-one-item-for-ever.md)). Every reader resolves through `aliases::find` and `aliases::current`:

- `Project::feature` and `feature_mut` fall back to aliases, so dispatch, `feature show`, `kanbanr why`,
  readiness and the verdict routes all take an earlier code and act on the current one (a write
  records the current code; a sign-off pins under it); `refs::BoardIndex` links `/p/{p}/feature/<ALIAS>`
  to the item.
- Commit attribution: `docdrift::item_changes` and the one shared `items_changes` log grep the
  trailer for every code of the item and attribute each commit to its current code; activity,
  prepared records, release membership, agent scope, spec pins and the sprints'
  report and velocity compare through the item's codes. The monitor's compact index carries
  `aliases`, so a page opened at an old code resolves.
- **Writes**: `edit_feature` resolves the code first, refuses a taken one (`CoreError::CodeTaken`,
  HTTP 409, message shown as it is), keeps the old code in `aliases` and rewrites dependencies
  board-wide (other projects' qualified dependencies resolve through the alias). New codes are
  allocated past every code ever used (`aliases::taken`).
- **Recode**: `GET /projects/{p}/recode` returns the plan (each mismatched item and the code its
  kind's next number gives it, with a revision); `POST` applies it as one write, as `Verdict::Recode`
  (the person's, refused to Claude in every mode), or through a prepared `recode` record the person
  confirms from the Review page's `recode` group. `doctor` checks the set of codes.

## How a doc's query blocks are answered, and a release's views are saved ([FTR-016](/p/kanbanr/feature/FTR-016))

katalogr is a separate program kanbanr asks over loopback HTTP and, at a release's cut, over a child
process; kanbanr never writes to its data and a missing katalogr is a state, never an error
([ADR-0014](/p/kanbanr/docs/file/decisions/0014-code-intelligence-is-linked-by-a-contrac.md)).

```mermaid
flowchart LR
  D["GET /docs/views?path="] --> B["find_query_blocks:<br/>katalogr-query fences, parse each"]
  D --> P["position::read_position of the daemon's repository"]
  B --> V["Client::view: GET /api/v1/views/op?args&at=&consistency=wait"]
  P --> V
  V --> K["DocViews: per block, a view or a one-sentence reason"]
  T["release tag (promote)"] --> Sn["snapshot_at_tag: katalogr view snapshot<br/>(child, snapshot_secs)"]
  Sn --> St["store_snapshot: docs/releases/V/views/<br/>(refuses a file holding an absolute path)"]
  St --> R["Release.snapshot: saved or skipped + reason"]
```

- **Settings** (`katalogr::Settings::from_env`, read per call): `KANBANR_KATALOGR_URL` (default
  `http://127.0.0.1:7878`), `KANBANR_KATALOGR_TIMEOUT_SECS` (3), `KANBANR_KATALOGR_BIN` (`katalogr`
  on PATH), `KANBANR_KATALOGR_SNAPSHOT_SECS` (120); the daemon's `--katalogr-url` overrides the URL.
- **Reading a doc's blocks.** The grammar is the shared contract (`fixtures/contract/query-block-v1.md`,
  nine ops). `GET /projects/{p}/docs/views?path=` (in `reads_code_repo`) finds the doc's blocks,
  parses each (`QuerySpec::parse`, the reason for one that does not), reads the position of the
  daemon's repository with FTR-003's `read_position`, and asks katalogr once per block at that
  position, waiting for it to be current. The answer carries the position, katalogr's state
  (`Ready`, `Absent`, `TooOld`: judged from `GET /api/v1/meta` by capability name) and, per block, the
  view or why there is none (absent, too old, position unavailable (409), refused, over the cap). An
  exact answer needs a valid view id; one that is not exact is drawn as "not exact". `GET /projects/{p}/katalogr`
  answers the state alone; `kanbanr katalogr status` prints it. A doc write returns
  `query_block_warnings` for a block that does not parse, and `doctor` reports them.
- **At the cut.** `ReleasePlan.warnings` carries one sentence (`cut_warning`: not installed; no query
  blocks; or "tagging saves the system views of N query block(s)"). When `promote` tags, after the tag
  `snapshot_at_tag` runs `katalogr view snapshot --docs <docs> --at <tag commit> --out <temp>` as a
  child with fixed arguments within `snapshot_secs` (killed on timeout), reads its `index.json`,
  and `store_snapshot` copies its flat files into the board's `docs/releases/<V>/views/` through
  `write_doc_bytes`, refusing any file whose bytes hold an absolute path of the repository, the docs
  or the temp folder (a public board may receive it). The result is `Release.snapshot` (state `saved` or
  `skipped` with the reason, the folder, the position, the repos named, the block and view counts);
  the same board write saves it and a failed save removes the folder, and whatever happens the tag
  stands and the promotion goes on. The plain cut (no tag) records a `skipped` snapshot saying there
  was no tagged commit. `ship_release` appends a "System views" section to the notes naming the folder
  and the repos to check before pushing a public board.
- No board schema change: `snapshot` is optional, an older binary keeps it in `extra`.

## How a test's duration is recorded and read ([FTR-058](/p/kanbanr/feature/FTR-058))

Capture keeps what a run says about time as well as pass or fail.

- **Readers** (`evidence::parse_timed_results`, each reading `Timed { passed, ms }`): the chain above
  with `read_nextest` (nextest's `PASS [ 0.006s] (2/4) binary test` lines, a `SLOW` line owned and
  unproven, name by `board_name(binary_id, test)`), Playwright's `(N ms|s)` suffix and Vitest's
  trailing `Nms`; cargo integration tests get their file as a prefix from `Running tests\<file>.rs`
  (either path separator). `parse_results` is the same chain without durations. A JUnit report
  (`kanbanr capture --junit <file> [--rev <rev>]`, the path `make ci`'s `capture_kept_run` takes after a clean run) is read by
  a bounded hand-written reader (`parse_junit`: refuses `<!DOCTYPE` and `<!ENTITY`, input over 64 MiB).
- **The write.** `plan_capture` emits a `test.state` op for a tracked, non-manual test whose state or
  revision changed, and also, when it has a duration and nothing changed, one carrying `ms`. In
  `Store::apply_batch`, a duration becomes a `TimingRow` in `Pending.timings`; the item is persisted
  (and activity logged) only when the stored state or `checked_rev` changed. `flush` writes one
  file `timings/<UTC stamp>-<sha7>.yaml` (`timings::write`: at, rev, and the rows) before the item
  files, in the same commit; a dry run writes nothing. A run file holds only tracked tests, and for a
  build agent only its own item's. Timings are not on `TestRef`, so no definition revision moves.
- **The read.** `GET /projects/{p}/timings?code=` (`timings::last_view`: each test's newest row) and
  `GET /projects/{p}/timings/report?top=` (`report_read`: slowest, and slowed most since the newest
  shipped release, with no comparison when none has shipped). Every read is bounded
  (`TIMINGS_WINDOW = 50`): the run files since the baseline release plus the one at or before it, or
  the newest 50 when there is no baseline; a test not timed inside the window reads "no timing yet".
  The CLI shows ` · 4 ms` on `feature show`'s tests, a "slowest test" line on `check <CODE>`, and
  two tables on `report --tests`; the item page shows the same muted text after the test name, read
  through the shared cache with the `timings` tag.

## How the first build waits for the system baseline ([FTR-006](/p/kanbanr/feature/FTR-006))

Design is kept at three levels ([ADR-0028](/p/kanbanr/docs/file/decisions/0028-design-is-kept-at-three-levels-and.md)); the system level is accepted once, by the person, before the first item enters the build role.

```mermaid
flowchart LR
  I["catalog baseline init<br/>(system-baseline.yaml + method part)"] --> A["state: Awaiting"]
  A --> PR["Claude: prepare system-baseline<br/>(prepared record, rev = pins rev)"]
  PR --> RV["Review page: group system-baseline<br/>(first in the order)"]
  RV --> AC["person accepts: POST catalog/baseline/accept<br/>(a verdict route, person-only in every mode)"]
  AC --> PN["pins each applying system row's source by hash"]
  PN --> OK["state: Accepted"]
  OK -->|"a pinned source changes"| CH["state: Changed: Warning gaps, never blocking"]
  OK --> G["gate system_baseline_accepted passes<br/>on a move into the build role"]
```

- **State is derived** (`systembaseline::state`, never stored). No file: `NotInitialised`; a file with
  no acceptance: `Awaiting`; otherwise `pins_now` (one pin per applying system row, `rev` = the hash of
  a board doc's, repository doc's or folder's bytes, or of a generator's canonical JSON through
  `catalog::generate`; a `katalogr:` or enforced source has an empty `rev` and is listed, not pinned)
  is compared with the latest acceptance's: any differing, new or missing row makes `Changed`.
  `can_accept` is false while a written source is missing, naming the rows.
- **The gate.** `Check::SystemBaselineAccepted` is loaded into `Context.system_baseline` only when an
  effective gate names it, so a project without the part pays nothing. `NotInitialised` and `Awaiting`
  give one blocking gap each (naming `kanbanr catalog baseline init`, or the Review page and
  `prepare system-baseline`); `Changed` gives one Warning per changed row; `Accepted`, an exempt item,
  and no gate asking give none. The part (`method::Part::SystemBaseline`, on the build role) lands in a
  new project's config; an existing project opts in with `catalog baseline init` or
  `config method --on system-baseline`. `Check::DesignSections` is judged wherever a gate asks for the
  Design, per item kind (`design::required_sections`: a feature needs Design, Implementation tasks and
  Affects docs; a defect Design, Cause, Fix and Affects docs; and so on).
- **Accepting.** `accept` recomputes the pins, refuses if `!can_accept`, appends an `Acceptance`
  (time, by, origin, note, the prepared record, the pins and their `rev`), and never rewrites an
  earlier one. `Verdict::AcceptSystemBaseline` is the person's in every mode; no delegation covers
  it; the Claude refusal names `kanbanr prepare system-baseline`. The three routes
  (`GET /projects/{p}/catalog/baseline` returning `SystemBaselineReview`, `…/init`, `…/accept`)
  answer from state without a repository; a prepared record's `rev` and staleness read the state
  without one, so an edit of a repository doc alone does not stale it, though accept still pins it
  and refuses ("changed since you looked") when the accept names a `rev` that no longer holds.
- **Review.** The Review entry for an item at `design-review` lists the baseline rows its `affects_docs`
  and `affects_views` change (`system_baseline_rows`, `views_changed`); the `system-baseline` group is
  shown while the state is `Awaiting` or a record is open. `watcher::tags_for` tags `system-baseline.yaml` as `catalog`.

## How a position is read and a view answered

`kanbanr position`, `kanbanr view docs` and the daemon's `GET /projects/{p}/position` and `GET /projects/{p}/views/docs` answer for one position of the code repository ([FTR-003](/p/kanbanr/feature/FTR-003); [ADR-0014](/p/kanbanr/docs/file/decisions/0014-code-intelligence-is-linked-by-a-contrac.md) decision 4). They read the repository and the board and write nothing ([ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md)).

```mermaid
flowchart LR
  C["kanbanr position / view docs<br/>GET …/position, …/views/docs"] --> R["the repository root<br/>(the daemon's, or the CLI's folder)"]
  R --> P["read_position: ls-tree -z, ls-files --others,<br/>diff-index --cached; raw bytes hashed in-process"]
  P --> Q{"--at / at= given?"}
  Q -->|"no, or the live text"| L["Resolved::Live"]
  Q -->|"a clean commit the repository has"| O["Resolved::Commit<br/>read from objects, nothing checked out"]
  Q -->|"otherwise"| U["PositionUnavailable<br/>exit 6 / HTTP 409, names the live position"]
  Q -->|"not a position"| B["bad position<br/>exit 2 / HTTP 400"]
  L --> V["docs_view: tree_at, read_at<br/>(disk only while the blob id still matches)"]
  O --> V
  V -->|"position moved"| P2["read the position once more"] --> V
  V -->|"moved again"| N["exact: false, no view_id,<br/>warning: the checkout changed"]
  V -->|"every byte exact"| I["view_id(positions, facts_version(board HEAD, facts rev), query)"]
  I --> A["answer_bytes: one serialisation for --json,<br/>the daemon's body and every comparison"]
```

- **The position comes first.** `position::read_position(root, repo)` lists the HEAD tree, the untracked not-ignored paths and the staged-new paths with git plumbing (`-z` records, NUL boundaries) and hashes each path's raw bytes in-process as a git blob; every path whose bytes differ from HEAD, or that HEAD lacks, becomes a line `<path>\0<blob id or ->`, and the sorted lines are SHA-256'd into the dirty part. Staging, file modes and `git status`'s filters never enter; a submodule's gitlink is skipped. `repo` is the board's project id (the folder name when `kanbanr position` runs with no board, said on stderr).
- **`--at` is a position text.** `position::resolve_position(root, repo, at)`: no text or the live text → the live state; a clean position whose commit `rev_parse` finds → that commit, every read through `read_at` goes to objects and nothing is checked out; anything else → `CoreError::PositionUnavailable { wanted, available: [live] }`, which the CLI prints and exits 6 (`{"error":"position-unavailable","wanted":…,"available":[…]}` with `--json`) and the daemon answers 409 with the Display text. Text that is not a position is refused before any git call: exit 2 in the CLI, 400 from the route. A dirty position is answerable only by the checkout still in that state: old uncommitted bytes cannot be rebuilt (katalogr's rule too).
- **Exact or not.** `views::docs_view_live` builds the view from `tree_at` and `read_at`; a file read from disk whose blob id no longer matches is "position moved", never a silent mix. On that it reads the position once more and builds again; a second failure answers `exact: false`, `view_id` absent, the last position read, and the warning "the checkout changed while the view was read; try again". The CLI prints each warning as `warning: …` on stderr and `--json` carries them in `warnings`.
- **The ID.** Only an exact answer gets one: `v1-` plus the first 32 hex of the SHA-256 of the key-sorted compact JSON of `{facts, positions, query{args, op}, view_format: 1}` (CD-3; the shared vector pins it). `facts` is `views::project_facts(store, p)` = `facts_version(git::head_commit(board data dir) or "none", facts_rev)`, with `facts_rev` `""` until [FTR-005](/p/kanbanr/feature/FTR-005)'s record exists. So the same question at the same position with the same board commit repeats its ID; a different position, question, board commit or facts record gives another; the binary's version never enters.
- **The daemon.** Both routes are in `reads_code_repo`, so they get the repository the daemon was started in; started without one they answer 409 "position … is not here: no checkout on this machine". `only_params` refuses a query key outside `root`, `max-nodes`, `at` as 400, so a misspelt argument cannot become a default. `core_err` maps every `CoreError` through `status()` as before; `PositionUnavailable` is the one new arm (409).
- **No board write, no lock, no clock.** The body holds repo-relative paths only; the tests check it against the scratch root, the temporary directory, the host name and the year.

## How a repository doc is read at a picked position ([FTR-004](/p/kanbanr/feature/FTR-004))

A **pick** names a position the way a person thinks of it: `main`, `worktree`, an item code, a
sprint code, a release version, or a commit (`picks::parse_pick`, whole-string matches in that
order). `picks::resolve` turns it into a `Picked`: the position, whether it is read from git or
from disk, the banner's `label` (`FTR-004 · feat/FTR-004-read-docs @ 1a2b3c4`, `v0.6.0 · tag v0.6.0
@ 9fe1d20`) and `resolved_from`, the rule it used. An item resolves to its recorded merge commit,
else its one branch's tip, else the merge on main whose `Refs:` trailer names it; a sprint to its
recorded closing commit, its tag or its branch; a release to its tag commit, its tag or its branch;
a commit the repository lacks is `PositionUnavailable` (409, exit 6). `repodocs::read`, `tree` and
`read_bytes` then read through FTR-003's `read_at` and `tree_at`: a missing file says whether main
has it, a moved position is an error naming the path, and nothing is written or checked out.

Surfaces: `GET /projects/{p}/positions` (the picker's list), `…/positions/resolve?at=`,
`…/repo-docs?at=` (the `docs/` tree), `…/repo-docs/content?path=&at=` (the banner and the text in
one answer) and `…/repo-docs/raw?path=&at=`, all in `reads_code_repo`, `at` absent meaning main;
`kanbanr doc show <docs/path> --at <pick>`; and the monitor's `/p/{p}/repo/<path>?at=` page with
the position picker, reached from Docs. A relative `docs/` link in a spec is a `Ref::RepoDoc`, not a
board doc: the monitor links it at the item's position, and doctor's `scan_repository_links`
reports one that is not in the code repository at the item's position (at main for an item with no
branch yet).








