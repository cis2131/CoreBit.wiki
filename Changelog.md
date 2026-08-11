# 1.0.0 b798
- SNMP polling improvements.
- Prometheus metrics can now use the "Status" display type — map raw values to OK / Warning / Error and alarm on them, the same way SNMP status metrics work. The Prometheus metric editor has been brought in line with the SNMP one: display type, transform, alarm thresholds (or a status value-mapping), a hide-from-display option, and a Browse button to pick metrics from the exporter. Works on both credential profiles and per-device custom credentials.
- Bulk actions on the Incidents page (admin only): select several incidents — or all of them — and Resolve, Acknowledge, or Delete in one go. Delete is there to clean up incidents left hung by unexpected events

# 1.0.0 b774 
- Monitor bandwidth on a single interface — no map link required. Until now, bandwidth was measured on a connection drawn between two devices. You can now open any interface (Interface Settings → Monitor traffic) and monitor it directly, with Warning/Critical thresholds on utilization % and/or an absolute RX/TX rate in Mbps/Gbps. The interface becomes the single source of truth for its traffic: a map link can point at it and mirror its live stats and history, so the two never disagree. Canvas gauges, single‑stat tiles and charts can use a monitored interface as their data source, and you can optionally let an interface's breach raise the whole device's status.
- Alarm on built‑in device vitals — no custom OIDs needed. 
- HP iLO servers can now alarm on overall Health, CPU temperature, and failed power supplies or fans (counted as failures, so losing 1 of any number of PSUs/fans alarms regardless of chassis size). 
- MikroTik devices can alarm on CPU, memory and disk usage. Set the thresholds once on the credential profile and every device inherits them; override — or switch off — any single vital on an individual device. These use the normal Metric Alarm notifications and on‑duty routing, and work on every licence.
- iLO "Health Summary" card. The device window now shows HPE's full Subsystems & Devices table — Smart Storage Battery, storage, redundancy, Agentless Management and more — mirroring the iLO web UI. A server that goes to "Warning" finally tells you which subsystem is unhappy instead of leaving you guessing.
Incident teams. Add teammates to follow an incident, each with their own notification level — All, Status only (lifecycle events like declared/resolved/escalated), or None — so a manager can follow along and get just the headlines. When CoreBot opens an incident, the current on‑duty operators are added as participants automatically. 
- The incident update field is now a proper multi‑line box, and formatted text (bold, lists) renders in the timeline.
- Clearer device stacks. The blue count badge now also appears on Proxmox and VMware host nodes (previously only standard devices showed it). Click the badge to fan the stacked devices out and jump straight to the one you want. And when a device inside a stack has an alarm, the badge turns that colour (the worst status in the stack) instead of recolouring the whole parent device — so you can tell the parent is fine but something under it needs attention.
- "Traffic not responding" warning. If SNMP polling for a monitored interface stops responding, CoreBit now flags it clearly instead of quietly leaving the last numbers frozen on screen.
- Bandwidth monitoring works again on busy or large switches. On a switch with many interfaces or high CPU, the SNMP lookup that finds an interface's index used to read the list one row at a time (23 seconds on a ~30‑port core switch) and time out — so the interface never got an index and traffic sat blank or at 0 bps. It now fetches the whole list in a single bulk request (2 seconds), so traffic shows up immediately. This also removed a slow, repeatedly‑failing lookup that had been inflating the overall traffic‑monitoring cycle time.
- Older HP iLO4 (Gen9) servers no longer flap to "stale". Their health probe legitimately takes several seconds, so the generic timeout was too tight. iLO now gets a longer default timeout and must miss several checks in a row before it changes state (a single slow‑but‑reachable probe no longer trips it).
- Fewer false "Server unreachable" banners. The reconnect banner is driven by a lightweight health check; it used to flip on the very first missed poll, so a brief hiccup — a garbage‑collection pause, a momentary stall, a reverse‑proxy micro‑timeout — would flash the red bar even though the server was fine. It now waits for two missed checks in a row (10‑second timeout each); a genuine outage still surfaces within one extra poll.

