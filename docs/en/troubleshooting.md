# Troubleshooting

Corrected Clean Installer 0.6.1. Start with read-only checks. Use an isolated evaluation environment; no automatic recovery of previous NetBox mutations is assumed. Do not reset runtime, force APPLY or bypass authentication/TLS to make a symptom disappear.

## 1. Identify the failing layer

```bash
systemctl is-active postgresql redis-server netbox netbox-rq nginx supus-web
sudo nginx -t
sudo ss -ltnp
sudo journalctl -u supus-web.service -u netbox.service -n 100 --no-pager
command -v nmap snmpget snmpwalk snmpgetnext
nmap --version
```

Commands inspect the local system and do not write NetBox. Do not publish unredacted output. Check nginx listener 80/443 and loopback backends 5000 (SUPUS), 8001 (NetBox); DB/Redis are not public services. Check the client DNS/hosts record and trusted CA. Use the correct HTTPS path `/supus/` for SUPUS and `/` for NetBox.

| Symptom | Check | Resolution / stop condition |
| --- | --- | --- |
| PREVIEW integrity failure | Matching external SHA-256, internal SHA256SUMS; exact corrected archive | Re-obtain correct files; do not APPLY corrupted package |
| Preflight existing installation | Log reports existing path/service | Restore clean VM snapshot or use a new VM; do not delete existing installation |
| APPLY failed midway | Last installer stage and protected `/var/log/supus-clean-installer-0.6.1-*.log` | Preserve evidence; no blind re-run over partial install |
| IP URL works, hostname fails | DNS/hosts, hostname certificate SAN, `.local` mDNS | Correct name resolution and trust; no insecure certificate bypass |
| 502/503 from nginx | Backend service status and journal; listener address | Restore failing service after identifying cause; do not expose backend port |
| 401 in unauthenticated direct SUPUS test | Expected authentication challenge | Do not disable guard. If authenticated UI fails, check correct separate SUPUS login/session |
| 403 on POST | Same-origin/session, admin permission and proxy URL | Re-authenticate via correct HTTPS origin; inspect guard messages |
| NetBox API error | Local NetBox service; configured API origin, token scope, diagnostic vs inventory token | Fix specific permission/availability issue; do not grant indiscriminate superuser access |
| Missing Nmap/SNMP executables | command -v, installer/external prerequisites | Install Nmap separately; repair authorized package dependencies, never copy binaries from unknown sources |

## 2. Discovery and data reconciliation

| Symptom | Evidence to examine | Next action |
| --- | --- | --- |
| Switch not selected | Device type, manufacturer/role, Primary IPv4, configured switch roles and enabled driver | Correct inventory/driver selection; do not add arbitrary endpoints as switches |
| MikroTik API unavailable | Nmap standard port precheck 8728/8729, configured actual port, ACL and credentials | Validate both precheck and configured connection; 8729 alone is not TLS support |
| SNMP sysName works but ports/clients missing | IF-MIB, bridge-port mapping, FDB/VLAN and LLDP availability | Agent-specific read views and table support; validate on actual device |
| Nmap finds nothing | Enabled flag, configured IPv4 profiles, scan errors, reachability and L2 visibility | Set authorized `NMAP_NETWORKS` through UI; check target syntax and scope; no broad scan as workaround |
| Printer missing | Explicit printer profile, unique alive Nmap MAC/IP, endpoint index, community, supplies subtree | Review candidate counters; check printer stage preview; no role force |
| AP missing or stale clients | HTTPS origin, controller mode, site identifier, credentials, CA, response lists and timestamps | Correct controller settings; review Wi-Fi report; separate live ME and Sync flags |
| Device not updated / HOLD | Exact MAC, existing owner, role, site, multiple candidates, fresh evidence | Resolve actual data conflicts; do not bypass gate or rename/reassign by hostname alone |
| IP conflict or mismatched Primary | NetBox interface ownership, duplicate IP/MAC, Nmap and FDB evidence | Use [Identity & IPAM](device-identity-ipam.md); manually verify authoritative owner before changes |
| Cable not created | Existing terminations, physical port mapping, reciprocal LLDP, MultiHost, gate and APPLY | Use [Network Topology](network-topology.md); retain ambiguity if physical evidence is absent |
| Phone PC cable is planned | Inferred FDB association | Expected behavior; verify physically before treating as connected |
| Endpoint still online/offline unexpected | Eligible role/site, scan completeness, last observation and grace period | Do not infer absence from a failed scan; review [Safety](safety-mechanisms.md) |

