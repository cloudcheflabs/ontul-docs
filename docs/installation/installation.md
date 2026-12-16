# Installation

## Download

```bash
curl -L -O https://github.com/cloudcheflabs/ontul-pack/releases/download/ontul-archive/ontul-1.1.0.tar.gz
tar xzf ontul-1.1.0.tar.gz
cd ontul-1.1.0
```

### Prerequisites

- **Java 17+**
- **ZooKeeper** (embedded ZooKeeper included for standalone mode)

!!! note "Bundled libraries"
    Ontul uses Hadoop only as a client library (configuration, the S3A file system, Parquet/ORC readers and writers) and Kafka Connect only through Debezium's embedded CDC engine. Neither project's own web server runs, so their end-of-life web stacks are not shipped: the distribution and the SDK bundle contain no Jetty 9.4, no Jersey 1.x and no YARN client jars. JCraft JSch 0.1.55 (unmaintained upstream; used only by Hadoop's SFTP file system and SSH fencing) is left out too. Oracle JDBC ships once, as `ojdbc11` 23.x: the `ojdbc8` 21.x that the Debezium Oracle connector depends on (Oracle 21c, out of support) is not bundled, since `ojdbc11` provides the same `oracle.jdbc` classes that Oracle CDC uses.

### Quick Start

```bash
# 1. Set master key for KMS encryption (minimum 32 characters)
export ONTUL_MASTER_KEY="your-master-key-at-least-32-chars!"

# 2. Start ZooKeeper (embedded, for standalone mode)
bin/start-zk.sh

# 3. Start Master
bin/start-master.sh

# 4. Start Worker
bin/start-worker.sh
```

### Verify

Open the Admin UI at `http://localhost:8080/admin/`.

1. Login with default credentials: `admin` / `admin`
2. Change the default password on first login
3. Register catalogs through the Admin UI (Catalogs page)
4. Run SQL queries through the built-in SQL Runner

### Ports

| Service | Port | Description |
|---------|------|-------------|
| Admin UI / REST API | 8080 | Web console, REST API, query execution |
| Arrow Flight SQL | 47470 | JDBC connections (DBeaver, DataGrip, SDK) |
| Master Internal RPC | 19999 | Master-to-Worker communication |
| Worker Internal RPC | 19998 | Worker-to-Master communication |
| Worker Flight | 20998 | Worker data exchange (internal port + 1000) |
| ZooKeeper | 2181 | Cluster coordination (embedded) |

### Connect via JDBC

Use any JDBC client (DBeaver, DataGrip, or custom application):

```
URL:      jdbc:arrow-flight-sql://localhost:47470
Username: admin
Password: (your changed password)
```

### Configuration

The main configuration file is `conf/ontul.properties`. Key settings:

```properties
# Master
ontul.master.admin.port=8080
ontul.master.flight.sql.port=47470
ontul.master.internal.port=19999

# Worker
ontul.worker.internal.port=19998
ontul.worker.flight.port.offset=1000

# ZooKeeper
ontul.zk.serverList=localhost:2181

# KMS (encryption key from environment variable)
ontul.kms.master.key.env=ONTUL_MASTER_KEY

# Data directory
ontul.base.data.dir=data

# Exchange Manager (fault-tolerance)
ontul.exchange.base.dir=${ontul.base.data.dir}/exchange

# Streaming
ontul.streaming.checkpoint.interval.ms=10000
ontul.streaming.max.retries=3

# Logging
ontul.log.path=${user.dir}/logs
```

### Multi-Node Cluster

For production deployments with multiple Masters and Workers:

```bash
# On each node, set the master key
export ONTUL_MASTER_KEY="shared-master-key-across-all-nodes!"

# Master 1
bin/start-master.sh \
  -Dontul.zk.serverList=zk1:2181,zk2:2181,zk3:2181 \
  -Dontul.master.host=master-1 \
  -Dontul.master.admin.port=8080 \
  -Dontul.master.flight.sql.port=47470

# Master 2 (HA follower)
bin/start-master.sh \
  -Dontul.zk.serverList=zk1:2181,zk2:2181,zk3:2181 \
  -Dontul.master.host=master-2 \
  -Dontul.master.admin.port=8080 \
  -Dontul.master.flight.sql.port=47470

# Worker 1
bin/start-worker.sh \
  -Dontul.zk.serverList=zk1:2181,zk2:2181,zk3:2181 \
  -Dontul.worker.internal.port=29999

# Worker 2
bin/start-worker.sh \
  -Dontul.zk.serverList=zk1:2181,zk2:2181,zk3:2181 \
  -Dontul.worker.internal.port=29998
```

### Object Storage over HTTPS with a Private CA

When the S3 endpoint (an `s3.endpoint` of a connection or catalog) is HTTPS with a certificate signed by your own CA, every Master and Worker must trust that CA, in two places:

- **The JVM** (Iceberg, Hadoop S3A for files and `WRITE_S3`, `read_s3()`, connection tests): a trust store holding the JDK's CAs plus yours, given in `JAVA_OPTS` before the start scripts run. A store set this way replaces the JDK default, so start from the JDK's `cacerts`:

```bash
cp "$JAVA_HOME/lib/security/cacerts" /etc/ontul/truststore.jks
keytool -importcert -noprompt -alias my-ca -file my-ca.pem -keystore /etc/ontul/truststore.jks -storepass changeit
export JAVA_OPTS="$JAVA_OPTS -Djavax.net.ssl.trustStore=/etc/ontul/truststore.jks -Djavax.net.ssl.trustStorePassword=changeit"
```

- **The operating system** (Lance, whose storage client is native and does not read the JVM trust store): add the CA to the OS store (`update-ca-certificates` / `update-ca-trust`), or set `SSL_CERT_FILE` to a PEM bundle of the system CAs plus yours before starting the node.

Without the first, Iceberg and file reads fail with a certificate path error. Without the second, Lance tables fail with `Generic S3 error: Error performing list request`.

### Stopping

```bash
bin/stop-worker.sh
bin/stop-master.sh
bin/stop-zk.sh
```

With no argument, `bin/stop-master.sh` stops the Master running from this installation. The start script names the PID file after the instance's port (`bin/master-<port>.pid`, the admin port), and the stop script looks there. When several Masters run from the same installation it does not guess: it lists their ports and exits 1, and you pass the port of the one to stop, e.g. `bin/stop-master.sh 8080`. It reports "not running" only when no Master from this installation is running.
`bin/stop-worker.sh` works the same way with the Worker's internal port.

### Upgrading to 1.1.0

Stop every Master and Worker, replace the installation on all nodes, then start the cluster again.
A rolling replacement is not supported for 1.0.0 → 1.1.0:

- The internal master/worker port now **refuses requests that are not encrypted** with the cluster key
  (`ontul.kms.encrypt.internal.protocol=true`, the default). A 1.0.0 node sends some requests unencrypted,
  so a mixed cluster refuses them.
- The single sign-on core checks OIDC `nonce` and SAML `InResponseTo`; with masters of different releases a
  login can fail.

Behaviour that changes with 1.1.0 — check before upgrading:

- A single sign-on user whose name is also a local account is **refused** (see
  [Single Sign-On](../features/sso.md#a-directory-name-that-is-also-a-local-account)).
- Changing a password ends the other console sessions of that user; JDBC / Flight SQL connections opened
  with the old password or a deleted access key end at their next call (see
  [IAM](../features/iam.md#sessions-password-changes-and-revocation-110)).
- New Iceberg tables default to format version 3 (`ontul.iceberg.default.format.version`).
- The query history is in memory only; `ontul.query.history.retention.days` and
  `ontul.query.history.max.entries` were removed (the audit log is the durable record).
- New keys in `conf/ontul.properties`: `ontul.iceberg.s3.credentials`, `ontul.iceberg.fileio.http.client.type`,
  `ontul.internal.nio.max.frame.bytes`, `ontul.cdc.stop.timeout.ms` (see [Configuration](../reference/configuration.md)).

### Nginx Reverse Proxy

In production, place Nginx in front of the Ontul Masters to provide TLS termination, load balancing, and a single entry point for clients.

Ontul exposes two protocols that require separate Nginx configurations:

- **Admin UI + REST API** (HTTP/1.1) — Web console, catalog management, job submission
- **Arrow Flight SQL** (gRPC over HTTP/2) — JDBC connections from DBeaver, DataGrip, SDK applications

Nginx distributes requests across multiple Masters for high availability. A control-plane write that lands on a follower is forwarded to the leader internally, so nginx itself stays leader-unaware. The one requirement is that the **Flight SQL upstream must be sticky** — a single Flight query is two RPCs (`GetFlightInfo` → `DoGet`) whose result handle lives in the planning Master's local cache, so a plain round-robin would send the second RPC to a Master that never minted the handle. See **[High Availability → Load balancing](../features/high-availability.md#load-balancing-nginx)** for the full rationale, health-check tuning, and the keepalived/VIP note.

```nginx
# ── Upstream: multiple Masters for HA ──
# Consistent hashing pins each client to one Master (required for Flight SQL, and
# keeps multi-step admin flows sticky). OSS nginx does passive health checks only —
# tune max_fails / fail_timeout so a dead Master is evicted quickly.
upstream ontul_admin {
    hash $remote_addr consistent;
    server master-1:8080 max_fails=2 fail_timeout=5s;
    server master-2:8080 max_fails=2 fail_timeout=5s;
    # No `keepalive` here: the admin server closes the connection after every
    # response (and says so with `Connection: close`), so there is nothing to reuse.
}

upstream ontul_flight_sql {
    hash $remote_addr consistent;   # REQUIRED — the Flight ticket handle is Master-local
    server master-1:47470 max_fails=2 fail_timeout=5s;
    server master-2:47470 max_fails=2 fail_timeout=5s;
    keepalive 16;
}

# ── Admin UI + REST API (HTTP/1.1) ──
server {
    listen 443 ssl;
    server_name ontul.example.com;

    ssl_certificate     /etc/nginx/ssl/ontul.crt;
    ssl_certificate_key /etc/nginx/ssl/ontul.key;

    # No body size limit (large INSERT, bulk-insert, file uploads)
    client_max_body_size 0;

    location / {
        proxy_pass http://ontul_admin;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# ── Arrow Flight SQL (gRPC over HTTP/2) ──
server {
    listen 443 ssl http2;
    server_name flight.ontul.example.com;

    ssl_certificate     /etc/nginx/ssl/ontul.crt;
    ssl_certificate_key /etc/nginx/ssl/ontul.key;

    # No body size limit (large query results, streaming data)
    client_max_body_size 0;

    location / {
        grpc_pass grpc://ontul_flight_sql;
        grpc_set_header Host $host;
    }
}
```

#### JDBC Connection via Nginx

When connecting through Nginx with TLS, set `useEncryption=true`:

```
URL:      jdbc:arrow-flight-sql://flight.ontul.example.com:443
Username: admin
Password: (your password)
Properties: useEncryption=true
```

### Next Steps

- [Getting Started](../intro/intro.md) — Run your first query and example
- [Admin UI](../features/admin-ui.md) — Explore the web console
- [Ontul SDK](../reference/sdk-java.md) — Java and Python SDK guide
