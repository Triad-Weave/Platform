# Triad-Weave Platform

Shared cloud-native platform for Lumen, Folio and Sentinel, providing Kubernetes delivery, observability, persistent backing services, queue-driven worker autoscaling and a provider-independent LLM gateway.

| Property       | Details                                                         |
| -------------- | --------------------------------------------------------------- |
| Repository     | [Triad-Weave/Platform](https://github.com/Triad-Weave/Platform) |
| Design version | 0.1.0                                                           |
| Updated        | 2026-12-06                                                      |
| Status         | G1 shared-service candidate; both peer approvals pending        |
| Scope          | Shared baseline PB-01–17, four-week mentorship                  |

## Products

- [Lumen](https://github.com/Triad-Weave/Lumen): permission-scoped document RAG.
- [Folio](https://github.com/Triad-Weave/Folio): validated invoice extraction and evaluation gate.
- [Sentinel](https://github.com/Triad-Weave/sentinel-incident-response-platform): incident investigation and human-approved rollback.

The product repositories own application logic, migrations, authorization, job semantics, prompts, scoring and UI. This repository owns the backing infrastructure, delivery, observability and common versioned contracts. No product needs its own permanent duplicate platform. Both peers approve every shared PR; product PRs follow the review ring.

## Design documentation

| Document                                                                                            | Purpose                                                                                             |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| [Architecture](docs/architecture.md)                                                                | System scope, topology, security, capacity, decisions and requirement coverage                      |
| [Shared services](docs/shared-services.md)                                                          | PostgreSQL/pgvector, RabbitMQ, MinIO, KEDA, configurable LiteLLM gateway and hard budget accounting |
| [Cluster and delivery](docs/cluster-delivery.md)                                                    | Local Kubernetes lifecycle, Helm library, CI, GitOps, scoped rollback and secrets                   |
| [Observability](docs/observability.md)                                                              | OTel, metrics/logs/dashboard, project alerts and compatible eval history                            |
| [Consumer contracts](docs/contracts.md)                                                             | Registry, bindings, queue, storage, gateway, delivery and observability interfaces                  |
| [Decision records](docs/architecture.md#111-detailed-decision-records)                              | Eight embedded decisions with alternatives and verification                                         |
| [Decision register](docs/architecture.md#112-joint-design-review-and-integration-decision-register) | Cross-project requests, remaining decisions, owners and review evidence                             |
| [Implementation plan](docs/implementation-plan.md)                                                  | Four-week gates, capacity and product integration                                                   |
| [Requirements traceability](docs/requirements-traceability.md)                                      | All 17 PB requirements, test mapping and product integration coverage                               |
| [Engineering standards](docs/engineering-standards.md)                                              | SENG 34213 engineering conventions, review, CI, testing, security and DoD                           |

## Ownership

| Component            | Lead               | Baseline                        |
| -------------------- | ------------------ | ------------------------------- |
| Shared services      | @ishara-dhanushan  | PB-12–14                        |
| Cluster and delivery | @IsuruKRanasundara | PB-01–08, PB-16; PB-17 optional |
| Observability        | @NadeeshaMedagama  | PB-09–11, PB-15                 |

Mandatory allocation: 24 platform hours per member (72 total), plus 56 product hours per member. Product reviews: Folio reviews Lumen; Lumen reviews Sentinel; Sentinel reviews Folio. PLT-01–03 establish the shared contracts in parallel for G1, followed by platform v1 on Day 8 and integrated product skeletons on Day 10. See the [implementation plan](docs/implementation-plan.md) for review and delivery checkpoints.

## Development status

The platform is in the architecture and design phase. Implementation is tracked in [GitHub Issues](https://github.com/Triad-Weave/Platform/issues).

## Prerequisites

- Docker on Linux or Docker with WSL 2 support on Windows.
- Local Kubernetes toolchain, Helm and Git.
- Approved model-provider credentials and project-scoped service credentials for integration testing.

The cluster lifecycle, installation instructions and versioned runtime prerequisites are tracked in [PLT-04](https://github.com/Triad-Weave/Platform/issues/4). Keep credentials outside version control and follow the [engineering standards](docs/engineering-standards.md).
