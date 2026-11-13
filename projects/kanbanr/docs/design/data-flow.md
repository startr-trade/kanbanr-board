# Data flow

How a change moves through kanbanr — rendered live from a Mermaid code block:

```mermaid
flowchart LR
  C["Claude (skill)"] --> CLI["kanbanr CLI<br/>(main writer)"]
  CLI -->|commit| D[("data/ git repo<br/>YAML + markdown")]
  D -->|push / pull| R["git remote<br/>(sharing)"]
  D -->|read| S["kanbanr serve<br/>read-only by default"]
  S --> UI["React monitor<br/>+ SSE"]
  UI -.->|"person's decisions<br/>(--allow-writes only)"| S
  S -.->|write via dispatch| D
```

Diagrams can be authored as Mermaid (above) **or** embedded as images (see the Overview), so any
tool that exports PNG/SVG works too.

## How an item reaches its end status

A project that works in releases has two ways an item can end up in its end status (Operations,
Released, Done). Only one of them is the item's own work.

```mermaid
flowchart TD
  T["last task done<br/>or sign-off recorded<br/>or a batch tick"] --> A["auto-advance"]
  A --> H{"planned into a release<br/>that is not Shipped?"}
  H -->|no| E["end status<br/>(through its gate)"]
  H -->|yes| W["stays where it is<br/>the reason is reported"]
  W -.->|waits for| R
  P["release promote<br/>to the cut stage"] --> TG["tag_release<br/>tagged, not shipped"]
  TG --> C["stages after the tag<br/>each confirmed by a person"]
  C --> S["last stage entered"]
  P -->|"no stage after the tag"| S
  S --> R["ship_release<br/>Shipped, notes written"]
  R --> M["items move to the end status<br/>(move_feature_for_cut)"]
```

- **An item is held for the cut** ([DEF-019](/p/kanbanr/feature/DEF-019)) when the project has
  releases on and the item's `release` names a release that exists and is not `Shipped`.
  `Store::auto_advance_on` never moves a held item to an end status, whichever way its last task
  or sign-off arrives. It says why: "all tasks are done, but it stays in Implementation: it is
  planned into v0.6.0, which has not been cut". The hold is in the core and covers every process.
  `graph::waits_for_cut` is the one rule; `readiness::Context.unshipped_releases` is the set it
  reads, filled from the releases file when releases are on. A releases file that cannot be read
  gives an empty set, so the item finishes as it did before.
- **A person's own move** to an end status of a held item (`move`, `finish`, a batch move) is
  refused unless a reason is given. The reason is recorded on the move (`override_reason`) like a
  gate override. The cut is exempt: `ship_release` moves items through
  `Store::move_feature_for_cut`, which passes the same gate but not the hold.
- **The cut is not always the end** ([FTR-026](/p/kanbanr/feature/FTR-026)). Entering the stage
  that holds the `tag` action tags the release (`releases::tag_release` sets `tagged_at` and
  `tag_commit`) and ships nothing. The release stays `Planned`, so its items stay held. Each stage
  after the tag is confirmed by a person, with an optional note, and entering the last stage ships
  the release (`ship_release`): its items move to their end status, its notes are written and its
  state becomes `Shipped`. With no stage after the tag the cut stage is last, so the tag ships at
  once. A move that enters both does both.
- **The tag's result is a board fact.** A person records whether their CI passed on the tagged
  commit (`kanbanr gate record`); kanbanr never reads a CI server. The newest result for the tag
  commit recorded since `tagged_at` decides whether the stage after the tag can be entered. If it
  failed, `release add <V> --patch-of <parent> --from-failed-tag` files a defect, plans it and the tagged release's items
  into a patch release branched from the tag, and marks the tagged release `superseded_by` the
  patch. The tag stays in git.
- **Nothing is rewritten on read.** An item already in its end status stays there, and the cut ships
  it as it always did.

Items: [DEF-019](/p/kanbanr/feature/DEF-019), [FTR-026](/p/kanbanr/feature/FTR-026). The gate
results are described in [Process as configuration](/p/kanbanr/docs/file/design/process-as-configuration.md).

## Who runs the forward merge

