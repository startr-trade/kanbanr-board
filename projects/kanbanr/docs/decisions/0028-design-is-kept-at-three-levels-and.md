---
id: ADR-0028
status: accepted
date: 2026-11-16
deciders:
- Venkatraman B
affects:
- FTR-006
- FTR-007
- FTR-008
- FTR-033
- DOC-004
driven_by:
- FTR-006/R-2
- FTR-006/R-4
- FTR-006/R-7
zachman:
- how
- when
- who
layer: logical
decided: 2026-11-16
decided_origin: monitor
---

# Design is kept at three levels, and the system level is accepted once before the first build

Extends [ADR-0014](/p/kanbanr/docs/file/decisions/0014-code-intelligence-is-linked-by-a-contrac.md)
(point 2: a design is proposed, then generated, enforced or linked) and
[ADR-0015](/p/kanbanr/docs/file/decisions/0015-a-verdict-pins-what-it-covered-growth-wa.md)
(a verdict pins what it covered). Rests on
[ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md) and
[ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md).
Built in [FTR-006](/p/kanbanr/feature/FTR-006). Supersedes nothing.

## Context

Build could start with no system design: the only design gate judged one item's spec for a
non-empty Design section. The architecture repository ([FEAT-180](/p/kanbanr/feature/FEAT-180)) is
kept as built, item by item, but nothing said what "the system" was before the items changed it,
so a reviewer saw each change alone ([FTR-007](/p/kanbanr/feature/FTR-007)'s Why). A defect and a
feature were asked for the same Design, so the gate either asked too much of a one-line fix or too
little of a feature. [FTR-005](/p/kanbanr/feature/FTR-005) gives a project a content catalog with
system, component and item rows; nothing yet made those rows binding.

## Decision

Design lives at three levels, each with its own record and check.

1. **System.** The catalog's applying system rows are pinned as the **system baseline**
   (`projects/<id>/system-baseline.yaml`): each source by the hash of its content at the moment the
   person accepts it. The acceptance is a verdict: the person's, on the Review page or in their own
   terminal, prepared by Claude, never delegated, in every decision mode. No item enters the build
   role until the baseline has been accepted at least once (`system_baseline_accepted`). A later
   change to a pinned source is reported as a warning and re-accepted at a milestone's compliance
   review; it never blocks a build.
2. **Component.** One doc per component, as built, kept by the fold-in checks
   (`docs_updated`, `docs-folded`, coverage), as FEAT-180 built them.
3. **Item.** The spec's Design, shaped by the item's kind (a skeleton and required subsections per
   kind, checked by `design_sections`) and naming the catalog views it changes (`affects_views` and
   the docs under Affects docs), which the design review lists against the baseline's pins.

The method's `system-baseline` part carries the rule on the build role of every built-in process,
so new projects have it and existing projects opt in (`kanbanr catalog baseline init`). The
system baseline is a different record from [FTR-033](/p/kanbanr/feature/FTR-033)'s engineering
baseline, with a different name in every identifier.

## Consequences

- A new project's setup drafts the system docs before its first item builds; its first build waits
  on one decision by the person.
- Existing projects are unchanged until they opt in; a built-in process gains a part, and its
  update notice names what adopting adds.
- Defects and chores get a smaller Design than features, and the gate knows the difference.
- The design review has a "before" to show, which [FTR-007](/p/kanbanr/feature/FTR-007) renders
  side by side and [FTR-008](/p/kanbanr/feature/FTR-008)'s fold-in brings up to date.
- A v0.7.0 binary refuses a gate naming the new checks at parse time, which is the right failure;
  it meets one only on a project that opted in.

## Alternatives considered

- **One level, the item's Design, with a stronger section check.** Still no system picture before
  the first build.
- **A system design document approved like an item.** An item's approval lapses on every edit,
  which the system record cannot afford, and it would hold a work item for something that is not
  work.
- **Blocking builds on any baseline change.** It freezes all work on every fold-in.
- **A delegable acceptance.** The baseline is what every later design is judged against; it stays
  the person's, as a manual test's result is.

## Compliance

`tests::the_first_build_waits_for_the_system_baseline`;
`readiness::tests::system_system_baseline_accepted_gate` (a changed source warns, never blocks);
`origin::tests::claude_is_refused_every_verdict_and_a_person_none`;
`readiness::tests::design_sections_gate_scales_by_kind`;
`reviewgroups::tests::the_system_baseline_acceptance_is_its_own_group`.
