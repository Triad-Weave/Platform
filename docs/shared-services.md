# Shared services — detailed design

| Property  | Details                                                          |
| --------- | ---------------------------------------------------------------- |
| Version   | 0.1.1                                                            |
| Lead      | @ishara-dhanushan                                                |
| Reviewers | @IsuruKRanasundara, @NadeeshaMedagama                            |
| Baseline  | PB-12, PB-13, PB-14; PB-08 and PB-02 dependencies                |
| Status    | G1 contract candidate; implementation and joint approval pending |

## 1. Responsibility and boundaries

The backing-service owner supplies config-driven instances and connection contracts, not product tables, business workflows, permissions, extraction prompts or agent tools. Use a single local cluster per development environment, with distinct namespaces, credentials and service identities. Each product consumes only registered resources. PLT-08–13 implement this design; PLT-01 settles the contract. This is the provider-side design; Lumen retains only its consumer settings and links here. Do not maintain two evolving copies.

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 30, "rankSpacing": 48}}}%%
flowchart TB
  R["Versioned project and model registry"] --> P["Idempotent provisioning"]
  P --> DB[("PostgreSQL + pgvector")]
  P --> MQ["RabbitMQ vhosts and queues"]
  P --> ST[("Private MinIO buckets")]
  P --> GW["LiteLLM gateway and admission"]
  P --> K["KEDA scalers"]
  L["Lumen"] --> DB & MQ & ST & GW
  F["Folio"] --> DB & MQ & ST & GW
  S["Sentinel"] --> DB & MQ & GW
  K --> MQ
  GW --> UP["Approved providers"]
  classDef product fill:#17405c,stroke:#63b3ed,color:#ffffff;
  classDef platform fill:#344538,stroke:#8dcc92,color:#ffffff;
  classDef external fill:#42454c,stroke:#a0a7b2,color:#ffffff;
  classDef control fill:#48385c,stroke:#c5a5ed,color:#ffffff;
  class L,F,S product;
  class P,DB,MQ,ST,GW,K platform;
  class R control;
  class UP external;
```

## 2. PostgreSQL

### 2.1 Instance, storage and connection policy

Deploy one PostgreSQL instance with pgvector in a StatefulSet, ClusterIP, dedicated persistent volume (initial 10 GiB proposal), readiness check, resource requests/limits, pinned compatible image/digest and migration-aware backups. Do not expose the port publicly. Neon is not selected: its plan quotas and external network dependency are secondary to Lumen NFR-07 (document text must not leave the cluster except through the gateway); SQL traffic containing chunks would violate that boundary. Prior discussion estimated Neon Free 1 GB storage, 100 CU-h and 5 GB transfer per project per month; these were time-sensitive figures, not a design constraint or a guarantee. Check official pricing if reconsidering. A PVC is not memory and does not imply survival of cluster deletion. Use documented volume retention, backup/restore and explicit destructive reset. Single-node persistence does not promise HA or disk failure resilience.

| Database        | Roles and grants                                                            | Product owner          |
| --------------- | --------------------------------------------------------------------------- | ---------------------- |
| `lumen`         | nonlogin owner; migration role; API, ingestion and nonowner retrieval roles | Lumen                  |
| `folio`         | owner/migration, API, worker; separate CI test DB/role where needed         | Folio                  |
| `sentinel`      | owner/migration, api, worker, actuator                                      | Sentinel               |
| `orders`        | owner/migration, orders_app                                                 | Sentinel               |
| `payments`      | owner/migration, payments_app                                               | Sentinel               |
| `chaos`         | owner/migration, chaos_rw, explicitly isolated                              | Sentinel               |
| `gateway`       | gateway migration/ledger role, no product access                            | Platform               |
| `platform_eval` | eval store migration/runtime, no product DB access                          | Platform (if selected) |

The registry grants only CONNECT for an assigned database, explicit schema USAGE and operation-specific table privileges; revoke PUBLIC CONNECT and inappropriate schema grants, set default privileges for newly migrated objects. Separate migration credentials from runtime; no superuser, role creation, cross-DB access or BYPASSRLS for products. `lumen_retrieve` must not own tables and cannot disable RLS; product migrations establish scoped policies and transaction-local context; test context reset on pooled connection reuse. For Sentinel no agent/MCP role or log source may access `chaos`. DB initialization Jobs can be retried safely: validate config, create missing DB/roles/extensions, reconcile grants, verify with actual scoped login. No DROP DATABASE on registry removal. Product migrations run with owned credentials, not platform bootstrap account. Platform migration and application migration order recorded in release metadata.

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 30, "rankSpacing": 48}}}%%
flowchart TB
  L["Lumen API / ingestion / retrieval"] --> LD[("lumen + vector")]
  F["Folio API / worker"] --> FD[("folio")]
  S["Sentinel API / worker / actuator"] --> SD[("sentinel")]
  O["Orders"] --> OD[("orders")]
  P["Payments"] --> PD[("payments")]
  C["Chaos controller"] --> CD[("chaos")]
  G["Gateway"] --> GD[("gateway ledger")]
  E["Eval store"] --> ED[("platform_eval if selected")]
  subgraph PG["One local PostgreSQL StatefulSet"]
    LD
    FD
    SD
    OD
    PD
    CD
    GD
    ED
  end
  PG --> V[("Dedicated PostgreSQL PVC")]
  classDef product fill:#17405c,stroke:#63b3ed,color:#ffffff;
  classDef platform fill:#344538,stroke:#8dcc92,color:#ffffff;
  classDef external fill:#42454c,stroke:#a0a7b2,color:#ffffff;
  classDef control fill:#48385c,stroke:#c5a5ed,color:#ffffff;
  classDef failed fill:#632b37,stroke:#f09aa9,color:#ffffff;
  class L,F,S,O,P,C product;
  class LD,FD,SD,OD,PD,GD,ED,V,G,E platform;
  class CD failed;
```

