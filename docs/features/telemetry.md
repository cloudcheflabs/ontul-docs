# Observability (OpenTelemetry)

Ontul collects **logs, traces and metrics** from any application that speaks OpenTelemetry, keeps them in **Iceberg tables on your object storage**, and shows them on its own console: log search, trace timelines, a service map, metric charts, dashboards and alerts. There is no separate log, trace or metric database to run. What is collected is ordinary Iceberg data, so SQL, BI tools, Trino and Spark read it as well.

```
applications ──OTLP/HTTP──▶ load balancer ──▶ Ontul masters (port 4318)
                                                   │  internal protocol, encrypted
                                                   ▼
                                     receivers of an Ontul Flow on the workers
                                                   │  write-ahead log on S3  ──▶ "200 OK"
                                                   ▼
                                       transform ──▶ Iceberg tables
```

A request is answered `200` only after it is in the write-ahead log on the object storage. A worker, a master or the catalog can then fail without losing what was acknowledged.

## Turning it on

1. On **every node**, set this in `ontul.properties` and restart:

    ```properties
    ontul.telemetry.enabled=true
    ```

2. With more than one worker, put the exchange on S3 (**Storage** screen). On local disk only one worker can be used.
3. Open **Observability > Logs**, choose the Iceberg catalog and the schema (`otel` by default), and press **Start collecting**. Ontul creates the tables `logs`, `spans` and `metrics`, one flow for each (`otel-logs`, `otel-spans`, `otel-metrics`), and their maintenance: compaction, snapshot expiry and retention (14 days for logs and traces, 90 for metrics; change it on the Maintenance screen).
4. Put the masters' port `4318` behind your load balancer (health check: `GET /health`). The workers' receiver port (`ontul.worker.internal.port` + 2000) is internal: only the masters use it, and it refuses anything that is not encrypted with the cluster's key.

Collection stays on until you stop it. When the master that runs a collection flow is gone, or the whole cluster is
stopped and started again (a reboot, a patch), the leader starts the flows again by itself within about half a minute
of the masters and workers being back; what the workers acknowledged meanwhile is in the exchange and is written then.
Only a flow somebody stopped (or one that failed for good) stays stopped.

## Sending

Any OpenTelemetry SDK, agent or Collector works, with the protocol set to **`http/protobuf`**:

```bash
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_EXPORTER_OTLP_ENDPOINT=http://ontul.example:4318
export OTEL_EXPORTER_OTLP_HEADERS="Authorization=Token%20<token>"
export OTEL_SERVICE_NAME=shop
java -javaagent:opentelemetry-javaagent.jar -jar shop.jar
```

The token is the one of an Ontul access key (**IAM > Access Keys**). Its user needs this policy, and nothing else:

```json
{ "Effect": "Allow", "Action": ["telemetry:Write"], "Resource": ["telemetry:signal:*"] }
```

| Answer | Meaning |
|---|---|
| `200` | Stored |
| `401` / `403` | No valid credential / no `telemetry:Write` on this signal |
| `413` | More than `ontul.telemetry.max.request.bytes` uncompressed: send smaller batches |
| `415` | Not `application/x-protobuf` |
| `429` / `503` | Busy / not stored at the moment. OpenTelemetry clients send the batch again |

If a connection breaks before the answer arrives, the client sends the batch again and it can be there twice. It is never missing without an error.

## Looking at it

**Logs.** Time range, service, level and search text. All words must occur in the message or the stack trace, in any case:

| Search | Finds |
|---|---|
| `timeout payment` | lines with both words |
| `"read failed"` | the phrase |
| `-health` | lines without the word |
| `trace_id:4bf9…`, `host:node-1`, `logger:…`, `thread:…`, `exception:…` | lines whose field has this value |

1,000 lines are shown at first (up to 5,000 at a time) with **Load older lines** for more; the bars count every line that matches. **Live** shows new lines within about a second, from the receivers' memory, before they are in the table. A line opens to its full text, attributes and, when it has one, its trace.

**Traces.** Search by service, operation, duration or errors; a trace opens as a timeline with the attributes, events and logs of each span. **Service Map** shows which service calls which, with rate, errors and duration.

**Metrics.** Pick a metric and how it is drawn: lines, bars, a table of the values, or a heatmap for a histogram. A **query** has these parts:

| Part | What it does |
|---|---|
| Statistic | gauges: `avg`, `min`, `max`, `last`; counters: `rate` (per second), `increase` (per step); histograms: `p50`, `p90`, `p95`, `p99`, `avg`, `rate` |
| Aggregate | how the exporters of one line are put together: `sum`, `avg`, `min`, `max`. For example, the heap of a process is the `sum` of the `last` value of each memory pool |
| Split by | one line per value of a label: `service`, `instance` (service.instance.id), `host` (host.name), a point attribute such as `http.route`, or a resource attribute as `resource.<key>`. Several labels are separated by commas |
| Filter | `key=value`, `key!=value`, `key=~regex`, `key!~regex`, separated by commas, on the same labels. Example: `jvm.memory.type=heap,http.response.status_code=~5..` |

The time step adapts to the range and is never shorter than the interval between points, so an agent that exports every 60 seconds draws 1-minute steps without gaps. As in Prometheus, a cumulative counter or histogram counts from its first point in the range.

