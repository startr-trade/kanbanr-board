---
title: Walkthroughs that run themselves
items:
- FTR-037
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
target board only ever receives prepared records) and
[ADR-0020](/p/kanbanr/docs/file/decisions/0020-a-walkthrough-s-scripted-person-acts-onl.md)
(the scripted person acts only inside the fence).

## Where it lives

`api/crates/kanbanr-cli/src/walkthrough/`, one module per concern, in the order a run uses them:

| Module | Does |
|---|---|
| `runbook.rs` | Reads a runbook (a board doc whose first fenced `yaml` block holds the steps) into `Runbook`, `Step`, `Decision`, `Offer`, `Expect`, `Push`; `lint` names what a run would stumble on |
| `guard.rs` | `preflight`: the fence, the run's own remotes, the target board not inside the run; `setup.log`; `push_refusal`, read by `kanbanr git guard` through `KANBANR_WALKTHROUGH_REMOTES_ALLOWED` |
| `remotes.rs` | Two private repositories with `gh repo create --private` under `--remotes <prefix>`, else two bare repositories under the run folder; `remotes.env`; `remotes list` and `remotes clean` |
| `driver.rs` | `Session`: one `claude -p --input-format stream-json --output-format stream-json` process per run, one stdin line per user turn, a turn ends at the `result` line; the budget stop |
| `answer.rs` | `Policy`: the runbook's rule, else the recommended option, else the first; `questions.tsv`; the hook `kanbanr walkthrough answer` |
| `person.rs` | `Monitor`: starts `kanbanr serve --bind 127.0.0.1:0 --allow-writes`, reads the page token, `offers` (the GET the page reads), `decide` (the POST or PUT the page posts, same body), `wait_for_change` (`--pause-at-decisions`); `Browser` and `Page` over the DevTools protocol (`chromiumoxide`, async on its own tokio runtime behind a synchronous API) for `press` and `expect.page` |
| `truth.rs` | `truth.txt`: a shipped release's tag on the remote and its CI run, the git doctor, the board doctor; `board_claim` and `claim` for a step's `expect` |
| `capture.rs` | `snapshot`: transcripts, both bundles, the board copy, remote refs and tags, then `MANIFEST.sha256`; `verify` |
| `derive.rs` | `decisions.tsv` and `metrics.md` from `raw/` alone, byte for byte repeatable |
| `mod.rs` | `kanbanr walkthrough run|lint|answer|remotes|verify|derive`; the run loop and the batch prepared on the target board |

kanbanr-core: `prepared.rs` gained `batch` on a record, `open_in_batch`, `resolve_batch`,
`reject_batch` and the routes `POST /projects/{p}/prepared/batch/{batch}/confirm|reject`
(`dispatch.rs`, `write.rs` for the confirm, which expands every record into its verdict in one
commit); `evidence.rs` treats the `walkthrough` test kind as automated evidence whose name is not in
the repository; `readiness.rs` hints "proved by a walkthrough run" for one not yet green.
kanbanr-server: `serve --bind 127.0.0.1:0` now binds before it builds its guard and prints the port
it got. web: `Prepared.batch`, `api.confirmPreparedBatch`, `api.rejectPreparedBatch`, the Review
page's `BatchBar` ("Confirm all N", "Reject all N"), checked by `web::check_review_page_offers_one_click_for_a_batch`.

## A run, step by step

1. **Preflight** (`guard::preflight`): refuses unless the fence holds the run's project and board,
   `remotes.env` names the run's own remotes and the run's repositories point only at them, and the
   target board is outside the run; writes `setup.log` (kanbanr's version line, the skill's tree
   sha256, `claude --version`, the model, the sha256 of the rules file and each `@` import, the
   target board's HEAD).
2. **Remotes** (`remotes::create`), the run project (a repository with `origin` = the code remote,
   `.claude/settings.local.json` with the AskUserQuestion hook, the guards and `Bash(kanbanr:*)`),
   and the **config copy** (`claude-config/`: the person's rules and imports, settings, credentials,
   the skill this binary carries, installed as `kanbanr skill install` writes it (T16)).
3. **The session** (`driver::Session::start`) with `CLAUDE_CONFIG_DIR`, `KANBANR_BOARD_FENCE`,
   `KANBANR_WALKTHROUGH_RUN` and `KANBANR_WALKTHROUGH_REMOTES_ALLOWED`, every other `KANBANR_*`
   unset, and `persona.md` appended to the system prompt.
4. **Each step**: `say` (a question in the final text is answered by the policy and sent again, at
   most three times, else the finding `question-unanswered`); the **monitor** starts after the first
   step made the board; `decide` (the offer first; absent is `offer-missing`; else the route; a
   screenshot before and after); `press` (the browser; none is `no-browser`); `push` (the run's own
   remotes only); `expect` (board claim from the board's files, truth claim from the remote and CI,
   page claim from the rendered text, talk claim over what was asked and said); `check` (passed when
   the step produced no finding).
5. **The tail**, whatever happened in the steps: truth, `checks.tsv`, `setup.log` with `ended`,
   `cost_usd`, `turns` and `findings`, the monitor stopped, the snapshot and its manifest, the
   tables, and the batch: every check as a `manual-test` record on the target board, in batch
   `<run name>`, for the person to confirm with one click on the Review page.

## What a run leaves

`<runs>/<name>/{runbook.md, persona.md, vars.json, remotes.env, project/, board/, claude-config/,
remotes/ (bare, without a prefix), raw/, results/}`. `raw/`: `setup.log`, `questions.tsv`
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

