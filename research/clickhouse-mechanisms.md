# ClickHouse mechanisms for isolation, deduplication, erasure and identity

Research for ENG-7635. Read on 2026-12-01. ClickHouse was at release 26.11 (2026-11-24); 26.8 and 26.3 are the current LTS lines ([changelog 2026][cl26]).

## How to read this file

- **Fact** lines carry a source link. Version numbers are the release that introduced or changed the feature.
- **Inference** lines are my reading of the facts for Signals. They are marked and are not sourced.
- **Measure** lines name what no document can settle.
- "Cloud-only" means ClickHouse Cloud. "OSS" means the self-hosted server.

### Source limits

- ClickHouse docs and changelogs were read as raw Markdown from clickhouse.com, so quotes from them are exact.
- PostHog handbook and blog pages refused direct download (HTTP 403). They were read through a fetch tool that summarises pages. Quotes from them are short and may be paraphrased by that tool. Two PostHog pages downloaded directly: [operations][ph-ops] and [queries][ph-queries].
- The HogQL printer source code was not read. The claims about it come from the PostHog handbook.
- Propel's access-policy docs returned an empty page. Propel is not covered.
- No published work on OCEL in ClickHouse was found. See section 5.

---

## 1. Tenant isolation for untrusted SQL

### 1.1 Row policies

Facts:

- A row policy is "a filter used to determine which rows a user can read from a table". It behaves like an extra `WHERE` on every query ([CREATE ROW POLICY][rowpol]).
- "Row policies make sense only for users with readonly access. If a user can modify a table or copy partitions between tables, it defeats the restrictions of row policies." ([CREATE ROW POLICY][rowpol])
- Policies are permissive (combined with `OR`) by default. `AS RESTRICTIVE` policies are combined with `AND` ([CREATE ROW POLICY][rowpol]).
- A user to whom no policy applies sees every row, because `users_without_row_policies_can_read_rows` defaults to `true`. `throw_on_unmatched_row_policies` (added in 26.2, default `false`) raises an error instead ([access_control_improvements][aci], [PR 95014][pr95014]).
- Policies match the user's *enabled* roles, so `SET ROLE` changes which policies apply ([CREATE ROW POLICY][rowpol]). `readonly` does not block `SET ROLE` unless `readonly_restricts_set_role` is turned on; it defaults to `false` ([access_control_improvements][aci]).
- A materialized view or `Buffer` table does **not** inherit the row policies of its target table. For a `SQL SECURITY DEFINER` view the policy "is evaluated for a different user than the one running the read". Policies must be defined on the table the user queries ([CREATE ROW POLICY][rowpol]).
- A `Distributed` table cannot apply a policy to the remote read. Queries are rejected with `ILLEGAL_PREWHERE`; define the policy on the local tables. With `serialize_query_plan = 1` the remote server "does not apply its own row policies" ([CREATE ROW POLICY][rowpol]).
- A policy on a `Join` table makes `JOIN` and `joinGet` against it fail with `ACCESS_DENIED` ([CREATE ROW POLICY][rowpol]).
- With `ReplacingMergeTree`, the setting `apply_row_policy_after_final` was added in 25.12 and enabled by default in 26.2, so the policy is applied after `FINAL` ([changelog 2025][cl25], [PR 97279][pr97279]).
- The policy condition can read a custom setting: `USING tenant_id = getSetting('SQL_tenant_id')`. Custom settings need a prefix listed in `custom_settings_prefixes`. In Cloud the prefix is fixed to `SQL_` ([custom settings][qlevel], [custom_settings_prefixes][customprefix]).

### 1.2 Documented row-policy bypasses

All fixed in 2026. The changelog for 2026 mentions row policies 77 times; 2025 mentions them 3 times ([changelog 2026][cl26], [changelog 2025][cl25]).

| Fixed in | Bypass | Source |
| - | - | - |
| 26.3 | `loop(table)` read all rows "even when a direct SELECT returned zero rows" | [PR 97682][pr97682] |
| 26.7 | `DESCRIBE loop(...)` disclosed a table's columns without `SHOW COLUMNS` | [PR 108624][pr108624] |
| 26.8 | `mergeTreeIndex` exposed primary-key and minmax values of hidden rows | [PR 115304][pr115304] |
| 26.8 | Policy "silently ignored" on tables that read from remote servers | [PR 112326][pr112326] |
| 26.9 | `Alias` tables ignored the policies of their target | [PR 116290][pr116290] |
| 26.9 | `mergeTreeTextIndex` bypassed policies | [PR 119032][pr119032] |
| 26.10 | Policy on a `Set` table "was accepted but never applied" | [PR 120312][pr120312] |
| 26.10 | `JOIN` with `EmbeddedRocksDB`, `KeeperMap`, `Redis` (old analyzer) and `joinGet` ignored the policy | [PR 121398][pr121398] |
| 26.10 | Policies on `Memory` tables ignored when reading from a serialized plan | [PR 122503][pr122503] |
| 26.11 | An authenticated user could forge a scalar-subquery result used in a policy by sending a `Scalar` packet | [PR 125495][pr125495] |

### 1.3 Settings, `readonly` and constraints

Facts:

- `readonly = 1` allows reads and `USE`. It refuses writes, DDL, access management, and `SET`. `readonly = 2` also allows `SET`, `CREATE TEMPORARY TABLE` and `RESTORE`, so "`readonly = 2` does not by itself stop a session from writing" ([permissions for queries][perm]).
- "`BACKUP` is not restricted by `readonly` at any value" ([permissions for queries][perm]).
- Over HTTP, a non-`POST` request runs with `readonly = 2` when the effective value would be 0 ([permissions for queries][perm]).
- Settings constraints are `min`, `max`, `readonly`/`const` and `changeable_in_readonly`. `changeable_in_readonly` lets a user change one setting within its range under `readonly = 1` ([constraints on settings][constraints]).
- The docs warn: "Don't mark `readonly` itself as `changeable_in_readonly`" ([constraints on settings][constraints]).
- `additional_table_filters` is a setting that adds a filter per table. "Filters keyed on a table read through a view with `SQL SECURITY DEFINER` or `NONE` are not applied inside the view." ([additional_* settings][additional])

Documented bypasses of settings limits (all fixed in 2026):

| Fixed in | Bypass | Source |
| - | - | - |
| 26.8 | `SET <name> = DEFAULT` skipped constraints; "a session could leave readonly mode with `SET readonly = DEFAULT`" | [PR 115334][pr115334] |
| 26.9 | A `SETTINGS` clause in a subquery, CTE or view "could leave `readonly` mode or override a `CONST`, `MIN`, or `MAX` constraint such as `additional_table_filters`, breaking row-level isolation" | [PR 115397][pr115397] |
| 26.11 | Leftovers of the same bug (`use_query_cache` in a subquery) | [PR 118822][pr118822] |
| 26.9 | `analyzer_inline_views` let a user read a view without a grant on it | [PR 117555][pr117555] |
| 26.9 | `getServerSetting`, `getMergeTreeSetting`, `getMacro` returned system-table values without a grant | [PR 117551][pr117551] |
| 26.10 | `PARALLEL WITH`, `EXECUTE AS` and the `QueryRunner` engine "defeated the `readonly` and `allow_ddl` settings" | [PR 119848][pr119848] |

### 1.4 Time, memory and row limits

Facts:

- "ClickHouse generally checks the restrictions only after data parts have been fully processed", so a limit can be exceeded while a part is processed. Limits apply per server in a distributed query ([query complexity][qc]).
- `max_execution_time`: "The timeout is checked and the query can stop only in designated places". It "cannot stop during merging of aggregation states, nor during most of query analysis", and "the actual run time will be higher than the value of this setting" ([max_execution_* settings][maxexec]).
- `max_result_rows`: the query stops after a block, "but it will not cut the last block of the result, therefore the result size can be larger than the threshold" ([max_result_* settings][maxres]).
- `max_memory_usage` limits one query on one server. `max_memory_usage_for_user` limits all of a user's queries on one server ([query complexity][qc]).
- Overflow modes are `throw` (default) and `break`, which returns a partial result ([query complexity][qc]).
- Quotas limit a set of queries over a time interval (queries, errors, result rows, read rows, execution time) and count resources on all remote servers. In Cloud they must be created with DDL ([quotas][quotas]).
- Workloads limit concurrency and CPU per workload. SQL syntax arrived in 24.11; query-slot scheduling in 25.6; CPU throttling settings (`max_cpus`, `max_cpu_share`) in 25.8 ([changelog 2024][cl24], [changelog 2025][cl25], [workload scheduling][workload]).

### 1.5 Table functions, system tables, dictionaries

Facts:

- "Most table functions need the `CREATE TEMPORARY TABLE` privilege", so a `SELECT` from one is refused at `readonly = 1`. Some, such as `numbers`, are allowed ([permissions for queries][perm], [table functions][tf]).
- `url` "requires `CREATE TEMPORARY TABLE` permission" and does not work at `readonly = 1` ([url table function][tfurl]).
- External sources also need a source grant (`URL`, `FILE`, `REMOTE`, `S3`, `POSTGRES`, …). Separate `READ`/`WRITE` source grants exist since 25.7 and URI-filtered grants since 25.8, both only with `access_control_improvements.enable_read_write_grants` ([GRANT][grant], [access_control_improvements][aci]).
- `remote_url_allow_hosts` is a server-side allowlist of hosts for URL-based engines and functions ([remote_* server settings][remotehosts]).
- `hasColumnInTable` lost its remote-host form in 26.7 because "it let any user trigger outbound connections" ([PR 110881][pr110881]).
- `select_from_system_db_requires_grant` makes `system.<table>` need a grant. A few tables (`tables`, `columns`, `databases`, `one`, `contributors`) stay readable by everyone ([access_control_improvements][aci]).
- `select_from_information_schema_requires_grant` does the same for `information_schema` ([access_control_improvements][aci]).
- `dictGet` needs the `dictGet` privilege on the dictionary ([GRANT][grant]).
- A dictionary that reads a ClickHouse table uses its own dedicated user in its `SOURCE` clause ([Cloud compatibility][compat]).
- The query cache does not share entries between users by default, so that a user cannot "bypass a row policy on a table by running the same query as another user" ([query cache][qcache]). CVE-2024-22412 was a query-cache leak when roles were switched; fixed in 24.1.1 and backports ([security changelog][sec]).

Inference: a dictionary is loaded once with its source user's rights, so `dictGet` returns any tenant's rows to a caller who holds the grant. Tenant users must not get `dictGet` on a cross-tenant dictionary. Use it only inside views that the tenant cannot rewrite.

### 1.6 Views

Facts:

- `SQL SECURITY DEFINER` lets a user read a view without a grant on the source table. The syntax arrived in 24.2 ("a View will encapsulate the grants") and works with parameterized views since 24.10 ([CREATE VIEW][view], [changelog 2024][cl24]).
- Every user still needs `GRANT SELECT ON <view>` ([CREATE VIEW][view]).
- Without an explicit clause, a normal view runs with the invoker's rights, because `ignore_empty_sql_security_in_create_view_query` defaults to `true` ([CREATE VIEW][view]).
- `SQL SECURITY NONE` is deprecated: anyone who can create such a view "will be able to execute any arbitrary query" ([CREATE VIEW][view]).
- A parameterized view takes `{name:type}` parameters and is called as `view(name = value)`. It has no schema in `system.columns` until parameters are given ([CREATE VIEW][view]).
- 26.11 fixed a privilege escalation in a `SQL SECURITY DEFINER` refreshable materialized view over a `Distributed` table, and a parallel-replicas bug where a DEFINER view ran with the invoker's row policies ([changelog 2026][cl26]).

### 1.7 Per-tenant databases, tables or users

Facts:

- ClickHouse's own guide lists four models: shared table with `tenant_id` first in the sort key plus row policies; a table per tenant; a database per tenant; a service per tenant. Separate tables and databases "doesn't scale for 1000s of tenants" ([multi-tenancy][multitenancy]).
- Cloud guardrails: 1000 databases, 5000 tables, 15000 views, 50k partitions, 10k parts per service ([usage limits][limits]).
- JWT authentication creates an ephemeral user whose rights come from `clickhouse:grants` and `clickhouse:roles` claims, capped by a permission limit. Custom JWKS providers are Cloud-only, Enterprise plan, 26.4 or later ([JWT reference][jwt], [JWT setup][jwtsetup]).

### 1.8 How others expose SQL to tenants

Facts:

- **PostHog (HogQL).** "Always use HogQL rather than writing raw ClickHouse SQL." HogQL is "our AST-powered layer on top of ClickHouse SQL". "Every query gets an automatic `team_id = <your_team_id>` filter injected on every table access", to prevent cross-team leaks ([PostHog handbook][ph-newproducts]). The API response shows both the HogQL and the generated ClickHouse query ([PostHog SQL docs][ph-sql]).
- **Trigger.dev (TRQL).** Parses with ANTLR into an AST, validates against a schema, injects tenant filters, adds time bounds, turns literals into parameters, then generates SQL. "The language itself is a security boundary." Only two tables are exposed. Results are capped at 10,000 rows. Queries run read-only against a dedicated replica. It began as a port of HogQL ([Trigger.dev][trql]).
- **Tinybird.** End users call predefined endpoints, not SQL. A JWT carries `fixed_params` that the client cannot override, or a `filter` that "Tinybird automatically appends ... to the Data Source at query time". The JWT can carry a rate limit ([Tinybird JWT docs][tb-jwt]). Passing the tenant as a URL parameter "is not secure" ([Tinybird blog][tb-mt]).
- **LaunchDarkly.** Trusts the database: one read-only user, one role, a row policy `USING tenant_id = getSetting('SQL_tenant_id')`, and the setting marked `CHANGEABLE_IN_READONLY`. A missing setting fails the query. They check "that the select query we execute doesn't contain a settings clause" ([LaunchDarkly][ld]).
- **Svix.** Uses `AS RESTRICTIVE` policies `TO ALL EXCEPT default` with `getSettingOrDefault('SQL_account_id', -1)`, as one layer of "defense in depth" ([Svix][svix]).
- **ClickHouse MCP server.** "Allows read-only queries by default. Use a dedicated ClickHouse user with only the permissions that the assistant needs." ([ClickHouse MCP][mcp]) The Cloud remote MCP server runs queries through a Query API endpoint whose database role decides access ([remote MCP][rmcp]).

Why the first three rewrite SQL (from the sources above): the tenant filter cannot be forgotten, internal names stay hidden, and writes cannot be expressed at all.

