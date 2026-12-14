# Installation and acceptance

**SUPUS Automation Center / Clean Installer 0.6.1, corrected build of 9 December 2026.** Authorized isolated Pre-Beta evaluation only. Do not install over an existing NetBox instance or use in production or untrusted networks.

## Requirements

| Item | Requirement |
|---|---|
| OS | Ubuntu Server 22.04 or 24.04 LTS (preflight supports both; 24.04 VM acceptance pending) |
| VM | Recommended 4 vCPU, 8 GB RAM, 40 GB disk, as specified by installer README |
| Free space | At least 8 GiB under /opt, enforced by preflight |
| Network | IPv4 assigned to the host; allowed RFC1918 private subnet /16 or narrower containing the server IPv4 |
| System | systemd, sudo/root, free TCP 80/443/5000/8001/5432/6379; no previous installations or netbox/supus users |
| Internet | apt, GitHub, PyPI, Python.org (22.04), jsDelivr |
| Nmap | Mandatory external dependency installed separately by the administrator |

The owner previously reported successful installation of 0.6 on Ubuntu 22.04. On 10 December 2026, the project owner confirmed successful end-to-end testing of corrected Clean Installer 0.6.1 on a new VM: the installer was downloaded from GitHub using wget, installation completed normally, both NetBox and SUPUS were accessible, and live network inventory was performed successfully. Deployment and initial operational validation are accepted. The VM OS/version, reboot evidence, detailed run logs and inventory counts were not provided. This acceptance does not certify every OS, hardware model, optional integration, or safety regression scenario. Ubuntu 24.04 validation remains separate. The installer uses NetBox 4.4.5 without plugins, Python 3.12, PostgreSQL, Redis, Nginx and SNMP. On 22.04 it builds CPython 3.12.16 from a verified archive; on 24.04 it uses the OS package.

## Preparation and PREVIEW

