---
id: ADR-0023
status: accepted
date: 2026-11-16
deciders:
- Venkatraman B
affects:
- FTR-039
- DEF-043
- DEF-003
- FTR-037
- FTR-038
driven_by:
- FTR-039/R-1
- FTR-039/R-3
- FTR-039/R-4
zachman:
- How
- Who
layer: logical
decided: 2026-11-25
decided_origin: monitor
---

# A manual test is a judgement and never holds an item

Rests on [ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md),
[ADR-0015](/p/kanbanr/docs/file/decisions/0015-a-verdict-pins-what-it-covered-growth-wa.md) and
[ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md).
Built in [FTR-039](/p/kanbanr/feature/FTR-039); applied to the board once by the judgement-pass chore
split from it.

## Context

A test's kind is free text, and `manual` meant "a person will check this". Nothing limited what a manual
test could check or how many an item had. On 16 Nov 2026 the board held 75 open manual tests on 41
items, 30 of those items Completed. Most of the tests checked a file, a list, a checksum, a push or a
page's text, which a unit, integration or web check or a walkthrough run
([FTR-037](/p/kanbanr/feature/FTR-037)) can observe. They were written as manual because nothing could
automate them at the time.

The item gate's `tests_green` check held a requirement whose only test was manual until a person ran it,
so an item waited on the person for something a run could show. Items were finished with recorded
overrides ([DEF-043](/p/kanbanr/feature/DEF-043)) instead. The person, 15 Nov 2026: "man-in-the-loop
must not become the bottleneck." Until then the rule "at most one manual test per item, only for a
person's judgement" lived in Claude's memory, not in the tool.

## Decision

1. A manual test is a **judgement test**: the one thing about an item that only a person can judge
   (wording, usability, whether a result answers its question). An item has at most one. Its name
   begins `manual:` and says what the person judges. The stored kind stays `manual`.
2. Every definition write (the CLI, a batch, the server) refuses a second manual test, and refuses a
   new or renamed one whose wording names something a run can observe. The refusal names the kind of
   test to use instead. The vocabularies are constants in the code; there is no flag to let a refused
   write through.
3. The item gate never waits for a judgement test, at any stage, Completed included. `kanbanr check`
   names an open one as asked at the release's cut or in a walkthrough.
4. A release's cut lists each requirement whose judgement test is not green and has no other green
   test among the requirements the person accepts untested. That is where the person is asked, once
   per release.
5. A definition change that touches only tests is told apart by its approval parts. The review entry
   carries it as tests-only, and the person's approval of it records the scope `tests`. A group of
   such changes is approved in one action, each item keeping its own verdict at its own revision.

## Alternatives considered

- **Keep the rule in Claude's instructions only.** That is what held before. 75 open manual tests show
  it does not hold.
- **A new kind `judgement`, with `manual` read as an alias.** Every place `manual` is special would
  change, and an older binary would treat `judgement` as an automated test that capture tries to
  record.
- **Vocabularies as practice-pack data** ([FTR-033](/p/kanbanr/feature/FTR-033)). This follows "the
  knowledge is in the pack", but it waits on the pack format. It can follow later without changing
  this decision.
- **Keep the gate waiting for a manual test.** That is the bottleneck this decision removes. The cut
  still asks.
- **A prepared batch kind for tests-only approvals.** It would need a new kind, route and Review UI.
  The existing approval, made in [FTR-038](/p/kanbanr/feature/FTR-038)'s grouped Approve action with
  its scope recorded, does the same.

## Consequences

- The person is asked only what needs a person, and is asked it once per release, at the cut, or when
  they see the thing in a walkthrough. G-7's speed is gained without dropping a requirement's proof.
- An item can complete while a requirement only a person can judge has not yet been judged. This is
  shown at the cut and in the release's "Not verified in this release" line, never hidden.
- Anything observable must become a unit, integration, web-check or walkthrough test, so a few more
  tests are written up front.
- A wording the vocabulary misjudges costs a rewording, or a change to the constants.
- An approval that predates parts (FTR-018) has no baseline, so it can never be marked tests-only.
- The guides say "a judgement check never holds an item" where they said "a manual check comes before
  docs-folded" ([DOC-010](/p/kanbanr/feature/DOC-010)'s R-2 is corrected to match).

## Compliance

- `judgement::tests::a_second_manual_test_is_refused`: an item cannot hold a second manual test.
- `judgement::tests::an_item_that_already_had_two_keeps_them_until_one_is_added_or_renamed`: an item that already had two keeps them until one is added or renamed, so the rule never rewrites old items.
- `local_mode::feature_define_refuses_a_second_manual_test`: the CLI refuses a definition with a second manual test.
- `readiness::tests::a_judgement_test_never_holds_an_items_gate`: an open judgement test does not hold the item's gate.
- `local_mode::finish_completes_an_item_whose_only_open_test_is_a_judgement_test`: finishing an item succeeds when its only open test is a judgement test.
- `releases::tests::an_open_judgement_test_is_asked_at_the_cut`: an open judgement test is put to the person at the release's cut.
