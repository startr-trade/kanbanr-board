---
id: ADR-0027
status: accepted
date: 2026-11-16
deciders:
- Venkatraman B
affects:
- FTR-056
- FEAT-217
driven_by:
- FTR-056/R-1
- FTR-056/R-2
- FTR-056/R-5
- FTR-056/R-8
zachman:
- What
- How
layer: logical
decided: 2026-11-25
decided_origin: monitor
---

# A code names one item for ever

Amends [FEAT-217](/p/kanbanr/feature/FEAT-217)'s rule "existing codes are never renamed" into
"renamed only with an alias". Rests on
[ADR-0002](/p/kanbanr/docs/file/decisions/0002-the-traceability-view-is-derived-never-s.md),
[ADR-0012](/p/kanbanr/docs/file/decisions/0012-stability-what-1-0-keeps-compatible.md) and
[ADR-0014](/p/kanbanr/docs/file/decisions/0014-code-intelligence-is-linked-by-a-contrac.md).
Built in [FTR-056](/p/kanbanr/feature/FTR-056).

## Context

Kind prefixes ([FEAT-217](/p/kanbanr/feature/FEAT-217)) apply only to new items, so a board that
adopted them late keeps `FEAT-` codes on its bugs, chores and docs: about 129 on this board and 143
on katalogr's. FEAT-217 kept old codes as they were because a rename broke every reference to them.
`kanbanr feature edit --code` wrote the item under its new code and deleted the old files; nothing
kept the old code.

References to a code live in places kanbanr cannot rewrite:
- commit trailers (`Refs: kanbanr:<CODE>`) in git history, which is append-only;
- code in other repositories;
- katalogr's index;
- prose in specs and docs;
- records written once and kept as raw data: manual and prepared records, activity, events, pins.

## Decision

An item's codes only grow.

1. A rename keeps the code given up as an alias on the item itself (`aliases:` in the item's file,
   after `code`). Renaming back to an earlier code moves it from `aliases` into `code`; nothing is
   removed.
2. Within a project, a code or alias names one item, and is never given to another item. The code
   counter skips numbers held as aliases.
3. Every lookup resolves aliases: `feature show`, item routes, `kanbanr why`, commit trailers, links
   in specs and docs, and the monitor's item address, which redirects to the current code.
4. Structured references the board owns (`depends_on`, `split_from`, in this project and qualified
   in others) are rewritten in the same write. Texts and records are kept as written and resolve
   through the alias.
5. The alias format is part of the board's data contract with katalogr (ADR-0014). It is an additive
   key within board schema 5, with no schema bump.
6. Bringing a board's old items to the kind prefixes is one reviewed change. Claude prepares the
   plan, and the person confirms it on the Review page or applies it in their own terminal. Claude
   never applies it, in any decision mode.

## Alternatives considered

- **Keep FEAT-217's rule: never rename.** Old prefixes stay wrong on old items for ever, and a board
  that adopts kind prefixes reads inconsistently.
- **Rewrite everything to the new code: specs, docs and records.** This lapses sign-offs and rewrites
  raw data, which the charter forbids, and it cannot reach git history or other repositories.
- **A redirect table per project (`aliases.yaml`).** This is a second source to keep in step with the
  items, a new file kind for katalogr, and a merge point on every rename.
- **A schema bump for an aliased project.** It would stop a 0.7.0 counter reusing a retired number,
  but it would also lock a 0.7.0 monitor out of a board it can read safely.

## Consequences

- Old references keep working for ever, and katalogr reads the same list from the file it already
  parses.
- A board carries its rename history in its items.
- A retired number is never handed out again, so gaps appear in the counters.
- Until every machine that writes a board runs 0.8.0, a 0.7.0 counter does not see aliases and
  could reuse a retired number. The CHANGELOG and the data-layout page say to upgrade every writing
  machine before a bulk recode.
- A bulk recode moves about two files per item in one board commit. Git's rename detection shows it
  as renames.

## Compliance

- `store::tests::a_renamed_item_keeps_its_old_code_as_an_alias`: a rename keeps the old code as an alias.
- `store::tests::a_rename_rewrites_dependencies_on_the_old_code_across_the_board`: a rename rewrites dependencies on the old code across the board.
- `store::tests::renaming_back_to_an_earlier_code_keeps_every_code`: renaming back to an earlier code keeps every code.
- `aliases::tests::an_alias_resolves_to_the_item_that_carries_it`: an alias resolves to the item that carries it.
- `local_mode::feature_show_answers_an_old_code_with_the_renamed_item`: `feature show` on an old code answers with the renamed item.
- `local_mode::why_traces_a_commit_trailer_naming_an_old_code`: `why` traces a commit trailer that names an old code.
- `refs::tests::a_link_to_an_old_code_resolves_and_points_at_the_new_code`: a link to an old code resolves and points at the new code.
- `docdrift::tests::item_changes_finds_commits_that_name_an_earlier_code` and `trace::tests::a_doc_naming_an_earlier_code_traces_to_the_item`: drift and trace follow an earlier code.
- `store::tests::an_earlier_code_is_never_given_to_a_new_item`, `store::tests::the_counter_skips_numbers_held_as_aliases` and `store::tests::renaming_to_another_items_earlier_code_is_refused`: an earlier code is never reused.
- `aliases::tests::the_contract_example_resolves_as_documented`: the documented alias example resolves as written.
- The consumers' tests listed under [FTR-056](/p/kanbanr/feature/FTR-056#R-2) (retro, sprints, timings, scm, agent scopes, code repository) check that each reader follows an alias.
