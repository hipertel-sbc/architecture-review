# HiperTel SBC — Actionable Development Plan

> **SUPERSEDED** — This 35-week plan has been superseded by ADR-015 and the v1 Core Scope document (`plans/hipertel-sbc-v1-scope.html`) with a revised 32-week/8-month timeline, 7 core features, and 34 screens. Retained for reference only.

## Pre-Development Phase (Weeks 1-3)

Everything below must be completed BEFORE any application code is written.

### Week 1: Infrastructure & Repository Setup

| Day | Task | Owner | Deliverable |
|-----|------|-------|-------------|
| **D1** | Create GitHub organization `hipertel-sbc` | Tech Lead | GitHub org created |
| **D1** | Create repositories (see below) | Tech Lead | 6 repos initialized |
| **D1** | Set up branch protection rules (main, develop) | Tech Lead | No direct push to main |
| **D1** | Set up GitHub Actions runners | DevOps | CI pipeline skeleton |
| **D2** | Set up development VM (Docker, Go, Node) | DevOps | Dev environment playbook |
| **D2** | Create Docker Compose dev environment | DevOps | `docker-compose.dev.yml` |
| **D2** | Set up PostgreSQL with schema migration tool | Backend Lead | Empty DB with migration framework |
| **D2** | Set up Redis | DevOps | Redis running in Docker |
| **D3** | Install and configure Zitadel (dev instance) | Backend Lead | Zitadel running, admin account |
| **D3** | Install OpenSIPS (dev instance) | SIP Engineer | OpenSIPS running, basic config |
| **D3** | Install RTPEngine (dev instance) | SIP Engineer | RTPEngine running |
| **D4** | Go project scaffolding (cobra CLI, service framework) | Backend Lead | `hipertel` binary compiles |
| **D4** | React project scaffolding (Vite/Webpack, TypeScript) | Frontend Lead | Portal builds and runs |
| **D4** | Set up Tailwind CSS + design tokens | Frontend Lead | Theme variables defined |
| **D5** | Integration test: Go ↔ PostgreSQL ↔ Redis ↔ Zitadel | Backend Lead | Health check passes |
| **D5** | Integration test: OpenSIPS ↔ RTPEngine | SIP Engineer | Test call completes |
| **D5** | End-to-end: Portal ↔ Go API ↔ DB | Frontend Lead | "Hello World" page renders |

**Repositories to create:**

```
hipertel-sbc/
├── hipertel-engine        ← Go binary (API server, routing engine, CLI)
├── hipertel-portal        ← React micro-frontend shell + modules
├── hipertel-ui-kit        ← Shared component library (npm package)
├── hipertel-opensips      ← OpenSIPS configuration templates + scripts
├── hipertel-infra         ← Docker Compose, Ansible, CI/CD configs
└── hipertel-sbc-architecture  ← THIS REPO (docs, specs, plans)
```

### Week 2: Foundation Code

| Day | Task | Owner | Deliverable |
|-----|------|-------|-------------|
| **D1** | Go: ConfigService + config loading | Backend Dev 1 | YAML config loads |
| **D1** | Go: Database connection pool + migration runner | Backend Dev 2 | Schema migration works |
| **D1** | React: App shell with Tailwind theme | Frontend Dev 1 | Dark-themed shell renders |
| **D1** | React: Router setup + Module Federation config | Frontend Dev 2 | Lazy module loading works |
| **D2** | Go: AuthService + Zitadel JWT validation | Backend Dev 1 | JWT middleware validates tokens |
| **D2** | Go: AuthzService + Casbin setup | Backend Dev 2 | RBAC enforcement works |
| **D2** | React: Auth flow (login → Zitadel → redirect) | Frontend Dev 1 | Login works |
| **D2** | React: Dynamic menu component | Frontend Dev 2 | Menu renders from API |
| **D3** | Go: MenuService (returns menu tree per user) | Backend Dev 1 | GET /api/v1/menu works |
| **D3** | Go: LicenseService (license file validation) | Backend Dev 2 | License check works |
| **D3** | UI Kit: DataTableFrame (basic) | Frontend Dev 1 | Renders any table schema |
| **D3** | UI Kit: FormFrame (basic) | Frontend Dev 2 | Renders any form schema |
| **D4** | Go: AuditService (audit log writes) | Backend Dev 1 | Audit trail recording |
| **D4** | Go: WebSocket server (live updates) | Backend Dev 2 | WS connection established |
| **D4** | UI Kit: DetailFrame (basic) | Frontend Dev 1 | Renders detail pages |
| **D4** | UI Kit: Status badges, gauges, theme system | Frontend Dev 2 | Primitives ready |
| **D5** | Integration: Login → Menu loads → Table renders | All | Foundation demo |
| **D5** | Write first schema: Dashboard placeholder | Frontend Lead | Schema-driven screen works |

