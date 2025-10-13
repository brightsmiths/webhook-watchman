# GitHub Webhook Deliveries Exporter — Spec v1.1 (Rust)

## 1) Purpose & Outcomes

Poll GitHub **Deliveries APIs** (App/Org/Repo) and expose **Prometheus metrics** for Grafana/Mimir; emit structured logs for Loki; optional OTLP traces for Tempo. **One container per GitHub org** for isolation.

**Primary SLOs**

* Delivery success rate (errors / total)
* p95 delivery duration
* Redelivery ratio (signals flaky receivers)

---

## 2) Core Capabilities

* **Sources:** `app`, `org`, `repo` (multiple of each per instance)
* **Auth:** App JWT (for `/app/hook/*`); Installation token *or* fine-grained PAT (for org/repo)
* **Polling:** configurable intervals; cursor pagination; backoff with jitter; secondary RL aware
* **State:** per-source checkpoint (cursor + last id + ts) in **DynamoDB (AWS)** or **Azure Table** (preferred for atomic upserts). Optional S3/Blob fallback if you must.
* **Endpoints:**

  * `GET /metrics` (Prometheus exposition)
  * `GET /healthz` (liveness)
  * `GET /readyz` (readiness: secrets + state + optional GitHub probe)
* **Observability:** JSON logs; opt-in OTLP traces
* **Security:** secrets only via cloud stores; no payload bodies persisted; outbound-only

---

## 3) Metrics (final names & labels)

**Counters**

* `github_webhook_deliveries_total{source,source_type,org,app_slug,status,status_code,event,redelivery}`
* `github_webhook_exporter_scrapes_total{source}`
* `github_webhook_exporter_errors_total{source,reason}`

**Histogram**

* `github_webhook_delivery_duration_seconds_bucket{source,source_type}` (+ `_sum`, `_count`)
  Buckets: `0.05,0.1,0.25,0.5,1,2,5,10`

**Gauges**

* `github_webhook_last_delivery_timestamp_seconds{source}`
* `github_webhook_rate_limit_remaining{source}` (optional)

> **Cardinality guardrails**: `repo` and `hook_id` labels are **off by default**; enable per-source if really needed.

---

## 4) Config model (YAML)

```yaml
exporter:
  org: "gallagher-xyz"
  listen_addr: "0.0.0.0:8080"
  metrics_path: "/metrics"
  readiness:
    check_github: true
    timeout: 2s

labels:
  include_repo: false
  include_hook_id: false

sources:
  - name: "safe-settings-app"
    type: "app"
    poll_interval: "60s"
    auth:
      app_id: 123456
      private_key_ref: "aws-sm://gh/app/safe-settings/private-key" # or az-kv://...
    state:
      backend: "dynamodb"        # or "azure_table"
      table: "gh_webhook_exporter"
      key_prefix: "ssa/"

  - name: "org-primary"
    type: "org"
    org: "gallagher-xyz"
    hook_id: 42
    poll_interval: "60s"
    auth:
      installation_id: 987654321
      app_id: 123456
      private_key_ref: "aws-sm://gh/app/safe-settings/private-key"

  - name: "repo-tools"
    type: "repo"
    owner: "gallagher-xyz"
    repo: "tools"
    hook_id: 314159
    poll_interval: "120s"
    auth:
      token_ref: "az-kv://gh/pats/fgpat-tools"
```

**Env hints**

* `BACKEND=aws|azure|local`
* `RUST_LOG=info` (or `debug`)
* OTLP (optional): `OTEL_EXPORTER_OTLP_ENDPOINT=https://tempo.example:4317`

---

## 5) Rust design (high level)

**Crates**

```
crates/
  exporter-bin        # axum HTTP server: /metrics, /healthz, /readyz
  poller              # scheduler, workers, backoff, concurrency
  github              # typed clients: app/org/repo deliveries, auth (JWT/installation/PAT)
  state               # trait + impls: dynamodb, azure_table, (s3/blob optional)
  secrets             # trait + impls: aws_secrets_manager, azure_key_vault, env/local
  metrics             # prometheus registry + metric constructors
  model               # config structs, delivery subsets, errors
```

**Key traits**

```rust
#[async_trait]
pub trait DeliverySource: Send + Sync {
    fn name(&self) -> &str;
    async fn list_since(&self, cursor: Option<&str>) -> Result<Page, Error>;
}

#[async_trait]
pub trait CheckpointStore {
    async fn get(&self, source: &str) -> Result<Option<Checkpoint>, Error>;
    async fn put(&self, source: &str, cp: &Checkpoint) -> Result<(), Error>; // atomic upsert
}

#[async_trait]
pub trait SecretProvider {
    async fn get(&self, ref_: &SecretRef) -> Result<SecretBytes, Error>;
}
```

