# What Hub and the Formbricks app already fix for Signals

Research for ENG-7637, 2026-12-01. Read-only against two local checkouts:

- Hub: `/home/user/hub` at `36615fc` (paths below prefixed `hub/`)
- App: `/home/user/formbricks` at `483d83a` (paths prefixed `app/`)

Every claim cites a file and line in those checkouts. Statements marked **Inference** are my reading, not
something a file states. No web sources were used.

## Summary

- A Hub tenant is not a registered thing. It is a free string (`tenant_id`, at most 255 characters) that
  appears on rows. The app fills it with the id of a `FeedbackDirectory` row (a cuid), which the UI calls a
  Feedback Dataset. So "same tenant as Hub" means "same string as `FeedbackDirectory.id`" when attached to
  the app, and "any string the caller picks" when standalone.
- Hub has one API key for the whole instance. It does not bind a key to a tenant. Signals' "API keys alone,
  per source" model has no counterpart in Hub to copy.
- In Hub a source is three fields on a record. In the app a `FeedbackSource` is a registered entity with
  mappings, status and `lastSyncAt`. The Signals "Source" is closest to the app's `FeedbackSource`, and
  collides with Hub's glossary term.
- The only person key on a feedback record is `user_id`. The app fills it with the contact's `userId`
  attribute, not the contact id. There is no contact id, email or conversation id on a record.
- Hub's webhooks are best effort: events can be dropped before they are queued, enrichment results emit no
  event, and purges emit none. A complete mirror needs the list API (`updated_since` plus a periodic full
  sweep), which Hub documents.

## 1. Tenant

### Hub

- Glossary: "**Tenant** — The isolation boundary for every tenant-owned resource, identified by `tenant_id`.
  Tenant-owned data is never read, enqueued, searched, embedded or deleted across tenants. The one exception
  is the documented GDPR erasure flow, which deletes one data subject's records in every tenant. _Avoid_:
  account, organization." (`hub/GLOSSARY.md:18`)
- Type and format: a string, required, 1 to 255 characters, no NULL bytes, no U+FFFD
  (`hub/internal/models/feedback_records.go:502`; column `VARCHAR(255)`,
  `hub/migrations/001_initial_schema.sql:81`, made `NOT NULL` in
  `hub/migrations/005_embeddings_indexes_and_feedback_tenant_required.sql:11`). Hub treats it as opaque.
  Docs examples use `org-123` (`hub/docs/src/content/docs/core-concepts/data-model.mdx:25`).
- No tenants table: "there is no tenants table" (`hub/migrations/012_tenant_settings.sql:3`). A tenant
  exists as soon as a row carries its id. `tenant_settings` is keyed by the same string
  (`hub/migrations/012_tenant_settings.sql:8`). There is no create-tenant endpoint
  (route list: `hub/cmd/api/app.go:580-613`).
- Request binding: the caller passes `tenant_id` in the query (list, count, similar), in the body (create,
  search, webhook create) or in the path (`/v1/tenants/{tenant_id}/...`). Get, patch and delete of one
  record take a bare record id (`hub/cmd/api/app.go:585-613`). Auth does not bind a tenant: one instance
  key, compared in constant time (`hub/internal/api/middleware/auth.go:15-58`,
  `hub/cmd/api/app.go:617`, env `API_KEY` at `hub/internal/config/config.go:122`). Hub's own docs say
  multi-tenant deployments should sit behind a gateway
  (`hub/docs/src/content/docs/core-concepts/authentication.mdx:135`).
- Delete everything for a tenant (offboarding): `DELETE /v1/tenants/{tenant_id}/data`. Synchronous,
  idempotent, removes records, embeddings, taxonomy and webhooks, rejects concurrent writes for that tenant
  with 409 `tenant_write_conflict`, publishes no webhook events (`hub/openapi.yaml:1288-1308`).
- Purge: "**Purge** — Deleting all of a tenant's feedback records. No other write to the tenant's data runs
  while a purge does." (`hub/GLOSSARY.md:22`). `DELETE /v1/tenants/{tenant_id}/feedback-records` returns
  202 and runs as a job in committed batches. It keeps webhooks and settings, removes the taxonomy, removes
  only records that existed when it started, and publishes no webhook events
  (`hub/openapi.yaml:1385-1412`, `hub/internal/models/feedback_records_purge.go:3-33`).
- Every tenant-owned write goes through a shared advisory lock per tenant; the purge holds it exclusively
  (`hub/AGENTS.md`, "Multi-Tenancy & Data Isolation").

### App

- "A feedback record lives in the Formbricks Hub, addressed by an opaque tenant id ... the
  `FeedbackDirectory` id **is** the Hub tenant id, and it is surfaced to callers as `dataset_id`."
  (`app/docs/development/technical-handbook/mcp-server.mdx:2569-2572`). Code: `tenant_id: tenantId` where
  the tenant is `feedbackSource.feedbackDirectoryId`
  (`app/apps/web/lib/feedback-source/transform.ts:215`,
  `app/apps/web/lib/feedback-source/pipeline-handler.ts:213`).
- `FeedbackDirectory` belongs to one organization, has a name unique per organization, an `isArchived`
  flag, and links to workspaces through `FeedbackDirectoryWorkspace`
  (`app/packages/database/schema/main.prisma:2247-2264`, `2296-2306`). Its id is a cuid.
- Naming: the user-facing term is Feedback Dataset; "feedback directory" and "tenant" are internal names
  (`app/GLOSSARY.md:68`). The schema and module names still say `FeedbackDirectory`.
- Workspace to tenant: many workspaces can share one directory, and a workspace may have at most one
  non-archived directory. Enforced in application code, not by the database
  (`app/apps/web/modules/ee/feedback-directory/lib/feedback-directory.ts:510-527`;
  `app/docs/development/technical-handbook/mcp-server.mdx:2574-2577`). Archived directories can still be
  linked, so the join table may hold several rows per workspace.