### 1.9 Inference for Signals

The brief asks for enforcement "at the database" and for "any tool, including sql". The 2026 bypass list shows that neither row policies nor settings constraints held on their own in recent releases. Use both layers:

1. **Database layer.** One ClickHouse user per tenant (or per key class), `readonly = 1`, no source grants, no `dictGet`, `SELECT` only on views in one database. The tenant id is a custom setting fixed on the user with a `CONST` constraint. Views are `SQL SECURITY DEFINER` and filter on that setting. Limits live in a settings profile with `CONST` constraints, plus a quota.
2. **Service layer.** The Rust service parses the SQL. It accepts one `SELECT`, rejects any `SETTINGS` clause, rejects table functions, and accepts only the view names. It adds `LIMIT` itself, because `max_result_rows` is not exact.

```sql
-- Sketch only. Not tested.
CREATE SETTINGS PROFILE agent_sql SETTINGS
  readonly = 1 CONST,
  max_execution_time = 10 CONST,
  max_memory_usage = 2000000000 CONST,
  max_result_rows = 10000 CONST, result_overflow_mode = 'break' CONST,
  max_rows_to_read = 500000000 CONST;

CREATE USER tenant_42 IDENTIFIED WITH no_password            -- reached only by the service
  SETTINGS PROFILE 'agent_sql', SQL_tenant_id = '42' CONST;

CREATE VIEW api.signals DEFINER = api_owner SQL SECURITY DEFINER AS
  SELECT * EXCEPT (tenant_id) FROM signals.signals FINAL
  WHERE tenant_id = getSetting('SQL_tenant_id');

GRANT SELECT ON api.* TO tenant_42;
```

