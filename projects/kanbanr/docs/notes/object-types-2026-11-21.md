# Object types: Kanbanr as a domain-neutral system of record

The person, 21 Nov 2026: "What if we keep adding additional use cases? What if we make it a point where Kanbanr stays neutral?" Their proposal: a complex structure defined by an imported schema (JSON Schema / OpenAPI, or XSD); a UI form designed with an agent's help and kept on the board; lifecycles as state charts on attributes, several per object; the board's lanes drawn from the lifecycle the person picks; built-in forms for features, defects, chores and the rest; what is editable decided by the form. "Please evolve this to a point where it is easier for the user to introduce new documents/objects to manage."

This note evolves that proposal. It is a proposal for the person to correct.

## 1. The idea in one line

**Kanbanr keeps records of objects; an object's type says what it holds, how it moves and how it is shown.** Features, defects and chores stop being special: they are the first types Kanbanr ships, defined the same way as a test case, a requirement document, a risk or a contract a team adds.

## 2. An object type is four parts, all plain files on the board

| Part | What it says | Source |
|---|---|---|
| **Schema** | the fields, their types, what is required, enumerations, nested parts, references to other objects | imported from JSON Schema or an OpenAPI component, or from an XSD (a documented subset), or written by hand |
| **Lifecycles** | one or more state charts, each bound to one field (`status`, `severity_triage`, `verification`…): states, transitions, and what each transition requires (the gates and named sign-offs Kanbanr already has) | a pack, or designed in conversation |
| **Forms** | how an object of the type is shown and edited: sections, widgets, which fields are editable, required or hidden in which state, for which role (person or agent) | designed with an agent, previewed live |
| **Rules** | code prefix, which lifecycle is the default, links the type may have ("a defect *fails* a test case"), what counts as evidence | small YAML |

A type lives at `types/<type>/` on the board, versioned like everything else. The person can also keep types in a personal library and reuse them on other boards, and packs carry them ([FTR-044](/p/kanbanr/feature/FTR-044)).

## 3. Lifecycles, made first-class

- **A lifecycle is a state chart bound to a field.** Today's workflow (statuses, transitions, gates) is exactly one such chart bound to `status`; nothing that works today changes meaning.
- **Several lifecycles per type, independent of each other.** A defect can have `status` (new → triaged → fixing → retest → closed) and `verification` (unverified → reproduced → confirmed) at once. A transition on one may require a state on another ("closed requires verification = confirmed"), expressed as a gate.
- **The board draws lanes from the lifecycle the person picks**, per type: the default one unless they choose another. Sprints, plans and the flow measures follow the default lifecycle; others are views.
- **Only the lifecycle moves its field.** A form never offers a lifecycle field as a free edit; it offers the transitions the chart allows from the current state, each with what it still needs. That is how "the UI creates, edits and transitions objects the way the process allows".

## 4. Forms decide what is editable, the core decides what is valid

- **One validator.** The schema and the lifecycle's rules are checked in the core, for every write from the CLI, an agent or the monitor. A form can hide or lock a field, but cannot make an invalid object valid.
- **Forms are declarative.** Sections, field widgets (text, markdown, enum, date, number, reference picker, table for repeated parts), per-state and per-role editability, conditional visibility. No code in a form, so a board's forms are safe to share and render the same on every machine.
- **Read, create, edit and transition** are views of one form, not four forms.

## 5. Making it easy to introduce a new object

The person should get from "we need to track X" to a working type in one sitting:

1. **Say it, or bring a schema.** "We need to track test cases with steps, data variants and an owner" — or point at an OpenAPI component or an XSD.
2. **The agent drafts all four parts** from the nearest shipped type or pack: the schema (imported or written), a default lifecycle (the closest known state chart), a form, and the rules. Anything a schema import could not express is listed, never silently dropped.
3. **Preview with a sample object** in the monitor: the form, the lanes, a transition refused for a missing field.
4. **Check without saving**: `kanbanr type check` reports schema, lifecycle and form problems.
5. **Save to the board** (or the personal library) as one commit; objects of the type can be created at once from the monitor or the CLI.
6. **Change it later safely.** Adding a field or a state is free; renaming or removing one is a migration the check plans and the person approves, and objects already on the board are moved by it in one commit. Boards using a shared type are told when it changes and update on request (the same pattern as shared processes).

No agent is needed after the type exists: the monitor creates, edits and transitions objects from the form (the tester-mode model, [FTR-101](/p/kanbanr/feature/FTR-101)). The agent helps design types; it is not required to use them.

## 6. What stays as it is

- Plain files in git; the CLI and the monitor write through one path; every write is a commit with its author; verdicts stay the person's.
- Requirements, tests, evidence, approvals and sign-offs keep their meaning; a type says which of them apply (a test case may need tests and a reviewer's sign-off; a risk may need neither).
- Kanbanr's own development stays on the built-in types, so nothing it relies on is lost.

## 7. Risks and limits, stated plainly

- **Scope.** The charter rules out "a query engine or pagination for tens of thousands of items"; generic fields need indexing, so this depends on the read index ([FTR-077](/p/kanbanr/feature/FTR-077)) and keeps the scale bar.
- **XSD is large.** Support a stated subset (complex types, sequences, choices, enumerations, restrictions, references) and report the rest.
- **Two models during migration.** The built-in types must be re-expressed as type definitions with zero change to existing boards; that is the first proof.
- **Forms can sprawl.** One form per type, with views; layout from the design foundation ([FTR-083](/p/kanbanr/feature/FTR-083)).

## 8. How it fits what is planned

- **Tester mode** ([FTR-101](/p/kanbanr/feature/FTR-101), v0.11.0) needs create and edit pages for test cases, defects, tasks and sprints. Built on the form renderer, they are the first forms, not bespoke pages, and every later object type comes free.
- **Agent-neutral** ([FTR-097](/p/kanbanr/feature/FTR-097)) and **the practice packs** ([FTR-044](/p/kanbanr/feature/FTR-044), [FTR-092](/p/kanbanr/feature/FTR-092)–[FTR-096](/p/kanbanr/feature/FTR-096)): packs carry types as well as processes.
- **Dependencies and constraints** ([FTR-088](/p/kanbanr/feature/FTR-088)) link objects of any type.

## 9. A proposed order

1. **Spike** (v0.10.0): re-express the built-in types as type definitions with zero change to this board; one custom type (a test case) from a JSON Schema; one second lifecycle on defects; a form rendered read-only. Decide the schema subset, the form language and the file layout; an ADR.
2. **Object types, core** (v0.11.0, with tester mode): the type store, one validator, lifecycles as charts, `type check`, migrations; the form renderer for create, edit and transition; tester mode's pages as forms.
3. **Import and design** (v0.11.0 or later): JSON Schema and OpenAPI import, then the XSD subset; the agent-assisted design flow with live preview; personal and shared type libraries with change notices.
4. **Lifecycle views**: lanes from any lifecycle; cross-lifecycle gates.