A fix made on `release/<V>` is also needed on the line of integration. The forward merge brings it
there ([FEAT-190](/p/kanbanr/feature/FEAT-190)). kanbanr does not do it by itself: every merge
stays one command with its own output. It names the step for Claude, not the person
([DEF-045](/p/kanbanr/feature/DEF-045)).

```mermaid
flowchart LR
  M["move into the integrate stage<br/>of a release item, or a cut"] --> N["forward_next:<br/>one sentence"]
  D["kanbanr git doctor<br/>(drift warning)"] --> N
  N --> C["Claude runs<br/>kanbanr git forward V"]
  C --> L["local merge into the line<br/>nothing pushed"]
```

- `gitmodel::forward_step(version, line)` words it: "next, for Claude: bring release/V into LINE
  with `kanbanr git forward V` - a local merge, nothing is pushed; a conflict stops it with
  nothing changed". The move reply carries it as `forward_next` beside `forward_needed`; the cut
  carries it when it leaves commits the line lacks; the drift warning uses it too.
- Claude forwards right after a fix lands on a release and right after a cut. The person is not
  asked to run it. A conflict stops the forward with nothing changed and is reported to the person.
- A forward is not a verdict, so the monitor's rule is unchanged
  ([ADR 0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md)).

## What Promote to candidate writes on the release branch

The prepare action that makes `release/<V>` ([FEAT-212](/p/kanbanr/feature/FEAT-212)) commits the version,
the dated changelog heading and draft notes on the branch. Since [DEF-044](/p/kanbanr/feature/DEF-044) it
also fills the version's changelog section:

- **What goes in.** An empty `## [N]` section is filled from the items that ship, under fixed
  headings: a defect or bug goes under Fixed, a chore under Changed, the rest under Added. An empty
  `[Unreleased]` heading is kept above it.
- **Nothing to put in.** When nothing ships, the section is not written and the action says why. The
  release's `prepared` check counts an empty section as not prepared.
- **Changed later.** `kanbanr release notes <V> --changelog FILE` (or the `changelog` field of the notes
  route) commits the section together with the notes, in one commit on the release branch, so filling
  or rewording it needs no fix item.
- **On the monitor.** The Releases page shows the section read-only beside the notes, or says there is
  none. Claude rewrites it when asked.

## When the docs-folded sign-off is offered

An item's documents are built before a person is asked to confirm them
([DEF-033](/p/kanbanr/feature/DEF-033)). The answer is computed per request, from the board, the
item's spec and the code repository; nothing is stored.

```mermaid
flowchart LR
  B["board docs in affects_docs<br/>changed since stage entry"] --> H{"all built?"}
  R["repository docs in the Design's<br/>Affects docs, changed on the branch"] --> H
  T["docs tasks complete"] --> H
  H -->|yes| O["Review page and check<br/>offer docs-folded"]
  H -->|no| N["held: signoffs_held names<br/>what is still unbuilt"]
```

The rules are in [Process as configuration](/p/kanbanr/docs/file/design/process-as-configuration.md).

**Texts to check are Claude's** ([DEF-039](/p/kanbanr/feature/DEF-039)). When the drift check flags texts
that name what the item changed, Claude settles each one with a `text-check` prepared record. The
Review entry and `kanbanr check` list only the texts still left, and say Claude settles them; the
sign-off button is offered once none is left, and what Claude settled shows collapsed as "Checked by
Claude (N)". Signing records those settlements in the sign-off's `checked` list.

## How drift between the code and its texts is found

When an item's code changes, the texts that describe it may no longer be right
([FTR-013](/p/kanbanr/feature/FTR-013)). `docdrift.rs` finds them; it reads and never writes.

```mermaid
flowchart LR
  C["commits whose Refs: trailer<br/>names the item"] --> N["changed names:<br/>functions, types, flags, routes, files"]
  L["linked texts: affects_docs, a doc's<br/>items front matter, an ADR's affects,<br/>links in a doc, linked items' specs"] --> F{"names a changed name<br/>and last changed earlier?"}
  N --> F
  F -->|yes| X["flag, with its lines"]
  X --> R["docs-folded Review entry:<br/>Still right, or a correction's code"]
  X --> M["kanbanr move's merge output"]
  X --> D["kanbanr drift and its two routes"]
```

