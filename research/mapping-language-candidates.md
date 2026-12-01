# Mapping language candidates and how to evaluate them

Research for ENG-7634. Written 2026-12-01. Crate versions, dates and download counts were read from the crates.io API on that day.

Conventions used here:

- **Evidence** is a statement followed by the URL of the source that owns it.
- **Inference** marks my own reasoning. Everything in sections 5 and 7 is inference unless it carries a URL.
- **Not verified** marks something I could not check. Nothing was compiled or run for this note: compiler and runtime error output was read from documentation, not produced locally.

## 1. Short answer

- Three candidates are worth putting in the eval (inference): **VRL** (`vrl` crate), **jq via `jaq`**, and **JavaScript in an embedded sandbox** (QuickJS through `rquickjs`, or the same engine inside wasmtime) as the general-language control arm.
- **JSONata** is the reserve. It has the best production precedent for "AI writes the mapping from samples" (AWS B2B Data Interchange), but its only complete Rust engine was first published in February 2026.
- Drop CEL, Bloblang, JMESPath, Rhai and Starlark. Reasons are in section 7.
- No candidate gives all four safety properties (no I/O, termination, bounded time, bounded memory) out of the box. VRL gives no I/O (with the right feature flags) and near-termination by language design, but no time or memory limit. jaq gives no I/O and explicitly no resource limits. A wasmtime sandbox gives all four for any language. So the safety question and the "which language do agents write best" question can be separated: every shortlisted language can run inside wasmtime if its native guarantees fall short (inference; VRL's README documents a `wasm32-unknown-unknown` build, see 2.1).
- Published evidence already points at what the eval will find: on jqBench, jq trails Python, giving the model documentation does not help, and automatic feedback from running the program matters most (section 4). That is why the eval needs a general-language arm and a retry-with-error-message score.

## 2. Candidates

### 2.1 Vector Remap Language (`vrl`)

| Property | Finding |
|---|---|
| Version, maintenance | 0.40.0, released 2026-11-30. 8.3M downloads. https://crates.io/crates/vrl . Maintained by Datadog's Community Open Source Engineering team. https://github.com/vectordotdev/vrl |
| Licence | MPL-2.0. https://crates.io/crates/vrl |
| Embedding | Native Rust library. Compile with `vrl::compiler::compile(src, &fns)`, run with `program.resolve(&mut ctx)` against a `TargetValue`. https://github.com/vectordotdev/vrl/blob/main/examples/simple.rs |
| No I/O | Not by default. The default feature set enables `enable_network_functions` (`http_request`, `dns_lookup`, `reverse_dns`), `enable_env_functions` (`get_env_var`) and `enable_system_functions` (`get_hostname`). The `stdlib-base` feature is the standard library without those groups. https://github.com/vectordotdev/vrl/blob/main/Cargo.toml . The host also passes the function list to the compiler, so it can remove any function. https://github.com/vectordotdev/vrl/blob/main/examples/simple.rs |
| Termination | "VRL does not support user-defined recursive functions or unbounded loops." Iteration is through `for_each`, `map_values`, `map_keys` over an existing collection. https://vector.dev/docs/reference/vrl/ . The docs word this as limiting "the ways programs can accidentally run indefinitely", not as a proof. Same URL. |
| Time and memory limits | None documented. The `remap` transform has no timeout or memory option. https://vector.dev/docs/reference/configuration/transforms/remap/ . The embedding example has no budget parameter. https://github.com/vectordotdev/vrl/blob/main/examples/simple.rs |
| Compile-time checks | "A VRL program won't compile unless all errors thrown by fallible functions are handled", and type mismatches are compile errors ("progressive type safety"). https://vector.dev/docs/reference/vrl/ . Design intent: "A VRL program must be infallible by default once the compiler generates a program." https://github.com/vectordotdev/vrl/blob/main/DESIGN.md |
| Error handling | Three forms: assign the error (`value, err = parse_json(.x)`), coalesce (`parse_json(.x) ?? {}`), or raise with `!` (`parse_json!(.x)`). https://vector.dev/docs/reference/vrl/errors/ |
| Several signals, or none | In Vector, assigning an array to `.` emits one event per element, and `unnest` exists for exactly this. `abort` drops the event (`drop_on_abort` defaults to true). https://vector.dev/docs/reference/configuration/transforms/remap/ , https://github.com/vectordotdev/vrl/blob/main/src/stdlib/unnest.rs . This fan-out is behaviour of Vector's transform, not of the `vrl` crate: an embedding host has to implement "result is an array, each element is a signal" itself (inference from the embedding example, which only returns a value). |
| Arrays | `for_each`, `map_values`, `map_keys`, `filter`. https://vector.dev/docs/reference/vrl/functions/ . `for_each` "currently does not support recursive iteration". https://github.com/vectordotdev/vrl/blob/main/src/stdlib/for_each.rs |
| Non-JSON input | About 200 standard-library functions, including `parse_xml`, `parse_csv`, `parse_key_value`, `parse_proto`, `parse_cef`. https://github.com/vectordotdev/vrl/blob/main/src/stdlib/mod.rs . Limit: `parse_csv` "parses a single CSV formatted row. Only the first row is parsed in case of multiline input value." https://github.com/vectordotdev/vrl/blob/main/src/stdlib/parse_csv.rs . A CSV file therefore needs a host pre-parse step. No fixed-width parser found (regex or slicing needed). |
| Timestamps | `parse_timestamp(value, format, timezone?)` with strptime specifiers and a TZ-database name. A host-level `TimeZone` is passed in the runtime context for timestamps without an offset. https://github.com/vectordotdev/vrl/blob/main/src/stdlib/parse_timestamp.rs , https://github.com/vectordotdev/vrl/blob/main/examples/simple.rs |
| Diagnostics | Numbered error codes (for example 103 "unhandled fallible assignment", 110 "invalid argument type", 105 "undefined function"), each documented with a "how to fix it" diff. https://vector.dev/docs/reference/vrl/errors/ . The compiler depends on `codespan-reporting`, which renders source spans. https://github.com/vectordotdev/vrl/blob/main/Cargo.toml . DESIGN.md: "Errors should contain explicit messages detailing what went wrong, and how the operator can solve the problem." https://github.com/vectordotdev/vrl/blob/main/DESIGN.md . Not verified: I did not produce a diagnostic locally. |
| Public code and docs | Small. No Stack Overflow tag was found for VRL, against 6,922 questions for `jq` (Stack Exchange API, 2026-12-01: https://api.stackexchange.com/2.3/tags/jq;jsonata;jmespath/info?site=stackoverflow ). The reference is one site, https://vector.dev/docs/reference/vrl/ , plus a browser playground, https://playground.vrl.dev/ |
| Determinism for replay | The standard library includes `now`, `uuid_v4`, `uuid_v7`, `random_*`. https://github.com/vectordotdev/vrl/blob/main/src/stdlib/mod.rs . A replayable mapping must not call them (inference); the host can leave them out of the function list. |
| WebAssembly | "VRL can be compiled with the `wasm32-unknown-unknown` target." https://github.com/vectordotdev/vrl |

Risks (inference): the design document says "safety and performance over ease of use" and that the fallibility system "is also the part that most often trips people up" (https://github.com/vectordotdev/vrl/blob/main/DESIGN.md). That is the part an agent must get right first time. The crate is pre-1.0 with frequent releases, so stored mappings need a pinned language version.

### 2.2 jq via `jaq` (reference: jq, gojq)

| Property | Finding |
|---|---|
| Version, maintenance | `jaq-core` 3.1.2 (2026-10-21), `jaq-std` 3.0.4, `jaq-json` 2.0.3, CLI `jaq` 3.2.0 (2026-11-19). `jaq-core` has 5.1M downloads. https://crates.io/crates/jaq-core , https://crates.io/crates/jaq . Funded by NLnet grants. https://github.com/01mf02/jaq |
| Licence | MIT. https://crates.io/crates/jaq-core |
| Embedding | `jaq-core` is "a library ... that can be used to compile and run jq programs inside of Rust programs", is safe in multi-threaded use and `#![forbid(unsafe_code)]`. https://github.com/01mf02/jaq , https://github.com/01mf02/jaq/blob/main/jaq-core/src/lib.rs |
| No I/O | "It does not allow input data and jq filters to initiate I/O operations (except for reading files by jq filters before filter execution)." https://github.com/01mf02/jaq . The host chooses the native function set: `base_funs()` excludes `now`, `env`, `debug`; the `std` group adds `env` and `now`. https://github.com/01mf02/jaq/blob/main/jaq-std/src/lib.rs |
| Termination, time, memory | None. "jaq does not take countermeasures against any kind of resource exhaustion. That means that jaq may take unlimited time, memory, or stack space", with `def f: 1+f; f` given as a stack-overflow example. https://github.com/01mf02/jaq . The jq language has recursion and `repeat`. https://gedenkt.at/jaq/manual/ |
| Compile-time checks | Parse and compile step (undefined names, arity). No static types: jq is dynamically typed. https://github.com/01mf02/jaq/blob/main/jaq-core/src/lib.rs |
| Error handling | Runtime errors, `try`/`catch`, `?`, and the alternative operator `//`. https://gedenkt.at/jaq/manual/ |
| Several signals, or none | Native. A filter yields a stream of zero or more outputs; the Rust API returns an iterator of results. `.items[] | {...}` yields one output per line item, `empty` yields none. https://github.com/01mf02/jaq/blob/main/jaq-core/src/lib.rs , https://gedenkt.at/jaq/manual/ |
| Non-JSON input | jaq adds "support for the data formats YAML, CBOR, TOML, and XML" and has `fromxml`, `fromcsv` (multi-row, quoted fields, embedded newlines), `fromyaml`, `fromcbor`, `fromtoml`. https://github.com/01mf02/jaq , https://gedenkt.at/jaq/manual/ . These are jaq extensions (crate `jaq-fmts` 0.1.1, https://crates.io/crates/jaq-fmts ), not standard jq. Inference: a model trained on jq will not know them unless told. |
| Timestamps | `strptime`, `mktime`, `strftime`, `fromdateiso8601`, `todateiso8601`, `gmtime`, `localtime`, behind the `time` feature, implemented with `jiff`. `localtime` and `strflocaltime` use the system time zone. https://github.com/01mf02/jaq/blob/main/jaq-std/src/lib.rs . No function taking a named IANA zone was found in that file; converting a zone-less local time from a named zone looks unsupported (not verified against the manual in full). |
| Security review | Two audits by Radically Open Security, fuzz targets, 500+ tests. https://github.com/01mf02/jaq |
| Public code and docs | Largest of the DSLs here: 6,922 Stack Overflow questions tagged `jq`. https://api.stackexchange.com/2.3/tags/jq;jsonata;jmespath/info?site=stackoverflow . Two research benchmarks exist for it (section 4). |
| Reference implementations | jq 1.8.2 is C, MIT-style licence; 1.8.2 fixed a heap buffer overflow (CVE-2026-32316). https://github.com/jqlang/jq/blob/master/NEWS.md , https://github.com/jqlang/jq/blob/master/COPYING . gojq 0.12.20 (2026-11-01) is Go, MIT; it disables `env` and `input` by default and says to use `RunWithContext` "when you want to limit the execution time" because a query "may emit infinite number of values". https://github.com/itchyny/gojq . Neither is a Rust embedding option: one is C with a memory-safety history, the other is Go. |

Compatibility note: jaq "aims to provide a more correct and predictable implementation of jq, while preserving compatibility with jq in most cases" (https://github.com/01mf02/jaq). Inference: the eval must run on jaq, not on jq, because the differences are exactly what a model will get wrong.

### 2.3 JSONata

| Property | Finding |
|---|---|
| Reference | `jsonata-js` 2.3.0, JavaScript, MIT. https://github.com/jsonata-js/jsonata/blob/master/package.json |
| Rust: `jsonata-rs` (Stedi) | 0.3.8 (2026-12-01), Apache-2.0, 229k downloads. https://crates.io/crates/jsonata-rs . Self-described "an (incomplete) implementation", "Alpha version", passes "almost 800" of 1,000+ reference tests; missing regular expressions, the parent operator, partial application and "many built-in functions". https://github.com/Stedi/jsonata-rs |
| Rust: `jsonata-core` | 2.3.0 (2026-11-28), MIT, first published 2026-02-22, 69k downloads. https://crates.io/crates/jsonata-core . Claims 1972/1972 reference tests. "Much of this project was built using Claude Code with significant human oversight." https://github.com/txjmb/jsonata-core . Has guardrails: `timeout`, `max_stack_depth`, `max_sequence_length`. https://github.com/txjmb/jsonata-core/blob/main/docs/api.md |
| Guarantees | The language is "a Turing complete, functional programming language" with recursion and tail-call optimisation that "can run indefinitely". https://docs.jsonata.org/programming . Limits come only from the engine. No I/O functions in the language, but `$now()`, `$millis()` and `$random()` are non-deterministic. https://docs.jsonata.org/date-time-functions |
| Types | Dynamic. `jsonata-rs` does not implement function signatures. https://github.com/Stedi/jsonata-rs |
| Several signals, or none | An expression returns one value; an array result or an empty result has to be read by the host as "many" or "none" (inference). Array mapping is native: `items.{"name": title}`. https://github.com/txjmb/jsonata-core |
| Non-JSON | None in the language. Pre-parse required. https://docs.jsonata.org/overview.html |
| Timestamps | `$toMillis(timestamp [, picture])`, `$fromMillis(number [, picture [, timezone]])`. Pictures use XPath `fn:format-dateTime` syntax; the zone argument is a "±HHMM" offset, not an IANA name. https://docs.jsonata.org/date-time-functions |
| Public code and docs | 252 Stack Overflow questions. https://api.stackexchange.com/2.3/tags/jq;jsonata;jmespath/info?site=stackoverflow |
| Production use | AWS Step Functions added JSONata transformations in November 2024. https://aws.amazon.com/about-aws/whats-new/2024/11/aws-step-functions-variables-jsonata-transformations . Stedi Mappings "is powered by ... JSONata". https://www.stedi.com/blog/complex-data-transformations-made-simple-with-mappings . AWS B2B Data Interchange generates JSONata (or XSLT) mappings with Claude models on Bedrock from an input sample and an output sample, and scores them by the share of matching output lines. https://docs.aws.amazon.com/b2bi/latest/userguide/generative-ai-assisted-mapping.html |

### 2.4 CEL (`cel`, formerly `cel-interpreter`)

- Crate `cel`, MIT, updated 2026-11-24, 7.2M downloads; `cel-interpreter` stopped at 0.10.0 in July 2025. https://crates.io/crates/cel , https://crates.io/crates/cel-interpreter . docs.rs shows 0.16.1. https://docs.rs/cel/latest/cel/
- "Non-Turing complete". Evaluation can be bounded: a `Deadline` or any interrupt handle, and `RuntimeOptions::with_max_iterations`, both checked in comprehensions; the iteration budget "is off by default". https://github.com/cel-rust/cel-rust
- The spec says macros "are the only avenue for exponential behavior" and advises limits. https://github.com/google/cel-spec/blob/master/doc/langdef.md
- It is one expression: `map`, `filter`, `all`, `exists` over lists, no statements. Same URL. A list result could carry several signals (inference).
- `timestamp(string)` is a type conversion from one format; accessors take an optional time zone. Same URL. No strptime-style parsing, no XML or CSV functions in the spec.
- The crate documentation lists parse, declaration and execution errors and does not describe a static type checker. https://docs.rs/cel/latest/cel/ . Not verified in source.
- Used for policy and validation predicates (the README examples are all boolean checks). https://github.com/cel-rust/cel-rust

### 2.5 Bloblang (Redpanda Connect)

- "A language designed for mapping data of a wide variety of forms." `root = deleted()` drops a message; `.catch()` and `.or()` handle failures; uncaught failures "cause the entire mapping to fail". https://docs.redpanda.com/redpanda-connect/guides/bloblang/about/
- Rich methods: `parse_csv` (whole document, RFC 4180), `parse_xml`, `parse_yaml`, `parse_msgpack`, `map_each`, `filter`, `ts_strptime`, `ts_parse`, `ts_tz` (IANA names). https://docs.redpanda.com/redpanda-connect/guides/bloblang/methods/
- One mapping yields one message. Fan-out is a separate `unarchive` processor (`json_array`, `csv`, `lines`, ...). https://docs.redpanda.com/redpanda-connect/components/processors/unarchive/
- Functions reach the environment, for example `hostname()`. https://docs.redpanda.com/redpanda-connect/guides/bloblang/about/
- Implementation is Go, MIT (`redpanda-data/benthos`) with Apache-2.0 connectors. https://github.com/redpanda-data/benthos/blob/main/LICENSE , https://github.com/redpanda-data/connect/blob/main/licenses/README.md
- No Rust implementation: no `bloblang` crate exists (https://crates.io/api/v1/crates/bloblang returns no crate) and a web search found only Go packages, for example https://pkg.go.dev/github.com/teyfix/bloblang
- Public code is tiny: 25 Stack Overflow questions tagged `benthos`, 2 tagged `bloblang`. https://api.stackexchange.com/2.3/tags/benthos;bloblang/info?site=stackoverflow

### 2.6 JMESPath

- Crate `jmespath` 0.5.0 (2026-01-19), MIT, 3.8M downloads. https://crates.io/crates/jmespath
- A query language: projections, multiselect lists and hashes, and a fixed function list (`abs`, `avg`, `contains`, `join`, `keys`, `length`, `map`, `max_by`, `merge`, `sort_by`, `to_number`, `to_string`, ...). No date, regex or parsing functions in the specification. https://jmespath.org/specification.html
- 544 Stack Overflow questions. https://api.stackexchange.com/2.3/tags/jq;jsonata;jmespath/info?site=stackoverflow
- A third-party crate adds "400+ functions" including dates. https://crates.io/crates/jmespath_extensions . Inference: at that point the language is no longer the JMESPath models know.

### 2.7 Rhai and Starlark (restricted scripting)

Rhai:

- 1.27.0 (2026-10-21), MIT OR Apache-2.0, 16M downloads. https://crates.io/crates/rhai
- A general scripting language with loops. Limits are opt-in: `Engine::set_max_operations` ("a script exceeding the maximum operations count terminates with an error"), plus the resource classes listed in the safety chapter (memory through growing strings, arrays and maps; stack depth; modules). https://rhai.rs/book/safety/max-operations.html , https://rhai.rs/book/safety/index.html
- An operation is "a very coarse-grained measurement" and one operation "can take an unspecified amount of time". https://rhai.rs/book/safety/max-operations.html
- "Don't Panic guarantee: any panic is a bug." https://rhai.rs/book/safety/index.html
- 2 Stack Overflow questions. https://api.stackexchange.com/2.3/tags/rhai;starlark/info?site=stackoverflow

Starlark (`starlark` crate, Meta):

- 0.14.3 (2026-11-21), Apache-2.0, 8M downloads. https://crates.io/crates/starlark
- Spec: "Execution is finite. The language does not allow recursion or unbounded loops", and "deterministic and hermetic". https://github.com/bazelbuild/starlark/blob/master/spec.md . The Rust implementation deviates: "we have plenty of extensions, e.g. type annotations, recursion, top-level `for`". https://github.com/facebook/starlark-rust
- Limits on the evaluator: `set_max_tick_count`, `set_max_callstack_size`, `set_max_heap_size` (checked periodically, best effort, documented as not a security guarantee), `set_check_cancelled`, and optional static type checking. https://docs.rs/starlark/latest/starlark/eval/struct.Evaluator.html
- "We do not aim for API stability between releases." https://github.com/facebook/starlark-rust
- Python-like syntax, 46 Stack Overflow questions. https://api.stackexchange.com/2.3/tags/rhai;starlark/info?site=stackoverflow

Neither has timestamp, XML or CSV functions built in; the host would write them (inference from the READMEs, which list none).

### 2.8 General language in a sandbox (wasmtime with fuel, or embedded QuickJS)

wasmtime:

- 51.0.0 (2026-11-20), Apache-2.0 WITH LLVM-exception, 48M downloads. https://crates.io/crates/wasmtime
- Fuel: "completely deterministic: the same program run with the same amount of fuel will always be interrupted at the same location", at higher overhead. Epoch interruption: about 10% slowdown, non-deterministic. https://docs.wasmtime.dev/examples-interrupting-wasm.html
- Memory: `StoreLimitsBuilder::memory_size` caps each linear memory; also table, instance and memory counts. https://docs.wasmtime.dev/api/wasmtime/struct.StoreLimitsBuilder.html
- No I/O unless the host links imports (WASI is a separate crate, https://crates.io/crates/wasmtime-wasi ).
- Guest options: JavaScript through Javy (QuickJS compiled to Wasm), `javy` 8.1.0. https://crates.io/crates/javy . Or VRL itself (2.1).

Embedded QuickJS without Wasm:

- `rquickjs` 0.15.0 (2026-11-27), MIT. https://crates.io/crates/rquickjs
- Svix moved webhook transformations from V8 (`deno_core`) to QuickJS-NG through `rquickjs` in December 2025: about 90% of the V8 time was isolate setup, and response time went from 11.0±7.0 ms to 1.0±0.7 ms. Memory is capped with `set_memory_limit`; time with `set_interrupt_handler`, which runs periodically so a run "can occasionally exceed the limit". https://www.svix.com/blog/improving-transformations/

Trade-offs (inference): strongest guarantees and the language models write best, but no compile-time error or type checking of the mapping, weakest "the compiler rejects unhandled errors" story, and JavaScript `Date` parsing is a known source of silent time-zone mistakes. Timestamp, XML and CSV helpers would be host-provided functions.

## 3. Who uses what for the same job

| Product | Language | Sandbox and limits | Stated reason | Source |
|---|---|---|---|---|
| Vector | VRL (own DSL) | In-process, no limits documented | Static transforms too rigid; Lua "about 60% slower than Vector's Rust-based static transforms", runtimes carry "severe security and safety risks"; syntax "originally inspired by jq" | https://vector.dev/blog/vector-remap-language/ |
| Datadog Observability Pipelines | VRL in the Custom Processor | Managed | "Use this processor with Vector Remap Language (VRL) to modify and enrich your logs or metrics" | https://docs.datadoghq.com/observability_pipelines/processors/custom_processor/ |
| Redpanda Connect | Bloblang (own DSL) | In-process Go | Mapping language built into the pipeline tool | https://docs.redpanda.com/redpanda-connect/guides/bloblang/about/ |
| Redpanda data transforms | Go, Rust, JavaScript in WebAssembly | In-broker Wasm; per-function memory limit; "no external access to disk or network resources" | CPU time allocated so code cannot block the broker | https://docs.redpanda.com/current/develop/data-transforms/how-transforms-work/ |
| Segment Functions | JavaScript on Node.js 22 | Based on AWS Lambda; 5 s limit; 512 KiB webhook payload; network allowed | General-purpose functions | https://www.twilio.com/docs/segment/connections/functions/source-functions |
| RudderStack Transformations | JavaScript, Python 3.11 | "Isolated environment"; outbound HTTP on ports 80 and 443 allowed | Filter, enrich, sample events | https://www.rudderstack.com/docs/transformations/overview/ , https://www.rudderstack.com/docs/transformations/faq/ |
| Hookdeck | JavaScript | V8 isolate; 1 s, 128 MB, 5 MB code; "cannot perform any IO" | One request in, one request out | https://hookdeck.com/docs/transformations |
| Svix | JavaScript | QuickJS-NG via `rquickjs` in Rust; memory limit and interrupt handler | V8 start-up cost dominated short scripts | https://www.svix.com/blog/improving-transformations/ |
| Snowplow | JavaScript enrichment | Nashorn on the JVM; self-hosted code "has access to the Java standard library, and therefore to the filesystem"; `event.drop()` | Custom logic beyond configured enrichments | https://docs.snowplow.io/docs/pipeline/enrichments/available-enrichments/custom-javascript-enrichment/ |
| PostHog | Hog (own language) | HogVM, a stack-based bytecode VM in TypeScript and Python | Custom JavaScript "was too risky" to release on Cloud (untrusted code, leaky execution, runtime limits) | https://posthog.com/docs/hog |
| AWS Step Functions | JSONata | Managed | More functions than JSONPath and intrinsics | https://aws.amazon.com/about-aws/whats-new/2024/11/aws-step-functions-variables-jsonata-transformations |
| AWS B2B Data Interchange | JSONata or XSLT, generated by Claude on Bedrock from samples | Managed | Faster EDI mapping; accuracy score from output diff | https://docs.aws.amazon.com/b2bi/latest/userguide/generative-ai-assisted-mapping.html |

Pattern (inference): products whose mappings are written by customers' developers chose JavaScript and paid for isolation. Products that run the mapping inside their own hot path (Vector, Redpanda Connect, PostHog) built a restricted DSL. Signals is in the second group for safety and in neither group for authorship, since agents write the mappings. The one product where a model writes the mapping from samples chose JSONata.

## 4. What is already known about models writing these languages

- **jqBench** (ICLR 2026, Verbruggen, Parnin, Le, Gulwani): 1,496 Stack Overflow tasks and 859 Spider-derived tasks for JSON querying and transformation. Reported findings: "access to documentation surprisingly does not help", jq "lags behind Python", and automatic feedback is "crucial". Best result with implicit feedback: Opus 4.1 at 76% and 81%. The benchmark can score other JSON transformation languages. https://mlanthology.org/iclr/2026/verbruggen2026iclr-jqbench/ . I read the abstract page only; the PDF was blocked.
- **DSL-Bench** (arXiv 2611.05168, November 2026): 18 DSLs including jq, 7 open-weight models. 76.99% of the variation in semantic pass rate is explained by the DSL and 7.86% by the model. Mean syntax pass rate 31.37%, mean semantic pass rate 11.64%. Retrieval plus refinement was the strongest improvement, +16.29 points. https://arxiv.org/abs/2611.05168
- **AWS B2B Data Interchange** ships model-written JSONata mappings scored by output match against a sample. https://docs.aws.amazon.com/b2bi/latest/userguide/generative-ai-assisted-mapping.html

Consequences for our eval (inference):

1. The language choice will move results more than the model choice, so more runs should go to languages than to models.
2. Syntax-valid is far from correct. Score produced signals, never "it compiled".
3. A long language reference may not help. Test reference size as a variable instead of assuming more is better.
4. Feedback from execution matters, so "success within N retries" is a first-class score, and error-message quality is measured by it.
5. No public benchmark covers VRL or multi-output event mapping. Ours is needed.

## 5. Eval design (inference throughout)

### 5.1 Harness

One Rust binary with one adapter per language behind the same interface, so every arm gets the same inputs and limits:

```rust
trait MappingEngine {
    fn compile(&self, src: &str) -> Result<Program, Diagnostics>;       // text shown to the agent on failure
    fn run(&self, p: &Program, raw: &[u8], content_type: &str)
        -> Result<Vec<Signal>, RuntimeError>;                           // empty vec = no signal
}
```

Fixed host contract for all arms:

- The mapping returns a list of signals. An empty list means "no signal".
- The host sets `id` (derived from raw payload id, mapping version and index) and `source`, so no arm needs UUIDs or clocks. This also keeps replays deterministic.
- `now`, random and UUID functions are removed from every arm.
- Same limits everywhere: 50 ms wall clock, 32 MB, at most 1,000 signals per payload, enforced outside the language (worker thread with deadline, or wasmtime).
- Input handling is run twice for XML and CSV tasks: (a) host pre-parses to a JSON value, (b) the language gets the raw string. Arm (b) is skipped where the language cannot do it.

### 5.2 Tasks

24 tasks, 4 per shape class, each with 3 sample payloads shown to the agent and 5 hidden payloads used for scoring. Hidden payloads include the edge cases the samples only hint at (missing optional field, empty array, bad timestamp).

| Tier | Shape class | Example | What it probes |
|---|---|---|---|
| 1 | One event per message | Stripe-style `charge.succeeded` webhook | Field paths, renaming, `actor`, `objects` |
| 1 | Array of events | Batch envelope `{events: [...]}` with mixed types | Iteration, routing on type, skipping unknown types |
| 2 | Nested line items to several signals | Order with 0 to N line items, one `order.item_shipped` each plus one `order.shipped` | Fan-out with parent context, zero items |
| 2 | Snapshot needing no event | Nightly row sync where nothing relevant changed; heartbeat message | Emitting none, on purpose |
| 3 | CDC before/after images | Debezium-style `{before, after, op}`; signal only when `status` changes to `picked_up` | Comparing images, deletes, null `before` |
| 3 | Bad timestamps | Epoch seconds vs milliseconds, `DD/MM/YYYY HH:mm` local time with a named zone, missing zone, unparseable value | `occurred_at` normalised to RFC 3339 UTC; reject rather than guess |
| 3 | XML or CSV input | SOAP-style order XML with attributes and repeated elements; CSV export with quoted commas | Non-JSON parsing, repeated-element arrays, type coercion |

(Seven classes; the bad-timestamp class is spread across the others as a variant, giving 24 tasks. Adjust to what the fixture set contains.)

Fixtures are expected under `/home/user/signals/research/fixtures/`. That directory did not exist when this was written. Assumed layout, to be reconciled with what the other workstream produces:

```
fixtures/<task-id>/
  task.md                 # one-paragraph instruction, signal types to emit
  samples/*.{json,xml,csv}        # shown to the agent
  samples/*.expected.json         # shown to the agent
  holdout/*.{json,xml,csv}        # never shown
  holdout/*.expected.json         # scoring truth
  meta.json               # tier, shape class, content type, source time zone
```

### 5.3 What the agent is given

The same prompt skeleton for every language:

1. The signal schema and the host contract from 5.1.
2. The task text and the 3 sample payloads with their expected signals.
3. A language reference in one of three sizes, as an experimental variable on a subset of tasks:
   - none (language name and version only),
   - a card of about 1,500 tokens (syntax, error handling, the 25 functions the tasks need, 3 worked examples, the known traps),
   - the full function reference (VRL: roughly 200 functions; jaq: the manual).
   The card is the default for the main grid. jqBench suggests documentation may not help; this checks it for VRL, where the model has far less prior knowledge.
4. One tool, `test_mapping(source)`, returning compile diagnostics or, per sample, the produced signals and a diff against expected. Hidden payload results are never returned.

### 5.4 Scoring

Per trial (one model, one language, one task, one run):

| Metric | Definition |
|---|---|
| First-attempt exact match (primary) | The first submitted mapping produces exactly the expected signals on all 5 hidden payloads. Comparison after canonicalising key order and number formatting; `id` excluded. |
| Success within 3 retries | Same check after at most 3 further attempts, where the agent sees only what `test_mapping` returns on the samples. |
| Compiles first time | First attempt passes `compile`. |
| Silent-wrong rate | Mapping runs without error on a hidden payload and produces wrong signals. This is the costly failure in production: bad data that replays must later fix. A wrong signal on the bad-timestamp tasks counts here. |
| Loud-fail rate | Mapping errors or aborts on a hidden payload. Preferable to silent-wrong. |
| Limit violations | Timeout, memory cap, or more than 1,000 signals. |
| Tokens and turns | Input and output tokens to first success. |

Decision rule to fix before running: prefer the language with the higher first-attempt exact match; if the difference is inside the confidence interval, prefer the lower silent-wrong rate; if that is also tied, prefer native guarantees (VRL over jq over sandboxed JavaScript).

### 5.5 Runs per cell

- Compare languages on the same tasks, so analyse paired differences and cluster errors by task, as in "Adding Error Bars to Evals". https://arxiv.org/abs/2411.00640
- Planning numbers for an unpaired two-proportion test, 80% power, two-sided 5% (my calculation):

| True pass rates | Trials needed per language |
|---|---|
| 60% vs 80% | 81 |
| 70% vs 85% | 120 |
| 75% vs 85% | 250 |
| 80% vs 90% | 199 |

- 24 tasks × 5 runs = 120 trials per language per model. That detects a 15-point gap and gives a 95% interval of about ±7 points at an 80% pass rate. Pairing by task tightens this.
- A 10-point gap needs about 10 runs per task (240 trials). Start with 5; add 5 more only if the first result is inside the interval.
- More tasks beat more runs per task: the between-task variance is what limits the conclusion (same paper).

### 5.6 Models

- Run the model tier the product will use to write mappings, plus one tier below it. If the cheap tier is good enough in one language and not in another, that is a cost argument for the language.
- Anthropic IDs and list prices per million tokens (cached table in the Claude API skill, dated 2026-11-03; check live prices before budgeting, https://platform.claude.com/docs/en/about-claude/models/overview ): `claude-opus-5-5` $4 in / $20 out, `claude-sonnet-5-5` $2 / $10, `claude-haiku-5-5` $0.10 / $0.50.
- Add one current model from each other provider the product intends to support. I did not verify other providers' model names; pin exact IDs when the eval is built.
- Use default sampling, fixed effort setting, and record the model ID in every result row.

Rough cost (my estimate): 3 languages × 120 trials = 360 trials per model. At about 25k input and 3k output tokens per trial including retries, that is 9M input and 1.1M output tokens: about $58 on Opus 5.5, $29 on Sonnet 5.5, under $2 on Haiku 5.5, before prompt caching. The reference-size experiment on 8 tasks adds about a third.

### 5.7 Keeping it runnable in CI

Two layers:

1. **Every pull request, no model calls.** Keep one hand-checked reference mapping per task per language in the repository. CI compiles and runs them against all fixtures through the same harness. This catches engine upgrades that change behaviour (a real risk with pre-1.0 `vrl` and with jaq's "compatible in most cases") and broken fixtures. It also proves every task is solvable in every arm, which the eval needs anyway.
2. **Nightly or on demand, with model calls.** Pinned model IDs, 1 run per task (72 trials per model), a hard token budget, results appended to a table. Alert on a drop of more than a fixed margin against the trailing mean. Run the full 5-run grid only when a language version, the reference card, or the model changes.

Store every transcript and every submitted mapping. Stored mappings can be re-scored without model calls when fixtures or the canonicaliser change.

## 6. Comparison in brief

| | Rust embedding | No I/O | Termination | Time and memory limit | Compile-time checks | Many or zero outputs | Non-JSON | Timestamps and zones | Public code |
|---|---|---|---|---|---|---|---|---|---|
| VRL | Native, MPL-2.0 | With `stdlib-base` or a filtered function list | By design, no proof claimed | None built in | Types and unhandled errors | Host convention (array) | XML, single-row CSV, many formats | strptime + IANA zone | Small |
| jq (jaq) | Native, MIT | Yes (choose functions) | No | None, stated | Syntax and names only | Native stream | XML, CSV, YAML (jaq only) | strptime; named zones unclear | Largest DSL |
| JSONata | `jsonata-core` (new) or `jsonata-rs` (incomplete) | Yes | No (Turing complete) | `jsonata-core` timeout and depth | None | Host convention | None | XPath pictures, offsets only | Medium |
| CEL | Native, MIT | Yes | Yes | Deadline and iteration budget | Parse; checker not documented | Awkward (one expression) | None | RFC 3339 conversion only | Medium, for predicates |
| Bloblang | None (Go) | No (`hostname()` etc.) | Not stated | Not stated | Parse | Needs second processor | Strong | Strong | Tiny |
| JMESPath | Native, MIT | Yes | Yes (no loops) | Not needed | Parse | Projections only | None | None | Medium |
| Rhai | Native | Yes by default | Opt-in operation cap | Opt-in caps | Parse | Any | Host functions | Host functions | Tiny |
| Starlark | Native, unstable API | Yes | Tick cap | Best-effort heap cap | Optional types | Any | Host functions | Host functions | Small |
| JS in QuickJS or wasmtime | `rquickjs` or `wasmtime` | Yes | Fuel or interrupt | Yes, hard | None | Any | Host functions | `Date` (error-prone) | Largest overall |

Sources for each cell are in section 2.

## 7. Recommendation (inference)

Put in the eval:

1. **VRL.** The only candidate whose compiler forces error handling, with built-in parsing for most input formats and time zones. Open questions the eval answers: whether agents can satisfy the fallibility checker first time with so little public code, and whether its diagnostics are good enough for a retry. Gaps to engineer around regardless: no time or memory limit, multi-row CSV, network functions on by default.
2. **jq on jaq.** Most public code of any transformation DSL, native zero-or-many output, audited Rust implementation. Open questions: silent-wrong rate without types, and how often the model writes jq that jaq treats differently. Gap: no resource limits at all, so it needs an outer sandbox.
3. **JavaScript in a sandbox** (QuickJS via `rquickjs`, optionally inside wasmtime). The control arm: it shows the ceiling when the language is not the obstacle, and it is what most comparable products run. If it wins by a wide margin, the cost of a DSL is measured rather than assumed.

Reserve: **JSONata**, added as a fourth arm only if the budget allows or if both DSLs score poorly. It has the closest production precedent, but depends on a Rust engine first published in February 2026, has no compile-time checks and weak time-zone support.

Drop:

- **CEL**: a single-expression predicate language. No statement form, no flexible timestamp parsing, no non-JSON input. Fan-out mappings would be contorted.
- **Bloblang**: no Rust implementation; embedding means a Go sidecar or a rewrite. One message in, one out without a second processor. Almost no public code.
- **JMESPath**: query only. No dates, parsing, or conditionals in the standard; the extended crate is a different language to a model.
- **Rhai**: general scripting with opt-in limits and almost no public code. It gives the downsides of a general language without the model familiarity of JavaScript.
- **Starlark**: best of the restricted scripting options (Python-like, tick limits), but no data-mapping functions, an explicitly unstable Rust API, and a best-effort heap limit. Sandboxed JavaScript covers the same ground with harder limits.
- **libjq and gojq**: reference only. C with recent memory-safety fixes, and Go.

## 8. Open questions and limits of this research

- Nothing was executed. Diagnostic quality for VRL and jaq is taken from documentation and dependency lists. The eval's retry score is the real measurement.
- VRL: whether a pathological program (nested iteration over a large payload, large string growth) can exhaust time or memory in practice was not tested. The docs give no bound.
- jaq: whether a named IANA zone can be applied to a zone-less timestamp was not confirmed from the full manual.
- `cel`: static type checking was not confirmed either way from source.
- MPL-2.0 for `vrl` is file-level copyleft. Whether that is acceptable for the Signals licence model needs a decision from whoever owns licensing.
- jqBench was read from its abstract page; OpenReview blocked the PDF and forum.
- Segment's main docs URL returned 403 to the fetch tool; the Twilio-hosted copy was read instead.
- GitHub stars and code-search counts were not available in this session (API access not enabled), so Stack Overflow tag counts and crates.io downloads stand in as the public-code proxy. Downloads measure embedding, not how much mapping code is public.
- Model names for providers other than Anthropic were not verified.
- The fixture layout in 5.2 is assumed.
