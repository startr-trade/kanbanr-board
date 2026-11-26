# Data model

Everything is human-readable files under `data/projects/<name>/`:

| File | Holds |
|------|-------|
| `config.yaml` | statuses, allowed transitions, displayed/no-op states, the lighter `paths` a kind may take ([FTR-019](/p/kanbanr/feature/FTR-019)), and the project's optional `repository` — the code repository it tracks, as `url` (the git remote as recorded) and `private` (written only when true: the board README then names the repository and never links it); absent unless recorded, and kept through `extra` by an older kanbanr ([DEF-053](/p/kanbanr/feature/DEF-053)) |
| `features/<Status>/<CODE>.yaml` | an item's metadata, filed under its status folder (`Planned/`, `In Progress/`, `Completed/`); the code's prefix says its kind (`FEAT-`, `DEF-`, `FTR-`); `aliases` (its earlier codes, oldest first, directly after `code`; see [Earlier codes](#earlier-codes-ftr-056)) |
| `features/<Status>/features-spec/<CODE>.md` | the item's specification, beside its metadata; both move together when the status changes |
| `milestones/MS-*.yaml` | a milestone and its `depends_on` (a DAG) |
| `sprints.yaml` | the sprints; one that has not started can be edited or removed, one that has is a record ([FTR-022](/p/kanbanr/feature/FTR-022)). A sprint stored `active` whose first day is ahead reads as planned. Starting it moves its dates to today and keeps its length; nothing else rewrites a sprint's dates ([DEF-041](/p/kanbanr/feature/DEF-041)). A sprint may state its capacity as `lanes` and `build_slots` (each omitted when none), and keeps unknown keys in `extra` ([FTR-061](/p/kanbanr/feature/FTR-061)) |
| `releases.yaml` | the releases; one that is only planned and holds nothing can be removed ([FTR-022](/p/kanbanr/feature/FTR-022)). Each release records `notes_path`, the code-repository path its notes were first written to, and is read there from then on, whatever the notes setting says later ([DEF-036](/p/kanbanr/feature/DEF-036)), and `branch_adopted` (omitted when false) when its branch already existed at exactly the tip of the line kanbanr would make it from and the promotion adopted it rather than made it; `release undo` keeps an adopted branch ([DEF-071](/p/kanbanr/feature/DEF-071)). A release that was tagged also records `snapshot` ([FTR-016](/p/kanbanr/feature/FTR-016)): `state` (`saved` or `skipped`), `dir` (the docs folder holding the views, `releases/<V>/views`), `at` (the tag's commit), `repos` (the repositories the stored views name, for the person to check before a public board is pushed), `blocks`, `views` and a `reason` when skipped. It is set by the promotion that tags and never rewritten; an older kanbanr keeps it in `extra` |
| `pins/<CODE>/<rev>.md` | the text of a spec as a design sign-off saw it, named by its hash and written once ([FTR-023](/p/kanbanr/feature/FTR-023)) |
| `activity/<date>.yaml` | the per-project changelog, one file per day, appended in order |
| `events/<date>.yaml` | the notification event log, one file per day |
| `tasklog/<date>.yaml` | every task state change, one file per day, appended and never trimmed: `at`, the task (`item`, `todo`, `task`), `from`, `to`, and when an agent reports them `tokens`, `cost_usd`, `model` and `build` (`runs`, `red`, `run_ms`, `wait_ms`, from the machine-local build log). Written in the same board commit as the task's state; a state set to what it already is writes nothing ([FTR-061](/p/kanbanr/feature/FTR-061)) |
| `planning/PD-<n>.yaml`, `planning/PD-<n>.outcome.yaml` | a planning decision the person recorded on a page (`action`: `into-sprint`, `into-release` or `out-of-sprint`; `target`; up to 50 `items`; `by`; `origin`, stamped by the front end; `at`; an optional `note`) and its outcome (`carried` or `declined`, `by`, `origin`, `at`, a `reason`, required to decline, and the `nearest` valid move); each written once and never rewritten, `n` one more than the highest under the lock; the state (`pending`, `carried`, `declined`) is derived when listed ([FTR-049](/p/kanbanr/feature/FTR-049), [ADR-0026](/p/kanbanr/docs/file/decisions/0026-a-planning-decision-is-the-persons.md)) |
| `charter.yaml` | purpose, goals, non-goals and stakeholders; absent means no charter |
| `lessons.yaml` | what the project learned, with confidence that decays |
| `scopes.yaml` | the agent scopes issued, oldest first, never trimmed |
| `gates/<name>/<time>-<sha7>.yaml` | one recorded gate result (a CI verdict on a commit), a new file per run and never rewritten ([FTR-002](/p/kanbanr/feature/FTR-002)); it records its `origin` ([FTR-034](/p/kanbanr/feature/FTR-034)) |
| `prepared/<id>.yaml`, `prepared/<id>.resolved.yaml` | a prepared record, and the person's answer to it; two files, each written once ([FTR-034](/p/kanbanr/feature/FTR-034)) |
| `system-baseline.yaml` | the system baseline ([FTR-006](/p/kanbanr/feature/FTR-006)): `schema`, `initialised_at`, `rows` (the catalog's system-level rows that applied at init) and `accepted`, the person's acceptances, appended oldest first and never rewritten; absent means the project has not opted in. See [The system baseline](#the-system-baseline-ftr-006) |
| `timings/<YYYYMMDDTHHMMSSZ>-<sha7>.yaml` | one captured test run's durations ([FTR-058](/p/kanbanr/feature/FTR-058)), a new file per run and never rewritten; see [Test durations](#test-durations-ftr-058) |
| `manual/<time>-<CODE>-<R-n>.yaml` | one manual test result: who checked it, when, from where (`monitor` or `terminal`), the commit it was checked at and any note; a new file per result and never rewritten, beside the test's state on the item ([DEF-040](/p/kanbanr/feature/DEF-040)) |
| `decisions.yaml` | where the project's decisions are taken (`monitor` or `delegated`), the delegations the person granted, and the person's review of each decision taken under one; appended to, never rewritten ([FTR-028](/p/kanbanr/feature/FTR-028)) | Its derived `Drift` (what `scope drift`, the Stop hook, session start and `git doctor` report as agent work ahead of the board) counts, since [DEF-063](/p/kanbanr/feature/DEF-063), only the branch's own non-merge commits not reachable from its base or any line branch (`main`, the integration branch, every `sprint/*` and `release/*`), committed after the item's tasks last changed; a sprint catch-up merge counts zero. The file's format is unchanged.

The full tree, with the optional side files, is in the book's on-disk layout reference.

Every one of these files is **replaced, never edited in place**: kanbanr writes the new content to
`.<name>.<pid>.<n>.tmp` in the same folder, syncs it and renames it over the old file, so a reader
sees the whole old file or the whole new one ([DEF-025](/p/kanbanr/feature/DEF-025); see
[How a board file is written](/p/kanbanr/docs/file/design/data-flow.md)). A file's permissions are
kept, and a symbolic link is written through. A temporary file left by an interrupted write is not
board data: reads skip it, the board's `.gitignore` keeps it out of commits, and `kanbanr doctor`
reports one older than an hour as safe to delete, without deleting it.

A **feature item** is an epic: a markdown specification plus one or more persistent **todo-lists**
whose tasks are tri-state. When every task is done the item advances to its end status, but only
through its gates, and not while it is planned into a release that has not shipped: it stays where it
is and the reason is reported ([DEF-019](/p/kanbanr/feature/DEF-019); see
[Data flow](/p/kanbanr/docs/file/design/data-flow.md)).

A **task** ([FTR-060](/p/kanbanr/feature/FTR-060)) keeps `key`, `text`, `state` and `changed_at`, and
may record, each omitted when empty: `depends_on` (task refs: `T3`, `TL-002/T3`, `CODE/TL-001/T3` or
`project:CODE/TL-001/T3`), `writes` and `reads` (repository-relative paths, `/`-separated, a folder
ending in `/`) and `estimate_h` (agent-hours, more than 0). The project config's `tasks.append_only`
(absent reads as `["CHANGELOG.md"]`) lists files whose overlap is no conflict. A scope in
`scopes.yaml` may carry `task` (`"TL-001/T3"`): a build scope for that one task, on its own branch.
The scope that works a task is derived from the live scopes, never written on the task. An older
binary keeps every one of these keys in `extra`. The rules are in
[the task graph](/p/kanbanr/docs/file/design/components/task-graph.md).

## What a docs-folded sign-off checked

A `docs-folded` sign-off carries `checked: [{target, kind, outcome, correction}]`, one entry per
text the drift check flagged ([FTR-013](/p/kanbanr/feature/FTR-013)): `kind` is `doc`, `adr` or
`item`, `outcome` is `still_right` or `corrected`, and a `corrected` entry names the correction
item's code. A sign-off without `checked` reads as before. The Review entry gains `to_check` (the
flags) and `drift_skipped` (no code repository); a move that merges a branch reports `drift`. The
flags themselves (`Name`, `Flag`, `Report` in `docdrift.rs`) are computed per request and never
stored.

**Claude settles the texts, not the person** ([DEF-039](/p/kanbanr/feature/DEF-039)). Claude settles each
flag with a prepared record of kind `text-check` (`kanbanr prepare text`, [FTR-034](/p/kanbanr/feature/FTR-034)):
still right, with why, or a correction naming an item on the board. The sign-off takes those
settlements, so the person signs with nothing to fill in. A `checked` entry now also records `by`,
`origin`, `at`, `rev` (the newest commit of the change it was checked against), `text_changed_at`,
`why` and `prepared` (the record's id); each is optional, so older entries read as before. A
settlement stops covering a flag when a newer commit names the same text. It covers the text by its hash (`covers.text_hash`, [DEF-102](/p/kanbanr/feature/DEF-102)), so a task, test, history or status write to the item that holds the text does not end it; a record made before hashes falls back to `text_changed_at`. A person can still send
`checked` with the request from their own terminal.

**The sign-off remembers the code it was given for** ([DEF-046](/p/kanbanr/feature/DEF-046)). A
`docs-folded` sign-off given with the code repository carries `branch_heads`: a map from each of the
item's branch names to its full tip sha at signing. It is written only when it has entries and is
absent from a record an older kanbanr wrote or one given without the repository. A later commit on any
of those branches that changes shipped code or a doc the item names lapses the sign-off
([DEF-072](/p/kanbanr/feature/DEF-072)); a record without the field is never judged by branches
([ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md)). It is known
to the struct, so an older kanbanr keeps it in `extra` and writes it back. The Review entry gains
`signoff_lapsed`, the sentence naming the branch, derived and never stored. The pin extends the idea in
[ADR-0015](/p/kanbanr/docs/file/decisions/0015-a-verdict-pins-what-it-covered-growth-wa.md) to the
branch. The rule is in [Data flow](/p/kanbanr/docs/file/design/data-flow.md).

**A sign-off records where the item stood** ([FTR-004](/p/kanbanr/feature/FTR-004)). Any sign-off
given with the code repository carries `position` (the position text the item resolved to,
`<commit>` or `<commit>+<dirty>`) and `docs_read` (each repository doc the item lists under
Affects docs that exists there, mapped to its blob id at that position). Both are empty without a
repository, and a sign-off is never blocked for want of them
([ADR-0004](/p/kanbanr/docs/file/decisions/0004-a-guardrail-that-cannot-run-steps-aside.md)).

**Where an item, a sprint and a release stood** ([FTR-004](/p/kanbanr/feature/FTR-004)). The
transition of the move that merged an item's branch records `merge_commit` (empty on every other
transition, and on moves made before 0.8.0). A sprint closed with its `sprint/<SP>` branch records
`closed_commit`, its tip, and `Sprint` now keeps unknown keys in `extra`. Each field is omitted
when empty. A reader never depends on them alone: an item falls back to its branch tip, then to the
merge found on main by its `Refs:` trailer; a closed sprint to its tag, then its branch.

## What a verdict covers

An approval, a ratification and a sign-off each record the text they were given on, so a later
change can be judged against it.

- **The definition, part by part** ([FTR-018](/p/kanbanr/feature/FTR-018)). Besides `rev` (a hash
  of the whole definition), the standing `approval` and every given `signoffs` entry carry `parts`:
  a map from a part key to the hash of that part. The keys are `statement`, `goals/<id>`,
  `zachman/<column>`, `design_doc`, `exempt`, `requirements/<id>`, `requirements/<id>/tests/<name>`
  and `extra/<key>`. A test's state is not part of its hash. The `approvals` log carries no
  `parts`.
- **Outside the content.** `affects_docs`, and `affects_no_docs` beside it
  ([DEF-075](/p/kanbanr/feature/DEF-075)), are design, not the agreed content: neither is in
  `content_rev` or `part_revs`, so recording them never lapses an approval. `affects_no_docs` is the
  person's reason, recorded by Claude, that the item changes no doc (omitted when empty); it
  silences the "declares no docs" warning, `feature show` prints it as "**Changes no docs:** …" and
  the item page as a plain line under Affects docs. Named docs win over it, and doctor warns an item
  that records both: "{code} names docs and also records affects_no_docs; remove one".
- **Four approval states.** If the definition's hash differs from the approval's, but every part the
  approval covered is unchanged and at least one part was added, the approval is `extended`, not
  `lapsed`. A part that changed or was removed, a change no part shows (such as reordering), or an
  approval recorded without `parts` all lapse it. When in doubt it lapses. An older record without
  `parts` is judged by `rev` alone, exactly as before.
- **A sign-off reviews additions, never changes.** A sign-off given after the approval, whose own
  `parts` extend the approval's, counts as review of what was added: while the definition still
  matches that sign-off, the approval reads `current`. A sign-off given while the approval had
  lapsed does not restore it. Which stages accept an `extended` approval for `approved` is a gate
  matter, described in
  [Process as configuration](/p/kanbanr/docs/file/design/process-as-configuration.md).
- **The spec, whole** ([FTR-023](/p/kanbanr/feature/FTR-023)). A sign-off that a process places
  beside required spec sections (`design-review` in the method) also records `spec_rev`: the hash
  of the item's whole spec file, after CRLF becomes LF, trailing spaces are stripped and blank
  lines at the start and end are dropped. The normalised text is kept as
  `pins/<CODE>/<spec_rev>.md`, keyed by code so a move does not touch it, and never removed when a
  sign-off is withdrawn. Whether a sign-off is pinned is read from its record (a non-empty
  `spec_rev`), not from the process, so changing the process does not re-pin or unpin old
  sign-offs. A sign-off is current when its definition `rev` matches and, if it has a `spec_rev`,
  the spec hashes to it now. A lost pin file costs only the diff; currency is decided by the hash.
- **Old boards load unchanged.** `parts` and `spec_rev` are optional and additive; an older kanbanr
  keeps them through `extra`. It judges by `rev` alone, so it reads an extended approval as lapsed
  (stricter) but a sign-off on a changed spec as current (laxer, for that binary only).

## Where a verdict was taken

Every verdict says where it was taken ([DEF-028](/p/kanbanr/feature/DEF-028)). The front end that
receives the request names the origin; the request cannot. It is a label for review, not proof of who
was at the keyboard, because kanbanr has no accounts
([ADR-0001](/p/kanbanr/docs/file/decisions/0001-no-accounts.md)).

- **The keys.** `origin` is optional on every `approvals` event, on every gate result, on the standing `approval`, on every
  `signoffs` entry (given or withdrawn) and on every release `stage` change. A release gains
  `shipped_by` and `shipped_origin` when it is cut, and a decision records `decided_origin` in its
  front matter beside `deciders` and `decided`. Each is written only when not empty.
- **Four values, kept as a string.** `monitor` (a click on the monitor, stamped by its server, never
  taken from the request), `conversation` (the CLI, when `CLAUDECODE` is set and not empty),
  `terminal` (the CLI otherwise) and `delegated` (Claude, under a delegation the person granted; see [Decisions and delegations](#decisions-and-delegations)). The string is
  not parsed into an enum, so a value a newer kanbanr writes is read and written back unchanged.
- **Absent means unknown.** A record written before 0.6.0 has no `origin`, is not back-filled, and
  reads as "unknown". `--json` is the record itself, so no derived "unknown" is added. `feature show`
  ends each verdict line with " via the monitor" (or conversation, terminal) or " — origin unknown".
- **A repeat records nothing.** An approval or ratification is a repeat when the standing approval
  matches the definition now and the last `approvals` entry has the same verdict and `rev`. A sign-off
  is a repeat when it is current and the request brings no new `note` or `doc`. Identical means
  identical to the latest, however long ago; text that changed, or a different verdict in between, is
  new. The check runs under the board's lock, so a click and a command seconds apart cannot both pass.
  The answer is the item plus `already_recorded`: `what`, `by`, `at`, `origin` and a `sentence`
  ("approved by Ada on 2026-11-07 12:26:00 from the monitor"). Nothing is written: no activity entry,
  no event, no commit. The CLI prints "already <sentence>; nothing recorded" and exits 0. Withdrawals,
  `unapprove`, decisions, promotions and the cut already refused a repeat; they now say who did it
  first and from where.
- **The person's answer, when it was heard** ([FTR-035](/p/kanbanr/feature/FTR-035)). A verdict taken in the conversation (`origin: conversation`) also carries `heard` on the `approvals` event, the standing `approval` and the `signoffs` entry. See [Where a verdict was heard](#where-a-verdict-was-heard-ftr-035).
- **Gate results too** ([FTR-034](/p/kanbanr/feature/FTR-034)). A `GateResult` has an optional `origin`, stamped as for the others and left out when empty. A result recorded before it reads as unknown.
- **Activity and events** carry the same `origin`, when not empty.
- **Old boards load unchanged.** All of this is optional and additive. `StageChange` gained the
  `extra` that every other record has; a kanbanr older than 0.6.0 that rewrites `releases.yaml` drops
  `origin` from stage changes.


## Decisions and delegations

A project chooses where its decisions are taken, and may let Claude take some of them for a time
([FTR-028](/p/kanbanr/feature/FTR-028), [ADR-0019](/p/kanbanr/docs/file/decisions/0019-decisions-are-taken-where-the-project-ch.md)). The choice lives in one file, `projects/<id>/decisions.yaml`. No file means `monitor`.

- **Three lists, only appended to.** Nothing is deleted or edited. Every entry keeps `by`, `at` and
  `origin` (`monitor` or `terminal`: the person's own front ends).
  - `modes`: the history. The mode is the last entry's, `monitor` when the list is empty. Two values
    can be recorded: `monitor` and `delegated`. `conversation` is the third ([FTR-035](/p/kanbanr/feature/FTR-035)): the person answers a tagged question in the conversation and the hook turns the answer into a one-time pass (see [Where a verdict was heard](#where-a-verdict-was-heard-ftr-035)). Only the person sets a mode; leaving `conversation` drops every pass of the project.
  - `delegations`: `id` (`DLG-001`, in order), `verdicts` (`approve`, `ratify` or `signoff:<name>`),
    `steps`, `items`, `kinds`, `milestone`, `all`, `until`, `note`, and three stamps: `proposed`,
    `granted` (with the `rev` it pinned) and `revoked` (with a reason). A stamp is absent until it
    happens. An empty selector means any. `steps` are the statuses the item is in when the verdict is
    taken; for a sign-off, every status with a move into a later status whose gate asks for it (the
    default delegations list only these forward moves, 13 Nov 2026). An item with
    no kind counts as a `feature`.
  - `reviews`: the person's answer to a delegated decision, `kept` or `undone`, with `by`, `at`,
    `origin` and a reason. A decision is named `<CODE>/<approve|ratify|signoff>/<name or ->/<time of
    the record>`.
- **A grant is pinned.** A delegation's `rev` is a hash of its verdicts, steps, items, kinds,
  milestone, end and note. A grant must carry the `rev` the person saw, so a changed proposal cannot
  be granted by mistake. A granted delegation is never edited: a wider or longer one is a new
  proposal.
- **Limits.** A delegation names items, kinds or a milestone, or says `all: true`. It has an end,
  later than now and at most 90 days ahead (14 by default). It can name only `approve`, `ratify` and
  sign-offs some gate of the project asks for. Release verdicts, withdrawals, ADR verdicts and the
  decisions routes can never be delegated.
- **Items that moved back.** A delegation holds no state for them. The skill tells Claude to ask the
  person before deciding or changing anything for an item that has moved to an earlier stage.
- **A warning, not a field.** A release plan lists each `delegated` record on an item planned into
  the release that has no `reviews` entry yet. Nothing is stored for it; it is worked out when the
  plan is read.
- **State is derived.** A delegation reads as `proposed`, `granted`, `ended` (its end has passed) or
  `revoked`. Switching the mode back to `monitor` suspends every delegation without touching it.
- **The records name their delegation.** An `approvals` event, a standing `approval` and a `signoffs`
  entry gain an optional `delegation` (`DLG-001`), written only when the record's `origin` is
  `delegated`. Its `by` is `Claude`. The commit also carries `Kanbanr-Origin: delegated` and
  `Kanbanr-Delegation: DLG-001` trailers.
- **A grant must have gone through kanbanr.** A delegation is honoured only when `decisions.yaml` has
  no uncommitted change and the first commit showing it granted carries a `Kanbanr-Origin` trailer of
  `monitor` or `terminal`. A grant written into the file by hand is not honoured; the Review page
  shows it as not granted through kanbanr. This catches a careless edit. It does not stop a process
  running as the same user from writing a commit with that trailer: kanbanr has no accounts
  ([ADR-0001](/p/kanbanr/docs/file/decisions/0001-no-accounts.md)).
- **A file that does not parse** is never rewritten
  ([ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md)). Decisions
  that need it (a delegated verdict, the mode, a grant, a review) are refused with the parse error.
  Ordinary verdicts are judged as `monitor` mode.
- **Old boards load unchanged.** The file is new, so an older kanbanr never reads it. The `delegation`
  field rides in `extra` on an older kanbanr, which writes it back. An older kanbanr on a delegated
  board behaves as `monitor`, which refuses Claude more, not less. Every struct keeps keys it does not
  know through `extra`.

## Manual test results

A manual test says a person checked something, so kanbanr keeps who did it beside the test's state
([DEF-040](/p/kanbanr/feature/DEF-040)).

- **One file per result, written once.** `manual/<YYYYMMDDTHHMMSSZ>-<CODE>-<R-n>.yaml` holds `code`,
  `requirement`, `test`, `state` (`green`, `red` or `retired`), `by`, `at`, and, when known, `origin`, `checked_rev`,
  `note` (at most 4000 characters) and `prepared` (the prepared record it was confirmed from). Unknown
  keys are kept through `extra`. Nothing new goes on the item's `TestRef`, so no approval lapses.
- **The test's state is set as `kanbanr test` sets it.** The result file is written first; if setting
  the state fails, the file is removed.
- **Only a person records one.** A manual result is a verdict: `origin::verdict_refusal` refuses it from
  Claude through the tests route and through `batch`. Claude can prepare one instead (the `manual-test`
  kind, [FTR-034](/p/kanbanr/feature/FTR-034)), which the person confirms on the Review page.
- **What waits.** `GET /projects/{p}/manual-tests` lists every manual test that is neither green nor retired, on an item outside a
  no-op status, live work first, with its requirement and the newest kept result.
- **A walkthrough test is not a manual one** ([FTR-037](/p/kanbanr/feature/FTR-037)). A test of kind
  `walkthrough` is proved by a walkthrough run: automated evidence in check, drift and the retro, but its
  name is a sentence, not a symbol in the repository, so the stale-test sweep does not search for it.
  `kanbanr check` says "proved by a walkthrough run: kanbanr walkthrough run <runbook doc>" for one not
  yet green. The run's checks reach this board as prepared `manual-test` records in one batch.

## Prepared records

Claude prepares the evidence for a decision, and the person confirms it
([FTR-034](/p/kanbanr/feature/FTR-034)). A prepared record is evidence, never a decision: it changes
no gate, no readiness and no verdict record. Why it is built this way:
[ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md).

- **Two files, each written once.** `prepared/<id>.yaml` is the record as Claude prepared it.
  `prepared/<id>.resolved.yaml` is the person's answer. Neither is rewritten. The id is
  `<YYYYMMDDTHHMMSSZ>-<kind>` from the time it was prepared, with `-2`, `-3` when taken. A newer record
  never replaces an older one; every one is kept. Both are written by `atomic::write`.
- **The record** (`Prepared` in `prepared.rs`): `id`, `kind`, `subject`, `fields`, `sources`, `by`,
  `origin`, `at` and `rev`. `by` is `Claude` when it was prepared in the conversation. `origin` is
  stamped by the front end, as for every verdict ([DEF-028](/p/kanbanr/feature/DEF-028)). `rev` is what it
  was prepared against: the definition's revision, the release branch's tip, or the commit.
- **The kind decides the rest.** `kind` is kept as a string, so a kind a newer kanbanr adds is listed
  by an older one as an unknown kind, not a parse error. Eight kinds exist (`prepared::KINDS`):

  | Kind | Subject | Fields (all editable) | `rev` |
  |------|---------|----------------------|-------|
  | `signoff` | `item`, `signoff` | `note`, `doc` | the definition's |
  | `promotion` | `release`, `stage` | `checked` (required) | the release branch's tip |
  | `gate-result` | `gate`, `commit` | `passed` (required), `url`, `note` | the commit |
  | `ratification` | `item` | `reason` (required) | the definition's |
  | `text-check` | `item`, `target` | `outcome` (required), `why`, `correction` (fixed) | the commit |
  | `manual-test` | `item`, `requirement`, `test` | `state`, `note`, `checked_rev`, `check` | the commit the person checked |
  | `system-baseline` | `target` | `note` | the system baseline's pins ([FTR-006](/p/kanbanr/feature/FTR-006)) |
  | `recode` | none | `plan` (required, fixed) | the recode plan's hash ([FTR-056](/p/kanbanr/feature/FTR-056)) |

- **Sources.** One to twenty entries of `{label, url}`. A `url` is empty, `http(s)://` with no user
  info, or a board reference: `doc:<path>`, `item:<CODE>` or `commit:<sha>`. Anything else, such as
  `javascript:`, is refused. A label is at most 200 characters, a text field at most 4000.
- **The answer** (`Resolution`): `verdict` (`confirmed` or `rejected`), `by`, `origin`, `at`, `changed`,
  `reason` and `made`. `changed` holds a `{field, prepared, confirmed}` entry for each field the person
  edited before confirming, so both values are kept. `reason` is a rejection's optional reason. `made`
  names the verdict route a confirmation used, and is empty on a rejection.
- **The state is derived, never stored.** When listed, a record is `open`, `confirmed`, `rejected`,
  `superseded` (a newer open record has the same kind and subject), `stale` (the decision no longer
  waits, or moved on since it was prepared) or `unknown_kind`. Reading writes nothing
  ([ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md)). A stale record offers no button.
- **A gate result knows its release** ([DEF-095](/p/kanbanr/feature/DEF-095)). Its view derives
  `release` (`gate_release`: the release whose `tag_commit` is the commit; else, with a repository,
  the first unshipped release whose branch tip is it, then the first whose branch contains it) and
  `required_by` (`Cadence::stages_asking_gate`: the stages whose `requires` hold `gate_passed` for a
  commit gate or `tag_passed` for the tag gate, the cut when the tag waits, and any stage whose
  baseline `gates` name it). A promotion view's `release` is its subject's. `prepared list --release
  V` matches either. Neither is stored. It is `stale` once its release was cut after it was
  prepared ("{V} was cut on {date} after this was prepared") or, for an unshipped release, once the
  branch moved past its commit ("{branch} has moved past {sha7} since this was prepared"); an
  unreadable repository never makes it stale. An answered record asks git nothing, so only the tag
  names its release. Preparing a gate result no stage asks for is recorded with a `warning` naming
  each stage and what it requires; the Releases page shows such records, and any open record for a
  release that no form shows, under "Prepared, not required" in that release's body.
- **A batch** ([FTR-037](/p/kanbanr/feature/FTR-037)). `batch: Option<String>` names the batch a record was
  prepared in: a walkthrough run prepares its checks as `manual-test` records in one batch named for the
  run, and Claude passes `--batch <name>` to `kanbanr prepare test`, `signoff`, `promotion`, `gate` and
  `ratify` ([FTR-055](/p/kanbanr/feature/FTR-055)), and `system-baseline` ([FTR-006](/p/kanbanr/feature/FTR-006)) (one accessor, `batch_of`, sets `body.batch`, and
  the output ends "in batch {name}"). `prepare text` takes none: a text check is not the person's
  decision. `POST /projects/{p}/prepared/batch/{batch}/confirm` expands every open record of the batch into
  its verdict's route in one commit; `…/reject` keeps a rejection for each. The listing returns `batch`
  on each record. No slash or whitespace in a batch name, at most 200 characters; absent for a record
  prepared alone.
- **Old boards load unchanged.** The folder is absent until something is prepared. Every record and
  answer keeps keys it does not know through `extra`.

## Where a release's notes are read (DEF-036)

The Releases page, `kanbanr release notes` and a notes edit find a release's notes through one
resolver, which tries refs and paths in order and takes the first file found:

- **Refs:** a shipped release at its tag, then its branch, then main; an unshipped one at its
  branch.
- **Paths:** the recorded `notes_path`; for a release recorded before 0.6.0, the current notes
  template, then each earlier `release_prepare.notes` from the board's history of the project's
  `config.yaml`, newest first.

A miss names every path and ref it tried. The prepared-check, redate and the board's shipped copy
read the recorded `notes_path` when there is one, else the current template. Reads never write; the path is recorded only when the
notes are first written (the prepare stage, or `release notes --file/--edit`). An older kanbanr keeps
`notes_path` through the release's `extra`.

## The git model switch

`cadence.git_model` is a boolean, off for a board that has never chosen sprints or releases
([FEAT-189](/p/kanbanr/feature/FEAT-189)). It turns on once, by itself, the first time a cadence
change takes the board from neither sprints nor releases to one of them
(`Cadence::git_model_after`, [DEF-042](/p/kanbanr/feature/DEF-042)). A value named in the request
wins, so `--git-model off` stays off, and a later choice leaves a person's `off` alone. Applying a
process never turns it off: a `true` in the project or in the process file is kept. Turning it on
this way is reported as a warning that says how to turn it off. The setup preview says
`automation: on` to match.

## Kinds and paths

A workflow may declare, per item kind, a lighter path through its own stages
([FTR-019](/p/kanbanr/feature/FTR-019)): `paths: {chore: {stages, requires, method_off}}` in
`config.yaml`, and in a process file beside `cadence`. Keys are lower-cased kinds. A path is a
subset of the workflow's statuses in its own order, at least two, no no-op status, the first the
default state. Neighbours on a path may move to each other whatever `transitions` says. Without
`paths` nothing is written, so a board without them saves byte for byte as before.

## When a test can be checked, and where an override was made ([DEF-043](/p/kanbanr/feature/DEF-043))

Three optional keys, each written only when not empty, so a board without them saves byte for byte
as before.

- **`TestRef.at`.** On a requirement's test: empty (checked at the item's gates), `pushed`, `cut`,
  or the name of a release stage. It says when the test can be run, so a stage that comes later
  waits for it and the item's own gate does not. Unlike a manual result, it is part of the
  definition: changing it changes `content_rev` and `part_revs`, so an approval lapses. It is
  checked on save: releases must be on, and the value `pushed`, `cut` or a stage of the project.
  A stage renamed later leaves a value that reads as the cut's stage.
- **`Transition.origin`.** On a history entry: `monitor`, `conversation`, `terminal` or `delegated`,
  as in "Where a verdict was taken". It is set only on a move that has an `override`, stamped by
  the front end on the move and batch routes. Every move before this has none. A Claude override
  (`conversation` or `delegated`) with no ratification after it is *open*.
- **`StageChange.accepted_untested`.** On a release's stage change at the cut: the requirements the
  person accepted shipping with no green test, as `CODE/R-n`. The notes name them under "Not
  verified in this release".

`PlanCondition` (the release plan) also gains `refs`: the `CODE/R-n` a condition is about, empty
for the others.

A kanbanr older than this keeps the three keys through `extra` and writes them back, but would not
apply them. Read with the flow in [Data flow](/p/kanbanr/docs/file/design/data-flow.md).

## What a position and a view ID are made of

Nothing here is a board file: a position and a view are computed on every read and never stored ([FTR-003](/p/kanbanr/feature/FTR-003); [ADR-0014](/p/kanbanr/docs/file/decisions/0014-code-intelligence-is-linked-by-a-contrac.md) decision 4). They are wire types under the read API's schema 1, additive; an older monitor never asks for them.

- **`PositionRef { repo, commit: Option<String>, dirty: Option<String> }`** (`position.rs`): one repository's position. `repo` is the board's project id. `commit` is HEAD's 40 hex, `null` before the first commit. `dirty` is the SHA-256 (64 hex) of the sorted lines `<path>\0<raw blob id>` for every tracked path whose worktree bytes in their repository form differ from HEAD and every untracked, not-ignored path, the lines being `<path>\0<blob id of the repository form>` ([DEF-066](/p/kanbanr/feature/DEF-066)), with `-` in place of the blob id for a deleted path; `null` when the checkout is clean. Text form: `<commit>`, `<commit>+<dirty>`, or `none+<dirty>`; `parse` accepts only 40 and 64 lower-case hex. This is chain decision CD-2 of katalogr FEAT-043, shared byte for byte through `fixtures/contract/position-v1.json` (eight cases, katalogr's copy). A gitlink is skipped; line-ending and ident conversion applies, driver filters never run; known limits: `working-tree-encoding`, a lone CR in the index.
- **`PositionAnswer { schema: 1, live: PositionRef, text, changed: [ChangedPath { path, blob? }] }`**: what `kanbanr position --json` prints and `GET /projects/{p}/position` returns; `changed` is the dirty part sorted by path, `blob` absent for a deleted path.
- **`ViewAnswer { schema: 1, view_format: 1, view_id?, exact, positions: [PositionRef], query: { op, args }, mermaid, graph: { edges, nodes, shown, title, total }, warnings? }`** (`views.rs`): katalogr's `ViewAnswer` shape, so one renderer draws both. Field order is the wire order and no `serde_json::Value` is in it, so `answer_bytes` (compact JSON) is byte-identical for two exact answers to one question at one position and board commit. `view_id` is present only when `exact` is true; `warnings` is omitted when empty. Nodes are `folder` or `doc` with `path`, `blob`, `bytes`, `diagrams`; edges are `holds`. The query carries every argument that changes the answer (`max-nodes`, `root`), defaults included, so they normalise into the ID.
- **The view ID** (CD-3): `v1-` plus the first 32 hex of the SHA-256 of the key-sorted compact JSON `{"facts": F, "positions": [...sorted by repo], "query": {"args": {...}, "op": ...}, "view_format": 1}`. **F** is kanbanr's facts part: the SHA-256 hex of `<board HEAD commit or "none">\0<facts revision>`, where the facts revision is `Facts::content_rev()` of [FTR-005](/p/kanbanr/feature/FTR-005)'s `projects/<id>/facts.yaml` and `""` while that record does not exist. The binary's version, the OpenAPI version and the schema number never enter, so an upgrade that changes nothing keeps the ID.
- **The refusal.** `CoreError::PositionUnavailable { wanted, available: [PositionRef] }` (HTTP 409, exit 6): `available` lists the position(s) the checkout holds, empty from a daemon with no repository. With `--json` the CLI prints katalogr's shape `{"error":"position-unavailable","wanted":…,"available":[…]}`.

## Where a verdict was heard ([FTR-035](/p/kanbanr/feature/FTR-035))

In `conversation` mode ([ADR-0029](/p/kanbanr/docs/file/decisions/0029-a-decision-taken-in-the-conversatio.md)) Claude asks the person with the question `kanbanr decisions question <verdict> <CODE>` prints, which ends in a tag: the verdict command in brackets. Claude Code's PostToolUse hook on AskUserQuestion (`kanbanr decisions heard`) reads the person's answer from the tool's response and, when it is the approving option, writes a **pass**. The verdict then goes through its own route, as Claude, with every check that route makes, and the pass is used up with it.

- **A pass is not board data.** It is one JSON file under the board's git directory (`<git dir>/kanbanr/passes/`, the `Pass` struct in `passes.rs`): `id` (`P-…`), `project`, `code`, `verdict` (`approve`, `ratify` or `signoff:<name>`), `rev`, `question`, `answer`, `tool_use_id`, `session_id`, `at` and `expires`. It lasts 15 minutes, is matched to the project, item, verdict and revision, and is used once; expired and used passes are deleted. `git status` never sees one and no commit carries one. Beside the passes, `asked/<tool_use_id>.json` is the one-time marker the PreToolUse hook leaves for a tagged question it saw unanswered: the questions as the agent asked them and when; the answer hook takes and removes it, and a pass is made only for a question it holds ([DEF-126](/p/kanbanr/feature/DEF-126)).
- **What stays on the board is `heard`**, on the record the pass made: `question` (tag included), `answer` (the option label), `pass`, `heard_at`, and `tool_use_id` and `session_id` when known. It is omitted when empty and kept through `extra` by an older kanbanr, which then reads the record as a plain Claude verdict.
- **Which verdicts.** Only `approve`, `ratify` and sign-offs; the person-only routes stay person-only.

## Text checks last as long as their text ([DEF-102](/p/kanbanr/feature/DEF-102))

A prepared `text-check` ([FTR-034](/p/kanbanr/feature/FTR-034)) records in `fields.covers`: `text_changed_at`, `text_hash`, `commits` and `edits`. `text_hash` is the stable hash of the text the check saw, copied from `Flag.target_hash` (a field of the flag the drift scan builds, empty when absent). `prepared::settles` counts the check as covering the flag while the hash matches and every commit and edit the flag names was seen; a task, test, history or status write on the item that holds the text no longer counts as a change to the text. A check made before hashes were recorded has no `text_hash` and counts while the text has not changed since the time it recorded (`text_changed_at`). A check whose target text changes lapses; nothing is rewritten.

## The write journal ([DEF-102](/p/kanbanr/feature/DEF-102))

A recording write notes what the board looked like before it began, so a write that dies part-way can be undone. The journal is one file, `<git dir>/kanbanr-write.json` (`writejournal.rs`), outside the tracked tree, machine-local and never shared. It holds `version`, `pid`, `started_at`, `head` (HEAD before the write; empty on an unborn branch), `op` (the method and path, never the body) and `dirty_before` (the paths already changed when the write began). It is written by rename after the write lock is taken and removed after the commit. The next write recovers it under the lock and before its scope checks: HEAD moved means the dead write had committed and only the journal is cleared; otherwise the files the dead write changed are put back as HEAD has them, and the answer names them. See [ADR-0033](/p/kanbanr/docs/file/decisions/0033-a-board-write-is-committed-or-undone.md) and [How a board file is written](/p/kanbanr/docs/file/design/data-flow.md).

## Earlier codes ([FTR-056](/p/kanbanr/feature/FTR-056))

A rename keeps the old code in the item's own file as `aliases`, a top-level list directly after `code`, oldest first, omitted when the item was never renamed. A reference to an earlier code (a commit trailer, a link, a dependency, a record) reaches the item, and no item is ever given a code any item answers to (`aliases::taken`, `aliases::find`; a current code wins over an alias should a broken board have both, which `doctor` reports). Readers share one lookup: `BoardIndex.aliases` maps an earlier code to its current one, and `IndexItem.aliases` carries them to the monitor for links and for the redirect from an old address. An older kanbanr keeps `aliases` in `extra`. The format, version 1, is part of the contract with katalogr, which reads it from the item file it already parses ([ADR-0014](/p/kanbanr/docs/file/decisions/0014-code-intelligence-is-linked-by-a-contrac.md)); its example board is `api/crates/kanbanr-core/src/testdata/aliases-v1/`.

## The system baseline ([FTR-006](/p/kanbanr/feature/FTR-006))

`projects/<id>/system-baseline.yaml` pins the catalog's system-level rows and records the person's acceptance of them before the first build ([ADR-0028](/p/kanbanr/docs/file/decisions/0028-design-is-kept-at-three-levels-and.md)). Fields: `schema: 1`, `initialised_at`, `rows` (the system rows that applied at init: the record, not the rule) and `accepted`, appended oldest first. An acceptance holds `at`, `by`, `origin`, `note`, `prepared` (the prepared record confirmed, when there was one), `rev` (the hash of its pins) and `pins`: one `{row, source, rev}` per applying row, where `rev` is the stable hash of the source's bytes (a board doc, a repository doc, a folder's docs, or a kanbanr generator's canonical JSON) and is empty when the source cannot be pinned (a `katalogr:` view, an enforced source). What changed since the latest acceptance is derived on read, never stored. Absent means not initialised: nothing asks for it until the project opts in (`kanbanr catalog baseline init`, which also switches the method's `system-baseline` part on). An item's definition gains `affects_views` (catalog rows its design changes), declared after `affects_docs`, outside `content_rev`. It is not the engineering baseline of [FTR-033](/p/kanbanr/feature/FTR-033), which is `baseline.yaml`. See [Process is configuration](/p/kanbanr/docs/file/design/process-as-configuration.md).

## Test durations ([FTR-058](/p/kanbanr/feature/FTR-058))

`timings/<YYYYMMDDTHHMMSSZ>-<sha7>.yaml` (`-norev` when the run had no revision, `-2`, `-3` when two runs fall in one second) holds one captured run: `at`, `rev` and `tests`, each row `code`, `requirement`, `test`, `passed` and whole `ms`. Only tracked tests are kept. A file is written once and never rewritten, as gate results are. A test's last duration, and the slowest and slowing report (`GET /projects/{p}/timings`, `…/timings/report`), are derived from the kept files and never stored; a read covers the runs since the baseline release shipped, or the newest 50 when there is none. Durations stay off `TestRef`, so they never touch an approval's hash ([ADR-0015](/p/kanbanr/docs/file/decisions/0015-a-verdict-pins-what-it-covered-growth-wa.md)).

## What the index and the readiness read carry ([FTR-078](/p/kanbanr/feature/FTR-078), [DEF-104](/p/kanbanr/feature/DEF-104))

Derived, never stored. `IndexItem.entered_on` is the day (`YYYY-MM-DD`) the item entered its current status, absent when no time is known. The index's `flow` is one `LaneFlow {status, days: [{day, entered, left}]}` per displayed lane for the last days (counted when the index is built; only days on which something moved). `NextStage` gained `checks`, a `CheckTally {family, asked, missing}` for each of the five families (`definition`, `approval`, `signoffs`, `tests`, `docs`), and `delegated`, the sign-off and approval gaps a delegation in force holds for Claude (`DelegatedGap {check, name, delegation, until}`); those gaps count in `missing` and stay out of `for_you`. Both are omitted when empty and additive.