- Brief link flaps between polls are caught. A port that bounces and recovers between two checks used to slip through unnoticed. CoreBit now detects it via SNMP ifLastChange / node_exporter carrier‑change counters, so short flaps are logged and alerted.

- CoreBot now reaches device‑group on‑duty operators. When an incident involves a device whose group has its own on‑duty schedule, those operators now get CoreBot's page, its report, and a spot following the incident — previously only the global on‑duty rota did, so a group's on‑duty person could get the raw alarm but never CoreBot's investigation.
- Reopen/resolve notifications and flap handling. You're now notified when an incident is reopened or resolved (with the reason), and a repeatedly‑flapping issue reopens the same incident within its window instead of piling up a new incident every time.
- New server‑side diagnostics were added to pinpoint any remaining brief freezes: CoreBit now logs exactly when and for how long the internal event loop stalls, and which request was running at the time.
- The built‑in "Ask your network" assistant's how‑to help was expanded to cover these new features (per‑interface bandwidth, device stacks, device‑vitals alarms, and the Incident Manager / CoreBot).
- The Incident Manager and CoreBot remain part of the Enterprise feature set, free to use during the preview period.



# 1.0.0 b728
- Per-interface bandwidth monitoring, an AI first responder (CoreBot), and a full Incident Manager.==
- Per-interface traffic monitoring: monitor any interface's bandwidth — utilization % and/or absolute RX/TX thresholds — without needing to draw a link between two devices on a map. Canvas gauges, single-stat widgets and charts can use it as a data source too.
- CoreBot, an optional AI first responder. When an alarm fires it investigates on its own: groups related alarms into one incident, works out which device is actually at fault versus only affected, checks for reboots and trends, and writes up a conclusion. It joins Operators on Duty and pages whoever's on shift with its verdict, and closes out incidents that resolve themselves automatically. Understands virtual machines, placeholders, and devices used across multiple maps. Off by default — enable it under Settings → AI Assistant.
- A full Incident Manager: every incident — declared by CoreBot or by hand — gets a real tracked record (title, status, severity, downtime, who declared and resolved it) and a full, live-updating timeline of alarms and CoreBot's own investigation steps. Incidents can be delegated to a colleague like a service ticket, searched and sorted in a proper list, and shown live on the canvas status widget and a toolbar alert badge.
- The AI assistant and CoreBot can now look up MAC addresses — a device's own interface MACs, a switch's learned MAC address table, or a network-wide search for where a MAC is connected.
- Some devices could get stuck showing a warning or as offline on the canvas even though they were actually online and healthy. Leftover alerts (from a removed interface, a deleted credential profile, or a metric that stopped reporting) now clear themselves automatically.
- A gauge or stat widget showing a device's CPU/memory no longer looks "live" once the device goes offline or stale — it now dims and shows a small clock icon, so it's clear the value is frozen at its last reading.
- An unreachable Proxmox or VMware device could show "no credentials configured" instead of "device unreachable", even with valid credentials the two are now told apart correctly, and the error message correctly names which service is actually unreachable.
- A vSphere device could show "Offline" together with a very recent "Last Seen" time, which was confusing — Last Seen now only updates when the device was actually reached.
- Bandwidth alerts no longer repeat every few minutes while a link or interface sits stably in a warning/critical state, and the "all clear" recovery message is now always sent, even if it arrives while a previous alert is still in its cooldown period.
- Devices reached by hostname instead of an IP address (e.g. a DDNS name) no longer show as permanently offline.
- Fixed saved reports being lost when restoring a backup, and fixed a backup bug that stored custom-field and credential-profile data incorrectly.

Notes
- CoreBot and the Incident Manager are part of the Enterprise feature set and free to use during the preview period (purchase within preview period will grant full access forever).
- If you run CoreBit via Docker, its bundled network is now pinned outside Docker's default address range, avoiding a rare but real conflict with home/office networks that use the 172.16.0.0/12 range.

