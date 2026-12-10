# Known Limitations — Pre-Beta

[Documentation](README.md) · [Baseline and acceptance](../BASELINE.md) · [Safety](safety-mechanisms.md) · [Troubleshooting](troubleshooting.md)

Applies to corrected Clean Installer 0.6.1 (9 December 2026), not a promise about later versions. Corrected Clean Installer 0.6.1: installation, access to NetBox and SUPUS, and live network inventory on a new VM accepted by the project owner on 10 December 2026. Public release authorization, live hardware regression, full security and license clearance are separate. Use only in an authorized isolated evaluation environment until those gates are closed.

## 1. Deployment and compatibility

| Area | Limitation / operational consequence |
| --- | --- |
| Installation | Fresh VM only; preflight rejects existing NetBox/SUPUS and certain existing OS configurations. No upgrade, in-place migration or automatic uninstall/rollback workflow is supplied |
| OS | Preflight allows Ubuntu 22.04 and 24.04 LTS. Successful 0.6 installation on 22.04 was previously reported; corrected 0.6.1 deployment and live inventory on a new VM accepted by the owner. The tested VM OS/version and separate reboot evidence were not supplied; 24.04 validation remains separate |
| NetBox | Fixed at 4.4.5 with no additional plugins. Other NetBox versions, plugin combinations and external deployments are not certified by this installer acceptance |
| Access | IPv4 on the selected interface and private authorized subnet; hostname requires client DNS/hosts and trusted local CA. No public Internet exposure supported by this evaluation guide |
| Dependencies | Nmap must be installed separately; missing executable blocks APPLY. The installer fetches other components; version constraints do not constitute an installed SBOM or offline installer |
| Hardware | MikroTik and Generic SNMP switch drivers only; 50 models and 730 templates are a catalog, not firmware certification. Generic agents may expose incomplete IF-MIB/FDB/LLDP data |
| Integrations | UniFi, Zabbix, printer/phone workflows depend on actual protocol/controller data and configuration; no blanket version compatibility claim. Windows DHCP helper is not an accepted active integration |

## 2. Discovery, data consistency and topology

| Area | Limitation / safeguard |
| --- | --- |
| Scan scope | IPv4 profiles, authorized networks and actual reachability; ARP/MAC evidence is limited across routed boundaries. A scan is not proof of all devices or complete physical connectivity |
| Identity | Conflicting/invalid MAC, site, protected role and conflicting IP can cause HOLD. Hostname is not sufficient evidence for identity mutation. Manual resolution may be required |
| IPAM | Staged API updates are not atomic across devices/interfaces/IP records. An earlier successful mutation can persist after later failure; compare actual ownership and fields before retry |
| Topology | Reciprocal physical LLDP required for confirmed switch links in the canonical path. Multi-host/aggregated/ambiguous ports may be held. Inferred phone–PC links are planned; Wi-Fi associations are not physical cables |
| Presence | Offline decisions depend on eligible scope, complete evidence and grace period; failed/partial discovery is not evidence that an endpoint is absent |
| Safety | ENFORCE starts enabled but the gate covers defined cable operations, not all writes. Ordinary Sync can write inventory/IPAM/interfaces/direct cables even when optional APPLY flags are off. Shadow Preview is not a global dry-run or rollback |
| Scheduling | Timer disabled initially; avoid overlapping manual/systemd tasks and allow enough time between runs. Process/state checks do not prove all races are impossible |
| Monitoring | Cached and live data differ; unknown or stale measurements are not zero. Path Finder is a bounded NetBox graph analysis, not a routing or packet test. History may be incomplete |
| Runtime settings | Editor bounds and effective Zabbix bounds differ: refresh 5–86400 vs 15–3600 s, timeout 1–600 vs 2–30 s, problem limit 1–10000 vs 1–250. Runtime clamps values; see [Integrations](integrations.md) |

