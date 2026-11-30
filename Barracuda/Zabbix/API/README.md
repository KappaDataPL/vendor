# Barracuda CGF API Monitoring in Zabbix

`Template Barracuda NG Firewall API.json` is a Zabbix 7.4 template export. It collects data from the Barracuda CloudGen Firewall (CGF) REST API using HTTP agent items, then processes JSON responses through dependent items and discovery rules. No Zabbix agent is required on the firewall.

## Monitoring Scope

The template includes the static items listed below, eight discovery rules, and six graphs. It monitors:

- **Availability and system state:** API response, server, process, disk, system, network, and license states; uptime, hostname, model, release, timezone, and user count.
- **Resources:** CPU core count and load, memory usage and free memory, and root and discovered filesystem capacity and usage.
- **CGF services and HA:** state of every box service (discovered), server services such as NGFW, VPN, AV and URL on the active node, RESTD memory, HA state, role, node activity and whether this node is the active one.
- **Networking:** interface traffic, packets, errors, link state, speed, duplex, and negotiation. Interfaces are discovered dynamically.
- **Firewall:** traffic and packet rates for forward, local, loopback, and QoS bands 0-7.
- **VPN:** site-to-site tunnel inventory, state and properties, tunnel health samples, logical tunnel-family thread counts and aggregate state, and 24-hour accounting statistics.
- **Management sessions:** active management session count.
- **Licensing and subscriptions:** discovered license and security subscription state, status, and expiry warnings, plus per-box aggregates (earliest expiry, entries not OK) with tiered severities.
- **REST API tokens:** creation date, TTL, validity and days until expiry of the box's REST API tokens.

## Supported Items

The following is the full list of items defined directly in the template. Items named `Raw` fetch API responses; the others process those responses or calculate derived values.

### Device State and Information

| Item | Klucz |
| --- | --- |
| Raw box status | `raw_cgf_box_status` |
| Box status serverState | `cgf_box_server_state` |
| Box status procState | `cgf_box_proc_state` |
| Box status diskState | `cgf_box_disk_state` |
| Box status systemState | `cgf_box_system_state` |
| Box status netState | `cgf_box_net_state` |
| Box status eventOperativeState | `cgf_box_event_operative_state` |
| Box status eventSecurityState | `cgf_box_event_security_state` |
| Box status licState | `cgf_box_lic_state` |
| Raw box info | `raw_cgf_box_info` |
| Host model | `cgf_box_model` |
| Host release | `cgf_box_release` |
| Host hostname | `cgf_box_hostname` |
| Host appliance | `cgf_box_appliance` |
| Host hypervisor | `cgf_box_hypervisor` |
| Host uptime seconds | `cgf_box_uptime` |
| Host timezone | `cgf_box_timezone` |
| Host users count | `cgf_box_users` |

### CPU and Memory

| Item | Klucz |
| --- | --- |
| CPU cores | `cgf_box_cpu_cores` |
| CPU load average 1m | `cgf_box_cpu_load_1m` |
| CPU load average 5m | `cgf_box_cpu_load_5m` |
| CPU load average 15m | `cgf_box_cpu_load_15m` |
| Memory usage % | `cgf_box_memory_usage` |
| Memory used MB | `cgf_box_memory_used` |
| Memory free MB | `cgf_box_memory_free` |
| Memory total MB | `cgf_box_memory_total` |
| Raw CPU usage | `raw_cgf_cpu` |
| CPU Idle | `cgf.body.details.idle` |
| CPU iowait | `cgf.body.details.iowait` |
| CPU irq | `cgf.body.details.irq` |
| CPU nice | `cgf.body.details.nice` |
| CPU softirq | `cgf.body.details.softirq` |
| CPU system | `cgf.body.details.system` |
| CPU user | `cgf.body.details.user` |
| CPU usage % | `cgf_cpu_usage` |
| CPU usage avg 5 minut % | `cpu.usage.avg5m` |
| CPU usage avg 15 minut % | `cpu.usage.avg15m` |

### Disks, Services, and HA

