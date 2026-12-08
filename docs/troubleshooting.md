# Troubleshooting

| Symptom | First check |
| --- | --- |
| Installer preflight rejects the system | Confirm that the VM is fresh and no existing NetBox installation remains. |
| Nmap dependency missing | Install Nmap separately before running the installer. |
| HTTPS works by IP but not hostname | Check DNS resolution, certificate trust and hostname configuration. |
| No devices discovered | Review authorized network scope, reachability, drivers and credentials. |
| Device or IP conflicts | Review diagnostic evidence; do not force identity or IP changes. |
| Missing topology links | Check LLDP and forwarding-table evidence; ambiguous links may be intentionally withheld. |

Use installation logs and SUPUS diagnostics to identify the failing stage. Preserve logs locally and sanitize sensitive details before sharing them.

See [support guidance](../SUPPORT.md).
