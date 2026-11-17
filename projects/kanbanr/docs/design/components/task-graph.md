---
title: The task graph
items:
- FTR-060
adrs:
- ADR-0002
covers:
- how
- what
- who
---

# The task graph

Built in [FTR-060](/p/kanbanr/feature/FTR-060). Tasks record the tasks they wait on, the files
they write and read, and an estimate in agent-hours. From those, kanbanr derives which tasks are
free to start, proposes conflict-free lanes for several build agents, lets a build scope cover one
task on its own branch, and names a task whose commits touched files it did not declare. The
graph and the scope that works a task are derived, never stored
([ADR-0002](/p/kanbanr/docs/file/decisions/0002-the-traceability-view-is-derived-never-s.md)).
[FTR-061](/p/kanbanr/feature/FTR-061)'s plan and [FTR-062](/p/kanbanr/feature/FTR-062)'s build
and merge queues read it.

## Where it lives

| Module | What it does |
|---|---|
| `kanbanr-core/src/taskgraph.rs` | `TaskId` (`project:CODE/TL-001/T3`, `local()` = `CODE/TL-001/T3`), `parse_task_ref`, `TaskNode`, `TaskGraph::build`, `validate_task`, `readiness`, `critical_path`, `chain_h`, `overlaps`, `Wait`, `ReadyTask`, `WaitingTask`, `TaskReadiness`, and `issues` (doctor's warning for a task ref that no longer resolves) |
| `kanbanr-core/src/designtasks.rs` | `parse` reads a spec's `Implementation tasks` into `DesignTask`s; `resolve` turns `CODE T<n>` into the one list holding that key; `compare` returns each task with `New`, `Changed(fields)` or `Unchanged`, and the board keys the Design does not name; `batch_ops` builds the batch (`todo.add`, `task.add`, `task.edit`, never `task.state`) |
| `kanbanr-core/src/store.rs` | `TaskFields` (each field `None` to leave, empty to clear); `add_task(…, fields)` and `edit_task`, which validate paths, the estimate (> 0) and the refs through `TaskGraph::build` + `validate_task` before writing; a Completed task may still be edited |
| `kanbanr-core/src/agentscope.rs` | task scopes (`IssueRequest.task`, `Scope.task`, `Requested.task`, `resolve_task`), `Footprint` and `footprints`, fed to `drift_issues` |
| `kanbanr-core/src/scm.rs`, `coderepo.rs` | `task_branch_for`, `task_of_branch` (parses a `--tl-001-t<n>` suffix, `T<n>` keys only), `commit_paths` (`git diff-tree --name-only --no-renames -r -z`) |
| `kanbanr-core/src/batch.rs`, `dispatch.rs` | `TaskAdd`'s new fields, `task.edit`; `POST …/tasks`, `PATCH …/todos/{t}/tasks/{k}`, `GET /projects/{p}/ready/tasks?lanes=N` (in the public OpenAPI document) |
| `kanbanr-cli/src/main.rs` | `task add|edit` flags, `task list` columns, `ready --tasks [--lanes N]`, `scope issue build <CODE> --task T<n>`, `scope drift`'s footprint lines, `todo from-design <CODE> [--todo TL-n] [--apply]` |

## The data

On a `Task`, each skipped when empty: `depends_on` (refs), `writes` and `reads`
(repository-relative, `/`-separated, no `..`, not absolute, no leading `./`; a folder ends in `/`),
`estimate_h` (agent-hours, more than 0). `ProjectConfig.tasks.append_only` (default
`["CHANGELOG.md"]`) lists files every item appends to, which never conflict. `Scope.task`
(`"TL-001/T3"`) names the one task a build scope covers. An older binary keeps all of them in
`extra`, and enforces a task scope as item-wide. See
[Data model](/p/kanbanr/docs/file/design/data-model.md).

A ref is `T3` (this list), `TL-002/T3` (this item), `CODE/TL-001/T3` or
`project:CODE/TL-001/T3`; `CODE/T3` is refused (it is a requirement in `Refs:` grammar). Values are
trimmed, duplicates dropped in order; another item's ref is stored as `CODE/TL-001/T3`.

## The rules

- **Item edges are refined by task edges.** When item B depends on item A and no task of B names a
  task of A, every task of B waits on every task of A (implicit edges); when one does, only the
  named edges apply. A terminal A counts all its tasks as Completed. An unknown ref or a cycle is
  refused (`UnknownDependency`, `DependencyCycle` naming `A -> B -> A`), and the board file is not
  changed.
- **Ready**, for a task Not started, with every reason reported in this order: its item is not at
  the build stage (or not live work where there is none); a dependency is not Completed; a running
  task's writes overlap its writes; it has no writes and another task of its item is running. No
  reason, ready. Running tasks are listed apart.
- **Overlap is by path.** Equal, or one ends in `/` and the other starts with it; append-only files
  excluded. A running task with no footprint conflicts with every task of its own item; across
  items it does not.
- **Critical path and lanes.** The critical path is the longest chain of open tasks by `estimate_h`
  (1.0 h when absent, Completed 0), ties by the smaller id; `chain_h` is a task's weight plus the
  longest chain of its dependants. `--lanes N` sorts the ready set by (critical, `chain_h`, id) and
  takes each task that overlaps neither the running set nor what it took, at most one
  unknown-footprint task per item.
- **A task scope.** `scope issue build <CODE> --task T<n>` refuses a Completed task, a task with an
  open dependency (naming it), a task whose writes overlap a live task scope's (naming scope and
  paths), a second live scope on the same task, a design scope with `--task`, and an item with a
  live item-wide build scope; an item-wide build scope is refused while a task scope is live. Its
  branch is `<item-branch>--<todo>-<key>`, lower-cased (`feat/FTR-060-tasks-carry--tl-001-t3`), made
  from the item branch's tip; `item_branch` ignores task branches. `check` lets it set only its own
  task's state.
- **Footprints.** A task's commits are the non-merge commits on its item and task branches, off
  every line, whose `Agent-Scope` names a scope for that task or whose `Refs:` name it. Touched
  paths not covered by `writes` are undeclared (append-only files are not exempt here); `writes`
  no commit touched are untouched, once the task is Completed. A task with no commits off the
  lines is skipped. `scope drift` prints "FTR-060/TL-001/T3 touched api/…/batch.rs, not in its
  files" and `git doctor` warns; `scope drift --json` is unchanged.
- **From the Design.** `todo from-design` finds `Implementation tasks` (any level), one task per
  top-level `- **T<n>**`, with `Writes:`, `Reads:`, `Depends on …` and an estimate in the trailing
  `[…]` tag; the text keeps its Depends/Writes tail, cut at a word before 160 characters. The dry
  run prints new, changed and unchanged; `--apply` writes them in one commit, never a state, and a
  board task the Design does not name is listed, not deleted. A new list gets the next list code.

## Budget

Graph, ready and four lanes on 3,000 tasks: 100 ms in a release build, 400 ms in a debug build,
printed either way (`taskgraph::tests::ready_and_lanes_stay_within_budget_on_3000_tasks`).
`ready --tasks` reads item files through `load_meta` only, never specs.
