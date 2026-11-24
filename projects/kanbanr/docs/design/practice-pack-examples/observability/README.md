# observability

An example practice pack for the practice-pack spec (`design/practice-pack-spec.md`). It asks
what a project records about itself while it runs, keeps general observability and the audit trail
apart, and makes each release provision the dashboards the person chose.

- **Kinds:** SaaS and PaaS, business software.
- **Requires:** `core` (for `project-kind` and `runs-where`).
- **Fits:** a project whose facts list `production` as server, container, kubernetes or serverless.
- **Written by:** a maintainer, with reviewers in site reliability and in security and audit.

It uses every schema feature the spec defines, including several that are proposed and wait for
FTR-033's design review: `explain`, `measure`, requirement templates, checks of the fixed kinds,
`excludes`, `conflicts` and the semver version. No command runs it yet: `kanbanr profile test`
is proposed in the spec (9.3) and does not exist, and `kanbanr profile check` does not yet accept the
proposed fields, such as the semver version. Read it against the spec until the design review settles them.

