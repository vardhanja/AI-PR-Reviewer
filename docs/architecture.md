# Architecture

Two views of the same system. Both are generated from the `.mmd` sources in this folder —
edit those, not this file.

| View | Source | Use it for |
|---|---|---|
| [High level](#high-level) | `architecture-high-level.mmd` | Onboarding, slides, a single-page overview |
| [Detailed](#detailed) | `architecture-detailed.mmd` | Tracing a request, debugging, design review |

---

## High level

The request spine runs top to bottom: a GitHub event enters through the ALB, is authenticated
by the gateway, queued by the webhook service, fanned out across four agents by the
orchestrator, and posted back to the PR by the reviewer. The learning loop is the branch on
the right — merged PRs feed the pattern library, which flows back into the Style agent.

Observability and delivery are drawn unattached, since they touch every service rather than
any one point in the flow.

```mermaid
---
title: AI PR Reviewer — High-Level Architecture
---
flowchart TB

%% ============ styles ============
classDef ext    fill:#ffffff,stroke:#8a8a99,stroke-width:1.5px,color:#2b2b33
classDef edge   fill:#cfe3fb,stroke:#5b8fd6,stroke-width:1.5px,color:#102a43
classDef svc    fill:#d6f0dc,stroke:#4ca46a,stroke-width:1.5px,color:#103021
classDef store  fill:#dceaf7,stroke:#7fa8d0,stroke-width:1.5px,color:#102a43
classDef llm    fill:#fdeccd,stroke:#e0a844,stroke-width:1.5px,color:#452f06
classDef ops    fill:#f4f4f6,stroke:#b4b4c0,stroke-width:1px,color:#2b2b33

%% ============ ingress ============
GH([GitHub pull request event]):::ext
ALB[Edge Layer · ALB Ingress]:::edge
GW[Gateway · 8000<br/>HMAC-SHA256 verification]:::edge
WH[Webhook · 8001<br/>filter · dedupe · persist]:::svc
Q[(Redis · ElastiCache<br/>Celery queues)]:::store

GH --> ALB --> GW --> WH --> Q

%% ============ review path ============
OR[Orchestrator · 8002<br/>GitHub App auth · fetch diff]:::svc
Q -->|queue: webhook| OR

subgraph AGENTS ["LangGraph · parallel fan-out"]
    A1[Static<br/>Analysis]:::svc
    A2[Security]:::svc
    A3[Style]:::svc
    A4[Architecture]:::svc
end

MG[Merge + deduplicate]:::svc
RV[Reviewer · 8003<br/>inline comments + summary]:::svc
OUT([Review posted on the PR]):::ext

OR --> A1 & A2 & A3 & A4
A1 & A2 & A3 & A4 --> MG
MG --> RV --> OUT

LLM[gpt-4o-mini]:::llm
AGENTS -.- LLM

%% ============ learning loop ============
LN[Learner · 8004<br/>promote merged findings]:::svc
DB[(PostgreSQL · RDS<br/>pull_requests<br/>findings · patterns)]:::store

Q -->|queue: learning<br/>on merge| LN
MG --> DB
LN --> DB
DB -.->|top 10 patterns<br/>feed the Style agent| OR

%% ============ side concerns, intentionally unconnected ============
subgraph OBS ["Observability"]
    M1[Prometheus + Grafana<br/>rate · p99 · 5xx]:::ops
    M2[Langfuse<br/>LLM traces]:::ops
end

subgraph DEL ["Delivery and quality"]
    C1[GitHub Actions · OIDC<br/>ECR to EKS, per service]:::ops
    C2[Weekly ragas gate<br/>faithfulness &gt;= 0.7]:::ops
end
```

---

## Detailed

Every service boundary, decision point, queue hop and database write. Diamonds are branch
points; the pale green boxes inside each service subgraph are the ordered steps that service
performs.

```mermaid
---
title: AI PR Reviewer — Detailed Architecture
---
flowchart TB

%% ============================ styles ============================
classDef entry  fill:#ffffff,stroke:#8a8a99,stroke-width:1.5px,color:#2b2b33
classDef edge   fill:#cfe3fb,stroke:#5b8fd6,stroke-width:1.5px,color:#102a43
classDef svc    fill:#d6f0dc,stroke:#4ca46a,stroke-width:1.5px,color:#103021
classDef step   fill:#eef7f1,stroke:#8cc4a2,stroke-width:1px,color:#103021
classDef store  fill:#dceaf7,stroke:#7fa8d0,stroke-width:1.5px,color:#102a43
classDef llm    fill:#fdeccd,stroke:#e0a844,stroke-width:1.5px,color:#452f06
classDef ops    fill:#f4f4f6,stroke:#b4b4c0,stroke-width:1px,color:#2b2b33
classDef gate   fill:#fde2e2,stroke:#d98a8a,stroke-width:1.5px,color:#4a1111

%% ======================= developer / github =======================
A[Developer opens or updates a Pull Request]:::entry
B[GitHub PR event<br/>opened · reopened · synchronize · closed]:::entry
C[Public webhook URL]:::entry
A --> B --> C

%% ============================= edge ==============================
D[AWS Application Load Balancer<br/>ALB Ingress · healthcheck /health]:::edge
C --> D

subgraph GWS ["Gateway service — port 8000"]
    direction TB
    E[Gateway · FastAPI]:::svc
    E1[Compute HMAC-SHA256 over raw body]:::step
    E2[Compare with X-Hub-Signature-256]:::step
    E3{Signature valid?}:::gate
    E --> E1 --> E2 --> E3
end
D --> E
E3 -->|no| EX[401 Invalid signature]:::gate

%% =========================== webhook =============================
subgraph WHS ["Webhook service — port 8001"]
    direction TB
    G[Webhook · FastAPI]:::svc
    G1{Action type?}:::gate
    G2[Parse repo · pr_number · head_sha · installation_id]:::step
    G3{Row exists for<br/>repo + pr + head_sha?}:::gate
    G4[Insert pull_request row<br/>status = pending]:::step
    G5[Look up stored PR by repo + number]:::step
    G --> G1
    G1 -->|opened / reopened / synchronize| G2 --> G3
    G3 -->|yes| GD[Return already_processing]:::gate
    G3 -->|no| G4
    G1 -->|closed AND merged| G5
    G1 -->|anything else| GS[Return skipped]:::gate
end
E3 -->|yes, forward raw body| G

%% ============================ queue ==============================
R[(Redis / ElastiCache 7.0<br/>Celery broker + backend)]:::store
G4 -->|apply_async queue: webhook| R
G5 -->|apply_async queue: learning| R

W1[webhook-worker<br/>Celery · 2 replicas]:::svc
W2[learner-worker<br/>Celery · 1 replica]:::svc
R -->|analyze_pr| W1
R -->|trigger_learning| W2

%% ========================= orchestrator ==========================
subgraph ORS ["Orchestrator service — port 8002 · HPA 2-6 @ 70% CPU"]
    direction TB
    J[Orchestrator · FastAPI]:::svc
    J1[Sign RS256 JWT with GitHub App key]:::step
    J2[Exchange for installation access token]:::step
    J3[GET pull request as v3.diff]:::step
    J4[SELECT top 10 patterns for repo<br/>ORDER BY frequency DESC]:::step
    J5[Invoke LangGraph]:::step
    J --> J1 --> J2 --> J3 --> J4 --> J5
end
W1 -->|POST /analyze| J

%% =========================== agents ==============================
subgraph AG ["LangGraph · conditional entry point fans out with Send"]
    direction LR
    K1[Static Analysis Agent<br/>complexity · unused vars · naming]:::svc
    K2[Security Agent<br/>OWASP Top 10 · secrets · SQLi]:::svc
    K3[Style Agent<br/>formatting + learned patterns]:::svc
    K4[Architecture Agent<br/>separation · error handling]:::svc
end

LLM[OpenAI gpt-4o-mini<br/>wrapped by langfuse.openai]:::llm
J5 --> AG
K1 <--> LLM
K2 <--> LLM
K3 <--> LLM
K4 <--> LLM

PJ[parse_json_response<br/>strip fences · empty list on bad JSON]:::step
MN["merge node<br/>dedupe on file + line + agent + message"]:::step
K1 --> PJ
K2 --> PJ
K3 --> PJ
K4 --> PJ
PJ -->|findings accumulate via operator.add| MN

NS[INSERT findings rows<br/>file · line · severity · message · agent]:::step
MN --> NS

%% =========================== reviewer ============================
subgraph RVS ["Reviewer service — port 8003"]
    direction TB
    O[Reviewer · FastAPI]:::svc
    O1[Mint installation token]:::step
    O2[Build inline comments for findings with a line]:::step
    O3[POST review · event COMMENT]:::step
    O4{422 from GitHub?}:::gate
    O5[Retry as summary-only review]:::step
    O6[UPDATE pull_request status = reviewed]:::step
    O --> O1 --> O2 --> O3 --> O4
    O4 -->|yes, bad line anchor| O5 --> O6
    O4 -->|no| O6
end
NS -->|POST /post-review| O

P[GitHub PR updated with review]:::entry
O3 --> P
O5 --> P
P -->|developer pushes a fix| B

%% ======================= learning feedback =======================
subgraph LNS ["Learner service — port 8004"]
    direction TB
    AB[Learner · FastAPI]:::svc
    AC[SELECT findings for PR<br/>WHERE severity IN warning, error]:::step
    AD["UPSERT into patterns<br/>ON CONFLICT repo + text DO frequency + 1"]:::step
    AB --> AC --> AD
end
W2 -->|POST /learn| AB

%% =========================== database ============================
DB[("PostgreSQL 15 / RDS<br/>pull_requests · findings · patterns")]:::store
G4 --> DB
NS --> DB
O6 --> DB
AD --> DB
DB -.->|patterns feed the Style Agent| J4

%% ========================= observability =========================
subgraph MON ["Monitoring and observability"]
    direction LR
    MO1[Prometheus<br/>scrapes /metrics on all five]:::ops
    MO2[Grafana<br/>rate · p99 latency · 5xx]:::ops
    MO3[Langfuse<br/>prompts · tokens · latency]:::ops
    MO1 --> MO2
end
E -.-> MO1
G -.-> MO1
J -.-> MO1
O -.-> MO1
AB -.-> MO1
J5 -.-> MO3

%% ============================ delivery ===========================
subgraph CD ["CI/CD — per-service path filters"]
    direction LR
    CI1[GitHub Actions<br/>OIDC, no static keys]:::ops
    CI2[pytest if tests/ exists]:::ops
    CI3[Docker build]:::ops
    CI4[Amazon ECR<br/>tag SHA + latest]:::ops
    CI5[kubectl set image on EKS 1.32]:::ops
    CI1 --> CI2 --> CI3 --> CI4 --> CI5
end
CI5 -.->|rolling update| E
CI5 -.-> G
CI5 -.-> J
CI5 -.-> O
CI5 -.-> AB
CI5 -.-> W1
CI5 -.-> W2

%% =========================== evaluation ==========================
subgraph EVS ["Weekly quality gate — Mondays 09:00 UTC"]
    direction LR
    EV1[Build evaluate image]:::ops
    EV2[Run Kubernetes Job]:::ops
    EV3[ragas faithfulness + answer_relevancy<br/>over 50 most recent findings]:::ops
    EV4{Mean faithfulness &lt; 0.7?}:::gate
    EV5[Fail the workflow]:::gate
    EV1 --> EV2 --> EV3 --> EV4
    EV4 -->|yes| EV5
end
DB -.->|last 50 findings| EV3

%% ========================== migrations ===========================
MIG[Job db-migrate<br/>alembic upgrade head from the webhook image]:::ops
MIG -.-> DB
```
