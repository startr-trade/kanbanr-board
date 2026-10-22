# make ci's board check trips on an agent's scoped progress writes

## Why
The v0.3.0 release gate (22 Oct 2026) passed 69 of 70 checks; the 70th, "the real board did not
move during the run", failed on 8 board commits made meanwhile by the FEAT-217 build agent: task
states and test results on its own item, each carrying `Agent-Scope: SC-004 (build, by the agent
for FEAT-217)`. The check exists to catch a test reaching the real board. FEAT-198 already lets a
person's verdicts through; an agent's writes under a scope are the same kind of deliberate,
attributed record, and the board now expects them to happen while work runs (FEAT-214).

## Design

### Where
`scripts/ci_local.py` (the board check at the end of `main()`) and
`scripts/tests/test_ci_local.py`. No Rust, no board format change, no dependency.

### Signatures
- `def scoped_write(board: Path, sha: str, files: list[str], subject: str, body: str) -> str | None`:
  the scope id (`SC-004`) when the commit is an allowed agent write, else None. Allowed when all hold:
  1. the body has a trailer line `Agent-Scope: SC-<n> …`;
  2. `projects/<p>/scopes.yaml`, read **at that commit** (`git show <sha>:projects/<p>/scopes.yaml`),
     has that id with `role: build`; `<p>` is the one project every file is under;
  3. the scope was active at the commit's committer time: `claimed_at` (or `issued_at`), cut to
     the whole second as a commit's time is, ≤ time < the earlier of `expires_at` and `revoked_at`
     (RFC 3339, compared as UTC datetimes);
  4. the subject starts with `update task ` and names `(<item>/`, starts with `test ` and contains
     ` of <item>/R-`, or is `record <n> test result(s) from a run` (the subjects kanbanr writes for
     `task state`, `test` and a recorded run);
  5. every file is `projects/<p>/features/<status>/<item>.yaml`, `projects/<p>/activity/*`,
     `projects/<p>/events/*` or `projects/<p>/index.yaml`.
  The scopes file is read with PyYAML, which the script already uses for the workflows.
  Checked against the real board: all 52 scoped agent writes and 12 scope acts so far pass.
- `def verdict_only(...)` is renamed `allowed_during_run(board, before, after) -> list[str] | None`:
  each new commit must be a verdict (as now) or a scoped write; it returns lines `verdict: <subject>`
  or `SC-004 for FEAT-217: <subject>`; None as now when any is neither or history was rewritten.
- `main()` reports `the real board took N verdict(s) and M agent write(s) during the run`, and the
  self-test step is renamed "make ci: verdicts and agents' scoped writes on the board are told apart
  from other changes".

### Failure handling
Anything unreadable (no scopes file at that commit, a malformed time, a trailer without an id) is
not allowed: the check fails as before, so a doubtful commit is shown to a person, never let through.

### Test plan
| Req | Test |
|---|---|
| R-1 | `scripts/tests/test_ci_local.py::test_scoped_agent_writes_pass`: a scope issued and claimed, then task and test updates under it (feature file, activity, index), mixed with a verdict, all pass and are listed by scope |
| R-2 | `scripts/tests/test_ci_local.py::test_agent_writes_outside_their_scope_fail`: each fails — unknown scope; after revoke; after expiry; a design scope; another item's file; a docs file; a `move` subject |

### Implementation tasks
1. `scoped_write` and its scopes reader; `allowed_during_run` replacing `verdict_only`; `main()`
   report and step name. Files: scripts/ci_local.py. Tests: both above. Depends on: none.
2. Docs: contributing.md's board-check sentence names agents' scoped writes too; CHANGELOG and its
   book copy under [Unreleased] › Fixed. Depends on 1.

### Decided (22 Oct 2026, in the session dialog)
- The coordinator's own scope commits during a run pass as verdicts: subjects starting
  `issue agent scope `, `claim agent scope ` or `revoke agent scope `, touching only
  `projects/<p>/scopes.yaml`, activity and events. Added to `VERDICT_SUBJECTS`, with
  `scopes.yaml` allowed for those subjects only; covered in `test_scoped_agent_writes_pass`.

### Affects docs
No board doc covers `make ci`. In the repository's book: `docs/src/project/contributing.md` (the
board-check sentence) and `docs/src/project/changelog.md` with `CHANGELOG.md`.
