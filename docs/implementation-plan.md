# Implementation plan and ownership

The Shared Platform project board tracks the [platform backlog](https://github.com/Triad-Weave/Platform/issues). The architecture, contracts and timebox are subject to joint design review. Shared PRs require both peers' approvals; product PRs use the review ring. Platform development and product development proceed in parallel against versioned contracts.

## Gate sequence

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 30, "rankSpacing": 48}}}%%
flowchart LR
  G1["G1 / Day 5: reviewed contracts"] --> P["Day 8: platform v1"]
  G1 --> L["Product skeletons and frozen datasets"]
  P --> G2["G2 / Day 10: three deployed slices"]
  L --> G2
  G2 --> G3["G3 / Day 15: shared eval baselines"]
  G3 --> G4["G4 / Day 20: evidence and demos"]
  classDef gate fill:#17405c,stroke:#63b3ed,color:#ffffff;
  classDef task fill:#344538,stroke:#8dcc92,color:#ffffff;
  class G1,G2,G3,G4 gate
  class P,L task
```

Week 1: three platform proposals and feasibility spikes (PLT-01–03), product design review and contract fixtures; PLT-04, PLT-08 and PLT-14 each begin with two hours of local implementation/prototyping. Week 2: PLT-04 bootstrap, PLT-05/06 delivery, PLT-08–13 backing services, PLT-14/15 monitoring, PLT-07 GitOps/rollback skeleton; Day 8 usable v1, Day 10 integrated product slices. Week 3: harden usage, eval history (PLT-16), three baselines; final rollback and other evidence by G4. Week 4: PLT-17 fresh-clone/capacity, remaining Must verification, improvements and demos. PLT-18–21 are optional PB-03, PB-11, PB-16 and PB-17 respectively; they are outside the 72-hour mandatory allocation. Split each cross-gate issue into thin Day 8/10 deliverable and remaining tests with final acceptance after integration. Product development may proceed against agreed interfaces. Each team member leads a platform component; steward rotates from Week 3. Risks: gateway hard-budget verification and scoped rollback may exceed estimate; spike before G1, escalate/reallocate rather than drop Musts.

## Allocation

| Lead               | Design | Implementation | Integrated verification | Total |
| ------------------ | -----: | -------------: | ----------------------: | ----: |
| @ishara-dhanushan  |      8 |             14 |                       2 |    24 |
| @IsuruKRanasundara |      8 |             14 |                       2 |    24 |
| @NadeeshaMedagama  |      8 |             14 |                       2 |    24 |
| Total              |     24 |             42 |                       6 |    72 |

Approximate 10/10/2/2 platform hours per week per member; design 8h plus early 2h implementation spike in Week 1. Estimates are aggressive and include review/verification work; renegotiate if spikes fail. 56 product hours remain per member. PLT-17 is shared 2h each. Cross-project acceptance is also part of individual product tickets and not all charged to PLT-17.

## Lumen parallel work

| Existing issue | Can start before complete platform?             | Required shared interface for acceptance                 |
| -------------- | ----------------------------------------------- | -------------------------------------------------------- |
| LUM-01         | Yes                                             | G1 candidate, contract agreement and actual peer reviews |
| LUM-02         | Yes                                             | Shared Helm/CI/GitOps for deployment (PLT-04–07)         |
| LUM-03         | Yes, freeze before tuning                       | Eval schema (PLT-03/16) for final reporting              |
| LUM-04         | Yes, disposable pgvector tests                  | PLT-08 roles, network                                    |
| LUM-05         | Yes, local disposable S3 tests                  | PLT-10 and PLT-08                                        |
| LUM-06         | Yes, local RabbitMQ/tests                       | PLT-09/08/10                                             |
| LUM-07         | Yes, parser/index fixture tests                 | PLT-12/13 real embeddings and PLT-08/11                  |
| LUM-08         | Yes, real local DB and deterministic embeddings | PLT-08/12/13                                             |
| LUM-09         | Yes, fixture stream tests                       | PLT-12/13 and delivery ingress                           |
| LUM-10         | Yes, deterministic crash/retry tests            | PLT-08–11 and real integrated recovery                   |
| LUM-11         | Runner/fixtures yes                             | PLT-12/13/16 real runs                                   |
| LUM-12         | Instrumentation yes                             | PLT-14/15 and network policies                           |
| LUM-13         | Development tuning after dataset freeze         | Actual platform and real eval                            |
| LUM-14         | Draft docs yes                                  | G4 all Must evidence                                     |

By G2 demonstrate real upload, queue, index and scoped cited answer. Full app not required before G2. Keep Lumen Next.js/FastAPI/SQLAlchemy, PostgreSQL sessions, PDF/Markdown only, 300-document batch, owner-agreed defaults. No extra format or changed SRS. Never make direct upstream model calls even during development; use mock gateway fixtures or a local instance of the same platform gateway. Product-local disposable service instances are for tests only, not alternate delivery infrastructure. Run actual cluster/model acceptance, not fixture-only tests.

## Repository responsibilities

Platform owns provider configuration, shared service contracts and infrastructure implementation. Product repositories own their application code and consumer settings. Track platform work in the Shared Platform board and link blocking PLT issues from the corresponding product issues. Maintain the canonical provider-side design in this repository; product architecture documents reference the shared contracts and retain product-specific settings.

Planned implementation layout: `docs/`, `config/`, `charts/service-lib/`, `platform/{delivery,observability,shared-services}/`, `gitops/`, `.github/workflows/`, `scripts/` and `tests/`. Branch protection and review policy follow the [engineering standards](engineering-standards.md).

## Gate-level deliverables and handoff order

| Gate         | Required platform slice                                                                                                                                            | Product acceptance dependency                                                     |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| Day 4/5 G1   | PLT-01–03: reviewed contract docs, decision register, capability/rollback spikes, resource risks, named unresolved items                                           | Product design reviews can proceed against approved interfaces                    |
| Day 6–8 v1   | PLT-04 bootstrap; PLT-05 chart; PLT-06 CI; PLT-08–12 backing services and route; PLT-13 safe admission; PLT-14/15 basic telemetry and alert routing; PLT-07 GitOps | G2 slice is built against actual service endpoints; no direct provider escape     |
| Day 9–10 G2  | Reconcile all skeletons, verify persistent provisioning and model calls, platform smoke tests; publish versioned release and contracts                             | Lumen real upload/index/answer; Folio real invoice; Sentinel fault/alert/incident |
| Day 11–15 G3 | PLT-16 shared history; complete CI allowance and eval hook; actual results with all three products                                                                 | Publish model-run results and reviewed baseline targets                           |
| Day 16–20 G4 | PLT-17 fresh clone, resource and recovery reports, safe rollback, review and demo                                                                                  | All Musts proven; Should/Could explicitly deferred when necessary                 |

The 24-hour platform allowance per member is approximate, not a guarantee. Each ticket has an estimate, assigned owner and acceptance checkpoint. A failed feasibility spike triggers a scope/effort review with all leads; split work into sub-issues if a branch exceeds five working days. Do not drop a mandatory capability to preserve a numeric estimate. PLT-17 is assigned to all three members, with each owning their component evidence; test each product in its own repository, with shared infrastructure evidence linked here.

## Workflow and repository policy

Use `main` for protected releases, `develop` for integration, one feature/fix branch per issue, and release tags with SemVer. Use stable PLT IDs in issue titles and the corresponding GitHub issue numbers in links. Use `Refs #<actual>` for partial work and `Closes #<actual>` only when the issue is satisfied. Both peers approve every shared PR, with the review ring unchanged for product PRs. Release gates G1–G4 follow the four-week mentorship schedule. Use a phase field Design for design tasks and Development for implementation tasks, milestone G1–G4 (or existing equivalent names), priority label and epic label. See [engineering standards](engineering-standards.md).

## Review evidence

G1 review records, model selections, daily budgets, approved versions, topology and measured resource use are tracked in the [decision register](architecture.md#112-joint-design-review-and-integration-decision-register). Record model capability tests, live cluster results and product acceptance evidence at the relevant gates. The [Sentinel verification report](https://github.com/Triad-Weave/sentinel-incident-response-platform/blob/chore/initial-import/docs/verification-report.md) identifies cluster, evaluation and acceptance checks that remain outstanding.
