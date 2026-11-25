# v0.8.0 manual test cases

Purpose: one place to run, tick and judge the 24 manual (judgement) checks that are still open for v0.8.0, each with its prerequisites, test data, steps, expected result and a Pass or Fail box.

## How to use

1. Work top to bottom. Start with the Shared setups, then take the cases marked "now" in the Ready column. The others say what they wait on.
2. Tick each step as you do it. Read the Expected result, then answer the one judgement question in it.
3. Tick Pass or Fail in the Checklist table below, then record the same verdict on the Review page: http://127.0.0.1:8080/p/kanbanr/review, group "Manual checks", button Passed or Failed, with a short note. A Failed note should say which "Fail if" sign you saw.
4. Never record a verdict for a case you did not run. A case marked "waits on" stays open until its wait is over.

Build under test: the installed `kanbanr` (`kanbanr --version`). Monitor of this board: http://127.0.0.1:8080/p/kanbanr . Two-board monitor: http://127.0.0.1:8091/ . The light and dark theme toggle is in the top bar.

## Checklist

| # | Item | Requirement | What you judge (one line) | Ready | Pass | Fail |
|---|---|---|---|---|---|---|
| MT-1 | [DEF-075](/p/kanbanr/feature/DEF-075) | R-4 | The skill tells the agent to ask before the move and where the answer goes | now | [ ] | [ ] |
| MT-2 | [DEF-082](/p/kanbanr/feature/DEF-082) | R-7 | The corrected colours and sizes still read as intended in both themes | now | [ ] | [ ] |
| MT-3 | [DEF-106](/p/kanbanr/feature/DEF-106) | R-11 | Review opens cold with the groups at once, counts after, never blank | now | [ ] | [ ] |
| MT-4 | [DEF-113](/p/kanbanr/feature/DEF-113) | R-2 | Manual checks: purpose and first judgement plain, retired reads as not passed | now | [ ] | [ ] |
| MT-5 | [FTR-004](/p/kanbanr/feature/FTR-004) | R-3 | The doc banner says which version you read and how to return | now | [ ] | [ ] |
| MT-6 | [FTR-005](/p/kanbanr/feature/FTR-005) | R-10 | The Catalog page reads as a list to document; setup asks facts once | now (scratch + agent session) | [ ] | [ ] |
| MT-7 | [FTR-006](/p/kanbanr/feature/FTR-006) | R-10 | The acceptance card says what accepting commits you to; first build waits then proceeds | now (scratch) | [ ] | [ ] |
| MT-8 | [FTR-030](/p/kanbanr/feature/FTR-030) | R-11 | You can host a read-only monitor by following the page alone | waits on your own cluster and ingress | [ ] | [ ] |
| MT-9 | [FTR-033](/p/kanbanr/feature/FTR-033) | R-1 | Setup asks the open areas once; the plan shows where each answer goes | now (scratch + agent session) | [ ] | [ ] |
| MT-10 | [FTR-035](/p/kanbanr/feature/FTR-035) | R-2 | Conversation mode: the question is clear and the approval shows with no monitor click | now (scratch + agent session) | [ ] | [ ] |
| MT-11 | [FTR-038](/p/kanbanr/feature/FTR-038) | R-3 | A backlog clears with no item read twice; three approved with one confirmation | now (scratch) | [ ] | [ ] |
| MT-12 | [FTR-040](/p/kanbanr/feature/FTR-040) | R-9 | On the two-board home page you can tell each project's board and its recency | now | [ ] | [ ] |
| MT-13 | [FTR-041](/p/kanbanr/feature/FTR-041) | R-6 | A release's accordion shows next step, stage and items without wrapping | now | [ ] | [ ] |
| MT-14 | [FTR-043](/p/kanbanr/feature/FTR-043) | R-8 | The Plan page's Current tab shows what is happening now at a glance | now | [ ] | [ ] |
| MT-15 | [FTR-046](/p/kanbanr/feature/FTR-046) | R-8 | The gallery reads as one system in both themes | now | [ ] | [ ] |
| MT-16 | [FTR-047](/p/kanbanr/feature/FTR-047) | R-5 | Six areas where expected; at 390 px one menu control, nothing scrolls sideways | now | [ ] | [ ] |
| MT-17 | [FTR-048](/p/kanbanr/feature/FTR-048) | R-11 | The Overview reads cold; every tile opens the list it counts | now | [ ] | [ ] |
| MT-18 | [FTR-049](/p/kanbanr/feature/FTR-049) | R-8 | A planning decision reads pending, then landed; a declined one gives its reason | now (scratch + agent session) | [ ] | [ ] |
| MT-19 | [FTR-055](/p/kanbanr/feature/FTR-055) | R-2 | Two batched ratifications read as one batch, asked first, ratified together | now (scratch) | [ ] | [ ] |
| MT-20 | [FTR-076](/p/kanbanr/feature/FTR-076) | R-12 | The Charter page reads as encouragement, not as a form | now | [ ] | [ ] |
| MT-21 | [FTR-078](/p/kanbanr/feature/FTR-078) | R-21 | From the Board's lanes and cards alone you can say where the work stands | now | [ ] | [ ] |
| MT-22 | [MNT-001](/p/kanbanr/feature/MNT-001) | R-9 | The renames and the pre-method decision recorded on the board are right | waits on MNT-001 T6 and T7 (the board pass after the release gate) | [ ] | [ ] |
| MT-23 | [MNT-012](/p/kanbanr/feature/MNT-012) | R-6 | Nothing left on either board should not be public | waits on the privacy pass, MNT-012 T5 to T7 | [ ] | [ ] |
| MT-24 | [MNT-019](/p/kanbanr/feature/MNT-019) | R-6 | kanbanr reads as a tool for any agent, in natural sentences | now | [ ] | [ ] |

Ready now: 21 of 24. Waiting: MT-8, MT-22, MT-23.

## Shared setups

### Setup S: a scratch board for the cases that record decisions (MT-7, MT-11, MT-18, MT-19)

Those cases write decisions, so never run them on the kanbanr board. Run this once in a terminal. It builds a throwaway board in a temp folder, outside any repository, and never touches this board.