Alternatives: one shared user with `CHANGEABLE_IN_READONLY` (LaunchDarkly's design; isolation then depends on the parser rejecting `SETTINGS`); row policies on base tables instead of views (exposes base table names and raw columns); a database per tenant (hits the 1000-database guardrail in Cloud).

Measure or test:

- Whether `getSetting` inside a `SQL SECURITY DEFINER` view reads the invoker's setting. The docs do not say.
- Whether a `CONST` constraint on a custom setting is honoured in a user definition.
- How many users and grants a server holds before login or DDL slows down.
- What `system.tables` and `system.columns` show a tenant user.
- How far over `max_execution_time` and `max_memory_usage` real hostile queries run.
- The minimum version to pin. 26.11 is the first release with every fix listed above.

---

## 2. Exactly-once per (tenant, source, id)

### 2.1 Insert deduplication (block level)

Facts:

- ClickHouse deduplicates a retried insert by a `block_id`, "a hash of the data in that block", or by `insert_deduplication_token` if given ([deduplicating inserts][dedupins]).
- The log keeps a finite number of blocks. "If more than `*_deduplication_window` other insert operations occur during the retry sequence ... the same data can be inserted multiple times." ([deduplicating inserts][dedupins])
- `replicated_deduplication_window` defaults to 10000 blocks and `replicated_deduplication_window_seconds` to 3600 seconds ([window settings][dedupwin]). The time window was one week until 25.10 ([PR 87414][pr87414]). The block count went from 100 to 1000 in 23.11 ([changelog 2023][cl23]).
- A plain `MergeTree` has `non_replicated_deduplication_window = 0`. It "deduplicates nothing until you set that window to a positive value" ([deduplicating inserts][dedupins]).
- "The hash sum covers the whole inserted block, so an insert is deduplicated only when its entire data matches a previous insert" ([window settings][dedupwin]).
- Since 26.2, `deduplicate_insert` defaults to `enable` and async inserts are deduplicated per user query. Since 26.7 one unified hash serves both kinds of insert ([deduplicating inserts][dedupins], [changelog 2026][cl26]).

Inference: this mechanism makes a retry of the same batch safe for about an hour. It cannot give "once for the whole retention period", and it does not see the same `id` arriving in a different batch.

### 2.2 ReplacingMergeTree and FINAL

Facts:

- Rows with the same `ORDER BY` values are duplicates. The row with the highest version is kept. Removal happens at merge time and "offers eventual correctness only - it doesn't guarantee rows will be deduplicated" ([ReplacingMergeTree guide][rmtguide]).
- "Use FINAL to read deduplicated data." ([ReplacingMergeTree guide][rmtguide])
- The `ORDER BY` columns "must be immutable" for a row ([ReplacingMergeTree guide][rmtguide]).
- Merges happen inside a partition. The partition key must not change for a row, so "updates pertaining to the same row will be sent to the same ClickHouse partition" ([ReplacingMergeTree guide][rmtguide]).
- With that guarantee, `do_not_merge_across_partitions_select_final = 1` lets `FINAL` process partitions independently and in parallel ([ReplacingMergeTree guide][rmtguide]). Since 23.12, if the partition key is a prefix of the sorting key, cross-partition merging at query time is skipped ([ReplacingMergeTree guide][rmtguide]). The setting's semantics changed in 26.2 ([changelog 2026][cl26]).
- `FINAL` costs more when the query does not filter on key columns, and `PREWHERE` is not used with `FINAL` for non-key filters ([ReplacingMergeTree guide][rmtguide]).
- A part that reaches `max_bytes_to_merge_at_max_space_in_pool` is no longer merged, so "automatic merges can no longer be relied upon to remove duplicates" ([ReplacingMergeTree guide][rmtguide]). Cloud caps part size at 150 GB ([usage limits][limits]).
- `min_age_to_force_merge_seconds` with `min_age_to_force_merge_on_partition_only` merges old partitions down to one part ([ReplacingMergeTree guide][rmtguide], [min_age settings][minage]).
- `FINAL` has been optimised repeatedly: 24.1 (vertical final), 25.10 (parallel with `is_deleted`), 26.11 (read-in-order virtual row, lazy final) ([changelog 2024][cl24], [changelog 2025][cl25], [changelog 2026][cl26]).
- The delete marker of `ReplacingMergeTree(version, is_deleted)` is never removed by normal merges. `OPTIMIZE ... FINAL CLEANUP` needs an experimental setting ([ReplacingMergeTree guide][rmtguide], [experimental features][exp]).

### 2.3 Experimental `UNIQUE KEY`

Facts:

- `enable_unique_key` (experimental, default 0) "allows creation of tables with the `UNIQUE KEY` clause on MergeTree-family engines" ([enable_* settings][enable], [experimental features][exp]).
- 26.11 "improved synchronous and asynchronous inserts into experimental `MergeTree` tables with `UNIQUE KEY`, including block deduplication and the `unique_key_conflict_action = 'ignore'` policy" ([PR 123003][pr123003]).
- One session setting is still documented as "Reserved: this setting has no effect yet" ([unique_key settings][uniquekey]).
- Experimental features are disabled in Cloud ([Cloud compatibility][compat]).

Inference: this is the only mechanism that would reject a duplicate at insert time. It cannot be planned on today. Watch it.

### 2.4 Projections and lookup tables

Facts:

- A projection is kept in sync with its table and can act as a second sort order. Since 25.5 a projection can store only its sort key plus `_part_offset`, which works like an index ([projections][proj]).
- "Lightweight updates and deletes aren't supported for tables with projections." ([projections][proj]) Lightweight `DELETE` fails on such tables unless the table setting `lightweight_mutation_projection_mode` is changed ([DELETE][delete]).
- `deduplicate_merge_projection_mode` (24.8) controls what happens to projections when a `ReplacingMergeTree` merge removes rows ([changelog 2024][cl24]).
- `KeeperMap` is a key-value table in Keeper "with linearizable writes and sequentially consistent reads" ([KeeperMap][keepermap]).

### 2.5 Query-time dedup

Facts:

- PostHog's mapping tables are read with `argMax(person_id, version)` and `HAVING argMax(is_deleted, version) = 0` ([PostHog person_distinct_id][ph-pdi]).
- ClickPipes tells users to read CDC tables with `FINAL`, or to set `final = 1` for the session, and to hide deleted rows with a row policy ([ClickPipes dedup][cp-dedup]).
- `LIMIT n BY` keeps the first n rows per key ([LIMIT BY][limitby]).

### 2.6 How others do it

Facts:

- **PostHog.** Events are `ReplicatedReplacingMergeTree(..., _timestamp)`, `PARTITION BY toYYYYMM(timestamp)`, `ORDER BY (team_id, toDate(timestamp), event, cityHash64(distinct_id), cityHash64(uuid))`. The handbook says dedup "does not work reliably" because merges are not guaranteed and queries do not handle duplicate uuids, and calls the uuid-in-sort-key design "a mistake" ([PostHog sharded_events][ph-events]). The docs say "we should avoid writing duplate data into the table, as deduplication is not a guarantee" ([PostHog ClickHouse docs][ph-ch]).
- **Snowplow.** Dedup happens before the warehouse. A DynamoDB table keyed by `eventId` and `fingerprint` takes a conditional write; a failed write means a duplicate. Records expire at "the ETL timestamp plus 180 days". Only identical-payload duplicates are removed across batches; same id with a different payload is "Not supported" across batches ([Snowplow dedup][snowplow]).

### 2.7 Late data and partitioning by event time

Facts:

- Each async flush "creates at least one part per distinct partition key value in the buffer" ([async inserts][async]).
- A partition key with fewer than 100 to 1,000 distinct values "is usually optimal"; too many partitions cause "Too many parts" ([partitioning keys][partkeys]).

Inference:

- A backfill that spans many months writes one part per month per flush. Batch backfills by month.
- If a retry of the same `(source, id)` arrives with a different `occurred_at` month, the two rows land in different partitions and are never merged. Either keep `occurred_at` out of the partition key, or treat `occurred_at` as immutable for an id and enforce that at ingest.
- Clock-skew correction must not change any column in the sort or partition key. Store the corrected time in a separate column.

### 2.8 Inference for Signals

Recommended: `ReplacingMergeTree(version)` with `(tenant_id, …, source, id)` at the end of the sort key, every key column a pure function of the event's identity, and reads through `FINAL` inside the tenant views. Add an ingest-time check in the Rust service against a key lookup (projection or small key table) so that most duplicates are never written. Insert-token dedup covers batch retries.

Two sort-key shapes to compare:

```sql
-- A: identity only. Dedup is exact. Time-range scans need a projection or skip index.
ORDER BY (tenant_id, source, id)

-- B: analytics first. Dedup holds only if type and occurred_at never change for an id.
PARTITION BY toYYYYMM(occurred_at)
ORDER BY (tenant_id, type, toDate(occurred_at), source, id)
```

"First write wins" needs a version that decreases with arrival, or no version column (the last inserted row wins) plus the ingest-time check.

Alternatives: dedup only at query time (`argMax`, `LIMIT 1 BY`); a key table in `KeeperMap` or an external store, as Snowplow does; experimental `UNIQUE KEY`.

Measure:

- `FINAL` latency and memory on realistic volume, for shapes A and B, with and without `do_not_merge_across_partitions_select_final`.
- Duplicate rate that reaches storage with and without the ingest-time check.
- Cost of the ingest-time key lookup per batch at retention scale.
- Part counts during a multi-year backfill.

---

## 3. Erasure and retention

### 3.1 Deletes

Facts:

- **Lightweight `DELETE`** (production-ready since 23.3) "marks rows as deleted but does not immediately physically delete them". Rows are removed "during the next merge", so "for an unspecified period, data is not actually deleted from storage" ([DELETE][delete], [changelog 2023][cl23]).
- To bound that period, use `min_age_to_force_merge_seconds`, or `ALTER TABLE ... DELETE` ([DELETE][delete]).
- `ALTER TABLE ... APPLY DELETED MASK` (23.12) "forcefully removes rows marked as deleted from disk"; it is a heavyweight mutation ([APPLY DELETED MASK][applymask], [changelog 2023][cl23]).
- `DELETE ... IN PARTITION` exists since 24.9 ([changelog 2024][cl24]). On non-replicated tables, use it explicitly to limit a delete to partitions ([DELETE][delete]).
- Lightweight delete is slow with "a heavy `WHERE` condition", a full mutation queue ("all mutations on a table are executed sequentially"), many parts, or compact parts ([DELETE][delete]).
- **`ALTER TABLE ... DELETE`** "may consume significant resources as it recreates all affected parts" ([DELETE][delete]).
- **Patch parts.** Lightweight `UPDATE` arrived in 25.7, became beta in 25.8 and generally available in 26.10. `lightweight_delete_mode` lets `DELETE` run on the same mechanism. It adds read overhead and disables projections while patches exist ([UPDATE][update], [PR 125719][pr125719], [changelog 2025][cl25]).
- ClickHouse's guidance: mutations "should thus not be used for high numbers of small changes" ([ReplacingMergeTree guide][rmtguide]).

### 3.2 TTL and partitions

Facts:

- A table TTL expression must evaluate to a date or datetime and is evaluated "during background merges, and not at insert time". It can use any deterministic column expression ([MergeTree TTL][mt]).
- `TTL ... DELETE WHERE <condition>` deletes only some expired rows ([MergeTree TTL][mt]).
- TTL runs at most every `merge_with_ttl_timeout`, default 4 hours ([TTL guide][ttl]).
- "When your partition key aligns with your TTL expression, ClickHouse can drop whole partitions at once" ([TTL guide][ttl]).
- `ALTER TABLE ... DROP PARTITION` is "a cost-efficient way to drop a whole partition" ([drop partition][droppart]).

Inference:

- Per-tenant retention as one TTL: store `retention_days` on the row and use `TTL occurred_at + toIntervalDay(retention_days)`. A retention change then needs an update of that column. The alternative is a scheduled `DELETE ... WHERE tenant_id = ? AND occurred_at < ?` from the service.
- A partition per tenant is not possible beyond a few hundred tenants (partition guidance above; 50k partition guardrail in Cloud).
- Test data in one call: put `test` in the partition key, `PARTITION BY (test, toYYYYMM(occurred_at))`, and drop the test partitions; or keep test signals in their own table and `TRUNCATE`. Either doubles the partition count.
- Raw browser interactions: their own table, daily partitions, table-level TTL.

### 3.3 GDPR practice

Facts:

- PostHog: "When necessary to delete user data due to GDPR or otherwise, it's wise to do so in batches and asynchronously." They "schedule for all deletions to occur once per week" ([PostHog operations][ph-ops]).
- PostHog's public docs: event data "is cleared asynchronously during non-peak usage times (weekends on PostHog Cloud)" because deletion in ClickHouse "is expensive and it can impact performance for other users" ([PostHog data deletion][ph-del]).
- Backups: "Data you delete stays in existing backups until those backups expire"; PostHog event backups expire after about two weeks ([PostHog data deletion][ph-del]).
- Exports: "Data that batch exports or destinations already sent to other tools stays there. Delete it in those tools." ([PostHog data deletion][ph-del])
- ClickHouse backups are full or incremental; an incremental backup depends on its base ([backup overview][backup]).
- Cloud keeps one daily backup for 24 hours by default; retention is configurable from 1 to 45 days ([Cloud backups][cloudbackup]).

Inference:

- Erasing a contact means: resolve the contact's objects from the link table, delete signals that reference those objects, delete edge rows, delete the links, delete mirrored feedback records, and purge stored results that hold row-level data. Materialized-view targets do not see deletes on the source table, so each table needs its own delete.
- State an erasure deadline that covers the batch interval plus the forced-merge age plus backup retention.

Measure:

- Time and I/O for a lightweight delete of one contact across all partitions, with the contact's objects as an `IN` list.
- Time until bytes are physically gone, with `min_age_to_force_merge_seconds` versus `APPLY DELETED MASK`.
- Read slowdown while delete masks or patch parts are pending.

---

## 4. Identity

### 4.1 PostHog's history

Facts:

1. **Join at query time.** The first mapping table used `CollapsingMergeTree`. It was unreliable for frequent updates of one row, and joins caused out-of-memory problems in December 2021: "JOINs load the right-hand side into memory" ([PostHog person_distinct_id][ph-pdi]).
2. **Better mapping table.** `person_distinct_id2` uses `ReplacingMergeTree` with a version; it was "over 2x faster for large teams". Joins stayed expensive ([PostHog person_distinct_id][ph-pdi]).
3. **Persons on events.** Announced 2 November 2022, shipped in 1.41.0: person ids and properties are written onto each event. Queries improve "by up to 400%". The cost: users are no longer merged retroactively in some cases, and properties are those "at the time of an event" ([PostHog blog][ph-poe]).
4. **Overrides table.** `person_id` on events "may be outdated if merge hasn't been squashed". `person_distinct_id_overrides` holds only mappings changed by merges, "typically just thousands of rows instead of millions". Queries left-join it only when they reference the person id. Joining the full mapping table ("hundreds of millions of rows") against events was "prohibitively slow" ([PostHog person processing][ph-person]).
5. **Squash.** A scheduled job snapshots the overrides, looks up the new id through a ClickHouse dictionary, runs `ALTER TABLE ... UPDATE` on events, then deletes the processed overrides ([PostHog person processing][ph-person]).

Related facts:

- The source of truth for persons and mappings is PostgreSQL ([PostHog ClickHouse docs][ph-ch]).
- Person properties are applied in ingestion order, so late events can overwrite newer values ([PostHog ingestion][ph-ingest]).
- PostHog has a "Split IDs" action on a person profile ([PostHog persons][ph-persons]). The handbook page on person processing does not describe reversing a merge ([PostHog person processing][ph-person]).

### 4.2 Cost shapes

Facts:

- A hash join loads the right-hand table into memory ([PostHog person_distinct_id][ph-pdi]).
- A mutation rewrites affected parts ([DELETE][delete]).
- Patch parts cost "about 40 bytes (uncompressed data) of overhead per updated row" and are meant for "up to about 10% of the table" ([UPDATE][update]).

Inference:

| | Resolve at query time | Rewrite at ingest |
| - | - | - |
| Read cost | A join or dictionary lookup per query, growing with the link table | None |
| Write cost | One small row per link | A lookup per signal at ingest |
| Late identity ("any signal ties an object to a contact") | Works at once for all history | Needs a mutation over history |
| Merge reversal | Delete or version the link | Lost unless the original key is kept |
| Erasure of links | Delete link rows | Mutation over signals |
| Stable results | Results change when links change | Results change when the squash runs |

Signals links objects to contacts, not device ids to persons. One link can re-attribute a long history. That favours query-time resolution, with PostHog's hybrid as the fallback: stamp the contact at ingest when it is already known, and keep a small overrides table for links that arrive later.

Measure:

- Query latency with the link table as a hashed dictionary, as a `JOIN`, and as an `IN` subquery, at 1M, 10M and 100M links.
- Dictionary memory at those sizes, and reload time after a link changes.
- Cost of a squash mutation over one tenant's history.

---

## 5. Object-centric modelling

### 5.1 OCEL 2.0

Facts:

- OCEL 2.0 can "depict changes in objects, provide information on object relationships, and qualify these relationships". It has three exchange formats: SQLite, XML, JSON ([OCEL 2.0 specification][ocel]).
- The relational format has `event`, `object`, `event_object` (event id, object id, qualifier; all three form the primary key) and `object_object` (source, target, qualifier) ([OCEL 2.0 specification, section 6][ocelhtml]).
- Per-type tables hold attributes, to avoid "a gigantic 'sparse table'" ([OCEL 2.0 specification, section 6][ocelhtml]).
- Object attribute history is rows of `ocel_id`, `ocel_time`, `ocel_changed_field` in the object-type table, which allows reconstructing "the value of a given attribute at a specified point in time" ([OCEL 2.0 specification, section 6][ocelhtml]).

### 5.2 Published OCEL work on columnar stores

Facts:

- **oceldb** stores OCEL 2.0 as type-partitioned Parquet and keeps a second copy of the event-to-object relation sorted by object. It is a project page, not a benchmark ([oceldb][oceldb]).
- **Stack't** uses DuckDB and dbt to build a relational schema, and imports and exports OCEL 2.0 SQLite ([Stack't paper][stackt]).
- A literature review reports that Parquet was proposed for object-centric data in 2019 and is compact but loses nested attributes ([OCPM review][ocpmreview]).
- An earlier paper stores OCEL in MongoDB ([Berti et al. 2022][ocelmongo]).

