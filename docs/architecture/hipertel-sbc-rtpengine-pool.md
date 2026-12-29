# RTPEngine Pool Management — Join/Drain/Health State Machine

> **ADR-016 reference.** This document specifies how media nodes (RTPEngine instances) are added, monitored, drained, and removed from the SBC cluster. It is the keystone of both SaaS autoscaling and on-prem node maintenance.

## Why This Matters

When a media node joins or leaves the cluster, OpenSIPS's `rtpengine` module socket set must update. Without this mechanism:

- **New calls may route to a dead node** — capacity loss, call setup failures.
- **Calls may route to a draining node** — call interruption during maintenance.
- **Orphaned sessions accumulate** — resource leak, misleading metrics.

## Architecture

```
┌─────────────┐    ng-ping / stats     ┌──────────────────┐
│  Go Engine   │◄─────────────────────►│  RTPEngine Node   │
│  (authority) │                        │  (media plane)    │
└──────┬───────┘                        └──────────────────┘
       │
       │  INSERT/UPDATE/DELETE
       ▼
┌─────────────┐    MI rtpengine_reload  ┌──────────────────┐
│  PostgreSQL  │───────────────────────►│  OpenSIPS          │
│  rtpengine_  │                        │  (signaling plane) │
│  nodes table │                        └──────────────────┘
└─────────────┘
```

- **Pool state lives in PostgreSQL** (`rtpengine_nodes` table).
- **Go engine is the sole authority** for pool membership decisions.
- **Changes are pushed to OpenSIPS** via MI `rtpengine_reload` command.
- OpenSIPS never modifies the pool directly — it reads the set from the engine.

## Node States

```
                     ┌──────────────────────────────────┐
                     │                                  │
                     ▼                                  │
[new] ──► JOINING ──► ACTIVE ──► DRAINING ──► REMOVED ─┘
                        │                      (re-join)
                        │    health failure
                        └──────────────────► REMOVED
                             (dead-node
                              short-circuit)
```

| State | Description | Receives new calls? |
|-------|-------------|-------------------|
| **JOINING** | Node discovered, verification in progress | No |
| **ACTIVE** | Healthy, in OpenSIPS socket set | Yes |
| **DRAINING** | Removed from socket set, existing calls finishing | No |
| **REMOVED** | No sessions, safe to shut down | No |

## State Transitions

### JOINING → ACTIVE

Triggered by: new node registration (manual or k8s auto-discovery).

1. New node starts RTPEngine daemon.
2. Go engine discovers node:
   - **On-prem:** operator runs `hipertel media add <host>:<port>`.
   - **k3s/SaaS:** engine watches k8s API for pods with label `hipertel.io/component: rtpengine`.
3. Engine sends `ng-ping` to node's ng control socket — verifies reachability.
4. Engine verifies kernel forwarding is active:
   - Calls RTPEngine CLI `list sessions` and checks `kernel` count capability.
   - If kernel forwarding unavailable, node is flagged `userspace-only` (capacity derated per NFR-001).
5. Engine inserts row into `rtpengine_nodes`:
   ```sql
   INSERT INTO rtpengine_nodes (host, port, status, kernel_forwarding, joined_at)
   VALUES ('10.0.1.5', 2223, 'active', true, NOW());
   ```
6. Engine sends MI `rtpengine_reload` to **all** OpenSIPS instances.
7. OpenSIPS adds node to its `rtpengine` socket set — new calls may now route to it.
8. Engine logs: `media node 10.0.1.5:2223 joined pool (kernel=true)`.

**Time from node-ready to first-call-eligible:** ~30 seconds.

### ACTIVE (steady state)

- Engine health-checks every node every **10 seconds** via `ng-ping`.
- If **3 consecutive pings fail** (30 seconds): auto-transition to **REMOVED** (not DRAINING — a crashed node has nothing to drain; its CLI socket is unreachable, so the drain loop would poll a corpse for 2 hours). The engine removes the node from the socket set immediately, counts its sessions as lost (they are already dead or being recovered by the standby per NFR §2.3), and fires `RTPEngineNodeDown` as **Critical**. DRAINING is for **planned departures only** (operator command, upgrade, scale-down).
- **Note:** The pool's 30-second health detection is a *capacity-management* mechanism, distinct from the <5-second media RTO in NFR §2.1 (which relies on OpenSIPS-side `ng-timeout` rerouting + standby takeover). The 30s number tells the engine the node is gone; the <5s number is how fast a *call in progress* recovers.
- Per-node metrics collected every 10 seconds:
  - `sessions_total` — current active sessions
  - `sessions_kernel` — sessions in kernel forwarding mode
  - `sessions_userspace` — sessions in userspace mode
  - `packets_relayed` — total packets forwarded
  - `errors` — packet errors / drops

