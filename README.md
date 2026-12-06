# Triad-Weave Platform

Shared cloud-native platform for Lumen, Folio and Sentinel, providing Kubernetes delivery, observability, persistent backing services, queue-driven worker autoscaling and a provider-independent LLM gateway.

| Property | Details |
| --- | --- |
| Repository | `Triad-Weave/Platform` (intended shared repository) |
| Design version | 0.1.0 |
| Updated | 2026-12-06 |
| Status | Architecture proposal, Lumen-owner direction agreed; joint and mentor review pending |
| Scope | Shared baseline PB-01–17, four-week mentorship |

## Products

- [Lumen](https://github.com/Triad-Weave/Lumen): permission-scoped document RAG.
- [Folio](https://github.com/Triad-Weave/Folio): validated invoice extraction and evaluation gate.
- [Sentinel](https://github.com/Triad-Weave/sentinel-incident-response-platform): incident investigation and human-approved rollback.

The product repositories own application logic, migrations, authorization, job semantics, prompts, scoring and UI. This repository owns the backing infrastructure, delivery, observability and common versioned contracts. No product needs its own permanent duplicate platform. Both peers approve every shared PR; product PRs follow the review ring.

## Design documentation

| Document | Purpose |
| --- | --- |
| [Architecture](docs/architecture.md) | System scope, topology, security, capacity, decisions and requirement coverage |
| [Shared services](docs/shared-services.md) | PostgreSQL/pgvector, RabbitMQ, MinIO, KEDA, configurable LiteLLM gateway and hard budget accounting |
| [Cluster and delivery](docs/cluster-delivery.md) | Local Kubernetes lifecycle, Helm library, CI, GitOps, scoped rollback and secrets |
| [Observability](docs/observability.md) | OTel, metrics/logs/dashboard, project alerts and compatible eval history |
| [Consumer contracts](docs/contracts.md) | Registry, bindings, queue, storage, gateway, delivery and observability interfaces |
| [Decision records](docs/architecture.md#111-detailed-decision-records) | Eight embedded decisions with alternatives and verification |
| [Decision register](docs/architecture.md#112-joint-design-review-and-integration-decision-register) | Cross-project requests, remaining decisions, owners and review evidence |
| [Implementation plan](docs/implementation-plan.md) | Four-week gates, capacity, handoff and Lumen parallel work |
| [Requirements traceability](docs/requirements-traceability.md) | All 17 PB requirements, test mapping and product integration coverage |
| [Engineering standards](docs/engineering-standards.md) | SENG 34213 engineering conventions, review, CI, testing, security and DoD |

## Ownership

| Component | Lead | Baseline |
| --- | --- | --- |
| Shared services | @ishara-dhanushan | PB-12–14 |
| Cluster and delivery | @IsuruKRanasundara | PB-01–08, PB-16; PB-17 optional |
| Observability | @NadeeshaMedagama | PB-09–11, PB-15 |

Mandatory allocation: 24 platform hours per member (72 total), plus 56 product hours per member. Product reviews: Folio reviews Lumen; Lumen reviews Sentinel; Sentinel reviews Folio. Record actual peer/mentor approvals before declaring G1 complete. PLT-01–03 proceed concurrently, then usable platform v1 Day 8 and G2 integrated skeletons Day 10. Do not defer shared work until all products are finished.

## Getting started

This is the initial design repository, not a runnable platform release. Required future prerequisites: supported Docker/WSL2 or Linux, local Kubernetes toolchain, Helm, Git and approved provider/project credentials supplied out of band. PLT-04 implements actual one-command bring-up/teardown and the Windows PowerShell/Linux Bash instructions. PLT-05/06 publishes chart/CI and actual pipeline/coverage badges; PLT-17 records deployed local URLs, exact release, fresh-clone instructions and verification. Until implemented, there are no runnable commands, public deployment, green badges or completed gate claims. Never commit real keys, passwords or connection strings.

## Backlog handoff

The delivery package includes a separate `tickets/` directory with 17 Must and four stretch tickets, prepared for manual GitHub issue creation. Copy only the fenced title/body contents and configure settings manually. The ticket files and package verification reports are local planning artifacts. The root `.gitignore` excludes `tickets/` and ZIP archives from version control. Keep the directory in your working copy for manual issue creation; it is not part of the committed repository. The root `.gitattributes` normalizes text files to LF. The formatter configuration also uses LF and ignores local tickets. The shared repo documentation uses stable PLT IDs until actual GitHub issue numbers are allocated. No publishing script is needed. See the package's ticket index for order, labels, assignments and dependency links.