No source was found for OCEL on ClickHouse, and none that benchmarks edge-table layouts.

### 5.3 ClickHouse building blocks

Facts:

- Materialized views write to a separate target table, can be chained, and can have their own TTL; projections cannot ([projections][proj]).
- Projection definitions "don't support joins" or filters ([projections][proj]).
- A materialized view read through its target does not inherit the source's row policies ([CREATE ROW POLICY][rowpol]).
- `ASOF JOIN` needs equality conditions plus exactly one closest-match condition (`>`, `>=`, `<`, `<=`). With the `hash` algorithm it needs at least one equality condition ([JOIN][join]).
- `ReplacingMergeTree` keeps the latest version of a row per sort key ([ReplacingMergeTree guide][rmtguide]).

### 5.4 Inference for Signals

- Keep the object references on the signal row as an array of `(type, id)`. Signal-level reads need no join.
- Add an edge table `signal_objects` sorted by `(tenant_id, object_type, object_id, occurred_at, source, id)`, filled by a materialized view with `ARRAY JOIN`. This is oceldb's "second copy sorted by object".
- The edge table is a second copy for dedup, erasure, retention and tenant isolation. Each rule must be applied to it too.
- Object attributes: an append-only history table `(tenant_id, object_type, object_id, valid_from, attribute, value)`. Read "current" with `argMax` or a `ReplacingMergeTree` twin; read "at event time" with `ASOF JOIN`.
- Object-to-object links: a small `ReplacingMergeTree` table with a qualifier, as in OCEL.

