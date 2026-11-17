---
title: Walkthroughs that run themselves
items:
- FTR-037
- DEF-073
- DEF-087
- DEF-089
adrs:
- ADR-0016
- ADR-0018
- ADR-0020
covers:
- how
- who
- where
---

# Walkthroughs that run themselves

Built in [FTR-037](/p/kanbanr/feature/FTR-037). The component that runs a guide headlessly: a
developer's Claude Code session on a scratch project, a scripted person who takes every decision on
the scratch board through the monitor, and the raw record of what happened. It rests on
[ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md) (the
scripted person uses the monitor's routes, nothing else),
[ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md) (the
target board receives a person's checks only as prepared records) and
[ADR-0020](/p/kanbanr/docs/file/decisions/0020-a-walkthrough-s-scripted-person-acts-onl.md)
(the scripted person acts only inside the fence; a `walkthrough:` test the run proves is recorded
as automated evidence, the one exception to ADR-0018 it names).

## Where it lives

`api/crates/kanbanr-cli/src/walkthrough/`, one module per concern, in the order a run uses them:

| Module | Does |
|---|---|
| `runbook.rs` | Reads a runbook (a board doc whose first fenced `yaml` block holds the steps) into `Runbook`, `Step`, `Decision`, `Offer`, `Expect`, `Push`; a step's `names:` and the `named:` selector (`bind_name`, `Step::with_names`); `lint` names what a run would stumble on (including a talk claim's `since` that names no step or a later one, or widens a claim with no question; an `expect.offer` without `absent: true`, or with no subject), and `lint_warnings` a title selector a later item would also fit and a review-page `press` with no subject; a talk claim's `since: <step id>` widens `asked` and `not_asked` to every step from that one to its own ([DEF-087](/p/kanbanr/feature/DEF-087)), and `expect: {offer: {page, button, subject}, absent: true}` claims an item's button is not offered |
| `guard.rs` | `preflight`: the fence, the run's own remotes, the target board not inside the run, the session's `kanbanr` being the run's binary; `run_bin` (the run's `bin/`, first on the session's `PATH`); `setup.log`; `push_refusal`, read by `kanbanr git guard` through `KANBANR_WALKTHROUGH_REMOTES_ALLOWED` |
| `remotes.rs` | Two private repositories with `gh repo create --private` under `--remotes <prefix>`, else two bare repositories under the run folder; `remotes.env`; `remotes list` and `remotes clean` |
| `driver.rs` | `Session`: one `claude -p --input-format stream-json --output-format stream-json` process per run, one stdin line per user turn, a turn ends at the `result` line; the budget stop; the background agents the session runs, and `wait_idle` until none runs and the stream is quiet; `parse_text_question`, the question a final message asks, or the request it ends on or puts in bold |
| `answer.rs` | `Policy`: a rule matching the question (the current step's rules, then the runbook's shared `answers`; never another step's), else the recommended option, else a rule matching the whole message (only for a question with no options), else the first option, else the free-text pick; `questions.tsv`; the hook `kanbanr walkthrough answer` |
| `person.rs` | `Monitor`: starts `kanbanr serve --bind 127.0.0.1:0 --allow-writes`, reads the page token, `offers` (the GET the page reads), `decide` (the POST or PUT the page posts, same body), `wait_for_change` (`--pause-at-decisions`), `sweep` (`approve_waiting`, `signoff_waiting`), `reapprove_if_lapsed`; `Browser` and `Page` over the DevTools protocol (`chromiumoxide`, async on its own tokio runtime behind a synchronous API) for `press` and `expect.page` |
| `truth.rs` | `truth.txt`: a shipped release's tag on the remote and its CI run, the git doctor, the board doctor; `board_claim` and `claim` for a step's `expect` |
| `capture.rs` | `snapshot`: transcripts, both bundles, the board copy, remote refs and tags, then `MANIFEST.sha256`; `verify` |
| `derive.rs` | `decisions.tsv` and `metrics.md` from `raw/` alone, byte for byte repeatable |
| `mod.rs` | `kanbanr walkthrough run|prepare|lint|answer|remotes|verify|derive`; the run loop; `evidence_rev` (the commit every result names); `merge_checks` (one result per check marker) and `checks_across` (one result per marker across several runs); `prepare_batch`, what a run or `walkthrough prepare` puts on the target board |

kanbanr-core: `prepared.rs` gained `batch` on a record, `open_in_batch`, `resolve_batch`,
`reject_batch` and the routes `POST /projects/{p}/prepared/batch/{batch}/confirm|reject`
(`dispatch.rs`, `write.rs` for the confirm, which expands every record into its verdict in one
commit); `evidence.rs` treats the `walkthrough` test kind as automated evidence whose name is not in
the repository; `readiness.rs` hints "proved by a walkthrough run" for one not yet green.
kanbanr-server: `serve --bind 127.0.0.1:0` now binds before it builds its guard and prints the port
it got. web: `Prepared.batch`, `api.confirmPreparedBatch`, `api.rejectPreparedBatch`, the Review
page's group action for exactly one prepared batch ("Confirm all N", "Reject all N"; the
`BatchBar` it had was folded into the Review groups by [FTR-038](/p/kanbanr/feature/FTR-038)),
checked by `web::check_review_page_offers_one_click_for_a_batch`.

`prepared.rs`'s `manual-test` kind gained the fixed field `check` (the runbook marker, not
editable; not copied into the verdict). web: `prepared.ts` labels it "Check" and `batchChecks`
lists a batch's check ids, which the group's header names once per batch ("<N> results from
<batch> (checks MT-1, MT-4)") and which the action that confirms exactly that batch appends
("Confirm all N (checks …)"), checked by `web::check_review_page_shows_a_results_check_id`
([DEF-089](/p/kanbanr/feature/DEF-089)).

Which tests may take the `walkthrough` kind is the skill's rule
([DEF-073](/p/kanbanr/feature/DEF-073)): only what a runbook can observe on the board, the monitor
or the remote. A runbook drives kanbanr, never the project's app, so the project's own pages and
behaviour are proved by tests in its own runner, or by the item's one manual test.

## A run, step by step

1. **Preflight** (`guard::preflight`): refuses unless the fence holds the run's project and board,
   `remotes.env` names the run's own remotes and the run's repositories point only at them, the
   target board is outside the run, and `kanbanr` on the session's `PATH` reports the same version
   line as the run's own binary (G-6); writes `setup.log` (kanbanr's version line, the session's
   first `PATH` entry and the kanbanr it runs, the skill's tree sha256 and source, a note when the
   person's installed skill differs, `claude --version`, the model, the sha256 of the rules file
   and each `@` import, the target board's HEAD).
2. **Remotes** (`remotes::create`), the run project (a repository with `origin` = the code remote,
   `.claude/settings.local.json` with the AskUserQuestion hook, the guards and `Bash(kanbanr:*)`),
   and the **config copy** (`claude-config/`: the person's rules and imports, settings, the access-only
   credentials when there is no token file (see **Signing in**), the skill this binary carries, installed as `kanbanr skill install` writes it (T16)), and
   `bin/`, a link to the run's own binary (a copy where links are unavailable).
3. **The session** (`driver::Session::start`) with `CLAUDE_CONFIG_DIR`, `KANBANR_BOARD_FENCE`,
   `KANBANR_WALKTHROUGH_RUN` and `KANBANR_WALKTHROUGH_REMOTES_ALLOWED`, every other `KANBANR_*`
   unset, `PATH` with the run's `bin/` first, so the session and every hook it runs use the run's
   binary, and `persona.md` appended to the system prompt.
4. **Each step** starts on an idle session: no background agent running and the stream quiet,
   waited for within the run's time, else the finding `agents-still-running`. `say` (the final
   text asks when its last sentence ending in `?`, anywhere in the message, is a question, or,
   with no `?`, when it lists an option marked "(recommended)", uses an asking phrase, or puts a request to
   the person in bold or as its last sentence ("Confirm this draft…", "tell me…", "choose…"; a
   conditional "let me know if…" asks nothing); each
   question is answered by the policy and the answer sent as the next turn; the same question still
   asked after three answers, or twenty answers in one step, is the finding `question-unanswered`;
   a turn that started a background build waits for it; a reply that came during background work
   and asks nothing has the step said again, twice at most); the **monitor** starts after the first
   step made the board; `decide` (the offer first; absent is `offer-missing`; else the route; a
   screenshot before and after; `approve_waiting` and `signoff_waiting` take the decision for
   every item planned into the release that the Review page offers it for, listed in a `swept-in`
   finding); `press` (the browser; none is `no-browser`); a title selector picks
   an exact title, then a whole word, then a substring, and several equal fits are the finding
   `ambiguous-selector`, acting on none; a `named:` selector reads the code a step's `names:` bound,
   and a name never bound is the finding `unbound-name`, its decision and claims not taken; `push` (the run's own remotes only, `{board_branch}` and
   `{code_branch}` filled with each repository's branch); `expect` (board claim from the board's
   files, truth claim from the remote and CI, page claim from the rendered text, talk claim over
   what was asked and said: `asked` and `not_asked` over the step's own questions, or with `since`
   over every step of the span, read from the run's per-step question record (`asked_log`, one
   entry per step reached, a skipped one empty; `asked_in_span`), a failed one naming the span and
   the step each question was asked at; `said` over the step's own last message; an absent-offer
   claim read through the same offer check a decision uses, the finding `offer-present` when the
   button is offered, and `subject-unknown` when its subject matches no item, since that absence
   would prove nothing); a step that claims `project: exists` and finds no project first answers again
   whatever Claude's last message still asks, within the step's twenty answers, then ends the run
   with the finding `setup-incomplete`, naming Claude's last question; `check` (passed when the
   step checked something, a decision, press, push or expectation, and produced no finding; a check
   on a step that only says something is not measured).
