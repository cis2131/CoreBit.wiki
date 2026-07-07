> **Requires CoreBit build 665 (b665) or later.** The bulk import endpoints (`POST /api/placements/batch`, `POST /api/connections/batch`) and their Swagger docs ship in b665+. The single-item `POST /api/placements` / `POST /api/connections` also work on earlier builds, but the reference importer below relies on the bulk endpoints — update to **b665+** before migrating.

# Migrating from MikroTik "The Dude" to CoreBit

CoreBit doesn't parse The Dude's native database directly (it's a proprietary
`dude.db` binary). Instead, migration is a two-step process:

1. **Export your Dude topology into a normalized JSON file** (format below).
2. **Run the reference importer** (`scripts/import-dude.mjs`), which creates the
   maps, devices, placements and connections in CoreBit via the REST API — in the
   right order, mapping your source ids to CoreBit ids.

This turns a multi-day manual redraw into a scripted import.

> The importer is a **reference tool**: it reads the normalized format below. How
> you produce that JSON from your Dude data is up to you — a small parser for a
> `dude.db` export, a query against your Dude source, or a hand-written file for a
> smaller estate. The normalized format is the stable contract.

---

## 1. Prerequisites

- A **readwrite personal API key**: Settings → API Keys → create a key owned by
  your user with **readwrite** access. (A system/global key also works but a
  personal key is recommended.)
- Your CoreBit server URL.
- Node.js 18+ to run the importer (no dependencies).

---

## 2. The normalized JSON format

One file with four arrays. Objects reference each other by **your own keys**
(any stable string — reuse the Dude ids); the importer resolves them to CoreBit
ids. `key` fields are optional — they default to `name` (maps) or `ipAddress`/`name`
(devices).

```json
{
  "maps": [
    { "key": "m1", "name": "Core network", "layoutKind": "canvas", "description": "Imported from The Dude" }
  ],
  "devices": [
    { "key": "d1", "name": "Core-RB1", "type": "mikrotik", "ipAddress": "10.0.0.1" },
    { "key": "d2", "name": "Dist-SW1", "type": "switch",   "ipAddress": "10.0.0.2" }
  ],
  "placements": [
    { "deviceKey": "d1", "mapKey": "m1", "x": 400, "y": 200 },
    { "deviceKey": "d2", "mapKey": "m1", "x": 700, "y": 200, "latitude": 55.66, "longitude": 12.5 }
  ],
  "connections": [
    {
      "mapKey": "m1", "sourceDeviceKey": "d1", "targetDeviceKey": "d2",
      "sourcePort": "ether1", "targetPort": "eth5",
      "connectionType": "ethernet", "linkSpeed": "1G",
      "cableId": "C-001", "cableColor": "blue", "cableType": "cat6a",
      "cableLength": 5, "cableLengthUnit": "m", "cableNotes": "MDF patch"
    }
  ]
}
```

### Field mapping (Dude → CoreBit)

| The Dude | CoreBit field | Notes |
|---|---|---|
| Device name | `devices[].name` | required |
| Device address | `devices[].ipAddress` | used to de-duplicate / match on re-run |
| Device type | `devices[].type` | e.g. `mikrotik`, `switch`, `server`, `snmp`, `ping` |
| Network map | `maps[].name` | matched by name on re-run |
| Device position on a map | `placements[].x` / `.y` | canvas coordinates |
| (geo maps) lat/long | `placements[].latitude` / `.longitude` | optional |
| Link between devices | one `connections[]` entry | uses **device keys**, not names |
| Interface names | `sourcePort` / `targetPort` | ⚠ CoreBit uses `sourcePort`/`targetPort`, **not** `sourceInterface`/`targetInterface` |
| Link type / speed | `connectionType` / `linkSpeed` | e.g. `ethernet`, `1G`/`10G` |
| Cable label/colour/type/length/notes | `cableId` / `cableColor` / `cableType` / `cableLength` (+`cableLengthUnit`) / `cableNotes` | TIA-606-B cable docs |

Anything not represented here (probes, credentials, notification rules, etc.) is
**not** imported and should be configured in CoreBit afterwards.

---

## 3. Run the importer

Always **dry-run first** — it reads and resolves everything and prints exactly
what it would create, without making any changes:

```bash
COREBIT_URL=https://corebit.example.com \
COREBIT_API_KEY=<readwrite personal key> \
  node scripts/import-dude.mjs topology.json --dry-run
```

Then run for real (drop `--dry-run`):

```bash
COREBIT_URL=https://corebit.example.com \
COREBIT_API_KEY=<readwrite personal key> \
  node scripts/import-dude.mjs topology.json
```

It runs in order — maps → devices → placements → connections — and prints a
per-stage summary with any per-row errors.

---

## 4. Idempotency & re-runs

The importer is safe to re-run:

- **Maps** are matched by name (existing ones are reused, not duplicated).
- **Devices** are batch-created and skipped if the IP already exists; keys are then
  resolved by IP, then name.
- **Placements** skip a device already placed on that map.
- **Connections** are created for resolved rows; unresolved rows are reported.

So you can fix your JSON and run again — only the missing pieces get added.

---

## 5. Limitations (v1)

- No native `dude.db` parser — you produce the normalized JSON (see the note at
  the top). Community `dude.db` parsers can emit this format.
- Connections aren't de-duplicated server-side, so avoid listing the same link
  twice in one file (or clear the map first).
- Only topology is imported (maps, devices, placements, connections + cable docs).
  Monitoring/probes/credentials/notifications are configured in CoreBit after import.

---

## Under the hood (REST API)

The importer uses the public API — you can script against it directly:

- `POST /api/maps` — create a map
- `POST /api/devices/batch` — bulk-create devices
- `POST /api/placements/batch` — bulk-place devices on maps
- `POST /api/connections/batch` — bulk-create links (with cable docs)

All require a readwrite key. Full request/response shapes are in the OpenAPI spec
at `/api-docs` on your instance.
