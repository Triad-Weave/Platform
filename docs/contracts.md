# Shared consumer contracts

Status: v0.1.0 design proposal, contract v1; no service addresses, schemas or credentials are live. Approve with the three leads at G1. Product-specific code consumes these boundaries; providers own the actual configuration. Examples are illustrative contracts, not deployable manifests.

## 1. Project registry

Single authoritative `config/projects.yaml` in the platform repo. Registry validator rejects duplicate names, missing owners, unsafe endpoint/namespace assignments and unknown aliases. Secrets are references only. Provisioning is idempotent, non-destructive by default, and does not grant products platform admin privileges.

| Project  | Namespaces                     | Databases                         | Queues (plus per-queue DLQ)               | Buckets         |
| -------- | ------------------------------ | --------------------------------- | ----------------------------------------- | --------------- |
| lumen    | lumen                          | lumen (vector)                    | lumen.ingestion                           | lumen-documents |
| folio    | folio                          | folio                             | folio.invoices                            | folio-invoices  |
| sentinel | shop, sentinel, sentinel-chaos | orders, payments, sentinel, chaos | sentinel.investigations, sentinel.actions | none            |

Gateway metadata and optional eval store have separate platform-owned databases. Suggested internal DNS names (`postgres`, `rabbitmq`, `minio`, `llm-gateway` in `platform-services`) are subject to delivery review. Products receive endpoint/role credentials via secret refs. No common superuser or cross-project credentials. Rollback app ownership, alert destinations, model aliases, worker bounds and DB pools are included in registry. Schema and naming version changes require review of all consumers. Sample data can be seeded, but no real credentials or data are committed.

## 2. Queue protocol

Suggested JSON envelope:

```json
{
  "schema_version": 1,
  "event_id": "example-unique-id",
  "project": "lumen",
  "event_type": "document.ingestion.requested",
  "correlation_id": "example-request-id",
  "created_at": "2026-12-04T00:00:00Z",
  "payload": { "document_version_id": "example-version", "generation": 1 }
}
```

AMQP message persistent, content-type application/json; broker scoped publish/consume permissions; event ID immutable across redelivery; generation changes only on deliberate replay/new processing. No document content, provider keys or arbitrary URLs in envelopes. Product owns payload validation, durable failed-delivery accounting, fencing/claims, deduplication and outbox. Retry delay starts at 5s for Lumen with exponential jitter capped at 5 min, five failures total; other products choose their delays under common bounded policy. Permanent failures may terminate early. ACK only after committed result or recoverable retry/parking; malformed messages park and alert. Product-level stronger-model retry and transport retry are distinct. Parked Folio jobs remain visible until controlled replay/resolution; Lumen can reconcile valid dead letters into durable audit before ACK, retaining malformed entries. Metrics include queue depth, unacked count, oldest age, retries and DLQ depth. Broker loss and node loss are separate from worker process crash; verify persistence, not HA.

## 3. Storage and scaling

Private S3 buckets; scoped credentials, server-assigned keys, checksum and version/immutability policy. Lumen supports signed staging only with tested max-size enforcement, expiry, host/path signing and CORS; API fallback enforces byte limit while streaming. Finalize checks permission and exact stored bytes; never expose write grant to immutable originals. Folio owns invoice original dedupe and audit. The platform supplies bucket provisioning and connectivity, not manifests or document DB. PVC storage and cleanup policy explicitly separate referenced objects and abandoned staging. KEDA RabbitMQ trigger reads backlog under scoped credentials; Lumen 1–5, Sentinel investigations 1–2, Folio min/max decided with its owner. Bounded prefetch, in-flight accounting, cooldown and graceful shutdown tested. Pool/concurrency budgets and gateway quotas constrain effective scale.

## 4. Model gateway

### 4.1 Catalog and aliases

Use one OpenAI-compatible endpoint for `/v1/chat/completions` and `/v1/embeddings`. Products select a logical alias; platform admin selects provider and exact model ID in versioned catalog. Approved capabilities and pricing are part of catalog, not inferred from name.

| Alias                                   | Required capabilities                        | Feature tag examples       | Priority       |
| --------------------------------------- | -------------------------------------------- | -------------------------- | -------------- |
| lumen-embedding                         | batch embeddings, stable dimension/revision  | ingestion, query_embedding | Must           |
| lumen-chat                              | streaming and parseable citation records     | answer                     | Must           |
| lumen-judge                             | text judge                                   | judge                      | Should         |
| folio-tier1                             | fixed schema; images or agreed preprocessing | extract_tier1, ci          | Must           |
| folio-tier2                             | stronger extraction, same schema/input       | extract_tier2, ci          | Must           |
| sentinel-agent                          | tool calling and structured finding          | investigation              | Must           |
| sentinel-judge                          | hypothesis scoring                           | judge                      | Should         |
| sentinel-postmortem / sentinel-followup | generation                                   | postmortem, followup       | Should / Could |