### Week 3: Team Onboarding & Knowledge Transfer

| Day | Task | Owner | Attendees |
|-----|------|-------|-----------|
| **D1** | Architecture overview (all 22 documents walk-through) | Tech Lead | All team |
| **D1** | OpenSIPS + RTPEngine fundamentals | SIP Engineer | Backend + QA |
| **D2** | Go engine structure + service boundaries | Backend Lead | Backend devs |
| **D2** | UI Kit frame system + schema writing | Frontend Lead | Frontend devs |
| **D3** | Casbin + RBAC model + Zitadel integration | Backend Lead | Backend + Frontend |
| **D3** | PostgreSQL RLS + Patroni HA | DevOps + Backend Lead | Backend + DevOps |
| **D4** | CI/CD pipeline + Docker development workflow | DevOps | All |
| **D4** | Testing strategy + test writing standards | QA Lead | All |
| **D5** | Sprint 0 planning — assign Sprint 1 stories | Product Manager + Tech Lead | All |

---

## Development Phases

### Phase 1: Core Platform (Weeks 4-11, 8 weeks)

**Goal:** Login, dashboard, system config, user management, basic trunk management. The skeleton that everything else builds on.

#### Sprint 1 (Weeks 4-5): Auth + Dashboard + System Config

| Task | Type | Owner | Reference Doc |
|------|------|-------|---------------|
| Go: Complete AuthService (login, logout, refresh, /api/me) | Backend | Dev 1 | 06-authorization |
| Go: Complete AuthzService (all RBAC middleware) | Backend | Dev 2 | 06-authorization |
| Go: UserService (CRUD users via Zitadel proxy) | Backend | Dev 3 | 09-deployment |
| Go: SystemConfigService (system settings CRUD) | Backend | Dev 4 | 01-backend-services |
| Schema: Dashboard screen (KPI cards + placeholder charts) | Frontend | Dev 1 | 03-screen-blueprint |
| Schema: System Config screens (settings forms) | Frontend | Dev 2 | 01-complete-spec |
| Schema: User Management screens (list, detail, invite) | Frontend | Dev 3 | 03-frontend-arch |
| UI Kit: DashboardFrame with Tremor charts | Frontend | Dev 4 | ui-kit/README |
| OpenSIPS: Basic config template for dev | SIP | Engineer 1 | 07-production-arch |
| Docker: Dev compose with all services | DevOps | Engineer 1 | 10-devops-infra |
| DB: Schema migration v001 (core tables) | Backend | Dev 2 | 05-data-arch |
| Tests: Auth flow E2E | QA | QA 1 | 02-testing-plan |

#### Sprint 2 (Weeks 6-7): User Mgmt + Audit + License

| Task | Type | Owner | Reference Doc |
|------|------|-------|---------------|
| Go: Complete user invitation flow | Backend | Dev 1 | 09-deployment |
| Go: Impersonation (token exchange) | Backend | Dev 2 | 06-authorization |
| Go: AuditService (complete with query API) | Backend | Dev 3 | 01-backend-services |
| Go: LicenseService (file validation, feature gates) | Backend | Dev 4 | 09-deployment |
| Schema: Audit log screen | Frontend | Dev 1 | 01-complete-spec |
| Schema: License info screen | Frontend | Dev 2 | 01-complete-spec |
| Schema: User role management screens | Frontend | Dev 3 | 03-frontend-arch |
| UI Kit: SettingsFrame | Frontend | Dev 4 | ui-kit/README |
| Tests: RBAC matrix tests (all roles × core screens) | QA | QA 1 | 02-testing-plan |
| Tests: License gating tests | QA | QA 2 | 02-testing-plan |

#### Sprint 3 (Weeks 8-9): Basic Trunks + Carriers

| Task | Type | Owner | Reference Doc |
|------|------|-------|---------------|
| Go: CarrierService (CRUD) | Backend | Dev 1 | 01-backend-services |
| Go: GatewayService (trunk CRUD + OpenSIPS sync) | Backend | Dev 2 | 01-backend-services |
| Go: OpenSIPS MI integration (dr_reload) | Backend | Dev 3 | 07-production-arch |
| DB: Schema migration v002 (M3 tables) | Backend | Dev 4 | 05-data-arch |
| Schema: Carrier list + detail + form | Frontend | Dev 1 | 03-screen-blueprint |
| Schema: Trunk list + detail + form | Frontend | Dev 2 | 03-screen-blueprint |
| Schema: Codec profile screens | Frontend | Dev 3 | 01-complete-spec |
| OpenSIPS: Dynamic routing config (dr module) | SIP | Engineer 1 | 07-production-arch |
| OpenSIPS: Trunk registration handling | SIP | Engineer 1 | 05-enterprise-routing |
| Tests: Trunk CRUD API tests | QA | QA 1 | 02-testing-plan |
| Tests: SIPp basic call through trunk | QA | QA 2 | 02-testing-plan |

