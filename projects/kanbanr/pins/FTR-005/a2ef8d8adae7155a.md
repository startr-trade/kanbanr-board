# A content catalog and project facts

## Why
Notations are means: a project needs a clear list of what contents it must have, by question and perspective. The language, runtime and production environment change that list.

## Scope
A catalog row says what a content answers, for whom, in which notation, from which source and with which drift protection. Setup asks for language, runtime, production environment and needed views. A row that does not apply is marked so, with why.

Raised by the maintainer in the design discussion of 3 Nov 2026. Requirements are in the definition; the design follows.

## Where this sits in the milestone
[MS-010](/p/kanbanr/milestone/MS-010) builds the system view in a chain. This item gives the chain its **list**: the catalog says what the system view is made of, and the facts record says which of it this project needs. The items after it fill, pin, review and render that list:

- [FTR-003](/p/kanbanr/feature/FTR-003) computes a view from position, board and the **facts record**; this item gives the facts record a content revision for the view ID's facts part.
- [FTR-004](/p/kanbanr/feature/FTR-004) reads docs at a position; a catalog row whose source is a repository doc is read through it once it lands (until then, from the working tree).
- [FTR-006](/p/kanbanr/feature/FTR-006) pins the catalog's system-level rows as the system baseline, and names the rows an item's design changes.
- [FTR-007](/p/kanbanr/feature/FTR-007) shows a change beside the current view; the rows are what it compares.
- [FTR-008](/p/kanbanr/feature/FTR-008) turns a realized design into generated, enforced or linked content: the three source kinds a row has.
- [FTR-014](/p/kanbanr/feature/FTR-014) renders the catalog as the atlas: perspectives as rows, questions as columns; a row's `answers` and `for` are the cells it fills.
- [FTR-033](/p/kanbanr/feature/FTR-033) asks the practice profile's areas at setup and first need, after this item's facts are set; its `project-kind`, `stack` and `runs-where` areas read this item's facts as detected answers (a `Detect::Fact` entry), so the person confirms rather than answers twice. Letting an accepted baseline answer add or remove catalog rows is a follow-up item; neither FTR-033 nor this item builds it in v0.8.0.
- [MNT-003](/p/kanbanr/feature/MNT-003) fills the catalog for kanbanr itself; [MNT-002](/p/kanbanr/feature/MNT-002) gives repository docs their home in `docs/system`.

## Design

**What exists.** The board already holds three cross-cutting views as docs and rules, each kept by a different mechanism: an item names the board docs it changes in `affects_docs` and `docs_updated` checks they changed ([FEAT-180](/p/kanbanr/feature/FEAT-180), `readiness::docs_updated_gaps` in `api/crates/kanbanr-core/src/readiness.rs`); coverage rules say which doc must reference every item, ADR or component doc ([FEAT-197](/p/kanbanr/feature/FEAT-197), `coverage::Snapshot` in `coverage.rs`, `ProjectConfig.coverage`); the Zachman matrix is derived from definitions (`trace::zachman`, `GET /projects/{p}/zachman`); drift flags name texts that fell behind the code ([FTR-013](/p/kanbanr/feature/FTR-013), `docdrift.rs`); `docsbuilt::evaluate` reads the docs a Design lists under **Affects docs**, board and repository ([DEF-033](/p/kanbanr/feature/DEF-033), [DEF-046](/p/kanbanr/feature/DEF-046)). Project-level records live as YAML side files beside the config, each with a loader that treats an absent file as "none" and a route pair: `charter.rs` (`charter.yaml`, `GET/PUT /projects/{p}/charter`), `decisions.rs`, `releases.rs`. `kanbanr where --json` already reads the folder's manifests for `suggested_description` (`project::suggested_description`) and lists what setup must ask in `ask_the_user` (`project::setup_questions`). Nothing says **what** a project must document: the skill's living-docs section names a fixed folder (`architecture/overview.md`, `components/`, `zachman.md`) for every project, whatever it is, and nothing marks a content as not needed with a reason.

