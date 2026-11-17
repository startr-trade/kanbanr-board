# Process is configuration: declarable guardrails on workflow transitions

## Context

A downstream project uses the TOGAF preset, and walking an item through it on a scratch board showed that the
phases are only column names. The guardrails are hard-coded around a single "start then finish"
shape:

- **Approval is required on every move.** The start gate asks for approval on *any* move into a
  displayed, non-default, non-terminal status. Growing the definition in a phase lapses the
  approval, so each later move asks again. There is no way to say "Vision needs only a
  statement, System Design needs NFRs and a decision".
- **The branch is created too early.** `kanbanr start` creates the code branch at the first
  active status, which is Business Arch here, long before any code exists.
- **`finish` can't reach the end from Implementation.** It jumps to the first terminal status,
  so from Implementation it is refused (only Migration → Operations is an allowed transition).
- **Auto-advance and `finish` disagree.** Auto-advance targets a status literally named
  "Completed", while `finish` uses `terminal_states`. Auto-advance also skips every check.
- **"What is missing" is written five times.** `check_report` (CLI), `doctor`, `check --file`,
  `query::has_gap` and the monitor's client-side chips each have their own copy, and they have
  already drifted apart.

The user's real ask is not a TOGAF fix. It is that **a process (TOGAF, PDCA, an ISO-9001-style
design-control flow, an organisation's own QMS) should be declarable as data**, guardrails
included, while kanbanr stays generic.

**Principle ([ADR-0010](/p/kanbanr/docs/file/decisions/0010-process-is-configuration-kanbanr-owns-th.md)):** *kanbanr owns the checks; the project owns the process.*
kanbanr provides a closed, versioned vocabulary of checks it can evaluate from board data, plus
named sign-offs for anything it can't. A workflow says which checks apply at which status. No
process semantics are hard-coded, and no user code runs.

Decisions taken with the user:
- **Named sign-offs** cover conditions kanbanr can't see (for example "design review held"). No
  script checks.
- **Enforcement is chosen per gate**: `block` (the default) or `warn`. A blocked move can go
  through with `--override "<reason>"`, and the reason is recorded.
- TOGAF is kept for that downstream project, with real phase support.

## Design

### 1. Gates in the workflow config (`config.rs`)

Add an optional `gates` map to `ProjectConfig`, keyed by status. Each entry is the **entry
criteria** for moving into that status, plus what happens on entry:

```yaml
gates:
  System Design:
    purpose: Decide how. Name quality needs and the decisions behind them.   # shown to Claude and in the monitor
    requires: [statement, goals, zachman: [what, who, why], requirements, ears, approved]
    warns:    [nfr_measured, adr]
    signoffs: [business-review]       # named sign-offs that must be recorded
    enforce: block                    # block | warn   (default: block)
    kinds: [feature]                  # optional: this gate applies only to these item kinds
  Implementation:
    requires: [zachman, tests_named, approved]
    on_enter: [branch]                # kanbanr start creates the code branch here
  Operations:
    requires: [tests_green, tasks_done, approved]
    signoffs: [release-approval]
```

- **One check vocabulary, evaluated in core (new `readiness.rs`)**, with parameters:
  - `definition`, `statement`, `goals`, `zachman` (optionally `[cols]`)
  - `requirements`, `ears`, `tests_named`, `tests_green`, `nfr_measured`
  - `approved` (current or ratified), `tasks_done`, `design_doc`
  - `adr` (an accepted ADR lists the item in `affects`), `defect_recorded` (defects only)
  - `signoff:<id>`

  Unknown check names and unknown statuses are rejected by `set_workflow`, as unknown statuses
  in transitions are today.