#### Sprint 4 (Weeks 10-11): CLI Foundation + Backup + Polish

| Task | Type | Owner | Reference Doc |
|------|------|-------|---------------|
| Go: CLI framework (cobra, login, trunk commands) | Backend | Dev 1 | CLI conversation |
| Go: BackupService (config snapshots) | Backend | Dev 2 | Backup conversation |
| Go: Recovery tool (password reset, emergency access) | Backend | Dev 3 | Recovery conversation |
| Go: NotificationService (email) | Backend | Dev 4 | 01-backend-services |
| Schema: Backup management screen | Frontend | Dev 1 | Backup conversation |
| UI Kit: WizardFrame (for setup wizard) | Frontend | Dev 2 | ui-kit/README |
| Phase 1 bug fixes and polish | Frontend | Dev 3-4 | — |
| Integration: Full E2E test suite (Phase 1) | QA | QA 1-2 | 02-testing-plan |
| Performance: API response time baseline | QA | QA 2 | 02-testing-plan |

**Phase 1 Milestone: Internal Alpha**
- Login, dashboard, users, system config, trunks, carriers, CLI basics
- All screens schema-driven via UI Kit frames
- RBAC enforced at API + UI level
- License gating functional
- Config backup/restore working

---

### Phase 2: Core SBC (Weeks 12-19, 8 weeks)

**Goal:** Route management, CDRs, number translation, real-time monitoring, alerting. The SBC is functionally complete for basic use.

**Sprints 5-8:** Route plans, LCR, number translation, CDR processing pipeline, CDR viewer, real-time dashboards with Tremor charts, alert engine, alert rules UI, codec negotiation, call quality metrics, session monitoring, CLI route/CDR/monitor commands.

**Phase 2 Milestone: Beta**
- Complete call routing with LCR
- CDR generation and viewing
- Real-time monitoring dashboards (built-in, not Grafana)
- Alerting engine with email/webhook notifications
- Number translation
- CLI fully functional for daily operations

---

### Phase 3: Advanced Features (Weeks 20-27, 8 weeks)

**Goal:** Recording, security, billing, multi-site. Enterprise features that differentiate the product.

**Sprints 9-12:** Call recording (RTPEngine + SIPREC), security module (firewall, TLS, fraud detection), financial module (rate plans, billing), multi-site management (hub-spoke, site agents, gRPC sync), multi-site CLI commands.

**Phase 3 Milestone: Release Candidate**
- All 8 modules functional
- Multi-site deployment works
- Recording and playback
- Security hardening complete
- Production HA tested

---

### Phase 4: Enterprise & AI (Weeks 28-35, 8 weeks)

**Goal:** AI analytics, advanced reporting, production hardening, performance testing, documentation.

**Sprints 13-16:** AI call quality analytics, anomaly detection, advanced reporting, load testing (SIPp), penetration testing, documentation, customer-facing setup wizard, upgrade procedures, production deployment guides.

**Phase 4 Milestone: General Availability (GA)**
- All features production-ready
- Load tested to edition-specific limits
- Security audit passed
- Customer documentation complete
- Installer/provisioning engine ready

---

## Role-to-Document Mapping