**Where.** Docs paths are `docs/guide/…`: [MNT-002](/p/kanbanr/feature/MNT-002)'s move from `docs/src` lands on day 1 of the sprint, before any other branch is cut.
- `api/crates/kanbanr-core/src/facts.rs` (new): the project facts, its vocabulary, revision, load and save.
- `api/crates/kanbanr-core/src/catalog.rs` (new): rows, the starter, validation, applicability, the derived status, `views_changed`.
- `api/crates/kanbanr-core/presets/catalog.yaml` (new): the starter catalog, `include_str!`-ed.
- `api/crates/kanbanr-core/src/views.rs`: `project_facts` reads the facts record's revision.
- `api/crates/kanbanr-core/src/project.rs`: `suggested_facts`, two more `setup_questions` entries.
- `api/crates/kanbanr-core/src/doctor.rs`: `scan_catalog`.
- `api/crates/kanbanr-core/src/dispatch.rs`: six routes, commit messages.
- `api/crates/kanbanr-core/src/lib.rs`: `pub mod facts; pub mod catalog;` and store-level tests.
- `api/crates/kanbanr-core/src/openapi.rs`, `docs/guide/reference/openapi.json`: the two read routes the monitor uses.
- `api/crates/kanbanr-server/src/routes.rs` (`reads_code_repo`), `api/crates/kanbanr-server/src/watcher.rs` (`tags_for`: `facts.yaml` → `facts`, `catalog.yaml` → `catalog`).
- `api/crates/kanbanr-cli/src/main.rs`: `facts` and `catalog` commands, `where --json` fields; parsing and printing only (FEAT-176's architecture test).
- `web/src/pages/CatalogPage.tsx` (new), `web/src/catalogView.ts` (new, pure), `web/scripts/check-catalog.mjs` (new), `web/src/main.tsx` (the route, beside `p/:project/charter`), `web/src/nav.ts` (one `NavEntry` in the Records area, [FTR-047](/p/kanbanr/feature/FTR-047)'s navigation; `App.tsx`'s `ProjectTab` list is gone by then), `web/src/api.ts`, `web/src/types.ts`.
- `skill/kanbanr/SKILL.md`, `docs/guide/using/living-docs.md`, `docs/guide/using/the-monitor.md`, `docs/guide/reference/cli.md`, `docs/guide/reference/data-layout.md`, `CHANGELOG.md`.

**Schema.** No schema bump: two new side files, absent by default, and no change to any existing file's keys. An older binary never reads them, and a newer one reading an older board finds none and behaves as today (R-8). Both files carry `schema: 1` and an `extra` flatten, as every record does ([FEAT-151](/p/kanbanr/feature/FEAT-151)).

`projects/<id>/facts.yaml`:
```yaml
schema: 1
languages: [rust, typescript]          # from the vocabulary, or other:<text>
runtimes: [native, browser]
production: [developer-machine]        # where the built thing runs
parts: [cli, daemon, web-ui, library]
data: [files]
set_at: 2026-11-20T09:12:00Z           # stamped on save
```
Lists are trimmed, lower-cased, sorted and deduplicated on save. The vocabulary (`facts::VOCABULARY`, one entry per key):

| key | values |
|---|---|
| `languages` | rust, go, python, typescript, javascript, java, kotlin, csharp, cpp, c, ruby, php, swift, shell, sql |
| `runtimes` | native, jvm, node, browser, python, dotnet, wasm, container |
| `production` | developer-machine, server, container, kubernetes, serverless, browser, mobile, embedded, library |
| `parts` | cli, api, web-ui, desktop-ui, mobile-app, library, worker, daemon |
| `data` | none, files, sql, nosql, object-store, queue, cache |

Any key takes `other:<text>` (1 to 40 characters after the colon). A facts record with every list empty is refused ("a facts record answers at least one question"). Unknown keys are kept in `extra` and written back.

`projects/<id>/catalog.yaml`:
```yaml
schema: 1
starter: 1                      # the starter version the rows were taken from
rows:
  - id: context                 # ^[a-z0-9][a-z0-9-]*$, unique
    title: System context
    answers: [what, where]      # the questions: what | how | where | when | who | why
    for: [sponsor, architect]   # the perspectives (below)
    level: system               # system | component | item
    notation: mermaid           # free text; the starter uses prose, table, mermaid, bpmn, openapi, yaml, adr, code
    source:
      kind: written             # written | generated | enforced
      path: architecture/context.md   # written: a board doc, a folder ending "/", or repo:<path> in the code repository
      # generator: kanbanr:zachman    # generated: kanbanr:<view> or katalogr:<op>
      # test: architecture::tests::…  # enforced: the test or rule that keeps it true
    protection: [docs_updated, coverage:catalog]   # see "Protections"
    when: {production: [server, container, kubernetes, serverless]}   # optional; absent = always applies
    # applies: false            # an override, with why
    # why: "a library has no deployment of its own"
```

**Perspectives** (`catalog::PERSPECTIVES`), five, in plain words, each with the Zachman row it stands in for so [FTR-014](/p/kanbanr/feature/FTR-014) can show a framework lens without a second vocabulary:

| id | Zachman row | reads the system as |
|---|---|---|
| `sponsor` | Executive (scope) | why it exists, what it is for, its boundary |
| `user` | Business management | what it does for whom, in which processes |
| `architect` | Architect (system logic) | its structure: context, parts, data, interfaces, decisions |
| `builder` | Engineer and Technician (technology, components) | its code: modules, dependencies, tests |
| `operator` | Enterprise (operations) | where and how it runs: deployment, configuration, releases |

The questions are `trace::COLUMNS` in lower case (`catalog::QUESTIONS`), so the Zachman check and the catalog spell them once.

**Sources and protections.** A source kind is one of the three a realized design becomes ([ADR-0014](/p/kanbanr/docs/file/decisions/0014-code-intelligence-is-linked-by-a-contrac.md) point 2, [FTR-008](/p/kanbanr/feature/FTR-008)):
- `written`: a board doc (`architecture/context.md`), a board folder (`architecture/components/`, any doc under it), or a repository doc (`repo:docs/system/context.md`). A repository doc is read from the code repository the surface has (`Context.code_repo`, as `docsbuilt` reads it); [FTR-004](/p/kanbanr/feature/FTR-004) replaces that read with one at a position.
- `generated`: a view kanbanr derives (`kanbanr:charter`, `kanbanr:zachman`, `kanbanr:adr-index`, `kanbanr:trace`, `kanbanr:requirements`, `kanbanr:releases`, `kanbanr:gantt`, `kanbanr:evidence`, `kanbanr:component-list`; the closed list `catalog::GENERATORS`), or one katalogr serves (`katalogr:<op>`, where `<op>` is a katalogr view op: `structure`, `callers`, `path`, `impact`, `cycles`, `contracts`, `lineage`, plus `flow` and `process` on katalogr's integration line). Such a source reads as `needs katalogr` until [FTR-016](/p/kanbanr/feature/FTR-016) reports the capability. Validation still accepts any `katalogr:` op name made of lower-case letters and hyphens: [FTR-016](/p/kanbanr/feature/FTR-016) built `OPS` for query blocks but did not narrow this check.
- `enforced`: a test or rule that keeps the content true (`test: architecture::tests::front_ends_stay_thin`); the catalog records the name, and `kanbanr tests` already checks a tracked name exists.

A protection is a name from a closed list; each has a rule for "in force", judged from the project's config and files:

| protection | in force when |
|---|---|
| `docs_updated` | the method's `docs` part is on (`config.method.is_on(Part::Docs)`) |
| `coverage:<id>` | `config.coverage` has a rule with that id |
| `drift` | the surface has a code repository ([FTR-013](/p/kanbanr/feature/FTR-013) can run) |
| `spec_sections` | the method's `design` part is on |
| `design-review` | the method's `design-review` part is on |
| `view-id` | "not yet" until a kanbanr view carries an ID for the row's source: [FTR-003](/p/kanbanr/feature/FTR-003) gives the ID, a follow-up wires it to the row |
| `test:<name>` | the name is tracked by some item's test, or exists in the enforced source |
| `none` | always; the row says drift is accepted |

**The starter catalog** (`presets/catalog.yaml`, version 1). Every question has at least one row that always applies, so a project with the sparsest facts record still has a complete list (R-5's test asserts it). Rows at the `system` level are what [FTR-006](/p/kanbanr/feature/FTR-006) pins.

| id | answers | for | level | notation | source | protection | applies when |
|---|---|---|---|---|---|---|---|
| `purpose` | why | sponsor, user | system | prose | generated `kanbanr:charter` | none (approval covers it) | always |
| `goals` | why, when | sponsor | system | table | generated `kanbanr:trace` | none | always |
| `roles` | who | sponsor, user | system | table | generated `kanbanr:charter` (stakeholders) | none | always |
| `context` | what, where | sponsor, architect | system | mermaid | written `architecture/context.md` | docs_updated | always |
| `behaviour` | how | user | system | prose, bpmn | written `architecture/behaviour.md` | docs_updated | always |
| `requirements` | what, how | user | system | table | generated `kanbanr:requirements` | none | always |
| `components` | what, how | architect | system | mermaid | written `architecture/components.md` | docs_updated, coverage:catalog | always |
| `component-docs` | what, how, where | builder | component | prose | written folder `architecture/components/` | docs_updated, coverage:catalog | always |
| `data-model` | what | architect, builder | system | mermaid | written `architecture/data.md` | docs_updated | `data` is not only `none` |
| `interfaces` | how, where | architect, builder | system | openapi, table | written `architecture/interfaces.md` | docs_updated, drift | `parts` has api or library |
| `code-structure` | what, how | builder | system | mermaid | generated `katalogr:structure` | view-id | always |
| `decisions` | why | architect, builder | system | adr | generated `kanbanr:adr-index` | coverage:adr-index | always |
| `deployment` | where, when | operator | system | mermaid | written `architecture/deployment.md` | docs_updated, drift | `production` has server, container, kubernetes, serverless, mobile or embedded |
| `configuration` | how, where | operator | system | table | written `architecture/configuration.md` | docs_updated, drift | `production` is not only `library` |
| `observability` | when, how | operator | system | prose | written `architecture/observability.md` | docs_updated | `production` has server, container, kubernetes or serverless |
| `security` | who, where | architect, operator | system | prose | written `architecture/security.md` | docs_updated | always |
| `timeline` | when | sponsor | system | table | generated `kanbanr:gantt` | none | always |
| `releases` | when | operator | system | table | generated `kanbanr:releases` | none | `cadence.releases` (read from config, not the facts record) |
| `tests` | how | builder | system | table | generated `kanbanr:evidence` | none | always |
| `zachman-coverage` | all six | architect | system | table | generated `kanbanr:zachman` | none | always |
| `item-design` | how, where | builder | item | prose | written (every item's spec, `## Design`) | spec_sections, design-review | always |

`applies when` is written as a `when` clause over the facts record; `releases` uses a `config:` key (`when: {config: [releases]}`), the one key read from the config rather than the facts record. The project may add rows, change notations and sources, and switch rows off with a reason; `starter` records which version it began from, so a later kanbanr can say what the starter gained (doctor: "the starter catalog now has rows X, Y; add them with `kanbanr catalog add <id>`"; `catalog add` copies one starter row, a small command in the same task as `init`).

**Public signatures.**

`facts.rs`:
```rust
pub const FACTS_FILE: &str = "facts.yaml";
pub const SCHEMA: u32 = 1;
pub struct Vocabulary { pub key: &'static str, pub values: &'static [&'static str], pub means: &'static str }
pub const VOCABULARY: [Vocabulary; 5];
#[derive(Debug, Clone, Default, PartialEq, Serialize, Deserialize)]
pub struct Facts { pub schema: u32, pub languages: Vec<String>, pub runtimes: Vec<String>, pub production: Vec<String>, pub parts: Vec<String>, pub data: Vec<String>, pub set_at: String, pub extra: Extra }
impl Facts {
    pub fn list(&self, key: &str) -> &[String];            // "" key → empty
    pub fn has(&self, key: &str, value: &str) -> bool;     // exact, after normalisation
    pub fn is_empty(&self) -> bool;                        // every list empty
    pub fn normalized(&self) -> Facts;                   // trim, lower-case, sort, dedup; set_at kept
    pub fn content_rev(&self) -> String;                   // stable_hash(canonical_json(normalized without set_at and extra))
}
pub fn problems(p: &Facts) -> Vec<String>;             // unknown value (names key and value), bad other:, empty facts record
pub fn load(store: &Store, id: &str) -> Result<Option<Facts>>;   // absent or blank file → None; unreadable YAML → Err
pub fn save(store: &Store, id: &str, p: &Facts) -> Result<Facts>; // problems → Unsupported; normalises, stamps set_at, writes
```

`project.rs`:
```rust
/// The facts record a folder's manifests suggest (R-3): read-only, from a fixed table, root and one level down.
pub fn suggested_facts(dir: &Path) -> Facts;
pub const MANIFESTS: &[(&str /*file*/, &str /*key*/, &str /*value*/)];
```
The table: `Cargo.toml`→languages rust, runtimes native; `go.mod`→go, native; `pyproject.toml`|`requirements.txt`→python, python; `package.json`→javascript, node, and typescript when `tsconfig.json` sits beside it; `pom.xml`|`build.gradle`|`build.gradle.kts`→java, jvm; `*.csproj`→csharp, dotnet; `Gemfile`→ruby; `composer.json`→php; `Dockerfile`|`compose.yaml`|`docker-compose.yml`→production container; `Chart.yaml` or a `k8s/`|`deploy/`|`manifests/` folder holding a file with a line `kind: Deployment`→production kubernetes; `migrations/` or any `*.sql` at the root→data sql; a folder named `web`|`ui`|`frontend` with a `package.json`→parts web-ui; `src/main.rs`|`cmd/`|`[[bin]]` in Cargo.toml→parts cli; nothing matched→an empty facts record (the question is still asked). `setup_questions` gains two entries after the charter entry: the facts entry before FTR-033's baseline entry, the catalog entry last, so the count goes from 6 (after FTR-033) to 7 (the order of setup is: board, process, cadence, CI, identity, the code repository when the folder has a git remote ([DEF-053](/p/kanbanr/feature/DEF-053)), charter, then the facts, then the engineering baseline of [FTR-033](/p/kanbanr/feature/FTR-033), then the catalog): "The project's facts: languages, runtimes, where it runs, its parts and its data, recommending `suggested_facts` (`kanbanr facts vocabulary` lists the answers); apply with `kanbanr facts set …`." and, last, "The catalog: which rows the facts and the baseline make applicable the user wants to drop or add; apply with `kanbanr catalog init`, then `kanbanr catalog off <row> --why …` for each dropped row."

`catalog.rs`:
```rust
pub const CATALOG_FILE: &str = "catalog.yaml";
pub const SCHEMA: u32 = 1;
pub const STARTER: &str = include_str!("../presets/catalog.yaml");
pub const STARTER_VERSION: u32 = 1;
pub const QUESTIONS: [&str; 6];                           // trace::COLUMNS lower-cased, same order
pub struct Perspective { pub id: &'static str, pub zachman: &'static str, pub means: &'static str }
pub const PERSPECTIVES: [Perspective; 5];
pub const GENERATORS: &[&str];                            // the kanbanr:<view> names above
pub const PROTECTIONS: &[&str];                           // docs_updated, coverage:, drift, spec_sections, design-review, view-id, test:, none
#[derive(Serialize, Deserialize, …)] #[serde(rename_all = "snake_case")] pub enum Level { System, Component, Item }
#[serde(rename_all = "snake_case")] pub enum SourceKind { Written, Generated, Enforced }
pub struct Source { pub kind: SourceKind, pub path: String, pub generator: String, pub test: String, pub extra: Extra }
pub struct Row { pub id, pub title, pub answers: Vec<String>, #[serde(rename = "for")] pub for_: Vec<String>, pub level: Level, pub notation: String, pub source: Source, pub protection: Vec<String>, pub when: BTreeMap<String, Vec<String>>, pub applies: Option<bool>, pub why: String, pub extra: Extra }
pub struct Catalog { pub schema: u32, pub starter: u32, pub rows: Vec<Row>, pub extra: Extra }
pub fn starter() -> Catalog;                              // parses STARTER; a unit test keeps it valid
pub fn parse(text: &str) -> Result<Catalog>;              // YAML: a mapping with `rows`, or a bare list of rows
pub fn problems(c: &Catalog) -> Vec<String>;              // see Failure handling
pub fn load(store: &Store, id: &str) -> Result<Option<Catalog>>;
pub fn save(store: &Store, id: &str, c: &Catalog) -> Result<Catalog>;      // problems → Unsupported
pub fn init(store: &Store, id: &str, force: bool) -> Result<Catalog>;      // starter(); refuses when a file exists and !force
pub fn add_row(store: &Store, id: &str, row_id: &str) -> Result<Catalog>;  // copies one starter row; refuses a duplicate or unknown id
pub fn set_row(store: &Store, id: &str, row_id: &str, applies: bool, why: &str) -> Result<Catalog>; // off needs why; on clears the override
pub struct Applicability { pub applies: bool, pub why: String, pub by: &'static str /* "always" | "facts" | "override" */ }
impl Row { pub fn applicability(&self, facts: Option<&Facts>, config: &ProjectConfig) -> Applicability; pub fn cells(&self) -> Vec<(String, String)>; pub fn href(&self, project: &str) -> Option<String>; }
#[serde(rename_all = "snake_case")] pub enum SourceState { Present, Stub, Missing, Folder { docs: usize }, Available, NeedsKatalogr, Declared, NoRepository }
pub struct ProtectionStatus { pub name: String, pub in_force: bool, pub why: String }
pub struct RowStatus { pub id, pub title, pub level: Level, pub answers, pub for_, pub notation, pub source: Source, pub state: SourceState, pub applies: Applicability, pub protections: Vec<ProtectionStatus>, pub href: Option<String> }
pub struct Cell { pub question: String, pub perspective: String }
pub struct CatalogStatus { pub facts_rev: String, pub starter: u32, pub rows: Vec<RowStatus>, pub gaps: Vec<Cell>, pub problems: Vec<String>, pub docs_read: usize }
pub fn status(store: &Store, project: &Project, repo: Option<&Path>) -> Result<CatalogStatus>;
/// FTR-006 reads this: the rows whose written source is among `docs` (keys) or whose id is in `named`.
pub fn views_changed(catalog: &Catalog, docs: &[String], named: &[String]) -> Vec<String>;
```

**Data formats and algorithms.**
- *Applicability* (`Row::applicability`): an explicit `applies: false` wins, with `why` (by `override`); `applies: true` wins the other way (by `override`, why may be empty); else each key of `when` must intersect the facts record's list for that key, with `config: [releases|sprints]` read from `config.cadence`; a `when` key the facts record does not answer (list empty) reads as not applying, by `facts`, why "the facts record does not say its <key>"; no `when` → applies, by `always`. No facts record at all: rows with a `when` read as not applying with why "no project facts: `kanbanr facts set …`", so a project that skipped the facts record sees the gap named rather than a silently thinner list.
- *Source state*, written: a board doc path through `refs::doc_key` and `store.read_doc`: `Missing` when absent, `Stub` when its body (after `docs::split_front_matter`) is under 80 non-blank characters, else `Present`; a folder: `Folder { docs }` counting docs under it from `store.list_docs` (0 is a gap: it reads as `Missing` for the gap rule); `repo:<path>`: read under `repo` with `..` and absolute paths refused, `NoRepository` when `repo` is `None` (not a gap: the surface cannot tell). Generated: `Available` when the generator is in `GENERATORS`; `NeedsKatalogr` for `katalogr:*`; a generator in neither list is a problem (validation). Enforced: `Declared`.
- *Protections*: the table above; `test:<name>` is in force when any item's definition tracks a test of that name (one pass over `project.features`).
- *Gaps*: every (question, perspective) pair; a pair is a gap when no applying row has both in `answers` and `for`. Ordered by question then perspective. Rows of level `item` count toward the pairs, since the item designs are a content of the system.
- *Determinism* (R-7's second test): `status` reads files in a fixed order and holds no clock, path or host; two reads of the same board give byte-equal JSON. `facts_rev` is `Facts::content_rev()` or "" with no facts record.
- *`views_changed`*: rows of kind `written` whose `source.path` key (or folder prefix) matches a doc key in `docs`, plus rows whose id is in `named`, sorted, deduplicated. Pure; [FTR-006](/p/kanbanr/feature/FTR-006) calls it with an item's `affects_docs` ∪ `docsbuilt::linked_board_docs` and `affects_views`.

**Concurrency and failure handling.** Both files are written through the store under the board lock like `charter::save` (one write, one commit: `facts: set`, `catalog: init`, `catalog: set`, `catalog: row <id> off|on`). Reading never writes ([ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md)). `problems(c)` reports, naming the row: an empty, malformed or duplicate id; an `answers` value outside `QUESTIONS`; a `for` value outside `PERSPECTIVES`; empty `answers` or `for`; a written source with an empty, absolute or `..` path; a generated source with no generator, or one that is neither `kanbanr:<known>` nor `katalogr:<op>`; an enforced source with no test; a protection outside `PROTECTIONS` or a `coverage:` with an empty id; a `when` key outside the facts record's keys and `config`; `applies: false` with an empty `why`. A hand-edited invalid catalog never blocks a write: `status` returns it under `problems` with no rows, doctor reports it as an error, and `save` refuses to write it back until fixed. A missing or unreadable source doc is a state, never an error. `facts::problems` likewise names the key and value.

**Configuration.** Nothing new in `config.yaml`. The stub threshold (80 characters) and the starter's row set are constants in core, chosen so a doc holding only front matter and a heading reads as a stub; the threshold is one `const` with a test, so it can move. No flag turns the catalog on: a project without the files has none (R-8).

**Dependencies, security, performance.** No new crate: YAML through `crate::yaml`, hashing through `hash::stable_hash` and `hash::canonical_json`, references through `refs::doc_key`. Paths are validated before any read (no `..`, no absolute, repository paths confined under `repo`). Manifest reading in `suggested_facts` opens at most the named files at the root and one level down, never follows symlinks out of the folder, and reads at most 64 KB of each. Budget (R-12): a status over 40 rows and 40 written docs of 20 KB under 200 ms in a debug test, each written source read once (`docs_read` asserted); the folder listing is one `list_docs`. The monitor fetches `GET …/catalog` once per page and on the live event, as other pages do.

**Monitor / CLI / skill / docs.**
- *CLI.* `kanbanr facts` prints the facts record (`--json` the record) or "no project facts — `kanbanr facts set --languages … --runtimes … --production … --parts … --data …`"; `kanbanr facts set` takes each key as a comma list and replaces the whole record (`--from-file F` takes YAML), printing problems on refusal; `kanbanr facts vocabulary` prints the five lists with their meanings. `kanbanr catalog` prints the status: the gaps first (`gap: when × operator — no row answers it`), then rows by level, one line each: `context          system  what,where  sponsor,architect  mermaid  written architecture/context.md  present  docs_updated ✓` with `off (why)` for an overridden row and `missing`/`stub`/`needs katalogr` states; `--json` prints `CatalogStatus`. `kanbanr catalog init [--force] [--print]` (`--print` writes nothing and prints the starter), `kanbanr catalog set --from-file F`, `kanbanr catalog add <row>`, `kanbanr catalog off <row> --why "…"`, `kanbanr catalog on <row>`. `kanbanr where --json` adds `suggested_facts` (the `Facts` object) and the `ask_the_user` entry.
- *Routes* (`dispatch.rs`): `GET /projects/{p}/facts` (the facts record or `{}`), `PUT /projects/{p}/facts` (a `Facts` body; replaces), `GET /projects/{p}/catalog` (`CatalogStatus`; `{"rows": [], "gaps": []}` with no catalog), `PUT /projects/{p}/catalog` (`{text}` or `{rows}`), `POST /projects/{p}/catalog/init` (`{force}`), `POST /projects/{p}/catalog/rows/{id}` (`{applies, why}`), `POST /projects/{p}/catalog/add` (`{id}`). The two `GET`s join the public OpenAPI set (the monitor reads them); the writes are internal like coverage's. `reads_code_repo` in `kanbanr-server/src/routes.rs` lists `GET …/catalog` so repository sources are judged when the daemon runs from the project folder.
- *Monitor.* A **Catalog** page at `/p/:project/catalog`, listed in the navigation's **Records** area after Docs (a `NavEntry` in `web/src/nav.ts`; the person's choice, R-13) and linked from the Docs page's header. It is built from [FTR-046](/p/kanbanr/feature/FTR-046)'s `Section` and chips with its tokens, and reads only `GET …/catalog` and `GET …/facts` through [DEF-081](/p/kanbanr/feature/DEF-081)'s `useQuery`, tagged `catalog`, `facts` and `docs`, so it refreshes when one of those changes and never fetches the whole board. Gaps first ("Nobody answers: when for the operator; who for the builder"), then three groups (System, Components, Items), each row a line with chips: applies (or "off: <why>" greyed), source state, notations, protections (in force / not configured, with the why as a title). A written source links to `/p/<project>/docs/file/<path>` (a folder to the Docs page at that folder; a repository doc shows its path as text until [FTR-004](/p/kanbanr/feature/FTR-004) gives it a page); a generated `kanbanr:` source links to the page that shows it (charter, trace, releases, gantt) where one exists. No facts record: a notice naming `kanbanr facts set`. No catalog: the page says so and names `kanbanr catalog init`. Read-only: the page takes no action. `web/src/catalogView.ts` holds the pure grouping, gap wording and chip model; `check-catalog.mjs` runs it over a fixture (`web::catalog`), and checks that `nav.ts` lists the page under Records (`web::catalog_sits_under_records_in_the_navigation`).
- *Skill.* Setup interview: after **c. Charter**, a group **d. Facts** (ask the five facts questions once, recommending `suggested_facts` as the first option and `kanbanr facts vocabulary`'s words; the plan runs `kanbanr facts set …`) and, after [FTR-033](/p/kanbanr/feature/FTR-033)'s **e. Engineering baseline**, a group **f. Catalog** (show the rows the facts make applicable and ask which to drop, with the reason that goes in `--why`, or add; the plan runs `kanbanr catalog init`, the `off`/`add` lines, and drafts a source doc for each applying written row from what the repository shows; a stub is a listed gap, so the plan says which it could not draft; [FTR-006](/p/kanbanr/feature/FTR-006) adds the system baseline to this group). Design role: name the catalog rows the change touches (their docs in **Affects docs**). Compliance review: `kanbanr catalog` gaps are part of it. Command reference: the new commands.
- *Docs.* `docs/guide/using/living-docs.md`: a new first section "What a project documents: the content catalog" (perspectives, questions, rows, sources, protections, the starter table, switching a row off, the facts record) before "The architecture repository", whose fixed folder listing becomes "the starter catalog's written rows"; `docs/guide/reference/cli.md` (`facts`, `catalog`); `docs/guide/reference/data-layout.md` (`facts.yaml`, `catalog.yaml`); `docs/guide/using/the-monitor.md` (the Catalog page); `docs/guide/reference/openapi.json` regenerated; `CHANGELOG.md` under Unreleased, Added.

**Test plan.**

| Requirement | Tests | What each proves |
|---|---|---|
| R-1 | `facts::tests::a_facts_record_round_trips_and_refuses_unknown_values` | save/load round trip with `other:` values and an unknown key kept in `extra`; an unknown value and an empty facts record are refused naming the problem |
| R-1 | `local_mode::facts_set_and_show_round_trip` | the CLI sets, shows and `--json`s the facts record on a temp board (L-41) |
| R-2 | `facts::tests::the_same_answers_give_the_same_rev` | order, case, whitespace and `set_at` do not change `content_rev`; a changed answer does |
| R-3 | `project::tests::manifests_suggest_the_facts` | a temp folder with `Cargo.toml`, `web/package.json` + `tsconfig.json`, `Dockerfile` suggests rust+typescript, native+node, container, web-ui+cli; an empty folder suggests an empty facts record |
| R-3 | `local_mode::where_suggests_the_facts_and_asks_for_them` | `where --json` in an untracked temp folder carries `suggested_facts` and the facts record entry in `ask_the_user`; a tracked folder asks nothing |
| R-4 | `catalog::tests::rows_parse_and_validate` | the YAML forms parse; each `problems` rule fires with the row named |
| R-4 | `tests::set_catalog_refuses_invalid_rows` | `PUT …/catalog` with a bad row is refused and the file is unchanged |
| R-5 | `catalog::tests::the_starter_catalog_is_valid_and_every_question_has_a_row` | `starter()` has no problems; for each question an always-applying row answers it; ids unique |
| R-5 | `local_mode::catalog_init_writes_the_starter_and_refuses_twice` | `catalog init` writes, a second refuses, `--force` rewrites, `--print` writes nothing |
| R-6 | `catalog::tests::applicability_follows_the_facts_and_overrides` | a `when` row with and without a matching facts record, no facts record, `config:` keys, an override each way with `by` |
| R-6 | `catalog::tests::switching_a_row_off_needs_a_reason` | `set_row(off, "")` refused; `set_row(on)` clears `why` |
| R-7 | `catalog::tests::status_is_derived_from_board_files_and_names_the_gaps` | present, stub, missing, folder, generated, katalogr, enforced states; protections in force per config; the gaps list; nothing written to the board (dir hash before and after) |
| R-7 | `catalog::tests::the_same_board_gives_the_same_status_bytes` | two `status` calls serialize byte-equal |
| R-7 | `tests::the_catalog_route_answers_with_the_same_status_as_the_command` | `GET …/catalog` through `dispatch` equals `catalog::status` JSON |
| R-8 | `catalog::tests::no_catalog_no_effect` | with no files, `status` reads no docs (`docs_read == 0`) and returns empty rows; `load` is `None` |
| R-8 | `local_mode::catalog_is_silent_without_one` | `feature add`, `move`, `doctor` output on a board without the files holds no catalog line except doctor's one hint |
| R-9 | `doctor::tests::doctor_reports_missing_facts_and_unsourced_rows` | one Warning for no facts record; an Error for an invalid catalog naming the row; one Warning per applying row with a missing source; nothing with no catalog but the hint |
| R-10 | `web::catalog` | `catalogView` groups by level, puts gaps first, words an off row, links a written source and a known generator |
| R-10 | `walkthrough: setup asks the facts once, the plan drafts a source for each applying row, and the Catalog page lists the gaps first` | a step of the togaf runbook ([FTR-037](/p/kanbanr/feature/FTR-037)): the run's `questions.tsv` shows the facts asked once, the transcript the drafted sources, and the page check the gaps block first; run once on the final code in the release-gate wave |
| R-10 | `manual: the Catalog page reads as the list of what this project must document, not as a form to fill` | the person's judgment of how the page reads |
| R-11 | `catalog::tests::the_skill_and_the_guide_name_the_facts_questions_and_the_catalog_commands` | `SKILL.md` and `living-docs.md` contain the setup group, each command name and the five vocabulary keys |
| R-12 | `catalog::tests::status_reads_each_source_once_within_budget` | 40 rows, 40 docs, 2,000 items: under 200 ms debug, `docs_read == 40` |
| R-13 | `web::catalog_sits_under_records_in_the_navigation` | `nav.ts` lists one `catalog` entry, in the Records area, after Docs, pointing at `/p/{p}/catalog` |

**ADRs.** Rests on [ADR-0002](/p/kanbanr/docs/file/decisions/0002-the-traceability-view-is-derived-never-s.md) (the status is derived, never stored), [ADR-0005](/p/kanbanr/docs/file/decisions/0005-reading-a-board-never-rewrites-it.md), [ADR-0014](/p/kanbanr/docs/file/decisions/0014-code-intelligence-is-linked-by-a-contrac.md) (the three source kinds; katalogr optional). One new decision is architectural: [ADR-0022](/p/kanbanr/docs/file/decisions/0022-what-a-project-documents-is-a-catal.md) (proposed; `kanbanr adr new` assigns the number when it is recorded): *What a project documents is a catalog by question and perspective; notations and sources follow it*. The board's last ADR is ADR-0020; [FTR-033](/p/kanbanr/feature/FTR-033)'s [ADR-0021](/p/kanbanr/docs/file/decisions/0021-a-project-s-engineering-baseline-is-boar.md) (proposed) is planned to be recorded first. T9 records it as proposed; accepting or rejecting it is the person's, on the Review page.

**Decided (15 Nov 2026).** Five perspectives in plain words, each carrying its Zachman row (Q1 A). Two YAML side files beside the charter with a Catalog page (Q2 A). `catalog init` copies the full starter and records `starter: 1` (Q3 A). The Zachman coverage row is generated, `kanbanr:zachman` (Q4 A). `kanbanr where --json` suggests the facts from a fixed manifest table (Q6 A). Top-level commands, like `charter` (Q8 A). Repository sources are read from the working tree the surface has until FTR-004 swaps the reader (Q9 A). The record is renamed from "project profile" to **the project's facts** (`projects/<id>/facts.yaml`, `facts.rs`, `kanbanr facts [show|set|vocabulary]`, `GET/PUT /projects/{p}/facts`, `suggested_facts`), because [FTR-033](/p/kanbanr/feature/FTR-033)'s approved definition owns "profile" and "the CLI's profile commands", and two profiles in one setup dialog would not survive (Q7; the item's title is the person's to change). FTR-003's view-ID facts part reserves its second input for `Facts::content_rev()` and passes `""` while no facts record exists: `views::project_facts(store, project)` on main computes `facts_version(git::head_commit(board) or "none", "")` with the literal `let facts_rev = "";` (`views.rs:33-37`). This item wires it in T1 (below). Setup order: facts (this item, group d), then FTR-033's engineering baseline (group e), then the catalog (group f). The `view-id` protection reads "not yet" until a follow-up wires a view ID to a row.

**Decided (16 Nov 2026, the person).**
- The Catalog page sits in the monitor's **Records** area, after Docs, as one entry of [FTR-047](/p/kanbanr/feature/FTR-047)'s `web/src/nav.ts`, because the catalog is the list of what the project records and Records already holds the charter and the docs it names. It is recorded as R-13. The page uses [FTR-046](/p/kanbanr/feature/FTR-046)'s components and tokens (`Section`, chips, the contrast-checked colours); it adds no style of its own.
- The `code-structure` starter row's source is `katalogr:structure`. katalogr has no `map` op; `structure` is the nearest op in its catalogue (`views-v1.json`), and [FTR-016](/p/kanbanr/feature/FTR-016)'s state knows only view ops, so a `map` row could never read as ready. [FTR-006](/p/kanbanr/feature/FTR-006)'s example pin uses the same name.
- A `katalogr:<op>` source is accepted when `<op>` is lower-case letters and hyphens. FTR-016 built `OPS` for query blocks but did not narrow this check, so any lower-case valid op still passes.
- T1 names the `views.rs` wiring and its test, and T4 updates the two setup-question count tests, so a builder working from the task list alone leaves nothing out.
- The new ADR is [ADR-0022](/p/kanbanr/docs/file/decisions/0022-what-a-project-documents-is-a-catal.md) (proposed). Accepting it is the person's, on the Review page.
- The setup questions land in this order: FTR-033's baseline entry first (wave 2, after the charter, count 5 → 6); then this item's facts entry before it and the catalog entry last (wave 3, count 6 → 7). The order stays facts → baseline → catalog.
- `facts.yaml` and `catalog.yaml` get their own rows in `watcher::tags_for` (tags `facts` and `catalog`), so a write to them refreshes only the pages that read them, not every open page.
- FTR-033's Scope sentence "each accepted answer can add or remove catalog rows" moves to a follow-up item. Neither item builds it in v0.8.0. This item's `when` clauses read only the facts record and `config:` keys.
- The older "Open questions" paragraph was settled by the 15 Nov approval and the answers below; docs-folded notes it as "settled at approval".
- R-10's walkthrough test is recordable now that [FTR-037](/p/kanbanr/feature/FTR-037) reads pages and presses buttons. It runs once, on the item's final code, in the release-gate wave.

Build order: T1 first in the sprint (wave 1), after [MNT-002](/p/kanbanr/feature/MNT-002)'s move and before FTR-033 (`Detect::Fact`). T2–T3 in wave 1, before [FTR-006](/p/kanbanr/feature/FTR-006) (`catalog::status`, `views_changed`). T4–T9 in wave 3, after FTR-033's P6 (`setup_questions`), FTR-047 (`nav.ts`), [DEF-081](/p/kanbanr/feature/DEF-081)'s data layer and FTR-046's kit.

**Open questions.** None. Both earlier questions are settled:
1. The starter row set (Q5, Q10). **Settled (15 Nov 2026, the person):** all 21 rows ship. The first row a project switches off, with its reason, shows which was wrong.
2. The word for the record (Q11). **Settled (15 Nov 2026, the person):** "the project's facts" (`facts.yaml`, `kanbanr facts`). The title says so.

**Answered by the person (15 Nov 2026).** Q10: all 21 starter rows ship. Q11: the record is the project's facts (facts.yaml, kanbanr facts); the title now says so. R-10's walkthrough test is recordable (FTR-037 presses buttons).

### Implementation tasks

Waves and slots are the sprint plan's (SP-004). A task merges only after its predecessors. Docs paths are `docs/guide/…`, because [MNT-002](/p/kanbanr/feature/MNT-002)'s move lands on day 1, before any other branch.

- **T1** `api/crates/kanbanr-core/src/facts.rs` (new) and `lib.rs` (`pub mod facts;`). **Wave 1, slot S3** (merge 2).
  - Build `Facts`, `VOCABULARY`, `problems`, `normalized`, `content_rev`, `load` and `save` as specified.
  - `save` validates, normalises, stamps `set_at`, and writes `facts.yaml` through the store's YAML writer.
  - `api/crates/kanbanr-core/src/views.rs`: `project_facts` (views.rs:33) reads `facts::load(store, project).ok().flatten().map(|f| f.content_rev()).unwrap_or_default()` in place of the literal `""`. Its doc comment says the record now exists.
  - Tests:
    - `facts::tests::a_facts_record_round_trips_and_refuses_unknown_values` (R-1)
    - `facts::tests::the_same_answers_give_the_same_rev` (R-2)
    - Extend `views::tests::facts_cover_board_commit_and_facts_record_not_the_binary` (views.rs:785) so that a saved facts record changes F and the same answers in another order do not (R-2).
  - Depends on — (FTR-003 shipped in v0.7.0). [sonnet]
- **T2** `api/crates/kanbanr-core/src/catalog.rs` (new), `presets/catalog.yaml` (new), `lib.rs` (`pub mod catalog;`). **Wave 1, slot S3** (merge 13, with T3).
  - `Level`, `SourceKind`, `Source`, `Row`, `Catalog`, `QUESTIONS`, `PERSPECTIVES`, `GENERATORS`, `PROTECTIONS`, `starter`, `parse`, `problems`, `load`, `save`, `init`, `add_row`, `set_row`, `Row::applicability`, `Row::cells`, `Row::href`.
  - The starter rows exactly as the table above, `code-structure` with `katalogr:structure`.
  - `problems` accepts `katalogr:<op>` when `<op>` matches `^[a-z][a-z-]*$` (FTR-016 built `OPS` for query blocks but did not narrow this check).
  - Tests: `catalog::tests::rows_parse_and_validate` (R-4), `catalog::tests::the_starter_catalog_is_valid_and_every_question_has_a_row` (R-5), `catalog::tests::applicability_follows_the_facts_and_overrides`, `catalog::tests::switching_a_row_off_needs_a_reason` (R-6).
  - Depends on T1. [sonnet]
- **T3** `catalog.rs`: `SourceState`, `ProtectionStatus`, `RowStatus`, `Cell`, `CatalogStatus`, `status`, `views_changed`. **Wave 1, slot S3** (merge 13).
  - The source-state rules, the protection table, the gap rule, fixed read order, `docs_read`.
  - Tests: `catalog::tests::status_is_derived_from_board_files_and_names_the_gaps`, `catalog::tests::the_same_board_gives_the_same_status_bytes` (R-7), `catalog::tests::no_catalog_no_effect` (R-8), `catalog::tests::status_reads_each_source_once_within_budget` (R-12; builds the 40/40/2,000 fixture under `std::env::temp_dir()`, [L-41](/p/kanbanr/feature/FEAT-183)).
  - Depends on T2. [sonnet]
- **T4** `project.rs`: `MANIFESTS`, `suggested_facts`, and the two `setup_questions` entries. **Wave 3, slot S3** (merge 9, T4–T9 in order).
  - The facts entry goes right after the charter entry and before [FTR-033](/p/kanbanr/feature/FTR-033)'s engineering-baseline entry (merged in wave 2); the catalog entry goes last.
  - `kanbanr-cli/src/main.rs` `where --json` gets a `suggested_facts` field beside `suggested_description` (main.rs:5916).
  - Update the count in `project::tests` (`setup_questions(false, true, false).len()`, project.rs:1011) from 6 to 7, and the expectation in `local_mode::where_names_the_questions_setup_must_ask` (local_mode.rs:3988) to the order facts → baseline → catalog.
  - Tests:
    - `project::tests::manifests_suggest_the_facts` (R-3)
    - `local_mode::where_suggests_the_facts_and_asks_for_them` (R-3)
  - Depends on T1; FTR-033 P6. [haiku]
- **T5** `dispatch.rs`: the seven routes and their `commit_message` texts; `openapi.rs` lists the two `GET`s; `kanbanr-server/src/routes.rs` `reads_code_repo` adds `GET …/catalog`; `kanbanr-server/src/watcher.rs` `tags_for` gains `facts.yaml` → `facts` and `catalog.yaml` → `catalog` (matched on path components, [L-23](/p/kanbanr/feature/FEAT-082)). **Wave 3, slot S3.**
  - Regenerate `docs/guide/reference/openapi.json` (`cargo run -p kanbanr-core --features schema --example openapi`), never merged by hand, and keep the contract test green.
  - Tests: `tests::set_catalog_refuses_invalid_rows` (R-4), `tests::the_catalog_route_answers_with_the_same_status_as_the_command` (R-7) in `lib.rs`; extend `watcher.rs`'s existing `tags_for` table test with the two rows.
  - Depends on T3; [DEF-081](/p/kanbanr/feature/DEF-081) T1–T4 (`tags_for`). [sonnet]
- **T6** `doctor.rs`: `scan_catalog(store, project, report)`, a new function registered in `run` and `run_project` after `scan_coverage` (it does not touch `scan_declared_docs`). **Wave 3, slot S3.**
  - No facts record → one Warning "no project facts — `kanbanr facts set …`" (once per project).
  - Invalid catalog → one Error per problem.
  - An applying row with a `Missing` source → Warning "catalog row <id> (<title>) has no source: write <path>".
  - Nothing else with no catalog.
  - Test: `doctor::tests::doctor_reports_missing_facts_and_unsourced_rows` (R-9).
  - Depends on T3. [haiku]
- **T7** `kanbanr-cli/src/main.rs`: `Facts { Show | Set {…} | Vocabulary }` and `Catalog { Show | Init {force, print} | Set {from_file} | Add {id} | Off {id, why} | On {id} }` commands, text and `--json` printing as specified; no `serde_yaml` in the CLI (the file is sent as `text`). **Wave 3, slot S3.**
  - Tests: `local_mode::facts_set_and_show_round_trip` (R-1), `local_mode::catalog_init_writes_the_starter_and_refuses_twice` (R-5), `local_mode::catalog_is_silent_without_one` (R-8). The `architecture.rs` baseline must not rise.
  - Depends on T5. [haiku]
- **T8** Monitor. **Wave 3, slot S3.**
  - `web/src/types.ts` (`Facts`, `CatalogStatus`, `RowStatus`, `Cell`) and `web/src/api.ts` (`catalog(project)`, `facts(project)`).
  - `web/src/catalogView.ts` (pure: `groupRows`, `gapSentence`, `sourceHref`, `chips`).
  - `web/src/pages/CatalogPage.tsx`, built from FTR-046's `Section` and chips. It reads only `GET …/catalog` and `GET …/facts`, through DEF-081's `useQuery` with tags `catalog`, `facts` and `docs`, never the whole board.
  - `web/src/main.tsx`: the route `p/:project/catalog`.
  - `web/src/nav.ts`: one `NavEntry` `{ key: "catalog", label: "Catalog", path: "/p/{p}/catalog" }` in the Records area, after Docs. `App.tsx`'s `ProjectTab` is not edited.
  - `web/scripts/check-catalog.mjs` and `package.json` script `check:catalog`, registered in `.github/workflows/ci.yml` beside `check:prepared`. It prints `web::catalog` and `web::catalog_sits_under_records_in_the_navigation`.
  - `check-api-types.mjs` must still pass against the regenerated OpenAPI.
  - Tests: `web::catalog` (R-10), `web::catalog_sits_under_records_in_the_navigation` (R-13); `npm run build`, `check:ui` and `check:read-only` pass.
  - Depends on T5; [FTR-047](/p/kanbanr/feature/FTR-047) (`nav.ts`), [FTR-046](/p/kanbanr/feature/FTR-046) T1, T2 (tokens, `Section`), DEF-081 T5–T9 (`useQuery`). [sonnet]
- **T9** Skill, docs, changelog, ADR. **Wave 3, slot S3.**
  - `skill/kanbanr/SKILL.md`: setup groups d and f (after FTR-033's group e), the design-role line, the compliance-review line, the command reference.
  - `docs/guide/using/living-docs.md` (the new first section and the folder paragraph), `docs/guide/using/the-monitor.md` (the Catalog page, under Records), `docs/guide/reference/cli.md`, `docs/guide/reference/data-layout.md`.
  - `CHANGELOG.md` under Unreleased, Added: "**A content catalog and the project's facts (FTR-005).** `kanbanr facts set` records what the project is; `kanbanr catalog init` lists what it must document, by question and perspective, each row with its source and drift protection, and a row that does not apply says why. The Catalog page shows the list, gaps first." Then `tools/docs/sync.sh`, and commit the mirrored chapter ([L-38](/p/kanbanr/feature/FEAT-168)).
  - Record [ADR-0022](/p/kanbanr/docs/file/decisions/0022-what-a-project-documents-is-a-catal.md) as proposed with `kanbanr adr new` (the number is the one `adr new` assigns; if it differs, the spec's link follows it). Board docs: `design/data-model.md`, `design/overview.md`.
  - The walkthrough test is a `say` step with a `check:` in the togaf runbook (`walkthroughs/togaf.md`; also `api/crates/kanbanr-cli/tests/fixtures/walkthroughs/togaf.md` if the shipped copy must match). It runs once on the final code in the release-gate wave. The manual test is recorded when the person sees the page.
  - Test: `catalog::tests::the_skill_and_the_guide_name_the_facts_questions_and_the_catalog_commands` (R-11).
  - Depends on T7, T8. [haiku]

### Affects docs
- [design/data-model.md](/p/kanbanr/docs/file/design/data-model.md) — the two side files, their fields and the derived status
- [design/overview.md](/p/kanbanr/docs/file/design/overview.md) — the Catalog page, the facts record and catalog commands, the routes
- [ADR-0022](/p/kanbanr/docs/file/decisions/0022-what-a-project-documents-is-a-catal.md) (proposed) — the catalog decision this item records
- Repository docs: `docs/guide/using/living-docs.md`, `docs/guide/using/the-monitor.md`, `docs/guide/reference/cli.md`, `docs/guide/reference/data-layout.md`, `docs/guide/reference/openapi.json`, `skill/kanbanr/SKILL.md`, `CHANGELOG.md`
- [FTR-004](/p/kanbanr/feature/FTR-004): a catalog row's `repo:<path>` source is read from the working tree here. Reading it at a position through FTR-004's `repodocs::read` is a follow-up that neither item's task list holds.
- Related: [FTR-003](/p/kanbanr/feature/FTR-003), [FTR-006](/p/kanbanr/feature/FTR-006), [FTR-008](/p/kanbanr/feature/FTR-008), [FTR-014](/p/kanbanr/feature/FTR-014), [FTR-016](/p/kanbanr/feature/FTR-016), [FTR-033](/p/kanbanr/feature/FTR-033), [FTR-047](/p/kanbanr/feature/FTR-047), [DEF-081](/p/kanbanr/feature/DEF-081), [MNT-002](/p/kanbanr/feature/MNT-002), [MNT-003](/p/kanbanr/feature/MNT-003), [FEAT-180](/p/kanbanr/feature/FEAT-180), [FEAT-197](/p/kanbanr/feature/FEAT-197), [ADR-0002](/p/kanbanr/docs/file/decisions/0002-the-traceability-view-is-derived-never-s.md), [ADR-0014](/p/kanbanr/docs/file/decisions/0014-code-intelligence-is-linked-by-a-contrac.md), milestone [MS-010](/p/kanbanr/milestone/MS-010)