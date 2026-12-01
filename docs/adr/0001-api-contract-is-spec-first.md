# The API contract is written by hand first, and three checks stand in for a generator

`openapi.yaml` and the MCP tool list are hand-maintained files and the source of truth for what Signals exposes. A change to the API surface lands in the spec first, where a person can review it without reading Rust, and the code follows. Hub and Formbricks work the same way, and it is the "API First" practice of the Zalando API guidelines.

Rust has no mature generator from an OpenAPI file to a server, so nothing ties the handlers to the spec by construction. Three checks in the required gate do it instead:

- Schemathesis runs against a freshly started instance and fails when a response does not match the spec.
- A route test fails when the server has a route the spec lacks, or the spec has an operation with no handler.
- The instance serves the committed spec, compiled into the binary, so the published contract never lags the running version.

For MCP, a test fails when the running server's tool list differs from the committed file, and a parity test fails when an operation has neither a tool nor an entry on an explicit "HTTP only" list.

## Considered options

Code-first (routes and types generate the spec, a committed copy is diff-checked) lets the compiler tie routes to the document. We rejected it because the spec would then be shaped by Rust types and reviewed after the fact, and the API is the part of an agent-built codebase a human should still design.

## Consequences

- Whether request and response types are generated from the spec's schemas or written by hand is left to the build. The checks hold either way.
- An agent that changes a handler's shape without the spec fails the gate, and the fix is to change the spec first.
