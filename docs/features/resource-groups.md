# Resource Groups

A resource group decides how much of the cluster its users may use: how many statements run at once, how long a
query runs, how much memory and data it may take, and on which workers it runs. With them, a wide group of users can
be given SQL without one heavy query or one busy user slowing down everybody else.

Every statement runs in exactly one group. A statement over the group's limit is not refused at once: it **waits** for
a slot, and starts by itself when one is free.

## Which group a statement runs in

1. The groups you made, by the user's name or IAM groups (groups from SSO included). If several match, the one with the
   smallest **priority** number.
2. `admin`, for administrators.
3. `default`, for everybody else.

`system` holds internal statements: table maintenance, data quality runs, materialized view refreshes. These three are
built in. They can be edited and reset, not deleted.

## Limits

| Field | Meaning | `0` |
|---|---|---|
| Running at once | Statements of the group running at the same time, over all masters | no limit |
| Running at once per user | The same for one user of the group | no limit |
| Waiting at once | Statements that may wait; the next one is refused | nothing waits |
| Longest wait | Then the statement is refused | no limit |
| Weight | Share of free slots when several groups wait for them | — |
| Longest run | Then the query is stopped on the workers. Waiting does not count | no limit |
| Memory per worker | What one query may hold on one worker | up to the worker's query memory |
| Share of query memory | What all queries of the group may hold together on a worker, in percent | no limit |
| Data read | Size of the data files one query may read. Checked before it runs, after partition and statistics pruning. Counts Iceberg data files only | no limit |
| Worker group | Run only on these workers | — |

A refused or stopped query says which limit it met, for example:

```
Resource group 'analysts' is full: 5 running (at most 5), 20 waiting (at most 20)
Waited 60 s for a free slot in resource group 'analysts' (position 3 in its queue, at most 5 run at once); try again later
This query would read 812.4 GB of data files (800.1 GB of them from lake.sales.orders); resource group 'analysts' allows 100.0 GB per query. Add a condition on a partition column, or ask for a higher limit
```

### What takes a slot

`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `CREATE TABLE AS`, `OPTIMIZE` and the other statements that read or
write data. The queries a statement runs inside belong to it: one statement, one slot. `SHOW`, `DESCRIBE`, `EXPLAIN`,
`SET`, other DDL, and answers from the result cache take none. Streaming jobs and flows are not counted.

`ontul.query.max.global.concurrency` limits the whole cluster on top of the groups. Administrators and internal
statements do not count against it, so users who fill the cluster cannot lock an administrator out.

## Memory

A worker gives its queries a part of its heap (`ontul.worker.query.memory.heap.percent`, 60 %). When that is full, the
query holding the most is stopped with the reason, and the others and the worker go on. A sort that grows past
`ontul.query.max.memory.bytes` writes sorted runs to the exchange manager's spill area and merges them. Joins,
aggregations and window functions stay in memory, so they end with the reason when they reach a limit.

## Worker groups

Give workers a name in their `ontul.properties` and restart them:

```properties
ontul.worker.group=etl
```

A resource group that names `etl` runs its queries on those workers only. If none of them is ready, its queries are
refused; they are not moved to other workers. `default` is always **every** worker, the ones with a name of their own
included. To keep workers for one group alone, give the other resource groups a worker group as well.

The driver of a batch job runs on any worker. The SQL it sends follows the resource group of the job's user.

## The console

**Resource Groups** lists the groups with what runs and waits now, and the statements themselves with their user and
the master they came in on. An administrator edits groups and can stop any statement. Other users see the group they run
in and their own statements, and can stop those.

The **SQL Query** page shows the group you run in, and while a statement waits, its position. The history keeps how long
it waited. **Topology** shows each worker's group, the queries it runs, and the memory they hold.

## Several masters

The leader counts for all masters, so a limit of 5 means 5 in the cluster, whichever master a statement arrives at.
While no leader is elected, each master admits its share of every limit (the limit divided by the number of masters). A
new leader first hears what is running, then goes on.

## REST API

| Request | |
|---|---|
| `GET /admin/resource-groups?offset=&limit=&q=` | The groups, with `running`, `queued` and their workers |
| `PUT /admin/resource-groups/{name}` | Create or change one (administrators). `?create=true` refuses an existing name with `409` |
| `DELETE /admin/resource-groups/{name}` | Delete one; a built-in one goes back to its defaults (administrators) |
| `GET /admin/resource-groups/statements?group=&offset=&limit=` | What runs and waits |
| `GET /admin/resource-groups/statements/{queryId}` | One statement: `running`, `waiting` with its `position`, or `none` |
| `GET /admin/resource-groups/of/{user}` | The group a user runs in |
| `POST /admin/query/cancel` with `{"queryId": "…"}` | Stop a statement |

```bash
curl -X PUT http://<master>:8080/admin/resource-groups/analysts \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{
    "iamGroups": ["analyst"], "priority": 10,
    "maxRunning": 5, "maxRunningPerUser": 2, "maxQueued": 20, "maxQueueSeconds": 60,
    "maxRunSeconds": 600, "maxQueryMemoryMb": 2048, "maxScanGb": 100, "workerGroup": "default"
  }'
```

Fields that are left out are `0`, except `weight` (1) and `workerGroup` (`default`).

## Metrics

`/metrics` on each master has `ontul_resource_group_running`, `_waiting`, `_started_total`, `_refused_total`,
`_timed_out_total` and `_wait_ms_sum`, each with the label `group`.

## Upgrading

Earlier builds had the `ontul.query.*` limits in `ontul.properties` but did not apply them. They apply now. Check
`ontul.query.default.timeout.ms` first: its default is now `0` (no limit), but a properties file taken over from an earlier build
may still say `300000`, and queries that run longer than 5 minutes would then be stopped.