- Names come from the diff, by pattern; documentation files contribute none, and generic words are
  dropped. A name only in a code span is not matched in prose.
- The same board and history give the same flags. `kanbanr drift` looks back to the latest shipped
  release's tag date, else 60 days; `--item` with no `--since` reads all of that item's history.
- **The sign-off records what was checked.** Signing `docs-folded` needs each flagged text marked
  `still_right` or `corrected` with the code of a correction item; the monitor does not file that
  item, Claude does when asked. Without a code repository the check is skipped and the Review entry
  says so.
- The two drift routes are internal, not in the published OpenAPI: like `git/doctor`, they refuse
  without a code repository.

## How a decision's evidence is prepared and confirmed

Claude fills in the evidence; the person takes the decision
([FTR-034](/p/kanbanr/feature/FTR-034), [ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md)). Preparing changes no gate and no verdict.

```mermaid
flowchart TD
  P["kanbanr prepare<br/>signoff / promotion / gate / ratify"] --> W["prepared/&lt;id&gt;.yaml<br/>written once, by Claude"]
  W --> L["GET prepared:<br/>open, stale or superseded"]
  L --> M["monitor panel, filled in<br/>beside the decision's one button"]
  M -->|Confirm, or Edit then Confirm| G{"origin::verdict_refusal<br/>(ConfirmPrepared, taker)"}
  G -->|Claude| X["refused"]
  G -->|person| E["prepared::expand:<br/>the verdict's own request"]
  E --> V["the verdict's own route,<br/>as the person, every check made"]
  V --> R["prepared/&lt;id&gt;.resolved.yaml<br/>confirmed, with each field changed"]
  M -->|Reject| J["prepared/&lt;id&gt;.resolved.yaml<br/>rejected, nothing else changes"]
```

- **Prepare.** `kanbanr prepare` (`signoff`, `promotion`, `gate`, `ratify`) posts to
  `POST /projects/{p}/prepared`. `prepared::prepare` checks the kind, the subject, the fields' names
  and types, and that there is at least one source. It then checks the kind's own rules: the item
  and sign-off exist; a release exists and has not shipped; a gate name and a 40-character commit;
  a bypass still to ratify. It writes the file and prints the page where it waits. The front end stamps the
  record's `origin`, and `by` is `Claude` when that origin is `conversation`.
- **Show.** `GET /projects/{p}/prepared` lists records with their derived state, newest first. A
  record is shown only while it is open: `prepared::still_waiting` asks the board whether the
  decision still waits as it was prepared (the sign-off not given, the definition or the release tip
  unchanged, no newer gate result for the commit, the release not yet at that stage). The Review and
  Releases pages show the panel in place of the plain form, or, for a promotion, in place of the main
  button. Each record also names the command a person types in their own terminal instead.