| Item | Klucz |
| --- | --- |
| Raw box disks | `raw_cgf_box_disks` |
| Root disk state | `cgf_disk_root_state` |
| Root disk free kB | `cgf_disk_root_free` |
| Root disk used % | `cgf_disk_root_used_percent` |
| Raw box services | `raw_cgf_box_services` |
| Service RESTD state | `cgf_service_restd_state` |
| Service RESTD memory | `cgf_service_restd_memory` |
| Service control state | `cgf_service_control_state` |
| Service boxfw state | `cgf_service_boxfw_state` |
| Service bsnmp state | `cgf_service_bsnmp_state` |
| Raw HA info | `raw_cgf_ha_info` |
| HA box state | `cgf_ha_box_state` |
| HA primary active | `cgf_ha_primary_active` |
| HA secondary active | `cgf_ha_secondary_active` |
| HA status | `cgf_ha_status` |
| HA: this node is active | `cgf_ha.local_active` |
| Raw server services | `raw_cgf_server_services` |

On a box without HA, the HA endpoint `/rest/control/v1/service-container-control/ha` returns HTTP 503 with the message `Box is not part of an HA setup`. The template accepts this response and treats the box as standalone: `HA box state` and `HA status` become `standalone`, `HA primary active` is `1`, `HA secondary active` is `0`, and `HA: this node is active` is `1`, so the HA items stay supported and the service and VPN triggers evaluate the box as the active node. Any other 503 response still makes the items unsupported.

### Licenses, Subscriptions, and REST API Tokens

| Item | Klucz |
| --- | --- |
| Licenses: days until the earliest expiry | `cgf_license.min_expires_days` |
| Licenses: entry that expires first | `cgf_license.min_expires_name` |
| Licenses: entries with state other than ok | `cgf_license.not_ok_count` |
| Security subscriptions: days until the earliest expiry | `cgf_subscription.min_expires_days` |
| Security subscriptions: entry that expires first | `cgf_subscription.min_expires_name` |
| Security subscriptions: entries with state other than ok | `cgf_subscription.not_ok_count` |
| REST API tokens: validity | `cgf_api_tokens` |

Entries without an expiry date are ignored in the expiry calculation, and entries with status `Not Purchased` are ignored by the "not OK" counters. `REST API tokens: validity` is a script item: it lists the REST API service tokens, resolves their administrators and reads `/rest/config/v1/box/admins/{admin}/tokens?expand=true`. Token values are removed before the result is stored. A token can only read tokens of its own administrator account.

### Firewall and sessions

| Item | Klucz |
| --- | --- |
| Raw firewall live statistics | `raw_cgf_fw_live` |
| Raw firewall sessions | `raw_cgf_fw_sessions` |
| Firewall sessions total | `cgf_fw.connections.total` |
| Firewall connection list truncated | `cgf_fw.connections.limited` |
| Firewall Forwarded: bytes per second | `cgf_fw.traffic.forward.bps` |
| Firewall Forwarded: packets per second | `cgf_fw.traffic.forward.packets` |
| Firewall Local: bytes per second | `cgf_fw.traffic.local.bps` |
| Firewall Local: packets per second | `cgf_fw.traffic.local.packets` |
| Firewall Loopback: bytes per second | `cgf_fw.traffic.loopback.bps` |
| Firewall Loopback: packets per second | `cgf_fw.traffic.loopback.packets` |
| Raw active management sessions | `raw_cgf_box_sessions` |
| Active management sessions | `cgf_box_sessions_count` |

The CGF REST API has no separate counter of concurrent sessions: `/rest/firewall/v1/live` returns the connection list and `total` is the number of returned connections, capped by the `count` parameter (with `count=1000` the value is always 1000 on a busy box). The template therefore uses two requests: `raw_cgf_fw_live` (`full=true`, `count=1`, every minute) for traffic and QoS band counters, and `raw_cgf_fw_sessions` (`full=false`, `count={$CGF.FW.SESSIONS.MAXCOUNT}`, every 5 minutes) for the session count. The second response can be a few MB on busy boxes; preprocessing keeps only `total` and `limited`. `/rest/firewall/v1/statistics` reports sessions started in a time window (hours/days), not concurrent sessions.

QoS bands have byte-rate and packet-rate items for each band from 0 through 7. Their keys are `cgf_fw.traffic.bandN.bps` and `cgf_fw.traffic.bandN.packets`, where `N` is the band number.

### Filesystem, licenses, and subscriptions discovered by LLD

The template also creates discovery items for non-root filesystems, license objects, and security subscriptions:

- **Non-root filesystem discovery** adds state, free-space, free-inode, and used-space percentage items. Usage is calculated as `(size - free) / size * 100`; warning and critical triggers use `{$CGF.DISK.USED.WARN}` and `{$CGF.DISK.USED.CRIT}` with hysteresis (recovery 5 and 3 points below the threshold). The warning depends on the critical trigger. A forecast trigger (High) fires when the filesystem would reach 100% within 4 hours at the growth rate of the last hour (usage above 60%). The non-OK state trigger fires only after 15 minutes without state `ok`.
- **Licenses** are not discovered per module (a box has about 30 license/module entries that duplicate the subscriptions). The aggregated items `cgf_license.min_expires_days`, `cgf_license.min_expires_name` and `cgf_license.not_ok_count` cover the base license, the Host-ID binding (`Valid-Host-ID`) and all modules with one High/Disaster problem per box.
- **Security subscription discovery** (entries with status `Not Purchased` skipped; item names include the readable description, e.g. `IPS - Intrusion Prevention System`) adds state, status and days-until-expiry items with the expiry warning threshold, plus signature freshness:
  - `cgf_subscription.update_age_days` - days since the signature database was updated (`lastUpdate`; IPS, malware protection, ATP),
  - `cgf_subscription.check_age_days` - days since the last check for updates (attribute `Last Check for Updates`, reported for IPS),
  - `cgf_subscription.signature_version` - database / pattern version.
  Discovery marks which subscriptions report these attributes (`{#HAS_UPDATE_CHECK}`, `{#HAS_SIGNATURE_VERSION}`); LLD overrides skip `check_age_days` / `signature_version` for modules without them (e.g. EU, SDWan, ARA, WEBFILTER), so no unsupported items are created. If an attribute disappears later, the value is discarded; an unknown date format still makes the item unsupported.
  Triggers (only on the node that runs the services - active HA node or standalone box; a standby node does not download signatures while the services run on its partner): Warning when the database is older than `{$CGF.SIGNATURE.MAXAGE.DAYS}` (context per subscription, e.g. `{$CGF.SIGNATURE.MAXAGE.DAYS:"ATD"}`) or there was no update check for more than `{$CGF.SIGNATURE.CHECK.MAXAGE.DAYS}` days; High above `{$CGF.SIGNATURE.MAXAGE.HIGH.DAYS}` / `{$CGF.SIGNATURE.CHECK.MAXAGE.HIGH}`.
- **Box service discovery** adds a state item and a High trigger for every box service from `/rest/control/v1/box/services` (except `boxfw`, `control`, `restd` and `bsnmp`, which have dedicated items).
- **Server service discovery** adds a state item for every server service from `/rest/control/v1/service-container` (for example NGFW, VPN, AV, URL). Its High trigger fires only when `HA: this node is active` is `1`, because on a standby node these services are normally in state `block`.
- **REST API token discovery** adds days-until-expiry, validity and expiry-timestamp items for every token returned by `REST API tokens: validity`, with Warning (`{$CGF.TOKEN.EXPIRE.WARN}`), High (`{$CGF.TOKEN.EXPIRE.HIGH}`) and Disaster (expired or invalid) triggers.

### VPN

| Item | Klucz |
| --- | --- |
| Raw site-to-site VPN accounting (24h) | `raw_cgf_vpn_s2s_accounting` |
| Site-to-site VPN bytes in (24h) | `cgf_vpn.s2s.accounting.bytes_in_24h` |
| Site-to-site VPN bytes out (24h) | `cgf_vpn.s2s.accounting.bytes_out_24h` |
| Site-to-site VPN sessions (24h) | `cgf_vpn.s2s.accounting.sessions_24h` |
| Raw VPN tunnel inventory | `raw_cgf_vpn_tunnels` |
| VPN: REST API can reach the VPN server | `cgf_vpn.api.reachable` |

### Items Created by Discovery

The **Network interface discovery** rule creates the following 10 items for each discovered interface. `{#IFNAME}` is replaced by the interface name in the keys:

| Item | Klucz prototypu |
| --- | --- |
| Inbound bytes per second | `cgf_if.bytes_in["{#IFNAME}"]` |
| Outbound bytes per second | `cgf_if.bytes_out["{#IFNAME}"]` |
| Inbound packets per second | `cgf_if.packets_in["{#IFNAME}"]` |
| Outbound packets per second | `cgf_if.packets_out["{#IFNAME}"]` |
| Link state | `cgf_if.link["{#IFNAME}"]` |
| Errors per second | `cgf_if.errors["{#IFNAME}"]` |
| Link speed | `cgf_if.speed["{#IFNAME}"]` |
| Duplex mode | `cgf_if.duplex["{#IFNAME}"]` |
| Link negotiation | `cgf_if.negotiation["{#IFNAME}"]` |
| Interface type | `cgf_if.medium["{#IFNAME}"]` |

