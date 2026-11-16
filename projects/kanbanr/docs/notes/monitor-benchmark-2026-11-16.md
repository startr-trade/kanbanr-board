# Benchmark: planning, decision, process and health screens in PM and ALM tools

Prepared 16 Nov 2026 for redesigning the kanbanr monitor (Review, Releases, Workflow, Plan, plus a project overview). Only public docs and product pages were used; I signed up for nothing.

**How to read this.** Most claims cite a vendor's documentation. Claims marked *(secondary)* come from third-party write-ups or user reviews, so treat them as indicative. Claims marked *(general knowledge)* are widely known product behaviour that I did not re-fetch this session. "kanbanr today" comes from the brief and from a quick read of `.claude/worktrees/main/web/src` (the main worktree, since the user's checkout is stale):
- the Gantt page renders a server-computed Mermaid chart, with the critical path highlighted;
- the board has a burndown;
- the Review page groups decisions and has a "Manual checks" section;
- the Workflow page has Stages, Git model, Guard rails, Lighter paths and Cadence;
- I found no keyboard handlers or bulk-select controls.

**Product status notes.**
- **Height** shut down on 24 Sep 2025, with no acquirer ([AlternativeTo](https://alternativeto.net/news/2025/3/height-project-management-tool-to-shut-down-by-september-2025)). Shortcut offered migrants six months free ([Shortcut](https://www.shortcut.com/blog/alternatives-to-height-app/)). It appears below only as a historical reference: an "AI-first" tracker that did not survive.
- **Focalboard / Mattermost Boards**: the plugin is in maintenance mode, getting only bug fixes for enterprise customers and security fixes ([Mattermost](https://support.mattermost.com/hc/en-us/articles/19614000831252-Boards-Plugin-in-Maintenance-Mode)). The standalone repository is unmaintained and has an open call for maintainers ([GitHub #5038](https://github.com/mattermost-community/focalboard/issues/5038)).

---

## 1. Planning views

| Tool | Cycles / sprints and current focus | Roadmap / timeline | Releases / versions | Milestones |
|---|---|---|---|---|
| **Linear** | Cycles last 1 to 8 weeks, are created automatically, and unfinished work rolls over. The current cycle sits in the sidebar. The cycle graph shows scope (gray), target pace (dotted blue), started work (yellow) and completed work (blue). Upcoming cycles carry a capacity dial based on the last 3 cycles ([docs](https://linear.app/docs/use-cycles)). | Projects only. Zoom runs week, month, quarter or year. Projects group by initiative. Dependencies, health and a cycle overlay are display toggles ([docs](https://linear.app/docs/timeline)). | Since Apr 2026, release pipelines (continuous or scheduled) have stages; started stages can be frozen. Each pipeline gets a changelog tab, and the agent can draft notes when a release reaches production ([changelog](https://linear.app/changelog/2026-04-30-releases), [docs](https://linear.app/docs/releases)). | Project milestones show completion %. A yellow diamond marks the *next incomplete* milestone as the current focus. Milestones can be dragged on the timeline, and double-clicking one filters the project to it ([docs](https://linear.app/docs/project-milestones)). |
| **Jira + Plans** | The active sprint *is* the board. Sprint reports and burndown *(general knowledge)*. | Plans is a **sandbox**: edits stay in the plan until "Review changes" saves them to Jira. Dependency arrows plus a Dependencies view. Capacity shows on the timeline. Premium and Enterprise only ([Atlassian](https://www.atlassian.com/software/jira/guides/advanced-roadmaps/overview)). | The release hub shows a version's status, with To Do, In Progress and Done tabs and **warnings** when dev data disagrees, such as "done but PR open" ([Atlassian](https://support.atlassian.com/jira-software-cloud/docs/use-the-release-page-to-check-the-progress-of-a-version/)). | Versions double as milestones. |
| **GitHub Projects** | Iteration field with breaks; past iterations support velocity reflection ([docs](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/best-practices-for-projects)). | Roadmap layout zooms by month, quarter or year, and you drag items to change dates ([docs](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)). | Releases with auto-generated notes, categorised by label in `.github/release.yml` ([docs](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes)). | Repository milestones *(general knowledge)*. |
| **GitLab** | Iteration cadences (1 to 4 weeks) with auto-rollover. The iteration report has burndown and burnup ([docs](https://docs.gitlab.com/user/group/iterations)). | The epic roadmap shows epics and milestones on a timeline ([blog](https://about.gitlab.com/blog/gitlab-for-agile-software-development/)). | Releases plus environments with a deployment history *(general knowledge)*. | Milestones with burndown. |
| **Azure DevOps** | Sprints with a taskboard and sprint burndown. | Delivery Plans place work by start and target dates, falling back to iteration dates. They show dependency links and **markers** for release dates and code freezes ([release notes](https://learn.microsoft.com/en-us/azure/devops/release-notes/2021/boards/sprint-187-update)). | Multi-stage pipelines with environments (see section 2). | Markers only. Microsoft suggests a custom field as a workaround ([FAQ](https://learn.microsoft.com/ka-ge/azure/devops/boards/faqs?view=azure-devops)). |
| **Shortcut** | Iterations. | The roadmap has table and timeline views of Objectives and Epics, by week, month or quarter. The URL can be shared, but only with workspace members ([help](https://help.shortcut.com/hc/en-us/articles/18587267345428)). | Not a first-class concept. | Milestones became "Objectives" in Jan 2024 ([help](https://help.shortcut.com/hc/en-us/articles/23307428661908-What-s-Changed-from-Milestones-to-Objectives)). |
| **YouTrack** | Scrum boards with a burndown of ideal against actual for the current sprint ([docs](https://www.jetbrains.com/help/youtrack/server/doing-scrum-in-youtrack.html)). | An interactive Gantt with dependencies and capacity limits ([docs](https://jetbrains.com/help/youtrack/cloud/gantt-charts.html)). | Fix versions. | Not covered in what I read. |
| **Plane** (OSS) | Cycles (time-boxed) and Modules (feature groupings that span cycles), each with analytics ([docs](https://docs.plane.so/analytics)). | Timeline/Gantt layouts *(general knowledge)*. | Not a first-class concept. | Modules serve the purpose. |
| **OpenProject** (OSS) | Backlogs and sprints. | Gantt with dependencies. **Baseline comparison** shows each item as added, removed or changed since a chosen point in time; ranges longer than a day need Enterprise ([docs](https://www.openproject.org/docs/user-guide/work-packages/baseline-comparison/)). **Project life cycle phases and phase gates** with go/no-go decisions, auto-scheduled on working days, since 16.1 ([release notes](https://www.openproject.org/docs/release-notes/16-1-0/)). | Versions and a roadmap page *(general knowledge)*. | Gates serve the purpose. |
| **Taiga** (OSS) | A sprint taskboard with a burndown panel. Burnup, velocity and cumulative flow are claimed *(secondary)* ([Taiga](https://resources.taiga.io/features/reporting/)). | None. | None. | Epics, including multi-project epics. |
| **Focalboard** | None. | Calendar and gallery views only. | None. | None. |

**How tools keep the current focus.** Each one gives a single default "now" object:
- Linear: the current cycle in the sidebar and a yellow "next milestone" diamond.
- Jira: the active sprint *is* the board.
- GitLab: the current iteration in the cadence list.
- Azure DevOps: the current sprint is auto-selected.

None of them makes you choose a date range to see now.

## 2. Decision and approval UI

| Tool | What the person decides | Queue / inbox | Bulk | Evidence shown |
|---|---|---|---|---|
| **Linear Triage** | Accept (1), Decline (2), Duplicate (3/MM), Snooze (H). Accept and Decline take an optional comment ([docs](https://linear.app/docs/triage)). | A per-team Triage queue (`G T`). Rules route items, and a rotation sets who is responsible. Triage Intelligence suggests assignees, labels and duplicates. | Multi-select plus the command menu *(general knowledge)*. | Suggested related and duplicate issues inline. |
| **Linear Reviews** | Code review. | A queue that flags likely quick approvals and orders the diff semantically ([Linear](https://linear.app/reviews)). | Not described. | The diff linked to its issue; agents fix review feedback inline. |
| **Jira (JSM approvals)** | Approve or Decline on a workflow status, with N of M approvers and comments optionally required. Approvers answer from email, Slack or Teams. **Jira Software has no native approvals** ([Atlassian](https://confluence.atlassian.com/display/ADMINJIRASERVER/Configuring+Jira+Service+Management+approvals), [support](https://support.atlassian.com/jira-service-management-cloud/docs/what-are-approvals/)). | The "Waiting for approval" queue. | Limited. | Request fields. |
| **Jira Plans "Review changes"** | Select which sandbox changes to commit to Jira ([Atlassian](https://www.atlassian.com/software/jira/guides/advanced-roadmaps/overview)). | One diff list. | **Yes**, select all or some. | A before/after per field. This pattern is closest to kanbanr's "Claude prepares, the person confirms". |
| **GitLab MR approvals** | Approve in the MR widget or with `/approve`. Rules per tier. Rules that cannot be satisfied are marked *auto approved* ([docs](https://docs.gitlab.com/user/project/merge_requests/approvals)). | The MR list filtered by "approval required". | None. | Pipeline status, diff and approval rules in one widget. |
| **GitLab deployment approvals** | Approve or Reject a blocked deployment from its status badge, with a comment. Self-approval is off by default. Approving does *not* start the job ([docs](https://docs.gitlab.com/ci/environments/deployment_approvals/)). | The environment page. | None. | The pipeline. |
| **GitHub environments** | Up to 6 required reviewers, any 1 of whom suffices. Self-review can be blocked. Secrets stay locked until approval ([docs](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)). | The "Review deployments" button on the run. | Can approve several environments at once. | The run graph. |
| **Azure DevOps** | **Approvals and checks** on the environment, not the pipeline: approvals, business hours, REST or monitor queries, branch control. The ManualValidation task pauses a run. A timeout skips the stage ([MS docs repo](https://github.com/MicrosoftDocs/azure-devops-docs/blob/main/docs/pipelines/release/approvals/index.md), [Learn](https://learn.microsoft.com/en-us/training/modules/test-bicep-code-using-azure-pipelines/6-preview-approve-deployment)). | A "waiting" banner on the run. | No. | Stage logs and check results listed per check. |
| **Plane** | Approval flows on a transition. The item stays *pending* until the approvers accept or reject, and each outcome leads to its own state. Blocked moves explain why ([Plane](https://plane.so/workflows-and-approvals), [docs](https://docs.plane.so/workflows-and-approvals/workflows)). The Intake queue is for accept/decline, with widgets for time-to-accept and aging ([docs](https://docs.plane.so/analytics)). | Intake. | Not documented. | Not documented. |
| **OpenProject** | Phase gates as go/no-go points ([blog](https://www.openproject.org/blog/openproject-16-1-release/)). | None. | None. | None. |
| **Shortcut / YouTrack / Taiga / Focalboard** | No dedicated approval UI found. | | | |

**Patterns worth noting:**
- Linear's one-key verdicts.
- Plane's *pending* state with a reason shown when a move is blocked.
- Jira Plans' checkbox diff before commit.
- GitLab's "auto approved because impossible" honesty.
- Azure DevOps' per-check result list, which shows the evidence as a checklist.

## 3. Process visualisation

- **Jira workflow editor:** a status/transition diagram. Selecting a transition shows its rules: conditions, validators and post-functions. Conditions can be grouped as All or Any ([Atlassian](https://support.atlassian.com/jira-cloud-administration/docs/what-is-the-new-workflow-editor)). A community thread argues the diagram "lies" because rules aren't drawn ([community](https://community.atlassian.com/forums/Jira-Cloud-Admins-discussions/Your-Workflow-Diagram-Is-Lying-to-You/m-p/3266468)).
- **GitLab pipeline graph and Needs view:** stages and jobs. The DAG view shows `needs`, and selecting a node highlights its paths ([docs](https://archives.docs.gitlab.com/17.0/ee/ci/directed_acyclic_graph)).
- **Azure DevOps pipelines:** stages drawn left to right, with a check or approval badge before each gated stage *(general knowledge)*.
- **GitHub Actions:** a run graph of jobs with the environment-approval gate shown on it *(general knowledge)*.
- **Plane:** a workflow builder with transition and approval flows ([Plane](https://plane.so/blog/introducing-custom-workflows-and-approval-flows)).
- **YouTrack:** a no-code workflow constructor for state-machine rules ([i-programmer](https://i-programmer.info/news/90-tools/15225-jetbrains-youtrack-adds-gantt-charts.html), secondary).
- **OpenProject:** a life-cycle timeline of phases and gates on the project overview ([admin docs](https://www.openproject.org/docs/system-admin-guide/projects/project-life-cycle)).

**Lesson.** The diagrams that work best are a live run drawn over the process (GitLab, Azure DevOps, GitHub). A static flow diagram (Jira) gets criticised for hiding rules. kanbanr's Workflow page should draw where the current item or release is on its gates, not just the abstract stages.

## 4. Look-and-feel patterns behind adoption

| Pattern | Leaders | Notes |
|---|---|---|
| **Density** | Linear, YouTrack, GitHub table | Single-line rows with properties as icons. Jira and the ALM tools are criticised as heavy (section 6). |
| **Keyboard / palette** | Linear | Cmd/Ctrl-K runs any action or opens any page, and `/` searches ([Linear guide](https://linear.app/enablement/guide/navigating-linear)). Triage takes 1/2/3/H, and `G T` jumps to it. GitHub has a palette too *(general knowledge)*. |
| **Progressive disclosure** | Linear, Jira | Insights in a side panel (Cmd-Shift-I) and the cycle graph in a sidebar (Cmd-I) ([insights](https://linear.app/docs/insights)). Jira's transition rules show only when the transition is selected. |
| **Empty states / onboarding** | Linear, Plane | Templates and sample data *(general knowledge)*. kanbanr's home page tells you to run `kanbanr project init`, which conflicts with "talk to Claude". |
| **Shareable links / views** | Linear, GitHub, Shortcut | Saved views, filters in the URL, shareable Insights links ([Linear insights](https://linear.app/docs/insights)). Shortcut shares roadmap URLs with members only. |
| **Loading speed** | Linear | A full local replica in IndexedDB, optimistic writes and incremental sync over websockets *(secondary)* ([performance.dev](https://performance.dev/what-makes-linear-feel-instant), [fujimon](https://hn.jakechampion.name/reader/https://www.fujimon.com/blog/linear-sync-engine)). kanbanr already reads a local data folder, so it can be just as fast with less machinery: the payoff comes from preloading and caching, not from building a sync engine. |
| **Insights** | Linear, Azure DevOps, GitLab | Linear: cycle time, lead time, triage time, issue-age scatterplots with p25/p50/p75/p95, and burnup/cumulative flow, exportable as CSV ([docs](https://linear.app/docs/insights)). Azure DevOps widgets: cumulative flow, cycle time, lead time, burndown, test-result trend ([catalog](https://learn.microsoft.com/en-us/azure/devops/report/dashboards/widget-catalog)). GitLab: burnup and burndown. |

## 5. What they lack that kanbanr has (verified as far as public docs allow)

| kanbanr capability | Closest elsewhere | Verdict |
|---|---|---|
| Requirement-to-test traceability | Xray, Zephyr, Azure Test Plans, and all the ALM tools | **Not unique.** Unique among *lightweight* PM tools: Linear, GitHub, Shortcut, Plane, Taiga, YouTrack and Focalboard have none. |
| Prepared evidence that the person confirms | Jira Plans "Review changes"; Azure DevOps check results; Triage Intelligence suggestions | **Partly unique.** No tool has an agent *assemble* the evidence for a sign-off and the person confirm it in a batch. |
| Docs drift (suspect-like) | Suspect links in Polarion, codebeamer and Helix; DOORS link validity | The ALM tools do this for requirement-to-requirement links. **None does it for design docs and ADRs.** |
| Why-this-line (code to requirement to goal) | None. Jira's dev panel only goes issue → commit, and Log4brains is ADR-only. | **Unique.** |
| A git-backed audit trail | Log4brains takes ADR metadata from git logs ([GitHub](https://github.com/thomvaill/log4brains/)). The ALM tools have database audit logs. | **Unique** for whole-project state in plain files. |
| An AI agent as a first-class actor | Linear delegates issues to agents: the human stays assignee, the agent is delegate, and Insights filter by agent session ([docs](https://linear.app/docs/assigning-issues)). Linear agents also draft project updates and release notes ([changelog](https://linear.app/changelog/2026-06-18-agent-assisted-project-updates)). Height tried this and shut down. | **No longer unique.** kanbanr's difference is that the agent is the *only* writer and the person only decides. Linear's agents are one actor among many. |

---

## 6. ALM tools (closest match to requirement → test → release)

| Tool | Traceability views | Suspect / impact | Review and e-signatures | Baselines | Release / test dashboards | Coverage gaps shown | Look and feel |
|---|---|---|---|---|---|---|---|
| **Polarion (Siemens)** | A traceability matrix and impact analysis; the features available depend on the licence ([feature matrix](https://polarion.plm.automation.siemens.com/hubfs/Polarion%202512%20Feature%20Matrix%20(1).pdf)). LiveDocs. | Links show downstream impact ([blog](https://blogs.sw.siemens.com/polarion/?p=3616)). | Workflow and approval signatures bound to transitions, for 21 CFR Part 11 ([blog](https://blogs.sw.siemens.com/polarion/polarion-customers-achieve-fda-cfr-21-part-11-compliance/)). | Named baselines with compare *(secondary)*. | LiveReport pages built from widgets. The Traceability Report gives the last-run coverage per requirement ([docs](https://docs.plm.automation.siemens.com/content/polarion/20/help/en_US/user_and_administration_help/user_guide/ic_verification_assistant/traceability_report.html)). | Via reports. | "Steep learning curve", "outdated", "slow on large projects" ([G2](https://www.g2.com/products/polarion/reviews)). |
| **Jama Connect** | Trace view and Live Traceability. You walk upstream and downstream to see impact and find test gaps ([Jama](https://www.jamasoftware.com/blog/meet-jama-connect/)). | Suspect links *(general knowledge)*. | **Review Center**: invite reviewers to a set of items; each marks *approved* or *needs work*; progress is tracked; e-signatures; past reviews are kept for audits ([Jama](https://www.jamasoftware.com/?p=84717)). | Baselines and compare *(general knowledge)*. | Dashboards. | Trace gaps highlighted. | Mixed. "Could be modernised" ([PeerSpot](https://www.peerspot.com/products/comparisons/jama-connect_vs_polarion-requirements)). |
| **IBM ELM / DOORS Next** | Link views across RM, QM and ETM. | **Link validity**: new or changed links are *suspect* until a person confirms that both ends still match the link's meaning, or leaves them suspect for later ([IBM](https://www.ibm.com/support/knowledgecenter/SSYMRC_7.0.2/com.ibm.jazz.vvc.doc/topics/c_node_link_validity.html)). | Built-in review and approval ([Sodius](https://www.sodiuswillert.com/en/ibm-elm/ibm-engineering-requirements-management-doors-next)). | Streams, change sets and baselines (configuration management). | QM dashboards. | Via views. | Classic DOORS: "interface has not evolved in a long time". DOORS Next is better ([Capterra](https://www.capterra.com/p/238454/IBM-Engineering-Requirements-Management-DOORS-Next/reviews/)). Delivering many change sets is slow ([Jazz](https://jazz.net/library/article/95672)). |
| **codebeamer (PTC)** | Traceability Browser and report ([PTC](https://support.ptc.com/help/codebeamer/r2.1/en/codebeamer/user_guide/9925267.html)). | **Suspected links**: a badge on the item, cleared with an "X" after review. Suspicion propagates down the chain ([codebeamer](https://codebeamer.com/cb/wiki/1822415)). | **Review Hub**: assign items to reviewers, track progress live, optional e-signatures, a checklist ([8.2 notes](https://codebeamer.com/cb/wiki/2312576)). | Baselines in the browser. | Reports. | Reports. | "Traceability browser is quite cumbersome; lacks a visualisation of the items and links" ([G2](https://www.g2.com/products/codebeamer/reviews?page=3)). |
| **Helix ALM (Perforce)** | An auto-generated trace matrix ([Perforce](https://www.perforce.com/p/products/alm/helix-alm-demonstration)). | Suspect items investigated through the matrix *(secondary)*. | E-signatures per Part 11 ([white paper](https://perforce.com/system/files/2025-02/impact-of-21-CFR-part-11-on-product-development-v2.pdf)). | Yes *(general knowledge)*. | Dashboards. | Matrix. | A dated desktop/web UI *(secondary)*. |
| **Azure DevOps as ALM** | Requirement-based test suites; the board shows each requirement's tests; a traceability matrix ([Learn](https://learn.microsoft.com/en-in/azure/devops/cross-service/end-to-end-traceability?view=azure-devops)). | None. | Pipeline approvals only. | None for requirements. | Test Results Trend and requirement-quality widgets ([catalog](https://learn.microsoft.com/en-us/azure/devops/report/dashboards/widget-catalog)). | Through the widgets. | Familiar. Test Plans is an expensive add-on *(secondary)*. |
| **Jira + Xray / Zephyr** | Xray's Traceability Report runs requirement → tests → runs → defects ([Xray](https://confluence.getxray.app/display/XRAY31/Traceability+Report)). Zephyr has two-way traceability reports ([Zephyr](https://zephyrdocs.atlassian.net/wiki/spaces/ZFJ0500/pages/1061423301/Traceability)). | None. | None natively. | None. | Requirement coverage (OK, NOK, NOTRUN, UNCOVERED). | Xray: yes. **Zephyr Cloud's coverage report omits requirements with no tests**, a known user complaint ([SmartBear community](https://community.smartbear.com/discussions/zephyrscale/is-there-a-report-that-will-tell-me-what-requirements-in-jira-do-not-have-a-test/255142)). Xray users report status mismatches between views ([community](https://community.atlassian.com/t5/Jira-Software-discussions/Requirement-Test-Status-discrepancies-in-Jira-Xray-plug-in/m-p/1627199)). | Many settings change coverage results ([Xray](https://confluence.getxray.app/display/XRAY/Overall+Requirement+Coverage+Report)). |
| **Tuleap** (OSS) | A requirements → test executions matrix in Test Management, exportable to .docx ([Tuleap](https://www.tuleap.org/product/use-cases/compliance-traceability)). | None. | Document validation and approval workflows. | **Requirement baselines** tied to a release, compared "what changed since agreement" (one example: 70% changed) ([Tuleap](https://www.tuleap.org/product/features/requirement-baseline)). | Test campaigns. | Matrix. | Project-level baselines were still wanted ([G2](https://www.g2.com/products/tuleap/reviews)). |
| **OpenProject** (requirements side) | Typed relations only. | None. | Phase gates. | Baseline comparison of work-package tables. | Project status widget. | None. | Clean but generic. |

**Fits a solo developer plus an AI agent:**
1. **Suspect links with a one-click verdict** (codebeamer's badge and "X", DOORS' "still valid / leave suspect"). kanbanr already has the `--correction` / `--still-right` flags. Show them as two buttons with the changed upstream text as a diff.
2. **Review Center–style review sets** (Jama, codebeamer): a bounded set of items, each marked *approved* or *needs work*, with a progress bar. This maps to "confirm a batch of prepared evidence".
3. **A coverage status per requirement** (Xray's OK / NOK / NOTRUN / UNCOVERED). Always list UNCOVERED, the gap Zephyr is criticised for.
4. **Baseline at the cut** (Tuleap): the requirements agreed at candidate, compared with what shipped. In kanbanr this is a git tag diff, which costs almost nothing.
5. **Generated traceability export** (Tuleap's .docx, Polarion's Traceability Report) as evidence for ISO/CMMI-style discipline: a derived, regenerable view.

**Compliance bloat ruled out by the charter:**
- e-signatures with credential re-entry (21 CFR Part 11);
- signature objects per transition;
- reviewer-role matrices and N-of-M approver rules;
- licence-tier feature gating;
- streams and change-set configuration management, which duplicates git;
- variant and product-line management;
- dashboards assembled from Velocity widgets;
- audit report packs aimed at certification.

A git commit by the person's identity *is* the signature for kanbanr's purposes: evidence, not certification.

---

## 7. Project health and knowledge surfaces

| Tool | What the at-a-glance screen contains | How it links down |
|---|---|---|
| **Linear** | Project overview: description, milestones with %, health (on track / at risk / off track) from project updates, which agents can draft ([changelog](https://linear.app/changelog/2026-06-18-agent-assisted-project-updates)). The Insights side panel. | Milestone → filtered issues. Chart bar → filtered list. Scatter point → issue. |
| **Jira** | Summary view: status overview, priority breakdown, types of work, team workload, recent activity, all filterable by date range ([Atlassian](https://support.atlassian.com/jira-software-cloud/docs/what-is-the-summary-view/)). | Each widget → a filtered list. |
| **Azure DevOps** | Composable dashboards: cumulative flow, cycle and lead time, burndown, test results trend, query tiles ([catalog](https://learn.microsoft.com/en-us/azure/devops/report/dashboards/widget-catalog)). | Widget → query or report. |
| **OpenProject** | A fixed Overview (description, **project status with a free-text status note**, subitems, members, news, attributes, life-cycle timeline) plus a customisable Dashboard tab ([docs](https://openproject.org/docs/user-guide/project-overview), [status](https://www.openproject.org/docs/user-guide/projects/project-status/)). | Widget → work-package table. |
| **Polarion / Jama / codebeamer** | LiveReport pages, Jama dashboards, codebeamer reports. Typical contents: requirement coverage %, test-run pass rate, open suspects, review progress ([Polarion](https://docs.plm.automation.siemens.com/content/polarion/20/help/en_US/user_and_administration_help/user_guide/polarion_for_testing_and_quality_assurance/report_testing_status_and_results.html)). | Coverage % → trace report → item. |
| **Plane** | Analytics at workspace, project, cycle and module level. Intake widgets: accepted vs declined, time to decide, aging ([docs](https://docs.plane.so/analytics)). | Widget → filtered list. |
| **Backstage ADR plugin** | An ADR tab per component listing title, status and date (MADR format), with ADRs searchable across components ([npm](https://npmjs.com/package/@backstage-community/plugin-adr), [Roadie](https://roadie.io/docs/integrations/adr/)). | Component → its ADRs → ADR page. |
| **Log4brains** | A static ADR site with a timeline menu, search and metadata taken from git logs ([GitHub](https://github.com/thomvaill/log4brains/)). | Timeline → ADR, with supersedes links. |
| **Wiki integration** | Taiga's per-project wiki ([Taiga](https://resources.taiga.io/features/reporting/)), GitLab and Azure DevOps wikis, Jira with Confluence. | Usually *only* by manual link. None shows doc drift. |

**What a kanbanr project overview should show first** (top to bottom, each line a link to the detail):
1. **Waiting for you**: the count of decisions by type, linking to Review (Linear's inbox count, Jama's review progress).
2. **Now**: the current sprint with its burnup and days left, the release candidate and its gate status, and the next milestone with % (Linear's cycle and yellow diamond, Azure DevOps' check list).
3. **Health in one line each**, all derived:
   - requirements covered, uncovered and failing (Xray's buckets);
   - suspect or drifted docs (codebeamer's badges);
   - defects open and their trend;
   - chores versus features.
   OpenProject's status note is the model: here Claude drafts it and the person can see when it was last updated.
4. **Recent decisions and ADRs**: a Log4brains-style timeline of the last 5 ADRs, ratifications and releases.
5. **Knowledge**: docs folded or stale, guides, and the latest retro headline. Zachman/TOGAF coverage appears as a small grid that links to the gaps.
6. **Trends behind a disclosure**: cycle time p50/p85 and a cumulative flow diagram (Linear Insights). Keep these one click away, not on the first screen.

---

## 8. Completeness matrix

Legend: **P** present · **p** partial · **–** absent · **?** unknown for kanbanr. "ADO" is Azure DevOps. Height is excluded (defunct); Focalboard appears as a near-floor reference.

### 8a. Planning, decisions, process, UX

| Capability | kanbanr | Linear | Jira+Plans | GitHub Proj | GitLab | ADO | Shortcut | YouTrack | Plane | OpenProject | Taiga | Focalboard |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sprints/cycles with current-focus default | P | P | P | p | P | P | P | P | P | P | P | – |
| Auto-rollover of unfinished work | ? | P | p | – | P | – | – | – | p | – | – | – |
| Burndown/burnup per sprint | p (burndown) | P | P | p | P | P | p | P | P | p | P | – |
| Interactive timeline (zoom, drag, today line) | – (static Mermaid) | P | P | P | P | P | P | P | P | P | – | – |
| Dependencies drawn on timeline | P (DAG, critical path) | P | P | – | p | P | – | P | p | P | – | – |
| Critical path | P | – | – | – | – | – | – | – | – | – | – | – |
| Capacity / load on plan | ? | P | P | – | – | p | – | P | – | – | – | – |
| Release stages (candidate→prod) | P | P | p | p | P | P | – | – | – | – | – | – |
| Generated release notes | P | P | p | P | P | – | – | – | – | – | – | – |
| Release warnings (data disagrees) | p (gates) | – | P | – | p | p | – | – | – | – | – | – |
| Milestones with % and "next" highlight | p | P | p | p | p | p | P | – | p | p | p | – |
| Phase gates / go-no-go | P | – | – | – | – | P (checks) | – | – | p | P | – | – |
| Decision inbox grouped by type | P | P (triage) | p | – | p | p | – | – | P (intake) | – | – | – |
| One-key verdicts | – | P | – | – | p (/approve) | – | – | – | – | – | – | – |
| Bulk confirm with selectable diff | p (batch confirm) | p | P (Plans) | – | – | – | – | – | – | – | – | – |
| Evidence shown with the decision | P (prepared) | p | p | p | P | P | – | – | – | – | – | – |
| "Why blocked" explanation | ? | – | p | – | P | P | – | – | P | – | – | – |
| Snooze / defer a decision | ? | P | – | – | – | p (timeout) | – | – | – | – | – | – |
| Workflow diagram | P | – | P | – | p | p | – | P | P | p | – | – |
| Live run drawn over the process | ? | – | – | P (Actions) | P | P | – | – | – | P (lifecycle) | – | – |
| Command palette | – | P | p | P | p | – | p | P | P | – | – | – |
| Keyboard navigation | – | P | p | P | p | p | p | P | P | – | – | – |
| Shareable filtered views (URL) | p | P | P | P | P | P | p | P | P | P | p | p |
| Empty states aimed at the real path | p (says run CLI) | P | p | P | p | p | P | p | P | p | p | p |
| Instant load / local data | P (local files) | P | – | p | – | – | p | p | p | – | – | p |
| Cycle-time / lead-time charts | ? | P | P | – | P | P | p | P | P | – | p | – |
| Cumulative flow | ? | P | P | – | P | P | – | P | p | – | P | – |
| Project health status + note | P (Status page) | P | p | P (status updates) | p | – | – | – | p | P | – | – |
| AI agent as first-class actor | P | P | p | p | p | – | – | – | p | – | – | – |

### 8b. Traceability and knowledge

| Capability | kanbanr | Polarion | Jama | DOORS/ELM | codebeamer | Helix ALM | ADO+Test Plans | Jira+Xray | Tuleap | OpenProject | Linear | GitLab |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Requirement → test link | P | P | P | P | P | P | P | P | P | – | – | p |
| Coverage buckets (uncovered/not run/fail) | ? | P | P | P | P | P | p | P | P | – | – | – |
| Traceability matrix view | ? | P | P | P | P | P | P | P | P | – | – | – |
| Suspect / drift flags | P (docs) | P | P | P | P | P | – | – | – | – | – | – |
| Suspect on docs/ADRs | P | – | – | – | – | – | – | – | – | – | – | – |
| Review sets with progress | p | P | P | P | P | p | – | – | p | – | p (Reviews) | P (MR) |
| E-signature | – (by design) | P | P | P | P | P | – | – | p | – | – | – |
| Baselines and compare | p (git) | P | P | P | P | P | – | – | P | P | – | – |
| Code line → requirement → goal | P | – | – | – | – | – | p | p | p | – | p | p |
| ADR register | P | – | – | – | – | – | – | – | – | – | – | – |
| Architecture views / framework coverage | P (Zachman/TOGAF) | p | p | p | p | – | – | – | – | – | – | – |
| Git-backed whole-project audit trail | P | – | – | – | – | – | – | – | – | – | – | p |
| Docs/wiki integrated | P | P | p | p | P | – | P | p | P | P | P | P |
| Project health dashboard | p (Status) | P | P | P | P | P | P | P | p | P | P | p |
| Low weight / solo-friendly | P | – | – | – | – | – | p | p | p | p | P | p |

---

## 9. Ten highest-value gaps for kanbanr, ranked across all tools

These are ranked by adoption impact for one developer plus Claude. Each suggestion keeps the monitor read-only except for the person's own decisions.

1. **A project overview that leads with "waiting for you" and "now"** (best: Linear project overview with Insights; Jira summary view). Make the project landing page section 7's stack: the decisions count, the current sprint/release/milestone, one-line health, recent ADRs. Everything is derived and every number is a link.
2. **An interactive Plan timeline** (best: Linear timeline; YouTrack Gantt). Replace the static Mermaid render with a client-drawn timeline: zoom week/month/quarter, a today line, sprints as a background band, releases and milestones as diamonds, dependency arrows, the critical path kept. Read-only: rescheduling is a "tell Claude" link that pre-fills the request.
3. **Fast, keyboard-driven Review** (best: Linear Triage). Use j/k to move, one key per verdict (approve, send back, snooze), Enter to open evidence, and a Cmd-K palette for jumping between pages. These are the only writes, so they should be the fastest ones.
4. **Prepared evidence as a selectable diff with "confirm selected"** (best: Jira Plans "Review changes"; Azure DevOps per-check results). Each prepared item shows a before/after and its checks as ✓/✗ rows, with a checkbox. The person confirms several at once in one git commit.
5. **Coverage buckets per requirement and release** (best: Xray). Use OK / failing / not run / **uncovered** counts on Feature, Release and Overview. Always list the uncovered ones, the gap Zephyr is faulted for, with a link to the requirement.
6. **A live gate track on Releases and Workflow** (best: Azure DevOps stages with checks; GitLab pipeline graph). Draw candidate → main → production as stages, with each gate's state, evidence and reason when blocked. Promote and cut stay buttons only where the gate passes, as GitLab marks rules that cannot be met.
7. **Suspect-link review with one-click verdicts** (best: codebeamer; DOORS link validity). Show drifted docs/specs with the upstream change as a diff and two buttons, "still right" and "needs correction". The second sends a request to Claude.
8. **Insights panel: cycle time, cumulative flow, burnup, defect trend** (best: Linear Insights percentiles; Azure DevOps widgets). Add a collapsible panel on Board, Plan and Overview. All of it is derived from the history files, with CSV export, consistent with "raw data is never discarded".
9. **Shareable, URL-encoded views and empty states written for Claude** (best: Linear, GitHub). Put filters, grouping and zoom in the query string. Empty states should say "Ask Claude to …" with a copyable prompt, not `kanbanr project init`.
10. **A baseline compare at the cut** (best: Tuleap requirement baselines; OpenProject baseline comparison). On Releases, add "since candidate": requirements and specs added, changed or removed, computed from the git tag. It shows the frozen scope held, and costs nothing beyond a diff.

## 10. What not to copy

- **Inline editing and drag-to-reschedule as writes** (Linear, GitHub, YouTrack). These break single-writer. Drag can at most draft a request to Claude.
- **Real-time multi-user sync engines, presence and conflict resolution** (Linear). kanbanr's data is already local, so the speed comes from preloading, not syncing.
- **Plans-style sandboxes stored server-side** (Jira Plans). Git branches already are the sandbox.
- **Role-based approver rules, N-of-M approvals, reviewer rotations and triage on-call** (Jira Service Management, GitHub's 6 reviewers, Linear triage responsibility, PagerDuty hooks). The bar is one person.
- **E-signatures with credential re-entry, Part 11 signature objects, and audit report packs** (Polarion, Jama, Helix). The person's git commit is the evidence, and certification is out of scope.
- **Streams and change-set configuration management, variants and product lines** (DOORS/ELM, Polarion). These duplicate git and target enterprise scale.
- **Composable widget dashboards and report scripting** (Azure DevOps, Polarion Velocity LiveReports). Use one opinionated derived overview, not a dashboard builder.
- **Licence-tier gating of planning features** (Jira Premium for Plans, Linear Business for Insights and Triage rules, OpenProject Enterprise baselines). Not applicable, and a reminder not to hide discipline features behind "advanced".
- **Capacity planning by team and workload charts per member** (Jira Plans, Jira summary). There is one developer. At most, show the agent's queue against the person's queue.
- **Portfolio scenarios and cross-team plans** (Jira Plans, Azure DevOps Delivery Plans across teams). Enterprise PM is out of scope.
- **Becoming "AI-first" at the expense of being a system of record** (Height, which shut down). kanbanr's value is the durable record; the agent is how it gets kept current.