**Dashboards** arrange panels on a 12-column grid. A panel shows one or more queries as a **time series**, **bars**, **stat** (one large number with a sparkline), **gauge**, **bar gauge**, **heatmap**, **table**, or a count of **log lines**. Each panel has a unit (bytes, seconds, percent, requests per second, …), decimals, min and max, stacking, fill, log scale, a legend (a list, or a table with mean, max, min, last, first, sum) and **thresholds** that color the value and draw lines on the chart.

- The panels of a dashboard share one crosshair. Drag across a chart to zoom in. **Zoom out** doubles the range, and the arrows move it earlier or later.
- Click a legend entry to draw only that series; Ctrl/⌘-click adds or removes series.
- **Variables** (for example `$service` and `$instance`) are lists above the panels, read from the collected data. Queries use them in a service, filter or split. Choosing **All** leaves the filter out. The choice is part of the link.
- **Inspect** shows the values of a panel, **Explore** opens its query on the Metrics screen, and **View** shows it full screen.
- Panels below the visible part of the page are read when they are scrolled to.
- **Built-in dashboards** come with Ontul: **JVM** (memory, threads, CPU, GC; for the OpenTelemetry Java agent and Cloud Chef Labs products), **HTTP servers** (rate, errors, latency percentiles and heatmap, from `http.server.request.duration`) and **Kafka** (the JMX metrics of the agent's `kafka-broker` rules). They are read-only: **Save as copy** to change one.

**Alerts** compare a metric or a number of log lines with a limit every minute and use the notification targets of [Data Quality](data-quality.md). A metric alert can filter and aggregate in the same way as a query.

## Who may see what

The screens run as the signed-in user, so `data:Select`, row filters and column masks on the three tables apply exactly as in SQL. To show a team only its own service:

```json
{
  "Effect": "Allow",
  "Action": ["data:Select"],
  "Resource": ["data:table:iceberg.otel.*"],
  "Condition": "service_name = 'shop'"
}
```

For a user with such a limit, **Live** searches the table every five seconds instead of reading the receivers' memory.

Values of attributes named `password`, `token`, `authorization`, `api_key` and so on are replaced by `***` **before anything is stored** (`ontul.telemetry.redact.keys`). Text inside a log message is not changed: do not log secrets.

## Going on from the tables

The **Flow** screen has templates that read the collected data as it arrives: errors to a table of their own, to Kafka or to a webhook, and requests per minute with p95 and p99. See [Ontul Flow](../streaming/flow.md). In SQL:

```sql
SELECT service_name, count(*) AS errors
FROM iceberg.otel.logs
WHERE ts >= TIMESTAMP '2026-12-15 00:00:00' AND level = 'ERROR'
GROUP BY service_name ORDER BY errors DESC LIMIT 10;
```

## Why a search is quick

The tables are partitioned by day, and a search reads from the newest end and stops when the page is full. Inside a file, whole row groups are skipped using column statistics, a Bloom filter on `trace_id`, and a **text index** of the log message: a small file next to the table for each data file, saying which row groups cannot hold the searched text. The index is on the object storage too, and the result is the same with or without it. For a table of your own:

```sql
ALTER TABLE iceberg.app.events SET PROPERTIES ('ontul.text-index.columns' = 'message');
```

It is made for files written or compacted from then on.

## Sending Ontul's own logs, traces and metrics

**Observability > OpenTelemetry Export** (administrators) makes every Ontul node send its own telemetry to any OTLP/HTTP receiver: this cluster, another Ontul, or another product. It is **off by default**. Saving applies to all nodes without a restart, and the table below the form shows each node's state. A query is one trace over the master and the workers, its values replaced by `?`. Requests that carry a W3C `traceparent` header, over REST or Flight SQL, join the caller's trace.

The other Cloud Chef Labs products have the same screen, so one request can be followed from a pipeline through Ontul to the object storage.

## Settings

All keys start with `ontul.telemetry.` (collecting) or `ontul.otel.export.` (sending) and are described in `ontul.properties`. The ones most often changed:

| Key | Default | |
|---|---|---|
| `ontul.telemetry.http.port` | `4318` | OTLP/HTTP port of the masters |
| `ontul.telemetry.max.inflight.bytes` | 256 MB, at most a tenth of the heap | What a master holds before it answers `429` |
| `ontul.telemetry.wal.max.bytes` | 10 GB per worker | What may wait while the table cannot be written |
| `ontul.telemetry.retention.days.logs`, `.traces`, `.metrics` | 14, 14, 90 | Used when collecting is started |
| `ontul.telemetry.search.max.lines` | 5000 | Lines in one answer |
| `ontul.telemetry.tail.buffer.bytes` | 16 MB per worker | Newest lines kept in memory for **Live** |
| `ontul.telemetry.metrics.max.points` | 200000 | Points one metric query may read |
| `ontul.telemetry.metrics.max.steps` | 240 | Most time steps on one chart |
| `ontul.telemetry.metrics.max.series` | 20 | Lines one query draws (the largest) |
| `ontul.telemetry.dashboard.max.panels`, `.max.queries` | 30, 8 | Panels on one dashboard, queries in one panel |

## Limits

- OTLP over **HTTP with protobuf** only; gRPC and JSON are not accepted. A Collector can convert.
- Exemplars, profiles and exponential-histogram detail beyond the percentiles are not stored.
- While telemetry is waiting in the exchange, its storage cannot be changed; the Storage screen says which flow has to be started first.
