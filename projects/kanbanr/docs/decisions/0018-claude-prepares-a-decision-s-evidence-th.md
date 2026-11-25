---
id: ADR-0018
status: accepted
date: 2026-11-12
deciders:
- Venkatraman B
affects:
- DEF-064
- FTR-034
- FTR-024
- FTR-028
- DEF-039
- DEF-040
- FTR-037
driven_by:
- FTR-034/R-1
- FTR-034/R-3
- FTR-034/R-4
zachman:
- Who
- How
layer: logical
decided: 2026-11-13
---

# Claude prepares a decision's evidence; the person confirms it

Amends [ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md).
Built in [FTR-034](/p/kanbanr/feature/FTR-034).

## Context

[ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md) put every verdict on
the monitor and refused Claude the verdict commands. In the agile walkthrough (SPK-002, 12 Nov 2026)
that left the person filling in forms with facts Claude already had: a sign-off's note, what was
checked before a stage, a CI run's link, commit and result. They asked four times for Claude to fill
them in. Claude had no way to put what it knew on the record, so it typed into the browser, then
edited the texts a check flagged until the flags went away.

The guard that refused Claude a verdict lived only in the CLI's PreToolUse hook, as a match on the
command's words. Nothing in core decided it.

## Decision

1. Claude records the evidence for a decision with `kanbanr prepare signoff|promotion|gate|ratify`
   as a **prepared record**. It names its sources (links or board references) and is marked as
   Claude's. A prepared record is evidence, never a decision: it changes no gate, no readiness and
   no verdict record.
2. The monitor shows it filled in beside the decision's one button. The person confirms it, edits a
   field first, or rejects it. A confirmation makes the verdict through that verdict's own route, as
   the person, with every check the route makes. There is no confirm command.
3. Both parts are kept, each written once under `projects/<p>/prepared/`: the record as Claude
   prepared it, and the person's answer with each field they changed. A newer record supersedes an
   older one; nothing is rewritten or withdrawn.
4. One function decides whether a taker may take a verdict: `kanbanr_core::origin::verdict_refusal`.
   The hook asks it for the command a Claude session runs. The write path asks it for confirming and
   rejecting a prepared record. Today it refuses Claude every verdict and a person none.
   [FTR-028](/p/kanbanr/feature/FTR-028) extends it with the decision context, and puts every existing
   verdict behind it. Until then a delegation counts as Claude.
5. A gate result now records its `origin`, as the other verdicts do.

## Alternatives considered

- **Claude fills in the browser form.** This is what happened. It is slow, the record cannot show
  that Claude wrote the text, and it needs a browser Claude should not drive.
- **A confirm command for the person's terminal.** A second way to decide, and a second place for the
  guard. The monitor and the existing verdict commands already cover a person without a browser.
- **Let Claude take the verdict where the evidence is plain.** That is the person's decision, not
  Claude's (G-3). Where the person has delegated a verdict, [FTR-028](/p/kanbanr/feature/FTR-028) lets Claude
  take it.
- **Keep the guard in the hook only.** The write path would then have no way to refuse a confirmation
  from a Claude session.

## Consequences

- No decision asks the person to type what Claude already knows; the verdict stays theirs.
- A record whose decision was taken another way, or moved on, reads stale and offers no button.
- A text field the person edits keeps both values, so the change is on record.
- The guard is honest labelling, not authentication
  ([ADR-0001](/p/kanbanr/docs/file/decisions/0001-no-accounts.md)): the write token and origin checks stay the
  boundary for writes to the monitor.
- The existing verdict routes are still guarded by the hook alone until FTR-028.
- A docs-folded sign-off with texts left keeps its form for now.
  [DEF-039](/p/kanbanr/feature/DEF-039) (texts to check) and [DEF-040](/p/kanbanr/feature/DEF-040) (manual test
  results) add their kinds to the same model.
- A walkthrough run's checks are prepared evidence too, as one batch the person confirms with one
  click ([FTR-037](/p/kanbanr/feature/FTR-037)).

- A ratification is a repeat only while no override Claude made waits for one, so a prepared ratification stays live (`doctor::awaiting_ratification`) until the person's one click closes every waiting override on the item, a batch of them included ([DEF-064](/p/kanbanr/feature/DEF-064)).

- A prepared text check lasts as long as the text it checked ([DEF-102](/p/kanbanr/feature/DEF-102), 17 Nov 2026). The record stores a stable hash of the checked text (`Flag.target_hash`) and settles the flag while the hash matches; a task, test, history or status write on the target item no longer counts as a change to its text, and a check made before hashes were recorded counts while the text is unchanged since the time it recorded. A check whose target text changes lapses. See [ADR-0033](/p/kanbanr/docs/file/decisions/0033-a-board-write-is-committed-or-undone.md) for the write side.

## Compliance

- `origin::tests::claude_is_refused_every_verdict_and_a_person_none` and
  `prepared::tests::claudes_confirmation_of_a_prepared_record_is_refused` (FTR-034/R-4).
- `prepared::tests::confirming_each_kind_makes_the_same_record_as_its_verdict_route` and
  `prepared::tests::rejecting_keeps_the_record_and_makes_no_verdict` (FTR-034/R-3).
- `web::prepared`, the web check that the panel shows its sources and has one primary button
  (FTR-034/R-2).