The VPN service runs only on the node that holds the services. On a standby HA node the VPN endpoints return HTTP 500 `Not able to connect to VPN Server`; the raw VPN items accept this response and turn it into empty lists, so tunnel discovery removes the tunnels on that node instead of leaving hundreds of unsupported items, and `cgf_vpn.api.reachable` becomes `0`. The High trigger `VPN: REST API cannot reach the VPN server on the active node` fires when it stays `0` for 10 minutes while `HA: this node is active` is `1` (in that state no per-tunnel alarms exist). Any other HTTP 500 still makes the items unsupported.

The **Site-to-site VPN tunnel discovery** rule filters tunnels using `{$CGF.VPN.S2S.TYPE.MATCHES}` and creates the following items for each matching tunnel. `{#TUNNEL}` and `{#TUNNEL_NAME}` are replaced with tunnel values:

| Item | Klucz prototypu |
| --- | --- |
| Raw tunnel details | `raw_cgf_vpn_s2s_details["{#TUNNEL}"]` |
| Sessions | `cgf_vpn.s2s.sessions["{#TUNNEL}"]` |
| Status | `cgf_vpn.s2s.status["{#TUNNEL}"]` |
| Type | `cgf_vpn.s2s.type["{#TUNNEL}"]` |
| Local address | `cgf_vpn.s2s.local["{#TUNNEL}"]` |
| Peer address | `cgf_vpn.s2s.peer["{#TUNNEL}"]` |
| Transport | `cgf_vpn.s2s.transport["{#TUNNEL}"]` |
| Encryption | `cgf_vpn.s2s.encryption["{#TUNNEL}"]` |
| Authentication | `cgf_vpn.s2s.hashing["{#TUNNEL}"]` |
| Raw health samples | `raw_cgf_vpn_s2s_health["{#TUNNEL}"]` |
| Latency (avg 1 min) | `cgf_vpn.s2s.health.latency_raw["{#TUNNEL}"]` |
| Effective bandwidth local | `cgf_vpn.s2s.health.effective_bw_local_raw["{#TUNNEL}"]` |
| Effective bandwidth peer | `cgf_vpn.s2s.health.effective_bw_peer_raw["{#TUNNEL}"]` |
| Packet rate local / peer (avg 1 min) | `cgf_vpn.s2s.health.packets_local["{#TUNNEL}"]`, `cgf_vpn.s2s.health.packets_peer["{#TUNNEL}"]` |
| Packet rate local / peer ND (avg 1 min) | `cgf_vpn.s2s.health.packets_local_nd["{#TUNNEL}"]`, `cgf_vpn.s2s.health.packets_peer_nd["{#TUNNEL}"]` |
| Drop rate local / peer (avg 1 min) | `cgf_vpn.s2s.health.drops_local["{#TUNNEL}"]`, `cgf_vpn.s2s.health.drops_peer["{#TUNNEL}"]` |
| Drop rate local / peer ND (avg 1 min) | `cgf_vpn.s2s.health.drops_local_nd["{#TUNNEL}"]`, `cgf_vpn.s2s.health.drops_peer_nd["{#TUNNEL}"]` |
| Health sample bytes local / peer (API units, avg 1 min) | `cgf_vpn.s2s.health.bytes_local["{#TUNNEL}"]`, `cgf_vpn.s2s.health.bytes_peer["{#TUNNEL}"]` |
| Health sample bytes local / peer ND (API units, avg 1 min) | `cgf_vpn.s2s.health.bytes_local_nd["{#TUNNEL}"]`, `cgf_vpn.s2s.health.bytes_peer_nd["{#TUNNEL}"]` |
| Traffic in (from peer, avg 5 min) | `cgf_vpn.s2s.traffic.bytes_in["{#TUNNEL}"]` |
| Traffic out (to peer, avg 5 min) | `cgf_vpn.s2s.traffic.bytes_out["{#TUNNEL}"]` |
| Packets in (from peer, avg 5 min) | `cgf_vpn.s2s.traffic.packets_in["{#TUNNEL}"]` |
| Packets out (to peer, avg 5 min) | `cgf_vpn.s2s.traffic.packets_out["{#TUNNEL}"]` |

The **Site-to-site VPN tunnel family discovery** rule groups tunnel records by removing a trailing numeric thread suffix from `internal_name` (for example, `branch:1` and `branch:2` belong to the `branch` family). For each family it creates four items:

