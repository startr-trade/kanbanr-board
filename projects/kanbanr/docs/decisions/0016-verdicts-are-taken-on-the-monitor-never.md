---
id: ADR-0016
status: accepted
date: 2026-11-06
deciders:
- Venkatraman B
affects:
- DEF-064
- FTR-024
- FEAT-159
driven_by:
- FTR-024/R-1
- FTR-024/R-4
zachman:
- who
- how
layer: logical
decided: 2026-11-06
---

# Verdicts are taken on the monitor, never recorded by Claude

## Context

FEAT-159 made the conversation the place to decide: the person accepts a plan or answers a
question, and Claude records the verdict with `--rev`. The monitor's Review page stayed as an
option. In the first full TOGAF walkthrough the two competed. Decisions arrived through plans,
dialogs and the page. Six were rejected or interrupted. One plan came back stale. Entering plan mode
paused a running build agent. An auto-mode check refused Claude recording an approval on the
person's behalf, and the flow stopped midway. Nothing in kanbanr stops Claude recording a verdict:
the only safeguard was the skill's prose, and `--rev` checks staleness, not who decided. G-3 says
approvals and sign-offs are the person's alone.

## Decision

We take every verdict on the monitor: approve, ratify, unapprove, sign off or withdraw a sign-off,
and accept or reject an ADR on the Review and item pages. Promote a release, cut it, and confirm
each stage after the tag on the Releases page. Claude never records a verdict, and never asks for one
in a plan or a question, even when no monitor is running. Its part is one message saying what is
waiting and where; `kanbanr open --check` gives the addresses, and `kanbanr review --ui` starts a
monitor with writes. kanbanr's PreToolUse Bash guard refuses those commands when Claude runs them in
a folder that keeps a board, and names the page. The person's own terminal is unaffected. `sprint
close` and `release plan` are not verdicts. Plan mode is kept for the setup interview and for
changes to the process.

## Alternatives considered

- **The conversation as the decision surface (FEAT-159).** Interrupted, stale and refused in
  practice, and the record can't show that the person, not Claude, decided.
- **Both surfaces.** This is the present, and the walkthrough shows they compete.
- **The skill's prose only, without a guard.** Nothing enforces it, and an agent under pressure
  works around prose.
- **A guard that warns but lets the command run.** A warning after the fact doesn't keep a verdict
  the person's own.

## Consequences

- One way to decide, with every verdict pinned to the text the page showed.
- A person without a browser types the command in their own terminal; Claude names it.
- This reverses FEAT-159's "the user should never need the browser to agree".
- The guard has a list of verdict commands to keep current: a new verdict command (such as the
  after-tag confirmation) must be added to it in the item that adds it.

- A planning decision recorded on a page sits beside the verdicts: it is the person's, refused to
  Claude, and changes no plan state; Claude carries it out with the CLI
  ([ADR-0026](/p/kanbanr/docs/file/decisions/0026-a-planning-decision-is-the-persons.md),
  [FTR-049](/p/kanbanr/feature/FTR-049)).

- A verdict button the page shows disabled says beside it, in one sentence, what is missing and who provides it, so the person never meets a dead button ([DEF-064](/p/kanbanr/feature/DEF-064)).

## Compliance

- `tests::the_guard_refuses_a_verdict_claude_would_record` and
  `local_mode::the_git_guard_refuses_claude_recording_a_verdict` (FTR-024/R-4, R-5).
- `skill::tests::skill_sends_decisions_to_the_monitor` (FTR-024/R-1, R-2).
- The walkthrough check on FTR-024/R-11: no verdict taken in the conversation, no plan-mode entry.


## Amended by DEF-028 (2026-11-08)

The decision above stands. [DEF-028](/p/kanbanr/feature/DEF-028) adds that every verdict now says where
it was taken. Taking verdicts on the monitor removed most doubles, but the person's own terminal
remains, and three verdicts in the second walkthrough were recorded twice within seconds, once by a
click and once by Claude on the person's chat answer, with nothing in the data to tell them apart.

- **Decisions record their origin.** Approvals, ratifications, sign-offs and release stage changes carry
  `origin` (`monitor`, `conversation`, `terminal`, `delegated`); a cut records `shipped_by` and
  `shipped_origin`; a decision records `decided_origin`. The monitor's server stamps `monitor` itself
  and ignores any value in the request, so a page cannot claim to be a terminal. The CLI reads
  `CLAUDECODE`. Older records read as unknown.
- **A repeat is not recorded.** An approval or sign-off on the same text answers `already_recorded`
  and writes nothing. This is a check on the record, not a replacement for the guard.
- **It is a label, not authentication.** It does not prove who decided, and it does not change who may.

Compliance: `origin::tests::the_front_end_names_the_origin_not_the_request` and
`origin::tests::a_second_identical_approval_records_nothing`.


**Amended by [FTR-034](/p/kanbanr/feature/FTR-034) (12 Nov 2026),** see [ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md): the decision stands. Claude now prepares each verdict's evidence, and the person confirms it with one click. One guard in core, `origin::verdict_refusal`, decides who may take a verdict.

**Also amended by [DEF-040](/p/kanbanr/feature/DEF-040) (13 Nov 2026):** a manual test result is a verdict too. It is recorded by the person on the Review page, or confirmed there from a record Claude prepared; Claude is refused it.


**Also amended by [ADR-0019](/p/kanbanr/docs/file/decisions/0019-decisions-are-taken-where-the-project-ch.md) ([FTR-028](/p/kanbanr/feature/FTR-028), 13 Nov 2026):** the monitor stays the default place for decisions. A project may also delegate chosen sign-offs to Claude for a time; each delegated decision comes back to the person to keep or undo.