- Organization to tenant: one organization can own several directories. Hub's glossary tells readers to
  avoid "organization" for tenant, and the app's AI rules say the tenant "is a dataset (a feedback
  directory), not an organization" (`app/docs/development/technical-handbook/ai-code.mdx:84-85`).
- Records carry no workspace: "its records carry a `tenant_id` and nothing else: no workspace". API keys
  may only mutate records in a directory that exactly one workspace uses
  (`app/apps/web/modules/hub/feedback-records-gateway-authz.ts:23-40`).
- The tenant is never taken from caller input on the app side: "A tenant id is never accepted from tool
  input" (`app/docs/development/technical-handbook/mcp-server.mdx:2577`).
- Lifecycle: deleting an organization queues a `hubTenant` cleanup per directory that calls Hub's
  delete-tenant-data endpoint, retried until done
  (`app/packages/database/schema/main.prisma:2044-2058`,
  `app/apps/web/modules/deletion-cleanup/lib/enqueue.ts:197-216`,
  `app/apps/web/modules/deletion-cleanup/lib/drain.ts:139`). The app also calls Hub's records purge
  (`app/apps/web/modules/hub/service.ts:206-218`).
- The app talks to Hub with one instance key (`HUB_API_URL`, `HUB_API_KEY`,
  `app/apps/web/lib/env.ts:713-714`) through the `@formbricks/hub` SDK
  (`app/apps/web/modules/hub/hub-client.ts:36-37`).

## 2. Source

- Hub glossary: "**Source** — The system a feedback record came from, named by `source_type` and optionally
  `source_id` and `source_name`. A record with no `source_id` falls in the "no source" bucket."
  (`hub/GLOSSARY.md:12`)
- In Hub a source is fields on a record, not an entity. `source_type` is a required free string of 1 to 255
  characters; `source_id` and `source_name` are optional strings up to 255
  (`hub/internal/models/feedback_records.go:486-488`). No table, no enum, no registry. The docs describe
  `source_type` as "Type of source (for example, "survey", "review", "support")" and `source_id` as
  "Reference to survey/form/ticket/review ID"
  (`hub/docs/src/content/docs/core-concepts/data-model.mdx:74-76`).
- They are provenance: set at create and not patchable (the update body has no `source_*` members,
  `hub/internal/models/feedback_records.go:515-523`).
- Hub uses them for filtering and for taxonomy scope: "one field of one source (`field`)"
  (`hub/GLOSSARY.md:38`), and a field is "identified by `field_id` within its source"
  (`hub/GLOSSARY.md:14`).
- Values the app writes: `source_type: "formbricks_survey"`, `source_id: survey.id`,
  `source_name: survey.name` for survey responses
  (`app/apps/web/lib/feedback-source/transform.ts:213-217`), and `source_type = "csv"` for CSV imports,
  where the caller may map `source_id` freely (`app/apps/web/lib/feedback-source/csv-transform.ts:122-124`).
  Through the v3 gateway and MCP a caller supplies any `source_type`; the handbook example uses
  `"call_notes"` (`app/docs/development/technical-handbook/mcp-server.mdx:2248-2253`). `source_id` is
  "unvalidated" on those paths (`app/apps/web/modules/hub/feedback-records-gateway-authz.ts:27-29`).
- The app does have a registered source entity: `FeedbackSource`, with `name`, `type`
  (`formbricks_survey` | `csv`), `status` (`active` | `paused` | `error`), `lastSyncAt`, one workspace, one
  directory, and mapping tables (`app/packages/database/schema/main.prisma:1993-2002`, `2159-2187`,
  `2201-2240`). Its doc comment: "A feedback source — connects external data into Unify Feedback for record
  creation" (`main.prisma:2147`). It owns no keys.
- `FeedbackSource.id` is not written to Hub. A Hub record's `source_id` is the survey id, so one app
  `FeedbackSource` that maps several surveys yields several Hub sources. **Inference**: the two "source"
  notions already differ in grain inside the product.
- Naming rule: `FeedbackSource` is the Unify Feedback term; `Connector` is reserved for Workflows and for
  the AND/OR combinator (`app/docs/development/standards/practices/naming-conventions.mdx:11-26`).

## 3. People, identifiers, business objects

### What a feedback record carries

Full field list: `hub/internal/models/feedback_records.go:413-451`.

| Field | Meaning | Set by |
| --- | --- | --- |
| `id` | UUIDv7 of the record | Hub |
| `submission_id` | Required string up to 255; groups records captured together | Caller |
| `user_id` | Optional string up to 255; the only person key | Caller |
| `metadata` | Optional free-form JSON object | Caller |
| `source_type` / `source_id` / `source_name` | See section 2 | Caller |

- There is no contact id, email, session id, conversation id or object reference column. The word
  "conversation" does not occur anywhere in the Hub repo, and no `conversationId` exists in the app's
  schema or Hub modules (repo-wide grep; the only app hits are PostHog MCP tracing files).
- `user_id` was renamed from `user_identifier`
  (`hub/migrations/007_rename_feedback_records_user_identifier_to_user_id.sql:2`); the app UI still labels
  it "user identifier" (`app/apps/web/modules/ee/unify-feedback/components/feedback-records-table.tsx:219`).
- Hub's docs describe `user_id` as "Anonymous user ID for tracking (hashed, never PII)" and recommend
  `sha256:...` values over emails (`hub/docs/src/content/docs/core-concepts/data-model.mdx:169`, `707-725`).
  Hub does not enforce this.
