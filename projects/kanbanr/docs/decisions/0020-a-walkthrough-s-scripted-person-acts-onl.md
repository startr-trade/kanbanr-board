---
id: ADR-0020
status: accepted
date: 2026-11-15
deciders:
- Venkatraman B
affects:
- DEF-073
- FTR-037
- SPK-004
driven_by:
- FTR-037/R-1
- FTR-037/R-3
- FTR-037/R-10
zachman:
- who
- where
layer: logical
decided: 2026-11-16
decided_origin: monitor
---

# A walkthrough's scripted person acts only inside the fence

Rests on [ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md)
and [ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md).
Built in [FTR-037](/p/kanbanr/feature/FTR-037).

## Context

A walkthrough that runs itself needs someone to take the decisions a guide puts on the monitor:
approvals, sign-offs, promotions, the cut, CI results, delegations. Those are the person's alone
(ADR-0016), and Claude is refused them in every mode. If the harness took them as "the person", a
run could record verdicts on any board it was pointed at — including the project's own, public one —
and nothing on that board would tell a run's click from a person's.

The person-run walkthroughs before this ([SPK-002](/p/kanbanr/feature/SPK-002)'s and
[DOC-001](/p/kanbanr/feature/DOC-001)'s) kept the person in the loop for every click, which is what
cost them three to four hours a run. [SPK-004](/p/kanbanr/feature/SPK-004) is planned as the short
check of what a person alone can judge.

## Decision

The scripted person exists only inside a run, and a run exists only inside a fence:

1. A run refuses to start unless `KANBANR_BOARD_FENCE` (the person's, else the runs folder) holds
   the run's project and its board, unless the run's repositories point only at the remotes in its
   own `remotes.env`, and unless the target board is outside the run folder (`guard::preflight`).
2. The scripted person acts only on the run's board, only through the monitor the run started over
   it, only through the write routes the monitor's pages post to, with the bodies they post
   (`person::WRITE_ROUTES`, held to `web/src/api.ts` by a test). Every verdict it records carries
   `origin: monitor`, as the page's would, on a board nobody but the run ever reads.
3. The session and every hook it runs inherit the fence and `KANBANR_WALKTHROUGH_REMOTES_ALLOWED`;
   `kanbanr git guard` refuses a `git push` to any remote that is not the run's own.
4. What reaches the target board is what ADR-0018 allows: prepared records (the run's checks, as
   `manual-test` records in one batch), never a verdict. The person confirms or rejects the batch
   with one click, or one record alone.

## Alternatives considered

- **The person clicks every decision.** What the walkthroughs of [SPK-002](/p/kanbanr/feature/SPK-002) and
  [DOC-001](/p/kanbanr/feature/DOC-001) did, at three to four hours a run. Kept as
  `--pause-at-decisions`, for the person who wants to.
- **The harness writes the verdict files on the scratch board itself.** Faster, but it skips the
  routes the pages post to, so a run would not show that the page offers and accepts what the guide
  says; and a writer that does not go through the monitor could be pointed at any board.
- **Claude takes the decisions under a delegation.** That tests delegation, not the guide's path for
  the person, and the cut and a CI result are never delegated
  ([ADR-0019](/p/kanbanr/docs/file/decisions/0019-decisions-are-taken-where-the-project-ch.md)).
- **Run against the project's own board.** A script's verdict there could not be told from the
  person's. The target board receives prepared records only.

## Consequences

- A run can be started by Claude or by the person without either taking a verdict on a real board:
  the fence makes the scratch board the only board a verdict can land on.
- Offers the guide promises that the page does not show, and board claims that differ from the
  remote and CI, are findings in `findings.md`, never stops: the run completes and the person reads.
- `--pause-at-decisions` keeps everything else the same and leaves each click to the person.
- Running on the remote server's CI is a later item: it needs a model key there, and the fence would
  then be the runner's temporary directory.

- A walkthrough-kind test (a `walkthrough:` test a run proves, such as [DEF-056](/p/kanbanr/feature/DEF-056)'s) is not a person's verdict. The run records it directly on the target board as automated evidence, as `kanbanr test` records any automated result, and it names the run, the step and the binary's commit. Only manual tests are prepared for the person. This is a deliberate exception to ADR-0018's "only prepared records". A check whose step observed nothing is "not measured" and is not put on the board at all ([FTR-037](/p/kanbanr/feature/FTR-037) T21, 15 Nov 2026).

- Which tests take the walkthrough kind is the skill's rule ([DEF-073](/p/kanbanr/feature/DEF-073)): only what a kanbanr runbook can observe on the board, the monitor or the remote, never the product's own behaviour. A test the person named keeps the kind they gave it.

## Compliance

- `walkthrough::guard::tests::a_board_outside_the_fence_refuses_to_start` (FTR-037/R-1).
- `walkthrough::person::tests::a_decision_goes_through_the_write_route_as_the_scripted_person` and
  `walkthrough::person::tests::every_monitor_write_path_has_a_row`, which holds `person::WRITE_ROUTES`
  to `web/src/api.ts` (FTR-037/R-3).
- `walkthrough::guard::tests::a_push_to_a_remote_that_is_not_the_runs_is_refused` and the integration
  test `walkthrough: a fake-claude run leaves the public board and the kanbanr repository untouched`
  (FTR-037/R-10).