### ACTIVE → DRAINING

Triggered by one of (**planned departures only**):
- **Operator command:** `hipertel media drain <node>` (planned maintenance).
- **Upgrade flow:** `hipertel upgrade` triggers rolling drain of media nodes.
- **k3s scale-down:** engine receives pre-stop hook from pod lifecycle.

> **Health failure does NOT trigger DRAINING.** A crashed node goes straight to REMOVED (see ACTIVE → REMOVED below).

Steps:
1. Engine marks node as `draining` in PostgreSQL:
   ```sql
   UPDATE rtpengine_nodes SET status = 'draining', drain_started_at = NOW()
   WHERE host = '10.0.1.5' AND port = 2223;
   ```
2. Engine sends MI `rtpengine_reload` to all OpenSIPS instances.
3. OpenSIPS removes node from active socket set — **no new calls routed to this node**.
4. **Existing calls continue undisturbed** until natural completion (BYE) or session timeout.
5. Engine monitors session count via RTPEngine CLI `list sessions` every 10 seconds.
6. Engine logs: `media node 10.0.1.5:2223 draining (42 sessions remaining)`.

**Drain timeout:** configurable, default **2 hours**. After timeout:
- Engine logs warning: `drain timeout reached, 3 sessions forcibly terminated`.
- Remaining sessions are force-closed (RTPEngine `delete` command per session).
- Node transitions to REMOVED.

### ACTIVE → REMOVED (health failure — dead-node short-circuit)

Triggered by: 3 consecutive ng-ping failures (30 seconds — node crash or network partition).

A crashed node's CLI socket is unreachable, so the drain loop cannot query session counts or force-close sessions. Polling a corpse for 2 hours wastes time and delays pool rebalancing.

1. Engine detects 3 missed pings.
2. Engine deletes row from `rtpengine_nodes` immediately:
   ```sql
   DELETE FROM rtpengine_nodes WHERE host = '10.0.1.5' AND port = 2223;
   ```
3. Engine sends MI `rtpengine_reload` to all OpenSIPS instances — node removed from socket set.
4. Engine fires `RTPEngineNodeDown` alert (Critical severity).
5. Engine logs: `media node 10.0.1.5:2223 removed from pool (health failure, sessions lost)`.
6. Sessions that were on the dead node are already being recovered by OpenSIPS-side `ng-timeout` rerouting to surviving nodes (NFR §2.1, <5s media RTO) and standby takeover (NFR §2.3).

### DRAINING → REMOVED

Triggered by: session count reaching 0 (or drain timeout).

1. Engine confirms `sessions_total = 0` via RTPEngine CLI.
2. Engine deletes row from `rtpengine_nodes`:
   ```sql
   DELETE FROM rtpengine_nodes WHERE host = '10.0.1.5' AND port = 2223;
   ```
3. Engine sends MI `rtpengine_reload` (confirmation — node already absent from set).
4. Engine logs: `media node 10.0.1.5:2223 removed from pool (drained cleanly)`.
5. Node can now be safely shut down, upgraded, or decommissioned.

### REMOVED → JOINING (re-join)

After maintenance, the node rejoins via the standard JOINING flow. No special handling — it's treated as a new node.

## Database Schema

```sql
CREATE TABLE rtpengine_nodes (
    id              SERIAL PRIMARY KEY,
    host            INET NOT NULL,
    port            INTEGER NOT NULL DEFAULT 2223,
    status          TEXT NOT NULL CHECK (status IN ('joining', 'active', 'draining', 'removed')),
    kernel_forwarding BOOLEAN NOT NULL DEFAULT true,
    sessions_current INTEGER NOT NULL DEFAULT 0,
    last_ping_at    TIMESTAMPTZ,
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    drain_started_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (host, port)
);

CREATE INDEX idx_rtpengine_nodes_status ON rtpengine_nodes (status);
```

## Scaling Flows

### Scale-Up (SaaS / k3s)

