# Claude Planning Sessions — Context & Decisions

## Session Information
- **Session ID:** f57f7259-dd39-48e6-ba6f-009e917fef46
- **Session URL:** https://claude.ai/code/session_01UbU8AcaWj3hw4MNV2a3FRN
- **Dates:** 2026-12-26 through 2026-12-28
- **Purpose:** Architecture planning, design, and documentation for HiperTel SBC product

## Topics Covered (Chronological)

### Session 1 (Dec 26): Foundation Architecture
- OpenSIPS + RTPEngine evaluation and selection (vs Kamailio, FreeSWITCH)
- Go routing engine architecture (single binary, 21 services, gRPC internal)
- CGRateS rate analysis — what to learn, what to avoid
- PostgreSQL vs MySQL evaluation → PostgreSQL chosen for SBC
- Call handling during restart/reload scenarios
- PostgreSQL HA with Patroni + etcd + PgBouncer

### Session 2 (Dec 27): Authentication & Multi-Tenancy
- Zitadel evaluation and selection (vs Keycloak, Ory, Authentik, etc.)
- Zitadel concepts: Instance → Organization → Project mapping
- Multi-tenant deployment: on-prem (Vateen 3-site HA) and SaaS
- Support team access control, vendor access with time-limited tokens
- Multi-site module: hub-and-spoke architecture
- Central site failover with JWKS caching
- Auth feature licensing (2FA basic, SSO paid add-on)
- White-labeling Zitadel (5 concealment layers)

### Session 3 (Dec 28): Authorization, Full Architecture, Operations
- User management flows (invite, manage, machine users, impersonation)
- Authorization framework evaluation (7 candidates) → Casbin v3 + Go middleware
- Complete implementation blueprint (4 parallel research agents):
  - Backend services architecture (21 Go services)
  - Frontend architecture (code-split SPA per ADR-012, 34 v1 screens)
  - DevOps infrastructure (CI/CD, Docker, HA)
  - Testing & team plan (matrices, timeline)
- UI framework correction: Ant Design → Custom HiperTel Design System
- Built-in monitoring (NOT Grafana for customers)
- Custom AlertService for SBC-specific alerts
- Emergency break-glass access (3-layer recovery)
- CLI tool (`hipertel`) with API mode + Local mode
- Backup/restore system (.htbak format, on-change snapshots)
- UI Kit frame-based architecture (8 frame types, schema-driven screens)
- Actionable development plan (35 weeks, 4 phases)
- Architecture Decision Records (11 ADRs)
- Repository creation and GitHub push

## Key Corrections Made During Planning
1. **Ant Design → Custom UI Kit** — Agent recommended Ant Design, user caught it, corrected to Tailwind + Radix + Tremor
2. **Grafana → Built-in monitoring** — Grafana is internal DevOps only, customers see unified portal
3. **Kamailio → OpenSIPS** — Earlier docs referenced Kamailio, corrected to OpenSIPS

## Security Constraints
- `.server-details` file: contains server access credentials, MUST NEVER be read or printed
- Trunk passwords, API key secrets excluded from backup files by design
- Recovery key generated during installation, stored offline
- All auth traffic proxied through Go API — Zitadel never directly exposed

## Documents Produced
See CHANGELOG.md for the full list of 34 files in this repository.