- Submission: "**Submission** — The group of feedback records captured together, identified by the
  mandatory `submission_id`. _Avoid_: response." (`hub/GLOSSARY.md:10`). Unique per
  `(tenant_id, submission_id, field_id)` (`hub/migrations/003_add_feedback_records_submission_id.sql:15-16`).
  The app sets `submission_id: response.id` (`app/apps/web/lib/feedback-source/transform.ts:214`).

### Contacts in the app

- A `Contact` is a row per workspace with an id (cuid) and nothing else of its own; everything about the
  person is a `ContactAttribute` value keyed by a `ContactAttributeKey` of that workspace
  (`app/packages/database/schema/main.prisma:139-154`, `178-194`, `205-216`).
- Default keys: `email` (unique), `firstName`, `lastName`, `userId` (unique), `language`
  (`app/packages/database/src/seed.ts:902-908`). So the customer's own user id is the attribute `userId`,
  unique per workspace.
- The app writes that attribute to Hub: `user_id: response.contact.userId`
  (`app/apps/web/lib/feedback-source/transform.ts:219`). It resolves a record's `user_id` back to a contact
  id for linking in the UI (`feedback-records-table.tsx:223`, `332-337`).
- `contactAttributes` are deliberately not published to Hub metadata because they are "the one most likely
  to carry personal data" (`app/apps/web/lib/feedback-source/response-metadata.ts:28-30`).
- Contacts are scoped to a workspace; a Hub tenant can span several workspaces. **Inference**: the same
  `user_id` string inside one tenant can name two different contact rows, so `(tenant, user_id)` is the
  only join key that exists on both sides today, and contact id is not usable as one without a workspace.
- The app has no call to Hub's delete-by-user endpoint: `app/apps/web/modules/hub/service.ts` exports no
  such function (exports at lines 54-679). **Inference**: deleting a contact in the app does not erase
  that person's Hub records by `user_id`; Hub cleanup is by response, survey or tenant
  (`main.prisma:2044-2058`).

### Business objects and metadata

- Nothing ties a feedback record to an order, visit or ticket as a first-class reference. The options that
  exist: `source_id` ("Reference to survey/form/ticket/review ID"), and `metadata`.
- `metadata` is JSONB, "Flexible context (device, location, campaign, custom fields)"
  (`hub/docs/src/content/docs/core-concepts/data-model.mdx:167`), patchable, validated only as storable
  JSON.
- What the app puts there for survey responses, as an allowlist: `source`, `url`, `browser`, `os`,
  `device`, `country`, `action`, `finished`, `duration_seconds`, `ending_id`, `survey_type`
  (`app/apps/web/lib/feedback-source/response-metadata.ts:190-214`), plus the response's Embedded Data under
  the nested key `embedded_data` (`response-metadata.ts:63-76`). `ipAddress` is excluded on purpose
  (`response-metadata.ts:23-26`).
- Embedded Data is the app's existing way to attach a customer value such as an order id to a response:
  "**Embedded Data** — Values stored on a response that the respondent didn't type: set by rules, links or
  the SDK." (`app/GLOSSARY.md:58`). The app's Dashboard Viewer access already reads `ed:<key>` fields off
  records (`main.prisma:2275`). **Inference**: an object id passed as Embedded Data reaches Hub as
  `metadata.embedded_data.<name>` and is the only path available today for joining feedback to an object.

## 4. Change events (Hub webhooks)

- Glossary: "**Webhook** — A tenant-owned subscription that receives the Hub's events for its tenant. A
  webhook is created with a tenant; legacy rows without one were disabled. An event without a tenant matches
  no webhook." and "**Event** — A change the Hub announces to webhooks, such as a feedback record created,
  updated or deleted." (`hub/GLOSSARY.md:46`, `48`)
- Event types: `feedback_record.created`, `feedback_record.updated`, `feedback_record.deleted`,
  `webhook.created`, `webhook.updated`, `webhook.deleted` (`hub/internal/datatypes/event_type.go:32-39`).
  An empty `event_types` means all (`hub/docs/src/content/docs/core-concepts/webhooks.mdx:49`).
- Payload (`hub/internal/service/webhook_payload.go:15-22`, `hub/openapi.yaml:3903-3952`): `id` (event
  UUIDv7, equal to the `webhook-id` header), `type`, `timestamp`, `tenant_id`, `data`, and `changed_fields`
  on updates. `data` is the full record for created and updated, and an array of deleted record ids for
  deleted. A delete event carries no `user_id` and no reason.
- Subscription: per tenant, `tenant_id` required at create
  (`hub/internal/models/webhooks.go:195`). There is no instance-wide subscription. At most 500 webhooks per
  instance by default (`hub/internal/config/config.go:170`).
- Signing: Standard Webhooks, headers `webhook-id`, `webhook-signature`, `webhook-timestamp`, key
  `whsec_...` per webhook (`webhooks.mdx:12-18`, `88`; `hub/internal/service/webhook_sender.go:114-133`).
- Delivery: one River job per (event, webhook), unique for 24 hours by arguments
  (`hub/internal/service/webhook_provider.go:107-115`). Any 2xx is success. Other outcomes are retried up
  to `WEBHOOK_DELIVERY_MAX_ATTEMPTS` (default 3); after the last failure, or on 410, the webhook is disabled
  and must be re-enabled by PATCH (`webhooks.mdx:151-165`, `hub/internal/config/config.go:168`,
  `hub/internal/workers/webhook_dispatch.go:163-200`). 15 second timeout, no redirects
  (`webhooks.mdx:169-170`). Events that occur while a webhook is disabled are not queued for it
  (`webhook_provider.go:76`, lists enabled webhooks only).
- Not durable before the queue: "Delivery is best effort: a full channel drops the event, and a process
  exit loses whatever is buffered." (`hub/internal/service/message_publisher.go:102-104`; docs note at
  `webhooks.mdx:32-36`). The buffer is in memory, 16384 events by default (`config.go:181`).