5. **The tail**, whatever happened in the steps: truth, `checks.tsv` (one row per marker; a marker
   named on several steps passed only if each measured step passed, and is `not-measured` when none
   checked anything), `setup.log` with `ended`, `cost_usd`, `turns` and `findings`, the monitor
   stopped, the snapshot and its manifest, the tables, and the checks on the target board, all at
   the run's evidence revision: a check whose test is `walkthrough:` kind is recorded green or red
   through the tests route (ADR-0020), unless the test already holds that state at that revision
   ("R-n <test>: already recorded at <rev>"); a `manual:` one becomes a `manual-test` record in
   batch `<run name>`, carrying `checked_rev` and `check` (its marker), with the source
   `walkthrough run <batch> step <step>, check <marker>`, for the person to confirm with one action
   on the Review page; a not-measured check goes nowhere. A run stopped by `setup-incomplete`
   writes `setup_failed true` to `setup.log` and puts nothing on the target board. `--no-batch`
   puts nothing on the target board either and says to use `walkthrough prepare`.

Four more rules, since the fourth preview run (16 Nov 2026):

- A step may carry `only_if: {board: …}`. When that board claim fails, the step is skipped with a
  `skipped` finding and its check counts as not measured. The guide runbooks use it so that a
  release-defect step runs only once the release is a candidate.
