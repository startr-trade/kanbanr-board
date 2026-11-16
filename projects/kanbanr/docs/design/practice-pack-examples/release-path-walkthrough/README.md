# release-path-walkthrough

An example walkthrough pack for the practice-pack spec (section 6). Its answers add walkthrough
tests that prove, before each release candidate is signed off, that the project's baseline is asked
at setup, named by designs, and enforced at the release stages.

- **Kinds:** any. **Requires:** `core`, `observability` (its runbook relies on the dashboards gate).
- **Ships:** `runbooks/first-release.md`, in FTR-037's runbook format.
- **Judgement tests:** one, `setup-reads-as-advice`. Everything else is a `walkthrough:` test.
- **Safety:** the runbook runs only on a scratch board inside `KANBANR_BOARD_FENCE`, pushes only to
  the run's own remotes, and exercises only the product the run builds and serves on loopback.
- **Written by:** a maintainer, with a reviewer in developer experience.