```
S=/tmp/kanbanr-manual-scratch
rm -rf $S && mkdir -p $S && cd $S
export KANBANR_DATA_DIR=$S/board KANBANR_PROJECT=scratch
kanbanr init scratch --data-dir $S/board --author "Manual Tester" --email tester@example.invalid --no-hooks
kanbanr milestone add --name "Scratch" --code MS-001
printf 'purpose: "A scratch board for manual checks"\ngoals:\n  - statement: "Exercise the Review page"\n' > charter.yaml
kanbanr charter set --file charter.yaml
for i in 1 2 3 4 5 6 7 8; do
  kanbanr feature add --title "Scratch item $i" --milestone MS-001 --code FTR-00$i --spec "# Scratch item $i"
  printf 'statement: "Scratch capability %s for a tester so that the Review page has something to decide"\ngoals: [G-1]\nrequirements:\n  - kind: functional\n    text: "WHEN the tester opens scratch %s, THE SYSTEM SHALL show it"\n    tests:\n      - name: "scratch_%s"\n        kind: unit\n        state: planned\n' $i $i $i > d$i.yaml
  kanbanr feature define FTR-00$i --file d$i.yaml
done
for i in 7 8; do kanbanr start FTR-00$i --override "scratch: built before approval" --no-branch; done
kanbanr prepare ratify FTR-007 --reason "Scratch reason one" --source "scratch note" --batch ratify-two
kanbanr prepare ratify FTR-008 --reason "Scratch reason two" --source "scratch note" --batch ratify-two
kanbanr config cadence --releases on
kanbanr release add v0.1.0; kanbanr release add v0.2.0
kanbanr release plan v0.1.0 FTR-001 FTR-002
```

Then serve it with writes on, in a second terminal (leave it running):

```
kanbanr serve --data-dir /tmp/kanbanr-manual-scratch/board --project scratch --allow-writes --bind 127.0.0.1:8093
```

The scratch monitor is http://127.0.0.1:8093/p/scratch . Expect on its Review page: 6 items waiting for Approve (FTR-001 to FTR-006), 2 for Ratify (FTR-007, FTR-008, in batch ratify-two). The message from `prepare` that names localhost:8080 is a known slip (DEF-116); use port 8093. Clean up at the end: stop the server, then `rm -rf /tmp/kanbanr-manual-scratch`.

### Setup A: a scratch project for an agent session (MT-6, MT-9, MT-10, MT-18)

```
mkdir -p /tmp/kanbanr-manual-agent/app && cd /tmp/kanbanr-manual-agent/app
git init -q && printf '[package]\nname = "app"\nversion = "0.1.0"\nedition = "2021"\n' > Cargo.toml
mkdir src && printf 'fn main() {}\n' > src/main.rs
git add -A && git -c user.name=t -c user.email=t@example.invalid commit -qm init
```

Open an agent session in that folder with the kanbanr skill installed (`kanbanr skill --help` shows how). Use a board of its own with `--data-dir /tmp/kanbanr-manual-agent/board` when the agent or you run `kanbanr`, so nothing reaches this board. Clean up: `rm -rf /tmp/kanbanr-manual-agent`.

## Cases

### MT-1 · DEF-075 R-4 · The skill asks before the move

**What you judge:** manual: read the skill's docs_updated row and the definition template; a reader knows to ask before the move and where the answer goes

**Prerequisites:** the skill text of the installed build; no monitor needed.

**Test data:** the skill's `docs_updated` row and the chore paragraph; the definition template printed by the CLI.

**Steps:**
1. [ ] Run `kanbanr skill --help` and note the command that prints or installs the skill; print the skill text.
2. [ ] Find the table row whose first cell is `docs_updated` and read it to its end.
3. [ ] Find the paragraph about a chore that ends "the 'declares no docs' warning stops".
4. [ ] Run `kanbanr feature define DEF-075 --template` and find the line `affects_no_docs:` and its comment.

**Expected result:** the row says the item's docs are never a question, except that when the item names no doc and `kanbanr check` would warn 'declares no docs', the agent asks the person before the move whether it changes no doc. It says that if the person confirms, the reason is recorded as `affects_no_docs` in the definition (`kanbanr feature define <CODE>`). The template line reads `affects_no_docs: ""   # only if the person confirms it changes no doc: their reason`. Judge: could a reader who knew nothing else say when to ask and where the answer is written?

**Fail if:** the row does not say to ask before the move; it does not name `affects_no_docs` as the place; the template line is missing or its comment does not say the person confirms.

**Record:** Review page, group "Manual checks", DEF-075 R-4: Passed or Failed, with a note.

### MT-2 · DEF-082 R-7 · Corrected colours and sizes in both themes

**What you judge:** manual: the corrected colours and sizes still read as intended in both themes

**Prerequisites:** installed build; http://127.0.0.1:8080/p/kanbanr ; a desktop window about 1280 px wide.

**Test data:** these pages: Overview, Board (`/p/kanbanr/board`), Review (`/p/kanbanr/review`), Plan (`/p/kanbanr/plan`), the item page `/p/kanbanr/feature/DEF-082`, and a doc page (`/p/kanbanr/docs`).

**Steps:**
1. [ ] Set the theme to light with the toggle in the top bar.
2. [ ] Open each page in the list above; on each, look at body text, the small grey text, pills and chips, tile labels, and links.
3. [ ] Press Tab once on each page and look for the focus ring on the first control.
4. [ ] Switch to dark with the toggle and repeat steps 2 and 3.

**Expected result:** every text is readable without leaning in, none is tiny, grey text is still clearly grey and still legible, status colours (done, warn, todo) are still told apart from each other, the accent still reads as the accent and not as a dull grey, and the focus ring is plain on the first control. Judge: do the colours and sizes still look as designed, in both themes, not just compliant?

**Fail if:** a status colour now looks like another one; text looks washed out or heavy; any text looks smaller than its neighbours of the same rank; a theme looks unfinished next to the other.

**Record:** Review page, group "Manual checks", DEF-082 R-7: Passed or Failed, with the page and theme in the note.

