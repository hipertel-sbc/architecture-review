# Architecture Decision Records (ADRs)

All major architecture decisions for HiperTel SBC are recorded here. Each decision is immutable once accepted — to change a decision, create a new ADR that supersedes it.

## ADR-001: SIP Engine — OpenSIPS + RTPEngine
**Status:** Accepted  
**Date:** 2026-12-26  
**Decision:** Use OpenSIPS as the SIP proxy/B2BUA and RTPEngine for media handling.  
**Rationale:** OpenSIPS provides B2BUA mode with dialog persistence, REST API for external routing, and kernel-mode media forwarding via RTPEngine. Evaluated against Kamailio (less B2BUA capability) and FreeSWITCH (overkill for SBC, Class 5 oriented).  
**Document:** [07-production-architecture.html](docs/architecture/07-production-architecture.html)

## ADR-002: Backend Language — Go Single Binary
**Status:** Accepted  
**Date:** 2026-12-26  
**Decision:** Build the routing engine and API server as a single Go binary with 21 internal services communicating via gRPC.  
**Rationale:** CGRateS-inspired multi-service-in-one-binary pattern. Go provides: compiled performance, built-in concurrency, single deployment artifact, small memory footprint. gRPC for internal service boundaries allows future split into microservices if needed.  
**Document:** [01-backend-services-architecture.html](docs/architecture/01-backend-services-architecture.html)

## ADR-003: Database — PostgreSQL + Redis
**Status:** Accepted  
**Date:** 2026-12-27  
**Decision:** PostgreSQL for persistence (via Patroni HA), Redis for caching/sessions/queues.  
**Rationale:** PostgreSQL over MySQL for: Row-Level Security (tenant isolation), Apache 2.0 license (no GPL risk for on-prem), JSONB+GIN indexes, declarative partitioning for CDRs, materialized views for analytics. Class 5 switch stays on MySQL (different requirements).  
**Document:** [05-data-architecture.html](docs/architecture/05-data-architecture.html)

## ADR-004: Authentication — Zitadel (White-Labeled)
**Status:** Accepted  
**Date:** 2026-12-27  
**Decision:** Use Zitadel as the authentication engine, completely white-labeled behind the Go API.  
**Rationale:** Go-native, native multi-tenancy via organizations, built-in impersonation (RFC 8693), machine users for API keys, ~512 MB footprint, Apache 2.0. Evaluated 7 alternatives including Keycloak, Ory, Authentik. Zitadel is hidden — users never see it.  
**Document:** [09-deployment-scenarios.html](docs/architecture/09-deployment-scenarios.html)

## ADR-005: Authorization — Casbin v3 + Custom Go Middleware
**Status:** Accepted  
**Date:** 2026-12-28  
**Decision:** Apache Casbin v3 for RBAC evaluation (in-process), custom Go middleware for JWT integration, license gates, impersonation, site-scoping.  
**Rationale:** Casbin's RBAC-with-domains maps directly to multi-tenant authorization. In-process evaluation at <0.1ms. Evaluated OPA (overkill Rego DSL), SpiceDB/OpenFGA (Zanzibar wrong model), Cerbos (embedded is paid), Ory Keto (separate server), build-from-scratch (4-6 weeks).  
**Document:** [06-authorization-framework.html](docs/architecture/06-authorization-framework.html)

## ADR-006: Frontend — React + Webpack Module Federation
**Status:** Superseded by ADR-012  
**Date:** 2026-12-28  
**Decision:** React 18 + TypeScript with Webpack 5 Module Federation for micro-frontend architecture. 8 MFE apps (one per module M1-M8) + shared shell. Zustand for global state, TanStack Query for API cache.  
**Rationale:** Module Federation allows independent deployment of each module. Modules can be loaded/unloaded based on license. Shell provides navigation, auth context, and theme.  
**Document:** [03-frontend-architecture.html](docs/architecture/03-frontend-architecture.html)

## ADR-007: UI Component System — HiperTel UI Kit (NOT Ant Design)
**Status:** Accepted  
**Date:** 2026-12-28  
**Decision:** Build a custom HiperTel UI Kit using Radix UI primitives (headless), Tailwind CSS (utility styling), Tremor (charts), TanStack Table (data tables). Do NOT use Ant Design, Material UI, or any pre-styled component library.  
**Rationale:** Existing mockups use a distinctive custom design (DM Sans, dark theme, tabular-numeric). Ant Design would dilute brand identity, add 1.2MB bundle bloat, and fight customization. Kit-based approach: define reusable frames (DataTableFrame, FormFrame, DetailFrame, DashboardFrame) that render any data schema — screens are configuration, not code. AI integration reuses the same frame system.  
**Supersedes:** Earlier frontend architecture document that recommended Ant Design (corrected).  
**Document:** [ui-kit/README.md](ui-kit/README.md)

