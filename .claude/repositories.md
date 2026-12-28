# HyperTel SBC — Repository Structure

## 6 Repositories

### 1. `hypertel-sbc-architecture` (THIS REPO)
- **Status:** Created ✅ — https://github.com/hipertel-sbc/hypertel-sbc-architecture
- **Purpose:** Single source of truth for all architecture, specifications, and plans
- **Contains:** 22 HTML architecture docs, ADRs, development plan, UI Kit spec, session context
- **Who uses it:** Everyone — read before writing code, update before changing architecture
- **Language:** Markdown + HTML (no code)

### 2. `hypertel-engine`
- **Status:** To be created
- **Purpose:** The Go backend — single binary containing API server, routing engine, CLI, all 21 services
- **Contains:**
  - `cmd/hypertel/` — CLI entry point (cobra)
  - `internal/services/` — 21 service packages (auth, gateway, route, cdr, backup, etc.)
  - `internal/opensips/` — OpenSIPS MI/REST integration
  - `internal/casbin/` — Authorization models and policies
  - `api/proto/` — gRPC protobuf definitions
  - `api/rest/` — REST API handlers
  - `migrations/` — PostgreSQL schema migrations
  - `configs/` — Default YAML configuration files
  - `Dockerfile` — Multi-stage build
- **Who uses it:** Backend Go developers, SIP engineers
- **Language:** Go
- **Reference docs:** 01-backend-services-architecture, 05-data-architecture, 06-authorization-framework, 07-production-architecture

### 3. `hypertel-portal`
- **Status:** To be created
- **Purpose:** React micro-frontend — shell app + 8 module MFEs
- **Contains:**
  - `packages/shell/` — App shell (router, auth, menu, theme)
  - `packages/m1-dashboard/` — Module 1: Dashboard MFE
  - `packages/m2-system/` — Module 2: System Config MFE
  - `packages/m3-connectivity/` — Module 3: Trunks & Carriers MFE
  - `packages/m4-routing/` — Module 4: Route Management MFE
  - `packages/m5-financial/` — Module 5: Billing MFE
  - `packages/m6-security/` — Module 6: Security MFE
  - `packages/m7-multisite/` — Module 7: Multi-Site MFE
  - `packages/m8-recording/` — Module 8: Recording MFE
  - `packages/shared/` — Shared types, API client, auth context
  - `schemas/` — Screen schema definitions (93 screens)
- **Who uses it:** Frontend developers
- **Language:** TypeScript + React
- **Reference docs:** 03-frontend-architecture, 03-screen-blueprint, 04-frontend-cicd

### 4. `hypertel-ui-kit`
- **Status:** To be created
- **Purpose:** Shared component library — the 8 frame types + design tokens + primitives
- **Contains:**
  - `src/frames/` — DataTableFrame, FormFrame, DetailFrame, DashboardFrame, WizardFrame, SettingsFrame, MonitorFrame, TreeFrame
  - `src/primitives/` — Button, Badge, Input, Select, Modal, etc. (Radix-based)
  - `src/charts/` — Chart components (Tremor-based)
  - `src/theme/` — Design tokens, CSS variables, dark/light themes
  - `src/fields/` — Field registry (text, select, entity-select, sortable-list, etc.)
  - `storybook/` — Component documentation and visual testing
  - Published as: `@hypertel/ui-kit` (private npm package)
- **Who uses it:** Frontend developers (consumed by hypertel-portal)
- **Language:** TypeScript + React
- **Reference docs:** ui-kit/README, 03-frontend-architecture

### 5. `hypertel-opensips`
- **Status:** To be created
- **Purpose:** OpenSIPS + RTPEngine configuration templates, scripts, and integration
- **Contains:**
  - `opensips/` — OpenSIPS config templates (.cfg files)
  - `rtpengine/` — RTPEngine configuration
  - `scripts/` — Reload scripts, health checks, failover scripts
  - `tls/` — TLS certificate management scripts
  - `ha/` — keepalived config, VIP management
  - `testing/` — SIPp scenarios for testing
  - `docker/` — OpenSIPS + RTPEngine Dockerfiles
- **Who uses it:** SIP engineers, DevOps
- **Language:** OpenSIPS config language, Bash, SIPp XML
- **Reference docs:** 07-production-architecture, 05-enterprise-routing, 09-deployment-scenarios

### 6. `hypertel-infra`
- **Status:** To be created
- **Purpose:** Infrastructure as Code — Docker Compose, CI/CD, Ansible, monitoring configs
- **Contains:**
  - `docker/` — Dockerfiles for all 18 containers
  - `compose/`
    - `docker-compose.dev.yml` — Single VM development
    - `docker-compose.prod.yml` — On-prem HA (2-node)
    - `docker-compose.saas.yml` — SaaS multi-tenant
  - `ansible/` — Server provisioning playbooks
  - `ci/` — GitHub Actions workflow files
  - `monitoring/` — Prometheus rules, Grafana dashboards (internal only)
  - `patroni/` — PostgreSQL HA configuration
  - `redis/` — Redis Sentinel configuration
  - `nginx/` — Reverse proxy configs (Zitadel hiding, TLS, path rewriting)
  - `backup/` — Backup scripts and cron configs
- **Who uses it:** DevOps engineers
- **Language:** YAML, Bash, Ansible, Dockerfile
- **Reference docs:** 10-devops-infrastructure, 09-deployment-scenarios
