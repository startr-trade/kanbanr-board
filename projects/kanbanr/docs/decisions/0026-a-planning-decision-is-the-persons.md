---
id: ADR-0026
status: proposed
date: 2026-11-16
affects:
- FTR-049
- FTR-043
- FTR-041
- FTR-048
driven_by:
- FTR-049/R-1
- FTR-049/R-2
- FTR-049/R-4
- FTR-049/R-9
zachman:
- who
- how
layer: logical
---

# A planning decision is the person's, recorded on the monitor; Claude carries it out

Rests on [ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md),
[ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md),
[ADR-0019](/p/kanbanr/docs/file/decisions/0019-decisions-are-taken-where-the-project-ch.md) and
[ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md).
Built in [FTR-049](/p/kanbanr/feature/FTR-049).

The number is the planned one (the v0.8.0 wave records ADR-0021 to ADR-0025 first);
`kanbanr adr new` assigns the number when this ADR is recorded.

## Context

On 16 Nov 2026 the person asked to plan items from the monitor's pages: plan these items into a
sprint, move them to another release, take them out of a sprint. They also said they need to be
convinced before recommending kanbanr to others, so planning from the pages has to be safe as well
as quick.

Three rules stand in the way of the page simply changing the plan:
- the charter makes the CLI the single writer of board state, plan state included;
- [ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md)
  reserves the monitor's write path for the person's verdicts;
- ADR-0016 does not count `sprint plan` or `release plan` as verdicts: planning is Claude's to carry
  out, and the checks it makes first (frozen scope, dependencies, dates, capacity) are Claude's
  work.

The monitor recommendation (§5, 16 Nov 2026) weighed three options: a copyable "ask Claude"
sentence, a recorded decision that Claude carries out, and the page applying the move itself. The
person chose the recorded decision (option B) the same day.

## Decision

1. A planning action on a page records a **planning decision** (`PD-n`) as the person's, stamped
   with its origin by the front end, in one commit. It names the action (`into-sprint`,
   `into-release`, `out-of-sprint`), the target and the items. It changes no plan state.
2. Claude reads the pending decisions at session start and at each turn (`kanbanr board` lists
   them), checks each (`kanbanr planning check`), and then either carries it out with the CLI,
   naming the decision (`sprint plan … --decision PD-n`, `sprint unplan`, `release plan`), so that the
   plan change and the outcome land in one commit; or records a decline with its reason and the
   nearest valid move (`kanbanr planning decline`).
3. Recording a planning decision is refused to Claude, by the PreToolUse hook and by core, in every
   mode, as a verdict is. Declining is not a verdict: Claude declines.
4. The person may carry out their own decision in a terminal with `--decision`; the outcome's `by`
   and `origin` say who did it.
5. A decision and its outcome are each a file written once and never rewritten
   (`planning/PD-n.yaml`, `planning/PD-n.outcome.yaml`). Their state (pending, carried, declined) is
   derived when they are listed
   ([ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md)). The person
   changes their mind by making a new decision; Claude declines the superseded one.
6. A drag on the Plan timeline only drafts the same request. Nothing on a page moves an item by
   itself.

## Consequences

- The plan still changes only through the CLI, so a page never races Claude's writes.
- For every plan change that started on a page, who decided and who carried it out is on record
  ([G-3](/p/kanbanr/charter)).
- A pending decision survives the session that was open when it was made: `kanbanr board` lists it,
  so the next session recovers it ([G-1](/p/kanbanr/charter)).
- It is not instant. A decision lands at Claude's next turn; with no session open, the page says
  that it is pending.
- It is the mirror image of
  [ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md): there
  Claude prepares and the person confirms; here the person decides and Claude carries out.
- The Review page's which-release button ([FEAT-185](/p/kanbanr/feature/FEAT-185)) keeps planning
  directly in v0.8.0, by the person's choice (16 Nov 2026). Bringing it under this rule would be a
  later item.
- Delegating planning to Claude is not part of this decision.

## Alternatives considered

- **A copyable "ask Claude" sentence.** Nothing durable exists until the person pastes it, so a
  closed session loses the request (fails G-1), and nothing records that the person decided.
- **The page applies the move itself.** A second writer of plan state against the charter, and
  Claude's checks are skipped.
- **Treat planning as a verdict the page takes.** It would put plan state behind the person's verdict
  routes, so Claude could no longer plan when the person asks it to in the conversation.
