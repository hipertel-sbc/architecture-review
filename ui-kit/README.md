# HyperTel UI Kit — Frame-Based Component Architecture

## Philosophy: Screens Are Data, Not Code

Instead of building 93 separate screen components, we build **~8 reusable frames** that render ANY screen based on a schema definition. When you need a new screen, you write a schema (JSON/TypeScript), not a React component.

```
TRADITIONAL APPROACH (what we DON'T do):
  93 screens × custom React component = 93 components to maintain
  Each with its own table, form, layout, validation, API calls
  Duplication everywhere. Changes require touching dozens of files.

OUR APPROACH (frame-based):
  8 frame types × schema per screen = 93 screen definitions
  Frames are reusable. Schemas are data. AI can generate schemas.
  Change a frame → ALL screens using it update automatically.
```

## Frame Types

### 1. DataTableFrame
Renders any list/table screen. Used for: trunk list, carrier list, CDR list, user list, alert list, etc.

```typescript
// Schema defines the screen — NOT React code
const trunkListSchema: DataTableSchema = {
  id: "trunk-list",
  title: "Trunks",
  module: "M3",
  apiEndpoint: "/api/v1/trunks",
  
  columns: [
    { key: "name", label: "Name", sortable: true, filterable: true },
    { key: "carrier.name", label: "Carrier", sortable: true, link: "/carriers/{carrier.id}" },
    { key: "status", label: "Status", type: "status-badge", 
      mapping: { up: "green", down: "red", degraded: "amber" } },
    { key: "active_sessions", label: "Sessions", type: "number", realtime: true },
    { key: "asr", label: "ASR", type: "percentage", threshold: { warn: 80, critical: 50 } },
    { key: "cps", label: "CPS", type: "number", realtime: true },
  ],
  
  actions: {
    create: { label: "Add Trunk", permission: "trunk:create" },
    edit: { permission: "trunk:update" },
    delete: { permission: "trunk:delete", confirm: true },
    test: { label: "Test", icon: "play", permission: "trunk:read" },
  },
  
  filters: [
    { key: "status", type: "select", options: ["up", "down", "degraded"] },
    { key: "carrier_id", type: "entity-select", endpoint: "/api/v1/carriers" },
    { key: "transport", type: "select", options: ["udp", "tcp", "tls", "ws"] },
  ],
  
  bulkActions: ["enable", "disable", "delete"],
  
  realtime: {
    channel: "trunks:status",
    updateFields: ["status", "active_sessions", "asr", "cps"]
  },
  
  export: { formats: ["csv", "json"], permission: "trunk:export" },
  
  emptyState: {
    icon: "phone-forwarded",
    title: "No trunks configured",
    description: "Add your first SIP trunk to start routing calls",
    action: { label: "Add Trunk", route: "/trunks/new" }
  }
};

// The DataTableFrame renders this schema — ZERO custom React code needed
<DataTableFrame schema={trunkListSchema} />
```

### 2. FormFrame
Renders any create/edit form. Used for: create trunk, edit carrier, configure route, etc.

```typescript
const trunkFormSchema: FormSchema = {
  id: "trunk-form",
  title: { create: "Add Trunk", edit: "Edit Trunk" },
  apiEndpoint: "/api/v1/trunks",
  
  sections: [
    {
      title: "Basic Information",
      fields: [
        { key: "name", label: "Trunk Name", type: "text", required: true,
          validation: { pattern: "^[a-zA-Z0-9-_]+$", maxLength: 64 } },
        { key: "carrier_id", label: "Carrier", type: "entity-select",
          endpoint: "/api/v1/carriers", required: true },
        { key: "transport", label: "Transport", type: "select",
          options: [
            { value: "udp", label: "UDP" },
            { value: "tcp", label: "TCP" },
            { value: "tls", label: "TLS (Recommended)", recommended: true },
          ] },
      ]
    },
    {
      title: "SIP Configuration",
      fields: [
        { key: "proxy_host", label: "Proxy Host", type: "text", required: true },
        { key: "proxy_port", label: "Port", type: "number", default: 5060 },
        { key: "auth_username", label: "Username", type: "text" },
        { key: "auth_password", label: "Password", type: "password", 
          excludeFromExport: true },
      ]
    },
    {
      title: "Capacity",
      fields: [
        { key: "max_channels", label: "Max Channels", type: "number", min: 1 },
        { key: "max_cps", label: "Max CPS", type: "number", min: 1 },
      ]
    },
    {
      title: "Codecs",
      fields: [
        { key: "codecs", label: "Codec Priority", type: "sortable-list",
          options: ["G.711 u-law", "G.711 a-law", "G.729", "OPUS", "AMR", "AMR-WB"],
          minItems: 1 },
      ]
    }
  ],
  
  submitLabel: { create: "Create Trunk", edit: "Save Changes" },
  successMessage: { create: "Trunk created successfully", edit: "Trunk updated" },
  redirectOnSuccess: "/trunks/{id}",
};

<FormFrame schema={trunkFormSchema} mode="create" />
```

### 3. DetailFrame
Renders any detail/view page. Used for: trunk detail, carrier detail, user profile, etc.

