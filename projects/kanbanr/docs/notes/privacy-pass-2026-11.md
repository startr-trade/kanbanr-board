# Privacy pass, November 2026

[MNT-012](/p/kanbanr/feature/MNT-012), before the hosted read-only site is published. The scan is `scripts/privacy_scan.py` over both boards with the person's own pattern file, kept outside both repositories. No matched text appears here.

## Boards scanned (final run, 26 Nov 2026)
- kanbanr: HEAD `9826d219a8bf`
- katalogr: HEAD `29d5c637b540`

## Head hits: first scan and final scan

| board | category | first | final |
|---|---|---:|---:|
| kanbanr | domain | 15 | 7 |
| kanbanr | email | 20 | 12 |
| kanbanr | home-path | 19 | 19 |
| kanbanr | project | 3 | 1 |
| kanbanr | quotation | 106 | 106 |
| katalogr | domain | 9 | 9 |
| katalogr | email | 1 | 1 |
| katalogr | home-path | 11 | 10 |
| katalogr | project | 19 | 4 |
| katalogr | quotation | 3 | 3 |

Every head hit left is one the person reads in `hits.tsv` (kept outside the boards): a quotation of the person, the project's public domain and contact address (used by the released code's README, SECURITY and docs links), a raw record no CLI write edits (activity logs, pinned specs, a prepared verdict, lesson evidence), or a false positive (package@version specs, CI runner temp paths, placeholder paths, the scanner's own pattern).

History is reported and never rewritten (the charter's push-to-backup model). History-only hits by board: kanbanr 107, katalogr 43. Commit identities: kanbanr 39,105, katalogr 17,694.

## Fixed (one commit each, message `privacy: <field> of <code or path> (MNT-012)`)
- kanbanr: doc `notes/naming-convention.md`; [MNT-019](/p/kanbanr/feature/MNT-019) spec; [FEAT-126](/p/kanbanr/feature/FEAT-126) title, three tasks, spec and definition; [DEF-082](/p/kanbanr/feature/DEF-082) task T8.
- katalogr: docs `architecture/zachman.md`, `method/naming-convention.md`, `method/release-process.md`; FEAT-108 (definition and spec), FEAT-109 (task T12 and spec), FEAT-112 (definition and spec), FEAT-114 (definition), MNT-002 (spec), FEAT-128 (spec).
- FEAT-126's definition could only be edited once its tests met the judgement rule: by the person's decision (25 Nov 2026), R-1 keeps the one judgement test, reworded to say what the person judges, and R-2 and R-3's tests became walkthrough tests with their green results kept.

## For re-approval in the same sitting
Definitions edited, so their approvals lapsed: kanbanr FEAT-126; katalogr FEAT-108, FEAT-112, FEAT-114.

## The confirmation
The person reads `hits.tsv` and the summary of the final run, then records MNT-012 R-6 on the Review page. Before the host is published, if either board has moved since, the scan runs again and only new hits come back, as an addendum here.
