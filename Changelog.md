# 1.0.0 b1062
This stable rolls up everything since the last stable (b1040): CoreBit now receives syslog, with a live log viewer, filter and alert rules and AI help; a new front-panel view of every switch and router; connectivity outages explained at a glance with a report for your provider; a Monitors view of everything CoreBit checks; and graphs that never hide missing data. Update as usual — bare-metal from the web interface, Docker with docker compose pull && docker compose up -d. Remote probe agents should be updated too.

**New — Syslog**
- CoreBit can receive syslog from your routers, switches and servers (Settings → Syslog). Unknown senders are held back until you accept them.
- Live Syslog viewer with filters, search, a rate chart you can zoom into, and the lines around any line — also as a Syslog tab in each device window.
- Filter rules: choose log lines CoreBit should not store, for example logins from your monitoring servers. "Don't log lines like this" on a line creates the rule for you.
- Alert rules: raise a warning or critical alarm when matching lines arrive — a loop, a router reboot, repeated login failures. The alarms follow the device's notifications and on-duty plan.
- "Ask AI" on a line explains it and pieces together what happened from the lines around it; the AI assistant and CoreBot can search the syslog.
- MikroTik routers can be set up to send syslog from their Run Command dialog.
- Syslog runs separately from monitoring, so a flood of log lines never slows down device probing.

**New — Front panel**
- A device's Connectivity tab shows its ports drawn like the real switch front: link lights by speed, VLAN colours under each port, what is connected to each port, and port details on click.
- Click a VLAN to light up the ports that carry it. Renamed MikroTik ports are shown in their real place.
- Ports with bandwidth monitoring show the bandwidth graph when you hover their icon; the bell or eye on a watched port opens its settings.
- "Pop out" opens the front panel in a large window, and any known device on the tab opens its own window.

**New — Connectivity outages**
- Outages are shown at a glance: what was unreachable, from where, for how long, what kept working and where the connection stopped, with a path view before, during and after.
- A report for your upstream provider, in English or Danish, to copy, download or save as PDF.
- "What happened?" asks the AI assistant to explain an outage.

**New — Monitors view**
- The device inventory has a Monitors view: every SSL certificate with days left, service check, interface, metric, router-set uplink and config backup across all devices in one list, filtered by kind, type and problems.
- The device window has a Properties button for superusers and admins, and the inventory can hide devices in maintenance or retired.

**Missing data is never hidden**
- Graphs show gaps as wide as the time with no data, and a graph whose data stopped runs on to "now".
- Current values say "No data since …" instead of showing an old value; gauges and single-stat widgets are dimmed with an explanation when their value is not live.
- The mobile app shows how old each custom metric value is.

**Weak and busy devices**
- Per-device polling interval: poll a switch whose CPU can't keep up less often than the rest.
- Command metrics can run less often, for example for counting routes on a big routing table.
- Router-set checks leave a busy router alone for a few minutes instead of checking it every few seconds.

**HTTPS certificates**
- Admins and the on-duty operators are warned when the HTTPS certificate is about to expire, has expired, or fails to renew.
- Clearer message when the DNS provider's API token has expired (Telecom X needs a persistent token).

**Remote agents**
- Optional wait before "agent offline" alerts, so short blips don't page anyone.

**Fixes**
- Fixed device probing that could stop completely when secondary credential profiles are slow or don't answer; they are now checked in parallel.
- Fixed MikroTik routers that could stop being polled for days ("session busy"), leaving old data and a false offline alarm.
- Fixed automatic certificate renewal not running after switching to Let's Encrypt until a restart.
- Fixed remote agents reported offline while still connected, and duplicate "agent offline" alerts.
- Fixed short outages being shown as route changes when a traceroute was cut while it ran.
- Fixed "Disable Probing" still polling a device's interface traffic.
- Fixed multi-line commands and command actions on MikroTik devices failing.
- Fixed "SNMP is not answering" for a device that answers SNMP but was briefly too busy.
- Fixed the Debug Probe listing links without traffic monitoring as failing.


# 1.0.0 b1040
This stable rolls up everything since the last stable (b1016): Diagrams — draw.io diagrams inside CoreBit with live device status, connectivity failover advice for router sets, a new AI chat window with saved chats and screenshots, low-traffic alarms, selecting and acting on many devices at once on the map, and a long list of fixes. Update as usual — bare-metal from the web interface, Docker with docker compose pull && docker compose up -d. Remote probe agents should be updated too.

**New — Diagrams (draw.io)**
- A new Diagrams page with draw.io diagrams of your network, stored in CoreBit and included in backups.
- draw.io is an optional add-on: an administrator installs it once from the Diagrams page — from GitHub, or by uploading draw.war on servers without internet. CoreBit runs its own copy; nothing is sent to diagrams.net.
- Make a diagram from a map, from some selected devices, or from a blank page. Devices, links, texts, boxes and floor-plan images come along.
- The full draw.io editor, with a library of your CoreBit devices and of your map images to drag in.
- The live view colours devices by status and links by load, shows traffic on links, and opens a device when you click it.
- Choose how each device type, or a single device, is drawn — from over 9,000 draw.io shapes including Cisco, HPE Aruba and rack equipment, or the device's own uploaded icon.
- The AI assistant can create diagrams for administrators and superusers: of a map, part of a map, or its own layout of the devices you ask about.
- Diagrams can be downloaded as .drawio files.

**New — Working with many devices on a map**
- Hold Option/Alt and drag to select an area — devices, widgets, texts and boxes. Selected items move together.
- Right-click a selection to start an AI chat about those devices, create a diagram, add them to an EVE-NG lab, copy them to another map (with the links between them), or remove them from the map.
- A single device's right-click menu can start an AI chat about it.

**New — Connectivity failover (router sets, Enterprise preview)**
- Describe how a router set fails over — VRRP priorities, BGP filters — and CoreBit tells you when to switch and back, with the exact router change to make (Advise mode; it does not change routers yet).
- Linked router sets: a branch follows its core routers, so a core that loses its internet moves every branch at once.
- A safety check reads the routers and warns about settings that would not move the traffic.
- Faster checks while something is wrong, VRRP changes read from the router's own log, short outages and routes that go down and come back are now shown.
- The router-set list shows what each set checks and its live state; the diagrams show which router and which path carry the traffic; the set can be edited directly from its view.