## ADR-008: CI/CD — GitHub Actions + Docker
**Status:** Accepted (Deployment section superseded by ADR-013)  
**Date:** 2026-12-28  
**Decision:** GitHub Actions for CI/CD pipeline, Docker containers for all components, Docker Compose for deployment.  
**Rationale:** GitHub Actions integrates with the code repository. Docker provides consistent deployment across dev/staging/production and on-prem/SaaS. Compose provides single-VM and multi-VM deployment without Kubernetes complexity.  
**Note:** The Docker Compose deployment decision is superseded by ADR-013. GitHub Actions CI/CD and Docker containers remain accepted. Compose is demoted to development/lab use only.  
**Document:** [10-devops-infrastructure.html](docs/architecture/10-devops-infrastructure.html)

## ADR-009: Monitoring — Custom UI (NOT Grafana for Customers)
**Status:** Accepted (Alerting approach amended by ADR-014)  
**Date:** 2026-12-28  
**Decision:** Build monitoring dashboards, alerting, and analytics directly into the SBC Portal. Prometheus is the backend collection engine only. Grafana is internal-only for HiperTel DevOps. Customers see ONE unified portal with built-in Tremor charts.  
**Rationale:** Customers should see a unified branded experience, not be sent to separate Grafana URLs. The alert engine is SBC-specific (trunk health, ASR, CPS, certificate expiry) — generic AlertManager doesn't understand telecom metrics.  
**Note:** The alerting engine decision is amended by ADR-014. Alertmanager runs headless behind the portal rather than building custom alerting from scratch. The portal remains the sole customer-facing UI for alerts.  
**Document:** Covered in conversation (2026-12-28), to be formalized.

## ADR-010: Backup — Built-in Configuration Snapshots
**Status:** Accepted  
**Date:** 2026-12-28  
**Decision:** Build a configuration backup/restore system into the product. YAML-based portable config snapshots, encrypted with AES-256-GCM, signed with RSA. Automatic snapshots on every config change. Scheduled full backups. Restore to single node, cluster, or tenant-level.  
**Rationale:** Customers need self-service backup/restore without external tools. Config snapshots act as version control for SBC configuration. Sensitive credentials excluded from backups by design.  
**Document:** Covered in conversation (2026-12-28), to be formalized.

## ADR-011: CLI — First-Class Interface
**Status:** Accepted  
**Date:** 2026-12-28  
**Decision:** Build a comprehensive CLI (`hipertel`) compiled into the same Go binary. Two modes: API mode (remote, authenticated) and local mode (direct DB, emergency recovery). Includes: system management, trunk/route/session operations, monitoring dashboard, backup/restore, emergency recovery with break-glass access.  
**Rationale:** Telecom engineers expect CLI access. Emergency recovery requires server-local access when portal/auth is broken. Automation and CI/CD integration require scriptable interfaces.  
**Document:** Covered in conversation (2026-12-28), to be formalized.

## ADR-012: Code-Splitting Replaces Module Federation
**Status:** Accepted  
**Date:** 2026-12-28  
**Supersedes:** ADR-006  
**Decision:** Replace Webpack Module Federation with React lazy() + route-based code-splitting. License-gated module loading via route registry + backend license check. Single React application with dynamic imports per module.  
**Rationale:** With 93 screens driven by schema configurations (not custom React code), there is nothing to deploy independently. Module Federation buys version skew and shared-dependency complexity with no benefit for a single product team. Code-splitting achieves the same lazy loading without the CI/CD overhead. License gating is handled at the route level — the route registry queries the backend license service, and unlicensed module routes are never registered.  
**Document:** [hipertel-sbc-v1-scope.html](plans/hipertel-sbc-v1-scope.html)

## ADR-013: systemd + CLI Orchestration Replaces Compose Deployment
**Status:** Accepted (Superseded by ADR-016 for primary deployment; retained as appliance-mode fallback)  
**Date:** 2026-12-28  
**Supersedes:** ADR-008 (deployment section)  
**Decision:** On-prem production deployment uses systemd service units with explicit start ordering, managed by the `hipertel` CLI tool for upgrades, health checks, and rollback. Docker Compose is demoted to development/lab use only.  
**Rationale:** 18 containers on Compose with no crash restart, upgrade sequencing, or quorum management is not production-grade. systemd provides native process supervision, ordered startup via After=/Requires= dependencies, and host-network access required for SIP/media kernel-mode forwarding (RTPEngine xt_RTPENGINE kernel module). The `hipertel upgrade` CLI handles rolling upgrades with pre/post checks and automatic rollback on health failure. **SaaS note:** When SaaS multi-tenant lands (v1.5+), there will be two packaging paths — systemd for on-prem, Kubernetes for SaaS. This dual-path cost is accepted explicitly; do not attempt to "unify" mid-flight or plan k3s convergence until v1.5 scope is defined.  
**Document:** [hipertel-sbc-nfr-capacity.html](docs/specifications/hipertel-sbc-nfr-capacity.html)

