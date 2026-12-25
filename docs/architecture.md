# Triad-Weave — Shared platform architecture

| Property | Value                                                         |
| -------- | ------------------------------------------------------------- |
| Status   | G1 shared-service candidate; joint approval pending           |
| Version  | 0.1.1                                                         |
| Date     | 2026-12-25                                                    |
| Scope    | PB-01–PB-17; three product consumer contracts                 |
| Target   | Local Kubernetes; portable across supported host environments |

## 1. Scope and requirements

The platform is infrastructure, not a fourth product. One distribution is shared by all three owners. Local Kubernetes is the assessed deployment; the platform is not tied to a particular host specification. The mandatory and optional resource acceptance profiles are defined in §10. Day 5 design review, Day 8 platform v1, Day 10 integrated skeletons, Day 15 shared eval baselines and Day 20 final demos apply. The 80-hour individual budget includes approximately 24 hours of platform work. No SRS change is proposed. PB-17 cloud deployment is Could; no HA/multi-cluster or shared identity service is planned.

## 2. Topology and responsibility

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 30, "rankSpacing": 48}}}%%
flowchart TB
  U["Operator or browser"]
  L["Lumen web / API / worker"]
  F["Folio web / API / worker"]
  S["Sentinel shop / agent / console"]
  U --> L & F & S
  L --> C["Shared platform contracts"]
  F --> C
  S --> C
  C --> D["Cluster and delivery"]
  C --> O["Observability and evaluation"]
  C --> B["Shared backing services"]
  D --> A["Helm / CI / Argo CD / rollback"]
  O --> T["OTel / metrics / logs / alerts / eval"]
  B --> P["PostgreSQL + pgvector / RabbitMQ / MinIO / KEDA"]
  B --> G["LLM gateway and budget admission"]
  G --> M["Approved model providers"]
  %% Ownership colors match Lumen in light and dark themes.
  classDef product fill:#17405c,stroke:#63b3ed,color:#ffffff;
  classDef platform fill:#344538,stroke:#8dcc92,color:#ffffff;
  classDef external fill:#42454c,stroke:#a0a7b2,color:#ffffff;
  classDef control fill:#48385c,stroke:#c5a5ed,color:#ffffff;
  class L,F,S product;
  class D,O,B,A,T,P,G platform;
  class C control;
  class U,M external;
```

The shared-contract node denotes a logical interface boundary, not a new proxy or service. Sentinel does not require a MinIO bucket; concrete connections are shown in the detailed component designs. Folio leads delivery; Sentinel leads observability; Lumen leads shared services. Shared provider changes live only here. Each product owns migrations, job semantics, authorization, prompts, scoring and UI. Platform config owns service provisioning and model admission. A versioned contract and sample project registry are approved together before consumers integrate. A product can use ephemeral test dependencies or deterministic adapters before G2; no production service forks, no direct model API calls, no simulated acceptance.

## 3. Technology selections

| Area          | Proposal                                                                                    | Verification before approval                                               |
| ------------- | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Kubernetes    | k3d/k3s with enforced NetworkPolicy, Kubernetes >=1.30 subject to current supported release | deny/allow probes; Windows/WSL and Linux fresh clone                       |
| Delivery      | Helm library, Argo CD, SHA-tagged registry images, sealed secrets                           | template/render, actual reconciliation and rollback                        |
| Database      | Single local PostgreSQL with pgvector; StatefulSet and PVC                                  | roles, pgvector, persistence, memory, pool limits                          |
| Broker        | RabbitMQ durable classic queues on single persistent node initially                         | confirms, crash/redelivery, DLQ, memory; quorum not assumed HA on one node |
| Storage       | MinIO, pinned reviewed build and PVC                                                        | licensing/build/security review, signed POST limits, CORS and persistence  |
| Scaling       | KEDA RabbitMQ scaler                                                                        | authentication, backlog, scale back, resource budgets                      |
| Model gateway | LiteLLM behind persistent atomic admission guard; native substitute only if proven          | actual provider/feature matrix, quota/concurrency/restart tests            |
| Telemetry     | OTel Collector, Prometheus, Loki, Grafana, Alertmanager                                     | request ID, dashboards by labels, routed alerts, resource footprint        |
| Traces        | OTel and optional trace backend after Musts                                                 | PB-11 Should                                                               |
| Eval          | JSON schema `eval-result/v1`, authenticated ingestion, persistent history                   | consumer contract fixtures and all three dashboard views                   |

Select maintained images and review exact versions, digests, licenses, dependencies and known CVEs in implementation issues. A single broker, DB and storage instance are appropriate for the baseline deployment; they do not constitute HA.

### 3.1 Selection status and compatibility

The direction agreed by the Lumen owner is local PostgreSQL, RabbitMQ, MinIO, KEDA and a configurable LiteLLM-based gateway, with shared Helm/GitOps and observability. This is not equivalent to joint approval of a pinned release. Each component lead records the image digest, license, release support, dependency scan, compatibility test and rollback plan before adopting an artifact. Adoption requires the recorded compatibility and security review.

| Consumer | Product stack                                       | Platform capabilities required                                                                                          |
| -------- | --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Lumen    | Next.js/TypeScript, FastAPI, SQLAlchemy/psycopg 3   | pgvector, sessions/ACLs, queue, private uploads, batch embeddings, streaming, KEDA, eval history                        |
| Folio    | React/Vite, NestJS, Prisma                          | PostgreSQL, private PDF/PNG/JPEG originals, two extraction tiers, queue recovery, CI eval allowance, structured outputs |
| Sentinel | React/Vite, Python/FastAPI, asyncpg/SQLAlchemy, MCP | Four isolated databases, two queues, tool calls, read-only logs/metrics/history, alerts, scoped rollback                |

The three applications need not use the same ORM, language, frontend framework or authentication design. No shared identity provider is introduced. Details: [shared services](shared-services.md), [cluster and delivery](cluster-delivery.md), [observability](observability.md), [contracts](contracts.md).

## 4. Namespace, connectivity and security

Proposed namespaces: `platform-system` (delivery), `platform-services` (DB, broker, storage, gateway, KEDA as appropriate), `platform-observability`, `lumen`, `folio`, `shop`, `sentinel`, `sentinel-chaos`. All product namespaces carry registry project labels. Enforce default-deny ingress/egress with explicit DNS, service dependencies, metrics/log collection and authorized ingress. Only gateway may access upstream models; isolate Sentinel ground truth from agents and logs/query tools. A NetworkPolicy alone cannot enforce database-level grants; both are required. Browser-facing Lumen upload ingress is limited to signed staging operations, while final originals remain private. SSE ingress must disable buffering and support long-lived requests. Gateway, broker and DB admin endpoints are not publicly exposed. CI uses narrowly scoped trusted jobs or controlled self-hosted runners; no privileged secrets on untrusted PR code. Approved eval caller needs only a project/CI gateway credential, not upstream provider secrets.

### 4.1 Deployment topology

Blue = product; green = shared platform; gray = outside the cluster. Persistent volumes are disk, not memory allocations.

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 30, "rankSpacing": 48}}}%%
flowchart TB
  HOST["Host environment / Docker / WSL or Linux"]
  B["Browser / operator"]
  subgraph CL["Local Kubernetes cluster"]
    I["TLS ingress"]
    subgraph AP["Product namespaces"]
      WEB["Web / APIs"]
      WK["Workers"]
      AG["Sentinel agent and isolated shop"]
    end
    subgraph SV["platform-services"]
      PG[("PostgreSQL")]
      MQ["RabbitMQ"]
      S3[("MinIO")]
      GW["Gateway"]
      SC["KEDA"]
    end
    subgraph OPS["Delivery and observability"]
      AR["Argo CD"]
      OT["OTel / Grafana / alerts"]
    end
    PV[("Separate PVCs for stateful services")]
    PG --> PV
    MQ --> PV
    S3 --> PV
    I --> WEB
    I --> S3
    WEB --> PG
    WEB --> S3
    WK --> MQ
    WK --> PG
    WK --> S3
    WK --> GW
    AG --> GW
    SC --> MQ
    AR -. reconcile .-> AP
    AP -. telemetry .-> OT
  end
  B --> I
  HOST --- CL
  GW --> UP["Approved upstream models"]
  %% Ownership colors match Lumen in light and dark themes.
  classDef product fill:#17405c,stroke:#63b3ed,color:#ffffff;
  classDef platform fill:#344538,stroke:#8dcc92,color:#ffffff;
  classDef external fill:#42454c,stroke:#a0a7b2,color:#ffffff;
  classDef control fill:#48385c,stroke:#c5a5ed,color:#ffffff;
  classDef pending fill:#594323,stroke:#e5b66a,color:#ffffff;
  classDef failed fill:#632b37,stroke:#f09aa9,color:#ffffff;
  class WEB,WK,AG product;
  class I,PG,MQ,S3,GW,SC,AR,OT,PV platform;
  class HOST,B,UP external;
```

