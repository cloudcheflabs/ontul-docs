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
- **Cluster restart** — a running flow goes on by itself when the cluster is stopped and started again
  (a reboot, a patch), or when the master that ran it is gone: see [Storage & failover](#storage-failover).
  A flow you stopped stays stopped.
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
| **Iceberg** | Incremental read of an Iceberg table | table (`catalog.schema.table`), mode (`append` or `changelog` — the latter emits inserts, updates and deletes with a `__op` column), start (`latest` — only snapshots committed after the flow starts, or `all` — the rows the table holds first; `earliest` is accepted as a synonym for `all`) |
| **Receiver** | OpenTelemetry logs, traces or metrics sent to this cluster; see [Observability](../features/telemetry.md) | signal (`logs`/`traces`/`metrics`); one running flow per signal |
| **File / object** | Poll an S3 prefix for new newline-delimited objects | connection (S3), path (`s3://bucket/prefix/`), format |
| **NeorunBase** | Poll a NeorunBase (Lakebase OLTP) table | mode (`rest`/`jdbc`), endpoint/JDBC URL, poll query, cursor column |

An **Iceberg** source in `append` mode reads each new data file once, also after a restart and with another number of
workers. The position is part of the flow's checkpoint. When the snapshot it would go on from has been expired, the flow
stops and says so; reset it to start from the current data, or set `failOnDataLoss: false` on the source to go on and
accept the gap. Keep snapshots at least as long as a flow may stand still.

In `changelog` mode the source reads what each new snapshot changed: rows of added data files are `c`, rows hidden by
added delete files (equality deletes, position deletes and v3 deletion vectors) are `d`. An `UPDATE` is a `d` of the
old row and a `c` of the new one in the same snapshot. With start `all` it first copies the rows of the snapshot that
is current when the flow starts, as `c`, read with that snapshot's deletes applied, and then follows the snapshots
after it. The copy keeps its place in the checkpoint (the file and the rows handed over), so a restart in the middle of
it goes on where it was. One worker reads a changelog: changes have an order.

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
| **Iceberg** | Write to an Iceberg table | append · upsert · **CDC apply** (latest row per key, hard/soft/ignore delete) · **History (SCD 2)** (every version of a key) |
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

### Choosing a write mode

A sink's write mode decides what one row of the target is. The same change stream gives very different tables:

| Write mode | One row per | A delete | The target is | Use it for |
|---|---|---|---|---|
| **Append** | event | is a row too, with its kind in the operation column | everything that happened, in order | events, facts, an audit trail of changes |
| **Upsert** | key | is not applied | the latest row of each key, nothing removed | rows that only get newer (the last reading of a sensor) |
| **CDC apply** (SCD Type 1) | key | removes the row (hard) or marks it (soft) | a copy of the source as it is now | replicas, current dimensions |
| **History** (SCD Type 2, Iceberg) | version | closes the current version | every state each key was in, with when | dimensions you report on "as of" a date |

An example. Customer 1 signs up in Seoul, moves to Busan, then to Daejeon, and leaves:

| Event | Append adds | CDC apply holds | History holds |
|---|---|---|---|
| insert (Seoul) | 1 row | `1 Seoul` | `1 Seoul  from t1  current` |
| update (Busan) | 1 row | `1 Busan` | `1 Seoul  t1..t2`, `1 Busan  from t2  current` |
| update (Daejeon) | 1 row | `1 Daejeon` | ..., `1 Busan  t2..t3`, `1 Daejeon  from t3  current` |
| delete | 1 row | *(no row)* | ..., `1 Daejeon  t3..t4` (deleted) |
| **rows in the end** | **4** | **0** | **3** |

Append keeps the events; CDC apply keeps the present; History keeps the past and the present. A delete adds no row
to History: it rewrites the current version with its end (and, with a deleted flag column, marks it deleted). The
Flow builder says under **Write mode** what the chosen mode keeps.

In Append the operation column of a change source (`__op`: `c`, `u`, `r` or `d`) is an ordinary column of the target,
so the kind of each change is kept; rename it in the transform if you like (for example `__op AS change_kind`).

### CDC apply — Iceberg & JDBC

When the source carries change events (a CDC source, an Iceberg `changelog` source, or any source whose rows have an
operation column), the sink can **materialize a replica** instead of appending every event. Rows carry an operation
column (`__op`: `c`/`u`/`r` = upsert, `d` = delete); the sink applies them by primary key and keeps the latest row of
each key:

- **Delete handling** (Iceberg) — `hard` (equality-delete tombstone, row removed at the next commit), `soft` (row
  kept, a deleted-flag column set and a deleted-at timestamp stamped), or `ignore` (drop deletes).
- The operation column is not a column of the target table.

**Keyed writes and one commit.** Upsert, CDC apply and History keep the last change of each key until the commit
(the checkpoint, or the commit interval without one) and write only that. An Iceberg equality delete hides rows of
*earlier* commits only, so a key changed twice before one commit used to keep both rows, and a row inserted and deleted
before one commit stayed; both are written correctly from 1.1.0 (ontul#46). On a partitioned table a delete is
written as a delete as well (it was written as an upsert). The changes of one commit count against the writer's memory
budget (`ontul.iceberg.writer.max.buffered.bytes` / `.heap.fraction`); a commit whose changes do not fit fails with the
reason — commit more often or raise the budget. A key must reach one worker: with several workers, read from a source
that keeps a key on one partition (a Kafka topic keyed by it), or run the flow on one worker.

### History — SCD Type 2 (Iceberg)

**History (SCD 2)** keeps every version of a key instead of only the latest. The target table has the source's columns
and three more (their names are settings):

| Column | Type | Meaning |
|---|---|---|
| `valid_from` | timestamp with time zone | when this version became current |
| `valid_to` | timestamp with time zone | when it was replaced or deleted; `NULL` for the current version |
| `is_current` | boolean | `true` for the one current version of a key |
| `is_deleted` *(optional)* | boolean | `true` on the version a delete closed, `false` on every other; only when a deleted flag column is set |

For each change of a business key:

- **insert or update** — the current version is closed (`valid_to` = the change time, `is_current = false`) and the
  change is written as the new current version (`valid_from` = the change time).
- **delete** — the current version is closed; no new version. With a **deleted flag** column, that version says
  `true`, so a deleted key is found with `WHERE is_deleted` (without one: a key with no current version). A key
  inserted again after a delete starts a new current version; the deleted one stays as it was.
- **the same values** as the current version (in every column but the three above) — nothing is written. A source
  that sends a row again (a replayed snapshot, a compaction read as new files) makes no versions.
- a delete and an insert of the key in the same source batch are one **update** (that is how an Iceberg changelog and
  Debezium describe an update).

The **change time** is the value of the *change time column* when one is set (a timestamp, epoch milliseconds or
ISO-8601 text: an `updated_at`, Debezium's `ts_ms`), otherwise the time the version is written. It always moves forward
within a key: a change older than the current version gets the current version's start plus one microsecond, so the
versions of a key never overlap. The closed version ends exactly where the next one starts:

```sql
-- the dimension as it was at a point in time
SELECT * FROM iceberg.sales.customer_hist
WHERE valid_from <= TIMESTAMP '2026-12-01 00:00:00 UTC'
  AND (valid_to IS NULL OR valid_to > TIMESTAMP '2026-12-01 00:00:00 UTC');

-- the current dimension
SELECT * FROM iceberg.sales.customer_hist WHERE is_current;

-- deleted keys and when (with a deleted flag column)
SELECT customer_id, valid_to AS deleted_at FROM iceberg.sales.customer_hist WHERE is_deleted;

-- the same without one: keys that have no current version
SELECT customer_id, max(valid_to) AS deleted_at FROM iceberg.sales.customer_hist
GROUP BY customer_id HAVING SUM(CASE WHEN is_current THEN 1 ELSE 0 END) = 0;
```

How it is written:

- Versions are upserted on (business key, `valid_from`): closing a version rewrites that version with its end set. The
  write goes through the same single committer as every Iceberg sink, so it is exactly-once across failures and
  Stop / Start.
- To close a version the sink needs its values. A key changed since the last commit the master finished is answered
  from memory; any other key is read from the target table (its deletes applied), `ontul.flow.scd2.lookup.keys`
  (default 500) keys per read. The read is pruned by the key column's bounds when the key is one integer or text column.
- An SCD 2 flow runs on **one worker** (each key's current version is closed in one place); the master gives it one,
  and a flow saved with more workers is refused with the reason.
- The flow creates the target table with the version columns when it does not exist. An existing table gets a
  missing deleted flag column added (schema evolution `add`, the default); versions written before it say `NULL`.
  The other columns must be there with these types. The target is written on its main branch (not a WAP branch). A partitioned target must be
  partitioned by the business key (or `valid_from`).

In the Admin UI choose the Iceberg sink, **Write mode → History (SCD 2)**, the **Business keys**, and under
**History columns** the column names, the optional change time column and the optional deleted flag. In the spec:

```json
"sink": {
  "type": "table",
  "table": "iceberg.sales.customer_hist",
  "write": {
    "mode": "scd2",
    "keys": ["customer_id"],
    "validFrom": "valid_from",
    "validTo": "valid_to",
    "current": "is_current",
    "timeColumn": "updated_at",
    "deletedFlag": "is_deleted",
    "opColumn": "__op"
  }
}
```

`timeColumn` and `deletedFlag` are optional. Without an operation column every row is an insert or update.

### Iceberg → Iceberg

An **Iceberg** source in `changelog` mode starting from `all`, and an **Iceberg** sink, keep a second table in step with
the first:

| Sink write mode | The target is |
|---|---|
| **CDC apply** (keys, delete `hard`) | a copy: the same rows as the source, row for row |
| **History (SCD 2)** | the source's history: every version of every key, from the moment the flow started |
| **Append** | every change as a row (with `__op` dropped); use it to keep an audit trail |

The copy starts with the rows the source holds (its deletes applied), then follows every `INSERT`, `UPDATE`, `DELETE`
and `MERGE` on it, also those of other engines (Trino, Spark) — what counts are the snapshots. A source that is
partitioned or sorted differently from the target is fine; the target keeps its own layout. The source must keep its
snapshots at least as long as the flow may stand still (see above).

```json
{
  "source": { "type": "iceberg", "table": "iceberg.sales.customer", "mode": "changelog", "snapshot": "all" },
  "operations": [],
  "sink": { "type": "table", "table": "iceberg.mart.customer_copy",
            "write": { "mode": "cdc", "keys": ["customer_id"], "delete": "hard", "opColumn": "__op" } },
  "numWorkers": 1
}
```

A filter or a column list in the transform narrows what is copied: a row the filter leaves out is not written, and
its delete is not either, so filter on columns that do not change (or on the key).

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
CDC apply keeps the latest row per key; **History (SCD 2)** keeps every version (see
[History — SCD Type 2](#history-scd-type-2-iceberg)).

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

**When a master is gone, or the whole cluster restarts.** The master that runs a flow refreshes the flow's
status in the replicated metadata store every `ontul.flow.status.persist.interval.ms` (5 s), whether or not a
checkpoint comes. The leader looks at every flow every `ontul.flow.recovery.interval.ms` (10 s). A flow whose
status says `RUNNING`, or waiting to restart (`SUBMITTED`, `PLANNING`), and has not been refreshed for twice
`ontul.flow.status.freshness.ms` (30 s) has lost its master. The leader stops whatever is left of that run and
starts the flow again, as the user who started it, from its last completed checkpoint. So the flow does not
repeat or skip records.

| Status before the stop | After the cluster is back |
|---|---|
| `RUNNING`, or waiting to restart (`SUBMITTED` / `PLANNING`, e.g. the workers went down first) | Started again from its last checkpoint, within about half a minute |
| `STOPPED` (somebody pressed **Stop**) | Left stopped |
| `FAILED` / `KILLED` (out of retries, or a fatal error) | Left as it is: fix the cause, then **Start** |
| Finished (a bounded source reached its end) | Left as it is |

If the flow cannot be started (for example, the user who started it was deleted, or lost the permission), the
leader logs the reason once and keeps trying. Set `ontul.flow.auto.resume=false` to leave ordinary flows stopped
after such a restart. [Telemetry](../features/telemetry.md) collection flows are always started again, because
their senders cannot be asked to send once more.

## See also

- [Streaming Guide](guide.md) — the engine, SUBMIT STREAMING, SDK APIs, windowing, Iceberg sink modes.
- [Kafka integration](../features/kafka-integration.md), [Connections](../features/connection-id.md),
  [IAM](../features/iam.md), [Iceberg integration](../features/iceberg-integration.md).
- [Iceberg Maintenance](../iceberg/maintenance.md) — compaction that runs alongside a live flow.
