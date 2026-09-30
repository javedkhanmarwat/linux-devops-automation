# Networking

This section documents logical network architecture, segmentation, routing, gateways, secure transit, addressing, and recovery requirements.

## Networks

| Network | CIDR | Purpose |
|---|---|---|
| Management | 10.20.10.0/24 | Administrative access |
| Infrastructure | 10.20.20.0/24 | Core infrastructure |
| Automation | 10.20.50.0/24 | Automation/tooling |
| DMZ | 10.20.60.0/24 | Application workloads |
| WireGuard transit | 10.255.255.0/30 | Secure routed transit |

## Principles

- Segment by function and trust.
- Route between security zones through controlled gateways.
- Apply explicit firewall policy.
- Use authoritative DNS.
- Use centralized DHCP.
- Use reservations for stable infrastructure addresses.
- Prefer FQDNs for administration and automation.
- Keep administration on controlled management paths.
- Do not treat network segmentation as a substitute for host authorization.

## Addressing

```text
DHCP/reservation -> IP -> authoritative DNS -> FQDN
```

## Administrative Access

```text
Administrator -> Management -> Jumpbox01 -> approved route -> managed host
```

Host authentication and authorization remain mandatory.

## Recovery

Recovery must cover gateway restoration, routing, WireGuard, firewall policy, DNS, DHCP, and end-to-end validation.

Detailed recovery commands belong in service-specific runbooks.

## Documents

- [Network Segmentation](network-segmentation.md)
- [Routing and Gateways](routing-and-gateways.md)
