# Deployment Advanced Annex

This annex keeps optional operations recipes out of the main [Deployment](Deployment) path while preserving them for technical operators who want deeper monitoring, log shipping, or 1Panel-specific examples.

> [!IMPORTANT]
> Nothing on this page is required for a working cursorProxy deployment. Start with [Deployment](Deployment), then use this annex only if you want extra observability or a more customized self-hosted stack.

## What this annex covers

| Topic | Use it when |
| :--- | :--- |
| Docker Compose reference | You want a complete compose example with Redis persistence and log rotation. |
| 1Panel extended stack | You run cursorProxy behind 1Panel and want Redis exporter support. |
| Prometheus + Grafana | You want Redis metrics dashboards. |
| Custom Redis command panel | You want a simple reads/writes/total panel in Grafana. |
| Axiom + Vector log shipping | You want managed log storage and search without keeping logs on the host. |
| Docker Compose with Nginx | You want a local compose example with Nginx in front of cursorProxy. |

## Docker Compose reference

The repository includes a compose file, so most users should only need:

```bash
cp .env.example .env
# Edit .env with your API keys and REDIS_URL=redis://redis:6379
docker compose up -d
```

A minimal self-hosted compose stack looks like this:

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
> Keep all configuration in `.env`. Do not duplicate secrets or URLs in the compose YAML.

## 1Panel extended stack with Redis exporter

1Panel creates a shared Docker network called `1panel-network`. Attach cursorProxy, Redis, and optional monitoring containers to that network so 1Panel's OpenResty/Nginx can reach the proxy by container name without exposing ports publicly.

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
> If the Redis service uses `container_name: cursorproxy-redis`, set `REDIS_URL=redis://cursorproxy-redis:6379` in `.env`. Docker's internal DNS resolves the custom container name in this setup.

After starting the stack, verify the exporter from inside the Docker network:

```bash
docker compose up -d --remove-orphans
docker compose exec redis-exporter wget -qO- http://localhost:9121/metrics
```

Then in **1Panel → Website → Reverse Proxy**, set the upstream to one of:

```text
http://cursorproxy:3000
```

```text
http://127.0.0.1:3000
```

Enable streaming or disable buffering in the proxy settings so SSE responses are not buffered.

### Troubleshoot the 1Panel request path

For a 1Panel deployment, troubleshoot each hop in order:

```text
Cursor -> 1Panel OpenResty/Nginx -> cursorProxy Docker -> upstream provider
```

1. Record the Cursor error, model, whether any output arrived, and elapsed time.
2. In **1Panel → Websites → target website**, inspect the access log, error log, and effective OpenResty configuration for the same time window.
3. Confirm the access log reached the intended upstream and inspect request duration, upstream duration, and status. An exact repeated boundary such as 60 seconds usually indicates a configured deadline.
4. Check cursorProxy logs. A `REQ` proves 1Panel reached Docker; `OAI_STREAM_LIFECYCLE terminal: completed` proves a streaming model turn completed. `RES 200` alone proves only that response headers were accepted.
5. Inspect the upstream provider only when cursorProxy diagnostics show an upstream status, rate limit, failed/incomplete response, read error, or unexpected stream end.

Use this site-level location block for SSE, changing `proxy_pass` to
`http://cursorproxy:3000` when 1Panel reaches cursorProxy over
`1panel-network`:

```nginx
location ^~ / {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Port $server_port;
    proxy_set_header Connection "";

    proxy_connect_timeout 15s;
    proxy_send_timeout 600s;
    proxy_read_timeout 600s;

    proxy_buffering off;
    proxy_cache off;
    gzip off;
}
```