- Ordering: none is promised. Jobs run with up to 100 concurrent workers (`config.go:167`) and retries
  reorder. **Inference** from the job model; no file states an ordering guarantee.
- Deletes: a single delete and a delete-by-user publish `feedback_record.deleted` (one event per tenant
  for delete-by-user) (`hub/internal/service/feedback_records_service.go:526`, `584`).
- Purges: neither the tenant data delete nor the records purge publishes events
  (`hub/openapi.yaml:1305`, `1411`).
- Enrichment: translation, sentiment and emotion results stamp `updated_at`
  (`hub/docs/src/content/docs/core-concepts/filtering-and-sorting.mdx:174-178`), but no worker publishes an
  event (`hub/internal/workers/*.go` contain no `Publish` call). **Inference**: a webhook-fed mirror never
  sees enrichment values unless the record is later patched.
- Backfill and repair exist on the list API, not on webhooks:
  - `GET /v1/feedback-records?tenant_id=...` with keyset `cursor`/`next_cursor`, `limit` up to 1000, and
    `sort=updated_at&order=asc` with `updated_since`/`updated_until` (Hub 0.9.0 or later)
    (`hub/openapi.yaml:131-180`, `filtering-and-sorting.mdx:162-171`).
  - Hub documents the sync recipe: take both bounds from one `Date` header, keep an overlap, never run two
    syncs at once (`filtering-and-sorting.mdx:208-244`).
  - "`updated_since` never returns a deleted record"; deletions are reconciled by a periodic full sweep of
    ids, which "catches every way a record can disappear, including deletes by user and dataset purges"
    (`filtering-and-sorting.mdx:247-262`).
- The list API needs a `tenant_id`, and Hub has no endpoint that lists tenants. **Inference**: Signals must
  learn its tenant ids from elsewhere (its own tenant registry or the app).
- The app does not consume Hub webhooks today; the only references to `feedback_record.*` in the app are
  comments about avoiding a pointless update event (`app/apps/web/lib/feedback-source/transform.ts:220-222`).

## 5. API conventions in Hub

- Auth and keys: one static bearer key per instance, `Authorization: Bearer <API_KEY>`; `/health`,
  `/openapi.yaml`, `/openapi.json` are public (`hub/openapi.yaml:2605-2610`,
  `hub/cmd/api/app.go:580-582`, `617`). A second token guards internal taxonomy routes
  (`app.go:625`, `config.go:312`). No per-tenant keys, scopes, or key storage.
- Errors: RFC 9457 `application/problem+json` with extensions `code` (closed enum, the value to branch on),
  `request_id`, `details`, `invalid_params[{name, reason}]`
  (`hub/internal/api/response/problem.go:25-66`, `hub/openapi.yaml:3461-3530`). Type URIs under
  `https://hub.formbricks.com/problems/...` (`problem.go:11-22`). `X-Request-ID` is echoed or generated
  (`hub/internal/api/middleware/request_id.go:12-15`).
- Strict input: unknown or repeated body members and unknown query parameters are a 400 that names the
  member; member names are case-sensitive (`hub/openapi.yaml:8-24`).
- Pagination: keyset cursor, opaque base64, response `{data, limit, next_cursor}`; default limit 100, max
  1000; a cursor is bound to its sort and order (`hub/openapi.yaml:162-180`,
  `hub/internal/models/feedback_records.go:619-623`, `hub/pkg/cursor/cursor.go`).
- Idempotency: no idempotency keys ("the Hub has no idempotency keys", `hub/AGENTS.md`, TypeScript SDK
  section). A duplicate `(tenant_id, submission_id, field_id)` is a 409 `conflict`, not an upsert
  (`hub/internal/repository/feedback_records_repository.go:188-189`). Deletes and purges are documented as
  idempotent (`hub/openapi.yaml:480`, `1297`, `1399`).
- Bulk: no bulk create endpoint. The app's "batch" is parallel single creates
  (`app/apps/web/modules/hub/service.ts:405-431`); the MCP tool caps a call at 50 records
  (`app/docs/development/technical-handbook/mcp-server.mdx:2260-2262`). The only bulk operations are the
  deletes.
- Limits: body 512 KiB for record writes, 64 KiB for webhooks, `value_text` 30,000 characters, identifiers
  255, labels 2,048 (`hub/docs/src/content/docs/core-concepts/data-model.mdx:109-118`, `webhooks.mdx:90-94`).
- Rate limits: none in Hub (no rate-limit code under `hub/internal/api`, `hub/internal/config` or
  `hub/cmd`).
