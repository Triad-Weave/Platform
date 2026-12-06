# Cluster and delivery — detailed design

| Property  | Details                              |
| --------- | ------------------------------------ |
| Version   | 0.1.0                                |
| Lead      | @IsuruKRanasundara                   |
| Reviewers | @ishara-dhanushan, @NadeeshaMedagama |
| Baseline  | PB-01–08; PB-16 Should; PB-17 Could  |
| Status    | Proposed for joint design review     |

## 1. Deployment target and bootstrap

One local Kubernetes cluster per development environment. k3d/k3s is the proposed distribution; confirm supported Kubernetes >=1.30 and actual NetworkPolicy enforcement with Sentinel R-2. Choose pinned compatible releases for cluster, ingress, Helm, Argo CD, secret controller, KEDA and observability. Use Docker/WSL2 on Windows or Docker on Linux; verify actual available RAM/disk and host prerequisites before creation. Do not use three independent product platforms. Local Kubernetes is the assessed deployment; cloud IaC is PB-17 Could. Choose cluster name, ingress origin, port and storage profile once in registry. Do not hardcode host-specific IP addresses. A proposed command interface is `platform up`, `platform down`, `platform verify`; concrete script paths and PowerShell/Bash instructions are delivered by PLT-04, not claimed executable now. Non-destructive teardown by default when supported; document host volume retention or export/restore, require explicit destructive reset. A PVC surviving a pod is distinct from surviving cluster removal.

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 30, "rankSpacing": 48}}}%%
flowchart TB
  A["Preflight Docker / disk / RAM / tools"] --> B["Create local cluster and retained storage"]
  B --> C["Bootstrap Argo CD and secrets controller"]
  C --> D["Reconcile registry and namespaces"]
  D --> E["Install shared services and observability"]
  E --> F["Reconcile selected product profile"]
  F --> G["Readiness and connectivity smoke checks"]
  G --> H{"All required checks pass?"}
  H -->|Yes| I["Record cluster release and evidence"]
  H -->|No| J["Fail with safe diagnostic; retry idempotently"]
  classDef product fill:#17405c,stroke:#63b3ed,color:#ffffff;
  classDef platform fill:#344538,stroke:#8dcc92,color:#ffffff;
  classDef pending fill:#594323,stroke:#e5b66a,color:#ffffff;
  classDef failed fill:#632b37,stroke:#f09aa9,color:#ffffff;
  class A,B,C,D,E,G,I platform;
  class F product;
  class H pending;
  class J failed;
```

Bootstrap minimum root of trust (cluster, GitOps controller, sealed secrets key/recovery) then reconcile desired state from Git, not ad hoc installs. Idempotent retries, bounded readiness timeout, clear failure exit, documented teardown. Default profile platform + one selected product; optional all-products profile. Test clean clone, repeated bring-up, pod restart, retained/recovered storage, down and explicit reset. Measure host memory, Docker/WSL VM, pod RSS and disk without double counting. No real customer data in fixtures.

## 2. Helm library and product release contract

One versioned shared library chart, `service-lib`, published as an OCI artifact via agreed registry location. Sentinel currently expects `oci://ghcr.io/cohort-platform/charts/service-lib`; align this placeholder with the actual organization package and update product references once, not fork charts. Each web/API/worker/service uses a thin application chart referencing the same library release. Product-specific NetworkPolicy, RBAC and business config live in product GitOps values or registered overlays; common templates owned here. Standard labels `app.kubernetes.io/name`, `app.kubernetes.io/instance`, `app.kubernetes.io/version`, `project`, `service`, namespace. Define resource requests/limits, service account, non-root securityContext, readiness/liveness (startup probe for slow bootstrap), port/service, scrape metadata, config/secret references and rollout strategy. `/healthz` reports process liveness, `/readyz` reports essential dependencies and graceful shutdown; no external-provider liveness dependency. Worker probes use worker health state (not fake HTTP success), with common equivalent contract. Support long-lived SSE (Lumen POST fetch and Sentinel EventSource), disable buffering and set tested timeout. Browser-facing signed MinIO path only if signature/host/path/CORS/limit tests pass. TLS, restricted ingress and no administrative exposure.