- **Sign-offs:** a new `signoffs: [{id, by, at, note, doc, rev}]` on the feature.
  - Recorded with `kanbanr signoff <CODE> <id> [--note …] [--doc path]`, or a button on the
    Review page. The commit identity is required, as for approve.
  - A sign-off pins the definition's `content_rev`, as an approval does, so a later change
    lapses it. A sign-off that sits beside required spec sections (the method's `design-review`)
    also pins the whole spec, and an approval survives text that is only added; both are described
    in section 6 ([FTR-018](/p/kanbanr/feature/FTR-018),
    [FTR-023](/p/kanbanr/feature/FTR-023)).
  - It is audit-grade: the event is appended and never overwritten.
- **Approvals remember their phase.** An `ApprovalEvent` gains a `status` field recording the
  phase it was given in. Progressive elaboration then leaves a readable trail: approved at
  Vision, re-approved at System Design after NFRs were added.
- **Override:** `--override "<reason>"` (`--unapproved` stays as an alias) lets a blocked move
  through. The reason goes into the move's `Transition` history entry, and into
  `started_unapproved` when the missing check was `approved`, so ratify keeps working. An override is recorded only when a blocking gate was overridden or the cut-wait of [DEF-019](/p/kanbanr/feature/DEF-019) needed a reason ([DEF-056](/p/kanbanr/feature/DEF-056)): a reason given on a move whose gate was met, on a stage with no gate, or on a `warn` gate writes no `override_reason`, no `origin` and no `started_unapproved`; the move goes through plain and is reported as "override not needed", so nothing waits on the Review page.
- **An override says where it was made, and Claude's waits to be ratified** ([DEF-043](/p/kanbanr/feature/DEF-043)). The
  `Transition` gains `origin` (`monitor`, `conversation`, `terminal` or `delegated`), stamped by the
  front end on the move and batch routes and written only on a move with an override. A Claude
  override (`conversation` or `delegated`) stays open until the person ratifies it on the Review
  page. While open it is a `bypass` gap ("override not ratified") and it holds Promote to main and
  the cut. A move with no origin, which is every older move and every move the person made, is never
  open. See [Data flow](/p/kanbanr/docs/file/design/data-flow.md).

### 2. Legacy synthesis: no board changes behaviour

`effective_gates(config)` returns the declared `gates`. When there are none, it synthesises
today's rules exactly:
- `approved` on every displayed, non-default, non-terminal, non-no-op status;
- the current `check_report` list on terminal statuses;
- `on_enter: [branch]` on the first active status.

All enforcement reads `effective_gates`, so existing boards, including this one, behave
identically. A **golden test** asserts that synthesised gates reproduce the old gate decisions
on the existing fixtures.

The charter adoption cutoff (`adopted_at`) still exempts pre-method items from gates.

**Terminal status without the name hack:** today a status literally named "Completed" counts as
terminal even when `terminal_states` is empty, which is how this board works (its
`terminal_states` is `[]`). The engine stops hard-coding the name. Legacy synthesis keeps the
fallback, so a board with an empty `terminal_states` and a "Completed" status behaves exactly as
before, and `doctor` suggests making it explicit. `portfolio.rs`'s separate `is_terminal` joins
the shared definition.

**Schema:** stamp `schema_version: 3` only when `gates` is non-empty. That way an older binary
refuses such a board (`SchemaTooNew`) instead of silently ignoring its guardrails, which
[ADR-0004](/p/kanbanr/docs/file/decisions/0004-a-guardrail-that-cannot-run-steps-aside.md) forbids. Boards without gates stay at 2 and remain readable by older binaries.

### 3. One engine everywhere

`readiness::evaluate(project, charter, feature, checks) -> Vec<Gap{check, message, level}>` and
`readiness::gate_for(project, feature, to) -> GateOutcome` replace the five copies:
- **The store's move path** (`move_feature_on` / `move_feature_approved` / batch `feature.move`)
  evaluates the target's gate: a block refuses the move (overridable), a warn is returned with
  the success.
- **The CLI:**
  - `check` prints the gaps against the **next** status or statuses, as in "to move to System
    Design you still need: …". This is the progressive-elaboration guidance.
  - `finish` targets a terminal status **reachable by an allowed transition** from the current
    one, and evaluates its gate.
  - `start` targets the status whose gate has `on_enter: [branch]`, and creates the branch
    there.
  - `check --file` evaluates the terminal gate of the effective workflow.
- **Auto-advance** targets a terminal status allowed from the current one, never a literal
  "Completed", and only fires when that status's gate passes. Otherwise it stays put and the
  task write reports why. It also does not fire for an item planned into a release that has not
  shipped: that item ends when the release is cut (see Part 3,
  [DEF-019](/p/kanbanr/feature/DEF-019)).
- **doctor** becomes phase-aware: it warns about the gaps of the gate the item passed to reach its
  **current** stage, and counts what its **next** gate still asks apart from the warnings
  ([DEF-021](/p/kanbanr/feature/DEF-021)). The `warns:` lists feed it too.
- **"Declares no docs" is warned before the move** ([DEF-075](/p/kanbanr/feature/DEF-075)). A
  `docs_updated` check passes silently when an item names no docs, so one rule,
  `readiness::undeclared_docs_warning`, warns when a gate (already stripped by the kind's path)
  lists `docs_updated` in `requires` or `warns` and the item has a definition with no
  `affects_docs`, no `exempt`, no `affects_no_docs` and no doc linked under its Design's Affects
  docs: "{code} declares no docs it affects, and {stage} asks for docs_updated — name them in
  affects_docs, or, if the person confirms it changes none, record why as affects_no_docs in its
  definition (kanbanr feature define {code})". `next_gates` puts it on the next stage's warnings, so
  `kanbanr check` and the Review page show it before the move; `Store::check_gate` returns it with
  the move; doctor's `scan_declared_docs` turns it into its issue and counts the next stage with
  the same predicate. It is a warning only, never a refusal, under `enforce: block` too.
- **Review queue:** it lists items blocked at their next gate for want of `approved` or a
  sign-off, with a button for each: Approve, Ratify or Sign off.
- **`query --gap`** uses the engine.
- **The monitor** reads a new `GET …/features/{code}/readiness` (per-next-status gaps) instead
  of computing chips client-side.
- **Git-dependent evidence** (commits referencing the item) stays a CLI-only `finish` check.
  The store has no code repo.

### 4. Presets become data

Presets move to embedded YAML files, `api/crates/kanbanr-core/presets/*.yaml` loaded with
`include_str!`, replacing `default_for` and `togaf_preset` in code:
- **`default`**: **this board's shape**, chosen by the user. Statuses: Deferred, Planned,
  In Progress, Completed, Ongoing, plus No Action, Not Applicable and Out-of-Scope. Default status
  Planned; terminal status Completed. Ongoing is a displayed, non-terminal home for recurring work
  that never completes. Gates are the legacy-equivalent set: `approved` to enter In Progress and
  the current readiness list to enter Completed; branch on In Progress.
  - This replaces the old built-in default (Deferred, Planned, Scheduled, Completed), which stays
    available as a preset named **`scheduled`**, so nothing that relied on it is lost.
  - It affects **new** projects only. A preset is copied into a project at setup, and from then
    on the project's own `config.yaml` is the source of truth. Existing boards, this one included,
    keep their workflow unchanged.
- **`togaf`**: progressive gates.

  | Phase | Gate requires | Warns about | Other |
  |---|---|---|---|
  | Vision | statement, goals (entry state, no gate) | — | — |
  | Business Arch | who, what, why, functional requirements (EARS), `approved` | — | — |
  | System Design | how, where, `approved` | NFRs measured, an ADR | — |
  | Implementation | `tests_named`, `approved` | — | `on_enter: branch` |
  | Migration | `tests_green`, `tasks_done` | — | `done: true` (finished for a sprint) |
  | Operations | — | — | `signoff: release`, terminal |

  There is no direct **Implementation → Operations** edge: an item reaches Operations from
  Migration, where the merge and the docs fold-in belong
  ([DEF-019](/p/kanbanr/feature/DEF-019)). Migration counts as done for the sprint views, because
  it is where an item is merged and evidenced; Operations is when the release ships it, so closing
  a sprint before the cut carries only unmerged work
  ([FTR-025](/p/kanbanr/feature/FTR-025)). A project needs no edit to its process for this.
  `chore` items take a shorter path (section 7).
- **`pdca`**: Plan → Do → Check → Act.
  - Do: `approved`, branch.
  - Check: `tests_green`.
  - Act: `signoff: review`; its gate warns on a missing lesson link.
- **`design-control`**: an ISO-9001-§8.3-style flow of Planning → Inputs → Design → Review →
  Verification → Validation → Released, with sign-offs at Review and Validation. It is described
  as "modelled on", **never "compliant with"**.

CLI:
- `kanbanr config workflow --preset <name>` (keeps `--togaf` and `--defaults` as aliases).
- `kanbanr config workflow --from-file process.yaml` for an organisation's own QMS.
- `kanbanr config workflow --export` prints the full YAML, gates included.
- `project init --workflow <preset>` accepts any preset name and errors on an unknown one. Today
  an unknown name silently falls back.

Mermaid export adds each gate as a `note` (read-only; import ignores notes, as now).

### 5. Surfacing, skill and docs

- **Monitor Workflow page:** each status shows its purpose, required checks, sign-offs and
  enforcement. On the board, each card gets a "next: System Design needs 2" chip from the
  readiness endpoint.
- **CLAUDE.md block** (`kanbanr claude sync`) includes each status's `purpose`, so Claude
  elaborates phase by phase instead of filling everything up front.
- **Skill:**
  - The setup interview offers the presets and `--from-file` for an organisation's own process.
  - The method section explains that the definition grows as the item moves, that `kanbanr
    check` names what the next phase needs, and that a sign-off is the user's, never Claude's.
- **Docs:** a new chapter, `docs/src/using/processes.md` (presets, gate vocabulary, sign-offs,
  writing your own QMS file, a worked PDCA example). The Zachman/TOGAF section of
  `the-method.md` is updated. [ADR-0010](/p/kanbanr/docs/file/decisions/0010-process-is-configuration-kanbanr-owns-th.md) goes into the board's `decisions/`.

### 6. Verdicts that cover what was shown ([FTR-018](/p/kanbanr/feature/FTR-018), [FTR-023](/p/kanbanr/feature/FTR-023))

A progressive definition grows phase by phase, so an approval must not lapse because text was
added. Every verdict records the text it covered, and the engine tells growth from change.

- **Approval states.** `approval_state()` answers `Missing`, `Current`, `Extended`, `Lapsed` or
  `Ratified`. `Extended` means approved, and since then the definition has only gained parts: the
  current parts contain every part the baseline recorded with the same hash, and add at least one.
  The baseline is the standing approval, or a later given sign-off whose own parts extend it (that
  sign-off reviewed the additions). Anything else is `Lapsed`, including a record without `parts`.
  The part keys and their storage are in
  [Data model](/p/kanbanr/docs/file/design/data-model.md).
- **Where additions may wait.** `Context.build_onward` holds the statuses from the stage with the
  `build` role onward; `Context::builds(status)` is true for them, and for every status when no
  stage has the role. The `approved` check accepts `Extended`, except `readiness::additions_gap`
  refuses it when the gate is at or past build and asks no sign-off: "text was added to the
  definition after it was approved (...): approve it again, or have this stage ask for a
  sign-off". Giving that sign-off, pinned to the current text, reviews the additions. So a TOGAF
  item needs one approval (Business Arch) and then its sign-offs, not an approval at every phase.
- **A design sign-off covers the whole spec.** `ProjectConfig::signoff_pins_spec(name)` is true
  when an effective gate lists the sign-off and also requires spec sections, which for the method
  is `design-review`. Giving it records `spec_rev` and keeps the text. A sign-off is then current
  only while both the definition `rev` and the spec still match; the gap reads "sign-off 'X': spec
  changed". Any later edit to the spec, in the Design or in a section added afterwards, brings the
  sign-off back, so batching spec edits after the design review keeps the queue short.
  `FeatureDefinition::signoff_current` still judges the definition alone; `FeatureItem::signoff_current`
  judges both and is the one to use wherever the spec is loaded.
- **The review queue** (`review::pending`) lists one entry per item. Its kind is, in order:
  `unratified`, `lapsed`, `signoff` (the next stage asks one), `spec_changed` (a pinned sign-off's
  spec moved on and the item has passed the gate asking for it, finished work included),
  `added` (an `Extended` approval at or past build, or whose next gate would refuse it, or finished
  work), `release`. An entry carries `changes` (parts added, changed or removed since the baseline),
  and for a pinned sign-off `spec_rev` and `spec`: the current text, who signed and when, and a
  line diff against the kept text (`review::line_diff`, an LCS over lines that falls back to
  all-removed, all-added above 2,000,000 cells). One signature settles both a changed spec and
  earlier additions, because a sign-off records `rev`, `parts` and `spec_rev` together.
- **The page shows what it pins.** The Review page sends `rev` and `spec_rev` back with the verdict
  and the server refuses it if either moved on after it was shown (`shown_rev`, `shown_spec_rev`),
  naming the item and recording nothing. `kanbanr signoff --spec-rev` is the CLI form.
- **Failure handling.** The pin is written before the feature file, so a sign-off never points at
  text that was not kept. A missing pin gives the whole spec instead of a diff. A sign-off without
  `spec_rev` is judged on the definition alone, as before. The sign-off and the pin are the user's:
  Claude never records them.

### 7. A sign-off waits for the work it confirms ([DEF-033](/p/kanbanr/feature/DEF-033))

A gate's checks decide whether a move may pass; a named sign-off a person gives confirms work
the checks can't see. For `docs-folded` that work is the item's documents, so the sign-off is
**offered only once they are built** (`docsbuilt.rs`):

1. every board doc in the definition's `affects_docs` has changed since the item entered its
   current stage (the `docs_updated` gate's own result, reused);
2. every repository path the Design lists under `### Affects docs` has been written for the item:
   it changed on the item's branch since it left the line it merges into (read with
   `coderepo::changed_since_fork`, so a merged branch keeps its answer,
   [DEF-091](/p/kanbanr/feature/DEF-091)), or a non-merge commit whose `Refs` trailer names the
   item or an earlier code touched it since the item first entered its build stage
   ([DEF-105](/p/kanbanr/feature/DEF-105)). A path the line's history renamed is judged at its path
   today, and a name that is no file is held in its own words;
3. every task on the item is complete, code tasks as well as docs tasks
   ([DEF-046](/p/kanbanr/feature/DEF-046));
4. every board doc linked under the Design's `### Affects docs` has changed since the item entered
   its stage, as for `affects_docs` (DEF-046).

The offer, `kanbanr check` and a move measure from when the item entered the stage it is in; a move
judges its gate before the item leaves. doctor, re-judging the gate an item passed to reach its
stage, measures `docs_updated` over the window that move used, from when the item entered the stage
it moved from, so a doc folded just before the move is not reported as unchanged after it, and its
warning names that stage ([DEF-074](/p/kanbanr/feature/DEF-074)).

When the sign-off is given it records the item's branch tips (`branch_heads`). A commit on the
branch after that which changes shipped code or a doc the item names lapses it: the Review page,
`kanbanr check` and the gated move all say so, naming the file, and a fresh sign-off can then be
given (DEF-046). A commit that changes only tests, or docs the item does not name, leaves it
standing; a rewritten branch, or a history that cannot be read, lapses it
([DEF-072](/p/kanbanr/feature/DEF-072); the rule is in
[Data flow](/p/kanbanr/docs/file/design/data-flow.md)).

An item with no documents at all is offered the sign-off once it has at least one task and all are
complete, and its Review entry says "changes no documents". An unreadable repository holds the
sign-off and says why. `NextGate.signoffs_held` names each held sign-off with what it waits for;
`kanbanr check`, the Review page and `kanbanr signoff` all read it, and the sign-off route refuses
a held sign-off, naming the unbuilt documents. A `docs-folded` already recorded stays recorded and
counts (ADR-0005): the rule decides what is offered, not what was given.

### 7. A lighter path for a kind ([FTR-019](/p/kanbanr/feature/FTR-019))

A process can say that an item of some kind, such as a chore, does not use every stage. The
shorter route is data in the process (`paths:`, described in
[Your own process](/p/kanbanr/docs/file/design/process-library.md)), built from the same checks.

- **Moves.** `ProjectConfig::transition_allowed_for(from, to, kind)` is the rule everywhere an item
  moves: `move`, `finish`, auto-advance, the batch path, `flow` and the release cut's search for an
  end status. With no path for the kind it is `transition_allowed`. On a path, an item moves only
  to the previous or next stage on it, to a no-op disposition, or back to the starting stage by the
  workflow's own edge. An item off its path (its kind was changed, or it sits in a no-op status)
  keeps the plain transitions, so it is never stranded. `path_between_for` is the shortest chain
  over that rule. A refusal names the path: "FTR-… is a chore: its path is Vision → Implementation
  → Migration → Operations".
- **Questions.** The first move off the starting stage also asks the path's `requires`, so a chore
  still records why it exists and how it is verified (G-2). `method_off` lists method parts (`design`,
  `design-review`, `docs`, `docs-folded`, `links`) not asked of the kind; `method::strip_gate`
  removes them from a copy of the gate that is judged, in the move check, in `next_gates` and in
  doctor's current-stage check alike; doctor takes that copy from `ProjectConfig::gate_for_kind`
  ([DEF-069](/p/kanbanr/feature/DEF-069)). doctor's docs-declared check
  (`doctor::scan_declared_docs`) reads the same copy, by the item's kind, both for the stage it is
  at and for the next one it counts under "Later stages will ask", so an item whose path leaves
  `docs` out is never told it names no docs ([DEF-070](/p/kanbanr/feature/DEF-070)). Approvals and sign-offs the entered stage names, and the
  TOGAF release sign-off, stay.
- **Surfacing.** `check`, the readiness endpoint and the review queue use the same rule, so a chore
  at Vision is told that Implementation is next and what it needs. The working agreement and the
  Workflow page gain a "Lighter paths" section listing each kind's stages (the skipped ones struck
  through), extra conditions and omitted parts. The board's columns do not change, and a feature is
  unaffected.
- **Every built-in path reaches the integrate stage ([DEF-042](/p/kanbanr/feature/DEF-042)).** The
  stage with the `integrate` role is where an item's branch merges into its line. A chore that
  skipped it merged only at the cut. So the agile chore path is Plan, Develop, Test, Review,
  Released (it skips Design only), and the design-control chore path adds Validation (it skips
  Inputs and Review). The agile chore keeps its `docs-folded` sign-off at Review
  ([FTR-028](/p/kanbanr/feature/FTR-028) delegates it there). A test,
  `every_built_in_path_reaches_the_integrate_stage`, holds every preset to this.
- **A custom path that skips it is warned about, not refused.**
  `ProjectConfig::paths_skipping_integrate` lists the kinds whose path never enters the integrate
  stage. `process check` prints `warning:` lines (and a `warnings` array with `--json`), and
  `config workflow` (file, process and edit forms) prints them through the same release-warning
  output: "the chore path never enters Review, where items merge into their line: with releases
  on, a chore merges only at the cut". The file still loads.

### 8. Parts and reads added in v0.8.0 ([FTR-006](/p/kanbanr/feature/FTR-006), [FTR-035](/p/kanbanr/feature/FTR-035), [FTR-078](/p/kanbanr/feature/FTR-078), [DEF-104](/p/kanbanr/feature/DEF-104), [DEF-105](/p/kanbanr/feature/DEF-105))

- **A sixth method part, `system-baseline`** ([FTR-006](/p/kanbanr/feature/FTR-006), [ADR-0028](/p/kanbanr/docs/file/decisions/0028-design-is-kept-at-three-levels-and.md)). `method::Part::SystemBaseline` puts the check `system_baseline_accepted` in the `@build` role gate: no item enters the build role until the person has accepted the project's system baseline ([the data model](/p/kanbanr/docs/file/design/data-model.md#the-system-baseline-ftr-006)), and a baseline row that changed since the latest acceptance is a warning per row, which a gate never blocks on. An exempt item is asked nothing. It is one of the five gate parts (`Part::GATES`); `links` is the only part that is not a gate fragment. Built-in processes carry it for a new project; an existing project opts in with `kanbanr catalog baseline init` or `kanbanr config method --on system-baseline`, and a project that never opts in is asked nothing (`ctx.system_baseline` is empty). The acceptance is a verdict of the person's, prepared by Claude as a `system-baseline` record and confirmed on the Review page in its own group. The check counts in the `definition` family of the next-stage read.
- **A rule that names more than one doc root** ([DEF-105](/p/kanbanr/feature/DEF-105)). A repository doc counts as written by an item when any commit carrying the item's `Refs` trailer, or sitting on one of its branches, touched it since the item first entered its build stage, merged or not; each doc is named by its path today, following the repository's renames.
- **A third decision mode** ([FTR-035](/p/kanbanr/feature/FTR-035), [ADR-0029](/p/kanbanr/docs/file/decisions/0029-a-decision-taken-in-the-conversatio.md)). `conversation` joins `monitor` and `delegated`: the verdicts `approve`, `ratify` and sign-offs are asked in the conversation and carried out by Claude with a one-time pass the hook made from the person's answer (`decisions::authorize` returns `Authorized::Heard`). Everything still goes through the verdict's own route and every check it makes; the monitor refuses a person's verdict in this mode with the way to decide.
- **What the next stage lacks, by family** ([FTR-078](/p/kanbanr/feature/FTR-078)). `NextStage.checks` tallies the gaps by `CheckFamily` (`definition`, `approval`, `signoffs`, `tests`, `docs`); `family_of` has no catch-all over `Check`, so a new check must be placed in a family before it compiles. A card says what its next stage asks in those words.
- **What a delegation holds** ([DEF-104](/p/kanbanr/feature/DEF-104)). `NextStage.delegated` lists the sign-off and approval gaps a delegation in force holds for Claude; they count in `missing` and not in `for_you`, so "waiting on you" only means the person's own.

## Board items (shipped in milestone [MS-007](/p/kanbanr/milestone/MS-007) "Process as configuration")

This was the plan; it has been built. A is [FEAT-112](/p/kanbanr/feature/FEAT-112), B is [FEAT-113](/p/kanbanr/feature/FEAT-113), C is [FEAT-114](/p/kanbanr/feature/FEAT-114) (with [FEAT-182](/p/kanbanr/feature/FEAT-182)), D is
[FEAT-115](/p/kanbanr/feature/FEAT-115), E is [FEAT-116](/p/kanbanr/feature/FEAT-116), F is [FEAT-117](/p/kanbanr/feature/FEAT-117), G is [FEAT-118](/p/kanbanr/feature/FEAT-118), and the first defect (H) is [FEAT-111](/p/kanbanr/feature/FEAT-111). [FEAT-188](/p/kanbanr/feature/FEAT-188)
and [FEAT-193](/p/kanbanr/feature/FEAT-193) added stage roles and made design-before-build the default. The table is kept as the
record of how the work was cut.

| Item | Scope | Depends on |
|---|---|---|
| A | `readiness.rs` single engine. Replace `check_report`, the doctor gap checks, `query::has_gap`, the `check --file` checks and the web chips (via the endpoint). Behaviour-preserving, plus a golden test. | — |
| B | `gates` config + validation + `effective_gates` legacy synthesis + store move enforcement + `--override` + schema 3 stamping. Status is read from the record, never inferred from the path; identity is recorded as given; item codes are treated as opaque keys | A |
| C | Sign-offs: model, `kanbanr signoff`, route, content-pinned lapse, approval `status` field | B |
| D | Transition targets: `start` via `on_enter: branch`, `finish` via a reachable terminal, auto-advance through gates, `first_active_status` no-op fix | B |
| E | Presets as data (default, togaf, pdca, design-control), `--preset` / `--from-file` / `--export`, mermaid gate notes, unknown-preset error | B, C |
| F | Surfacing: `check` next-gate output, phase-aware doctor, review queue sign-offs, monitor readiness endpoint + Workflow page + card chip, CLAUDE.md purposes | A, B, C |
| G | Skill, docs chapter, [ADR-0010](/p/kanbanr/docs/file/decisions/0010-process-is-configuration-kanbanr-owns-th.md), changelog; apply the new togaf preset to the downstream board | E, F |
| H (defect, separate, first) | `kanbanr claude guard` denies writes to files **outside the project repo** (it refused `~/.claude/plans/*.md`, the harness's plan file) and suggests a malformed `notes//home/…` path. It must decide only for paths inside the tracked repo. | — |

Each item got the house definition (statement, goals, Zachman, EARS requirements with named
tests) and its own branch. Order: H, then A → B → (C, D) → E → F → G.

## Part 2: cadence. Agile and Scrum with sprints and releases

The user asked for ready-made agile and Scrum setups that work on a timeline: sprints, and
releases that take finished items, following the common industry stages (plan, design, develop,
test, review, deploy/release, feedback, repeat). This builds on Part 1: stages are workflow
statuses with gates, and the new parts are **timeboxes** and **releases**.

Decided with the user:
- **Sprints are their own entity.** Milestones stay themes with dependencies.
- **Releases are planned up front.**
- **Estimates use story points**, with the unit chosen per project.

**Charter fit.** Sprints and releases here are timeboxing and shipping for one developer plus
Claude, which serves G-1 and G-5. Team ceremonies, per-person velocity and capacity by assignee
stay out; they belong to the opt-in team track ([MS-005](/p/kanbanr/milestone/MS-005)).

### Presets: common industry stages

Each preset below also carries the three no-op statuses. Transitions go one step forward or one
step back (rework is normal), or to a no-op. Feedback is not a status: it arrives as **new
backlog items linked to the release** they came from (`found_in: v1.2.0`, reusing the defect
record's field).

**`scrum`**: Backlog → Ready → In Progress → Review → Testing → Done → Released.

| Status | Gate | Notes |
|---|---|---|
| Backlog | — | default, no gate |
| Ready | **Definition of Ready**: statement, goals, requirements (EARS), `estimated` | — |
| In Progress | `approved`, `in_sprint` (assigned to the active sprint) | `on_enter: branch` |
| Review | `tests_named` | — |
| Testing | — | — |
| Done | **Definition of Done**: `tests_green`, `tasks_done` | — |
| Released | `in_release` | terminal, reached only by `release cut` |

The Scrum events map onto commands: sprint planning is `sprint plan`, the sprint review and
retrospective are `retro --sprint`, and the increment is `release cut`.

**`agile`**: the user's own stage list, for flow with or without sprints: Plan → Design →
Develop → Test → Review → Released.

| Status | Gate | Notes |
|---|---|---|
| Plan | — | default |
| Design | statement, goals, requirements, `approved` | — |
| Develop | how and where (Zachman), `tests_named` | `on_enter: branch` |
| Test | — | — |
| Review | `tests_green` | — |
| Released | `tasks_done`, `in_release` | terminal; warns on a missing sign-off |

**Not only code.** A project need not be software, so no stage name assumes code (hence
"Review", not "Code Review"), and the checks stay neutral. A "test" is any named verification,
and the `manual` kind already exists, so a document review or a sign-off counts. The
`on_enter: branch` action runs only where the project folder is a git repository; elsewhere
`start` moves the item without a branch and says so. A project can also drop the action from its
gates.

**Gate vocabulary additions** (in `readiness.rs`): `estimated` (points or days, per the project's
unit), `in_sprint`, `in_release`, `released`.

`in_sprint` holds only for a sprint that has started. See the next section.

### Sprints (new `projects/<id>/sprints.yaml`, the charter side-file pattern)

A sprint is `{code: SP-001, name, goal, start, end, capacity, state: planned|active|closed,
closed_at, carried: [..]}`. An item gains `sprint: Option<String>`.

Commands:
- `kanbanr sprint add --start <date> --length 2w --goal "…" [--capacity 20]`: the length
  defaults from the project's cadence.
- `kanbanr sprint plan SP-003 FEAT-… …` assigns items and warns when committed points exceed
  capacity.
- `kanbanr sprint start SP-003` makes it the active sprint. Only one is active at a time. A sprint
  dated to begin later starts today instead: the dates move to today and the length is kept
  ([DEF-041](/p/kanbanr/feature/DEF-041)). `sprint add` and `sprint edit` take `--start today` as well as a date.
- `kanbanr sprint close SP-003 [--carry-to SP-004|backlog]` moves unfinished items on, records
  the carry-over on the sprint and each item, and offers `retro --sprint SP-003`.
- `kanbanr sprint show SP-003` shows goal, dates, days left, committed vs done points, and a
  text burndown.
- `kanbanr sprint edit SP-003 [--name] [--goal] [--start] [--length | --end] [--capacity]` changes
  a sprint that has not started ([FTR-022](/p/kanbanr/feature/FTR-022)). A start moved alone keeps
  the length; `--length` and `--end` conflict; `--capacity 0` clears it; nothing is written until
  every field checks. A started or closed sprint is refused, because its dates and goal are what
  burndown and the retro read: add a sprint instead.
- `kanbanr sprint remove SP-003` removes a sprint that has not started and holds no item, so no
  `sprint` field is left pointing at it.

Burndown and velocity are **derived** from the move history the board already keeps (raw data
kept, reports derived). `retro` gains `--sprint`.

### Work starts in a sprint that has started ([DEF-041](/p/kanbanr/feature/DEF-041))

A sprint dated in the future must not be a running sprint, and work must not move past the
starting stage before there is one.

- **A rule kanbanr adds, beside the method's.** `ProjectConfig::first_move_requires(kind, to)`
  gives what the first move off the starting stage asks on top of the target's own gate: the kind
  path's conditions when `to` is on the path, and `in_sprint` when sprints are on, `to` is a
  working stage and the workflow never asks for `in_sprint` anywhere (`asks_in_sprint`: a gate's
  `requires` or `warns`, or a path's `requires`). The move check and `next_gates` both call it, so
  `check`, `doctor` and the move refuse and say the same thing. It covers every process, saved ones
  included, with no preset change and no drift. Scrum and agile already ask at In Progress, so
  nothing is added for them. With sprints off it asks nothing.
- **A future sprint reads as planned and is never rewritten.** `Sprint::state_on(today)` reads a
  stored `Active` sprint whose first day is ahead as `Planned`. `active_on(sprints, today)` and
  `active` use it, and `as_of` gives the copies the show routes print. Reading a board never
  rewrites it ([ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md)).
  A start that does not parse keeps the stored state.
- **`in_sprint` says which gap it is.** `Context` carries `sprints_off` and `sprint_starts`. An item
  planned into a sprint that has not started gets "sprint not started" with its first day and
  `kanbanr sprint start <SP>`. Otherwise the older "not in the sprint" and "no active sprint"
  gaps stand.
- **`sprint start` starts today.** `sprints::start_on` moves a sprint dated ahead to today and
  keeps its length, then says so. A sprint dated in the past keeps its dates. `first_day` accepts
  `today` as well as `YYYY-MM-DD`, in `sprint add` and `sprint edit`. "Today" is UTC.
- **Doctor names a sprint started early.** `scan_sprints_started_early` warns about a sprint
  stored `Active` whose first day is ahead, and names `kanbanr sprint start <SP>` as the way out.
  It writes nothing, and goes when the sprint starts.
- **Unchanged.** `sprint edit` and `sprint remove` keep their rule: they refuse a sprint that has
  started ([FTR-022](/p/kanbanr/feature/FTR-022)). The skill and the guides tell Claude to start
  the sprint today.

Item: [DEF-041](/p/kanbanr/feature/DEF-041). The stored fields are in [Data model](/p/kanbanr/docs/file/design/data-model.md).

### Releases (new `projects/<id>/releases.yaml`)

A release is `{version, name, target, state: planned|shipped, shipped_at, tag, notes_doc,
carried: [..]}`. An item gains `release: Option<String>`. Releases are planned up front, as the
user chose.

Commands:
- `kanbanr release add v1.2.0 --target <date>` creates a planned release.
- `kanbanr release plan v1.2.0 FEAT-… …` assigns items to it.
- `kanbanr release cut v1.2.0 [--tag]` ships the planned items that are Done (what makes a release
shipped, and when, is in Part 3):
  - moves them to the terminal status through its gate;
  - writes release notes from their statements and requirements to the board doc
    `releases/v1.2.0.md`;
  - optionally tags the code repo;
  - carries unfinished planned items to the next planned release, or back to unplanned, and
    records the carry-over.
- `kanbanr release remove v1.2.0` removes a release that is only planned and holds nothing: no
  stage entered, no branch, no notes, no item planned into it, no patch of it
  ([FTR-022](/p/kanbanr/feature/FTR-022)). Each refusal names its reason.
- `kanbanr feature add --found-in v1.2.0` records feedback against a shipped release.

### Estimates

An item gains `points: Option<f64>` beside `estimate_days`. The config gains `estimate_unit:
points|days` and `cadence: {sprint_length_days, release: per_sprint|every_n|on_demand}`. The
cadence is used only as defaults for setup and `sprint add`.

### Kick-starting a project (the setup interview, [FEAT-100](/p/kanbanr/feature/FEAT-100) skill)

The process step of the interview offers these presets: default, scheduled, scrum, agile, togaf, pdca,
design-control, or the team's own file. The older built-in default (Deferred, Planned, Scheduled, Completed) is the `scheduled` preset.

**As built ([FTR-022](/p/kanbanr/feature/FTR-022)).** Setup asks whether to work in sprints and
releases, and nothing about their details, and it creates no sprint and no release. The defaults
apply (14-day sprints, releases on demand), and the first sprint or release is made when the user
asks for it, with its goal, first day (default next Monday), capacity or version and target known
by then. The setup plan runs `config workflow --preset scrum`, `config cadence --sprints on|off
--releases on|off` (and `--has-ci on|off` when releases are on), and writes a **working agreement**
doc, `process/working-agreement.md`. That doc renders the Definition of Ready and Definition of
Done straight from the gates, so it can never disagree with what is enforced.

**As built ([FEAT-194](/p/kanbanr/feature/FEAT-194), 21 Oct 2026).** The cadence question is now
asked for **every** process, not only those that switch sprints on: setup's questions
(`project::setup_questions`, which `kanbanr where --json` lists) are board, process, cadence, CI
only when releases are on ([FTR-022](/p/kanbanr/feature/FTR-022)), the commit identity once for the
board and the repository together when git has none, then the charter, drafted from the repository
and confirmed as one question. The name and description are not asked: `where --json` gives
`suggested_name` and `suggested_description` (the README's first sentence, else the manifest's
`description`) for Claude to read. After the answer the plan shows the git model that follows,
from `kanbanr git model --sprints on|off --releases on|off`, which needs no board and gives the
same model the board will derive once the cadence is applied (`line`, `branch_from`,
`production_at`, `kanbanr_merges`, `pushes`). The method itself (the build-ready design, the docs
fold-in, live links, the git model, releases, carry-over and the milestone review) is stated
once, by stage role, in the skill's "The method by stage role" and in the book's
[The method by stage role](https://kanbanr.startr.trade/using/the-method.html#the-method-by-stage-role);
a personal instruction file restating it is no longer needed.

### Timeline and monitor

- **Gantt/Schedule:** sprints show as sections, releases as `milestone` markers.
- **Board:** a sprint selector (the active sprint by default when the preset uses sprints), and
  a header with goal, dates, days left, committed vs done points, and a small burndown.
- **New Releases page:** each release's planned scope, % done, target date and a notes link.

### Part 2 items (shipped in milestone [MS-008](/p/kanbanr/milestone/MS-008) "Cadence: sprints and releases")

Built as I is [FEAT-119](/p/kanbanr/feature/FEAT-119), J is [FEAT-120](/p/kanbanr/feature/FEAT-120), K is [FEAT-121](/p/kanbanr/feature/FEAT-121), L is [FEAT-122](/p/kanbanr/feature/FEAT-122) and M is [FEAT-123](/p/kanbanr/feature/FEAT-123). Release stages,
patch releases and the git model came later ([FEAT-183](/p/kanbanr/feature/FEAT-183) to [FEAT-185](/p/kanbanr/feature/FEAT-185), [FEAT-189](/p/kanbanr/feature/FEAT-189) to [FEAT-191](/p/kanbanr/feature/FEAT-191)).

| Item | Scope | Depends on |
|---|---|---|
| I | Sprints: side file, item field, CLI, routes, `in_sprint` gate, derived burndown/velocity, `retro --sprint` | B |
| J | Releases: side file, item field, plan/cut, notes doc, optional tag, carry-over, `in_release` gate, `--found-in` feedback | B |
| K | Points + `estimate_unit` + cadence config; capacity warnings; `estimated` check | B |
| L | Presets `scrum` and `agile`; the setup-interview kick-start (skill) and the working-agreement doc rendered from gates | E, I, J, K |
| M | Monitor: sprint selector and header, Releases page, Gantt/Schedule sprints and releases | I, J |

### Part 2 verification

- **Scrum end to end in a scratch repo, run as a probe:**
  - Set up with the scrum preset: Sprint 1 and v0.1.0 exist, and the working agreement lists
    the DoR/DoD from the gates.
  - An item without an estimate is refused Ready; one outside the active sprint is refused In
    Progress.
  - Plan, work and finish two items; close the sprint with one carried over; check burndown and
    velocity against the history.
  - Cut v0.1.0: only the Done items move to Released, notes are written, and the unfinished item
    is carried to v0.2.0.
  - `feature add --found-in v0.1.0` links the feedback.
- **Agile:** the preset's gates run end to end the same way, without sprints.
- **Monitor:** headless screenshots of the sprint header and burndown, the Releases page, and a
  Gantt with sprints and releases.

## Part 3: release stages, commit gates and the cut

A release moves through **release stages**, a list in `cadence.release_stages`. Each stage has a
gate in `cadence.release_gates`, the same idea as a status gate: what must hold before the release
enters it (`requires`, and `after`), and what entering does (`on_enter`). `kanbanr release
promote <V> [stage]` plans the whole promotion first, refuses with every missing condition, then
takes the git steps (undone in reverse if one fails) and then writes the board.

- **Actions** (`ReleaseAction`): `branch` makes `release/<V>` from the line of integration;
  `prepare` commits the version files, changelog heading and notes draft onto it; `move_main`
  fast-forwards main to the release tip; `tag` tags the tip. Each is placed at one stage.
- **Checks** (`ReleaseCheck`, the names `--requires` takes): `items_finished`, `prepared`,
  `main_at_release`, `pushed`, `gate_passed`, `tag_passed` and `items_merged`. Two more names
  appear only in a plan and cannot be declared on a stage: `stage_passed`, the row for an `after`
  condition, and `merged_items_ship` ([DEF-029](/p/kanbanr/feature/DEF-029), below). Two more are
  plan-only too, `later_tests_green` and `untested_accepted` ([DEF-043](/p/kanbanr/feature/DEF-043), below).
  `ReleaseCheck::ALL`
  and each check's one-line meaning feed the unknown-check error, so the list it prints is always
  the list there is.
- **Compatibility.** Every field here is additive and an older binary keeps what it does not know
  through `extra`; an older binary that meets an unknown check name refuses the gate, which is the
  existing rule for a guardrail that cannot run ([ADR-0004](/p/kanbanr/docs/file/decisions/0004-a-guardrail-that-cannot-run-steps-aside.md)).

### Recommended stages ([FTR-020](/p/kanbanr/feature/FTR-020))

The recommended stages are candidate, main and tag. A board that already had release stages keeps
them, and a board whose `release_stages` is empty still reads as the four stages it always read as
(candidate, test, staging, production). When releases are turned on and no stages or gates are named,
the write itself puts the recommended three in `config.yaml`, where they are visible, editable and versioned
with the board. Reading a board never writes them ([ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md)). `Cadence::recommended(has_ci)` builds
them:

| Stage | Requires | On enter |
|---|---|---|
| candidate | `items_merged` ([FTR-021](/p/kanbanr/feature/FTR-021)) | `branch`, `prepare` |
| main | `items_finished` | `move_main` |
| tag (the cut) | `main_at_release`, `pushed`, and `gate_passed` when `has_ci` | `tag` |

- `cadence.has_ci` (`kanbanr config cadence --has-ci on|off`, or `has_ci` on the cadence route) says
  the project has a CI. Without it `commit_gates` stays empty and the tag does not wait for a
  result. Setting it on a board that still has exactly the recommended stages rewrites the tag gate
  and sets `commit_gates: [ci]`. On a board whose stages the project chose, no gate changes and the
  write returns a note: "no release stage waits for CI. To require it at the tag: ...".
- Changing `release_stages` on a board whose gates are still the recommended ones clears the gates,
  so the new stages take the defaults. A gate the project changed makes the board no longer
  "recommended", so the existing refusal stands.
- **A stage that does nothing is said so.** A stage before the cut with no `requires`, no `after`
  and no `on_enter` is *inert* (`ReleaseGate::is_inert`, `Cadence::inert_stages`): promoting to it
  only records that the release passed it. The cadence and release-stage writes return one
  `warnings` entry per inert stage configured, worded once in `Cadence::inert_warning`; the CLI
  prints it as `warning:`, `release stages` marks the row "does nothing", and the Releases page says
  so on the button. A stage after the cut is a confirmation, never inert.

### Waiting on the items and on earlier stages ([FTR-021](/p/kanbanr/feature/FTR-021))

- **`items_merged`**: every item planned into the release, apart from those in a no-op status, is
  merged. "Merged" is `gitmodel::is_integrated`: the item is at the stage with the `integrate`
  role, at the `release` role's stage, or at a non-no-op end status. Moving an item into the
  integrate stage is what merges its branch when the git model is on, so the check reads the board
  only and works without a repository. The detail names each item that is behind and the fix names
  the move that integrates it: "{c} is at {status}: integrate it into {branch} with `kanbanr
  feature move {c} "{target}"` from the project folder (it merges {c}'s branch), or plan it into
  another release" ([DEF-077](/p/kanbanr/feature/DEF-077)).
- **Implied release checks** ([DEF-077](/p/kanbanr/feature/DEF-077)). Under the git model kanbanr
  asks `items_merged` of the stage that moves main, or the cut where none does, unless an earlier
  stage already asks it. A process cannot configure it away: main never moves to a release that
  lacks one of its planned items. `Cadence::implied_requires(index)` is the one rule; it reads the
  declared `requires` only, so a baseline stage gate ([FTR-033](/p/kanbanr/feature/FTR-033)) neither
  adds nor removes it. It is derived from the cadence, never written into `release_gates`
  ([ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md)), and
  `ReleaseStageView.implied` carries it. `work_out` adds the implied checks of each stage entered
  after the declared ones, as `PlanCondition`s with `implied: true`. `release stages` appends
  `items_merged (implied)` to the stage's REQUIRES (the baseline's gates follow on their own line),
  and the CLI plan and the Releases page word the condition `items_merged (implied): …`
  (`releaseAction.ts`). With the recommended stages candidate already asks it, so nothing is
  implied.
- **Integrating into the item's own release needs no reason** ([DEF-077](/p/kanbanr/feature/DEF-077)).
  The cut-wait reason of [DEF-019](/p/kanbanr/feature/DEF-019) is not asked when
  `gitmodel::integrates_into_release` holds: the move integrates, and merges the item's branch into
  the branch of the untagged, unshipped release it is planned into. An item with no branch still
  needs the reason to reach its end status.
- **`after: [stage, ...]`** on a gate: the release has been moved forward into each named stage.
  It is a gate field, not a check, because a check name takes no argument. `entered_stages` reads
  the stage changes oldest first: a change into a stage at or after the previous one counts, a move
  back does not, and a stage a named promotion jumped over leaves no change, so it is never
  entered. The history is read before the move, so entering the required stage in the same
  promotion does not count. That is what stops `release promote <V> tag` from jumping over a CI
  stage. `validate_release_gates` requires each `after` name to be an earlier stage of the project.
  kanbanr records that the stage was *entered*; it does not claim that anything passed there.
  `kanbanr config release-stage <stage> --after ci` sets it; `release promote --plan` lists every
  condition.
- The recommended candidate stage requires `items_merged`, so a release is branched only once its
  items are merged ([FTR-021](/p/kanbanr/feature/FTR-021)). A board that already had release stages keeps
  its own gates: reading it never adds a condition.

### Commit gates: a recorded CI result ([FTR-002](/p/kanbanr/feature/FTR-002))

kanbanr never reads a result from a CI server ([ADR-0017](/p/kanbanr/docs/file/decisions/0017-shipping-is-recorded-as-the-user-s-confi.md), accepted). A person looks at their CI and
records the verdict; the project's own `make ci` records its local run.

- **A result** (`gates::GateResult`) is a name (`ci`, `local`, `security`: lowercase letters, digits,
  `-`, `_`), one full commit, passed or failed, who and when, a source (`person` or `local`), an
  optional `http(s)` link to the run and a note. `gates::record` writes it as
  `gates/<name>/<UTC time>-<sha7>.yaml` in the project folder, a new file per run and never
  rewritten. `gates::newest(results, name, commit)` is the last result for that exact commit; a
  result for another commit says nothing.
- **Which gates a project requires** is `cadence.commit_gates` (`kanbanr config commit-gates ci`;
  empty clears). `gate_passed` holds when every one of them has a passed result for the release
  tip. It is refused while `commit_gates` is empty, and a stage after the tag is judged by
  `tag_passed` instead. For a promotion that makes the preparation commit, the tip does not exist
  yet, so the condition is not held and says to promote to the preparing stage first and record
  the result once it is on the branch.
- **CLI and route.** `kanbanr gate record <name> --passed|--failed [--commit REV] [--url LINK]
  [--note TEXT]` defaults `--commit` to HEAD and refuses a pass while the working tree has
  uncommitted changes, since the pass would not be about HEAD. `kanbanr gate list [--name]
  [--commit]` lists results, newest first. The routes are `GET` and `POST
  /projects/{p}/gate-results`. The Releases page offers **Record result** beside an unmet
  `gate_passed` row, fixed to the plan's release tip. Wording says "your CI", never a product.
- **`make ci` records itself.** After it has judged that the real board did not move,
  `scripts/ci_local.py` runs `kanbanr gate record local --source local` for the HEAD commit: a
  failure is always recorded, a pass only on a clean tree. A project that wants its local run
  required adds `local` to `commit_gates`.
- **A pass carries across a documentation-only change** ([DEF-031](/p/kanbanr/feature/DEF-031)).
  Results stay exact-commit, but when the release tip has no result of its own, `gates::carried`
  takes the newest result of that gate for an ancestor commit when it passed and every path changed
  since (`coderepo::changed_paths`, a tree diff with no checkout) counts as documentation
  (`gates::is_docs_path`). The held detail names it: "ci passed on abc1234 (recorded by Ada L,
  2026-11-04); only documentation changed since (2 file(s))". A failed newest result, or a change to
  any other path, gives the ordinary "no recorded result". `cadence.gate_docs` sets what counts: unset
  means `docs/` and `*.md`, an empty list means nothing does; an entry is a folder ending in `/`, a
  suffix starting `*`, or an exact path, and an empty entry, one with `..` or one starting `/` is
  refused naming it. `kanbanr config gate-docs <ENTRY>... [--none]`, route
  `PUT /projects/{p}/config/gate-docs`. The preparation commit a promotion itself would add is never
  covered.
- **Claude is not the recorder.** A CI verdict is the user's, like a sign-off. The guard refuses
  `gate record` when Claude runs it ([FTR-002](/p/kanbanr/feature/FTR-002) T6, with [FTR-024](/p/kanbanr/feature/FTR-024)), so
  Claude is told what is missing and never records it.

### Stages after the tag ([FTR-026](/p/kanbanr/feature/FTR-026))

Three facts that used to be one are kept apart: **tagged** (the commit carries the version tag, a
git fact), **confirmed** (a person says a later stage is done, with an optional note) and
**shipped** (the last stage is confirmed).

- The **cut stage** is the stage holding the `tag` action (`Cadence::cut_index`), not necessarily the
  last. `effective_release_gates` gives the default `tag` to the last stage only when no declared
  gate holds it. Stages after the cut can only confirm: a gate there that lists an action is
  refused, `tag_passed` is allowed only there, and `move_main` after `tag` stays refused. The first
  stage after the cut with no declared gate gets `requires: [tag_passed]` when `commit_gates` is not
  empty, with the purpose "Confirm what you checked here". A project with no stage after the tag
  has the cut last, so tagging ships at once, as every board did before.
- **Data.** A release gains `tagged_at`, `tag_commit` and `superseded_by`; "tagged, not shipped" is
  a tagged release still `Planned`. A confirmation is a `StageChange` whose `reason` is the note.
  `cadence.tag_gate` (`kanbanr config tag-gate <name>`) names the commit gate that judges the tag,
  else the first of `commit_gates`.
- **Tag and ship.** `releases::tag_release` records the tag; `releases::ship_release` ships the
  release (items to their end status through `move_feature_for_cut`, notes, `Shipped`, carry-over).
  `promote_with` calls the first when the move enters the cut stage and the second when it enters
  the last stage, both when one move enters both. A failed ship after a successful tag leaves the
  release tagged and unshipped, a state the page already shows, so the person confirms again.
- **The tag's result.** `tag_result` is the newest result of the tag gate for `tag_commit` recorded
  at or after `tagged_at`, so a pass from before the tag does not stand in for a run on the tagged
  commit. It reads the board only. `tag_passed` holds on a passed result; otherwise it says no
  result has been recorded since the tag, or that the run failed with its note. The plan carries
  `confirm`, `ships` and `tag`, and the button reads "Confirm {stage}".
- **A failed tag.** `kanbanr release add <V> --patch-of <parent> --from-failed-tag [--link URL] [--notes TEXT]` (route
  `POST /projects/{p}/releases/{v}/patch-from-tag`) works only on a tagged, unshipped release whose
  tag result is failed. It makes the patch branch from the tag, files a defect "Fix the failed CI
  run on {parent}" holding the link and notes, plans the defect and every item planned into the
  parent into the patch, and sets the parent's `superseded_by`. Nothing is written unless the
  branch is made, and the patch is taken back if a later write fails. `add_patch` accepts a tagged
  release as a parent. `release_line` reads "Tagged in v1.0.0, not released yet" or "Superseded by
  v1.0.1".
- **The Releases page** shows a tagged release's panel: the tag and its recorded result, or "No
  result recorded since the tag" with **Record result**. On a failed result the confirmation is not
  offered; **Check again** refetches the plan (no server is contacted) and **Start a patch release**
  opens the form. On a pass, **Confirm {stage}** takes an optional note. `release promote --note`
  sends that note.
- **Merged work is held, not carried** ([DEF-029](/p/kanbanr/feature/DEF-029)). `ship_release`
  still carries what `ship_to` refuses, which is right for work that is not done. It is wrong for an
  item whose code is already merged (`gitmodel::is_integrated`, not a no-op status): the tag holds
  it, the notes of the release it left do not. So when a promotion enters the stage that tags, or
  the last stage, `work_out` adds the plan-only condition `merged_items_ship` (on the stage that
  tags, else the last), unless a stage already requires `items_finished`, which refuses every carry.
  `merged_but_carried` lists, from the cut preview and the board alone, each merged item that would
  carry; the detail reads "[FEAT-010](/p/kanbanr/feature/FEAT-010) is merged into v1.0.0 but would carry over: <why>" and the fix
  says to give what it lacks on the Review page (`kanbanr check FEAT-010` lists it) or to plan it
  into another release. A held condition feeds `missing`, so the promotion refuses; an item not done
  or not merged is still carried with its reason. `release cut` called directly has no plan to hold
  and keeps carrying. Only the person's sign-offs fill a gate
  ([ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md)).
- **Doctor says what the board knows is untrue** ([DEF-029](/p/kanbanr/feature/DEF-029)), as warnings
  that go away with their cause and write nothing. `releases::stranded` finds an item planned into a
  shipped release that is at neither an end nor a no-op status: "[FEAT-010](/p/kanbanr/feature/FEAT-010) is planned into v1.0.0,
  which shipped on 2026-11-04, but is at Migration: <why>. Give what it lacks, or plan it into a
  coming release" (`<why>` is `ship_to`'s refusal, else "nothing holds it: move it to <end>"); an item
  the cut carried is planned into another release and is not named. `sprints::outside_running_sprint`
  finds a live item planned into an unshipped release, in no sprint, while a sprint runs; doctor says
  "[FEAT-010](/p/kanbanr/feature/FEAT-010) is planned into v1.1.0 but into no sprint, and SP-003 is running: kanbanr sprint plan
  SP-003 [FEAT-010](/p/kanbanr/feature/FEAT-010)", and is silent when no sprint runs. `release plan` (route `POST .../releases/{v}/plan`)
  adds `not_in_sprint: [{code, sprint}]` to its reply when any of the items it just planned are in
  no sprint, and the CLI prints the same command; nothing plans them into the sprint itself.
  Claude plans an item into the running sprint when it plans it into a release, and leaves the
  sign-off that holds a merged item to the person.
- **Items stay held** until the last stage is confirmed, because
  [DEF-019](/p/kanbanr/feature/DEF-019) reads the release's `Shipped` state (see
  [Data flow](/p/kanbanr/docs/file/design/data-flow.md)). `Cadence::inert_stages` skips stages after
  the cut.

### Tests that need a push, and shipping untested work ([DEF-043](/p/kanbanr/feature/DEF-043))

Some checks need main pushed, a tag or a stage that comes later, so the item's own gate cannot
wait for them and Promote to main must not either.

- **A test says when it can be checked.** `TestRef.at` is empty at the item's gates, `pushed`,
  `cut`, or the name of a release stage. `readiness`'s `tests_green` ignores a requirement whose
  not-green tests all have an `at`, so the item moves on and the release stage it names waits.
  `at` is part of the definition, so changing it lapses an approval. `set_feature_definition`
  refuses an `at` when releases are off, and one that is not `pushed`, `cut` or a stage of the
  project (`check_test_stages`).
- **Which stage waits.** `Cadence::stage_for_check(at)`: empty gives none; `cut` gives the stage
  holding the tag; `pushed` gives the first stage whose gate requires `pushed`, else the cut's; a
  stage name gives that stage; a name that is no longer a stage gives the cut's.
- **`later_tests_green`.** In `work_out`, a forward promotion into a stage other than the cut
  holds while any test of the release's items (not no-ops) that is not green, in a requirement
  with no green test, is checked at that stage or before it. The detail names each, as
  "FEAT-005 R-2 (name) is checked at main and is not green". The condition carries the
  `CODE/R-n` list in the new `PlanCondition.refs`. After the cut, only tests waiting for a stage
  past the cut count, since the cut's own are the person's to accept.
- **`untested_accepted`, at the cut.** `releases::untested(project, codes, cut_stage)` lists the
  requirements of the items that ship that have tests and none green, apart from those whose
  not-green tests all wait for a stage after the cut. When there are any, the plan holds until the
  person accepts exactly that list. `cut_as` and the promote route take `accept_untested`
  (`CODE/R-n`); an acceptance that differs from the list does not hold. The Releases page offers
  the acceptance, and the check never lets Claude supply it
  ([ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md),
  [ADR-0017](/p/kanbanr/docs/file/decisions/0017-shipping-is-recorded-as-the-user-s-confi.md)
  read; the acceptance is part of the person's cut).
- **It is recorded and named.** The accepted list goes on the `StageChange` as
  `accepted_untested`, and the notes gain a "Not verified in this release" section
  (`not_verified_section`) with each requirement's text and the tests not run. Nothing is added
  when none was accepted.
- **An open override holds the item.** `ship_to` refuses an item with an open Claude override
  ("its override waits for the person to ratify on the Review page"), finished or not. So the cut
  preview shows it as not shipping, and the checks that read `ship_to` (`items_finished`,
  `merged_items_ship`) hold Promote to main until it is ratified.
- **Plan-only, and the check lists agree.** Neither check is in `ReleaseCheck::ALL`, and neither
  can be declared on a stage; the plan works them out after the declared ones.
  `release promote --plan` and `feature show` ("checked after main is pushed") show them.

Item: [DEF-043](/p/kanbanr/feature/DEF-043). Where the override is stamped and ratified: [Data flow](/p/kanbanr/docs/file/design/data-flow.md).

### A change to a release past candidate ([DEF-031](/p/kanbanr/feature/DEF-031))

A change to a release returns it to a state from which the process is followed again.

- **Sent back.** Moving an item into the integrate stage merges its branch into its line, which for an
  item planned into an unshipped release is `release/<V>`. `gitmodel::move_item` (it now takes `by`)
  first calls `releases::open_for_merge`; after a real merge (not `already`) it calls
  `releases::send_back`. When the release is past its first stage (`cadence.stages()[0]`) and not
  tagged, it returns to that stage with one more `StageChange` carrying the new additive key `item`
  (the code that sent it back), `by`, `at` and a reason that names the item and lists the steps. The
  move reply carries `release_sent_back: {version, from, to, item, steps}` (and `Moved.sent_back`),
  and the CLI prints where the release is and the steps. Nothing is changed for a release at its
  first stage, without a stage, or shipped. A failed send-back leaves the merge and the move done
  and puts the command that does it by hand in the reply's note. It is automatic, not a verdict: no
  sign-off is recorded and Claude confirms no stage.
- **Tagged, unshipped: refused.** A tag names one commit, so a merge into the branch of a release
  that is tagged and not shipped is refused before anything changes, naming the tag and
  `kanbanr release patch <V>` (on the Releases page, Start a patch release).
- **The steps are shown.** The plan carries `returned: {item, by, at, from, steps}` while the release
  has not been cut again (`open_return`), on the Releases page as a panel above the one button and in
  `release promote --plan` and `release stages`. `returned_steps` keeps only what the project's stages
  have, in order: update the notes (a notes path is set), run the gate again (`commit_gates`),
  promote to the stage holding `move_main`, push and wait for CI, cut. Saving the notes moves main
  as before and does not send the release back.
- **The cut is guarded.** For a returned release, entering the stage that tags also requires
  `main_at_release` and `pushed` (when some stage moves main) and `gate_passed` (when `commit_gates`
  is set), added to the stage's own `requires`, never replacing them.
- **Notes name the gaps.** `ReleaseNotes.unmentioned` lists the items planned into the release (not
  no-op) whose code the notes do not contain as a whole code (`DEF-03` is not found in `DEF-030`);
  empty once shipped. The Releases page shows "Not mentioned yet: ..." beside the notes and
  `kanbanr release notes <V>` prints it.

Everything is additive and derived except the one `StageChange.item` key; reading never rewrites
([ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md)).

## Delivery order

Each item is merged, tested and usable on its own:

1. **H**: the docs-guard defect that blocked this plan file.
2. **Part 1, A → B → (C, D) → E → F → G**: one readiness engine, declarable gates, sign-offs,
   transition targets, presets as data, surfacing, then skill, docs and [ADR-0010](/p/kanbanr/docs/file/decisions/0010-process-is-configuration-kanbanr-owns-th.md). The downstream board moves
   to the progressive TOGAF preset after E.
3. **Part 2, I, J, K → L → M**: sprints, releases, points, the Scrum/agile kick-start, cadence
   views.

All of it shipped in this order. Every item was recorded on the board with the house definition,
approved by the user, and built on its own branch.

## How the plan was recorded on the board (one batch)

- **Milestones:**
  - [MS-007](/p/kanbanr/milestone/MS-007) "Process as configuration" (depends on [MS-006](/p/kanbanr/milestone/MS-006)).
  - [MS-008](/p/kanbanr/milestone/MS-008) "Cadence: sprints and releases" (depends on [MS-007](/p/kanbanr/milestone/MS-007)).
- **Items:** H in [MS-006](/p/kanbanr/milestone/MS-006) as a defect, A–G in [MS-007](/p/kanbanr/milestone/MS-007), and I–M in [MS-008](/p/kanbanr/milestone/MS-008), with `depends_on` taken
  from the tables above. Each gets the house spec (`## Problem` / `## Behavior` / `## Out of
  scope`) and a full definition: statement, goals, Zachman, and EARS requirements with named
  tests.
- **This plan** is saved as the board doc `design/process-as-configuration.md`. [ADR-0010](/p/kanbanr/docs/file/decisions/0010-process-is-configuration-kanbanr-owns-th.md) was
  drafted as `proposed` and accepted when G landed.

## Critical files

- `api/crates/kanbanr-core/src/config.rs`: `ProjectConfig` (+`gates`); presets move out
- `api/crates/kanbanr-core/src/readiness.rs` (new); `graph.rs` (`is_terminal_status`,
  `is_live_work`, `waits_for_cut`)
- `api/crates/kanbanr-core/src/releasegates.rs` (release stages, checks, recommended stages),
  `releases.rs` (`tag_release`, `ship_release`, `entered_stages`, `patch_from_failed_tag`),
  `gates.rs` (recorded CI results), `review.rs` (the queue and `line_diff`)
- `api/crates/kanbanr-core/src/store.rs`: `check_start_gate` → gate evaluation in
  `move_feature_on`, `set_workflow` validation, auto-advance (`set_task_state_on`), sign-off
  writes
- `api/crates/kanbanr-core/src/models.rs`: `Signoff`, `ApprovalEvent.status`,
  `Transition.override`
- `api/crates/kanbanr-core/src/doctor.rs`, `dispatch.rs` (routes, `build_project_config`,
  `apply_workflow`, the review queue), `query.rs`, `mermaid.rs`
- `api/crates/kanbanr-cli/src/main.rs`: `run_start`, `run_finish`, `check_report` (removed),
  `check_definition_file`, `ConfigCmd::Workflow`, the new `Signoff` command, and the claude
  guard (item H)
- `web/src/pages/{WorkflowPage,ReviewPage,BoardPage,FeaturePage}.tsx`, `web/src/types.ts`,
  `web/src/api.ts`
- `skill/kanbanr/SKILL.md`, `docs/src/using/processes.md` (new), `docs/src/using/the-method.md`,
  `CHANGELOG.md`

## Verification

- **Golden:** with no `gates`, every existing core and CLI test passes unchanged, and a table test
  asserts `effective_gates` gives the same allow/refuse decisions as the current
  `check_start_gate` over all status pairs of both presets.
- **One engine:** for a fixture set of items, `check`, `doctor` (next-gate), `query --gap`,
  `check --file` and the readiness endpoint report the same gaps. This is the regression test
  for the drift found today.
- **Gates:**
  - A block refuses the move and lists the gaps; `--override` passes and records the reason in
    history; a warn moves and reports.
  - Unknown check or status names are rejected on `set_workflow`.
  - `kinds:` limits a gate to those kinds.
  - Schema 3 is stamped only with gates, and an older schema-2 reader refuses a schema-3 board.
- **Sign-offs:** recording one needs an identity; it lapses when the definition changes; the gate
  passes only while it is current; the monitor button records it as the commit identity.
- **Transitions:**
  - TOGAF: `start` branches at Implementation, not Business Arch.
  - `finish` from Implementation reaches Operations through the allowed edge.
  - Auto-advance doesn't fire past an unmet gate.
  - PDCA end to end in a scratch repo.
- **End to end on a scratch board, walked by the scratch-probe method used today:**
  - Apply the togaf preset, add an item in Vision.
  - `check` names the Business Arch needs; fill them, approve, move.
  - Repeat through each phase, re-approving where the definition grew.
  - Record the release sign-off from the Review page (headless Chromium click), then `finish`.
  - The approval trail shows the phase of each approval.
- **Monitor:** a headless screenshot of the Workflow page with gates, plus the card chip.
- **Gates on every item:** fmt, clippy `-D warnings`, the full test suite, `npm run build` and
  `check:ui`/`check:docs`, and the legacy-load invariant (`kanbanr board` + `feature show` on this
  board with zero YAML diff).

## Out of scope


- Team ceremonies, per-person velocity and assignee capacity (the [MS-005](/p/kanbanr/milestone/MS-005) team track).

- Script or command checks (the user chose sign-offs).
- Multi-approver quorum or roles (enterprise RBAC is a charter non-goal).
- Workflow editing in the monitor (the monitor stays a viewer, except for the verdict buttons).
- Any claim of ISO compliance.




