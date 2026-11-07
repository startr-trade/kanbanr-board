# Data flow

How a change moves through kanbanr — rendered live from a Mermaid code block:

```mermaid
flowchart LR
  C["Claude (skill)"] --> CLI["kanbanr CLI<br/>(only writer)"]
  CLI -->|commit| D[("data/ git repo<br/>YAML + markdown")]
  D -->|push / pull| R["git remote<br/>(sharing)"]
  D -->|read| S["kanbanr serve<br/>read-only"]
  S --> UI["React monitor<br/>+ SSE"]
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
