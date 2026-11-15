---
id: ADR-0014
status: accepted
date: 2026-11-03
deciders:
- Venkatraman B
affects:
- FTR-003
- FTR-004
- FTR-016
- MNT-002
- SPK-001
zachman:
- What
- How
- Where
decided: 2026-11-03
---

# Code intelligence is linked by a contract, and docs follow the code

## Context

A person or agent working on an item needs the system's design as it is at their position: uncommitted, item, sprint, release or main. The board does not branch, and it sits in a separate repository from the code, so design docs on the board can't match a branch. Diagramming the same facts in two tools duplicates compute and drifts. kanbanr must also stay usable on its own, on projects with no code repo.

## Decision

We will:

1. **Link the tools by a versioned contract, without merging them.** katalogr stays an optional, separate install. kanbanr works fully without it, and no default gate requires it.
2. **Never keep a fact by hand where it can be derived.** A design is proposed in kanbanr. Once realized it becomes generated, enforced or linked to the code it describes.
3. **Keep docs with the code, and the record on the board.** The product guide lives in `docs/guide` and the system representation in `docs/system`, both branching with the code. Items, approvals, sprints, releases, decisions and retros stay on the board, as one record. Projects with no code repo keep their docs on the board.
4. **Answer for one position.** A position is a commit plus a hash of any uncommitted changes. Both tools answer for the same position, and the same inputs give the same view, with an ID.

## Alternatives considered

- **Merge the tools.** No duplication, but every kanbanr user would carry a code indexer, and both tools would lose their promise of working standalone.
- **Keep them separate, drawn by hand.** No coupling, but all the diagram work is done twice and drifts.
- **Link board docs to branches through their items.** A linear doc history can't show one item's change without another's unless it replays patches, which rebuilds git.
- **Branch the board too.** Two sets of branches to keep in step, and YAML merge conflicts; an approval happened once, whichever branch you're on.
- **Keep everything in the code repo.** Gives up one record across branches, and sharing it apart from the code.

## Consequences

- Design and code change in one diff, and a commit fixes both, so a view can be exact.
- Existing design docs have to move, and `affects_docs`, `docs_updated` and `doctor` have to read repo paths at a position.
- Design docs are public wherever the code repo is. Private notes stay on the board.
- A kanbanr-only user writes diagrams by hand, as today.
- The contract has to be versioned, and stays out of the 1.0 promise until it has been used.
- A system spanning several repos still needs an overview on the board, pinned per release. That needs more design.
- Written docs can still drift until a person reviews them; flagging them is the most that can be promised.

## Compliance

- SPK-001 proves the position view before the rest is built.
- CI runs the same scenarios with katalogr absent.
- A view repeated at the same position gives the same ID.
- `doctor` checks links at the item's position.

## Proven (15 Nov 2026, [SPK-001](/p/kanbanr/feature/SPK-001))

kanbanr's own `position.rs` and `views.rs` reproduce katalogr's shared position vectors (all eight cases of `position-v1.json`, line endings included) and the view-ID vector byte for byte, and a view repeats its bytes and ID at main, on a branch and with uncommitted changes. Reading a position over 10,000 files takes a median 141.8 ms in a release build on a loaded machine, under the 200 ms [FTR-003](/p/kanbanr/feature/FTR-003) proposes. Two findings to settle with katalogr through the contract: a submodule gitlink is skipped (katalogr's code does the same; CD-2's text says it counts), and a file whose only difference is line endings reads dirty in a position while git reports it clean. The full result is [the spike's note](/p/kanbanr/docs/file/notes/SPK-001-view-at-a-position.md).