### 4.2 Trust boundaries

| Source            | Allowed destination                                                                          | Explicitly denied                                                               |
| ----------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Browser           | Product API/UI and exact signed staging upload operations                                    | Database, broker management, final-key writes, gateway admin                    |
| Product workloads | Assigned DB roles, own queue/vhost/bucket, gateway project API, required telemetry endpoints | Other product resources, upstream providers, cluster admin                      |
| Sentinel MCP      | Scoped read APIs for metrics, logs, Kubernetes, deploy history                               | Chaos namespace/DB/logs, Secret reads, deployment mutations                     |
| Rollback executor | Named rollback request create/get/watch, Sentinel action state                               | Git credentials, arbitrary deployments or pod mutation                          |
| Gateway           | Approved provider endpoints, own DB, telemetry                                               | Other product DBs/buckets, arbitrary URL forwarding                             |
| Trusted CI        | Registry, constrained desired-state writer, scoped eval gateway route                        | Provider secrets, arbitrary cluster access, untrusted PR execution with secrets |

NetworkPolicy enforcement must be verified on the actual CNI. Use namespace and pod selectors; isolate DNS and provider egress with explicit egress mechanism and host allow-list. Native Kubernetes NetworkPolicy cannot enforce arbitrary DNS-name rules. Test denied paths with actual connections, not only rendered YAML. [Security and testing](engineering-standards.md) defines negative tests.

## 5. Shared database and stateful services

Use a single local Postgres server with pgvector and a dedicated persistent volume, not Neon for the assessed deployment. Lumen NFR-07 prohibits document text leaving the cluster except through the model gateway; external Postgres would transmit chunks via SQL. PB-12 specifies config-provisioned databases; use `lumen`, `folio`, `sentinel`, `orders`, `payments`, `chaos`, plus private gateway/observability service databases if needed. Revoke PUBLIC CONNECT and unnecessary schema grants, isolate owners/migrations/runtime roles. Lumen retrieval role is nonowner without BYPASSRLS; Sentinel chaos role cannot be used by other services. Ensure read-only tools cannot reach truth through telemetry or database access. Sentinel R-4 requests >=200 max_connections; that is not PB-03. Test it with capped actual pools and headroom; avoid global server exhaustion during app-pool fault injection. Use direct session connections for LISTEN/NOTIFY and migrations. Budget all pools, overflow and dedicated connections. Prefer one DB instance to multiple DB servers. Product-specific schemas/migrations stay in product repos. Gateway ledger has separate credentials and database, and must survive restarts.

Initial sizing proposal (subject to available disk and peak staging tests): 10 GiB Postgres PVC, 20 GiB MinIO PVC, 2 GiB RabbitMQ PVC; size up against corpus and actual usage, not guarantees. Lumen max batch of 300 x 20 MiB can be ~5.86 GiB originals alone, and staging plus immutable promotion can temporarily require twice that amount; measure concurrent staging, Folio and retention and allocate more disk before stress tests. PVC survives pod replacement, not necessarily cluster destruction. Bring-down preserves data by default where storage permits; explicit reset/destructive teardown documents what is removed; test backup/restore and fresh clone with generated data.

## 6. Broker, storage and autoscaling

