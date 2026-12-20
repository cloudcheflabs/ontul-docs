# Query Guide

Ontul provides an interactive SQL query engine with cross-catalog federation. Clients connect via Arrow Flight SQL (port 47470) and execute standard SQL against any registered catalog.

## Connecting

### JDBC (DBeaver, DataGrip, Custom App)

```
JDBC URL:  jdbc:arrow-flight-sql://localhost:47470
Driver:    org.apache.arrow.driver.jdbc.ArrowFlightJdbcDriver
```

Java JDBC connection:

```java
Properties props = new Properties();
props.put("user", "Token " + jwtToken);
props.put("password", "");
props.put("useEncryption", "false");  // set "true" for TLS via Nginx

Class.forName("org.apache.arrow.driver.jdbc.ArrowFlightJdbcDriver");
Connection conn = DriverManager.getConnection(
    "jdbc:arrow-flight-sql://localhost:47470", props);
```

AccessKey authentication:

```java
props.put("user", "AccessKey " + accessKey + ":" + secretKey);
```

Or the driver's `token` property (an `OTOK…` user token or a login JWT; sent as `Bearer`):

```java
props.put("token", userToken);
```

Credentials are always required: a connection without them, or with a wrong password or token, is refused
with `UNAUTHENTICATED: invalid or missing credentials`. See
[Authentication for BI clients](../features/bi-integration.md#authentication-for-bi-clients) for every form.

### Python SDK

```python
from ontul.session import OntulSession

session = OntulSession(host="localhost", port=47470, token="your-jwt-token")

# Execute and get Pandas DataFrame
df = session.sql_pandas("SELECT * FROM tpch.tiny.customer LIMIT 10")
print(df)
```

### Java SDK

```java
OntulSession session = OntulSession.builder()
    .master("localhost", 47470)
    .token("your-jwt-token")
    .build();

DataFrame result = session.source(Source.sql(
    "SELECT * FROM tpch.tiny.customer ORDER BY c_acctbal DESC LIMIT 10"));
result.show();
```

---

## Catalog System

Ontul uses a 3-level naming convention: `catalog.schema.table`.

### Registering Catalogs

Catalogs are registered via Admin REST API:

```bash
# TPC-H (built-in benchmark data)
curl -X POST http://localhost:8080/admin/catalogs \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"tpch","config":"{\"connector\":\"tpch\",\"scale.factor\":\"0.01\"}"}'

# Iceberg (via Polaris REST catalog + MinIO S3)
curl -X POST http://localhost:8080/admin/catalogs \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"ice","config":"{\"connector\":\"iceberg\",\"catalog.type\":\"rest\",\"catalog.rest.uri\":\"http://localhost:8181/api/catalog\",\"catalog.name\":\"ontul_iceberg\",\"catalog.rest.credential\":\"root:s3cr3t\",\"catalog.rest.scope\":\"PRINCIPAL_ROLE:ALL\",\"header.Polaris-Realm\":\"POLARIS\",\"catalog.warehouse\":\"ontul_iceberg\",\"s3.accessKey\":\"minioadmin\",\"s3.secretKey\":\"minioadmin\",\"s3.endpoint\":\"http://localhost:9000\",\"s3.pathStyle\":\"true\"}"}'
```

### Metadata Commands

```sql
-- List all registered catalogs
SHOW CATALOGS

-- List schemas in a catalog
SHOW SCHEMAS IN ice

-- List tables in a schema
SHOW TABLES IN ice.examples

-- Describe table structure
DESCRIBE ice.examples.products
```

Output:

```
Column        | Type                   | Nullable
--------------+------------------------+---------
product_id    | Int(32, true)          | YES
product_name  | Utf8                   | YES
category      | Utf8                   | YES
price         | FloatingPoint(DOUBLE)  | YES
stock         | Int(32, true)          | YES
```

---

## SQL Reference

### DDL

```sql
-- Create schema
CREATE SCHEMA IF NOT EXISTS ice.analytics

-- Create table
CREATE TABLE ice.examples.products (
    product_id INT,
    product_name VARCHAR,
    category VARCHAR,
    price DOUBLE,
    stock INT
)

-- Create Table As Select
CREATE TABLE ice.examples.category_summary AS
SELECT category, COUNT(*) AS cnt, SUM(price * stock) AS total_value
FROM ice.examples.products GROUP BY category

-- Drop
DROP TABLE ice.examples.products
DROP SCHEMA ice.analytics
DROP TABLE IF EXISTS ice.examples.products   -- a no-op when it does not exist
```

Like Trino, dropping an object that does not exist is an error (`Table 'ice.examples.products' does not exist`)
unless `IF EXISTS`, creating one that exists is an error unless `IF NOT EXISTS` (CTAS is the exception, below), and
a DDL statement that fails is an error with its cause, never a success. See
[Iceberg: missing objects and failures](../iceberg/integration.md#missing-objects-and-failures).

!!! warning "CTAS onto an existing table appends — unlike Trino"
    `CREATE TABLE t AS SELECT ...` (no `IF NOT EXISTS`) of a table that already exists **appends** the SELECT's
    rows to it and answers `CREATE TABLE <rows written>`. Trino refuses that statement (`Table ... already
    exists`). The SDK table sinks (Java `df.sink(Sink.table(...))`, Python `session.sink(table, target)`) rely
    on this append; use `INSERT INTO` when appending is what you mean, and `DROP TABLE` first when you want to
    replace a table. (Materialized-view refresh does not use it: it replaces, see below.)

    `CREATE TABLE IF NOT EXISTS t AS SELECT ...` of an existing table is a **no-op**, like Trino: nothing is read
    or written, and the answer is `CREATE TABLE 0 (table <catalog.schema.table> already exists; nothing written)`
    (update count 0 over Flight SQL / JDBC). It used to append as well, so re-running a script "to make sure the
    table is there" added the rows again each time.

### Materialized views

A materialized view stores a query's result in an Iceberg table of the same name, so reading it costs a table scan
instead of the query. It is refreshed by `REFRESH MATERIALIZED VIEW`, and with `REFRESH EVERY` also on a schedule.

```sql
CREATE MATERIALIZED VIEW ice.sales.revenue_by_region AS
SELECT region, sum(amount) AS revenue FROM ice.sales.orders GROUP BY region;

CREATE MATERIALIZED VIEW IF NOT EXISTS ice.sales.open_orders
REFRESH EVERY 5 MINUTES                 -- SECOND(S) | MINUTE(S) | HOUR(S) | DAY(S), at least 1 second
AS SELECT * FROM ice.sales.orders WHERE status = 'open';

REFRESH MATERIALIZED VIEW ice.sales.revenue_by_region;   -- REFRESH MATERIALIZED VIEW <rows now stored>
SELECT * FROM ice.sales.revenue_by_region;
DROP MATERIALIZED VIEW [IF EXISTS] ice.sales.revenue_by_region;   -- the definition and its table
```

- **A refresh replaces the stored rows.** The query runs again and its result replaces the previous one in a
  single Iceberg `overwrite` snapshot (every file of the previous result removed, the new files added, one commit).
  After a refresh the view holds exactly the query's current result -- an empty result empties it -- and a query
  running while a refresh commits reads the previous result or the new one in full, never a mix, an empty table
  or both. If the refresh fails (the query no longer plans, a write fails), the previous result stays as it was.
  Earlier releases refreshed with a plain CTAS, which appends: every refresh added the whole result again.
- **Always a full refresh.** There is no incremental refresh; each refresh recomputes the whole query.
- **Iceberg only.** The view's storage must be an Iceberg catalog: only Iceberg can swap a table's contents in one
  commit. Other catalogs are refused (`A materialized view is stored in an Iceberg table; catalog '<c>' is not an
  Iceberg catalog`) rather than refreshed by delete-then-insert, during which readers would see an empty table.
- **Between refreshes the view is a snapshot.** Changes to the base tables show up at the next refresh.
- **Scheduled refresh** (`REFRESH EVERY`) runs on the leader master only; definitions are replicated to every
  master, so a view created through any master is refreshed, and a leader change needs nothing (the new leader
  refreshes the view once right away). The interval counts from one refresh's start to the next; a refresh that
  takes longer than the interval is followed by the next one as soon as it ends, never by two at once. A failed
  scheduled refresh is logged and tried again one interval later. A view dropped through any master stops being
  refreshed. (`-Dontul.mv.refresh.tick.ms`, default `1000`, is how
  often the leader checks which views are due.)
- **Whose rights.** The query runs with the rights of the view's owner (the user who created it), for a `REFRESH`
  by anyone and for the scheduled refresh: row filters and column masks of the owner apply, and a refresh fails
  once the owner can no longer read a base table. `CREATE MATERIALIZED VIEW` needs `data:CreateView` on the view
  (and the owner `data:Select` on what it reads), `REFRESH MATERIALIZED VIEW` needs `data:Insert` on the view,
  `DROP MATERIALIZED VIEW` needs `data:DropView`.
- **The columns are fixed at CREATE.** When the query later yields other columns (a `SELECT *` over a base table
  that gained a column), the refresh fails with the two column lists; drop and create the view again.
  `CREATE OR REPLACE MATERIALIZED VIEW` is not supported.
- Answers like Trino: `Materialized view '<v>' already exists` (`IF NOT EXISTS`: `CREATE MATERIALIZED VIEW 0
  (materialized view <v> already exists; nothing written)`), `Table '<t>' already exists` when a table holds the
  name, `Materialized view '<v>' does not exist` for `REFRESH` / `DROP` of a missing one (`DROP ... IF EXISTS`:
  no-op), and `DROP TABLE` of a view is refused: `'<v>' is a materialized view; use DROP MATERIALIZED VIEW <v>`.

The cluster's table maintenance treats the storage table like any other Iceberg table (its compaction commits show
as `replace` snapshots between the refreshes' `overwrite` snapshots in `"<view>$snapshots"`).

### DML

```sql
-- Insert values
INSERT INTO ice.examples.products VALUES
    (1, 'Laptop', 'Electronics', 1299.99, 50),
    (2, 'Mouse',  'Electronics',   29.99, 200),
    (3, 'Desk',   'Furniture',    399.99, 30)

-- Insert from query
INSERT INTO ice.examples.orders
SELECT o_orderkey, o_custkey, o_totalprice FROM tpch.tiny.orders LIMIT 200

-- Merge (upsert)
MERGE INTO ice.examples.nations AS t
USING (SELECT * FROM tpch.tiny.nation WHERE n_regionkey = 0) AS s
ON t.n_nationkey = s.n_nationkey
WHEN MATCHED THEN UPDATE SET n_comment = 'updated'
WHEN NOT MATCHED THEN INSERT (n_nationkey, n_name, n_regionkey, n_comment)
VALUES (s.n_nationkey, s.n_name, s.n_regionkey, s.n_comment)
```

### Queries

```sql
-- Filter + order + limit
SELECT product_name, price, stock
FROM ice.examples.products
WHERE category = 'Electronics' AND price > 100
ORDER BY price DESC
LIMIT 10

-- Aggregation
SELECT category,
       COUNT(*) AS product_count,
       CAST(AVG(price) AS DECIMAL(10,2)) AS avg_price,
       SUM(stock) AS total_stock
FROM ice.examples.products
GROUP BY category
ORDER BY product_count DESC

-- Join (single equality on the ON clause)
SELECT p.product_name, o.qty
FROM ice.examples.products p
LEFT JOIN ice.examples.orders o ON p.id = o.product_id

-- CTE
WITH high_value AS (
    SELECT * FROM ice.examples.products WHERE price > 100
)
SELECT category, COUNT(*) AS cnt FROM high_value GROUP BY category

-- Conditional expressions
SELECT product_name,
       COALESCE(category, 'uncategorized') AS category,
       CASE WHEN price > 100 THEN 'premium' ELSE 'standard' END AS tier
FROM ice.examples.products
```

### Supported Syntax

This table is the engine's **executable contract**, not a list of SQL the parser accepts. Anything
outside it is rejected before execution with an explicit error — see
[SQL Capability Gate](../features/sql-capability-gate.md).

| Category | Supported |
|----------|-----------|
| Joins | `INNER`, `LEFT`, `RIGHT`, `FULL` — with a **single equality** in `ON` (`a.x = b.y`) |
| Aggregations | `COUNT(*)`, `COUNT(col)`, `SUM`, `AVG`, `MIN`, `MAX` (MIN/MAX also over `VARCHAR`/`DATE`) |
| Grouping | `GROUP BY`, `HAVING`, `SELECT DISTINCT` |
| Predicates | `WHERE`, `AND`/`OR`/`NOT` (any number of operands), `=`, `<>`, `<`, `>`, `<=`, `>=`, `LIKE`, `IN (...)`, `BETWEEN`, `IS [NOT] NULL` |
| Expressions | `CASE WHEN`, `COALESCE`, `NULLIF`, `CAST`, `\|\|` (concat), `UPPER`, `LOWER`, `SUBSTRING`, `REPLACE`, `ABS`, `ROUND`, `CEIL`, `FLOOR`, `+ - * /`, `MOD`, `ST_*` (geospatial), user-defined functions |
| Ordering | `ORDER BY ... [ASC\|DESC]`, `LIMIT` |
| Set Operations | `UNION ALL` |
| Subquery in FROM | `WITH ... AS (...)` (CTE) and derived tables |
| Types | `INT`, `BIGINT`, `DOUBLE`, `DECIMAL`, `VARCHAR`, `BOOLEAN`, `DATE`, `TIMESTAMP`, `ARRAY<...>`, `STRUCT`/`ROW` |

### Not Supported

Rejected at plan time with `... is not supported by the Ontul execution engine`:

| Not supported | Use instead |
|---------------|-------------|
| Window functions (`OVER`) | Pre-aggregate, or compute the ranking client-side |
| Subqueries in `SELECT` / `WHERE` (scalar, `IN (SELECT …)`, `EXISTS`) | A join, or materialise the inner query into a table first |
| `INTERSECT` | An inner join on the shared columns |
| `EXCEPT` / `MINUS` | An anti-join |
| `UNION` (de-duplicating) | `UNION ALL`, wrapped in `SELECT DISTINCT` when needed |
| `COUNT(DISTINCT x)`, `FILTER (WHERE …)`, `WITHIN GROUP`, `GROUPING SETS` / `CUBE` / `ROLLUP` | `GROUP BY x` then count the groups |
| `OFFSET` | `LIMIT` only; page by a `WHERE` range on a sorted key |
| Composite / non-equi `ON` (`a.x = b.x AND a.y = b.y`, `a.x > b.y`) | One equality in `ON`, the rest in `WHERE` |
| `TRIM`, `EXTRACT`, `POWER`/`SQRT`, `CHAR_LENGTH`, `POSITION`, `CURRENT_DATE` … | A [UDF](../features/udf.md) |
| Comparing a column with a `DATE` / `TIMESTAMP` literal | Compare on the epoch value (these types travel as epoch numbers) |
| Unary minus (`-x`) | `(0 - x)` |
| `IN (...)` / `BETWEEN` in the **SELECT list** | Explicit `OR` / `AND` comparisons (both are fine in `WHERE`) |
| String literals containing `'`, `LIKE ... ESCAPE` | — |

`DELETE`, `UPDATE` and `MERGE INTO` predicates are **not** subject to these limits: they run on a
separate row-level evaluator that accepts composite and non-equi conditions.

### CALL — invoking a governed action

Beyond `SELECT`, a catalog can expose **procedures**: ontology ActionTypes, invoked with `CALL`.

```sql
CALL erp.default.post_invoice(order_id => '1001', amount => 250.00);
```

Named arguments only, and `idempotency_key => '…'` is a reserved argument that makes a retry
return the previous outcome instead of applying the write twice. The statement returns one row —
`action | status | detail` — where `status` is `OK`, `REPLAYED` or `PENDING_APPROVAL`.

`SELECT * FROM information_schema.routines` lists everything `CALL` can reach. See
[Ontology → Calling an action from SQL](../features/ontology.md#calling-an-action-from-sql).

### SQL Semantics

Behaviour you can rely on, matching the SQL standard:

| Rule | Detail |
|------|--------|
| **NULL is UNKNOWN, not FALSE** | Any comparison with `NULL` yields UNKNOWN. `WHERE x = 1` and `WHERE NOT (x = 1)` both exclude rows where `x IS NULL`. `AND`/`OR` follow Kleene logic: `UNKNOWN AND FALSE` is FALSE, `UNKNOWN OR TRUE` is TRUE, everything else with an UNKNOWN operand is UNKNOWN |
| **`AND`/`OR` are n-ary** | `a AND b AND c AND d` evaluates every conjunct; the same for `OR` and for the `OR` that an `IN (…)` list expands into |
| **`COUNT(*)` counts rows** | Including rows whose columns are all `NULL`. `COUNT(col)` counts non-`NULL` values of that column |
| **`MIN`/`MAX` are type-preserving** | Numeric columns return their numeric type; `VARCHAR` returns the lexicographic min/max as text; an all-`NULL` input returns `NULL`, never a sentinel |
| **String comparison is case-sensitive** | `name = 'abc'` does not match `'ABC'`. `LIKE` is case-sensitive too |
| **`LIKE` wildcards are `%` and `_` only** | Every other character is literal — `LIKE 'a.c'` matches the three characters `a.c`, and `LIKE 'C++'` matches `C++` |
| **Outer joins keep unmatched rows** | `LEFT`/`RIGHT`/`FULL` emit the unmatched side with `NULL`s. A `NULL` join key never matches — not even another `NULL` — so such rows appear only through an outer join |
| **`\|\|` propagates NULL** | `NULL \|\| 'x'` is `NULL`, not `'x'` |
| **`ROUND` is half away from zero** | `ROUND(2.5)` = `3`, `ROUND(-2.5)` = `-3`, on the worker and in the distributed-aggregate finalize alike |
| **`ORDER BY` NULL placement** | `ASC` puts `NULL`s last, `DESC` puts them first (Calcite's default). Explicit `NULLS FIRST` / `NULLS LAST` is not yet honoured |
| **Distributed results equal single-node results** | `AVG` and `GROUP BY` are computed as partial aggregates on the workers and finalised on the master; `ORDER BY … LIMIT` is merged globally rather than per worker |

### EXPLAIN

```sql
EXPLAIN SELECT product_name, price
FROM ice.examples.products
WHERE category = 'Electronics'
ORDER BY price DESC
```

Returns the physical execution plan showing SCAN, FILTER, PROJECT, and SORT operators.

The plan is authorized like a run of the statement: it is planned first, then every table the plan scans
(qualified by the planner, so unqualified names count too) and every name the statement writes must be
readable by the caller (`data:Select`). Otherwise EXPLAIN answers `Access denied` and returns no plan —
earlier releases returned the plan (columns, filters, files) of any table to any user.

---

## Cross-Catalog Federation

Join data across different catalogs in a single SQL query:

```sql
-- Iceberg + TPC-H federation
SELECT n.n_name AS nation, r.r_name AS region
FROM ice.examples.nations n
JOIN tpch.tiny.region r ON n.n_regionkey = r.r_regionkey
ORDER BY r.r_name, n.n_name
LIMIT 10
```

```sql
-- Iceberg orders + TPC-H customers
SELECT c.c_name, SUM(o.total_amount) AS total_spent
FROM ice.analytics.orders o
JOIN tpch.tiny.customer c ON o.customer_id = c.c_custkey
GROUP BY c.c_name
ORDER BY total_spent DESC
LIMIT 5
```

---

## REST API SQL Execution

SQL can also be executed via REST API without JDBC:

```bash
# Execute SQL directly
curl -X POST http://localhost:8080/v1/api/sql \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"sql": "SELECT * FROM tpch.tiny.nation ORDER BY n_nationkey LIMIT 5"}'

# Via Admin endpoint
curl -X POST http://localhost:8080/admin/query/execute \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"sql": "SHOW CATALOGS"}'
```

---

## Available Connectors

Queries can access data through 6 built-in connectors:

| Connector | Description | Example Catalog Config |
|-----------|-------------|----------------------|
| **Iceberg** | Apache Iceberg tables via REST catalog | `{"connector":"iceberg","catalog.type":"rest",...}` |
| **TPCH** | TPC-H benchmark data (built-in) | `{"connector":"tpch","scale.factor":"0.01"}` |
| **TPCDS** | TPC-DS benchmark data (built-in) | `{"connector":"tpcds","scale.factor":"0.01"}` |
| **NeorunBase** | JDBC read (pg-wire) + REST bulk-insert write | `{"connector":"neorunbase","jdbc.url":"..."}` |
| **JDBC** | PostgreSQL, MySQL, etc. | `{"connector":"jdbc","jdbc.url":"..."}` |
| **File** | CSV, Parquet, JSON, Avro, ORC on S3 | `{"connector":"file","base.path":"s3://..."}` |

---

## Query Configuration

How many statements run at once, how long a query runs, and how much memory and data it may use are set per
[resource group](../features/resource-groups.md). Until a group is edited in the console, these keys of
`conf/ontul.properties` give the limits of the built-in ones:

```properties
# Statements the whole cluster runs at once
ontul.query.max.global.concurrency=100

# Statements one user runs at once
ontul.query.max.per.user.concurrency=10

# The longest a query runs in ms (0 = no limit)
ontul.query.default.timeout.ms=0

# The longest a statement waits for a slot
ontul.query.semaphore.acquire.timeout.seconds=3600
```

---

## Query Optimization

| Optimization | Description |
|-------------|-------------|
| Predicate Pushdown | Filters pushed down to connectors — less data read from sources |
| Plan Caching | SHA-256 based LRU cache avoids re-planning repeated queries |
| Split Pruning | Only relevant data splits assigned to Workers based on predicates |
| Distributed Execution | Workers execute independently, shuffle directly peer-to-peer |

---

## Complete Example

### Setup

```bash
cd ontul-1.1.0

# Start MinIO + Polaris + Kafka
docker compose -f examples/docker-compose-iceberg.yml up -d

# Start Ontul cluster + register catalogs
examples/bin/setup-iceberg.sh
```

### Run

```bash
examples/bin/run-iceberg-query.sh
```

### Java JDBC Code

```java
Connection conn = DriverManager.getConnection(JDBC_URL, props);

// 1. Show catalogs
query(conn, "SHOW CATALOGS");

// 2. Create table
exec(conn, "CREATE TABLE ice.examples.products (" +
    "product_id INT, product_name VARCHAR, category VARCHAR, " +
    "price DOUBLE, stock INT)");

// 3. Insert data
exec(conn, "INSERT INTO ice.examples.products VALUES " +
    "(1, 'Laptop', 'Electronics', 1299.99, 50), " +
    "(2, 'Mouse',  'Electronics',   29.99, 200), " +
    "(3, 'Desk',   'Furniture',    399.99, 30)");

// 4. Query
query(conn, "SELECT * FROM ice.examples.products ORDER BY product_id");

// 5. Aggregation
query(conn, "SELECT category, COUNT(*) AS cnt, " +
    "CAST(AVG(price) AS DECIMAL(10,2)) AS avg_price " +
    "FROM ice.examples.products GROUP BY category");

// 6. Top-N per the whole table (window functions are not executable — see "Not Supported")
query(conn, "SELECT product_name, category, price " +
    "FROM ice.examples.products ORDER BY price DESC LIMIT 10");

// 7. Cross-catalog federation
query(conn, "SELECT n.n_name, r.r_name " +
    "FROM ice.examples.nations n " +
    "JOIN tpch.tiny.region r ON n.n_regionkey = r.r_regionkey " +
    "ORDER BY r.r_name LIMIT 10");

// 8. CTAS
exec(conn, "CREATE TABLE ice.examples.category_summary AS " +
    "SELECT category, COUNT(*) AS cnt FROM ice.examples.products GROUP BY category");

// 9. EXPLAIN
query(conn, "EXPLAIN SELECT * FROM ice.examples.products WHERE category = 'Electronics'");
```

### Python Code

```python
from ontul.session import OntulSession

session = OntulSession()

# DDL
session.execute("CREATE TABLE ice.examples.products_py (product_id INT, product_name VARCHAR, category VARCHAR, price DOUBLE, stock INT)")

# DML
session.execute("INSERT INTO ice.examples.products_py VALUES (1, 'Laptop', 'Electronics', 1299.99, 50)")

# Query → Pandas
df = session.sql_pandas("SELECT * FROM ice.examples.products_py ORDER BY product_id")
print(df)

# Aggregation
df = session.sql_pandas("SELECT category, COUNT(*) AS cnt FROM ice.examples.products_py GROUP BY category")
print(df)

# Cross-catalog
df = session.sql_pandas(
    "SELECT n.n_name, r.r_name FROM tpch.tiny.nation n "
    "JOIN tpch.tiny.region r ON n.n_regionkey = r.r_regionkey LIMIT 10")
print(df)
```

### Admin UI

SQL queries can also be executed from the built-in Admin UI SQL Runner at `http://localhost:8080/admin/`.

---

## Cleanup

```bash
bin/stop-example-servers.sh
docker compose -f examples/docker-compose-iceberg.yml down -v
```
