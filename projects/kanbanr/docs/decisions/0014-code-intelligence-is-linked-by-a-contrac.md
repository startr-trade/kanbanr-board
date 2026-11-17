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
- `doctor` checks links at the item's position (met by [FTR-004](/p/kanbanr/feature/FTR-004): `scan_repository_links` judges each relative `docs/` link at the item's position, or at main for an item with no branch yet).

## Proven (15 Nov 2026, [SPK-001](/p/kanbanr/feature/SPK-001))

kanbanr's own `position.rs` and `views.rs` reproduce katalogr's shared position vectors (all eight cases of `position-v1.json`, line endings included) and the view-ID vector byte for byte, and a view repeats its bytes and ID at main, on a branch and with uncommitted changes. Reading a position over 10,000 files takes a median 141.8 ms in a release build on a loaded machine, under the 200 ms [FTR-003](/p/kanbanr/feature/FTR-003) proposes. Two findings to settle with katalogr through the contract: a submodule gitlink is skipped (katalogr's code does the same; CD-2's text says it counts), and a file whose only difference is line endings reads dirty in a position while git reports it clean. The full result is [the spike's note](/p/kanbanr/docs/file/notes/SPK-001-view-at-a-position.md).

## Built (15 Nov 2026, [FTR-003](/p/kanbanr/feature/FTR-003))

Decision 4 is in the product. kanbanr reads a position through git plumbing and raw blob ids hashed in-process, never `git status`, as [SPK-001](/p/kanbanr/feature/SPK-001) proved; the position's `repo` name is the board's project id, so katalogr and kanbanr name one checkout the same way. kanbanr's facts part of the view ID (CD-3) is the SHA-256 of the board's HEAD commit and the project's facts revision ([FTR-005](/p/kanbanr/feature/FTR-005)'s `Facts::content_rev()`, `""` until that record exists); the binary's version takes no part. A position no checkout here holds is answered with nothing: exit 6 from `kanbanr view docs --at`, HTTP 409 from `GET /projects/{p}/views/docs?at=`, naming the position the checkout does hold (katalogr's 409 `position-unavailable`, and its JSON shape with `--json`); text that is not a position is exit 2 / 400. A clean commit is answered from objects with nothing checked out; a dirty position only while the checkout is at it. The compliance line "A view repeated at the same position gives the same ID" is met: the `docs` view (`kanbanr view docs`, `GET /projects/{p}/views/docs`) repeats its bytes and its ID at main, on a branch and with uncommitted changes, and an answer read inconsistently has no ID and says so. The budget FTR-003 set from the spike's figure is 200 ms for a position read of 10,000 files (release build; 110.7 ms measured on this build) and 100 µs for a view ID (5.9 µs). A submodule's own state does not move the position (reported to katalogr through the contract, and in the product guide). Since [DEF-066](/p/kanbanr/feature/DEF-066) (15 Nov 2026), following katalogr FEAT-141 and its contract change at v0.2.0, each working file is compared in its repository form, after git's to-git conversion through vendored libgit2's filter list (`core.autocrlf`, `core.eol`, the `text`, `eol`, `crlf` and `ident` attributes). A checkout whose line endings git converts therefore reads clean, as katalogr reads it. A file whose raw bytes match its blob is never converted, so LF positions are unchanged. Driver filters are never run. Known limits against katalogr's gix pipeline: `working-tree-encoding` is not applied, and a `text=auto` file whose index blob holds a lone CR is not converted. The position and view routes are in the published OpenAPI document but, with the position text and view ID formats, outside the 1.0 promise until the katalogr link has been used ([FTR-016](/p/kanbanr/feature/FTR-016)). Nothing is drawn in the monitor yet ([FTR-004](/p/kanbanr/feature/FTR-004)).

## Built (17 Nov 2026, [FTR-016](/p/kanbanr/feature/FTR-016))

Decision 1 is in the product as an optional link. kanbanr-core parses the shared `katalogr-query` block grammar with katalogr absent (`katalogr::query`); the daemon asks `GET /api/v1/meta` and `GET /api/v1/views/<op>?at=<position>` of the one configured loopback URL (`KANBANR_KATALOGR_URL`, `serve --katalogr-url`) and decides what katalogr can do from capability names (`views`, `web-view`), never a version number. An absent, older or position-less katalogr is a plain sentence per block with the source kept, never an error. The tagging promotion (the cut) runs `katalogr view snapshot` at the tag commit when katalogr is installed and stores the folder under `docs/releases/<V>/views` in its own board commit, recording it as `Release.snapshot`; a snapshot that names an absolute path is refused whole. `kanbanr katalogr status` reports what is found. The shared files are `fixtures/contract/views-v1.json` and `query-block-v1.md` beside `position-v1.json`, and the board's alias format ([FTR-056](/p/kanbanr/feature/FTR-056), `aliases:` on each item) is part of the contract. The compliance line "CI runs the same scenarios with katalogr absent" is met by the fake server (`katalogr::fake`). The link stays outside the 1.0 promise until used.