Alternative: no edge table, and a bloom-filter skip index on the array. Cheaper to write, slower for "all signals for an object".

Measure:

- Storage and insert overhead of the edge table at the real objects-per-signal ratio.
- "All signals for object X" latency: edge table versus array with a skip index.
- `ASOF JOIN` cost for attribute-at-event-time over a tenant's full history.

---

## 6. Stable results

Facts:

- A plain `SELECT` on `ReplacingMergeTree` "can still return duplicate or deleted rows"; the outcome depends on which merges have run ([ReplacingMergeTree guide][rmtguide]).
- Deleted rows remain on disk and masked for "an unspecified period" ([DELETE][delete]).
- With `SharedMergeTree`, replicas fetch metadata asynchronously; a read on another replica may be stale ([SharedMergeTree][smt]).
- With async inserts, "until a flush occurs, the data can't be queried" ([async inserts][async]).
- Multi-statement transactions with commit and rollback are experimental and unsupported in Cloud ([Cloud compatibility][compat]).
- The query cache is keyed per user and is a cache, not a store ([query cache][qcache]).

Inference:

- A filter `received_at <= as_of` removes late data from a re-run. It does not remove the other sources of drift: unmerged duplicates (unless `FINAL`), erasure, retention, identity links that changed, object attributes that changed, and mirror updates.
- ClickHouse has no generally available snapshot or time travel for MergeTree tables. Re-running cannot return the same numbers days later.
- **Store the result**, with `as_of`, the query, and the versions of anything it depended on. Returning by id is then a key lookup, in ClickHouse or in the service's own store.
- `as_of` must trail the clock. A signal stamped `received_at = t` by the service can become visible after `t` (async flush, replica lag). Use a watermark below which no new rows can appear.
- Stored results that hold row-level data fall under erasure and retention. Aggregates may not. That is a product decision.

Measure: the lag between `received_at` and visibility on every replica, to set the watermark.

---

## 7. Mirroring feedback records from Postgres

Facts:

- **MaterializedPostgreSQL** is an "Experimental feature" and "Not supported in ClickHouse Cloud". It cannot replicate DDL; after a breaking change a table stops receiving updates ([MaterializedPostgreSQL][mpg], [experimental features][exp]).
- **ClickPipes Postgres CDC** is Cloud-only. It creates `ReplacingMergeTree` tables with `_peerdb_synced_at`, `_peerdb_is_deleted`, `_peerdb_version`; reads use `FINAL` and `WHERE _peerdb_is_deleted = 0` ([ClickPipes Postgres][cp-pg], [ClickPipes dedup][cp-dedup]).
- **PeerDB** is the open-source engine behind it: "now available natively in ClickHouse Cloud (Generally Available)". Postgres to ClickHouse CDC is the maintained path. Self-hosting runs a catalog Postgres, Temporal, the PeerDB server, flow workers, a UI, and MinIO for staging. The README states AGPLv3 while a badge reads ELv2 ([PeerDB][peerdb]).
- ClickHouse's CDC guidance: put the source primary key at the end of the `ORDER BY`, and keep `ORDER BY` columns immutable ([ReplacingMergeTree guide][rmtguide]).

Inference:

- CDC needs logical replication access to the other service's Postgres. That couples two services at the database and adds PeerDB's stack for self-hosters.
- The other service already emits webhooks. Apply them in the Rust service into a `ReplacingMergeTree(version, is_deleted)` table shaped like ClickPipes' tables. Take `version` from the source (update sequence or `updated_at`), never from arrival time, so out-of-order webhooks converge.
- Webhooks can be lost. Add a periodic reconcile against the source API.
- The mirror needs the same tenant column, views, erasure and retention as signals.

Measure: webhook loss and reorder rate; reconcile cost at the real record count.

---

## 8. Operations for self-hosters

### 8.1 Single node or cluster

Facts:

- Replication (`Replicated*MergeTree`) needs ClickHouse Keeper or ZooKeeper ([replication][repl]).
- The Keeper guide's examples use a three-node quorum ([Keeper guide][keeper]).
- Sizing: total memory "shouldn't be below 8GB"; a 1:100 to 1:130 memory-to-storage ratio for long retention, 1:30 to 1:50 for customer-facing workloads; "at least three replicas per shard (or two replicas with Amazon EBS)" ([sizing][sizing]).
- A non-replicated `MergeTree` keeps no insert-dedup log by default ([deduplicating inserts][dedupins]). Fixes to that log landed in 26.10 ([changelog 2026][cl26]).
- `custom_settings_prefixes` is a server config value on OSS; Cloud fixes it to `SQL_` ([custom settings][qlevel]).
- Cloud lowers `max_parts_in_total` to 10,000 ([Cloud compatibility][compat]).

Inference: support two shapes. (a) One node, plain `ReplacingMergeTree`, `non_replicated_deduplication_window` set, backups to object storage. (b) Replicated tables with three Keeper nodes, or Cloud. The schema must use only features present in both and in Cloud: no experimental features, no `MaterializedPostgreSQL`, no XML-only config.

### 8.2 Rust clients

Facts:

- **`clickhouse`** is the official client. Latest 0.15.3 (2026-10-13), 47 releases since 2017, about 18.5M downloads ([crates.io][crate-ch]). It "uses `RowBinaryWithNamesAndTypes` or `RowBinary` formats over HTTP transport"; native TCP is planned. Schema validation is on by default since 0.14.0; turning it off gives "x1.1 to x3". JSON is "supported as a string"; `Variant` maps to a Rust enum; `Dynamic` is not supported. MSRV for 0.14.x is 1.89.0 ([clickhouse-rs README][chrs]). It has an `inserter` feature for client-side batching and supports async inserts through options ([Rust client docs][rustdocs]).
- **`klickhouse`** is a community client over the native protocol. Latest 0.16.0 (2026-10-12), 48 releases since 2021, about 410K downloads ([crates.io][crate-kl]). Features: `bb8` pooling, derive macro, `refinery` migrations, TLS. `Enum8` and `Enum16` are not supported ([klickhouse README][klrs]).
- The old `clickhouse-rs` crate (suharev7) last released an alpha in September 2023 ([crates.io][crate-old]).

Inference: use `clickhouse`. It is vendor-maintained, HTTP works through proxies and Cloud, and settings such as the tenant id and limits pass as per-request options. Both crates are pre-1.0.

### 8.3 Async inserts

Facts:

- Async inserts are on by default since 26.2 ([PR 97590][pr97590], [deduplicating inserts][dedupins]).
- The buffer flushes at 100 MiB, after a timeout (200 ms; 1000 ms in Cloud), or after 450 queries. Adaptive timeouts are the default since 24.2 ([async inserts][async]).
- With `wait_for_async_insert = 1` (default) the insert is acknowledged after the flush. ClickHouse's "strong recommendation" is to keep it; `wait_for_async_insert = 0` "is very risky" ([async inserts][async]).
- A parse error in one row rejects that whole insert query ([async inserts][async]).
- "ClickHouse inserts batches atomically only if all rows fit in the same partition and their number is less `max_insert_block_size`" ([Rust client docs][rustdocs]).

Inference: the service can send small batches with `async_insert = 1, wait_for_async_insert = 1` and acknowledge the client after the flush. Batches that span partitions are not atomic, which is one more reason for the ReplacingMergeTree safety net.

