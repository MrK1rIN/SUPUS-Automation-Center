# Integration reference

Corrected 0.6.1. Installation already provisions NetBox integration. Use only authorized management networks; optional features start disabled. Configuration values refer to the fresh installer, not fallback values in individual modules. See [all settings](configuration.md) and [first setup](first-setup.md).

## NetBox

The installer sets the API origin and separate inventory and diagnostic tokens. Keep loopback configuration and token scopes; do not generate replacements merely for initial setup. `core/integrations/netbox.py` sets `session.verify=False`; this is a known security limitation, not a supported secure remote deployment pattern. Do not point it at a remote untrusted service. Inventory Sync is not globally read-only. Diagnostic token and permissions must not be confused with the inventory token. Review roles, device types, Primary IPv4 and sites before any writes. See [Identity and IPAM](device-identity-ipam.md).

## MikroTik

| Parameter | Fresh value / purpose |
| --- | --- |
| `SUPUS_DRIVER_MIKROTIK_ENABLED` | false; enable registry driver |
| `MIKROTIK_USER`, `MIKROTIK_PASSWORD` | empty; dedicated account with needed read access |
| `MIKROTIK_PORT` | 8728; TCP API port |

`get_connection()` first calls Nmap with `-Pn -p 8728,8729 --open`, up to five attempts, per-call subprocess timeout 10 s and 3 s delay between attempts. At least one of those standard ports must be detected even if a different port is configured. The subsequent librouteros connection uses `MIKROTIK_PORT`; an open port in the probe is not proof that the configured port works. No TLS wrapper is passed to the client: selecting 8729 does not configure API-SSL. Restrict source access and use a protected management network. Compare collected interface/bridge/neighbor/ARP/DHCP evidence against the device. Avoid assuming that a missing LLDP row means a disconnected cable.

## Generic SNMP

Enable `SUPUS_GENERIC_SNMP_ENABLED` (false initially), set `SUPUS_SWITCH_SNMP_COMMUNITY` and `SUPUS_SWITCH_SNMP_TIMEOUT` (2 seconds initially). The switch driver uses external snmpget/snmpwalk with SNMP v2c, IF-MIB, bridge and VLAN-aware forwarding tables and LLDP data; it does not implement SNMPv3 credentials. SNMP v2c community is not encrypted. Limit polling to approved IPs and read-only views. Match bridge-port indices to ifIndex and actual port names; a reachable SNMP agent without useful tables does not qualify as complete discovery. SNMP for ME and printers has separate settings.

## External Nmap

Install it separately (see [Installation](installation.md)); neither the payload nor installer bundles or automatically downloads it. Set `NMAP_ENABLED=true` and `NMAP_NETWORKS` for endpoint scanning. Define only required printer, VoIP and Wi-Fi network profiles (`SUPUS_NMAP_PRINTER_NETWORKS`, `SUPUS_NMAP_VOIP_NETWORKS`, `SUPUS_NMAP_WIFI_NETWORKS`). Use comma-separated canonical IPv4 CIDRs /16–/32, individual IPv4 addresses or ranges. `SUPUS_NMAP_WORKERS=2` initially. Nmap is also used for the RouterOS API precheck, independent of the endpoint scan flag. MAC visibility is dependent on network reachability/L2 adjacency; routed discovery cannot be treated as direct ARP/FDB evidence. See [Discovery Engine](discovery-engine.md).

## IP telephony

This is LLDP/FDB-based inventory, not PBX/SIP provisioning. Start with VoIP scope and existing `SUPUS_NETBOX_PHONE_ROLE` (IP Phone), `SUPUS_INLINE_PHONE_DEVICE_TYPE` (Unknown Endpoint). Keep `SUPUS_PHONE_TOPOLOGY_APPLY`, `SUPUS_PHONE_PC_CABLE_APPLY`, `SUPUS_INLINE_PHONE_INVENTORY_APPLY`, `SUPUS_INLINE_PHONE_RENAME_APPLY`, `SUPUS_PHONE_DIRECT_CABLE_MIGRATE_APPLY` false until their evidence has been reviewed. Direct phone cable and inferred PC cable are distinct; migration is a separate potentially mutating operation. See [Topology](network-topology.md) and [Safety](safety-mechanisms.md).

## Printers

Configure `SUPUS_PRINTER_SNMP_COMMUNITY` and `SUPUS_NMAP_PRINTER_NETWORKS`; default `SUPUS_PRINTER_SCAN_SCOPE=printer` requires an explicit printer profile. The `all` mode expands polling to eligible endpoint candidates, not an unrestricted new IP sweep. Enable `SUPUS_PRINTER_SYNC_ENABLED`; leave `SUPUS_PRINTER_SYNC_APPLY=false` for the printer stage preview (other Sync stages can still write). Detection uses snmpgetnext on the Printer-MIB supplies subtree `1.3.6.1.2.1.43.11.1.1`, trying 2c then 1. Candidates must be in the endpoint index and match an alive Nmap MAC with exactly the same unique IP. Worker count 1–8 (initial 4); SNMP detection parallel, NetBox writes sequential. Check detected, previewed, updated, unmapped, identity_mismatch, identity_ambiguous, snmp_failed and errors counters. Inspect reported consumables and unsupported values against the device. Preview is not proof of correct role assignment or physical cable. Enable APPLY separately only after review.

