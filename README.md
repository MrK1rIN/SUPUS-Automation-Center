# SUPUS Automation Center

![SUPUS Automation Center](assets/branding/supus-banner.webp)

**Network discovery · Infrastructure inventory · Topology · Automation**

[Русский](README_RU.md) | [Documentation](docs/en/README.md) | [Roadmap](ROADMAP.md) | [Changelog](CHANGELOG.md) | [Boosty](https://boosty.to/supus/about)

![Development status](https://img.shields.io/badge/status-Pre--Beta-orange)
![NetBox](https://img.shields.io/badge/integration-NetBox-blue)
![Languages](https://img.shields.io/badge/UI_languages-19-blue)

SUPUS Automation Center is an independent network automation platform designed to extend NetBox with automated discovery, infrastructure inventory, topology visualization and equipment monitoring.

## Product video

https://github.com/user-attachments/assets/51f8a44e-0cf1-4373-ab83-d7f34f6d7648

**SUPUS Commercial 9.0** · English · 1:35 · Full HD / 30 FPS

A short presentation of SUPUS capabilities. [Original MP4](assets/video/SUPUS_Commercial_9_0_English_Synchronized_1080p30.mp4) · [Video details](assets/video/README.md).

Available for private review; public soundtrack usage rights are pending confirmation.

## SUPUS Product Travel — interface walkthrough

https://github.com/user-attachments/assets/7917392f-8970-4a0b-bbc5-b9fa2383a631

**SUPUS Product Travel 1.1** · English · 3:07 · Full HD / 30 FPS

A detailed walkthrough of synchronization, diagnostics, SUPUS Trace, infrastructure overview, switch, printer and Wi-Fi monitoring, network topology, Path Finder, Zabbix Monitor and all 16 settings tabs, including localization.

The demonstration uses the original SUPUS HTML, CSS and JavaScript with simulated API responses. The data are illustrative; the video does not document a live infrastructure test. This is the optimized edition for GitHub inline playback. [Video details](assets/video/README.md).

Available for private review; public soundtrack usage rights are pending confirmation.

## SUPUS First Setup Guide — post-installation configuration

**SUPUS First Setup Guide 1.0** · English · 5:57 · Full HD / 30 FPS · 27.97 MiB

A step-by-step guide to configuring SUPUS after completing Clean Installer 0.6.1 (corrected build). The installer already establishes the SUPUS–NetBox integration.

Add the first switch, configure drivers and discovery networks, set up optional IP phone, printer, Wi-Fi and Zabbix integrations, run diagnostics and the first synchronization, inspect the results and configure scheduling.

**[Download the setup guide (MP4, Full HD)](https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/download/media-v1.0/SUPUS_First_Setup_Guide_1_0_English_Corrected_1080p30.mp4)** · [Video details](assets/video/README.md)

The original-quality video is available for download without additional compression. SUPUS interface scenes use simulated API responses; NetBox actions are explained with instructional cards. Deployment and initial live network inventory of corrected Clean Installer 0.6.1 were accepted by the project owner on 10 December 2026.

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

The installer targets a fresh Linux server with NetBox, Python, PostgreSQL, Redis and Nginx. The original clean-install baseline was Ubuntu Server 22.04.5 LTS and NetBox 4.4.5 using installer 0.6. Corrected installer 0.6.1 was accepted on a new VM on 10 December 2026; Ubuntu 24.04 compatibility remains unconfirmed.

Nmap is an external dependency installed separately by the administrator. It is not bundled or automatically installed by SUPUS.

See [supported equipment](docs/en/supported-hardware.md) and [installation requirements](docs/en/installation.md).

## Current status

**Pre-Beta — internal evaluation**

Clean Installer 0.6.1 was published in the restricted distribution repository on 8 December 2026 and corrected on 9 December. On 10 December 2026 the project owner confirmed successful download from GitHub using wget, clean VM installation, access to NetBox and SUPUS, and live network inventory. Deployment and initial operational validation are accepted. Public downloads, security acceptance and distribution licensing remain pending.

Use only an isolated evaluation environment. Do not expose this build to the public Internet.

## Distribution and licensing

**Official Boosty page:** [SUPUS Automation Center](https://boosty.to/supus/about) — project news, product information and planned paid release announcements. Purchasing is not yet available.

This repository is intended for product documentation, announcements and support. Application source code and installation packages are not distributed here.

SUPUS is developed as a single edition and is intended for paid commercial distribution.

**License:** [Proprietary Software — All Rights Reserved](LICENSE.md). Copyright © 2026 Subbotin Kirill (Mr.K1rIN).

Use of proprietary SUPUS software requires authorization from the copyright holder. Detailed commercial terms are provided separately; public distribution is not yet available. Third-party software and materials remain subject to their respective licenses.

## Technical Documentation

Technical Documentation 1.0 RC6 contains 16 technical guides in English and Russian, including 103 configuration settings and a 165-file Python module index. See the [complete documentation](docs/README.md) · [English](docs/en/README.md) · [Русский](docs/ru/README.md) · [Source baseline and acceptance](docs/BASELINE.md).

- [Installation and acceptance](docs/en/installation.md) · [First setup](docs/en/first-setup.md)
- [Configuration reference](docs/en/configuration.md) · [Architecture](docs/en/architecture.md) · [Module index](docs/en/module-index.md)
- [Discovery Engine](docs/en/discovery-engine.md) · [Device Identity & IPAM](docs/en/device-identity-ipam.md) · [Network Topology](docs/en/network-topology.md) · [Safety Mechanisms](docs/en/safety-mechanisms.md)
- [Supported Hardware](docs/en/supported-hardware.md) · [Integrations](docs/en/integrations.md)
- [Administrator Guide](docs/en/administrator-guide.md) · [Troubleshooting](docs/en/troubleshooting.md)
- [Backup & Recovery](docs/en/backup-recovery.md) · [Uninstallation](docs/en/uninstallation.md) · [Known Limitations](docs/en/known-limitations.md)
- [Roadmap](ROADMAP.md)
- [Release history](CHANGELOG.md)
- [Security](SECURITY.md)
- [Support](SUPPORT.md)

## Interface gallery

Based on the running SUPUS interface, these screenshots have been edited for anonymization and demonstration, with selected values replaced by example data. Select an image to open its full-size version.

| Feature | Feature |
| --- | --- |
| **Synchronization dashboard**<br>[![Synchronization dashboard](assets/screenshots/01-dashboard.png)](assets/screenshots/01-dashboard.png)<br>Synchronization stages, status and progress. | **Radial network topology**<br>[![Radial network topology](assets/screenshots/08-topology-radial.png)](assets/screenshots/08-topology-radial.png)<br>Network segments and connected devices. |
| **Network equipment overview**<br>[![Network equipment overview](assets/screenshots/09-topology-overview.png)](assets/screenshots/09-topology-overview.png)<br>Inter-switch and infrastructure connections. | **Switch branch topology**<br>[![Switch branch topology](assets/screenshots/10-topology-branches.png)](assets/screenshots/10-topology-branches.png)<br>Physical ports and switch → IP phone → PC chains. |
| **Monitor Equipment — switches**<br>[![Monitor Equipment — switches](assets/screenshots/03-equipment.png)](assets/screenshots/03-equipment.png)<br>Port map, SNMP readings and traffic. | **Printer monitoring**<br>[![Printer monitoring](assets/screenshots/02-printers.png)](assets/screenshots/02-printers.png)<br>Consumable levels, warnings and counters. |
| **Wi-Fi monitoring**<br>[![Wi-Fi monitoring](assets/screenshots/04-wifi.png)](assets/screenshots/04-wifi.png)<br>Access point information and client relationships. | **Settings and localization**<br>[![Settings and localization](assets/screenshots/07-settings.png)](assets/screenshots/07-settings.png)<br>Interface preferences and language selection. |
| **SUPUS Diagnostics**<br>[![SUPUS Diagnostics](assets/screenshots/05-diagnostics.png)](assets/screenshots/05-diagnostics.png)<br>Subsystem checks, warnings and errors. | **SUPUS Trace**<br>[![SUPUS Trace](assets/screenshots/06-trace.png)](assets/screenshots/06-trace.png)<br>Single-target diagnostic route and write barrier status. |

[Full gallery](assets/screenshots/README.md) · Approved for private review; additional privacy checks are required before public release.

## Visual identity

[SUPUS brandbook](assets/branding/supus-brandbook.webp) · [Brand assets](assets/branding/README.md)

## Author

**Subbotin Kirill (Mr.K1rIN)**

Copyright © 2026 Subbotin Kirill (Mr.K1rIN). SUPUS Automation Center is an independent project and is not an official NetBox or MikroTik product.
