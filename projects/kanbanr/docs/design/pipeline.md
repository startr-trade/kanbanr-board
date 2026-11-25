---
title: The pipeline
items:
- MNT-010
- MNT-007
- DEF-118
- MNT-006
adrs:
- ADR-0008
- ADR-0011
covers:
- .github/workflows/*.yml
- scripts/ci_local.py
- scripts/test.sh
- Makefile
- docker/Dockerfile
- scripts/tests/test_pipeline_practices.py
---

# The pipeline

How kanbanr's checks run, as built: the Rust tests, the tiers and jobs of the workflows, their local equivalents under `make ci`, the shared practices and the release image. Built in [MNT-010](/p/kanbanr/feature/MNT-010), [MNT-007](/p/kanbanr/feature/MNT-007), [MNT-006](/p/kanbanr/feature/MNT-006) and [DEF-118](/p/kanbanr/feature/DEF-118).

## Tests

The Rust tests run through one script, `scripts/test.sh` ([MNT-010](/p/kanbanr/feature/MNT-010)). `make test`, the Test step of `ci.yml`'s `rust` job and so `make ci` all call it, so the same tests run the same way everywhere.

- **Runner choice.** The script runs `cargo nextest run --locked --workspace --no-fail-fast` when `cargo nextest --version` answers, else `cargo test`. `KANBANR_TEST_RUNNER=nextest` or `cargo` forces one runner: `nextest` with cargo-nextest absent exits 2 with the install hint, and any other value exits 2. The script prints one line naming its choice. `KANBANR_TEST_RUNNER=cargo` is the fallback when a run's results are captured by a kanbanr that cannot yet read nextest's lines.
- **Doctests** run apart, through `cargo test --doc`, after nextest, which skips them, and also when nextest failed, so one run reports every failure. The exit status is the first non-zero status of its commands.
- **Jobs.** `CARGO_BUILD_JOBS`, when set, becomes `--build-jobs` for nextest (whose `-j` means test threads) and `--jobs` for cargo.
- **Ignored tests** (`make itest`, the build-stamp step of `ci.yml`) run through `scripts/test.sh --ignored`, with the arguments given.
- **Config.** `api/.config/nextest.toml` has one profile, `default`: `fail-fast = false`, `slow-timeout = { period = "60s" }` (a test still running after 60 seconds is named in the output; nothing ends it, so a hung test is left to the job's timeout), and a JUnit report at `junit.xml`, which lands at `api/target/nextest/default/junit.xml`.
- **In CI.** The `rust` job installs cargo-nextest pinned at 0.9.151 through a pinned install action, runs the script, checks on Linux with `scripts/check_junit.py` that the report has a time for every test, and uploads each system's report as the artifact `junit-<os>`, also when tests failed. A deliberate bump of the pin is the only way nextest's line format changes under the reader.
- **In `make ci`.** The Test step's output and its report are kept in a folder per run under `~/.cache/kanbanr-ci/runs`, named `<YYYYMMDDTHHMMSSZ>-<sha7>`, holding `test.log` and `junit.xml` (or `junit.missing`, with the reason).
- **Guarded by** `test_ci_local.TestScript`, `test_check_junit.JunitReport` and `test_pipeline_practices.Tests`.

The measured runs ([MNT-010](/p/kanbanr/feature/MNT-010) T6: wall time under nextest and cargo, peak memory, slow tests) are pending, so this doc states no timings yet.

## Tiers

The pipeline runs in three tiers ([MNT-007](/p/kanbanr/feature/MNT-007)):

1. **Every push and pull request** (`ci.yml`): formatting, clippy, the tests on Linux, macOS and Windows, a pull request's definition, the monitor and editor builds, the installers, and the workflow checks (actionlint, pinned actions, the practices archtests). A newer run for the same ref cancels the older one.
2. **Dependencies and toolchain** (`deps.yml`): the proofs only a dependency or toolchain change can affect. It runs on a push to main or a pull request that touches `api/Cargo.lock`, a `Cargo.toml`, `rust-toolchain.toml`, `api/.cargo/`, `api/deny.toml`, the web or editor package files, `scripts/check_supply_chain.py`, `scripts/make-sbom.sh` or `deps.yml` itself; nightly at 02:23 UTC (an advisory is published against an unchanged lock); on demand; and from `release.yml` before anything is built. Only a pull request's run is cancelled by a newer one.
3. **Release** (`release.yml`, on a tag): checks the tag and that its commit passed CI ([FEAT-163](/p/kanbanr/feature/FEAT-163)), reruns tier 2, then builds and publishes. Its concurrency group `release-<ref>` never cancels.

The Docker smoke test (`make itest`) runs on demand; CodeQL and Trivy also run on a weekly schedule.

## Jobs

| Workflow | Job | Purpose | Timeout (min) |
|---|---|---|---|
| ci.yml | `rust` (Linux, macOS, Windows) | builds the monitor; fmt and clippy (Linux); the OpenAPI document matches the code; `scripts/test.sh` and its JUnit report; the build stamp | 60 |
| ci.yml | `definition` | builds the CLI and checks a pull request's definition against the bar | 30 |
| ci.yml | `web` | monitor type-check, build and checks | 20 |
| ci.yml | `vscode` | the editor extension | 15 |
| ci.yml | `installers` | installer scripts and their verifiers | 15 |
| ci.yml | `workflows` | merge leftovers, the practices archtests, the guides, privacy-scan and docs-layout tests, gate descriptions, release notes, pinned actions, scanner suppressions, actionlint | 15 |
| deps.yml | `supply-chain` | cargo deny, cargo audit, npm audit, locked builds and clean installs, the SBOMs ([MNT-004](/p/kanbanr/feature/MNT-004)) | 30 |
| deps.yml | `tls-backend` | the CLI links a TLS backend | 15 |
| deps.yml | `msrv` | `cargo check --locked --workspace --all-targets` on `api/Cargo.toml`'s `rust-version` (1.89; `RUSTUP_TOOLCHAIN` overrides `rust-toolchain.toml`) | 60 |
| release.yml | `tag` | the tag is a semver on main whose commit passed CI | 15 |
| release.yml | `deps` | calls `deps.yml` (a job that calls a reusable workflow cannot set a timeout; the called jobs carry theirs) | none |
| release.yml | `binaries` | the CLI per target | 60 |
| release.yml | `vscode`, `monitor` | the extension and the standalone monitor bundle | 15 each |
| release.yml | `release` | publishes the GitHub release | 20 |
| release.yml | `openvsx` | publishes the extension to Open VSX | 15 |
| release.yml | `verify-install`, `verify-install-native` | the installer against the published release | 20 each |
| release.yml | `image` | the GHCR image, BuildKit layer cache `type=gha,scope=image` ([MNT-006](/p/kanbanr/feature/MNT-006)) | 45 |
| release.yml | `crates` | the standalone libraries to crates.io | 20 |

The timeout rule, held by `test_pipeline_practices.Timeouts`: every job in ci.yml, release.yml and deps.yml has `timeout-minutes`; a job that compiles or tests the workspace (`cargo build|test|clippy|nextest|check|run`, `scripts/test.sh`, or a docker build that compiles the binary) at most 60, every other job at most 30.

The build environment (`CARGO_INCREMENTAL=0`, `CARGO_PROFILE_DEV_DEBUG=0`, `CARGO_PROFILE_TEST_DEBUG=0`) is set at workflow level in all three. The rust cache saves only from main under `shared-key: ci-<os>` in ci.yml and `msrv` in deps.yml; the release keeps its own `release-<target>` key and saves as before (it builds in release profile on older images). Every `dtolnay/rust-toolchain` step names `toolchain: "1.98.1"`, the channel of `rust-toolchain.toml`, except `msrv`'s `1.89`; `docker/Dockerfile` starts `FROM rust:1.98.1-slim-trixie`.

## Local equivalents

`make ci` ([FEAT-131](/p/kanbanr/feature/FEAT-131); `scripts/ci_local.py`) runs every step of ci.yml, deps.yml, docs.yml and release.yml that can run off GitHub, read from the workflow files, on a clean copy of the tracked tree (`~/.cache/kanbanr-ci/tree`); every step is classified LOCAL or given the reason it cannot run locally (`test_ci_local.WorkflowsAreClassified`). deps.yml's steps are all LOCAL except the msrv job's apt-get build-deps step. So `make ci` runs tier 2 on every run: rustup installs Rust 1.89 on the first run, and each run adds one full `cargo check` on it.

Heavy steps (`is_heavy`: a step whose script names `cargo`, `docker build`, `npm ci`, `npm run build`, `scripts/test.sh`, `deploy/tests/e2e-kind.sh` or `deploy/tests/compose-smoke.sh`) run as `systemd-run --user --scope -q -p MemoryMax=<cap> flock ~/.cache/heavy-build.lock <step>`: the lock is held only while the capped process runs, and `flock` waits, so `make ci` queues behind another heavy build instead of failing. The cap is `KANBANR_CI_MEMORY_MAX`, else 7 GiB (`MEMORY_CAP_DEFAULT`: twice the 3.13 GiB peak of a whole `make ci` on 22 Nov 2026, rounded up, [MNT-007](/p/kanbanr/feature/MNT-007) T9); a step killed at the cap fails with the cap in its message. Every step gets `CARGO_BUILD_JOBS`, default CPUs minus two. Without `flock` or a systemd user session (`XDG_RUNTIME_DIR` unset: a container, macOS) heavy steps run plainly and `make ci` says so in one line at the start. Individual targets: `make test` (`scripts/test.sh`), `make audit` (tier 2's supply-chain checks), `make sbom`, `make itest`, `make scan-deps`, `make scan-image`, `make codeql`.

## The shared Rust CI practices, as built

| # | Practice (heading › rule) | Status | Where |
|---|---|---|---|
| 1 | Same checks locally › `make ci` runs what CI runs, cheapest first | met | `Makefile` `ci`, `scripts/ci_local.py` |
| 2 | Same checks locally › `make cross` | skipped (below) | none |
| 3 | Same checks locally › one toolchain everywhere, archtest | met | `rust-toolchain.toml`; every `dtolnay/rust-toolchain` step; `docker/Dockerfile`; `test_pipeline_practices.Toolchain` |
| 4 | Same checks locally › heavy steps under `flock` and a memory cap | met | `scripts/ci_local.py` `heavy`, `is_heavy`, `build_jobs`; `test_ci_local.HeavySteps` |
| 5 | Same checks locally › cargo-nextest, fallback, doctests apart, `--build-jobs` | met ([MNT-010](/p/kanbanr/feature/MNT-010)) | `scripts/test.sh`, `api/.config/nextest.toml` |
| 6 | Test tiers › every push and PR: fmt, clippy, tests on three systems | met | `ci.yml` |
| 7 | Test tiers › dependency/toolchain tier on change, nightly, on demand | met | `deps.yml`; `test_pipeline_practices.Tiers` |
| 8 | Test tiers › release checks CI passed, reruns tier 2, then builds | met | `release.yml` `tag`, `deps`, every build job `needs: deps` |
| 9 | Test tiers › heavy suites nightly or on demand | on demand (`make itest`); nightly skipped (below) | `Makefile` `itest` |
| 10 | GitHub Actions › triggers | met | `ci.yml` `on` |
| 11 | GitHub Actions › concurrency; release and nightly never cancelled | met | `ci.yml`; `release.yml` `release-<ref>`; `deps.yml` cancels only pull requests; `test_pipeline_practices.Release` |
| 12 | GitHub Actions › pinned runner images | met | every `runs-on` |
| 13 | GitHub Actions › actions pinned to a SHA, version in a comment | met; release age not automated (below) | ci.yml "Every third-party action is pinned to a commit" |
| 14 | GitHub Actions › `timeout-minutes` | met | every job of ci/release/deps; `test_pipeline_practices.Timeouts` |
| 15 | GitHub Actions › `fail-fast: false`, `--no-fail-fast` | met | matrices; `scripts/test.sh` |
| 16 | GitHub Actions › CI build environment variables | met | workflow `env` of ci/release/deps; `test_pipeline_practices.BuildEnvironment` |
| 17 | GitHub Actions › rust-cache `save-if` main, `shared-key` | met | ci.yml, deps.yml; release keeps its own key; `test_pipeline_practices.Cache` |
| 18 | GitHub Actions › free disk space | not adopted until a cold build nears the runner's disk (below) | none |
| 19 | GitHub Actions › actionlint | met | ci.yml `workflows`; `ci_local.py` |
| 20 | GitHub Actions › cargo-chef, buildx `gha` cache | met | `docker/Dockerfile`; release.yml `image` `cache-from`/`cache-to` |
| 21 | Portability › no directory fsync on Windows | met ([DEF-025](/p/kanbanr/feature/DEF-025)) | `atomic.rs` |
| 22 | Portability › `canonicalize` returns `\\?\` | met | `project::without_verbatim_prefix` at `atomic.rs`, `git.rs` (three sites), `self_update.rs`; `atomic::tests::a_symlinked_target_is_resolved_without_a_verbatim_prefix` |
| 23 | Portability › stored and reported paths `/`-joined from components | met | `git.rs`; `git::tests::a_path_inside_the_workdir_is_relative_and_slash_joined_without_a_verbatim_prefix` |
| 24 | Portability › never rebuild a path from a URL | not applicable (no `file://` handling) | none |
| 25 | Portability › a Windows path in double-quoted YAML | met | `yaml::tests::a_path_with_backslashes_round_trips` |
| 26 | Portability › `.gitattributes` LF | met ([FEAT-208](/p/kanbanr/feature/FEAT-208)) | `.gitattributes` |
| 27 | Portability › kill a child tree with `taskkill /F /T` | not applicable (tests kill direct children only) | none |
| 28 | Portability › worker threads set their flag in a drop guard | audited: none waits on a flag | none |
| 29 | Portability › unix-only APIs behind `cfg(unix)` | met | `test_pipeline_practices.Portability.test_unix_only_apis_are_behind_cfg_unix` (allow-list empty) |

The archtests rest on [ADR-0008](/p/kanbanr/docs/file/decisions/0008-a-guardrail-asserts-the-property-not-the.md): each asserts the property and was seen failing against main's files first. The release workflow stays the only publisher ([ADR-0011](/p/kanbanr/docs/file/decisions/0011-kanbanr-ships-only-as-github-releases-ea.md)).

## Skipped practices, with the reason

- **`make cross`:** measured on 17 Nov 2026 (MNT-007 T1). `cargo clippy --target x86_64-pc-windows-msvc` on Linux stops after 8.1 s in the build script of `libz-sys` (vendored zlib for libgit2; with `--keep-going`, `ring` too): cc-rs has no MSVC. Only `mermaid-lint` and `ears-classifier` are checked, never `kanbanr-core`, where the Windows path code lives. The `cfg(unix)` archtest and the hosted Windows and macOS runners stand in, with main pushed before a tag ([L-46](/p/kanbanr/feature/DEF-062)).
- **"Builds with no C compiler" proof:** not applicable; kanbanr vendors libgit2 and OpenSSL by design and needs a C compiler wherever it builds.
- **A nightly heavy suite:** one developer; the Docker smoke runs on demand (`make itest`), and the image is built, checked and scanned by every `make ci` and every release.
- **A free-disk-space step:** only if a cold build still nears the runner's disk with the build environment in place; the runner's free disk is read from the first hosted run after MNT-007.
- **Checking that a pinned action's release is at least two weeks old:** not automated; the pinning check covers the pin, and updates are deliberate.

## Release image: the package layer is refreshed on every run
The image's `apt-get upgrade` layer depends on the build argument `KANBANR_APT_REFRESH` ([MNT-006](/p/kanbanr/feature/MNT-006)). A build that passes a new value gets today's package fixes even when a layer cache exists. `make ci` passes one per run.

`release.yml` builds the image twice in one run, once to scan it and once to push it, both with the `type=gha,scope=image` layer cache ([MNT-007](/p/kanbanr/feature/MNT-007)). Both builds pass `KANBANR_APT_REFRESH=${{ github.run_id }}-${{ github.run_attempt }}` ([DEF-118](/p/kanbanr/feature/DEF-118)):

- The value changes on every run and every re-run of the same tag, so each release refreshes its packages. The cooked dependency layer is still reused.
- The value is the same for both builds in a run, so the push reuses the package layer the scan build made: the image pushed holds the packages that were scanned.

`scripts/tests/test_pipeline_practices.py` (`Release.test_every_cached_image_build_refreshes_the_package_layer_per_run`) holds it: every `docker/build-push-action` step with a `cache-from` passes the argument with a per-run value, and all pass the same one. A step that gains a layer cache must pass the argument too.


