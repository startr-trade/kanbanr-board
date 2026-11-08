# kanbanr and the fifteen factors: a review from two perspectives

6 Nov 2026, rows and gaps updated 8 Nov 2026 against v0.5.0 (released) and the v0.6.0 sprint branch (built, not released). The fifteen factors are 12factor.net's twelve, plus API first, telemetry, and
authentication and authorization (Hoffman, *Beyond the Twelve-Factor App*). kanbanr is a local
command-line tool with an optional local monitor, so some factors apply as written and some don't.

## 1. kanbanr using the factors for itself

The first review read the code at the sprint tip (`sprint/SP-002`, 8096453) on 6 Nov. Nothing was run. The rows below say what is true on 8 Nov. **Released** means in tag v0.5.0; **v0.5.1 candidate** means merged into `release/v0.5.1` and not yet released; **v0.6.0 (built, not released)** means merged into `sprint/SP-002`; **in progress** means the item's own branch holds it and it is not yet merged.

| # | Factor | Verdict | What is there | Gap |
|---|---|---|---|---|
| 1 | Codebase | meets | One repository, one binary; the monitor is embedded | — |
| 2 | Dependencies | meets in v0.6.0 (built, not released); partly in v0.5.0 | Lock files committed; `make audit` (cargo deny, cargo audit, npm audit) runs in CI and fails it; checksums published. v0.5.0 cleared the open advisories ([MNT-005](/p/kanbanr/feature/MNT-005), released). v0.6.0 (built, not released): every cargo build in CI, release, Docker and the Makefile passes `--locked`, installs use `npm ci`, a CI check fails on either slip, two SBOM files and a build-provenance attestation come with each release, and `api/deny.toml` carries no advisory exception ([MNT-004](/p/kanbanr/feature/MNT-004)) | In v0.5.0 and earlier, release and install builds lacked `--locked`, `npm install` was used in the Dockerfile and Makefile, and there was no SBOM or provenance. Until v0.6.0 is released these gaps stand for installed releases |
| 3 | Config | partly | Environment variables and board config; schema checked on load; the mirror borrows `gh`'s login and keeps no token. [DEF-026](/p/kanbanr/feature/DEF-026) (in progress, on its branch, not merged) checks the new write-related settings once, at start, and a bad value stops the start and is named | Other environment values are not checked at start (a bad bind address is found only when binding fails) |
| 4 | Backing services | meets | The git remote is plain git config; `gh` is swappable (`KANBANR_GH`); webhooks are injected | — |
| 5 | Build, release, run | meets in v0.6.0 (built, not released); partly in v0.5.0 | A tag builds once per target; the release job checks that the commit is on main, that CI passed and that notes exist, and that `--version` names the commit. The Rust toolchain is pinned in `rust-toolchain.toml` and the Docker build pins the same version. v0.6.0 (built, not released): builds use `--locked`, and each release asset and image carries a provenance attestation ([MNT-004](/p/kanbanr/feature/MNT-004)) | Whether release assets can be re-uploaded is unconfirmed. In v0.5.0 builds were not `--locked` |
| 6 | Processes | meets | The monitor rereads the folder per request; it has no sessions or tokens | — |
| 7 | Port binding | partly; meets once [DEF-026](/p/kanbanr/feature/DEF-026) is merged and released | 127.0.0.1:8080 by default; `--bind` and `KANBANR_BIND`. [DEF-026](/p/kanbanr/feature/DEF-026) (in progress, on its branch, not merged): a monitor with writes on refuses to start on an address other machines can reach unless the person accepts it with `--allow-remote-writes` or `KANBANR_ALLOW_REMOTE_WRITES`, and prints a warning when they do. [DEF-032](/p/kanbanr/feature/DEF-032) (v0.5.1 candidate, not released): the monitor answers its own page when its port is published as another, as in the Docker setup | Until DEF-026 is released, binding to a non-local address with writes on has no guard or warning |
| 8 | Concurrency | meets, in its local form | An exclusive file lock serialises every writer (CLI, monitor, migrate) | The lock never times out; reads take no lock |
| 9 | Disposability | **gap** | A failed batch rolls back | Board files are still written in place (`std::fs::write`), so a crash or kill mid-write can leave a truncated YAML file; the monitor has no graceful shutdown. [DEF-025](/p/kanbanr/feature/DEF-025) is planned for v0.6.0 and not built |
| 10 | Dev/prod parity | meets | Tests are fenced to temporary boards; one binary everywhere | A UI folder override is a second path (minor) |
| 11 | Logs | partly | Everything goes to stderr as an event stream; no log files | Unstructured, no levels or timestamps; request query strings are logged |
| 12 | Admin processes | meets | `doctor`, `migrate`, `sync`, `mirror` are one-off commands; an old board is migrated explicitly, never on read | — |
| 13 | API first | partly | The OpenAPI document is committed and a test compares it with what the server serves; the CLI and the monitor share one dispatch | The write routes aren't in the document (none of its 32 paths is a write route, checked 8 Nov) |
| 14 | Telemetry | partly, enough for a local tool | `/healthz`, `/api/meta`, retro cycle times | No metrics or traces; none needed now |
| 15 | Authentication and authorization | partly | Agent scopes fail closed and are enforced by hooks and by the write path. The monitor answers only its own page and the hosts it is bound to, gives other origins no read access, and takes a write only with the page's per-run token and a matching origin ([DEF-024](/p/kanbanr/feature/DEF-024), released in v0.5.0). [DEF-032](/p/kanbanr/feature/DEF-032) (v0.5.1 candidate, not released) fixes the monitor refusing its own page when the port is published as another. [DEF-026](/p/kanbanr/feature/DEF-026) (in progress, not merged) adds the start-up refusal described under factor 7 and lets a monitor behind a TLS proxy name the origins it takes writes from | Reaching the monitor from another machine is guarded only once DEF-026 is released; the monitor is not an authentication system, and any proxy in front of it must authenticate |

