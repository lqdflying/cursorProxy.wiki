# Deployment

## Prerequisites

Before deploying, make sure you have:

- A **[Vercel](https://vercel.com)** account (free tier is fine) — for Option A
- An **[Upstash](https://upstash.com)** account for Redis KV storage (free tier is fine) — required for Vercel, optional for Docker (local Redis is faster)
- A **[Tencent Cloud EdgeOne](https://edgeone.ai)** account — for Option C (EdgeOne Pages + built-in KV)
- A **proxy API key** you generate yourself (`CURSORPROXY_API_KEY`) — Cursor sends this on every request; it is not an upstream provider key. Generate a random secret (see below) and set the same value in Vercel / `.env` and in Cursor's API key field.
- **Upstream API keys** stored only on the server (`DEEPSEEK_API_KEY`, `KIMI_API_KEY`, `MINIMAX_API_KEY`):
  - **DeepSeek**: [platform.deepseek.com](https://platform.deepseek.com) → API Keys
  - **Kimi**: [platform.moonshot.ai](https://platform.moonshot.ai) → [API Keys](https://platform.moonshot.ai/console/api-keys) (set `UPSTREAM_KIMI=https://api.moonshot.cn` if your account uses the China API endpoint)
  - **MiniMax**: [platform.minimax.io](https://platform.minimax.io) → API Keys
  - **Azure Foundry**: [ai.azure.com](https://ai.azure.com) → Deploy models → Get API key. Set `AZURE_FOUNDRY_API_KEY` and `AZURE_FOUNDRY_RESOURCE` (your resource name, e.g. `quand-mos8to0k-eastus2`) in your deployment env vars.
- **Vision API** (required if you want to paste screenshots/images in Cursor chat):
  - **MiniMax VL-01** (default): reuses `MINIMAX_API_KEY` — no extra key needed
  - **OpenAI Vision**: requires a separate `VISION_API_KEY` (set `VISION_API_PROVIDER=openai`)

> [!TIP]
> The fastest way to get image support is to use **MiniMax VL-01** — it uses the same `MINIMAX_API_KEY` you already have. No extra signup or billing setup required.

---

## Step 1: Set Up Redis

The proxy uses Redis to cache provider-specific reasoning between conversation turns.

### Option A (Vercel) — Upstash (required)

1. Go to **[upstash.com](https://upstash.com)** and sign up for a free account.
2. In the Upstash Console, click **Create Database**.
3. Choose a name (e.g. `cursor-proxy`), select a region close to your Vercel deployment, and click **Create**.
4. On the database detail page, scroll to **REST API** and copy:
   - **REST URL** → this is your `KV_URL`
   - **Token** (the read-write token) → this is your `KV_TOKEN`

### Option B (Docker) — Local Redis (recommended)

No external account needed. Add a Redis container to your compose stack and set `REDIS_URL=redis://redis:6379`. See the compose examples below. Upstash still works for Docker if you prefer a managed service.

### Option C (EdgeOne Pages) — Built-in KV (no external account needed)

EdgeOne Pages KV provides managed key-value storage at the edge with no external accounts required.

1. In the [EdgeOne console](https://console.cloud.tencent.com/edgeone/kv), enable KV storage (may require allowlist request).
2. Create a namespace (e.g. `cursor-proxy`).
3. Data is persisted at edge nodes globally with eventual consistency (60s sync). 1 GB free per account.

---

## Step 2: Deploy

### Option A — Vercel (Edge, recommended)

The proxy runs as a **Vercel Edge Function** — zero cold starts, global distribution.

#### One-click deploy

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/lqdflying/cursorProxy)

#### Manual deploy

1. Fork or clone this repo.
2. Go to **[vercel.com/new](https://vercel.com/new)** and import the repository.
3. In the **Environment Variables** section, add the variables from the [[Configuration]] page.
4. Click **Deploy**.

### Option B — Docker (self-hosted)

A Node.js HTTP server wraps the same proxy logic for self-hosted deployments. The same `api/proxy.js` is used — only the runtime adapter differs.

Since only the `latest` tag is published, always force-pull to get the newest image.

Copy `.env.example` to **`.env`**, fill in secrets and Redis/KV settings, then:

```bash
docker run -d --pull always -p 127.0.0.1:3000:3000 --env-file .env lqdflying/cursorproxy:latest
```

Do **not** commit `.env`; keep keys only on the server or in your secrets manager.

#### Standard Docker Compose (with local Redis)

A ready-to-use `docker-compose.yml` is included in the repo. Copy `.env.example` to `.env`, fill in your API keys and `REDIS_URL=redis://redis:6379`, then:

```bash
cp .env.example .env
# Edit .env with your API keys, then:
docker compose up -d
```

The compose file includes:

- **Local Redis 7** with health check and persistent data volume
- **Log rotation**: json-file driver capped at 10 MiB x 3 files per container
- **`DEBUG`** support: set `DEBUG=true` in `.env` (not in the compose YAML) to enable verbose request/response logs

```yaml
services:
  cursorproxy:
    image: lqdflying/cursorproxy:latest
    pull_policy: always
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
    env_file:
      - .env
    depends_on:
      redis:
        condition: service_healthy
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: redis-server --loglevel warning --save 60 1 --save 300 10
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

volumes:
  redis_data:
```

> [!NOTE]
> **Log control.** Set `DEBUG=true` in `.env` to enable per-request access logs (`[cursorProxy:server]`) and verbose proxy internals (`[cursorProxy:proxy]` START, INJECT_SUMMARY, etc.). Leave it commented for production — `diag()` lines (REQ, RES, AZURE_BODY_SANITIZED, CLAUDE_THINKING_CACHED, …) emit unconditionally and are usually all you need. Log rotation prevents disk exhaustion even with DEBUG on.

#### 1Panel server

1Panel creates a shared Docker network called `1panel-network`. Add your container to it so 1Panel's built-in OpenResty/Nginx can reach the proxy by container name without exposing the port publicly.

```yaml
services:
  cursorproxy:
    image: lqdflying/cursorproxy:latest
    pull_policy: always
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
    env_file:
      - .env
    depends_on:
      redis:
        condition: service_healthy
    networks:
      - 1panel-network
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  redis:
    image: redis:7-alpine
    container_name: cursorproxy-redis
    restart: unless-stopped
    command: redis-server --loglevel warning --save 60 1 --save 300 10
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    networks:
      - 1panel-network
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  redis-exporter:
    image: oliver006/redis_exporter:latest
    pull_policy: always
    container_name: redis-exporter
    restart: unless-stopped
    environment:
      REDIS_ADDR: "redis://cursorproxy-redis:6379"
    expose:
      - "9121"
    depends_on:
      redis:
        condition: service_healthy
    networks:
      - 1panel-network
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

networks:
  1panel-network:
    external: true

volumes:
  redis_data:
```

> [!IMPORTANT]
> **Match `REDIS_URL` to the container name.** The `redis` service uses `container_name: cursorproxy-redis`, so set `REDIS_URL` in `.env` to `redis://cursorproxy-redis:6379` — not `redis://redis:6379`. Docker's internal DNS resolves container names, not service names, when a custom `container_name` is set.

```bash
docker compose up -d --remove-orphans

# Verify exporter is working
docker compose exec redis-exporter wget -qO- http://localhost:9121/metrics | grep redis_uptime_in_seconds
```

Then in **1Panel → Website → Reverse Proxy**, set the upstream to `http://cursorproxy:3000` (container name) or `http://127.0.0.1:3000`. Enable **streaming** / disable buffering in the proxy settings so SSE responses are not buffered.

#### Redis Monitoring (Prometheus + Grafana)

After deploying the stack above, monitor Redis via **Prometheus** and **Grafana** — both installable from the 1Panel App Store.

**Stack overview:**

- **redis_exporter** — scrapes Redis metrics, exposes on `:9121`
- **Prometheus** — scrapes `redis-exporter`
- **Grafana** — visualizes Prometheus data

**Prometheus Config**

Edit via 1Panel UI (do not use shell append — 1Panel controls the file lifecycle):

```
1Panel → Apps → Prometheus → Config file editor
/opt/1panel/apps/prometheus/prometheus/conf/prometheus.yml
```

Append under `scrape_configs`:

```yaml
  - job_name: "redis"
    static_configs:
      - targets: ["redis-exporter:9121"]
```

Restart Prometheus via 1Panel. Verify:

```bash
curl -s http://localhost:9090/api/v1/targets | python3 -m json.tool | grep -A5 "redis"
# Expected: "health": "up"
```

**Grafana Data Source**

1. Grafana → Connections → Data sources → **Add data source** → Prometheus
2. URL: `http://<prometheus-container-name>:9090` — find it with `docker ps | grep prometheus` (e.g. `1Panel-prometheus-q2vC`)
3. **Save & Test** → green checkmark

**Import Dashboard**

1. Grafana → Dashboards → **Import**
2. Dashboard ID: `14091` → **Load**
3. Select the Prometheus data source → **Import**

**Grafana Site Integrity (1Panel)**

1Panel → Security → Site Integrity → `grafana.yourdomain` row:
- **Website** row: leave as-is
- **Application** row: **Stop** (disable)

Grafana is a dynamic app that continuously writes to its own directory (sqlite, sessions, plugins). File tamper protection conflicts with this by design. Grafana's own login auth + HTTPS reverse proxy is sufficient.

> [!NOTE]
> - `redis-exporter` uses `expose` not `ports` — Prometheus reaches it via `1panel-network`, host cannot access `:9121` directly (correct by design)
> - Always edit `prometheus.yml` via 1Panel UI editor, never via shell append
> - `pull_policy: always` on cursorproxy — pulls latest image on every `docker compose up`

#### Custom Redis Commands Stat Panel

Add a Stat panel to the dashboard showing Redis **Reads** (GET), **Writes** (SET), and **Total** for the selected time window.

**PromQL Queries**

| Query | PromQL |
|-------|--------|
| A (Reads) | `avg(increase(redis_commands_total{instance=~"$instance", cmd="get"}[$__range]))` |
| B (Writes) | `avg(increase(redis_commands_total{instance=~"$instance", cmd="set"}[$__range]))` |

Expression C (Total) uses `$A + $B` — click **+ Expression** (not _+ Add query_), set operation to `Math`.

**Panel Settings**

| Setting | Value |
|---------|-------|
| Visualization | **Stat** |
| Query A Legend | `Reads` |
| Query B Legend | `Writes` |
| Value options → Show | **All values** |
| Calculation | **Last** |
| Unit | **Number** |
| Decimals | `0` |
| Graph mode | **None** |
| Field min/max | ON |
| Color scheme | **Classic palette** |
| Query options → Relative time | `now/M` (locks to current month) |

**Rename Expression C to "Total"**

Transformations tab → Add transformation → **Rename fields by regex**:

| Field | Value |
|-------|-------|
| Match | `C` |
| Replace | `Total` |

#### Loki Log Integration (Alternative)

> [!NOTE]
> **Axiom SaaS is the recommended log solution.** See the [Axiom section](#axiom-saas-log-integration-recommended) below for a simpler setup with no local storage management. Loki remains a viable option if you prefer fully self-hosted logging.

Loki aggregates Docker container logs and makes them queryable in Grafana.

##### Install Loki Docker Driver

```bash
docker plugin install grafana/loki-docker-driver:latest --alias loki --grant-all-permissions
```

##### loki-config.yaml

Create alongside your `docker-compose.yml`:

```yaml
auth_enabled: false

server:
  http_listen_port: 3100

common:
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
  replication_factor: 1
  ring:
    instance_addr: 127.0.0.1
    kvstore:
      store: inmemory

schema_config:
  configs:
    - from: 2020-10-24
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h

compactor:
  working_directory: /loki/compactor
  retention_enabled: true
  delete_request_store: filesystem

limits_config:
  retention_period: 168h
```

##### Updated docker-compose.yml (1Panel + Loki)

Add the `loki` service and switch `cursorproxy` to the Loki logging driver:

```yaml
services:
  cursorproxy:
    image: lqdflying/cursorproxy:latest
    pull_policy: always
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
    env_file:
      - .env
    depends_on:
      redis:
        condition: service_healthy
      loki:
        condition: service_healthy
    networks:
      - 1panel-network
    logging:
      driver: loki
      options:
        loki-url: "http://127.0.0.1:3100/loki/api/v1/push"
        loki-external-labels: "container=cursorproxy"
        loki-retries: "5"
        loki-batch-wait: "1s"
        max-size: "10m"
        max-file: "3"

  redis:
    image: redis:7-alpine
    container_name: cursorproxy-redis
    restart: unless-stopped
    command: redis-server --loglevel warning --save 60 1 --save 300 10
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    networks:
      - 1panel-network
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  redis-exporter:
    image: oliver006/redis_exporter:latest
    pull_policy: always
    container_name: redis-exporter
    restart: unless-stopped
    environment:
      REDIS_ADDR: "redis://cursorproxy-redis:6379"
    expose:
      - "9121"
    depends_on:
      redis:
        condition: service_healthy
    networks:
      - 1panel-network
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  loki:
    image: grafana/loki:3.0.0
    pull_policy: always
    restart: unless-stopped
    ports:
      - "127.0.0.1:3100:3100"
    volumes:
      - ./loki-config.yaml:/etc/loki/local-config.yaml
      - loki_data:/loki
    command: -config.file=/etc/loki/local-config.yaml
    healthcheck:
      test: ["CMD-SHELL", "wget -q --spider http://localhost:3100/ready || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 20s
    networks:
      - 1panel-network

networks:
  1panel-network:
    external: true

volumes:
  redis_data:
  loki_data:
```

> [!IMPORTANT]
> **Match `REDIS_URL` to the container name.** The `redis` service uses `container_name: cursorproxy-redis`, so set `REDIS_URL` in `.env` to `redis://cursorproxy-redis:6379` — not `redis://redis:6379`. Docker's internal DNS resolves container names, not service names, when a custom `container_name` is set.

Start and verify Loki is ready:

```bash
docker compose up -d

# Wait ~20s for Loki startup
sleep 20 && curl http://127.0.0.1:3100/ready
# Expected output: ready
```

##### Add Loki Data Source in Grafana

1. Grafana → Connections → Data sources → **Add data source** → **Loki**
2. URL: `http://loki:3100`
3. **Save & Test** → green checkmark

##### Add Logs Panel to Dashboard

1. Open the dashboard → **Add** → **Visualization**
2. Visualization type: **Logs**
3. Data source: **Loki**
4. Query:

```logql
{container="cursorproxy"}
```

5. Panel settings:
   - **Show timestamps**: ON
   - **Order**: Newest first (or Oldest first + enable _Show controls_ for scroll-to-bottom)
   - **Enable log details**: ON

> [!TIP]
> Filter by time range in the top-right date picker to narrow down logs. To view raw log lines with their metadata, toggle **Table** view in the panel.

The Docker image is automatically built and pushed to [hub.docker.com/r/lqdflying/cursorproxy](https://hub.docker.com/r/lqdflying/cursorproxy) on every commit via GitHub Actions (`linux/amd64` + `linux/arm64`).

#### Axiom SaaS Log Integration (Recommended)

[Axiom](https://axiom.co) is a managed log SaaS that eliminates local log storage and retention headaches. Unlike Loki (which requires you to run, maintain, and provision disk for a separate container), Axiom handles ingestion, storage, search, and dashboards in the cloud — with a generous free tier.

**Why Axiom over Loki:**

| Concern | Loki (self-hosted) | Axiom (SaaS) |
|---------|-------------------|--------------|
| Storage | You manage disk, retention, compaction | Fully managed cloud storage |
| Resources | Separate Loki container + disk I/O | Lightweight Vector sidecar only |
| Search UI | Requires Grafana + LogQL | Built-in web UI with natural language search |
| Dashboards | Manual Grafana setup | Built-in dashboards and alerts |
| Retention | Manual config (168h in example above) | Configurable in UI, no disk to fill |
| Free tier | None (your own infra costs) | Generous free tier |

##### Prerequisites

1. Sign up at **[axiom.co](https://axiom.co)** (free tier is fine).
2. In the Axiom dashboard, go to **Settings → API Tokens** and create an API token with **Ingest** permission.
3. Go to **Datasets** and create a dataset (e.g. `cursorproxy`).

##### vector.env

Create alongside your `docker-compose.yml`:

```bash
AXIOM_TOKEN=xapt-your-api-token-here
AXIOM_DATASET=cursorproxy
```

##### vector/vector.yaml

```yaml
sources:
  docker_logs:
    type: docker_logs
    include_labels:
      - "axiom.enable=true"

transforms:
  parse_json_message:
    type: remap
    inputs: ["docker_logs"]
    source: |
      structured, err = parse_json(.message)
      if err == null {
        . = merge!(., structured)
        del(.message)
      }
      del(.label)
      del(.container_created_at)
      del(.container_id)
      del(.host)
      del(.hostname)
      del(.source_type)
      del(.image)

sinks:
  axiom:
    type: axiom
    inputs: ["parse_json_message"]
    token: "${AXIOM_TOKEN}"
    dataset: "${AXIOM_DATASET}"
```

The `parse_json_message` transform unwraps JSON-logged messages (like cursorproxy's structured logs) into top-level fields for easier querying in Axiom, and strips noisy Docker metadata fields.

##### Updated docker-compose.yml (1Panel + Axiom)

Replace the `logging` driver on `cursorproxy` with the `axiom.enable=true` label, and add the `vector` sidecar:

```yaml
services:
  cursorproxy:
    image: lqdflying/cursorproxy:latest
    pull_policy: always
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
    env_file:
      - .env
    depends_on:
      redis:
        condition: service_healthy
    networks:
      - 1panel-network
    labels:
      - "axiom.enable=true"

  redis:
    image: redis:7-alpine
    container_name: cursorproxy-redis
    restart: unless-stopped
    command: redis-server --loglevel warning --save 60 1 --save 300 10
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    networks:
      - 1panel-network
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  redis-exporter:
    image: oliver006/redis_exporter:latest
    pull_policy: always
    container_name: redis-exporter
    restart: unless-stopped
    environment:
      REDIS_ADDR: "redis://cursorproxy-redis:6379"
    expose:
      - "9121"
    depends_on:
      redis:
        condition: service_healthy
    networks:
      - 1panel-network
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  vector:
    image: timberio/vector:0.55.0-debian
    container_name: cursorproxy-vector
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./vector/vector.yaml:/etc/vector/vector.yaml:ro
    env_file:
      - vector.env
    networks:
      - 1panel-network

networks:
  1panel-network:
    external: true

volumes:
  redis_data:
```

> [!IMPORTANT]
> **Match `REDIS_URL` to the container name.** The `redis` service uses `container_name: cursorproxy-redis`, so set `REDIS_URL` in `.env` to `redis://cursorproxy-redis:6379` — not `redis://redis:6379`. Docker's internal DNS resolves container names, not service names, when a custom `container_name` is set.

##### How it works

1. **Vector** reads Docker container logs via the Docker socket, filtering to containers with the `axiom.enable=true` label.
2. The `parse_json_message` transform unwraps cursorproxy's structured JSON logs into searchable fields.
3. Logs are pushed to **Axiom** using the API token and dataset from `vector.env`.

**Add labels to any container** you want to ship logs for — just add `labels: ["axiom.enable=true"]`. Non-JSON containers (like redis) can also be labeled; Vector will ship their plain-text logs as-is.

##### Searching logs in Axiom

1. Open your Axiom dashboard at **[app.axiom.co](https://app.axiom.co)**.
2. Select your dataset (e.g. `cursorproxy`).
3. Use the built-in search bar — Axiom supports a natural-language query syntax:
   - `error` — find all log lines containing "error"
   - `level:error` — filter by log level
   - `method:POST AND path:/v1/*` — filter by structured fields (unwrapped by the transform)
4. Save common queries as **Monitors** for alerting, or pin them to **Dashboards**.

> [!TIP]
> Axiom's **APL (Axiom Processing Language)** is similar to a SQL `WHERE` clause. For example: `['@timestamp'] >= now() - 1h | where level == 'error' | summarize count() by bin_auto(_time)`. Use it in dashboards for time-series charts of error rates, request counts, etc.

### Option C — EdgeOne Pages

EdgeOne Pages runs edge functions on 3200+ global nodes with built-in KV storage — no Dockerfile, server.js, or external Redis needed. The `edge-functions/` directory is auto-detected (including new providers like `azure-openai/` and `azure-anthropic/`).

**Prerequisites:** A Tencent Cloud EdgeOne account at [edgeone.ai](https://edgeone.ai).

#### Git-based deploy (recommended)

1. In the [EdgeOne Pages console](https://console.cloud.tencent.com/edgeone/pages) → Create Project → Import Git Repository.
2. Connect your GitHub/Gitee account, select the cursorProxy repository.
3. In **Environment Variables**, add the same variables as Vercel (`CURSORPROXY_API_KEY`, `DEEPSEEK_API_KEY`, etc.). Do NOT set `REDIS_URL`, `KV_URL`, or `KV_TOKEN`.
4. Every push to your branch triggers an automatic deploy.

#### CLI deploy

Install the [EdgeOne CLI](https://www.npmjs.com/package/edgeone) and deploy from your local repo:

```bash
npm install -g edgeone
edgeone pages deploy .
```

#### Bind KV namespace

After deploying, go to your project → KV Storage → Bind Namespace. Select the namespace you created in Step 1 and set the **Variable Name** to `cursorproxy_kv` (default). If you use a different name, set `EDGEONE_KV_BINDING` in environment variables.

---

```nginx
server {
    listen 443 ssl;
    server_name proxy.example.com;

    ssl_certificate     /etc/ssl/certs/proxy.example.com.crt;
    ssl_certificate_key /etc/ssl/private/proxy.example.com.key;

    location / {
        proxy_pass         http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_set_header   X-Forwarded-Host  $host;

        # Required for streaming (SSE)
        proxy_buffering    off;
        proxy_cache        off;
        chunked_transfer_encoding on;

        proxy_read_timeout 60s;
        proxy_send_timeout 60s;
    }
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name proxy.example.com;
    return 301 https://$host$request_uri;
}
```

Or with Docker Compose including Nginx:

```yaml
services:
  proxy:
    image: lqdflying/cursorproxy:latest
    pull_policy: always
    env_file:
      - .env
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./certs:/etc/ssl:ro
    depends_on:
      - proxy
    restart: unless-stopped
```