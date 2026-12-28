# HiperTel SBC — Architecture & Implementation Repository

This is the **single source of truth** for the HiperTel Session Border Controller product architecture, specifications, and implementation plans. All design decisions, screen inventories, service definitions, and deployment configurations live here.

**No code lives in this repository.** This is the architecture reference that drives development. Code repositories are created separately per component.

## Repository Structure

```
hipertel-sbc-architecture/
├── README.md                          ← You are here
├── DECISIONS.md                       ← Architecture Decision Records (ADRs)
├── CHANGELOG.md                       ← Track all document changes
│
├── docs/
│   ├── architecture/                  ← System architecture documents
│   │   ├── 01-backend-services-architecture.html
│   │   ├── 02-backend-services-deployment.html
│   │   ├── 03-frontend-architecture.html
│   │   ├── 04-frontend-cicd.html
│   │   ├── 05-data-architecture.html
│   │   ├── 06-authorization-framework.html
│   │   ├── 07-production-architecture.html
│   │   ├── 08-platform-architecture.html
│   │   ├── 09-deployment-scenarios.html
│   │   └── 10-devops-infrastructure.html
│   │
│   ├── specifications/                ← Product specifications
│   │   ├── 01-complete-specification.html
│   │   ├── 02-platform-ai-specification.html
│   │   ├── 03-screen-blueprint.html
│   │   ├── 04-commercial-packaging.html
│   │   ├── 05-enterprise-routing.html
│   │   ├── 06-carrier-operations.html
│   │   ├── 07-operational-workflows.html
│   │   ├── 08-ui-mockup.html
│   │   ├── 09-console-mockup.html
│   │   └── 10-gcp-console.html
│   │
│   └── research/                      ← Research & analysis documents
│
├── plans/                             ← Implementation & resource plans
│   ├── 01-implementation-plan.html
│   ├── 02-testing-team-plan.html
│   ├── 03-actionable-development-plan.md
│   └── 04-ui-development-strategy.md
│
├── ui-kit/                            ← UI Kit specification & frame definitions
│   └── README.md
│
├── infra/                             ← Infrastructure as Code references
│   └── README.md
│
└── templates/                         ← Document templates for future additions
    └── adr-template.md
```

## Technology Decisions (Summary)

| Component | Decision | ADR |
|-----------|----------|-----|
| SIP Engine | OpenSIPS (B2BUA + proxy) | ADR-001 |
| Media Engine | RTPEngine (kernel-mode) | ADR-001 |
| Backend Language | Go (single binary, 21 services) | ADR-002 |
| Database | PostgreSQL (Patroni + etcd + PgBouncer) | ADR-003 |
| Cache/Queue | Redis (Sentinel HA) | ADR-003 |
| Authentication | Zitadel (white-labeled) | ADR-004 |
| Authorization | Casbin v3 + Go middleware | ADR-005 |
| Frontend Framework | React 18 + TypeScript | ADR-012 |
| Code-Splitting | React.lazy() + route-based splitting | ADR-012 (supersedes ADR-006) |
| UI Component System | HiperTel UI Kit (Radix + Tailwind + Tremor) | ADR-007 |
| State Management | Zustand + TanStack Query | ADR-012 |
| CI/CD | GitHub Actions | ADR-008 |
| Deployment | systemd + CLI (on-prem), Docker Compose (dev) | ADR-013 (supersedes ADR-008 deployment) |
| Monitoring | Prometheus + Alertmanager (headless) + Custom UI | ADR-009, ADR-014 |

## How to Use This Repository

1. **Before writing code** — Read the relevant architecture document
2. **Before making a design decision** — Check DECISIONS.md for existing ADRs
3. **When changing architecture** — Update the document here FIRST, then implement
4. **When adding a new feature** — Check the specification document for screen/field definitions
5. **For onboarding** — Start with README, then 01-complete-specification, then the architecture doc for your domain

## Document Change Process

1. Create a branch: `docs/update-{document-name}`
2. Make changes to the document
3. Update CHANGELOG.md
4. Create PR — requires architect + product owner review
5. Merge — this becomes the new source of truth

## Team Reference

| Role | Primary Documents |
|------|------------------|
| **Backend Go Developer** | 01-backend-services, 05-data-architecture, 06-authorization |
| **Frontend Developer** | 03-frontend-architecture, 04-frontend-cicd, ui-kit/, 03-screen-blueprint |
| **SIP/Telecom Engineer** | 07-production-architecture, 05-enterprise-routing |
| **DevOps Engineer** | 10-devops-infrastructure, 09-deployment-scenarios |
| **QA Engineer** | 02-testing-team-plan, 01-complete-specification |
| **Product Manager** | 01-complete-specification, 04-commercial-packaging |
| **Tech Lead / Architect** | All documents, DECISIONS.md |
