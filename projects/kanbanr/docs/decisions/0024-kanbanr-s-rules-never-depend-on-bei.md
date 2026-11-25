---
id: ADR-0024
status: accepted
date: 2026-11-16
deciders:
- Venkatraman B
affects:
- FTR-059
- DEF-092
- DEF-093
- FEAT-056
- FEAT-053
driven_by:
- FTR-059/R-3
- FTR-059/R-4
- FTR-059/R-5
- FTR-059/R-7
zachman:
- How
- Where
layer: logical
decided: 2026-11-25
decided_origin: monitor
---

# kanbanr's rules never depend on being the only hook

Rests on [ADR-0004](/p/kanbanr/docs/file/decisions/0004-a-guardrail-that-cannot-run-steps-aside.md)
and [ADR-0008](/p/kanbanr/docs/file/decisions/0008-a-guardrail-asserts-the-property-not-the.md).
Built in [FTR-059](/p/kanbanr/feature/FTR-059).

## Context

kanbanr enforces its rules through hook points other software also uses: git's `commit-msg`,
`pre-commit` and `pre-push`, and Claude Code's `PreToolUse` (Bash, Write|Edit), `PostToolUse`,
`SessionStart`, `Stop`, `PostCompact` and `SessionEnd`. katalogr registers several of the same
Claude Code events; hook managers (husky, lefthook, the pre-commit framework) take over
`core.hooksPath`; command wrappers rewrite a Bash call before it runs (`rtk <cmd>`); and the
person's own hooks can sit beside all of them. Claude Code may run the hooks of one event in
parallel and in any order, and any of them may deny, rewrite or add context.

On 16 Nov 2026 the person asked that kanbanr's functional behaviour must not depend on being the
only hook. The same day showed the class three times: a wrapper made the guard miss
`rtk git commit` and capture miss `rtk cargo test`; another tool's CLAUDE.md block was refused on
main ([DEF-092](/p/kanbanr/feature/DEF-092)); and two SessionStart outputs competed for one context
([DEF-093](/p/kanbanr/feature/DEF-093)).

## Decision

1. **Deny or stay silent.** Every kanbanr `PreToolUse` hook answers only by denying or by printing
   nothing. It never allows a call and never rewrites its input, so its verdict holds whatever other
   hooks on the event do before, after or beside it. The one exception is a walkthrough run's own
   answer hook, which exists only inside the run's fence
   ([ADR-0020](/p/kanbanr/docs/file/decisions/0020-a-walkthrough-s-scripted-person-acts-onl.md)).
2. **A backing check below every hook rule.** Every rule a `PreToolUse` hook enforces is also
   enforced where no other hook can step around it: in the git hooks (every commit rule), or in
   core's own checks (verdicts refused to Claude). The one rule only the guard can see, refusing
   `--no-verify`, is named as such in the component docs.
3. **One wrapper rule.** kanbanr reads every command, in the guard and in capture, through one rule
   (`shellwrap`) that sets aside a fixed list of known wrappers, compared as whole words. A wrapper
   the list does not know is read as the command itself: the guard's early feedback is lost, never
   a rule, because point 2 still holds.
4. **Only its own entries.** kanbanr's install and uninstall add or remove only entries it can
   identify as its own: a CLI hook by its exact command, a script hook by its file name inside
   kanbanr's skill hooks folder. Every other entry, and the order of entries, is left as it was.
   Shared files follow the same rule: a CLAUDE.md change confined to any tool's generated block is
   that tool's refresh, and kanbanr only ever appends to a `.gitignore`.
5. **Report, with the fix that keeps both.** A kanbanr git hook that is missing, replaced or
   redirected by `core.hooksPath`, and a Claude Code registration another installer dropped, are
   named in `kanbanr doctor`, `kanbanr git status` and the session start, each with the fix that
   keeps the other tool's hook (`install-hooks --force` chains it; or call kanbanr's checks from
   the manager's own hooks). kanbanr carries no code specific to any hook manager.

## Alternatives considered

- **Detect and special-case each known tool** (husky, lefthook, katalogr, rtk). More exact help,
  and per-tool code that goes stale with every release of every tool; an unknown tool would still
  break a rule. Rejected for the fixed, small rules above.
- **Read any word ending in `git` as the command.** Catches unknown wrappers, and also misreads
  `echo git commit` and `grep git commit` (the boundary mistake L-23 records three times).
- **Let the guard allow or rewrite calls** (for example, to strip `--no-verify`). A second hook's
  rewrite or allow could then contradict kanbanr's, and the outcome would depend on hook order.
- **Accept that kanbanr is the only hook.** The state before this ADR; it failed on this machine
  on 16 Nov 2026.

## Consequences

- A new kanbanr hook needs a backing check below it before it ships, and a test that pins its
  deny-only answer (FTR-059 R-4, R-5).
- An unknown wrapper costs feedback, never a rule; adding a wrapper to the list is a code change
  with its test.
- A test run read through a condensing wrapper records what it read and says how much, so missing
  green evidence is never silent.
- katalogr follows the same rules on its side (its [FTR-001](/p/katalogr/feature/FTR-001)).

## Compliance

- `shellwrap::tests::known_wrappers_are_set_aside_by_whole_word`: a command wrapper such as `rtk` is set aside by whole word before a command is judged.
- `tests::the_guard_judges_a_wrapped_command_as_the_bare_one`: the guard gives a wrapped command the same verdict as the bare command.
- `local_mode::a_wrapped_commit_is_judged_by_the_guard_like_a_bare_one`: a wrapped `git commit` meets the same guard end to end.
- `tests::kanbanr_guards_only_ever_deny_or_stay_silent`: no kanbanr guard rewrites a call or adds context, so it cannot collide with another hook's output.
- `scm::tests::every_commit_rule_the_guard_applies_a_git_hook_applies_too`: every commit rule the guard applies is also applied by the git hook, so neither hook is the only enforcer.
- `hooks::tests::install_and_uninstall_leave_other_tools_entries_in_place`: installing or removing kanbanr's hooks leaves other tools' entries untouched.
