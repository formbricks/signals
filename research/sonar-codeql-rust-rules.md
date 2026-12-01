# SonarQube Cloud and CodeQL Rust checks, and the Clippy/rustc lints that mirror them

Researched 2026-12-01. Every factual claim carries a source URL. Anything not checked against a primary source is listed in "Could not verify" at the end and tagged *(unverified)* or *(inferred)* inline.

Snapshot versions used:

- SonarQube Cloud rule catalog: live public API, 2026-12-01 (`https://sonarcloud.io/api/rules/search?languages=rust&organization=sonarsource&ps=500`).
- Sonar Rust analyzer 1.x source: `SonarQubeCommunity/sonar-rust` at commit `76876992` (2026-10-21), https://github.com/SonarQubeCommunity/sonar-rust
- CodeQL: `github/codeql` `main` at commit `ff6b2a58` (2026-12-01), pack `codeql/rust-queries` 0.1.49-dev, https://github.com/github/codeql/tree/main/rust/ql/src
- Clippy: stable lint index https://rust-lang.github.io/rust-clippy/stable/index.html (849 lints; changelog head is Rust 1.100, https://github.com/rust-lang/rust-clippy/blob/master/CHANGELOG.md).

## Headline findings

1. **Sonar's Rust rule set is mostly Clippy's default-on groups.** SonarQube Cloud lists 152 Rust rules (75 bugs, 11 vulnerabilities, 66 code smells, 0 security hotspots). 122 carry the `clippy` tag. Of the lints they correspond to, almost all are in Clippy's `correctness`, `suspicious`, `style`, `complexity` or `perf` groups, which are on by default. A gate that runs `cargo clippy` with warnings denied and does **not** switch off `clippy::style`/`clippy::complexity` already mirrors 116 of the 152 rules. Only six Cloud rules map to off-by-default lints: `wildcard_imports`, `redundant_closure_for_method_calls`, `overly_complex_bool_expr`, `redundant_else`, `unused_rounding`, `mem_forget`.
2. **Sonar has only two parameterised thresholds for Rust:** cognitive complexity (S3776, default **30** on Cloud; the 1.x analyzer used 15) and parameter count (S107, max **7**, same as Clippy's default). There are no Rust rules for function length, nesting depth, or duplicated string literals.
3. **The 30 non-Clippy Sonar rules are the ones a lint gate cannot fully mirror:** cognitive complexity (S3776), 3 async-blocking rules (approximable with `disallowed-methods`), 11 vulnerability rules, 5 regex rules, 5 serde rules, 2 date/time rules, 1 structured-logging rule, 2 anyhow error-handling rules.
4. **CodeQL for Rust is almost entirely taint tracking.** Default suite: 18 security queries. Security-extended adds 2 (log injection, access after lifetime). None has a true lint equivalent. Three can be cheaply fenced with `disallowed-methods`/`disallowed-types` (disabled TLS check, weak crypto crates, dynamic SQL), and the two pointer queries are eliminated by the already-settled `unsafe_code = "forbid"`.
5. **Two commonly cherry-picked lints are a bad fit for an axum service:** `needless_pass_by_value` (extractors are taken by value) and `unused_async` (handlers must be `async`). Both are in axum's own lint table but are *(unverified)* as noise sources here; treat as a judgement call.

## 1. SonarQube Cloud: Rust rules

### 1.1 How the analyzer works

- SonarQube Cloud's Rust docs list the features as coverage import (LCOV, Cobertura), Cognitive Complexity, Cyclomatic Complexity, and **import** of Clippy JSON output via `sonar.rust.clippyReport.reportPaths` (generated with `cargo clippy --message-format=json`). Clippy import is optional, and automatic analysis supports neither Clippy import nor coverage. Source: https://docs.sonarsource.com/sonarqube-cloud/advanced-setup/languages/rust
- The API exposes two rule repositories for Rust: `rust` ("Sonar", 152 rules) and `external_clippy` ("Clippy", 815 rules, all typed CODE_SMELL, populated only from an imported report). Sources: https://sonarcloud.io/api/rules/repositories?language=rust and https://sonarcloud.io/api/rules/search?languages=rust&organization=sonarsource&ps=1&facets=types,tags&include_external=true (total 967 with externals, 152 without).
- The open-source analyzer is the older "Rust 1.x analyzer", now community-maintained. It had 85 rules: 2 native (S3776 cognitive complexity, S2260 parse errors) and 83 that were Clippy lints the plugin ran itself with `cargo clippy -- -A clippy::all -W<lint>...` and re-keyed to Sonar IDs. Sources: https://github.com/SonarQubeCommunity/sonar-rust/blob/master/README.md , https://github.com/SonarQubeCommunity/sonar-rust/blob/master/sonar-rust-plugin/src/main/java/org/sonarsource/rust/clippy/ClippyRunner.java , https://github.com/SonarQubeCommunity/sonar-rust/blob/master/sonar-rust-plugin/src/main/resources/org/sonar/l10n/rust/rules/clippy/rules.json
- SonarQube Cloud now serves a larger set (152). 78 rules were created between 2026-08-19 and 2026-09-11 (API `createdAt`), and 11 of the 1.x rules are gone (S106 `print_stdout`, S126 `else_if_without_else`, S920 `match_bool`, S1116 `unnecessary_semicolon`, S1858 `string_to_string`, S2148 `unreadable_literal`, S2193 `while_float`, S2260, S3807 `invalid_null_ptr_usage`, S7411 `branches_sharing_code`, S7417 `derive_ord_xor_partial_ord`). Whether the Cloud analyzer still shells out to Clippy for the `clippy`-tagged rules or reimplements them is *(unverified)*; the Cloud docs page describes Clippy only as an optional import.
- **Security hotspots: none exist for Rust** (facet count 0 in the API call above). Three vulnerability rules carry the tag `former-hotspot`.
- **No taint analysis rules for Rust**: none of the 11 vulnerability rules is an injection rule (see table).

### 1.2 Thresholds

| Rule | Parameter | Default | Source |
|---|---|---|---|
| S3776 Cognitive Complexity of functions | `threshold` | **30** on SonarQube Cloud; **15** in the 1.x analyzer | https://sonarcloud.io/api/rules/search?rule_key=rust:S3776&organization=sonarsource&f=params,name ; https://github.com/SonarQubeCommunity/sonar-rust/blob/master/sonar-rust-plugin/src/main/java/org/sonarsource/rust/plugin/RustRulesDefinition.java |
| S107 Too many parameters | `max` | **7** | https://sonarcloud.io/api/rules/search?rule_key=rust:S107&organization=sonarsource&f=params,name |
| S9164 Build-script downloads | `allowedHosts` | empty (no host trusted) | same API, rule `rust:S9164` |

Not present for Rust (checked by absence from the 152-rule list): function length (S138), nesting depth (S134), duplicated string literals (S1192), file length, cyclomatic-complexity rule. Cyclomatic complexity and duplication are computed as metrics only (docs page above).

### 1.3 Full rule list (SonarQube Cloud, 2026-12-01)

Source for every row: https://sonarcloud.io/api/rules/search?languages=rust&organization=sonarsource&ps=500 . "Origin" is "Clippy-derived" when the rule has the `clippy` tag. The lint mapping comes from the 1.x analyzer's `rules.json` where the rule existed there; for rules created in 2026 it is inferred from the title *(inferred)*, except S9031 and S8930 whose rule text links the lint. Default state is from the Clippy stable index.

#### Bugs (75)

| Key | Sev | Title | Origin | Lint-time equivalent | Default state of that lint |
|---|---|---|---|---|---|
| S905 | Major | Non-empty statements should change control flow or have at least one side-effect | Clippy-derived | `clippy::no_effect` (mapping from sonar-rust 1.x `rules.json`) | complexity, warn by default |
| S1656 | Major | Variables should not be self-assigned | Clippy-derived | `clippy::self_assignment` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S1751 | Major | Loops with at most one iteration should be refactored | Clippy-derived | `clippy::never_loop` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S1764 | Major | Identical expressions should not be used on both sides of a binary operator | Clippy-derived | `clippy::eq_op` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S1862 | Major | Related "if/else if" statements should not have the same condition | Clippy-derived | `clippy::ifs_same_cond` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S2757 | Major | Assignment operators should not be confused with comparison or compound operators | Clippy-derived | `clippy::suspicious_assignment_formatting` (inferred from title) | suspicious, warn by default |
| S4275 | Critical | Getters should access the expected fields | Clippy-derived | `clippy::misnamed_getters` (mapping from sonar-rust 1.x `rules.json`) | suspicious, warn by default |
| S5850 | Major | Alternatives in regular expressions should be grouped when used with anchors | native Sonar | no lint equivalent | - |
| S5856 | Critical | Regular expressions should be syntactically valid | Clippy-derived | `clippy::invalid_regex` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S5868 | Major | Unicode Grapheme Clusters should be avoided inside regex character classes | native Sonar | no lint equivalent | - |
| S5917 | Major | Date format strings should not mix calendar and ISO week-based specifiers | native Sonar | no lint equivalent | - |
| S6466 | Critical | Accessing an array element should not trigger a panic | Clippy-derived | `clippy::out_of_bounds_indexing` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S6677 | Major | Structured logging field names should be unique | native Sonar | no lint equivalent | - |
| S6882 | Major | Date and time constructor arguments should be in the range of possible values | native Sonar | no lint equivalent | - |
| S6913 | Major | Clamping values with `cmp::min` and `cmp::max` should use correct ranges | Clippy-derived | `clippy::min_max` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7200 | Major | Avoid resizing a vector to zero using `vec.resize(0, value)` | Clippy-derived | `clippy::vec_resize_to_zero` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7413 | Critical | Await should be used for awaitable returns in async blocks and functions | Clippy-derived | `clippy::async_yields_async` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7414 | Major | Avoid transmutes that can never be correct | Clippy-derived | `clippy::wrong_transmute` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7415 | Major | Immutable variables should not be used in while loop conditions | Clippy-derived | `clippy::while_immutable_condition` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7418 | Major | Lint attributes should not be used on crate imports | Clippy-derived | `clippy::useless_attribute` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7419 | Major | I/O buffers should be processed entirely | Clippy-derived | `clippy::unused_io_amount` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7420 | Major | Collections should not be transmuted to different types | Clippy-derived | `clippy::unsound_collection_transmute` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7421 | Critical | Closures of `type Fn(...) -> Ord` should not return the unit type | Clippy-derived | `clippy::unit_return_expecting_ord` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7422 | Major | Unit values should not be hashed | Clippy-derived | `clippy::unit_hash` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7423 | Major | Unit values should not be compared | Clippy-derived | `clippy::unit_cmp` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7424 | Critical | Avoid manual PartialEq implementation with a derived Hash | Clippy-derived | `clippy::derived_hash_with_manual_eq` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7425 | Major | `MaybeUninit::uninit().assume_init()` should not be used | Clippy-derived | `clippy::uninit_assumed_init` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7426 | Critical | C-like enums should not have unportable variants | Clippy-derived | `clippy::enum_clike_unportable_variant` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7427 | Major | Null pointers should not be transmuted | Clippy-derived | `clippy::transmuting_null` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7428 | Blocker | Case mismatches in pattern arms of match expressions should be avoided | Clippy-derived | `clippy::match_str_case_mismatch` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7429 | Major | Null function pointers should not be created through `transmute` | Clippy-derived | `clippy::transmute_null_to_fn` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7430 | Major | `splitn` should not be used with a limit of 0 or 1 | Clippy-derived | `clippy::suspicious_splitn` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7431 | Major | `size_of::<T>` should not be used to count elements of type `T` | Clippy-derived | `clippy::size_of_in_element_count` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7432 | Major | Reversed ranges and slices should not be empty | Clippy-derived | `clippy::reversed_empty_ranges` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7433 | Blocker | Raw pointers should not be casted to slices with differently sized elements | Clippy-derived | `clippy::cast_slice_different_sizes` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7436 | Major | Redundant comparisons should be removed | Clippy-derived | `clippy::redundant_comparisons` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7437 | Blocker | Variables should be swapped using `std::mem::swap` | Clippy-derived | `clippy::almost_swapped` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7438 | Blocker | Incompatible bit masks should not be used in comparisons | Clippy-derived | `clippy::bad_bit_mask` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7439 | Critical | Comparisons with overlapping ranges that are always false should not be made | Clippy-derived | `clippy::impossible_comparisons` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7440 | Major | Formatting trait implementations should not be recursive | Clippy-derived | `clippy::recursive_format_impl` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7441 | Major | Lines read from the standard input should be trimmed | Clippy-derived | `clippy::read_line_without_trim` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7442 | Major | `unwrap()` should only be used when there is a value to unwrap | Clippy-derived | `clippy::panicking_unwrap` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7443 | Critical | Calls to `std::mem::transmute` should not be evaluated eagerly | Clippy-derived | `clippy::eager_transmute` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7444 | Major | `checked_add` and `overflowing_add` should be used to prevent overflows | Clippy-derived | `clippy::panicking_overflow_checks` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7445 | Major | `env!` should be preferred over `option_env!` | Clippy-derived | `clippy::option_env_unwrap` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7446 | Major | Functions expecting raw pointer arguments should be marked as unsafe | Clippy-derived | `clippy::not_unsafe_ptr_arg_deref` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7447 | Major | File open options should be consistent | Clippy-derived | `clippy::nonsensical_open_options` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7448 | Major | Unix file permissions should be set with octal values | Clippy-derived | `clippy::non_octal_unix_permissions` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7449 | Major | The `#[inline]` attribute should not be used on trait methods without implementation | Clippy-derived | `clippy::inline_fn_without_body` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7450 | Major | Synchronization locks should not be dropped immediately after acquisition | Clippy-derived | `clippy::let_underscore_lock` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7451 | Major | Remainder operations with `1` or `-1` should be avoided | Clippy-derived | `clippy::modulo_one` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7453 | Major | Functions should not return mutable references from immutable parameters | Clippy-derived | `clippy::mut_from_ref` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7454 | Major | Numeric literal suffixes should not be mistyped | Clippy-derived | `clippy::mistyped_literal_suffixes` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7455 | Major | The return value of `next`, `next_back` or `nth` should not be looped over | Clippy-derived | `clippy::iter_next_loop` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7456 | Major | `skip(0)` should not be used on iterators | Clippy-derived | `clippy::iter_skip_zero` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7457 | Blocker | Calls to `step_by` that always panic should not be made | Clippy-derived | `clippy::iterator_step_by_zero` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7458 | Major | Inherent shadowing definitions of to_string should be avoided | Clippy-derived | `clippy::inherent_to_string_shadow_display` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7459 | Major | `set_len` should not be called on uninitialized vectors | Clippy-derived | `clippy::uninit_vec` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7460 | Major | Serde `visit_str` method should be implemented when `visit_string` is implemented | Clippy-derived | `clippy::serde_api_misuse` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7461 | Critical | Conflicting `Borrow` and `Hash` implementations should be avoided | Clippy-derived | `clippy::impl_hash_borrow_with_str_and_bytes` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7462 | Major | `mem::uninitialized` and `mem::zeroed()` should not be used to replace values | Clippy-derived | `clippy::mem_replace_with_uninit` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7463 | Major | `saturating_sub` should be used to avoid subtraction underflow | Clippy-derived | `clippy::inverted_saturating_sub` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7464 | Major | Infinite iterators should be finished off with a terminating operation | Clippy-derived | `clippy::infinite_iter` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S7487 | Major | Async functions should not contain synchronous subprocess calls | native Sonar | no built-in lint; approximated by `disallowed-methods` (`std::process::Command::{output,status,spawn}`) | - |
| S7488 | Major | Use non-blocking sleep functions in asynchronous code | native Sonar | no built-in lint; approximated by `disallowed-methods` (`std::thread::sleep`) | - |
| S7493 | Major | Async functions should not contain synchronous file operations | native Sonar | no built-in lint; approximated by `disallowed-methods` (`std::fs::*`) / `disallowed-types` (`std::fs::File`) | - |
| S8794 | Major | Inclusive range operator should be used for complete character sequences | Clippy-derived | `clippy::almost_complete_range` (inferred from title) | suspicious, warn by default |
| S8850 | Critical | "$crate" should be used instead of "crate" in macro definitions | Clippy-derived | `clippy::crate_in_macro_def` (inferred from title) | suspicious, warn by default |
| S9048 | Critical | Variables should not be referenced again in compound assignment operations | Clippy-derived | `clippy::misrefactored_assign_op` (inferred from title) | suspicious, warn by default |
| S9168 | Major | Values whose type implements "Drop" should not be passed to "mem::forget" | Clippy-derived | `clippy::mem_forget` (inferred from title) | restriction, allow by default |
| S9334 | Critical | Custom deserialization of "Option" fields should preserve missing values | native Sonar | no lint equivalent | - |
| S9335 | Critical | Untagged serde enum variants should not have overlapping or ambiguous underlying types | native Sonar | no lint equivalent | - |
| S9347 | Major | Effective serialized names should be unique | native Sonar | no lint equivalent | - |
| S9348 | Critical | Untagged enums should not contain transparent self-recursive variants | native Sonar | no lint equivalent | - |
| S9349 | Major | Flattened catch-all maps conflict with deny_unknown_fields | native Sonar | no lint equivalent | - |

#### Vulnerabilities (11)

| Key | Sev | Title | Origin | Lint-time equivalent | Default state of that lint |
|---|---|---|---|---|---|
| S2092 | Minor | Cookies should have the "secure" flag | native Sonar | no lint equivalent | - |
| S2115 | Blocker | A secure password should be used when connecting to a database | native Sonar | no lint equivalent | - |
| S2612 | Major | File permissions should not be set to world-accessible values | native Sonar | no lint equivalent (partial: `clippy::permissions_set_readonly_false`, `clippy::non_octal_unix_permissions`, both on by default) | - |
| S3329 | Critical | Cipher Block Chaining IVs should be unpredictable | native Sonar | no lint equivalent | - |
| S4347 | Critical | Secure random number generators should not output predictable values | native Sonar | no lint equivalent | - |
| S4790 | Critical | Weak hashing algorithms should not be used | native Sonar | no lint equivalent (partial: `disallowed-types`/`disallowed-methods` for md5/sha1 crates, or cargo-deny bans) | - |
| S5659 | Critical | JWT should be signed and verified | native Sonar | no lint equivalent (partial: `disallowed-methods` for `jsonwebtoken::dangerous::insecure_decode` and `Validation::insecure_disable_signature_validation`; paths not verified) | - |
| S9164 | Critical | Build scripts should not download files from untrusted network sources **[allowedHosts=(empty)]** | native Sonar | no lint equivalent (build.rs behaviour) | - |
| S9165 | Critical | Build scripts should not upload data to the network | native Sonar | no lint equivalent (build.rs behaviour) | - |
| S9166 | Blocker | Build scripts should not read credential files | native Sonar | no lint equivalent (build.rs behaviour) | - |
| S9167 | Critical | Build scripts should not access credential-bearing environment variables | native Sonar | no lint equivalent (build.rs behaviour) | - |

#### Code smells (66)

| Key | Sev | Title | Origin | Lint-time equivalent | Default state of that lint |
|---|---|---|---|---|---|
| S107 | Major | Functions should not have too many parameters **[max=7]** | Clippy-derived | `clippy::too_many_arguments` (mapping from sonar-rust 1.x `rules.json`) | complexity, warn by default |
| S1110 | Major | Redundant pairs of parentheses should be removed | Clippy-derived | `clippy::double_parens` (inferred from title) | complexity, warn by default |
| S1488 | Minor | Local variables should not be declared and then immediately returned | Clippy-derived | `clippy::let_and_return` (mapping from sonar-rust 1.x `rules.json`) | style, warn by default |
| S1612 | Minor | Closures should be replaced with function pointers | Clippy-derived | `clippy::redundant_closure_for_method_calls` (mapping from sonar-rust 1.x `rules.json`) | pedantic, allow by default |
| S2185 | Major | Erasing mathematical operations should not be performed | Clippy-derived | `clippy::erasing_op` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S2198 | Critical | Unnecessary mathematical comparisons should not be made | Clippy-derived | `clippy::absurd_extreme_comparisons` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S2208 | Critical | Wildcard imports should not be used | Clippy-derived | `clippy::wildcard_imports` (mapping from sonar-rust 1.x `rules.json`) | pedantic, allow by default |
| S2437 | Blocker | Unnecessary bit operations should not be performed | Clippy-derived | `clippy::ineffective_bit_mask` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S2479 | Critical | Invisible Unicode characters should not be used | Clippy-derived | `clippy::invisible_characters` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S2589 | Major | Boolean expressions should not be gratuitous | Clippy-derived | `clippy::overly_complex_bool_expr` (mapping from sonar-rust 1.x `rules.json`) | pedantic, allow by default |
| S2629 | Major | Error context arguments should not require evaluation | native Sonar | no lint equivalent for anyhow `.context(format!(..))` (std analogues: `clippy::expect_fun_call` on by default, `clippy::or_fun_call` nursery) | - |
| S2737 | Minor | Error conversions already performed by "?" should be removed | native Sonar | no verified equivalent (`clippy::useless_conversion` covers some identity conversions; not verified for `.map_err(Error::from)?`) | - |
| S3498 | Minor | Field init shorthand should be used | Clippy-derived | `clippy::redundant_field_names` (mapping from sonar-rust 1.x `rules.json`) | style, warn by default |
| S3723 | Major | Array elements should be separated by commas | Clippy-derived | `clippy::possible_missing_comma` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S3776 | Critical | Cognitive Complexity of functions should not be too high **[threshold=30]** | native Sonar | NATIVE. `clippy::cognitive_complexity` (restriction, default threshold 25) is only an approximation; see section 3 | - |
| S4325 | Minor | Redundant casts should be avoided | Clippy-derived | `clippy::unnecessary_cast` (mapping from sonar-rust 1.x `rules.json`) | complexity, warn by default |
| S4962 | Critical | "std::ptr::null" should be used to denote the null pointer | Clippy-derived | `clippy::zero_ptr` (mapping from sonar-rust 1.x `rules.json`) | style, warn by default |
| S5869 | Major | Character classes in regular expressions should not contain the same character twice | native Sonar | no lint equivalent | - |
| S6035 | Major | Single-character alternations in regular expressions should be replaced with character classes | native Sonar | no lint equivalent | - |
| S6164 | Major | Mathematical constants should not be hardcoded | Clippy-derived | `clippy::approx_constant` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S6326 | Major | Regular expressions should not contain multiple spaces | native Sonar | no lint equivalent | - |
| S7089 | Major | Inline vector literals should be preferred to chains of insertions | Clippy-derived | `clippy::vec_init_then_push` (mapping from sonar-rust 1.x `rules.json`) | perf, warn by default |
| S7412 | Major | Pointer arithmetic should not be performed on zero-sized types | Clippy-derived | `clippy::zst_offset` (mapping from sonar-rust 1.x `rules.json`) | correctness, deny by default |
| S8846 | Major | Generic type parameters should not shadow built-in type names | Clippy-derived | `clippy::builtin_type_shadow` (inferred from title) | style, warn by default |
| S8853 | Major | Modules should not be loaded multiple times | Clippy-derived | `clippy::duplicate_mod` (inferred from title) | suspicious, warn by default |
| S8855 | Major | Documentation comments should not be followed by empty lines | Clippy-derived | `clippy::empty_line_after_doc_comments` (inferred from title) | suspicious, warn by default |
| S8856 | Minor | Empty lines after outer attributes should be removed | Clippy-derived | `clippy::empty_line_after_outer_attr` (inferred from title) | suspicious, warn by default |
| S8862 | Major | Redundant "else" blocks should be removed after early return statements | Clippy-derived | `clippy::redundant_else` (inferred from title) | pedantic, allow by default |
| S8863 | Minor | Redundant 'static lifetime annotations should be removed | Clippy-derived | `clippy::redundant_static_lifetimes` (inferred from title) | style, warn by default |
| S8864 | Minor | Rounding methods should not be called on whole-number float literals | Clippy-derived | `clippy::unused_rounding` (inferred from title) | nursery, allow by default |
| S8865 | Minor | Comparison expressions should be simplified by removing unnecessary arithmetic | Clippy-derived | `clippy::int_plus_one` (inferred from title) | complexity, warn by default |
| S8866 | Minor | Unary operators should be properly spaced after binary operators | Clippy-derived | `clippy::suspicious_unary_op_formatting` (inferred from title) | suspicious, warn by default |
| S8867 | Major | Import aliases should not remove "unsafe" from item names | Clippy-derived | `clippy::unsafe_removed_from_name` (inferred from title) | style, warn by default |
| S8871 | Minor | Redundant patterns should be simplified when rest patterns are used | Clippy-derived | `clippy::unneeded_wildcard_pattern` (inferred from title) | complexity, warn by default |
| S8876 | Minor | Visibility modifiers should use their simplest form | Clippy-derived | `clippy::needless_pub_self` (inferred from title) | style, warn by default |
| S8877 | Major | Integer and string literals should not use confusing C-style notation | Clippy-derived | `clippy::zero_prefixed_literal` (inferred from title) | complexity, warn by default |
| S8885 | Minor | Pattern bindings with wildcards should not be redundant | Clippy-derived | `clippy::redundant_pattern` (inferred from title) | style, warn by default |
| S8887 | Minor | Hexadecimal literals should use consistent letter casing | Clippy-derived | `clippy::mixed_case_hex_literals` (inferred from title) | style, warn by default |
| S8889 | Minor | Explicit 'Self' type annotations should be removed from 'self' parameters | Clippy-derived | `clippy::needless_arbitrary_self_type` (inferred from title) | complexity, warn by default |
| S8894 | Major | "else" keywords should not be missing or improperly formatted in conditional statements | Clippy-derived | `clippy::suspicious_else_formatting` (inferred from title) | suspicious, warn by default |
| S8929 | Minor | Wildcard type annotations should be removed from let bindings | Clippy-derived | `clippy::let_with_type_underscore` (inferred from title) | complexity, warn by default |
| S8930 | Major | Assignments should not be nested or chained | Clippy-derived | `clippy::multi_assignments` (rule text names it) | suspicious, warn by default |
| S8931 | Minor | Tab characters should not be used in documentation comments | Clippy-derived | `clippy::tabs_in_doc_comments` (inferred from title) | style, warn by default |
| S9031 | Major | Variables should not use placeholder names | Clippy-derived | `clippy::disallowed_names` (rule text names it) | style, warn by default |
| S9036 | Major | Redundant double comparisons should be simplified | Clippy-derived | `clippy::double_comparisons` (inferred from title) | complexity, warn by default |
| S9038 | Major | Empty infinite loops should not be used | Clippy-derived | `clippy::empty_loop` (inferred from title) | suspicious, warn by default |
| S9039 | Major | Enum variant names should not repeat the enum name | Clippy-derived | `clippy::enum_variant_names` (inferred from title) | style, warn by default |
| S9040 | Major | Unused lifetime parameters should be removed | Clippy-derived | `clippy::extra_unused_lifetimes` (inferred from title) | complexity, warn by default |
| S9041 | Major | Unused generic type parameters should be removed | Clippy-derived | `clippy::extra_unused_type_parameters` (inferred from title) | complexity, warn by default |
| S9043 | Minor | `match` expressions should not be used to destructure single-variant enums or tuple structs | Clippy-derived | `clippy::infallible_destructuring_match` (inferred from title) | style, warn by default |
| S9044 | Minor | Tuple structs should use tuple initialization syntax | Clippy-derived | `clippy::init_numbered_fields` (inferred from title) | style, warn by default |
| S9045 | Major | Items should be declared before test modules | Clippy-derived | `clippy::items_after_test_module` (inferred from title) | style, warn by default |
| S9046 | Major | The "main" function should not call itself recursively | Clippy-derived | `clippy::main_recursion` (inferred from title) | style, warn by default |
| S9047 | Minor | Range patterns should be used instead of manual OR patterns for contiguous values | Clippy-derived | `clippy::manual_range_patterns` (inferred from title) | complexity, warn by default |
| S9051 | Major | Modules should not have the same name as their parent module | Clippy-derived | `clippy::module_inception` (inferred from title) | style, warn by default |
| S9052 | Major | Functions returning unit type should not have the "#[must_use]" attribute | Clippy-derived | `clippy::must_use_unit` (inferred from title) | style, warn by default |
| S9053 | Major | Redundant if-else boolean assignments should be simplified | Clippy-derived | `clippy::needless_bool_assign` (inferred from title) | complexity, warn by default |
| S9054 | Major | Needlessly borrowed reference patterns should be simplified | Clippy-derived | `clippy::needless_borrowed_reference` (inferred from title) | complexity, warn by default |
| S9058 | Major | Short-circuit boolean operators should not be used as statements | Clippy-derived | `clippy::short_circuit_statement` (inferred from title) | complexity, warn by default |
| S9059 | Major | For loops should not iterate over single-element array literals | Clippy-derived | `clippy::single_element_loop` (inferred from title) | complexity, warn by default |
| S9060 | Major | Outer doc comments should not be followed by a bang | Clippy-derived | `clippy::suspicious_doc_comments` (inferred from title) | suspicious, warn by default |
| S9061 | Major | Test attributes should not be used in doctests without markers | Clippy-derived | `clippy::test_attr_in_doctest` (inferred from title) | suspicious, warn by default |
| S9062 | Major | Function parameters should use reference types instead of "ref" keyword | Clippy-derived | `clippy::toplevel_ref_arg` (inferred from title) | style, warn by default |
| S9064 | Minor | Type names should use CamelCase for acronyms | Clippy-derived | `clippy::upper_case_acronyms` (inferred from title) | style, warn by default |
| S9066 | Minor | "write!" should not be used with a trailing newline | Clippy-derived | `clippy::write_with_newline` (inferred from title) | style, warn by default |
| S9067 | Minor | Empty string arguments to "writeln!" should be removed | Clippy-derived | `clippy::writeln_empty_string` (inferred from title) | style, warn by default |

The 1.x analyzer's built-in "Sonar way" profile activated 78 of its 85 rules; the ones left out were S106, S126, S920, S1612, S2148, S2260, S7411. Source: https://github.com/SonarQubeCommunity/sonar-rust/blob/master/sonar-rust-plugin/src/main/resources/org/sonar/l10n/rust/rules/rust/Sonar_way_profile.json . Which of the 152 Cloud rules are in today's Cloud "Sonar way" profile is *(unverified)*: the quality-profile API requires organization membership.

Notes on the native rules worth knowing for this workspace (rule text read through the SonarQube Cloud API, `api/rules/show`):

- **S7487 / S7488 / S7493** flag `std::process` calls, `std::thread::sleep`, and `std::fs` / `std::io` on `std::fs::File` inside `async fn` or `async` blocks. They do not fire inside closures passed to `tokio::task::spawn_blocking` or `block_in_place`.
- **S2629** flags `anyhow` `.context(expr)` where `expr` does work (for example `format!`), and wants `.with_context(|| ...)`. Logging macros are exempt.
- **S2737** flags `.map_err(anyhow::Error::from)?`, `.map_err(Error::new)?`, `.map_err(MyError::from)?` when `?` would do the same conversion.
- **S9031** flags the names `foo`, `baz`, `quux` (Clippy's `disallowed_names` defaults); not raised in test code.

## 2. CodeQL: Rust queries

Sources: GitHub docs table https://docs.github.com/en/code-security/code-scanning/managing-your-code-scanning-configuration/rust-built-in-queries ; query metadata in https://github.com/github/codeql/tree/main/rust/ql/src/queries/security ; suite membership in https://github.com/github/codeql/tree/main/rust/ql/integration-tests/query-suite (`rust-code-scanning.qls.expected`, `rust-security-extended.qls.expected`, `rust-security-and-quality.qls.expected`, `rust-code-quality.qls.expected`).

| Query (id) | CWE | Kind | Security severity | Precision | Default | Security-extended |
|---|---|---|---|---|---|---|
| Regular expression injection (`rust/regex-injection`) | 020, 074 | taint path | 7.8 | high | yes | yes |
| Uncontrolled data used in path expression (`rust/path-injection`) | 022, 023, 036, 073, 099 | taint path | 7.5 | high | yes | yes |
| Uncontrolled command line (`rust/command-line-injection`) | 078, 088 | taint path | 9.8 | high | yes | yes |
| Cross-site scripting (`rust/xss`) | 079, 116 | taint path | 7.8 | high | yes | yes |
| Database query built from user-controlled sources (`rust/sql-injection`) | 089 | taint path | 8.8 | high | yes | yes |
| Disabled TLS certificate check (`rust/disabled-certificate-check`) | 295 | data-flow path | 7.5 | high | yes | yes |
| Cleartext transmission of sensitive information (`rust/cleartext-transmission`) | 319 | taint path | 7.5 | high | yes | yes |
| Cleartext logging of sensitive information (`rust/cleartext-logging`) | 312, 359, 532 | taint path | 7.5 | high | yes | yes |
| Cleartext storage of sensitive information in a database (`rust/cleartext-storage-database`) | 312 | taint path | 7.5 | high | yes | yes |
| Failure to use HTTPS URLs (`rust/non-https-url`) | 319, 345 | data-flow path | 8.1 | high | yes | yes |
| Use of a broken or weak cryptographic algorithm (`rust/weak-cryptographic-algorithm`) | 327 | problem | 7.5 | high | yes | yes |
| Weak hashing algorithm on sensitive data (`rust/weak-sensitive-data-hashing`) | 327, 328, 916 | taint path | 7.5 | high | yes | yes |
| 'Secure' attribute is not set to true (`rust/insecure-cookie`) | 319, 614 | data-flow path | 7.5 | high | yes | yes |
| Uncontrolled allocation size (`rust/uncontrolled-allocation-size`) | 770, 789 | taint path | 7.5 | high | yes | yes |
| Hard-coded cryptographic value (`rust/hard-coded-cryptographic-value`) | 259, 321, 798, 1204 | data-flow path | 9.8 | high | yes | yes |
| Access of invalid pointer (`rust/access-invalid-pointer`) | 476, 825 | data-flow path | 7.5 | high | yes | yes |
| Server-side request forgery (`rust/request-forgery`) | 918 | taint path | 9.1 | high | yes | yes |
| Deserialization of user-controlled data (`rust/unsafe-deserialization`) | 502 | taint path | 9.8 | high | yes (repo `main` only) | yes (repo `main` only) |
| Log injection (`rust/log-injection`) | 117 | taint path | 6.1 | medium | no | yes |
| Access of a pointer after its lifetime has ended (`rust/access-after-lifetime-ended`) | 825 | data-flow path | 9.8 | medium | no | yes |

- `rust/unsafe-deserialization` is in the repository's suite expectations and in the pack changelog's newest entry (https://github.com/github/codeql/blob/main/rust/ql/src/CHANGELOG.md) but is not yet in the GitHub docs table, so it may not be in the CodeQL release that code scanning currently ships.
- Outside the security suites: `rust/ctor-initialization` (Bad 'ctor' initialization, CWE-696/665, reliability) appears only in `security-and-quality`. `rust/unused-variable` is the single query in `code-quality`; `rust/unused-value` and `rust/dead-code` (unreachable code) join it in `code-quality-extended`.

## 3. Lint-time equivalents

### 3.1 Sonar rules

The per-rule mapping is in the table in section 1.3. Summary by what you need to do:

| Group of Sonar rules | Count | What mirrors it at lint time |
|---|---|---|
| Clippy-derived, lint is on by default (`correctness`, `suspicious`, `style`, `complexity`, `perf`) | 116 | Nothing to add. Keep these groups at `warn` and run CI with `-D warnings`. Do not blanket-allow `clippy::style` (zed and omicron do, see section 4). |
| S2208 wildcard imports | 1 | `clippy::wildcard_imports` (pedantic) |
| S1612 closures replaceable by method paths | 1 | `clippy::redundant_closure_for_method_calls` (pedantic) |
| S2589 gratuitous boolean expressions | 1 | `clippy::overly_complex_bool_expr` (pedantic in current stable) |
| S8862 redundant `else` after early return | 1 | `clippy::redundant_else` (pedantic) *(inferred)* |
| S8864 rounding a whole-number float literal | 1 | `clippy::unused_rounding` (nursery) *(inferred)* |
| S9168 `mem::forget` on a `Drop` type | 1 | `clippy::mem_forget` (restriction) *(inferred)* |
| S107 too many parameters, max 7 | 1 | `clippy::too_many_arguments`, on by default; `too-many-arguments-threshold` default is 7 (https://doc.rust-lang.org/clippy/lint_configuration.html#too-many-arguments-threshold). Keep the default. |
| S9031 placeholder names | 1 | `clippy::disallowed_names`, on by default; default list `foo`, `baz`, `quux` (https://doc.rust-lang.org/clippy/lint_configuration.html#disallowed-names) |
| S3776 cognitive complexity, threshold 30 | 1 | **No exact equivalent.** `clippy::cognitive_complexity` (restriction, `cognitive-complexity-threshold` default 25) uses a different count, and Clippy's own docs say it should not be used as a measurement and point to `excessive_nesting` and `too_many_lines` instead (https://rust-lang.github.io/rust-clippy/stable/index.html#cognitive_complexity). Proxies: `too_many_lines` (`too-many-lines-threshold`, default 100), `excessive_nesting` (`excessive-nesting-threshold`, default 0 = off). |
| S7487, S7488, S7493 blocking calls in async code | 3 | No built-in lint. `clippy::disallowed_methods` with `std::thread::sleep`, `std::process::Command::{output,status,spawn}`, `std::fs::*`. Cruder than Sonar: it also fires in sync code and inside `spawn_blocking`, so those sites need `#[expect(clippy::disallowed_methods, reason = "...")]`. zed does exactly this for `std::process::Command` (https://github.com/zed-industries/zed/blob/main/clippy.toml). |
| S2629, S2737 anyhow context/conversion | 2 | No lint equivalent (see table for partial std analogues). |
| Regex (S5850, S5868, S5869, S6035, S6326), date/time (S5917, S6882), serde (S9334, S9335, S9347, S9348, S9349), tracing fields (S6677) | 13 | No lint equivalent. Clippy's regex lints are `invalid_regex`, `trivial_regex`, `regex_creation_in_loops` only. |
| Vulnerabilities (S2092, S2115, S2612, S3329, S4347, S4790, S5659, S9164 to S9167) | 11 | No lint equivalent. Partial fences via `disallowed-methods`/`disallowed-types` for S4790 and S5659; S9164 to S9167 only apply if the workspace has `build.rs` scripts. |

### 3.2 CodeQL queries

| CodeQL query | Lint-time equivalent |
|---|---|
| `rust/sql-injection` | **No lint equivalent** (taint). Cheap fence: sqlx 0.9 made every `query*()` function take `impl SqlSafeStr`, so a non-literal SQL string must be wrapped in `sqlx::AssertSqlSafe` (https://github.com/launchbadge/sqlx/blob/main/CHANGELOG.md , 0.9.0 entry). Putting `sqlx::AssertSqlSafe` in `disallowed-types` makes every dynamic SQL string a reviewed `#[expect]`. Also `disallowed-methods` for `sqlx::raw_sql`. Nothing comparable was checked for the ClickHouse client *(unverified)*. |
| `rust/disabled-certificate-check` | `disallowed-methods`: `reqwest::ClientBuilder::danger_accept_invalid_certs`, `reqwest::ClientBuilder::danger_accept_invalid_hostnames` (and the `native_tls`/`rustls` equivalents if used). Method paths *(unverified against current reqwest)*. |
| `rust/weak-cryptographic-algorithm`, `rust/weak-sensitive-data-hashing` | No lint equivalent. Fence: `disallowed-types` for `md5::Md5`, `sha1::Sha1` etc., or ban the crates in `cargo-deny`. |
| `rust/command-line-injection` | No lint equivalent. If the service never shells out: `disallowed-methods` on `std::process::Command::new` and `tokio::process::Command::new` removes the sink (also covers Sonar S7487). |
| `rust/access-invalid-pointer`, `rust/access-after-lifetime-ended` | Covered by the settled `unsafe_code = "forbid"`: dereferencing a raw pointer requires `unsafe`. |
| `rust/ctor-initialization` | Only relevant with the `ctor` crate; ban it in `cargo-deny`. |
| `rust/unused-variable`, `rust/unused-value`, `rust/dead-code` | rustc `unused_variables`, `unused_assignments`, `unreachable_code`, all in the warn-by-default `unused` group (https://doc.rust-lang.org/rustc/lints/groups.html). Covered by `-D warnings`. |
| `rust/path-injection`, `rust/request-forgery`, `rust/xss`, `rust/regex-injection`, `rust/log-injection`, `rust/unsafe-deserialization`, `rust/uncontrolled-allocation-size` | **No lint equivalent** (taint tracking from request sources to sinks). |
| `rust/cleartext-logging`, `rust/cleartext-storage-database`, `rust/cleartext-transmission` | **No lint equivalent** (sensitive-data taint). |
| `rust/non-https-url`, `rust/hard-coded-cryptographic-value`, `rust/insecure-cookie` | **No lint equivalent** (value flow of literals/flags). Secret scanning covers part of hard-coded values. |

## 4. Lints cherry-picked by well-known projects

### 4.1 What each project enables

All from the workspace `Cargo.toml` `[workspace.lints]` table unless noted.

| Project | Approach | Notable picks | Source |
|---|---|---|---|
| ruff | `pedantic = warn` with about 20 allows; rustc `unsafe_code`, `unreachable_pub` | restriction: `print_stdout`, `print_stderr`, `dbg_macro`, `exit`, `get_unwrap`, `rc_buffer`, `rc_mutex`, `rest_pat_in_fully_bound_structs`, `empty_drop`, `empty_structs_with_brackets`, `iter_over_hash_type`; nursery: `redundant_clone`, `debug_assert_with_mut_call`, `unused_peekable`. Allows `too_many_lines`, `missing_errors_doc`, `missing_panics_doc`, `module_name_repetitions`, `must_use_candidate`, `similar_names`, `match_same_arms`, `needless_continue`. `disallowed-methods` in `clippy.toml`. | https://github.com/astral-sh/ruff/blob/main/Cargo.toml |
| uv | Same shape as ruff | Adds `use_self`; allows `too_many_arguments`, `struct_excessive_bools`. `disallowed-types`/`disallowed-methods` in `clippy.toml` (for example bans `std::fs::File`, `tokio::fs::File`). | https://github.com/astral-sh/uv/blob/main/Cargo.toml , https://github.com/astral-sh/uv/blob/main/clippy.toml |
| zed | Default groups, `style = allow`; a few denies | `dbg_macro`, `todo`, `declare_interior_mutable_const`, `redundant_clone`, `disallowed_methods` all `deny`. Allows `too_many_arguments`, `type_complexity`, `large_enum_variant`. `clippy.toml` bans blocking `std::process::Command::{spawn,output,status}`. | https://github.com/zed-industries/zed/blob/main/Cargo.toml , https://github.com/zed-industries/zed/blob/main/clippy.toml |
| deno | No lint table; flags passed in `tools/lint.js` | `-D warnings` plus `--deny` for `clippy::unused_async`, `clippy::print_stderr`, `clippy::print_stdout`, `clippy::large_futures`, `clippy::allow_attributes_without_reason` | https://github.com/denoland/deno/blob/main/tools/lint.js |
| rust-analyzer | Default groups (`correctness`, `perf` at deny), `restriction = allow` | rustc: `elided_lifetimes_in_paths`, `explicit_outlives_requirements`, `unsafe_op_in_unsafe_fn`, `unused_extern_crates`, `unused_lifetimes`, `unreachable_pub`. Clippy: `dbg_macro`, `todo`, `print_stdout`, `print_stderr`, `rc_buffer`, `str_to_string`. Allows `too_many_arguments`, `type_complexity`, and several lints "with false positives" (`useless_asref`, `assigning_clones`, `unnecessary_map_or`). | https://github.com/rust-lang/rust-analyzer/blob/master/Cargo.toml |
| vector | `pedantic = warn` | `string_slice`, `await_holding_lock`, `let_underscore_must_use`, `unused_async`, `redundant_clone`, `undocumented_unsafe_blocks`, `uninlined_format_args`, `borrow_as_ptr`, `checked_conversions`, `ptr_as_ptr`, `ref_as_ptr`, `rc_buffer`, `todo`. `clippy.toml`: `allow-unwrap-in-tests = true`, `large-error-threshold = 256`, `await-holding-invalid-types = [tracing::span::Entered]`, `disallowed-methods` including `std::io::Write::write`. | https://github.com/vectordotdev/vector/blob/master/Cargo.toml , https://github.com/vectordotdev/vector/blob/master/clippy.toml |
| omicron (Oxide) | Default groups, `style = allow`, then re-enable chosen style lints | All `disallowed_*` lints at warn, `declare_interior_mutable_const`, `cast_lossless` ("we'd like to warn on lossy casts in the future"), `literal_string_with_formatting_args`, `iter_*`, `len_zero`, `redundant_field_names`. `clippy.toml` bans `#[tokio::main]`, `once_cell`, non-retrying DB transactions. | https://github.com/oxidecomputer/omicron/blob/main/Cargo.toml , https://github.com/oxidecomputer/omicron/blob/main/clippy.toml |
| tokio-console | No lint table in the workspace `Cargo.toml`, and no crate-level lint attributes in the three crate roots checked | none | https://github.com/tokio-rs/console/blob/main/Cargo.toml |
| axum (added: same stack as this workspace) | Cherry-pick list, no whole groups | rustc: `unsafe_code = forbid`, `rust_2018_idioms`, `missing_debug_implementations`, `missing_docs`, `unreachable_pub`. Clippy: `await_holding_lock`, `dbg_macro`, `exit`, `mem_forget`, `implicit_clone`, `str_to_string`, `manual_let_else`, `match_wildcard_for_single_variants`, `needless_pass_by_value`, `needless_pass_by_ref_mut`, `redundant_clone`, `uninlined_format_args`, `use_self`, `unused_self`, `if_let_mutex`, `todo`, `verbose_file_reads`, `fn_params_excessive_bools`, `option_option`, `enum_glob_use`, and others. | https://github.com/tokio-rs/axum/blob/main/Cargo.toml |
| sqlx (added: same stack) | Minimal | `cast_possible_truncation`, `cast_possible_wrap`, `cast_sign_loss` all `deny` (links issue 3440), `disallowed_methods = deny` (bans `Ord::min`/`Ord::max` method form). | https://github.com/launchbadge/sqlx/blob/main/Cargo.toml , https://github.com/launchbadge/sqlx/blob/main/clippy.toml |
| Microsoft Pragmatic Rust Guidelines, M-STATIC-VERIFICATION | All of `cargo`, `complexity`, `correctness`, `pedantic`, `perf`, `style`, `suspicious` at warn; nursery optional | rustc: `ambiguous_negative_literals`, `missing_debug_implementations`, `redundant_imports`, `redundant_lifetimes`, `trivial_numeric_casts`, `unused_lifetimes`. Clippy extras: `allow_attributes_without_reason`, `as_pointer_underscore`, `assertions_on_result_states`, `clone_on_ref_ptr`, `deref_by_slicing`, `disallowed_script_idents`, `empty_drop`, `empty_enum_variants_with_brackets`, `empty_structs_with_brackets`, `fn_to_numeric_cast_any`, `if_then_some_else_none`, `map_err_ignore`, `redundant_type_annotations`, `renamed_function_params`, `semicolon_outside_block`, `undocumented_unsafe_blocks`, `unnecessary_safety_comment`, `unnecessary_safety_doc`, `unneeded_field_pattern`, `unused_result_ok`, `too_long_first_doc_paragraph`. Allows `literal_string_with_formatting_args` ("may cause issues with structured logging"). Also names rustfmt, cargo-audit, cargo-hack, cargo-udeps, miri. | https://github.com/microsoft/rust-guidelines/blob/main/src/guidelines/universal/M-STATIC-VERIFICATION.md |

### 4.2 The lints asked about

Group and applicability are from the Clippy stable index (https://rust-lang.github.io/rust-clippy/stable/index.html#LINT_NAME); "who uses it" is from the files in 4.1.

| Lint | Group | Used by | Assessment |
|---|---|---|---|
| `as_conversions` | restriction | none of the surveyed projects | Flags every `as`. Clippy's own docs point to the specific cast lints instead. Not recommended. |
| `cast_possible_truncation`, `cast_sign_loss`, `cast_possible_wrap` | pedantic | sqlx (deny); on via `pedantic` in ruff, uv, vector, MS guidelines | Real bug class for a service converting between `i64` (Postgres), `u64` (ClickHouse), and `usize`. Medium noise on first adoption; suggestions are not always machine-applicable. |
| `cast_lossless` | pedantic, machine-applicable | omicron | Low noise, auto-fixable (`as` to `From`). |
| `clone_on_ref_ptr` | restriction | MS guidelines | Style consistency (`Arc::clone(&x)`). Low noise. |
| `semicolon_if_nothing_returned` | pedantic, machine-applicable | on via `pedantic` in ruff, uv, vector | Pure style, auto-fix. Low noise. |
| `uninlined_format_args` | pedantic, machine-applicable | vector, axum | Was moved to `style` in 1.88 and back to `pedantic` in 1.89/1.90 (https://github.com/rust-lang/rust-clippy/pull/15287). Auto-fix. Low noise. |
| `redundant_clone` | nursery | ruff, zed (deny), vector, axum | Moved to nursery in Rust 1.72 (https://github.com/rust-lang/rust-clippy/pull/10873). Documented known problem is false negatives. Widely used despite nursery status. Low to medium. |
| `needless_pass_by_value` | pedantic | axum | Clippy lists a known problem (sometimes by-value is the right API). Fires on axum handler extractor arguments that are taken by value by design *(unverified, from experience)*. Not recommended for an axum service. |
| `large_futures` | pedantic | deno (deny) | `future-size-threshold` default 16384 bytes. Catches oversized futures that blow stacks. Low noise. |
| `future_not_send` | nursery | none | axum and `tokio::spawn` already require `Send` at compile time, so the compiler reports the real cases. Not recommended. |
| `wildcard_enum_match_arm` | restriction | none | Flags every `_` arm on an enum, including foreign enums; suggestions "may be incorrect" per Clippy docs. Not recommended. |
| `match_wildcard_for_single_variants` | pedantic | axum | The narrow, useful version: `_` standing for exactly one variant. Low noise. |
| `str_to_string` | restriction, machine-applicable | rust-analyzer, axum | Picks one spelling for `&str` to `String`. Good for cross-agent consistency. Low noise, auto-fix. |
| `implicit_clone` | pedantic, machine-applicable | axum | Since Rust 1.91 also covers what `string_to_string` did (changelog). Low noise. |
| `manual_let_else` | pedantic | axum | Low noise. |
| `undocumented_unsafe_blocks` | restriction | vector, MS guidelines | Moot here: `unsafe_code = "forbid"`. |
| `exit` | restriction | ruff, uv, axum | Low noise; allowed in `main`. |
| `mem_forget` | restriction | axum | Mirrors Sonar S9168. Low noise. |
| `float_cmp` | pedantic | on via `pedantic` only | Rarely relevant in this service; noisy in tests with exact expected values. Not recommended. |
| `shadow_unrelated` | restriction | none | Shadowing is idiomatic Rust; high noise. Not recommended. |
| `same_name_method` | restriction | none | Niche. Not recommended. |
| `tests_outside_test_module` | restriction | none | Flags `#[test]` outside `#[cfg(test)]`; integration tests under `tests/` are a likely false-positive source *(unverified)*. Not recommended. |
| `unreachable_pub` (rustc) | allow by default | ruff, uv, rust-analyzer, axum | Strong consistency lint for a workspace of internal crates. Low noise, has a fix. https://doc.rust-lang.org/rustc/lints/listing/allowed-by-default.html#unreachable-pub |
| `unused_crate_dependencies` (rustc) | allow by default | none | Known to misfire for dev-dependencies and crates with several targets *(unverified here)*; zed and MS guidelines use external tools instead (cargo-shear, cargo-udeps). Not recommended as a lint. |
| `missing_debug_implementations` (rustc) | allow by default | axum, MS guidelines | Low noise; only public types. |
| `trivial_casts` (rustc) | allow by default | none | MS guidelines pick `trivial_numeric_casts` instead. |
| `unused_qualifications` (rustc) | allow by default | none | Style, has a fix. Low noise. |
| `rust_2018_idioms` (rustc group) | allow by default | axum (whole group); rust-analyzer picks `elided_lifetimes_in_paths`, `explicit_outlives_requirements`, `unused_extern_crates` | Group contents: `bare-trait-objects`, `elided-lifetimes-in-paths`, `ellipsis-inclusive-range-patterns`, `explicit-outlives-requirements`, `unused-extern-crates` (https://doc.rust-lang.org/rustc/lints/groups.html). Low noise. |

Async- and tokio-specific lints:

| Lint | Group | Used by | Note |
|---|---|---|---|
| `await_holding_lock` | suspicious (on by default) | vector, axum (explicit) | Already settled as ON. |
| `await_holding_refcell_ref` | suspicious (on by default) | - | Nothing to add. |
| `await_holding_invalid_type` | suspicious (on by default, empty list) | vector configures `tracing::span::Entered` | Does nothing until `await-holding-invalid-types` is set in `clippy.toml`. |
| `let_underscore_future` | suspicious (on by default) | zed allows it | Catches a dropped, never-polled future. |
| `async_yields_async` | correctness (on by default) | - | Sonar S7413. |
| `if_let_mutex` | correctness (on by default) | axum (explicit) | Nothing to add. |
| `unused_async` | pedantic | deno (deny), vector | Fires on `async fn` with no `.await`; axum handlers with no await are a likely source of noise *(unverified)*. |
| `large_futures` | pedantic | deno (deny) | See above. |
| `future_not_send`, `significant_drop_tightening`, `significant_drop_in_scrutinee`, `needless_pass_by_ref_mut` | nursery | axum uses `needless_pass_by_ref_mut` | Nursery; not recommended as a gate. |
| `disallowed_methods` / `disallowed_types` / `disallowed_macros` | style (on by default, empty lists) | ruff, uv, zed, vector, omicron, sqlx | The main tool for async hygiene: zed bans blocking `std::process::Command` calls, omicron bans `#[tokio::main]`, vector bans `std::io::Write::write`. |

Clippy has no built-in lint for blocking calls inside async code; Sonar's S7487/S7488/S7493 are native rules for exactly that gap.

## 5. Recommended additions to the lint set

Baseline assumption (state it explicitly in the workspace): Clippy's default groups stay on and CI runs `cargo clippy --workspace --all-targets -- -D warnings`. That alone mirrors 116 Sonar rules and CodeQL's three code-quality queries. Do not copy the zed/omicron `style = "allow"` pattern.

Levels are written as `warn`, on the assumption that CI promotes warnings to errors.

| Lint or threshold | Level | What it catches | Sonar / CodeQL rule it mirrors | Noise risk |
|---|---|---|---|---|
| `clippy::all` kept on, `-D warnings` in CI | deny in CI | Everything in `correctness`, `suspicious`, `style`, `complexity`, `perf` | 116 Sonar rules (section 1.3); CodeQL `rust/unused-variable`, `rust/unused-value`, `rust/dead-code` via rustc `unused` | Low |
| `clippy::wildcard_imports` | warn | `use foo::*` | Sonar S2208 | Low (preludes and `use super::*` in tests are exempt by default) |
| `clippy::redundant_closure_for_method_calls` | warn | `.map(\|x\| x.foo())` instead of a method path | Sonar S1612 | Low, auto-fix |
| `clippy::overly_complex_bool_expr` | warn | Boolean expressions with redundant terminals | Sonar S2589 | Low |
| `clippy::redundant_else` | warn | `else` after a branch that returns | Sonar S8862 *(inferred)* | Low, auto-fix |
| `clippy::mem_forget` | warn | `mem::forget` on a `Drop` value | Sonar S9168 *(inferred)* | Low |
| `clippy::unused_rounding` | warn | `1.0_f64.ceil()` | Sonar S8864 *(inferred)* | Low (nursery, but trivial check) |
| `too-many-arguments-threshold = 7` (leave default; do not allow `too_many_arguments`) | warn | Functions with more than 7 parameters | Sonar S107 (max 7) | Low |
| `clippy::too_many_lines`, `too-many-lines-threshold = 100` | warn | Long functions | Proxy for Sonar S3776 (no length rule exists in Sonar for Rust) | Low to medium |
| `clippy::excessive_nesting`, `excessive-nesting-threshold = 5` | warn (lint is on; only the threshold is needed) | Deep nesting | Proxy for Sonar S3776 | Low to medium |
| `clippy::cognitive_complexity`, `cognitive-complexity-threshold = 25` (optional) | warn | Complex control flow | Approximates Sonar S3776 (threshold 30); counts differ, so passing Clippy does not guarantee passing Sonar | Medium |
| `disallowed-methods`: `std::thread::sleep`, `std::process::Command::{output,status,spawn}`, `std::fs::{read,read_to_string,write,copy,rename,remove_file,create_dir_all,read_dir,metadata}`, `std::fs::File::{open,create}` | warn (`clippy::disallowed_methods` is on by default) | Blocking calls on async workers | Sonar S7487, S7488, S7493 | Low to medium: also fires inside `spawn_blocking` and in sync startup code, which need `#[expect(..., reason)]` |
| `disallowed-methods`: `reqwest::ClientBuilder::danger_accept_invalid_certs`, `danger_accept_invalid_hostnames` | warn | Disabled TLS verification | CodeQL `rust/disabled-certificate-check` (CWE-295) | Low |
| `disallowed-types`: `sqlx::AssertSqlSafe`; `disallowed-methods`: `sqlx::raw_sql` | warn | Every non-literal SQL string becomes an explicit, reasoned `#[expect]` | Fence for CodeQL `rust/sql-injection` (CWE-89); not a detector | Low (requires sqlx 0.9 or later) |
| `await-holding-invalid-types = [tracing::span::Entered, tracing::span::EnteredSpan]` | warn (`clippy::await_holding_invalid_type` is on by default) | Span guard held across `.await` | none (async correctness; same family as settled `await_holding_lock`) | Low |
| `clippy::large_futures` | warn | Futures over 16 KiB | none (async correctness) | Low |
| `clippy::cast_possible_truncation`, `clippy::cast_sign_loss`, `clippy::cast_possible_wrap` | warn | Lossy `as` casts | none in Sonar/CodeQL; sqlx denies all three | Medium on first adoption, low after |
| `clippy::cast_lossless` | warn | `as` where `From` works | none | Low, auto-fix |
| `clippy::string_slice` | warn | `&s[a..b]` on `str` (panics off a char boundary) | none; completes the settled `indexing_slicing` | Low to medium |
| `clippy::redundant_clone` | warn | Clone of a value that is dropped right after | none | Low to medium (nursery) |
| `clippy::uninlined_format_args` | warn | `format!("{}", x)` instead of `format!("{x}")` | none (style consistency) | Low, auto-fix |
| `clippy::semicolon_if_nothing_returned` | warn | Missing `;` after a unit expression | none (style consistency) | Low, auto-fix |
| `clippy::str_to_string`, `clippy::implicit_clone` | warn | One spelling for `&str` to `String` and for cloning | none (style consistency; Sonar 1.x had S1858 for the related `string_to_string`) | Low, auto-fix |
| `clippy::manual_let_else` | warn | `match`/`if let` that should be `let ... else` | none (style consistency) | Low |
| `clippy::match_wildcard_for_single_variants` | warn | `_` arm that hides exactly one variant | none (bug prevention when enums grow) | Low |
| `clippy::clone_on_ref_ptr` | warn | `arc.clone()` instead of `Arc::clone(&arc)` | none (style consistency) | Low |
| `clippy::exit` | warn | `process::exit` outside `main` | none | Low |
| rustc `unreachable_pub` | warn | `pub` items not reachable from the crate root | none (consistency) | Low |
| rustc `rust_2018_idioms` (group, `priority = -1`) | warn | Elided lifetimes in paths, `extern crate`, bare trait objects | none | Low |
| rustc `missing_debug_implementations` | warn | Public types without `Debug` | none | Low |
| rustc `unused_qualifications`, `trivial_numeric_casts`, `unused_lifetimes`, `redundant_lifetimes`, `redundant_imports` | warn | Redundant paths, casts, lifetimes, imports | none (Sonar S9040 covers unused lifetimes through Clippy already) | Low |
| `allow-unwrap-in-tests`, `allow-panic-in-tests`, `allow-indexing-slicing-in-tests`, `allow-print-in-tests = true` in `clippy.toml` | config | Keeps the settled restriction lints out of test code | Matches Sonar S9031's "not raised in test code" stance; vector sets `allow-unwrap-in-tests` | Reduces noise |

Considered and left out: `as_conversions`, `needless_pass_by_value`, `unused_async`, `future_not_send`, `significant_drop_tightening`, `wildcard_enum_match_arm`, `float_cmp`, `shadow_unrelated`, `same_name_method`, `tests_outside_test_module`, rustc `unused_crate_dependencies`, rustc `trivial_casts`, `undocumented_unsafe_blocks` (moot under `forbid(unsafe_code)`). Reasons are in section 4.2.

## 6. Sonar and CodeQL checks no lint can mirror

CodeQL (default suite unless noted):

- `rust/sql-injection` (CWE-89). Fence only, via `sqlx::AssertSqlSafe` in `disallowed-types`.
- `rust/path-injection` (CWE-22/23/36/73/99)
- `rust/request-forgery` (CWE-918)
- `rust/command-line-injection` (CWE-78/88). Fence only, by banning `Command::new`.
- `rust/xss` (CWE-79/116)
- `rust/regex-injection` (CWE-20/74)
- `rust/unsafe-deserialization` (CWE-502; repo `main`, not yet in the docs table)
- `rust/uncontrolled-allocation-size` (CWE-770/789)
- `rust/cleartext-logging` (CWE-312/359/532)
- `rust/cleartext-storage-database` (CWE-312)
- `rust/cleartext-transmission` (CWE-319)
- `rust/non-https-url` (CWE-319/345)
- `rust/hard-coded-cryptographic-value` (CWE-259/321/798/1204)
- `rust/insecure-cookie` (CWE-319/614)
- `rust/weak-cryptographic-algorithm` (CWE-327) and `rust/weak-sensitive-data-hashing` (CWE-327/328/916). Fence only, by banning crates or types.
- `rust/log-injection` (CWE-117; security-extended only)

SonarQube Cloud:

- S3776 Cognitive Complexity, exact score (Clippy's count differs)
- S2092 Cookies should have the "secure" flag
- S2115 A secure password should be used when connecting to a database
- S2612 File permissions should not be world-accessible
- S3329 CBC IVs should be unpredictable
- S4347 Secure RNGs should not output predictable values
- S4790 Weak hashing algorithms
- S5659 JWT should be signed and verified
- S9164, S9165, S9166, S9167 Build-script network and credential access
- S5850, S5868, S5869, S6035, S6326 Regex content rules
- S5917, S6882 Date/time format and constructor ranges
- S6677 Structured logging field names should be unique
- S9334, S9335, S9347, S9348, S9349 serde attribute and enum-shape rules
- S2629 anyhow `.context(expensive)` and S2737 redundant `.map_err(X::from)?`
- S7487, S7488, S7493 only approximately (ban lists cannot see the async context or the `spawn_blocking` exemption)
- Platform metrics that are not rules: duplicated-code density, coverage on new code, cyclomatic complexity.

## 7. Could not verify

- **Today's SonarQube Cloud "Sonar way" profile for Rust.** The quality-profile API needs organization membership. Only the 1.x profile (78 of 85 rules) was read from source.
- **Clippy lint behind each of the 2026 `clippy`-tagged Sonar rules.** The API returns the `clippy` tag but descriptions are not public without login; mappings marked *(inferred)* come from titles. S9031 (`disallowed_names`) and S8930 (`multi_assignments`) were confirmed from rule text.
- **Whether the Cloud analyzer runs Clippy itself or reimplements those rules.** Docs describe Clippy only as an optional report import; the 1.x source runs `cargo clippy` itself. If it reimplements them, a `clippy.toml` threshold will not change Sonar's behaviour.
- **rules.sonarsource.com/rust** now redirects to a marketing page; the rule list was taken from the SonarQube Cloud web API instead.
- **Why Cloud's S3776 default is 30** while the 1.x analyzer (and Sonar's usual default) is 15. The value 30 is what the API returns today.
- **SonarQube Cloud quality-gate conditions** (duplication and coverage thresholds) were not looked up.
- **False-positive claims not checked against the issue trackers today:** `needless_pass_by_value` and `unused_async` on axum handlers; `tests_outside_test_module` on integration tests; rustc `unused_crate_dependencies` on dev-dependencies and multi-target crates. The reason `redundant_clone` moved to nursery (PR 10873) was not read, only the move itself.
- **Exact `disallowed-methods` paths** for reqwest (`danger_accept_invalid_certs`), jsonwebtoken, and the ClickHouse client were not checked against current crate versions. `sqlx::AssertSqlSafe` and `SqlSafeStr` were confirmed in sqlx `main` and the 0.9.0 changelog.
- **tokio-console:** only the workspace `Cargo.toml` and three crate roots were checked; no lint configuration found.
- **CodeQL `rust/unsafe-deserialization`:** present on `main`, absent from the GitHub docs table, so its release status is unknown.
