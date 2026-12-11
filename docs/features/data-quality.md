# Data Quality

*Available from Ontul 1.1.0.*

Ontul checks the data in a table against rules you define, keeps the history of every check, and can
refuse to publish a batch that breaks a blocking rule. It needs nothing besides Ontul: an orchestrator
(kiok, Airflow, a shell script) only *triggers* a check over REST or SQL.

| | |
|---|---|
| **Rules belong to a table** | A rule is attached to a table (and usually a column), not to the job that writes it. The same rules judge the table whether Ontul, Trino, Spark or Flink wrote the data. |
| **One service, three doors** | The Admin UI, the REST API and SQL `CALL dq.*` call the same service: the same permission check, the same audit entries, the same results. |
| **Blocking or warning** | A rule is `fail` (blocking: it stops a publish) or `warn` (reported only). |
| **Asynchronous** | A run returns an id at once; you poll its status. SQL can wait with `wait => 'true'`. |
| **Fail closed** | A rule that cannot be evaluated is an `ERROR`, and an error blocks a publish like a failure. |

Data Quality works on Iceberg tables. The publish gate needs an Iceberg branch (see
[Write-Audit-Publish](iceberg-wap.md)).

## Rules

| Type | What it checks | Arguments |
|---|---|---|
| `sql` | A boolean condition over the table's own columns, e.g. `amount >= 0 AND status IN ('OPEN','PAID')` | `expression` |
| `not_null` | The column has a value | `column` |
| `unique` | No key appears more than once (one column or several, comma-separated) | `column` |
| `range` | The value is within bounds | `column`, `min` and/or `max` |
| `accepted_values` | The value is one of a list | `column`, `values` (comma-separated) |
| `freshness` | The newest value of a timestamp column is recent enough | `column`, `max_age` (`30m`, `24h`, `7d`) |
| `row_count` | The table has a number of rows within bounds | `min` and/or `max` |

A row breaks a row rule (`sql`, `not_null`, `range`, `accepted_values`) only when the condition is
**false**. A condition that is unknown because a value is `NULL` passes, exactly as a SQL `CHECK`
constraint does — add a `not_null` rule when a missing value should count. A `unique` rule ignores keys
with a missing part.

An `sql` expression is a condition, not a query: subqueries, other tables, statements, `;` and comments
are refused. A rule is validated against the table when it is saved; a rule that cannot be evaluated is
refused with the reason and is not stored.

## A check

A check pins the table to one snapshot and evaluates every enabled rule on it. Its status is

- `PASSED` — every rule passed;
- `WARNED` — only `warn` rules failed;
- `FAILED` — a `fail` rule failed;
- `ERROR` — a rule (or the run) could not be evaluated.

A run is **finished when `finishedAt` is set** (it is `0` until then). `status` is decided as soon as the
rules are judged, but copying rows to the quarantine table and sending notifications happen after that:
a client that polls `GET /runs/{id}` should wait for `finishedAt`, not only for a final `status`.

Each result records the rows examined, the number of violations and a message such as
`1 of 5 rows break amount >= 0`. A run also records which snapshot it judged and who wrote that snapshot
(operation, engine, record counts from the snapshot summary), and — where lineage knows them — the
downstream tables that read from this one.

A few violating rows are kept with a failed row rule. They are shown only to users who may manage the
table's rules.

## The publish gate (Write-Audit-Publish)

Write a batch to a branch, then ask Ontul to publish it:

```sql
SET ontul.iceberg.wap.branch.orders = 'audit';
INSERT INTO ice.sales.orders SELECT * FROM staging.orders_batch;

CALL dq.publish_if_passed(table => 'ice.sales.orders', branch => 'audit');
```

`publish_if_passed` checks the branch at its current snapshot and

- **no blocking rule fails** → fast-forwards `main` to that snapshot (warnings do not block);
- **a blocking rule fails or errors** → leaves `main` untouched, copies the rows that break a blocking row
  rule to the quarantine table, and notifies.

If the branch moves while it is being checked, nothing is published and the answer says to run the gate
again. Publishing a branch that `main` already points at answers `main is already at snapshot …`.

The quarantine table is `<table>_dq_quarantine` unless you name another one. It has the table's columns
plus `dq_run_id` and `dq_rule`, so one row appears once per rule it breaks.

## SQL

Arguments are named (`name => value`); every value is text.

```sql
CALL dq.add_rule(table => 'ice.sales.orders', rule_name => 'amount_ok', expression => 'amount >= 0');
CALL dq.add_rule(table => 'ice.sales.orders', rule_name => 'status_ok', type => 'accepted_values',
                 column => 'status', values => 'OPEN,PAID', severity => 'warn');
CALL dq.drop_rule(table => 'ice.sales.orders', rule_name => 'status_ok');

CALL dq.run(table => 'ice.sales.orders');                       -- returns a run id at once
CALL dq.run(table => 'ice.sales.orders', wait => 'true');       -- returns the finished run
CALL dq.run(table => 'ice.sales.orders', branch => 'audit', wait => 'true');
CALL dq.run_status(run_id => '…');

CALL dq.publish_if_passed(table => 'ice.sales.orders', branch => 'audit');
CALL dq.profile(table => 'ice.sales.orders');
```

`add_rule` also takes `min`, `max`, `max_age`, `description` and `enabled`. `run` takes
`quarantine => 'true'` to copy violating rows even when nothing is being published.

Three read-only tables expose the store to SQL. A user sees only the tables they may read.

```sql
SELECT rule_name, rule_type, severity FROM dq.rules WHERE table_name = 'ice.sales.orders';
SELECT run_id, status, rules, rules_passed, published FROM dq.runs WHERE table_name = 'ice.sales.orders';
SELECT rule_name, status, total_rows, violations, message FROM dq.results WHERE run_id = '…';
```

