# AI PR Reviewer

A multi-agent code review system that comments on GitHub pull requests, then learns from the
reviews that get merged.

Four LLM agents review every diff in parallel — static analysis, security, style, and
architecture. Findings are posted back to the PR as inline review comments. When a PR is
merged, the findings that mattered are promoted into a per-repository pattern library that is
fed into the style agent's prompt on subsequent reviews, so the reviewer gets more
team-specific over time.

Built as five FastAPI microservices on EKS, orchestrated with LangGraph, traced with Langfuse,
and scored weekly with [ragas](https://docs.ragas.io).

---

## Contents

- [How it works](#how-it-works)
- [Services](#services)
- [The agent graph](#the-agent-graph)
- [The learning loop](#the-learning-loop)
- [Data model](#data-model)
- [Repository layout](#repository-layout)
- [Configuration](#configuration)
- [Deployment](#deployment)
- [Observability](#observability)
- [CI/CD](#cicd)
- [Quality evaluation](#quality-evaluation)
- [Known gaps](#known-gaps)

---

## How it works

> Two rendered views live in [`docs/architecture.md`](docs/architecture.md) — a single-page
> high-level diagram and a detailed one covering every service boundary, queue hop and
> decision point. Sources are the `.mmd` files in [`docs/`](docs/).

```mermaid
flowchart TD
    GH([GitHub]) -->|"PR opened / synchronize"| ALB[ALB Ingress]
    ALB --> GW["gateway :8000<br/>HMAC-SHA256 verify"]
    GW --> WH["webhook :8001<br/>dedupe + persist"]
    WH -->|"queue: webhook"| R[(Redis)]
    R --> WW[webhook-worker]
    WW --> OR["orchestrator :8002<br/>LangGraph fan-out"]
    OR --> RV["reviewer :8003<br/>post review"]
    RV -->|"inline comments"| GH

    GH -->|"PR merged"| ALB
    WH -->|"queue: learning"| R
    R --> LW[learner-worker]
    LW --> LN["learner :8004<br/>promote patterns"]
    LN --> PG[(Postgres)]
    PG -.->|"top 10 patterns"| OR
```

**Review path.** GitHub delivers a webhook to the ALB. The `gateway` verifies the
`X-Hub-Signature-256` HMAC and forwards the raw body unchanged — it is the only
internet-facing service and does nothing else. The `webhook` service filters to
`opened`/`reopened`/`synchronize`, rejects duplicates on
`(repo_full_name, pr_number, head_sha)`, writes a `pending` row, and enqueues a Celery task.
A worker calls the `orchestrator`, which mints a GitHub App installation token, pulls the diff
as `application/vnd.github.v3.diff`, loads this repo's top 10 learned patterns, and runs the
agent graph. Findings are persisted, then handed to the `reviewer`, which posts them as a
single GitHub review and flips the PR row to `reviewed`.

**Learning path.** When a PR is closed as merged, the `webhook` service looks up the stored PR
and enqueues onto the `learning` queue instead. The `learner` takes every `warning` and
`error` finding from that PR and upserts it into the `patterns` table, incrementing
`frequency` on conflict. Those patterns flow back into the style agent on the next review.

---

## Services

Each service is an independent FastAPI app with its own `requirements.txt`, Dockerfile, ECR
repository, and CI workflow. All five expose `GET /health` and `GET /metrics`.

| Service | Port | Responsibility | Key endpoint |
|---|---|---|---|
| `gateway` | 8000 | Public entrypoint. Verifies the GitHub webhook HMAC and proxies inward. Holds no database connection. | `POST /webhook/github` |
| `webhook` | 8001 | Event filtering, idempotency, PR persistence, Celery dispatch to the `webhook` or `learning` queue. | `POST /events` |
| `orchestrator` | 8002 | GitHub App auth, diff retrieval, LangGraph agent fan-out, finding persistence. | `POST /analyze` |
| `reviewer` | 8003 | Renders findings and posts the GitHub review with inline comments. | `POST /post-review` |
| `learner` | 8004 | Promotes merged-PR findings into the repository pattern library. | `POST /learn` |

Two Celery deployments run alongside them off the same images:

| Deployment | Image | Queue | Replicas |
|---|---|---|---|
| `webhook-worker` | `webhook` | `webhook` | 2 |
| `learner-worker` | `learner` | `learning` | 1 |

The `orchestrator` is the only service with an HPA — 2 to 6 replicas at 70% CPU — since it
carries the LLM calls.

---

## The agent graph

`services/orchestrator/graph.py` builds a LangGraph `StateGraph` with a conditional entry
point that `Send`s the same state to four nodes at once, then joins them:

```
            ┌──────────────────┐
            │ static_analysis  │  complexity, unused vars, naming
            ├──────────────────┤
  diff ──►  │ security         │  OWASP Top 10, hardcoded secrets, SQLi
            ├──────────────────┤  ──►  merge  ──►  END
            │ style            │  formatting + learned team patterns
            ├──────────────────┤
            │ architecture     │  separation of concerns, error handling
            └──────────────────┘
```

State accumulates via `Annotated[list[dict], operator.add]`, so the four branches append
concurrently without clobbering each other. The `merge` node then deduplicates on
`(file, line, agent, message)`.

Each node asks `gpt-4o-mini` for a JSON array of `{file, line, severity, message}` and tags
every item with its `agent` name. `parse_json_response` strips ``` fences and returns `[]` on
malformed JSON, so one bad agent response degrades that branch instead of failing the review.

Only the **style** agent is dynamic — its prompt is built per request and interpolates the
learned patterns. The other three use fixed prompts.

---

## The learning loop

This is the part that makes the reviewer repo-specific rather than generic.

1. A review produces findings, each with a severity.
2. The PR gets merged — a signal that the team accepted the change in its reviewed form.
3. `learner` selects that PR's `warning` and `error` findings and upserts each message into
   `patterns`, keyed by `(repo_full_name, pattern_text)`. Repeats bump `frequency`.
4. The next `orchestrator` run selects the top 10 patterns for that repo by `frequency` and
   splices them into the style agent's system prompt.

Severity acts as the quality filter — `info` findings never become patterns. Frequency acts as
the ranking signal, so recurring issues outrank one-offs.

---

## Data model

Three tables, created by `db/migrations/versions/0001_initial.py`. UUID primary keys via
`pgcrypto`'s `gen_random_uuid()`.

```
pull_requests                     findings                      patterns
─────────────                     ────────                      ────────
id            uuid pk             id          uuid pk           id              uuid pk
repo_full_name  text              pr_id       uuid fk ──┐       repo_full_name    text
pr_number       int       ◄───────┘                     │       pattern_text      text
head_sha        text              file        text              frequency         int
installation_id bigint            line        int              updated_at   timestamptz
status          text              severity    text
created_at timestamptz            message     text              unique (repo_full_name,
                                  agent       text                      pattern_text)
                                  created_at timestamptz
```

`status` moves `pending` → `reviewed`. The unique constraint on `patterns` is what makes the
learner's `ON CONFLICT DO UPDATE` frequency increment work.

---

## Repository layout

```
services/
  gateway/        webhook signature verification, public entrypoint
  webhook/        event filtering, idempotency, Celery dispatch  (image also carries /db)
  orchestrator/   LangGraph agents, GitHub App auth, diff fetch
  reviewer/       GitHub review posting
  learner/        pattern extraction
db/
  alembic.ini
  migrations/     schema migrations
infra/
  terraform/      VPC, EKS, RDS, ElastiCache, ECR, S3, IAM
  k8s/            deployments, services, HPA, ingress, jobs, config
monitoring/
  prometheus.yml           scrape config for all five services
  grafana-dashboard.json   request rate, p99 latency, error rate per service
scripts/
  evaluate.py     weekly ragas scoring job
.github/workflows/
  service-ci.yml  reusable test → build → push → deploy pipeline
  <service>.yml   per-service trigger with a path filter
  evaluate.yml    scheduled quality evaluation
```

---

## Configuration

Services read config through `pydantic-settings`, so every field below is an environment
variable (case-insensitive) and also loadable from a local `.env`.

Non-secret values live in `infra/k8s/configmap.yaml`; secrets live in a `Secret` named
`app-secrets`. Every deployment pulls both with `envFrom`.

| Variable | Used by | Notes |
|---|---|---|
| `DATABASE_URL` | webhook, orchestrator, reviewer, learner | `postgresql+asyncpg://…` |
| `REDIS_URL` | webhook, learner, workers | Celery broker and result backend |
| `GITHUB_WEBHOOK_SECRET` | gateway | HMAC-SHA256 shared secret |
| `GITHUB_APP_ID` | orchestrator, reviewer | For the installation-token JWT |
| `GITHUB_APP_PRIVATE_KEY` | orchestrator, reviewer | RS256 PEM; literal `\n` is unescaped at load |
| `OPENAI_API_KEY` | orchestrator | Agent inference |
| `LANGFUSE_PUBLIC_KEY` / `LANGFUSE_SECRET_KEY` | orchestrator | LLM tracing |
| `LANGFUSE_HOST` | orchestrator | Defaults to `https://us.cloud.langfuse.com` |

### Secrets

`infra/k8s/secret.yaml` is **gitignored**. Copy the template and fill it in:

```bash
cp infra/k8s/examples/secret.example.yaml infra/k8s/secret.yaml
```

Then apply it. For the multi-line PEM, `--from-file` avoids YAML escaping entirely:

```bash
kubectl create secret generic app-secrets --from-literal=GITHUB_APP_ID=... --from-file=GITHUB_APP_PRIVATE_KEY=./github-app.pem
```

### GitHub App

The app needs **Pull requests: read & write** and **Contents: read**, subscribed to the
**Pull request** event, with its webhook pointed at `https://<alb-hostname>/webhook/github`
and the secret matching `GITHUB_WEBHOOK_SECRET`.

---

## Deployment

### 1. Provision infrastructure

```bash
cd infra/terraform
terraform init
terraform apply -var="cluster_name=ai-code-reviewer" -var="db_password=<strong-password>"
```

This creates a VPC (`10.0.0.0/16`, two AZs), an EKS 1.32 cluster on `t3.medium` managed nodes
(1–3, desired 2), RDS Postgres 15 `db.t3.micro`, ElastiCache Redis 7.0 `cache.t3.micro`, six
ECR repositories, an S3 reports bucket, and the IAM policy for the AWS Load Balancer
Controller. An EKS access entry grants the `github-actions-ai-reviewer` role cluster-admin so
CI can deploy.

Pass `db_password` via `TF_VAR_db_password` or a gitignored `terraform.tfvars` — never inline
in a committed file.

### 2. Point config at your account and the new endpoints

The manifests in `infra/k8s/` ship with placeholders instead of real identifiers, so nothing
account-specific lives in git. Fill them in on your own machine — and don't commit the result:

```bash
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
grep -rl AWS_ACCOUNT_ID infra/k8s | xargs perl -pi -e "s/AWS_ACCOUNT_ID/$AWS_ACCOUNT_ID/g"
```

Then take `rds_endpoint` and `redis_endpoint` from `terraform output`, set `DATABASE_URL` in
your secret, and replace `REDIS_ENDPOINT` in `infra/k8s/configmap.yaml`.

### 3. Deploy

```bash
aws eks update-kubeconfig --name ai-code-reviewer --region ap-southeast-2

kubectl apply -f infra/k8s/configmap.yaml
kubectl apply -f infra/k8s/secret.yaml

kubectl apply -f infra/k8s/migration-job.yaml
kubectl wait --for=condition=complete job/db-migrate --timeout=300s

kubectl apply -f infra/k8s/
```

The migration job runs `alembic upgrade head` out of the `webhook` image, which carries `/db`
specifically for this purpose.

### 4. Get the webhook URL

```bash
kubectl get ingress gateway-ingress -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

This requires the AWS Load Balancer Controller to be installed in the cluster; Terraform
creates its IAM policy but does not install the controller itself.

---

## Observability

**Metrics.** Every service mounts `prometheus-fastapi-instrumentator`, exposing `/metrics`
with request counts, latency histograms, and status codes. Pods carry
`prometheus.io/scrape` annotations. `monitoring/prometheus.yml` has static scrape targets, and
`monitoring/grafana-dashboard.json` renders request rate, p99 latency, and 5xx rate per
service.

**LLM tracing.** The orchestrator imports `OpenAI` from `langfuse.openai`, so every agent call
is traced to Langfuse with prompts, completions, token counts, and latency — without any
explicit instrumentation in the graph code.

**Health.** All services expose `/health`, wired to both liveness and readiness probes. The
Celery workers use `celery inspect ping` as their liveness check instead.

---

## CI/CD

`service-ci.yml` is a reusable workflow — test, then build and push to ECR, then
`kubectl set image` — and each service has a thin caller gated on a path filter:

```yaml
on:
  push:
    paths: ["services/gateway/**"]
```

So touching one service deploys only that service. Images are tagged with both `$GITHUB_SHA`
and `latest`; the rollout pins the SHA tag. AWS access uses OIDC via `AWS_ROLE_ARN` — no
long-lived keys. Required repository secrets: `AWS_ROLE_ARN`, `AWS_ACCOUNT_ID`,
`EKS_CLUSTER_NAME`.

The `services/*/deploy.txt` files appear to be deploy triggers — they fall inside each path
filter, so touching one forces a redeploy of just that service. Four are empty;
`services/learner/deploy.txt` contains leftover scratch content.

---

## Quality evaluation

`.github/workflows/evaluate.yml` runs every Monday at 09:00 UTC, and on demand via
`workflow_dispatch`. It builds `scripts/Dockerfile`, runs `infra/k8s/evaluate-job.yaml` as a
Kubernetes Job, waits, prints logs, and cleans up.

`scripts/evaluate.py` pulls the 50 most recent findings and scores them with ragas
`faithfulness` and `answer_relevancy`. **Mean faithfulness below 0.7 fails the job** — a
regression gate on review quality, not just on code.

---

## Known gaps

Worth knowing before taking this to production:

- **No tests.** The CI test step is `if [ -d tests ]; then pytest; fi`, and no `tests/`
  directory exists, so it silently passes.
- **`/analyze` is synchronous.** It returns `202 Accepted` but does the full LLM fan-out and
  review posting before responding; the caller holds a 120-second timeout. The 202 is
  misleading.
- **Public subnets.** EKS nodes, RDS, and ElastiCache all sit in public subnets with no NAT
  gateway. RDS has `publicly_accessible = false` and the security groups restrict to
  `10.0.0.0/16`, but private subnets would be the right shape.
- **Dev-grade database settings.** `skip_final_snapshot = true`, `multi_az = false`, and
  `force_delete` on every ECR repository.
- **Secrets in a manifest.** Credentials live in a gitignored YAML file. AWS Secrets Manager
  or SSM with the External Secrets Operator would remove the file from the workflow entirely.
- **No retry or dead-letter handling.** Celery tasks fire HTTP calls with no `retry` policy,
  so a failed `analyze_pr` leaves its PR row stuck at `pending`.
- **Pattern library grows unbounded.** Nothing prunes or decays `patterns`, so a noisy early
  finding keeps its frequency forever.