Before purchasing, read the [SUPUS license](../../LICENSE.md) and [access details in Russian](https://boosty.to/supus/posts/bd048c76-1ced-48ad-b3c0-c17be89bc0ee). The **one-time fee of RUB 5,000** covers worldwide use and includes all future updates and new versions of SUPUS for the lifetime of the project. If you already paid for Pre-Beta 0.6.1, you do not need to purchase access again.

The published agreement applies to this build. The `LICENSE_DRAFT.txt` file inside the archive is an earlier draft.

The [public release](https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/tag/supus-v0.6.1) contains the encrypted ZIP and checksum file. The password is supplied separately through a [paid Boosty post](https://boosty.to/supus/posts/f367e875-4c07-4cf1-a0ed-69089c6400c6). Do not publish it, share it with third parties or include it in commands, reports or support requests.

The outer ZIP uses AES-256 encryption. Checksums verify file integrity. This release has no digital signature. Prepare a private working directory on a fresh VM.

```bash
sudo apt-get update
sudo apt-get install -y python3 unzip iproute2 p7zip-full wget
umask 077
mkdir -p "$HOME/supus-install-0.6.1"
chmod 700 "$HOME/supus-install-0.6.1"
cd "$HOME/supus-install-0.6.1"
```

Download both files to the prepared directory. Run the commands in order and stop if a check fails. Enter the password at the interactive 7-Zip prompt. Compare both SHA-256 values with the [release checksums](../BASELINE.md) and verify the installer manifest.

```bash
wget -O SUPUS_Clean_Installer_0.6.1_Protected.zip 'https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/download/supus-v0.6.1/SUPUS_Clean_Installer_0.6.1_Protected.zip' && \
wget -O SUPUS_Clean_Installer_0.6.1_Protected.sha256 'https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/download/supus-v0.6.1/SUPUS_Clean_Installer_0.6.1_Protected.sha256'
```

Verify the files, extract the archives and run PREVIEW.

```bash
sha256sum -c SUPUS_Clean_Installer_0.6.1_Protected.sha256
7z x SUPUS_Clean_Installer_0.6.1_Protected.zip
printf '%s\n' '40149a9747e273fd72581bd04cc74b3c4dbf06cf637cefd2321f43a1d162a2f7  SUPUS_Clean_Installer_0.6.1.zip' | sha256sum -c -
unzip SUPUS_Clean_Installer_0.6.1.zip
cd SUPUS_Installer_0.6.1
sha256sum -c SHA256SUMS
python3 -B install.py
```

PREVIEW verifies the package, payload sources, catalog, localization and syntax without deploying services. JavaScript verification is limited if Node.js is absent; the installer installs Node.js during deployment. Do not proceed to APPLY after a failed check.

Obtain Nmap separately under its applicable licensing terms:

```bash
sudo apt-get install nmap
nmap --version
```

## Deployment

```bash
sudo python3 -B install.py --apply
```

Enter the server IPv4, allowed subnet, DNS name (default `supus.local`), `ISOLATED-TEST` confirmation, SUPUS administrator login/password (16–256 characters; Enter generates a password), and optionally a NetBox site name. Do not import production secrets or an existing database. The installer creates:

- separate Python virtual environments, PostgreSQL and Redis with individual passwords, NetBox and SUPUS;
- two API users and tokens for inventory and read-only diagnostics, restricted to loopback and already configured in `.env`;
- 8 roles, 51 device types (50 MikroTik and Generic Unknown Endpoint), 730 InterfaceTemplates, 14 custom fields; zero or one site; no actual devices, interfaces, cables, IPs or prefixes;
- TLS CA and server certificate, services and empty runtime. Normal Sync is not started and the timer is disabled.

Successful completion: `=== SUPUS CLEAN INSTALLER 0.6.1 PILOT PASS ===`. On failure preserve logs and VM state; do not retry APPLY on a partial installation. There is no automatic destructive rollback.

## First access

NetBox: `https://<IPv4>/`. SUPUS: `https://<IPv4>/supus/` or `https://<hostname>/supus/`. Hostname access requires client DNS/hosts; `.local` can conflict with mDNS. Import only the public CA `/etc/supus-installer/tls/ca.crt` into the client trust store, never private keys. Validate certificate trust instead of bypassing browser checks.

Initial credentials are saved in `/root/SUPUS-install-credentials.txt` (0600) and printed to the terminal. Transfer them to a protected secret manager and delete the plaintext file after verifying recovery. Never send that file, `.env` or private TLS keys to support. NetBox and SUPUS have separate logins.

## Service checks and reboot before the first Sync

Check all six services, the timer and the Nginx configuration.

```bash
systemctl is-active postgresql redis-server netbox netbox-rq nginx supus-web
systemctl show supus-sync.timer -p ActiveState -p UnitFileState
sudo nginx -t
```

The first command must print six lines of `active`. Expect `ActiveState=inactive` and `UnitFileState=disabled` for the timer. If a service is inactive, the timer is enabled or Nginx reports an error, investigate before proceeding. Once all checks pass, reboot the VM.

```bash
sudo reboot
```

After reconnecting, verify the clean installation before configuring discovery or running the first Sync.

```bash
cd "$HOME/supus-install-0.6.1/SUPUS_Installer_0.6.1"
sudo python3 -B verify_clean.py
```

Look for `POST-REBOOT CLEAN ACCEPTANCE: PASS` in the output.

If the working directory has been deleted, extract the archive again using the instructions above without executing APPLY. verify_clean.py prompts for IPv4 and SUPUS credentials and checks the clean state. Do not use it as an empty-inventory criterion after ordinary synchronization. Keep the timer inactive until acceptance. Inspect the failed stage in `/var/log/supus-clean-installer-0.6.1-*.log` (0600). The 33/33 result refers to autonomous tests. The corrected installer deployment and live network inventory were separately accepted by the project owner on 10 December 2026. The checks above remain instructions for each new deployment; no individual reboot or verify_clean.py result is asserted by that acceptance alone.

Next: [First setup](first-setup.md).

**Sources:** installer `install.py` (preflight, address, credentials, python_install, env_text, nginx_config, services, main), `README_RU.md`, `verify_clean.py`, `seed_mikrotik.py`, `TEST_RESULTS.txt`.
