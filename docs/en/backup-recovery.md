# Backup & Recovery

[Documentation](README.md) · [Administrator guide](administrator-guide.md) · [Safety](safety-mechanisms.md) · [Uninstallation](uninstallation.md)

Corrected Clean Installer 0.6.1. Deployment and live network inventory were accepted by the project owner on 10 December 2026. The following administrative backup/recovery procedure is proposed for the isolated evaluation VM. It is not a built-in complete SUPUS backup product and has not been exercised on an installed VM in this documentation revision.

## 1. What SUPUS backs up automatically

| Artifact | Trigger and content | Limit |
| --- | --- | --- |
| `/opt/supusAPI/.settings_backups/env-*.bak` | Before an actual Settings configuration write; previous `.env`, mode 0600 | Contains secrets; not a database or whole-system backup |
| `/root/supus_timer_backups/*.txt` | Administrative timer change; prior active/enabled state, schedule, previous managed drop-in | Text record, not a restorable system image |
| `/opt/supusAPI/runtime/backups/printers/printer_<device_id>.json` | Before printer APPLY writes; previous device custom fields, atomic replace, mode 0600 | One slot per device ID; overwritten at subsequent APPLY, no PREVIEW backup, not full inventory |
| `/opt/supusAPI/runtime/` | Console, status, diagnostics, history, safety reports, network changes | Evidence rather than a rollback transaction; may contain real topology and identifiers |

Do not treat the latest printer JSON as proof of the correct physical owner. Check the device ID and current identity/fields first. No automatic full NetBox restore or global Sync rollback is provided. A failed stage or Stop can leave previous API writes committed.

## 2. Recovery scope

| Asset | What to preserve |
| --- | --- |
| NetBox database | PostgreSQL database `netbox`, required roles/grants and authentication configuration; includes inventory, IPAM, cables, users, tokens, custom fields and other DB-backed objects |
| NetBox files | `/opt/netbox` (including `netbox/netbox/configuration.py`, media and local modifications where present); version/dependency manifest |
| SUPUS files | `/opt/supusAPI` including `.env`, `.settings_backups`, runtime, code and version constraints; exact corrected installer ZIP + SHA-256 |
| Services and proxy | `/etc/systemd/system` including timer drop-ins; `/etc/nginx`, `/etc/postgresql`, `/etc/redis`; `/usr/local/libexec/supus-restart-web`; `/var/www/supus-vendor` |
| Certificates / secrets | `/etc/supus-installer` (private CA/server keys), `/root/SUPUS-install-credentials.txt` if retained, `/root/supus_timer_backups` if present; external secret manager and credential versions |
| OS and environment | VM snapshot, package versions, `/etc/hosts`, networking/firewall/DNS configuration; `/opt/python-3.12.16` if built on Ubuntu 22.04; external Nmap dependency |

Redis holds queue/cache state, not the authoritative NetBox inventory. A logical PostgreSQL dump alone does not capture pending jobs, media, TLS keys or configuration. Do not copy a running PostgreSQL data directory as a substitute for a consistent backup. Do not replay stale Redis jobs after a restore without assessing them.

## 3. Before backup

1. Record baseline hash, OS, NetBox version, time and last Sync ID; choose a protected storage destination and ensure sufficient space. Define acceptable data loss (RPO) and downtime (RTO) locally.
2. Disable scheduling in Settings; block new operator access and any external API writers for the maintenance window. Finish Sync, Trace and tests; verify no independent/manual Sync process remains. Wait for NetBox jobs to finish and check that all data writers are quiescent. Stopping a timer does not stop an already running job.
3. For the dedicated evaluation VM, prefer a powered-off hypervisor snapshot after a normal shutdown. Preserve it separately from the active VM and keep a separate protected backup; a snapshot on the same storage is not disaster recovery.
4. For a supplementary logical backup with PostgreSQL still running, use the example below only after quiescing writes. Keep the VM isolated. Do not run these commands against an unknown existing installation.

## 4. Supplementary logical backup example

The example is Bash for the dedicated installer VM. It creates a new private directory, does not restore or delete anything and assumes the generated PostgreSQL database is still named `netbox`. Execute in a root shell during an authorized maintenance window. Move the result to encrypted, access-controlled independent storage after verification. The local directory is not sufficient by itself. The procedure does not automatically stop any service.