A provider can support only some capabilities. Verify exact model and endpoint with actual smoke calls, streaming usage, batch dimensions, multimodal payload and schema/tools. Use compatible feature tags from Sentinel's existing design; exact header/metadata mapping is to be agreed. Example LiteLLM route (not a complete deployment):

```yaml
model_list:
  - model_name: lumen-chat
    litellm_params:
      model: "openrouter/nvidia/nemotron-3.5-super-vl:free"
      api_key: os.environ/OPENROUTER_API_KEY

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
  database_url: os.environ/GATEWAY_DATABASE_URL
```

Other supported route prefixes include `openai/`, `gemini/`, `anthropic/`, `openrouter/`, `ollama_chat/` (verify chosen release). Ollama requires an approved internal/host endpoint and measured RAM/VRAM; not mandatory. Configure exact model IDs only after validation; no free model is guaranteed available or suitable. No product-supplied URL, arbitrary provider key or wildcard model allow-list. Only gateway has upstream keys. Default free-only policy must not silently fail over to paid routes. Allow explicit, approved provider/model switching; pin resolved model/route revision per eval. No cross-model embedding fallback; a new embedding identity needs versioned reindex and evaluation before activation. Keep semantic tier escalation and tool approval in product. Disable raw request/response body logs and any shared cache that could expose context across products.

### 4.2 Request/usage contract

