# CoreBit Plugin Developer Guide

This guide covers everything you need to know to build a new integration plugin for CoreBit.  A plugin lets CoreBit poll any device type whose native protocol isn't SNMP, ICMP ping, iLO, or Mikrotik API — for example a hypervisor platform, a cloud provider, or a proprietary appliance with a REST API.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Plugin Interface Reference](#2-plugin-interface-reference)
3. [How the Poller Calls Your Plugin](#3-how-the-poller-calls-your-plugin)
4. [Step-by-Step: Writing a New Plugin](#4-step-by-step-writing-a-new-plugin)
5. [Credential Profile Integration](#5-credential-profile-integration)
6. [Plugin Items (Child Entities)](#6-plugin-items-child-entities)
7. [Device Status and Metrics](#7-device-status-and-metrics)
8. [Error Handling Conventions](#8-error-handling-conventions)
9. [Logging](#9-logging)
10. [Registering Your Plugin](#10-registering-your-plugin)
11. [Full Example: VMware vSphere Plugin](#11-full-example-vmware-vsphere-plugin)
12. [Testing Your Plugin](#12-testing-your-plugin)
13. [Backup and Restore](#13-backup-and-restore)
14. [Checklist](#14-checklist)
15. [Packaging a Plugin as a Zip for Upload](#15-packaging-a-plugin-as-a-zip-for-upload)

---

## 1. Architecture Overview

```
Credential Profile (type = "myPlugin")
        │
        ▼ assigned to device
    CoreBit Poller (deviceProbe.ts)
        │  detects "plugin" probe strategy
        │
        ▼ calls
    Plugin Registry (server/plugins/index.ts)
        │  getPlugin("myPlugin")
        │
        ▼ dispatches
    Your Plugin's poll() function
        │
        ▼ returns PluginPollResult
    Poller persists:
      • device.deviceData  ← deviceData field
      • plugin_items table ← items array
      • device status      ← status field
```

**Key files**

| File | Purpose |
|---|---|
| `server/plugins/index.ts` | Plugin registry + all shared TypeScript interfaces |
| `server/plugins/vmware/vmwareApi.ts` | VMware HTTP client: session auth (`POST /api/session`), typed API wrappers (`getVMs`, `getHosts`, etc.) |
| `server/plugins/vmware/index.ts` | Reference implementation (VMware vSphere) — poll logic and plugin registration |
| `server/deviceProbe.ts` | Detects "plugin" strategy and dispatches to the registry |
| `server/routes.ts` | Persists `PluginPollResult` into the database |
| `server/storage.ts` | `upsertPluginItem`, `getPluginItems`, `deletePluginItemsNotIn` storage helpers |
| `shared/schema.ts` | `pluginItems` Drizzle table definition |

---

## 2. Plugin Interface Reference

All interfaces are defined in `server/plugins/index.ts`.

### `PluginDevice`

Information about the device being polled, passed to your `poll()` function.

```typescript
interface PluginDevice {
  id: string;          // Database UUID of the device
  name: string;        // Human-readable device name
  ipAddress: string | null;  // Primary IP address
  type: string;        // Device type (e.g. "server", "switch")
  deviceData: any;     // Existing device_data JSONB (may be null on first poll)
}
```

### `PluginCredentials`

An arbitrary key/value bag resolved from the credential profile assigned to the device.  Your plugin reads whatever keys it defined in the credential profile form.

```typescript
interface PluginCredentials {
  [key: string]: any;
}
```

### `PluginItem`

Represents a child entity discovered inside the device (e.g. a VM, container, or port group).  One row per item will be upserted into the `plugin_items` table.

```typescript
interface PluginItem {
  itemId: string;                  // Unique ID within your plugin (e.g. UUID or slug)
  name: string;                    // Human-readable name
  status: string;                  // Lifecycle state: "running", "stopped", "paused", …
  data: Record<string, any>;       // Arbitrary JSONB — store whatever is useful
}
```

`itemId` must be stable across polls.  The combination `(hostDeviceId, pluginType, itemId)` is unique-indexed in the database.

### `PluginMetrics`

Optional standard metrics that CoreBit understands and can chart.

```typescript
interface PluginMetrics {
  cpuUsagePct?: number;      // 0–100
  memoryUsagePct?: number;   // 0–100
  diskUsagePct?: number;     // 0–100
  pingRtt?: number;          // Milliseconds
  uptimeSeconds?: number;
}
```

### `PluginPollResult`

The value your `poll()` function must return.

```typescript
interface PluginPollResult {
  status: 'up' | 'down' | 'warning' | 'stale' | 'unknown';
  deviceData?: Record<string, any>;  // Merged into device.device_data JSONB
  items?: PluginItem[];              // Child entities to upsert
  metrics?: PluginMetrics;           // Optional standard metrics
  error?: string;                    // Human-readable error description
}
```

### `PluginDefinition`

The object you export and register.

```typescript
interface PluginDefinition {
  type: string;   // Must be unique in the registry (e.g. "vmware", "nutanix")
  name: string;   // Human-readable name (shown in logs and UI)
  /**
   * Return true when these credentials belong to this plugin.
   * This is the ONLY place where credential field names are coupled to a plugin.
   * selectProbeStrategy() and startPluginPolling() call this via detectPluginType()
   * from the registry — there are NO hard-coded field names anywhere else.
   */
  identifyCredentials(credentials: PluginCredentials): boolean;
  poll(
    device: PluginDevice,
    credentials: PluginCredentials,
  ): Promise<PluginPollResult>;
}
```

`identifyCredentials` is **required** and must be implemented by every plugin.  It should check for the presence of the credential fields that are unique to your plugin (typically a username/password pair or an API key).  Never check optional fields such as `vmwareHost` — only check fields that are definitively required.

---

## 3. How the Poller Calls Your Plugin

CoreBit has **two** independent call paths for plugins:

### 3a. Main Probe Cycle (lightweight pass-through)

When the main SNMP/ICMP probe cycle evaluates a device it selects a "probe strategy" using `selectProbeStrategy()` in `server/deviceProbe.ts`.  Plugin detection is **fully registry-driven**:

```typescript
// server/deviceProbe.ts (simplified)
const { detectPluginType } = require('./plugins/index');
if (detectPluginType(credentials ?? {})) {
  return 'plugin';   // Route to plugin strategy
}
```

`detectPluginType()` iterates all registered plugins and calls each plugin's `identifyCredentials()`.  There are **no hard-coded field names** outside of the plugin implementation itself.

When a device is routed to the `'plugin'` strategy in the main cycle, the probe is a **lightweight no-op** — it returns immediately with a minimal success result.  This ensures slow plugin API calls (VMware vSphere, etc.) never stall the main SNMP/ICMP polling throughput.

The canonical execution path for plugin data collection is `startPluginPolling()` described below.

### 3b. Isolated Plugin Poll Loop (independent scheduler)

A **second, separate scheduler** (`startPluginPolling` in `server/routes.ts`) runs exclusively for plugin-strategy devices.  This loop:

- Runs every **60 seconds**, completely independent of the main SNMP/ICMP interval.
- Uses its own `try/catch` per device — a slow or failing plugin device does **not** stall the loop for other plugin devices, and it does **not** interfere with the core probing cycle at all.
- Performs the full persist cycle: `upsertPluginItem` + `deletePluginItemsNotIn`.
- Delays its first run by 30 seconds after server start so core probing has time to initialize.

```typescript
// Simplified structure of the isolated plugin poll loop
async function startPluginPolling() {
  async function runPluginCycle() {
    // Registry-driven: detectPluginType() identifies which plugin owns the device.
    // No hard-coded credential field names appear here.
    const pluginDevices = allDevices.filter(d => !!detectPluginType(resolveCredentials(d)));
    for (const device of pluginDevices) {
      try {
        const result = await plugin.poll(device, credentials);
        // persist items ...
      } catch (err) {
        // per-device error — loop continues with next device
      }
    }
    setTimeout(runPluginCycle, PLUGIN_POLL_INTERVAL_MS);
  }
  setTimeout(runPluginCycle, 30_000); // initial delay
}
```

When you add a new plugin type, simply register it with `registerPlugin()` in `server/plugins/index.ts`.  The polling loop discovers it automatically via `detectPluginType()` — no edits to `startPluginPolling` are needed.

---

## 4. Step-by-Step: Writing a New Plugin

### Step 1 — Create the plugin file

Create `server/plugins/myplugin.ts`.  The convention is one file per integration.

```typescript
import type {
  PluginDefinition,
  PluginDevice,
  PluginCredentials,
  PluginPollResult,
  PluginItem,
} from './index';

async function pollMyPlugin(
  device: PluginDevice,
  credentials: PluginCredentials,
): Promise<PluginPollResult> {
  const host = device.ipAddress;
  if (!host) {
    return { status: 'unknown', error: 'No IP address configured' };
  }

  const apiKey: string = credentials.myPluginApiKey ?? '';
  if (!apiKey) {
    return { status: 'unknown', error: 'API key not configured' };
  }

  try {
    // Call your API here …
    const summary = await fetchSummary(host, apiKey);
    const rawItems = await fetchItems(host, apiKey);

    const items: PluginItem[] = rawItems.map((raw) => ({
      itemId: raw.uuid,
      name: raw.displayName,
      status: raw.state === 'active' ? 'running' : 'stopped',
      data: {
        uuid: raw.uuid,
        state: raw.state,
        createdAt: raw.createdAt,
      },
    }));

    return {
      status: 'up',
      deviceData: {
        pluginType: 'myplugin',
        version: summary.version,
        itemCount: items.length,
        lastPollAt: new Date().toISOString(),
      },
      items,
    };
  } catch (err: any) {
    return {
      status: 'down',
      error: err.message,
      deviceData: {
        pluginType: 'myplugin',
        lastPollAt: new Date().toISOString(),
        lastError: err.message,
      },
    };
  }
}

export const myPlugin: PluginDefinition = {
  type: 'myplugin',
  name: 'My Plugin',
  poll: pollMyPlugin,
};
```

### Step 2 — Register the plugin

Open `server/plugins/index.ts` and add two lines at the bottom:

```typescript
// server/plugins/index.ts
import { myPlugin } from './myplugin/index';
registerPlugin(myPlugin);
```

That single call wires your plugin into:
- `selectProbeStrategy()` in `deviceProbe.ts` — plugin devices return a no-op sentinel
- `startPluginPolling()` in `routes.ts` — your devices are included in the isolated poll loop
- Future admin/diagnostic tooling

No edits to `deviceProbe.ts` or `routes.ts` are needed.

### Step 3 — Add the credential profile form fields

See [Section 5](#5-credential-profile-integration) for how to add the form fields in the Settings UI.

---

## 5. Credential Profile Integration

Credentials are stored in the `credentialProfiles` table as JSONB.  Users create a credential profile of a custom type and assign it to one or more devices.

### Defining the credential schema

In `shared/schema.ts` the `CredentialFormData` type is the union of all credential types.  Add your fields:

```typescript
// shared/schema.ts
export type CredentialFormData = {
  // … existing fields …

  // My Plugin
  myPluginApiKey?: string;
  myPluginPort?: number;
  myPluginVerifySsl?: boolean;
};
```

### Adding the UI form

In `client/src/pages/Settings.tsx`, find the credential form section.  Add a new conditional block that renders when the credential type is `'myplugin'`:

```tsx
{credentialType === 'myplugin' && (
  <>
    <FormField
      control={form.control}
      name="myPluginApiKey"
      render={({ field }) => (
        <FormItem>
          <FormLabel>API Key</FormLabel>
          <FormControl>
            <Input
              type="password"
              data-testid="input-myplugin-apikey"
              {...field}
              value={field.value ?? ''}
            />
          </FormControl>
          <FormMessage />
        </FormItem>
      )}
    />
    <FormField
      control={form.control}
      name="myPluginPort"
      render={({ field }) => (
        <FormItem>
          <FormLabel>Port</FormLabel>
          <FormControl>
            <Input
              type="number"
              data-testid="input-myplugin-port"
              {...field}
              value={field.value ?? 443}
              onChange={(e) => field.onChange(parseInt(e.target.value, 10))}
            />
          </FormControl>
          <FormMessage />
        </FormItem>
      )}
    />
  </>
)}
```

> **Tip:** Look at the existing `vmwareUsername` block in `Settings.tsx` for a complete working example to copy and adapt.

---

## 6. Plugin Items (Child Entities)

Plugin items are stored in the `plugin_items` table.  Each row represents one discovered child entity (VM, container, bucket, etc.) associated with a host device.

### Table schema

```
plugin_items
  id             serial PK
  host_device_id varchar  FK → devices(id) CASCADE DELETE
  plugin_type    varchar  (e.g. 'vmware', 'myplugin')
  item_id        varchar  (your stable unique ID)
  name           varchar
  status         varchar
  data           jsonb    (arbitrary plugin-specific payload)
  updated_at     timestamp
  UNIQUE (host_device_id, plugin_type, item_id)
```

### Automatic lifecycle management

You do **not** need to call any storage functions directly.  The poller in `server/routes.ts` handles the full lifecycle automatically:

- **Upsert** — every item in `PluginPollResult.items` is upserted using `(hostDeviceId, pluginType, itemId)` as the conflict target.
- **Prune** — items that were not returned in the current poll are deleted (`deletePluginItemsNotIn`).  This keeps the table clean when VMs or other entities are removed from the managed system.

### Querying plugin items via the REST API

```
GET /api/plugin-items                          # all plugin items across all devices
GET /api/plugin-items?type=myplugin            # filter by plugin type
GET /api/devices/:deviceId/plugin-items        # items for a specific device
GET /api/devices/:deviceId/plugin-items?type=myplugin
```

Response body:

```json
[
  {
    "id": 1,
    "hostDeviceId": "uuid-of-device",
    "pluginType": "myplugin",
    "itemId": "abc-123",
    "name": "My Entity",
    "status": "running",
    "data": { "someKey": "someValue" },
    "updatedAt": "2026-04-10T12:00:00.000Z"
  }
]
```

### Choosing a stable `itemId`

`itemId` is the glue that lets CoreBit track the same entity across polls.  Use the vendor's native primary key:

- VMware uses the vSphere VM MOID (e.g. `vm-42`).
- Proxmox uses the integer VMID.
- Cloud providers typically offer a UUID or ARN.

Avoid using names or ordinal positions as `itemId` — they can change without the underlying entity changing.

---

## 7. Device Status and Metrics

### Status values

| Value | Meaning |
|---|---|
| `'up'` | Device is reachable and API responded normally |
| `'down'` | Device is unreachable or returned an error |
| `'warning'` | Reachable but some condition warrants attention |
| `'stale'` | No successful poll within the stale threshold |
| `'unknown'` | Plugin could not determine state (e.g. missing credentials) |

Return `'up'` only when you have confirmed the API is responding.  Returning `'warning'` is appropriate when the device is reachable but reports a degraded state (e.g. a cluster with a failed node).

### Standard metrics

If your API provides CPU/memory/disk usage, map them to `PluginMetrics` so CoreBit can chart them:

```typescript
return {
  status: 'up',
  metrics: {
    cpuUsagePct: summary.cpuUsedPct,
    memoryUsagePct: (summary.memUsedMb / summary.memTotalMb) * 100,
  },
  // …
};
```

### Custom `deviceData` fields

Store any additional data you want to expose in the UI or use for advanced logic in the `deviceData` object.  Always include `pluginType` and `lastPollAt` so operators can see when and where data came from:

```typescript
deviceData: {
  pluginType: 'myplugin',
  lastPollAt: new Date().toISOString(),
  version: '3.2.1',
  clusterName: 'prod-cluster-01',
}
```

`deviceData` is **merged** into the existing `device.device_data` JSONB on each poll — keys you don't include are preserved.

---

## 8. Error Handling Conventions

### Always return, never throw

Your `poll()` function should never throw unless it's a programming error.  Catch all API and network errors and return a `PluginPollResult` with `status: 'down'`.

```typescript
// Good
try {
  // ... API calls ...
  return { status: 'up', deviceData, items };
} catch (err: any) {
  return {
    status: 'down',
    error: err.message,
    deviceData: { pluginType: 'myplugin', lastError: err.message, lastPollAt: new Date().toISOString() },
  };
}
```

### Handle missing credentials early

Check for required credentials at the top of `poll()` and return `status: 'unknown'` immediately.  This prevents confusing auth errors from appearing as `'down'` events:

```typescript
const apiKey = credentials.myPluginApiKey;
if (!apiKey) {
  return { status: 'unknown', error: 'API key not configured' };
}
```

### Timeouts

Set a socket timeout on every outbound HTTP request.  The poller has a per-device overall timeout but individual requests inside a poll can also hang.  See the `httpRequest` helper in `server/plugins/vmware/vmwareApi.ts` for an example using Node's built-in `https` module with a 30-second timeout.

### Partial failures

If the main API call succeeds but a secondary enrichment call fails (e.g. fetching VM details), you can still return `status: 'up'` with the data you have.  Log a warning with `console.warn` and continue.  Store the error message in `deviceData` so it is visible in the UI:

```typescript
try {
  vmDetail = await fetchVmDetail(vmId);
} catch {
  // Enrichment failed — proceed with summary data
}
```

---

## 9. Logging

Plugins run inside the same Node.js process as the CoreBit server — they are loaded via dynamic `import()` at startup. This means any `console.log()`, `console.warn()`, or `console.error()` call in your plugin writes directly to the main server log. No special configuration or log-forwarding is needed.

### Recommended pattern

Define lightweight logger helpers near the top of your plugin file. Using a distinctive prefix makes your lines easy to filter in a log viewer or with `grep [Plugin:myplugin]`:

```typescript
// Near the top of server/plugins/myplugin/index.ts
const log   = (...args: unknown[]) => console.log('[Plugin:myplugin]', ...args);
const warn  = (...args: unknown[]) => console.warn('[Plugin:myplugin]', ...args);
const error = (...args: unknown[]) => console.error('[Plugin:myplugin]', ...args);
```

Replace `myplugin` with your plugin's `type` string.

### Where to log

Use the helpers throughout `poll()` to trace the request lifecycle:

```typescript
async function pollMyPlugin(
  device: PluginDevice,
  credentials: PluginCredentials,
): Promise<PluginPollResult> {
  log(`Polling ${device.name} at ${device.ipAddress}`);

  try {
    const summary = await fetchSummary(host, apiKey);
    log(`Got ${summary.items.length} items`);
    return { status: 'up', ... };
  } catch (err: any) {
    error(`Failed to reach ${device.ipAddress}: ${err.message}`);
    return { status: 'down', error: err.message, deviceData: { ... } };
  }
}
```

For non-fatal partial failures inside a poll (e.g. a per-item enrichment call that failed but should not abort the rest), use `warn` rather than `error`:

```typescript
try {
  vmDetail = await fetchVmDetail(vmId);
} catch (err: any) {
  warn(`Detail fetch failed for ${vmId}: ${err.message} — using summary data`);
}
```

### What appears in the log

Your lines sit right alongside the framework's own `[Plugin]` lines, making it easy to read the full lifecycle in sequence:

```
[Plugin] Polling myplugin: My Device (192.168.1.10)    ← framework: starting poll
[Plugin:myplugin] Polling My Device at 192.168.1.10   ← your plugin
[Plugin:myplugin] Got 5 items                         ← your plugin
[Plugin] myplugin: My Device → up (5 items)           ← framework: result persisted
```

### What does not appear

Errors that occur before your module finishes loading — a syntax error, a missing `import`, or a top-level exception — are caught by the plugin loader and reported as:

```
[Plugin] Failed to load myplugin: <error message>
```

Check for that line in the server log if your plugin does not appear in the registered-plugin list at startup.

---

## 10. Registering Your Plugin

The plugin registry lives in `server/plugins/index.ts`.  It is a plain `Map<string, PluginDefinition>`.

```typescript
// Register a plugin
export function registerPlugin(plugin: PluginDefinition): void {
  registry.set(plugin.type, plugin);
  console.log(`[Plugin] Registered plugin: ${plugin.name} (type=${plugin.type})`);
}

// Look up a plugin by type string
export function getPlugin(type: string): PluginDefinition | undefined {
  return registry.get(type);
}

// List all registered plugins
export function listPlugins(): PluginDefinition[] {
  return Array.from(registry.values());
}
```

Built-in plugins are registered at the bottom of `index.ts`.  Add your import and `registerPlugin()` call there so it runs at server startup:

```typescript
// ── Auto-register built-in plugins ──────────────────────────────────────────
import { vmwarePlugin } from './vmware';
registerPlugin(vmwarePlugin);

import { myPlugin } from './myplugin';   // ← your plugin
registerPlugin(myPlugin);
```

Plugins are registered once at startup.  There is no hot-reload — a server restart is required after adding or modifying a plugin file.

---

## 11. Full Example: VMware vSphere Plugin

The VMware plugin (`server/plugins/vmware/`) is the reference implementation.  Key patterns to study:

### Credential fields

| Field | Required | Default | Purpose |
|---|---|---|---|
| `vmwareHost` | No | Device IP | vCenter/ESXi hostname or IP. Overrides the device's own IP when set. |
| `vmwareUsername` | Yes | — | vCenter SSO or ESXi local user (e.g. `administrator@vsphere.local`) |
| `vmwarePassword` | Yes | — | Password |
| `vmwarePort` | No | 443 | HTTPS port |
| `vmwareVerifySsl` | No | false | Whether to verify the TLS certificate |

The `vmwareHost` field is the reason `identifyCredentials()` checks `vmwareUsername`/`vmwarePassword` (not `vmwareHost`) — the host is optional, the credentials are not.

### Session-based authentication

vSphere uses a session token issued by a `POST /rest/com/vmware/cis/session` call.  The plugin creates the session, uses it for all data calls, then deletes it in a `finally` block:

```typescript
let sessionId: string | null = null;
try {
  sessionId = await createSession(host, port, username, password, verifySsl);
  // ... API calls using sessionId ...
  return { status: 'up', deviceData, items };
} catch (err: any) {
  return { status: 'down', error: err.message, deviceData: { ... } };
} finally {
  if (sessionId) {
    await deleteSession(host, port, sessionId, verifySsl);   // best-effort logout
  }
}
```

### Graceful degradation

Different vSphere deployments expose different endpoints (vCenter vs. standalone ESXi).  The plugin tries vCenter paths first and catches failures silently, then tries ESXi-specific fallbacks:

```typescript
try {
  const about = await apiGet(host, port, '/rest/appliance/system/version', ...);
  deviceData.version = about.value.version;
} catch {
  // ESXi may not have this endpoint — try alternate
  try {
    const dcs = await apiGet(host, port, '/rest/vcenter/datacenter', ...);
    deviceData.datacenters = dcs.value.map((dc: any) => dc.name);
  } catch {
    // Not available — continue without it
  }
}
```

### VM item mapping

Each VM from the list endpoint is enriched with a detail call, then mapped to a `PluginItem`:

```typescript
items.push({
  itemId: vm.vm,            // vSphere VM MOID — stable across renames
  name: vm.name,
  status: mapVmPowerState(vm.power_state),  // 'running' | 'stopped' | 'suspended'
  data: {
    vmId: vm.vm,
    name: vm.name,
    powerState,
    guestOs: vmDetail?.guest_OS ?? null,
    cpuCount: vmDetail?.cpu?.count ?? null,
    memoryMb: vmDetail?.memory?.size_MiB ?? null,
    macAddresses: nics.length > 0 ? nics : null,
  },
});
```

---

## 12. Testing Your Plugin

### Manual testing

1. Create a credential profile with type matching your plugin (e.g. `'myplugin'`) and fill in the required fields.
2. Assign the credential profile to a device whose IP address is reachable.
3. Navigate to the device in CoreBit and trigger a manual probe.
4. Check the server console for `[Plugin]` log lines.
5. Verify the device status updated correctly.
6. Use the REST API to inspect the resulting plugin items:
   ```
   GET /api/devices/<device-uuid>/plugin-items?type=myplugin
   ```

### Unit-testing poll() in isolation

Because `poll()` is a plain async function you can call it directly in a test script:

```typescript
import { myPlugin } from './server/plugins/myplugin';

const result = await myPlugin.poll(
  {
    id: 'test-device-id',
    name: 'Test Device',
    ipAddress: '192.168.1.100',
    type: 'server',
    deviceData: null,
  },
  {
    myPluginApiKey: process.env.MY_PLUGIN_API_KEY ?? '',
    myPluginPort: 443,
  },
);

console.log(JSON.stringify(result, null, 2));
```

### What to verify

- `status` is `'up'` when credentials are valid and the device is reachable.
- `status` is `'down'` (not an exception) when the device is unreachable.
- `status` is `'unknown'` when credentials are missing.
- `items` are stable — the same entity always produces the same `itemId`.
- Stale items are pruned after a poll (run two polls with different item sets and confirm the database only contains the latest set).

---

## 13. Backup and Restore

Plugin items are included in CoreBit's JSON backup files automatically (added in backup format v2.3).  You do not need to write any backup or restore code — the framework handles it.

During restore the `upsertPluginItem` function is called for each item in `data.pluginItems`.  The `(hostDeviceId, pluginType, itemId)` unique index ensures idempotent restores.

Items in the backup reference `hostDeviceId` by the device's UUID.  If the device was also restored in the same backup (which is the normal case) the FK relationship is intact.  If you are doing a partial restore that does not include the host device, the plugin items for that device will be silently skipped (the FK insert would fail and the restore loop catches and continues).

---

## 14. Checklist

### Built-in plugin checklist (source tree)

Use this checklist before considering a **built-in** plugin (added directly to the CoreBit source) complete:

- [ ] `server/plugins/myplugin/index.ts` created, exports a `PluginDefinition` object
- [ ] `poll()` returns a valid `PluginPollResult` in all code paths (never throws)
- [ ] Missing credentials detected early and returned as `status: 'unknown'`
- [ ] Network errors caught and returned as `status: 'down'` with a clear `error` message
- [ ] All HTTP requests have a socket timeout
- [ ] `itemId` is stable (vendor-assigned UUID or primary key, not a name)
- [ ] `deviceData` always includes `pluginType` and `lastPollAt`
- [ ] Plugin registered in `server/plugins/index.ts`
- [ ] Credential fields added to `CredentialFormData` in `shared/schema.ts`
- [ ] Credential form UI added in `client/src/pages/Settings.tsx`
- [ ] Manual end-to-end test performed (credential → device → probe → items visible in API)

### External (zip) plugin checklist

Use this checklist before distributing an **external** plugin as a `.zip`:

- [ ] `plugin.json` present with required `type` and `name` fields; `version`, `description`, and `author` filled in
- [ ] `plugin.json` has a `credentials` array declaring every credential field (name, label, type); users can create profiles from the UI without any source-tree edits
- [ ] `index.js` is a compiled ESM module (uses `import`/`export`, not `require`/`module.exports`)
- [ ] Named `plugin` export or default export is a `PluginDefinition`-shaped object (has `type`, `name`, `identifyCredentials`, `poll`)
- [ ] All npm dependencies bundled into `index.js` (no runtime `node_modules` dependency)
- [ ] Node.js built-in modules (`https`, `http`, `fs`, etc.) are kept external (not bundled) so they resolve at runtime
- [ ] `__dirname` / `__filename` not used — replaced with `import.meta.url` if file paths are needed
- [ ] Zip structure is flat (`plugin.json` + `index.js` at root) or one level nested (both files inside a single subfolder)
- [ ] Zip uploaded successfully through Settings → Extensions → Plugins (no error toast)
- [ ] Server restarted and plugin appears as **Active** in Plugin Manager
- [ ] Credential profile created from the UI using only the Plugin Manager (no source tree access needed), assigned to test device
- [ ] First poll completes without error; `[Plugin] Loaded external plugin: ...` line present in server log after restart

---

## 15. Packaging a Plugin as a Zip for Upload

CoreBit's Plugin Manager (**Settings → Extensions → Plugins**) lets you install plugins at runtime without rebuilding or redeploying CoreBit.  You upload a `.zip` file, click **Restart Now**, and the plugin is active.

This section covers how to build and package a plugin for distribution as a zip.

---

### Zip file structure

The server accepts two layouts:

**Flat (recommended):**

```
my-platform.zip
├── plugin.json
└── index.js
```

**Nested (one subdirectory):**

```
my-platform.zip
└── my-platform/
    ├── plugin.json
    └── index.js
```

Any deeper nesting, or placing `plugin.json` and `index.js` in different subdirectories, is rejected.

---

### The `plugin.json` manifest

```json
{
  "type": "my-platform",
  "name": "My Platform",
  "version": "1.2.0",
  "description": "Monitors My Platform appliances via their REST API.",
  "author": "Your Name <you@example.com>"
}
```

| Field | Required | Notes |
|---|---|---|
| `type` | Yes | Unique registry key.  Use lowercase kebab-case.  If an external plugin shares a `type` with a built-in, the external plugin takes precedence. |
| `name` | Yes | Human-readable label shown in the Plugin Manager. |
| `version` | No | Shown in the Plugin Manager.  Follow semver by convention. |
| `description` | No | Short description shown in the Plugin Manager. |
| `author` | No | Author name / email. |

---

### The `index.js` entry point

`index.js` is a compiled **ESM** module.  The server loads it with a dynamic `import()` and looks for a named `plugin` export or a default export:

```javascript
// Named export (preferred)
export const plugin = { type, name, identifyCredentials, poll };

// Default export (also accepted)
export default { type, name, identifyCredentials, poll };
```

**Rules:**

- **ESM only.** Use `import`/`export`.  `require()` and `module.exports` are not supported.
- **Required fields.** The exported object must have a `type` string and a `poll` function.  `identifyCredentials` is also required for the plugin to be routed correctly.
- **Node.js built-ins available.** `https`, `http`, `fs`, `path`, `crypto`, `url`, `net`, `tls` — import them normally; they resolve at runtime.
- **No CoreBit internals.** External plugins cannot import from CoreBit's source tree.  Copy the interface definitions you need (see "Type stubs" below).
- **npm packages must be bundled.** Any npm package your plugin uses must be compiled into `index.js`.  The server does not provide a `node_modules` folder for external plugins.
- **No `__dirname`.** Use `new URL('.', import.meta.url).pathname` instead if you need a path relative to the plugin file.

---

### Compiling TypeScript with esbuild

Write in TypeScript, compile to ESM with esbuild:

**`package.json`:**

```json
{
  "scripts": {
    "build": "esbuild src/index.ts --bundle --platform=node --format=esm --outfile=dist/index.js --external:https --external:http --external:fs --external:path --external:url --external:crypto --external:net --external:tls"
  },
  "devDependencies": {
    "esbuild": "^0.25.0",
    "typescript": "^5.0.0"
  }
}
```

The `--external:*` flags keep Node.js built-ins as live imports.  Everything else (your source files, any npm packages you install) is bundled into `dist/index.js`.

```bash
npm install
npm run build
```

---

### Type stubs for the plugin contract

External plugins cannot `import` from CoreBit's source tree.  Paste these interface definitions into `src/types.ts` and import from there:

```typescript
// src/types.ts — mirrors server/plugins/index.ts (keep in sync with the CoreBit version)

export interface PluginCredentials { [key: string]: any; }

export interface PluginDevice {
  id: string;
  name: string;
  ipAddress: string | null;
  type: string;
  deviceData: any;
}

export interface PluginItem {
  itemId: string;
  name: string;
  status: string;
  data: Record<string, any>;
}

export interface PluginMetrics {
  cpuUsagePct?: number;
  memoryUsagePct?: number;
  diskUsagePct?: number;
  pingRtt?: number;
  uptimeSeconds?: number;
}

export interface PluginPollResult {
  status: 'up' | 'down' | 'warning' | 'stale' | 'unknown';
  deviceData?: Record<string, any>;
  items?: PluginItem[];
  metrics?: PluginMetrics;
  error?: string;
}

export interface PluginDefinition {
  type: string;
  name: string;
  deviceType?: string;
  identifyCredentials(credentials: PluginCredentials): boolean;
  poll(device: PluginDevice, credentials: PluginCredentials): Promise<PluginPollResult>;
}
```

---

### Creating the zip

After building, create the zip using the flat layout:

```bash
# Flat layout — both files at zip root
zip my-platform-1.0.0.zip -j dist/index.js plugin.json
```

The `-j` flag strips directory paths so both files land at the zip root.

---

### Uploading and activating

1. Open **Settings → Extensions → Plugins**.
2. Drag the `.zip` onto the upload area, or click to browse.
3. An amber **"Restart required"** banner appears once the zip is accepted.
4. Click **Restart Now**.  The server exits with code 0 (systemd restarts it) and the page reloads after a few seconds.
5. The plugin appears with an **Active** badge in the Plugin Manager.

The server log confirms the load:

```
[Plugin] Loaded external plugin: My Platform (type=my-platform) from /opt/corebit/plugins/my-platform
```

---

### Declaring credential fields in `plugin.json`

The credential profile form is driven entirely by the `credentials` array in `plugin.json` — no source-tree edits are required.  After restart, your plugin's name appears in the **Installed Plugins** section of the credential type dropdown, and all declared fields render automatically when that type is selected.

```json
{
  "type": "my-platform",
  "name": "My Platform",
  "version": "1.0.0",
  "credentials": [
    {
      "name": "myPlatformApiKey",
      "label": "API Key",
      "type": "password",
      "required": true,
      "placeholder": "Enter your API key",
      "description": "API key from the My Platform admin panel."
    },
    {
      "name": "myPlatformPort",
      "label": "Port",
      "type": "number",
      "required": false,
      "default": 443,
      "description": "HTTPS port (default 443)."
    },
    {
      "name": "myPlatformVerifySsl",
      "label": "Verify SSL Certificate",
      "type": "boolean",
      "required": false,
      "default": false
    }
  ]
}
```

**Credential field properties:**

| Property | Required | Description |
|---|---|---|
| `name` | Yes | Key in the credentials JSONB.  Read it in `poll()` as `credentials.myPlatformApiKey`. |
| `label` | Yes | Label shown above the input. |
| `type` | Yes | `text`, `password`, `number`, or `boolean`. |
| `required` | No | Shows a red asterisk.  Enforce in `poll()` by returning `status: 'unknown'` when missing. |
| `default` | No | Pre-fills the input when creating a new profile. |
| `placeholder` | No | Placeholder text for text / password / number fields. |
| `description` | No | Helper text shown below the input. |

---

### Uninstalling

Click **Uninstall** in the Plugin Manager, then restart.  The plugin folder is removed from `$PLUGIN_DIR`.  Existing `plugin_items` rows in the database are preserved until the associated devices are deleted.