Measure: ingest latency at p50 and p99 with `wait_for_async_insert = 1` at the expected request rate; part counts under late data.

---

## Closing table

Every "recommended" cell is inference.

| Requirement | Recommended mechanism | Alternatives | Must be measured |
| - | - | - | - |
| Tenant isolation for `sql` | Two layers. Database: per-tenant read-only user with a `CONST` custom tenant setting, grants only on `SQL SECURITY DEFINER` views that filter on it, no source or `dictGet` grants. Service: parse, allowlist views, reject `SETTINGS` and table functions | Row policies on base tables; one shared user with `CHANGEABLE_IN_READONLY`; database per tenant; Cloud JWT users (Cloud-only, 26.4+) | `getSetting` inside DEFINER views; `CONST` on custom settings; user-count scaling; what system tables reveal; minimum pinned version |
| Time, memory, row limits | Settings profile with `CONST` constraints, a quota per tenant, a workload for concurrency, `LIMIT` added by the service | Limits only in the service | Overshoot of `max_execution_time` and memory under hostile queries |
| Same `source` + `id` stored once | `ReplacingMergeTree` keyed on the identity, read with `FINAL` in views; ingest-time key check; insert tokens for batch retries | Query-time `argMax`/`LIMIT 1 BY`; external key store (Snowplow); experimental `UNIQUE KEY` | `FINAL` cost for both sort-key shapes; duplicate rate reaching storage; key-lookup cost |
| Late data and backfill | Month partitions on an immutable event time; corrected time in a separate column; backfill batched by month | No partitioning; partition by received time | Part counts during backfill; merge lag |
| Erase one contact | Batched lightweight `DELETE` on signals, edges, links and mirror; forced merge age to bound physical removal | `ALTER DELETE`; patch-part deletes (GA 26.10); `ReplacingMergeTree` delete markers | Delete time across all partitions; time to physical removal; read slowdown while pending |
| Per-tenant retention | Month partitions plus a per-row `retention_days` TTL, or scheduled per-tenant deletes | Table per retention tier | TTL merge load; cost of changing a tenant's retention |
| Delete test data in one call | `test` in the partition key, then `DROP PARTITION` | Separate test table and `TRUNCATE` | Effect of doubled partitions on merges and `FINAL` |
| Backups and exports | Short backup retention, stated in the erasure deadline; exports are the receiver's duty | Rewrite backups after erasure | None; policy decision |
| Identity | Resolve at query time from an object-to-contact link table; stamp the contact at ingest only when already known | PostHog hybrid with overrides and a squash mutation; full ingest-time rewrite | Dictionary versus join latency and memory at 1M to 100M links; squash cost |
| Merge reversal | Versioned link rows, never rewrite signals | Keep the original key next to a rewritten one | None |
| Signals for an object | Array on the signal row plus an edge table filled by a materialized view | Array with a skip index; projection | Edge-table storage and insert overhead; lookup latency |
| Object attributes over time | Append-only history table; `argMax` for current, `ASOF JOIN` for event time | `ReplacingMergeTree` latest only; dictionary | `ASOF JOIN` cost on full history |
| Stable results | Store the result with `as_of` and inputs; `as_of` behind a watermark | Re-run with `received_at <= as_of` (not stable) | Lag from `received_at` to visibility |
| Feedback-record mirror | Apply webhooks into `ReplacingMergeTree(version, is_deleted)` with a source-side version, plus periodic reconcile | PeerDB (self-host stack); ClickPipes (Cloud-only); MaterializedPostgreSQL (experimental, not in Cloud) | Webhook loss and reorder rate; reconcile cost |
| Raw browser interactions | Own table, daily partitions, table TTL | Same table with a TTL `WHERE` | None |
| Self-hosting | One node with plain MergeTree and the non-replicated dedup window set; or three Keeper nodes with replicated tables; no experimental features | Cloud only | Smallest node that holds the target volume |
| Rust client and inserts | `clickhouse` crate over HTTP; async inserts with `wait_for_async_insert = 1` | `klickhouse` (native protocol); client-side `inserter` batching | Ingest p99 latency with waiting acks |

## What only measurement can settle

1. Cost of `FINAL` on the signals table at target volume. This decides the sort key and whether query-time dedup is affordable.
2. Cost of identity resolution at query time against the real link count. This decides query-time versus ingest-time.
3. Time and load to erase one contact, and time until the bytes are gone.
4. Behaviour of the tenant views under hostile SQL on the pinned version: setting visibility in DEFINER views, limit overshoot, system-table exposure.
5. Scaling of per-tenant users and grants.
6. Edge-table overhead at the real objects-per-signal ratio.
7. Lag between `received_at` and visibility, for the `as_of` watermark.
8. Part counts and merge lag under late data and backfill.

