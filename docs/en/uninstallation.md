# Uninstallation guide

[Documentation](README.md) · [Backup & Recovery](backup-recovery.md) · [Known limitations](known-limitations.md)

Clean Installer 0.6.1 is intended for a fresh isolated VM and does not provide an automatic uninstall or destructive rollback command. This is a conservative administrative procedure, not a tested uninstaller. NetBox data and shared OS components are not disposable SUPUS files.

## 1. Choose the removal scope

| Goal | Procedure |
| --- | --- |
| Pause automation | Disable the timer and stop new manual runs; leave SUPUS and NetBox installed |
| Retire SUPUS but preserve NetBox | Back up both; disable SUPUS services, remove its routes/helper/units and revoke only SUPUS access after validation; retain NetBox database and services |
| Remove the entire dedicated evaluation VM | Export needed data, verify recovery, shut down and retire VM through the hypervisor; pre-install snapshot is preferred for a clean rollback |
| Failed APPLY | Preserve logs/credentials and revert the clean VM snapshot or create a fresh VM; do not manually delete only `/opt/netbox` and repeat APPLY |

Do not use these procedures to uninstall an unrelated existing NetBox or a shared database server. No purge command is supplied for PostgreSQL, Redis, Nginx, Python or Nmap.

## 2. Pre-removal checklist and reversible pause

1. Confirm which instance, users, databases, network clients and services depend on SUPUS/NetBox. Schedule downtime. Create and validate the protected backup described in [Backup & Recovery](backup-recovery.md). Record the baseline, final inventory, service state and credentials to revoke.
2. Prevent new operator/API requests to SUPUS; disable its Scheduler from Settings. Wait for active manual and systemd Sync, Trace, tests and transient restart jobs to finish; inspect process state and logs. A Stop is not a rollback. Do not proceed if a writer remains or a shared service cannot be identified.
3. On the dedicated installer VM, use the following administrative commands for the reversible service shutdown only. Run after the preceding checks. Do not stop NetBox or its dependencies for SUPUS-only retirement.

```bash
sudo systemctl disable --now supus-sync.timer
systemctl status supus-sync.timer supus-sync.service --no-pager
# After confirming no active/manual Sync or other SUPUS tasks:
sudo systemctl stop supus-sync.service
sudo systemctl disable --now supus-web.service
systemctl is-active supus-web.service supus-sync.service supus-sync.timer
systemctl is-active netbox.service netbox-rq.service postgresql redis-server nginx
```

The first `is-active` should report inactive; nonzero exit is expected. Confirm no manually launched `main.py` or diagnostic workers remain (the manual runner is not the systemd oneshot service). If a process cannot be attributed, investigate rather than killing all Python processes. This sequence changes service state, not NetBox records. A transient `supus-web-restart` job or another administrator could restart a service; check and prevent that before proceeding.

## 3. SUPUS-only retirement (preserve NetBox)

Inventory exact paths before deletion. Quarantine or archive SUPUS-owned files first, using a local change procedure. Generated Nginx config is shared by both applications: removing it wholesale would break NetBox HTTPS.

| Installer artifact | Treatment |
| --- | --- |
| `/opt/supusAPI` | Retain protected archive, then retire only this application tree after acceptance |
| `/etc/systemd/system/supus-web.service`, `supus-sync.service`, `supus-sync.timer` and `supus-sync.timer.d/` | Remove only SUPUS units/managed drop-in after stopping/disabling; inspect other drop-ins and symlinks; run `systemctl daemon-reload` |
| `/usr/local/libexec/supus-restart-web` | Retire the root-only helper after verifying no consumer remains |
| `/etc/nginx/sites-available/supus-netbox` and enabled link | Edit reviewed configuration: remove SUPUS route/alias and SUPUS-only hostname redirect/vhost as appropriate, keep IP-based NetBox `/`, `/static/`, HTTPS certificate and proxy; test with `sudo nginx -t`, reload only on success |
| `/var/www/supus-vendor/bootstrap/5.3.3` | Remove only if no remaining route/application uses it |
| `/root/supus_timer_backups`, install logs and credentials | Retain per policy in protected storage; securely retire obsolete copies after retention approval |
| `/etc/supus-installer/tls`, `/etc/hosts`, OS/DB configs | Shared with retained NetBox in this installation. Preserve necessary certificates/host mappings/configuration. Remove only obsolete entries after dependency review |
| `/opt/netbox/netbox/templates/base/layout.html` | Installer patched two navbar anchors; compare with pristine NetBox v4.4.5 source and remove only SUPUS links without losing unrelated modifications |

After reviewing the proxy configuration, verify `https://<IPv4>/` and the authorized NetBox UI/API still work and SUPUS paths no longer expose an application. Do not replace the entire Nginx config with an unreviewed snippet. Revoke the two dedicated API tokens and review `supus-api` / `supus-diagnostic` users and their permissions through authorized NetBox administration; confirm no other integrations rely on them. Never delete generic admin users or application-wide permissions indiscriminately. Rotate external MikroTik, SNMP, UniFi and Zabbix credentials only if dedicated to SUPUS or when exposure requires it; coordinate shared credentials.

Devices, roles, device types, interface templates, CFs, cables, IPs, sites and history created by SUPUS or the installer may still be needed by NetBox. Do not bulk-delete them by role/name, or delete the entire database. Retain them unless a separate data-governance decision and object-level dependency review authorizes removal.

## 4. Full dedicated-VM retirement

If neither SUPUS nor NetBox is needed, prefer retiring the isolated VM rather than attempting to reverse OS package installation. Export required DB and configuration, test the backup, get explicit approval for data destruction and revoke external credentials/access. Shut down the VM, remove obsolete DNS/firewall rules and client trust in the test CA only after checking no other client depends on it. Dispose of VM disks, snapshots and backups according to the agreed retention and media-handling policy. A retained CA private key must remain protected even after retirement.

## 5. Acceptance checklist

- No SUPUS scheduler or manual processes remain; no unintended writes after cutoff. No SUPUS Web access remains after retirement (not merely a hidden link).
- For SUPUS-only removal, NetBox, PostgreSQL, Redis, Nginx and RQ still work, existing inventory is preserved, required HTTPS trust remains, and SUPUS-specific API credentials are revoked without affecting shared users.
- For full retirement, protected backup is recoverable, external access is revoked and VM disposal is recorded. Confirm no residual scheduled jobs on a restored clone.
- Record what was removed/retained, approvals, backup reference and acceptance results. A fresh installer must be used on a fresh VM; deleting a subset of paths does not satisfy its preflight.

**Sources:** `install.py` (preflight, package setup, NetBox navbar patch, `services`, `nginx_config`, `install_restart_helper`, failure handler); `web/settings_api.py` (scheduler), `web/service_restart_api.py`, `core/orchestration/sync_runner.py`. Administrative shutdown/removal workflow is proposed; no deletion, uninstall or recovery test has been executed for RC5.