### MT-3 · DEF-106 R-11 · Review opens cold, groups at once

**What you judge:** manual: the person opens the Review page cold and judges that the decision groups appear at once and the counts fill in afterwards, without the page going blank

**Prerequisites:** installed build; http://127.0.0.1:8080/p/kanbanr ; a browser with no cached page for it (use a private window).

**Test data:** this board's Review page, `/p/kanbanr/review`.

**Steps:**
1. [ ] Open a new private window and go straight to http://127.0.0.1:8080/p/kanbanr/review .
2. [ ] Watch from the moment it opens: do the group tabs draw immediately?
3. [ ] Look for the working line under the heading: "Counting what is waiting…", with seconds after the first second.
4. [ ] Wait for the counts to appear on the tabs and for empty groups to drop out.
5. [ ] Click the "Manual checks" tab and look for "Reading this group…" until its rows draw.

**Expected result:** the tabs are drawn at once, each with its count pending; the line "Counting what is waiting…" shows while the counts are read, then "Updating the counts…" on later reads; the counts fill in within a few seconds; the page is never blank or a bare spinner. Judge: did you always know it was still working, and did you ever stare at an empty page?

**Fail if:** the page is blank for more than a second; the tabs only appear with their counts; there is no sign that it is still working; the counts take much longer than a few seconds.

**Record:** Review page, group "Manual checks", DEF-106 R-11: Passed or Failed, with the seconds you waited.

### MT-4 · DEF-113 R-2 · Manual checks: purpose and sections

**What you judge:** manual: the person opens Manual checks on the kanbanr board, reads the line on top and the sections, retires the checks left on shipped releases with one reason, and judges that the group's purpose and what to judge first are plain, and that nothing retired reads as passed

**Prerequisites:** installed build; http://127.0.0.1:8080/p/kanbanr/review ; the monitor allows writes (a write-enabled monitor shows a Retire button; a read-only one shows the command). Retiring records real reasons on the real board, so do step 5 only for checks you truly mean to retire.

**Test data:** this board's Manual checks group. The releases being cut: v0.8.0. Shipped releases with unjudged checks, if any, appear under "Shipped without a judgement".

**Steps:**
1. [ ] Open the Review page and click the "Manual checks" tab.
2. [ ] Read the line on top of the group: does it say what a manual check is?
3. [ ] Check the order: the release being cut first and open, then the collapsed sections "Shipped without a judgement", "Later releases", "Not planned", then "Not due yet (N)" last. An empty section is not drawn.
4. [ ] Open each collapsed section and read that it names its items and checks.
5. [ ] In "Shipped without a judgement", tick the checks you want to retire, press "Retire N", read the question that names them, type one reason, and confirm. If the section is not drawn, there is nothing to retire: note that and continue.
6. [ ] After a retirement, look for the retired checks: they must be gone from the group. Open one's item page and look at its test.

**Expected result:** the line on top explains the purpose in one sentence; v0.8.0's checks come first and are the only section open; the other sections are collapsed and named by where each item stands; "Retire N" asks first and needs a reason; retired checks leave the list and on the item show state "retired" with the reason, who and when, and the test's own state unchanged (not green). Judge: is the group's purpose plain, is it clear what to judge first, and does nothing retired look passed?

**Fail if:** no line explains the group; the open section is not the release being cut; retire works without a reason or without asking; a retired check appears green, or still waits in the list.

**Record:** Review page, group "Manual checks", DEF-113 R-2: Passed or Failed, with a note.

### MT-5 · FTR-004 R-3 · The banner at an earlier position

**What you judge:** manual: the person opens a doc page at an earlier position and judges that the banner's wording tells them, without explanation, which version they are reading and how to return to the current one

**Prerequisites:** installed build; http://127.0.0.1:8080/p/kanbanr .

**Test data:** the repository doc `docs/src/using/the-monitor.md`, which exists at main, v0.5.0, v0.6.0 and v0.7.0. A board doc for contrast: `/p/kanbanr/docs/file/design/overview.md`.

**Steps:**
1. [ ] Open http://127.0.0.1:8080/p/kanbanr/repo/docs/src/using/the-monitor.md (main).
2. [ ] Read the banner above the text; note the position it names.
3. [ ] In the header, use the select labelled "Read at" and choose the entry for v0.6.0.
4. [ ] Read the banner again. Find your way back to the current version without help.
5. [ ] Open the board doc http://127.0.0.1:8080/p/kanbanr/docs/file/design/overview.md and read its banner.
6. [ ] In the "Read at" select choose an entry that is greyed out (for example SP-006) and read what it says.

**Expected result:** the banner is one line in the form `<path> · at <label> · from git (<how it resolved>)`, for example `at v0.6.0 · tag v0.6.0 @ 9fe1d20 · from git (...)`; on main it names main and its commit. The board doc's banner says `board doc · one record, the same at every position`. The select lists main, the working tree, sprints and releases; an unavailable one says why. Judge: without being told, do you know which version you are reading, and how to get back to the current one?

**Fail if:** you cannot tell the version from the banner; you could not find how to return (the select, choosing main) without guessing; the board doc's banner suggests it changes with position; a missing doc gives no hint.

**Record:** Review page, group "Manual checks", FTR-004 R-3: Passed or Failed. If the wording is the problem, say so in the note.

### MT-6 · FTR-005 R-10 · Catalog page and setup facts

**What you judge:** manual: the Catalog page reads as the list of what this project must document, not as a form to fill, and the person judges that setup asks the project facts once and that the plan drafts a source for each applying row, with the gaps first on the Catalog page

**Prerequisites:** installed build; Setup A (scratch project and an agent session); this board has no catalog, so the Catalog page is read on a scratch board.

**Test data:** the scratch project `/tmp/kanbanr-manual-agent/app` with its own board in `/tmp/kanbanr-manual-agent/board`.

