# SUPUS Automation Center

![SUPUS Automation Center](assets/branding/supus-banner.webp)

**Network discovery · Infrastructure inventory · Topology · Automation**

[Русский](README_RU.md) | [Documentation](docs/README.md) | [Roadmap](ROADMAP.md) | [Changelog](CHANGELOG.md)

![Development status](https://img.shields.io/badge/status-Pre--Beta-orange)
![NetBox](https://img.shields.io/badge/integration-NetBox-blue)
![Languages](https://img.shields.io/badge/UI_languages-19-blue)

SUPUS Automation Center is an independent network automation platform designed to extend NetBox with automated discovery, infrastructure inventory, topology visualization and equipment monitoring.

## What SUPUS does

![Six SUPUS capabilities: automation, infrastructure, topology, integration, monitoring and safety](assets/branding/supus-features.webp)

*Conceptual product illustration.*

| Capability | Description |
| --- | --- |
| Network discovery | MikroTik API, Generic SNMP and externally installed Nmap |
| Infrastructure inventory | Discovery of switches, endpoints, IP phones, printers and Wi-Fi equipment |
| Topology | LLDP and forwarding-table evidence, physical links and topology visualization |
| NetBox integration | Synchronization of device inventory, interfaces and IP address information |
| Monitor Equipment (ME) | Equipment catalog, switch-port monitoring and printer consumables |
| Diagnostics | Diagnostic Trace, subsystem checks and synchronization history |
| Safety | Identity and topology validation, conflict detection and guarded synchronization |
| Localization | 19 interface languages |

Discovery and synchronization depend on network reachability, device capabilities, driver support and the quality of observed evidence. Not every physical connection can be inferred automatically.

## Supported environments

The current Pre-Beta targets MikroTik and Generic SNMP for switch discovery. Broader vendor-specific support is not part of this release.

The installer targets a fresh Linux server with NetBox, Python, PostgreSQL, Redis and Nginx. The confirmed clean-install baseline is Ubuntu Server 22.04.5 LTS and NetBox 4.4.5 using installer 0.6. Ubuntu 24.04 and installer 0.6.1 deployment acceptance remain to be confirmed.

Nmap is an external dependency installed separately by the administrator. It is not bundled or automatically installed by SUPUS.

See [supported equipment](docs/supported-hardware.md) and [installation requirements](docs/installation.md).

## Current status

**Pre-Beta — internal evaluation**

Clean Installer 0.6.1 has been published in the restricted distribution repository on 8 December 2026. Public downloads are not available at this stage. Final clean-install validation, security acceptance and distribution licensing remain pending.

Use only an isolated evaluation environment. Do not expose this build to the public Internet.

## Distribution and licensing

This repository is intended for product documentation, announcements and support. Application source code and installation packages are not distributed here.

SUPUS is developed as a single edition. Access and licensing terms for external distribution have not yet been finalized. Third-party software remains subject to its own licenses.

## Documentation

- [Architecture](docs/architecture.md)
- [Installation](docs/installation.md)
- [Configuration](docs/configuration.md)
- [Supported equipment](docs/supported-hardware.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Roadmap](ROADMAP.md)
- [Release history](CHANGELOG.md)
- [Security](SECURITY.md)
- [Support](SUPPORT.md)

## Interface gallery

This section is reserved for real screenshots from a sanitized SUPUS evaluation environment.

| View | Content |
| --- | --- |
| Dashboard | Main interface and synchronization status |
| Network Topology | Network map and equipment connections |
| Monitor Equipment | Equipment catalog and switch ports |
| Printer Monitoring | Printer status and consumables |
| Wi-Fi | Access points and connected clients |
| Diagnostics | Subsystem diagnostics |

[Gallery and screenshot requirements](assets/screenshots/README.md). Interface screenshots have not yet been published.

## Visual identity

[SUPUS brandbook](assets/branding/supus-brandbook.webp) · [Brand assets](assets/branding/README.md)

## Author

**Subbotin Kirill (Mr.K1rIN)**

Copyright © 2026 Subbotin Kirill (Mr.K1rIN). SUPUS Automation Center is an independent project and is not an official NetBox or MikroTik product.