# 1.0.0 b685
- The In/Out traffic badge on connections now shows direction spatially: the arrows point along the link the way traffic actually flows on the map (toward whichever device each direction is heading) instead of fixed down/up icons. It matches the flow animation and reads correctly no matter which interface is monitored or how the devices are arranged (above, below, left, right or diagonal). Colours still indicate RX (blue) and TX (green).
- Traffic direction (In/Out) is now "Auto" by default — reliably detected from the monitored interface and used consistently by the In/Out badge, the Traffic Statistics panel and charts, and the flow animation. On upgrade, the old per-connection direction flips are cleared (they were workarounds for the previous, less reliable detection). If a specific link shows the wrong direction, turn on "Flip RX/TX" for that connection and it swaps the badge, charts and animation together.

# 1.0.0 b679
- Traffic-flow animation on connections: turn it on for any monitored link (Connection properties → Monitor Interface) and a soft light glides along the line — one for each direction — at a speed that reflects how busy the link is. Up and down move at speeds proportional to their traffic, so you can see at a glance which way the link is loaded. Works on both the canvas and the geo map, and the line keeps its normal Link-Types colour.
- Status view element for maps: drop a live status panel onto a map, like the one in the top bar — a colour summary across the top and a list of devices in an alert state below. Choose between only this map's devices or all alarms, pick a view mode, and see the latest events. Same styling options as the other widgets.
- Export your inventory to CSV: the Device Inventory now has an Export button that downloads exactly the rows you've filtered and sorted — including your custom fields — ready to open in Excel or Google Sheets.
- Device inventory: reworked with three view modes, more columns, automatic operating-system detection, and CSV export.
- The map "Draw" menu is now called "Elements", since many of the items aren't really drawing tools.
- The paid plan is now called "Business" (previously "Pro") — the same unlimited-device licence, with a clearer name alongside the upcoming Enterprise edition. Existing licences keep working unchanged.
- Fixed SNMPv3 devices using DES encryption failing to poll on newer systems (OpenSSL 3). DES is enabled automatically again, with a clear message if it can't be.
- Fixed some fields being silently dropped when creating or updating devices and connections through the REST API.

# 1.0.0 b671
- Import your network straight from MikroTik "The Dude".
- Import from The Dude: upload your dude.db in Settings and CoreBit recreates your maps, devices, links and placements in one step.
- Bring over the WinBox logins stored on your MikroTik devices — either as a few shared credential profiles, or as per-device credentials when each device has its own login.

# 1.0.0 b670
- Custom fields: define your own device fields with a name and type (Text, Number, Yes/No, Date, URL, or a Select list). A field is global — define it once and it applies to every device, so it stays consistent in search. Add one directly from a device, or manage them in Settings → Custom Fields.
- Per-device address: each device now has Address, City, Postal code and Country fields in its Site & Location section — handy when every device sits at a different address.
- Tags: simple grouping labels on devices (for example, to separate devices from different owners at a shared site).
- Device Inventory now searches and filters across all of it: device type, tags, address (city/country) and custom-field values.
- Restore now shows a clear message when a reverse proxy (e.g. nginx) rejects a large backup upload as "too large" (HTTP 413), instead of raw server output.
- Fixed a case where two app instances started on the same port could serve inconsistent data.
- The Enterprise preview badge now states these features are free for everyone (Free and Pro) through the end of August 2026.

# 1.0.0 b668
- AI assistant ("Ask your network"): ask about your network in plain language and get answers from live data. It investigates across devices, runs read-only checks (ping, traceroute, port checks, SNMP, live probes), knows the map you're viewing, reads each device's documentation notes, and links straight to the devices it mentions.
- AI Reports: have the assistant write and save reports — security summaries, work plans (for example, steps to replace a server), or a write-up of what it found. Reports are kept on each device and on a new Reports page, and can be printed or saved as PDF.
- Security Testing: run an authorized, non-destructive security scan of a device. It checks open ports, exposed databases and admin services, TLS/certificates, web issues, and known vulnerabilities — with links straight to the security advisory — then saves the findings as a report. Choose a full assessment or a custom request such as "scan port 80". Detection only: it never brute-forces, logs in, or changes the device.
- The security scanner now checks every open web port (including plain HTTP on port 80), not just HTTPS.
- Clearer message when the AI assistant hasn't been set up yet.
- Reports and the security scan windows now scroll correctly, and print/PDF renders the formatted report.
- Long reports now save reliably.