Authenticate project from gateway key; never trust caller-supplied project identity. Require allowed feature tag, request ID, alias, bounded input and output; product keeps correlation ID and per-call usage metadata. Gateway returns ordinary OpenAI-compatible content/stream plus agreed usage/cost metadata or authenticated usage lookup by request ID. Record actual provider/model and route revision, attempts, input/output/cached tokens where available, actual cost, latency, budget period and outcome. Define missing usage as unknown, not zero. No raw prompts, documents, invoice images, secrets or Sentinel truth in logs/reports. Stream interruption/retry and cancellation have explicit accounting. Errors distinguish unauthorized/forbidden model, invalid capability, rate limit, daily budget exhausted, upstream unavailable, timeout, malformed output and ledger unavailable; product treats budget exhaustion visibly, not as infinite immediate retry. The proposed common status/code mapping and usage semantics are specified in [shared services §5](shared-services.md#5-llm-gateway); approve the adapter fixtures before integration.

### 4.3 Hard budget admission

Proposed daily UTC boundary, separate project quotas, distinct Folio CI scope within total budget, and global/provider RPM/TPM/RPD bounds even at zero price. For bounded paid requests reserve conservative worst-case cost atomically before dispatch; reject when spend + reservations + new estimate exceeds limit; charge actual cost and settle reservation on durable completion. Reserve each retry or explicitly include worst-case retry costs in reservation. Keep uncertain/in-flight reservations until reconciliation; never treat a timeout as proof no upstream cost. If price is unknown or ledger is unavailable, fail closed. Verify selected LiteLLM release and license; use native enforcement only if concurrent/restart/stream tests pass. Minimal gateway guard is fallback, not a second public model route. Test 3 concurrent requests with only one affordable, exhausted budget, next-day reset, cancellation, missing usage, retry, service restart, separate CI allowance, cross-key model rejection and zero-cost quotas. Do not invent daily dollar amounts; team confirms budget after measuring actual workloads. Sentinel R-6 estimates about $10 on eval days (30 x $0.35 = $10.50 upper estimate, before judge/overhead); SRS target is $0.25 average per investigation, not daily budget. Folio CI target <=$0.50 and <=10 min per gate; avoid comparing incomparable configurations or leaking CI keys to untrusted PRs. Lumen target $0.03 average per answer (query embedding plus generation) and 300 documents indexed <=15 min; test provider capacity separately.

```mermaid
%%{init: {"sequence":{"wrap":true,"width":105,"actorMargin":28,"messageMargin":32,"diagramMarginX":12,"actorFontSize":14,"messageFontSize":14,"noteFontSize":13,"boxMargin":8},"themeVariables":{"actorBkg":"#17405c","actorBorder":"#63b3ed","actorTextColor":"#ffffff","activationBkgColor":"#344538","activationBorderColor":"#8dcc92","labelBoxBkgColor":"#48385c","labelBoxBorderColor":"#c5a5ed","labelTextColor":"#ffffff","noteBkgColor":"#594323","noteBorderColor":"#e5b66a","noteTextColor":"#ffffff"}}}%%
sequenceDiagram
  participant P as Product
  participant G as Gateway
  participant B as Persistent budget ledger
  participant M as Approved model endpoint
  P->>G: Key, alias, feature, request ID
  G->>G: Authenticate and validate route / capability
  G->>B: Atomic budget and quota admission
  alt Admitted
    B-->>G: Reservation
    G->>M: Bounded model request
    M-->>G: Response or stream and usage
    G->>B: Reconcile actual usage and cost
    G-->>P: Result / terminal event and usage reference
  else Rejected
    B-->>G: Budget or quota exhausted
    G-->>P: Typed rejection without upstream call
  end
```

Streaming starts before final settlement; intermediate chunks are forwarded under a reserved budget, terminal metadata follows actual usage when available. Lumen validates factual sentence citations before displaying them. Evaluation acceptance always uses real gateway/models, not mocks.

## 5. Delivery

Confirm registry + Helm values with Folio. `/healthz` liveness avoids external dependency failures; `/readyz` readiness checks required dependencies. Helm library supplies standard labels, resource limits, probes and scrape settings. SSE ingress no buffering, adequate timeouts; verify both Lumen POST fetch streaming and Sentinel EventSource. One-command bootstrap with pinned artifacts, actual enforced network policies, reproducible secrets provision, no plaintext Git. Reusable CI supports Python and TypeScript commands, image scan, SHA tags, branch protection and Folio eval hook. Trusted CI gateway access via restricted self-hosted/controlled runner or authenticated private route; no public unrestricted proxy or provider keys in Actions. Review threat model for untrusted PRs and baseline/candidate spend.

Sentinel's R-1 contract proposal: `platform.cohort.dev/v1`, `RollbackRequest` with `spec.app`, `spec.expectedCurrentRevision`, `spec.reason`; status `phase`, `fromRevision`, `toRevision`, `gitCommit`, `message`. Preserve allowed app names `shop-orders`, `shop-payments`; namespace/project association and allowlist enforced server-side/admission. Controller alone changes release pointer in Git; compare current revision, serialize, idempotency, wait for Synced/Healthy. `GET /v1/apps/{app}/history?limit=` read-only scoped token, history fields revision/version/deployed time/Git commit/message. Confirm exact naming with Folio and Sentinel; no broad Git credentials in Sentinel. Sentinel R-2 asks NetworkPolicy and Kubernetes >=1.30; R-3 asks ~30s reconciliation. Prove actual behavior.

## 6. Telemetry, alerts and evaluation

Reconcile the shared contract with the Sentinel observability design under PLT-03. Initial contract: OTel project/service/namespace labels, request ID, trace context; standard rate/errors/latency, CPU/memory and JSON logs with request ID; no raw prompts, document chunks, invoice bytes, secrets or chaos truth. Sentinel names `http_server_request_duration_seconds`, `http_client_request_duration_seconds`, `db_pool_connections_in_use`, `db_pool_size`, `db_pool_wait_seconds` are proposed consumer expectations. Keep labels bounded. Shared dashboards discover services via labels, show queues, workers, gateway usage and eval history. Standard alerts labelled `project`, `service`, `severity`, routed to registered authenticated webhook; validate Alertmanager v4 payload, dedup fingerprint and retry. Lumen proposes `/api/v1/internal/alerts`; exact Folio/Sentinel paths agreed by owners. Sentinel R-2 network policy enforcement and ground-truth isolation tested; no arbitrary unrestricted logs query. Sentinel fault-to-alert <=3 min, candidate intervals 15s, verify all Must faults. Trace backend Should, not needed for PB-09 metrics/logs.

One `eval-result/v1` schema from observability lead, with fixtures and validator shared across all repos. Existing Sentinel v1 required root fields are `schema_version`, `project`, `suite`, `run_id`, `created_at`, `git_sha`, `prompt_version`, `model`, `repeats`, `passed`, `metrics`, `items`. Optional `judge_model`, `failure_reasons`, `metric_ranges`, `metadata`; dataset revision, resolved model/config revisions, metric units/denominators and artifact references belong in `metadata` to preserve strict root compatibility. The candidate envelope and metric registry in [observability §4](observability.md#4-evaluation-format-and-history) must be compared against Sentinel’s existing fixtures before adoption; PLT-03 confirms compatibility with the Sentinel observability specification. Lumen metrics recall@5/faithfulness/citation accuracy/leaks/latency/cost; Folio field accuracy/all-fields/straight-through/cost/time per tier; Sentinel accuracy/action correctness/median alert-to-finding/tool calls/cost. Hard zero-leak/no-duplicate/no-loss/safety criteria never hidden by aggregated score. Authenticated write/read, project derived from key; immutable history, duplicate run IDs idempotent or conflict; dashboard compares matching dataset/config revisions. Keep local report in product repository, publish to shared store. No raw ground truth to Sentinel agent. G2 schema + basic validation; G3 dashboard and three real runs.

## 7. Configuration registry and interface versioning

The following registry is a design example, not a deployable configuration. `schema_version` and `contract_version` are separate from implementation image versions. All references must resolve within the registry before provisioning. Reject unknown keys, duplicate IDs, out-of-project endpoints, unapproved aliases and invalid capacity bounds. Reject removals that would drop persistent state; deletion requires a separate reviewed operation with a backup/export.

```yaml
schema_version: 1
projects:
  lumen:
    namespaces: [lumen]
    databases:
      - name: lumen
        extensions: [vector]
        roles: [lumen_migrate, lumen_api, lumen_ingest, lumen_retrieve]
    queues:
      - name: lumen.ingestion
        dlq: lumen.ingestion.dlq
        consumer: lumen-worker
        min_replicas: 1
        max_replicas: 5
        prefetch: 1
    buckets:
      - name: lumen-documents
        private: true
    gateway:
      aliases: [lumen-chat, lumen-embedding]
      key_secret_ref: lumen-gateway-key
      budget_policy_ref: lumen-daily
    alerts:
      receiver_ref: lumen-webhook
  folio:
    namespaces: [folio]
    databases:
      - name: folio
        roles: [folio_migrate, folio_api, folio_worker]
    queues:
      - name: folio.invoices
        dlq: folio.invoices.dlq
    buckets:
      - name: folio-invoices
        private: true
    gateway:
      aliases: [folio-tier1, folio-tier2]
      key_secret_ref: folio-gateway-key
      budget_policy_ref: folio-daily
      ci_policy_ref: folio-ci
    alerts:
      receiver_ref: folio-webhook
  sentinel:
    namespaces: [shop, sentinel, sentinel-chaos]
    databases:
      - name: orders
        roles: [orders_app]
      - name: payments
        roles: [payments_app]
      - name: sentinel
        roles: [sentinel_api, sentinel_worker, sentinel_actuator]
      - name: chaos
        roles: [chaos_rw]
    queues:
      - name: sentinel.investigations
        dlq: sentinel.investigations.dlq
        min_replicas: 1
        max_replicas: 2
      - name: sentinel.actions
        dlq: sentinel.actions.dlq
    buckets: []
    gateway:
      aliases: [sentinel-agent]
      key_secret_ref: sentinel-gateway-key
      budget_policy_ref: sentinel-daily
    rollback_apps: [shop-orders, shop-payments]
    alerts:
      receiver_ref: sentinel-webhook
```

Folio worker limits, actual budget policies, alert URLs, migration roles for Sentinel, secrets and approved model mapping must be supplied before admission. No secret values appear in the registry. Gateway/observability service databases are platform-owned, outside product registrations. Publish schema plus valid/invalid fixtures; reject incompatible major versions, allow documented additive fields only, and version changes through two-peer review. Keep a migration window for old queue/eval records; never silently reinterpret old messages or reports.

| Binding       | Product consumes                                                                  | Owner                      |
| ------------- | --------------------------------------------------------------------------------- | -------------------------- |
| Database      | `DATABASE_URL` per role, direct session connection where needed                   | Shared services            |
| Broker        | `AMQP_URL`, vhost, queue, exchange, routing key and DLQ                           | Shared services            |
| S3            | `S3_ENDPOINT`, `S3_BUCKET`, scoped secret, optional signed staging URL origin     | Shared services + delivery |
| Gateway       | `LLM_GATEWAY_URL` (base includes `/v1`), `LLM_GATEWAY_KEY`, alias/config revision | Shared services            |
| Observability | `OTEL_EXPORTER_OTLP_ENDPOINT`, project/service identity, trace context            | Observability              |
| Alerts/eval   | scoped webhook / eval key and versioned HTTP contract                             | Observability              |
| Deployment    | Helm dependency version, registry image SHA, release pointer, namespace           | Delivery                   |

Environment variable names are proposed canonical bindings, not product refactor mandates; map existing product configuration without creating competing provider implementations. Establish contract fixtures in `contracts/` after G1. Source-of-truth metadata is registry configuration; credentials are secret references. Product-specific migrations, payloads and authorization remain local.

## 8. Remaining acceptance decisions

All three review registry names, provider capabilities, secrets and endpoints, connection/pool limits, retry topology, MinIO build/ingress, exact gateway budget mechanism and amounts, Folio multimodal/CI route, telemetry/eval/alert schema and rollback security. Record actual review PR/meeting evidence and due gates. The platform repo is authoritative after agreement; replace Lumen's provider-side `docs/shared-services.md` with a link rather than maintaining divergent copies. Product docs retain consumer-specific configuration. G1 does not require live platform, G2 does. See [architecture](architecture.md) and [implementation plan](implementation-plan.md).
