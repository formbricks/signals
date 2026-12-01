# Research: Guardrails for a Rust codebase built by agents (ENG-7636)

Researched 2026-12-01. Question: which guardrails let agents work autonomously in the Signals
repository while the code stays good, and what is current Rust practice for each?

How to read this file:

- Every claim carries a file path (sibling repos, read locally) or a URL (fetched on 2026-12-01).
- **Evidence** is what a source says. **Inference** is my conclusion and is labelled as such.
- Tool versions come from the crates.io API (`https://crates.io/api/v1/crates/<name>`) on 2026-12-01,
  unless another source is named.
- Section 4 is the proposed harness. Section 5 lists the decisions a human has to make.
- Section 6 lists what I could not verify.

## 1. What the sibling repos already do

### 1.1 Agent instruction files

| Topic | Hub (`/home/user/hub`) | Formbricks (`/home/user/formbricks`) |
| --- | --- | --- |
| Entry file | `AGENTS.md`, 182 lines, 25 KB. Holds everything inline: layout, commands, SDK release rules, tenancy rules, docs site, testing, PR rules | `AGENTS.md`, 60 non-empty lines, 7 KB. A router: each section says which file to read before which kind of change |
| `CLAUDE.md` | none | One line: "All working instructions live in @AGENTS.md" (`CLAUDE.md`) |
| Task docs | `docs/agents/domain.md`, `issue-tracker.md`, `triage-labels.md` | The same three, plus `monorepo-builds.md`, `pull-requests.md`, `self-hosting-config.md`, `performance-testing.md` (`docs/agents/`) |
| Review rules | none as a separate file | `CODING_STANDARDS.md` (453 lines). "A review is a gate, not advice"; a finding that cites a rule is blocking (`CODING_STANDARDS.md`, "The Review Gate") |
| Skills | none in the repo (no `.agents/`) | 14 skills in `.agents/skills/`; `.claude/skills/` holds symlinks to them; `skills-lock.json` pins each to a source (`mattpocock/skills`) and a hash |

The split in Formbricks is deliberate: `CODING_STANDARDS.md` says what an implementer needs before the
first line stays in `AGENTS.md`, task process lives under `docs/agents/`, and judgement calls live in
`CODING_STANDARDS.md` (`/home/user/formbricks/CODING_STANDARDS.md`, lines 3-7).

Both repos end `AGENTS.md` with the same "Agent skills" block: issue tracker (Linear, team `ENG`), triage
roles mapped to Linear states, and domain docs (`/home/user/hub/AGENTS.md` lines 170-182;
`/home/user/formbricks/AGENTS.md`, "Agent skills").

The Hub's `AGENTS.md` states tenancy as an architectural rule: "Treat `tenant_id` as a security boundary",
"Do not model `tenant_id` as an optional filter", prefer required tenant parameters (`tenantID string`,
not `*string`), and every tenant-scoping change needs an alternate-path regression test
(`/home/user/hub/AGENTS.md` lines 99-111). Signals can turn the same rule into a type (section 2.4).

### 1.2 Lint and format gates

Hub:

- `golangci-lint` v2.15.0 with `disable-all: true` and an explicit enable list, so every linter is a
  choice (`/home/user/hub/.golangci.yml`; version in `/home/user/hub/Makefile` line 300).
- Formatting is a gate: CI runs `make fmt` and then `git diff --exit-code`
  (`/home/user/hub/.github/workflows/code-quality.yml`, "Format check").
- The same workflow checks `go mod verify` plus `go mod tidy` with a diff check, runs `govulncheck`,
  lints `openapi.yaml` with Spectral, and builds everything.
- Tool versions are pinned in the `Makefile` and repeated in CI ("must match Makefile"); the Go version
  is pinned exactly (`1.27.4`); every action is pinned by commit SHA; each job has a timeout, path
  filters and `cancel-in-progress` (`/home/user/hub/.github/workflows/code-quality.yml`).
- A version-controlled pre-commit hook runs migration validation, format, lint and the fast unit tests,
  and skips the Go steps for a docs-only commit (`/home/user/hub/.githooks/pre-commit`, installed by
  `make install-hooks`).

Formbricks:

- `pnpm lint` is one command that runs code lint plus repo checks: API spec lint and freshness,
  `catalog:check`, `workflow:check`, `local-refs:check`, `adr:check`
  (`/home/user/formbricks/package.json`, script `lint`).
- A lint warning fails CI like an error. Every workspace config is wrapped in `denyWarnings`, and a test
  fails when a config leaves a rule at "warn" (`/home/user/formbricks/scripts/deny-warnings-lint.test.ts`).
- The lint configuration has its own tests (`/home/user/formbricks/scripts/*-lint.test.ts`). The Hub
  gives the reason for testing checks: "a check that quietly stops checking is the failure mode that
  matters" (`/home/user/hub/AGENTS.md` line 45).
- Lint mirrors Sonar's rules, so a violation fails lint before review. Cognitive complexity is checked
  on staged lines only, because existing code exceeds it
  (`/home/user/formbricks/docs/agents/pull-requests.md`, "Sonar").
- A file stays under 5,000 tokens, about 20 KB of source (`/home/user/formbricks/CODING_STANDARDS.md`,
  "Quality Checklist").
- Pre-commit runs `lint-staged` through Husky (`/home/user/formbricks/.husky/pre-commit`).

### 1.3 Test levels and real databases

Hub:

- Unit tests sit beside the code and need no database (`make test-unit`). Integration tests live in
  `tests/` and need a pgvector Postgres with migrations applied (`make tests`)
  (`/home/user/hub/AGENTS.md` lines 152-157; `/home/user/hub/Makefile` lines 52-63).
- CI gets the database from a GitHub Actions `services:` container, in a matrix over pg16, pg17 and
  pg18, then applies goose and River migrations (`/home/user/hub/.github/workflows/tests.yml`).
- Locally the database comes from `compose.yml` (`/home/user/hub/compose.yml`,
  `/home/user/hub/tests/README.md`). The Hub does not use testcontainers.
- A coverage gate exists with a low floor: `COVERAGE_THRESHOLD ?= 15`
  (`/home/user/hub/Makefile` line 74).

Formbricks:

- "Confidence over coverage", "Prove a behavior at the cheapest level that can fail on it", and a table
  that maps the kind of change to the test level (`/home/user/formbricks/CODING_STANDARDS.md`,
  "Testing Guidelines").
- The red rule: "A test is done when it goes red": flip the line it guards and watch it fail. A reviewer
  repeats this (`CODING_STANDARDS.md`, "The Review Gate" and "Testing Guidelines").
- "Do not add coverage-driven or low-signal tests" (`CODING_STANDARDS.md`, "Do not").
- Integration and E2E jobs use `services:` containers pinned by image digest
  (`/home/user/formbricks/.github/workflows/integration-tests.yml`, `e2e.yml`).
- A flaky test is a bug that is filed at once; hiding it with retries or a longer timeout is forbidden
  (`/home/user/formbricks/docs/agents/pull-requests.md`, "Flaky tests";
  `CODING_STANDARDS.md`, "Do not fix a flaky test by hiding it").