**Steps:**
1. [ ] In the agent session at `/tmp/kanbanr-manual-agent/app`, say: "start using kanbanr for this project, board in /tmp/kanbanr-manual-agent/board". The agent runs the setup interview in plan mode.
2. [ ] Count the times it asks for the project's languages, runtimes, where it runs, its parts and its data. Each should be asked once.
3. [ ] In the plan it shows, find the lines for the catalog: the facts recorded, `kanbanr catalog init`, and a drafted source for each applying row. Do not approve the plan if it is missing them.
4. [ ] Approve the plan so the agent sets up the board.
5. [ ] In another terminal run `kanbanr serve --data-dir /tmp/kanbanr-manual-agent/board --project app --bind 127.0.0.1:8094` and open http://127.0.0.1:8094/p/app/catalog .
6. [ ] Read the page from the top: the gaps, then the rows by level.

**Expected result:** setup asked each fact once, and showed in its plan where each answer lands; the plan names a source for each applying row. The Catalog page opens with the cells no row answers (the gaps), then the rows by level (system, component, item), each with its applicability, source and protections, each source a link to its doc or generator. Judge: does it read as the list of what this project must document, and not as a form to fill?

**Fail if:** a project fact is asked twice; the plan does not show where answers go or drafts no source for applying rows; the gaps are not first; the page reads as empty fields to type into.

**Record:** Review page, group "Manual checks", FTR-005 R-10: Passed or Failed, with a note. Stop the 8094 server and remove `/tmp/kanbanr-manual-agent` afterwards.

### MT-7 · FTR-006 R-10 · The acceptance card and the first build

**What you judge:** manual: the Review page's acceptance card tells the person what accepting the system baseline commits them to, and the person judges that a new project's first build waits until that acceptance and then proceeds

**Prerequisites:** Setup S done and the scratch monitor serving on port 8093.

**Test data:** the scratch board. Prepare its baseline in a terminal (same exports as Setup S):

```
cd /tmp/kanbanr-manual-scratch && export KANBANR_DATA_DIR=$PWD/board KANBANR_PROJECT=scratch
kanbanr facts set --languages rust --runtimes native --production developer-machine --parts cli --data files
kanbanr catalog init && kanbanr catalog baseline init
for f in context behaviour components data configuration security; do kanbanr doc add architecture/$f.md --content "# $f
Scratch text for $f."; done
kanbanr start FTR-001 --no-branch
```

**Steps:**
1. [ ] Run the block above. The last command must be refused, and its message must include "the system baseline is not accepted".
2. [ ] Run `kanbanr prepare system-baseline --source "scratch note" --note "Accept the scratch baseline"`.
3. [ ] Open http://127.0.0.1:8093/p/scratch/review?group=system-baseline and read the card.
4. [ ] Press "Accept", read the question "Accept the system baseline as shown?", and confirm.
5. [ ] Run `kanbanr start FTR-001 --no-branch` again and read the message.

**Expected result:** the card reads "System baseline, N rows, M pinned; accepting says the system design is agreed before the first build: it pins each system row's source as shown, and the build stage waits until it is accepted", then one line per row (for example `context: pinned`, `code-structure: not pinned (kept by its own tool)`), a Note field and the "Accept" button. Before acceptance the first build is refused naming the baseline; after, the message no longer names the baseline (other gates, such as approval, may still name themselves). Judge: does the card tell you what you commit to, and did the build wait for it and then go on?

**Fail if:** the card does not say the build waits; its rows are unclear; the build is not refused before acceptance; the refusal still names the baseline after you accepted.

**Record:** Review page of the kanbanr board, group "Manual checks", FTR-006 R-10: Passed or Failed, with a note. Do not accept anything on the kanbanr board itself.

### MT-8 · FTR-030 R-11 · Hosting a read-only monitor

**What you judge:** manual: the person follows "Hosting a read-only monitor" for their site on their own cluster and reads its boards through their ingress

**Prerequisites:** waits on your own Kubernetes cluster, an ingress, and a board remote the cluster can read. Not runnable here.

**Test data:** the page `docs/guide/using/hosting.md` (in the book: Using, Hosting a read-only monitor); its sections: What the module creates, Variables, Outputs, Ordinary settings and secrets, Keeping state and credentials safe, Several boards on one site, How fresh a board is, Authentication and limits at the ingress, The NetworkPolicy, Resources, Running it locally with compose, Troubleshooting, Before you publish.

**Steps:**
1. [ ] Read the page once from the top without acting.
2. [ ] Follow "What the module creates" and "Variables" for your cluster; set every required variable from the page alone.
3. [ ] Apply the module; keep a list of every point where you had to look elsewhere.
4. [ ] Follow "Keeping state and credentials safe" and "Authentication and limits at the ingress" for your ingress.
5. [ ] Open the site through your ingress and read each board; push a change to a board's remote and time how long it takes to show (the page names the pull interval plus 15 seconds).
6. [ ] Work through "Before you publish".

**Expected result:** the boards read through your ingress with no step missing from the page; every module and compose setting is explained; how fresh a board is, where state and the credential live, and how to add authentication at the ingress are all stated. Judge: could you host a site from this page alone?

**Fail if:** you had to guess a setting; a variable or output is undocumented; a board does not show, or shows late with no explanation on the page; the credential's safety is unclear.

**Record:** when you have run it, Review page, group "Manual checks", FTR-030 R-11: Passed or Failed, with the gaps you found in the note.

### MT-9 · FTR-033 R-1 · Setup asks open areas once

**What you judge:** manual: a walkthrough's setup asks the open setup areas once and its plan shows where each answer is recorded

**Prerequisites:** installed build; Setup A (scratch project and an agent session).

**Test data:** the scratch project `/tmp/kanbanr-manual-agent/app` (a Rust command-line project). The built-in packs listed by `kanbanr profile list`: core, observability, pipeline, devsecops, web, api, data, containers, kubernetes, infra.

