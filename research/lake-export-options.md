# Getting signals into the customer's lake: delivery options compared

Research date: 2026-12-01. Ticket: ENG-7638. Status: findings for planning, not a decision.

## Question

What are the proven ways for a multi-tenant service (Rust, ClickHouse, object storage; self-hosted and
cloud) to deliver its data to a customer's Databricks or Snowflake (BigQuery third), and what does each
require from us and from the customer?

## Short answer

- **Every comparable product ships two things first**: files in the customer's bucket, and a loader that
  runs `COPY`/`MERGE` in the customer's warehouse with customer-issued credentials. None of the ones read
  here ships Iceberg or Delta Sharing as its primary route; Snowplow's Lake Loader (Delta and Iceberg) is
  the one open-table-format exception (section 7).
- **Iceberg is the only format that all three engines read in place**, but each reads it with different
  limits, and the limits meet at one point: only **append-only or copy-on-write** tables are portable.
  Databricks does not read v2 position or equality deletes; Snowflake does not read equality deletes
  (section 1.4).
- **`iceberg-rust` (0.11.0) can append and evolve a schema, and nothing else on the write side**: no
  overwrite, no delete files, no row delta, no compaction (section 1.1). That is enough for an append-only
  export; it is not enough for upserts or for erasing one person from a table.
- **ClickHouse can write Iceberg, but as Beta/Experimental**, and its own two doc pages disagree on whether
  catalog-managed tables can be written (section 1.2).
- **Erasure does not propagate in any product read here**. Mixpanel says so outright (section 7). Whatever
  we ship, erasure of the exported copy needs an explicit design (section 9).
- Recommendation (inference, section 10): ship **partitioned Parquet drops with a manifest into the
  customer's bucket** first, shaped as an append-only change log; add **an append-only Iceberg table over
  the same files, committed to the customer's REST catalog** second; expose the same change log through a
  cursor API so dlt/Airbyte work without us building connectors.

## How to read this document

- **Fact** = the cited page or file says it. Vendor docs describe intent, not independently tested
  behaviour. Nothing here was run.
- **Inference** = my reading; always labelled.
- Where a page was summarised by the fetch tool rather than read in full, the claim is as strong as that
  summary. Sources I could not open are listed in "Access limits" at the end.

## 0. What Hub does today

- Hub's only push mechanism is **webhooks**: tenant-owned subscriptions that receive
  `feedback_record.created|updated|deleted` events (`/home/user/hub/GLOSSARY.md` lines 46-48;
  `/home/user/hub/internal/datatypes/event_type.go`), signed per the Standard Webhooks convention
  (`/home/user/hub/internal/service/webhook_sender.go` lines 28-133).
- Hub's only pull mechanism is the paged list API with an opaque **keyset cursor**
  (`/home/user/hub/openapi.yaml` lines 171-178, 3238-3240; `/home/user/hub/pkg/cursor` per
  `/home/user/hub/AGENTS.md` line 8).
- A search of Hub's Go, Markdown and YAML for `parquet`, `s3`, `connector`, `bulk export`, `/export` finds
  nothing: **no file export, no object-storage writer, no warehouse connector** exists to reuse.
- Hub's own API text documents the weakness of paging by `updated_at`: ascending order "still misses a
  write that started before the cursor's position and commits after it" (`/home/user/hub/openapi.yaml`
  lines 136-139). Any Signals cursor export must not repeat that (section 6).

## 1. Apache Iceberg tables in the customer's object storage

### 1.1 Writing from Rust: `iceberg-rust`

