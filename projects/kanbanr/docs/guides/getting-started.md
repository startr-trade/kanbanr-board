# Getting started

![Kanbanr architecture](getting-started-diagram.png)

```bash
make install
kanbanr init my-app --author "You" --email you@example.com
kanbanr serve
```

The monitor is embedded in the binary ([ADR-0009](/p/kanbanr/docs/file/decisions/0009-the-monitor-ships-inside-the-binary-gzip.md)), so `kanbanr serve` needs nothing else. `--ui-dir` is a developer override that serves a built `web/dist` instead; it is not a setup step.

The setup interview recommends the **agile** process (sprints and releases) for a new project: it asked
the person for the fewest decisions on the way to a first release in [SPK-002](/p/kanbanr/feature/SPK-002)
([the comparison](/p/kanbanr/docs/file/notes/developer-path-togaf-vs-agile.md); the guides and the
interview changed in [DOC-009](/p/kanbanr/feature/DOC-009)). TOGAF and the other processes stay
available.

The image above lives in **this** folder (`guides/`) and is referenced by its bare name — relative
image names resolve per-folder, so they're meaningful in every docs folder.