Enterprise preview

- Reports and Security Testing are planned Enterprise features. They are free for everyone (Free and Pro) through the end of August 2026. Any Pro license activated before then keeps access to these features after the Enterprise version launches.


# 1.0.0 b657
- Fixed: only one map can be set as the startup default now. Previously more than one could be marked, and the wrong map could load on startup.
- Added: filter and search in the device Interfaces list and the Connectivity tab — show Online, Offline or All, and search by name or description. Interfaces now also sort in natural order (e.g. 0/2 before 0/10).
- Fixed: probe failures are now written to the Event Log with their error details, not only sent as a notification.
- Fixed: a clearer message when an uploaded image is too large, and it appears in front of the dialog.

# 1.0.0 b656
- Added an optional 'Usage Statistics' in setting. Turn it on to share anonymous stats (CoreBit version, number of licensed devices, and performance averages — never device names, IPs, topology or credentials) and get +10 free devices while it's on.

# 1.0.0 b641
- Fixed backups failing on new installations
- Fixed permission errors when uploading MIB files

# 1.0.0 b629
- Status-bar vitals override: show CPU, Memory, or Uptime from any custom or calculated SNMP/Prometheus metric.
- SNMP discovery: enter a Base OID or pick a MIB section to walk just that subtree — much faster and finds OIDs a full auto-walk can miss. 
- In-app updates: check from Settings -> About CoreBit, see what's new and how to update

# 1.0.0 b626
- Added Multi select variables, when building "At a glance content" and notification profiles.
- Added Winbox protocol. It is now possible to retrieve data from Mikrotik devices, using real winbox protocol, like The dude does.
- Added Calculated Metrics to custom credentials.
- Added notifications to custom metrics values.
- Added Annotation overlay to canvas, so it is possible to sketch on top of maps.
- Added initial probe monitoring to devices, allowing for monitoring of Ports SSL certificates, web services etc.
- Added Notifications to probe monitoring.

# 1.0.0 b549
- Added Chart and Gauge elements. They can be freely placed on any Map (Except Geo map), and can display any metrics. Bandwidth charts require  a connection with enabled bandwidth monitoring.
- Added new Sound notification option to users alert list. Sound notification will be played to the user in the browser, if logged in.

# 1.0.0 b536
- Fixed "Other user made changes" message when connections opdated by system.
- Initial support for plugin system (More details later).
- Added vmware support
- Added api key per user
- Added user safe vault storage to use with upcoming companion app.
- Added detailed device list and search function.

# 1.0.0 b500
- Added email to notification methods.

# 1.0.0 b492
- Added connection management, to gain easy management access to devices. It uses browser URI scheme to open terminals, winbox rdp and browser.
- Added tunnel function, so managers don't need to have direct access to the devices. CoreBit creates a dynamic tunnel to the device upon access, and automatically closes it again when not used (See disclaimer in settings).

# 1.0.0 b464
- Added submap element to device types. 
- Added the possibility to select any interface on a connection (Not just the source or target interface).

# 1.0.0 b448
- Added connection reuse to iLO, to avoid spamming event logs.
- Added probe interval to iLO
- Added graphs to probing times in settings.
- optimized ip address probing for ipv6
- Redesigned IPAM, and added support for nested subnets and ipv6
- Added Vlans to interfaces and added a new VLAN inventory browser.
- Made packet loss more visible in ping graphs.
- Added monitoring with backend server, so it is visible if backend goes down.

# 1.0.0 b390
- Added rack elevation management to CoreBit.
- Added ANSI/TIA-606-B compliant documentation format.
- Added cable labeling option to connection
- Improved scan modal to better include results.
- Added extra images to documentation.

# 1.0.0 b374
- Added auto placement of devices that has coordinates when dragging to a Geo map.
- Fixed a bug in global search.
- Fixed a bug in Dynamic interface, where addresses was not removed from ipam.