- **Confirm.** `POST /projects/{p}/prepared/{id}/confirm` goes through `write::apply_as`, never
  `dispatch`. There the guard runs first, then `prepared::expand` turns the record, with any edits
  (only the kind's editable fields, each kept as a change), into the body of the verdict's own route:
  sign-off, ratify, gate result or promote. That request is then stamped and run as any direct
  verdict is, so every check of that route still applies and the verdict is the person's, by the
  board's identity. The answer is then written as `prepared/<id>.resolved.yaml`, in the same commit.
  A repeat that records nothing (`already_recorded`) writes no answer. If writing the answer fails,
  the verdict stands, the answer says so in `warnings`, and the record reads stale.
- **Reject.** `POST /projects/{p}/prepared/{id}/reject` with `{by, reason?}` writes the answer and
  nothing else. The record is kept.
- **Newer and stale.** A newer open record for the same kind and subject marks the older one
  `superseded`. A decision taken another way, or one that moved on, makes the record `stale`. Neither
  is rewritten or removed.

### The one guard on who may take a verdict

`kanbanr_core::origin::verdict_refusal(verdict, taker)` is the one place that decides whether a taker
may take a verdict. `origin::verdict_of_command` names the verdict a command line would record, and
`Taker::of_origin` names the taker: `conversation` and `delegated` are Claude, `monitor` and `terminal`
are the person. Today it refuses Claude every verdict and a person none.

- **The hook** asks it for the command a Claude session runs (the PreToolUse guard), and keeps its
  message's page address.
- **The write path** asks it for confirming and rejecting a prepared record: in `write::apply_as`,
  and again in `prepared::expand` and `prepared::reject` so no caller can skip it.
- **Verdict routes.** `origin::is_verdict_route` now also names the two prepared answer routes and
  `POST /projects/{p}/gate-results`; `origin::stamps_origin` adds `POST .../prepared`, whose body is
  stamped but is not a verdict.
- **Only the new verdicts go through the write path for now.** The existing routes are still
  guarded by the hook alone. [FTR-028](/p/kanbanr/feature/FTR-028) adds the decision context as a third
  argument, and puts every verdict behind this guard.

It is honest labelling, not authentication ([ADR-0001](/p/kanbanr/docs/file/decisions/0001-no-accounts.md)); the
write guard below stays the boundary for the monitor.

## How a board file is written

Every write to a board file goes through one function, `atomic::write` ([DEF-025](/p/kanbanr/feature/DEF-025)). It works in four steps:
1. It writes the new text to a temporary file beside the target, named `.<name>.<random>.tmp`.
2. It flushes that file to disk.
3. It renames it over the target, which replaces the file in one step.
4. It flushes the folder.

A reader therefore sees either the old file or the new one, never half of either. A crash or a kill partway through leaves at most a stray temporary file:
- reading the board ignores it;
- git ignores it, through the board's `.gitignore`;
- `kanbanr doctor` names any that are over an hour old, and deletes nothing.

The flush costs about 18 ms a file on ext4. A test guards the rule: it fails if any write to board data takes another path, apart from a named list of exceptions that don't write board data, such as the lock file.

## Who may write, and through which path

A write reaches the board by one of two paths, and each has its own question about who is asking.

- **Through the CLI**, the single writer. Whether a scope governs the process depends on who is
  calling ([DEF-027](/p/kanbanr/feature/DEF-027)).
- **Through the monitor**, only when it was started with `--allow-writes`. Whether it may start,
  and which pages may write, is set at start ([DEF-026](/p/kanbanr/feature/DEF-026)).

### The monitor's write path

```mermaid
flowchart TD
  S["kanbanr serve --allow-writes<br/>or review --ui"] --> B{"bind is loopback?"}
  B -->|yes| G
  B -->|no| A{"--allow-remote-writes or<br/>KANBANR_ALLOW_REMOTE_WRITES?"}
  A -->|no| X["refuses to start<br/>(before anything binds)"]
  A -->|yes| W["starts with a WARNING"]
  W --> G["write guard on every request"]
  G --> H{"Host answered for?"}
  H -->|no| R1["refused"]
  H -->|yes| T{"token matches?"}
  T -->|no| R1
  T -->|yes| O{"Origin is http://host<br/>or in KANBANR_ALLOWED_ORIGINS?"}
  O -->|no| R1
  O -->|yes| OK["write goes through dispatch"]
```

- **Start-up refuses a reachable address.** With writes on, `origin::bind_refusal` refuses a bind
  that is not loopback (`127.0.0.0/8`, `::1`, `localhost`) unless the person accepts it with
  `--allow-remote-writes` or `KANBANR_ALLOW_REMOTE_WRITES=1`. Names other than `localhost` are
  never resolved, so they count as reachable. The refusal is raised in `kanbanr_server::run_with`
  before the monitor creates a folder, watches or binds, and `kanbanr serve` exits non-zero with the
  text. A read-only monitor starts on any address as before, and the flag without `--allow-writes`
  does nothing. `kanbanr review --ui` has no flag, so a reachable `KANBANR_BIND` is refused there
  unless the variable is set. When the person did accept, the monitor prints a WARNING naming how.
  Why: the page, and with it the write token, goes to anyone who can load it
  ([ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md)).
- **A write must come from the monitor's own page.** The guard (`origin.rs`, from
  [DEF-024](/p/kanbanr/feature/DEF-024)) needs an answered Host, the page's token, and an Origin
  that is `http://<host>`. `KANBANR_ALLOWED_ORIGINS` adds full origins (a comma-separated list of
  `http://` or `https://` origins with no path) so a monitor behind a TLS-terminating proxy can take
  writes. Nothing is inferred from the request: `X-Forwarded-Proto` is never trusted. A named origin
  widens only the Origin comparison; the Host check and the token still apply. The hosts the proxy
  sends go in `KANBANR_ALLOWED_HOSTS`. The proxy must authenticate: the token shows a write came
  from the monitor's page, not who the person is.
