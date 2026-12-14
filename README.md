# SUPUS Automation Center

![SUPUS Automation Center](assets/branding/supus-banner.webp)

**Network discovery · Infrastructure inventory · Topology · Automation**

[Русский](README_RU.md) · [Release](https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/tag/supus-v0.6.1) · [Installation](docs/en/installation.md) · [First setup](docs/en/first-setup.md) · [Documentation](docs/en/README.md) · [Support](SUPPORT.md)

![Development status](https://img.shields.io/badge/status-Pre--Beta-orange)
![NetBox](https://img.shields.io/badge/integration-NetBox-blue)
![Languages](https://img.shields.io/badge/UI_languages-19-blue)

SUPUS automates network inventory in NetBox. Use switch data to find a device’s port, view a switch → IP phone → PC chain on the map and track network changes over time.

## Clean Installer 0.6.1 · Pre-Beta

**[Released on 11 December 2026](https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/tag/supus-v0.6.1) · One-time payment — RUB 5,000**

The [SUPUS license](LICENSE.md) applies worldwide. One purchase covers all official updates and new versions for the lifetime of the project. This includes upgrades from Pre-Beta. No subscription or renewal is required. You can keep using the versions you have received even if development ends.

The installer deploys SUPUS and NetBox 4.4.5 without additional plugins on a fresh Ubuntu Server VM. Switch discovery supports the MikroTik RouterOS API and Generic SNMP.

> **For isolated evaluation only.** Do not install over an existing NetBox instance or expose the VM to the public Internet. NetBox 4.4.5 is affected by [CVE-2026-29514](https://github.com/advisories/GHSA-f249-4qx6-hg68). See [known limitations](docs/en/known-limitations.md).

1. **Read the [license](LICENSE.md) and [access details in Russian](https://boosty.to/supus/posts/bd048c76-1ced-48ad-b3c0-c17be89bc0ee).** SUPUS is available in one edition. The [paid post on Boosty](https://boosty.to/supus/posts/f367e875-4c07-4cf1-a0ed-69089c6400c6) provides the archive password. Do not publish it or share it with third parties.
2. **Download two files from [GitHub Releases](https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/tag/supus-v0.6.1).** Under Assets, select `SUPUS_Clean_Installer_0.6.1_Protected.zip` and `SUPUS_Clean_Installer_0.6.1_Protected.sha256`. The encrypted ZIP is publicly available. GitHub’s Source code archives do not include the installer.
3. **Follow the [installation and verification guide](docs/en/installation.md).** It includes the `wget` commands, SHA-256 checks and PREVIEW. Nmap is required. Install it separately before running `--apply`.
4. **Complete [first setup](docs/en/first-setup.md).** Add a test switch with a Primary IPv4 address and enable its driver. Take a VM snapshot before the first Sync. A normal Sync can change NetBox data even with Preview enabled.

## What SUPUS does

![Overview of six SUPUS capabilities](assets/branding/supus-features.webp)

*Conceptual product illustration.*

| Capability | Description |
| --- | --- |
| Network discovery | MikroTik API, Generic SNMP and externally installed Nmap |
| Infrastructure inventory | Discovery of switches, endpoints, IP phones, printers and Wi-Fi equipment |
| Topology | LLDP and forwarding-table evidence, physical links and topology visualization |
| NetBox integration | Synchronization of device inventory, interfaces and IP address information |
| Monitor Equipment (ME) | Switch ports, printer consumables and UniFi access point clients |
| Diagnostics | Diagnostic Trace, subsystem checks and synchronization history |
| Safety | Identity and topology validation, conflict detection and guarded synchronization |
| Localization | 19 interface languages |

Discovery and synchronization depend on network reachability, device capabilities, driver support and the quality of observed evidence. Not every physical connection can be inferred automatically.

## Requirements and compatibility

- **Server.** A fresh VM with 4 vCPUs, 8 GB of RAM and 40 GB of disk space is recommended.
- **Ubuntu Server.** The installer accepts 22.04 and 24.04 LTS. Installer 0.6 was tested on 22.04.5 LTS. The corrected 0.6.1 build completed a fresh VM installation and initial live inventory. The report did not record the OS version of that VM. Ubuntu 24.04 validation remains open.
- **NetBox.** The current installer uses 4.4.5. Support for newer versions is on the [roadmap](ROADMAP.md).
- **MikroTik.** The [hardware catalog](docs/en/supported-hardware.md) contains 50 models and 730 interface templates. Before the first Sync, check the selected model’s port layout against the actual hardware.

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

## Product video

https://github.com/user-attachments/assets/51f8a44e-0cf1-4373-ab83-d7f34f6d7648

**SUPUS Commercial 9.0** · English · 1:35 · Full HD / 30 FPS

A short presentation of SUPUS capabilities. [Original MP4](assets/video/SUPUS_Commercial_9_0_English_Synchronized_1080p30.mp4) · [Video details](assets/video/README.md).

## SUPUS Product Travel — interface walkthrough

https://github.com/user-attachments/assets/7917392f-8970-4a0b-bbc5-b9fa2383a631

**SUPUS Product Travel 1.1** · English · 3:07 · Full HD / 30 FPS

A detailed walkthrough of synchronization, diagnostics, SUPUS Trace, infrastructure overview, switch, printer and Wi-Fi monitoring, network topology, Path Finder, Zabbix Monitor and all 16 settings tabs, including localization.

The demonstration uses the original SUPUS HTML, CSS and JavaScript with simulated API responses. The video is optimized for inline playback on GitHub. [Video details](assets/video/README.md).

A soundtrack change is planned for future editions of SUPUS Commercial and SUPUS Product Travel. See the [video notes](assets/video/README.md).

## SUPUS First Setup Guide — post-installation configuration

**SUPUS First Setup Guide 1.0** · English · 5:57 · Full HD / 30 FPS · 27.97 MiB

A step-by-step guide to configuring SUPUS after completing Clean Installer 0.6.1 (corrected build). The installer already establishes the SUPUS–NetBox integration.

Add the first switch, configure drivers and discovery networks, set up optional IP phone, printer, Wi-Fi and Zabbix integrations, run diagnostics and the first synchronization, inspect the results and configure scheduling.

**[Download the setup guide (MP4, Full HD)](https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/download/media-v1.0/SUPUS_First_Setup_Guide_1_0_English_Corrected_1080p30.mp4)** · [Video details](assets/video/README.md)

The original-quality video is available for download without additional compression. SUPUS interface scenes use simulated API responses. Instructional cards explain the NetBox steps.

## Interface gallery

The screenshots show the running SUPUS interface. IP and MAC addresses have been anonymized, and selected values have been replaced with sample data. Select an image to open it at full size.

| Feature | Feature |
| --- | --- |
| **Synchronization dashboard**<br>[![Synchronization dashboard](assets/screenshots/01-dashboard.png)](assets/screenshots/01-dashboard.png)<br>Synchronization stages, status and progress. | **Radial network topology**<br>[![Radial network topology](assets/screenshots/08-topology-radial.png)](assets/screenshots/08-topology-radial.png)<br>Network segments and connected devices. |
| **Network equipment overview**<br>[![Network equipment overview](assets/screenshots/09-topology-overview.png)](assets/screenshots/09-topology-overview.png)<br>Inter-switch and infrastructure connections. | **Switch branch topology**<br>[![Switch branch topology](assets/screenshots/10-topology-branches.png)](assets/screenshots/10-topology-branches.png)<br>Physical ports and switch → IP phone → PC chains. |
| **Monitor Equipment — switches**<br>[![Monitor Equipment — switches](assets/screenshots/03-equipment.png)](assets/screenshots/03-equipment.png)<br>Port map, SNMP readings and traffic. | **Printer monitoring**<br>[![Printer monitoring](assets/screenshots/02-printers.png)](assets/screenshots/02-printers.png)<br>Consumable levels, warnings and counters. |
| **Wi-Fi monitoring**<br>[![Wi-Fi monitoring](assets/screenshots/04-wifi.png)](assets/screenshots/04-wifi.png)<br>Access point information and client relationships. | **Settings and localization**<br>[![Settings and localization](assets/screenshots/07-settings.png)](assets/screenshots/07-settings.png)<br>Interface preferences and language selection. |
| **SUPUS Diagnostics**<br>[![SUPUS Diagnostics](assets/screenshots/05-diagnostics.png)](assets/screenshots/05-diagnostics.png)<br>Example diagnostic run with warnings and errors. | **SUPUS Trace**<br>[![SUPUS Trace](assets/screenshots/06-trace.png)](assets/screenshots/06-trace.png)<br>Single-target diagnostic route and write barrier status. |

[Full gallery](assets/screenshots/README.md)

## Visual identity

[SUPUS brandbook](assets/branding/supus-brandbook.webp) · [Brand assets](assets/branding/README.md)

## Author

**Subbotin Kirill (Mr.K1rIN)**

Copyright © 2026 Subbotin Kirill (Mr.K1rIN). SUPUS Automation Center is an independent project with no official affiliation with NetBox or MikroTik. [Proprietary license](LICENSE.md).
