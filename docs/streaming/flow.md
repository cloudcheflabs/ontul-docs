# Ontul Flow

**Ontul Flow** is the visual, governed way to build and operate streaming pipelines in Ontul. A
*flow* is a **named, persisted `source → transform → sink` streaming job** you manage from the Admin
UI (**Analytics → Flow**) or the REST API — register it, start/stop it, watch its live metrics and
logs, preview the data it produces, and review its run history.

Under the hood a flow is an [Ontul streaming job](guide.md): the Flow page simply persists the job
definition and submits it as `SUBMIT STREAMING`. Everything the [Streaming Guide](guide.md) documents
about the engine (Flink-style continuous processing, checkpoints, exactly-once for transactional
sinks, the exchange manager) applies to flows.

## Concepts

| | |
|---|---|
| **Flow** | A named pipeline definition, persisted in the replicated cluster metadata store (`flow.def.<name>`). Survives restarts. |
| **Owner** | The user who created the flow. Admins see and manage every flow; other users see and manage only the flows they own. |
| **Run** | One execution of a flow. Each Start creates a run with its own job id; the run is kept in the flow's history so start/stop cycles accumulate. |
| **Status** | `READY` (registered, never run / stopped), `RUNNING`, `STOPPED`/`KILLED`, `FAILED`. |

Runs correlate to a flow by a stable job name `flow-<name>`, so the Flow list, metrics and history are
consistent no matter which master serves the request.

## Lifecycle

```
        create / edit                 Start                    Stop
  (drag-drop or YAML/JSON)  ─────▶  RUNNING  ─────▶  STOPPED  ──┐
        Save (READY)         ◀───── (read-only) ◀────           │
             ▲                                                  │
             └──────────────────────────────────────────────────┘
                         edit only when NOT running
```

- **Create / edit** — build the pipeline on the canvas (pick a source and sink connector, configure
  each node) **or** paste a YAML/JSON spec, then **Save**. A flow is **editable only when it is not
  running**; a running flow is read-only (Stop it to edit).
- **Start** — deploys the flow to the cluster (IAM-enforced, see below). Status becomes `RUNNING`.
- **Stop** — cancels the run cluster-wide; the run is retained in history.
- **Delete** — removes the flow definition (run history is kept for audit).

## The Admin UI Flow page

The first screen is the **flow list**: name, pipeline summary, owner, status, records, and
Start/Stop/Delete actions. **New flow** opens the editor; clicking a flow opens it for viewing/editing.

The editor has three areas:

- **Connector rail** (left) — drag a **source** or **sink** connector onto the matching node, or click
  it. Also shows the running flows.
- **Canvas** (center) — the `source → transform → sink` pipeline. Click a node to configure it in the
  inspector; click a source/sink node to **preview its rows** in the Data tab. Below the canvas a dock
  gives five tabs:
    - **Spec** — the generated `SUBMIT STREAMING` config as **JSON or YAML**, editable. *Apply to
      canvas* parses your edits back onto the nodes, so you can author a flow entirely by pasting a
      spec.
    - **Data** — a live preview of the source/sink table rows (Iceberg/Ontul tables via SQL, JDBC
      sinks queried directly).
    - **Metrics** — status, source phase, records processed, and an ingestion-throughput sparkline.
    - **Logs** — the running job's log, streamed and auto-scrolled (like the cluster topology log
      viewer).
    - **History** — every run of this flow with start/end time, duration, records, who ran it and, when it failed, why.
- **Inspector** (right) — per-node configuration.

## Connectors

Every connector shown is backed by a real engine `StreamSource` / `StreamSink`.

### Sources

| Source | Description | Key settings |
|---|---|---|
| **Kafka** | Consume a topic | connection (KAFKA), topic, format (`json`/`avro`), consumer group |
| **Database CDC** | Debezium change-data-capture | database (`postgres`/`mysql`/`sqlserver`/`oracle`/`db2`), connection, tables, snapshot (`initial`/`never`) |
| **Iceberg** | Incremental read of an Iceberg table | table (`catalog.schema.table`), mode (`append` or `changelog` — the latter emits I/U/D with a `__op` column), start (`latest` — only snapshots committed after the flow starts, or `all` — the whole table first; `earliest` is accepted as a synonym for `all`) |
| **Receiver** | OpenTelemetry logs, traces or metrics sent to this cluster; see [Observability](../features/telemetry.md) | signal (`logs`/`traces`/`metrics`); one running flow per signal |
| **File / object** | Poll an S3 prefix for new newline-delimited objects | connection (S3), path (`s3://bucket/prefix/`), format |
| **NeorunBase** | Poll a NeorunBase (Lakebase OLTP) table | mode (`rest`/`jdbc`), endpoint/JDBC URL, poll query, cursor column |

