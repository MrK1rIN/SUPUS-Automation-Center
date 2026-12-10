# Network Topology

[Documentation](README.md) · [Discovery](discovery-engine.md) · [Safety](safety-mechanisms.md)

Corrected 0.6.1 static reference. Distinguish observed network adjacency, inferred endpoint location and a persisted NetBox cable. They are not interchangeable.

## 1. Canonical switch links

The main pipeline collects snapshots for supported enabled drivers. Missing snapshots or failed topology normalization block the map. A single valid standalone snapshot with zero links can be ready; several snapshots with zero accepted links cannot. This readiness check is not proof that all physical links have been found.

`analyze_topology` resolves remote identity through an unambiguous inventory index and resolves local/remote physical interfaces. Explicitly nonphysical interfaces and known logical kinds/IF types are excluded. Self-observations, unknown identities and unresolved ports do not become links. The same edge must be observed from both devices. At least one end must have exactly one observed peer; competing accepted edges using the same port are rejected. The result contains link records and rejection statistics; `build_topology` supplies the links to the main pipeline.

| Observation | Result |
| --- | --- |
| Mutual A:p ↔ B:q with unique/selective evidence | Candidate for validated map |
| One-direction LLDP | Rejected as unilateral |
| Unknown or ambiguous remote name | Unresolved; no link |
| Both ends report several distinct peers | Rejected as nonselective |
| Two reciprocal edges compete for a port | Port conflict; neither accepted |
| Virtual interface | Not a physical termination |

`SUPUS_TOPOLOGY_SYNC_ENABLED=false` is the clean-install default. The switch cable writer checks both interfaces; only free ends can receive a new cable. Existing matching or conflicting cables are retained. The topology flag controls this stage and is also required for Wi-Fi uplink apply, not a global cable or inventory write switch. Bond analysis groups discovered links but does not authorize cabling a logical aggregation interface.

## 2. Direct endpoint cables and MultiHost

`sync_endpoint_cables` requires topology readiness. It excludes validated switch-link ports, propagates identity HOLD across endpoint/FDB/LLDP context and constructs its FDB index from raw observations, not the filtered endpoint list. A direct physical candidate needs unique matching learned MAC evidence, no conflicting LLDP ownership, verified target identity and free ends. The ordinary endpoint termination is `Ethernet`. MultiHost is a report of observed ambiguity; a ranked or selected client does not by itself permit a cable. Existing matching cables are retained; occupied or unresolved ends yield conflicts. Stale endpoint cable cleanup is explicitly disabled in this version. No deletion based solely on filtered presence.

## 3. IP phones and downstream PCs

Telephone capability alone is not sufficient to authorize a role change. The dual-port inference path explicitly recognizes Yealink SIP-T31G (including T31G name variations). Phone uplink targets `LAN`; downstream PC uses phone `PC` ↔ endpoint `Ethernet`. A downstream physical cable cannot be proved by LLDP alone; unique FDB client evidence, role/site and MAC checks are required. The inferred phone-PC cable is saved as `planned`, not as a verified connected cable. `SUPUS_PHONE_TOPOLOGY_APPLY` and `SUPUS_PHONE_PC_CABLE_APPLY` default to false. Inline phone inventory has separate flags. Do not equate every phone detected by LLDP with a supported dual-port model.

Existing direct switch-to-workstation cable migration is a distinct optional path (`SUPUS_PHONE_DIRECT_CABLE_MIGRATE_APPLY`, mode and ID controls). It revalidates the plan and uses the safety gate MOVE decision before PATCH of the existing cable termination, preserving its ID; records a recovery journal before mutation. Clean installer uses false/manual and empty IDs. ENFORCE denies this move. This is not a routine workaround for ambiguous topology.

## 4. Wi-Fi topology

Controller client association is not a physical cable. Wi-Fi-owned clients are excluded from the wired cable writer. Uplink prepare uses current observations and supplies AP guard records to the endpoint identity HOLD scope. The AP uplink writer is separate: `SUPUS_WIFI_SYNC_APPLY`, `SUPUS_TOPOLOGY_SYNC_ENABLED`, and `SUPUS_WIFI_UPLINK_APPLY` must permit apply after preparation. It resolves configured sites/roles, verifies physical interfaces and occupied/marked-connected ends, re-reads both terminations before creating a `connected` cable labeled `SUPUS-WIFI-UPLINK`. Existing exact connected cable can be recognized; conflicting connections must not be rewritten. Clients remain associations, not wired endpoints on the AP's switchport. All Wi-Fi write flags are off on clean install.

## 5. Operator reconciliation

When topology is incomplete, inspect collection errors and LLDP port names on both switches. For an occupied port, inspect the existing cable ID and both endpoints in NetBox, compare with current raw FDB/LLDP and controller data, then reconcile manually after confirming actual wiring. Do not turn off ENFORCE to make a conflict disappear. Planned phone-PC links must be distinguished from connected physical links. Use the existing topology and MultiHost views for analysis, not as evidence that the underlying wiring has been physically inspected.

Source anchors: `main.py` (topology build and cable order); `core/switching/topology.py` (`analyze_topology`, `build_topology`); `core/switching/sync_topology.py`; `core/switching/bond.py`; `core/sync_endpoint_cables.py`; `core/switching/sync_cables.py` (`ensure_cable`); `core/switching/phone_fdb.py`, `phone_topology.py`; `core/discovery/wifi_uplink.py` (`prepare`, `finish`, `process_candidate`).