### 1.4 Contract testing

Both repos are **spec-first**: the OpenAPI file in the repo is the contract, and code follows it.

- Hub: "To change the API surface, change `openapi.yaml`"; the SDK and the API reference are generated
  from it (`/home/user/hub/AGENTS.md` lines 49 and 129-132). CI builds the binary, starts it against a
  Postgres service, and runs `schemathesis==4.33.2` with `--phases examples` and the checks
  `not_a_server_error`, `status_code_conformance`, `content_type_conformance`,
  `response_schema_conformance`. Deeper phases (coverage, stateful, fuzzing) run locally through
  `make schemathesis` (`/home/user/hub/.github/workflows/api-contract-tests.yml`;
  `/home/user/hub/Makefile` lines 357-390; `/home/user/hub/schemathesis.toml`).
- Formbricks: `schemathesis==4.25.0` with a config file. `fill-missing = true` makes every documented
  operation get a case, so a new endpoint is covered with no registration
  (`/home/user/formbricks/docs/api-v3-reference/contract-tests/schemathesis.toml`;
  `/home/user/formbricks/.github/workflows/api-v3-contract-tests.yml`). A separate workflow lints the
  spec source and checks the committed bundle is fresh
  (`/home/user/formbricks/.github/workflows/api-v3-spec.yml`).
- Formbricks MCP tools are "thin adapters over v3 operations, registered only through `registerMcpTool`"
  (`/home/user/formbricks/AGENTS.md`, "Architecture & Patterns").

The latest Schemathesis is 4.34.4, released 2026-11-27 (`https://pypi.org/pypi/schemathesis/json`).

### 1.5 CI job layout

- Hub: one workflow per concern, each with path filters: `code-quality.yml`, `tests.yml` (unit,
  integration matrix, coverage, and a final "All Tests" job that fails unless all three succeeded),
  `api-contract-tests.yml`, `migrations-validate.yml` (`/home/user/hub/.github/workflows/`).
- Formbricks: `pr.yml` calls reusable workflows (test, lint, typecheck, e2e, contract tests, more) and
  ends in one required job, "PR Check Summary". It runs with `if: always()` and fails when any needed
  job failed, was skipped or was cancelled, because "a skipped required job counts as passing"
  (`/home/user/formbricks/.github/workflows/pr.yml` lines 87-116).