- **Both settings are read once, at start.** A bad `KANBANR_ALLOW_REMOTE_WRITES` or
  `KANBANR_ALLOWED_ORIGINS` value stops the start and the message names the value. The start line
  lists `writes accepted from:` each answered host and each named origin. The token is never logged.

### The CLI's write path: who is calling

A scope governs the agent it was issued to. It never governs the coordinator or the person, wherever
their shell stands. `agentscope::Caller` says who is calling:

| Caller | How it is known | Governed by a scope? |
|---|---|---|
| `Person` | A process with no `CLAUDECODE` in its environment (a terminal the person opened) | No |
| `Coordinator` | A hook call (Bash guard, docs guard, capture) whose payload has no `agent_id` | No |
| `Agent` | A hook call whose payload has an `agent_id` | Yes |
| `Session` | A process inside Claude Code that is not a hook (a `kanbanr` command, a git hook) | Yes, as before |

```mermaid
flowchart TD
  C["a command, hook call or commit"] --> Q{"caller"}
  Q -->|"Person / Coordinator"| U["unscoped: runs"]
  Q -->|Session| S{"scope in the worktree"}
  Q -->|Agent| S
  S -->|live| L["Scoped: boundaries apply"]
  S -->|"revoked or expired"| D{"caller"}
  D -->|Session| U
  D -->|Agent| N["every tool call denied"]
  S -->|"agent-* worktree, no pointer"| P["refused: claim or ask for a scope"]
```

- **Resolution takes the caller.** `agentscope::resolve` and `resolve_with` return `Unscoped` for a
  caller scopes do not govern. A revoked or expired scope stops its own agent: its next tool call is
  denied by the Bash guard through `agentscope::dead_scope`. It frees every other shell, so revoking
  a scope no longer traps the coordinator in the agent's folder. A live scope, and an `agent-*`
  worktree with no pointer, are refused as before. A board inside the temporary directory that holds
  no scope is not governed (`is_governed_board`).
- **The CLI's own gate** (`outside_core_refusal`, `git::agent_pusher`, the push check) refuses
  `hooks install`, `identity`, `claude sync` and a push only for a governed caller, so the person's
  terminal in an agent worktree works.
- **The Bash guard decides by caller** (`bash_guard_decision`). An `Agent` is held to its scope's
  boundaries, and stopped outright when its scope is dead. A `Coordinator` is not scope-checked but
  is kept out of agent worktrees: a `kanbanr` or `git` command that would run inside one is denied
  with the way out ("`cd` to the project folder, look inside with `git -C <path>`"), and so is a
  top-level `cd` or `pushd` into one. A command that only leaves, a subshell and `git -C <path>` pass.
  An agent may not set or unset `CLAUDECODE` or `KANBANR_CALLER`. The docs guard skips its agent
  block for the coordinator. The refusal texts for a dead or unbound scope end with a sentence for a
  reader who is not the agent.
- **An agent may work on a temporary board** ([DEF-015](/p/kanbanr/feature/DEF-015)). One rule decides what that is: `agentscope::is_temporary_board` names a board inside the temporary directory (`$TMPDIR`, else `/tmp`, the directory itself included) that holds no scopes. The guard, the CLI and the brief all use it. A real board, or a copy that holds scopes, is still refused, and a board whose `projects` folder can't be read counts as governed, so the check fails closed. The guard resolves `$TMPDIR` in a command, and refuses a command that sets `TMPDIR`, `KANBANR_DATA_DIR` or `KANBANR_PROJECT` itself.
- **A scope bound to a worktree has no claim step** ([DEF-023](/p/kanbanr/feature/DEF-023)). Its brief says it is already bound and names the worktree and, for a build scope, the branch.
- **The capture hook finds its board from the project folder.** It uses `CLAUDE_PROJECT_DIR`, then
  the payload's `cwd`, then the process folder, and reads the `.kanbanr` marker there for the data
  folder and project. Flags and `KANBANR_DATA_DIR` / `KANBANR_PROJECT` still win. The revision
  stamped on evidence is still the `cwd`'s HEAD. The coordinator's run records every tracked test
  result, unscoped and not "by the agent". An agent's run records only its scope's own item, and
  nothing once its scope is dead (`capture_plan`).
