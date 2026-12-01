# Signals is a store that only receives

Signals never connects out to read from a customer's system, and stores no credential that grants access to one. Data comes in only by being pushed in Signals' own format, through the Push API (single signals and batches, deduplicated by `source` plus `id`). The build brief planned four ways in: Push, Hook (third-party webhooks), Sync (scheduled pulls from warehouses, databases, REST APIs and file folders) and Stream (consuming Kafka or MQTT). Hook, Sync and Stream are dropped from Signals. Receiving foreign payloads, transforming them, file uploads, schedules, pulls, event-bus consumers and fetching extra data all live outside Signals. In the first release the customer's coding agent writes them as its own jobs, in the customer's infrastructure and with the customer's secrets. Signals serves short recipes for the common cases. Later, a separate Formbricks Workflows project takes this work over.

We chose this to keep Signals a store with strong connections on both sides, rather than a second job-running engine. Hub's background workers (enrichment, reconcilers, retries) already show how much that machinery grows. Most standalone customers self-host inside their own Azure or AWS, where their own jobs can already reach their data.

## Considered options

- **Signals pulls (Sync and Stream, as in the brief).** Signals would own scheduling, cursors, retries and connector credentials, which is the Fivetran or Airbyte model. We rejected it because it puts customer secrets and long-running jobs into a store that should hold neither.
- **Route data in through Formbricks Workflows now.** Today's engine runs one job per incoming call, allows 10,000 calls a day per workflow and runs a single worker inside the web app. It is not built for event volume, and it is still changing quickly.

## Consequences

- Two things that look like data-in work stay inside Signals:
  - Naming signals from stored browser interactions, because it is a definition over data Signals already holds and it also applies to the past.
  - Checking pushed signals against their registered type, and holding invalid ones with the reason until they are sent again.
- Jobs need not track their exact position. They re-send overlapping windows, and deduplication by `source` plus `id` makes the overlap harmless. A later change to the same record gets its own signal id.
- Signals cannot see a customer's job fail, only that data stops arriving. Each source declares how often data should arrive. Signals marks it late when nothing comes, and analysis results carry a "stale source" warning.
- Export to the customer's lake follows the same rule. The customer's job fetches export files through the API, or, when self-hosted, Signals writes them as the cloud identity it runs as. Signals never stores a bucket key.
