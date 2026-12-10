# Device Identity & IPAM

[Documentation](README.md) · [Discovery](discovery-engine.md) · [Safety](safety-mechanisms.md)

Corrected 0.6.1 implementation reference. The following describes the wired endpoint writer, not every printer, phone or Wi-Fi writer.

## Identity and inventory reconciliation

`identity_mac` accepts 12 hexadecimal digits, colon-separated, hyphen-separated or Cisco dotted notation; canonical output is uppercase colon-separated. Zero and multicast/broadcast identities are rejected; locally administered unicast addresses are valid. NetBox stores the identity in `custom_fields.mac`; `cf_mac` is the REST filter name, not a second custom field. Lookup tests supported formats/cases globally and deduplicates by NetBox ID; batch lookup is optional (enabled in clean installer), with scalar fallback on empty response or error. Unexpected filter matches or multiple device IDs result in HOLD. This is not a database-wide uniqueness constraint.

`sync_endpoint` verifies MAC, configured site and allowed wired role before mutation. Switch and Wi-Fi roles are protected even if role aliases collide. Hostname is a label, never a substitute for MAC. A new hostname collision in the configured site blocks creation. For an existing verified device, a conflicting new name prevents the rename, not necessarily every metadata update. A device is created only after rechecking MAC; default role/type/site come from configuration. Initial CFs include MAC, UTC `last_seen`, state online; no IP CF is authorized by creation. The writer verifies returned identity before ensuring `Ethernet` and calling IPAM.

## IPv4 decision table

All address assignments in this path require a current unique Nmap MAC↔IP association; NetBox's historic CF IP/Primary IP cannot authorize a change. The lookup is for the exact host `/32` string, not an exhaustive search across all prefix lengths.

| Condition | Decision |
| --- | --- |
| No IP or IPv6 | No IPv4 assignment |
| Invalid IP / absent or conflicting Nmap evidence | HOLD IP write |
| Interface not owned by target device | HOLD |
| More than one exact `/32` record | HOLD (VRF ambiguity) |
| No exact record, verified evidence | Create IP object assigned to target interface |
| Existing unassigned exact record | Assign to target |
| Existing record on target interface | Verify, then reconcile Primary IPv4 and CF IP |
| Record on another interface of same device | HOLD |
| Unsupported assignment type / unresolved owner | HOLD |
| Record belongs to other device | Require extra FDB and identity checks below |

For transfer, `main.py` requires valid canonical topology, exactly one original FDB position, port name without the disallowed virtual/aggregation prefixes or separators and a position outside validated switch links. `_create_ip` additionally verifies both target and foreign device roles/site/MAC and independently resolves the foreign MAC to the same device. Duplicate MACs, protected roles and absent FDB evidence block transfer. Nmap and FDB are independent observations in this policy; FDB ranking alone is insufficient.

## Write order and partial failure

1. If required, clear the foreign Primary IPv4 only when it references the exact IP object; move that object's assignment (not delete it). On assignment failure, attempt to restore the previous Primary only if assignment is still at the old interface.
2. Re-read IPAM and verify exact address, assignment type and interface ID. Re-read target and verify its identity; abort if Primary changed unexpectedly.
3. Set target Primary IPv4 and merge CF `ip` in one device request; verify both by re-read.
4. Detach previous target Primary IP only when it remains assigned to this same interface and differs from the new IP. Do not delete the IP object.
5. Re-read previous owner; clear its CF IP only if still referring to transferred address; preserve unrelated CFs.

These are multiple REST requests, not an atomic transaction. An error after assignment may leave partial changes. Investigate Sync Issues and actual NetBox records; do not assume HOLD on a later stage means no preceding writes.

## Presence and offline reconciliation

Positive observations belong to endpoint reconciliation. `mark_offline_devices` requires a complete nonempty Nmap report matching requested networks, valid seen IP/MAC evidence, canonical topology/FDB and a supplied Wi-Fi ownership set. Only subnets with positive MAC evidence qualify for negative presence. Scope is configured endpoint site and endpoint role; protects currently observed or held MACs including raw FDB and Wi-Fi. A candidate needs CF IP and Primary IPv4 equal, within verified coverage, not observed even as IP-only, unique current MAC identity, timezone-aware nonfuture `last_seen` at least 30 minutes old. Device is re-read and conditions checked again. The operation updates CF `state=offline`, not device status, IP assignment or cable deletion.

## Verification cases

Use an isolated NetBox catalog with synthetic identities. Check invalid MAC; same MAC in two formats across two device IDs; matching hostname with a different MAC; cross-site match; protected role; current unique Nmap observation; conflicting Nmap pairs; same-device different interface; occupied IPv4 with/without unique FDB; two exact records; partial scan; offline grace boundary. Record device IDs, before/after fields and Sync Issues; do not use production transfers as a test.

Relevant source: `core/identity_mac.py`, `core/identity_lookup.py`, `core/integrations/netbox_sync.py` (`sync_endpoint`, `find_device_by_mac`, `create_endpoint`, `_create_ip`, `update_endpoint`), `main.py` (`_supus_ip_evidence`), `core/inventory/offline.py`, `tests/test_identity_ipam_safety.py`. The included test source is evidence of intended coverage, not a new execution result.