An **Iceberg** source in `append` mode reads each new data file once, also after a restart and with another number of
workers. The position is part of the flow's checkpoint. When the snapshot it would go on from has been expired, the flow
stops and says so; reset it to start from the current data, or set `failOnDataLoss: false` on the source to go on and
accept the gap. Keep snapshots at least as long as a flow may stand still.

**New flow from a template…** on the Flow page fills in a flow that goes on from the collected telemetry: errors to a
table, to Kafka or to a webhook, and requests per minute with percentiles.

All five relational **Debezium** connectors are bundled — Postgres, MySQL/MariaDB, SQL Server, Oracle
and Db2 — with their JDBC drivers. Credentials resolve from the registered
[connection](../features/connection-id.md) by id, so no database password lives in the flow spec.

From Ontul 1.1.0 the bundled libraries are Debezium **3.5.2.Final** (on Kafka Connect 4.2.2), the Kafka
client **4.2.2** and Apache Iceberg **1.12.0** (1.0.0 shipped Debezium 2.6.2, Kafka client 3.7.0 and
Iceberg 1.11.0). The change-event envelope (`before` / `after` / `op` / `source`) is the one Debezium 3.x
produces on Kafka Connect.

### Sinks

| Sink | Description | Write modes |
|---|---|---|
| **Iceberg** | Write to an Iceberg v2 table | append · upsert · **CDC apply** (latest row per key, hard/soft/ignore delete) |
| **JDBC** | Write to a relational table (Postgres/MySQL/…) | append · **CDC apply** (upsert on c/u/r, delete on d, by key) |
| **Kafka** | Fan out to a topic | at-least-once or transactional |
| **REST / webhook** | HTTP POST batches of rows as JSON | at-least-once |
| **Elasticsearch** | Bulk index | idempotent by doc id |
| **NeorunBase** | Write to NeorunBase (Lakebase OLTP) | rest/jdbc |
| **Console** | Print rows to the worker log | debug |