- **Issuing needs the hooks that tell callers apart.** `scope issue` refuses unless the Bash guard,
  the Write/Edit guard and the capture hook are registered (`hooks::identifying_hooks_registered`,
  sent as `claude_hooks_ready`). Without them a revoked scope would stop nobody.
- **The limit.** The distinction rests on `CLAUDECODE` and the payload's `agent_id`, which an agent
  could forge from a shell it controls. This is a fence against accidents, not a hostile agent. Where
  Claude Code does not send `agent_id`, a sub-agent's calls read as the coordinator's; the CLI and git
  hook refusals for commits, board writes and pushes do not depend on it.

Items: [DEF-026](/p/kanbanr/feature/DEF-026), [DEF-027](/p/kanbanr/feature/DEF-027). Why a guard
steps aside when it cannot tell: [ADR-0004](/p/kanbanr/docs/file/decisions/0004-a-guardrail-that-cannot-run-steps-aside.md).

## When a Claude override is ratified, and what the cut does with untested work ([DEF-043](/p/kanbanr/feature/DEF-043))

A move past a gate with `--override` is Claude's to make and the person's to answer. Until they
do, the board shows it and the release waits.

```mermaid
flowchart TD
  M["move with --override"] --> O["front end stamps origin<br/>on the move and batch routes"]
  O --> H["Transition: override, origin"]
  H --> Q{"origin conversation or delegated,<br/>no ratified event after it?"}
  Q -->|no| N["nothing to ask<br/>(person's own, or no origin)"]
  Q -->|yes| P["open override"]
  P --> R["Review page asks;<br/>bypass gap 'override not ratified'"]
  P --> S["ship_to refuses:<br/>cut preview 'does not ship',<br/>Promote to main waits"]
  R -->|"person ratifies"| C["ratified event closes it"]
  C --> N
  U["release cut"] --> L{"a shipping requirement<br/>with tests, none green?"}
  L -->|no| K["cut"]
  L -->|yes| A{"person accepts exactly<br/>that list?"}
  A -->|no| X["refused: names the list"]
  A -->|yes| K
  K --> Z["StageChange.accepted_untested;<br/>notes: Not verified in this release"]
```

- **The origin is stamped, not asked.** `origin::from_body` names where a move came from, as for a
  verdict. The move and batch routes now take it, and `move_feature_gated_as` writes it on the
  history entry only when there is an override.
- **Open means unanswered.** `readiness::open_overrides` lists the entries with an override reason
  and origin `conversation` or `delegated`, made after the newest approval event whose verdict is
  `ratified`. An entry with no origin is never open, so an older board gains no queue. The
  person's own override from the terminal or the monitor is their decision already.
- **It is asked and it holds.** The Review queue entry gains `overrides` and reads as unratified
  while any is open, even on an item that is live or finished. The `bypass` check gives a gap for
  each, on an agreed item (an unagreed one is asked by "started without approval"). `ship_to` refuses
  an item with one, so the cut preview and the plan's finished and merged checks hold the release.
  Ratifying closes them all and the item ships.
- **The cut asks about untested work.** `releases::untested` lists what ships with tests and none
  green. The plan's `untested_accepted` holds until the person accepts exactly that list, and
  `cut_as` refuses otherwise. Tests that wait for a stage after the cut are not on it. The
  acceptance goes on the `StageChange` and the notes. Earlier stages hold on `later_tests_green`
  instead, for tests checked there or before.
- **Verdicts stay the person's.** The acceptance is part of the person's cut, so no decision record
  changes ([ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md),
  [ADR-0017](/p/kanbanr/docs/file/decisions/0017-shipping-is-recorded-as-the-user-s-confi.md)).

Item: [DEF-043](/p/kanbanr/feature/DEF-043). The checks are in [Process as configuration](/p/kanbanr/docs/file/design/process-as-configuration.md); the keys in [Data model](/p/kanbanr/docs/file/design/data-model.md).