Optional targeted network probes (only for a single owned/authorized test device; replace placeholder):

```bash
nmap -Pn -p 8728,8729 --open <TEST_IPV4>
```

For SNMP use the already authorized test credential and management interface, with the appropriate version; do not paste communities into shared shell logs or support reports. An SNMP response is not proof of correct mapping. Do not use blanket firewall disable or enable write access on network devices to make discovery work.

## 3. UI, synchronization and monitoring

| Symptom | Interpretation / action |
| --- | --- |
| Run reports already running / HTTP 409 | Check active process, UI status, systemd service and timer; do not launch another instance |
| Browser closes while Sync runs | Server process may continue; reconnect and inspect history/status before further action |
| Sync stopped | Completed changes may persist. Disable future scheduling if incident ongoing, preserve log/history, inspect NetBox differences before rerun |
| Console missing or incomplete | Manual run log is truncated on start; UI returns only last 300 lines. Scheduled run output may be in journal |
| Timer inactive | Expected when disabled. Check configured timer/service and next run, not only is-active |
| Trace busy/slow | Check actual status/result and trace console, target specificity and bounded timeouts. Avoid clearing runtime files |
| Module syntax/check failed | Inspect report for exact module/check; compare clean payload hashes. No editing application files to silence errors |
| Automated Tests pass but live failure | Static/synthetic results do not prove live compatibility; isolate real target and protocol |
| ME port rate unavailable | Need consecutive valid samples; first poll/counter reset/timeout can be unknown. Review polling interval and reachability |
| Path Finder incomplete | Missing/stale stored cabling or graph bounds; not a route or packet test. Verify NetBox and physical evidence |
| Zabbix empty or error | Full `/api_jsonrpc.php` URL, TLS CA, read token, group IDs and severity/limit, active/recent/history selection; compare Zabbix itself |

## 4. Collect an incident report

1. Record installer 0.6.1 corrected SHA-256 (see [baseline](../BASELINE.md)), OS version, relevant driver/model/firmware and run timestamp/time zone.
2. Record expected vs actual behavior and exact stage, diagnostic/Trace run ID, relevant HOLD reason or exception. Include only sanitized minimal excerpts and whether optional APPLY and schedule were enabled.
3. Keep local evidence: runtime console/status, history, gate events, relevant Wi-Fi or printer report and service journal. Preserve snapshots before any rollback investigation. Do not publish `.env`, credentials file, tokens, cookies, TLS private keys, internal IP/MACs/hostnames or raw production topology.
4. If potential erroneous writes occurred, stop further scheduling via supported controls, let active operations finish or stop them when necessary, and assess completed writes. Reconcile from known-good evidence; no promise of automatic rollback. Escalate unresolved identity, IPAM or cable conflicts before enabling writes again.

**Sources:** installer `install.py`, `verify_clean.py`; `web/security_guard.py`, `web/app.py`, `web/settings_api.py`, `core/orchestration/sync_runner.py`, `core/diagnostic/system.py`, `core/diagnostic/service.py`, `core/discovery/nmap_check.py`, `core/drivers/generic_snmp/driver.py`, `core/printers/printer_pipeline.py`, `core/discovery/wifi_sync.py`, `core/monitoring/zabbix_monitor.py`, `core/monitoring/network_pathfinder.py`, `core/switching/sync_history.py`. This is a source-based troubleshooting guide, not a record of reproduced incidents.
