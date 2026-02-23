
Status | Meaning | Color in UI
-- | -- | --
online | Device responds fully (API/SNMP + ping) | Green
stale | Device responds to ping but its management protocol (Mikrotik API, SNMP) is unreachable or returning outdated data | Orange (clock icon)
warning | Device has a specific warning condition (e.g., high resource usage) | Yellow
offline | Device is completely unreachable after N consecutive failed probes | Red
unknown | Device has never been probed yet (newly added) | Gray