### 2.2 Connection budget and tuning

Sentinel R-4 asks for max_connections >=200; PB-03 is the optional combined deployment capacity target, not a database requirement. Set 200 as requested initial configuration only if actual memory/load tests permit. Sum `replicas × (pool_size + max_overflow)` across API, worker, relay and distinct pools plus dedicated listener/migration/admin connections; cap overflow, set connect/statement/idle-in-transaction timeouts, monitor waits. Initial candidate resource ceiling below records all role pools explicitly; no implicit overflow. `LISTEN/NOTIFY` and Alembic need direct session connections; no mandatory PgBouncer. Test Sentinel db_exhaustion against the target service pool, not global exhaustion harming other projects. Set `shared_buffers`, `work_mem` and connection limits based on measured peak; do not equate configured max_connections with reserved usable application connections. Backups use consistent dump/restore, keep credentials outside dump and validate pgvector extension and grants on restore. A product restore never overwrites other databases without explicit approval.

**Initial connection envelope (not measured; all profiles start with zero overflow).** Set the requested server limit to 200 for the provisioning spike, with memory checks before adoption. Use service-specific connection limits and pool caps; one nonlogin owner per DB, migration role matching registry, no credential sharing. Bounds below are ceilings for the optional combined profile (one product profile uses fewer).

| Component / pool                                                         | Peak replicas × connections       | Ceiling |
| ------------------------------------------------------------------------ | --------------------------------- | ------: |
| Lumen API write and scoped retrieval                                     | 2 × (3 + 3)                       |      12 |
| Lumen ingest workers                                                     | 5 × 2                             |      10 |
| Lumen outbox relay, migration and admin/test headroom                    | 1 × (2 + 1 + 3)                   |       6 |
| Folio API, workers, relay and migration                                  | 2 × 4 + 2 × 4 + 2 + 1             |      19 |
| Orders and Payments target service pools                                 | 2 × 5 + 2 × 5                     |      20 |
| Sentinel API/worker/executor, listener, relay and migrations             | 2 × 4 + 2 × 4 + 1 × 3 + 2 + 2 + 4 |      27 |
| Chaos isolated service                                                   | 1 × 3                             |       3 |
| Gateway ledger, eval store, platform migration/admin/backup              | 2 × 5 + 2 × 4 + 6                 |      24 |
| Total application / operational envelope                                 |                                   |     121 |
| Unallocated server slots (including reserved admin slots, peak/recovery) | 200 − 121                         |      79 |

Pool sizes are per process, not per pod with multiple application processes. Validate actual DSNs, direct listeners, migrations, max_connections, reserved slots, waits and memory on the 16 GiB reference profile. Sentinel R-4 requests ≥200 server capacity; if the spike cannot meet it safely, obtain Sentinel agreement to a measured alternative while retaining separate databases and the actual fault scenario. No PgBouncer requirement. PLT-08 checks cross-project deny and verifies the fault affects only the selected target pool, not shared server slots.