**New — AI assistant**
- A floating chat window with saved chats per user, screenshots and pasted images.
- CoreBot keeps a shared memory of what it learns about your network, shown on each device.
- New tools for traffic history, route history and per-volume disk usage.

**New — Alarms and monitoring**
- Low-traffic alarms: alert when RX or TX on a link or interface falls below a rate, optionally only within a daily time window.
- Per-device probe scheduling (beta setting): every device gets its own polling time, failed devices are retried quickly and down devices are checked by ping.
- Probe "Test now" and service scans run from the device's remote agent.
- Devices in maintenance show a spanner badge on every map and are listed in the status overview.

**Fixes**
- Fixed CoreBit being stopped by the system during its daily backup on large installations; backups now use far less memory, and bare-metal installs get a memory limit sized to the server.
- Fixed holes in traffic graphs.
- Fixed BGP sessions on RouterOS 7.6 being shown as down.
- Fixed 1 in 256 Winbox logins failing with the right password, and long Winbox lists being cut off.
- Fixed false "no VRRP master" and false route changes in router sets.
- Fixed deleted UniFi uplink links coming back.
- Fixed two different switches being shown as the same machine.
- Fixed error messages being hidden behind dialogs.
- Fixed the top-bar search results not scrolling, and the "⋯" menu sometimes missing.
- Fixed agent installs stopping on Red Hat systems without fping, and the installer not recognising Linux Mint and other derivatives.


# 1.0.0 b1016
This stable rolls up everything since the last stable (b1005): a new ping engine that keeps large installations responsive, device maintenance mode and retired devices, config backups that run as one scheduled job with one readable report, and EVE-NG Labs — build test networks, or copies of your own network, in your own EVE-NG server. Update as usual — bare-metal from the web interface, Docker with docker compose pull && docker compose up -d. Remote probe agents should be updated too.

**Important for large installations and Docker**
- Pings now run from a small helper process and are grouped with fping. This fixes the web interface and API freezing on installations with thousands of devices, and zombie ping processes piling up in Docker.
- If you set COREBIT_PING_WORKER=0 as a workaround, remove it after updating.
- Docker: add "init: true" to the CoreBit service in docker-compose.yml (the shipped file has it).

**New — Maintenance mode and retired devices**
- Put a device in maintenance (now, or a planned window with an end time): it is still monitored, but never alerts or opens incidents, and open incidents are closed when it starts. If it is still down when maintenance ends, you get one notification.
- Retire a device: it is no longer probed, is hidden from maps, and stays in the device inventory.
- Devices in maintenance or retired are not listed as offline, stale or warning in the status overview, the map status widget or the device inventory — the inventory has its own "Maintenance / retired" filter.
- Muting a device now also stops its channel notifications.

**New — Config backups**
- Backups run as one job at a fixed time: daily, on chosen weekdays, or every few hours. Devices that fail are retried once in the same job, and one report is sent when the job is done.
- "Run all backups now", and the next run and last job are shown in the backup settings.
- The email report is a readable table with device, IP address, status and details.
- "Include passwords and keys" can be set for all devices, for chosen device groups and credential profiles, or per device.
- Arista EOS configuration backups.

**New — EVE-NG Labs (Enterprise preview)**
- Connect your EVE-NG server (Pro or Community, including EVE-NG 7) through a CoreBit agent installed on it, and build test networks there from CoreBit: template labs, any nodes of your choice, or a copy of a map or of selected devices.
- Copies take each device's current configuration and move all addresses into a separate lab range, so nothing clashes with your network. A preview per device shows exactly what will be built first.
- Copies MikroTik, Arista EOS, Cisco IOS and VyOS/EdgeOS devices. Servers can be emulated as virtual PCs, and switches that can't be copied (for example Brocade VDX) as transparent switches.
- Each lab becomes a CoreBit map with its devices monitored by the agent (in maintenance, so they never alert). Choose your own lab login password, or let CoreBit generate one.
- The lab is isolated: management only through the agent, no default route, no internet.

**New — Other**
- Links between MikroTik devices are drawn automatically from LLDP neighbours.
- Router sets (Connectivity) work for routers monitored by a remote agent, and read BGP on RouterOS 6.
- The agent installer can install a second agent on the same server, and uses its own Node.js where needed (for example on EVE-NG servers).
- A remote agent keeps the name and site you gave it.

**Fixed**
- Fixed the web interface and API freezing on large installations while devices are pinged.
- Fixed zombie ping processes piling up in Docker installations.
- Fixed ping-only devices being marked offline when a ping could not be carried out.
- Fixed RouterOS 7.18 and newer hanging on some API requests.
- Fixed LLDP neighbour links being missed when both ends used the same port name.
- Fixed broadcast addresses and IPv6 loopback showing as device IP addresses from SNMP.
- Fixed config backups sending many notifications per backup cycle.
- Fixed MikroTik devices without credentials getting empty login attempts from config backups.
- Fixed long configuration lines widening the config backups window.
- Fixed long BGP names overflowing the router boxes on the Connectivity page.


# 1.0.0 b1005
This stable rolls up everything since the last stable (b974): device configuration backups with version history (MikroTik, Cisco, Aruba/ProCurve, Juniper, Brocade/Ruckus, FortiGate and more), router sets that watch redundant MikroTik routers from the inside, accepted iLO health findings, and a security fix for the AI assistant's device commands. Update as usual — bare-metal from the web interface, Docker with docker compose pull && docker compose up -d. Remote probe agents should be updated too.