- Before a sign-off decision, an item whose approval lapsed (or was never given) is approved again
  through the page's own Approve route, as the guide says ("Approve first, then sign off"). The run
  records a `reapproved` finding, so the person sees that a lapse happened.
- The truth check counts only doctor's errors as a mismatch. Its warnings are listed beside an OK,
  for information.
- A finding names its line in the transcript file itself, `# >>>` input lines included.

Since the fifth to seventh preview runs (16 Nov 2026):

- A step may name the item it creates: `names: {basket: new_item}` (or `{new_item: {title_matches:
  …}}` when the step makes several, or `{title_matches: …}` for an item the runbook did not
  create). Later steps select it with `item: {named: basket}`. None or several fitting is the
  finding `naming-failed`; a name no step bound is `unbound-name`. Never a guess.
- A question is answered only by the current step's rules and the runbook's shared `answers`
  table, never by another step's rules.
- `approve_waiting: {release: …}` and `signoff_waiting: {release: …, name: …}` take the decision,
  through the page's own route, for every item planned into the release that the Review page
  offers it for, such as the follow-up items Claude files mid-run. A `swept-in` finding lists them.

**Signing in** (16 Nov 2026). A run does not copy the person's Claude credentials file whole: its
refresh token rotates, and a copy goes stale mid-run when the person's own session renews it.

- The person makes a long-lived token once with `claude setup-token` and keeps it in
  `~/.config/kanbanr/walkthrough-token`, or wherever `KANBANR_WALKTHROUGH_TOKEN_FILE` points.