Vector storage example: 300 documents ×20 chunks ×(4×1024+8 bytes) ≈23.5 MiB vector payload only; excludes full text, metadata, indexes, WAL and other services. Never use this to claim the ingestion time target. Measure typical corpus specified by Lumen and reviewed by peers and evaluate storage growth; distinguish raw vector bytes from actual `pg_total_relation_size`.

## 3. RabbitMQ

One persistent single-node RabbitMQ with durable classic queues initially (quorum queue option only after measuring; one node is not HA). Per-project vhosts /lumen, /folio and /sentinel, scoped publisher/consumer/scaler roles, named durable exchange, main queue, dead-letter exchange/queue for each registered job type. Initial 2 GiB PVC is a planning value; disk and memory alarms must stop admission safely. Confirm publisher success and detect unroutable messages; use mandatory routing and return handler. Use persistent messages and manual ACK. No raw document bytes, secrets or arbitrary URLs. Registry supplies names and credentials; consumers implement domain idempotency, outbox, retry, lease/generation and schema validation. A broker cannot guarantee exactly-once external model calls.

| vhost     | queue                   | DLQ                         | processing contract                                                            |
| --------- | ----------------------- | --------------------------- | ------------------------------------------------------------------------------ |
| /lumen    | lumen.ingestion         | lumen.ingestion.dlq         | one version/generation, one job per worker; stable event ID                    |
| /folio    | folio.invoices          | folio.invoices.dlq          | invoice ID/generation, deduped durable outcome, distinct semantic Tier 2 retry |
| /sentinel | sentinel.investigations | sentinel.investigations.dlq | incident/generation, bounded investigation                                     |
| /sentinel | sentinel.actions        | sentinel.actions.dlq        | approved action ID; no arbitrary actuator commands                             |

### 3.1 Durable retries and failure states

Use durable scheduled product outbox entries with due timestamp as the default retry topology, not sleeping worker or infinite immediate requeue. A publish relay confirms delivery before marking sent; if confirm/DB write fails, replay same event ID safely. Durable failure count is per processing generation; a worker crash/redelivery is reconciled with attempt/lease state so failure count is not reset and duplicates do not double increment. On a retryable failure, persist failure count and reschedule the durable outbox identity before ACK (stable event ID, separate attempt identity; a new generation gets a new event ID); after five failed deliveries record terminal status and durable parking obligation before ACK; parking must be reconciled and confirmed. Direct broker DLX for malformed/unroutable payloads must have verified safe delivery properties; do not assume classic DLX is lossless during broker outages. For invalid envelopes, confirm publication of redacted parking record or leave unacked until safe. Platform provides queue/DLQ conventions and metrics; product owns exact state transitions. Folio's business review queue is a DB worklist, not DLQ. Retry 5/10/20/40 seconds before jitter for Lumen; cap future configurable delays at five minutes. Permanent corruption terminates immediately; manual retry authorized and starts new generation. Preserve Folio parked entries until explicit resolution; Lumen may durably reconcile valid DLQ metadata to failure audit; keep malformed messages visible. Never reset attempt count on consumer restart.

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 30, "rankSpacing": 48}}}%%
flowchart TB
  O["Committed domain record and outbox"] --> P["Publisher confirm"] --> Q["Durable main queue"] --> W["Claim and fence"]
  W --> C{"Outcome"}
  C -->|Success| R["Commit outcome then ACK"]
  C -->|Transient failure| A["Commit failed count"]
  A --> T{"Fewer than five failures?"}
  T -->|Yes| D["Commit retry outbox with due time"] --> P
  T -->|No| F["Commit terminal status and parking outbox"]
  C -->|Permanent failure| F
  F --> L["Confirmed durable DLQ"]
  classDef product fill:#17405c,stroke:#63b3ed,color:#ffffff;
  classDef platform fill:#344538,stroke:#8dcc92,color:#ffffff;
  classDef pending fill:#594323,stroke:#e5b66a,color:#ffffff;
  classDef failed fill:#632b37,stroke:#f09aa9,color:#ffffff;
  class O,W,R product;
  class P,Q platform;
  class C,A,T,D pending;
  class F,L failed;
