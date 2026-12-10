# Supported hardware and compatibility

**Baseline:** corrected Clean Installer 0.6.1. Deployment and live network inventory accepted by the owner on 10 December 2026. A catalog entry is a NetBox Device Type and interface template, not certification of every RouterOS release or physical device. No new hardware tests were performed for RC4.

## Compatibility boundaries

| Equipment | Collection path | Prerequisites and limits |
| --- | --- | --- |
| MikroTik RouterOS switches and eligible infrastructure | RouterOS API via librouteros | NetBox device with Primary IPv4, matching inventory selection and enabled driver; authorized API access; Nmap API-port probe |
| Other managed switches | Generic SNMP | Enabled driver, suitable infrastructure role, SNMP v2c, IF-MIB and usable BRIDGE-MIB/Q-BRIDGE-MIB and LLDP-MIB tables; coverage varies by agent |
| Workstations and other endpoints | Nmap IPv4 discovery + switch FDB correlation | Fresh unique MAC/IP observations; no endpoint agent required by this path; not a hardware model detector |
| IP phones | LLDP/FDB and VoIP discovery profile | Phone evidence, roles and independent apply flags; downstream PC cable is inferred/planned, not measured |
| Printers | Printer-MIB over SNMP | Nmap-confirmed endpoint candidate and working supplies subtree; SNMP 2c then 1 detection; no assertion of universal vendor support |
| UniFi access points and associated clients | Controller HTTPS API | classic or unifi_os mode, readable device/station lists, correct site and account; logical association differs from physical cable |
| Zabbix | Existing JSON-RPC endpoint | Read-only problem/event queries, not installation or configuration of agents or hosts |

See [Integrations](integrations.md) for precise connection settings. Do not equate the separate Monitor Equipment catalog with driver eligibility: ME uses role/model classification (including CRS/CSS model prefixes) and printer inventory markers. A device can appear there without a working discovery driver.

## MikroTik catalog

The installer seeds the following 50 models and 730 InterfaceTemplates. Counts are the number of templates in the shipped catalog, not a promise that every firmware exposes the same interface names or that every physical port is currently enabled. A clean deployment has no actual devices until added by the administrator/discovery. Compare generated interfaces with real inventory before Sync. RouterOS API collects system, interface, address, neighbor, bridge host, ARP and DHCP evidence. SwOS-only equipment is not covered by the RouterOS API path; evaluate Generic SNMP independently where available. No additional vendor-specific driver is shipped in this baseline.

| Family | Model | Interface templates |
| --- | --- | ---: |
| CRS | `CRS354-48G-4S+2Q+RM` | 55 |
| CRS | `CRS354-48P-4S+2Q+RM` | 55 |
| CRS | `CRS326-24G-2S+RM` | 26 |
| CRS | `CRS326-24S+2Q+RM` | 27 |
| CRS | `CRS328-24P-4S+RM` | 28 |
| CRS | `CRS317-1G-16S+RM` | 17 |
| CCR | `CCR1036-12G-4S` | 16 |
| CCR | `CCR1036-12G-4S-EM` | 16 |
| CCR | `CCR2004-16G-2S+` | 18 |
| CCR | `CCR2116-12G-4S+` | 17 |
| CRS | `CRS305-1G-4S+IN` | 5 |
| CRS | `CRS309-1G-8S+IN` | 9 |
| CRS | `CRS310-8G+2S+IN` | 10 |
| CRS | `CRS312-4C+8XG-RM` | 13 |
| CRS | `CRS326-4C+20G+2Q+RM` | 27 |
| CRS | `CRS328-4C-20S-4S+RM` | 28 |
| CRS | `CRS504-4XQ-IN` | 5 |
| CRS | `CRS510-8XS-2XQ-IN` | 11 |
| CRS | `CRS518-16XS-2XQ-RM` | 19 |
| CRS | `CRS112-8G-4S-IN` | 12 |
| CRS | `CRS112-8P-4S-IN` | 12 |
| CRS | `CRS106-1C-5S` | 6 |
| CRS | `CRS125-24G-1S-IN` | 25 |
| CRS | `CRS212-1G-10S-1S+IN` | 12 |
| CRS | `CRS318-16P-2S+OUT` | 18 |
| CRS | `CRS318-1Fi-15Fr-2S-OUT` | 18 |
| CCR | `CCR1016-12G` | 12 |
| CCR | `CCR1016-12S-1S+` | 13 |
| CCR | `CCR1036-8G-2S+` | 10 |
| CCR | `CCR1036-8G-2S+EM` | 10 |
| CCR | `CCR1072-1G-8S+` | 9 |
| CCR | `CCR2004-16G-2S+PC` | 18 |
| CCR | `CCR2004-1G-12S+2XS` | 15 |
| CCR | `CCR2216-1G-12XS-2XQ` | 15 |
| RB | `RB1100AHx4` | 13 |
| RB | `RB2011UiAS-RM` | 11 |
| RB | `RB3011UiAS-RM` | 11 |
| RB | `RB4011iGS+RM` | 11 |
| RB | `RB5009UG+S+IN` | 9 |
| RB | `RB5009UPr+S+IN` | 9 |
| RB | `RB5009UPr+S+OUT` | 9 |
| RB | `L009UiGS-RM` | 9 |
| RB | `RB750Gr3` | 5 |
| RB | `RB760iGS` | 6 |
| RB | `RB960PGS` | 6 |
| RB | `E50UG` | 5 |
| hAP | `RBD52G-5HacD2HnD-TC` | 5 |
| hAP | `C52iG-5HaxD2HaxD-TC` | 5 |
| hAP | `C53UiG+5HPaxD2HPaxD` | 5 |
| hAP | `L41G-2axD` | 4 |

**Total: 50 Device Types / 730 templates.** The extra Generic Unknown Endpoint type is not part of this count.

## Qualify an untested device

1. In an isolated test site/NetBox, add the correct device type, role, management interface and Primary IPv4. For Generic SNMP use the real model, not an unrelated MikroTik template.
2. Enable the appropriate driver only. Confirm reachability and read permissions. SNMP uptime or sysName alone does not demonstrate usable FDB or LLDP tables.
3. Run Diagnostics/targeted Trace where applicable; compare interface names, MAC/FDB mapping, VLAN context and neighbor identity against the device. Check both ends of a proposed switch link.
4. Snapshot the lab before any normal Sync (it can write inventory). Keep optional APPLY flags off until the corresponding preview/evidence is reviewed. Do not force a cable or IP transfer to work around HOLD.
5. Record model, firmware, driver, supported tables, observed limitations and test result. Missing evidence is a limitation, not a successful test.

**Sources:** installer `CATALOG.txt`, `seed_mikrotik.py`; payload `core/inventory/devices.py`, `core/drivers/registry.py`, `core/drivers/mikrotik/api.py`, `core/drivers/generic_snmp/driver.py`, `core/printers/printer_pipeline.py`, `core/discovery/wifi_sync.py`, `core/monitoring/equipment_monitor.py`. See [Discovery](discovery-engine.md), [Topology](network-topology.md) and [Safety](safety-mechanisms.md).