# 1.0.0 b373
- Added dynamic setting to Interfaces, so ip addresses are replaced instead of added to IPAM.
- Added full Rest API
- Added feature to import device documentation.

# 1.0.0 b361
- Added visual indication to monitored ports
- Added access to interface settings from connection dot. 
- Added notifications to interface status change.
- Added notifications to interface speed change.
- Changed Notification templates to be a global setting, instead of having to customize every channel.
- Added better interface Opperstate detection.
- Added interface linkstate logging.

# 1.0.0 b358
- Fixed use of ipv6 and hostnames in credential profiles.
- Made snmp browser wider.
- Added SNMP metrics browser for Mikrotik credentials profiles.
- Added SNMP browser for SNMP credential profiles.
- Added Node exporter metrics browser to credentials profile.

# 1.0.0 b344
- Added virtuel / Physical indications on interfaces.
- Added TimescaleDB option to metrics database, so it is possible to store metrics data up to 5 years.
- Added per device metrics data depth override.

# 1.0.0 b322
- Extended possible Metrics history period to 90 days. (Please consider performance and storage need for large networks)
- Added per device Metrics history depth override.

# 1.0.0 b317
- Added full SNMP OID support, with function to import oid files.
- Fixed missing values in "At a glance" from custom values.
- Added quick edit, and delete of connections from device interfaces.

# 1.0.0 b301
- Added MIB file upload to settings. This file can be chosen when walking snmp in custom credential settings on a device. It is only tested on Mikrotik, and probably not that effective with devices that uses many MIB files.
- Added auto connect function to map settings. If enabled, it will automatically draw connections to devices that matches based on device mac, and mac address tables.
- When adding a connection, speed will automatically be set according to lowest interface speed in the connection.

# 1.0.0 b262 (Accumulated versions)
- Added mac address table retrieval from switches (SWOS CRS, Generic SNMP devices).
- Improved memory usage with many devices.
- Improved cleanup of expired historical data.

# 1.0.0 b228
- Added 2FA login.
- Added enhancements to security in general
- Added change password functions to user.
- Added Password complexity requirements.
- Added "Public" dashboard mode (a map can now be made available without login in read only mode).
- Fixed label positioning with closed sidebar.
- Added Cluster mode to Proxmox connections to vm guests. (Used for hosts with HA / VRRP / keepalived etc.).

# 1.0.0 b216
- Fixed missing updated on "At a glance content" for placeholders.

# 1.0.0 b215
- Added at a glance view to devices.
- Added counters for maps (Devices, online offline etc).
- Fixed bandwidth labels, so they are placed on top of devices.
- Fixed bug when creating connections.

# 1.0.0 b206
- Added Device designer, It is now possible to change the colors etc. of devices.
- Added Links designer, so included connections can be modified, and new can be added.

# 1.0.0 b201
- Optimized left bar layout, and fixed problem with long names.

# 1.0.0 b200
- Improved restore when restoring from server side backup.

# 1.0.0 b198
- Added link to historical bandwidth graphs from label on links.

# 1.0.0 b197
- Added device stacking feature (Still experimental), so devices can be placed in a stack. This can be used for servers with several devices like node_exporter, and iLO, or stacking multiple switches together to one device (eg. Fabric or similar). Note that device stacks are global across maps.
- Added mac address retrieval for interfaces from SNMP (Where supported), node_exporter and mikrotik devices.