| Item | Klucz prototypu |
| --- | --- |
| Threads total (excluding passive) | `cgf_vpn.s2s.threads_total["{#TUNNEL}"]` |
| Threads active | `cgf_vpn.s2s.threads_active["{#TUNNEL}"]` |
| Threads passive | `cgf_vpn.s2s.threads_passive["{#TUNNEL}"]` |
| Aggregate state | `cgf_vpn.s2s.aggregate_state["{#TUNNEL}"]` |

Aggregate state is `UP` when all non-passive threads are up, `DEGRADED` when only some are up, `DOWN` when none are up, or `PASSIVE` when the family has only passive threads. Family discovery adds an average-priority trigger when some threads are down and a high-priority trigger when all non-passive threads are down. The per-tunnel availability trigger ignores `DOWN (PASSIVE)` and uses warning priority. Interface discovery also adds a link-state trigger and traffic graph; tunnel discovery adds an effective-bandwidth graph.

## Import and Configuration

1. Import `Template Barracuda NG Firewall API.json` through **Data collection → Templates → Import**. Review [Pre-production Checks](#pre-production-checks) before deployment.
2. Link the template to a host representing the firewall.
3. Set the following host or template macros:

| Macro | Description |
| --- | --- |
| `{$API_URL}` | Base REST API URL, for example `https://firewall.example:8443`, without a trailing slash. The export's example uses HTTP; use HTTPS with certificate verification in production. |
| `{$API_AUTH}` | API token sent in the `X-API-Token` header. Treat it as a secret and restrict its visibility in Zabbix. |
| `{$CGF.MEMORY.USAGE.MAX}` | Memory warning threshold in percent; default `90`. |
| `{$CGF.CPU.LOAD.PERCORE.MAX}` | Five-minute load-average threshold per CPU core; default `1.5`. |
| `{$CGF.DISK.USED.WARN}` | Filesystem usage warning threshold; default `70%`. Override per host if a filesystem regularly fills with logs during the day (for example `/phion0`). |
| `{$CGF.DISK.USED.CRIT}` | Filesystem usage critical threshold; default `90%`. |
| `{$CGF.VPN.S2S.TYPE.MATCHES}` | Regular expression for site-to-site tunnel types; default `(?i).*(site.*site\|s2s).*`. Adapt it to values returned by your API. |
| `{$CGF.FW.SESSIONS.MAXCOUNT}` | Maximum number of connections requested to count sessions; must be higher than the real session count; default `100000`. |
| `{$CGF.SIGNATURE.MAXAGE.DAYS}` | Maximum age of a subscription signature database in days; default `7`, `{$CGF.SIGNATURE.MAXAGE.DAYS:"ATD"}` = `45` (the ATP botnet/spyware database changes less often). |
| `{$CGF.SIGNATURE.MAXAGE.HIGH.DAYS}` | High threshold for the signature database age; default `14`, `{$CGF.SIGNATURE.MAXAGE.HIGH.DAYS:"ATD"}` = `90`. |
| `{$CGF.SIGNATURE.CHECK.MAXAGE.DAYS}` / `{$CGF.SIGNATURE.CHECK.MAXAGE.HIGH}` | Days without an update check for Warning / High; defaults `2` / `7`. |
| `{$CGF.EXPIRY.WARN.DAYS}` | Warning threshold for license and subscription expiry in days (per entry); default `30`. |
| `{$CGF.EXPIRY.HIGH.DAYS}` | High threshold for the earliest license / subscription expiry on the box; default `14`. |
| `{$CGF.TOKEN.EXPIRE.WARN}` | Warning threshold for REST API token expiry in days; default `30`. |
| `{$CGF.TOKEN.EXPIRE.HIGH}` | High threshold for REST API token expiry in days; default `7`. |

HTTP items are polled directly by the Zabbix server or proxy responsible for the host. The API must be reachable from that system, and the firewall's TLS certificate must be trusted by the Zabbix environment. Verify token permissions and required endpoints for the CGF version in use.

### Polling Intervals

Raw HTTP items are polled every minute by default. Data that changes slowly is polled less often to reduce load on the firewall's REST API and the number of API requests in its logs:

| Item | Interval |
| --- | --- |
| `raw_cgf_box_info` (model, release, uptime, timezone) | 1h |
| `raw_cgf_vpn_s2s_accounting` (24-hour VPN statistics) | 15m |
| `raw_cgf_box_disks` | 10m |
| `raw_cgf_box_interfaces` | 5m |
| `raw_cgf_vpn_tunnels` | 3m |
| `raw_cgf_fw_sessions` (session count, large response) | 5m |
| `cgf_api_tokens` (script) | 6h |
| Discovery rules | 1h |

Dependent items inherit the interval of their master item. Note that a template import overwrites intervals changed in Zabbix, so keep them in this file.

## Triggers and Graphs

The template has triggers for a missing API response, unhealthy firewall or license states, high memory or CPU usage, filesystem usage above warning or critical percentage thresholds (with hysteresis and a fill-up forecast), expiring or expired licenses and subscriptions, box and server services that are not up, an interface link state other than `up`, an S2S tunnel state other than `UP`, expiring REST API tokens, and an HA pair with no active node. RESTD, control, boxfw, and bsnmp service triggers account for HA state when evaluating the active node.

License and subscription alerting is tiered so that notifications stay meaningful:

| Severity | Scope | Condition |
| --- | --- | --- |
| Warning | each subscription | expires in less than `{$CGF.EXPIRY.WARN.DAYS}` days |
| High | earliest expiry on the box (one problem per box and category) | less than `{$CGF.EXPIRY.HIGH.DAYS}` days |
| Disaster | box | earliest entry expired, or an entry (other than `Not Purchased`) is not in state `ok` |

Lower severities depend on higher ones. In an HA pair each node has its own licenses, so both nodes raise their own problems.

Available graphs cover CPU load, memory usage, free space on `/`, firewall traffic and packet rate by class, and QoS-band throughput. Discovery creates interface items and traffic graphs, plus non-root filesystem warnings, S2S tunnel items, an availability trigger, and an effective-bandwidth graph.

## Pre-production Checks

- **Explicit CPU value types:** `cgf_cpu_usage`, `cpu.usage.avg5m`, and `cpu.usage.avg15m` have no `value_type` field in the export. Test the import on the target Zabbix version and set a numeric type if Zabbix does not supply one.
- **VPN health metrics:** `/rest/vpn/v1/tunnels/{tunnel}/tunnelhealth/samples` returns about 60 one-second samples per transport (newest first). The template averages all samples (per-second average over the last minute) and sums transports; latency is averaged. Checked on CGF 10.5: packet counts match the transport counters (`local` = received from the peer, `peer` = sent to the peer); effective bandwidth equals `kbitsPerLongSession*` and is in kbit/s (stored as bit/s); latency is assumed to be milliseconds. The `bytes` fields do not match the transport byte counters by a constant factor, so their unit is unknown - data rates come from the cumulative `transport.bytesIn/bytesOut` and `pktsIn/pktsOut` counters of the tunnel details (5 minute average).
- **Firewall packet rates:** on CGF 10.5 the `local` and `loopback` `packets` fields of `/rest/firewall/v1/live` contain the byte rate of that class. `Firewall total throughput: packets per second` therefore uses forwarded packets only, and `Firewall total data throughput` uses forwarded + local traffic (loopback excluded).
- **Optional QoS data:** missing QoS bands 0-7 are converted to `0`. Distinguish an absent field from actual zero traffic when reading graphs.
- **Interface counter resets:** traffic, packet, and error counters are converted to per-second rates using `CHANGE_PER_SECOND`. Check initial values and possible spikes after a device restart or counter reset.
- **Tunnel filter:** the default regular expression relies on the tunnel type returned by the API. Confirm that it includes the intended site-to-site tunnels and excludes client tunnels.
- **API version and response data:** JSON paths, field names, and endpoints are assumptions in the template. Confirm them against the firewall and CGF version used in your deployment.

## Security

- Store the token as a secret macro or in an appropriate Zabbix vault, restrict access to host/template configuration, and do not commit real tokens.
- Prefer HTTPS with a properly verified certificate. Do not disable TLS verification to work around certificate problems.
- Restrict the token to required read permissions and expose the API only to trusted monitoring systems.
- REST API tokens have a limited lifetime (`daysToLive`). When a token expires the API answers `403 Authorization failed`; the token discovery warns before that happens. Tokens used by other tools (automation, scripts) on the same administrator account are monitored as well.
- Raw API responses are stored as LOG items; some have `history: 0`, while others do not. Review retention, history access, and whether responses may contain sensitive data before deployment.
- Test import, preprocessing, discovery, and triggers on a non-production appliance before linking the template to production hosts.