**Worker loop (per source)**

1. Load checkpoint → call `list_since(cursor)`
2. For each delivery: update metrics; track newest cursor/id
3. Commit checkpoint (atomic)
4. Respect rate limits; backoff on 429/5xx; jitter

---

## 6) Cloud blueprints

### 6.1 AWS (ECS/Fargate)

**Task sizing**: `0.25 vCPU / 512–1024MiB`, `awsvpc`

**Task Role (IAM policy, minimal)**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Action": ["secretsmanager:GetSecretValue"], "Effect": "Allow",
      "Resource": ["arn:aws:secretsmanager:REGION:ACCT:secret:gh/*"] },
    { "Action": ["dynamodb:PutItem","dynamodb:GetItem","dynamodb:UpdateItem"],
      "Effect": "Allow", "Resource": ["arn:aws:dynamodb:REGION:ACCT:table/gh_webhook_exporter"] },
    { "Action": ["logs:CreateLogStream","logs:PutLogEvents"], "Effect": "Allow",
      "Resource": "*" }
  ]
}
```

**ECS container (essential snippets)**

* Log driver: `awslogs` *(or FireLens → Loki)*
* Port: `8080` (metrics/health)
* Env: `BACKEND=aws`, `CONFIG_PATH=/etc/exporter/config.yaml`
* Volume: mount read-only `config.yaml` (S3→init, or baked per env)

**Alloy scrape → Mimir (metrics)**

```hcl
prometheus.scrape "github_webhooks" {
  targets         = [{ "__address__" = "exporter.service.local:8080" }]
  scrape_interval = "30s"
  forward_to      = [prometheus.remote_write.mimir.receiver]
}
```

### 6.2 Azure (Container Apps)

**Identity**

* **User-assigned Managed Identity** with:

  * Key Vault: `get` on secret versions used
  * Table Storage: `Data Contributor` on the table (or account)

**Container App settings**

* Ingress: **internal** or disabled (Alloy-only access)
* Env: `BACKEND=azure`, `AZURE_CLIENT_ID` (for UAMI), `CONFIG_PATH=/etc/exporter/config.yaml`
* Logs: stdout → Log Analytics (and/or Alloy Loki agent nearby)

---

## 7) Dashboards & Alerts (starter pack)

**PromQL**

* Error rate (5m):

```
sum(rate(github_webhook_deliveries_total{status!="OK"}[5m]))
/
sum(rate(github_webhook_deliveries_total[5m]))
```

* p95 delivery time:

```
histogram_quantile(0.95,
  sum by (le) (rate(github_webhook_delivery_duration_seconds_bucket[5m]))
)
```

* Redelivery ratio (10m):

```
sum(rate(github_webhook_deliveries_total{redelivery="true"}[10m]))
/
sum(rate(github_webhook_deliveries_total[10m]))
```

**Alert suggestions**

* Error rate > **1%** for **10m** (warn), > **5%** for **10m** (crit)
* p95 duration > **2s** for **15m**
* **Silence**: `rate(github_webhook_deliveries_total[30m]) == 0` (no deliveries)

---

## 8) Operational notes

* **Rate limits:** stagger per source; surfacing `*_rate_limit_remaining` helps tuning.
* **Retention risk:** GitHub keeps **~3 days** of deliveries (dotcom) — default `poll_interval` `<=60s`.
* **Secrets rotation:** reload on secret version change (poll every few minutes); refresh installation tokens automatically.
* **DR/Restart:** idempotent via checkpoints; dedupe on delivery GUID if needed.

---

## 9) Testing & CI

* **Unit:** cursor parsing, backoff, checkpoint upserts, label cardinality guard
* **Integration:** mock GitHub server (fixtures), LocalStack/Azurite for state/secret providers
* **Perf smoke:** 10k synthetic deliveries in <1m; series count bounded
* **CI gates:** `cargo fmt/clippy/audit`, SBOM, multi-arch image (amd64/arm64)

---

## 10) Delivery backlog (v1)

* [ ] Crate scaffolding + traits (`DeliverySource`, `CheckpointStore`, `SecretProvider`)
* [ ] GitHub App auth (JWT) + installation token flow
* [ ] App/Org/Repo `list_deliveries` with cursor pagination
* [ ] DynamoDB + Azure Table checkpoint stores
* [ ] AWS SM + Azure KV secret providers
* [ ] Metrics registry + HTTP server (axum)
* [ ] Health/readiness gates
* [ ] Backoff + RL awareness
* [ ] ECS & Container Apps manifests (with example config)
* [ ] Dashboard JSON + alert rules