<!-- ClickHouse docs -->
[cl23]: https://clickhouse.com/docs/resources/changelogs/oss/2023.md
[cl24]: https://clickhouse.com/docs/resources/changelogs/oss/2024.md
[cl25]: https://clickhouse.com/docs/resources/changelogs/oss/2025.md
[cl26]: https://clickhouse.com/docs/resources/changelogs/oss/2026.md
[sec]: https://clickhouse.com/docs/whats-new/security-changelog.md
[rowpol]: https://clickhouse.com/docs/reference/statements/create/row-policy.md
[aci]: https://clickhouse.com/docs/reference/settings/server-settings/settings/access-control.md
[perm]: https://clickhouse.com/docs/concepts/features/configuration/settings/permissions-for-queries.md
[constraints]: https://clickhouse.com/docs/concepts/features/configuration/settings/constraints-on-settings.md
[additional]: https://clickhouse.com/docs/reference/settings/session-settings/additional.md
[qc]: https://clickhouse.com/docs/concepts/features/configuration/settings/query-complexity.md
[maxexec]: https://clickhouse.com/docs/reference/settings/session-settings/max-execution.md
[maxres]: https://clickhouse.com/docs/reference/settings/session-settings/max-result.md
[quotas]: https://clickhouse.com/docs/concepts/features/configuration/server-config/quotas.md
[workload]: https://clickhouse.com/docs/concepts/features/configuration/server-config/workload-scheduling.md
[tf]: https://clickhouse.com/docs/reference/functions/table-functions/index.md
[tfurl]: https://clickhouse.com/docs/reference/functions/table-functions/url.md
[grant]: https://clickhouse.com/docs/reference/statements/grant.md
[remotehosts]: https://clickhouse.com/docs/reference/settings/server-settings/settings/remote.md
[qcache]: https://clickhouse.com/docs/concepts/features/performance/caches/query-cache.md
[view]: https://clickhouse.com/docs/reference/statements/create/view.md
[mt]: https://clickhouse.com/docs/reference/engines/table-engines/mergetree-family/mergetree.md
[multitenancy]: https://clickhouse.com/docs/cloud/bestpractices/multi-tenancy
[limits]: https://clickhouse.com/docs/products/cloud/guides/best-practices/usagelimits.md
[jwt]: https://clickhouse.com/docs/concepts/features/security/external-authenticators/jwt.md
[jwtsetup]: https://clickhouse.com/docs/products/cloud/guides/security/cloud-access-management/jwt-authentication-setup.md
[qlevel]: https://clickhouse.com/docs/concepts/features/configuration/settings/settings-query-level.md
[customprefix]: https://clickhouse.com/docs/reference/settings/server-settings/settings/custom.md
[mcp]: https://clickhouse.com/docs/concepts/features/connect-to-clickhouse/native-tools/mcp.md
[rmcp]: https://clickhouse.com/docs/products/cloud/features/ai-ml/mcp/remote-mcp.md
[compat]: https://clickhouse.com/docs/products/cloud/guides/cloud-compatibility.md
[exp]: https://clickhouse.com/docs/reference/settings/beta-and-experimental-features.md
[dedupins]: https://clickhouse.com/docs/concepts/features/operations/insert/deduplicating-inserts-on-retries.md
[dedupwin]: https://clickhouse.com/docs/reference/settings/merge-tree-settings/replicated-deduplication-window.md
[rmtguide]: https://clickhouse.com/docs/concepts/features/operations/update/replacing-merge-tree.md
[minage]: https://clickhouse.com/docs/reference/settings/merge-tree-settings/min-age.md
[enable]: https://clickhouse.com/docs/reference/settings/session-settings/enable.md
[uniquekey]: https://clickhouse.com/docs/reference/settings/session-settings/unique-key.md
[proj]: https://clickhouse.com/docs/concepts/features/projections/projections.md
[keepermap]: https://clickhouse.com/docs/reference/engines/table-engines/special/keepermap.md
[limitby]: https://clickhouse.com/docs/reference/statements/select/limit-by.md
[async]: https://clickhouse.com/docs/concepts/features/operations/insert/asyncinserts.md
[partkeys]: https://clickhouse.com/docs/concepts/best-practices/partitioning-keys.md
[delete]: https://clickhouse.com/docs/reference/statements/delete.md
[applymask]: https://clickhouse.com/docs/reference/statements/alter/apply-deleted-mask.md
[update]: https://clickhouse.com/docs/reference/statements/update.md
[ttl]: https://clickhouse.com/docs/concepts/features/operations/delete/ttl.md
[droppart]: https://clickhouse.com/docs/concepts/features/operations/delete/drop-partition.md
[backup]: https://clickhouse.com/docs/concepts/features/backup-restore/overview.md
[cloudbackup]: https://clickhouse.com/docs/products/cloud/features/backups/overview.md
[join]: https://clickhouse.com/docs/reference/statements/select/join.md
[smt]: https://clickhouse.com/docs/products/cloud/features/infrastructure/shared-merge-tree.md
[mpg]: https://clickhouse.com/docs/reference/engines/database-engines/materialized-postgresql.md
[cp-pg]: https://clickhouse.com/docs/integrations/clickpipes/postgres/index.md
[cp-dedup]: https://clickhouse.com/docs/integrations/clickpipes/postgres/deduplication.md
[repl]: https://clickhouse.com/docs/reference/engines/table-engines/mergetree-family/replication.md
[keeper]: https://clickhouse.com/docs/guides/oss/deployment-and-scaling/keeper/index.md
[sizing]: https://clickhouse.com/docs/guides/oss/best-practices/sizing-and-hardware-recommendations.md
[rustdocs]: https://clickhouse.com/docs/integrations/language-clients/rust/index.md

<!-- ClickHouse pull requests -->
[pr87414]: https://github.com/ClickHouse/ClickHouse/pull/87414
[pr95014]: https://github.com/ClickHouse/ClickHouse/pull/95014
[pr97279]: https://github.com/ClickHouse/ClickHouse/pull/97279
[pr97590]: https://github.com/ClickHouse/ClickHouse/pull/97590
[pr97682]: https://github.com/ClickHouse/ClickHouse/pull/97682
[pr108624]: https://github.com/ClickHouse/ClickHouse/pull/108624
[pr110881]: https://github.com/ClickHouse/ClickHouse/pull/110881
[pr112326]: https://github.com/ClickHouse/ClickHouse/pull/112326
[pr115304]: https://github.com/ClickHouse/ClickHouse/pull/115304
[pr115334]: https://github.com/ClickHouse/ClickHouse/pull/115334
[pr115397]: https://github.com/ClickHouse/ClickHouse/pull/115397
[pr116290]: https://github.com/ClickHouse/ClickHouse/pull/116290
[pr117551]: https://github.com/ClickHouse/ClickHouse/pull/117551
[pr117555]: https://github.com/ClickHouse/ClickHouse/pull/117555
[pr118822]: https://github.com/ClickHouse/ClickHouse/pull/118822
[pr119032]: https://github.com/ClickHouse/ClickHouse/pull/119032
[pr119848]: https://github.com/ClickHouse/ClickHouse/pull/119848
[pr120312]: https://github.com/ClickHouse/ClickHouse/pull/120312
[pr121398]: https://github.com/ClickHouse/ClickHouse/pull/121398
[pr122503]: https://github.com/ClickHouse/ClickHouse/pull/122503
[pr123003]: https://github.com/ClickHouse/ClickHouse/pull/123003
[pr125495]: https://github.com/ClickHouse/ClickHouse/pull/125495
[pr125719]: https://github.com/ClickHouse/ClickHouse/pull/125719

<!-- PostHog -->
[ph-ops]: https://posthog.com/handbook/engineering/clickhouse/operations
[ph-queries]: https://posthog.com/docs/how-posthog-works/queries
[ph-newproducts]: https://posthog.com/handbook/engineering/databases/clickhouse-queries-new-products
[ph-sql]: https://posthog.com/docs/sql
[ph-pdi]: https://posthog.com/handbook/engineering/clickhouse/schema/person-distinct-id
[ph-events]: https://posthog.com/handbook/engineering/clickhouse/schema/sharded-events
[ph-ch]: https://posthog.com/docs/how-posthog-works/clickhouse
[ph-poe]: https://posthog.com/blog/persons-on-events
[ph-person]: https://posthog.com/handbook/engineering/person-processing
[ph-ingest]: https://posthog.com/docs/how-posthog-works/ingestion-pipeline
[ph-persons]: https://posthog.com/docs/data/persons
[ph-del]: https://posthog.com/docs/privacy/data-deletion

<!-- Others -->
[trql]: https://trigger.dev/blog/how-trql-works
[tb-jwt]: https://www.tinybird.co/docs/forward/administration/tokens/jwt
[tb-mt]: https://www.tinybird.co/blog/multi-tenant-saas-options
[ld]: https://launchdarkly.com/docs/tutorials/row-level-security
[svix]: https://www.svix.com/blog/row-level-security-defense-in-depth/
[snowplow]: https://docs.snowplow.io/docs/destinations/warehouses-and-lakes/rdb/transforming-enriched-data/deduplication
[ocel]: https://arxiv.org/abs/2403.01975
[ocelhtml]: https://arxiv.org/html/2403.01975v1
[oceldb]: https://pypi.org/project/oceldb/
[stackt]: https://arxiv.org/html/2410.00596v1
[ocpmreview]: https://arxiv.org/pdf/2311.08795
[ocelmongo]: https://arxiv.org/pdf/2202.05639
[peerdb]: https://github.com/PeerDB-io/peerdb
[crate-ch]: https://crates.io/crates/clickhouse
[crate-kl]: https://crates.io/crates/klickhouse
[crate-old]: https://crates.io/crates/clickhouse-rs
[chrs]: https://github.com/ClickHouse/clickhouse-rs
[klrs]: https://github.com/Protryon/klickhouse