1. HPA or operator triggers new media pod (DaemonSet on new node, or manual scale).
2. Init-container loads kernel module (DKMS + `modprobe xt_RTPENGINE`).
3. RTPEngine main container starts, listens on ng control socket.
4. Engine watches k8s API, discovers new pod.
5. Engine runs JOINING flow (above).
6. **Time from pod-ready to first-call-eligible: ~30 seconds.**

### Scale-Down (SaaS / k3s)

1. HPA or operator selects node for removal.
2. Engine receives pre-stop hook, triggers DRAINING flow.
3. Pod stays alive during drain (`terminationGracePeriodSeconds: 7200`).
4. When drained (sessions = 0), pod exits cleanly.
5. k3s garbage-collects the pod.

### On-Prem Maintenance

```bash
# Step 1: Start drain
hipertel media drain node-2

# Step 2: Monitor drain progress
hipertel media status
# Output:
# NODE        STATUS    SESSIONS  KERNEL%  UPTIME
# node-1      active    847       99.8%    14d 3h
# node-2      draining  23        99.6%    14d 3h    ← draining
# node-3      active    812       99.9%    14d 3h

# Step 3: Wait for 0 sessions (or use --wait flag)
hipertel media drain node-2 --wait
# Blocks until sessions = 0, then prints "node-2 drained"

# Step 4: Safe to power off
hipertel media remove node-2
# ... perform hardware maintenance, OS upgrade, etc. ...

# Step 5: Re-join after maintenance
hipertel media add node-2
```

### Rolling Upgrade

```bash
# Upgrades media nodes one at a time, drain-before-upgrade
hipertel upgrade media --rolling
# For each node:
#   1. Drain (wait for 0 sessions)
#   2. Pull new container image
#   3. Restart RTPEngine
#   4. Verify kernel module + ng-ping
#   5. Re-join pool
#   6. Wait for sessions to stabilize (60s)
#   7. Move to next node
```

## Monitoring & Alerting

### Prometheus Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `hipertel_rtpengine_pool_size` | Gauge | Total active media nodes |
| `hipertel_rtpengine_pool_capacity` | Gauge | Total session capacity (active nodes × per-node limit) |
| `hipertel_rtpengine_node_sessions{node}` | Gauge | Current sessions per node |
| `hipertel_rtpengine_node_kernel_ratio{node}` | Gauge | Kernel vs userspace session ratio (target: >0.99) |
| `hipertel_rtpengine_node_state{node,state}` | Gauge | 1 if node is in this state |
| `hipertel_rtpengine_draining_nodes` | Gauge | Count of nodes currently draining |
| `hipertel_rtpengine_join_duration_seconds` | Histogram | Time from discovery to active |
| `hipertel_rtpengine_drain_duration_seconds` | Histogram | Time from drain-start to removed |

### Alert Rules (via Alertmanager, per ADR-014)

| Alert | Condition | Severity |
|-------|-----------|----------|
| `RTPEnginePoolDegraded` | `pool_size < 2` for 1 minute | Critical |
| `RTPEngineNodeDown` | Node removed via health failure (dead-node short-circuit) | Critical |
| `RTPEngineKernelFallback` | `kernel_ratio < 0.99` for 5 minutes | Critical |
| `RTPEngineDrainTimeout` | Node draining > 2 hours | Warning |
| `RTPEngineCapacityHigh` | `total_sessions / pool_capacity > 0.8` | Warning |

### Health Check in GA Gate

The 72-hour soak test (NFR-001 §6) must include:
- Kill one RTPEngine node mid-traffic → verify drain + failover, zero dropped established calls.
- Add a new node mid-traffic → verify join, sessions start routing within 30 seconds.
- Verify `kernel_ratio` stays >0.99 throughout the soak.

## OpenSIPS Integration

The `rtpengine` module in OpenSIPS reads the socket set. The Go engine manages the set via MI:

```
# Reload the rtpengine set from the database
# Engine calls this after every pool membership change
mi rtpengine_reload
```

The OpenSIPS config uses a database-backed set:

```
modparam("rtpengine", "db_url", "postgres://...")
modparam("rtpengine", "table_name", "rtpengine_nodes")
modparam("rtpengine", "rtpp_socket", "db")
```

This means OpenSIPS always reads the current pool state from PostgreSQL on reload — no config file changes, no restart needed.