```bash
sudo -i
set -euo pipefail
umask 077
B=$(mktemp -d /root/supus-backup-XXXXXXXX)
runuser -u postgres -- pg_dump --format=custom --dbname=netbox > "$B/netbox.dump"
runuser -u postgres -- pg_dumpall --globals-only > "$B/postgres-globals.sql"
pg_restore --list "$B/netbox.dump" > "$B/netbox.toc"
# Archive installed configuration and files; omit paths that are absent.
paths=()
for p in opt/supusAPI opt/netbox opt/python-3.12.16 \
    etc/supus-installer etc/nginx etc/postgresql etc/redis \
    etc/systemd/system etc/hosts usr/local/libexec/supus-restart-web \
    var/www/supus-vendor root/SUPUS-install-credentials.txt root/supus_timer_backups; do
    if [[ -e /$p || -L /$p ]]; then paths+=("$p"); fi
done
tar -C / -cpf "$B/files.tar" "${paths[@]}"
tar -tf "$B/files.tar" > "$B/files.list"
(cd "$B" && sha256sum netbox.dump postgres-globals.sql netbox.toc files.tar files.list > SHA256SUMS && sha256sum -c SHA256SUMS)
printf 'Backup directory: %s\n' "$B"
```

This broad configuration archive is for the dedicated VM only; it may contain unrelated secrets and PostgreSQL role hashes. Do not send it to support, GitHub or public storage. The database/role dump and tar listing confirm readability, not a successful restore. Preserve installation logs, the exact ZIP/checksum, resolved installed versions, network configuration and incident evidence separately as needed. Archive owners/modes and symlinks are meaningful. Do not use the example to copy a live DB directory or to migrate across incompatible database/Python versions.

## 5. Recovery decision tree

| Failure | Preferred approach |
| --- | --- |
| Wrong Settings edit | Stop scheduling/writes, preserve current `.env`, compare previous settings backup privately, restore only the intended configuration after validating credentials and scope; restart SUPUS Web when safe |
| Wrong schedule | Inspect `systemctl cat supus-sync.timer` and saved prior state/drop-in; use Settings Scheduler to restore the intended schedule, leaving it disabled until validation |
| Wrong printer fields | Inspect the saved per-device JSON and actual device identity; reconcile only intended fields through authorized NetBox administration; preserve later legitimate changes |
| Incorrect inventory, IPAM or cables | Preserve the post-incident snapshot and evidence; identify affected objects and reconcile against physical/authoritative evidence. Whole-DB restore loses changes after backup and affects other NetBox users |
| Broken/partial installation | Revert to pre-install snapshot or provision a fresh isolated VM. Do not run APPLY over the partial deployment |
| Lost or corrupted dedicated VM | Restore an isolated clone from a verified full backup, or design a matched-version logical recovery with DBA review; do not overwrite the live system during rehearsal |

## 6. Restore rehearsal and acceptance

- Restore to an isolated VM/network with the same baseline and compatible OS, PostgreSQL and Python versions. Prevent automatic service startup from reaching the real network (isolation before boot), and keep `supus-sync.timer` disabled. Do not attach the restored clone to the same network with duplicated IP/host identity. Verify file hashes, ownership and permissions before service startup; confirm that restored role credentials match NetBox configuration. If logical restore is necessary, have the DBA restore into a fresh matching database and explicitly reconcile roles; no blind `pg_restore --clean`, DROP or overwrite commands are provided here.
- Inspect services and HTTPS/certificate trust, NetBox authentication and read-only diagnostic API; compare saved inventory counts, representative object IDs, primary IP ownership, cables and custom fields against the backup-time baseline. Confirm media and selected history artifacts. Do not use `verify_clean.py` empty-inventory checks as a criterion for populated restored data.
- Reconcile Redis queues, stale PID/status artifacts and duplicate credentials before any live work. Run Diagnostics without enabling Sync and review all relevant warnings. Only after explicit acceptance and verified isolation/target configuration, test one authorized manual run on the rehearsal environment; then decide whether to promote the restored system. Preserve the previous instance until the cutover is accepted.
- Record restore duration, recovery point, verified checks, discrepancies and sign-off. Rotate/revoke credentials if the backup may have been exposed. Re-enable scheduling only after successful manual validation. Test periodic restores; set retention by the operator's data policy rather than assuming SUPUS supplies one.

**Sources:** `install.py` (`configuration`, `services`, `setup_tls`, `main` failure handler), `runtime_init.py`, `web/settings_api.py` (configuration backup and `_timer_apply`), `core/printers/printer_backup.py`, `core/printers/printer_pipeline.py`, `core/orchestration/sync_runner.py`. Administrative backup example and rehearsal checklist are proposed, not executed or built-in features.
