---
id: ADR-0025
status: proposed
date: 2026-11-16
affects:
- FTR-030
- FTR-040
driven_by:
- FTR-030/R-1
- FTR-030/R-2
- FTR-030/R-3
- FTR-030/R-4
- FTR-030/R-5
zachman:
- where
- when
layer: physical
---

# A hosted site follows each board by fast-forward pulls in place

Rests on [ADR-0001](/p/kanbanr/docs/file/decisions/0001-no-accounts.md),
[ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md) and
[ADR-0007](/p/kanbanr/docs/file/decisions/0007-a-data-folder-is-the-sharing-boundary.md).
Built in [FTR-030](/p/kanbanr/feature/FTR-030), with [FTR-040](/p/kanbanr/feature/FTR-040)'s
`kanbanr serve --board`.

## Context

People should be able to read a board without running kanbanr themselves. They read a hosted,
read-only site, and that site has to keep up with each board's git remote. Four facts constrain
how:

- The monitor watches each board folder with a recursive inotify watch, taken when it starts. A
  symlink-swap sync such as `git-sync` replaces the folder, which leaves that watch on an old tree.
- libgit2 reads each board's history: approvals, delegations' provenance, drift, retros. It cannot
  fetch the missing objects of a shallow or blob-less clone, and it refuses a repository owned by
  another user.
- The charter rules out several servers over one data folder. One reader over several boards, each
  in its own folder, stays within it (FTR-040, and the amendment to ADR-0007).
- The kanbanr image has no `git` binary, and kanbanr has no pull command.

## Decision

1. One site is one Deployment with one replica and one server. The server runs
   `kanbanr serve --board /boards/<name>` once per board, and mounts every checkout read-only.
2. Each board is cloned in full by its own init container. Each checkout is owned by the monitor's
   user. A failed clone keeps the pod from starting, rather than serving a site with a board missing.
3. Each board is then updated in place by `git fetch` and `git merge --ff-only`, in its own sync
   container, at its own interval (default 60 s). Files change inside the same folders, so the
   watch sees each change and open pages refresh live.
4. A failed fetch, or a remote that is not a fast-forward of the checkout, never touches the
   checkout. The sync logs the reason and backs off up to 600 s. The other boards are unaffected.
5. The sync logic is one POSIX shell script, run by a git image pinned by digest. Kubernetes and the
   compose file run it unchanged.

## Alternatives considered

- **`git-sync` with a symlink swap.** It is the usual sidecar, but it leaves the monitor watching an
  old tree.
- **Add `git` to the kanbanr image.** It would undo the image's no-git runtime and add scan surface.
- **A `kanbanr follow` subcommand over the libgit2 the binary already links.** One image and nothing
  third-party ([G-6](/p/kanbanr/charter)). It costs more than this item allows. It stays a possible
  follow-up, and `sync.sh`'s interface is what it would replace.
- **Re-clone automatically after repeated non-fast-forwards.** This heals itself, but a mistaken
  force-push would then go live without anyone having looked at it.
- **One site per board.** The person runs one site for several boards, so the module takes a list of
  boards, and one board is a list of one.

## Consequences

- A board's freshness is bounded by the pull interval plus the writer's push debounce.
- When a remote's history is rewritten, an operator has to restart the pod to clone it afresh.
- One board's outage leaves that board stale and the others current.
- The site never writes. Authentication and TLS stay at the ingress (ADR-0001), and an optional
  NetworkPolicy keeps in-cluster callers from bypassing it.
- The sync image is trusted at its digest. It sits outside kanbanr's own scan and attestation.
- A wrong owner or a shallow clone shows up as "history can't be read" in `/api/boards`
  ([DEF-080](/p/kanbanr/feature/DEF-080)) rather than going unnoticed.
