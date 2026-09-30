# Routing and Gateways

## Purpose

This document defines the routing model and default gateways used by the Linux-AIOps infrastructure.

Routing provides connectivity; firewall policy determines which traffic is permitted.

## Gateway Model

| Network | CIDR | Gateway |
|---|---|---|
| Management | 10.20.10.0/24 | 10.20.10.1 |
| Infrastructure | 10.20.20.0/24 | 10.20.20.1 |
| Automation | 10.20.50.0/24 | 10.20.50.1 |
| DMZ | 10.20.60.0/24 | 10.20.60.1 |

## Management Routing

```text
Administrator
    |
Jumpbox01
    |
Management Gateway
    |
WireGuard transit
    |
Infrastructure Gateway
    |
Target Host
```

The routing path does not authenticate the user. Authentication and authorization are enforced by the destination system and centralized identity services where configured.

## WireGuard

**Transit:** `10.255.255.0/30`

- OPNsense-INFRA — `10.255.255.1`
- OPNsense-MGMT — `10.255.255.2`

WireGuard provides encrypted transport. Host firewalls, SSH controls, identity, and authorization remain independent controls.

## Infrastructure Routing

Infrastructure services are on `10.20.20.0/24`:

- DNS01 — `10.20.20.10`
- DNS02 — `10.20.20.11`
- Identity01 — `10.20.20.20`

Only required service ports should be permitted across network boundaries.

## Automation Routing

Ansible01 (`10.20.50.10`) communicates with managed systems using required management protocols, normally including SSH and service-specific APIs.

## DMZ Routing

DMZ systems use `10.20.60.0/24`. They should have only explicitly required access to infrastructure services such as DNS, NTP, identity integration, logging, or application dependencies.

## Verification

Use:

```bash
ip addr
ip route
ip route get <destination-ip>
```

Then verify the actual service:

```bash
nc -vz <host> <port>
dig <fqdn>
getent hosts <fqdn>
```

ICMP failure alone does not prove that an application service is unavailable.

## Recovery Procedure

1. Verify security gateways.
2. Verify WireGuard transit.
3. Verify routes.
4. Verify firewall policy.
5. Restore/validate DNS, DHCP, NTP, and identity.
6. Validate application dependencies.
7. Perform end-to-end verification.

Recovery is complete only when connectivity and security controls have both been validated.
