# Changelog

This document summarizes release milestones. It does not include internal implementation or security audit details.

## 0.6.1 — Pre-Beta (2026-12-08)

- First restricted GitHub release of Clean Installer 0.6.1.
- Nmap is no longer installed automatically; its separate installation is required.
- Installer integrity checks and release audit completed; 32 local installer tests reported passing.
- Removed obsolete plugin dependency references and generalized legacy environment checks.
- Application source files retained unchanged from installer 0.6.
- Corrected installer configuration on 2026-12-09 without changing the release version; 33/33 local tests reported passing. Application payload unchanged.
- On 2026-12-10 the project owner accepted the corrected installer after downloading it from GitHub with wget, successfully installing it on a fresh VM, accessing both NetBox and SUPUS, and completing live network inventory.
- Technical Documentation 1.0 RC6: 16 bilingual guides covering deployment, configuration, core algorithms, integrations, administration and recovery. Public release approval remains separate.

## 0.6 — Clean Installer (2026-12-07)

- Successful clean installation confirmed on Ubuntu Server 22.04.5 LTS.
- NetBox 4.4.5 deployment without additional NetBox plugins.
- MikroTik catalog with 50 models and 730 interface templates.
- Known limitation: hostname-based access may require DNS configuration.

Version numbers above refer to the installer, not a separately established application versioning scheme.