Version: crate `iceberg` 0.11.0, published 2026-11-03 (https://crates.io/api/v1/crates/iceberg). The
project states it "has not yet reached version 1.x" and adopts breaking changes
(https://iceberg.apache.org/blog/apache-iceberg-rust-0.10.0-release/).

Support, from the project's implementation status table (https://iceberg.apache.org/status/, Rust column,
which lists Rust at 0.11.0):

| Capability | Rust | Note |
|---|---|---|
| Append data files (v1, v2, v3) | Yes | |
| Overwrite files | **No** | Java, Go, C++ yes |
| Delete files (whole-file delete) | **No** | |
| Row delta | **No** | |
| Rewrite files / rewrite manifests (compaction) | **No** | |
| Write position deletes / equality deletes / deletion vectors | **No** | |
| Update schema | Yes | `update_schema` (add and remove columns) arrived in 0.10 (release post above) |
| Update partition spec | **No** | |
| Expire snapshots | Yes | `ExpireSnapshotsAction`, 0.10 (release post above) |
| REST catalog: create/load/update/drop/rename table | Yes | |
| SQL catalog (Postgres, MySQL, SQLite) | Yes | |
| Storage: S3-compatible, GCS, ADLS, local | Yes | |
| Parquet data files | Yes | ORC and Avro data files: no |

- Catalog crates published at 0.11.0: `iceberg-catalog-rest`, `-glue`, `-sql`, `-hms`
  (https://crates.io/api/v1/crates?q=iceberg-catalog).
- The 0.10 post lists as *future* work "the snapshot validation mechanism to detect write conflicts, laying
  the groundwork for future support of RewriteDataFiles, RowDelta, and Overwrite commit operations"
  (https://iceberg.apache.org/blog/apache-iceberg-rust-0.10.0-release/). Open issues from Sep-Nov 2026 show
  delete and overwrite work in progress, not released
  (https://github.com/apache/iceberg-rust/issues?q=is%3Aissue+is%3Aopen+overwrite+OR+%22position+delete%22).
- Inference: with released `iceberg-rust`, Signals can create a table, append Parquet files in atomic
  commits, add columns, and expire snapshots. It cannot upsert, delete rows, compact small files, or
  rewrite a file to remove one person.

### 1.2 Writing from ClickHouse itself

From ClickHouse's support matrix (https://clickhouse.com/docs/guides/use-cases/data-warehousing/support-matrix):

| Iceberg capability | Maturity | Note |
|---|---|---|
| `SELECT` | GA | |
| `INSERT` | Beta, from 26.2 | needs `allow_insert_into_iceberg = 1` |
| `CREATE TABLE` | Experimental, from 25.7 | Cloud requires Support |
| `DELETE`, `UPDATE` | Beta | v2 tables with Parquet files only; merge-on-read |
| `ALTER TABLE` schema evolution | Beta | |
| Compaction, expire snapshots, remove orphan files | Experimental | separate settings each |
| `MERGE`, copy-on-write | Not supported | |
| v3 tables | Partial | no DELETE/UPDATE/compaction on v3 |

- The matrix lists Glue, Unity, Iceberg REST, Lakekeeper, Nessie, OneLake and BigLake catalogs as
  read/create/insert capable (same page). The "writing data" guide says the opposite: tables "must not be
  managed by a catalog" (https://clickhouse.com/docs/use-cases/data-lake/getting-started/writing-data).
  **The two pages conflict; this needs a test before anyone relies on it.**
- ClickHouse types `Enum`, `LowCardinality` and `UInt8` "are not supported in Iceberg" and must be mapped
  (same guide).
- Delta from ClickHouse: `INSERT` Beta, needs the Delta Kernel; `DELETE/UPDATE/MERGE` not supported; the
  table must already exist (support matrix above).
- ClickHouse can always write plain Parquet: `INSERT INTO FUNCTION s3(..., format=Parquet,
  partition_strategy='hive') PARTITION BY (...)`; rows can only go to new files
  (https://clickhouse.com/docs/sql-reference/table-functions/s3).

### 1.3 Which catalog

| Catalog | What it is | Who can write | Source |
|---|---|---|---|
| Databricks Unity Catalog (Iceberg REST endpoint) | REST catalog at `/api/2.1/unity-catalog/iceberg-rest` | External clients can read **and write managed Iceberg** tables; foreign Iceberg and Delta are read-only through it | https://docs.databricks.com/aws/en/external-access/iceberg |
| Snowflake Open Catalog | Managed Apache Polaris | Internal catalogs: third-party engines and Snowflake read and write. Credential vending on by default. S3, Azure, GCS | https://docs.snowflake.com/user-guide/opencatalog/overview |
| Apache Polaris (self-run) | Open-source Iceberg REST catalog, releases to 1.9.1 | Any REST client | https://polaris.apache.org/ |
| AWS Glue | Named by Snowflake as a REST catalog source and by Databricks as a federation source | | https://docs.snowflake.com/en/user-guide/tables-iceberg-configure-catalog-integration-rest, https://docs.databricks.com/aws/en/iceberg/ |
| Lakekeeper | Rust, Apache-licensed REST catalog "based on iceberg-rust"; S3, ADLS, GCS; OpenFGA authz | Any REST client | https://docs.lakekeeper.io/ |
| No catalog (metadata file pointer) | Reader is pointed at a `metadata.json` | | BigQuery and Snowflake rows below |

Unity Catalog write requirements for an external client: external data access enabled on the metastore;
`EXTERNAL USE SCHEMA` (plus `USE CATALOG`, `USE SCHEMA`, `CREATE TABLE` to create); auth by Databricks PAT
or OAuth; credential vending recommended. Limits: no UUID/Fixed/TIME columns, no table maintenance from
the client, equality-delete commits are rejected, duplicate data files in a snapshot are rejected
(https://docs.databricks.com/aws/en/external-access/iceberg). For managed Iceberg tables, "Unity Catalog
manages lifecycle tasks like snapshot expiration and file compaction" (https://docs.databricks.com/aws/en/iceberg/).

Inference: writing *into the customer's own catalog* (Unity, Open Catalog) removes two of `iceberg-rust`'s
gaps on the Databricks side, because Unity compacts and expires for us. Running *our own* catalog
(Polaris or Lakekeeper) means the customer must federate to it and we own maintenance.

### 1.4 How each engine reads external Iceberg

| | Databricks | Snowflake | BigQuery |
|---|---|---|---|
| Mechanism | "Foreign" Iceberg via Lakehouse Federation; named sources: AWS Glue, Hive metastore, Snowflake Horizon | Catalog integration (REST catalog incl. Glue, Open Catalog, Unity) or metadata files in object storage, plus an external volume | External table pointing at one `metadata.json` URI |
| Access | Read-only, "limited platform support" | Read; write supported only through a remote REST catalog | Read |
| Refresh | `REFRESH FOREIGN TABLE`; time travel only for snapshots already read | Automated refresh syncs DML and schema; object-storage integrations auto-refresh only for Delta | **Manual**: "you must manually update the URI of the JSON metadata file" |
| Row-level deletes | v2 position and equality deletes **not supported**; v3 deletion vectors supported | Equality deletes **not supported**; v2 position deletes and v3 deletion vectors supported | v2 merge-on-read supported with caps; v3 in Preview |
| Credentials | Customer's storage credential in Unity; no credential vending for foreign tables | External volume holds an IAM entity with its own trust relationship; or catalog-vended credentials | BigQuery connection |
| Source | https://docs.databricks.com/aws/en/iceberg/, https://docs.databricks.com/aws/en/external-access/iceberg | https://docs.snowflake.com/en/user-guide/tables-iceberg, https://docs.snowflake.com/en/user-guide/tables-iceberg-configure-catalog-integration-rest | https://docs.cloud.google.com/bigquery/docs/iceberg-external-tables |

- Snowflake also warns that excessive or dangling position deletes "can block table creation and refresh"
  (https://docs.snowflake.com/en/user-guide/tables-iceberg).
- BigQuery's page recommends its "Lakehouse runtime catalog" for data managed by Glue, Unity or Horizon
  instead of the metadata pointer (BigQuery page above). Not investigated further.
- Inference: the intersection of the three readers is **v2, Parquet, append-only or copy-on-write**. An
  export that relies on merge-on-read deletes breaks on Databricks; one that relies on equality deletes
  breaks on Snowflake and is rejected by Unity.

### 1.5 The seven attributes

| | Iceberg in the customer's storage |
|---|---|
| Credentials | Storage: a customer IAM role we assume, or catalog-vended short-lived credentials (Open Catalog on by default; Unity recommended). Catalog: OAuth client or PAT issued by the customer (sources in 1.3). |
| Incremental / exactly-once | Each append is one atomic snapshot commit to the catalog (`updateTable`, status table 1.1). Inference: exactly-once needs our own "batch id already committed" check in snapshot summary properties; `iceberg-rust` has no write-conflict validation yet (0.10 post). |
| Late / corrected data | Append-only plus a dedup view in the warehouse. Upserts are not writable from Rust (1.1) and not portably readable (1.4). |
| Schema evolution | Add column is supported from Rust (0.10). A new property as a new column is an `update_schema` commit; a JSON-string `properties` column needs none. |
| Erasure of one person | Needs a file rewrite (overwrite) plus snapshot expiry: Iceberg only deletes data files "that are no longer needed" when snapshots are expired (https://iceberg.apache.org/docs/latest/maintenance/). Overwrite is not in `iceberg-rust` (1.1). See section 9. |
| Self-hoster burden | High: a catalog (theirs or one more service to run), storage roles, compaction and expiry jobs unless Unity does them. |
| Cost | No vendor fee to us; the customer pays storage and their own query compute. Our cost is writer compute and small-file maintenance. |

## 2. Delta Lake, Delta Sharing, UniForm

- **`delta-rs`**: crate `deltalake` 1.1.2, published 2026-10-17 (https://crates.io/api/v1/crates/deltalake).
  The Delta project's state-of-the-project post (2024) says delta-rs added DELETE, UPDATE, MERGE, OPTIMIZE
  ZORDER, constraints and schema evolution (https://delta.io/blog/state-of-the-project-pt2/). I could not
  retrieve the current feature table (the README links to it, the page 404s), so deletion-vector and
  column-mapping writer support in 1.x is **unverified**.
- **Who reads Delta in place**: Databricks natively. Snowflake through "Delta Direct" (an Iceberg table
  created over Delta files; needs only read access to storage; default refresh interval 30 s; no row
  tracking or CDF; max 1000 commit files per manual refresh)
  (https://docs.snowflake.com/user-guide/tables-iceberg-delta-direct,
  https://docs.snowflake.com/en/sql-reference/sql/create-iceberg-table-delta). Snowflake's older Delta
  *external tables* "will be deprecated in a future release"
  (https://docs.snowflake.com/en/user-guide/tables-external-intro). BigQuery reading Delta: not researched.
- **UniForm** (Iceberg metadata generated for a Delta table) requires the table to be "registered to Unity
  Catalog", column mapping, and "Writes to the table must use Databricks Runtime 14.3 LTS or above";
  metadata generation is asynchronous; deletion vectors cannot be enabled; Iceberg access is read-only
  (https://docs.databricks.com/aws/en/delta/uniform). Inference: UniForm is a Databricks-side feature, not
  something a `delta-rs` writer gets; it does not give us one write for two formats.
- **Delta Sharing as provider**: the protocol is a REST API with bearer tokens; the server either returns
  pre-signed URLs per data file or issues temporary cloud credentials
  (https://github.com/delta-io/delta-sharing/blob/main/PROTOCOL.md). Databricks recipients can import a
  provider from a credential file into Unity Catalog; rotating that credential needs a REST `PATCH`
  (https://docs.databricks.com/aws/en/delta-sharing/manage-provider). Snowflake is listed as a recipient
  *as an Iceberg client* via a catalog integration, with manual or auto refresh
  (https://docs.databricks.com/aws/en/delta-sharing/read-data-open). Databricks states its docs "do not
  cover instructions for setting up your own OpenSharing server"
  (https://docs.databricks.com/aws/en/delta-sharing/).
  - Inference: with Delta Sharing the data stays in *our* storage and we hold the storage credentials; the
    customer queries it remotely. That is the opposite of "your data in your lake", it makes us a
    permanent query-path dependency, and a self-hoster must expose a sharing server to their warehouse.

| | Delta table in customer storage (`delta-rs`) | Delta Sharing (we are provider) |
|---|---|---|
| Credentials | Customer IAM role we assume | We hold storage; recipient holds a bearer token or OIDC federation |
| Incremental / exactly-once | Atomic log commits | Recipient reads versions; nothing to load |
| Late / corrected | MERGE exists in delta-rs (2024 post); reader support for the resulting features varies | Same table, read live |
| Schema evolution | Supported per 2024 post | Follows the table |
| Erasure | Delete plus vacuum on our side; inference | Immediate on our side, since no copy exists; inference |
| Self-hoster burden | Medium: no catalog needed, but compaction/vacuum jobs | High: public endpoint, token lifecycle |
| Cost | Customer storage and compute | Our storage and egress; inference |

## 3. Snowflake-native routes

| Route | How it works | Credentials | Delivery semantics | Cost | Source |
|---|---|---|---|---|---|
| External stage + **Snowpipe** auto-ingest | Customer creates a stage over their bucket and a pipe with `AUTO_INGEST = TRUE`; storage events (SQS/SNS/EventBridge) trigger loads | **Storage integration**: Snowflake has one IAM user per account; the customer's AWS admin creates the role and trust policy with an external ID; temporary credentials cached at most 60 minutes | Load metadata kept **14 days** per pipe, matched on path and file name; a re-staged file after expiry "can duplicate data"; no ordering guarantee | "a fixed number of credits per GB", no warehouse | https://docs.snowflake.com/en/user-guide/data-load-snowpipe-intro, https://docs.snowflake.com/en/user-guide/data-load-s3-config-storage-integration |
| **Snowpipe Streaming** (high-performance) | We push rows over SDK or REST into a PIPE | Customer-issued Snowflake identity for us | Named channels with offset tokens for ordered, exactly-once ingestion per channel (search summary of Snowflake's engineering blog; not read in full); insert-only | "Charged per uncompressed gigabyte" of input | https://docs.snowflake.com/en/release-notes/2025/other/2025-09-23-snowpipe-streaming-high-performance-architecture, https://www.snowflake.com/en/engineering-blog/next-gen-snowpipe-streaming-architecture, https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-high-performance-cost |
| **External tables** | Read-only table over staged files; every row is a `VALUE` VARIANT; virtual columns | Stage / storage integration | Refresh by storage notifications | Slower than native; materialized views need Enterprise | https://docs.snowflake.com/en/user-guide/tables-external-intro |
| **Iceberg / Parquet Direct** | Snowflake's own recommended replacement for external tables over Parquet (Parquet Direct is preview) | External volume | See section 1.4 | | https://docs.snowflake.com/en/user-guide/tables-external-intro |
| **Native SDK for Connectors** | "discontinued and is no longer available"; Snowflake points to the Native App Framework or Openflow | | | | https://docs.snowflake.com/en/developer-guide/native-apps/connector-sdk/about-connector-sdk |
| **Openflow** | Snowflake's NiFi-based integration service, Snowflake-run or BYOC, GA; ~25 listed connectors; the page does not say third parties can publish one | | | | https://docs.snowflake.com/en/user-guide/data-integration/openflow/about |

- Snowpipe schema evolution works with `MATCH_BY_COLUMN_NAME`, adding columns as they appear in files
  (Snowpipe intro above).
- Snowpipe Streaming SDKs are Java, Python, Node.js (C++ listed in docs navigation) over a shared Rust
  core, plus a REST API; there is no public Rust SDK
  (https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-high-performance-overview
  and the search summary of the engineering blog above). Inference: from Rust we would use the REST API.
- Late/corrected data: Snowpipe and Streaming are insert-only; corrections need a `MERGE` task or dedup
  view the customer owns. Erasure: the customer deletes in Snowflake; nothing propagates. Both inference.
- Self-hoster burden: Snowpipe over a bucket needs nothing from us beyond writing files. Snowpipe
  Streaming needs outbound network from the self-hosted Signals to Snowflake and a key to manage. Inference.

## 4. Databricks-native routes

| Route | How it works | Semantics | Source |
|---|---|---|---|
| **Auto Loader** over Parquet/JSON drops | `cloudFiles` streaming source over S3, ADLS, GCS or UC volumes; JSON, CSV, Parquet, Avro, ORC | File state in a RocksDB checkpoint "ensures that data is processed exactly once"; detects schema drift and rescues unexpected data; **no ordering guarantee**; file-notification mode recommended over directory listing | https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/ |
| **Lakeflow Connect managed connectors** | Built and run by Databricks for enterprise apps and databases | Not something a vendor ships | https://docs.databricks.com/aws/en/ingestion/overview |
| **Community connectors** | "open-source, built and maintained by the community, and not backed by Databricks SLAs" | The page implies community registration but does not describe publishing | same |
| **Ingestion partners / Partner Connect** | Databricks "validates various third-party integrations"; Partner Connect is a UI for featured partners | A partnership, not a mechanism | same |
| **Zerobus Ingest** | Push API (gRPC SDKs incl. **Rust**, plus REST, OTLP, Kafka-compatible) writing straight to Unity Catalog managed Delta tables; records validated against the table schema; billed on the Jobs Serverless SKU | The page does not state at-least-once or exactly-once | https://docs.databricks.com/aws/en/ingestion/zerobus-overview |
| **`COPY INTO` + `MERGE` via SQL warehouse** | What PostHog does (section 7) | Needs a running SQL warehouse and a service principal | https://posthog.com/docs/cdp/batch-exports/databricks |
| **Write managed Iceberg through Unity's REST catalog** | Section 1.3 | Unity runs compaction and expiry | https://docs.databricks.com/aws/en/external-access/iceberg |

- Credentials: Auto Loader reads with the customer's own storage credential, so we hold only a write role
  on the bucket. Zerobus and `COPY INTO` need a customer-issued service principal. Inference from the
  pages above; PostHog supports only service-principal OAuth M2M (PostHog Databricks page).
- Late/corrected data and erasure: same as Snowflake; the customer's pipeline merges and deletes. Inference.

## 5. Plain partitioned Parquet (or JSONL) drops with a manifest

Precedents:

- PostHog S3 export: Parquet or JSONL; key prefix templated by `{year}/{month}/{day}/{hour}` and
  `{table}`; when output spans several files it writes `manifest.json` last, listing every key "so you can
  tell when the export is complete"; IAM role assumption with an `sts:ExternalId` is recommended over
  stored access keys; S3-compatible targets need access keys (https://posthog.com/docs/cdp/batch-exports/s3).
- Mixpanel: date-partitioned `<BUCKET>/<PROJECT>/mp_master_event/<Y>/<M>/<D>/`; late data arrives as
  additional files (https://docs.mixpanel.com/docs/data-pipelines/json-pipelines).
- Medallia: scheduled data files with accompanying control files, `my_export_20190813.csv` plus `.ctl`
  (search summary of https://docs.medallia.com/medallia-experience-cloud/integration/integrations/exporters).
- Qualtrics: workflow loader tasks to SFTP and Amazon S3; Snowflake only as an *extractor* (search summary
  of https://www.qualtrics.com/support/survey-platform/actions-page/etl-workflows/using-actions-tasks-to-build-etl-workflows/).

How each warehouse picks the files up: Snowpipe auto-ingest (section 3), Auto Loader (section 4), BigQuery
load jobs from Cloud Storage in Parquet or the BigQuery Data Transfer Service for scheduled loads
(https://docs.cloud.google.com/bigquery/docs/loading-data).

| | Parquet drops |
|---|---|
| Credentials | We hold a write-only role on one prefix (assumed role with external ID; keys for S3-compatible). The warehouse reads with the customer's own integration. We hold **no warehouse credential**. |
| Incremental / exactly-once | Files are immutable and uniquely named; the loader dedups by file name (Snowpipe 14-day window, Auto Loader checkpoint). Inference: we get effective exactly-once if a batch's file names are deterministic and the manifest is written last. |
| Late / corrected data | Append a new row version; the customer's view or `MERGE` picks the latest. PostHog partitions by **ingestion time, not event time**, precisely so late events are not missed (https://posthog.com/docs/cdp/batch-exports). |
| Schema evolution | Parquet files carry their schema; Snowpipe (`MATCH_BY_COLUMN_NAME`) and Auto Loader add columns. With a JSON `properties` column, a new property changes nothing. |
| Erasure | We can rewrite or delete our files; rows already loaded into the warehouse are out of our reach. Section 9. |
| Self-hoster burden | Lowest: any S3-compatible bucket, no catalog, no outbound call to a warehouse. |
| Cost | Storage and PUT requests; the customer pays Snowpipe per GB or Auto Loader compute. |

Limit, as inference: files are not a table. Without Iceberg metadata a reader cannot get a consistent
snapshot, and a query engine must list the prefix. That is what the second step (section 10) adds.

## 6. Being a source for ELT tools, or a bulk export API

| Tool | What we would build | Who runs it | Notes | Source |
|---|---|---|---|---|
| **Airbyte** | A declarative YAML connector (Connector Builder / Low-Code CDK) or Python CDK | Airbyte, or the customer's Airbyte | Publishing is a contribution to the Marketplace; no Rust path | https://docs.airbyte.com/platform/connector-development/ |
| **Fivetran** | Connector SDK is Python and deploys a *customer's* custom connector on Fivetran's runtime; the page describes no vendor-publishing route | Fivetran | Priced by Monthly Active Rows; deletes and soft deletes must be coded and need primary keys; no History Mode | https://fivetran.com/docs/connector-sdk |
| **dlt** | Nothing, if our API has a cursor field the server can filter on, returned in order | The customer | Incremental needs a cursor field (`updated_at`-like) accepted as a filter; merge needs a primary key | https://dlthub.com/docs/general-usage/incremental/cursor |

- User complaints about this route are about price. Fivetran moved MAR tiering from account level to
  connection level in March 2025 (https://fivetran.com/docs/core-concepts/usage-based-pricing/pricing-updates/2025-pricing-faq);
  third-party (competitor) write-ups report cost spikes for many-connector accounts
  (https://meltano.com/blog/the-hidden-business-cost-of-row-based-etl-pricing-when-growth-becomes-a-liability).
  Treat the anecdotes as competitor marketing.
- PostHog publishes a page on using Fivetran/Airbyte with PostHog alongside its own batch exports
  (https://posthog.com/docs/data-pipelines/fivetran-airbyte); content not read.
- A cursor API must order by something that only moves forward and is assigned at commit, not by a
  client-visible `updated_at`: Hub documents exactly this miss (`/home/user/hub/openapi.yaml` lines
  136-139). Inference: page by an ingestion sequence (the same change log as section 5), and expose
  deletions as tombstone rows so dlt/Airbyte can propagate them.

| | ELT source / cursor API |
|---|---|
| Credentials | Customer holds a Signals API key; the ELT tool holds warehouse credentials. We hold nothing. |
| Incremental / exactly-once | At-least-once with primary-key merge in the tool. |
| Late / corrected | Natural: every change is a new change-log entry. |
| Schema evolution | Tool-specific. |
| Erasure | Only if we emit tombstones *and* the tool applies deletes (Fivetran: must be coded). |
| Self-hoster burden | None for us; the customer runs or buys the tool. |
| Cost | API egress for us; MAR or compute for the customer. |

## 7. How comparable products deliver

| Product | Mechanisms | Table design | Deliveries, corrections, deletions | Source |
|---|---|---|---|---|
| **PostHog** batch exports | S3, Azure Blob, Snowflake, BigQuery, Databricks, Postgres, Redshift, on a schedule (5 min to weekly). Snowflake: key pair or password, stages files in internal table stages; warehouse must already be running. Databricks: OAuth M2M service principal, Unity Catalog, temp volume + `COPY INTO`, `MERGE` for mutable models | **One wide `events` table**: `uuid`, `event`, `properties` VARIANT, `person_properties` VARIANT, `distinct_id`, `timestamp`, ingestion timestamp. Separate mutable `persons` and `sessions` models merged by version. S3 Parquet stores `properties` as a JSON string | Runs are windowed by ingestion time. Duplicates possible; "PostHog recommends de-duplicating in the destination"; overlapping backfills duplicate. Snowflake: new fields "are not automatically added"; Databricks: auto schema evolution, columns never removed | https://posthog.com/docs/cdp/batch-exports, https://posthog.com/docs/cdp/batch-exports/snowflake, https://posthog.com/docs/cdp/batch-exports/databricks, https://posthog.com/docs/cdp/batch-exports/s3 |
| **Segment** warehouses | Loader into the warehouse (`COPY INTO` on Snowflake) | **Table per event name** plus `tracks`, `identifies`, `users`, `pages`...; **each property a column**; nested objects flattened with underscores; arrays stringified; type fixed by first value; strings cut at 512 chars | `uuid` used to prevent duplicates; `users` upserted. Fixing a type needs Segment support | https://www.twilio.com/docs/segment/connections/storage/warehouses/schema.md |
| **RudderStack** | Loader | Same shape: table per `track` event, properties as columns, nested keys prefixed | Values that cannot be cast become NULL and go to a `rudder_discards` table | https://www.rudderstack.com/docs/destinations/warehouse-destinations/warehouse-schema/ |
| **Snowplow** | Snowflake Streaming Loader (Snowpipe Streaming, "seconds, as opposed to minutes", no EMR); **Lake Loader** writing Delta or Iceberg (Glue or REST catalog; tested with Open Catalog, Horizon, Unity, BigLake), a Docker image with an internal Spark, default 5-minute commit window | Single "Events table" (architecture diagram) | Lake Loader: longer windows give larger files and can make `OPTIMIZE` unnecessary | https://docs.snowplow.io/docs/api-reference/loaders-storage-targets/snowflake-streaming-loader/, https://docs.snowplow.io/docs/api-reference/loaders-storage-targets/lake-loader/ |
| **Amplitude** | Loads into the customer's Snowflake; key-pair auth only; best-effort interval | One `EVENTS_{project}` table with `event_properties`, `user_properties`, `group_properties` as VARIANT, plus a `MERGE_IDS` table for identity merges | Dedup not described; `uuid` is the row id | https://amplitude.com/docs/data/destination-catalog/snowflake |
| **Mixpanel** Data Pipelines | S3/GCS/Azure files, BigQuery, Snowflake, Databricks, Redshift Spectrum; hourly or daily; paid add-on | Top-level ids and time plus a `properties` JSON column; profiles table replaced each run; identity-mapping table | Late data appended as new files; "**GDPR deletions do not automatically cascade** deletions to data warehouses via pipelines" | https://docs.mixpanel.com/docs/data-pipelines, https://docs.mixpanel.com/docs/data-pipelines/json-pipelines |
| **Qualtrics** | No native warehouse loader found; S3/SFTP loader tasks and the Response Export API; third-party connectors (Fivetran, Estuary, dlt) fill the gap | n/a | | section 5 sources; https://dlthub.com/context/pipeline/qualtrics-to-snowflake |
| **Medallia** | Scheduled file exports with control files; its Tableau connector end-of-life notice recommends "integrating Medallia Experience Cloud with a data warehouse solution (e.g., Snowflake or Databricks)" | n/a | | search summaries of https://docs.medallia.com/medallia-experience-cloud/integration/integrations/exporters and https://docs.medallia.com/medallia-experience-cloud/release-notes/medallia-experience-cloud-release-notes/tableau-connector-end-of-life-notice |
| **Hightouch / Census** (reverse) | They read *from* the warehouse and push to tools, including into Qualtrics and Medallia | Hightouch Events also lands a Segment-style schema | Shows the CX suites are treated as destinations of warehouse data, not sources | https://hightouch.com/integrations/snowflake-to-qualtrics, https://hightouch.com/integrations/snowflake-to-medallia, https://docs.hightouch.com/events/warehouses/schema (not read) |

What users run into, from the vendors' own error and status pages:

- **Column explosion in the table-per-event, property-per-column design.** Segment documents hard
  failures at 1,600 columns (Redshift, Postgres), 10,000 (BigQuery) and 4,096 columns per `COPY` on
  Snowflake (`column '$4097' does not exist`), caused by "a column for each property in a collection"
  (https://www.twilio.com/docs/segment/connections/storage/warehouses/warehouse-errors.md). A Segment
  community thread asks for JSON columns in Snowflake "instead of flattening"
  (https://community.segment.com/product-q-a-66/integrating-json-type-columns-to-snowflake-instead-of-flattening-209, title only).
- **Type pinned by the first value.** Segment needs support to fix it; RudderStack silently nulls and
  discards (rows above).
- **Direct loaders depend on the customer's warehouse state.** PostHog exports fail with a non-retryable
  error when the Snowflake or Databricks warehouse is suspended (PostHog Snowflake and Databricks pages);
  PostHog had a Snowflake-specific batch-export incident in April 2025
  (https://status.posthog.com/incidents/cyzpl2hwhjzy).
- **Duplicates are the customer's problem** (PostHog) and **deletions do not propagate** (Mixpanel).
- **Qualtrics customers build it themselves**: a community thread titled "Looking for ideas on how others
  have copied data in Qualtrics to Snowflake" exists
  (https://community.qualtrics.com/integrations-11/looking-for-ideas-on-how-others-have-copyied-data-in-qualtrics-to-snowflake-32453);
  the page returned 404 to my fetch, so only the title and a search summary (Export API payload and volume
  limits) are evidence.
- I searched for user threads complaining about PostHog batch exports and found none; that is absence of a
  search hit, not absence of complaints.

## 8. Table design

What the evidence supports:

- Two designs exist. **Wide table with a semi-structured properties column** (PostHog, Amplitude,
  Mixpanel, Snowplow) and **table per event type with a column per property** (Segment, RudderStack,
  Hightouch Events). Only the second has documented hard failures (section 7).
- `VARIANT` is native in Snowflake and, from Databricks Runtime 15.3, in Databricks; PostHog offers
  `STRING` as the fallback (https://posthog.com/docs/cdp/batch-exports/databricks). In Parquet files
  PostHog writes JSON-encoded strings (https://posthog.com/docs/cdp/batch-exports/s3).
- Unity rejects UUID, Fixed and TIME columns from external Iceberg writers (section 1.3); ClickHouse
  `Enum`, `LowCardinality` and `UInt8` do not map to Iceberg (section 1.2).

Proposed export shape (all inference):

1. `signals` - one wide, append-only table. Stable typed columns for what every signal has (tenant,
   signal id, signal type, object type, object id, person key, occurred_at, ingested_at, source, the
   enrichment outputs), and `properties` as a JSON **string** in Parquet, which each warehouse casts to
   `VARIANT`/`JSON` in a view we ship. Plus change-log columns: `_seq` (monotonic per tenant),
   `_op` (`upsert` | `delete`), `_version`. Partition by `ingested_at` day, never by event time
   (PostHog's reason, section 5). Strings instead of UUID types.
2. `objects` - latest state per (object type, object id), also emitted as change-log rows.
3. `identity_links` - one row per link with `_op`, so a merge or unmerge is an appended fact, as Amplitude
   does with `MERGE_IDS` (section 7).
4. `signals_current` etc. - **views**, not tables: latest `_version` per key where `_op != 'delete'`.
   Shipped as SQL for Snowflake, Databricks and BigQuery.

A per-object "feature" table for a customer's own model or an LLM agent (inference; the sibling note
`/home/user/signals/research/cx-landscape-actionable-theydo-journeytrack.md` already proposes "an
entity-level feature table for the customer's own models"):

- Grain: one row per (object type, object id, `as_of` timestamp). `as_of` makes it point-in-time correct,
  so a model trained on it never sees data from after the label.
- Columns, long-lived and typed: counts of signals by type over fixed windows (7/30/90 days), recency of
  the last signal of each type, durations between key signals, last and mean sentiment/emotion scores,
  open-issue flags, the linked person's and account's keys for joining to operational data.
- An `evidence` column (JSON string): the ids and short texts of the handful of signals behind the row, so
  an LLM agent can read why and cite it.
- A `feature_schema_version` column; new features are new columns (additive only).
- Deliver it as a fourth table through the same mechanism. Whether Signals computes it or ships it as a
  dbt-style SQL model over `signals` for the customer to run in their warehouse is a human decision
  (section 10).

## 9. Erasure of one person in the exported copy

Facts:

- No product read here propagates deletions to the warehouse; Mixpanel says customers "will need to
  implement a process to delete the corresponding user and event data"
  (https://docs.mixpanel.com/docs/data-pipelines/json-pipelines).
- In Iceberg, a deleted row's file is only physically removed once the snapshots that reference it are
  expired (https://iceberg.apache.org/docs/latest/maintenance/).
- `iceberg-rust` cannot rewrite or delete files (section 1.1). Databricks does not read v2 delete files;
  Snowflake does not read equality deletes (section 1.4).
- Hub has a per-user delete operation (`delete-feedback-records-by-user`,
  `/home/user/hub/openapi.yaml` line 482) and announces deletes as webhook events (section 0).

Options (inference):

| Option | Works with | Weakness |
|---|---|---|
| A. **Tombstone rows** (`_op = 'delete'` for each affected key, or one `person_erased` record) in the change log; the customer's view hides them and a documented job hard-deletes | Every mechanism | The exported files still hold the person's data until rewritten |
| B. **Rewrite affected files** in the customer's bucket and delete the originals | Parquet drops (we own the layout); Iceberg only once `iceberg-rust` ships overwrite | Does not reach rows already loaded by Snowpipe/Auto Loader |
| C. **Short retention on the drop prefix** (bucket lifecycle rule) so files vanish after the loader has taken them | Parquet drops feeding a warehouse | Not possible when the files *are* the table (Iceberg) |
| D. **Keep direct identifiers out of the export**; export a pseudonymous person key and let erasure delete the key mapping | Everything | Free-text feedback can still identify a person |

A plus C is what the append-only first step can honestly offer; B becomes necessary for the Iceberg step.

## 10. Recommendation (inference)

**Ship first: partitioned Parquet drops with a manifest, into a bucket the customer owns.**

- It is what the comparable products all ship (section 7) and the only route that needs no warehouse
  credential, no catalog and no outbound call from a self-hosted install (section 5).
- All three warehouses have a documented, vendor-supported loader for it: Snowpipe auto-ingest, Auto
  Loader, BigQuery load jobs (sections 3, 4, 5).
- It can be written from Rust with no pre-1.0 dependency on the commit path, or straight from ClickHouse
  with `INSERT INTO FUNCTION s3` (section 1.2).
- Shape it as the append-only change log of section 8 from day one. Then the same files serve the second
  step and the cursor API, and late data, corrections, identity merges and erasure are all "one more
  appended row".
- Ship with it: the manifest written last, deterministic file names per batch, role-assumption with an
  external ID, and copy-paste setup plus dedup-view SQL for Snowflake, Databricks and BigQuery.

**Add second: an append-only Iceberg table over those same Parquet files, committed through the
customer's REST catalog with `iceberg-rust`.**

- Append, schema add-column and REST catalog are the parts of `iceberg-rust` that exist (section 1.1), and
  append-only is the only Iceberg shape all three engines read (section 1.4).
- Target Unity Catalog's REST endpoint (managed Iceberg, Unity does maintenance) and Snowflake Open
  Catalog / any Polaris-compatible REST catalog first (section 1.3). This makes the data a queryable table
  with no loader, which is the "data in your own lake" positioning.
- Gate it on a spike: commit from `iceberg-rust` 0.11 to a Unity managed Iceberg table and to Open Catalog,
  read from Databricks, Snowflake and BigQuery, and measure small-file growth.

**Cheap third: the cursor change-log API**, which makes dlt work with no connector and gives Airbyte users
a declarative YAML path (section 6). Hub's keyset cursor package is prior art (section 0).

**Avoid, for the first release:**

- Table-per-signal-type with a column per property (documented hard limits, section 7).
- Merge-on-read upserts or deletes in Iceberg (not writable from Rust; not readable on Databricks v2;
  equality deletes unreadable on Snowflake and rejected by Unity; sections 1.1, 1.3, 1.4).
- ClickHouse as the Iceberg writer (Beta/Experimental, contradictory docs on catalogs, section 1.2).
- Delta Sharing as provider and "delta-rs plus UniForm" (data stays with us; UniForm needs Databricks
  writers; section 2).
- The Snowflake Native SDK for Connectors (discontinued, section 3).
- Direct warehouse loaders (`COPY`/`MERGE` with customer warehouse credentials) as the *first* thing: they
  are one integration per warehouse, hold the most sensitive credential, and fail when the warehouse is
  suspended (section 7). They are a reasonable later convenience.
- Building Fivetran or Airbyte connectors ourselves before a customer asks (section 6).

**Questions that need a human decision:**

1. Is "files in your bucket plus a documented Snowpipe/Auto Loader setup" enough to claim "into your
   Databricks or Snowflake" at first release, or must a table appear with no customer-side pipeline? The
   second answer pulls the Iceberg step into release one.
2. What do we promise about erasure of the exported copy: tombstones the customer must act on, file
   rewrite in the bucket, or both? Should direct identifiers be exportable at all (section 9)?
3. Corrections: is append-only plus a "current" view acceptable to customers, or is a true upserted table
   required? The second needs either a loader that runs `MERGE` in their warehouse or waiting for
   `iceberg-rust` row deltas.
4. Whose catalog for Iceberg: only the customer's (Unity, Open Catalog, Glue), or do we also bundle one
   (Lakekeeper/Polaris) for self-hosters without a catalog, and then own compaction and expiry?
5. Which clouds at first release: S3 only, or also ADLS and GCS? BigQuery customers need GCS or a transfer.
6. Does the writer live in the Rust service (Arrow/Parquet) or in ClickHouse (`INSERT INTO FUNCTION s3`)?
   The second is less code but couples export batches to ClickHouse settings and credentials.
7. Is the feature table computed by Signals and exported, or shipped as SQL the customer runs over
   `signals`? Who owns feature definitions?
8. Delivery latency target: hourly batches are the norm (section 7). Seconds would mean Snowpipe Streaming
   and Zerobus, which are two more integrations.
9. Is export part of the open-source self-hosted build or a paid feature (Mixpanel sells it as an add-on,
   section 7)?

## Open technical questions (not answered by this research)

- Does ClickHouse 26.x actually insert into a REST-catalog-managed Iceberg table? The docs conflict (1.2).
- Can an external engine write Snowflake-managed Iceberg tables through Horizon's REST endpoint, as it can
  with Unity? Not researched.
- Current `delta-rs` 1.x writer support for deletion vectors and column mapping (section 2).
- Whether Databricks can federate to an arbitrary Iceberg REST catalog (only Glue, Hive metastore and
  Snowflake Horizon are named on the page read, section 1.4).
- BigQuery reading Delta, and BigQuery's "Lakehouse runtime catalog" route.
- Snowpipe Streaming exactly-once details and current per-GB rate (only a release note, a cost page without
  a number, and a search summary were available).
- Whether `iceberg-rust` can register *existing* Parquet files (add-files) rather than writing through its
  own writer; relevant to reusing the step-one files unchanged.

## Access limits

- `segment.com/docs` returned 403; the Twilio-hosted mirror of the same docs was used.
- `docs.medallia.com` delivery-methods page did not render ("unsupported browser"); Medallia facts come
  from search summaries of its docs.
- Qualtrics community thread and one Qualtrics support URL returned 404; Qualtrics facts come from search
  summaries of its support pages.
- No release post exists yet for `iceberg-rust` 0.11.0; capability claims rest on the project status table
  and the 0.10.0 post.
- The `delta-rs` feature table URL returned 404.
- Several Snowflake Snowpipe Streaming sub-pages returned 404 under the URLs tried.
- WebSearch is US-only and its summaries are model-written; claims resting only on a search summary are
  marked as such.