## REST

All under `/admin/dq`, with the usual `Authorization` header.

| Method and path | |
|---|---|
| `GET /overview` | Every table with rules: rule counts, latest status, pass rate, triggers |
| `GET /status` | Latest verdict on `main` per table (what the lineage graph shows) |
| `GET /rules?table=` · `PUT /rules` · `DELETE /rules?table=&name=` | Rules of a table, with the caller's permissions on it |
| `GET /config?table=` · `PUT /config` | Schedule, snapshot trigger, quarantine table, Flow enforcement |
| `POST /run` `{table, branch?, quarantine?}` | Start a check; answers `202` with the run |
| `POST /publish` `{table, branch}` | The publish gate; answers the finished run |
| `POST /profile` `{table, branch?}` | Column profile |
| `GET /runs?table=&limit=` · `GET /runs/{id}` | Run history; one run with its results |
| `GET /notifications` · `PUT /notifications` · `DELETE /notifications?id=` | Webhook targets (administrators) |

Snapshot ids are sent as text: they are 64-bit numbers a browser would round.

`GET /runs` and `GET /overview` answer one page when `offset` is given: `?offset=0&limit=20` (limit 1–500,
default 20) returns `{"runs"|"tables": […], "total", "offset", "limit"}`, newest run first, where `total`
counts only what the caller may read; `runs` also takes `onMain=true` (finished runs on main only) and
`overview` takes `q` (case-insensitive part of the table name). Out-of-range or non-numeric values are
refused with `400`. Without `offset` both answer as before (`runs`: the newest `limit` runs, default 50).
The Admin UI pages both lists; the pass rate shown for a table is always that of its last 20 runs on main.

## Triggers

Besides a manual run and the publish gate, a table can be checked

- **on a schedule** — a 5-field cron expression. A saved schedule first runs at its next fire time, not
  when it is saved;
- **on every new snapshot** — Ontul notices a new snapshot on `main` within about a minute and checks
  it, whichever engine wrote it. Snapshots written by table maintenance (`replace`) are skipped.

Both run on the leader master and survive a failover.

## Notifications

An administrator registers webhook targets with a table pattern (`ice.sales.*`) and a level (failures
only, or failures and warnings). When a check fails, Ontul POSTs a JSON document:

```json
{
  "event": "dq.check.failed",
  "table": "ice.sales.orders", "branch": "audit", "snapshotId": "7125537527394927838",
  "runId": "…", "status": "FAILED", "trigger": "publish", "triggeredBy": "etl",
  "published": false, "quarantineTable": "ice.sales.orders_dq_quarantine",
  "failedRules": [{"rule": "amount_ok", "type": "sql", "severity": "fail", "status": "FAILED",
                   "violations": 1, "message": "1 of 5 rows break amount >= 0"}],
  "writtenBy": {"operation": "append", "added-records": "2"},
  "downstream": ["ice.sales.orders_daily"],
  "at": "2026-12-09T12:13:16Z"
}
```

A webhook URL usually carries a secret. It is stored, but every API answer shows it as
`scheme://host/***`, and it is never written to the audit log.

## Row rules on a Flow

A Flow that writes to a table applies that table's blocking row rules to every record before it is
written: a record that breaks one is not written, is counted on the flow (`rejectsByReason.dq_rule`) and,
when the flow has an error sink, is kept there with the rule that refused it. Warning rules and
table-level rules (`unique`, `row_count`, `freshness`) are not applied on the stream; they are judged by a
check.

Enforcement is on by default and can be switched off per table (*Enforce blocking row rules on Flows*);
the rows are then caught by a check instead. A Flow whose table has a rule the stream cannot evaluate
does not start, and says which rule.

## Profiling

`CALL dq.profile` (or *Profile* in the Admin UI) answers, per column: rows, nulls, null ratio, distinct
values, minimum and maximum. Use it to choose bounds and accepted values before writing rules.

## Admin UI

**Analytics → Data Quality** lists every table with rules and its latest verdict and pass rate. Opening a
table shows its rules, *Run Check*, *Publish If Passed* (with a branch), *Profile*, the triggers, the run
history with a trend, and — for administrators — the notification targets. *Details* on a run shows each
rule's result, the violating rows, the writer of the snapshot, the downstream tables and the
notifications sent.

The latest verdict also appears

- on the **Data Lineage** graph: a table whose latest check failed is marked, and the tables downstream
  of it are marked *Fed by a failed table*;
- next to a **semantic view**: *Source quality …* is the worst latest verdict among the tables the view
  reads. It is shown next to `CERTIFIED`; it does not change or block the certification.

## Permissions

| Action | Allows | Resource |
|---|---|---|
| `dq:ManageRule` | Add, change and delete rules; change triggers; see violating rows | `data:table:<catalog>.<schema>.<table>` |
| `dq:RunCheck` | Run a check and profile (also needs `data:Select`) | same |
| `dq:Publish` | The publish gate (also needs `data:Select`) | same |

Reading rules and runs needs `data:Select` on the table. Notification targets are for administrators.
Every change, run, publish request and denied attempt is written to the audit log (`dq:rule:add`,
`dq:run`, `dq:publish:requested`, `dq:denied`, …).

## Limits

- Iceberg tables only.
- Notifications are webhooks; mail is not sent.
- A failed `unique` rule reports the duplicated keys but does not copy rows to the quarantine table.
- Windowed Flows do not apply row rules; their output is judged by a check.
- A semantic view's quality is displayed, not enforced.
