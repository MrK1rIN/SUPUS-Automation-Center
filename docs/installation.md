# Installation requirements

The current installer is restricted to authorized evaluation users. There is no public download link.

## Confirmed baseline

- Ubuntu Server 22.04.5 LTS (clean VM).
- NetBox 4.4.5 without additional NetBox plugins.
- Python 3.12, PostgreSQL, Redis and Nginx.
- HTTPS configuration.

A clean installation of installer 0.6 was confirmed. Installer 0.6.1 and Ubuntu 24.04 deployment acceptance are pending.

## External Nmap dependency

Nmap must be installed separately, subject to the applicable license and local authorization. SUPUS does not bundle, download or automatically install it.

On an authorized Ubuntu evaluation machine:

```bash
sudo apt update
sudo apt install nmap
```

## Evaluation procedure

1. Use a fresh isolated VM and create a clean snapshot.
2. Obtain the installer and its SHA-256 checksum through the authorized distribution channel.
3. Verify the archive before extraction.
4. Follow the version-specific installer instructions and preflight checks.
5. Verify service status, HTTPS access and reboot persistence before connecting test equipment.

Do not bypass preflight or install over an existing NetBox instance. Do not expose the Pre-Beta build directly to the Internet.

A hostname may require an appropriate DNS record and trusted certificate. IP-based access was confirmed for the 0.6 installation.
