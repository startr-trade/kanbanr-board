# Data model

Everything is human-readable files under `data/projects/<name>/`:

| File | Holds |
|------|-------|
| `config.yaml` | statuses, allowed transitions, displayed/no-op states, and the lighter `paths` a kind may take ([FTR-019](/p/kanbanr/feature/FTR-019)) |
| `features/FEAT-*.yaml` | a feature item: spec, status, milestone, todo-lists, fields |
| `milestones/MS-*.yaml` | a milestone and its `depends_on` (a DAG) |
| `sprints.yaml` | the sprints; one that has not started can be edited or removed, one that has is a record ([FTR-022](/p/kanbanr/feature/FTR-022)) |
| `releases.yaml` | the releases; one that is only planned and holds nothing can be removed ([FTR-022](/p/kanbanr/feature/FTR-022)) |
| `pins/<CODE>/<rev>.md` | the text of a spec as a design sign-off saw it, named by its hash and written once ([FTR-023](/p/kanbanr/feature/FTR-023)) |
| `activity.yaml` | the per-project changelog (newest first) |

A **feature item** is an epic: a markdown specification plus one or more persistent **todo-lists**
whose tasks are tri-state. When every task is done the feature auto-advances to Completed.

## What a verdict covers

An approval, a ratification and a sign-off each record the text they were given on, so a later
change can be judged against it.

- **The definition, part by part** ([FTR-018](/p/kanbanr/feature/FTR-018)). Besides `rev` (a hash
  of the whole definition), the standing `approval` and every given `signoffs` entry carry `parts`:
  a map from a part key to the hash of that part. The keys are `statement`, `goals/<id>`,
  `zachman/<column>`, `design_doc`, `exempt`, `requirements/<id>`, `requirements/<id>/tests/<name>`
  and `extra/<key>`. A test's state is not part of its hash. The `approvals` log carries no
  `parts`.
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

## Kinds and paths

A workflow may declare, per item kind, a lighter path through its own stages
([FTR-019](/p/kanbanr/feature/FTR-019)): `paths: {chore: {stages, requires, method_off}}` in
`config.yaml`, and in a process file beside `cadence`. Keys are lower-cased kinds. A path is a
subset of the workflow's statuses in its own order, at least two, no no-op status, the first the
default state. Neighbours on a path may move to each other whatever `transitions` says. Without
`paths` nothing is written, so a board without them saves byte for byte as before.
