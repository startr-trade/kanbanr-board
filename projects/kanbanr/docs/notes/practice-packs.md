# Practice packs: the person's list

Seeds for [FTR-044](/p/kanbanr/feature/FTR-044) (a shared repository of practice packs) and [FTR-033](/p/kanbanr/feature/FTR-033) (practice profiles). Each pack is plain data: areas, questions, options with their reasons, guard rails at release stages, and walkthrough runbooks where an agent can exercise the result. The person adds to this list over time.

## From 15 Nov 2026

- **Setup survey areas:** CI, CI on the remote, pipelines and how they are split, web packaging and deployment, CORS, the single port, TLS termination, a dev tunnel, browser tests, the fifteen factors, OpenAPI and its rendered page.
- **Packaging:** docker, docker-compose, Kubernetes through OpenTofu. Choose one or several.
- **Observability:** an audit instance and/or a general one, and the dashboards provisioned for each release.
- **DevOps / DevSecOps:** how code is validated and audited before deployment.

## From 16 Nov 2026

The person: "All these have some development/knowledge work where claude produce artifacts that goes out to production/live usage."

1. **Guides by the layers of the operating system**, mostly for the open-source community. For example: firmware and boot, kernel and drivers, system libraries and runtimes, services and daemons, user space and applications. Each layer has its own build, ABI, testing and release discipline.
2. **Ethical hackers building harnesses to test websites, software and networks.**
3. **Penetration testing, and load and stress testing.**
4. **Internal, concurrent and external auditors, and process management and engineering teams.** Evidence, sampling, findings and follow-up, kept as the work is done ([FTR-029](/p/kanbanr/feature/FTR-029)).
5. **A creator.** Content and media produced with Claude that goes live: drafts, review, rights and attribution, publishing, and measuring.

## A rule packs 2 and 3 must carry

Security testing and load testing are only for systems the person owns or is authorized to test. A pack for them MUST ask for that authorization first, and record it as a constraint: the written scope, the rules of engagement, the targets and the time window. Its guard rails MUST refuse a run against a target outside the recorded scope. Load and stress testing MUST record a ceiling and an abort rule, so a test can never become a denial of service against someone else's system. These packs teach the discipline. They never ship attack tooling aimed at third parties.