```

### 3.2 Crash and operational contract

| Boundary                                   | Expected recovery                                | Evidence                      |
| ------------------------------------------ | ------------------------------------------------ | ----------------------------- |
| Commit succeeds, publish fails             | pending outbox recovered                         | DB row, broker confirm log    |
| Publish succeeds, mark-sent fails          | duplicate delivery; one durable outcome          | same event ID, one version    |
| Worker dies after claim                    | expired lease, redelivery and fence stale writes | worker UID, claim generation  |
| Commit succeeds, ACK lost                  | redelivery sees committed state                  | state/row count unchanged     |
| Fifth failure, DLQ temporarily unavailable | durable parking obligation, eventually confirmed | pending outbox, DLQ dashboard |
| Broker pod replaced                        | durable persisted queue survives on PVC          | message ID before/after       |

Monitor ready/unacked messages, oldest age (product/outbox metric if broker does not expose it), DLQ depth, confirm failures, blocked publishers and retry count. Reject unauthorized access and mismatched vhost routing. No shared schema for product payload internals beyond versioned envelope in [contracts](contracts.md#2-queue-protocol).

## 4. MinIO and uploads

Retain the owner-selected MinIO S3 interface, but the community source repository is archived and not maintained. Candidate local-only feasibility build: [RELEASE.2025-10-15T17-29-55Z](https://github.com/minio/minio/releases/tag/RELEASE.2025-10-15T17-29-55Z) (security-fix source release); [upstream README](https://github.com/minio/minio) documents AGPL-3.0/source build and archive notice. Do not assume a current maintained community image or use floating latest. PLT-10 must audit source/dependencies, build and pin digest, scan CVEs and review applicable license obligations before deployment. If build/security/maintenance is unacceptable, stop and seek joint approval for a maintained self-hosted S3-compatible alternative; retain private buckets and the same wire interface. Never switch to a remote/public store or silently accept unresolved high/critical risk. Private S3-compatible storage, separate 20 GiB initial PVC (300×20 MiB originals ≈5.86 GiB; staging and final may temporarily double it). Set disk alerts, lifecycle on explicitly designated staging prefixes only; no blanket delete. S3 endpoint internal; optional browser-accessible signing origin with exact host/path, TLS and CORS restricted to product origins. Never expose MinIO admin console as public service. Separate per-project bucket, least-privilege staging write and backend protected final-key access. Folio only needs backend upload and read of originals (PDF, PNG, JPEG); no Sentinel storage by default. Lumen PDF/Markdown only, 300 logical batch, 20 MiB configurable per file, 15-min signed target, 24h manifest, five concurrent uploads, SHA-256, same-folder dedupe. Those are product defaults, not global requirements for Folio. Upload prepare/finalize manifests, immutable promotion, verified hash, ACL, per-file status and outbox are product-side LUM-05/06; baseline uses bounded API streaming to private staging; platform proves signed POST bounded content-length policy, CORS/signature and safe prefix grants before optionally enabling browser-direct uploads. API streaming enforces byte bounds independently of signing. If protected immutable final originals cannot be guaranteed, block storage integration; API upload alone is not an immutability fix. Never use ETag alone as SHA-256. Staging key expiry cannot by itself delete a referenced final original; product cleanup reconciles state.

```mermaid
%%{init: {"sequence":{"wrap":true,"width":105,"actorMargin":28,"messageMargin":32,"diagramMarginX":12,"actorFontSize":14,"messageFontSize":14,"noteFontSize":13,"boxMargin":8},"themeVariables":{"actorBkg":"#17405c","actorBorder":"#63b3ed","actorTextColor":"#ffffff","activationBkgColor":"#344538","activationBorderColor":"#8dcc92","labelBoxBkgColor":"#48385c","labelBoxBorderColor":"#c5a5ed","labelTextColor":"#ffffff","noteBkgColor":"#594323","noteBorderColor":"#e5b66a","noteTextColor":"#ffffff"}}}%%
sequenceDiagram
  participant B as Browser
  participant A as Product API
  participant S as Private MinIO
  participant D as Product DB
  B->>A: Prepare file metadata
  A->>D: Authorize and create manifest
  A-->>B: Manifest and bounded upload target
  alt Baseline API upload
    B->>A: Stream one file
    A->>S: Counted staging write
  else Verified signed POST
    B->>S: Upload bounded staging bytes
  end
  B->>A: Finalize manifest
  A->>D: Reauthorize and check expiry
  A->>S: Promote and verify immutable bytes
  alt Verified
    A->>D: Commit registered document and outbox
    A-->>B: 202 queued
  else Invalid or unavailable
    A-->>B: Safe failure, no queued version
  end
