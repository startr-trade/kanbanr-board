---
id: ADR-0004
status: accepted
date: 2026-09-25
deciders:
- Venkatraman B
affects:
- FEAT-056
- FEAT-053
- FEAT-044
driven_by:
- FEAT-056/R-9
- FEAT-057/R-8
quality:
- Reliability
trade_offs:
- gain: Reliability
  cost: Functional Suitability
zachman:
- How
layer: logical
---

# A guardrail that cannot run steps aside rather than blocking

## Context

kanbanr installs itself into other people's workflows: git hooks in their repository, Claude Code
hooks in their settings, a capture hook on every Bash command. Each of those runs in conditions we
do not control — a fresh clone with no kanbanr on PATH, a CI runner, a colleague who never
installed the tool, a directory that is not a kanbanr project at all.

A check that fails closed in those conditions does not protect anything. It makes the repository
unusable for someone who never opted in, and the first thing they will do is delete the hook or
pass `--no-verify`, which removes the check permanently.

## Decision

We will make every guardrail degrade to silence when it cannot do its job. The git hooks exit 0
when `kanbanr` is not on PATH. The commit checks pass when no board is reachable. The capture hook
records nothing when it recognises no test output. `doctor` warns and never fails a write. Only
two things refuse: a reference that names something the board does not have, and a commit that
names nothing at all — both of which the author can fix in the message they are already writing.

## Alternatives considered

Failing closed on any uncertainty — rejected: it converts a missing dependency into a broken
repository, and teaches bypassing. Warning on stdout instead of blocking, everywhere — rejected
too: a check that never refuses is a check people stop reading, which is the failure recorded in
lesson L-4.

## Consequences

The tool is safe to install in a shared repository: someone without kanbanr sees no difference.
The cost is functional suitability — the guarantee is weaker than it looks, because a commit made
on a machine without the CLI carries no reference and nothing notices at the time. `kanbanr doctor`
and `kanbanr trace` are what catch it afterwards, which is why both report unreferenced work
rather than assuming the hooks caught everything.

## Compliance

`scm::tests::hooks_install_without_clobbering_what_was_there` asserts the installed hook carries
its `command -v kanbanr >/dev/null 2>&1 || exit 0` guard; `cli_git_guardrails_in_a_scratch_repo`
exercises what does refuse and what does not.

Provenance of a delegation is not a guardrail: when the board's history cannot be read it fails
closed and says why ([DEF-080](/p/kanbanr/feature/DEF-080), applied 26 Nov 2026).
`decisions::grant_provenance` answers `Unverifiable` with the reason, naming the repository, and
the write path refuses an agent's verdict under that delegation, "could not be checked: <why>",
rather than stepping aside.


## Amended by DEF-027 (2026-11-08)

The decision above stands. [DEF-027](/p/kanbanr/feature/DEF-027) changes when the agent scope guard
steps aside and when it refuses, because the guard had failed in the wrong direction: it judged a
process by the folder it stood in, so after a scope was revoked the coordinator's own shell, standing
in the agent's worktree, was refused every command.

- **It steps aside for anyone who is not the agent.** A person at their own terminal (no `CLAUDECODE`
  in the environment) and the coordinator (a hook call whose payload has no `agent_id`) are never
  governed by a scope, wherever their shell stands. A dead (revoked or expired) scope no longer
  refuses a shell in its worktree; only the agent's own hook calls are stopped by it.
- **It still refuses where it cannot tell.** A process inside Claude Code that is not a hook call
  cannot say which of the two it is, so a live scope still governs it, as before. Failing open there
  would let an agent through.
- **It refuses the coordinator in one new way, and names the way out.** The Bash guard denies a
  `kanbanr` or `git` command run from inside an agent worktree, and a top-level `cd` into one, with
  the command that gets out. A command that only leaves is never blocked, so the guard cannot trap
  anyone.
- **It refuses to be told otherwise.** An agent may not set or unset `CLAUDECODE` or `KANBANR_CALLER`.
- **It will not issue what cannot be enforced.** `scope issue` refuses until the hooks that identify
  the caller are registered; without them a revoke would stop nobody.
- **A payload it cannot read still passes**, as the decision says.

Compliance: `agentscope::tests::a_person_outside_a_session_is_never_scoped` and
`a_dead_scope_stops_its_agent_and_frees_every_other_shell`.


## Amended by DEF-015 (2026-11-08)

The decision above stands. [DEF-015](/p/kanbanr/feature/DEF-015) makes one rule say what a temporary
board is, because two layers disagreed: core already let an agent work on a board inside the
temporary directory, but the Bash guard refused every `--data-dir`, `KANBANR_DATA_DIR=` and
unresolvable `cd`. `agentscope::is_temporary_board` is now the one test, a board strictly inside the
system temporary directory that holds no agent scope, and the guard, the agent's brief and
`is_governed_board` all use it. The guard allows such a board named by a literal path or
`$TMPDIR/…`, and still refuses a path it cannot resolve, naming the form it accepts. That
refusal fails closed, as before, because letting an unknown path through would let an agent reach a
real board. An agent may not assign `TMPDIR`, since the guard reads the temporary directory from it.

Compliance: `agentscope::tests` for `is_temporary_board`, and the guard tests in `kanbanr-cli` for a
temporary board by literal path and by `$TMPDIR`.

