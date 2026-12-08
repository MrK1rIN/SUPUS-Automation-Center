# Changelog

This document summarizes release milestones. It does not include internal implementation or security audit details.

## 0.6.1 — Pre-Beta (2026-12-08)

- First restricted GitHub release of Clean Installer 0.6.1.
- Nmap is no longer installed automatically; its separate installation is required.
- Installer integrity checks and release audit completed; 32 local installer tests reported passing.
- Removed obsolete plugin dependency references and generalized legacy environment checks.
- Application source files retained unchanged from installer 0.6.
- Clean deployment acceptance of 0.6.1 is pending.

## 0.6 — Clean Installer (2026-12-07)

- Successful clean installation confirmed on Ubuntu Server 22.04.5 LTS.
- NetBox 4.4.5 deployment without additional NetBox plugins.
- MikroTik catalog with 50 models and 730 interface templates.
- Known limitation: hostname-based access may require DNS configuration.

Version numbers above refer to the installer, not a separately established application versioning scheme.