```

If proxy terminates TLS or rewrites a path, validate actual signed browser request; do not assume cluster DNS is browser-reachable. For private read, use API authorization and bounded streaming, no permanent public URL. Test anonymous read denied, other project key denied, staged overwrite does not change final bytes, oversized signed operation rejected at transport, pod recreation preserves original; if signed path fails verify fallback and record limitation. Provision bucket/policies idempotently from registry; no automatic deletion on config removal.

## 5. LLM gateway

### 5.1 Provider routing and catalog

Proposed spike candidate: LiteLLM [v1.115.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.1), upstream release reviewed 2026-12-25; verify artifact signature and pin digest after scanning and compatibility checks. Public package metadata identifies MIT licensing, while [enterprise](https://github.com/BerriAI/litellm/tree/main/enterprise) code/features may have separate terms; PLT-12 must verify exact tag license and image contents before adoption. [Public package metadata](https://github.com/BerriAI/litellm/blob/main/pyproject.toml) is not the exact tag license. A release page does not establish adapter compatibility, vulnerability-free image or budget enforcement. LiteLLM proxy with OpenAI-compatible HTTP client interface. Versioned catalog separates stable alias, actual provider/model, approved route revision, modality, capabilities, model context and output caps, price/currency and unit, RPM/TPM/RPD quota group, timeout/retry policy, upstream secret ref and approved endpoint. `config/models.yaml` is versioned desired state, not arbitrary user input. Provider selection is an authorized platform change through reviewed Git; do not expose provider credentials to users or products. One alias can be remapped to an approved exact model ID; choose free-only/no paid fallback unless explicitly approved. Pin model revision during benchmark; record provider/model/route per call. Embeddings have separate versioned config/dimension/preprocessing and no silent cross-model fallback; same dimensions do not imply compatible vectors. Reindex via Lumen product before activation. Folio tier escalation remains semantic product decision; Sentinel tool validation and human-approved rollback remain local.

```yaml
# Example route only; validate actual model availability and capabilities first.
model_list:
  - model_name: lumen-chat
    litellm_params:
      model: "<approved-provider>/<approved-chat-model>"
      api_key: os.environ/OPENROUTER_API_KEY
  - model_name: lumen-embedding
    litellm_params:
      model: "<approved-provider>/<approved-embedding-model>"
      api_key: os.environ/EMBEDDING_PROVIDER_KEY
general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
  database_url: os.environ/GATEWAY_DATABASE_URL
```

| Provider   | Adapter prefix example                         | Verification                                                                    |
| ---------- | ---------------------------------------------- | ------------------------------------------------------------------------------- |
| OpenRouter | `openrouter/nvidia/nemotron-3.5-super-vl:free` | model currently available, no zero-cost promise, streaming and capability smoke |
| Gemini     | `gemini/<model-id>`                            | modality/schema/embedding and quota test                                        |
| OpenAI     | `openai/<model-id>`                            | allowlisted chat/embedding, priced limits                                       |
| Anthropic  | `anthropic/<model-id>`                         | chat/tool calls, no assumption of embedding support                             |
| Ollama     | `ollama_chat/<installed-tag>`                  | internal approved base URL, actual installed model, measured RAM/VRAM; optional |

Prefixes depend on pinned LiteLLM release. Provider-specific secrets referenced via environment variables only at gateway. A single project gateway key is not an upstream key. Use internal gateway service + default deny; enforce approved upstream endpoints with explicit egress boundary (e.g. policy-capable proxy or CNI), not native DNS-name NetworkPolicy unsupported assumptions. No public admin interface, arbitrary base URL, wildcard aliases, unsafe redirect or URL-based file loading. Use controlled local model endpoint if approved. Enforce request body/context and output token bounds, JSON validation, tool schema and tool input limits; do not execute tools inside gateway. Avoid global shared prompt caching and prompt/response logging. Actual user-supplied data is public/generated per SRS only.

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 30, "rankSpacing": 48}}}%%
flowchart TB
  L["Lumen chat / embeddings"] --> A["Project key and feature validation"]
  F["Folio tier 1 / tier 2 / CI"] --> A
  S["Sentinel agent / judge"] --> A
  A --> C["Versioned alias and capability allow-list"] --> B["Atomic quota and budget reservation"] --> G["LiteLLM provider adapter"]
  B --> DB[("Persistent usage ledger")]
  G --> OR["OpenRouter"]
  G --> GM["Gemini"]
  G --> OA["OpenAI"]
  G --> AN["Anthropic"]
  G --> OL["Optional Ollama"]
  G -. usage .-> DB
  classDef product fill:#17405c,stroke:#63b3ed,color:#ffffff;
  classDef platform fill:#344538,stroke:#8dcc92,color:#ffffff;
  classDef external fill:#42454c,stroke:#a0a7b2,color:#ffffff;
  classDef control fill:#48385c,stroke:#c5a5ed,color:#ffffff;
  class L,F,S product;
  class A,G,DB platform;
  class C,B control;
  class OR,GM,OA,AN,OL external;
```

