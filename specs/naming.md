Excellent choice. Here’s a clean, end-to-end naming map for **webhook-watchman** so everything lines up across code, repos, images, infra, and dashboards.

# Canonical names & slugs

* **Display name (GitHub App):** `Webhook Watchman`
* **App slug (GitHub):** `webhook-watchman`
* **Repository:** `webhook-watchman`
* **Binary / package (Rust/Cargo):** `webhook-watchman` (crate identifier becomes `webhook_watchman`)
* **Container image:**

  * GHCR: `ghcr.io/<org>/webhook-watchman`
  * ECR (per env): `<acct>.dkr.ecr.<region>.amazonaws.com/webhook-watchman`
  * ACR (per env): `<registry>.azurecr.io/webhook-watchman`
* **Service description (one-liner):** “Webhook delivery health & SLO exporter for Grafana.”

# Metrics & telemetry names

Prometheus likes snake_case with a stable prefix. Two tiers work well:

**Domain metrics (shared across future exporters too)**

* `github_webhook_deliveries_total{...}`
* `github_webhook_delivery_duration_seconds_bucket{...}` (+ `_sum`, `_count`)
* `github_webhook_last_delivery_timestamp_seconds{...}`

**App (exporter) metrics (prefix with app name)**

* `webhook_watchman_scrapes_total{source}`
* `webhook_watchman_errors_total{source,reason}`
* `webhook_watchman_rate_limit_remaining{source}`

> Tip: add a static label in your Alloy scrape job, e.g. `app="webhook-watchman"`, and (optionally) `org="<github-org>"`.

# Environment variables & config keys

Use an app-scoped prefix for anything not already standardized:

* `WATCHMAN_CONFIG_PATH=/etc/webhook-watchman/config.yaml`
* `WATCHMAN_BACKEND=aws|azure|local`
* `WATCHMAN_LOG_LEVEL=info|debug`
* `WATCHMAN_ORG=<github-org>`

(Keep GitHub App conventions as-is: `APP_ID`, `PRIVATE_KEY`, etc., or resolve via your secret refs in config.)

# Secrets & state (suggested names)

**AWS Secrets Manager**

* `gh/app/webhook-watchman/private-key`
* `gh/app/webhook-watchman/fgpat-<scope>` (if you ever use a PAT)

**Azure Key Vault**

* `gh-app-webhook-watchman-private-key`
* `gh-fgpat-webhook-watchman-<scope>`

**Checkpoint state (one file/item per source)**

* **DynamoDB table:** `gh_webhook_watchman` (PK: `source`, attributes: `cursor`, `last_id`, `ts`)
* **Azure Table:** `ghwebhookwatchman` (PartitionKey=`org`, RowKey=`source`)

# Cloud resource naming (per org instance)

You’ll run one instance per GitHub org. Bake the org slug into names:

**AWS (ECS/Fargate)**

* Cluster: `bots-shared`
* Service: `webhook-watchman-<org>`
* Task definition: `webhook-watchman-<org>:<rev>`
* Log group: `/apps/webhook-watchman/<org>`
* Security group: `sg-webhook-watchman-<org>`
* IAM role: `ecsTaskRole-webhook-watchman-<org>`

**Azure (Container Apps)**

* Environment: `bots-shared`
* Container App: `webhook-watchman-<org>`
* Managed Identity: `uami-webhook-watchman-<org>`
* Log Analytics custom table tag: `app=webhook-watchman,org=<org>`

# Grafana / dashboards / alerts

* Folder: `GitHub Bots`
* Dashboard: `Webhook Watchman`
* Alert rules:

  * `webhook-watchman: error-rate > 1% (10m)`
  * `webhook-watchman: p95 > 2s (15m)`
  * `webhook-watchman: zero-deliveries (30m)`

# Labels, tags, and logging fields

* Common labels/tags: `app=webhook-watchman`, `bot=webhook-watchman`, `component=webhook-watchman`, `org=<org>`
* Log JSON fields to include consistently:
  `{"app":"webhook-watchman","org":"<org>","source":"<name>","source_type":"app|org|repo","event":"<type>","status":"OK|FAILED","status_code":200,"duration_ms":123,"cursor":"..."}`
* PR/issue labels in your bots mono-board (optional): `component:webhook-watchman`

# Repository scaffolding (top-level)

```
webhook-watchman/
  README.md
  LICENSE
  Cargo.toml            # package name = "webhook-watchman"
  crates/
    webhook-watchman/   # bin crate (produces the "webhook-watchman" binary)
    github/             # clients & auth
    state-aws/
    state-azure/
    secrets-aws/
    secrets-azure/
    metrics/
    poller/
    model/
  deploy/
    aws/
      taskdef.json
      task-exec-role.json
      example-config.yaml
    azure/
      containerapp.bicep
      example-config.yaml
  grafana/
    dashboard.json
    alerts.yaml
```

# README header snippet (drop-in)

```md
# webhook-watchman

**Webhook delivery health & SLO exporter for Grafana.**  
Polls GitHub Deliveries APIs (App/Org/Repo), exposes Prometheus metrics, and emits structured logs.

- One instance per GitHub org
- Targets Grafana Mimir (metrics), Loki (logs), Tempo (optional traces)
- Backends: AWS (ECS + Secrets Manager + DynamoDB) or Azure (Container Apps + Key Vault + Table)

> Image: `ghcr.io/<org>/webhook-watchman` (amd64/arm64)
```

# CI/CD names (suggested)

* Workflow: `.github/workflows/release-webhook-watchman.yml`
* Image tags: `main`, `sha-<short>`, and release `vX.Y.Z`
* ECR/ACR repo: `webhook-watchman`
* Terraform/Bicep modules: `module "webhook_watchman_<org>" { ... }`

---

If you’d like, I can spin up a minimal Rust skeleton with this naming baked in (Cargo workspace, crates, axum server with `/metrics|/healthz|/readyz`, example config, and AWS/Azure deploy stubs).
