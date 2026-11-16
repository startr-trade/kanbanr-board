---
id: ADR-0022
status: accepted
date: 2026-11-16
deciders:
- Venkatraman B
affects:
- FTR-005
- FTR-006
- FTR-007
- FTR-008
- FTR-014
- MNT-003
driven_by:
- FTR-005/R-4
- FTR-005/R-6
- FTR-005/R-7
zachman:
- what
- who
- why
layer: logical
decided: 2026-11-16
decided_origin: monitor
---

# What a project documents is a catalog by question and perspective; notations and sources follow it

Rests on [ADR-0002](/p/kanbanr/docs/file/decisions/0002-the-traceability-view-is-derived-never-s.md)
(a derived view is never stored) and [ADR-0014](/p/kanbanr/docs/file/decisions/0014-code-intelligence-is-linked-by-a-contrac.md)
(the three source kinds a realized design becomes; katalogr is optional).
Built in [FTR-005](/p/kanbanr/feature/FTR-005).

## Context

Design docs were kept by habit and by notation: the skill named one fixed folder
(`architecture/overview.md`, `components/`, `zachman.md`) for every project, whatever it is, with no
statement of what each document answers, for whom, or whether this project needs it at all. A library
was asked for a deployment view; a service was never asked who operates it. The drift checks
([FEAT-180](/p/kanbanr/feature/FEAT-180)'s `docs_updated`, [FEAT-197](/p/kanbanr/feature/FEAT-197)'s
coverage rules, [FTR-013](/p/kanbanr/feature/FTR-013)'s drift flags) protect docs that exist; nothing
names the ones that should exist, and nothing records why one is not needed.

The milestone [MS-010](/p/kanbanr/milestone/MS-010) builds the system view in a chain: the baseline
([FTR-006](/p/kanbanr/feature/FTR-006)), the design review ([FTR-007](/p/kanbanr/feature/FTR-007)),
the fold-in ([FTR-008](/p/kanbanr/feature/FTR-008)) and the atlas ([FTR-014](/p/kanbanr/feature/FTR-014)).
Each needs a list to work over.

## Decision

1. Each project keeps a **content catalog** (`projects/<id>/catalog.yaml`): rows that say what a
   content answers (what, how, where, when, who, why), for whom (five perspectives: sponsor, user,
   architect, builder, operator, each standing for a Zachman row), at which level (system, component,
   item), in which notation, from which source (written, generated, enforced) and under which drift
   protection.
2. Which rows apply follows from **the project's facts** (`projects/<id>/facts.yaml`: languages,
   runtimes, where it runs, its parts, its data), through a row's `when` clause. A row switched off
   carries its reason.
3. The catalog's status (applicability, source state, protections in force, the question-and-perspective
   cells no applying row answers) is **derived on every read** from the board's files and never stored.
4. The notation is a property of a row, chosen after the question it answers: the means follow the need.
5. kanbanr ships a starter catalog (21 rows, every question answered by at least one row that always
   applies); `catalog init` copies it and records the starter version, and the project edits its copy.
6. The system view, the baseline, the design review, the fold-in and the atlas work over the catalog's
   rows, not over a folder.

## Consequences

- Setup asks the facts once, with the manifests' suggestion first, and then which catalog rows to drop
  or add. A project sees its gaps named, for example "nobody answers *when* for the operator".
- The starter is an opinion kanbanr ships. A wrong row costs one `catalog off <row> --why …`, which is
  the record wanted; a missing row costs one `catalog add` once the starter grows.
- Generated and katalogr-sourced rows need no fold-in; written rows keep today's checks.
- A board without the two files behaves exactly as before: no docs read, no fields added, one doctor hint.
- A change to the row schema after build is a data migration of every project's catalog.

## Alternatives considered

- **A fixed architecture folder for every project** (the practice before this): simple, wrong for
  libraries and CLIs, and silent about gaps.
- **A free-form list per project:** no derived status and no shared vocabulary for the atlas.
- **Notation first** (a C4, ArchiMate or BPMN set): the means chosen before the need.

## Compliance

- `catalog::tests::the_starter_catalog_is_valid_and_every_question_has_a_row`
- `catalog::tests::status_is_derived_from_board_files_and_names_the_gaps`
- `catalog::tests::no_catalog_no_effect`
- `kanbanr doctor` names an applying row with no source (`doctor::tests::doctor_reports_missing_facts_and_unsourced_rows`).
