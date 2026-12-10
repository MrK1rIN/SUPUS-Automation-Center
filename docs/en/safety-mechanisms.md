# Safety Mechanisms

[Documentation](README.md) · [Identity & IPAM](device-identity-ipam.md) · [Topology](network-topology.md) · [First setup](first-setup.md)

Corrected 0.6.1 implementation reference. Safety mechanisms reduce specific mutation risks. They do not guarantee security, global read-only execution or transactional rollback.

## 1. Clean-install controls and their scope

| Control | Initial value | Actual boundary |
| --- | --- | --- |
| `SUPUS_DRIVER_MIKROTIK_ENABLED`, `SUPUS_GENERIC_SNMP_ENABLED` | false | Switch polling driver permission |
| `NMAP_ENABLED` | false | Nmap stage only |
| `SUPUS_SYNC_SAFETY_GATE_MODE` | enforce | Endpoint and phone cable policy |
| `SUPUS_SYNC_PREVIEW_ENABLED` | true | Read-only shadow preview, not global dry-run |
| `SUPUS_TOPOLOGY_SYNC_ENABLED` | false | Switch topology cable writes; required for AP uplink apply |
| `SUPUS_PHONE_TOPOLOGY_APPLY`, `SUPUS_PHONE_PC_CABLE_APPLY` | false | Phone path and inferred PC cable writes |
| `SUPUS_PHONE_DIRECT_CABLE_MIGRATE_APPLY` | false | Optional existing-cable migration, also subject to MOVE gate |
| `SUPUS_INLINE_PHONE_INVENTORY_APPLY`, `SUPUS_INLINE_PORT_FIELDS_APPLY`, `SUPUS_INLINE_PHONE_RENAME_APPLY` | false | Separate inline phone mutations |
| `SUPUS_WIFI_SYNC_ENABLED`, `SUPUS_WIFI_SYNC_APPLY`, `SUPUS_WIFI_UPLINK_APPLY` | false | Controller collection, inventory apply, uplink apply |
| `SUPUS_PRINTER_SYNC_ENABLED`, `SUPUS_PRINTER_SYNC_APPLY` | false | Printer pipeline and its apply |
| `SUPUS_PROFILE_NEW_DEVICE_ROLE_MODE` | off | Profile-based selection of new device role |
| `SUPUS_AUTO_UPDATE_DEVICE_ROLES` | false | Automatic role updates where supported |

Source for initial values: installer `install.py`; see [configuration reference](configuration.md). Runtime fallbacks may differ. Even with topology/phone/Wi-Fi/printer apply off, enabled drivers can reconcile switch interfaces and the wired endpoint path can create/update devices, IPs, interfaces and direct cables. The configured endpoint site is not a global discovery ACL. Use an isolated NetBox for write tests, not an assumed global dry-run.

## 2. Endpoint/phone safety gate

`core/switching/sync_safety_gate.py` recognizes `direct_endpoint`, `phone_uplink`, `phone_pc` for CREATE. Mandatory live checks apply in every mode: re-read terminations and device identities; verify ownership, names, site, expected roles/MACs, global uniqueness, physical interface policy, occupancy and required evidence. NetBox termination constraints remain the final concurrency protection. The gate itself does not mutate NetBox.

| Mode | CREATE | MOVE / DELETE | Logging |
| --- | --- | --- | --- |
| off | Mandatory checks; deny failed checks | Legacy caller policy | Not normal JSONL audit |
| audit | Mandatory checks; deny failed checks | Records HOLD but returns permission to caller; other caller checks still apply | JSONL |
| enforce | Mandatory checks; deny failed checks | Denied | JSONL; logging failure denies decision |
| invalid | Denied | Denied | Error reported |

The MOVE/DELETE distinction describes the gate return value, not a promise that any caller implements deletion. Stale endpoint cleanup is disabled. Gate settings prefer `.env` when present. Scope is limited to call sites, not every cable, IPAM or device writer. The switch-to-switch and Wi-Fi uplink writers have their own checks. Do not downgrade gate mode merely to resolve a HOLD.

## 3. Shadow preview and audit artifacts

`run_shadow_preview` is a read-only analysis within ordinary Sync. It reads a bounded NetBox snapshot of devices, interfaces and cables; clean initial caps are 2500/12500/6000. It reports decisions without authorizing apply, delete or move. Report path relative to `/opt/supusAPI`: `runtime/sync_safety/latest.json`. Gate decisions: `runtime/sync_safety/gate_events.jsonl` in audit/enforce modes. Preview failure is reported but does not stop ordinary cable processing. Preview and actual writer are not interchangeable decision engines.

Read-only local inspection (authorized administrator; output can contain inventory data):

```bash
sudo test -f /opt/supusAPI/runtime/sync_safety/latest.json
sudo python3 -m json.tool /opt/supusAPI/runtime/sync_safety/latest.json
sudo tail -n 30 /opt/supusAPI/runtime/sync_safety/gate_events.jsonl
```

Files may not exist before a relevant run. Do not publish raw diagnostic reports without sanitization. Use Sync Issues, run history, MultiHost and Change Tracking to correlate outcomes with device and port identity. A completed Sync can contain per-device failures or HOLD decisions.

## 4. Residual risk and required checks

- Wired IPAM uses staged re-reads, not a database transaction; assignment may partially succeed before a later verification fails. Check actual records before retry.
- NetBox client sets `session.verify=False`. The default installer URL is loopback HTTP; for a remote HTTPS deployment this implementation does not validate server identity. Treat as a separate security review item.
- API token permissions, network reachability, service privileges and authorization boundaries require final review. The installer supplies a separate diagnostic token; do not infer every diagnostic or writer is globally read-only from that alone.
- Negative presence checks require a complete scan and protected identity context; `state=offline` is not physical removal. Preserve existing cabling.
- Before enabling schedules, confirm first manual Sync, compare actual writes, review conflicts and back up the isolated system. A static review cannot substitute for concurrency, reboot, device and deployment tests.

## 5. Acceptance checklist (proposed, not executed here)

Check that ordinary Sync writes only to the intended test catalog; invalid MAC and duplicate identity cause HOLD; occupied cable is retained; missing topology blocks endpoint cable stage; a partial Nmap report cannot mark offline; failed live read denies cable CREATE; ENFORCE denies phone migration; shadow preview remains nonmutating; invalid gate mode denies actions. Record actual before/after state and run ID. Deployment and live inventory acceptance was recorded by the owner on 2026-12-10 and is not reopened here; the detailed safety regression scenarios above are separate.

Sources: `install.py`; `main.py`; `core/switching/sync_safety_gate.py` (`allow`, `_live_assessment`); `core/switching/sync_preview.py` (`run_shadow_preview`, `_snapshot`); `core/sync_endpoint_cables.py` (`remove_stale_endpoint_cables`); `core/integrations/netbox.py`; `core/integrations/netbox_sync.py`; `core/inventory/offline.py`; `core/switching/phone_topology.py`; `core/discovery/wifi_uplink.py`.
