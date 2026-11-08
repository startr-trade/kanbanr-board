# Getting started

![kanbanr architecture](getting-started-diagram.png)

```bash
make install
kanbanr init my-app --author "You" --email you@example.com
kanbanr serve
```

The monitor is embedded in the binary ([ADR-0009](/p/kanbanr/docs/file/decisions/0009-the-monitor-ships-inside-the-binary-gzip.md)), so `kanbanr serve` needs nothing else. `--ui-dir` is a developer override that serves a built `web/dist` instead; it is not a setup step.

The image above lives in **this** folder (`guides/`) and is referenced by its bare name — relative
image names resolve per-folder, so they're meaningful in every docs folder.

