---
id: ADR-0033
status: accepted
date: 2026-11-17
deciders:
- Venkatraman B
affects:
- DEF-102
- DEF-081
driven_by:
- DEF-102/R-1
- DEF-102/R-2
- DEF-102/R-5
zachman:
- How
- Where
layer: physical
decided: 2026-11-24
decided_origin: monitor
---

# A board write is committed or undone

## Context

On 16 and 17 Nov 2026, with eight build agents writing one board through the CLI, a write said it
worked and was not kept: [DEF-081](/p/kanbanr/feature/DEF-081)'s T5 state was written to three files
and never committed, and two prepared records ([DEF-078](/p/kanbanr/feature/DEF-078),
[DEF-075](/p/kanbanr/feature/DEF-075)) vanished. Every later write through an agent's scope was
refused with "board has changes not made through kanbanr" until the coordinator committed the
leftovers by hand (8edaaf59b). The cause was a commit that failed quietly (git's index lock held by
another process, including kanbanr's own reads) and a CLI that did not look at the result. A process
killed between writing files and committing left the same state. This breaks
[G-0](/p/kanbanr/charter) (the system stays operable) and [G-5](/p/kanbanr/charter) (a tool whose
writes may vanish gets bypassed).

## Decision

1. The CLI reports success only for a write that is in a commit. Success means the commit exists.
2. A write that fails, or whose commit cannot be made within 5 s of waiting for git's index lock,
   is undone by rule: the files it changed are put back as HEAD has them, and the command exits 1
   with "nothing was changed".
3. A write that dies part-way is undone by the next one. Each recording write keeps a journal
   (process, method and path, HEAD, files already changed before it) in the board's git directory,
   outside the tracked tree, written after the lock is taken and removed after the commit. The next
   write, under the lock and before its scope checks, recovers it: HEAD moved means the dead write
   committed; otherwise its files are put back, and the answer names them.
4. The write lock is bounded (120 s) and names its holder, so a stuck writer is visible, not silent.
5. kanbanr's own reads take no git lock, so they cannot make a commit fail.
6. Files changed outside kanbanr that an unscoped write finds are committed with it and named in its
   message and warnings; a scoped write is still refused.

## Consequences

- A write is committed once or leaves the board as it was, in every case a crash test can reach
  (a debug build stopped at each of seven steps) and under concurrent writers and readers.
- Callers must handle a refused write (exit 1, "nothing was changed") by rerunning it.
- Writes to the code repository (release promotion) stay outside the journal.
- The journal is machine-local and never shared; no board schema change.
- Extends [ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md)
  from files to git's index: a read takes no git lock. Add a note under its Consequences.
- Related: [ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md),
  whose prepared text checks now last as long as the text they checked (DEF-102, part 5).

## Alternatives considered

- Retry the commit forever: hides a stuck git and can block every agent; rejected for a bounded wait.
- Keep failed writes in place and tell the person to commit by hand: this was the incident.
- A journal in the tracked tree: it would be committed or show as a change outside kanbanr.

## Compliance

- The crash tests of [DEF-102](/p/kanbanr/feature/DEF-102): a debug build stopped at each of seven steps leaves the board as it was or committed once.
- The concurrency test of writers and readers on one board.
- `git::tests::commit_write_gives_up_after_its_wait_and_names_the_lock` and `writejournal::tests::recover_restores_only_what_the_dead_write_changed`.
