# Architecture overview

![kanbanr architecture](architecture.png)

kanbanr is **one binary**. The `kanbanr` CLI is the main writer — it edits a git-backed `data/`
folder directly (driven by a Claude skill). `kanbanr serve` runs a view daemon (localhost, no
accounts) over the same folder, serving the React monitor + an SSE stream. The monitor is read-only
unless it is started with `--allow-writes`; then it takes the person's own decisions (approvals,
sign-offs and the cut) and nothing else, through the same `dispatch` router
([DEF-024](/p/kanbanr/feature/DEF-024), [FTR-024](/p/kanbanr/feature/FTR-024),
[ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md)).

The workspace (`api/Cargo.toml`) has five crates:

- **kanbanr-core** — the engine: YAML/markdown store, the `dispatch` router, vendored-libgit2
  commits, the per-project activity changelog, validation, and export.
- **kanbanr-cli** — the `kanbanr` command.
- **kanbanr-server** — the monitor's daemon: HTTP routes, the SSE stream and the write guard.
- **mermaid-lint** — a standalone Mermaid checker, published on its own.
- **ears-classifier** — a standalone EARS requirement classifier and ISO 25010 vocabulary,
  published on its own.
- **Sharing** is delegated to git remotes (e.g. GitHub) — kanbanr has no accounts of its own.

The image above is stored as a binary asset in the data folder (`design/architecture.png`) and
served by the view daemon — markdown image embedding works for any local diagram or screenshot.



- **Where decisions are taken** ([FTR-028](/p/kanbanr/feature/FTR-028), [ADR-0019](/p/kanbanr/docs/file/decisions/0019-decisions-are-taken-where-the-project-ch.md)): on the monitor by default, or delegated by the person for chosen sign-offs, each delegated decision reviewed afterwards.
