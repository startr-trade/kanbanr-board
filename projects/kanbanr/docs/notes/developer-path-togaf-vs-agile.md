# A developer's path to a release: TOGAF and agile (SPK-002)

Published by [SPK-002](/p/kanbanr/feature/SPK-002) (T14, 13 Nov 2026). Numbers come from the derived tables. The maintainer took reading A the same day (section 8); [DOC-009](/p/kanbanr/feature/DOC-009) carries the change to the guides and the setup interview.

## 1. Answer

The rule does not settle this alone. The TOGAF run fails the gate (step 1): the board said the first release was shipped while that release's workflow had failed. That leaves one eligible run, and the rule compares eligible runs, so steps 2 and 3 have no pair. Two readings are possible (section 8). Read one: agile becomes the default because TOGAF failed step 1. Read two: the rule gives no recommendation, and agile's lead is information only. Side by side, agile is lower by more than 20% on all three measures: decisions per item, confusion events and active time. The maintainer chose reading A on 13 Nov 2026: agile is the default, and TOGAF stays available (section 8). Most of the sharp edges are in both processes, so they belong to kanbanr, not to either process.

## 2. Setup

- Build under test: kanbanr 0.5.1 at commit 7e4a48c01da9 (built 11 Nov 2026). Claude Code 2.1.322, model Opus 5.5.
- Two runs, one person, one small shop. TOGAF ran on 11 Nov, agile on 12 Nov. Each started from an empty folder and went to a cut release.
- Isolated: a scratch build first on the path only in the walkthrough shell; a separate Claude Code configuration folder holding the skill (tree checksum in section 11); a private code repository and a private board repository per run on a remote server; a board fence. Not isolated: the person's login, global rules and hooks, and the hosted CI.
- The first attempt loaded the person's own installed skill instead of the scratch one. The spike stopped and the separate configuration folder fixed it before either run. This is setup, not a kanbanr finding.
- The script is the Design of [SPK-002](/p/kanbanr/feature/SPK-002).
- Baseline from the earlier walkthrough (TOGAF, 5 Nov 2026): 98 person messages, 4 sessions, 31 approvals and 35 sign-offs for 13 items, 3 restarts.

### Counting rules (decided by the person, 12 Nov 2026)

1. Every question in every AskUserQuestion call is counted.
2. Every decision row is counted.
3. Place "unknown" is its own value.
4. Items with blank build and merge times are shown, not dropped.
5. Two known false flags are dropped: TOGAF's "sprint SP-002 should be closed" (it is the next sprint), and doctor's gates/ finding in both runs ([DEF-038](/p/kanbanr/feature/DEF-038)). TOGAF's severity-1 mismatch stays.
6. Duplicates: 0 in both runs.
7. Shell-echo rows stay: the person ran commands at Claude's prompt.

How the rules were applied. The script handles rules 1 to 4, 6 and 7 as it is. Rule 5 is applied in the tables below, not in the script, which still counts the false flags in M13. One input change was needed. The script reads classes and notes from the raw folder, but the classes were written after the capture, and the notes were typed into Claude, not the notes terminal. A copy of the script reads those two files from the analysis folder instead. The unchanged script gives the same decisions; it shows no classes and no notes.

## 3. The runs

Minutes from the person's first message, read from the release record's stage times. No push notes were typed, so the cut stands in for the tag push.

| Step | TOGAF | Agile |
|---|---|---|
| Promote to candidate | 428 | 136 |
| Promote to main | 432 | 143 |
| Cut (tag, or production) | 437 | 150 |
| Patch release v0.1.1 cut | 475 | none |
| Idle gaps over 20 minutes, removed from active time | 64, 27 and 42 | 58 |
| Sprint closed and retro | in the first session | in a second, planned session |
| Session files | 2; the first ended by a mistake | 2; the second was the planned close |

## 4. Metrics side by side

"n/c" means not computed. Rule 5 applies to M13.