**New — Device configuration backups**
- CoreBit backs up device configurations on a schedule and keeps a version history. A new version is stored only when the configuration really changes, so the history is a list of real changes.
- See what changed between any two versions, view the full configuration and download it, in the device's new "Config" tab (admins and superusers only).
- MikroTik devices are backed up over Winbox with their existing credentials. Passwords and keys are left out by default; a device can opt in to include them.
- Other switches, routers and firewalls are backed up over SSH or Telnet with a new "SSH / Telnet" credential profile: Cisco IOS / NX-OS, Aruba AOS-CX, HPE ProCurve / Aruba AOS-Switch, Juniper, Brocade / Ruckus ICX and Brocade VDX, FortiGate, EdgeOS / VyOS — or your own read-only commands. The platform is detected automatically and can be set per device. The profile has a "Test backup" button.
- A MikroTik or SNMP credential profile can name the SSH / Telnet profile used for all its devices.
- SSH host keys are remembered on the first backup; a changed key is refused until you reset it.
- Very large configurations (for example a 12-switch VDX fabric) keep downloading as long as data flows.
- Devices monitored by a remote probe agent are backed up from the agent.
- Reports through the usual notification channels: only on failures, on failures and changes, or a status report after every run — to channels, device groups and the on-duty operators.
- Turn it on in Settings → Device Config Backups (schedule, retention, notifications, and an overview of every device's last backup).

**New — Router sets (Connectivity, Enterprise preview)**
- Monitor redundant MikroTik routers from the inside: uplink ping and traceroute per target, BGP sessions and advertisements, OSPF neighbours, default routes and VRRP — over the API or Winbox.
- Network paths per target with the networks the traffic passes, route-change tracking and a route history, and notes when paths share a single provider.
- "Show internal hops" shows every internal hop, so you can see which internal path the traffic takes.
- Devices known to CoreBit on a path are shown by name and open the device with one click — in the path view and on each uplink in the overview.
- Router-set problems turn the router amber on maps and raise incidents; CoreBot can read router sets.

**New — Hardware health**
- Accept known BMC health findings (for example a drive with a known fault): Health counts as OK until the finding changes or a new one appears.
- iLO health detail as a per-component list in the device panel; the Smart Storage Battery is reported.

**New — Other**
- Search in every long dropdown.
- Settings uses more of the screen on large displays.
- Agent and service-probe concurrency can be set in Settings.
- Map animations pause while panning/zooming, and can be turned off per browser.
- Companion app: find a device on site by serial, MAC, asset tag or interface IP, with rack and cabling views.

**Security**
- Fixed AI assistant / MCP device commands showing secrets stored in RouterOS variables, scripts and URLs.
- Fixed public maps showing data from devices that aren't on the map.

**Fixed**
- Fixed devices with a wrong password showing as "unreachable" — they now say the login was rejected, and the debug probe shows the real error.
- Fixed BGP sessions, default routes and VRRP being read wrong for routers connected over Winbox.
- Fixed command metrics not reading flag values (established, active, running) over Winbox.
- Fixed false router-set alerts when a router was briefly busy with another check; router-set incidents now include the affected router.
- Fixed SNMPv3 devices logging failed SNMP logins from the VLAN scan (GitHub #180).
- Fixed ping processes being left behind when the ping worker stopped (GitHub #181).
- Fixed remote agents with many devices falling behind (GitHub #178).
- Fixed automatic links staying after re-cabling.
- Fixed SNMP devices briefly losing their port list, which made links blink.
- Fixed the link panel sometimes losing its target port.
- Fixed the device details tabs running off the edge of the window.


# 1.0.0 b974
**Important security update — please install as soon as possible.** CoreBit now runs on Node.js 24 (version 24.22.2 or newer), which fixes several security vulnerabilities in Node.js itself, the engine CoreBit runs on. Older Node.js versions are affected, so every installation should update. The update installs the new Node.js automatically.

This stable also rolls up everything since the last stable (b967): automatic links that follow each cable, one incident per machine, MAC addresses for devices that can't report their own, and fixes for CoreBot notifications and MikroTik command metrics.

**Important — Node.js 24**
- Bare-metal servers and probe agents: the update installs Node.js 24 by itself and then reinstalls CoreBit's dependencies once, so this update takes a few minutes longer than usual.
- Docker: the new image is built on Node.js 24. Update as usual (docker compose pull && docker compose up -d).
- The update no longer stops to ask questions while installing system packages (on Ubuntu it could hang on a hidden "restart services" or "kernel upgrade" screen).

**New — Automatic links per cable**
- A server with two network cards on two ports of the same switch now gets two links instead of one link jumping between them. Links are only joined when they come from the same network card (VLANs, bonds, virtual machines behind one port).
- Each link follows its own network card. If two cards swap switch ports (for example after hardware work), both links move and a warning on the devices says the ports were swapped.
- Links no longer move while a device is offline, and a quiet network card keeps its link.
- Two or more links between the same devices are drawn side by side.
- After updating, use "Rediscover links" once on maps with automatic links to add the second links right away.

**New — One machine, one incident**
- CoreBot treats one physical machine as one incident: a server and its iLO, or a host added to CoreBit twice under another name or address. Powering off a server now gives one incident instead of one per device.
- Muting a device mutes the whole machine (its iLO and its other devices); unmuting unmutes them again.
- The device panel shows "Same machine as" with the other devices that are the same machine — useful to spot a device that was added twice by mistake.

**New — MAC address for any device**
- Devices that can't report their own MAC address (ping only, cameras, controllers…) have a "MAC address" field with a "Look up" button. Left empty, CoreBit finds the MAC address in ARP by itself — in its own ARP table and in the monitored routers in the device's subnet.
- The MAC address is matched against the switches' MAC tables and used for automatic links. When the device later reports it itself (for example after changing it to SNMP), CoreBit switches over automatically.
- A server's drives (iLO / iDRAC / XCC) are shown in their own "Drives" list instead of in the interface list.

**Fixed**
- Fixed CoreBot sometimes not sending "resolved" for an incident it had paged about. Everyone who got the "down" message now also gets the "resolved" message.
- Fixed CoreBot incidents staying open after the devices recovered when a switch port's "up" was not reported.
- Fixed MikroTik command metrics over Winbox missing fields that RouterOS only shows in "print detail" (for example the MED of BGP advertisements).
- Fixed MikroTik command metrics over Winbox merging all entries into one on menus without an ID (for example BGP advertisements), which also made a count show 1.
- Fixed the MAC address found by the network scanner not being saved on the device.


# 1.0.0 b967
This stable rolls up everything since the last stable (b947): automatic links that follow the cabling, a virtual machine flag on devices, an MCP server for AI clients, clearer information about what is failing on a device, and many fixes for large MikroTik networks.


**New — Automatic links follow the cabling**
- On maps with Auto-Create Connections, links found in the switches' MAC tables now stay up to date: when a cable moves to other ports or another device, the link moves with it and the change is logged on the devices. New links are created as they appear, and links not seen for 24 hours are removed.
- "Rediscover links" on the map refreshes all switches right away and applies what they show. Link changes are also checked shortly after a port comes up or a device comes back online.
- Map settings have defaults for new automatic links: traffic monitoring and thresholds, bandwidth notifications, bandwidth label, traffic flow animation and link-state logging. Pin a link to keep it fixed.
- Virtual machines are not linked unless switched on in the map settings, links to stacked devices attach to their stack, and a safety limit holds any background update that would change many links at once.

**New — Virtual machine flag on devices**
- Devices are recognised as virtual machines automatically (from Proxmox, VMware, node_exporter, MikroTik CHR or the network card) and can be set by hand. A VM badge shows in the device lists, and the device inventory can filter physical and virtual devices.

**New — MCP server for AI clients (Enterprise preview)**
- AI clients such as Claude Desktop and Claude Code can use CoreBit's tools with an API key — devices, alarms, incidents, metrics and read-only live checks. What a client may do follows the API key's level. Off by default (Settings → MCP Server).
- For Claude Desktop, download the CoreBit extension from the MCP Server settings, double-click it and enter your API key.

**New — See what is failing on a device**
- A "Data collection problems" box on the device shows what is failing — for example SNMP not answering, paused command metrics or traffic monitoring not updating — and what to check.
- Custom metric values that have not been updated for a while are greyed out and show how old they are. Metrics a device does not have (for example a PSU sensor on a model without one) show as "Not available on this device", so one profile can cover several models.

**Improved**
- Connections: Companion or browser links can be chosen per user, connections of the same type are grouped, web connections open in the Companion, and web tunnels through CoreBit work in Companion web tabs. CoreBit's own login cookies are no longer passed through web tunnels.
- Event log: a timeline, search and filters, clickable device names, and notifications hidden by default.
- Ping fallback verification now also feeds each device's ping chart.
- AI assistant and CoreBot: metric history over time, scheduled tasks respect their own time frame, an unrelated alarm no longer keeps a device's other incidents open, and an overnight outage becomes one incident per network segment.
- VMware ESXi hosts now list their physical network cards.

**Fixed**
- Fixed Test Connection for Prometheus data sources always failing (issue #176), and data sources with a username and password not sending them.
- Fixed false "down" alarms on MikroTik devices when RouterOS command metrics run over Winbox, and the Winbox terminal going silent after a while.
- Fixed the server running out of memory on large networks while device details were open.
- Fixed custom SNMP metrics disappearing when a command metric was added to the same profile.
- Fixed Debug Probe taking minutes on devices that do not answer SNMP.
- Fixed "Last seen" not updating while the device panel stayed open.
- A ping that could not run to a result no longer marks a device offline.

# 1.0.0 b947
This stable rolls up everything since the last stable (b932): the new Scheduled tasks, AI live checks on devices behind remote agents, a GET-only SNMP mode, a smarter network scanner, a reworked chart editor, and steadier polling on large networks.

**New — Scheduled tasks**
- Settings → Notifications → Scheduled Tasks (admins and superusers): run a task every few minutes, daily, weekly or monthly, in your time zone, and send the result to chosen users, to whoever is on duty, or both. The task name is shown in every message.
- Template tasks (all editions) send a message with live values: device lists by status, device group or map, open incidents, any device value, and date/time in any format. A Preview button shows the exact message before you save.
- AI tasks (Enterprise preview) let the AI assistant carry out a task written in your own words — for example "check the firewall rules on the core routers" — and write a report with each finding, its severity and a suggested fix.
- Each AI run is compared with the previous one: findings are marked new, still open or resolved. Choose to send only when something is wrong, so a clean run stays quiet.
- AI tasks can open an incident for serious findings and keep it updated on later runs (Enterprise), and they remember notes between runs (for example "this router is known to use a different firewall policy"). You can review, correct or delete those notes.
- Every run is kept in the task's history. Reports open in the CoreBit app straight from the push message, and the push itself is a short summary (needs the app update).

**New — AI and remote agents**
- The AI assistant and CoreBot can run the live debug probe, read-only MikroTik commands and network scans on devices behind a remote agent, from that agent's site. Ask to scan "from" an agent.
- Run Command now works for MikroTik devices monitored by a remote agent. Remote agents must be updated to this version to use these.
- The AI recognises CoreBit's own server and remote agents in device logs, so CoreBit's own polling (for example failed logins from a wrong stored password) is reported as a credential problem instead of an attack. It can also look up any IP address in CoreBit — devices, virtual machines and IPAM.

**New — SNMP and discovery**
- SNMP Access Mode "GET only" on SNMP credential profiles and device credentials, for devices that only answer plain SNMP GET requests (for example Snom IP phones). Add the values you want as custom metrics.
- The network scanner recognises devices that are already in CoreBit by any of their IP or MAC addresses and shows which device they are, and marks the same device found twice in one scan.

**New — Charts and widgets**
- Every chart dataset uses the same editor and can be collapsed to a one-line summary, so long lists stay tidy. The disk volume picker is available on every dataset.
- Bandwidth datasets can show In only or Out only.
- New settings for legend and axis value font size; the legend names each dataset by its device and interface; the hover box shows names and values in separate columns.
- The interface picker on charts, gauges and single-stat widgets has a device selector and search.

**Improved**
- Device polling is spread over the polling interval instead of starting every device at once (Settings → "Spread Probes Over"), and the detailed probe (interfaces, MAC tables, VLANs) is spread over its full run interval — steadier traffic monitoring and a more responsive web interface on large networks.
- Traffic monitoring does fewer database writes and reads each Prometheus server once per cycle instead of once per interface.
- Faster map with a large device list in the sidebar.
- New connections: a device with only one port or a default port has it preselected.
- Incidents opened by a scheduled task show their findings clearly formatted and link the devices they name.

**Fixed**
- Fixed devices and racks jumping back to their old position when dropped on the map, racks taking seconds to land, and a device jumping away from the mouse after zooming or panning.
- Fixed devices from another map staying on screen after switching maps; switching maps now also closes the open properties panel.
- Fixed public map links not loading.
- Fixed connection port names not showing for MikroTik routers polled over Winbox, and links breaking when a router switched between Winbox and the API.
- Fixed the Ping chart in Metrics History never showing data.
- Fixed value transforms (÷10, ÷100, custom formulas and MIB display hints) being ignored for custom SNMP metrics on SNMP devices, and "Hide from Custom Metrics display" not being saved in credential profiles.
- Fixed assigning a probe to a remote agent always failing.
- Fixed SNMP devices that don't support bulk requests (for example some printers) showing no interfaces, and traffic not being measured on SNMP v1 devices.
- Fixed devices with special characters in interface names (for example Windows Server 2012 R2 via windows_exporter) failing to save.
- Fixed the first chart dataset ignoring "Mirror", "Show Legend" having no effect on charts with several datasets, and chart style changes taking up to 30 seconds to show.


# 1.0.0 b932
This stable rolls up everything since the last stable (b926): a fix for MikroTik devices stuck in an online/offline loop over Winbox, sturdier custom SNMP metrics, virtual machine addresses in IPAM with migration detection, and new network tools for the AI assistant.

**New — Virtual machine addresses in IPAM**
- IP addresses used by Proxmox and VMware virtual machines are now shown in IPAM with the virtual machine's name and the host it runs on (click to jump to the host), so addresses in use by VMs no longer look free. IPAM search also finds virtual machines by name.
- Virtual machines that are also monitored as devices keep their addresses on the device, and manually created IPAM entries are never changed.
- CoreBit now notices when a virtual machine moves to another host and logs it — between separately monitored hosts, and between ESXi hosts under a vCenter.

**New — Better VMware details**
- VMware virtual machines now list each network adapter with its port group, MAC address, connection state and IP addresses.
- Virtual machines on standalone ESXi hosts now show their IP addresses (previously only virtual machines under a vCenter did).

**New — AI assistant network tools**
- Admins and superusers can ask the AI assistant (and CoreBot) to scan a subnet for active addresses and point out devices CoreBit doesn't monitor yet, and to identify what an unknown device is. Scans are limited to private networks, up to a /22 at a time, and are recorded in the log.
- The assistant can list every device in a subnet (for example 172.16.10.0/24), including devices whose other interfaces have an address there, and search virtual machines across all Proxmox and VMware hosts by address, name, status, host or operating system.

**New — Metrics and credential profiles**
- RouterOS command metrics can map values to statuses (for example OK = 1, Warning = 0), the same as SNMP metrics.
- Copy buttons for SNMP and RouterOS custom metrics and for whole credential profiles, including all their custom checks.
- Credential profiles are grouped by type, collapsed by default and searchable.
- RouterOS command and PromQL metrics can be used as variables in At a Glance, text labels and notifications.

**Improved**
- Custom SNMP metrics that a device doesn't have (for example a PSU sensor on a model without one) are now skipped instead of failing, so one profile works across many different models. Debug Probe shows them as "not available on this device".
- Devices that don't answer SNMP have their custom SNMP metrics paused for a while instead of slowing every poll, with one clear log message instead of a flood.
- Winbox polling handles slow routers better, and a warning is logged when a device keeps having its connection reset.
- Interface link speed can be picked from the Link Types list (with Auto and Custom) for interfaces that don't report one, such as virtual NICs.
- Interfaces a device no longer reports are shown under a new Stale filter and can be removed.
- Clicking the traffic icon next to a monitored interface opens the full bandwidth chart with zoom.
- Stored passwords, SNMP communities and API tokens are no longer sent to the browser or API clients (shown as ********), and downloading backups now requires an administrator.

**Fixed**
- Fixed MikroTik devices polled over Winbox sometimes getting stuck in an online/offline loop until CoreBit was restarted.
- Fixed a failed Winbox poll sometimes wiping a device's interface list, or marking the device online with an unknown name.
- Fixed a single missing SNMP metric making all SNMP v1 metrics fail, and occasional metric failures caused by a single lost network packet.
- Fixed interfaces without a reported link speed raising false bandwidth alarms.
- Fixed the * (any other value) setting in status mappings not working.
- Fixed status metrics sometimes showing the raw value instead of OK, Warning or Error.


# 1.0.0 b926
This stable rolls up everything since the last stable (b915): running commands on MikroTik devices (by hand, as metrics, and from the AI assistant), smoother and faster operation on large networks, and more accurate bandwidth graphs.

**New — Run commands on MikroTik devices**
- A new Run Command window (the terminal icon next to Debug Probe on a MikroTik device) lets admins run RouterOS commands and scripts directly from CoreBit and see the output — no need to open Winbox or SSH. Every run asks for confirmation and is recorded in the device's event log.
- Save commands you use often as actions in a shared command library (Settings → Credential Profiles → MikroTik). Define each command once and it's available on every MikroTik device, whatever credentials that device uses. Each saved action can require no confirmation, a click, or typing the device name first.
- Commands that never finish on their own (traceroute, torch, monitor-traffic, bandwidth-test and similar) are blocked with a clear explanation instead of hanging; ping works when you give it a count (for example count=3). Long outputs such as a full interface list now come back complete.

**New — Command-based metrics for MikroTik**
- Collect a value straight from a RouterOS command as a custom metric — count matching entries (for example, active DHCP leases or established BGP peers) or read a single field — and alarm on it with the same Warning/Critical thresholds as any other metric.
- Command metrics show up in the device's Custom Metrics with their proper names and values, can be charted over time (optional per metric), and can be used as inputs to calculated metrics together with SNMP values.
- A "Run once" button lets you test a command metric before saving it — against the device you're editing, or against a reference device when setting it up on a credential profile — and pick the exact field from the result.

**New — AI assistant can read MikroTik devices live (Enterprise preview)**
- When enabled (Settings → AI Assistant → "AI device command access", admin only, off by default), the AI assistant and CoreBot can run read-only MikroTik commands to answer questions SNMP can't — for example BGP state, whether a route exists, or DHCP leases. The AI can only read, never change anything, and passwords and keys are hidden from it.

**Improved — Performance on large networks**
- Selecting a device and opening its side panel is much faster on large networks (a calculation that grew with the square of the total number of devices now takes a fraction of a millisecond).
- Pings now run in the background instead of on CoreBit's main process, and the "ping fallback" checks are sent in small batches, so busy networks with thousands of devices put far less load on the server and the web UI stays responsive. If a fallback ping's result can't be determined for a technical reason, the device's status is kept as it was instead of being marked offline by mistake.

**Fixed**
- Fixed occasional false spikes in SNMP bandwidth graphs on busy interfaces (readings could briefly jump well above the real traffic).
- Fixed the Docker healthcheck checking the wrong port, which could report CoreBit as healthy when it wasn't (for example when running with host networking on a port other than 3000).
- Fixed command metrics showing an internal ID instead of their name, whole numbers showing as "1.00", and command metrics missing from the history chart's metric list.


# 1.0.0 b915
This stable rolls up everything since the last stable (b877): built-in HTTPS, the companion mobile app with push notifications, multi-dataset charts with their own alerting, and a large round of performance and stability work for big installs.

**New — Built-in HTTPS / certificates**
- CoreBit can now serve HTTPS itself, no reverse proxy required (Settings → Security → HTTPS / Certificates, admin only). Three ways to get a certificate:
  - Built-in private CA — works completely offline. Install the CA once on your machines (download the .crt/.der, or an iOS/macOS profile) and every browser trusts CoreBit.
  - Let's Encrypt via DNS — a real public certificate with no inbound ports opened, automated for TelecomX, Cloudflare, PowerDNS and acme-dns.
  - Bring your own — paste an existing certificate and private key.
- It runs on the same port as the web UI, so existing links and live updates keep working. Switching HTTPS on or off needs a restart; certificate renewals happen automatically in the background.

**New — Companion mobile app (pairing, security & push)**
- CoreBit now supports a companion monitoring app for iOS and Android. Pair a phone from Settings → Security → Mobile Apps: generate a QR code (optionally linked to a specific user, read-only, or auto-approved) and scan it in the app. Each device gets its own scoped token — never your web login — and can be approved, edited or revoked at any time.
- Push notifications follow the user: once a phone is paired and linked to a user, that user's alarms, incidents and CoreBot pages are delivered as push notifications on their phone, using all your existing routing (on-duty, device groups, incident followers) and mute rules.
- Alerts carry a severity level (colour + priority), so critical pages stand out from informational ones. There's a "Send test push" button per device to confirm delivery.
- Optional site name on every push, so a phone paired with several servers can tell them apart at a glance.
- Optional dedicated app connection port (Settings → Security → Mobile Apps): open just that port in your firewall for on-call phones and keep the full web UI on your internal/VPN-only port.

**New — Charts with multiple datasets**
- A Chart element on a map can now overlay several data sources on one graph. Add datasets (device vitals, connection or interface bandwidth, ping, custom metrics, probes, Prometheus queries), each with its own colour, line width, fill, legend name and a left or right axis — so you can compare mixed units (e.g. CPU % on the left, Mbps on the right) on one chart.
- Two-line sources (bandwidth In/Out, ping RTT/Loss) get their own second colour, and an optional "mirror" mode that draws the second line below zero (upload above, download below) for a clean up/down view.
- Axis values are formatted properly (K/M/G, %, ms) and the dataset pickers are searchable.

**New — Alerting on chart widgets**
- Chart widgets can now raise their own alarm on the first dataset's latest value — set a Warning and/or Critical level, a direction (high = bad or low = bad), and pick notification channels. This is the only way to alarm on a raw Prometheus query on a chart, and it doubles as a per-widget threshold independent of any credential-profile threshold. It reuses the same grace/anti-flap and on-duty routing as gauge and single-stat widgets, and shows a badge on the chart when firing.
- Turn on "Show threshold lines" to draw dimmed dashed lines on the graph itself at the Warning and Critical levels, so you can see how close the values are to alarming.

**New — Run a service check from a remote agent**
- A service probe-monitor (TCP, SSL/TLS certificate, DNS, DNSSEC, HTTP, UDP) can now be pointed at a specific remote agent, independent of where its device is monitored — so you can test a service's reachability from another site. Choose the agent in the probe editor.

**New — See where a value stands**
- Metric bars and history graphs now show the configured alarm thresholds as reference lines/marks (Warning amber, Critical red), so a value's headroom is visible without opening settings. Covers device vitals, per-volume disks, custom metrics, and the incident dashboards.
- The top-bar status dropdown gained an "Attention" column (informational, below-warning metrics) and now lays the status categories out side by side so large networks are easier to scan.

**Improved — Performance & stability for large installs**
- Big reduction in database load on large networks: interface data is only written when it actually changes, hardware-library lookups no longer read image data on every probe, and history tables are pruned and (on TimescaleDB) automatically compressed and given retention policies. Typical result on large installs is far less disk churn and reclaimed storage.
- Fixed a rare UI freeze on very large MikroTik installs caused by a stalled connection spinning the server. Added a database index that was missing on the most frequent status-change write, and made per-device notification lookups and backup writes far cheaper so they no longer stall the server on big networks.
- Remote-agent devices now poll on their configured interval (they could previously report at half the rate), and a per-agent performance panel (Settings → Monitoring → Remote Agents) shows each agent's uptime, backlog and actual measured probe cadence.

**Fixed**
- Bandwidth history graphs now show a gap where a poll was missed instead of drawing a straight line across the hole (which looked like invented data). A genuine idle reading of zero still shows as a solid line at zero.
- History graphs covering more than 7 days no longer error out on servers using TimescaleDB compression.
- Active Metric Alarms now explains why a value that has dropped below its threshold is still flagged ("recovering — holding until it settles"), instead of looking like a contradiction.
- CoreBot now automatically closes stale incidents that were left open after a metric was re-mapped to the informational "Attention" level, and does so quietly without a burst of resolve notifications.
- MultiStat tile alarms now name the specific tile/series that alarmed instead of just the widget title, and a stranded red alarm badge no longer lingers on a tile that has already recovered to green.
- The PromQL series editor now shows its metrics and re-checks your saved selection as soon as you open it, and keeps your selection stable across container redeploys.
- The AI assistant can now answer bandwidth questions about a placeholder/upstream/carrier link (it reads the live traffic on the link instead of giving up).
- The built-in HTTPS redirect now keeps the real port when CoreBit runs on a non-standard port, so you land on the right URL.


# 1.0.0 b877
This stable release rolls up everything from the b872–b877 betas since the last stable (b871).

**New**
- Remote probe agents now run as a Docker container too (headless — no database, no UI). Deploy one at a branch office, a customer LAN or anything behind NAT, point it at your CoreBit server, and it enrols itself. See the Docker installation guide on the wiki.
- The AI assistant and CoreBot can now investigate a device monitored by a remote agent — ad-hoc SNMP queries, Prometheus/exporter queries, reading a MikroTik's logs, and the live network tools (ping, TCP port check, DNS lookup, traceroute) all run from the agent's own site. A device on a remote or behind-NAT network is diagnosed from the right place instead of from the central server; if the agent is offline the tool says so.
- Remote agents now also collect a device's MAC address table, LLDP/CDP neighbours and VLAN inventory — so a switch on a remote network populates its MAC table, neighbours and VLANs exactly like a locally-monitored one.
- Placeholder map elements can now use a custom icon and the Compact / Minimal canvas display sizes, like any other device. You can also create custom placeholder types (Settings → Icons & Types) that carry their own icon and name.
- The interface discovery filter now accepts a simple comma-separated list (e.g. "pppoe, vlan, ether1") as an alternative to a regex, and has its own clearly-labelled section on credential profiles.

**Fixed**
- Fixed Windows (windows_exporter) servers reporting a wildly wrong uptime (e.g. 20000+ days) — uptime is now calculated correctly.
- Fixed custom device types not applying their icon and label when a device was added or edited from the map — the chosen type is now saved.
- Fixed a monitored connection losing its clickable status ring when its interface had been renamed from the default name (common on MikroTik).
- Fixed the geo map in dark mode showing "Map data not yet available" tiles when zoomed in.
- Fixed a doubled "@" shown in User Management for usernames that are email addresses.
- Fixed the network scanner reopening with stale settings.


# 1.0.0 b871
**New — Remote probe agents (distributed monitoring)**
Monitor devices on other networks — a branch office, a customer site, anything behind NAT — by running a lightweight CoreBit agent at the remote location. The agent connects outbound to your server (no inbound firewall rule needed) and does the polling from there, while your main server keeps all the configuration, history, alarms, dashboards and AI in one place.

- One-line install: install CoreBit in agent mode and point it at your server. The agent shows up under Settings → Monitoring → Remote Agents as "unverified" and only starts working after you Accept it — each agent has its own key, so there's no password to paste.
- Assign any device to an agent with the "Monitored by" picker on Add/Edit Device. Its status, alarms, notifications and history graphs then behave exactly like a locally-monitored device.
- Everything a local poll does now works from an agent: device status, CPU / memory / disk / custom-metric history, interfaces and IP addresses (IPAM), ping-latency targets, service checks (TCP, SSL/TLS certificate, DNS, DNSSEC, HTTP, UDP), interface bandwidth/traffic, and VMware vSphere & UniFi controller monitoring.
- Discover and troubleshoot from the remote site: run the Network Scanner from an agent to find and add devices on a network only the agent can reach; browse and pick SNMP or Prometheus/exporter metrics from an agent; and run the full Debug Probe from the agent.
- Survives outages: the agent keeps measuring during an uplink drop and buffers results locally, then backfills them when the link returns — no gap in history and no false "offline" for the whole site.
- The agents are monitored too: get alerted when an agent goes offline (routed like any other alarm — notification channels, device groups and on-duty operators), and see a per-agent performance panel showing uptime and each probe's configured interval next to its actual measured timing.
- Licensed as an add-on: buy an agent count for your server to run that many remote agents.

**Fixed**
- The Network Scanner reopened still filled with the previous scan's IP range, credential selections and results — it now starts fresh each time you open it.


# 1.0.0 b843
- UniFi Network controller support. Add your UniFi controller (CloudKey, UDM or self-hosted) and CoreBit automatically finds its access points, switches and gateways, shows their live status, CPU/memory/temperature, PoE, connected clients and per-radio details, and draws the links between them for you.
- Device icon library. Pick from a large built-in icon set, search 1500+ more icons, or upload your own (PNG, SVG or WebP). SVG icons can be given their own light- and dark-theme colours.
- Device type editor. Rename device types, change their icons, and add your own types (for example an "OPNsense Firewall") that work just like a built-in type.
- Per-device icons. Give any single device its own icon, with one click to reset back to the type's default.
- Box element background images. Place a floor plan, rack photo or logo behind your devices on a map, then position devices on top of it.
- Per-device display size. Show each device on a map as Full, Compact or Minimal. Compact and Minimal nodes expand automatically when you hover them, keeping large maps tidy.
- Home Assistant add-on. Run CoreBit as a Home Assistant add-on; CoreBit now recognises when it is running on Home Assistant OS and shows the matching update instructions.
- DNSSEC probe. Monitor DNSSEC validation and warn before signatures expire.
- Scanner can set the device type from the credential profile. Separate profiles (for example MikroTik routers vs. switches) can now create devices as the right type automatically.

**Improved**
- UniFi devices are kept up to date through the controller as the single source of truth, with an optional direct SNMP read for extra metrics.
- More UniFi detail and history: client and guest counts, experience/satisfaction, PoE watts, radio utilisation, and controller disk health.
- Disk gauges and per-volume disk figures on the canvas.

**Fixed**
- Fixed monitored UniFi links showing 0 or flapping to "stale".
- Fixed connection bandwidth briefly dropping to zero between updates.
- Improved stability of dynamic VM/host connections and metric alarms.

# 1.0.0 b825
- New "Attention" level for metrics and vitals — a step below Warning for non-critical, informational conditions (e.g. "reboot required", "certificate/licence expired"). Attention never alarms: it doesn't notify on-duty, doesn't open an incident, and doesn't colour the device red/amber. It just writes a log entry and shows a blue (!) on the device (map + Metrics tab). Set it on any custom metric or built-in vital via an "Attention" threshold (numeric) or "Attention values" (status), on the credential profile or the individual device.
- CoreBot incident fix: a resolved incident is no longer re-opened by an unrelated alarm on a device that was only in its blast radius. A resolved incident now re-opens only when the SAME device alarms again with the SAME kind of problem — so, for example, a VM host's harmless "stale → online" status flap no longer resurrects a resolved "reboot required" incident about its guests, and no longer pages on-duty for something already handled.
- CoreBot can now pull logs from Mikrotik devices to help diagnose outages.
- Per-volume disk monitoring — servers now track each filesystem individually instead of one overall figure. Set one disk threshold on the credential profile and it applies to every volume (/, /var, C:, D:, …)
- Probe editor: new "Test now" button — run a probe once with the current settings and see the live result immediately (nothing is saved), including the raw answer (DNS records, HTTP body, TLS certificate, banner) so you can copy the right text into "Expected substring". Added inline guidance to the DNS probe too — how to query a specific DNS server and health-check a resolver.
- Click a device's icon on the map to open its full details window directly.
- Works for node_exporter / windows_exporter servers and SNMP servers.
- The top toolbar now adapts to smaller / laptop screens: tools that don't fit fold into a "⋯" menu, and the page no longer scrolls sideways when space is tight.
- CoreBot's "I'm on it" page now names the metric it already knows, e.g. "Memory metric alarm on db3".
- Alarm grace window — stop short spikes from paging you. On a credential profile, under "Alarm timing", set a "Notify grace (seconds)": a threshold must stay crossed continuously for that long before a Metric Alarm fires. This covers every alarmable metric on the profile — CPU/Memory/Disk vitals, iLO/Redfish vitals, custom SNMP/Prometheus/PromQL metrics and calculated metrics — so a device that briefly spikes CPU, RAM or power while running a scheduled job no longer alarms. 0 (default) keeps the current behaviour. Recoveries are never delayed by the grace. It's a profile default and can be overridden per device.
- "Log spikes during grace" toggle (default on): even when a spike clears before it would alarm, CoreBit records it once in the event log so it's still visible. Turn it off for devices that flap frequently to avoid filling the log.
- Connection-monitored links now get the same resolution back-off as per-interface monitors (added last build): a link whose port can't resolve its SNMP index no longer re-runs the slow lookup every cycle and drags the traffic cycle.
- Much faster traffic polling on switches with many monitored interfaces. Instead of asking the switch for each monitored port's counters one at a time (a separate SNMP request per interface), CoreBit now reads the whole interface counter table for the device in a single bulk request and picks out the ports it needs. On a core switch with lots of monitored links this cuts the per-device work from dozens of round-trips to a handful, which shortens the traffic cycle and therefore gives finer bandwidth-chart resolution (closer to the 10-second sample rate). Applies to SNMP-polled devices.
- Incidents now show the real reason a device is alarming. In an incident's "Affected devices" list, each device shows the specific active alarm — e.g. "ubuntu reboot required" — pulled live from the device, instead of just the category ("metric/vital"). It falls back to the incident's active alarms and then the live status if no specific alarm is available.
- The "primary" tag on an affected device is now labelled "first alarm" (and the Details row reads "First alarm device"), because it marks the device that raised the first alarm — the origin of the incident.
- The Incidents list now shows live status dots for each incident's affected devices, sorted worst-first. A green check means every affected device is healthy again.
- Zoom in on history charts, Grafana-style. On any metric history chart (CPU / Memory / Disk / Ping, custom and Prometheus metrics, and connection/interface bandwidth), drag a rectangle across the area you want to inspect and the chart zooms into just that time range. Drag again inside the zoomed view to drill in further, several levels deep. A small control shows the zoom level and how many of the total points are visible, with "Back" (up one level) and "Reset" (back to the full range). Handy when you pick a wide range (e.g. 8 hours at 5-minute points) and want to look closely at a spike. Zoom resets automatically when you change the time range or metric.
- Redfish BMC devices that are Dell iDRAC, Lenovo XCC or other generic Redfish now show WHICH component is degraded when the server goes Warning/Critical — e.g. "Solid State Disk 0:0: Critical" — derived from the drives, controllers, fans, power supplies, temperatures, memory and CPUs CoreBit already reads. Previously the specific reason was only surfaced for HPE iLO.
- Redfish BMC devices (iDRAC / iLO / XCC) now show a "Health Detail" that names the specific degraded components — e.g. a failed physical disk ("Solid State Disk 0:0: Critical") — in the device side panel and the Health Summary card, so you can see the reason without logging into the BMC. Previously this was only shown for HPE iLO.
- Discovered devices in the Network Scanner now show their MAC address and hardware vendor when available, read from the local network right after the scan. When you add a device, its MAC is saved and kept even for Ping-Only devices or hosts that never expose it over SNMP.
- Incident details show each affected device as a clear list entry with its live status and what is actually wrong (the still-active alarm, or the live reason such as "Warning — metric/vital") — no need to open each device. Device names are clickable.
- The Network Scanner is much simpler. You no longer pick a separate "Scan Mode" — just tick the credential profiles to try and CoreBit chooses the right method automatically (SNMP profile → SNMP, MikroTik → RouterOS API, Redfish BMC → Redfish, and so on). The credential list is grouped by type with search and select-all, and a short explanation describes what a credential profile is and what the scan does with it.
- The scanner's "Also discover unknown devices" option keeps hosts that only answer ping in a separate, collapsed list that is unticked by default — so a scan no longer silently adds every live IP.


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