| Value                             | Required validation                                               |
| --------------------------------- | ----------------------------------------------------------------- |
| `project`, `service`, `namespace` | registry membership and canonical labels                          |
| `image.repository`, `image.tag`   | approved registry, immutable SHA release tag (digest captured)    |
| `replicaCount`, `resources`       | bounded nonzero requests/limits, KEDA bounds if worker            |
| `health`, `ports`, `service`      | correct liveness/readiness, safe service type                     |
| `env`, `secretRefs`               | no literal credential values, required bindings present           |
| `metrics`                         | scrape configuration/OTel identity matches observability contract |
| `ingress`, `serviceAccount`       | allowed host/path, TLS, named least-privilege service account     |

Chart validation: Helm lint and template representative Python API, Node/Next.js web, worker, Sentinel targets; schema and Kubernetes validation including installed CRDs; run actual cluster smoke. Each consumer should adopt library, not copy templates. A rollback of image cannot reverse migrations: require forward/backward-compatible schema/message changes, migration readiness, and explicit recovery plan for breaking changes.

## 3. Reusable CI and GitOps promotion

One GitHub Actions reusable workflow with documented inputs for language/setup, lockfile, working directory, lint/format/typecheck, build, unit and integration commands, container context/Dockerfile, artifact and deployment metadata. Project adoption approximately 20 lines as PB-05 expects, without weakening required checks. Pin action releases/SHAs, use least-privilege token permissions and immutable full-commit SHA image tags. Feature push lint/format/build/unit; PR and integration branch integration tests (ephemeral real DB/service fixtures), dependency/image/secret scanning before promotion. Report >=80% new code lines/branches and >=90% critical logic branches; upload coverage artifacts; no unresolved high/critical dependency risks without explicit resolution (do not mark pass). Build once; promote same verified image digest to GitOps staging, release to main via approved tagged SemVer. `develop` is integration/default; `main` protected release. Git desired state, not `kubectl apply` in CI, is deployment authority. Argo CD reconciles platform and product versions. Sentinel R-3 asks ~30s refresh; test actual reconcile delay rather than promise.

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 30, "rankSpacing": 48}}}%%
flowchart LR
  P["Product PR / push"] --> C["Reusable CI"]
  C --> T["Lint / build / tests / scan"] --> Q{"Checks pass?"}
  Q -->|No| X["Block promotion"]
  Q -->|Yes| I["Publish SHA-tagged image"] --> G["Reviewed GitOps release pointer"] --> A["Argo CD reconciles"] --> S["Staging smoke and history"]
  classDef product fill:#17405c,stroke:#63b3ed,color:#ffffff;
  classDef platform fill:#344538,stroke:#8dcc92,color:#ffffff;
  classDef pending fill:#594323,stroke:#e5b66a,color:#ffffff;
  classDef failed fill:#632b37,stroke:#f09aa9,color:#ffffff;
  class P product;
  class C,T,I,G,A,S platform;
  class Q pending;
  class X failed;