## ADR-014: Alertmanager Headless Behind Portal
**Status:** Accepted  
**Date:** 2026-12-28  
**Amends:** ADR-009  
**Decision:** Run Prometheus Alertmanager as a headless service (no UI exposed to customers). Portal alert screens serve as the customer-facing UI, communicating with Alertmanager via its API for all alert management operations including dedup, escalation, silencing, maintenance windows, and notification channels.  
**Rationale:** Building custom alerting (dedup, escalation, silencing, maintenance windows, notification channels) is a product in itself. Alertmanager already implements all of this correctly and is battle-tested at scale. The portal provides the branded SBC-aware UX (trunk health alerts, ASR thresholds, CPS alarms, certificate expiry) while Alertmanager provides the routing and delivery engine. SBC-specific alerting rules are defined in portal-managed Prometheus recording/alerting rules, not custom code.  
**Document:** [hipertel-sbc-nfr-capacity.html](docs/specifications/hipertel-sbc-nfr-capacity.html)

## ADR-015: v1 Scope — 7 Core Features, Single Edition
**Status:** Accepted  
**Date:** 2026-12-28  
**Supersedes:** Plans/01 (18-month timeline), Plans/03 (35-week plan)  
**Decision:** v1.0 ships 7 core features: (1) trunk management, (2) routing engine, (3) security/firewall, (4) CDR pipeline, (5) monitoring with Alertmanager, (6) single-site HA (3-node minimum), (7) management portal + CLI. One edition (Core), 34 screens, ~36 database tables. Target: 7–8 months (accounting for HA hardening buffer and soak-fix-resoak cycle). Multi-site federation, AI copilot, Enterprise/Carrier editions, recording with SIPREC, WebRTC gateway, advanced analytics (ClickHouse), white-labeling, and SaaS multi-tenancy are deferred to v1.5/v2.  
**Rationale:** 210 features across 93 screens and 8 modules is not a credible v1 for any team size in the telecom domain. A shippable SBC requires trunks, routing, security, CDR, and HA — that is what carriers buy. Everything else is differentiator, not table stakes. Ship-everything v1 plans in telecom end one way: GA slips, and the SIP core — the only part customers actually purchase — gets squeezed by portal work. The 72-hour soak test, interop validation, and failover drills in the GA gate checklist require a hardening buffer that a 6-month timeline does not provide; 7–8 months is the honest estimate.  
**Document:** [hipertel-sbc-v1-scope.html](plans/hipertel-sbc-v1-scope.html)

## ADR-016: k3s Unified Container Runtime
**Status:** Accepted  
**Date:** 2026-12-29  
**Supersedes:** ADR-013 (deployment section — systemd retained as appliance-mode fallback)  
**Decision:** Use k3s (lightweight Kubernetes) as the unified container orchestration runtime for all deployment targets — on-premises, cloud/SaaS, and development. The `hipertel` CLI wraps all k3s operations so customers never interact with Kubernetes directly. Docker images are the single packaging format; k3s is the single orchestration mechanism.  
**Rationale:** Maintaining two deployment paths (systemd for on-prem, Kubernetes for SaaS) doubles testing, doubles upgrade procedures, and creates drift. k3s provides a single-binary Kubernetes distribution that installs in 30 seconds, runs on 3 nodes with ~2 GB RAM overhead, and supports the same Helm charts and manifests as full Kubernetes. The customer sees `hipertel deploy`, `hipertel scale`, `hipertel upgrade` — the same commands everywhere. The dual-path cost recorded in ADR-013 is eliminated.  
**Key constraints:**
- OpenSIPS and RTPEngine run as host-network pods — never behind kube-proxy/CNI NAT
- RTPEngine kernel module loaded via init-container (DKMS + modprobe pattern, same as NVIDIA/Cilium)
- Media nodes are a dedicated node pool with node selector `hipertel.io/role: media`
- PostgreSQL managed by Patroni operator (CloudNativePG/Zalando), not cloud-managed DB
- Appliance-mode fallback: for environments that cannot run k3s (air-gapped, policy-restricted), systemd deployment (ADR-013) remains supported as a **single-node, non-HA appliance mode only** — no Patroni, no multi-node pool management, no rolling upgrades. This narrows the test matrix to one topology. Maintaining this fallback costs roughly one sprint per year (~2 weeks) for quarterly testing and compatibility fixes — a real recurring cost, explicitly budgeted.  
**Document:** [10-devops-infrastructure.html](docs/architecture/10-devops-infrastructure.html), [hipertel-sbc-rtpengine-pool.md](docs/architecture/hipertel-sbc-rtpengine-pool.md)