**Steps:**
1. [ ] In the agent session at the scratch project, say: "start using kanbanr for this project, board in /tmp/kanbanr-manual-agent/board". Stay in the interview.
2. [ ] Before answering, in a terminal run `kanbanr profile ask --json --data-dir /tmp/kanbanr-manual-agent/board --project app` after the board exists (or read the agent's list of questions) and note the open areas.
3. [ ] Answer the dialogs. Each has at most four questions, the detected option (or else the recommended one) first, and a decide-later option.
4. [ ] Read the plan the agent shows before it acts: every answer, and where it will be recorded.
5. [ ] Count how often each area was asked.

**Expected result:** each open area the packs list and the folder does not already answer is asked once, in dialogs of at most four, with the detected or recommended option first and "decide later" offered; the plan lists every answer and the place it will be recorded (for example the baseline entry, the facts record, the config). Areas the folder already answers (such as the language from Cargo.toml) are not asked. Judge: were you asked each thing once, and does the plan show where each answer goes?

**Fail if:** an area is asked twice; a detectable fact is asked anyway; a dialog has more than four questions or no decide-later option; the plan omits where an answer is recorded.

**Record:** Review page, group "Manual checks", FTR-033 R-1: Passed or Failed, with a note. Remove `/tmp/kanbanr-manual-agent` afterwards.

### MT-10 · FTR-035 R-2 · Conversation mode approval

**What you judge:** manual: in a scratch project in conversation mode, the person approves an item in Claude's question and judges that the question was clear and that the approval shows on the item with no monitor click

**Prerequisites:** installed build; Setup A, finished with a working scratch board (`/tmp/kanbanr-manual-agent/board`) and the agent's hooks registered for that project (the agent's setup does this).

**Test data:** one scratch item with a definition, made like this (in the scratch project, with `KANBANR_DATA_DIR=/tmp/kanbanr-manual-agent/board KANBANR_PROJECT=app`):

```
kanbanr milestone add --name Scratch --code MS-001
kanbanr feature add --title "Scratch item" --milestone MS-001 --code FTR-001 --spec "# Scratch"
```

then ask the agent to draft its definition (statement, a goal, one requirement).

**Steps:**
1. [ ] Set the mode yourself in a terminal: `kanbanr decisions mode conversation --reason "manual check"` (with the same variables).
2. [ ] In the agent session say: "approve FTR-001".
3. [ ] Read the question the agent asks you (it comes from `kanbanr decisions question approve FTR-001`). Choose the approving option.
4. [ ] Do not open the monitor. Ask the agent to show the item: `kanbanr feature show FTR-001`.
5. [ ] Open http://127.0.0.1:8094/p/app/feature/FTR-001 if you have the scratch monitor up (as in MT-6) and look at the approval line.

**Expected result:** the question is a plain choice that names the item, the verdict and what you are agreeing to, with an approving and a declining option; after you choose, the item shows "Approved" with you as the person, and the question and your answer are kept with the record; you clicked nothing on the monitor. Judge: was the question clear, and did the approval appear on the item without a monitor click?

**Fail if:** the question is unclear about what is approved; approval needs a monitor click; the item shows approved by the agent with no trace of your answer; approving works when you chose the declining option.

**Record:** Review page, group "Manual checks", FTR-035 R-2: Passed or Failed, with a note. Switch the scratch board back with `kanbanr decisions mode monitor` or remove the folder.

### MT-11 · FTR-038 R-3 · Clear a backlog by group

**What you judge:** manual: the grouped Review page lets the person clear a backlog of one decision without reading any item twice, and the person judges that it opens on the largest group, that a row opens to its evidence, and that three items are approved with one confirmation

**Prerequisites:** Setup S done; scratch monitor on http://127.0.0.1:8093/p/scratch/review .

**Test data:** the scratch board: 6 items in the Approve group (FTR-001 to FTR-006) and 2 in Ratify.

**Steps:**
1. [ ] Open http://127.0.0.1:8093/p/scratch/review cold. Note which tab is open.
2. [ ] Click a row, for example FTR-001, and read the evidence it opens to.
3. [ ] Tick FTR-001, FTR-002 and FTR-003. Look at the group header: it stays visible and the button reads "Approve".
4. [ ] Press "Approve". Read the question: it must name the three selected items.
5. [ ] Press the confirming "Approve" button in the question.
6. [ ] Read the answer for each item, then run `kanbanr decisions show` in the scratch terminal and look at FTR-001 to FTR-003.

**Expected result:** the page opens on the Approve group (the largest, 6 against 2); a row opens to its evidence in place; the first press asks first, naming FTR-001, FTR-002 and FTR-003; the second press records three approvals at once, each answered "recorded" (or why not); the three leave the group, three remain; `decisions show` no longer lists the three. Judge: could you clear a group of one decision without reading any item twice, in one confirmation?

**Fail if:** it opens on a smaller group; a row does not open to its evidence; approval happens on the first press; three approvals need three confirmations; an item's outcome is not reported.

**Record:** Review page of the kanbanr board, group "Manual checks", FTR-038 R-3: Passed or Failed, with a note.

### MT-12 · FTR-040 R-9 · Two-board home page

**What you judge:** manual: the person judges whether, on a two-board site's home page, they can tell without help which board each project comes from and how recent each board is

**Prerequisites:** installed build; the two-board monitor http://127.0.0.1:8091/ running (kanbanr board and katalogr board).

**Test data:** the home page of the two-board monitor.

**Steps:**
1. [ ] Open http://127.0.0.1:8091/ in a fresh window.
2. [ ] Without clicking, say for each project which board it comes from.
3. [ ] Read each board's line "last changed ...".
4. [ ] Look for the Portfolio link under each board's heading and click it once; confirm it opens the portfolio for that board.
5. [ ] Open http://127.0.0.1:8080/ (one board, no grouping) and check that it is not grouped under a board heading.
6. [ ] Check the page in both themes.

**Expected result:** projects sit in groups, each under a level-2 heading with the board's name and a line "last changed <date and time>"; a board whose history cannot be read says "history can't be read: <why>". The one-board monitor shows no board heading. Judge: without help, can you tell which board each project comes from and how recent each board is?

**Fail if:** two projects with the same look cannot be attributed to a board; a board has no recency line; the heading is a link or styled like a project; the page looks different in a way that needs a new colour or size.

**Record:** Review page, group "Manual checks", FTR-040 R-9: Passed or Failed, with a note.

### MT-13 · FTR-041 R-6 · A release's accordion at a glance

**What you judge:** manual: a release's accordion reads at a glance: its next step, its stage and its items without wrapping