- OpenAPI: spec-first. `hub/openapi.yaml` is hand-maintained (OpenAPI 3.1.0), linted with Spectral
  (`hub/Makefile:47-48`, `.github/workflows/code-quality.yml:36`), contract-tested with Schemathesis
  (`.github/workflows/api-contract-tests.yml:117-149`), served at runtime, and is the input for the docs
  API reference and for the generated `@formbricks/hub` TypeScript SDK ("To change the API surface, change
  `openapi.yaml`", `hub/AGENTS.md`). Examples in the spec must be synthetic because they are published
  twice (`hub/AGENTS.md`).
- Versioning: URL prefix `/v1`. The spec's `info.version` is `1.3.0` (`hub/openapi.yaml:36`). Releases are
  bare semver tags and the SDK version equals the Hub release (`hub/AGENTS.md`).
- GDPR erasure: `DELETE /v1/feedback-records?user_id=<id>[&tenant_id=<id>]`. Without `tenant_id` it deletes
  that `user_id` in every tenant, "for GDPR Article 17 (Right to Erasure) requests"; embeddings go by
  cascade; idempotent; returns `deleted_count` (`hub/openapi.yaml:473-500`,
  `hub/internal/models/feedback_records.go:626-635`). It emits `feedback_record.deleted` per tenant
  (`feedback_records_service.go:584`). Erasure is keyed by `user_id` only.

## 6. API conventions in the app (v3 and MCP)

### v3

- New endpoints start under `/api/internal/<resource>` (session only, no OpenAPI entry) and move to
  `/api/v3` once an external caller needs them; a public v3 operation ships with its MCP tool in the same PR
  (`app/CODING_STANDARDS.md:97-106`, ADR `app/docs/adr/0059-internal-endpoints-live-outside-v3.md`).
- Auth: session cookie or `x-api-key` (`app/docs/api-v3-reference/src/openapi.yml:577-593`). API keys belong
  to an organization and carry a permission per workspace: `read`, `write` or `manage`
  (`app/packages/database/schema/main.prisma:1036-1079`).
- Spec-first: the OpenAPI files under `docs/api-v3-reference/src/` are the source of truth; Zod schemas are
  generated from them with `@hey-api/openapi-ts` (the same generator Hub uses for its SDK)
  (`app/docs/development/technical-handbook/api-v3-schema-generation.mdx:9-22`).
- Rules shared with Hub: RFC 9457 problems with `code` and `invalid_params`; unknown query parameters and
  body keys rejected at every nesting level; opaque cursors; hardcoded caps on every input dimension;
  `updatedAt` compare-and-set with 409 for racing writes
  (`app/CODING_STANDARDS.md:107-124`, `162-177`; list limits 50 default, 250 max,
  `app/apps/web/app/api/v3/lib/cursor-pagination.ts:5-6`).
- The v3 feedback-record routes proxy to Hub through a gateway that resolves and authorizes the tenant
  (`app/apps/web/modules/hub/feedback-records-gateway.ts:235-316`).

### MCP server

- Runs in the app at `/api/mcp`, streamable HTTP, and reuses v3 auth, authorization, rate limiting and audit
  logging (`app/docs/development/technical-handbook/mcp-server.mdx:11-13`, `28-42`). OAuth 2.1 is preferred;
  API keys are a fallback (`mcp-server.mdx:15-19`).
- A tool is "a thin adapter over a v3 operation ... It never queries the database or checks tenancy itself"
  (`mcp-server.mdx:807-809`). Registration goes only through `registerMcpTool`, with title, description,
  strict input schema, `outputSchema` built from the v3 resource schema, honest annotations
  (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`), and a list of permissions with a
  level (`mcp-server.mdx:818-875`). "A tool with no declared permission can't be registered"
  (`mcp-server.mdx:873`). Mutations add audit entries (`mcp-server.mdx:862-866`).
- Access model, from the glossary (`app/GLOSSARY.md:12-26`): an **MCP client** holds a **Grant** set by one
  user; the grant has **Organization & workspace access** and a **Permission** per kind of data with an
  **Access level** (No access, Read, Write); the OAuth **Scope** (such as `surveys:write`) only caps the
  grant. Scope families: `surveys`, `workflows`, `feedbackRecords`, `responses`, `dashboards` with
  read/write, and read-only `audience` and `organization`
  (`app/apps/web/modules/auth/lib/oauth-urls.ts:143-161`). Adding a family needs data migrations
  (`mcp-server.mdx:887-909`).
- Tool design rules (`mcp-server.mdx:911-932`): one tool per operation; short descriptions because they are
  sent every session; small pages (default 20, max 50 to 100) with a `count_*` tool; concise results by
  default; relay the v3 problem unchanged; irreversible deletes confirm first.
- Arguments: strict at every depth, arrays capped at 1,000 items and 50,000 elements per call, 256 nesting
  levels, 2 MB body (`mcp-server.mdx:755-803`).
- Prompt injection (`app/docs/development/technical-handbook/ai-code.mdx`): every tool gets a written
  four-question assessment in the plan and the PR, repeated against the finished diff (`ai-code.mdx:26-52`).
  For an MCP-only tool the questions cover the text in its inputs and in the records it returns, the fields
  of its result, and the operations its scope permits; the worst case "still assumes the agent obeys hostile
  text in a result" (`ai-code.mdx:38-41`). Checklist: "The tool acts as the authenticated caller through its
  scope and the v3 operation" and "Its result holds only the fields the task needs" (`ai-code.mdx:219-222`).
  Tenant comes "from the caller's workspace authorization and dataset membership, and never ... from request
  input" (`ai-code.mdx:85-87`). Nothing customer-authored is logged (`ai-code.mdx:155-158`).
- Existing precedent for content written by end users: "Contact attribute values are written by end users
  and SDK calls. The descriptions tell the agent to treat them as data; nothing on our side acts on them."
  (`mcp-server.mdx:1986-1988`). Some fields are redacted over MCP unless the caller holds the permission,
  such as a response's contact `userId` (`app/apps/web/modules/mcp/tools/redacted-result.ts:5-10`).

## 7. Deployment and repo conventions in Hub

- Layout: `cmd/api` (hub-api), `cmd/worker` (hub-worker, River jobs, no HTTP), `cmd/backfill-*`,
  `internal/{api,service,repository,models,config,workers,observability}`, `pkg/`, `migrations/`, `tests/`,
  `docs/`, `charts/hub`, `sdks/typescript` (`hub/AGENTS.md`, "Project Structure").
- Config: environment variables only, typed struct with defaults in `hub/internal/config/config.go:121-336`;
  `.env.example` is "the full, documented set" (`hub/AGENTS.md`, "Security & Configuration Tips"); reference
  page `hub/docs/src/content/docs/reference/environment-variables.mdx`. `PUBLIC_BASE_URL` sets the server URL
  in the served spec.
- Database and jobs: PostgreSQL with pgvector (`hub/compose.yml:4`), River as the job queue in the same
  database. No Redis.
- Migrations: goose SQL files `NNN_description.sql` with up and down sections (`hub/AGENTS.md`); run by a
  one-shot `hub-migrate` container in Compose (`hub/compose.yml:26-31`) and by a Helm pre-install/upgrade
  hook job, `goose ... up && river migrate-up` (`hub/charts/hub/values.yaml:415-427`). CI validates
  migrations (`.github/workflows/migrations-validate.yml`).
- Image: one multi-stage image with pinned digests, non-root user, containing both binaries, `goose`,
  `river`, the migrations and `openapi.yaml` (`hub/Dockerfile:5`, `52-70`). Published to GHCR
  (`ghcr.io/formbricks/hub`, `hub/compose.yml:27`) and built for ECR
  (`.github/workflows/build-and-push-ecr.yml`).
- Helm: `hub/charts/hub` with API deployment, worker deployment, migrations job, HPA, PDB, NetworkPolicy,
  ExternalSecret, optional embeddings runtime (`hub/charts/hub/templates/`).
- Docs: Astro + Starlight site in `docs/` for hub.formbricks.com, sections `core-concepts/`, `guides/`,
  `reference/`; the API reference is generated from the spec; the build takes no secrets
  (`hub/AGENTS.md`, "Documentation Site").
- Agent and domain docs: `AGENTS.md` at the root; `GLOSSARY.md` at the root; ADRs in `docs/adr/`,
  numbered `NNNN-short-title.md`, outside the published site (`hub/docs/agents/domain.md:7-12`). The folder
  does not exist yet: Hub has no ADRs (`ls hub/docs/adr` fails). `docs/agents/` holds `domain.md`,
  `issue-tracker.md`, `triage-labels.md`. The app uses the same layout and has 61 ADRs
  (`app/docs/adr/`).
- Telemetry: OpenTelemetry metrics and traces from both processes, off unless `OTEL_METRICS_EXPORTER` /
  `OTEL_TRACES_EXPORTER` are set (`hub/internal/config/config.go:335-336`,
  `hub/docs/src/content/docs/reference/metrics.mdx:6`); structured logs with `LOG_LEVEL`, `LOG_FORMAT`;
  metric names are allowlisted in `hub/internal/observability/names.go`. `tenant_id` and `event_id` are
  carried through job args and log lines (`hub/AGENTS.md`, "Enrichment Framework").
- Process: Conventional Commits, PRs only, shared PR template, Linear team `ENG`
  (`hub/AGENTS.md`, "Commit & Pull Request Guidelines", "Agent skills"). License Apache-2.0
  (`hub/openapi.yaml:33-35`).
- Tenant isolation is an architecture rule with required regression tests on alternate paths
  (`hub/AGENTS.md`, "Multi-Tenancy & Data Isolation").

## 8. Terms

Exact existing definitions, then the fit or conflict with the planned Signals concepts.

| Term | Existing definition | Fit or conflict |
| --- | --- | --- |
| Tenant (Hub) | "The isolation boundary for every tenant-owned resource, identified by `tenant_id`. Tenant-owned data is never read, enqueued, searched, embedded or deleted across tenants. The one exception is the documented GDPR erasure flow, which deletes one data subject's records in every tenant. _Avoid_: account, organization." (`hub/GLOSSARY.md:18`) | Fits. Signals can adopt it word for word, including the erasure exception. In Hub a tenant is not registered; in Signals it would be. |
| Feedback Dataset (app) | "The set of Feedback Records a chart reads from. A chart reads exactly one, fixed when the chart is created. _Avoid_: feedback directory, tenant (internal names only)." (`app/GLOSSARY.md:68`) | Sits next to Tenant. In app-facing copy "tenant" is to be avoided, so a Signals tenant shown in the app needs a user-facing name. A dataset of signals is not a "Feedback Dataset" by this definition. |
| Workspace (app) | "The tenant unit inside an organization: surveys, contacts, API key permissions and stored files belong to exactly one. It replaced the older project and its environments. _Avoid_: environment, project." (`app/GLOSSARY.md:8`) | Conflict in wording: the app calls the workspace "the tenant unit", while a Hub tenant is a dataset that several workspaces can share. Contacts live in a workspace, not in a Hub tenant. |
| Source (Hub) | "The system a feedback record came from, named by `source_type` and optionally `source_id` and `source_name`. A record with no `source_id` falls in the "no source" bucket." (`hub/GLOSSARY.md:12`) | Conflict. Same word, but Hub's is unregistered fields on a record with no keys, mappings or health. |
| FeedbackSource (app, not in glossary) | "A feedback source — connects external data into Unify Feedback for record creation" (`app/packages/database/schema/main.prisma:2147`) | Closest to the Signals Source: registered, with mappings and status. It owns no keys and its grain differs from Hub's `source_id`. |
| Connector (app) | Reserved for Workflows and the AND/OR combinator (`naming-conventions.mdx:19-25`) | Do not use for a Signals source. |
| Field (Hub) | "The question or input a feedback record answers, identified by `field_id` within its source and typed by `field_type`. Fields may share a field group." (`hub/GLOSSARY.md:14`) | Sits next to Signal type and its properties. Calling signal properties "fields" would collide. |
| Field (app) | "A measure or dimension a chart query can use, such as NPS score. The fields callers may use are the ones the field catalog lists. _Avoid_: member, column." (`app/GLOSSARY.md:74`) | Second meaning already. Other app terms avoid "field" for this reason ("Filter property", "Variable"). |
| Feedback record (Hub) | "One answer to one field, stored with its source, its field and one typed value (text, number, boolean or date). Records that came in together share a submission. _Avoid_: response, answer, entry." (`hub/GLOSSARY.md:8`) | Fits as the thing Signals mirrors. A signal is not a feedback record. |
| Feedback Record (app) | "One piece of feedback in the normalized store behind Unify Feedback, whatever source it came from." (`app/GLOSSARY.md:66`) | Same thing, looser wording, different capitalization. |
| Submission (Hub) | "The group of feedback records captured together, identified by the mandatory `submission_id`. _Avoid_: response." (`hub/GLOSSARY.md:10`) | Sits next to Experience. A submission is the natural unit to attach to an object or experience; the app's value for it is the response id. |
| Contact (app, not in glossary) | "Represents a person or user who can receive and respond to surveys. Contacts are workspace-specific" (`main.prisma:198-199`); glossary only says "contact (a survey respondent)" (`app/GLOSSARY.md:92`) | Sits next to Actor. A contact is per workspace and identified by attributes; an Actor "by one or more identifiers" overlaps with contact attributes `userId` and `email`. |
| Contact attribute (app, not in glossary) | Value on a contact keyed by a workspace-level `ContactAttributeKey` (`main.prisma:129-194`) | "attributes" is taken for contacts, and "Member attribute" for organization members (`app/GLOSSARY.md:94`). Signal or object properties should not be called attributes. |
| Member (app) | "A person's membership of an organization: their role, teams and Member attributes. _Avoid_: user (the account, which can hold several memberships), contact (a survey respondent)." (`app/GLOSSARY.md:92`) | "User" already means the account; `user_id` on a Hub record means the customer's end user. Actor avoids both, which helps. |
| Webhook (Hub) | "A tenant-owned subscription that receives the Hub's events for its tenant. ..." (`hub/GLOSSARY.md:46`) | Outbound only. An inbound webhook that sends signals into Signals is a different thing. |
| Webhook (app, not in glossary) | Outbound endpoint for response events per workspace (`main.prisma:105-123`) | Outbound as well. |
| Webhook trigger / Webhook Secret URL (app) | "The trigger that starts a run when an outside system POSTs JSON to the workflow's Webhook Secret URL." (`app/GLOSSARY.md:174`) | The existing inbound pattern and vocabulary, including "Payload" and "Expected payload" (`app/GLOSSARY.md:178-180`), which sits next to Signals mappings. |
| Event (Hub) | "A change the Hub announces to webhooks, such as a feedback record created, updated or deleted." (`hub/GLOSSARY.md:48`) | Conflict if Signals calls what happened to a customer an "event". The app also lists "event" as a word to avoid for Trigger and Payload (`app/GLOSSARY.md:172`, `178`). "Signal" avoids it. |
| Action (app) | "A step with an effect outside the run, such as Send email or HTTP request." (`app/GLOSSARY.md:188`) | Taken by Workflows. |
| Action class (app, not in glossary) | "Represents a user action that can trigger surveys." (`main.prisma:680`); the glossary uses it in passing ("an action class a trigger uses", `app/GLOSSARY.md:156`) | Sits next to Signal type: both are named kinds of things that happen. An action class is a browser-side trigger definition, not a recorded occurrence. |
| Trigger (app) | "The event that starts a workflow's runs ..." (`app/GLOSSARY.md:172`) | Taken. |
| Display / Impression / Click (app) | "**Display** — One showing of a survey to a respondent ..." (`app/GLOSSARY.md:30`); Impression and Click for creatives (`app/GLOSSARY.md:122-124`) | Existing recorded occurrences in the app. They sit next to signals but are not modelled as such. |
| Test run (app) | "A run started from the editor with the expected payload ... never billed. _Avoid_: dry run, simulation, preview." (`app/GLOSSARY.md:204`) | Sits next to the Signals Test flag. "Test" already means "not real, not billed" in the product. |
| Purge (Hub) | "Deleting all of a tenant's feedback records. ..." (`hub/GLOSSARY.md:22`) | Reuse for the same act in Signals. |
| Enrichment, Backfill (Hub) | `hub/GLOSSARY.md:26`, `32` | "Backfill" already means a one-off enqueue command in Hub, not a data import. |
| Object, Experience, Signal, Signal type, Actor | Not defined in either glossary | Free. "Object" does not appear as a domain term. Hub's README uses "experience signals" loosely for feedback from many sources (`hub/README.md:24`), which reads as a conflict once Signals exists. |

## 9. What the app's JS SDK tracks in the browser

Package `app/packages/js-core`.

- Public calls: `setup`, `setUserId`, `setEmail`, `setAttribute(s)`, `setLanguage`, `logout`, `track(code,
  properties?)`, `registerRouteChange`, `setEmbeddedData`, `clearEmbeddedData`, event listeners
  (`app/packages/js-core/src/index.ts:31-130`).
- Identification: `setUserId` and attributes are sent to `/api/v1/client/{workspaceId}/user`
  (`app/packages/js-core/src/lib/user/update.ts:26-37`), which creates or updates a Contact with the
  `userId` attribute. This is server-side state.
- Actions: `track` resolves a code action; no-code actions are `click`, `pageView`, `exitIntent`,
  `fiftyPercentScroll`, `pageDwell` (`app/packages/types/action-classes.ts:77`). `trackAction` makes no
  network request: it emits a local `actionTracked` event to the host page, shows creatives, and triggers
  matching surveys (`app/packages/js-core/src/lib/survey/action.ts:44-82`). There is no stored action or
  event table in the schema (only `ActionClass`, `main.prisma:688`).
- Visit: page views, journey path (up to 50 entries), unique paths, entry referrer, time on site, UTM
  campaign and device are kept in `sessionStorage` per tab and used for show conditions
  (`app/packages/js-core/src/lib/visit/visit-store.ts:5-29`, `visit-tracking.ts:46-60`). They are not sent
  to the server as a visit record. What reaches the server is what a response carries in `meta` (source,
  url, user agent, country, action).
- Sent to the server: displays and responses, and batched creative Impressions and Clicks to
  `/api/v2/client/{workspaceId}/creatives/events` (`app/packages/js-core/src/lib/creatives/events.ts:39`),
  which are stored as counters, not rows: "A row per event would be about 1 B rows a year"
  (`app/docs/adr/0007-counters-not-event-rows.md`).
- **Inference**: nothing in the app records a per-person stream of page views or actions today. A Signals
  browser script would be the first, and would duplicate js-core's route-change detection, visit rules and
  identification unless it reuses them. Two scripts on one page would also hold two notions of the user id.

## Constraints Signals must honour

1. `tenant_id` is a string of at most 255 characters without NULL bytes or U+FFFD, compared exactly. When
   attached to the app it equals `FeedbackDirectory.id` (a cuid). Signals must not assume a UUID.
2. A tenant is a dataset, not an organization and not a workspace. Several workspaces can share one; an
   organization can own several.
3. The tenant is never taken from caller input in app-facing paths; it is derived from authorization. With
   API keys alone, Signals needs keys bound to a tenant, because Hub's model (one instance key, tenant in
   the request) offers no isolation to copy.
4. The only person key shared with feedback records today is `(tenant_id, user_id)`, and erasure in Hub is
   keyed by `user_id`, across tenants when no tenant is given. Erasure by contact in Signals has to map to
   that key, or Hub needs a new key first.
5. The mirror of feedback records cannot rely on webhooks alone: events can be dropped, enrichment emits
   none, purges emit none, disabled webhooks miss events, and order is not guaranteed. It needs the
   `updated_since` sync and the periodic full sweep, and upserts by record `id`.
6. Webhook subscriptions are per tenant, capped at 500 per instance by default, and auto-disable after 3
   failed attempts.
7. Naming: "Source", "Field", "Event", "Action", "Trigger", "attribute", "Connector" and "user" already
   have meanings. Hub's glossary says to avoid "organization" and "account" for tenant.
8. API surface rules shared by both products: RFC 9457 problems with a stable `code` and
   `invalid_params`, strict rejection of unknown members and parameters, opaque keyset cursors, hardcoded
   input caps, spec-first OpenAPI.
9. If Signals is exposed to agents through the app: tools are thin adapters over v3 operations, registered
   through `registerMcpTool` with declared permissions, with a written injection assessment, minimal
   results, and customer-written text treated as data. Signal payloads are third-party text.
10. Values such as IP address and contact attributes are deliberately kept out of Hub. Signals should not
    reintroduce them into the mirror or into joins without a decision.

## Reusable as-is

- Hub's Tenant and Purge glossary definitions, and the tenant-isolation rules in `hub/AGENTS.md`.
- The problem-details format, error `code` enum style, `X-Request-ID`, strict decoding rules, and the
  cursor and limit conventions.
- Standard Webhooks signing and the `webhook-id` idempotency key, for receiving Hub events.
- Hub's documented incremental-extraction recipe, for the mirror.
- The spec-first workflow: hand-written OpenAPI 3.1, Spectral lint, Schemathesis contract tests, runtime
  spec endpoint, `@hey-api/openapi-ts` for generated clients (used by both Hub and the app).
- The `@formbricks/hub` TypeScript SDK as a reference for Hub's shapes (Signals is Rust, so as a contract,
  not as code).
- Repo conventions: root `AGENTS.md` and `GLOSSARY.md`, `docs/adr/NNNN-title.md`, `docs/agents/`, Astro
  Starlight docs site with generated API reference, `.env.example` as the full config set, goose-style
  numbered SQL migrations run by a one-shot container and a Helm hook, one image for API and worker,
  OpenTelemetry behind `OTEL_*` variables, bare semver release tags.
- The app's `FeedbackSource` shape (name, type, status, last sync, mappings) as the model for a registered
  source, and the Workflows "Webhook Secret URL" and "Expected payload" vocabulary for inbound calls.
- Embedded Data as the existing carrier for an object id on feedback.

## Open questions for a human

1. Standalone tenants: who creates a Signals tenant and picks its id when there is no app, and how is it
   later matched to a `FeedbackDirectory.id`? Hub lets the caller pick any string.
2. Person key: is `user_id` (the customer's own id, which Hub's docs want hashed) the shared key, or should
   Hub gain a contact id? Contacts are per workspace and a tenant can span workspaces, so a contact id alone
   is ambiguous inside a tenant.
3. "Shared conversation ids": nothing named conversation exists in Hub or the app. Is it `submission_id`,
   a new column on feedback records, or a metadata key?
4. Linking feedback to an object: accept `metadata.embedded_data.<key>` as the join, or add a first-class
   reference to Hub records?
5. Erasure: Hub erases by `user_id` and the app never calls it. Should contact deletion in the app trigger
   erasure in both Hub and Signals, and which service owns that fan-out?
6. Source naming: Hub's glossary owns "Source" for unregistered fields. Rename the Signals concept, or
   redefine Source across all three glossaries with `FeedbackSource` as the registered form?
7. Mirror transport: are Hub's webhooks acceptable as a hint with polling as the truth, or should Hub get
   durable events (outbox), events for enrichment, and events or tombstones for purges first?
8. Tenant discovery for the mirror: Hub cannot list tenants and webhooks are per tenant. Does Signals
   register a webhook per tenant, or does Hub need an instance-level subscription?
9. Browser script: a second script next to js-core, or an extension of js-core, which already detects page
   views and identifies users but sends neither to a server?
10. User-facing name for a Signals tenant in the app, given "tenant" and "feedback directory" are internal
    names and "Feedback Dataset" is defined as a set of Feedback Records.
11. Hub keys: Hub has one instance key and no rate limits. Is Signals expected to match that for
    self-hosters, or to set the per-source key model that Hub later follows?