| Role | Hiring Priority | Documents to Read First | Primary Work Area |
|------|----------------|------------------------|-------------------|
| **Tech Lead / Architect** | Week 1 (before all) | ALL documents, DECISIONS.md | Architecture governance, code review, technical decisions |
| **Backend Go Dev 1 (Auth)** | Week 1 | 06-authorization, 09-deployment, 01-backend-services | AuthService, AuthzService, UserService, Casbin setup |
| **Backend Go Dev 2 (Core)** | Week 1 | 01-backend-services, 05-data-arch, 07-production-arch | ConfigService, LicenseService, AuditService, DB migrations |
| **Backend Go Dev 3 (SBC)** | Week 3 | 01-backend-services, 05-enterprise-routing, 07-production-arch | GatewayService, RouteService, CDRService, OpenSIPS integration |
| **Backend Go Dev 4 (Platform)** | Week 5 | 01-backend-services, 08-platform-arch | BackupService, NotificationService, MetricsService, AlertService |
| **Frontend Dev 1 (Kit)** | Week 1 | ui-kit/README, 03-frontend-arch, 03-screen-blueprint | UI Kit frames, DataTableFrame, FormFrame, DetailFrame |
| **Frontend Dev 2 (Shell)** | Week 1 | 03-frontend-arch, 04-frontend-cicd | App shell, router, Module Federation, auth flow, menu system |
| **Frontend Dev 3 (Screens)** | Week 3 | 03-screen-blueprint, 01-complete-spec | Schema definitions for all 93 screens |
| **Frontend Dev 4 (Charts)** | Week 5 | 03-frontend-arch, ui-kit/README | DashboardFrame, MonitorFrame, Tremor charts, WebSocket |
| **SIP Engineer 1** | Week 1 | 07-production-arch, 05-enterprise-routing, 06-carrier-ops | OpenSIPS config, RTPEngine, SIP call flows, codec negotiation |
| **SIP Engineer 2** | Week 8 | 07-production-arch, 05-enterprise-routing | Advanced routing, SRTP, recording integration, multi-site SIP |
| **DevOps Engineer 1** | Week 1 | 10-devops-infra, 09-deployment | Docker, CI/CD, dev environment, Patroni, Redis Sentinel |
| **DevOps Engineer 2** | Week 8 | 10-devops-infra, 09-deployment | Production HA, monitoring stack, provisioning engine |
| **QA Engineer 1** | Week 2 | 02-testing-plan, 01-complete-spec | API tests, RBAC matrix tests, E2E test framework |
| **QA Engineer 2** | Week 4 | 02-testing-plan, 05-enterprise-routing | SIPp tests, load testing, security testing |
| **QA Engineer 3** | Week 8 | 02-testing-plan, 03-screen-blueprint | Frontend tests, visual regression, accessibility |
| **UI/UX Designer** | Week 1 | 08-ui-mockup, 09-console-mockup, ui-kit/README | Design system, component design, screen layouts, branding |
| **Product Manager** | Week 1 | 01-complete-spec, 04-commercial-packaging, 07-operational-workflows | Feature priorities, sprint planning, stakeholder communication |
| **Security Engineer** | Week 8 | 06-authorization, 09-deployment, 10-devops-infra | Security audit, penetration testing, TLS config, secrets management |

---

## Document Change Management

### How Changes Are Tracked

```
1. Someone identifies a needed architecture change
2. Create a branch: docs/update-{topic}
3. Update the relevant document
4. Add entry to CHANGELOG.md
5. If it's a decision change: add new ADR to DECISIONS.md
6. Create PR — requires:
   - Tech Lead approval (architecture changes)
   - Product Manager approval (feature/spec changes)
   - Relevant domain expert (SIP changes → SIP engineer)
7. Merge to main — this is now the source of truth
8. Notify affected teams via Slack/email
```

### CHANGELOG Format

```markdown
## 2027-01-20
### Changed
- 05-data-architecture: Added new table `sip_rate_limits` for M6 security module
- 03-screen-blueprint: Added rate limiting configuration screen to M6
### Decision
- ADR-012: Rate limiting implemented at OpenSIPS level, not Go API level
```

---

## Success Criteria Per Phase

### Phase 1 — Internal Alpha (Week 11)
- [ ] User can log in, see dashboard, manage users
- [ ] RBAC blocks unauthorized access (tested for all 7 roles)
- [ ] License gating hides unlicensed modules
- [ ] Admin can create/edit/delete trunks and carriers
- [ ] Trunk registers with SIP provider
- [ ] CLI: `hipertel login`, `hipertel trunk list`, `hipertel status` work
- [ ] Config backup creates `.htbak` file
- [ ] All screens render via UI Kit frames (zero hardcoded screens)
- [ ] Dynamic menu loads from API based on role + license

### Phase 2 — Beta (Week 19)
- [ ] Complete call: SIP INVITE → routing → CDR generated
- [ ] Route plans with LCR, time-based routing, failover
- [ ] CDR viewer with filtering, export
- [ ] Real-time dashboard (CPS, sessions, ASR — no Grafana)
- [ ] Alert engine: trunk-down alert fires, email sent
- [ ] Number translation works end-to-end
- [ ] CLI: `hipertel monitor dashboard` renders live TUI
- [ ] 100 CPS sustained for 1 hour (SIPp test)

### Phase 3 — Release Candidate (Week 27)
- [ ] Call recording works (listen/download in portal)
- [ ] Multi-site: 3-site deployment with central management
- [ ] Firewall: IP blacklisting blocks SIP traffic
- [ ] TLS certificates managed through portal
- [ ] Rate plans and billing CDR enrichment
- [ ] HA: Patroni failover completes in <30s
- [ ] HA: OpenSIPS failover, zero active call drop
- [ ] Security audit: no critical/high findings

### Phase 4 — General Availability (Week 35)
- [ ] All 210 features implemented and tested
- [ ] All 93 screens implemented via schema
- [ ] 500 CPS sustained (Enterprise edition target)
- [ ] Provisioning engine: `hipertel setup --init` works
- [ ] On-prem installer: Ansible playbook deploys full HA cluster
- [ ] SaaS: Tenant provisioning API creates tenant in <60 seconds
- [ ] Load test: 10,000 concurrent sessions sustained
- [ ] DR test: Full restore from backup in <1 hour
- [ ] Customer documentation complete