**Corrected issue, not a current clean-install limitation:** the 9 December installer revision removed the empty `SUPUS_NMAP_GENERAL_NETWORKS` entry that could override `NMAP_NETWORKS`. The application payload and version stayed unchanged. New corrected installations use `NMAP_NETWORKS` normally; no manual `.env` workaround is part of first setup. Use the corrected archive hash from [Baseline](../BASELINE.md), not the earlier package with the same version number.

## 3. Security and distribution gates

These are known findings from the packaged release audit and inspected source, not a new vulnerability assessment or legal clearance.

| Item | Status and implication |
| --- | --- |
| NetBox 4.4.5 | Packaged audit identifies CVE-2026-29514 / GHSA-f249-4qx6-hg68 as affecting this baseline. Reverify upstream advisory, fixed versions and SUPUS compatibility in the separate security review before public distribution; no new advisory verification in RC5 |
| Service privilege | `supus-web.service` runs as root; `supus-sync.service` has no separate `User=`. Review least privilege, helper and restart/timer permissions before production |
| TLS | NetBox client `session.verify=False`; fresh default API is loopback HTTP. Remote HTTPS would lack certificate verification on that client path. Use trusted HTTPS for client access; never expose backend ports or disable trust checks as a workaround |
| Management protocols | RouterOS API connection and SNMP v1/v2c should stay in restricted management networks; do not assume port 8729 makes the existing driver TLS-capable. Use minimal read permissions and protected credentials |
| Secrets | `.env`, settings backups, database dump, generated credentials and CA private key are sensitive. Protect runtime reports and Git history against disclosure. No signed release is provided; SHA-256 is integrity, not publisher authentication |
| Dependencies | Full installed SBOM, current vulnerability/patch review and resolved dependency verification pending. Static source audit and isolated test deployment do not replace these |
| License | Draft SUPUS terms are not approved. Packaged third-party notices flag librouteros GPL-2.0-or-later and Nmap NPSL compatibility questions. Separate Nmap installation is a packaging decision, not a guarantee of legal clearance. Final license and distribution model require review |
| Public presentation | Confidentiality and soundtrack rights for earlier promotional media remain separate publication checks; internal demo availability does not authorize public release |

## 4. Administrative lifecycle

Settings and printer backups are partial snapshots, not a comprehensive recovery system. [Backup & Recovery](backup-recovery.md) gives a proposed administrative procedure and restore checklist; [Uninstallation](uninstallation.md) covers reversible service shutdown, SUPUS-only retirement and dedicated VM disposal. Neither a full restore nor an uninstall has been executed in this documentation revision. Preserve data and shared services; no destructive automation is provided.

## 5. Acceptance matrix

| Gate | Recorded status |
| --- | --- |
| Corrected archive and internal manifest | Verified SHA-256 and 15 listed files |
| Local installer tests | 33/33 in packaged report (historical run, not 33 live VM tests) |
| Corrected 0.6.1 GitHub download, new-VM installation and access to both interfaces | ACCEPTED by owner, 2026-12-10 |
| Live network inventory | ACCEPTED by owner, 2026-12-10 |
| 16 bilingual technical subjects | Prepared in RC5, acceptance status updated in RC6; review/approval pending |
| Post-reboot evidence, detailed identity/topology regression beyond the accepted inventory run, backup/restore/uninstall rehearsal | Not independently established by this documentation revision |
| Security and licensing | Separate acceptance pending |
| Public release | Not authorized by documentation completion |

**Sources:** corrected `install.py`, `README_RU.md`, `RELEASE_AUDIT_RU.md` and `THIRD_PARTY_NOTICES.md`, `TEST_RESULTS.txt`; `main.py`, `core/discovery/network_profiles.py`, `core/integrations/netbox.py`, `core/switching/sync_safety_gate.py`, `core/monitoring/zabbix_monitor.py`, `web/settings_api.py`; implementation references throughout this documentation. External advisory reference as recorded by the packaged audit: https://github.com/advisories/GHSA-f249-4qx6-hg68. No new advisory or license verification was performed here.
