---
id: ADR-0026
status: accepted
date: 2026-11-16
deciders:
- Venkatraman B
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
- Who
- How
layer: logical
decided: 2026-11-25
decided_origin: monitor
---

# A planning decision is the person's, recorded on the monitor; Claude carries it out

Rests on [ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md),
[ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md),
[ADR-0019](/p/kanbanr/docs/file/decisions/0019-decisions-are-taken-where-the-project-ch.md) and
[ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md).
Built in [FTR-049](/p/kanbanr/feature/FTR-049).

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
6. A drag (an item's row in an opened Plan row, dropped on a sprint or release row) only drafts the
   same request. Nothing on a page moves an item by itself.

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

## Compliance

- `planning::tests::a_planning_decision_is_kept_as_a_file_and_changes_no_plan`: recording a decision writes a file and changes no plan.
- `planning::a_planning_decision_from_the_monitor_is_recorded_as_the_person_in_one_commit`: a decision from the monitor is recorded as the person, in one commit.
- `web::check_planning_action_asks_first_and_posts_one_decision` (`web/scripts/check-planning.mjs`): the page asks first and posts exactly one decision.
- `origin::tests::a_planning_decision_is_refused_to_claude` and `planning::claude_cannot_record_a_planning_decision`: the agent cannot record a planning decision, in core and end to end.
- `planning::tests::carrying_out_records_the_outcome_with_the_change`: carrying a decision out records its outcome in the same change.
- `local_mode::sprint_plan_with_a_decision_carries_it_out`: `sprint plan` given a decision carries it out.
- `local_mode::a_plan_command_that_does_not_match_its_decision_is_refused`: a plan command that does not match its decision is refused.
- `local_mode::the_person_may_carry_out_their_own_planning_decision`: the person may carry out their own decision.
