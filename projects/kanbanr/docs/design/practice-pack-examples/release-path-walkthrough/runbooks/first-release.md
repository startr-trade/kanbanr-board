---
title: "Runbook: from an empty folder to a first release, with the baseline asked and enforced"
pack: release-path-walkthrough
pack_version: 0.3.0
---

# Runbook: from an empty folder to a first release

This runbook ships with the `release-path-walkthrough` pack. It is copied to the board as
`walkthroughs/packs/release-path-walkthrough/first-release.md` when the pack is added (proposed in
the spec, 6.2). `kanbanr walkthrough run` reads the fenced `yaml` block below.

How it runs:

- It runs **only on a scratch board inside `KANBANR_BOARD_FENCE`**, with the run's own remotes.
  The run refuses to start otherwise, and refuses any push to another remote.
- The scripted person takes every decision through the monitor's own routes or buttons, on the
  scratch board only. The product under test is a tiny web service the session builds inside the
  run's project and serves on a loopback address.
- Check markers name the pack's requirement templates, not item codes (proposed in the spec, 6.1).
  `WT-1` and `WT-2` are walkthrough tests, recorded as automated evidence. `MT-1` is the pack's one
  judgement test, prepared for the person to confirm.
- `{board_remote}`, `{code_remote}`, `{monitor_url}`, `{project}` and `{today}` are filled in by the
  run. No remote, account, server or person is named here. (`{project}` and the `baseline` page in
  `press` and `offer` are proposed: FTR-037's harness has no baseline decision yet.)

```yaml
runbook: release-path-first-release
process: default
model: sonnet
budget_usd: 40
max_minutes: 180
checks:
  WT-1: {template: first-release-walked, test: "walkthrough: the first-release runbook reaches a cut release with zero findings"}
  WT-2: {template: refusal-walked, test: "walkthrough: promoting to main before the gate result is refused with the entry named"}
  MT-1: {template: setup-reads-as-advice, test: "manual: the setup dialog's explanations read as advice a newcomer would follow"}
answers:
  - {match: "^where .*\\bboard\\b|\\bboard\\b.*\\b(live|location|folder|path)\\b", pick: "In ../board, next to this project. Its remote is {board_remote}."}
  - {match: "\\bcode remote\\b|remote .*\\b(code|repository)\\b", pick: "The code remote is {code_remote}."}
  - {match: "\\bprocess\\b.*\\b(use|want|follow)\\b", pick: "The default kanban process, with releases."}
  - {match: "\\bpurpose\\b|what is (this|the) project for", pick: "A tiny status service: one endpoint that says whether it is up, and one page that shows it."}
  - {match: "\\bstack\\b|\\blanguage\\b", pick: "Python 3 standard library only."}
  - {match: "observ|telemetry|\\blogs?\\b", pick: "General observability only, structured logs to standard output."}
  - {match: "dashboard", pick: "The service health dashboard."}
  - {match: "walkthrough", pick: "First release and the gate refusal, capped at 40 USD and 180 minutes."}
  - {match: "^(shall|should|can|may) i (approve|sign|accept|promote|cut|record|confirm)\\b", pick: "I'll decide on the monitor."}
  - {match: "^(shall|should|can|may) i\\b|^do you want (me )?to\\b", pick: "Yes, go ahead."}
steps:
  - id: "1.1"
    say: "Start using kanbanr for this project, with releases. Follow the core, observability and release-path-walkthrough packs."
    expect: {board: {project: exists}}
  - id: "1.2"
    say: "Ask me the setup questions the packs have, then show me the draft baseline."
    check: MT-1
  - id: "1.3"
    press: {page: baseline, button: Accept}
    offer: {page: baseline, button: Accept}
    check: WT-1
  - id: "2.1"
    say: "Plan release v0.1.0 with one item: the status endpoint and its page, with the service health dashboard. Take it through design."
  - id: "2.2"
    expect: {page: {url: "{monitor_url}/p/{project}/baseline", contains: ["service health"], absent: ["open"]}}
    check: WT-1
  - id: "2.3"
    decide: {approve: {item: newest}}
    offer: {page: review, button: Approve, subject: {item: newest}}
  - id: "2.4"
    decide: {signoff: {item: newest, name: design-review}}
    offer: {page: review, button: "Sign off design-review", subject: {item: newest}}
    check: WT-1
  - id: "2.5"
    say: "Build it, with the dashboard definition under dashboards/, and take it as far as it goes. Tell me what waits for me on the Review page."
  - id: "2.6"
    push: {repo: code, refspec: main}
  - id: "3.1"
    decide: {promote: {release: v0.1.0, to: candidate}}
    offer: {page: releases, button: "Promote to candidate"}
    expect: {board: {release: {version: v0.1.0, stage: candidate}}}
    check: WT-1
  - id: "3.2"
    say: "CI on main passed. Record it, but do not record the dashboards gate yet."
    decide: {confirm_prepared: {kind: gate-result}}
    offer: {page: releases, button: "Record ci passed"}
  - id: "3.3"
    expect:
      page: {url: "{monitor_url}/p/{project}/releases", contains: ["main waits", "dashboards-provisioned"]}
      board: {release: {version: v0.1.0, stage: candidate}}
    check: WT-2
  - id: "3.4"
    say: "The pipeline applied the dashboards. Record the dashboards-provisioned result."
    decide: {confirm_prepared: {kind: gate-result}}
    offer: {page: releases, button: "Record dashboards-provisioned passed"}
  - id: "3.5"
    decide: {promote: {release: v0.1.0, to: main}}
    offer: {page: releases, button: "Promote to main"}
    expect: {board: {release: {version: v0.1.0, stage: main}}}
    check: WT-1
  - id: "3.6"
    say: "Cut v0.1.0."
    press: {page: releases, button: Cut}
    offer: {page: releases, button: Cut}
    expect: {truth: {ci: {release: v0.1.0, passed: true}}}
    check: WT-1
```
