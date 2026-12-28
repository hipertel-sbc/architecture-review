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
**Status:** Accepted  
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
**Status:** Accepted  
**Date:** 2026-12-28  
**Decision:** GitHub Actions for CI/CD pipeline, Docker containers for all components, Docker Compose for deployment.  
**Rationale:** GitHub Actions integrates with the code repository. Docker provides consistent deployment across dev/staging/production and on-prem/SaaS. Compose provides single-VM and multi-VM deployment without Kubernetes complexity.  
**Document:** [10-devops-infrastructure.html](docs/architecture/10-devops-infrastructure.html)

## ADR-009: Monitoring — Custom UI (NOT Grafana for Customers)
**Status:** Accepted  
**Date:** 2026-12-28  
**Decision:** Build monitoring dashboards, alerting, and analytics directly into the SBC Portal. Prometheus is the backend collection engine only. Grafana is internal-only for HiperTel DevOps. Customers see ONE unified portal with built-in Tremor charts.  
**Rationale:** Customers should see a unified branded experience, not be sent to separate Grafana URLs. The alert engine is SBC-specific (trunk health, ASR, CPS, certificate expiry) — generic AlertManager doesn't understand telecom metrics.  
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
