# Architecture and component boundaries

Static analysis of the corrected 0.6.1 payload. SUPUS is a separate application, not a NetBox plugin. NetBox stores inventory; SUPUS collects observations and synchronizes data. Network observations are not equivalent to confirmed physical connections.

```mermaid
flowchart TD
  B[Browser] -->|HTTPS 443| N[Nginx]
  N -->|Loopback 8001| NB[NetBox Gunicorn]
  N -->|Loopback 5000 /supus/| W[SUPUS Flask]
  NB --> P[PostgreSQL]
  NB --> R[Redis]
  Q[NetBox RQ worker] --> R
  W -->|manual run| S[main.py]
  T[systemd timer] --> U[supus-sync.service]
  U --> S
  S -->|NetBox API| NB
  S --> MT[MikroTik API]
  S --> SN[SNMP]
  S --> NM[External Nmap]
  S --> WF[UniFi]
  S --> H[SUPUS runtime]
  W --> NB
  W --> H
  W --> Z[Zabbix API]
  W --> M[Live equipment polling]
```

Logical diagram, not an exhaustive call graph. Nginx listens on the selected IPv4 at 80/443; dynamic backend ports are loopback-only. SUPUS Web and Sync run as root in the pilot (no separate User= in Sync); NetBox/RQ run as netbox. This is a known security limitation, not a production recommendation.

| Service | Purpose | Initial state |
|---|---|---|
| `netbox.service` | Gunicorn API/UI, 127.0.0.1:8001 | Enabled |
| `netbox-rq.service` | RQ worker high/default/low | Enabled |
| `postgresql`, `redis-server` | NetBox storage and queues, loopback | Enabled |
| `nginx` | HTTPS, proxy, allowed subnet access | Enabled |
| `supus-web.service` | Flask, 127.0.0.1:5000 | Enabled |
| `supus-sync.service` | oneshot `main.py` | Not running |
| `supus-sync.timer` | Starts Sync, initial 15-minute interval | Disabled |

## Code layers

| Path | Responsibility |
|---|---|
| `main.py` | Normal Sync orchestration, stages and finalization |
| `core/drivers/` | Registry, detector and MikroTik / Generic SNMP collection |
| `core/discovery/` | Network profiles, Nmap, SNMP, Wi-Fi |
| `core/inventory/` | Device selection, indexes, endpoint sync, IP and offline reconciliation |
| `core/integrations/` | NetBox API, cache and synchronization; other files do not establish supported integration claims |
| `core/switching/` | Interfaces, topology, cables, phone chains, preview, safety and history |
| `core/printers/` | Printer SNMP enrichment, supplies, backup and live view |
| `core/monitoring/` | ME, topology, telemetry, Path Finder and Zabbix |
| `core/diagnostic/` | Diagnostics, Trace, module catalog and autonomous checks |
| `core/orchestration/` | Sync runner, PID/status and issues |
| `web/` | Flask routes/blueprints, Settings, guard, UI and localization |

See the [Python module index](module-index.md). Compatibility wrappers in the root of `core/` are not independent subsystems.

## Sync sequence

`main.py`: NetBox API → candidate inventory → driver collection → interfaces and observations → topology construction and conditional sync → Nmap profiles and endpoint index → Wi-Fi preparation → endpoint sync → inline/phone and preview → cables → offline reconciliation → Wi-Fi commit/uplink → printer pipeline → final synchronization and history/Change Tracking. This is a call sequence, not one atomic transaction. Stage failures may be partial. Preview does not make normal Sync read-only.

## Filesystem boundaries

- `/opt/netbox` — NetBox application; `/opt/supusAPI` — SUPUS and separate venv.
- `/opt/supusAPI/.env` — sensitive configuration; `.settings_backups` — settings backups, also sensitive.
- `/opt/supusAPI/runtime` — status.json, console.log, autotest, diagnostics, backups/printers, sync_safety/history and network_changes. Gate writes `runtime/sync_safety/gate_events.jsonl`.
- `/etc/supus-installer/tls` — certificates and keys; `/etc/systemd/system` — generated units; `/var/log/supus-clean-installer-0.6.1-*.log` — installation log.

**Security boundaries:** Web guard requires Basic credentials or a signed session for dynamic routes and checks same-origin for unsafe HTTP methods; Settings additionally checks the administrator. The legacy NetBox client disables TLS verification, although the fresh install uses loopback HTTP. Safety Gate targets specific cable operations, not global control of all changes. Modes and separate APPLY flags do not replace backups and independent acceptance.

**Sources:** `install.py:services/nginx_config/env_text`, `main.py`, `web/app.py`, `web/security_guard.py`, `web/settings_api.py`, `core/integrations/netbox.py`, `core/orchestration/sync_runner.py`, `core/switching/sync_safety_gate.py`.