# 1.0.0 b185
- Added support for redfish protocol (Tested on HP iLO), vitals can now be polled from the iLO service. (It currently works as separate device)
- Fixed too small int type for Historical bandwidth logging. (If updater fails to modify database scheme, fix database manually with:
psql -h localhost -U corebit -d corebit -c "ALTER TABLE connection_bandwidth_history ALTER COLUMN in_bytes_per_sec TYPE bigint, ALTER COLUMN out_bytes_per_sec TYPE bigint;"
(Replace username, and database name as needed)

# 1.0.0 b170 (Accumulated versions)
- Improved system backup and restore.
- added polling time to devices.
- Added variables to placeholders.
- Fixed so ping only devices now respects failure count settings.
- Latency graphs now show packet loss more clear.
- Notifications are now logged to eventlog.
- Better handling of prometheus vs. snmp devices.
- Fixed timezone in eventlog and graphs.

# 1.0.0 b134
- Fixed false alarm notifications for devices that was already down.
- Fixed broken properties pane for text and box. (Removed function to have more than one panel open at a time, it was only a good idea on paper).

# 1.0.0 b132
- Added multi select of devices, to move groups of devices at the same time.

# 1.0.0 b131
- Fixed problem when deleting a device in offline state.
- Fixed labels not placed on line path, then usiog curved lines in Geo Map

# 1.0.0 b130
- Added full clock functionality to text boxes.
- Added full timezone lists to all timezone settings.

# 1.0.0 b127
- Added a variable system for tekst and Notifications. It is now possible tho select metrics from devices, or system values.
- Added styling to texts, so it can be used as a text area.

# 1.0.0 b124
- Added option to not send notifications when device goes from stale to online.
- Added test button to global notification channels

# 1.0.0 b123
- Improved polling speed (Can now probe 325 mikrotik devices in about 15 seconds, with a threadcount at 125).
- Added option to disable API retry for Mikrotik api (Specially for older firmware, of if other solutions polls the device api) -This was default before, and disabled now. So if you experience timeouts with Mikrotik api, enable this in the settings.

# 1.0.0 b119
- Added setting for marker types in Geo view.
- Map now saves last place, and zoom level, when changing maps.

# 1.0.0 b118
- Added feature to move device to front when hovered upon in geo map view.
- Added better markers to Geo maps.
- Added links to submaps with indication if a device on a submap is down.
- Added new indication to map grouping to show if a device in a group links to a maps with downed devices
- Added backend monitoring and statistics.

# 1.0.0 b107
- Added geographical map view.

# 1.0.0 b106
- Added option to lock a Box or a text, so it can't be moved.
- Compacting top menu a bit.

# 1.0.0 b105
- Added resize of boxes by dragging in the corners.

# 1.0.0 b104
- Added design elements in form of Boxes and text, that can be added to the mpas.
- Added more design features to Maps, in form of Background color, grid visibility.
- Added lock function to maps, to avoid unintended moving of devices.
- Improved backup.
- Fixed build in health function in Docker image
- Extended device properties width, to allow more rom for device information.

# 1.0.0 b102
- Added 100M linktype
- Added line properties to Custom link.
- Updated db settings in docker to 127.0.0.1
- Fixed missing device type for Prometheus Node exporter hosts when added trough scan.

# 1.0.0 b101
- Fixed wrong eth0 interface being added to devices.

# 1.0.0 b100
- Added fping to docker image.
- Simplified database configuration in docker compose.

# 1.0.0 b98
- Fixed flipped graphs in historical view.

# 1.0.0 b96
- Fixed a bug that showed placeholder devices as down.

# 1.0.0 b95
- Fixed duplicate interfaces on some devices.
- Fixes duplicated vm guests on proxmox nodes.

# 1.0.0 b92
- Fixed displaying of custom added snmp OID's

# 1.0.0 b91
- Fixed logs on devices going from online to stale on every poll.
- Added placeholder device type, for Internet, Remote network etc.

# 1.0.0 b90
- Added latency monitoring (Smokeping style). It is now possible to add any ip address to latency monitoring. If the ip address is on an interface that is part of a Connection to another device, then the connection will flash, and switch to a dash, dotted pattern when packet loss is detected on the ip address.
  
# 1.0.0 b83
- Fixed extending historical logging for other than 24h
- Moved Custom link speed to top of page.

# 1.0.0 b82
- Changed Utilization calculation for wifi and custom links.

# 1.0.0 b81
- Added custom metrics for SNMP devices. It is now possible to add custom oid's to monitor specific values on the device.

# 1.0.0 b76
- Added Boolean to device custom metric types.

# 1.0.0 b71
- Fixed Metrics labels and units

# 1.0.0 b70
- Added historical logging to node exporter custom metrics.

# 1.0.0 b68
- Fixed bug in charts.
- Added wifi and 2,5 gbit to link speeds.
- Added custom speed type to link speeds.

