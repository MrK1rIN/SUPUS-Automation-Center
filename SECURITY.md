# Security

SUPUS is currently in Pre-Beta. No production security certification or general public support commitment is implied.

## Evaluation guidance

Deploy only in an isolated evaluation environment. Restrict management access, protect credentials and use least-privilege accounts wherever supported. Review NetBox and dependency security advisories before any deployment.

Do not expose the current evaluation build directly to the Internet. Clean Installer 0.6.1 deploys NetBox 4.4.5, which is affected by [CVE-2026-29514](https://github.com/advisories/GHSA-f249-4qx6-hg68). The [NetBox 4.6.1 release notes](https://github.com/netbox-community/netbox/releases/tag/v4.6.1) document a fix. SUPUS compatibility with newer NetBox versions is [planned](ROADMAP.md).

## Reporting vulnerabilities

Keep the installer password, other confidential project materials, credentials, vulnerability details, internal network diagrams and sensitive diagnostic output out of public issues. See the [confidentiality terms](LICENSE.md).

Contact the maintainer, Mr.K1rIN, privately through [Boosty](https://boosty.to/supus) using Chat. Ask for a secure reporting channel before sending technical details. Never send archive passwords or credentials.

Include the affected version, a sanitized description, impact and reproduction information. Do not test against systems without permission.

## Scope

Security acceptance is pending. No claim is made that the Pre-Beta is free from vulnerabilities.
