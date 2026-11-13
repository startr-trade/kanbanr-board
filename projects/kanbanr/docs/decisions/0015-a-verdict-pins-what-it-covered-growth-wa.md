---
id: ADR-0015
status: accepted
date: 2026-11-06
deciders:
- Venkatraman B
affects:
- FTR-018
- FTR-023
driven_by:
- FTR-018/R-2
- FTR-023/R-1
zachman:
- what
- why
layer: logical
decided: 2026-11-06
---

# A verdict pins what it covered; growth waits for the next decision

## Context

An approval pins one hash of the whole definition (FEAT-048), and a sign-off pins the same hash
(FEAT-114). A hash of the whole can't tell growth from change. In the first full TOGAF walkthrough,
three of an item's four approvals lapsed only because answers were added stage by stage, so the
approvals became rubber stamps, which is the failure the gate exists to prevent. Meanwhile the spec,
which carries the build-ready design, was pinned by nothing. A signed-off design was corrected
before the build and the sign-off stood. G-3 requires every verdict to cover exactly the text a
person saw, no more and no less.

## Decision

We pin each verdict to what it covered, part by part. An approval, a ratification and a given
sign-off record a hash per part of the definition: the statement, each goal, each non-blank Zachman
answer, each requirement and each of its tests, and any unknown key. A definition that keeps every
recorded part unchanged and only adds parts is **extended**, not lapsed. Changing or removing a
part, or any change no part shows, lapses it as before. Additions wait for the next decision. Before
the build stage, that's the next sign-off, which pins the whole current definition and so reviews
them. At or after the build stage, they go back to the Review page at once. A sign-off whose gate
asks for spec sections (design-review) also pins the **whole spec**, normalised for line endings
and trailing whitespace. Its text is kept, content-addressed, as
`projects/<p>/pins/<CODE>/<spec_rev>.md`, so that a change brings the sign-off back with only the
change shown. The Review page sends every pin back with the verdict, and the server refuses the
verdict if any has moved on.

## Alternatives considered

- **One hash of the whole (today).** It can't tell growth from change, so it trains people to
  re-approve without reading.
- **The board's git history as the baseline.** It's fragile: writes may be uncommitted, feature
  files move between status folders, and history can be rewritten. Reading it on every gate check is
  also slow (compare DEF-022).
- **A full copy of the definition in every verdict.** It shows old text for every change, but
  multiplies the size of every feature file. Part hashes decide; only the spec, where a diff matters
  most, keeps its text.
- **Pinning only `## Design`.** The user chose the whole spec (D6): corrections written outside
  Design must come back too.

## Consequences

- A typical TOGAF item needs one approval and its stage sign-offs: about 4 decisions, not 7.
- Every spec edit after design-review, however small, brings design-review back. The page shows only
  the changed lines, so a small edit costs a glance and a click.
- Old verdicts without part hashes or a spec pin are judged as before. An older kanbanr on the same
  board keeps the new fields and judges by the whole hash only: stricter for approvals, laxer for a
  changed spec. That is noted in the changelog, not prevented.
- `parts`, `spec_rev` and the `pins/` folder join the stable board surface at 1.0 (ADR-0012).

## Compliance

- `models::tests::adding_parts_extends_an_approval` and
  `models::tests::changing_or_removing_an_approved_part_lapses` (FTR-018/R-2, R-3).
- `readiness::tests::additions_need_a_decision_before_build` (FTR-018/R-6).
- `a_design_signoff_pins_the_design_it_was_given_on` and
  `the_review_queue_brings_back_a_changed_design` (FTR-023/R-1, R-4).
- `dispatch::tests::a_signoff_on_a_design_that_moved_on_is_refused` (FTR-023/R-9): a verdict never
  covers text other than what was shown.


**Also ([DEF-046](/p/kanbanr/feature/DEF-046), 13 Nov 2026):** a docs-folded sign-off also pins the item's branch tips (`branch_heads`). A commit after it lapses the sign-off, as a definition change lapses an approval.