## UniFi

| Parameter | Requirement |
| --- | --- |
| `SUPUS_WIFI_UNIFI_URL` | HTTPS origin only, e.g. `https://controller.example.invalid:8443`; no path, query, credentials or fragment |
| `SUPUS_WIFI_UNIFI_MODE` | classic (default) or unifi_os |
| `SUPUS_WIFI_UNIFI_USER`, `SUPUS_WIFI_UNIFI_PASSWORD` | account allowed to read device and station lists |
| `SUPUS_WIFI_UNIFI_SITE` | internal controller site ID, default `default`, letters/digits/underscore/hyphen |
| `SUPUS_WIFI_UNIFI_TLS_VERIFY`, `SUPUS_WIFI_UNIFI_CA` | true; optional local CA bundle; do not disable verification |
| `SUPUS_WIFI_UNIFI_TIMEOUT` | 10 s initially; runtime 2–30 s per request |
| `SUPUS_WIFI_NETBOX_SITE` | existing site, falls back to NETBOX_ENDPOINT_SITE |
| `SUPUS_WIFI_AP_ROLE`, `SUPUS_WIFI_CLIENT_ROLE` | Access Point / Wireless; existing NetBox roles |
| `SUPUS_WIFI_SYNC_ENABLED`, `SUPUS_WIFI_SYNC_APPLY` | false/false initially, enable collection first, inventory writes separately |
| `SUPUS_WIFI_UPLINK_APPLY` | false; separate physical uplink permission; set correct `SUPUS_WIFI_UPLINK_SWITCH_SITE` and `SUPUS_WIFI_UPLINK_AP_INTERFACE` (Ethernet) |
| `SUPUS_ME_WIFI_LIVE_ENABLED` | false; separate current-data polling by ME |

Classic logs in with `/api/login`; UniFi OS uses `/api/auth/login` and `/proxy/network` prefix for the network API. Collection uses `/api/s/{site}/stat/device` and `/api/s/{site}/stat/sta`; redirects are disabled, session cookies and returned CSRF token are used. Account must permit these calls. No assumption of compatibility with all controller versions or cloud-only/MFA login flows. Review `runtime/wifi_inventory.json`, AP/client identities and sites; distinguish associations from physical uplinks, and enable each APPLY only after validation.

## Zabbix Monitor

Read-only JSON-RPC. Use `SUPUS_ZABBIX_API_URL=https://zabbix.example.invalid/api_jsonrpc.php` (full endpoint required), `SUPUS_ZABBIX_API_TOKEN` with read access, optional `SUPUS_ZABBIX_CA_BUNDLE` (local certificate bundle), and comma-separated numeric `SUPUS_ZABBIX_GROUP_IDS`. HTTP is accepted by the code but exposes bearer credentials; use HTTPS. Enable `SUPUS_ZABBIX_ENABLED` (false initially). The client sends Bearer Authorization except for `apiinfo.version`; redirects are not followed. Queries include `problem.get`, `trigger.get` (monitored triggers) and event history; it does not acknowledge, close or reconfigure problems. Active, recent, history views; history periods 1/7/30/90 days. No universal server version compatibility claim.

| Parameter | Fresh value | Editor range | Runtime range |
| --- | ---: | --- | --- |
| `SUPUS_ZABBIX_REFRESH_SECONDS` | 60 | 5–86400 | 15–3600 s |
| `SUPUS_ZABBIX_TIMEOUT_SECONDS` | 10 | 1–600 | 2–30 s |
| `SUPUS_ZABBIX_PROBLEM_LIMIT` | 100 | 1–10000 | 1–250 |
| `SUPUS_ZABBIX_MIN_SEVERITY` | 2 | 0–5 | 0–5 |
| `SUPUS_ZABBIX_NOTIFY_MIN_SEVERITY` | 3 | 0–5 | 0–5 |

The runtime clamps wider editor inputs; notification switch starts false. These are SUPUS display filters, not changes to Zabbix trigger rules. Verify results against the source Zabbix UI, permissions and group filters; an empty list is not proof of a healthy infrastructure.

## Scope exclusions

A historical `core/integrations/windows_dhcp.py` helper contains a pypsexec test that creates/removes a remote service. It is not called by `main.py` in this baseline and is not an accepted production integration. Do not run it as a discovery test. No broader vendor support, SNMPv3, IPv6 endpoint discovery or universal UniFi/Zabbix compatibility is certified here.

**Sources:** `core/integrations/netbox.py`, `core/drivers/mikrotik/api.py`, `core/discovery/nmap_check.py`, `core/drivers/generic_snmp/snmp.py`, `core/drivers/generic_snmp/driver.py`, `core/discovery/network_profiles.py`, `core/printers/printer_pipeline.py`, `core/discovery/wifi_sync.py`, `core/discovery/wifi_uplink.py`, `core/monitoring/equipment_wifi_live.py`, `core/monitoring/zabbix_monitor.py`, `main.py`, `web/settings_api.py`, installer `install.py`.
