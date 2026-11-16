---
id: ADR-0021
status: accepted
date: 2026-11-16
deciders:
- Venkatraman B
affects:
- FTR-033
- FTR-005
- FTR-006
driven_by:
- FTR-033/R-3
- FTR-033/R-5
zachman:
- what
- who
layer: logical
decided: 2026-11-16
decided_origin: monitor
---

# A project's engineering baseline is board data, built from a practice profile and accepted by the person as a whole

Rests on [ADR-0013](/p/kanbanr/docs/file/decisions/0013-shared-processes-are-board-data.md),
[ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md) and
[ADR-0019](/p/kanbanr/docs/file/decisions/0019-decisions-are-taken-where-the-project-ch.md), and amends
ADR-0019's list of person-only decisions by one sentence. Built in
[FTR-033](/p/kanbanr/feature/FTR-033).

## Context

Project-wide technical choices (the stack, the database, where TLS ends, the pipeline) were made
inside one item's design, or became chores, or edited the charter mid-item
([SPK-002](/p/kanbanr/feature/SPK-002)'s TOGAF run, 11 Nov 2026). Nothing held them in one place,
nothing asked them once, and nothing checked a later design against them. The questions themselves
change by team and by year, so they cannot be code. The board already has the two shapes needed: a
library of saved files in three places ([ADR-0013](/p/kanbanr/docs/file/decisions/0013-shared-processes-are-board-data.md))
and a proposal Claude makes that only the person's click turns into a record
([ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md),
[ADR-0019](/p/kanbanr/docs/file/decisions/0019-decisions-are-taken-where-the-project-ch.md)).

## Decision

1. A practice profile is a **pack**: a YAML file of areas, each with a question, options and what
   each option records and adds, with every option's reasoning (`why`, `fits_when`, `costs`) as data.
   Packs live in the board's `profiles/`, a personal `~/.kanbanr/profiles/`, or the binary (ten
   built-in packs), looked up in that order, and are versioned by `kanbanr profile save`.
2. A project follows a set of packs, added, updated and removed independently. It keeps the copy of
   each it applied (`projects/<id>/packs/<name>.yaml`). An area is defined by one followed pack only.
   Removing a pack keeps its answers and their ADRs, and stops asking and checking its areas.
3. The answers are kept in `projects/<id>/baseline.yaml` as entries of four kinds (nfr, constraint
   with an ADR, non-goal, practice), grouped into append-only revisions. Claude proposes a revision;
   only the person accepts it, on the Baseline page or in their own terminal, pinned to the
   proposal's content hash. Accepting a baseline revision is a person-only route of the one guard
   that no delegation covers, in every decision mode. Entries in force are those of accepted
   revisions, accepted through kanbanr and not superseded.
4. Every design that touches an entry names it under `### Baseline` with a test or a reason, and
   `kanbanr check` and the design-review gate say when one does not.
5. An entry may require a gate at a release stage. Acceptance writes it as an additive
   `ReleaseGate.gates` entry naming the baseline entry, never as a new `requires` value, so a 0.7
   reader keeps the file readable; the stage then refuses to move until that gate has passed.
6. A pack change is reported and adopted only on request, and never changes an answer.

## Consequences

- One file per project that every design builds on and the monitor shows, with its history.
- A decision the person takes once per revision rather than once per item; a constraint's ADR is
  written accepted with the revision, one click for the entry and its reason.
- A word-match contradiction flag that reads as a flag, never a judgment.
- A new person-only verdict in `Verdict::ALL`, and one more readiness check (`baseline`).
- New optional board files (`profiles/`, `packs/`, `baseline.yaml`) that older binaries ignore; the
  stage-gate field is kept by an older binary through `Extra` and not enforced by it.
- The method's design stage asks one more thing wherever it asks for a Design.

## Alternatives considered

- Answers as item requirements: the failure observed in SPK-002.
- Answers as charter constraints: the charter is scope, and has no kinds, no ADRs and no per-answer
  history.
- A fixed questionnaire in the skill's prose: not data, not shared, not versioned; it is what
  SPK-002 ran with.
- One profile per project instead of packs: every team change becomes an edit of one large file,
  and a concern cannot be added or dropped alone.
- A proposed ADR per answer, accepted one by one: one click per constraint.
- Claude recording the answer directly: an agreement the agent can produce is worthless (L-13).

## Compliance

- `baseline::tests::an_answer_becomes_a_proposed_revision_in_effect_only_once_the_person_accepts_it`
- `local_mode::baseline_accept_from_a_claude_session_is_refused_by_core`
- `decisions::tests::accepting_a_baseline_revision_is_the_persons_in_every_mode`
- `readiness::tests::a_design_touching_a_baseline_entry_without_naming_it_is_not_ready`
- `baseline::tests::an_accepted_entry_with_a_release_gate_requires_it_at_the_stage`
- `releasegates::tests::an_older_reader_keeps_stage_gates_through_extra`
- `local_mode::profile_update_is_reported_and_adopted_only_on_request_with_answers_kept`
- `origin::tests::claude_is_refused_every_verdict_and_a_person_none`, over `Verdict::ALL`