**Prerequisites:** installed build; http://127.0.0.1:8080/p/kanbanr/releases ; a desktop window about 1280 px wide.

**Test data:** v0.8.0 (77 items, in flight) and v0.9.0 (73 items, planned); the shipped v0.7.0 (28 items).

**Steps:**
1. [ ] Open http://127.0.0.1:8080/p/kanbanr/releases .
2. [ ] Without opening anything, read each release's row: version, stage stepper, next step.
3. [ ] Open v0.8.0 and read its items table.
4. [ ] Check that no row's text wraps onto a second line, in the row or in the table.
5. [ ] Narrow the window to about 1000 px and look again.
6. [ ] Check both themes.

**Expected result:** each release's row shows its version, its stage stepper (done, current, to do) and its next step on one line; opening it shows a full-width table of its items, each on one line, with code, title, state and evidence readable without scrolling sideways. Judge: at a glance, do you know each release's next step and stage, and are items read without wrapping?

**Fail if:** the next step or stage is missing or hidden; any row or item wraps; the table needs sideways scrolling; opening a release makes the page jump or go blank.

**Record:** Review page, group "Manual checks", FTR-041 R-6: Passed or Failed, with a note.

### MT-14 · FTR-043 R-8 · The Plan page's Current tab

**What you judge:** manual: the person judges whether the Plan page's Current tab shows what is happening now at a glance

**Prerequisites:** installed build; http://127.0.0.1:8080/p/kanbanr/plan ; a desktop window about 1280 px wide.

**Test data:** this board's Plan page. Tabs: Current, Planned, Past, each with a count.

**Steps:**
1. [ ] Open http://127.0.0.1:8080/p/kanbanr/plan?tab=current .
2. [ ] Look for the four-week window with today's line, the running sprint's row with its burndown, and the rows for releases in flight or due.
3. [ ] Without clicking, say what is happening now: which sprint, which release, how far on.
4. [ ] Open one row and read its items.
5. [ ] Compare with the Planned and Past tabs; check both themes.

**Expected result:** the Current tab shows the running sprint with its burndown and the releases in flight on a window centred on today with a visible today line; opening a row lists its items within the dates. Judge: at a glance, does the tab tell you what is happening now?

**Fail if:** you cannot find today; the running sprint or release in flight is missing or buried; the burndown cannot be read; the tab looks the same as Planned.

**Record:** Review page, group "Manual checks", FTR-043 R-8: Passed or Failed, with a note.

### MT-15 · FTR-046 R-8 · The component gallery

**What you judge:** manual: the gallery reads as one system in light and dark, and each component is clear at a glance

**Prerequisites:** installed build; http://127.0.0.1:8080/ui (unlinked: type the address).

**Test data:** the gallery's two sections "Light theme" and "Dark theme", each with: Tabs, Accordion rows, Table, Stat tiles, Progress bar, Severity pills, Matrix, Timeline, Growth chart, Stage stepper, States, Copy, Type scale, Spacing, Colours.

**Steps:**
1. [ ] Open http://127.0.0.1:8080/ui .
2. [ ] Scroll the "Light theme" section from Tabs to Colours, looking at each component.
3. [ ] Scroll the "Dark theme" section the same way.
4. [ ] Compare the same component across the two: does each have the same shape and weight?
5. [ ] For each component, say in a breath what it is for and what its states mean.

**Expected result:** all 15 components appear in both themes, built from fixture data; they share one visual language (the same radius, spacing, type scale and accent), each component is distinct and its purpose clear, and the Colours section shows the roles in both themes. Judge: does the gallery read as one system, and is each component clear at a glance?

**Fail if:** a component is missing in one theme; a component looks like it belongs to another system; two components are hard to tell apart; any text or state is unclear.

**Record:** Review page, group "Manual checks", FTR-046 R-8: Passed or Failed, with a note.

### MT-16 · FTR-047 R-5 · Six areas and the narrow menu

**What you judge:** manual: the six areas and their pages are where the person expects to find them, and at 390 px wide in a browser's device toolbar the person judges that the nav areas fold behind one ≡ menu control, the Needs-you badge and the theme toggle stay outside it, and nothing scrolls sideways

**Prerequisites:** installed build; http://127.0.0.1:8080/p/kanbanr ; a browser with a device toolbar (developer tools, device mode).

**Test data:** the areas Overview, Work (Board, Review, Items, Milestones), Plan (Plan, Releases), Evidence, Architecture (Workflow, Baseline and others) and Records (Charter, Docs, Catalog). Evidence and Catalog show only on a board that has them.

**Steps:**
1. [ ] At desktop width, hover or press each area in the top bar (an area with one page is a plain link; one with several is a button with a ▾).
2. [ ] For each page you would look for (for example "where are my decisions", "where are releases", "where is the charter"), say which area you try first, then check.
3. [ ] Open the device toolbar and set the width to 390 px.
4. [ ] Look at the top bar: is there one ≡ control labelled "Menu", the Needs-you badge and the theme toggle beside it?
5. [ ] Press ≡: a full-width panel opens with each area as a heading and all its pages; "All projects" is at its foot.
6. [ ] Press Escape; focus returns to ≡. Scroll each of Overview, Board and Review sideways.

**Expected result:** every destination appears once in the shell; the six areas hold the pages you expected; at 390 px the area links fold behind one ≡ ("Menu"), while the Needs-you badge and the theme toggle stay outside it and visible; no page scrolls sideways. Judge: are the pages where you expect, and is the narrow layout right?

**Fail if:** a page sits in a surprising area; a destination appears twice; the badge or the toggle is inside the menu; any page scrolls sideways at 390 px.

**Record:** Review page, group "Manual checks", FTR-047 R-5: Passed or Failed, with a note.

### MT-17 · FTR-048 R-11 · The Overview read cold

**What you judge:** manual: read cold, the Overview tells the person what needs them and where the work stands, and the person judges that every tile opens the list it counts

**Prerequisites:** installed build; http://127.0.0.1:8080/p/kanbanr ; a private window.

