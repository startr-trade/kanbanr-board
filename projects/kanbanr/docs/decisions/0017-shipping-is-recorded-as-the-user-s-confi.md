---
id: ADR-0017
status: accepted
date: 2026-11-06
deciders:
- Venkatraman B
affects:
- FTR-002
- FTR-020
- FTR-026
- DEF-019
driven_by:
- FTR-026/R-1
- FTR-002/R-8
zachman:
- what
- when
layer: logical
decided: 2026-11-06
---

# Shipping is recorded as the user's confirmation, and CI results as recorded facts

## Context

A release was cut in one move: the tag, the shipped state and the items' end status all happened when the last stage was entered. That made the board say "shipped" at the moment of the tag, before the project's CI had said the tagged commit works and before any test, staging or production check. It also gave a red run after the tag nowhere to go. kanbanr could answer by asking the CI server for its verdict. But the project may use any CI and any git remote, kanbanr has no accounts and needs no server (charter constraints), and a verdict read by a tool is not the person's agreement (G-3).

## Decision

This follows the build, release, run separation (factor 5 of the [twelve-factor app](https://12factor.net/build-release-run)): a tag is a fact about the code, naming one immutable build; where that build is deployed, and that it runs there, is the release process. So the tag never means shipped, and each stage after it records the same build reaching one environment.

We record three facts apart. **Tagged** is a git fact, made by the stage that holds the `tag` action. **Confirmed** is the user's verdict that a later stage is done, with an optional note of what they checked. **Shipped** is the confirmation of the last stage, and only then do the release's items reach their end status. A CI result is a recorded fact: the user (or the project's own local `make ci`) records passed or failed for a commit, with an optional link to the run, as a new file on the board. kanbanr never contacts a CI service or git host to learn a result, and Claude does not record CI results; the guard refuses the command to it, as it refuses every verdict. A release with no stage after the tag ships at the tag, as before.

## Alternatives considered

- **Read the verdict from the CI service.** Ties kanbanr to products and credentials, fails offline, and puts a tool's reading where the user's judgement belongs.
- **Ship at the tag and track later stages separately.** Items would read as released while the release can still be recalled; the walkthrough's complaint stays.
- **A new "tagged" release state.** An older binary cannot read an unknown state; a `tagged_at` field keeps the state set unchanged and the board readable (ADR-0005, ADR-0012).
- **Let Claude record CI results it can see.** Moves a judgement the user must own to the tool that wants the release to go out.

## Consequences

- The board is truthful between tag and ship: the release page says "tagged, awaiting confirmation" and the items have not moved.
- A red result has a path: a patch release, with a defect that carries the run's link and the user's notes, and the failed release marked superseded.
- Recording a result is a step the user takes, on the Releases page or with `kanbanr gate record`; a project that wants none can drop the requirement from its tag stage.
- Rolling back is releasing an earlier build: the stages record which tag each environment runs, so a later item can offer it. Nothing here builds it.
- The tag stays in git when a release is superseded; kanbanr never deletes or moves it, and never pushes.
- `tagged_at`, `tag_commit`, `superseded_by`, `cadence.tag_gate`, `cadence.commit_gates` and the gate result files join the surface ADR-0012 covers at 1.0.

## Compliance

- `the_tag_stage_tags_but_does_not_ship_when_stages_follow` and `items_stay_held_between_the_tag_and_the_last_stage` (FTR-026/R-1).
- `gate_passed_reads_only_recorded_results` and `the_guard_refuses_gate_record_from_claude` (FTR-002/R-8).
- `a_project_whose_tag_stage_is_last_ships_at_the_tag_as_before` (FTR-026/R-3, R-8).
- `gate_text_names_no_ci_product` (FTR-002 NFR).