- Both pin actions by SHA. Formbricks adds `step-security/harden-runner` to each job and checks workflow
  permissions with `pnpm workflow:check` (`/home/user/formbricks/CODING_STANDARDS.md`, "Tooling and
  Review Scope").
- Both use Dependabot with a three-day cooldown and grouped updates
  (`/home/user/hub/.github/dependabot.yml`; `/home/user/formbricks/.github/dependabot.yml` line 129).

### 1.6 PR template and commits

- The PR template is the same in both repos: ticket line (`Fixes ENG-`), "What & why" (Was / Now),
  "Where to look", "Merge danger" (breaking box, one-way or two-way door, blast radius, migrations and
  env), and "Evidence" (a rerun command, a coverage table of behaviour / how / outcome, open gaps)
  (`/home/user/hub/.github/pull_request_template.md`;
  `/home/user/formbricks/.github/pull_request_template.md`).
- Conventional Commits in both (`/home/user/hub/AGENTS.md` line 161;
  `/home/user/formbricks/docs/agents/pull-requests.md`). Formbricks enforces the PR title with
  `amannn/action-semantic-pull-request` (`/home/user/formbricks/.github/workflows/semantic-pull-requests.yml`).
- Branch names carry the ticket: `type/ENG-1234_feature` (`/home/user/hub/docs/agents/issue-tracker.md`).

### 1.7 Sonar and other analysis

- Formbricks runs SonarQube Cloud (`/home/user/formbricks/sonar-project.properties`,
  `.github/workflows/sonarqube.yml`). A passing quality gate still allows open issues, so agents read
  the issue list (`/home/user/formbricks/docs/agents/pull-requests.md`, "Sonar").
- The Hub has no Sonar configuration (no match for "sonar" in its config files). Its analysis is
  `golangci-lint` (including `gosec`) and `govulncheck`.
- SonarQube Cloud supports Rust. It does not run Clippy: you import a Clippy JSON report through
  `sonar.rust.clippyReport.reportPaths`, and coverage in LCOV or Cobertura format
  (`https://docs.sonarsource.com/sonarqube-cloud/advanced-setup/languages/rust/`).

### 1.8 Glossary and ADRs

- Both keep one `GLOSSARY.md` at the root with terms grouped by area and "_Avoid_" synonyms
  (`/home/user/hub/GLOSSARY.md`; `/home/user/formbricks/GLOSSARY.md`).
- ADRs go in `docs/adr/NNNN-short-title.md`, numbered in sequence. Formbricks has 61; the Hub has none
  yet (`/home/user/formbricks/docs/adr/`; `/home/user/hub/docs/agents/domain.md`). Formbricks checks
  ADR numbers in lint (`/home/user/formbricks/package.json`, `adr:check`).
- An ADR title is the decision, as a sentence ("Abuse limits fail closed when Redis is down"), followed
  by the reasoning and a "Consequences" section
  (`/home/user/formbricks/docs/adr/0016-abuse-limits-fail-closed.md`).
- Agents use glossary terms in their output and flag a conflict with an ADR instead of overriding it
  (`docs/agents/domain.md` in both repos).

### 1.9 What Signals should copy as-is

1. `.github/pull_request_template.md` (Hub's version, with `make`/`cargo` commands swapped in).
2. `docs/agents/domain.md`, `issue-tracker.md`, `triage-labels.md` from the Hub.
3. `GLOSSARY.md` and `docs/adr/` conventions, plus the Formbricks `adr:check` idea.
4. The `AGENTS.md` shape from Formbricks (short router), with `CLAUDE.md` as a one-line pointer, and a
   `CODING_STANDARDS.md` for review-time judgement calls.
5. `.agents/skills/` with `.claude/skills/` symlinks and `skills-lock.json`.
6. Conventional Commits, PR title check, branch naming.
7. The single required "PR Check Summary" job that fails on skipped jobs.
8. Actions pinned by SHA, job timeouts, `cancel-in-progress`, Dependabot cooldown.
9. Schemathesis against a freshly started binary, with a `schemathesis.toml` and `fill-missing = true`.
10. Spectral lint of the OpenAPI file (`/home/user/hub/.spectral.yaml`).
11. The red rule and the "confidence over coverage" principle, in `CODING_STANDARDS.md`.
12. Tool versions pinned in one place and repeated nowhere else, or checked for equality.

## 2. Rust practice

### 2.1 Lints

**Where lints live.** `[workspace.lints]` in the root `Cargo.toml` defines lint levels once; each member
opts in with `[lints] workspace = true`. Cargo's own example is `unsafe_code = "forbid"`. Supported since
Rust 1.74 (`https://doc.rust-lang.org/cargo/reference/workspaces.html`). A member that forgets the opt-in
gets no workspace lints, so a check for it is needed (`cargo-workspace-lints` 0.1.5 exists for this;
`https://emschwartz.me/your-clippy-config-should-be-stricter/`).

**What Clippy says about its groups** (`https://doc.rust-lang.org/clippy/lints.html`):

- `correctness` is deny-by-default and "should be free of false positives".
- `pedantic`: "expect to also use `#[allow]` attributes generously"; "false positives sometimes are
  intentional". Clippy suggests cherry-picking as an alternative to the whole group.
- `restriction`: "It is **not** recommended to enable the whole group"; Clippy warns if you do.
- `nursery`: lints "which are buggy or need more work"; again not recommended as a whole.

**What large projects and published guidelines set:**

| Source | Setting |
| --- | --- |
| Ruff (`https://raw.githubusercontent.com/astral-sh/ruff/main/Cargo.toml`) | `pedantic` at warn with many allows (`module_name_repetitions`, `too_many_lines`, `similar_names`); warns on `print_stdout`, `print_stderr`, `dbg_macro`, `exit`, `get_unwrap`; three nursery lints picked by hand; `unsafe_code` and `unreachable_pub` warn; edition 2024, `rust-version = "1.98"` |
| Zed (`https://raw.githubusercontent.com/zed-industries/zed/main/Cargo.toml`) | Denies `dbg_macro`, `todo`, `redundant_clone`, `disallowed_methods`; allows the whole `style` group because style failures found late in CI "slow down shipping" |
| Microsoft Pragmatic Rust Guidelines, M-STATIC-VERIFICATION (`https://microsoft.github.io/rust-guidelines/guidelines/universal/index.html`) | All major groups including `pedantic` at warn, `nursery` optional ("might cause more false positives"), plus about 20 restriction lints such as `allow_attributes_without_reason`, `map_err_ignore`, `unused_result_ok`, `undocumented_unsafe_blocks`. Compiler lints: `missing_debug_implementations`, `redundant_imports`, `unused_lifetimes` and others |
| "Your Clippy Config Should Be Stricter", 30 Apr 2026 (`https://emschwartz.me/your-clippy-config-should-be-stricter/`) | Written for agent-written code: "Stricter Clippy rules make it easier to rely on code you didn't personally write". Panic lints: `unwrap_used`, `panic`, `todo`, `unimplemented`, `unreachable`, `indexing_slicing`, `string_slice`, `get_unwrap`, `unwrap_in_result`, `panic_in_result_fn`. Silent failure: `let_underscore_must_use`, `let_underscore_future`, `unused_result_ok`, `map_err_ignore`. Async: `await_holding_lock`, `large_futures`. Plus `dbg_macro`, `mem_forget`, and the two `allow_attributes` lints |

**Suppressions.** Microsoft's M-LINT-OVERRIDE-EXPECT: override with `#[expect]`, not `#[allow]`, with a
reason; an `#[expect]` that no longer fires produces a warning, "preventing the accumulation of stale
lints" (same Microsoft URL). The Clippy lints `allow_attributes` and `allow_attributes_without_reason`
enforce this (`https://clippy.rust-lang.org/stable/index.html`). The April 2026 post applies it to
agents: an agent should give a reason wherever it disables a lint.

**Tests.** `clippy.toml` has `allow-unwrap-in-tests`, `allow-expect-in-tests`, `allow-panic-in-tests`,
`allow-dbg-in-tests`, `allow-print-in-tests` and `allow-indexing-slicing-in-tests`, all default `false`
(`https://doc.rust-lang.org/clippy/lint_configuration.html`). Set them to `true`, or the panic lints
make tests painful.

**Project-specific bans.** `disallowed-methods`, `disallowed-types` and `disallowed-macros` in
`clippy.toml` take a `path` and an optional `reason` and `replacement`, for example
`{ path = "std::env::var", reason = "use the config module instead" }` (same Clippy configuration URL).
The reason text is printed with the error, which is the Rust-native way to write "error messages that
tell the agent what to do" (section 2.11).

**Rustdoc and docs.** Microsoft's M-DESIGN-FOR-AI says "Agents love good detailed docs. Include docs for
all of your modules and public items" (`https://microsoft.github.io/rust-guidelines/guidelines/ai/index.html`).
`missing_docs` (rustc) covers public items; `clippy::missing_docs_in_private_items` covers the rest and
is a restriction lint.

**Lints known to cause friction.** Published evidence is thin; what exists:

- `arithmetic_side_effects`: "around 15% of the warnings caught real issues and 85% was just noise"
  (emschwartz post).
- `expect_used`: a judgement call, because the `expect` message already holds the reason (same post).
- `cognitive_complexity`: Clippy keeps it in `restriction` because the metric does not measure real
  cognitive complexity (`https://clippy.rust-lang.org/stable/index.html`).
- Whole `style` group as a late CI failure: Zed's comment above.
- **Inference**: `missing_docs_in_private_items` and `pedantic`'s `missing_errors_doc` /
  `missing_panics_doc` invite filler comments from an agent; `module_name_repetitions`,
  `must_use_candidate` and most of `nursery` produce churn without catching bugs. I found no source
  that measures this with agents.

**Where to put the deny.** Keep levels at `warn` in `Cargo.toml` and turn warnings into errors in CI
with `-D warnings`, not `#![deny(warnings)]` in source
(`https://matklad.github.io/2021/09/04/fast-rust-builds.html`). This matches Formbricks, where a warning
fails CI (`/home/user/formbricks/scripts/deny-warnings-lint.test.ts`). `unsafe_code = "forbid"` is the
exception: `forbid` cannot be overridden lower down.

### 2.2 Format and hygiene

- Toolchain: `rust-toolchain.toml` with `channel`, `components` and `profile` selects the toolchain for
  the directory tree (`https://rust-lang.github.io/rustup/overrides.html`). Current stable is 1.100.1,
  dated 2026-11-27 (`https://static.rust-lang.org/dist/channel-rust-stable.toml`). The Hub pins Go to an
  exact patch version in CI and lint config (`/home/user/hub/.golangci.yml`, `go: "1.27.4"`).
- MSRV: Clippy's `msrv` setting defaults to `rust-version` in `Cargo.toml`
  (`https://doc.rust-lang.org/clippy/lint_configuration.html`). **Inference**: Signals is a service
  binary, not a library, so MSRV equals the pinned toolchain; set `rust-version` in
  `[workspace.package]` to the same value and bump both through Dependabot.
- rustfmt: Microsoft lists it as a check-in gate (M-STATIC-VERIFICATION URL above). `cargo fmt --check`
  is the equivalent of the Hub's `make fmt` plus diff check.
- Unused dependencies: `cargo-machete` 0.10.1 is "fast (yet imprecise)", has an `ignored` list for false
  positives, and exits 1 on a finding
  (`https://raw.githubusercontent.com/bnjbvr/cargo-machete/main/README.md`). `cargo-udeps` 0.1.61 is the
  one Microsoft names; `cargo-shear` 1.14.1 is a third option (versions only, docs not read).
- Spelling: `typos-cli` 1.53.0, released today (`https://crates.io/crates/typos-cli`).
- TOML formatting: `taplo-cli` 0.10.0; its last crates.io release is 2025-05-23
  (`https://crates.io/crates/taplo-cli`), so treat it as low-maintenance. `cargo-sort` 2.1.5 sorts
  `Cargo.toml` dependency tables.
- cargo-deny also covers manifest hygiene: `workspace-dependencies.duplicates` flags a member that does
  not use `workspace = true`, and `unused` flags dead entries in `[workspace.dependencies]`
  (`https://embarkstudios.github.io/cargo-deny/checks/bans/cfg.html`).

### 2.3 Dependencies and supply chain

- `cargo-deny` 0.22.2 has four checks: advisories, bans, licenses, sources
  (`https://embarkstudios.github.io/cargo-deny/`). Advisories read the RustSec Advisory DB by default;
  `unmaintained` and `unsound` default to `workspace` (direct dependencies fail), `yanked` defaults to
  `warn`; `ignore` entries take a reason
  (`https://embarkstudios.github.io/cargo-deny/checks/advisories/cfg.html`).
- Bans: `multiple-versions`, `wildcards`, `deny` entries with `wrappers`, an `allow` list that turns the
  check into an allowlist, per-crate feature rules, and `build.executables` /
  `allow-build-scripts` (`https://embarkstudios.github.io/cargo-deny/checks/bans/cfg.html`).
- The action's recommended pipeline splits `advisories` from `bans licenses sources` and marks the
  advisories job `continue-on-error`, to "Prevent sudden announcement of a new advisory from failing ci"
  (`https://raw.githubusercontent.com/EmbarkStudios/cargo-deny-action/main/README.md`). **Inference**:
  run advisories on a schedule as well, so a new advisory opens a ticket instead of blocking an
  unrelated agent PR. The Hub runs `govulncheck` on every PR
  (`/home/user/hub/.github/workflows/code-quality.yml`).
- `cargo-audit` 0.23.0 reads the same RustSec database; Microsoft names it
  (M-STATIC-VERIFICATION URL). **Inference**: with cargo-deny's advisories check, cargo-audit is
  redundant.
- `cargo-vet` 0.10.3 checks that each third-party dependency was audited by a trusted party. It lowers
  the cost through shared audits, relative (diff) audits and a list of exemptions to burn down
  (`https://mozilla.github.io/cargo-vet/`). **Inference**: it is the only tool here that puts a human
  between an agent and a new dependency; see section 5.
- Lockfile: Cargo says a committed `Cargo.lock` gives deterministic builds, working `git bisect`, and CI
  that fails only because of new commits (`https://doc.rust-lang.org/cargo/faq.html`). For a service,
  commit it and pass `--locked` in CI. The Hub's equivalent is `go mod tidy` plus a diff check.
- Agents add dependencies easily. matklad: read `Cargo.lock` and question each dependency
  (`https://matklad.github.io/2021/09/04/fast-rust-builds.html`).

### 2.4 Boundaries

**Crates are the strongest seam Rust has.** A crate can only use what another crate marks `pub`, and
only if `Cargo.toml` names the dependency; the compiler enforces both. matklad: "the most important
property of a crate is which crates it doesn't transitively depend on"
(`https://matklad.github.io/2021/09/04/fast-rust-builds.html`).

**Layout.** For 10k to 1M lines, a flat `crates/` folder, a virtual manifest at the root, crate name
equal to folder name, `version = "0.0.0"` for internal crates, and repo automation in a Rust `xtask`
crate (`https://matklad.github.io/2021/08/22/large-rust-workspaces.html`).

**Keeping forbidden edges out:**

- cargo-deny `deny` with `wrappers`: "allows specific crates to have a direct dependency on the banned
  crate but denies all transitive dependencies on it" (bans URL above). Use: only the Postgres store
  crate may depend on `sqlx`, only the ClickHouse store crate on `clickhouse`, only the HTTP crate on
  `axum`. Whether this also works between workspace members is not documented; test it first.
- **Inference**: a small test in `xtask` that reads `cargo metadata` and compares workspace edges to an
  allowed list in a checked-in file. It is cheap, exact, and its failure message can name the rule and
  the fix. This is the Rust version of what OpenAI describes: fixed layers, dependencies only "forward",
  checked by "custom linters and structural tests" (`https://openai.com/index/harness-engineering/`).
- Inside a crate: `unreachable_pub` (Ruff warns on it) and `pub(crate)` keep the public surface honest.
- Module-level rules inside a crate: `cargo-pup` 0.1.9 (Datadog) can forbid imports per module, but it
  needs one specific nightly toolchain
  (`https://raw.githubusercontent.com/datadog/cargo-pup/main/README.md`). `cargo-modules` 0.28.0 shows
  the module graph (version only). **Inference**: prefer crate boundaries over these.

**Ports and adapters.** Dropshot's API traits are a worked example in a production codebase: the trait
defines the interface, the implementation lives in another crate, and the split allows "a mock
implementation for testing" (`https://docs.rs/dropshot/latest/dropshot/`). matklad's testing advice
matches "the interface is the test surface": "test features, not code", route every test through one
`check` helper, and "write integrated tests for each layer"
(`https://matklad.github.io/2021/05/31/how-to-test.html`).

**Types that carry the rule.** Microsoft: "Use Strong Types. Avoid primitive obsession"
(`https://microsoft.github.io/rust-guidelines/guidelines/ai/index.html`). **Inference** for Signals:

- `TenantId` is a newtype with a private field; the only constructors are the auth layer and job-payload
  decoding. Every store function takes `TenantId` by value. This is the Hub's rule "`tenantID string`,
  not `*string`" (`/home/user/hub/AGENTS.md` line 105) made unskippable.
- The store crates expose no raw connection or query builder. A query that lacks a tenant cannot be
  written outside them, because nothing outside them can reach `sqlx` or `clickhouse` (cargo-deny
  wrappers above).
- Typestate for pipeline stages (for example `Event<Raw>` to `Event<Validated>`), so a later stage
  cannot take unvalidated input. `nutype` 0.8.0 derives validated newtypes (version only).

**Tension to note.** "Small crates for small context" and "few deep modules" pull in different
directions; see section 5.

### 2.5 Types against the database

Postgres:

- `sqlx` 0.9.1 `query!` checks SQL at compile time against a live database: output column types and
  nullability, and bind parameter types. Limits: the query must be a string literal, so dynamic SQL is
  not checked; bind parameter nullability is not checked; outer joins can infer nullability wrongly
  (`https://docs.rs/sqlx/latest/sqlx/macro.query.html`).
- Offline mode: `cargo sqlx prepare --workspace` writes query metadata to `.sqlx/`, which is committed;
  `SQLX_OFFLINE=true` forces builds to use it; `cargo sqlx prepare --check` fails when `.sqlx` is stale
  and is "Intended for use in Continuous Integration"
  (`https://raw.githubusercontent.com/launchbadge/sqlx/main/sqlx-cli/README.md`).
- **Inference**: the drift check needs a migrated Postgres in CI, so it belongs in the integration job,
  not the fast lint job.

ClickHouse:

- The official client `clickhouse` 0.15.3 has no compile-time query checking; placeholders are filled at
  run time. Since 0.14.0 it defaults to `RowBinaryWithNamesAndTypes`, which validates a `#[derive(Row)]`
  struct against the real schema at run time with clear errors, at a 5-10% cost; turning validation off
  gives opaque `NotEnoughData` errors. It talks HTTP only and ships mocks behind the `test-util` feature
  (`https://raw.githubusercontent.com/ClickHouse/clickhouse-rs/main/README.md`).
- **Inference**: keep validation on, and require an integration test against a real ClickHouse for every
  query in the ClickHouse store crate. That test is the type check.
- `klickhouse` 0.16.0 is a third-party native-protocol client (version only, not evaluated).

Migrations:

- Postgres: `sqlx migrate add` / `run`, reversible with `-r` (sqlx-cli README above). sqlx does not
  cover ClickHouse.
- `goose` lists ClickHouse among its supported databases and has `validate` to check files without a
  database; it ships as a Docker image and a Homebrew package, so it needs no Go toolchain. Its README
  warns that ClickHouse is fully supported only in some deployment modes
  (`https://raw.githubusercontent.com/pressly/goose/main/README.md`). The Hub already uses goose 3.30.0
  with `make migrate-validate` in CI and in the pre-commit hook (`/home/user/hub/Makefile`;
  `/home/user/hub/.github/workflows/migrations-validate.yml`).
- **Inference**: goose for both stores keeps one migration tool across Hub and Signals. `refinery`
  0.10.0 is a Rust alternative (version only).

### 2.6 Errors and observability

- `thiserror` 2.0.21 for typed errors in library crates, `anyhow` 1.0.105 at the binary edge. The April
  2026 Clippy post adds lints against silent failure (`map_err_ignore`, `let_underscore_must_use`,
  `unused_result_ok`). Formbricks' rule fits Rust well: "An error is mapped by where it was raised, not
  by its class" (`/home/user/formbricks/CODING_STANDARDS.md`, "Errors").
- RFC 9457 "Problem Details for HTTP APIs" (July 2023) obsoletes RFC 7807; media type
  `application/problem+json`; members `type`, `status`, `title`, `detail`, `instance`, plus extensions
  (`https://www.rfc-editor.org/rfc/rfc9457.html`). Both siblings already answer with it: the Hub's spec
  uses `application/problem+json` (`/home/user/hub/openapi.yaml` line 219) and Formbricks parses the
  Hub's RFC 9457 body (`/home/user/formbricks/apps/web/modules/hub/utils.ts` line 1). `problem_details` 0.11.0 is a small crate for it (version
  only). **Inference**: one error enum in the HTTP crate with a single `IntoResponse`, so no handler
  builds an error body by hand; Schemathesis `response_schema_conformance` then checks every error.
- `tracing` 0.1.44, `tracing-opentelemetry` 0.34.0, `opentelemetry` 0.33.1, `opentelemetry-otlp` 0.33.1.
  OpenTelemetry Rust status: traces Beta, metrics Stable, logs Stable
  (`https://opentelemetry.io/docs/languages/rust/`). The Hub exports OTel metrics and traces
  (`/home/user/hub/AGENTS.md` line 7).
- Logging rule to carry over: log an error's name and frames, "never its message", because messages can
  hold customer content (`/home/user/formbricks/CODING_STANDARDS.md`, "Errors"). In Rust, `print_stdout`
  / `print_stderr` / `dbg_macro` lints force everything through `tracing`.
- OpenAI gives agents the telemetry: "Logs, metrics, and traces are exposed to Codex via a local
  observability stack" (`https://openai.com/index/harness-engineering/`).

### 2.7 API contract

Code-first options in Rust:

| Crate | Version | Notes |
| --- | --- | --- |
| `utoipa` + `utoipa-axum` | 6.0.0 / 0.3.0 | `OpenApiRouter` and `routes!` collect handlers annotated with `#[utoipa::path]` into both the router and the spec (`https://docs.rs/utoipa-axum/latest/utoipa_axum/`). Plain axum routing still exists beside it, so an undocumented route is possible unless a test forbids it |
| `aide` | 0.15.1 | OpenAPI 3.1.0 only; schemas from `schemars`; generation errors are ignored unless a handler is registered (`https://docs.rs/aide/latest/aide/`) |
| `dropshot` | 0.18.0 | Its own HTTP server, not axum. "precise OpenAPI specs generated directly from code". API traits let you generate the document "without requiring an implementation". Its docs recommend the Dropshot API manager to "Check that OpenAPI documents are up-to-date, including in CI" (`https://docs.rs/dropshot/latest/dropshot/`) |
| `poem-openapi` | 5.1.16 | Tied to the Poem framework; last release 2025-07-28 (`https://crates.io/crates/poem-openapi`) |

Spec-first options in Rust:

- `progenitor` 0.17.0 generates a client (plus optional CLI and `httpmock` helpers), not a server, from
  OpenAPI 3.0.x only (`https://raw.githubusercontent.com/oxidecomputer/progenitor/main/README.md`).
- OpenAPI Generator's `rust-axum` server generator is BETA and lacks `Uuid`, polymorphism and OAuth2
  (`https://openapi-generator.tech/docs/generators/rust-axum/`).
- **Inference**: Rust has no mature spec-to-server path. Spec-first in Rust means a hand-written spec
  plus hand-written handlers, with Schemathesis as the only link between them.

Drift checks that work either way:

- Code-first: an `xtask` prints the spec; CI regenerates it and fails on `git diff --exit-code`, the
  pattern both siblings use for generated files (`/home/user/hub/.github/workflows/code-quality.yml`;
  `/home/user/formbricks/.github/workflows/api-v3-spec.yml`). The committed file is what reviewers,
  the SDK generator and the docs site read.
- Spectral lint on the file (`/home/user/hub/.spectral.yaml`).
- Schemathesis against the running binary. Phases: `examples`, `coverage`, `fuzzing`, `stateful`.
  Checks include the four the Hub uses, plus `negative_data_rejection`, `positive_data_acceptance`,
  `ignored_auth`, `use_after_free`, `ensure_resource_availability`. `--seed` and
  `--generation-deterministic` make runs repeatable; `--report junit` gives CI a report
  (`https://schemathesis.readthedocs.io/en/stable/reference/cli/`).

MCP:

- `rmcp` 3.12.0 is the official Rust SDK. Tools are methods marked `#[tool]` inside a `#[tool_router]`;
  parameters are `Parameters<T>` where `T` derives `schemars::JsonSchema`, and "The generated tool
  `inputSchema` and `outputSchema` are derived from the fields of `T`". The Streamable HTTP server is a
  Tower service that mounts on an axum router (`axum` 0.8.9)
  (`https://raw.githubusercontent.com/modelcontextprotocol/rust-sdk/main/README.md`).
- `rmcp-openapi` 0.32.6 (third party) generates MCP tools from an OpenAPI document at run time
  (`https://docs.rs/crate/rmcp-openapi/0.19.0/source/README.md`).
- Keeping MCP and HTTP together, **inference**:
  1. One core crate owns each operation as a function with typed input and output. The HTTP handler and
     the MCP tool are both thin adapters over it, as in Formbricks
     (`/home/user/formbricks/AGENTS.md`, "MCP tools ... are thin adapters over v3 operations").
  2. Input and output types are shared. `aide` and `rmcp` both read `schemars::JsonSchema`, so one
     derive feeds both schemas; `utoipa` needs its own `ToSchema` derive beside it.
  3. A parity test lists the OpenAPI `operationId`s and the MCP tool names and fails on any operation
     that has neither a tool nor an entry in an explicit "HTTP only" list.
  4. Snapshot the MCP `tools/list` output with `insta`, so a schema change shows up in the diff.

### 2.8 Tests

- Runner: `cargo-nextest` 0.9.152. Retries mark a test that passes on retry as flaky;
  `flaky-result = "fail"` makes a flaky test fail the run, which matches the Formbricks flaky policy
  (`https://nexte.st/docs/features/retries/`). Test groups cap concurrency for tests that share a
  resource (`https://nexte.st/docs/configuration/test-groups/`). Archives build once and run elsewhere,
  for partitioned CI (`https://nexte.st/docs/ci-features/archiving/`). nextest does not run doctests;
  run `cargo test --doc` as a separate step (`https://nexte.st/docs/running/`).
- Real services: `testcontainers` 0.28.0 with `testcontainers-modules` 0.15.0, which has `postgres`,
  `clickhouse`, `minio` and `localstack` modules
  (`https://docs.rs/crate/testcontainers-modules/latest/features`). The alternative is the siblings'
  way: `services:` in CI and compose locally (section 1.3). See section 5.
- Snapshots: `insta` 1.49.0 with `cargo-insta`. Ruff builds `insta` at `opt-level = 3` in the dev
  profile (Ruff `Cargo.toml` URL). matklad recommends expectation tests that update themselves
  (`https://matklad.github.io/2021/05/31/how-to-test.html`). Formbricks bans snapshot tests that lock
  markup (`CODING_STANDARDS.md`, "Do not"). **Inference**: use snapshots for contracts only (OpenAPI
  document, MCP tool list, error bodies, ClickHouse DDL), and forbid `INSTA_UPDATE=always` in CI, since
  an agent can accept a wrong snapshot as easily as a right one.
- Property tests: `proptest` 1.12.0. **Inference**: best fit is the ingest parser (round-trip, never
  panics) and the tenancy rule (a query for tenant A never returns a row written for tenant B).
- Fuzzing: `cargo-fuzz` 0.13.2 drives libFuzzer (`https://rust-fuzz.github.io/book/cargo-fuzz.html`);
  `arbitrary` 1.5.0 gives structured input. Ruff declares `cfg(fuzzing)` in its lints table (Ruff URL).
  **Inference**: run on a schedule, not per PR; keep the corpus in the repo; turn each crash into a unit
  test.
- Mutation testing: `cargo-mutants` 27.1.0. `--in-diff` tests only mutants in changed regions and is
  meant for PRs. Caveats: a diff that only touches tests runs no mutants, and it does not replace a full
  run (`https://mutants.rs/in-diff.html`).
- Coverage: `cargo-llvm-cov` 0.9.2 wraps nextest (`cargo llvm-cov nextest`), has `--fail-under-lines`
  and friends, and writes LCOV for Sonar. Branch coverage and doctest coverage need nightly
  (`https://raw.githubusercontent.com/taiki-e/cargo-llvm-cov/main/README.md`).

**Do coverage gates help or hurt with agents?**

- Evidence from the siblings: Formbricks says "Confidence over coverage" and forbids coverage-driven
  tests; the Hub keeps a 15% floor that only catches a collapse (section 1.3).
- Microsoft: "good test coverage over observable behavior ... enables agents to work in a mostly
  hands-off mode when refactoring" (`https://microsoft.github.io/rust-guidelines/guidelines/ai/index.html`).
- Practitioner reports (blogs, not studies) say agents optimise the number that is measured and write
  tests with weak or no assertions; they propose mutation testing on the diff as the check
  (`https://tianpan.co/blog/2026-05-17-test-agent-wrote-that-tests-nothing`;
  `https://www.augmentcode.com/guides/mutation-testing-ai-generated-code`).
- **Inference**: a high coverage threshold tells an agent to write filler tests. Report coverage, keep a
  low floor like the Hub's, and gate on `cargo mutants --in-diff` instead. That is the Formbricks red
  rule run by a machine: a test that cannot go red fails the gate.

### 2.9 End to end

- The Hub's contract job is already an end-to-end start: build the binary, migrate a fresh database,
  start the server, wait for `/health`, run Schemathesis
  (`/home/user/hub/.github/workflows/api-contract-tests.yml`).
- `docker compose up --build --wait` builds images and waits until services are "running|healthy";
  `--wait-timeout` bounds it (`https://docs.docker.com/reference/cli/docker/compose/up/`).
- **Inference** for Signals: one compose file starts ClickHouse, Postgres, MinIO and the three roles of
  the binary. An acceptance crate then drives only public surfaces: ingest over HTTP, wait for the
  pipeline, read back over the query API and over MCP (with the `rmcp` client). Each feature adds one
  scenario, per the Formbricks rule "Every feature area ships a happy-path E2E"
  (`CODING_STANDARDS.md`, "Testing Guidelines"). Schemathesis runs against the same instance.
- OpenAI made "the app bootable per git worktree, so Codex could launch and drive one instance per
  change" (`https://openai.com/index/harness-engineering/`). **Inference**: derive compose project name
  and ports from the worktree, so parallel agents do not collide.
- Agent-run evals: Formbricks requires "a cheap-model test with an injection fixture" for generation
  code (`/home/user/formbricks/AGENTS.md`). **Inference**: an eval where a model uses the Signals MCP
  tools to answer questions over seeded data is slow, costs money and is not deterministic. Run it
  nightly and on a PR label, report a score with a threshold, and keep it out of the required check.

### 2.10 CI speed

- `Swatinem/rust-cache@v2` caches `~/.cargo` and dependency artifacts in `target`; "the workspace
  crates themselves are not cached". The key includes the rustc version, `Cargo.lock`, manifests and
  `rust-toolchain`. `save-if` limits saving to main
  (`https://raw.githubusercontent.com/Swatinem/rust-cache/master/README.md`). matklad gives the same
  rule: cache dependencies, not your own crates
  (`https://matklad.github.io/2021/09/04/fast-rust-builds.html`).
- `sccache` 0.20.1 with `mozilla-actions/sccache-action@v0.0.11`: set `SCCACHE_GHA_ENABLED` and
  `RUSTC_WRAPPER` (`https://raw.githubusercontent.com/Mozilla-Actions/sccache-action/main/README.md`).
- In CI: `CARGO_INCREMENTAL=0`, debuginfo off, `-D warnings` through `RUSTFLAGS`, fewer final binaries
  because each file in `tests/` links its own executable, and CI time tracked as a metric (matklad URL).
  Ruff's dev profile uses `debug = "line-tables-only"` (Ruff URL).
- `cargo-hakari` 0.9.39 adds a workspace-hack crate to stop feature-unification rebuilds: up to 1.7x
  cumulative gain in workspaces with several hundred dependencies, growing with workspace size
  (`https://docs.rs/cargo-hakari/latest/cargo_hakari/about/index.html`). **Inference**: skip it until
  the workspace is large and CI timings show the problem.
- Install tools from prebuilt binaries with `taiki-e/install-action`, as nextest recommends
  (`https://nexte.st/docs/installation/pre-built-binaries/`).
- Job split, **inference** from the sibling layouts: (1) fast, no services: fmt, typos, machete, deny,
  clippy; (2) unit tests and doctests; (3) integration with databases, plus the sqlx `.sqlx` check;
  (4) compose E2E with Schemathesis and acceptance scenarios; (5) mutants on the diff. One required
  summary job over all of them.

### 2.11 Agent-specific practice

Published guidance:

- **AGENTS.md** is an open format now stewarded by the Agentic AI Foundation under the Linux
  Foundation. The nearest file in the tree wins. "If you list test commands, agents will try to run the
  relevant checks and fix failures before finishing" (`https://agents.md/`).
- **Keep it short and make it a map.** OpenAI's Codex team: "we treat it as the table of contents",
  about 100 lines, with a versioned `docs/` tree as the system of record and mechanical checks that keep
  it current (`https://openai.com/index/harness-engineering/`). Formbricks already works this way
  (section 1.1).
- **Rules that cannot have exceptions belong in a machine, not in prose.** Anthropic: "If something has
  to happen every time, make it a hook, a deny rule, or a managed setting. `CLAUDE.md` is for
  guidelines". A `Stop` hook that exits with code 2 sends the agent back to work with the check's stderr
  as the reason; a `PostToolUse` hook can run the formatter after every edit; a `PreToolUse` hook can
  block edits to a path. Also: "keep the enforced set small"
  (`https://code.claude.com/docs/en/best-practices`; `https://code.claude.com/docs/en/hooks-guide`).
- **Give the agent a check to run.** The same page names "it had no way to check its own work" as the
  usual reason an agent says it is done when it is not.
- **Error messages that tell the agent what to do.** OpenAI: "we write the error messages to inject
  remediation instructions into agent context", with layering enforced by "custom linters and structural
  tests" and a few "taste invariants" (structured logging, naming, file size limits). In Rust, Clippy's
  `disallowed-*` entries carry a `reason` and `replacement` (section 2.1).
- **Design the code for the reader.** Microsoft M-DESIGN-FOR-AI: idiomatic API patterns, thorough docs
  and examples, strong types, testable APIs, coverage of observable behaviour
  (`https://microsoft.github.io/rust-guidelines/guidelines/ai/index.html`).
- **Clean up continuously.** OpenAI runs recurring agents that fix stale docs and drift (same URL).
  Formbricks has the `retro` skill and "Prose follows the code" (`CODING_STANDARDS.md`).
- **A counterpoint.** OpenAI keeps merge gates minimal because "corrections are cheap, and waiting is
  expensive", and reruns flaky tests instead of blocking (same URL). The owner's brief and the Formbricks
  flaky policy choose the opposite. Both can hold if the required gate is fast and deterministic and the
  slow or noisy checks sit outside it.

**Inference**, where I found no direct source:

- Order checks by cost: fmt, then `cargo check`, clippy, unit tests, integration, E2E. One command
  (`cargo xtask check` or `make check`) runs the same sequence locally as CI, and stops at the first
  failure so the agent reads one error.
- Pre-commit: fmt, typos and clippy on the workspace (the Hub's hook also runs unit tests). Pre-push or
  `Stop` hook: the full fast lane.
- Small files and narrow crates keep what an agent must read small; Formbricks sets 5,000 tokens per
  file. In Rust a crate boundary also cuts rebuild time.
- Deny by default: an unknown crate licence, a new dependency source, a new edge between crates, an
  undocumented route and a lint warning all fail until a human-reviewed list allows them.
- Test the guardrails themselves, as Formbricks does for lint config (section 1.2): for example, a test
  that every workspace member has `[lints] workspace = true`.

## 3. Current tool versions

Source for each row: `https://crates.io/crates/<name>`, read 2026-12-01.

| Tool | Version | Tool | Version |
| --- | --- | --- | --- |
| Rust stable | 1.100.1 (`https://static.rust-lang.org/dist/channel-rust-stable.toml`) | cargo-deny | 0.22.2 |
| cargo-nextest | 0.9.152 | cargo-audit | 0.23.0 |
| cargo-llvm-cov | 0.9.2 | cargo-vet | 0.10.3 |
| cargo-mutants | 27.1.0 | cargo-machete | 0.10.1 |
| cargo-fuzz | 0.13.2 | cargo-udeps | 0.1.61 |
| cargo-hakari | 0.9.39 | typos-cli | 1.53.0 |
| cargo-modules | 0.28.0 | taplo-cli | 0.10.0 |
| sqlx / sqlx-cli | 0.9.1 | clickhouse | 0.15.3 |
| utoipa / utoipa-axum | 6.0.0 / 0.3.0 | aide | 0.15.1 |
| dropshot | 0.18.0 | progenitor | 0.17.0 |
| poem-openapi | 5.1.16 | rmcp | 3.12.0 |
| axum | 0.8.9 | schemars | 1.2.3 |
| testcontainers / -modules | 0.28.0 / 0.15.0 | insta | 1.49.0 |
| proptest | 1.12.0 | thiserror / anyhow | 2.0.21 / 1.0.105 |
| tracing | 0.1.44 | opentelemetry / -otlp | 0.33.1 |
| tracing-opentelemetry | 0.34.0 | sccache | 0.20.1 |
| Schemathesis | 4.34.4 (`https://pypi.org/pypi/schemathesis/json`) | goose (Hub pin) | 3.30.0 (`/home/user/hub/Makefile`) |

## 4. Proposed harness, ordered by value

Marks: **[copy]** copy from a sibling repo; **[rust]** standard Rust practice; **[inference]** my
conclusion, no direct source.

1. **[copy]** `AGENTS.md` as a short router, `CLAUDE.md` one-line pointer, `docs/agents/*.md`,
   `CODING_STANDARDS.md` with the review gate and the red rule, `GLOSSARY.md`, `docs/adr/`, PR template,
   Conventional Commits, `.agents/skills/` (sections 1.1, 1.6, 1.8).
2. **[rust]** Pinned toolchain (`rust-toolchain.toml`, 1.100.1), committed `Cargo.lock`, `--locked` in
   CI, edition 2024 (section 2.2, 2.3).
3. **[inference]** One command that runs every fast check in cost order, identical locally and in CI,
   written as an `xtask` so its error messages can say what to do (sections 2.4, 2.11).
4. **[rust]** `[workspace.lints]`: `unsafe_code = "forbid"`; panic lints (`unwrap_used`, `panic`,
   `todo`, `unimplemented`, `indexing_slicing`, `dbg_macro`, `print_stdout`, `print_stderr`);
   silent-failure and async lints; `allow_attributes` plus `allow_attributes_without_reason`; test
   allowances in `clippy.toml`; `-D warnings` in CI; `cargo fmt --check` (section 2.1).
5. **[rust]** Workspace of a few crates as the module seams, flat `crates/` layout, with database and
   framework crates each reachable from exactly one workspace crate (section 2.4).
6. **[inference]** A structural test over `cargo metadata` that fails on any crate edge not in an
   allowed list, and a test that every member inherits workspace lints (section 2.4).
7. **[inference]** `TenantId` newtype with private construction, required by every store function;
   store crates expose no raw client (section 2.4; rule copied from `/home/user/hub/AGENTS.md`).
8. **[copy]** One required "PR Check Summary" job that fails on skipped jobs; actions pinned by SHA;
   timeouts; `cancel-in-progress`; Dependabot with cooldown (section 1.5).
9. **[copy]** Schemathesis against a freshly started instance with `schemathesis.toml` and
   `fill-missing = true`; Spectral lint; committed OpenAPI file with a freshness check (sections 1.4, 2.7).
10. **[rust]** `cargo-deny` (licences, bans, sources on every PR; advisories on PR as non-blocking plus
    a schedule), `cargo-machete`, `typos` (sections 2.2, 2.3).
11. **[rust]** `cargo-nextest` with `flaky-result = "fail"`, a `cargo test --doc` step, and integration
    tests against real Postgres, ClickHouse and MinIO (section 2.8).
12. **[rust]** `sqlx` compile-time queries with `.sqlx/` committed and `cargo sqlx prepare --check` in
    CI; ClickHouse client validation left on, and one integration test per ClickHouse query
    (section 2.5).
13. **[copy]** Migrations with goose for both stores and `goose validate` in CI and pre-commit
    (section 2.5).
14. **[inference]** Compose-based E2E: boot all three roles, run one acceptance scenario per feature
    through HTTP and MCP, worktree-scoped ports (section 2.9).
15. **[inference]** MCP and HTTP as thin adapters over one core operation, shared schema types, a parity
    test, and a snapshot of the MCP tool list (section 2.7).
16. **[rust]** `cargo mutants --in-diff` on PRs as the test-quality gate; coverage reported through
    `cargo-llvm-cov` with a low floor only (section 2.8).
17. **[rust]** One error type per boundary crate, a single RFC 9457 response mapping, `tracing` with
    OpenTelemetry, no `println!` (section 2.6).
18. **[copy]** Version-controlled pre-commit hook (fmt, typos, clippy, migration validation), and
    **[inference]** a `Stop` hook in `.claude/settings.json` that runs the fast lane (sections 1.2, 2.11).
19. **[rust]** `Swatinem/rust-cache`, `CARGO_INCREMENTAL=0`, reduced debuginfo, prebuilt tool binaries;
    CI time tracked (section 2.10).
20. **[rust]** `proptest` for parser and tenancy properties; `cargo-fuzz` on the ingest parser on a
    schedule (section 2.8).
21. **[copy]** SonarQube Cloud with the Clippy report and LCOV imported, if the team wants one dashboard
    across repos (section 1.7).
22. **[inference]** Agent-run evals over MCP as a nightly and label-triggered gate, outside the required
    check (section 2.9).

Not proposed for the start: `cargo-hakari` (workspace too small), `cargo-pup` (needs a specific
nightly), whole `nursery` or `restriction` groups (Clippy advises against), `cargo-audit` (covered by
cargo-deny).

## 5. Trade-offs that need a human decision

1. **Which side owns the API contract.** The siblings are spec-first: a human-reviewed `openapi.yaml`
   comes first and code follows (section 1.4). Rust has no mature spec-to-server generator
   (section 2.7), so spec-first leaves Schemathesis as the only link, and an agent must keep two things
   in step by hand. Code-first (`utoipa` or `aide` on axum, or Dropshot) lets the compiler tie routes to
   the document, and a committed, diff-checked `openapi.yaml` still gives reviewers and the SDK
   generator a file to read; but it departs from the sibling workflow, and the spec is then shaped by
   Rust types. A sub-choice follows: `aide` shares `schemars` with `rmcp`, `utoipa` is far more widely
   used, and Dropshot has the best drift tooling but is not axum.
2. **How many crates.** "Few deep modules" argues for three to six crates with small public interfaces.
   "Small crates for small context", compile parallelism, and compiler-enforced seams argue for more.
   Each extra crate is a boundary the compiler checks for free, but also an interface that agents must
   design and that is costly to move later. The decision is where the first seams go (for example
   `domain`, `store-postgres`, `store-clickhouse`, `blob`, `ingest`, `pipeline`, `query`, `http`, `mcp`,
   one binary) and whether a module inside a crate may ever stand in for a crate.
3. **How strict the gate is, and what it measures.** (a) Deny `expect_used`, `indexing_slicing`,
   `arithmetic_side_effects` and require docs on every public item, or start with the panic and
   silent-failure set only (section 2.1 lists the noise evidence). (b) A coverage threshold, which the
   Hub has and agents are reported to game, or mutation testing on the diff, which is slower and can
   block a PR on an equivalent mutant (section 2.8). (c) Whether a new third-party dependency needs
   human sign-off through `cargo-vet`, which is the one supply-chain control that agents cannot satisfy
   alone, at the cost of a human in the loop for every new crate (section 2.3).

A smaller choice in the same spirit: integration tests through `testcontainers` (self-contained, works
per worktree, needs Docker inside every agent sandbox) or through compose and CI `services:` as the
siblings do (section 2.8).

## 6. Access limits and unverified points

- GitHub API access was not available in this session, so GitHub Action release tags come from each
  action's README (`rust-cache@v2`, `cargo-deny-action@v2`, `sccache-action@v0.0.11`,
  `install-action@v2`), not from the release list. Pin them by SHA when adding them.
- The Clippy lint index (`https://clippy.rust-lang.org/stable/index.html`) is too large to read in one
  pass; I confirmed group and rationale only for `allow_attributes`, `allow_attributes_without_reason`,
  `arithmetic_side_effects`, `as_conversions`, `await_holding_lock` and `cognitive_complexity`. For the
  other lints named here, the group and behaviour come from the Clippy book, the Microsoft guideline and
  the April 2026 post.
- cargo-deny `wrappers`: the documentation does not say whether it applies between workspace members
  (section 2.4). Needs a ten-minute spike.
- The Dropshot API manager README could not be fetched; its role is taken from the Dropshot crate docs.
- The rustup page does not state that a missing pinned toolchain is installed automatically.
- cargo-vet's audit-import chapter and CI chapter were not read; cargo-hakari's CI commands were not
  confirmed.
- Version only, documentation not read: `cargo-udeps`, `cargo-shear`, `cargo-audit`, `cargo-modules`,
  `cargo-sort`, `klickhouse`, `refinery`, `nutype`, `problem_details`, `proptest`, `insta`,
  `tracing-opentelemetry`. Whether `aide` 0.15.1 and `rmcp` 3.12.0 accept the same `schemars` major
  version was not checked.
- "Lints that fight with agents" and "coverage gates with agents" rest on one engineering blog post, two
  project comments and practitioner blogs. I found no controlled study.
- OpenTelemetry's Rust page gives signal status but no version; versions are from crates.io.
- The Hub's `schemathesis.toml` sets `tls-verify = false` for local runs
  (`/home/user/hub/schemathesis.toml`); do not copy that line.