**Test data:** this board's Overview. Sections: Needs you, Now, What the board holds, Goals, Recent decisions and ADRs, Activity. Tiles include items, requirements, requirements proven, red tests, planned tests, items with stale evidence.

**Steps:**
1. [ ] Open http://127.0.0.1:8080/p/kanbanr in a private window and read only the first screen for 30 seconds.
2. [ ] Say aloud what needs you and where the work stands.
3. [ ] Click each tile in Needs you and What the board holds one at a time; after each, check that the list that opens holds the same number the tile showed, then go back.
4. [ ] For the Now section, open the sprint and release lines.
5. [ ] Check both themes.

**Expected result:** the first screen answers "what needs me" in Needs you and "where does the work stand" in Now and What the board holds; every tile is a link, and the list it opens holds as many rows as the tile counts. Judge: does it read cold, and does every tile open the list it counts?

**Fail if:** you cannot say what needs you after 30 seconds; a tile does not open anything; a tile opens a list with a different count; a section is empty without saying why.

**Record:** Review page, group "Manual checks", FTR-048 R-11: Passed or Failed, with the tile that failed, if any.

### MT-18 · FTR-049 R-8 · Planning decisions: pending, landed, declined

**What you judge:** manual: planning from the pages is convincing enough to recommend kanbanr to others, and the person judges that a planning decision made on the Plan page reads as pending, then as landed once Claude carries it out, and that a declined one gives its reason

**Prerequisites:** Setup S (with releases v0.1.0 and v0.2.0, FTR-001 and FTR-002 planned into v0.1.0) and the scratch monitor on port 8093; an agent session opened in `/tmp/kanbanr-manual-scratch` with the kanbanr skill and `KANBANR_DATA_DIR=/tmp/kanbanr-manual-scratch/board KANBANR_PROJECT=scratch` set.

**Test data:** FTR-001 and FTR-002 in v0.1.0; v0.2.0 as the target.

**Steps:**
1. [ ] Open http://127.0.0.1:8093/p/scratch/releases , open v0.1.0, tick "Select FTR-001", choose "v0.2.0" in the "Plan into" select, press "Move to v0.2.0" and confirm the question "Move FTR-001 to v0.2.0?".
2. [ ] Read how FTR-001 shows now: "pending: the agent carries it out at its next turn".
3. [ ] Repeat for FTR-002, but this time do not carry it out yet.
4. [ ] In the agent session say: "read the pending planning decisions and carry out the first, decline the second with a reason".
5. [ ] Reload the page. FTR-001 should show as moved into v0.2.0; FTR-002 should show "declined: <reason>", with a button for the nearest valid move if the agent named one.
6. [ ] In a terminal run `kanbanr planning list` and compare.

**Expected result:** the decision reads as pending from the moment you confirm it and changes no plan; after the agent carries it out with `--decision` the item shows in v0.2.0 and the decision no longer reads as pending; a declined decision gives its reason on the item's row (also on a read-only monitor). The agent never records a decision itself. Judge: is planning from the pages convincing enough to recommend, and do pending, landed and declined read clearly?

**Fail if:** a decision changes the plan before the agent acts; you cannot tell pending from landed; a declined decision gives no reason; the agent records a decision itself.

**Record:** Review page of the kanbanr board, group "Manual checks", FTR-049 R-8: Passed or Failed, with a note.

### MT-19 · FTR-055 R-2 · Two ratifications in one batch

**What you judge:** manual: the person judges that two ratifications prepared with --batch read as one batch on the Review page, that the page asks first, and that its one confirmation ratifies both

**Prerequisites:** Setup S done (FTR-007 and FTR-008 were prepared with `--batch ratify-two`); scratch monitor on http://127.0.0.1:8093/p/scratch/review .

**Test data:** the scratch board's Ratify group: FTR-007 ("Scratch reason one") and FTR-008 ("Scratch reason two"), both in the batch ratify-two.

**Steps:**
1. [ ] Open http://127.0.0.1:8093/p/scratch/review and click the "Ratify" tab (2 rows).
2. [ ] Open each row and look at how it reads: the prepared reason ("Scratch reason one", "Scratch reason two") and the batch name ratify-two on both.
3. [ ] Tick both rows (FTR-007 and FTR-008) and press "Ratify" in the group header. Read the question.
4. [ ] Read what the question names (both items), then press the confirming "Ratify" button once.
5. [ ] Run `kanbanr decisions show` in the scratch terminal.

**Expected result:** the two items read as one batch (named ratify-two) holding both reasons; the first press asks, naming both items; one confirmation ratifies both; FTR-007 and FTR-008 no longer list "ratify the work done under a bypass". Judge: do the two read as one batch, did the page ask first, and did one confirmation ratify both?

**Fail if:** the two appear as unrelated cards; the batch acts on the first press; only one item is ratified; the second needs its own confirmation.

**Record:** Review page of the kanbanr board, group "Manual checks", FTR-055 R-2: Passed or Failed, with a note.

### MT-20 · FTR-076 R-12 · The Charter page as encouragement

**What you judge:** manual: the person opens the Charter page when they want to see the project moving forward, and it reads as encouragement, not as a form

**Prerequisites:** installed build; http://127.0.0.1:8080/p/kanbanr/charter .

**Test data:** this board's Charter. Sections: Purpose, Goals, The way travelled (with Progress per goal), Lessons, Recent wins, What the project will not do.

**Steps:**
1. [ ] Open http://127.0.0.1:8080/p/kanbanr/charter on a day you want to see the project moving.
2. [ ] Read from the top without clicking.
3. [ ] Look at "The way travelled" and "Progress per goal": can you see each goal moving?
4. [ ] Read "Recent wins" and "Lessons".
5. [ ] Check both themes.

**Expected result:** the page opens on the purpose, shows each goal with the way travelled toward it (a chart or bar, not a field), and lists recent wins; it is compact and visual. Judge: do you feel the project moving forward, and does it read as encouragement and not as a form?

**Fail if:** the page reads as a list of fields to fill; progress toward goals is hard to see; recent wins are missing or buried; it feels like a report of what is lacking.

**Record:** Review page, group "Manual checks", FTR-076 R-12: Passed or Failed, with a note.

