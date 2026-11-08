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