> [!IMPORTANT]
> `proxy_read_timeout` and `proxy_send_timeout` are idle intervals between
> successive upstream reads or writes. They are not whole-request caps. An
> OpenResty error containing `upstream timed out ... while reading response
> header from upstream` at approximately 60 seconds confirms that the effective
> site configuration still has a 60-second upstream read timeout. Save the
> website configuration, validate and reload OpenResty through 1Panel, and check
> included or global configuration for an override.
>
> See the official [Nginx proxy module documentation](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_read_timeout) and [1Panel configuration-file documentation](https://1panel.pro/docs/v1/user_manual/websites/website_config_additional/).

Do not add `X-Cache: $upstream_cache_status` when `proxy_cache off` is set. The
header is unnecessary and can misleadingly suggest that the API route uses
OpenResty caching.

After changing the site configuration, validate and reload OpenResty through
1Panel. Then run a model turn longer than 60 seconds and confirm that no new
OpenResty upstream timeout appears and that cursorProxy records
`OAI_STREAM_LIFECYCLE terminal: completed`.

## Redis monitoring with Prometheus and Grafana

After deploying the stack above, you can monitor Redis via Prometheus and Grafana. Both are installable from the 1Panel App Store.

| Component | Purpose |
| :--- | :--- |
| `redis-exporter` | Scrapes Redis metrics and exposes them on `:9121`. |
| Prometheus | Scrapes `redis-exporter`. |
| Grafana | Visualizes Prometheus data. |

### Prometheus config

Edit Prometheus through the 1Panel UI, because 1Panel controls the file lifecycle:

```text
1Panel → Apps → Prometheus → Config file editor
/opt/1panel/apps/prometheus/prometheus/conf/prometheus.yml
```

Append under `scrape_configs`:

```yaml
  - job_name: "redis"
    static_configs:
      - targets: ["redis-exporter:9121"]
```

Restart Prometheus in 1Panel and verify the target is healthy from the Prometheus UI or API.

### Grafana data source

1. Open Grafana.
2. Go to **Connections → Data sources → Add data source → Prometheus**.
3. Set URL to `http://<prometheus-container-name>:9090`.
4. Click **Save & Test**.

### Import Redis dashboard

1. Grafana → Dashboards → **Import**.
2. Dashboard ID: `14091` → **Load**.
3. Select the Prometheus data source → **Import**.

### 1Panel site integrity note for Grafana

1Panel → Security → Site Integrity → `grafana.yourdomain` row:

| Row | Recommendation |
| :--- | :--- |
| Website | Leave as-is. |
| Application | Stop/disable site integrity protection for Grafana. |

Grafana is a dynamic application that writes SQLite state, sessions, and plugins under its own directory. File tamper protection can conflict with this by design. Use Grafana's login auth plus HTTPS reverse proxy instead.

> [!NOTE]
> `redis-exporter` should use `expose`, not host `ports`, so Prometheus can reach it over `1panel-network` while the host does not expose `:9121` publicly.

## Custom Redis command stat panel

Add a Grafana Stat panel showing Redis **Reads**, **Writes**, and **Total** for the selected time window.

### PromQL queries

| Query | PromQL |
| :--- | :--- |
| A (Reads) | `avg(increase(redis_commands_total{instance=~"$instance", cmd="get"}[$__range]))` |
| B (Writes) | `avg(increase(redis_commands_total{instance=~"$instance", cmd="set"}[$__range]))` |

Expression C uses `$A + $B`:

1. Click **+ Expression**.
2. Select **Math**.
3. Enter `$A + $B`.

### Panel settings

| Setting | Value |
| :--- | :--- |
| Visualization | **Stat** |
| Query A legend | `Reads` |
| Query B legend | `Writes` |
| Value options → Show | **All values** |
| Calculation | **Last** |
| Unit | **Number** |
| Decimals | `0` |
| Graph mode | **None** |
| Field min/max | On |
| Color scheme | **Classic palette** |
| Query options → Relative time | `now/M` |

### Rename expression C to `Total`

Transformations tab → Add transformation → **Rename fields by regex**:

| Field | Value |
| :--- | :--- |
| Match | `C` |
| Replace | `Total` |

## Axiom SaaS log integration with Vector

[Axiom](https://axiom.co) is a managed log service. [Vector](https://vector.dev) can run as a sidecar that reads Docker logs and ships selected containers to Axiom.

> [!CAUTION]
> Keep Axiom tokens outside committed files. Store `vector.env` only on the server or in your secret manager.

### Prerequisites

1. Sign up at [axiom.co](https://axiom.co).
2. Create an API token with **Ingest** permission.
3. Create a dataset, for example `cursorproxy`.

### `vector.env`

Create alongside your compose file:

```bash
AXIOM_TOKEN=xapt-your-api-token-here
AXIOM_DATASET=cursorproxy
```

### `vector/vector.yaml`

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

The transform unwraps JSON log messages into top-level fields for easier Axiom search and removes noisy Docker metadata fields.

### Compose additions for Vector

Add a label to containers whose logs should be shipped and add the `vector` sidecar:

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
```

Vector reads Docker logs through the Docker socket, filters to containers with `axiom.enable=true`, transforms matching log records, and sends them to Axiom.

### Searching logs in Axiom

1. Open [app.axiom.co](https://app.axiom.co).
2. Select your dataset, for example `cursorproxy`.
3. Use search or Axiom Processing Language queries.
4. Save common queries as monitors or dashboards.

Example APL query:

```text
['@timestamp'] >= now() - 1h | where level == 'error' | summarize count() by bin_auto(_time)
```

## Docker Compose with Nginx

If you prefer to run Nginx in the same compose project as cursorProxy, use a separate `nginx` service and mount your Nginx config and certificates.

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

Use the Nginx server block from [Deployment](Deployment#nginx-reverse-proxy-example), and keep streaming unbuffered for Server-Sent Events.