```typescript
const trunkDetailSchema: DetailSchema = {
  id: "trunk-detail",
  title: "{name}",  // interpolated from data
  apiEndpoint: "/api/v1/trunks/{id}",
  
  headerActions: [
    { label: "Edit", icon: "edit", route: "/trunks/{id}/edit", permission: "trunk:update" },
    { label: "Test", icon: "play", action: "testTrunk", permission: "trunk:read" },
    { label: "Disable", icon: "pause", action: "toggleTrunk", permission: "trunk:update",
      condition: "data.enabled === true" },
    { label: "Delete", icon: "trash", action: "deleteTrunk", permission: "trunk:delete",
      confirm: "Are you sure you want to delete this trunk?", variant: "danger" },
  ],
  
  tabs: [
    {
      key: "overview", label: "Overview",
      sections: [
        { type: "key-value", fields: [
          { key: "name", label: "Name" },
          { key: "carrier.name", label: "Carrier", link: "/carriers/{carrier.id}" },
          { key: "status", label: "Status", type: "status-badge" },
          { key: "transport", label: "Transport" },
          { key: "proxy_host", label: "Proxy" },
        ]},
        { type: "stats-row", realtime: true, fields: [
          { key: "active_sessions", label: "Active Sessions", type: "gauge" },
          { key: "asr", label: "ASR", type: "percentage" },
          { key: "acd", label: "ACD", type: "duration" },
          { key: "cps", label: "CPS", type: "number" },
        ]},
      ]
    },
    {
      key: "calls", label: "Active Calls",
      type: "embedded-table", schema: "session-list", 
      filter: { trunk_id: "{id}" }
    },
    {
      key: "cdrs", label: "CDR History",
      type: "embedded-table", schema: "cdr-list",
      filter: { trunk_id: "{id}" }
    },
    {
      key: "charts", label: "Analytics",
      type: "dashboard",
      charts: [
        { type: "time-series", metric: "cps", label: "CPS over Time" },
        { type: "time-series", metric: "asr", label: "ASR Trend" },
        { type: "bar", metric: "calls_by_codec", label: "Calls by Codec" },
      ]
    }
  ]
};

<DetailFrame schema={trunkDetailSchema} id={trunkId} />
```

### 4. DashboardFrame
Renders any dashboard/monitoring screen with KPI cards, charts, and live data.

### 5. WizardFrame
Renders multi-step workflows (create carrier with trunks, tenant onboarding, initial setup).

### 6. SettingsFrame
Renders any settings/configuration page with grouped form sections and save/reset.

### 7. MonitorFrame
Renders real-time monitoring screens with live charts, gauges, and event streams.

### 8. TreeFrame
Renders hierarchical data (route plans with rules, org tree, site hierarchy).

## How Frames Work Internally

```
                    Screen Schema (JSON/TS)
                           │
                           ▼
┌──────────────────────────────────────────────────┐
│                   Frame Engine                     │
│                                                    │
│  1. Load schema definition                         │
│  2. Check license gate (is module licensed?)       │
│  3. Check RBAC (can user access this screen?)      │
│  4. Resolve API endpoint                           │
│  5. Determine which actions user can perform       │
│  6. Subscribe to WebSocket channels (if realtime)  │
│  7. Render frame with resolved data                │
│                                                    │
│  Uses: Radix primitives + Tailwind + Tremor charts │
│  All styled via CSS custom properties (themeable)  │
└──────────────────────────────────────────────────┘
                           │
                           ▼
                    Rendered Screen
                (looks like our mockups)
```

## Primitive Components (Design Tokens)

All primitives derive from a single theme definition:

```typescript
// theme.ts — single source of truth for all styling
export const theme = {
  colors: {
    // Brand colors (swappable for white-labeling)
    primary: "var(--ht-primary)",        // #3B82F6
    primaryHover: "var(--ht-primary-hover)",
    
    // Status colors (consistent across ALL frames)
    success: "var(--ht-success)",         // #10B981
    warning: "var(--ht-warning)",         // #F59E0B
    danger: "var(--ht-danger)",           // #EF4444
    info: "var(--ht-info)",              // #6366F1
    
    // Surface colors (dark theme)
    bg: "var(--ht-bg)",                  // #0F1117
    surface: "var(--ht-surface)",        // #1A1D27
    surfaceHover: "var(--ht-surface-hover)",
    border: "var(--ht-border)",          // #2A2D37
    
    // Text
    text: "var(--ht-text)",              // #E5E7EB
    textDim: "var(--ht-text-dim)",       // #9CA3AF
    textMuted: "var(--ht-text-muted)",   // #6B7280
  },
  
  typography: {
    fontFamily: "'DM Sans', sans-serif",
    monoFamily: "'IBM Plex Mono', monospace",
    // ... sizes, weights
  },
  
  spacing: { /* 4px grid system */ },
  radius: { /* border radius tokens */ },
  shadows: { /* elevation system */ },
};
```

## White-Labeling

Customers change CSS variables — the entire UI updates:

```css
/* Vateen's custom theme */
:root {
  --ht-primary: #E11D48;        /* Vateen red instead of HyperTel blue */
  --ht-bg: #0A0A0F;
  --ht-logo-url: url('/branding/vateen-logo.svg');
  --ht-product-name: 'Vateen SBC';
}
```

## AI Integration

Because screens are schema-driven, AI can:
1. **Generate new screens** by writing a schema definition
2. **Modify existing screens** by editing schema (add column, change filter)
3. **Create dashboards** by composing chart schemas
4. **Build reports** by defining data queries + display format

The frame system IS the AI integration surface.

## Adding a New Screen

```bash
# 1. Write a schema file
vi src/schemas/screens/m3-trunk-list.ts

# 2. Register it in the module's route config
# 3. Add menu entry to the menu schema (or it auto-appears from module config)
# 4. Done — no React component needed

# If you need a NEW field type (e.g., "sip-uri-input"):
# 1. Create the field component in ui-kit/fields/
# 2. Register it in the field registry
# 3. Use it in any schema: { type: "sip-uri-input" }
```
