---
id: ADR-0029
status: accepted
date: 2026-11-16
deciders:
- Venkatraman B
affects:
- FTR-035
- FTR-028
- FTR-024
driven_by:
- FTR-035/R-1
- FTR-035/R-2
zachman:
- who
- how
layer: logical
decided: 2026-11-16
decided_origin: monitor
---

# A decision taken in the conversation is the person's answer, carried by a one-time pass the hook makes

Amends [ADR-0019](/p/kanbanr/docs/file/decisions/0019-decisions-are-taken-where-the-project-ch.md)
(the third mode, `conversation`, is built) and
[ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md) (a verdict
may be asked in a question, in this mode only, with the board's question). Builds on
[ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md) (the one
guard). Built in [FTR-035](/p/kanbanr/feature/FTR-035).

## Context

ADR-0016 withdrew the conversation as a decision surface because nothing could show that the person,
not Claude, had decided: Claude asked, Claude answered itself, Claude recorded. ADR-0019 made where
decisions are taken the project's choice and left `conversation` declared but refused. The maintainer
still wants a developer to be able to decide in chat, with the monitor read-only, and to be able to
show afterwards that the answer was the person's.

Claude Code's PostToolUse hook on AskUserQuestion receives, from Claude Code itself, the option the
person chose (`tool_response.answers`). Claude never writes that field, and a question answered
programmatically, through a PreToolUse hook's `updatedInput`, is marked by `tool_input.answers`.
Under `claude -p` no AskUserQuestion is offered at all, and the walkthrough harness of
[FTR-037](/p/kanbanr/feature/FTR-037) answers through `updatedInput`, so no scripted run can take
this path.

## Decision

1. In `conversation` mode an item verdict (approve, ratify, a sign-off) is asked in one
   AskUserQuestion whose text ends in a tag that is the verdict command itself
   (`[kanbanr approve FTR-035 --rev … --project …]`), printed by `kanbanr decisions question`; the
   approving option's label is `Approve`, `Ratify` or `Sign off`. Release verdicts, ADR verdicts,
   withdrawals, prepared answers, manual results, the system- and engineering-baseline acceptances,
   planning decisions and the decisions routes stay the person's on the monitor or in their terminal,
   in every mode.
2. A **pass** is made only by `kanbanr decisions heard`, the PostToolUse hook, only from
   `tool_response.answers`, only when the chosen label is the approving one, the question is not
   multi-select, the payload carries no `agent_id` and no `tool_input.answers`, the project is in
   conversation mode, and the tag's revision is the definition's now. It is matched to project, item,
   verdict and revision, lives 15 minutes, and is used once. It is a ticket under the board's git dir
   (`<git dir>/kanbanr/passes/<id>.json`), never board data.
3. Core's one guard accepts a conversation verdict only with a matching pass, records it with origin
   `conversation`, by the person, keeping the question, the answer, the pass id, the tool-use id and
   the session id on the record (`heard`), consumes the pass under the lock, and adds a
   `Kanbanr-Pass` trailer. Without a pass the verdict is refused and names
   `kanbanr decisions question`. A pass is refused in any other mode and from a person's own front
   ends.
4. Claude's own shell is refused `decisions heard`, the pass folder and the caller variables by the
   Bash guard, and the pass folder and Claude Code's settings files by the Write|Edit guard. A
   sub-agent is refused `--pass`. `kanbanr hooks status` warns of any PreToolUse hook on
   AskUserQuestion other than the walkthrough's own `kanbanr walkthrough answer`.
5. Leaving conversation mode drops every pass of the project.

**What makes it the person's, and what does not.** The answer is an input Claude did not write,
delivered by a process Claude did not start, read by a command Claude may not run. There is no secret
the hook could hold that Claude cannot read: both run as the same OS user and kanbanr has no accounts
([ADR-0001](/p/kanbanr/docs/file/decisions/0001-no-accounts.md)). A process that ignores the hooks can
write a pass file; a process that edits Claude Code's settings can pre-answer a question, and the hook
then makes no pass. The guarantee is ADR-0019's honest one: kanbanr keeps Claude to the person's
answers by its own hook and guards, and makes every departure visible (`origin`, `heard`, the
trailers, the session and tool-use ids that a person can check against Claude Code's transcript). It
is not a security boundary against a hostile process running as the user.

## Consequences

- A project can run with the monitor read-only and still keep every item verdict pinned to a revision
  and attributable to an answer the person gave.
- One more CLI hook to register (`kanbanr hooks install`), and one more start of kanbanr per question.
- A verdict record can now carry a question and an answer; older binaries keep them in `extra`.
- The conversation is bounded: one question per verdict, the board's text, two options. Everything
  else about deciding in chat that ADR-0016 found harmful (plans as approvals, Claude recording on its
  own reading) stays withdrawn.
- The positive path cannot be scripted; it is verified by one manual test in a real session.

## Alternatives considered

- **A secret the hook signs with.** Any key on disk is readable by Claude; Claude Code offers no
  signed hook payloads. Rejected.
- **Core verifies the pass against the session transcript.** The transcript is outside the board and
  its path is personal; a board write would depend on a file Claude can also append to. Rejected; the
  ids are kept so a person can check.
- **A PreToolUse hook that answers through `updatedInput`**, as the harness's or a wrapper's person.
  It is precisely the payload that cannot be told from Claude's own; refused by design.
- **Trusting the skill's prose** ([FEAT-159](/p/kanbanr/feature/FEAT-159)). Already rejected by
  ADR-0016.
- **Looking the pass up by match instead of `--pass`.** Ambiguous when a question was asked twice;
  the record would not say which answer it used.

## Compliance

`passes::tests::an_approving_answer_makes_a_matching_one_time_pass`,
`decisions::tests::a_conversation_verdict_needs_a_matching_pass_and_keeps_the_question_and_answer`,
`tests::the_guard_refuses_claude_making_a_pass`,
`local_mode::decisions_heard_makes_a_pass_and_the_verdict_uses_it_once`,
`hooks::tests::status_warns_of_a_pre_tool_use_hook_on_ask_user_question_but_not_the_walkthroughs`.
