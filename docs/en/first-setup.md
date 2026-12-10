# Administrator first setup

Corrected 0.6.1. Use authorized test infrastructure only. On 10 December 2026, the project owner confirmed successful end-to-end testing of corrected Clean Installer 0.6.1 on a new VM: the installer was downloaded from GitHub using wget, installation completed normally, both NetBox and SUPUS were accessible, and live network inventory was performed successfully. For each new installation, complete the [deployment checks](installation.md) before first setup. SUPUS–NetBox integration is already configured; do not recreate tokens or roles.

## 1. Prepare NetBox inventory

Create a site if the installer did not create one. Add a test switch with name, Site, Switch role and correct Device Type. For MikroTik, select the catalog model and compare generated interfaces with real ports. For Generic SNMP, use the actual type and infrastructure role. Create a management IPv4 on the appropriate device interface and select it as Primary IPv4. `discover_switches()` reads NetBox, and `_build_switch_record()` excludes devices without `primary_ip4`. A recognized vendor or network role qualifies a candidate; Generic SNMP is a fallback for infrastructure roles when enabled. Nonempty `SUPUS_SWITCH_ROLES` replaces role hints for this selection, not a global write filter.

## 2. Configure SUPUS

Open Settings and select the interface language if needed. Review the endpoint site in NetBox settings and retain the installer-provisioned API URL and tokens. With multiple sites, first test in a separate lab environment: switch inventory discovery is not restricted to one site (`devices.all()`).

| Section | Action |
|---|---|
| Drivers | Enable only the required MikroTik / Generic SNMP driver |
| Network equipment | Set `MIKROTIK_USER`, `MIKROTIK_PASSWORD`, `MIKROTIK_PORT` or SNMP community; restrict access to SUPUS on a protected management network |
| Discovery | Set `NMAP_NETWORKS` to the authorized test scope; enable `NMAP_ENABLED` if Nmap discovery is required |
| NetBox | Review `NETBOX_ENDPOINT_SITE`, roles and types; do not change integration unnecessarily |
| Safety | Retain `SUPUS_SYNC_SAFETY_GATE_MODE=enforce`, Preview and history; leave APPLY flags disabled initially |

Generic SNMP uses SNMP v2c; the current MikroTik API client passes no TLS parameters to librouteros. Port 8729 alone is not evidence of an encrypted connection. Restrict access with ACL/firewall and avoid polling across untrusted networks.

Enter comma-separated IPv4 CIDRs /16–/32 (canonical network address), single IPv4 addresses or ranges. Example: `192.0.2.0/28,198.51.100.10-198.51.100.15` (documentation addresses, not real targets). Equal CIDRs assigned to different profiles cause an error; the most specific prefix wins for classification. Scan scopes are collapsed by the code. Set the primary scope using the standard `NMAP_NETWORKS` field.

## 3. Optional integrations

- IP Phones: configure VoIP networks if needed; leave phone topology, inferred PC cables, inline inventory/fields/rename and migration disabled until LLDP/FDB evidence and existing connections have been reviewed.
- Printers: configure printer SNMP community and `SUPUS_NMAP_PRINTER_NETWORKS` for `printer` scope; enable `SUPUS_PRINTER_SYNC_ENABLED`, leaving `SUPUS_PRINTER_SYNC_APPLY=false` until results are reviewed. The `all` scope is different; do not enable it unnecessarily.
- Wi-Fi: set UniFi controller URL, user, password, mode and site, NetBox site and roles. Retain TLS verification. `SUPUS_WIFI_SYNC_ENABLED` enables discovery; `SUPUS_WIFI_SYNC_APPLY` and `SUPUS_WIFI_UPLINK_APPLY` grant separate write permissions. A client Wi-Fi association is not a physical cable.
- Zabbix: configure API URL/token and CA if needed, then enable `SUPUS_ZABBIX_ENABLED`. This monitors an existing Zabbix deployment; it neither installs Zabbix nor establishes compatibility with every version.

See the [configuration reference](configuration.md) for all fresh values and API limits.

## 4. Save and verify

Save settings; the API requests a restart for changes other than language. When no Sync/Trace is active, use the built-in SUPUS Web restart, then verify access. Run Diagnostics; use targeted Trace on a test object if necessary. Diagnostics and autonomous tests do not replace a real Sync. Some checks depend on enabled modules and equipment access; enabling all optional integrations is not required for initial acceptance.

## 5. First Sync

**Warning: normal Sync can write to NetBox even with topology synchronization disabled and Preview enabled.** Back up or snapshot the lab VM before the run. Do not use production NetBox. Start a manual Sync, observe stages, console, warnings and errors. After completion compare devices, interfaces, IPAM/Primary IP, custom fields, roles, cables and statuses with actual equipment. Review HOLD/conflicts; lack of an Nmap response is not proof of device absence. Inspect Topology, Monitor Equipment and history. Enable optional write subsystems one at a time after reviewing corresponding preview/observations, not all APPLY flags at once.

## 6. Scheduler

After successful manual acceptance, configure Scheduler. Allowed interval: whole minutes from 5 minutes to 7 days. Initial timer disabled, interval 15 minutes. Avoid overlapping manual and scheduled runs; disable the timer before maintenance and wait for any active process to finish. Stopping a process is not a rollback of completed writes.

[Full HD setup video](https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/tag/media-v1.0) (private release, demonstration data).

**Sources:** `core/inventory/devices.py`, `core/drivers/registry.py`, `core/drivers/mikrotik/api.py`, `core/drivers/generic_snmp/snmp.py`, `core/discovery/network_profiles.py`, `main.py`, `core/discovery/wifi_sync.py`, `core/printers/printer_pipeline.py`, `web/settings_api.py`, `core/switching/sync_safety_gate.py`.
