---
id: ADR-0019
status: accepted
date: 2026-11-13
deciders:
- Venkatraman B
affects:
- FTR-028
- FTR-034
- FTR-024
- DEF-040
- DEF-060
driven_by:
- FTR-028/R-1
- FTR-028/R-2
- FTR-028/R-3
zachman:
- Who
- How
layer: logical
decided: 2026-11-13
---

# Decisions are taken where the project chooses, and Claude decides only under a delegation a person granted

Amends [ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md)
and builds on [ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md).
Built in [FTR-028](/p/kanbanr/feature/FTR-028).

## Context

[ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md) put every
verdict on the monitor, never in the conversation. In practice approvals still happened in both
places and raced: a missed question dialog, then the same approval again on the monitor. The only
thing that kept Claude from recording a verdict was a hook that scanned its shell commands. Core
recorded a verdict from a Claude session (origin `conversation`) whenever the hook missed it.

The maintainer also wants kanbanr to work unattended, like a team lead who delegates and reviews the
results later. Charter goal G-3 (nothing substantial is built before its reasoning is agreed) was
reworded on 7 Nov 2026 to allow agreement given ahead of time, as a recorded delegation
([charter](/p/kanbanr/charter)).
[ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md) built the
single guard function and said a delegation counted as Claude until this item decided what one allows.

## Decision

1. A project has one decision mode, in `projects/<id>/decisions.yaml`: `monitor` (the default, and
   ADR-0016's behaviour) or `delegated`. `conversation` is a third value, built in
   [FTR-035](/p/kanbanr/feature/FTR-035) (see [ADR-0029](/p/kanbanr/docs/file/decisions/0029-a-decision-taken-in-the-conversatio.md)). No file means
   `monitor`.
2. `delegated` means the person decides on the monitor, and Claude may take a verdict that a granted
   delegation covers. Switching back to `monitor` suspends every delegation without deleting it. The
   person's own terminal is accepted in every mode.
3. A delegation names verdicts (`approve`, `ratify`, `signoff:<name>`), process steps, items, kinds
   or a milestone, and an end (14 days by default, 90 at most). Claude may propose one; it is inert.
   Only the person grants it, on the monitor or in their own terminal, pinned to the proposal's
   content hash. A granted delegation is never edited. Anyone may revoke one.
   The defaults setup proposes cover forward moves only (the maintainer, 13 Nov 2026). When an item has
   moved back, Claude asks the person before deciding or changing anything for it, even under a
   delegation.
4. Claude takes a covered verdict with `--under DLG-n`. Core records it with origin `delegated`, by
   `Claude`, naming the delegation, with `Kanbanr-Origin` and `Kanbanr-Delegation` commit trailers,
   and lists it on the Review page for the person to keep or undo. Undo is the existing withdrawal.
5. Changing the mode, granting and reviewing are the person's alone. So are answering a prepared
   record ([FTR-034](/p/kanbanr/feature/FTR-034)) and a manual test's result
   ([DEF-040](/p/kanbanr/feature/DEF-040)). Release verdicts, withdrawals, ADR verdicts and every
   decisions route can never be delegated. Only the coordinator acts under a delegation; a sub-agent
   is refused `--under`.
6. `origin::verdict_refusal(verdict, taker, ctx)` is the one place that decides who may take a
   verdict. Core's write recipe (`write::apply_as`, under the board lock) calls it for every verdict
   and person-only route, with the project's decisions in `ctx`. The hook calls it without them
   and stays the early, friendly refusal. The hook also refuses the commands, file edits and
   monitor-token use that would get around core.
7. A delegation is honoured only if it was granted through kanbanr: `decisions.yaml` has no
   uncommitted change, and the commit that first shows the grant carries a `Kanbanr-Origin` trailer
   of `monitor` or `terminal`. A grant written into the file by hand is not honoured.

8. `release promote --plan` warns, without blocking, of each delegated decision on the release's items
   that is not yet kept or undone, and the Releases page shows the warning beside its promote button.

## Alternatives considered

- **Keep ADR-0016 only.** The backlog waits on the person for every small sign-off, and the hook
  remains the only guard.
- **Let the skill decide what Claude may take.** Nothing enforces it.
- **A standing right to some verdicts in the process file.** It has no end, no review and no
  person's grant.
- **Delegate ADR verdicts too.** An architecture decision is not small. Left out of this item.

## Consequences

- Delegated decisions are checked after they are taken. An undo is a withdrawal on the record, and a
  decision the person has not reviewed stays on the list. A release plan
  reminds the person of the ones on its items, but never holds the release.
- A verdict command run inside a Claude session is refused by kanbanr itself, not only by the hook.
- A verdict route reads one more small file under the lock. Other routes read nothing new.
- Older kanbanr versions never read `decisions.yaml` and act as `monitor`, which refuses Claude
  more, not less.
- The guarantee is the honest one. kanbanr keeps Claude to delegations by its own commands and
  hooks, and makes every departure visible (origin, trailers, the review list). Claude runs as the
  same user as the person and kanbanr has no accounts
  ([ADR-0001](/p/kanbanr/docs/file/decisions/0001-no-accounts.md)), so a hostile process could
  still forge a commit or a file. This is not a security boundary against one
  ([ADR-0004](/p/kanbanr/docs/file/decisions/0004-a-guardrail-that-cannot-run-steps-aside.md)).
- A grant has one consequence outside the board: when Claude Code runs in auto mode its safety
  check can stop a delegated command before kanbanr sees it, so kanbanr offers the one Claude Code
  allow rule the delegated verb needs (`Bash(kanbanr signoff:*)` and the like) at the grant, on the
  Review page and after `kanbanr decisions grant`, and writes it into the project's
  `.claude/settings.local.json` only on the person's yes (`kanbanr claude permissions --write`),
  never unasked. The rule removes the classifier from the path and nothing else: kanbanr's own guard
  is unchanged, and a rule left behind lets nothing through once the delegation ends
  ([DEF-060](/p/kanbanr/feature/DEF-060)).

## Compliance

- `decisions::tests::a_decision_outside_the_projects_mode_is_refused` and
  `local_mode::a_verdict_from_a_claude_session_is_refused_by_core`
  ([FTR-028](/p/kanbanr/feature/FTR-028)/R-1).
- `decisions::tests::a_delegated_verdict_is_accepted_within_the_delegation_and_refused_outside_it`,
  `decisions::tests::claude_cannot_record_or_widen_a_delegation`,
  `decisions::tests::under_from_a_terminal_is_refused` and
  `tests::the_guard_refuses_claude_managing_decisions` (R-2).
- `decisions::tests::a_delegated_verdict_records_its_delegation` and
  `decisions_routes::delegated_decisions_are_listed_on_the_review_page_to_keep_or_undo` (R-3).
- `decisions::tests::switching_mode_lists_the_waiting_decisions_in_the_new_place` (R-4).
- `releases::tests::a_promotion_plan_warns_of_delegated_decisions_not_reviewed` (the release warning).


