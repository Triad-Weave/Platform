# Observability and evaluation — detailed design

| Property  | Details                                                                        |
| --------- | ------------------------------------------------------------------------------ |
| Version   | 0.1.0                                                                          |
| Lead      | @NadeeshaMedagama                                                              |
| Reviewers | @ishara-dhanushan, @IsuruKRanasundara                                          |
| Baseline  | PB-09, PB-10, PB-15; PB-11 Should                                              |
| Status    | Proposed; existing Sentinel contract fixtures to be reconciled before approval |

## 1. Telemetry topology

One shared telemetry system; OTel SDK/helper and collector, Prometheus-compatible metrics storage, Loki logs, Grafana dashboards and Alertmanager. Select pinned, lightweight builds and bounded retention within the shared resource budget. No separate product monitoring stacks. The separate Observability tab referenced in Sentinel's supplied 52-page architecture was not available as a standalone document; do not silently supersede it. Sentinel's existing repository schema and documented metric/log contracts are the starting point. PLT-03 owns final reconciliation and publishes versioned fixtures.

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 30, "rankSpacing": 48}}}%%
flowchart TB
  L["Lumen"] --> O["OpenTelemetry Collector"]
  F["Folio"] --> O
  S["Sentinel and target services"] --> O
  K["Kubernetes and shared service metrics"] --> O
  O --> P[("Prometheus metrics")]
  O --> M[("Loki logs")]
  P --> G["Grafana service dashboards"]
  M --> G
  P --> A["Alertmanager"] --> R["Project webhook routing"]
  P --> Q["Scoped read-only query interface"]
  M --> Q
  Q --> S
  classDef product fill:#17405c,stroke:#63b3ed,color:#ffffff;
  classDef platform fill:#344538,stroke:#8dcc92,color:#ffffff;
  classDef control fill:#48385c,stroke:#c5a5ed,color:#ffffff;
  class L,F,S product;
  class O,K,P,M,G,A,R platform;
  class Q control;
```

Collector receives OTLP from product workloads, uses resource attributes and trusted discovery metadata to normalize identity, scrapes or collects infrastructure CPU/memory/replicas/restarts and queue/gateway metrics. Standard dashboards select project/service dynamically, no manual dashboard edit for new service. Bounded retention and cardinality; persistent store where evidence requires it. Loki/Prometheus admin endpoints private. Sentinel's read-only query tools must be scoped to approved target services and bounded templates/ranges/output. Do not expose raw chaos-controller telemetry, labels, ground truth or secrets through shared query path. Namespace isolation alone is not sufficient when telemetry is centralized; enforce query authorization and exclude/redact ground-truth sources before storage visible to agent. No shared model prompts or raw document bytes.

## 2. Contract and dashboard metrics

| Field                   | Contract                                                                                                                                                            |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| project                 | lumen, folio, sentinel; authoritative namespace/service registry                                                                                                    |
| service                 | stable registered service name, low cardinality                                                                                                                     |
| namespace, pod, version | derived from workload metadata; version commit SHA                                                                                                                  |
| request ID              | accepted/gateway-issued correlation ID, propagated `X-Request-ID`; log only, not metric label                                                                       |
| trace context           | W3C `traceparent` when applicable; full distributed tracing PB-11 optional                                                                                          |
| JSON log                | `ts`, `level`, `msg`, `service`, `project`, `request_id`, optional `trace_id`, `route`, `status`, `duration_ms`, `error.type`, sanitized `error.message`, `version` |

PB-09 minimum request rate, error rate, latency, CPU, memory and JSON logs carrying request ID via standard OTel instrumentation. Record HTTP duration in seconds using route templates rather than raw paths, method/status; use histogram for latency distributions. Proposed Sentinel names `http_server_request_duration_seconds`, `http_client_request_duration_seconds`, `db_pool_connections_in_use`, `db_pool_size`, `db_pool_wait_seconds`; reconcile exporter suffix/units and fixtures. Rate and 5xx share from counts, p95 from histogram with bucket boundaries; empty denominators report unavailable not zero. CPU/memory from collector/kube metrics. Standard dashboard variables project/service and namespace, panels for traffic, 5xx, latency, CPU, RAM, replicas/restarts; ensure scrape target and dashboard appears automatically for new fixture service. Workers expose jobs/processing duration/failure counts where applicable; no fake HTTP metrics. Track queue ready/unacked/DLQ and replica counts, gateway tokens/cost/time by project and feature, DB pool capacity/wait, storage disk and outbox backlog. Lumen adds first validated words TTFT, recall/eval, ingestion/indexing, citation errors; Folio tier/cost/review age, queue and validation; Sentinel order rate, non-decline payment failures, fault-to-alert, tool calls, investigation outcomes. Never use per-request/user/document IDs as metric labels. Do not record secrets/PII, source passages, invoice payload, raw agent prompts or ground-truth fault descriptors. Logs distinguish error category, not raw exceptions containing data. Test redaction and visibility with sentinel marker strings in fixtures.

## 3. Alerts and authenticated webhook routing

Alert rules carry `project`, `service`, `severity` labels and safe summary/description. Registry maps project to registered URL and secret ref. Alertmanager v4 JSON payload, `groupKey`, `status`, `commonLabels`, `alerts` with fingerprint, startsAt/endsAt, labels and annotations. Authenticate per receiver via approved bearer or mTLS mechanism; TLS as appropriate, validate schema, reject wrong project, invalid key or oversized payload. Reject unknown labels/default route to controlled platform sink; do not broadcast across products. Dedup repeat/resolved notifications using fingerprint + status/start time and product-defined incident semantics; bounded retry/backoff, no infinite loops, delivery errors observable. Lumen proposes `/api/v1/internal/alerts`; Folio and Sentinel register exact routes. The platform does not implement product-specific incident or retry UI.

```mermaid
%%{init: {"sequence":{"wrap":true,"width":105,"actorMargin":28,"messageMargin":32,"diagramMarginX":12,"actorFontSize":14,"messageFontSize":14,"noteFontSize":13,"boxMargin":8},"themeVariables":{"actorBkg":"#17405c","actorBorder":"#63b3ed","actorTextColor":"#ffffff","activationBkgColor":"#344538","activationBorderColor":"#8dcc92","labelBoxBkgColor":"#48385c","labelBoxBorderColor":"#c5a5ed","labelTextColor":"#ffffff","noteBkgColor":"#594323","noteBorderColor":"#e5b66a","noteTextColor":"#ffffff"}}}%%
sequenceDiagram
  participant S as Service
  participant P as Metrics and rules
  participant A as Alertmanager
  participant W as Project webhook
  S->>P: Standard telemetry
  P->>A: Firing alert with project label
  A->>A: Match registered receiver
  alt Known project
    A->>W: Authenticated v4 alert payload
    W->>W: Validate and deduplicate
    W-->>A: Accepted or retryable failure
  else Unknown project
    A->>A: Safe platform diagnostic only
  end