### 5.2 Request and error contract

`POST /v1/chat/completions` (nonstream or SSE); `POST /v1/embeddings`; authenticated per-request usage lookup and advisory budget preflight as specified in contracts §4.2. Standard bearer project key, `X-Request-ID`, approved X-LLM-Feature header (aligned with Sentinel), model alias, bounded input/max_tokens, optional stream and supported tool/response_format only. Identity derived from key, never caller's project field. Gateway returns OpenAI-compatible payload, safe error envelope `{"error":{"code":"BUDGET_EXHAUSTED","message":"Daily allowance exhausted","request_id":"..."}}` (illustrative). Map status and code without leaking keys or upstream bodies. Model choice and feature must be allowed together.

| HTTP | Code                                     | Consumer behavior                                       |
| ---- | ---------------------------------------- | ------------------------------------------------------- |
| 401  | INVALID_KEY                              | reject, rotate credential; no retry                     |
| 403  | MODEL_NOT_ALLOWED / FEATURE_NOT_ALLOWED  | configuration error; no provider call                   |
| 400  | INVALID_REQUEST / UNSUPPORTED_CAPABILITY | fix payload; no provider call                           |
| 429  | BUDGET_EXHAUSTED                         | visible failure/deferral until reset; no immediate loop |
| 429  | RATE_LIMITED                             | honor bounded retry-after and provider/group limits     |
| 502  | UPSTREAM_FAILURE                         | bounded retry if safe and funded                        |
| 504  | UPSTREAM_TIMEOUT                         | bounded retry, account uncertain upstream cost          |
| 503  | LEDGER_UNAVAILABLE / ROUTE_UNAVAILABLE   | fail closed, no direct fallback                         |

Before SSE starts, use HTTP status. After it starts, terminal typed error SSE data record and close without successful [DONE] as specified in contracts §4.2; report interrupted requests as failed; track tokens/cost of partial response. Never auto-retry after partial output unless explicit product-controlled new request. Lumen still validates every factual sentence and citation before display. Folio rejects malformed extraction via schema and business rules; Sentinel validates tool arguments and never accepts actions from gateway. `X-Request-ID` correlation does not authorize request; generate canonical ID on gateway, scope lookups by project, reject collisions or return prior safe accounting record without silently repeating charges.

### 5.3 Budget admission, retries and usage ledger