### Gaps, by risk

1. **Non-local bind with writes on (factor 7):** [DEF-026](/p/kanbanr/feature/DEF-026), v0.6.0, in progress (built on its branch, not merged, not released). [DEF-032](/p/kanbanr/feature/DEF-032), the container port fix, is a v0.5.1 candidate and not released.
2. **Board writes aren't atomic (factor 9):** [DEF-025](/p/kanbanr/feature/DEF-025), v0.6.0, planned and not built. This is now the highest open gap.
3. **Supply chain (factors 2, 5):** [MNT-004](/p/kanbanr/feature/MNT-004), v0.6.0 (built, not released): locked builds, SBOMs and provenance. Advisories were cleared in v0.5.0 ([MNT-005](/p/kanbanr/feature/MNT-005)). What remains is that releases up to v0.5.0 lack the SBOM and provenance, and whether release assets can be re-uploaded is unconfirmed.
4. **Graceful shutdown (factor 9),** unstructured logs (11), environment validated at start (3, partly met by DEF-026 for the write settings), a lock timeout (8), write routes in the OpenAPI document (13): low.

Closed since the first review: **the monitor accepts requests from other origins (factor 15)**, [DEF-024](/p/kanbanr/feature/DEF-024), released in v0.5.0.

## 2. Helping a tracked project follow the factors

This is guidance, not certification: the charter already rules out audit-compliance tooling. kanbanr
scores nothing and issues no verdict on a project. It points each design in the right direction and
makes the reasoning visible. kanbanr can't see a project's code. What it can do is make the factors part of what the project
commits to, how each item is designed and verified, and how it is released. katalogr, which reads
code, supplies the evidence.

**Entry point: one setup question.** "Will this project follow the fifteen factors?" If yes:

1. **The charter records the commitment.** Claude drafts which factors apply; a factor that doesn't
   fit says why (a command-line tool: concurrency doesn't apply). The user confirms it once with the
   rest of the charter.
2. **A board doc keeps one row per factor:** the commitment, how the project keeps it, and the
   evidence. Claude drafts it; an existing coverage rule keeps it linked to the items that touch
   each factor.
3. **The design stage asks which factors a change touches.** Each touched factor gets a quality
   requirement with a test, or a stated reason it doesn't apply. Requirements can carry factor tags
   beside their ISO 25010 tags, so "which tests prove factor 3?" has an answer. "Doesn't apply,
   because …" is always an acceptable answer. A project that wants it enforced can require the
   new `factors` check at a stage; nothing requires it by default.
4. **Releases follow build, release, run.** The tag names one build; each environment is a stage
   the same build passes through ([FTR-026](/p/kanbanr/feature/FTR-026),
   [ADR-0017](/p/kanbanr/docs/file/decisions/0017-shipping-is-recorded-as-the-user-s-confi.md)).
   The Releases page says config differs per environment, never per build.
5. **With katalogr linked,** a design review shows hints, not pass or fail: code evidence for the factors a change touches:
   connection strings or secrets in code, console writes outside the logger, a committed API spec
   that doesn't match the routes, the ports a service binds, health and telemetry endpoints. This is
   a new contract capability on katalogr's side, so the contract version rises and the link stays optional.
6. **doctor reminds, once,** when a design touches a committed factor and doesn't say how it keeps it. There is no score, no percentage and no badge.

7. **Agents get the factors in their brief.** The skill tells Claude to use the project's committed
   factors in every design it writes: a `### Factors` subsection in the item's Design, naming each
   factor the change touches, how it is kept, and the test that proves it. `kanbanr scope issue`
   adds the project's commitments, one rule per factor, to the brief it prints, so a sub-agent gets
   them without the coordinator copying them in. Examples:
   - config (3): read it from the environment or the project's config, never a literal;
   - backing services (4): attach by URL, so swapping the service changes no code;
   - processes (6): keep no state in memory that a restart loses;
   - disposability (9): write files atomically (temporary file, then rename); handle SIGTERM;
   - logs (11): write events to stdout or stderr through the logger, never to your own log file;
   - API first (13): change the API document first, then the code; the contract test must stay green;
   - security (15): no secret in code or logs; check who is calling before you write.
   The design-review sign-off is where a person checks the subsection; with katalogr linked, its
   evidence is shown beside it. A sub-agent that can't keep a factor stops and reports, as it does
   for any design question.

A project that says no sees nothing new, and can say "we'll follow the fifteen factors" later.

### Cost, roughly

| Part | Size | Depends on |
|---|---|---|
| Setup question, charter commitment, the board doc drafted by Claude | small | FTR-022 (setup) |
| Factor tags on requirements, the `factors` check, doctor warning | medium | — |
| Release stages per environment | built in v0.6.0 (not released) | [FTR-026](/p/kanbanr/feature/FTR-026) |
| katalogr evidence and the contract capability | large, on both boards | katalogr v0.1.0, the MS-010 link |

## 3. What was decided (6 Nov 2026)

- [DEF-024](/p/kanbanr/feature/DEF-024) in v0.5.0, before its candidate; it shipped on 7 Nov 2026 and its details are on the item.
- [DEF-025](/p/kanbanr/feature/DEF-025), [DEF-026](/p/kanbanr/feature/DEF-026) and [MNT-004](/p/kanbanr/feature/MNT-004) in v0.6.0; the low-risk gaps stay here.
- Guiding projects: [FTR-027](/p/kanbanr/feature/FTR-027) in v0.7.0, beside the system view, with katalogr's part on its own board behind its v0.1.0.
- kanbanr's own agents already get the rules: the build and design briefs carry a factors section, and each design names the factors it touches.

