# Architecture

SUPUS Automation Center extends NetBox by collecting network observations and reconciling inventory and topology data.

```mermaid
flowchart TD
    A[MikroTik API] --> D[Discovery and evidence]
    B[Generic SNMP] --> D
    C[External Nmap] --> D
    D --> E[Identity and topology validation]
    E --> F[NetBox synchronization]
    F --> G[NetBox inventory]
    G --> H[SUPUS Web interface]
    H --> I[Topology visualization]
    H --> J[Monitor Equipment]
    H --> K[Diagnostics]
```

This is a conceptual view, not a complete implementation or deployment diagram.

## Discovery

Network observations can include LLDP neighbors, MAC forwarding tables, ARP, DHCP leases, SNMP responses and Nmap discovery results, depending on the device and driver.

## Synchronization

SUPUS uses observed identity and topology evidence to maintain NetBox inventory. Ambiguous or conflicting observations should not be treated as proof of physical connectivity. Discovery and write operations depend on configuration and validation rules.

## Web and monitoring

SUPUS provides inventory-oriented monitoring, topology visualization, diagnostics and synchronization information. Some equipment data is polled live; other data is stored as inventory snapshots.

NetBox remains the inventory platform; SUPUS is a separate automation system.