```

Sentinel uses at least three rules and each Must fault alerts within 3 min. Candidate rules from Sentinel design: ServiceHighErrorRate (5xx >5% over 1m, for 1m), ServiceHighLatencyP95 (p95 >500 ms over 1m, for 1m), ServiceNotReady (available < desired, for 1m), PaymentFailuresHigh (non-decline failure share >5%, for 1m). Candidate scrape/eval intervals 15s, group_wait 10s. Conservative timing example 15s scrape +60s window +60s for +15s eval +10s grouping ≈160s, excluding network/processing; measure all Must fault types, do not claim pass from arithmetic. Sentinel must not be able to read fault truth via rules/annotations. Test healthy/no alert, exact label routing (all three), invalid/unknown labels, repeat alert, expired/revoked key, failed receiver and recovery, actual fault-to-alert (product records UTC timestamps). Preserve route-specific delivery evidence without secrets.

## 4. Evaluation format and history

PB-15 single format and shared history dashboard. Sentinel branch already has [`platform/eval/schema/eval-result.v1.schema.json`](https://github.com/Triad-Weave/sentinel-incident-response-platform/blob/chore/initial-import/platform/eval/schema/eval-result.v1.schema.json). Preserve required fields and strict root shape; do not invent incompatible top-level `commit_sha`, `status` or `dataset_version`. Record dataset/config/route versions in `metadata`. The following is compatible in shape with the existing schema (proposed fixture, not actual measured result):

```json
{
  "schema_version": "eval-result/v1",
  "run_id": "example-lumen-run",
  "project": "lumen",
  "suite": "golden-and-leak",
  "created_at": "2026-12-06T00:00:00Z",
  "git_sha": "0000000000000000000000000000000000000000",
  "prompt_version": "example-v1",
  "model": "lumen-chat@route-example",
  "judge_model": null,
  "repeats": 1,
  "passed": false,
  "failure_reasons": ["Illustrative fixture, not a real evaluation"],
  "metrics": { "recall_at_5": null, "permission_leaks": null },
  "items": [
    { "item_id": "example-item", "passed": false, "metrics": { "leak": null } }
  ],
  "metadata": {
    "dataset_version": "example-v1",
    "dataset_sha256": "example-placeholder",
    "model_route_revision": "example-revision",
    "embedding_config": "example-config",
    "metric_units": { "recall_at_5": "ratio", "permission_leaks": "count" },
    "denominators": { "golden": 40, "leak_executions": 60 }
  }
}
```

Existing root required: `schema_version`, `run_id`, `project`, `suite`, `created_at`, `git_sha`, `prompt_version`, `model`, `repeats`, `passed`, `metrics`, `items`. Optional `judge_model`, `failure_reasons`, `metric_ranges`, `metadata`. Metrics numeric/null; per-item required `item_id`, `passed`, `metrics`, supports repeat/details. Review dataset and multiple model routes in metadata, version/units/denominator rules; publish one schema and shared validator compatible with Python and TypeScript; keep prior reports readable, version breaking changes. Example fixture is intentionally not a PASS. Actual reports validate timestamps, exact hashes/versions, bounded payload sizes, finite numbers and correct metrics. For comparisons, only comparable suite, dataset, scorer, model/config and repeat policy; no falsely comparable cross-product score. Optional metrics absent/null rather than fabricate zero. No raw documents, invoice data, secret prompts or hidden truth in agent-visible dashboards. Eval store is separate from agent tools and project DB roles; scoped writer and approved read access.

| Project  | Metrics and evidence                                                                                                                                                                                     |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lumen    | recall_at_5 ratio; faithfulness ratio; citation accuracy ratio; permission_leaks count; median TTFT ms; average cost USD/answer (query+generation); 40+ golden and 30+ adversarial ×2 scopes, zero leaks |
| Folio    | field accuracy ratio; all-fields-correct ratio; straight-through ratio; time ms/invoice and USD/invoice by tier; 60+ labelled and comparable 20-invoice CI subset; no loss/duplicates                    |
| Sentinel | service/fault accuracy; action correctness; median alert-to-finding ms; tool calls; USD/investigation; >=8 scenarios, scoped tools, no truth leaks                                                       |

Authenticated `POST /v1/eval/runs` (proposed), `GET /v1/eval/runs?project=&suite=&limit=` scoped to approved consumers; immutable `(project,run_id)` with hash: same content replay idempotent, different content 409, invalid schema 400/422 as agreed, unauthenticated 401, mismatched project 403, unavailable 503. Derive project identity from key; reject caller spoofing; product keeps committed local report and sends through approved operator/CI route. Use persistent DB if chosen or equivalent durable store with indexed `(project,suite,created_at)`; preserve immutable run metadata and artifact refs. Dashboard history per project, trend lines, status, suite/config filters, cost and latency, clearly label unavailable/failed runs and hard failures. Do not expose arbitrary artifact URLs; use validated references.

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 30, "rankSpacing": 48}}}%%
flowchart TB
  L["Lumen eval runner"] --> V["Authenticated schema validator"]
  F["Folio eval runner and CI"] --> V
  S["Sentinel eval CLI"] --> V
  V --> A{"Valid and authorized?"}
  A -->|Yes| D[("Immutable eval history")]
  A -->|No| E["Typed rejection; no write"]
  D --> G["Shared Grafana history dashboard"]
  classDef product fill:#17405c,stroke:#63b3ed,color:#ffffff;
  classDef platform fill:#344538,stroke:#8dcc92,color:#ffffff;
  classDef pending fill:#594323,stroke:#e5b66a,color:#ffffff;
  classDef failed fill:#632b37,stroke:#f09aa9,color:#ffffff;
  class L,F,S product;
  class V,D,G platform;
  class A pending;
  class E failed;
```

G1 review schema with Sentinel actual fixtures; G2 validator and smoke examples; G3 actual reports from three products and history view. Test invalid schema, malformed timestamp/nonfinite metric, cross-project spoof, replay same/different content, store restart and retention, query bounds, failed hard invariant shown, all projects visible and actual reports not fixtures. Folio CI regression gate remains product-specific; platform stores comparison evidence. Shared history must not hide zero leak or zero loss failures.

## 5. Optional traces and capacity

PB-11 Should: after Must telemetry works, propagate traceparent across API/worker/gateway and Sentinel Orders→Payments, link logs to span/trace ID, choose bounded trace backend, sample with controlled retention, redact sensitive attributes; ensure no truth leak. Do not add heavy trace backend to default profile if PB-02 fails. PLT-19 owns optional tracing. Measure memory/CPU/disk for each product under the PB-02 reference profile defined in architecture §10. Sentinel proposes observability 1.9 GB (not measured). Reduce retention/cardinality before dropping mandatory telemetry. PLT-14–16 implement, PLT-17 integrates; document pending separate Observability contract, exact exporter labels/metrics names, auth mechanism, store/dashboard implementation, retention, shared schema version and actual review evidence.
