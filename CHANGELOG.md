# Changelog

All notable changes to the HiperTel SBC architecture documentation.

## 2026-12-28 — Initial Repository Creation

### Added
- All 22 architecture and specification documents organized into repository
- README.md with repository structure and team reference
- DECISIONS.md with 11 Architecture Decision Records (ADR-001 through ADR-011)
- UI Kit specification (frame-based component architecture)
- Actionable development plan with week-by-week tasks
- Role-to-document mapping

### Architecture Documents
- 01-backend-services-architecture.html — 21 Go services, gRPC interfaces, data flows
- 02-backend-services-deployment.html — Single binary to cluster scaling
- 03-frontend-architecture.html — React SPA, code-split modules, 34 v1 screens (ADR-012)
- 04-frontend-cicd.html — Frontend build and deployment pipeline
- 05-data-architecture.html — 81 PostgreSQL tables, Redis, multi-tenant isolation
- 06-authorization-framework.html — Casbin v3, 4-layer auth pipeline
- 07-production-architecture.html — OpenSIPS + Go integration, HA
- 08-platform-architecture.html — Platform services, CDR partitioning
- 09-deployment-scenarios.html — On-prem vs SaaS, Zitadel white-labeling, failover
- 10-devops-infrastructure.html — CI/CD, Docker, provisioning, monitoring

### Specification Documents
- 01-complete-specification.html — 210 features, 93 screens, 8 modules
- 02-platform-ai-specification.html — AI and analytics specification
- 03-screen-blueprint.html — Screen-by-screen implementation blueprint
- 04-commercial-packaging.html — Pricing, editions, packaging
- 05-enterprise-routing.html — Advanced routing specification
- 06-carrier-operations.html — Carrier management workflows
- 07-operational-workflows.html — Day-to-day operational procedures

### Plans
- 01-implementation-plan.html — 18-month development timeline
- 02-testing-team-plan.html — Test strategy, team structure
- 03-actionable-development-plan.md — Week-by-week tasks with role assignments

### Decisions
- ADR-001: SIP Engine — OpenSIPS + RTPEngine
- ADR-002: Backend Language — Go single binary
- ADR-003: Database — PostgreSQL + Redis
- ADR-004: Authentication — Zitadel (white-labeled)
- ADR-005: Authorization — Casbin v3 + Go middleware
- ADR-006: Frontend — React + Webpack Module Federation *(Superseded by ADR-012)*
- ADR-012: Frontend — Code-Splitting Replaces Module Federation
- ADR-013: Deployment — systemd + CLI Orchestration
- ADR-014: Alerting — Alertmanager Headless Behind Portal
- ADR-015: Scope — v1 Core: 7 Features, 34 Screens, 8 Months
- ADR-007: UI Component System — HiperTel UI Kit (NOT Ant Design)
- ADR-008: CI/CD — GitHub Actions + Docker
- ADR-009: Monitoring — Custom UI (NOT Grafana for customers)
- ADR-010: Backup — Built-in configuration snapshots
- ADR-011: CLI — First-class interface with emergency recovery
