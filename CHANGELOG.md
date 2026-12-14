# Changelog

This document summarizes release milestones. It does not include internal implementation or security audit details.

## [Clean Installer 0.6.1 · Pre-Beta](https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/tag/supus-v0.6.1)

- **2026-12-14** — Clarified the [SUPUS license](LICENSE.md). A single payment covers worldwide use and all future updates and versions for the lifetime of the project. This applies to existing Pre-Beta customers as well. Users can continue using versions already received if development ends.
- **2026-12-11** — Public release of the corrected installer as an AES-256 encrypted ZIP, with a SHA-256 file, audit and test report. See the [license](LICENSE.md) and [installation instructions](docs/en/installation.md).
- **2026-12-10** — The project owner confirmed successful download, deployment on a fresh VM, access to NetBox and SUPUS, and an initial live inventory. [Technical Documentation 1.0 RC6](docs/README.md) covers 16 subjects in English and Russian.
- **2026-12-09** — Fixed the default network configuration without changing the installer version or application payload. All 33 local tests passed. See the [archive checksums](docs/BASELINE.md) to identify this build.
- **2026-12-08** — First restricted release. The installer now checks for an independently installed copy of Nmap. Obsolete plugin references were removed and environment checks generalized. The original build passed 32 local tests and retained the application files from 0.6.

## 0.6 — Clean Installer (2026-12-07)

- Successful clean installation confirmed on Ubuntu Server 22.04.5 LTS.
- NetBox 4.4.5 deployment without additional NetBox plugins.
- MikroTik catalog with 50 models and 730 interface templates.
- Known limitation: hostname-based access may require DNS configuration.

Version numbers on this page refer to Clean Installer. Individual UI components may show their own version numbers.