### MT-21 · FTR-078 R-21 · The Board cold

**What you judge:** manual: the person opens the Board cold and judges, from the lanes and cards alone, whether they can say where the work stands

**Prerequisites:** installed build; http://127.0.0.1:8080/p/kanbanr/board ; a private window.

**Test data:** this board: lanes Planned, In Progress and Completed (and the filter box "Filter items", and the sort "Closest to next stage").

**Steps:**
1. [ ] Open http://127.0.0.1:8080/p/kanbanr/board in a private window.
2. [ ] For one minute read only the lanes and the cards. Do not use the filter or open any item.
3. [ ] Say aloud: where the work stands, what needs you, and what to look at next.
4. [ ] Then use the sort selector once and see whether the order helps.
5. [ ] Check both themes.

**Expected result:** the lane titles explain themselves; each card shows its code, title, kind, progress and what is next, so you can say how much is planned, under way and done, what needs you, and where to look. Judge: from the lanes and cards alone, can you say where the work stands?

**Fail if:** a lane title is unclear; the cards look the same and give no sense of progress; you cannot tell what needs you; you had to open items to answer.

**Record:** Review page, group "Manual checks", FTR-078 R-21: Passed or Failed, with a note.

### MT-22 · MNT-001 R-9 · The renames and the pre-method decision

**What you judge:** manual: the person judges the renames and the pre-method decision recorded on the kanbanr board

**Prerequisites:** waits on MNT-001 T6 and T7, the board pass that runs after the release gate and after FTR-039's judgement pass. Until then there is nothing to read. Ask the agent to say when it is done.

**Test data:** the MNT-001 spec ([MNT-001](/p/kanbanr/feature/MNT-001)): the renames of vanished greens and the decision on pre-method items recorded in the spec; `kanbanr tests` output on this board.

**Steps:**
1. [ ] Run `kanbanr tests` on this board and note any vanished or misattributed result (there must be none).
2. [ ] Open MNT-001's page and read the list of renames (old test name to new name).
3. [ ] For each rename, check that the new name is the same test (same requirement, same behaviour).
4. [ ] For each requirement returned to planned with a defect, open the defect and check the loss of proof is real.
5. [ ] Read the decision on pre-method items in the spec: is it what you would choose?

**Expected result:** every rename points to the same test under its current name; every green names the revision it ran at; every requirement that lost its proof is back at planned with a defect; the pre-method decision is recorded and stated plainly. Judge: are the renames right and is the pre-method decision the one you want?

**Fail if:** a rename points to a different test; a green is unreconciled; a proof loss has no defect; the pre-method decision is missing or unclear.

**Record:** Review page, group "Manual checks", MNT-001 R-9: Passed or Failed, once it is ready.

### MT-23 · MNT-012 R-6 · The privacy pass

**What you judge:** manual: the person reads the privacy pass's hit list and summary and judges that nothing left on either board should not be public

**Prerequisites:** waits on the privacy pass (MNT-012 T5 to T7): the scan has run and the agent fixed each hit at HEAD. The hit list is `hits.tsv` and the summary is `summary.md`, kept outside both boards in the output folder the agent names.

**Test data:** the two boards (kanbanr's and katalogr's); `summary.md` (counts per board, category and place; no matched text) and `hits.tsv` (board, head or history, place, category, pattern, text).

**Steps:**
1. [ ] Ask the agent for the output folder and open `summary.md`. Read each board's HEAD and the counts.
2. [ ] Open `hits.tsv` and filter for rows at HEAD. Each must be one you decided to let stand.
3. [ ] Read the history-only rows; each must be reported and you must accept it.
4. [ ] Pick five rows at random and look at the place in the board.
5. [ ] Check the identity count in the summary.

**Expected result:** no hit remains at either board's HEAD unless you let it stand; every history hit is reported; the summary names no matched text. Judge: is there anything left on either board that should not be public?

**Fail if:** a row at HEAD that you did not let stand; a history hit not reported; the summary quotes a matched text; a category you care about is missing from the scan.

**Record:** Review page, group "Manual checks", MNT-012 R-6: Passed or Failed, once it is ready.

### MT-24 · MNT-019 R-6 · Agent-neutral wording

**What you judge:** manual: the person reads the README's top, the hosted book's Introduction and Working with your agent, kanbanr --help, and the monitor's Overview, Needs you and Review pages under a delegation, and judges that kanbanr reads as a tool for any agent, that each sentence reads naturally rather than as a word swapped, and that Claude Code appears only as the adapter you install today

**Prerequisites:** installed build; the sprint tip's docs at `/home/dev/Documents/Phiaura/Code/kanbanr/.claude/worktrees/line/` (README.md, docs/guide/introduction.md, docs/guide/using/with-claude.md), or the hosted book once published; this board's monitor, which runs under delegations.

**Test data:** the README's top; the book's "Introduction" and "Working with your agent"; the output of `kanbanr --help`; the monitor's Overview, "Needs you" and the Review page (`/p/kanbanr`, `/p/kanbanr/review`).

**Steps:**
1. [ ] Read the README's first screen.
2. [ ] Read the Introduction, then "Working with your agent", from the book.
3. [ ] Run `kanbanr --help` and read the command descriptions.
4. [ ] Open the monitor's Overview and read the "Needs you" section.
5. [ ] Open the Review page and read the groups and cards that refer to delegations ("Delegations", "Delegated decisions").
6. [ ] Search each for "Claude": note each place it still occurs.

**Expected result:** kanbanr reads as a tool for whatever agent you use; sentences sound natural, not like a find-and-replace ("your agent", not "Claude" with a word swapped); the vendor name appears only where it describes the Claude Code adapter you install today (for example `kanbanr skill`, `kanbanr hooks`). Judge: any agent, natural sentences, the vendor only as the adapter?

**Fail if:** a sentence reads oddly because a word was swapped; the vendor name appears as if kanbanr were only for it; a page still assumes one agent; the adapter's description is missing.

**Record:** Review page, group "Manual checks", MNT-019 R-6: Passed or Failed, with the sentences that read oddly.
