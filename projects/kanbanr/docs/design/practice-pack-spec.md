---
title: Practice packs, an authoring specification
items:
- FTR-044
- FTR-033
- FTR-037
- FTR-039
- FTR-005
- FTR-016
adrs:
- ADR-0013
- ADR-0018
- ADR-0020
covers:
- what
- how
- why
---

# Practice packs: an authoring specification

**Status: draft, version 0.1.** Written for [FTR-044](/p/kanbanr/feature/FTR-044). It must match
the pack format that [FTR-033](/p/kanbanr/feature/FTR-033)'s Design defines, and FTR-033's
design review reads it so that the format is designed with publishing in mind.

**Who this is for.** People who write practice packs: a developer who wants their own house rules
asked of every project, a team that keeps its stack on a board, a vendor or community that
publishes expertise for others. You do not need to know how kanbanr is built. You need to know
YAML and the practice you are writing down.

## Contents

1. [How to read this spec](#1-how-to-read-this-spec)
2. [Purpose and principles](#2-purpose-and-principles)
3. [Pack layout](#3-pack-layout)
4. [The schema](#4-the-schema)
5. [Guard rails and checks](#5-guard-rails-and-checks)
6. [Walkthrough packs](#6-walkthrough-packs)
7. [Composition](#7-composition)
8. [Versioning](#8-versioning)
9. [Testing a pack](#9-testing-a-pack)
10. [Publishing](#10-publishing)
11. [Kinds of work and software](#11-kinds-of-work-and-software)
12. [Validation rules at a glance](#12-validation-rules-at-a-glance)
13. [Open questions for FTR-033's design review](#13-open-questions-for-ftr-033s-design-review)
14. [Affects docs](#14-affects-docs)

The example packs beside this doc, under `packspec-examples/`, are complete and are meant to be
read alongside it:

| Example | Shows |
|---|---|
| `observability/` | Every schema feature: `one` and `many` areas, `when`, `detect` by fact, path and text, `asks_value`, all record kinds, a requirement template, a release gate, checks of several kinds, the reserved answers, tests and example answers |
| `release-path-walkthrough/` | A walkthrough pack: an area whose answers add `walkthrough:` tests, one judgement test, and a runbook in [FTR-037](/p/kanbanr/feature/FTR-037)'s format that runs only on a scratch board inside the fence |
| `ai-evaluation/` | A pack for AI tools: evaluation sets, model pinning, prompt provenance and cost budgets |

---

## 1. How to read this spec

### 1.1 Normative words

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**,
**SHOULD NOT**, **RECOMMENDED**, **MAY** and **OPTIONAL** are used as RFC 2119 and RFC 8174
describe, and only when they are in capitals.

- A pack that breaks a MUST is **invalid**. `kanbanr profile check` refuses it, and kanbanr will
  not add it to a project.
- A pack that breaks a SHOULD is **valid with warnings**. `profile check` names each one. The
  shared repository's review (section 10.2) treats a SHOULD as a MUST unless the pull request says
  why.

### 1.2 Settled and proposed

FTR-033's Design settles most of the format. This spec states those parts as they are. Where
FTR-033 is silent or says two things, the spec proposes a rule and marks it like this:

> **Proposed, to settle in FTR-033's design review.** What the proposal is, in one or two lines.

Every proposed rule is listed again in [section 13](#13-open-questions-for-ftr-033s-design-review).
An author SHOULD NOT rely on a proposed field in a pack meant for the shared repository until the
review settles it.

### 1.3 Words used here

| Word | Meaning |
|---|---|
| **pack** | One YAML file of areas, with a `profile:` header. FTR-033 calls it a practice profile; "pack" and "profile" mean the same file |
| **area** | One concern a project decides once, such as "the database" or "audit trail" |
| **option** | One possible answer to an area's question |
| **answer** | The option or options a person chose for an area, or one of the reserved answers `later` and `not-applicable` |
| **baseline** | The project's engineering baseline: `projects/<id>/baseline.yaml` on the board, which holds every accepted answer as entries |
| **entry** | One record an accepted answer adds to the baseline: a constraint, an NFR, a practice or a non-goal. Entries have ids `B-001`, `B-002`, … |
| **revision** | A proposed change to the baseline. Nothing in it is in force until the person accepts it on the monitor |
| **facts** | The project's facts record from [FTR-005](/p/kanbanr/feature/FTR-005): languages, runtimes, production, parts, data |
| **check** | A guard rail: a test kanbanr evaluates from data it already holds, bound to a release stage or an item's stage role |
| **gate result** | A verdict of the project's CI or of `make ci`, recorded against one commit with `kanbanr gate record`. kanbanr runs no gate and asks no server |
| **runbook** | A walkthrough script in [FTR-037](/p/kanbanr/feature/FTR-037)'s format: a board doc whose first fenced `yaml` block holds the steps |
| **the fence** | `KANBANR_BOARD_FENCE`: the folder outside which a walkthrough run refuses to act |
| **the person** | The human who answers, accepts and releases. Claude asks, drafts and records; it never accepts |

---

## 2. Purpose and principles

### 2.1 What a pack is for

Most people are never taught the choices that software design offers. When an AI model builds
software for them, the quality of what they get depends on what the model happens to remember.
A pack moves that knowledge out of the model and into data. It puts the same choices, with the
same reasoning, to an expert and to a newcomer. It then records each answer as a requirement that
every later design is checked against.

A pack is how a practice becomes enforceable:

1. It **asks** a question at the right moment: at setup, or at the first design that needs it.
2. It **teaches**: each option says what it means, when it fits and what it costs.
3. It **records** the answer as a constraint, an NFR, a practice or a non-goal, accepted by the
   person.
4. It **adds** work to the designs that touch the area: tasks, tests and requirements.
5. It **guards** the release: a stage refuses to move until the support the answer promised is
   there.

### 2.2 Principles

These are binding on every pack.

**P1. Choices are requirements.** An answer MUST record at least one entry, or gate other areas,
or be a reserved answer. An option that records nothing and gates nothing is not a choice; it is
noise. The entries are what later designs are checked against, never prose a model remembers.

**P2. Every option teaches.** Every option MUST carry `why`, `fits_when` and `costs` (section
4.4). A pack in the shared repository or built into kanbanr is refused without them. The person
can always ask "Explain the options" before answering.

**P3. The knowledge is in the pack, not in the model.** A pack MUST NOT rely on Claude knowing
something the pack does not say. If a practice needs a sentence of explanation, the sentence goes
in the pack. A rule of thumb for authors: prefer adding an area to a pack over adding a sentence
to a skill or a prompt.

**P4. Packs are independent.** A project follows a set of packs. Each one is added, updated and
removed on its own, with no change to kanbanr's code or to Claude's skill. Removing a pack
discards nothing: its accepted entries stay in the baseline's history, marked with the pack and
the date it was removed.

**P5. A pack is data.** A pack MUST NOT contain or cause code to run, on install or at any other
time. Its checks run only through the fixed check kinds that kanbanr carries (section 5.3).
Section 10.4 states this in full.

**P6. The person decides.** A pack proposes questions and defaults. It never answers an area
itself. A detected answer is still confirmed by the person, and every answer takes effect only
when the person accepts the baseline revision on the monitor.

**P7. Asked once.** An answered area is never asked again in the same project. Changing an answer
is a new revision with its own reason, never a silent overwrite.

### 2.3 What a pack is not

- It is not a certification or a score. A project that follows a pack has stated choices; it has
  not been audited.
- It is not a template that generates code. It may add tasks for a human or for Claude to do.
- It is not a plugin. It cannot add commands, pages, check kinds or network calls to kanbanr.

---

## 3. Pack layout

### 3.1 The pack file

A pack is **one YAML file**. kanbanr reads only that file to ask, record and check. Everything
else in a pack's folder (changelog, tests, runbooks) supports writing, testing and publishing it.

The file has two top-level keys, `profile` (the header, which is the pack's manifest) and `areas`.

```yaml
profile:
  name: observability
  description: What the project records about itself while it runs, and who reads it
  version: 1.2.0            # see 8.1 on the form
  requires: [core]
  # proposed manifest fields (3.3):
  kanbanr: ">=0.8.0, <0.10.0"
  licence: Apache-2.0
  authors:
    - role: maintainer
    - role: reviewer, site reliability
  tags:
    kinds: [saas-paas, business]
    concerns: [observability, audit, operations]
areas:
  - id: observability-needs
    # … section 4
```

### 3.2 Header fields settled by FTR-033

| Field | Required | Meaning |
|---|---|---|
| `name` | MUST | The pack's id. A lower-case slug, `^[a-z0-9][a-z0-9-]*$`, at most 40 characters. It MUST be unique within a library. The built-in names (`core`, `observability`, `pipeline`, `devsecops`, `web`, `api`, `data`, `containers`, `kubernetes`, `infra`) are reserved for kanbanr's own packs; a pack with one of those names in a higher library shadows the built-in one (section 7.2) |
| `description` | MUST | One sentence: what the pack asks about |
| `version` | MUST for a published pack | See section 8.1. In a board or personal library kanbanr raises it on each content change (`profile save`) |
| `requires` | MAY | Other packs this pack needs to be followed too, by name. `core` is the usual one. Adding a pack whose `requires` are not followed is refused, naming the missing pack |

### 3.3 Manifest fields this spec proposes

> **Proposed, to settle in FTR-033's design review.** The header gains these fields. Each is
> additive: a kanbanr that does not know a field keeps it and ignores it, as it does for every
> board record.

| Field | Required in the shared repository | Meaning |
|---|---|---|
| `kanbanr` | MUST | The range of kanbanr versions the pack is written for, as a Cargo-style semver range (`">=0.8.0, <0.10.0"`). kanbanr refuses to add a pack outside the range and says which version is needed |
| `licence` | MUST | An SPDX licence expression. The shared repository accepts `Apache-2.0`, `MIT`, `CC-BY-4.0`, `CC0-1.0` and combinations of them |
| `authors` | MUST | A list of `{role: <text>}`. **Roles, not names**: "maintainer", "reviewer, security", "contributor, payments". A pack MUST NOT carry a person's name, an e-mail address, an organisation's name or a server name. Git history already says who committed what; the pack says what kind of expertise is behind it |
| `tags.kinds` | MUST | One or more of `system`, `business`, `saas-paas`, `ai-tools`, `any`. Section 11 says what each covers |
| `tags.concerns` | SHOULD | Free slugs that help search: `observability`, `audit`, `i18n`, `memory-safety` |
| `conflicts` | MAY | Packs that cannot be followed together with this one (section 4.9) |
| `gates` | MUST when an option names a release gate the starter packs do not | The gate names this pack introduces, with what records each (section 5.2) |
| `runbooks` | MAY | Runbooks this pack ships, for walkthrough packs (section 6) |
| `homepage` | MAY | A link to the pack's page on the public board site or its folder in the shared repository. MUST NOT name a private server |

### 3.4 A pack's folder

In a board library a pack is a single file, `<board>/profiles/<name>.yaml`. In the personal
library it is `~/.kanbanr/profiles/<name>.yaml`. In the shared repository, and in any folder an
author works in, a pack is a folder:

```text
observability/
├── observability.yaml        # the pack (MUST); file name = profile.name
├── CHANGELOG.md              # MUST in the shared repository; one section per version (8.4)
├── README.md                 # SHOULD; what the pack is for, who wrote it (as roles), how to start
├── tests/
│   ├── pack-test.yaml        # MUST in the shared repository; the fixture and expectations (9.3)
│   └── answers/              # MUST in the shared repository; one file per example answer set (9.2)
│       ├── saas-with-audit.yaml
│       └── internal-tool-logs-only.yaml
└── runbooks/                 # walkthrough packs only (6)
    └── first-release.md
```

Rules:

- The pack file's name MUST be `<profile.name>.yaml`.
- A folder MUST hold exactly one pack file. Two packs are two folders.
- A pack MUST NOT depend on any other file in its folder to be asked or checked. Runbooks are the
  one exception, and they are copied to the board as docs when the pack is added (section 6.2).
- Files in the folder MUST be text: YAML, Markdown, or plain text. No executables, no archives,
  no images larger than 512 KiB. The shared repository's lint refuses anything else.

### 3.5 Sizes

> **Proposed, to settle in FTR-033's design review.** A pack file MUST be at most 256 KiB, with at
> most 60 areas and 12 options per area. A larger concern is two packs.

Large packs are hard to review and slow to ask. Twelve options is already more than a person can
compare in one dialog; kanbanr asks at most four areas per dialog.

---

## 4. The schema

### 4.1 Overview

```text
pack
├── profile            header (3.2, 3.3)
└── areas[]
    ├── id, title, asks, select, when, touches, question, explain*
    └── options[]
        ├── id, label, recommended, mentions, detect, asks_value
        ├── why, fits_when, costs, explain*
        ├── records[]          → baseline entries: constraint | nfr | practice | non_goal
        └── adds               → work and guard rails
            ├── tasks[], tests[]
            ├── requirements[]*     EARS templates with a test kind
            ├── gate                a readiness check for item gates
            ├── release_gate        a recorded gate result a release stage requires
            └── checks[]*           guard rails of the fixed kinds (5.3)

* proposed, to settle in FTR-033's design review
```

### 4.2 Areas

```yaml
areas:
  - id: audit-trail                 # MUST: slug, unique across every pack a project follows
    title: The audit trail          # MUST: a noun phrase, shown as the area's name
    asks: first_need                # MUST: setup | first_need
    select: one                     # MAY: one (default) | many
    when: {area: observability-needs, options: [audit]}   # MAY: asked only when this holds
    touches: [audit, who did what, append-only, retention, "*.audit.json"]   # MUST for first_need
    question: Where do audit events go, and how long are they kept?          # MUST
    explain: >                      # MAY (proposed): a paragraph shown before the options
      An audit trail answers "who did what, and when" for someone outside the team…
    options: [ … ]                  # MUST: at least two, at most twelve (proposed)
```

| Field | Rule |
|---|---|
| `id` | MUST be a slug. MUST be unique across every pack a project follows: kanbanr refuses to add a pack that redefines an area another followed pack has, naming both packs. Pick ids that say the concern, not the pack: `audit-trail`, not `obs-2` |
| `title` | MUST. Plain words. |
| `asks` | MUST be `setup` (asked in the setup interview) or `first_need` (asked at the first design that touches the area). Prefer `first_need`: setup questions cost the person's attention before they have seen anything. Use `setup` only for answers that gate many other areas or change what the project is |
| `select` | `one` (the default): the answer is exactly one option. `many`: the answer is one or more options, asked as a multi-select. Use `many` when the options can sensibly hold at once, such as several dashboards or several packaging forms |
| `when` | MAY. `{area: <id>, options: [<ids>]}`: the area is asked only when the named area's answer contains at least one of the options. Over a `many` area it tests membership of the whole answer set. The named area MUST exist in this pack or in a pack this pack `requires`. An area MUST NOT name itself. An area whose gating area is unanswered is not asked yet |
| `touches` | The words and file names that make a design touch this area. MUST NOT be empty for a `first_need` area, because such an area could never be asked. MAY be set on a `setup` area: then a design that touches it while it is still open asks it too. See 4.2.1 |
| `question` | MUST. One question, ending with `?`, in the person's words. No jargon the options do not explain |
| `explain` | > **Proposed, to settle in FTR-033's design review.** An optional paragraph shown when the person asks "Explain the options", before the options' own texts. It says why the area matters at all |

#### 4.2.1 How `touches` matches

A design touches an area when its `## Design` section holds one of the area's tokens. The rules,
from FTR-033:

- A token with `.`, `/` or `*` is a **file token**. `*.ext` matches any word ending in `.ext`;
  `migrations/` matches that folder name; `Chart.yaml` matches that file name. Matching respects
  path boundaries.
- Any other token is a **word**, matched case-insensitively and whole: `log` does not match
  `catalog`.
- Tokens are never regular expressions and never shell patterns.

Authors SHOULD list the words a design would naturally use, including product names
(`Grafana`, `Loki`), and SHOULD NOT list words so common that every design touches the area
(`data`, `user`, `service`). `profile check` warns on a token found in more than half of the
starter packs' example designs.

#### 4.2.2 Applicability

An area applies to a project when all of these hold:

1. its pack is followed by the project;
2. its `when` holds against the accepted and proposed answers;
3. it is not already answered.

A person MAY also answer `not-applicable` with a reason (section 4.6). There is no other way to
switch an area off. In particular a pack MUST NOT try to read the facts record in `when`.

> **Proposed, to settle in FTR-033's design review.** `when` gains a second form,
> `{fact: <key>, any: [<values>]}`, reusing the `Detect::Fact` shape, so that an area can apply
> only to, say, a project whose facts list `parts: [web-ui]`. Until settled, gate on an area of
> `core` instead (`project-kind`), which reads the facts as its detected answer.

### 4.3 Options

```yaml
options:
  - id: separate-append-only-sink          # MUST: slug, unique in the area
    label: A separate, append-only audit sink   # MUST: short, shown in the dialog
    recommended: true                      # MAY: at most one per area
    mentions: [append-only, WORM, audit sink]   # SHOULD: words that mean this option
    detect:                                # MAY: what in the project implies this option
      - {fact: data, any: [object-store]}
      - {file: compose.yaml, contains: "audit-sink"}
      - "audit/"
    asks_value: The sink and its retention, for example "object storage, 7 years"  # MAY
    why: Audit events cannot be edited, and are not lost when the general logs roll over.
    fits_when: An assessor, a regulator or money is involved, or accounts can be changed.
    costs: A second sink to run, an access rule for the audit role, and a retention rule.
    explain: >                             # MAY (proposed)
      Many breaches are found months later…
    records: [ … ]                         # 4.5
    adds: { … }                            # 4.7, 5
```

| Field | Rule |
|---|---|
| `id` | MUST be a slug, unique in its area. MUST NOT be `later` or `not-applicable`; those are reserved answers |
| `label` | MUST. At most 60 characters. Becomes `{label}` in record templates |
| `recommended` | At most one option per area. With none marked, the first option is the recommended one. In a `many` area this spec proposes allowing several (see 4.8) |
| `mentions` | Words that mean this option. When another option of the area is accepted, a design that uses one of these words is flagged as a possible contradiction, to be explained or turned into a revision. Same word rules as `touches`. SHOULD be set; without it the contradiction flag cannot work |
| `detect` | What in the project implies this option, so the person confirms rather than answers. Three forms, in the order you SHOULD list them: `{fact: <key>, any: [<values>]}` reads the facts record (keys `languages`, `runtimes`, `production`, `parts`, `data`, with FTR-005's vocabulary); `{file: <path>, contains: <text>}` reads at most 256 KiB of one file for a substring; a plain string is a path: an exact relative path, a folder ending in `/`, or `*.ext`. A path MUST NOT be absolute or contain `..`. Detection never writes and never runs anything |
| `asks_value` | A prompt for one free value the answer carries ("the registry", "the retention"). When set, the answer MUST include `value`, and record templates may use `{value}`. In a `many` area at most one chosen option can carry a value per answer (FTR-033 P1) |
| `why` | MUST (section 4.4) |
| `fits_when` | MUST (section 4.4) |
| `costs` | MUST (section 4.4) |
| `explain` | > **Proposed, to settle in FTR-033's design review.** An optional longer text, a paragraph at most, shown under "Explain the options" after `fits_when` and `costs` |

### 4.4 Teaching texts: `why`, `fits_when`, `costs`, `explain`

These texts are the pack's expertise. They are what a newcomer reads to decide, and what a retro
reads to see where explanation was needed. They are shown as plain text, never as HTML or as
Markdown that could carry links or scripts.

| Field | Says | Length | Example |
|---|---|---|---|
| `why` | What choosing this option means, in one sentence. The dialog shows it as the option's description | MUST be one sentence, at most 160 characters | "Telemetry goes to the instance the team already watches." |
| `fits_when` | When this is the right choice | MUST be one or two sentences | "An organisation runs a shared observability instance, and this service is one of many." |
| `costs` | What it gives up, needs or risks. Every option costs something; "nothing" is allowed only when true, and SHOULD say why | MUST be one or two sentences | "An OTLP exporter in the service, and that instance's retention and access rules." |
| `explain` | Proposed. Background a newcomer needs: the trade-off behind the options, a common mistake, what it looks like when it goes wrong | SHOULD be at most 120 words | |

Writing rules:

- Texts MUST be in plain words, short sentences, present tense.
- Texts MUST NOT recommend a vendor for commercial reasons. A product name is fine where it
  identifies the option (`Grafana`, `OpenTelemetry`).
- Texts MUST NOT contradict each other across options: if option A's `costs` says "twice the
  capacity", option B's `fits_when` should not claim the same capacity is free.
- Texts SHOULD name the facts that bear on the choice ("anything exposed to a network"), because
  "Explain the options" prints the project's detected facts beside them.
- Texts MUST NOT contain a person's name, an organisation's name, a server or host name, a URL
  with credentials, or anything that only makes sense inside one organisation.

When the person picks an option after asking "Explain the options", the answer is stored with
`explained: true`. A retro can then count which areas needed explaining. An author SHOULD read
those counts, where shared, and improve the texts of areas that are often explained.

### 4.5 What an answer records

Each option's `records` lists the baseline entries an accepted answer adds. There are four kinds,
settled by FTR-033:

| `kind` | Is | The baseline adds | Example text |
|---|---|---|---|
| `constraint` | A decision every design must work within | An entry and, on acceptance, an accepted ADR with Context, Decision, Alternatives considered (the other options), Consequences and Compliance filled in from the pack | "Audit events go to {value}, append-only, readable by the audit role only" |
| `nfr` | A quality the whole system must have | An entry tagged with one or more ISO/IEC 25010 characteristics | "An audit event is never sampled, edited or dropped" |
| `practice` | Something every design and build that touches the area must include | An entry; designs that touch the area name it with a test or a reason | "Every design that stores or changes account data names the audit event it emits" |
| `non_goal` | Something the project deliberately does not do | An entry. In a `one` area it is recorded only when its option is chosen. In a `many` area a `non_goal` on an option is recorded only when that option is absent from the answer, and only if the area declares it so (see below) | "No observability yet; revisit at the first incident or the first assessor" |

```yaml
records:
  - kind: constraint
    text: "Audit events go to {value}, append-only, readable by the audit role only"
    why: "An audit trail is only evidence if nobody on the team can change it"
  - kind: nfr
    text: "An audit event is never sampled, edited or dropped"
    iso25010: [Security, Reliability]
    measure: "zero audit events lost in the restore rehearsal; audit::tests::events_survive_a_restore"   # proposed
  - kind: practice
    text: "Every design that stores or changes account data names the audit event it emits"
```

| Field | Rule |
|---|---|
| `kind` | MUST be `constraint`, `nfr`, `practice` or `non_goal` |
| `text` | MUST NOT be empty. One sentence that can be checked. May use `{label}`, `{value}` and `{project}`. An `nfr` text SHOULD contain a number or a condition that can be measured |
| `why` | SHOULD for every `constraint`: it becomes the ADR's reason. When absent, the option's `why` is used |
| `iso25010` | MUST for `nfr`, at least one; MUST NOT be set on any other kind. Values are the nine ISO/IEC 25010:2023 characteristics kanbanr knows: `Functional Suitability`, `Performance Efficiency`, `Compatibility`, `Interaction Capability`, `Reliability`, `Security`, `Maintainability`, `Flexibility`, `Safety`. Case, spaces and hyphens are normalised. The 2011 name `Usability` is not accepted; use `Interaction Capability`. Sub-characteristics MAY follow after a colon (`Security: Accountability`) |
| `measure` | > **Proposed, to settle in FTR-033's design review.** For `nfr`: the measure and the test that measures it, as kanbanr's `quality` check asks of an item's NFR. FTR-033 says an NFR carries "an ISO 25010 characteristic and a measure" but its `Records` has no field for the measure |

#### 4.5.1 Requirement templates

> **Proposed, to settle in FTR-033's design review.** An option MAY carry requirement templates in
> EARS form. FTR-033 adds plain `tests` and `tasks` to the designs that touch an area; templates
> let a pack say the requirement as well, with its test kind, so that the design's requirements
> are checked by kanbanr's `ears`, `tests_named` and `quality` checks like any other.

```yaml
adds:
  requirements:
    - id: audit-event-before-answer           # slug, unique in the pack
      kind: functional                        # functional | nfr
      text: "WHEN a request changes account data, THE SYSTEM SHALL write its audit event to {value} before it answers"
      test:
        kind: integration                     # unit | integration | e2e | property | walkthrough | manual
        describe: "a changed account leaves one audit event in the sink before the response"
    - id: audit-retention
      kind: nfr
      text: "THE SYSTEM SHALL keep every audit event for the stated retention"
      iso25010: [Security]
      scenario:
        stimulus: an assessor asks for a year-old event
        environment: production, after a restore
        response: the event is returned unchanged
        measure: "100 % of sampled events present; audit::tests::retention_sample"
      test: {kind: integration, describe: "a sampled year-old event is returned unchanged after a restore"}
```

| Field | Rule |
|---|---|
| `id` | MUST be a slug, unique in the pack. It is how a runbook check and a later pack version refer to the template |
| `kind` | `functional` or `nfr` |
| `text` | MUST classify as EARS: ubiquitous (`THE SYSTEM SHALL …`), event (`WHEN …`), state (`WHILE …`), optional feature (`WHERE …`), unwanted behaviour (`IF … THEN …`), or a combination. `profile check` runs kanbanr's EARS classifier over it with `{value}` filled by a sample |
| `iso25010`, `scenario` | MUST for `nfr` (the same rules as an item's NFR); MUST NOT be set for `functional` |
| `test.kind` | MUST. One of kanbanr's test kinds. `manual` is a judgement test and is limited (section 4.7.1) |
| `test.describe` | MUST. What the test proves, in plain words. The design names the actual test; a pack cannot know a project's test names |

When a design touches the area and its entry is in force, the template is listed with the area's
tasks and tests, and the design adopts it as one of its requirements, with `from: <entry>` so that
`kanbanr why` traces the requirement to the pack's answer.

### 4.6 Reserved answers

Two answers exist for every area. A pack MUST NOT define them as options.

| Answer | Means | Records |
|---|---|---|
| `later` | "Decide later." Always offered. The area is asked again at the next design that touches it, and `kanbanr check` lists it as an open question of that design | Nothing |
| `not-applicable` | The area does not apply to this project. MUST carry a reason | Nothing; the Baseline page shows the reason |

If "none" is a real choice with consequences (for example "no observability yet", which records a
non-goal), write it as an ordinary option such as `none-yet`, with its own `why`, `fits_when` and
`costs`.

### 4.7 What an answer adds to the work

`adds` on an option says what a design that touches the area must do while the option's entries
are in force.

```yaml
adds:
  tasks: ["Provision the chosen dashboards as code and apply them in the release pipeline"]
  tests: ["the release pipeline applies the dashboard definitions and fails on an invalid one"]
  gate: null                         # a readiness check name, for item gates (5.1)
  release_gate: {stage: main, gate: dashboards-provisioned}   # 5.2
  requirements: [ … ]                # proposed, 4.5.1
  checks: [ … ]                      # proposed, 5.3
```

| Field | Rule |
|---|---|
| `tasks` | Plain-word tasks added to the design's task list. Each SHOULD be something a low-cost build agent can do without making a design decision |
| `tests` | Plain-word descriptions of tests the design must name |
| `gate` | A check name from `kanbanr process checks` (for example `tests_green`, `docs_updated`, `spec_sections`), or null. See 5.1 |
| `release_gate` | See 5.2 |

#### 4.7.1 Manual tests in a pack

A pack follows [FTR-039](/p/kanbanr/feature/FTR-039)'s rule: **a manual test is only for a
person's judgement.**

- A pack's `tests`, `requirements[].test` and runbook checks MUST NOT describe as manual anything
  a run can observe: a file, a list, a checksum, a push, a page's text, a count, a status. Those
  are `unit`, `integration`, `e2e` or `walkthrough` tests.
- A `manual` test MUST say what only a person can judge: wording, usability, whether a result
  answers its question. Its text starts with `manual:`.
- A pack MUST carry **at most one** manual test in total, across all its options and runbooks.
- kanbanr keeps its own limit of one manual test per item. When two packs would add a manual test
  to the same item, the design keeps one and says so; see question Q9 in section 13.
- A manual test never holds an item back from Completed. It is asked once per release among the
  person's grouped decisions, or when the person sees the thing in a walkthrough.

### 4.8 Defaults and recommendations

- **The recommended option** is the one marked `recommended: true`, else the first. It is listed
  first in the dialog, with its `why` as the reason. A pack SHOULD mark one explicitly: a reader
  of the YAML should not have to know the rule.
- **A detected option** comes before the recommended one in the dialog. Detection proposes; it
  never answers.
- **A recommendation is not a default answer.** kanbanr never records an option the person did
  not choose. There is no "apply the defaults" button by design.
- The recommendation SHOULD be what fits most projects that would add this pack, with the smallest
  cost that is still safe. When the right choice depends on the facts, prefer `detect` over a
  recommendation that is often wrong.
- **Changing a recommendation** in a new pack version never changes an answer already given
  (section 8.3). kanbanr reports it as "recommendation changed" so the person can reconsider.

> **Proposed, to settle in FTR-033's design review.** In a `many` area, `recommended: true` MAY be
> set on several options. They are pre-selected together in the multi-select. FTR-033's starter
> table already marks two dashboards recommended, while its validation allows one.

### 4.9 Dependencies and conflicts between packs

**`requires`** (settled). A pack lists the packs it needs. Adding it without them is refused,
naming the missing pack. A `when` that names an area of another pack is valid only if that pack is
in `requires`. kanbanr asks packs in dependency order, then area order, so gating areas come
first. A cycle in `requires` is invalid.

**Unique areas** (settled). Two packs a project follows MUST NOT define the same area id.

> **Proposed, to settle in FTR-033's design review.** Two further declarations:
>
> - `profile.conflicts: [<pack>, …]`: packs that cannot be followed together. Adding one while the
>   other is followed is refused, naming both. Use it when two packs answer the same concern in
>   incompatible ways under different area ids, such as `data` and a house `data-sqlite-only`.
>   Conflicts are symmetric: declaring it on one side is enough.
> - `options[].excludes: [{area: <id>, options: [<ids>]}]`: an option that cannot hold together
>   with an answer of another area, in this pack or a required one. A revision proposing both is
>   refused, naming both entries. Example: `runs-where: user-machine` excludes
>   `deployment-approval: protected-environment`.

**Recommended packs.** A pack MAY name packs that usually go with it in its README. It MUST NOT
add them itself: adding a pack is the person's choice.

---

## 5. Guard rails and checks

A guard rail turns an answer into something a stage refuses to pass without. The person's rule:
once the baseline exists, a release stage must refuse to move until the support the baseline
promised is there. A walkthrough is not what guarantees a release; the guard rails are.

There are three mechanisms. The first two are settled by FTR-033. The third is proposed.

| Mechanism | Bound to | Reads | Settled |
|---|---|---|---|
| `adds.gate` | An item gate (a workflow stage) | The item, through one of kanbanr's readiness checks | Yes |
| `adds.release_gate` | A release stage: `candidate`, `main` or `tag` | A recorded gate result for the release's commit | Yes |
| `adds.checks` | A release stage or an item's stage role | One fixed check kind each (5.3) | Proposed |

Every guard rail comes from an option, so it is in force only while that option's entry is
accepted and in force. Withdrawing the entry, or removing the pack, removes the requirement it
added, in the same board commit.

### 5.1 Item gates: `adds.gate`

`adds.gate` names one of kanbanr's readiness checks, the same names a process uses in its gates
(`kanbanr process checks` lists them: `tests_green`, `docs_updated`, `spec_sections`,
`diagrams_valid`, `docs_cover`, `quality`, …). The process's stage that already asks for the
check keeps asking it; the pack's answer makes the reason visible. `profile check` refuses a name
kanbanr does not know.

Every design that touches an accepted entry must also name it under the design's `### Baseline`
subsection with a test or a reason. That is kanbanr's own `baseline` check; a pack does not need to
ask for it.

### 5.2 Release gates: `adds.release_gate`

```yaml
adds:
  release_gate: {stage: main, gate: dashboards-provisioned}
```

When the person accepts a revision with this option, the same commit adds
`gate_passed(dashboards-provisioned)` to the project's `main` release stage, tagged
`from: B-00n`. From then on:

- `kanbanr release stages` shows "required by the baseline (B-00n)" beside it;
- promotion to `main`, on the Releases page or from a terminal, is refused until a passed result
  for that gate is recorded for the release's commit;
- before the first release, `kanbanr check` says so: "the baseline requires the
  `dashboards-provisioned` gate at main; nothing records it yet: add the pipeline step or revise
  the entry".

| Field | Rule |
|---|---|
| `stage` | MUST be `candidate`, `main` or `tag` |
| `gate` | MUST be a gate name: a slug. kanbanr runs no gate; the project's CI or `make ci` runs it and its verdict is recorded with `kanbanr gate record`. Known starter gate names: `ci`, `sast`, `supply-chain`, `artifact-scan`, `dashboards-provisioned` |
| `when` | MAY. FTR-033 shows `when: <option>`. Because `release_gate` already sits on an option, `when` is redundant there; see Q5 |

A pack that names a gate the starter packs do not MUST declare it in the header, so that the person
and Claude know what has to record it:

```yaml
profile:
  gates:
    - name: eval-suite
      records: "the evaluation job in the release pipeline, passed when every eval set meets its threshold"
```

> **Proposed, to settle in FTR-033's design review.** `release_gate` MAY also be a list, for an
> option that needs two gates at different stages.

### 5.3 Checks of the fixed kinds

> **Proposed, to settle in FTR-033's design review.** An option MAY carry `adds.checks`: guard
> rails evaluated by kanbanr itself, from data it already holds. Each check has one of a fixed set
> of kinds. kanbanr carries the code for every kind; a pack only fills in the parameters. A pack
> cannot add a kind.

```yaml
adds:
  checks:
    - id: dashboards-in-repo              # slug, unique in the pack
      at: {release_stage: candidate}      # or {stage_role: design | build | integrate | release}
      kind: repo_file
      path: "dashboards/"
      message: "The release has no dashboard definitions in the repository."
      fix: "Add the chosen dashboards under dashboards/ as versioned definitions (B-{entry})."
```

#### 5.3.1 Where a check is bound: `at`

| Form | Evaluated | Refuses |
|---|---|---|
| `{release_stage: candidate \| main \| tag}` | When a release is promoted into that stage, and on `kanbanr check` for the release | The promotion, until the check passes |
| `{stage_role: design \| build \| integrate \| release}` | When an item that touches the entry enters the stage with that role, and on `kanbanr check <item>` | The move, until the check passes or the design names the entry with a reason |

Stage roles are the four kanbanr knows from every process; a pack does not need to know the
project's process.

#### 5.3.2 The kinds and what each reads

| `kind` | Reads | Parameters | Passes when |
|---|---|---|---|
| `board_check` | The board: the release's items, or the item | `check:` one readiness check name; `items:` `touching` (default, the items whose design touches the entry) or `all` | Every selected item passes the check |
| `baseline` | The board: the baseline | `area:` an area id; `state:` `answered` (default) or `in_force`; `options:` MAY narrow | The area is answered (or its entry is in force), with one of the options if given |
| `fact` | The project's facts record ([FTR-005](/p/kanbanr/feature/FTR-005)) | `fact:` a key; `any:` or `none:` values from the vocabulary | The record lists one of `any`, or none of `none` |
| `catalog_row` | The board: the content catalog (FTR-005) | `row:` a catalog row id | The row applies and its source is present |
| `doc` | The board's docs | `path:` a board doc path or folder ending `/`; `contains:` MAY | The doc exists (and holds the text) |
| `gate_result` | Recorded gate results (FTR-002) | `gate:` a gate name; `at:` `release_commit` (default) | A passed result is recorded for the commit. This is what `release_gate` does; use `release_gate` for a stage requirement and this kind only inside a check list |
| `test_result` | The board's recorded test results | `kind:` a test kind, usually `walkthrough`; `test:` the test text, or `template:` a requirement template id (4.5.1) | The test is green at the release's commit, or at the item's current commit |
| `repo_file` | The code repository at the release's commit, read-only | `path:` an exact path, a folder ending `/`, or `*.ext`; `contains:` MAY, a substring of at most 256 bytes | The path exists (and the file holds the text). Same path rules as `detect`: never absolute, never `..` |
| `katalogr_view` | katalogr's code views at the release's position, through the optional link of [FTR-016](/p/kanbanr/feature/FTR-016) | `query:` one line in the `katalogr-query` grammar (ops `structure`, `contracts`, `callers`, `flow`, `impact`, `lineage`, `path`, `process`, `cycles`: the nine of `query-block-v1.md`); `expect:` `empty`, `non_empty` or `{max_nodes: N}` | The view answers exactly and meets `expect` |

No kind runs a program, opens a network connection of its own, or reads outside the board, the
project's repository and katalogr's local API. The `katalogr_view` kind uses the same read the
monitor uses for a query block, through kanbanr's daemon, with katalogr's own rules (loopback,
exact answers only).

CI results are read only as recorded gate results. kanbanr does not call a CI service. If a pack
needs "the image scan passed", it names a gate (`artifact-scan`) and the pipeline records it.

#### 5.3.3 Outcomes

Each evaluation has one of three outcomes:

| Outcome | When | Effect |
|---|---|---|
| **pass** | The condition holds | Nothing to show beyond a tick on the release plan |
| **fail** | The condition does not hold | The stage or move is refused, and the check's message is shown |
| **unknown** | kanbanr cannot read what the check needs: katalogr is absent or not exact, the facts record is missing, the release has no commit yet | The stage is refused like a fail, unless the check says `unknown: allow`. The message says what could not be read and how to get it |

A check that reads katalogr SHOULD set `unknown: allow` unless the pack's purpose is the code view
itself, because kanbanr must work fully without katalogr. The release plan lists an allowed
unknown so it is never silent.

#### 5.3.4 How a failing check reads to the person

The person sees a failing check on the Releases page, in `kanbanr release stages`, and in
`kanbanr check`. kanbanr composes the line from the check and the entry:

```text
main waits: The release has no dashboard definitions in the repository.
  Why: B-012, "The service health dashboard is provisioned as code with the release" (observability 1.2.0).
  Fix: Add the chosen dashboards under dashboards/ as versioned definitions (B-012).
```

Rules for `message` and `fix`:

- `message` MUST say what is missing, as a fact about the project, in one sentence. It MUST NOT
  blame the person or Claude, and MUST NOT say "you must".
- `fix` MUST say one concrete next step. It SHOULD name the file, the gate or the command. It MAY
  offer the alternative "or propose a revision of B-{entry}", because a promise can be changed but
  not ignored.
- Both MAY use `{entry}`, `{value}`, `{label}`, `{project}`, `{release}`, `{stage}`.
- Both MUST be plain text: no Markdown links, no HTML.
- A message MUST NOT include secrets, paths outside the repository or server names, and kanbanr
  never fills one in from the environment.

### 5.4 Authorization first: security testing and load testing

Security testing and load testing are only for systems the person owns or is authorized to test.
This rule is normative for every pack whose areas plan, build or run security tests (penetration
tests, vulnerability scans, fuzzing of a network service, test harnesses for websites, software or
networks) or load and stress tests. Such a pack MUST set `tags.concerns` to include
`security-testing` or `load-testing`, and then:

1. **It MUST ask for the authorization first.** The pack MUST have an area, `asks: setup`, that
   records the authorization as a `constraint` before any other area of the pack can be answered:
   every other area of the pack MUST be gated on it with `when`. The authorization holds four
   things, and the area MUST NOT offer an option that skips any of them:
   - the **written scope**: a board doc or repository file that holds the signed or agreed scope
     (a path, checked by a `doc` or `repo_file` check);
   - the **rules of engagement**: what is allowed and what is not (for example no social
     engineering, no data exfiltration, no testing of third-party services the target uses);
   - the **targets**: hosts, address ranges, URLs or builds, listed exactly; never "everything";
   - the **time window**: a start and an end, in UTC.
2. **Its guard rails MUST refuse a run against a target outside that scope.** Every check, release
   gate and runbook of the pack that involves a run MUST be bound to the authorization entry. A run
   whose target is not in the recorded targets, or whose time is outside the window, MUST be
   refused before it starts, and a gate result recorded for such a run MUST NOT count. The pack
   MUST also add, to every design that builds a harness, the requirement template
   "IF a target is not in the authorized scope or the time is outside the window, THEN THE HARNESS
   SHALL refuse to start and SHALL name the authorization entry", with an `integration` test.
3. **Load and stress testing MUST record a ceiling and an abort rule.** The authorization for a
   load or stress test MUST also record the ceiling (the most requests per second, connections or
   bandwidth the test may generate) and the abort rule (the signal that stops the test at once, such
   as an error rate, a latency or a word from the target's owner), each as an `nfr` or `constraint`
   entry. A test can then never become a denial of service against someone else's system.
4. **No one can answer `not-applicable` or `later` to the authorization area while any other area
   of the pack is answered.** Withdrawing the authorization entry, or the end of the time window,
   puts every run-bound guard rail of the pack into **fail**, not unknown.
5. **These packs teach the discipline. They MUST NOT ship attack tooling aimed at third parties**:
   no exploit code, payload lists, target lists, credentials, or runbook steps that point at a
   system outside the run's own loopback product (6.3). Tasks MAY tell the team to build or adopt a
   harness for their own authorized targets.

> **Proposed, to settle in FTR-033's design review.** A tenth fixed check kind, `authorized_scope`,
> evaluated (a) by a walkthrough run's preflight against the runbook's declared `targets:`, and
> (b) against a gate result, which for these gates MUST carry `target` and `at` fields when it is
> recorded with `kanbanr gate record`. It passes only when every target is in the in-force
> authorization entry's list and the time is inside its window. Without it, rule 2 can be stated
> but kanbanr cannot enforce it beyond the harness's own refusal.

```yaml
- id: test-authorization
  title: The authorization to test
  asks: setup
  question: Who authorized this testing, for which targets, under which rules and in which window?
  options:
    - id: written-scope-on-file
      label: A written scope, kept in the repository
      recommended: true
      asks_value: "The scope document's path, the targets, and the window, for example 'docs/scope-2026-q4.md; staging.example.com; 2026-12-01T00:00Z to 2026-12-14T00:00Z'"
      why: Testing is lawful and safe only inside a scope the system's owner agreed in writing.
      fits_when: Always, for any system the person does not alone own and operate.
      costs: Getting the owner's written agreement before the first run, and again when the scope changes.
      records:
        - {kind: constraint, text: "Testing runs only under the authorization {value}, against its listed targets, in its window, under its rules of engagement"}
        - {kind: practice, text: "Every harness reads the authorization and refuses a target or a time outside it"}
      adds:
        checks:
          - {id: scope-on-file, at: {stage_role: build}, kind: repo_file, path: "docs/scope/", message: "No written scope is in the repository.", fix: "Add the agreed scope under docs/scope/ and name it in B-{entry}."}
    - id: own-system-only
      label: Only systems the person owns and runs, on their own machines
      why: A system you own and run alone needs no one else's permission, but still a stated scope.
      fits_when: A lab, a local build, or a scratch environment only you can reach.
      costs: The targets must still be listed; anything shared or hosted needs the written scope instead.
      asks_value: "The targets, for example 'localhost:8080 and the lab network 10.0.42.0/24'"
      records:
        - {kind: constraint, text: "Testing runs only against {value}, which the person owns and runs alone"}
```

---

## 6. Walkthrough packs

A walkthrough is an AI agent exercising the software the way a person would, with a scripted
person taking the decisions ([FTR-037](/p/kanbanr/feature/FTR-037)). A pack can ship walkthroughs
for two purposes:

- **to prove its own practices**: for example, that a project which chose "dashboards provisioned
  with the release" really gets the dashboard question, the task and the release gate;
- **to check a product's interactions**: for example, that a web shop's checkout still works the
  way a person would use it, before each release candidate.

### 6.1 What a walkthrough pack contains

A walkthrough pack is an ordinary pack. It is a walkthrough pack because some of its options add
walkthrough tests and it ships the runbooks that prove them.

```yaml
profile:
  name: release-path-walkthrough
  runbooks:
    - file: runbooks/first-release.md       # path in the pack folder
      title: From an empty folder to a first release
      proves: [first-release-walked]          # requirement template ids (4.5.1)
areas:
  - id: walkthrough-coverage
    select: many
    options:
      - id: first-release
        adds:
          requirements:
            - id: first-release-walked
              kind: functional
              text: "WHEN a release becomes a candidate, THE SYSTEM SHALL have passed the first-release walkthrough at the candidate's commit"
              test: {kind: walkthrough, describe: "walkthrough: the first-release runbook reaches a cut release with zero findings"}
          checks:
            - {id: first-release-walked-at-candidate, at: {release_stage: candidate}, kind: test_result, template: first-release-walked, message: "…", fix: "…"}
```

Rules:

- Every runbook MUST be in FTR-037's format: a Markdown doc whose first fenced `yaml` block holds
  `runbook`, `process`, `model`, `budget_usd`, `max_minutes`, `checks`, `answers` and `steps`.
  `kanbanr walkthrough lint` MUST pass on it.
- Every check marker in a runbook's `checks` MUST be a `walkthrough:` test, or the pack's one
  judgement test (`manual:`). In a pack runbook a marker names a requirement template instead of an
  item, because the pack cannot know the project's item codes:

  ```yaml
  checks:
    WT-1: {template: first-release-walked, test: "walkthrough: the first-release runbook reaches a cut release with zero findings"}
    MT-1: {template: setup-reads-as-advice, test: "manual: the setup dialog's explanations read as advice a newcomer would follow"}
  ```

  > **Proposed, to settle in FTR-033's design review.** A marker MAY use `template:` in place of
  > `item` and `requirement`. When the run records results, kanbanr resolves the template to the
  > item whose requirement was created from it (`from:`), and records the result there.
- A pack MUST carry at most one judgement test in all its runbooks and options together
  (section 4.7.1).
- Placeholders such as `{board_remote}`, `{code_remote}`, `{monitor_url}` and `{today}` are
  filled in by the run. A runbook MUST NOT contain a remote URL, an account, a server or host
  name, a person's name, or a credential. Use the placeholders.
- `answers` rules SHOULD be specific enough that the policy's fallback (the recommended option,
  then the first) rarely decides. A rule's `match` is a regular expression evaluated only by the
  walkthrough harness, with a linear-time engine; it is never evaluated on install or during
  ordinary use.
- A step that depends on the project's answers MAY use `only_if: {board: …}` so it runs only when,
  say, the dashboards area was answered.

### 6.2 How runbooks reach a project

> **Proposed, to settle in FTR-033's design review.** When a pack with `runbooks` is added, kanbanr
> copies each runbook to the board as the doc `walkthroughs/packs/<pack>/<file name>`, in the same
> commit that adds the pack, and marks it with the pack's name and version in front matter. Updating
> the pack updates the copies; removing the pack leaves them in place, marked removed. A project
> edits its own copy only by copying it to a new name.

### 6.3 Safety

A walkthrough acts as a person would. That is why it runs only where nothing real can be harmed.
These rules are kanbanr's own and a pack cannot weaken them:

- A run MUST start only when its project and board are inside `KANBANR_BOARD_FENCE`, and refuses
  otherwise. The scripted person acts only on that scratch board, through the monitor's own write
  routes or by pressing the page's buttons.
- A run pushes only to its own remotes (`remotes.env`, private scratch repositories or bare
  repositories under the run folder). Every other push is refused by kanbanr's git guard.
- A run writes nothing outside its run folder, its scratch board, its own remotes, and the target
  board's prepared records. On the target board a `walkthrough:` test is recorded as automated
  evidence (ADR-0020); a judgement test is only prepared, for the person to confirm with one click.
- A run has a budget (`budget_usd`, `max_minutes`), and stops at it with a finding.
- A pack's runbook MUST NOT ask the session to read the person's home folder, other repositories,
  or secrets; to install software; to change kanbanr's or Claude's configuration; or to contact a
  service other than the product under test running inside the run. The shared repository's
  review refuses a runbook that does (10.2).
- A product walkthrough MUST exercise a product the run itself starts inside the run folder, on a
  loopback address. It MUST NOT exercise a production system or a shared environment.

Links: [ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md),
[ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md),
[ADR-0020](/p/kanbanr/docs/file/decisions/0020-a-walkthrough-s-scripted-person-acts-onl.md), the
component doc [design/components/walkthrough.md](/p/kanbanr/docs/file/design/components/walkthrough.md),
and the guide runbook [walkthroughs/togaf.md](/p/kanbanr/docs/file/walkthroughs/togaf.md) as a
worked example of the format.

---

## 7. Composition

### 7.1 Libraries and lookup order

A pack name is looked up in layers, first match wins:

| Order | Layer | Where | Changed by |
|---|---|---|---|
| 1 | **Project** | The board library, `<board>/profiles/<name>.yaml`, shared by the projects on that board | The team, through the board's git remote |
| 2 | **Personal** | `~/.kanbanr/profiles/<name>.yaml` (or `KANBANR_PROFILES_DIR`) | The person, on any board |
| 3 | **Shared repository** | A local clone of a shared pack repository that the person added (10.1) | Its maintainers, by reviewed pull requests; the person fetches on request |
| 4 | **Built-in** | The ten starter packs in the kanbanr binary | kanbanr releases |

> **Proposed, to settle in FTR-033's design review.** FTR-033 settles three libraries (board,
> personal, built-in). FTR-044 adds the shared repository and names the first layer "project".
> This spec reads FTR-044's "project" as FTR-033's board library, and slots the shared repository
> between personal and built-in.

Whichever layer a pack came from, the project pins what it follows. `baseline.yaml`'s header lists
`packs: [{name, library, version, rev}]`, and the applied copy is kept on the board, so the
project's questions and checks never change because a library changed. A newer copy in any layer
is reported, and adopted only on request (section 8.3).

### 7.2 Overrides

A pack is overridden **whole, by name**. To change a built-in or shared pack, copy it into a
higher layer under the same name and edit it. kanbanr then resolves the higher copy, and
`kanbanr profile list` shows the shadowing ("observability: board v1.3.0, shadows built-in
v1.2.0").

- An override MUST keep every area id and option id of the pack it shadows, or bump the major
  version (section 8.2). A project that already answered an area keeps its answer either way.
- An override SHOULD be small: change a recommendation, add an option, add the team's own gate.
  A different concern is a new pack.
- There is no partial override of one area from another pack. Two packs MUST NOT define the same
  area (4.9).

> **Proposed, to settle in FTR-033's design review.** A header field `extends: <pack>@<range>`
> would let a team pack add options and change recommendations of another pack's areas without
> copying it. Not proposed for the first version: whole-pack shadowing is simpler to review.

### 7.3 One-or-many between packs

`select` belongs to an area, and an area belongs to exactly one pack, so the one-or-many rule
never spans packs. What spans packs:

- **Gating.** A `when` may name an area of a required pack. Over a `many` area it tests
  membership of the whole answer: `when: {area: runs-where, options: [kubernetes]}` holds when the
  answer is `[containers, kubernetes]`.
- **Non-goals in `many` areas.** A `non_goal` on an option of a `many` area is recorded only when
  the option is absent from the answer, and only if the option says so. For example, `runs-where:
  containers` records "No Kubernetes" only when `kubernetes` is not also chosen. A pack in another
  layer MUST NOT rely on a non-goal of a `many` area that may later gain an option by revision.
- **Exclusions.** Use `excludes` (4.9, proposed) for an option that cannot hold with another
  pack's answer, and `conflicts` for whole packs.
- **The same practice twice.** If two packs record the same practice in different words, both
  entries are kept. Authors SHOULD look at the starter packs' records before writing a practice,
  and gate on the starter area instead of repeating it.

### 7.4 Adding and removing

- `kanbanr profile add <pack>` adds a pack to the project's list; its setup areas, if any, are
  asked at once, and its `first_need` areas from then on.
- `kanbanr profile remove <pack>` removes it. Its open areas stop being asked. Its accepted
  entries stay in the baseline, marked `pack: <name> (removed <date>)`, keep their ADRs, and are no
  longer checked against designs. Its release-stage requirements are removed in the same commit.
  Adding the pack again brings the entries back unchanged.
- At setup, kanbanr proposes packs that fit the facts record (for example `web` for a project
  with a `web-ui` part). A pack MAY say which facts it fits in its README; a pack cannot make
  itself proposed.

---

## 8. Versioning

### 8.1 Version form

> **Proposed, to settle in FTR-033's design review.** FTR-033 settles `version` as a whole number
> that `profile save` raises on every content change. A published pack needs to say how big a
> change is. Proposal: `version` accepts `MAJOR.MINOR.PATCH` (semver 2.0). A whole number `N` is
> read as `N.0.0`. `profile save` on a board or personal pack raises the patch number when the
> author did not change it. A pack in the shared repository MUST use the three-part form.

The project also records each pack's `rev`, a hash of its content. The version is for people; the
`rev` is what kanbanr compares.

### 8.2 What is a breaking change

A change is judged by what it does to a project that already follows the previous version.

| Change | Bump |
|---|---|
| Remove or rename an area or an option | **Major** |
| Change an area's `select` from `many` to `one` | **Major** |
| Change an option's `records` (kind or text), `adds.release_gate`, or `adds.checks` in a way that makes an accepted entry promise something different | **Major** |
| Add `requires`, add a `conflicts`, raise the lower bound of `kanbanr` past a released version | **Major** |
| Narrow a `when` so that an answered area would no longer apply | **Major** |
| Add an area | Minor |
| Add an option to an area | Minor |
| Change `select` from `one` to `many` | Minor |
| Change the recommended option | Minor |
| Add a check or release gate to a **new** option | Minor |
| Change `touches`, `mentions` or `detect` | Minor |
| Change `question`, `title`, `label` | Minor |
| Change `why`, `fits_when`, `costs`, `explain`, `description`, README text | Patch |
| Fix a typo in a record's `text` that does not change its meaning | Patch, and the changelog says so |

When in doubt, bump higher. Reviewers in the shared repository check the bump against this table.

### 8.3 How a project upgrades

Nothing changes in a project until the person asks:

1. kanbanr notices a newer copy in the layer the pack came from. `kanbanr doctor` and the session
   start say so: new areas to answer, recommendations that changed, and whether the change is
   major. For the shared repository, "newer" means newer in the local clone; kanbanr does not
   fetch to find out (10.3).
2. `kanbanr profile diff <pack>` shows the change area by area.
3. `kanbanr profile update <pack>` adopts it. It prints the diff it applies and "answers kept: N".

What an update does and does not do:

- It **never overwrites an answer**. A changed recommendation does not change an answer already
  given.
- **New areas** become open questions, asked at first need (or at once, for `setup` areas).
- **Accepted entries keep their text, ADR and guard rails as accepted.** Entries are copied into
  the baseline when proposed, so the checks never depend on the pack file.
- A major version is refused by `update` unless `--major` is given, and the plan lists every
  answer the change affects.

### 8.4 Drift between recorded answers and a newer pack

After an update, a project's answers may no longer match the pack. kanbanr reports each case and
never repairs it on its own:

| Drift | Reported as | The person's options |
|---|---|---|
| An answer names an option the pack no longer has | "B-007 answers 'audit-trail: tagged-in-general-logs', which observability 2.0.0 no longer offers" | Keep the entry (it stays in force) or propose a revision with another option |
| An accepted option's `records` changed | "observability 2.0.0 records a different text for the option B-007 answers" | Propose a **refresh revision**, which supersedes the old entries with the new ones, or keep them |
| An accepted option gained or lost a guard rail | "observability 2.0.0 adds the `dashboards-provisioned` gate at main to the option B-012 answers; the project's stages do not require it" | Accept a refresh revision to take the guard rail, or keep the old promise |
| An answered area's `when` no longer holds | "area 'dashboards' no longer applies under observability 2.0.0; its entries stay in force" | Withdraw the entries by revision, or keep them |
| An area was removed | As a removed pack's area: entries kept, no longer asked | Same as above |

> **Proposed, to settle in FTR-033's design review.** The refresh revision: one proposed revision
> per pack update that has changed records or guard rails for accepted options, listing each
> entry's old and new text. Accepted on the Baseline page like any revision. Without it, guard
> rails would either change silently or never change.

The changelog (`CHANGELOG.md`) MUST have one section per version, newest first, with the date and
three lists: **Added**, **Changed**, **Removed**, naming area and option ids. A major version's
section MUST also say, for each changed or removed option, what a project that answered it should
do.

---

## 9. Testing a pack

A pack is tested like code, because projects build on it. The tests below MUST pass before a pack
enters the shared repository, and SHOULD pass for any pack a team shares on a board.

### 9.1 Lint and schema validation

`kanbanr profile check <file>` validates the pack without adding it anywhere. It reports every
problem it finds, each naming the area or option and the fix. Section 12 lists the rules. In
short:

- the YAML parses, and every field has the right type;
- ids are slugs and unique; reserved ids are not used;
- every `when` names an existing area and options, in this pack or a required one;
- every `first_need` area has `touches`;
- every option has `why`, `fits_when` and `costs`, within their lengths;
- every `nfr` record has an ISO 25010 characteristic kanbanr knows;
- every `gate` is a readiness check kanbanr knows; every `release_gate` names a stage kanbanr
  knows and a gate the starter packs or the header's `gates` declare;
- every check has a known kind, a known `at`, and the parameters its kind needs;
- every requirement template classifies as EARS;
- no path is absolute or contains `..`;
- the pack has at most one manual test;
- no text contains an e-mail address, a URL with credentials, or a host name outside
  `example.com`, `example.org` and `localhost` (proposed: the privacy lint).

The shared repository adds a **folder lint**: the file layout of 3.4, the file name matches the
pack name, `CHANGELOG.md` has a section for the version, the version is higher than the last tag,
and the bump matches the change (8.2) as far as a diff against the previous tag can tell.

### 9.2 Example answers

Each pack in the shared repository MUST ship at least two example answer sets under
`tests/answers/`. Each is a file in the format `kanbanr baseline propose --answers` reads, with a
short note saying what kind of project it stands for:

```yaml
# tests/answers/saas-with-audit.yaml
note: A multi-tenant SaaS with accounts and payments, run on Kubernetes
answers:
  - {area: observability-needs, options: [general, audit]}
  - {area: general-observability, options: [otel-to-shared-instance], value: "the organisation's OTLP endpoint"}
  - {area: audit-trail, option: separate-append-only-sink, value: "object storage with object lock, 7 years"}
  - {area: dashboards, options: [service-health, release-view, audit-review]}
  - {area: alerting, later: true}
```

Together, the example sets MUST choose every option of every area at least once, and MUST use
both reserved answers at least once. `kanbanr profile test` (proposed, 9.3) proposes each set
against a scratch baseline and compares the entries it makes with the expectations.

### 9.3 The pack test and its fixture board

> **Proposed, to settle in FTR-033's design review.** A command `kanbanr profile test <folder>`
> runs a pack's tests from `tests/pack-test.yaml`. It builds a scratch board inside the fence,
> never on a real board, and removes it after the run unless `--keep` is given.

```yaml
# tests/pack-test.yaml
pack: observability
fixture:
  facts: {languages: [go], runtimes: [native], production: [kubernetes], parts: [api, web-ui], data: [sql]}
  packs: [core]                    # followed before this one
  answers: [{area: project-kind, option: both}, {area: runs-where, options: [kubernetes]}]
cases:
  - answers: answers/saas-with-audit.yaml
    expect:
      entries:                       # kind and text, after templating
        - {kind: constraint, text: "Audit events go to object storage with object lock, 7 years, append-only, readable by the audit role only"}
        - {kind: nfr, iso25010: [Security, Reliability], text: "An audit event is never sampled, edited or dropped"}
      adrs: 3                        # one per constraint entry
      release_stages:
        main: {requires: [dashboards-provisioned]}
      asked_at_first_need:
        - {design: "The orders service emits structured logs and a latency metric", areas: [observability-needs]}
  - answers: answers/internal-tool-logs-only.yaml
    expect:
      release_stages: {main: {requires: []}}
reach:                               # the fixture must reach these release stages
  - stage: candidate
    with: {gate_results: [], repo: {files: ["dashboards/service-health.json"]}}
  - stage: main
    with: {gate_results: [{gate: dashboards-provisioned, passed: true}]}
    refused_without: [dashboards-provisioned]
```

A pack test passes when:

1. every case's answers are proposed and accepted on the fixture board as the person would
   (the test acts as the person on the scratch board only, as a walkthrough's scripted person
   does), and the entries, ADRs and release-stage requirements match `expect`;
2. every `asked_at_first_need` design asks exactly the listed areas, once;
3. the fixture release **reaches each listed stage** with the given gate results and repository
   files, and is **refused** at a stage when a required gate is missing, with the check's
   message;
4. removing the pack from the fixture removes its stage requirements and keeps its entries,
   marked removed.

Point 3 is the important one: a pack's guard rails are only proven when a release can pass them
and is stopped without them.

### 9.4 Walkthrough packs

A walkthrough pack's runbooks MUST pass `kanbanr walkthrough lint`. The shared repository's
continuous integration does not run them, because a run needs a model account and costs money.
Its review asks for one recorded run's `metrics.md` and `findings.md` in the pull request,
produced on a scratch board inside the fence.

---

## 10. Publishing

### 10.1 The shared repository

Packs are shared through a public git repository, one folder per pack. Its layout:

```text
packs/
├── README.md                    # what the repository is; how to add it; how to contribute
├── CONTRIBUTING.md              # the review criteria of 10.2
├── LICENSE                      # the repository's licence; each pack also states its own
├── index.yaml                   # generated by CI: every pack, version, rev, sha256 (10.3)
├── keys/allowed_signers         # the maintainers' public signing keys (10.3)
├── packs/
│   ├── observability/           # a folder per pack, as in 3.4
│   ├── devsecops/
│   ├── web-accessibility/
│   └── ai-evaluation/
└── tools/
    └── lint.yaml                # configuration of the folder lint; data only
```

- A pack is released by a **tag** `<pack>/v<version>`, for example `observability/v1.2.0`.
- `index.yaml` lists, for each tag, the pack's name, version, `rev`, the sha256 of its pack file,
  its `kinds` and `concerns` tags, and its `kanbanr` range. It is generated by the repository's CI
  from the tags and committed; it is never edited by hand.
- The repository's own CI runs `kanbanr profile check`, the folder lint and `kanbanr profile test`
  for every changed pack, with a released kanbanr binary pinned by checksum.

How a person uses it:

```text
kanbanr profile source add <git url>        # once: clones the repository into kanbanr's cache
kanbanr profile list --source <name>        # what it offers
kanbanr profile add observability           # adds the newest version in the project's range
kanbanr profile fetch                       # later, on request: fetch new tags
```

> **Proposed, to settle in FTR-033's design review.** The commands `profile source add|list|remove`
> and `profile fetch`. FTR-044 writes `kanbanr pack add <git url | name>`; FTR-033 settles
> `kanbanr profile …`. This spec uses `profile`, and proposes `pack` as an alias.

### 10.2 Pull-request review criteria

Contributions come as pull requests. A pull request changes one pack. A reviewer MUST check each
point below and the pull request MUST NOT be merged while one fails:

1. **CI is green**: `profile check` with no warnings, the folder lint, `profile test`.
2. **Every option teaches**: `why`, `fits_when` and `costs` are true, specific and fair to every
   option, including the ones the author would not pick.
3. **Every answer records something checkable**, or gates other areas. No option is noise.
4. **The recommendation is defensible** for most projects that would add the pack, and its `why`
   says so.
5. **Guard rails are proportionate**: each release gate or check guards something the option
   promised, and its message and fix read as section 5.3.4 asks.
6. **Manual tests**: at most one, and only for judgement (4.7.1).
7. **The version bump matches the change** (8.2), and the changelog says what a project should do
   about a major change.
8. **No identity or private detail**: authors as roles; no names, e-mail addresses, organisations,
   servers or credentials anywhere in the folder.
9. **No overlap**: the pack does not redefine a concern a starter or shared pack already asks.
   If it should replace one, it says so and declares `conflicts`.
10. **Runbooks** (walkthrough packs): lint passes, a recorded run is attached, and the runbook stays
    inside the safety rules of 6.3.
11. **Licence**: an accepted SPDX expression, and nothing in the folder copied from a source under
    another licence.

Two maintainers' approvals are needed for a new pack or a major version; one for minor and patch.
Maintainers sign release tags (10.3); contributors do not need signing keys.

### 10.3 Provenance

- **kanbanr never fetches a pack the person did not add.** It contacts a repository only when the
  person runs a command that names it (`profile source add`, `profile fetch`, `profile add <git
  url>`). There is no background fetch, no update check on start, no telemetry, and no default
  source. Claude may propose adding a pack; adding it from a URL or a shared repository is the
  person's own command or their explicit request.
- **Signed tags.** Every release tag in the shared repository MUST be signed by a maintainer's key
  listed in `keys/allowed_signers`. kanbanr verifies the signature when it reads a tagged pack
  (`git verify-tag` semantics, SSH or OpenPGP signatures) against the allowed-signers file the
  person accepted when they added the source.

  > **Proposed, to settle in FTR-033's design review.** On `profile source add`, kanbanr shows the
  > repository's allowed signers and asks the person to accept them once; it stores the accepted
  > file and warns on any later change to it. An unsigned or badly signed tag is refused.
- **Checksums.** The project records, for each pack it follows, `{name, library, version, rev}`
  and, for a shared-repository pack, `source: {url, tag, commit, sha256}`. kanbanr checks the pack
  file's sha256 against `index.yaml` and against the tag's tree before adding or updating, and
  refuses a mismatch.
- **The applied copy is the truth.** The pack as adopted is copied to the board, so a project's
  questions and checks never depend on a repository staying online or unchanged.
- **A pack added from a plain URL** (not a repository) is imported into the personal or board
  library after `profile check`, with its sha256 recorded; it has no signature and the listing says
  "unsigned, imported from a URL".

### 10.4 Security: a pack is data

This section is normative for kanbanr as well as for authors.

1. **A pack MUST NOT run code, and kanbanr MUST NOT run code from a pack, on install or ever.**
   Adding, updating, listing, checking, asking or removing a pack reads YAML and copies text. There
   are no install hooks, no scripts, no templates with logic, no plugin points.
2. **Checks run only through kanbanr's fixed check kinds** (5.3.2). kanbanr carries the code for
   each kind. A pack supplies parameters, never logic. A pack cannot add a kind, call a program,
   open a socket, or read an environment variable.
3. **No pattern language.** `touches`, `mentions`, `detect` and check paths are tokens, paths and
   substrings, never regular expressions, globs beyond `*.ext`, or shell. A runbook's `answers`
   rules are the one place regular expressions appear, evaluated only by the walkthrough harness
   with a linear-time engine.
4. **Reads are bounded.** Detection walks at most four folders deep and 20 000 entries, skips
   `.git`, `node_modules`, `target`, `dist`, `build`, `vendor` and `.venv`, and reads at most
   256 KiB of a file. Check paths stay inside the repository; `..` and absolute paths are refused.
5. **Texts are text.** Every string from a pack is shown as plain text on the monitor and in the
   terminal, never rendered as HTML or Markdown that could carry links, images or scripts.
6. **No secrets, no identities.** A pack MUST NOT contain credentials, tokens, private URLs or
   personal data. The privacy lint (9.1) refuses the common forms.
7. **Walkthroughs stay in the fence.** A pack's runbook runs only inside the fence, under the
   rules of 6.3, which a pack cannot weaken.
8. **The person accepts.** Nothing a pack records is in force until the person accepts the
   revision on the monitor or in their terminal. A pack cannot accept, and Claude cannot accept.
9. **Security testing and load testing are authorized first** (5.4). A pack for them MUST record
   the written scope, the rules of engagement, the targets and the time window before anything
   else; its guard rails MUST refuse a run against a target outside that scope or window; a load
   or stress test MUST record a ceiling and an abort rule. Such a pack teaches the discipline and
   MUST NOT ship attack tooling, payloads, target lists or credentials aimed at third parties. The
   shared repository refuses a pack that does, and removes a published one found to.

A pack that tries to get around any of these, for example by asking Claude in a task to run a
downloaded script, is refused in review and removed from the shared repository. Tasks are text for
a person or Claude to read; a reviewer MUST refuse a task that tells anyone to run code fetched from
outside the project.

---

## 11. Kinds of work and software

The person's framing (16 Nov 2026): all of these packs involve knowledge work in which Claude
produces artifacts that go into production or live use. So packs are written for **kinds of work**
as well as kinds of software. A firmware guide, a penetration-testing engagement, an audit and a
creator's publishing all have choices, reasons and release disciplines a pack can teach and guard.
The person's list of pack families is kept on the board as
[notes/practice-packs.md](/p/kanbanr/docs/file/notes/practice-packs.md) and grows over time.

The tag `kinds` in the header says which kind of software a pack is written for (11.1 to 11.5);
`tags.concerns` says which kind of work (11.6 to 11.10). This section says what packs of each kind
typically cover, with example areas. The examples are sketches: ids, the question and the options'
ids, with the records and texts left out.

> **Proposed, to settle in FTR-033's design review.** `tags.work`: one or more of `development`,
> `os-layer-guide`, `security-harness`, `security-testing`, `load-testing`, `audit`,
> `process-engineering`, `content-creation`, so the shared repository can list packs by kind of
> work. Until settled, use `tags.concerns`.

### 11.1 System software (`system`)

Operating-system components, embedded firmware, compilers, databases, drivers, runtimes,
libraries with a C ABI. Typical concerns:

- **memory safety**: the language's guarantees, how `unsafe` or raw pointers are fenced, sanitisers
  and fuzzing in CI;
- **ABI and API stability**: what a minor version may change, symbol versioning, a checked
  public surface;
- **cross-compilation**: the target triples, the toolchain, how each target is tested;
- **real-time**: deadlines, worst-case execution time, allocation in hot paths;
- **resource budgets**: binary size, memory ceiling, start-up time.

```yaml
- id: memory-safety
  asks: setup
  question: How does the project keep memory-unsafe code contained?
  options:
    - id: safe-language-unsafe-audited     # records: practice "every unsafe block has a SAFETY comment and a test"; gate via checks: repo_file
    - id: sanitizers-and-fuzzing           # records: practice; release_gate {stage: main, gate: fuzz}
    - id: none-yet
- id: abi-stability
  asks: first_need
  touches: [ABI, "*.h", extern, symbol, soname, public API]
  question: What may a minor release change in the public interface?
  options:
    - id: semver-checked                   # records: constraint; release_gate {stage: tag, gate: api-diff}
    - id: unstable-before-1-0              # records: non_goal "No ABI promise before 1.0"
```

### 11.2 Business software (`business`)

Line-of-business applications, back-office tools, ERP and CRM extensions, internal portals.
Typical concerns:

- **data retention and deletion**: how long each kind of record is kept, legal holds, deletion on
  request;
- **audit**: who changed what, and who can read the trail (the starter `observability` pack's
  `audit-trail` area);
- **internationalisation**: locales, time zones, currencies, right-to-left text;
- **accessibility**: the standard the screens meet and how it is checked;
- **approvals and segregation of duties**: who may approve what.

```yaml
- id: accessibility-level
  asks: first_need
  when: {area: project-kind, options: [screen, both]}
  touches: [screen, page, form, button, contrast, keyboard, screen reader, aria]
  question: Which accessibility standard do the screens meet?
  options:
    - id: wcag-2-2-aa         # records: nfr (Interaction Capability), practice; checks: test_result e2e "axe"
    - id: wcag-2-2-a
    - id: internal-best-effort
- id: retention-schedule
  asks: first_need
  touches: [retention, delete, archive, legal hold, purge, GDPR]
  question: Where is the retention schedule kept, and who owns it?
  options:
    - id: schedule-doc-per-record-type     # records: practice; checks: doc "design/retention.md"
    - id: inherited-from-platform
```

### 11.3 SaaS and PaaS (`saas-paas`)

Hosted products and platforms that others build on. Typical concerns:

- **tenancy**: shared or isolated data, noisy neighbours, per-tenant limits;
- **service level objectives**: what is promised, how it is measured, the error budget;
- **observability**: general and audit, dashboards per release (the starter `observability` pack);
- **deployment**: progressive delivery, rollback, approval (the starter `devsecops` pack);
- **API lifecycle**: versioning, deprecation, rate limits.

```yaml
- id: tenancy-model
  asks: setup
  question: How are customers' data kept apart?
  options:
    - id: shared-schema-tenant-column     # records: constraint, practice "every query filters by tenant"; checks: katalogr_view
    - id: schema-per-tenant
    - id: database-per-tenant
- id: slos
  asks: first_need
  touches: [SLO, availability, error budget, uptime, latency target]
  question: Which service level objectives does the product promise?
  options:
    - id: availability-and-latency        # asks_value: the targets; records: nfr (Reliability, Performance Efficiency)
    - id: internal-only
```

A tenancy check could use katalogr's code view to confirm, for example, that no module outside the
data layer calls the database driver directly:

```yaml
checks:
  - id: data-access-through-the-repository-layer
    at: {release_stage: candidate}
    kind: katalogr_view
    query: 'callers "db::raw_query" --level module'
    expect: {max_nodes: 1}
    unknown: allow
    message: "Code outside the data layer calls the database directly."
    fix: "Route the calls through the repository layer, so every query filters by tenant (B-{entry})."
```

### 11.4 AI tools (`ai-tools`)

Products that call or contain a model: assistants, agents, classifiers, retrieval systems.
Typical concerns:

- **evaluation sets**: what "good" means, held-out sets, thresholds that block a release;
- **model and version pinning**: which model and which version, and how a change is evaluated
  before it ships;
- **prompt and data provenance**: where prompts, examples and training or retrieval data came
  from, and their licences;
- **safety**: harmful output, prompt injection, tool permissions, a human in the loop for actions;
- **cost budgets**: per request, per user, per month, and what happens at the limit.

```yaml
- id: model-pinning
  asks: setup
  question: How is the model the product uses chosen and changed?
  options:
    - id: pinned-version-evaluated-on-change   # records: constraint, practice; release_gate {stage: main, gate: eval-suite}
    - id: provider-alias
- id: eval-sets
  asks: first_need
  touches: [eval, evaluation, benchmark, golden set, prompt, judge]
  question: What must pass before a change to prompts or models ships?
  options:
    - id: versioned-sets-with-thresholds
    - id: spot-checks-by-a-person
```

The `ai-evaluation` example pack beside this doc works these areas out in full.

### 11.5 Any kind (`any`)

Some packs fit everything: code review, supply chain, documentation, licences. Tag them `any` and
keep them free of assumptions about where the software runs. Gate on `core`'s `project-kind` or
`runs-where` areas when a question only makes sense for some projects.

### 11.6 Guides by the layers of the operating system

Mostly for the open-source community. One pack per layer, each with its own build, ABI, testing and
release discipline: firmware and boot, kernel and drivers, system libraries and runtimes, services
and daemons, user space and applications. A layer pack SHOULD `require` nothing but `core`, so a
project picks only the layers it works in, and SHOULD say in its README which upstream conventions
it follows (a kernel's coding style, a distribution's packaging policy) without copying their text.

```yaml
- id: driver-upstreaming
  asks: first_need
  touches: [driver, module, "*.ko", device tree, upstream, patch series, maintainer]
  question: Is the driver meant to go upstream, and how are its patches prepared?
  options:
    - id: upstream-first           # records: practice "patches follow the upstream style and are checked by its tools before sending"; adds tasks; release_gate {stage: tag, gate: style-check}
    - id: out-of-tree-dkms         # records: constraint "the module builds out of tree against each supported kernel"; checks: test_result per kernel
    - id: vendor-tree-only         # records: non_goal "No upstream submission"
```

### 11.7 Ethical hackers building test harnesses

People building harnesses that test websites, software and networks for weaknesses. The work
product is the harness and its reports, which run against real systems, so section 5.4 applies in
full: the authorization area comes first and every other area is gated on it. Typical concerns:
how the harness enforces scope, how findings are recorded and disclosed, how test data and
captured evidence are protected, and how the harness itself is kept from becoming a weapon (no
default targets, no bundled payloads aimed at others).

```yaml
- id: harness-scope-enforcement
  asks: first_need
  when: {area: test-authorization, options: [written-scope-on-file, own-system-only]}
  touches: [harness, target, scanner, crawler, probe, scope, allow-list]
  question: How does the harness refuse a target outside the authorized scope?
  options:
    - id: allow-list-from-authorization   # records: practice "the harness reads its targets only from the authorization entry and refuses anything else"; adds.requirements: the scope-refusal template (5.4) with an integration test
    - id: network-isolation-plus-allow-list  # records: constraint "the harness runs in a network that can reach only the listed targets"
```

### 11.8 Penetration testing, and load and stress testing

Engagements rather than tools: planning, running, reporting and retesting. Section 5.4 applies in
full. Load and stress packs also record the ceiling and the abort rule. Typical concerns: the
engagement's phases and their sign-offs, evidence handling, report structure and severity scale,
retest after fixes; for load, the workload model, the environment (never shared production
without the owner's agreement), the ceiling, the abort rule and who can call a stop.

```yaml
- id: load-ceiling-and-abort
  asks: setup
  when: {area: test-authorization, options: [written-scope-on-file, own-system-only]}
  question: What is the most load the test may generate, and what stops it at once?
  options:
    - id: stated-ceiling-with-automatic-abort
      # asks_value: the ceiling and the abort signal, e.g. "500 requests/s; abort at 5 % errors or p95 over 2 s"
      # records: nfr (Reliability, Safety) "the test never exceeds {value}"; constraint "the test stops at once on the abort signal, or on a word from the target's owner"
      # adds.checks: authorized_scope (proposed) at stage_role build; release_gate {stage: main, gate: load-test} counted only inside the window
    - id: stated-ceiling-manual-abort    # records the same ceiling; abort by a named person watching the run
```

### 11.9 Auditors, process management and engineering teams

Internal, concurrent and external auditors, and teams that run a process: the work product is
evidence, sampling, findings and their follow-up, kept as the work is done rather than collected
afterwards ([FTR-029](/p/kanbanr/feature/FTR-029)). A pack here mostly asks how evidence is kept and
judged, and its guard rails read the board: a release stage waits until the sample is drawn and
every finding has an owner and a due date. Evidence, not certification: such a pack records what
was looked at and decided, it never claims compliance.

```yaml
- id: evidence-sampling
  asks: first_need
  touches: [sample, evidence, control, finding, audit, walkthrough of the control, test of design]
  question: How are items sampled for audit, and where is the evidence kept?
  options:
    - id: random-sample-per-release       # asks_value: the size or rate; records: practice "a random sample of {value} items per release is drawn from the board and its evidence linked"; checks: doc "audit/<release>/sample.md" at release_stage candidate
    - id: every-item-continuous           # records: practice "each item's evidence is linked as it closes"; checks: board_check tests_green, all items
    - id: external-auditor-defines        # records: constraint "the external auditor's sampling plan, kept at {value}, governs"
```

### 11.10 A creator: content that goes live

Content and media produced with Claude that goes live: articles, documentation sites, video
scripts, newsletters, course material. The release is a publication. Typical concerns: drafts and
review, fact-checking, rights and attribution (licences of quoted material and media, disclosure of
AI assistance where the platform or the audience expects it), accessibility of the published form,
the publishing step, and measuring what was published.

```yaml
- id: rights-and-attribution
  asks: first_need
  touches: [image, quote, citation, licence, license, stock, music, attribution, credit]
  question: How are the rights to quoted and reused material checked before publishing?
  options:
    - id: source-and-licence-per-asset   # records: practice "every reused asset names its source and licence in the draft's asset list"; checks: doc at release_stage tag; manual (the pack's one judgement test): "manual: the published piece credits its sources fairly and reads as the creator's own voice"
    - id: own-material-only              # records: non_goal "No third-party material is reused"
```

---

## 12. Validation rules at a glance

| # | Rule | Level |
|---|---|---|
| V1 | The file parses as YAML with `profile` and `areas` | MUST |
| V2 | `profile.name` is a slug, at most 40 characters, and equals the file name | MUST |
| V3 | `profile.description` is set | MUST |
| V4 | `requires` names packs that exist in some layer; no cycle | MUST |
| V5 | Area ids are slugs, unique in the pack and across every followed pack | MUST |
| V6 | `asks` is `setup` or `first_need`; `select` is `one` or `many` | MUST |
| V7 | A `first_need` area has non-empty `touches` | MUST |
| V8 | `when.area` names an area of this pack or a required one, not itself; `when.options` are its options | MUST |
| V9 | An area has at least two options (at most twelve, proposed) | MUST |
| V10 | Option ids are slugs, unique in the area, never `later` or `not-applicable` | MUST |
| V11 | At most one `recommended` per `one` area | MUST |
| V12 | Every option has `why`, `fits_when`, `costs` within their lengths | MUST for built-in and shared packs; SHOULD otherwise |
| V13 | `records[].kind` is one of the four; `text` is not empty | MUST |
| V14 | `iso25010` is set on every `nfr` and only on `nfr`, with known characteristics | MUST |
| V15 | `adds.gate` is a readiness check kanbanr knows | MUST |
| V16 | `adds.release_gate.stage` is `candidate`, `main` or `tag`; its gate is a starter gate or declared in `profile.gates` | MUST |
| V17 | `detect` paths and check paths are relative, without `..` | MUST |
| V18 | An option with `asks_value` uses `{value}` in at least one record, or the value is pointless | SHOULD |
| V19 | Requirement templates classify as EARS; `nfr` templates have `iso25010` and a `scenario` with a measure | MUST (proposed) |
| V20 | Checks have a unique id, a known `kind`, a known `at`, the kind's parameters, `message` and `fix` | MUST (proposed) |
| V21 | At most one manual test in the pack; its text starts with `manual:` and names a judgement | MUST |
| V22 | No e-mail address, credential, or host name outside `example.*` and `localhost` in any text | MUST (proposed) |
| V23 | Header fields `kanbanr`, `licence`, `authors` (roles only) and `tags.kinds` are set | MUST in the shared repository (proposed) |
| V24 | `touches` tokens are not so common that most designs match them | SHOULD |
| V25 | A pack tagged `security-testing` or `load-testing` has a `setup` authorization area recording scope, rules of engagement, targets and window; every other area is gated on it; load packs record a ceiling and an abort rule; no attack tooling, payloads or target lists aimed at third parties | MUST (5.4) |

---

## 13. Open questions for FTR-033's design review

Each question names where FTR-033 is silent or says two things, and this spec's proposal.

| # | Question | This spec proposes |
|---|---|---|
| Q1 | **Version form.** FTR-033 has `version` as a whole number raised by `profile save`; publishing needs to say how big a change is | `MAJOR.MINOR.PATCH`, with a whole number read as `N.0.0` and `profile save` raising the patch (8.1) |
| Q2 | **Manifest fields.** `kanbanr` range, `licence`, `authors` as roles, `tags.kinds`, `conflicts`, `gates`, `runbooks`, `homepage` | Additive header fields, required in the shared repository (3.3) |
| Q3 | **The shared repository as a library layer**, and what FTR-044's "project" layer is | Project = FTR-033's board library; order project → personal → shared → built-in (7.1) |
| Q4 | **`adds.gate` is used for two things** in FTR-033's starter table: readiness checks (`code-review`) and release-stage gate results (`dashboards`, `static-analysis`) | `adds.gate` only for readiness checks; every release-stage requirement uses `adds.release_gate` (5.1, 5.2) |
| Q5 | **Where `release_gate` lives.** FTR-033 writes `Records.adds.release_gate` with `when: <option>`, while `adds` sits on the option | On the option's `adds`; `when` dropped as redundant; a list allowed (5.2) |
| Q6 | **Checks beyond gate results.** FTR-033 lets an answer require only a readiness check or a recorded gate | `adds.checks` with nine fixed kinds (board_check, baseline, fact, catalog_row, doc, gate_result, test_result, repo_file, katalogr_view), bound by `at` to a release stage or a stage role, with pass / fail / unknown and composed messages (5.3) |
| Q7 | **Requirement templates.** FTR-033's options add plain `tests` and `tasks` | `adds.requirements` in EARS form with a test kind, traced with `from:` (4.5.1) |
| Q8 | **An NFR's measure.** FTR-033 says an NFR carries a measure, but `Records` has no field | `records[].measure` (4.5) |
| Q9 | **Two packs, one manual test.** kanbanr allows one manual test per item; two packs touching one design could each add one | The design keeps one and names the other as retired or covered; `kanbanr check` flags the second; a pack carries at most one in total (4.7.1) |
| Q10 | **Several recommended options in a `many` area.** FTR-033's validation allows one; its starter `dashboards` row marks two | Allow several in a `many` area (4.8) |
| Q11 | **Option-level `explain` and area-level `explain`.** "Explain the options" prints `fits_when` and `costs`; nothing carries background | Optional `explain` on both, plain text, at most about 120 words (4.2, 4.4) |
| Q12 | **`when` over facts.** Today only areas gate areas | `when: {fact: …, any: […]}`, reusing `Detect::Fact` (4.2.2) |
| Q13 | **Pack conflicts and option exclusions.** FTR-033 has `requires` and unique areas only | `profile.conflicts` and `options[].excludes` (4.9) |
| Q14 | **Guard rails after a pack update.** Entries copy their text at proposal; nothing says what happens when a new pack version changes an accepted option's records or gates | The refresh revision, proposed per update and accepted by the person (8.4) |
| Q15 | **Runbooks in packs.** Where they land on the board, and how a marker names a requirement it cannot know by code | Copied to `walkthroughs/packs/<pack>/`; markers name a requirement template (6.1, 6.2) |
| Q16 | **Pack tests.** No command tests a pack against a fixture | `kanbanr profile test` over `tests/pack-test.yaml`, on a scratch board inside the fence, including reaching and being refused at release stages (9.3) |
| Q17 | **Command names.** FTR-044 writes `kanbanr pack add`; FTR-033 settles `kanbanr profile …` | `profile`, with `pack` as an alias; new `profile source add|list|remove`, `profile fetch`, `profile test` (10.1) |
| Q18 | **Signature trust.** Whose keys a person trusts for a shared repository | The person accepts the repository's `allowed_signers` once on `source add`; changes are warned; unsigned tags refused (10.3) |
| Q19 | **Sizes and the privacy lint.** No limits are stated | 256 KiB, 60 areas, 12 options; a lint for e-mail addresses, credentials and host names (3.5, 9.1) |
| Q20 | **The count of starter packs.** FTR-033's Where lists ten pack files; its task P11 says eight | Ten: `core`, `observability`, `pipeline`, `devsecops`, `web`, `api`, `data`, `containers`, `kubernetes`, `infra` |
| Q21 | **ISO 25010 edition.** kanbanr's vocabulary is the 2023 edition (nine characteristics, `Usability` refused); FTR-033's examples use names valid in both | State the 2023 edition in the pack format and the docs; sub-characteristics after a colon (4.5) |
| Q22 | **Enforcing the authorization scope** (5.4). FTR-033's guard rails cannot compare a run's target with a recorded scope | A tenth fixed check kind, `authorized_scope`, checked at a walkthrough's preflight and against gate results that carry `target` and `at` |
| Q23 | **Packs by kind of work.** `tags.kinds` names kinds of software only, while the person's families are kinds of work (OS-layer guides, harnesses, testing engagements, audit, content) | `tags.work` beside `tags.kinds` (11) |
| Q24 | **Baseline decisions in a runbook.** FTR-037's harness has decisions for approvals, sign-offs, promotions and prepared records, but none for accepting a baseline revision, and no `{project}` placeholder for page claims | A `press` or `decide` on a `baseline` page and an `accept_baseline` decision, and a `{project}` placeholder filled by the run (the walkthrough example uses both) |

---

## 14. Affects docs

- [FTR-044](/p/kanbanr/feature/FTR-044): the item this spec serves.
- [FTR-033](/p/kanbanr/feature/FTR-033): the pack format this spec must match; its design review
  settles section 13.
- [FTR-037](/p/kanbanr/feature/FTR-037), [design/components/walkthrough.md](/p/kanbanr/docs/file/design/components/walkthrough.md),
  [walkthroughs/togaf.md](/p/kanbanr/docs/file/walkthroughs/togaf.md): the runbook format.
- [FTR-039](/p/kanbanr/feature/FTR-039): the judgement-only rule for manual tests.
- [FTR-005](/p/kanbanr/feature/FTR-005): the facts record and the content catalog that `detect`
  and the `fact` and `catalog_row` checks read.
- [FTR-016](/p/kanbanr/feature/FTR-016): the optional katalogr link the `katalogr_view` check reads.
- [notes/practice-packs.md](/p/kanbanr/docs/file/notes/practice-packs.md): the person's list of
  pack families, folded into section 11, and the authorization rule of 5.4.
- [FTR-029](/p/kanbanr/feature/FTR-029): evidence kept as the work is done, for audit packs.
- [FTR-040](/p/kanbanr/feature/FTR-040): the public pack pages that explain areas and options before
  anyone adds a pack.
- [design/process-library.md](/p/kanbanr/docs/file/design/process-library.md): the libraries packs
  share with saved processes.
- [ADR-0013](/p/kanbanr/docs/file/decisions/0013-shared-processes-are-board-data.md),
  [ADR-0016](/p/kanbanr/docs/file/decisions/0016-verdicts-are-taken-on-the-monitor-never.md),
  [ADR-0018](/p/kanbanr/docs/file/decisions/0018-claude-prepares-a-decision-s-evidence-th.md),
  [ADR-0020](/p/kanbanr/docs/file/decisions/0020-a-walkthrough-s-scripted-person-acts-onl.md).