Iceberg, JDBC (without a window) and transactional Kafka (from a Kafka source) are **exactly-once**
across failures and Stop/Start; the others are at-least-once and never drop a record — see
[Delivery guarantees](guide.md#delivery-guarantees).

A window can compute `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` and the percentiles `P50`, `P90`, `P95` and `P99`. Percentiles
are estimated to within about 1 % of the value, with a fixed amount of memory for each group:

```json
{ "type": "WINDOW", "value": "TUMBLING(SIZE 1 MINUTES)|ts" },
{ "type": "GROUP_BY", "value": "service_name, name" },
{ "type": "AGG", "value": "COUNT(*) AS requests, P95(duration_nanos) AS p95_nanos" }
```

Rows may arrive up to `allowedLatenessMs` (by event time) after newer ones; later rows are left out of a window that
is already written. The files of one Iceberg commit are always taken together, so a flow that catches up after a stop
gives the same result as one that kept running.

### CDC apply — Iceberg & JDBC

When the source carries change events (a CDC source, or an Iceberg `changelog` source), the sink can
**materialize a replica** instead of appending every event. Rows carry an operation column (`__op`:
`c`/`u`/`r` = upsert, `d` = delete); the sink applies them by primary key:

- **Delete handling** — `hard` (equality-delete tombstone, row removed at the next commit), `soft`
  (row kept, a deleted-flag column set and a deleted-at timestamp stamped), or `ignore` (drop deletes).
- **Slowly-changing dimension** (Iceberg) — **Type 1** overwrites in place; **Type 2** closes the
  current version (sets `valid_to` + `is_current=false`) and appends a new version, using the CDC
  *before* image so no re-read is needed.

## SUBMIT STREAMING config

The Flow page persists and submits this JSON (also reachable directly via
`POST /v1/api/sql` with `SUBMIT STREAMING <config>`). A source is either a legacy `kafka` node or a
generic `source` node with a `type`; the sink is a `sink` node with a `type` (plus a `write` block for
Iceberg CDC apply).

```json
{
  "source": {
    "type": "cdc",
    "connector": "postgres",
    "connectionId": "pg-sales",
    "tables": ["public.orders"],
    "snapshot": "initial"
  },
  "operations": [
    { "type": "FILTER", "value": "amount > 50" },
    { "type": "SELECT", "value": "order_id, customer_id, amount" }
  ],
  "sink": { "type": "table", "table": "ice.sales.orders", "schemaEvolution": "add" },
  "errorSink": { "type": "table", "table": "ice.sales.orders_rejected" },
  "write": {
    "mode": "cdc",
    "keys": ["order_id"],
    "delete": "soft",
    "opColumn": "__op",
    "deletedFlag": "is_deleted",
    "deletedAt": "deleted_at"
  },
  "commitIntervalMs": 1000,
  "numWorkers": 2,
  "durationMs": 9999999999
}
```

A Kafka → JDBC append flow is simpler:

```json
{
  "kafka": { "connectionId": "kafka-prod", "topic": "orders", "format": "json", "groupId": "orders-cdc" },
  "operations": [{ "type": "FILTER", "value": "amount > 50" }],
  "sink": {
    "type": "jdbc",
    "jdbcUrl": "jdbc:postgresql://pg:5432/app",
    "tableName": "orders_sink",
    "username": "app", "password": "…",
    "batchSize": 1
  },
  "commitIntervalMs": 1000, "numWorkers": 1
}
```

The `write` block may sit at the top level, as above, or inside the sink node as `sink.write`; the
Admin UI's Flow builder saves it as `sink.write`, and a block inside the sink wins when both exist.
History-keeping SCD Type 2 (valid-from / valid-to rows) is not implemented; CDC apply keeps the latest
row per key.

For a JDBC **CDC-apply** sink, put `mode`/`opColumn`/`keys` on the sink node itself (JDBC does not use
a separate `write` block).

## Data quality — rejected records

A record a flow cannot decode (malformed JSON, an undecodable Avro payload, an empty value) is
**rejected**: it never reaches the sink, and it is **counted**. The count is visible as **Rejected**
in the Flow list, the header metrics, the Metrics tab and each run's history row, and the reason is
logged (`json_parse`, `avro_decode`, `empty_payload`).

!!! note "A rejected record is not a processed record"
    `Records` counts rows written to the sink; `Rejected` counts rows that were dropped before it.
    They never overlap, so `Rejected > 0` always means data did not arrive at the target.

To keep the rejected records instead of only counting them, name a **quarantine table** with
`errorSink` (Admin UI: the sink panel's *Rejected records → Quarantine table* field):

```json
{
  "source": { "type": "kafka", "connectionId": "kafka-prod", "topic": "orders", "format": "json" },
  "sink": { "type": "table", "table": "ice.sales.orders" },
  "errorSink": { "type": "table", "table": "ice.sales.orders_rejected" }
}
```

The quarantine table has a **fixed, source-independent schema** — it holds records whose own shape
could not be trusted:

| column | type | |
|---|---|---|
| `__flow` | string | the flow (job) that rejected the record |
| `__reason` | string | `json_parse` / `avro_decode` / `empty_payload` / `schema_mismatch` |
| `__error` | string | the underlying failure message |
| `__source` | string | where it came from, e.g. `orders-0@1523` |
| `__payload` | string | the raw record, verbatim, for replay (truncated at 64 KB) |
| `__ts` | bigint | rejection time, epoch millis |

It is created on first write, appended at each checkpoint, and governed like any other write target:
the flow's owner needs `data:Insert` on it, and it appears in the flow's audit `tables`. Quarantining
is **best-effort** — if the quarantine table itself cannot be written, the flow keeps running and the
records stay counted, with an error in the log.

## Schema drift

A source's shape is not frozen: someone runs `ALTER TABLE … ADD COLUMN` upstream, or a producer
starts emitting a new JSON field. `sink.schemaEvolution` decides what a flow does about it:

| mode | behavior |
|---|---|
| `add` *(default)* | A column the target table does not have is **added** to it, and `int`→`long` / `float`→`double` are promoted, before the batch is written. |
| `none` | The table schema wins — a new source column is ignored. |
| `strict` | Drift **fails the flow** instead of guessing. Use when the target schema is a contract. |

```json
{ "sink": { "type": "table", "table": "ice.sales.orders", "schemaEvolution": "add" } }
```

Only additive, read-compatible changes are ever applied — exactly the set Iceberg can make without
rewriting committed data files. A column the source **dropped** is deliberately left in the table
(later rows carry `NULL`), because one absent field in one batch is not evidence the column is gone.
Anything narrowing or incompatible is refused: `strict` fails, otherwise the table keeps its type.

Schema drift applies to the **Iceberg sink**. A JDBC sink writes to a table whose schema the target
database owns — add the column there.

## Lag

**Lag** answers "is this flow keeping up":

- **records** — Kafka consumer lag (log end offset − our position), summed over the partitions this
  flow's workers own.
- **time** — how old the newest record processed is. For CDC this is the source database's own change
  timestamp, and it is the only meaningful lag for a change log (there is no row count to be behind
  by).

Both are surfaced in the Flow list and Metrics tab (`1,204 rec · 2.3s`), in the periodic progress line
in the flow's log, and on the job status API as `sourceLag` / `sourceLagMs`. A flow's worker count is
fixed for a run: to scale one out, **Stop → change `numWorkers` → Start**. A flow keeps its checkpoints
under its **state id** (below), so the new run resumes from the last completed checkpoint — offsets and window
state, redistributed by key over the new worker count. Nothing is lost; an exactly-once sink also
reprocesses nothing, an at-least-once sink may receive the records read after that checkpoint again.
Set `"startFrom": "fresh"` in the flow config to start one run over instead (for a CDC source this also
discards the worker's Debezium offsets, so it takes its snapshot again), or **Reset** the flow (below).

## Flow state: delete and reset

A flow keeps its progress under a **state id**: `flow-<name>-<instance>` (shown as `stateId` in
`GET /admin/flows`). The instance is assigned when the flow is created and kept across edits, stops and
starts; a flow saved before instance ids keeps `flow-<name>`, and a `stateId` set in the flow config is used
as it is. Under the state id live:

- its **checkpoints** (in the exchange: `checkpoints/<stateId>/`, local disk or S3);
- for a **CDC** source, Debezium's offset file and schema history on the worker
  (`cdc-offset-<stateId>.dat`, `cdc-schemahistory-<stateId>.dat` under the worker's data dir), the
  PostgreSQL replication slot `ontul_<stateId>` and the publication `ontul_pub_<stateId>` (unless the
  source sets `slotName` / `publicationName`);
- for a **Kafka** source, the default consumer group `ontul-stream-<stateId>` (unless the source sets `groupId`);
- the offsets an exactly-once Iceberg sink stamps into its snapshots.

**Deleting a flow deletes its state**: the job is stopped, then every worker removes the offset / schema-history
files and the checkpoints of that state id, and one worker drops the replication slot and the publication Ontul
created (a slot nobody reads keeps WAL on the source database forever). `DELETE /admin/flows/<name>` answers what
was removed:

```json
{"status": "ok",
 "state": {"stateId": "flow-orders-1a2b3c4d",
           "workers": [{"worker": "worker-1", "removedFiles": ["cdc-offset-flow_orders_1a2b3c4d.dat"], "checkpointsDeleted": 3},
                       {"worker": "worker-2", "removedFiles": [], "checkpointsDeleted": 3}],
           "source": {"worker": "worker-1", "slot": "ontul_flow_orders_1a2b3c4d", "slotDropped": true,
                      "publicationDropped": "ontul_pub_flow_orders_1a2b3c4d"}}}
```

What could not be removed (a worker that is down, a source that cannot be reached) is reported there and does not
fail the delete. A flow created again with the same name gets a new instance, so it never resumes the deleted
one's state either way: a CDC flow takes its snapshot again. (A deleted flow's offsets used to stay on the worker,
and a new flow of the same name found *"a previous offset indicating a completed snapshot"* and loaded nothing.)

**Reset** — the **Reset** button in the Flow list, or `POST /admin/flows/<name>/reset` — makes the next start
begin from scratch while keeping the definition and run history: no checkpoint, no offsets; a CDC source takes
its snapshot again, a Kafka source reads from its starting position (`autoOffsetReset`) under a new default
consumer group. The flow must be stopped (`409 flow is running — stop it before resetting it` otherwise). Its state is
deleted as on delete, and it gets a new instance:

```json
{"status": "ok", "previousStateId": "flow-orders-1a2b3c4d", "stateId": "flow-orders-9f8e7d6c", "state": {...}}
```

The sink table is not touched by either: to load a CDC snapshot again into an empty table, drop or truncate the
sink first (`DROP TABLE`; the flow creates it again), or use a CDC-apply / upsert sink, which applies the snapshot
as upserts.

## Keeping the sink table fast

A streaming flow commits on an interval, so it naturally produces many small files. Ontul compacts
them **in the background, concurrently with the flow** — no need to stop ingestion:

- Enable per-table compaction (cron or fixed interval) under **Iceberg → Maintenance** in the Admin
  UI, or with `ALTER TABLE … EXECUTE optimize(…)`.
- Concurrent-write safety is built in: a cooldown window excludes the files an active writer is
  still appending to, `skip_active_partitions` leaves a partition a flow is currently writing
  untouched, and commits retry with a sequence-number margin.

See **[Iceberg Maintenance](../iceberg/maintenance.md)** for the full set of operations (compaction,
expire snapshots, remove orphan files, rewrite position deletes) and their tuning.

## Governance (IAM)

Flows are governed like the rest of Ontul — see [IAM](../features/iam.md).

- **Starting a flow** runs it as the user and enforces the same table-level RBAC as SQL DML: an
  Ontul-catalog `table` sink needs `data:Insert` (plus `data:Update`/`data:Delete` for a cdc/upsert
  write mode); an Ontul-catalog `table` source needs `data:Select`. External systems
  (Kafka/CDC/JDBC/…) are reached through their registered [connection](../features/connection-id.md)
  credentials.
- **Visibility & management** are **owner-scoped**: admins see and manage all flows; a non-admin user
  sees and can start/stop/edit/delete only the flows they own.

## Lineage & audit

Starting a flow is captured by Ontul governance exactly like SQL DML — no configuration:

- **[Audit Log](../features/audit-log.md)** — the start is recorded as a `data:Write` event with the
  **sink** as the `resource` and **every source and sink dataset** in `tables`, alongside who started
  it and the full `SUBMIT STREAMING` config. An IAM-refused start is recorded with `decision=DENY`.
- **[Data Lineage](../features/data-lineage.md)** — a lineage edge is recorded from the flow's
  **source(s) → sink** (and emitted as an OpenLineage event when `ontul.lineage.openlineage.url` is
  set). Ontul-catalog tables appear under their `catalog.schema.table` name so a flow's edge lines up
  with SQL-DML lineage; external systems use a scheme-prefixed dataset id — `kafka://<topic>`,
  `cdc://<connector>/<table>`, `jdbc://<table>`, `es://<index>`, `http://<endpoint>`,
  `neorunbase://<table>`, or the S3 path for a file source.

Both are best-effort and never block or fail the flow submission.

## Storage & failover

A flow is a distributed streaming job; if a worker dies, the job restarts on the live workers from its
last completed checkpoint via the **exchange manager** (see [Checkpointing](guide.md#checkpointing)). For real deployments run the exchange (and job logs) on **S3**
so state is not tied to a single worker's disk — configurable at runtime from **Storage** in the Admin
UI, applied cluster-wide without a restart. See [Configuration](../reference/configuration.md) for the
`ontul.exchange.*`, `ontul.job.logs.*` and `ontul.flow.*` properties.

## See also

- [Streaming Guide](guide.md) — the engine, SUBMIT STREAMING, SDK APIs, windowing, Iceberg sink modes.
- [Kafka integration](../features/kafka-integration.md), [Connections](../features/connection-id.md),
  [IAM](../features/iam.md), [Iceberg integration](../features/iceberg-integration.md).
- [Iceberg Maintenance](../iceberg/maintenance.md) — compaction that runs alongside a live flow.