Use a minimal admission guard as the initial design within the one gateway boundary; internal LiteLLM cannot be reached directly by products. Replace the guard with native enforcement only if a license-compatible pinned release passes all reservation, concurrency, restart and stream/cancellation checks. [Upstream budget docs](https://github.com/BerriAI/litellm-docs/blob/main/docs/proxy/budgets.md) describe spend checks and exceptions, but do not prove our strict atomic reservation semantics. Do not rely on max_budget alone or commercial-only project quotas. Use integer micro-USD or exact Decimal, never floating point for ledger. Select UTC calendar day; actual amounts pending team approval. Unconfigured allowance or model/price/quota disables dispatch. Per-project total cap plus feature/CI sub-cap; Folio CI separately allocated within agreed project total. Also reserve provider-account quotas across all project keys (shared API accounts); for free routes zero monetary price does not mean infinite requests. Verify upstream free model eligibility; no automatic paid fallback. Estimate maximum cost with conservative token count, fixed output cap, image/input pricing, retry reservation and approved price revision. Deny unknown/unbounded cost. Use one DB transaction locking project-day and provider quota rows in deterministic order; reserve only if spent + in-flight + required <= limit. Persist request ID, alias, route, reserved max, day, state, attempts. Dispatch after commit; if DB unavailable fail closed. Reserve each retry or include upper bound upfront. Never hold DB lock while calling provider. Settle actual usage after confirmed response, return unused reservation; if usage unknown keep conservative charge/reservation pending reconciliation. UTC rollover preserves in-flight admission to original period, with explicit policy for late settlements. Do not reset reserved amount on restart. Idempotent settlement and unique attempt ID prevent double charges; duplicate requests do not imply provider-side exactly once. Redact actual provider response/error content. Ledger metadata only, not prompts. Account non-billable local metrics separately.

```mermaid
%%{init: {"sequence":{"wrap":true,"width":105,"actorMargin":28,"messageMargin":32,"diagramMarginX":12,"actorFontSize":14,"messageFontSize":14,"noteFontSize":13,"boxMargin":8},"themeVariables":{"actorBkg":"#17405c","actorBorder":"#63b3ed","actorTextColor":"#ffffff","activationBkgColor":"#344538","activationBorderColor":"#8dcc92","labelBoxBkgColor":"#48385c","labelBoxBorderColor":"#c5a5ed","labelTextColor":"#ffffff","noteBkgColor":"#594323","noteBorderColor":"#e5b66a","noteTextColor":"#ffffff"}}}%%
sequenceDiagram
  participant P as Product
  participant G as Gateway
  participant D as Ledger
  participant M as Provider
  P->>G: Alias, feature, key, bounded request
  G->>D: Atomic reserve project and quota capacity
  alt Admitted
    D-->>G: Durable reservation
    G->>M: Dispatch approved model
    M-->>G: Response or bounded stream
    G-->>P: Compatible content or terminal error
    G->>D: Settle actual usage or retain uncertainty
  else Rejected or ledger unavailable
    D-->>G: Denied
    G-->>P: Typed error, no provider dispatch
  end
```

Ledger example: budget $5, spent $4.90, three concurrent reservations $0.06; only one accepted, $0.04 unallocated. Retry attempt records include request/attempt IDs, project, feature, model/revision, duration, input/output tokens, price revision, cost or unknown, state and safe reason. Latency reported by project and feature; separate TTFT/total duration where meaningful. Metric labels bounded; request IDs in structured logs/lookup, not metric labels. Retain report-level sums with explicit denominator and failed/abstained cases. Test concurrent rejection by checking provider fixture call count, not just status. Test cancellation, timeout, retries, missing usage, UTC rollover, restart, exhausted/zero-cost model, separate Folio CI allowance and unknown price. Do not assume native license or paid features are available. Escalate feasibility before G2 if safe admission cannot be demonstrated.

**Guard implementation scope (PLT-13):** one internal HTTP admission/usage adapter over LiteLLM plus persistent PostgreSQL ledger tables for project/day, scoped CI sub-cap, provider quota windows and attempts. Estimate before transaction; lock relevant rows in stable order and atomically reserve maximum monetary/token/request usage. On timeout or process kill retain conservative reservations, settle idempotently from authoritative usage, and reconcile after restart; no refund from unverified failure. Enforce per-route bounded body, input/output tokens and stream deadlines; no auto paid/cross-model fallback. Return typed rejection and expose scoped budget/usage lookup; forbid bypass by network policy, no public LiteLLM port. Estimated additional effort 4–6 hours (2 admission/ledger, 1–2 adapter, 1–2 concurrency/restart/stream tests), separate from native feasibility; may exceed assigned budget. Timebox spike, report result and agree reallocation. This is an estimate, not implementation evidence.

**Validation plan (G2 before real admission):** run deterministic upstream fixture and actual approved gateway model smoke; record exact artifact digest, license evidence, route ID, price source/date, cap and token/image/quota limits, request IDs, actual cost and redacted outputs. Test atomic 3-way concurrent reservation where one fits; restart, unknown cost, timeout, stream cancel, retry, rollover, CI shared cap, zero price but exhausted RPM/RPD, and provider fixture call count on deny. Native feasibility result: **Not run**; do not claim supported paid/native hard budgeting.

### 5.4 Capability and workload planning

| Consumer | Route                                                               | Required capability / throughput evidence                                                                                                       |
| -------- | ------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Lumen    | lumen-embedding                                                     | stable model/dimension; batch size/TPM; 300 typical docs in 15 min                                                                              |
| Lumen    | lumen-chat                                                          | streaming, parseable citations, median first visible words <=3s; mean answer cost <=$0.03 baseline                                              |
| Folio    | folio-tier1, folio-tier2                                            | schema + Folio ADR-006 PNG data URLs, high detail, 1–10 images and <=45 MiB serialized body; stronger retry once; <=$0.02 mean invoice baseline |
| Folio CI | same tiers, scoped CI key                                           | 20-invoice comparable candidate/base subset; <=10 min, <=$0.50; no untrusted PR secret                                                          |
| Sentinel | sentinel-agent                                                      | tool calls, structured finding, time/token/tool bounds, per-call cost; mean <=$0.25 baseline                                                    |
| Optional | lumen-judge, sentinel-judge, sentinel-postmortem, sentinel-followup | enabled only for approved stretch scope                                                                                                         |

Lumen min eval workload =40 golden +30×2 leak =100 question executions, plus query/ingest embeddings and optional judge. Folio >=60 labelled invoices; candidate/base comparison may exceed 20 model calls. Sentinel >=8 scenarios, R-6 estimates about $10 eval-day allowance from 10×3×$0.35=$10.50 upper estimate; not a mandatory budget or SRS cost target. OpenRouter free quotas and model availability depend on the current account and route. Verify account-specific RPM/RPD/TPM and price before use; no fixed quota or credit purchase is assumed or authorized. Three projects sharing the same account compete for these limits; free-only route is not guaranteed available or fast enough. No local heavyweight model in mandatory RAM profile. Set budgets, quotas and actual route IDs after capability/spend measurement and team approval. Compare model prices and real token distributions; no arbitrary fixed dollar budget. Freeze dataset and exact model mapping for each evaluation. Document why model switches occur and rerun affected evals. No live calls or verified model performance are claimed here.

## 6. KEDA and resource management

Use RabbitMQ backlog scaler and scoped trigger authentication; avoid granting KEDA general broker admin credentials. Candidate scaler settings: queue length target 1 ready message per replica, poll 15 s, scale-down stabilization window 60 s; account for unacked/in-flight work using observed broker mode and worker lifecycle, verify no premature loss under scale-down. Initial Lumen 1–5 replicas; Sentinel investigations 1–2; Sentinel actions exactly 1; Folio 1–2 (pending owner agreement, 1 GiB worker limit); one job/prefetch per worker. Verify actual mode/version and adjust against measured capacity. Sentinel actions use controlled executor concurrency; no scaling beyond authorization/idempotency contract. Resource requests/limits per worker, connection pool and quota budget constrain maximum replicas. Test scale from 0 or 1 to at least five for Lumen and back; queue depth and replica chart, completion times, no loss, no unauthorized messages. If worker terminated mid-job, stop consuming on SIGTERM, finish within grace or abandon with redelivery and fence; no silent ACK. Keep readiness distinct from liveness. Scaler cannot solve provider budget exhaustion; pause/deferral strategy product-owned, report quota failures. Verify actual scaling on shared deployment, not chart-only. Use separate profile for PB-03 concurrent products.

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 30, "rankSpacing": 48}}}%%
flowchart LR
  Q["RabbitMQ ready / unacked backlog"] --> K["KEDA authenticated scaler"] --> H["HPA bounded replicas"] --> W["Worker deployment"]
  W --> Q
  B["RAM / DB pool / gateway quotas"] -. limits .-> H
  W -. metrics .-> O["Shared dashboard"]
  classDef product fill:#17405c,stroke:#63b3ed,color:#ffffff;
  classDef platform fill:#344538,stroke:#8dcc92,color:#ffffff;
  classDef control fill:#48385c,stroke:#c5a5ed,color:#ffffff;
  class W product;
  class Q,K,H,O platform;
  class B control;
```

## 7. Operational acceptance and handoff

PLT-08–13 specify tests with real services and deterministic provider fixtures for failure injection, plus actual approved model smoke at G2. Record exact image digests, test config, commit, cluster profile and redacted output. Publish connection registry, secret references, schema fixtures, model capability report and provisioning instructions to all products. Negative tests must prove cross-product deny, broker/bucket privacy and gateway-only egress. G2 uses real shared services, G3 evaluates actual models and G4 verifies capacity/recovery. Candidate settings and validation actions are in architecture §11.2 and contracts. Remaining implementation evidence: pinned MinIO build/security, KEDA behavior, actual database connections/RAM, exact provider capability/price/budgets and LiteLLM/guard admission. PLT-08–13 owners/gates remain; both peer reviews required. See [contracts](contracts.md), [implementation plan](implementation-plan.md), [engineering standards](engineering-standards.md).
