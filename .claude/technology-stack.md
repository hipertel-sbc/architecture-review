# HiperTel SBC — Complete Technology Stack

## Core SIP/Media
| Component | Technology | Version | License | Purpose |
|-----------|-----------|---------|---------|---------|
| SIP Proxy/B2BUA | OpenSIPS | 3.x | GPL-2.0 | SIP call routing, B2BUA mode, dialog management |
| Media Engine | RTPEngine | Latest | GPL-3.0 | Kernel-mode media forwarding, transcoding, recording |
| SIP Testing | SIPp | Latest | GPL-2.0 | Load testing, call flow verification |

## Backend
| Component | Technology | Version | License | Purpose |
|-----------|-----------|---------|---------|---------|
| Language | Go | 1.22+ | BSD-3 | Single binary with 21 internal services |
| Internal RPC | gRPC + Protobuf | Latest | Apache-2.0 | Service-to-service communication |
| CLI Framework | Cobra | Latest | Apache-2.0 | `hipertel` CLI command structure |
| HTTP Router | Chi or Gin | Latest | MIT | REST API routing |
| Config | Viper | Latest | MIT | YAML config loading |
| Auth Library | Casbin v3 | Latest | Apache-2.0 | RBAC-with-domains authorization |
| JWT | golang-jwt | v5 | MIT | JWT validation and creation |

## Database & Cache
| Component | Technology | Version | License | Purpose |
|-----------|-----------|---------|---------|---------|
| Primary DB | PostgreSQL | 16+ | PostgreSQL License | All persistent data, RLS multi-tenancy |
| DB HA | Patroni + etcd | Latest | MIT / Apache-2.0 | Automatic failover, leader election |
| Connection Pool | PgBouncer | Latest | ISC | Connection pooling |
| DB Backup | pgBackRest | Latest | MIT | WAL archiving, PITR |
| Cache/Queue | Redis | 7+ | BSD-3 | Sessions, caching, pub/sub, rate limiting |
| Redis HA | Redis Sentinel | 7+ | BSD-3 | Automatic master failover |

## Authentication & Authorization
| Component | Technology | Version | License | Purpose |
|-----------|-----------|---------|---------|---------|
| IAM Engine | Zitadel | Latest | Apache-2.0 | Users, orgs, MFA, SSO, machine users |
| Authorization | Casbin v3 | Latest | Apache-2.0 | In-process RBAC evaluation (<0.1ms) |
| Token Format | JWT (RS256) | RFC 7519 | — | Stateless authentication |
| Token Exchange | RFC 8693 | — | — | Impersonation support |

## Frontend
| Component | Technology | Version | License | Purpose |
|-----------|-----------|---------|---------|---------|
| Framework | React | 18+ | MIT | UI rendering |
| Language | TypeScript | 5+ | Apache-2.0 | Type safety |
| Bundler | Vite / Webpack 5 | Latest | MIT | Code-splitting, lazy loading (ADR-012, no Module Federation) |
| Styling | Tailwind CSS | 3+ | MIT | Utility-first CSS |
| UI Primitives | Radix UI | Latest | MIT | Headless accessible components |
| Charts | Tremor | Latest | Apache-2.0 | Data visualization, dashboards |
| Data Tables | TanStack Table | v8 | MIT | High-performance data grids |
| Icons | Lucide | Latest | ISC | Consistent icon set |
| State (Global) | Zustand | Latest | MIT | Lightweight global state |
| State (Server) | TanStack Query | v5 | MIT | API data caching, sync |
| Font | DM Sans | — | OFL | Primary typeface |
| Mono Font | IBM Plex Mono | — | OFL | Code, numbers, tabular data |

## DevOps & Infrastructure
| Component | Technology | Version | License | Purpose |
|-----------|-----------|---------|---------|---------|
| Containers | Docker | Latest | Apache-2.0 | All component containerization |
| Orchestration (dev/lab) | Docker Compose | Latest | Apache-2.0 | Multi-container deployment (dev/lab only) |
| Orchestration (prod) | k3s | Latest | Apache-2.0 | Unified lightweight Kubernetes for on-prem and cloud (ADR-016). hipertel CLI wraps all k3s operations. |
| Orchestration (fallback) | systemd + hipertel CLI | Latest | — | Appliance-mode fallback for air-gapped/policy-restricted environments (ADR-013). Tested quarterly. |
| CI/CD | GitHub Actions | — | — | Build, test, deploy pipeline |
| Reverse Proxy | Nginx | Latest | BSD-2 | TLS termination, path routing |
| HA (Network) | keepalived | Latest | GPL-2.0 | Virtual IP failover |
| Monitoring | Prometheus | Latest | Apache-2.0 | Metrics collection from all services |
| Alerting | Prometheus Alertmanager | Latest | Apache-2.0 | Headless alert engine (dedup, escalation, silencing, routing). No customer-facing UI — portal is the UI. Go engine adds SBC-specific alert templates. |
| Firewall | nftables (Linux kernel) | Latest | GPL-2.0 | Built-in SBC firewall: zone management, per-trunk ACLs, rate limiting, RTP pinholes |
| Firewall (Go lib) | github.com/google/nftables | Latest | Apache-2.0 | Programmatic nftables rule management via netlink API (no shell-out) |
| Internal Dashboards | Grafana | Latest | AGPL-3.0 | HiperTel DevOps ONLY, never customer-facing |
| Log Aggregation | Loki | Latest | AGPL-3.0 | Centralized logging |

## NOT Used (Explicitly Rejected)
| Technology | Reason for Rejection |
|-----------|---------------------|
| Ant Design | Dilutes brand identity, 1.2MB bundle bloat, fights customization |
| Material UI | Same issues as Ant Design |
| Grafana (customer-facing) | Customers need unified portal, not separate URLs |
| Prometheus AlertManager (standalone/customer-facing) | Runs headless only — portal is the customer UI. Go engine adds SBC-specific semantics. See v1 scope doc Section 5. |
| Full Kubernetes (EKS/GKE/AKS) | k3s chosen instead (ADR-016) — full k8s distributions carry unnecessary overhead for single-product SBC deployments |
| Kamailio | Less B2BUA capability than OpenSIPS for SBC use case |
| FreeSWITCH | Class 5 oriented, overkill for SBC |
| MySQL (for SBC) | No RLS, GPL licensing risk for on-prem, no JSONB |
| Keycloak | Java/heavy, 1.5GB+ RAM, complex multi-tenancy |
| OPA/Rego | Overkill DSL for hierarchical RBAC |
| SpiceDB/OpenFGA | Zanzibar model wrong for strict role hierarchies |
| Cerbos (embedded) | Commercially licensed for in-process use |
