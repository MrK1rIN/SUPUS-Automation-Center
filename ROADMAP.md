# Roadmap

The roadmap lists priorities. Release dates for future versions have not been set.

## Pre-Beta

- [x] Establish clean installer baseline.
- [x] Publish the [Clean Installer 0.6.1 Pre-Beta release](https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/tag/supus-v0.6.1) and checksum on 11 December 2026.
- [x] Separate the external Nmap dependency from automatic installation.
- [x] Prepare the documentation repository.
- [x] Validate installation of the corrected 0.6.1 package downloaded from GitHub on a fresh VM (owner acceptance, 2026-12-10).
- [x] Verify access to NetBox and SUPUS and initial live network inventory (owner acceptance, 2026-12-10).
- [x] Publish [16 bilingual technical guides](docs/README.md) and the [interface gallery](assets/screenshots/README.md) with anonymized IP and MAC addresses.
- [x] Publish [access information](SUPPORT.md) and the [worldwide SUPUS license](LICENSE.md) with updates included.
- [ ] Verify reboot persistence and remaining regression scenarios.
- [ ] Complete the security review and check third-party license compatibility.
- [ ] Replace the soundtracks in SUPUS Commercial and SUPUS Product Travel.

## NetBox compatibility

Clean Installer 0.6.1 deploys **NetBox 4.4.5**. Support for newer NetBox versions is planned. Each candidate needs installation, API, device inventory, IPAM and topology checks before it can be listed as supported. See [known limitations](docs/en/known-limitations.md).

## Beta priorities

- Reliability of MikroTik and Generic SNMP discovery.
- Safe device identity, IPAM and topology synchronization.
- Diagnostic coverage, deployment quality and portability.
- Usability and localization quality.
- Feedback from authorized evaluation users.

Broader vendor-specific driver support is deferred. SUPUS remains a single edition.