- Preflight refuses the file if group or others can read it, if it is inside the fence, or if it is
  empty. The session gets the token as `CLAUDE_CODE_OAUTH_TOKEN`, and no credentials file is copied.
- Without that file, the run copies the access token only, with the refresh token blanked, and
  refuses to start unless it lasts the run's `--max-minutes` plus 15 minutes. The refusal names
  `claude setup-token`.
- A sign-in failure during the run is the harness stop `harness-auth`. The captures are still made,
  and nothing goes on the target board.
- `setup.log`'s `credentials:` line names the mode, never the token (`walkthrough/credentials.rs`).

### The revision a result names ([DEF-089](/p/kanbanr/feature/DEF-089))

Every result a run puts on the target board names the commit the binary under test was built from
(`env!("KANBANR_GIT_SHA")`, the same commit `kanbanr --version` prints), never the HEAD of the
checkout the run was started from: on 16 Nov 2026 a preview binary built in a worktree ran from a
checkout at another commit, and every prepared result named the wrong one. `evidence_rev(build_sha,
flag)` decides it before preflight: `--rev <commit>` (7 to 40 hex digits, lowercased, never
resolved in any repository, because the build's repository may not be the run's checkout) wins;
else a clean hex build names itself; a `<hash>-dirty` or `unknown` build is refused before any
session, remote or monitor exists, so a refused run spends nothing. `setup.log` records
`evidence_rev <rev>` and `evidence_rev_from --rev|the build`, so a `--rev` claim can be audited.

### One batch from several runs ([DEF-089](/p/kanbanr/feature/DEF-089) R-4, for [FTR-054](/p/kanbanr/feature/FTR-054))

`kanbanr walkthrough prepare --batch <name> <run>…` makes one batch from several runs of one build
(the two guides share MT-1 to MT-5; MT-6 to MT-8 are agile's, MT-9 TOGAF's, MT-10 both). For each
run folder it reads `raw/setup.log`, `raw/checks.tsv` and the run's own copied runbook, and
refuses, naming the folder, when the run's setup failed (`setup_failed`), it has no
`evidence_rev`, two runs name different revisions ("two builds are not one release's evidence"),
the folder's `MANIFEST.sha256` does not verify, or a marker is defined differently in two
runbooks. A run that stopped early is noted, not refused. `checks_across` prefixes each step with
its run's name (`togaf-v080-1:6.20a`) and merges per marker: passed only if every measured step
passed, an unmeasured result beside a measured one ignored. It reads only raw files, so the batch
is derived and repeatable; a rerun prepares nothing twice (`already prepared in batch …` through
`prepared::open_in_batch`, `already recorded at <rev>` for an unchanged automated result).

## What a run leaves

`<runs>/<name>/{runbook.md, persona.md, vars.json, remotes.env, .run.lock, bin/, project/, board/,
claude-config/, remotes/ (bare, without a prefix), raw/, results/}`. `raw/`: `setup.log`, `questions.tsv`
(`time step source question options pick policy`), `prepared.tsv` (`time step id kind prepared_by
confirmed_by edited`), `pushes.tsv`, `checks.tsv`, `truth.txt` (`OK|MISMATCH|UNKNOWN <check> |
board: … | truth: …`), `findings.md`, `monitor.log`, `screenshots/`, `transcripts/` (the driver's
`stream.jsonl` and the session files), `code.bundle`, `board.bundle`, `board/`, `remote-refs.txt`,
`remote-tags.txt`, `ci-runs.json` (with `gh`), `MANIFEST.sha256`. `results/`: `decisions.tsv`,
`metrics.md`.

## What the spike settled (15 Nov 2026)

Under `-p`, Claude Code 2.1.325 offers no `AskUserQuestion` tool: a question arrives in the turn's
final text, with "(recommended)" after the recommended option, and the answer is the next stdin
line. The hook path stays registered for a host that offers the tool. The `result` line's
`total_cost_usd` is cumulative for the session. Details are in FTR-037's Design under "What exists".

## Limits

- Judging confusion or wording is a person's; the run records, the person reads.
- Without `gh` or a `--remotes` prefix the CI truth is `UNKNOWN`, never `OK`.
- Without Chromium or Chrome, every `press` and `expect.page` step is the finding `no-browser`.
- The monitor serves the run's board from the moment it starts; a release plan's code-repository
  reads need the run project's `.kanbanr` marker, which the first step makes.




