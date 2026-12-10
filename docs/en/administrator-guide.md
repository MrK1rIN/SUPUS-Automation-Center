# Administrator guide

Corrected Clean Installer 0.6.1: installation, access to NetBox and SUPUS, and live network inventory on a new VM accepted by the project owner on 10 December 2026. This is an isolated Pre-Beta evaluation guide. Complete [first setup](first-setup.md), keep authorized access only, and review [safety](safety-mechanisms.md) before changes.

## Operating workflow

| Frequency | Action | Acceptance criterion |
| --- | --- | --- |
| Before a manual run | Review settings, inventory, scope, optional APPLY flags, timer and existing processes; create a recoverable lab snapshot | No unintended network/NetBox targets; no concurrent run |
| During Sync | Observe stage, console, progress and warnings | No unreviewed partial collection, identity or cable errors |
| After Sync | Review run history, Network Changes and Inventory Problems; compare NetBox with equipment | Expected changes only; HOLD investigated, not forcibly bypassed |
| Before enabling scheduler | Accept manual results; set interval greater than typical run time with margin | No overlapping runs; timer and service status checked |
| Before maintenance | Disable schedule, finish active Sync/Trace, preserve logs and configuration/DB snapshot | No active writers before restart or maintenance |

Use the SUPUS UI for normal operations, not direct invocation of main.py. Manual Run calls `/run` (POST); the runner checks for a process and launches `/opt/supusAPI/venv/bin/python3.12 -u /opt/supusAPI/main.py`, redirecting stdout/stderr to `runtime/console.log` (truncated on a new manual start). `/stop` sends SIGTERM to matching synchronization process groups. Stopping is not transaction rollback; earlier NetBox writes may persist. Do not start a second run merely because a browser is slow. The UI console returns the last 300 lines, not a complete archive. A scheduled run uses the systemd oneshot service and may require the journal for its output.

## Settings and scheduler

Save in Settings; preserve existing secrets by leaving secret fields blank where supported. Changes other than language can require a restart. Restart SUPUS Web only when no Sync/Trace is active and verify availability afterwards. Restart is not a synchronization. Use Scheduler in Settings rather than editing timer units manually; accepted interval 5–10080 minutes, initial 15 minutes and disabled. A scheduled run uses `supus-sync.timer` → `supus-sync.service`. Do not assume process checks eliminate every possible scheduling race. Leave scheduler disabled until first Sync has been checked.

Read-only shell inspection on the server:

```bash
systemctl is-active supus-web netbox netbox-rq nginx postgresql redis-server
systemctl status supus-sync.timer supus-sync.service --no-pager
systemctl list-timers --all supus-sync.timer
sudo journalctl -u supus-web.service -u supus-sync.service -n 100 --no-pager
```

A disabled/inactive timer is expected if scheduling was intentionally disabled; an inactive oneshot after completion is not by itself a failure. Never expose raw logs or secrets in a public issue.

## Monitor Equipment (ME)

- Catalog comes from NetBox; backend cache is 30 s. Categories all, switch, printer, access point. AP client associations are shown under APs, not necessarily as independent equipment cards. Device detail depends on model/role and available observations.
- Switch details distinguish catalog interface state from live SNMP/RouterOS measurements. Port rate/error/discard deltas require a valid previous sample; initial poll or counter reset can have no rate. Default ME poll interval 30 s, timeout 2 s, retries 1; thresholds warning 70%, critical 90%, error and discard 10. These are fresh settings, not all code fallbacks. Do not interpret unknown as zero load.
- Printer card uses saved inventory and supplies, with a separate live printer endpoint. Review last poll, source and missing values rather than treating stored consumables as real-time.
- AP catalog uses stored inventory; controller live polling is independently enabled by `SUPUS_ME_WIFI_LIVE_ENABLED`. Inspect associations and freshness; a Wi-Fi association is not a cable.
- Zabbix Monitor shows filtered read-only problems; see [integrations](integrations.md).

## Network topology and Path Finder

Use topology to inspect stored/derived relationships, not to certify the physical network. Distinguish LLDP-confirmed links, planned/inferred phone links, multi-host ports and logical wireless edges. Path Finder resolves a source by query or ID, optionally a destination, and reads NetBox cabling graph; it does not calculate IP routing, firewall reachability or packet forwarding. Indexed graph cache TTL 75 seconds; implementation limits include 25 path hops, 40 devices, 350 cables, 1500 graph interfaces and a 23 s trace budget. Optional live evidence is bounded (up to 8 devices, 6.5 s budget); unknown/partial result is not disconnection proof. See [topology](network-topology.md).

## Diagnostics, Trace and Automated Tests

Diagnostics (POST `/diagnostics`) aggregates environment, runtime, services, modules, access and subsystem checks. A successful check may mean static contract validation or synthetic functional checks, not a real switch connection. Disabled optional components and intentionally disabled timer must be interpreted in context. Trace has separate start/status/result/console/stop operations; use a specific test target, review evidence and reasons before changing inventory. The diagnostic token is intended for read-only access. Diagnostics can make network reads/probes; not an authorization to scan arbitrary systems. Automated Tests are a separate settings tool: choose catalog categories, run, review status/report and coverage labels (static/synthetic etc.). They do not replace VM installation, physical equipment, security or production acceptance.

## History and evidence retention

History, Network Changes and Inventory Problems are derived from recorded run artifacts; missing history does not prove that no changes occurred. Keep history enabled for change tracking. Preserve run ID, timestamp/time zone, stage, scope (redacted), configuration change and outcome when investigating. Relevant local artifacts under `/opt/supusAPI`:

| Relative path | Purpose |
| --- | --- |
| `runtime/status.json` | current process/stage state |
| `runtime/console.log` | last manual run console |
| `runtime/diagnostics/` | trace state and results |
| `runtime/autotest/` | automated test jobs/reports |
| `runtime/sync_safety/latest.json` | last safety preview |
| `runtime/sync_safety/gate_events.jsonl` | safety decisions where logging enabled |
| `runtime/sync_safety/history/` | run history, issues |
| `runtime/sync_safety/network_changes/` | per-run network change records |
| `runtime/wifi_inventory.json` | Wi-Fi collection report when available |
| `runtime/backups/printers/` | printer-related backups; not a full DB backup |

Retain securely. Do not manually clear PID/status/history files to fix a busy display, delete records to hide errors, or run unreviewed tools from the payload. See [Backup & Recovery](backup-recovery.md) and [Uninstallation](uninstallation.md) for proposed procedures; live restore and removal validation remain separate. For symptoms see [Troubleshooting](troubleshooting.md).

**Sources:** `web/app.py`, `web/settings_api.py`, `web/service_restart_api.py`, `web/supus_autotest_api.py`, `web/supus_autotest_worker.py`, `web/sync_history_api.py`, `core/orchestration/sync_runner.py`, `core/monitoring/equipment_monitor.py`, `core/monitoring/equipment_port_traffic.py`, `core/monitoring/network_pathfinder.py`, `core/diagnostic/system.py`, `core/diagnostic/service.py`, `core/switching/sync_history.py`, `core/switching/network_change_history.py`, installer `runtime_init.py`, `install.py`.