```

### 3.1 Folio CI evaluation boundary

Folio FR-EV-03 gates prompt/schema/model configuration changes on frozen 20-invoice subset vs main; reject drop >2 percentage points or cost increase >20%, with NFR-06 <=10 min and <=$0.50 total gate. Folio owns scorer, threshold, baseline comparability and zero-cost baseline decision; platform provides protected eval workflow hook and authenticated gateway connectivity. Use dedicated scoped CI key and allowance, trusted runner on isolated network or controlled private route. Do not expose provider secrets or gateway admin/public unrestricted port. Never execute untrusted PR code with secrets or `pull_request_target` checkout of arbitrary head. For external/untrusted code use deterministic tests without secrets; run real comparison in approved isolated workflow against reviewed immutable commit using constrained credential, read-only checkout, budget cap, no arbitrary outbound. Branch protection requires applicable real eval result before merge; missing result is not green. Candidate and baseline run IDs, dataset hash, prompt/config/model revisions and actual costs preserved; cached baseline only when comparable and approved. If gateway unreachable, fail/block rather than skip or direct provider call.

## 4. Rollback and deployment history

PB-07 requires one-action rollback for every service and tool-queryable history. Sentinel R-1 needs a narrow `RollbackRequest` control surface. Proposed CRD `platform.cohort.dev/v1` and read-only API in contracts §5. An authorized operator may invoke rollback for registered service; Sentinel executor may create/get/watch request only for `shop-orders`/`shop-payments` and only after product responder approval. Controller alone can modify desired-state Git, with credential restricted to platform GitOps path/repo and allowed release pointers (repository protections and server-side checks; RBAC alone cannot restrict CRD spec field values). Validate project/namespace/target against registry and admission; reject stale expected revision, unknown app, arbitrary repo/branch/path, no previous version, duplicated/conflicting request. Never give agent/executor Git, Secret, deployment patch or unrestricted pod privileges. Serialize operations per application and idempotently reconcile request UID; controller records audit history, previous stable version, commit, final desired and observed state. Restore previous known deploy pointer via Git commit, wait Argo Synced/Healthy; failed reconcile is explicit failure not success. Rollback only image/release; database breaking changes need explicit approved recovery plan. Automated recovery for a failed reconcile must not initiate unapproved further product actions. Read-only history query scoped by project/application, bounded limit, no arbitrary Git access.

```mermaid
%%{init: {"sequence":{"wrap":true,"width":105,"actorMargin":28,"messageMargin":32,"diagramMarginX":12,"actorFontSize":14,"messageFontSize":14,"noteFontSize":13,"boxMargin":8},"themeVariables":{"actorBkg":"#17405c","actorBorder":"#63b3ed","actorTextColor":"#ffffff","activationBkgColor":"#344538","activationBorderColor":"#8dcc92","labelBoxBkgColor":"#48385c","labelBoxBorderColor":"#c5a5ed","labelTextColor":"#ffffff","noteBkgColor":"#594323","noteBorderColor":"#e5b66a","noteTextColor":"#ffffff"}}}%%
sequenceDiagram
  participant U as Responder
  participant E as Sentinel executor
  participant R as Rollback controller
  participant G as GitOps repo
  participant A as Argo CD
  U->>E: Approved action via Sentinel
  E->>R: Create scoped RollbackRequest
  R->>R: Validate target and expected revision
  alt Valid and previous version exists
    R->>G: Commit previous release pointer
    G-->>R: Commit SHA
    A->>G: Reconcile desired state
    A-->>R: Observed sync and health
    R-->>E: Status and history reference
  else Stale or forbidden or unavailable
    R-->>E: Explicit failure, no mutation
  end
```

Test good deployment, bad SHA, previous release restoration via one action, history query, stale revision, concurrent requests, duplicate request, controller restart after Git commit, failed health, unauthorized namespaces/app fields and absence of executor Git/cluster mutation permissions. Compare actual image digest before/after and Git commit; Sentinel verifies error recovery/mitigation separately. Sentinel G2 permits a placeholder finding but requires a live deployment and alert.

## 5. Secrets and network enforcement

Sealed Secrets proposal for encrypted-in-Git values; use local `.env` ignored and `.env.example` placeholders, GitHub Secrets for CI, service-scoped Secret refs, no upstream provider key outside gateway. Generate bootstrap credentials and sealing key out of band, store backup/recovery securely, test key rotation/reseal, namespace binding and invalid secret readiness. Never log secret URLs, cookies, bearer tokens, raw prompts or unredacted connection strings. Restrict GitHub permissions, workload service accounts and namespace role bindings. Default-deny ingress/egress with explicit approved flows; gateway upstream egress via approved endpoints, product pods cannot reach direct model provider; Sentinel MCP cannot reach chaos truth, even via logs/metrics. Validate actual network policy on selected CNI; native NetworkPolicy is additive and has no domain-name allow-list, so changing one allow policy is not necessarily deny. Provider egress must be controlled by approved mechanism; no arbitrary external URL. Isolate gateway internals, DB, RabbitMQ management, MinIO admin and observability ingestion/read/admin endpoints. Test positive allowed and negative denied connections, RBAC `can-i` plus actual request, not only YAML lint.

## 6. Optional work and handoff

PB-16 golden path under 30 min: sample thin service chart, CI, probes, metrics, GitOps registration, measured onboarding from fresh clone by teammate; not part of mandatory closure. PB-17 managed cloud via IaC is Could, isolated from the required local deployment profile, no real cloud spend without approval, no migration of Lumen text outside cluster. PLT-02 settles contracts; PLT-04–07 implement. PLT-17 verifies PB-01/02/04–08 integrated evidence. PLT-20/21 cover optional golden path/cloud. Capture actual feedback, runner access, controller API names, chart OCI coordinates, version pins, policy capability and measured timings; both peer approvals needed.
