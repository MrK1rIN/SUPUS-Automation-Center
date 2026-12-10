# Discovery Engine

[Documentation](README.md) · [Configuration](configuration.md) · [Identity & IPAM](device-identity-ipam.md) · [Topology](network-topology.md)

Baseline: corrected Clean Installer 0.6.1. Static implementation reference; the owner accepted deployment and live network inventory on 2026-12-10. This guide describes implementation, not the detailed run log of that test.

## 1. Discovery stages and write boundary

```mermaid
flowchart TD
  A[NetBox inventory and driver selection] --> B[Switch collection]
  B --> C[Interface reconciliation]
  B --> D[Canonical topology validation]
  D --> E[Optional switch cable writes]
  D --> F[Network profiles and Nmap]
  F --> G[FDB and Nmap endpoint correlation]
  G --> H[Infrastructure exclusion and profile annotation]
  H --> I[Wi-Fi prepare and uplink guard]
  I --> J[Wired device and IPAM reconciliation]
  J --> K[Endpoint cable processing]
  K --> L[Offline reconciliation]
  L --> M[Wi-Fi commit and uplink finish]
  M --> N[Optional printer pipeline]
  N --> O[History and Change Tracking]
```

This diagram follows the active calls in `main.py`, not commented legacy calls. Interface and inventory writes are part of ordinary Sync; disabling topology writes does not make the entire run read-only.

## 2. Infrastructure inventory and drivers

`discover_switches()` reads the NetBox device catalog (`dcim.devices.all()`). A candidate needs Primary IPv4 and recognized network vendor metadata or a matching network role. Vendor recognition is not equivalent to support. Native driver selection precedes Generic SNMP fallback; fallback requires a network role, a registered driver and `SUPUS_GENERIC_SNMP_ENABLED`. A disabled native driver is skipped, not automatically replaced by SNMP. Initial inventory traversal is not a site-restricted poll; review all candidates before enabling drivers. When nonempty, `SUPUS_SWITCH_ROLES` replaces default role hints with exact case-insensitive role name/slug matching; recognized vendors remain independent candidates. See [settings](configuration.md) for precise defaults.

| Source | Purpose | Limit |
| --- | --- | --- |
| MikroTik RouterOS API | System, interfaces, management addresses, LLDP, bridge hosts, ARP, DHCP leases | Supported native driver; credentials and access must be supplied |
| Generic SNMP | Normalized network observations through supported capabilities | MIB coverage and names vary by device; not full native multivendor support |
| Nmap | Current IPv4/MAC/hostname observations | MAC visibility depends on network adjacency and scan conditions |
| SNMP hostname probe | Missing hostname enrichment | Failure is a warning; not new identity evidence |
| UniFi controller | AP/client association via separate Wi-Fi pipeline | Separate ownership and apply controls |

`process_switch` collects with `strict=False`, so a section error can coexist with other data. Connection failure skips the device. Canonical topology blocks on missing snapshots, connect/interfaces/LLDP errors, empty interface inventory or normalization failure. MikroTik opts into legacy interface reconciliation; canonical interface writes check the interface section independently of LLDP. Do not equate an individual completed stage with complete evidence.

## 3. Network profiles

| Profile | Setting in corrected clean installation |
| --- | --- |
| General | `NMAP_NETWORKS` |
| Printer | `SUPUS_NMAP_PRINTER_NETWORKS` |
| VoIP | `SUPUS_NMAP_VOIP_NETWORKS` |
| Wi-Fi | `SUPUS_NMAP_WIFI_NETWORKS` |

Use comma-separated IPv4 CIDRs, individual addresses or inclusive address ranges. Examples for documentation only: `192.0.2.0/25,198.51.100.10,203.0.113.20-203.0.113.30`. CIDRs are parsed strictly; an entry broader than /16 is rejected. Identical CIDRs assigned to different profiles are rejected; longest prefix wins for nested profiles. The scan list collapses overlapping/adjacent ranges (the per-entry /16 check is not a global scan-size cap). Profiles annotate endpoints; they are not ACLs or VRF boundaries. Role selection for newly created endpoints defaults to `off`; `trusted_subnet` is optional and still subject to identity/role checks. An internal compatibility key takes precedence if manually supplied; use the supported general network field in the corrected installer.

## 4. Nmap execution and report contract

`NMAP_ENABLED=true` enables discovery; clean installer sets it false. Nmap is an externally installed dependency. The subprocess argument list is `nmap -sn -PR -oX - <subnet>` (no port scan), with a 600-second timeout per invocation. It checks exit code, XML root `nmaprun` and finished status `success`. Only up hosts with both IP and MAC enter `hosts`; all up IPv4 observations enter `observed_ipv4`, including hosts without MAC. This distinction matters for negative presence.

`SUPUS_NMAP_WORKERS` accepts 1–4, `SUPUS_SNMP_HOSTNAME_WORKERS` 1–16; invalid values fall back to 1. Initial values are 2 and 8. Invalid or overlapping parallel scan ranges force serial Nmap execution; output order follows input order. Missing hostnames are queried by SNMP; no hostname is required for MAC identity.

Report fields: `hosts`, `observed_ipv4`, `complete`, `subnets`, `successful_subnets`, `failed_subnets`. A complete report requires nonempty requested scope and all subnets successful. Partial data can still contribute positive evidence; it must not be used to infer absence. Logs include `NMAP OK`, `NMAP FAILED`, worker counts and timings. Do not infer universal L3 MAC visibility from an up response.

## 5. Endpoint correlation

The active `build_endpoint_index` implementation keys records by validated MAC; ignores local FDB entries; records all distinct switch/port positions before ranking. Port score: ether 300, bond 200, sfp 100, other 0. If ether observations exist they take priority; a selected location is a candidate, not physical proof. `_supus_fdb_unique` is true only for exactly one distinct switch/port position before ranking. Nmap augments IP and hostname by MAC and can add devices without a known switch/port. FDB-only records can have `ip=None`. Both are positive presence observations. The main pipeline independently computes MAC/IP uniqueness across all Nmap records before writing IPAM.

`exclude_infrastructure_endpoints` removes registered management IPs and MACs observed at those IPs. An empty infrastructure inventory raises an error rather than permitting an unguarded wired endpoint run. Wi-Fi-owned MACs are skipped by the wired writer and filtered from cable candidates; AP uplink guards are retained as identity evidence. See [identity](device-identity-ipam.md) and [topology](network-topology.md).

## 6. Operational checks

| Symptom | Check before changing settings |
| --- | --- |
| No switch candidate | Primary IPv4, device type/manufacturer/platform, role; then driver permission |
| No Nmap hosts | Nmap installed separately; enable discovery; authorized ranges; local MAC visibility; XML/exit errors |
| IP missing despite FDB | A current unique Nmap IP/MAC observation is needed |
| Topology unavailable | Inspect failed collection sections and normalized interfaces/LLDP; no cable writes on incomplete canonical map |
| Device not marked offline | Check complete scope, FDB/Wi-Fi protection, IP agreement and grace period; do not delete cables as a workaround |

Source anchors (paths relative to installed application): `main.py` (active orchestration); `core/inventory/devices.py` (`discover_switches`, `exclude_infrastructure_endpoints`); `core/drivers/registry.py`; `core/orchestration/pipeline.py`; `core/discovery/network_profiles.py` (`from_environment`, `NetworkProfiles`); `core/discovery/ip_discovery.py` (`run_nmap_arp_scan`); `core/inventory/endpoint_index.py` (last definition of `build_endpoint_index`).