| Metric | TOGAF | Agile | Baseline |
|---|---|---|---|
| M1 decisions, total | 42 | 24 | 66 |
| M1 by kind | ADR 3, approve 14, CI 2, cut 3, promote 4, sign-off 16 | ADR 3, approve 9, CI 1, cut 2, promote 2, sign-off 7 | approvals 31, sign-offs 35 |
| M1 items delivered | 6 of 10 | 6 of 6 | 13 |
| M1 decisions per item delivered | 7.0 | 4.0 | n/c |
| M2 where taken | monitor 39, unknown 3 | monitor 23, unknown 1 | |
| M3 who asked | conversation 1, monitor 36, person 5 | monitor 21, person 3 | |
| M3 asked in conversation, guide says monitor | 1 | 0 | |
| M4 duplicate verdicts | 0 | 0 | |
| M5 person messages | 81 | 44 | 98 |
| M5 by class | app 4, delivery 25, mechanics 44, recovery 8 | app 0, delivery 10, mechanics 31, recovery 3 | |
| M6 questions asked in conversation | 75 | 35 | |
| M6 answered with a recommended option | 48 (64%) | 23 (66%) | |
| M7 refusals | unusable (see notes) | unusable | |
| M8 session files | 2 | 2 | 4 |
| M8 restarts forced | 1 (left by mistake) | 0 | 3 |
| M9 wall time to the first cut (min) | 437 | 150 | |
| M9 active time to the first cut (min) | 304 | 93 | |
| M9 active time to the last release (min) | 342 (through v0.1.1) | 93 | |
| M10 time to something to look at | n/c (no R notes) | n/c | |
| M11 decision wait (min) | 124.6 | 12.2 | |
| M11 building time (min) | 814.2 | 407.2 | |
| M11 wait at least building | no | no | |
| M12 confusion events | 10 (2 C notes, 8 recovery messages) | 3 (0 C notes, 3 recovery messages) | |
| M13 truth mismatches, after rule 5 | 2: sev1 1, sev2 1 | 1: sev2 1 | |
| M14 moves past a gate with a reason | 0 | 2 | |
| M15 tokens: input / output | 1,048 / 354,091 | 758 / 188,535 | |
| M15 tokens: cache creation / read | 639,116 / 136,071,742 | 416,472 / 68,697,867 | |
| M16 CI runs; failures before the first green tag | 4; 1 | 2; 0 | |
| M17 pushes outside the run's repositories | 0 | 0 | |
| M17 push commands seen in transcripts | 12 (the person's, echoed) | 0 | |

Notes.

- M5 classes were judged once by Claude with the rubric and are kept as raw data.
- M7 is unusable. The matcher looks for the word "refused" in the first 400 characters of a kanbanr command's output. Normal output contains that word: the scope revoke message says the agent's next call "is refused", and test names contain it. The script's counts are mostly false, so no number is reported. Fixing the matcher is a small change to the spike's script.
- M8: the script counts transcript files. The agile second file was the planned close step, so it is not a forced restart.
- M9 uses the release record's cut time in place of the tag note, and removes any gap over 20 minutes with no entry.
- M12 includes 2 notes reconstructed from what the person typed to Claude (listed in the analysis folder). A third reconstructed note was a session exit, which is not a confusion event.
- M13 after rule 5. Derived as-is it is 3 (TOGAF) and 1 (agile). Real doctor findings remain in both runs (section 7).
- M1 per item divides all decision rows by items delivered. TOGAF's rows include approvals for items that never started.
- Blank stage times (rule 4): the data shows 4 TOGAF items with blank build and merge times: FEAT-005, FEAT-006, FEAT-008 and FEAT-009. They stayed in Vision. The person's rule said 5, before the count was checked. They are shown, not excluded. FEAT-004 has a long first interval (128 minutes) but is not blank.
- M11: build-to-merge times overlap when items are built in parallel, so building time is an upper bound.

## 5. Decisions

| | TOGAF | Agile |
|---|---|---|
| Decisions | 42 | 24 |
| Taken on the monitor | 39 (93%) | 23 (96%) |
| Place unknown | 3: 2 CI results, 1 promote | 1: the CI result |
| Asked by pointing to the monitor | 36 | 21 |
| Asked in conversation | 1 (promote of the patch v0.1.1, on its creation) | 0 |
| Found by the person, nobody asked | 5: 3 ADRs, 2 approvals | 3: 3 ADRs |

CI results carry no origin, so the board cannot show where they were taken. Every other kind has one.

Five longest waits (minutes).

| TOGAF | Wait | Agile | Wait |
|---|---|---|---|
| FEAT-010 sign-off | 17.4 | FEAT-001 sign-off | 2.8 |
| FEAT-009 approve | 16.6 | v0.1.0 promote | 1.3 |
| FEAT-008 approve | 16.5 | v0.1.0 cut | 1.0 |
| FEAT-003 approve | 15.9 | v0.1.0 cut | 1.0 |
| FEAT-004 approve | 15.9 | CI result | 0.8 |

Questions in conversation. In TOGAF the person typed the guide's fixed answers during the setup plan, so Claude's own questioning was barely tested there. In agile, Claude asked its own design questions. The counts (75 and 35) are not like for like.

## 6. Findings

Severity follows the Design's table. "Both" means seen in both runs at the same step.

| # | Finding | Sev | Seen in | Evidence | Item |
|---|---|---|---|---|---|
| F1 | The board said v0.1.0 was shipped while its release workflow had failed. The v0.1.1 patch followed. | 1 | TOGAF; the mechanism is every process (the cut does not wait for the workflow) | Truth mismatch for the workflow; CI runs: failure on the v0.1.0 tag, success on v0.1.1 | New item proposed (P1) |
| F2 | A sign-off form of four texts the person cannot fill; a disabled button with no reason; "nothing to sign off". In agile the person asked four times to be spared forms. | 2 | Both | 4 recovery messages in TOGAF, 3 in agile | [DEF-039](/p/kanbanr/feature/DEF-039), [FTR-034](/p/kanbanr/feature/FTR-034) |
| F3 | Manual test results could only be recorded from the terminal; the Review page was empty while items waited. | 2 | TOGAF | 2 recovery messages | [DEF-040](/p/kanbanr/feature/DEF-040) |
| F4 | Work moved past Vision before its sprint started. | 2 | TOGAF | Sprint dated 16 Nov; item built 11 Nov | [DEF-041](/p/kanbanr/feature/DEF-041) |
| F5 | Setup left the git model off; the agile chore path skips Review. | 2 | Agile | First merge into the line | [DEF-042](/p/kanbanr/feature/DEF-042) |
| F6 | CI checks that need a push blocked Promote to main. FEAT-005 shipped on an override with three checks never run. The override never came to the person for ratification. | 2 (the person may rate it 1) | Agile | M14: 2 moves past a gate; FEAT-005 | [DEF-043](/p/kanbanr/feature/DEF-043) |
| F7 | Candidate wrote an empty changelog section. | 2 | Agile | A fix item was needed | [DEF-044](/p/kanbanr/feature/DEF-044) |
| F8 | The person was handed `kanbanr git forward` to run. | 2 | Agile | One handed command | [DEF-045](/p/kanbanr/feature/DEF-045) |
| F9 | doctor warned about the board's own gates/ folder. | 3 (false flag, dropped) | Both | doctor output | [DEF-038](/p/kanbanr/feature/DEF-038) |
| F10 | No style question before building a screen; unclear push, CI and promote order; a Cut button whose missing CI result the person could not find. | 2 | TOGAF | 2 style messages; 1 recovery message on the CI log | [DOC-008](/p/kanbanr/feature/DOC-008); setup questions in [FTR-033](/p/kanbanr/feature/FTR-033) |
| F11 | One-job pipeline, from the guide's "Start small. One job" rule. | 3 | Both | CI shape in both runs | [DOC-008](/p/kanbanr/feature/DOC-008) |
| F12 | Claude cleared the text-to-check flags by editing docs, and once another item's spec, so the flag went away without a check. | 2 | Agile | Docs-folded sign-offs in the agile run | New item proposed (P2); related to [DEF-039](/p/kanbanr/feature/DEF-039) |
| F13 | CI result records carry no origin. | 3, but 3 in one run | Both | 3 rows in TOGAF, 1 in agile | New item proposed (P3); close to [FTR-034](/p/kanbanr/feature/FTR-034) |
| F14 | The leftovers check at sprint close asked the person about 12 merged branches instead of cleaning up, and left two questions outside a dialog. doctor still lists 6 merged branches to delete and 6 subagent worktree branches that name no item. | 3 | Agile | Close session; doctor output | No item: one occurrence. Recommendation R5 |
| F15 | A promote of the patch release was asked in conversation, not on the monitor. | 2 by the table | TOGAF | One decision row | No item: a patch starts as a candidate on creation, so this is probably by design. Recommendation R6 |
| F16 | A question about repository permissions for Actions left the person unsure what to answer. | 3 | TOGAF | One C note | No item: one occurrence; fold into [DOC-008](/p/kanbanr/feature/DOC-008) as an example |

Not defects (by the Design): Claude's app choices, bugs in the shop's code or CI, the remote server's limits, the scratch setup, and anything the script made the person do.

Attribution. Seen in both runs at the same step: F2, F9, F11, F13. These are every-process findings, fixed in kanbanr or in both guides. Seen in one run: F3, F4, F10, F15 and F16 (TOGAF); F5 to F8, F12 and F14 (agile). F1 was seen in TOGAF only, but its mechanism is general.

## 7. What the board claimed against what was true

| Check | TOGAF | Agile |
|---|---|---|
| Checks run | 19 | 11 |
| Release shipped state against the tag | OK, both releases | OK |
| Release workflow against "shipped" | MISMATCH for v0.1.0 (failure); OK for v0.1.1 | OK |
| CI result against the tag commit | OK | OK |
| Item stages against merges and cuts | OK; 4 items in Vision, as true | OK; 6 in Released |
| Sprint | SP-001 closed (OK); the SP-002 flag is dropped (false: it is the next sprint) | SP-001 closed (OK) |
| doctor | 1 real finding left after dropping gates/: the workflow was edited after the saved process was applied | 12 real findings after dropping gates/: 6 merged branches to delete, 6 subagent worktree branches naming no item |
| B notes | 0 | 0 |

The sev1 mismatch is F1. The script rates a doctor mismatch sev2 in both runs. The agile doctor findings are cleanup debris, not untrue claims, and may deserve sev3.

## 8. Recommendation

The rule, in order.

**Step 1, gate.** Both runs reached the cut. TOGAF has a sev1 mismatch (F1), so it is ineligible. The cause is a finding, not proof that TOGAF is unfit: the cut does not wait for the release workflow, so any process could hit it. Agile has no sev1 and is eligible.

**Step 2, compare.** Only one run is eligible. For information:

| Measure | TOGAF | Agile | Agile lower by |
|---|---|---|---|
| Decisions per item delivered | 7.0 | 4.0 | 43% |
| Confusion events | 10 | 3 | 70% (TOGAF's count is not under 10, so the percentage test applies) |
| Active time to the last release (min) | 342 | 93 | 73% |

**Step 3, recommend.** Agile is better on all three measures and worse on none, by well over 20%. But the rule strictly needs two eligible runs, and there is one. Two readings:

- Reading A: agile is the default, because TOGAF failed step 1 and agile is the only eligible process.
- Reading B: the rule gives no recommendation, and agile's lead is information only. The guides index stays as it is.

**The maintainer took reading A on 13 Nov 2026: agile is the default.** TOGAF stays available. [DOC-009](/p/kanbanr/feature/DOC-009) changes the guides and the setup interview.

**Step 4, G-7 check.** Decision wait is below building time in both runs (TOGAF 124.6 of 814.2 minutes, agile 12.2 of 407.2). G-7's measure is met. The five longest waits are in section 5.

**Step 5, order effect.** TOGAF ran first, so agile gained practice. Treat the active-time gap (73%) as unproven. The scopes also differ: TOGAF delivered 6 of 10 items, agile 6 of 6. The decision and confusion gaps are large enough to stand without the time gap.

## 9. What remains before 1.0

Existing items that cover findings: [DEF-038](/p/kanbanr/feature/DEF-038), [DEF-039](/p/kanbanr/feature/DEF-039), [DEF-040](/p/kanbanr/feature/DEF-040), [DEF-041](/p/kanbanr/feature/DEF-041), [DEF-042](/p/kanbanr/feature/DEF-042), [DEF-043](/p/kanbanr/feature/DEF-043), [DEF-044](/p/kanbanr/feature/DEF-044), [DEF-045](/p/kanbanr/feature/DEF-045), [DOC-008](/p/kanbanr/feature/DOC-008), [FTR-033](/p/kanbanr/feature/FTR-033), [FTR-034](/p/kanbanr/feature/FTR-034).

New items proposed, and what became of them (filed 13 Nov 2026 with the maintainer's agreement):

- **P1, filed as [DEF-049](/p/kanbanr/feature/DEF-049). DEF: "Shipped" waits for the release workflow's result, or says "tagged".** On TOGAF's first release the board said shipped while the tag's workflow failed. A release should not read as shipped until the workflow result is recorded, or the board should say it is tagged and waiting. Evidence: the workflow mismatch for v0.1.0.
- **P2, filed as [DEF-050](/p/kanbanr/feature/DEF-050). DEF: A text flagged for checking is cleared by a check, not by an edit.** In agile, Claude edited docs and another item's spec to clear flags. The sign-off then rests on text changed to pass. The check should record what was compared, and an edit to another item's spec should be refused or shown. Evidence: the docs-folded sign-offs in the agile run. Related to DEF-039.
- **P3, done in [FTR-034](/p/kanbanr/feature/FTR-034) (gate results record their origin). DEF: CI gate records carry an origin.** Approvals, sign-offs and ADRs carry one; CI results do not, so where they were taken is unknown in 4 rows across the runs. Evidence: 3 TOGAF rows and 1 agile row.
- **P4, filed as [DOC-009](/p/kanbanr/feature/DOC-009). DOC: the default-process change.** The guides index names agile as the default.

Recommendations:

- **R5, filed as [DEF-051](/p/kanbanr/feature/DEF-051).** The sprint-close leftovers check should clean up merged branches after one confirmation, not ask about each, and every question should go through a dialog. Subagent worktree branches should be cleaned when the agent ends.
- **R6, in [DOC-009](/p/kanbanr/feature/DOC-009).** Say in the guides that a patch release starts as a candidate on creation, with its confirmation in conversation.
- **R7.** Fix the M7 matcher in the spike's script (spike-only).
- **R8, filed as [SPK-004](/p/kanbanr/feature/SPK-004), with v0.6.0's open manual checks.** Repeat TOGAF setup once with Claude asking its own questions, as FTR-033 will, before relying on TOGAF's question count.

## 10. Limits

- One person, one small app, one model. No variance is measured.
- Learning effect: TOGAF ran first, agile second, same person. Agile benefits from practice.
- In TOGAF the person typed the guide's fixed answers during the setup plan, so Claude's own questioning was barely tested there. In agile, Claude asked its own design questions.
- The one-job pipeline in both runs came from the guide's "Start small. One job" rule. [DOC-008](/p/kanbanr/feature/DOC-008) fixes it. The CI shapes are therefore the same and say nothing about process.
- Notes were typed into Claude, not the notes terminal, so they are reconstructed: 3 for TOGAF, 0 for agile. M12 relies on the reconstruction plus judged recovery messages. M10 cannot be computed.
- M7 is unusable. M9 uses the cut time in place of the tag note.
- The person's global rules and hooks shaped both runs. Checksums recorded at setup (sha256):
  - rules file: 3222660ccbdcf890beba11ff66292b7411494928944b7c9aadd859a45dc419ca
  - its companion file: 9fe007d9d7ca790f35b48bd12099e1b3a1dae05caf296dba3ddbe2621ddb02dc
  - CI practices file: 05837d843daf28254ecd110657b82c993a021c1201410f9aaf5abc963ae1ab82
  - settings: 0f3a8a789cdac10dc4ff685b219d4dc5afb7cb3b2b38449087929b19f8c6895a
  - The person's own settings gained a model line after the TOGAF run. The walkthrough copy stayed as TOGAF used it, so both runs share it.
- Each run used a hosted CI. TOGAF's failed release workflow is part of its result.
- Classes were judged by Claude once and kept as data.
- TOGAF delivered 6 of 10 items, agile 6 of 6. The scopes differ.

## 11. Raw data

Kept privately in the scratch folder of each run, described here and not linked. Each run has a manifest of its capture (transcripts, board copy, bundles of both repositories, CI runs, doctor output, truth output, remote refs and tags). Both manifests verified clean on 12 Nov 2026.

| File | sha256 |
|---|---|
| Skill tree (scratch configuration) | a474a737ff605ff7ad9941ab4a9159fbb97ac8ed148b7bf315defde2484a1a71 |
| TOGAF manifest | cff8691031273e9faa53c08a5cf28e545481007f0e9f9bdc3d407901a6f723e7 |
| Agile manifest | eff81c84a982845d552cb4c6804c5dcc41f7f4e3b64367377a8f263174e33c2c |
| TOGAF judged classes | f18e692867d4af62cb7003793a4f4f0bc6c8aa66c7b9659133d33b700bb60bc2 |
| Agile judged classes | 9f3630ace915f83f04d422cc06d61041cd723a92382b64946f772721e27bd0ce |
| TOGAF reconstructed notes | 0ea39aa7b5c43a3d814019626dc1f226caf2f8f14344b1a63f175559900032ad |
| Derived decisions table (with classes and notes) | 8a38b85190837eb6e45796ef1fec66780744456322994daaa7a96f51afaaee5a |
| Derived metrics (with classes and notes) | a549432c9a6acb9d3e75ff5a065aba5100d0ff7ed93c96686d2aeeebd5a1d814 |

The classes and reconstructed notes are not in the manifests: they were written after the capture. A reader with access can rerun the derivation and compare these sums.
