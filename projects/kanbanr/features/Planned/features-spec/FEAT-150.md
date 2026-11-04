# Release 1.0.0

## Problem
The 1.0.0 tag is a promise that the stable surface holds. It should be tagged only when there is
reason to believe it: the policy written, every platform's install proven, and a period of real use
in which nothing in that surface had to break.

## Behavior
Tag 1.0.0 when all of these hold, each recorded here with its evidence:
- the stability policy (its item) is done and the installers are verified on every platform (its item);
- at least three weeks have passed since v0.1.2 with no change to a covered surface that would break
  an existing board, script or hook;
- every defect found in that time is fixed or deliberately deferred past 1.0 with a reason;
- someone other than the maintainer has installed it and set up a project, or the maintainer
  explicitly waives that, on the record.
Then: versions to 1.0.0, a dated changelog section, `make ci`, the maintainer tags, the release is
verified.

## Out of scope
New features: they wait for 1.x, except the process library (FEAT-168 to FEAT-171): designing a
process with Claude and saving it on the board or personally. The maintainer chose on 5 Oct 2026
to ship it in 1.0; 1.0 waits for those four items.
Also before 1.0, decided on 17 Oct 2026: FEAT-176 to FEAT-178 and FEAT-180 to FEAT-185
(the core refactor, the read-API contract, the standalone monitor, living docs and links, sign-off
withdrawal, and release stages, patches and monitor actions). FEAT-179 and FEAT-186 too.

## 1.0 waits for the system view
The maintainer decided on 4 Nov 2026 that 1.0 waits for all of [MS-010](/p/kanbanr/milestone/MS-010). That includes the optional link to katalogr ([FTR-016](/p/kanbanr/feature/FTR-016)), so 1.0 also waits for the contract on katalogr's side.