See [contracts](contracts.md) for names, error semantics and envelope. RabbitMQ delivers at least once. Use durable messages, publisher confirms, manual ACK after durable outcome or recoverable retry/outbox; no immediate requeue loop. Product DB owns attempt/generation, failure classification and idempotency. Use durable scheduled retry outbox as initial common proposal (or tested broker TTL/DLX topology) so no delayed-message plugin is required. At five failures park durably; Folio needs visible parked messages until resolution, Lumen may reconcile valid DLQ entries into durable audit, malformed messages stay parked. Never promise exactly-once upstream calls. KEDA uses queue metric plus per-product bounds and authenticated trigger. Lumen 1–5 workers initially, one job/prefetch per worker; Sentinel 1–2 investigation workers proposed; Folio determines bounds with measured batch needs. Scaler measures backlog with explicit treatment of unacked work; shutdown drains or redelivers; quota rejection pauses/terminates visibly. Test scale and scale-down, not just chart configuration.

MinIO private `lumen-documents` and `folio-invoices` buckets with separate scoped credentials. Lumen manifest/finalization is product logic. Signed staging uploads require tested size enforcement and trusted final checksum; otherwise stream bounded via API. Originals immutable by policy/version reference. Folio owns PDF/image processing, review and extraction. No Sentinel bucket required. No external object store in assessed Lumen deployment.

## 7. Model gateway

