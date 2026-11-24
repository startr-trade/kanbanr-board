---
id: ADR-0034
status: accepted
date: 2026-11-25
deciders:
- Venkatraman B
affects:
- FTR-113
- FTR-110
- FTR-111
- FTR-114
quality:
- Reliability
- Interaction Capability
zachman:
- How
- Why
layer: conceptual
decided: 2026-11-24
decided_origin: monitor
---

# Deterministic by construction: the agent proposes, data decides, and the person confirms

## Context

The person's walkthroughs of the same guide each went differently. Setup asked different questions in a different order, and each answer or interruption changed what came next. A walkthrough script written by an agent could not predict the run. The cause is structural: the questions, their order and their effects were the agent's choices at run time. A model's output is probabilistic, so any behaviour left to it varies between runs. The person wants the experience to be predictable, deterministic rather than probabilistic ([FTR-113](/p/kanbanr/feature/FTR-113), [FTR-111](/p/kanbanr/feature/FTR-111)). Driving goals: [G-5](/p/kanbanr/charter#G-5) (never worth bypassing) and [G-7](/p/kanbanr/charter#G-7) (discipline, faster).

## Decision

We will make kanbanr's interactive flows deterministic by construction. What is asked, in what order, under what conditions, and what each answer causes is data, held in versioned question sets and processes, and executed by the CLI. The agent may only propose: a draft in a field marked as agent-drafted, an explanation, an effect from the flow's declared list (such as a follow-up question the set declares), or an agreement for the person to confirm. Nothing an agent proposes takes effect until the person confirms it. Every proposal and confirmation is recorded, so applying the record again reproduces the result with no model in the loop. This holds first for setup (FTR-113), and in turn for manual checks ([FTR-110](/p/kanbanr/feature/FTR-110)), design-time questions and sign-offs.

## Alternatives considered

- **Better instructions in the skill.** This is the approach so far. Each rule is still interpreted by the model each session, so variance remains, and the skill grows.
- **Fix the model's sampling (temperature, seeds).** Not available or reliable across agents and versions, and it would not make the flow reviewable.
- **No agent in setup at all: a plain form.** Deterministic, but it loses the drafting and explaining that make setup quick: the charter from the README, and the reasons behind an option.

## Consequences

- Setup and later decision flows become predictable, resumable and replayable, and a walkthrough script can name every step by id.
- Wording and order changes become versioned data changes, reviewed like code, rather than skill edits.
- The question sets must be written and kept up to date for every process and pack. A question the set lacks cannot be asked until the set adds it, which is a deliberate cost.
- The agent's free text (drafts and replies) still varies. It is bounded to fields the person accepts, and is recorded verbatim.

## Compliance

- `setupquestions::tests::one_answers_file_gives_the_same_board_twice`: the same record gives the same board.
- `setupquestions::tests::a_reply_changes_the_survey_only_through_declared_effects` and `setupquestions::tests::the_agent_may_write_only_agent_drafted_fields`: undeclared effects are refused.
- `walkthrough::capture::tests::a_setup_question_outside_the_set_is_a_finding`: a run records any question asked outside the set.
- The friction benchmark (FTR-111) reports the questions that varied between runs; that list should be empty for setup.