Stable purpose aliases decouple clients from providers. Administrator updates allowlisted route catalog using reviewed Git configuration; provider/model IDs, credentials, capabilities, price, limits and revision are recorded. OpenAI-compatible chat and embeddings are the baseline interface; images/tool calls/structured outputs need verified provider support. Provider keys only inside gateway. Never accept arbitrary base URL or unrestricted wildcard model selection from product calls. Use OpenRouter, direct Gemini/OpenAI/Anthropic, optional Ollama, or other approved routes without product code changes. Not all providers have embeddings. For Lumen, embeddings are versioned and cannot silently fail over to a different vector space. A new embedding route requires controlled reindex and atomic activation; generation routes may change with eval regression review. Folio semantic tier escalation stays product code; Sentinel tool authorization stays product code. See [gateway contracts](contracts.md#4-model-gateway).

Per-project credentials, daily UTC budgets (proposed), feature reporting, separate Folio CI allowance and request/token limits even for free models. Budget policy must reject exhausted requests before upstream dispatch; conservatively reserve bounded costs across concurrent requests, reconcile actual usage including retries/cancellation/stream interruption, fail closed on unknown cost or ledger failure, persist through restarts. Verify pinned LiteLLM first; if it cannot meet the contract add a minimal admission guard within the gateway boundary. Do not automatically assume a paid feature or `max_budget` alone is sufficient. Avoid automatic paid fallback from free routes; require explicit policy approval. Only gateway can reach approved provider endpoints. Do not log prompts, raw docs, secrets or agent truth.

## 8. Delivery and rollback

Folio owns one-command up/down with version-pinned dependencies and GitOps bootstrap. A shared Helm library sets probes, limits, labels and scraping; application charts pass values. Reusable CI lints/tests/scans/builds, tags by full commit SHA and produces desired-state Git updates through trusted credentials. Do not deploy straight from image registry or CI kubectl. Argo CD reconciles desired state; proposed Sentinel 30-second polling/refresh must be measured. Rollback restores previous release pointer in Git, checks expected live image/revision, serializes per app, preserves history and waits Synced/Healthy. Use proposed `RollbackRequest` and read-only history API from Sentinel R-1; constrain allowed application targets via registry and admission, not just RBAC verbs. Controller alone has narrowly scoped GitOps write credential. Revert application image, not data migrations; migrations must be backward compatible or require documented recovery. No autonomous rollback from AI.

## 9. Observability and eval

Sentinel owns standard telemetry helper/contracts, OTel collection, Prometheus, Loki, Grafana dashboards and Alertmanager. Use common project/service/namespace labels; request ID correlation in logs, bounded metric cardinality, no document content. HTTP rate/errors/latency and CPU/memory standard dashboard per service, generated/discovered without editing; product-specific queue/worker/gateway/eval metrics as appropriate. Alerts use registry labels and authenticated project-specific destinations, repeat-safe handling. For Sentinel, verify actual fault-to-alert <=3 minutes for all Must types; candidate scrape/eval intervals 15s and group_wait 10s are proposals from Sentinel, not guaranteed. Keep chaos truth out of accessible logs/metrics and query scope. Shared eval history records dataset, prompt/model/config/commit revisions, metrics with units and denominators, run status and evidence refs; immutable runs, authenticated ingestion, no raw sensitive context. A shared schema is approved by all consumers; do not create three incompatible formats.

## 10. Resource plan and acceptance

Budget RAM for OS/WSL/Docker, Kubernetes/control plane, observability, Postgres/broker/MinIO/KEDA/gateway and one product at peak. Establish requests/limits and measure real RSS/working set; do not infer capacity from limits alone. Sentinel proposes 2.5 GB product budget and 1.9 GB observability, not measured values. Keep optional trace backend and local model inference off by default. If Ollama runs on host, include its RAM/VRAM and enforce access only via gateway; large models are not the baseline. **PB-02 (Must):** The platform plus any one project runs on a laptop with 16 GB of RAM. **PB-03 (Should):** The platform plus all three projects runs on one 16 GB machine, for cross-demos. Verify each product independently on the mandatory reference profile; attempt the combined profile only after Must evidence. These are acceptance targets, not deployment limits or a fixed hardware dependency. Larger supported hosts may use the same architecture with adjusted resource budgets. Load tests include 300 typical docs in 15 min, Folio 50 invoices with worker killed, and Sentinel 5–20 rps with isolated pool fault. Exact storage, throughput, pricing and model capacity are measured, not promised.

### 10.1 Initial resource envelope

This illustrative planning envelope in GiB is for the PB-02 reference host, not a measurement, a guaranteed fit, or a universal deployment limit. Check actual usable physical memory, WSL VM and container overhead without double counting.

| Category                               | Peak planning allowance | Verification                                   |
| -------------------------------------- | ----------------------: | ---------------------------------------------- |
| Host OS, IDE, WSL/Docker overhead      |                     4.0 | Host working set / VM usage                    |
| Cluster and delivery                   |                     1.5 | Control plane, ingress, Argo CD                |
| Shared database, broker, storage, KEDA |                     2.0 | Pod working set, connection / queue peaks      |
| Gateway                                |                    0.75 | Streaming, concurrency, ledger client          |
| Observability and eval                 |                     1.9 | Bounded retention and label cardinality        |
| One active product                     |                     3.0 | Include all worker replicas and UI             |
| Headroom                               |                    2.85 | Host pressure, page cache, burst               |
| Total                                  |                    16.0 | Measure each active-product profile separately |

The Sentinel 2.5 GB product request and the platform observability allocation remain estimates. All-products profile is a separate Should experiment, not a prerequisite for the Must single-product profile. Adjust resource requests, limits and concurrency from the development runs. Initial PostgreSQL sizing and connection pools are in [shared services](shared-services.md#2-postgresql). Measure disk space before bulk ingest; no cloud fallback that changes the Lumen data boundary.

### 10.2 Cross-project acceptance and error budget

| Product  | Minimum integrated evidence                                                                                        | Threshold or invariant                                                                                                                             |
| -------- | ------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lumen    | One G2 real indexed document and scoped cited answer; frozen golden/leak suites; 300-document acceptance           | Zero leaks; recall@5 ≥80% baseline; faithfulness ≥90% baseline; median TTFT ≤3s; 300 typical documents ≤15 min; mean cost ≤$0.03 baseline          |
| Folio    | G2 real invoice with durable status; 50 invoices with killed worker; 60 labelled invoices and 20-invoice CI subset | Zero duplicates/losses; field accuracy ≥95% baseline; straight-through ≥70% baseline; median ≤30s; mean cost ≤$0.02 baseline; CI ≤10min and ≤$0.50 |
| Sentinel | G2 actual fault/alert/incident; at least 8 scenarios with real tools; approval and rollback                        | Each Must fault alert ≤3min; median finding ≤3min; ≥6/8 correct baseline; mean ≤$0.25 baseline; read-only tools and no secret leakage              |

Targets marked baseline remain unchanged and are reviewed with the team after the first eval run on Day 15. Platform tests do not replace product acceptance. No baseline tuning before dataset freeze; retain exact corpus/model/config/commit identity. If capacity or budget fails, document actual evidence and remove optional scope first, never reduce a Must.

## 11. Decision records (proposed)

| ADR   | Decision                                         | Rejected alternative                                   | Consequence                                           |
| ----- | ------------------------------------------------ | ------------------------------------------------------ | ----------------------------------------------------- |
| P-001 | In-cluster PG + PVC, isolated DB/roles           | Neon as assessed DB                                    | Local data boundary; maintain disk/backup/pool limits |
| P-002 | One durable RabbitMQ, product outbox/idempotency | Per-product broker or broker-only exactly once         | Crash tests and durable retries needed                |
| P-003 | Private MinIO + PVC                              | Public buckets or remote object storage                | Signed staging/fallback verification                  |
| P-004 | Gateway with explicit model aliases              | Hardcoded single provider or unrestricted pass-through | Catalog review and capability tests; eval pinning     |
| P-005 | Persistent, concurrency-safe budget admission    | Post-call spend check only                             | Spike needed; bounded request costs; fail closed      |
| P-006 | Shared Helm + GitOps + scoped rollback           | Direct kubectl deployment/AI Git credential            | Shared release format, safe migration policy          |
| P-007 | OTel, central alerts and eval schema             | Product-specific monitoring stacks                     | Contract fixtures and least privilege                 |
| P-008 | Local contract-first parallel implementation     | Wait for all products to finish                        | G2 real platform integration required                 |

### 11.1 Detailed decision records

The following eight proposed records form part of the initial architecture. Their IDs remain stable for traceability. Joint peer approval remains pending; extract separate ADR files only when the reviewed baseline or later changes warrant them.

#### P-001: In-cluster PostgreSQL and isolated roles

**Status:** Proposed for joint review (owner direction agreed where applicable).\
**Owner:** @ishara-dhanushan\
**Reviewers:** Both other platform members.\
**Requirements:** PB-12, Lumen NFR-07, Sentinel R-4.

**Context**

The three products require isolated databases within the shared platform. Neon sends Lumen chunks outside cluster, adds quota/network dependence; multiple servers duplicate resources.

**Decision**

One PostgreSQL + pgvector StatefulSet and PVC; isolated databases and least-privilege migration/runtime roles.

**Alternatives considered**

- **Selected:** One PostgreSQL + pgvector StatefulSet and PVC; isolated databases and least-privilege migration/runtime roles.
- **Rejected:** Neon or one DB server per product. Neon sends Lumen chunks outside cluster, adds quota/network dependence; multiple servers duplicate resources.

**Consequences and risks**

Local maintenance, backups and pool sizing are required. Six product databases across the cohort (four Sentinel, one each Lumen/Folio); >=200 connection request subject to tests.

**Verification and review**

PLT-08: test real role/extension, cross-DB denial, restart, backup/restore and connection budget.

Review at G1; record actual feedback, exact adopted release/configuration, unresolved actions and due gate. Do not mark accepted until approved.

See [consumer contracts](contracts.md).

#### P-002: Durable RabbitMQ and product idempotency

**Status:** Proposed for joint review (owner direction agreed where applicable).\
**Owner:** @ishara-dhanushan\
**Reviewers:** Both other platform members.\
**Requirements:** PB-12, Folio FR-RL-01–03, Lumen FR-IN-02–04, Sentinel R-5.

**Context**

Shared asynchronous workloads require durable delivery and isolation. Broker can redeliver; exactly once external calls not guaranteed. Product database owns fencing and durable effects.

**Decision**

Durable shared broker, scoped vhosts and confirms, scheduled product outbox, five failed deliveries and durable parking.

**Alternatives considered**

- **Selected:** Durable shared broker, scoped vhosts and confirms, scheduled product outbox, five failed deliveries and durable parking.
- **Rejected:** Broker-only exactly once or three separate brokers. Broker can redeliver; exactly once external calls not guaranteed. Product database owns fencing and durable effects.

**Consequences and risks**

Requires explicit retries/parking reconciliation and process-crash tests; single node not HA.

**Verification and review**

PLT-09: kill before/after commit and ACK, duplicate publish, fifth failed delivery, cross-vhost denial and persistent restart.

Review at G1; record actual feedback, exact adopted release/configuration, unresolved actions and due gate. Do not mark accepted until approved.

See [consumer contracts](contracts.md).

#### P-003: Private MinIO and bounded uploads

**Status:** Proposed for joint review (owner direction agreed where applicable).\
**Owner:** @ishara-dhanushan\
**Reviewers:** Both other platform members.\
**Requirements:** PB-12, Lumen FR-IN-01 and NFR-07, Folio FR-IN-01.

**Context**

Lumen and Folio require protected original documents. Public/remote routes break confidentiality or data locality; client mutable original breaks hash guarantee.

**Decision**

Private buckets and separate PVC; bounded API streaming for the initial integration; signed staging only if tested. MinIO source build is a conditional candidate; reject unsafe or noncompliant build.

**Alternatives considered**

- **Selected:** Private buckets and separate PVC; bounded API streaming for the initial integration; signed staging only if tested. MinIO source build is a conditional candidate; reject unsafe or noncompliant build.
- **Rejected:** Public buckets, arbitrary signed writes to final keys, external object storage. Public/remote routes break confidentiality or data locality; client mutable original breaks hash guarantee.

**Consequences and risks**

Validate build/license, ingress/CORS/size, persistence; product owns manifests and finalization.

**Verification and review**

PLT-10: browser staging and API fallback, anonymous/cross-project denial, overwrite and PVC tests.

Review at G1; record actual feedback, exact adopted release/configuration, unresolved actions and due gate. Do not mark accepted until approved.

See [consumer contracts](contracts.md).

#### P-004: Provider-independent versioned gateway routes

**Status:** Proposed for joint review (owner direction agreed where applicable).\
**Owner:** @ishara-dhanushan\
**Reviewers:** Both other platform members.\
**Requirements:** PB-14, PB-08, Lumen NFR-07, Folio FR-EX-04, Sentinel FR-AG-02/07.

**Context**

The products require different model capabilities. Hardcoding impedes model evaluation and switch; unrestricted selection bypasses budget, data and allow-list.

**Decision**

LiteLLM OpenAI-compatible gateway, approved project-specific aliases and exact model revisions; configurable provider selection.

**Alternatives considered**

- **Selected:** LiteLLM OpenAI-compatible gateway, approved project-specific aliases and exact model revisions; configurable provider selection.
- **Rejected:** Fixed provider hardcoded into apps or unrestricted user-selected provider. Hardcoding impedes model evaluation and switch; unrestricted selection bypasses budget, data and allow-list.

**Consequences and risks**

Verify adapter capabilities, pricing and actual release; no silent embedding-space switch or paid fallback.

**Verification and review**

PLT-12: project key, forbidden alias/feature, actual embedding/stream/tool/schema smoke, route switch and no direct egress.

Review at G1; record actual feedback, exact adopted release/configuration, unresolved actions and due gate. Do not mark accepted until approved.

See [consumer contracts](contracts.md).

#### P-005: Persistent atomic budget admission

**Status:** Proposed for joint review (owner direction agreed where applicable).\
**Owner:** @ishara-dhanushan\
**Reviewers:** Both other platform members.\
**Requirements:** PB-14, Folio CI allowance, Sentinel R-6.

**Context**

All model calls share one controlled gateway. Concurrent calls can overspend; timeout and stream cancellation can still incur cost.

**Decision**

Atomic pre-dispatch cost and quota reservation with an internal guard by default; native LiteLLM only if equivalently proven and license-compatible.

**Alternatives considered**

- **Selected:** Atomic pre-dispatch cost and quota reservation with an internal guard by default; native LiteLLM only if equivalently proven and license-compatible.
- **Rejected:** Check spent counter only after upstream call. Concurrent calls can overspend; timeout and stream cancellation can still incur cost.

**Consequences and risks**

Use bounded estimates, durable state, uncertain-charge reconciliation, explicit UTC boundary and limits even for zero price.

**Verification and review**

PLT-13: concurrent admission, budget exhaustion, retry/cancel/restart/rollover and no provider call on denial.

Review at G1; record actual feedback, exact adopted release/configuration, unresolved actions and due gate. Do not mark accepted until approved.

See [consumer contracts](contracts.md).

#### P-006: One Helm library, GitOps and scoped rollback

**Status:** Proposed for joint review (owner direction agreed where applicable).\
**Owner:** @IsuruKRanasundara\
**Reviewers:** Both other platform members.\
**Requirements:** PB-04–08, Sentinel NFR-04 and R-1.

**Context**

All product and platform releases must follow the same delivery contract. Direct changes drift from Git and violate least privilege.

**Decision**

Shared thin charts, reusable CI and SHA release pointer; Argo CD; narrow rollback request and history.

**Alternatives considered**

- **Selected:** Shared thin charts, reusable CI and SHA release pointer; Argo CD; narrow rollback request and history.
- **Rejected:** Direct kubectl deploy or agent with Git/deployment credentials. Direct changes drift from Git and violate least privilege.

**Consequences and risks**

Registry/admission and controller need real permission and stale revision tests; image rollback does not revert DB.

**Verification and review**

PLT-05–07: template all stacks, CI checks, actual reconcile and scoped rollback/history.

Review at G1; record actual feedback, exact adopted release/configuration, unresolved actions and due gate. Do not mark accepted until approved.

See [consumer contracts](contracts.md).

#### P-007: Common telemetry, routing and evaluation

**Status:** Proposed for joint review (owner direction agreed where applicable).\
**Owner:** @NadeeshaMedagama\
**Reviewers:** Both other platform members.\
**Requirements:** PB-09/10/15; PB-11 Should.

**Context**

All three products require common operational evidence. Duplicate resource use and inconsistent measurements prevent comparison and alert routing.

**Decision**

Shared OTel, metrics/logs/dashboard, project alert routing, eval-result/v1 existing schema and durable history.

**Alternatives considered**

- **Selected:** Shared OTel, metrics/logs/dashboard, project alert routing, eval-result/v1 existing schema and durable history.
- **Rejected:** Independent dashboards and incompatible result formats. Duplicate resource use and inconsistent measurements prevent comparison and alert routing.

**Consequences and risks**

Central query paths require explicit isolation and redaction; no truth in Sentinel accessible data.

**Verification and review**

PLT-14–16: service discovery, routing/auth/fault timing, all three reports and scoped history.

Review at G1; record actual feedback, exact adopted release/configuration, unresolved actions and due gate. Do not mark accepted until approved.

See [consumer contracts](contracts.md).

#### P-008: Contract-first parallel platform and products

**Status:** Proposed for joint review (owner direction agreed where applicable).\
**Owner:** @ishara-dhanushan\
**Reviewers:** Both other platform members.\
**Requirements:** PB-01–17, shared baseline §§4–6.

**Context**

Product and platform work must remain independently maintainable. G2 requires deployed platform and G3 shared history; duplicated providers create integration drift.

**Decision**

Define shared contracts in separate repo at G1, build platform v1 by Day 8; products develop local test slices concurrently.

**Alternatives considered**

- **Selected:** Define shared contracts in separate repo at G1, build platform v1 by Day 8; products develop local test slices concurrently.
- **Rejected:** Finish all products first or duplicate provider services inside each. G2 requires deployed platform and G3 shared history; duplicated providers create integration drift.

**Consequences and risks**

Temporary fixtures only, real acceptance required. Both peers approve platform PRs; 24h allocation per member.

**Verification and review**

PLT-01–03 and PLT-17: reviewed interfaces, dependency traceability, actual shared G2/G3/G4 evidence.

Review at G1; record actual feedback, exact adopted release/configuration, unresolved actions and due gate. Do not mark accepted until approved.

See [consumer contracts](contracts.md).

### 11.2 Joint design review and integration decision register

Review gate: G1 (Day 4 written peer review and Day 5 team design review). Direction agreed by Lumen owner; new contract defaults are candidates for owner adoption and both peers’ approval. Implementation evidence pending.

#### 11.2.1 Decisions and owners

This register separates accepted direction from unresolved release/configuration choices. This repository is the authoritative source for shared platform design and contracts. Decision approval and implementation verification are tracked separately. Both other platform members approve each PR. Compare the reference architecture, if provided. Document material deviations in a reviewed ADR; do not relax SRS Musts.

| ID    | Decision / required outcome                                                                    | Responsible lead                       | Remaining action                                                                                                             | Target      | Ticket         |
| ----- | ---------------------------------------------------------------------------------------------- | -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ----------- | -------------- |
| PD-01 | One local platform, product development in parallel, dedicated Platform repo                   | All three                              | Establish repo, board, reviews; do not finish all products before platform                                                   | G1          | PLT-01–03      |
| PD-02 | Local PostgreSQL + pgvector, persistent storage and isolated roles; no Neon for Lumen          | @ishara-dhanushan                      | Candidate registry and 121/200 pool envelope; PLT-08 pin image/extension, verify actual memory, persistence and role deny    | G1/G2       | PLT-08         |
| PD-03 | Durable RabbitMQ and per-project queue/DLQ                                                     | @ishara-dhanushan                      | Classic durable queues, scoped /project vhosts and scheduled outbox selected; PLT-09 confirm crash/DLQ                       | G1/G2       | PLT-09         |
| PD-04 | Private MinIO, persistent volume, bounded signed staging or API fallback                       | @ishara-dhanushan + @IsuruKRanasundara | API-first; MinIO archived source candidate requires build/license/CVE check; immutable originals and optional signing proof  | G1/G2       | PLT-10         |
| PD-05 | KEDA authenticated queue scaling                                                               | @ishara-dhanushan                      | Candidate target 1 ready, 15s poll/60s stabilization; Lumen 1–5, Sentinel 1–2, Folio proposed 1–2; verify capacity           | G2/G4       | PLT-11         |
| PD-06 | Provider-independent LiteLLM-based gateway, stable approved aliases                            | @ishara-dhanushan                      | LiteLLM v1.115.1 spike candidate; exact tag/license/digest and route capabilities/price/egress still to verify               | G1/G2       | PLT-12         |
| PD-07 | Strict project daily budget, separate Folio CI allowance, per-feature usage, free-route quotas | @ishara-dhanushan                      | UTC, atomic guard default, scoped CI/provider quotas; prove native only if equivalent; approve actual caps/prices            | G1/G2/G3    | PLT-13         |
| PD-08 | Lumen embedding identity pinned; controlled replacement index before activation                | @ishara-dhanushan                      | Agree actual embedding model/revision, dimensions, tokenizer/preprocessing, TPM and throughput with gateway                  | G2/G3       | PLT-12, LUM-07 |
| PD-09 | Folio tier 1/2 structured/multimodal and CI gate                                               | @IsuruKRanasundara + @ishara-dhanushan | ADR-006 PNG data URL envelope; verify 10 images/45 MiB both tiers, CI cap and delivery access                                | G1/G3       | PLT-06, 12, 13 |
| PD-10 | Sentinel tool-calling agent and model usage; no model-controlled mutation                      | @NadeeshaMedagama + @ishara-dhanushan  | X-LLM-Feature, typed errors, cost metadata and scoped budget/usage candidate; actual tools/model/cost and consumer migration | G1/G3       | PLT-12/13      |
| PD-11 | k3d/k3s candidate local distribution, actual CNI enforcement, reproducible lifecycle           | @IsuruKRanasundara                     | Pin supported version >=1.30 per Sentinel request, test Windows/Linux, storage retention, namespace/policy/egress            | G1/G2       | PLT-04         |
| PD-12 | Shared Helm library and reusable CI                                                            | @IsuruKRanasundara                     | Agree OCI coordinates, values schema, probes/metrics, SHA/digest, runner, branch protection                                  | G1/G2       | PLT-05/06      |
| PD-13 | Argo CD GitOps and scoped rollback/history                                                     | @IsuruKRanasundara                     | Align exact Sentinel resource/API schema, admission, history, Git authority and 30s reconciliation request; verify live      | G1/G2/G4    | PLT-07         |
| PD-14 | Sealed secrets or reviewed equivalent; provider key only gateway                               | @IsuruKRanasundara                     | Bootstrap recovery/rotation, per-project secret refs and actual deny tests                                                   | G1/G2       | PLT-04/07/12   |
| PD-15 | Standard OTel metrics/logs and automatically discovered dashboard                              | @NadeeshaMedagama                      | Confirm separately referenced Observability design; agree metric names, labels, retention, scoped query/privacy              | G1/G2       | PLT-14         |
| PD-16 | Authenticated project-labelled alerts                                                          | @NadeeshaMedagama                      | Agree exact registered webhook URLs/auth/payload; test each route and Sentinel <=180s                                        | G1/G2/G4    | PLT-15         |
| PD-17 | Existing `eval-result/v1` root shape, shared durable history                                   | @NadeeshaMedagama                      | Confirm schema/fixtures and metric units, metadata, auth/replay and data store; publish actual three runs                    | G1/G3       | PLT-16         |
| PD-18 | Mandatory PB-02 reference profile; optional PB-03 combined profile                             | All three                              | Measure actual host/VM/pod/DB/queue/usage peak, freeze release; optional PB-03 separate                                      | G4          | PLT-17/18      |
| PD-19 | Optional tracing, timed golden path and managed cloud                                          | Component leads                        | Review only after Musts; separate optional effort, no unauthorized cloud spend                                               | G4 optional | PLT-19–21      |

#### 11.2.2 Interface handoff by owner

| Provider        | Consumer    | Required handoff                                                                                                                                                              | Consumer verification                                                            |
| --------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Shared services | Lumen       | `lumen` isolated roles and pgvector; private `lumen-documents`; `lumen.ingestion`/DLQ; min 1 max 5; embedding/chat aliases and cost/feature/errors                            | LUM-04–11, LUM-13                                                                |
| Shared services | Folio       | `folio` isolated roles; `folio-invoices`; `folio.invoices`/DLQ; two-tier schema/image route, worker and CI limits                                                             | Real PDF/PNG/JPEG intake, 50 invoice recovery, labelled set and CI gate          |
| Shared services | Sentinel    | `orders`, `payments`, `sentinel`, `chaos`; 200 connection request measured; `sentinel.investigations`/`sentinel.actions` + DLQs; scoped agent/judge aliases and feature/usage | Isolated ground truth, pool fault, tool calls, durable queue and approved action |
| Delivery        | All         | Cluster bring-up, namespace/security/secret refs, OCI library and workflow version, GitOps release pointers/history                                                           | Each product's G2 deploy, G4 rollback smoke                                      |
| Delivery        | Lumen/Folio | TLS/ingress, streaming and bounded staging support; protected CI runner/route                                                                                                 | Lumen unbuffered SSE and upload; Folio real CI gate                              |
| Delivery        | Sentinel    | Scoped RollbackRequest and history API; actual CNI; Argo latency                                                                                                              | Responder approval, denied forbidden target, known-good rollback                 |
| Observability   | All         | OTLP config, metric/log names/labels, dashboard, registered alerts, eval schema/auth/store                                                                                    | All three standard dashboards, real routes and eval history                      |
| Observability   | Sentinel    | Scoped read-only metrics/logs query and alert v4, no chaos source                                                                                                             | All Must faults alert in <=3 min; read-only and redacted evidence                |

#### 11.2.3 Review evidence register

Record each review with its PR or meeting reference, date, reviewer, affected decision or ADR, finding, disposition, owner and target gate.

| Required evidence                                                                        | Status                                 |
| ---------------------------------------------------------------------------------------- | -------------------------------------- |
| Shared-services design: written Folio and Sentinel review                                | Pending                                |
| Delivery design: written Lumen and Sentinel review                                       | Pending                                |
| Observability design: written Lumen and Folio review                                     | Pending                                |
| Product review ring: Folio reviews Lumen, Lumen reviews Sentinel, Sentinel reviews Folio | Pending actual links                   |
| Day 5 team review of platform designs                                                    | Pending                                |
| Reference architecture comparison and resulting decisions                                | Not supplied; comparison not performed |
| Exact pinned release, capability/security and budget-concurrency probes                  | Pending implementation evidence        |
| G2/G3/G4 actual integrated tests                                                         | Pending                                |

At the written peer/team G1 review, freeze the contract revision or record an explicit unresolved decision with owner/due gate. Do not mark a Must met based on documents alone. No provider call with money or private data without approval. For a slipped gate, remove Should/Could work before Musts and reallocate capacity with the team. Link decision records and product traceability to the corresponding platform issues and pull requests.

#### 11.2.4 PLT-01 technical review and disposition (2026-12-25)

Reviewed original 14 Nov SRSs and platform baseline, Dec 7 cross-project review, Lumen feature/01-design-review c205086eb4c040e3f0dea40f92dac679896af37b, Platform candidate base a26c91c385efe0c814757a5d7ad3fbb0045e390f, Folio develop a4e3a46f9c1850443db648bd79b7686729c79375 including ADR-006, and Sentinel chore/initial-import 0013dd65324636fcb79b63b5a9d3c46c53c0b522. Scope is shared backing services; product fixes belong to owners. This is AI-assisted technical review preparation, not human approval.

| Prior finding / source        | Candidate disposition                                                                                                                           | Evidence owner/gate                       |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| PLT-R01 registry / PB-12      | Versioned names, isolated DB/roles/vhosts/buckets; examples and fixtures in contracts                                                           | Ishara / PLT-08/09/10 G2                  |
| PLT-R02 / R03 PB-14           | Exact release candidate and doc-only license review; guard default + quota, price, usage and denial contract; actual model/budget/price unknown | Ishara / PLT-12/13 before real traffic    |
| PLT-R04 Folio CI              | Separate scoped key, CI cap nested under project; trusted isolated execution route, no untrusted PR secrets                                     | Isuru / PLT-02/06; Ishara / PLT-13, G2/G3 |
| PLT-R05 rollback              | Isuru/Nadeesha must bind exact approved action, revision/GitOps pointer and reject unauthorized/stale request                                   | PLT-02/07 G1/G4                           |
| PLT-R06 eval                  | Preserve Sentinel-compatible root schema; observability lead owns fixtures and denominators                                                     | Nadeesha / PLT-03/16 G1/G3                |
| PLT-R07 queue                 | Durable classic queue, stable envelope ID, five failures, outbox-confirmed retry and parking, crash recovery                                    | Ishara / PLT-09, product owners G2        |
| PLT-R08 DB / Sentinel R-4     | Six product DBs; isolated roles, candidate 121 of 200 slots; memory and independent pool-fault proof                                            | Ishara / PLT-08/17 G2/G4                  |
| PLT-R09 capacity              | Minimal single-instance mandatory profile, bounded KEDA settings; optional combined PB-03 separate                                              | All / PLT-11/17 G4                        |
| PLT-R10/R11 telemetry/network | OTLP language-neutral; actual network/role deny tests; PLT-02/03 own implementation contracts                                                   | Isuru/Nadeesha / PLT-04/14/15 G2          |
| PLT-R12/R13                   | Guard 4–6h estimate; timebox/reallocate with team if needed; no live deploy required for G1                                                     | All / PLT-13 and team G1/G2               |
| Folio ADR-006 / FR-EX-04      | Same bounded ordered image input for both tiers, stronger retry in product; validate both models and 45 MiB body                                | Isuru + Ishara / PLT-12 G2                |
| Sentinel R-5/R-6              | Two queues, one actions executor; model header/cost/preflight contract; product must fix outbox and stale claims, unknown usage and 429 mapping | Nadeesha + Ishara / PLT-09/12/13 G2       |

| Acceptance check | Review result / pending evidence                                                                                                                                                                      |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PLT-01-TC-01     | Technical design mapping prepared against baseline/SRS and consumer requests. Traceability and contracts cover PB-12/13/14; peer approval pending.                                                    |
| PLT-01-TC-02     | Source/document review and explicit implementation validation plans completed; actual build, capabilities, price and budget-concurrency probes Not run. Do not enable paid or unverified free routes. |
| PLT-01-TC-03     | Two actual peer reviews and joint approval pending. Original baseline unchanged.                                                                                                                      |

**Closure:** both Isuru and Nadeesha must approve shared interfaces (or record objections/owners/gates) and link actual PR/review. PLT-02/03 are concurrent leads' decisions, not owned by PLT-01; exact delivery/observability acceptance cannot be fabricated. Record the team G1 review and resulting design decisions. Implementation probes are prerequisites for live adoption, not evidence that G1 is deployed.

## 12. Requirement traceability and acceptance

| PB    | Priority | Primary issue(s)       | Evidence                                                        |
| ----- | -------- | ---------------------- | --------------------------------------------------------------- |
| PB-01 | Must     | PLT-04                 | Fresh clone up/down                                             |
| PB-02 | Must     | PLT-04, PLT-17         | Measured single-product 16 GB runs                              |
| PB-03 | Should   | PLT-18                 | All three concurrent, measured or documented deferral           |
| PB-04 | Must     | PLT-05                 | Shared chart consumption by all products                        |
| PB-05 | Must     | PLT-06                 | Lint/test/scan/build SHA image; Folio gate hook                 |
| PB-06 | Must     | PLT-07                 | Desired-state reconciliation                                    |
| PB-07 | Must     | PLT-07                 | One-action rollback and history, privilege tests                |
| PB-08 | Must     | PLT-04, PLT-07, PLT-12 | Secret scan and scoped access                                   |
| PB-09 | Must     | PLT-14                 | OTel standard metrics/logs + discovery dashboard                |
| PB-10 | Must     | PLT-15                 | Label-routed authenticated webhook                              |
| PB-11 | Should   | PLT-19                 | Trace evidence or documented deferral                           |
| PB-12 | Must     | PLT-08–10              | Config provisioning, persistence and cross-project deny         |
| PB-13 | Must     | PLT-11                 | Live backlog scaling                                            |
| PB-14 | Must     | PLT-12–13              | Keys, allow-list, quota, hard budget and usage evidence         |
| PB-15 | Must     | PLT-16                 | Shared schema and history of all projects                       |
| PB-16 | Should   | PLT-20                 | Timed golden path or documented deferral                        |
| PB-17 | Could    | PLT-21                 | Optional cloud IaC only if time; otherwise explicitly not built |

A separate [requirements traceability matrix](requirements-traceability.md) expands the evidence obligations and gate for all 17 PB requirements. The [implementation plan](implementation-plan.md) assigns work, the [decision register](#112-joint-design-review-and-integration-decision-register) tracks pending joint agreements, and [engineering standards](engineering-standards.md) defines merge and evidence requirements.

## 13. Sources and review status

- Shared layer: platform baseline and ways of working (2026-11-14), pp. 2–7.
- Lumen SRS pp. 2–8; [Lumen architecture](https://github.com/Triad-Weave/Lumen/blob/feature/01-design-review/docs/architecture.md).
- [Folio architecture](https://github.com/Triad-Weave/Folio/blob/develop/docs/architecture/README.md), blob db4020aafd1f4f3836f93653e6c5d058f70f2ca3; Folio SRS pp. 2–8.
- Sentinel SRS pp. 2–9; Sentinel Architecture & Build Prompt pp. 3–5, 17–18, 39–40, 47–49; [verification report](https://github.com/Triad-Weave/sentinel-incident-response-platform/blob/chore/initial-import/docs/verification-report.md). PLT-03 reconciles the Sentinel observability design and registry schema with the observability lead.
- [Neon updated free storage](https://neon.com/blog/neon-free-plan-1-gb-per-project), [LiteLLM config](https://docs.litellm.ai/docs/proxy/configs), [providers](https://docs.litellm.ai/docs/providers), [budgets](https://docs.litellm.ai/docs/proxy/users), [OpenRouter limits](https://openrouter.ai/pricing), checked 2026-12-04. Provider limits and model support change.

The Lumen owner has agreed the overall direction; this candidate revision requires peer agreement and measured implementation verification. Deployment and review evidence are tracked against the corresponding gates.
