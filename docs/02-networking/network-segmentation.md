# Network Segmentation

Network segmentation separates infrastructure according to function, trust level, and operational responsibility.

## Management

**10.20.10.0/24 — gateway 10.20.10.1**

Purpose:

- Administrative access
- Jumpbox services
- Management tooling

Primary system: `jumpbox01.linux-aiops.online` (`10.20.10.10`).

## Infrastructure

**10.20.20.0/24 — gateway 10.20.20.1**

Purpose:

- DNS
- DHCP
- Identity
- Internal time synchronization

Primary systems:

- DNS01 — `10.20.20.10`
- DNS02 — `10.20.20.11`
- Identity01 — `10.20.20.20`

## Automation

**10.20.50.0/24 — gateway 10.20.50.1**

Purpose:

- Automation
- Configuration management
- Operational tooling
- Managed Linux systems

Primary systems:

- Ansible01 — `10.20.50.10`
- Web01 — `10.20.50.30`

## DMZ

**10.20.60.0/24 — gateway 10.20.60.1**

Purpose:

- Application workloads
- Web services
- Controlled externally reachable services

DMZ systems receive only explicitly required access to infrastructure services.

## Security Boundaries

Each inter-zone flow should be evaluated by:

1. Source
2. Destination
3. Protocol
4. Port
5. Direction
6. Service requirement
7. Logging requirement

Network segmentation is one layer of security. Host authentication, authorization, and least privilege remain independently enforced.

## DHCP and DNS

Kea provides DHCP and BIND provides authoritative DNS. Dynamic DNS updates use the approved DDNS mechanism.

## Recovery

Restore and validate:

1. Gateways
2. Routing
3. Firewall policy
4. WireGuard transit
5. DNS
6. DHCP

Validation must confirm both required access and continued blocking of unauthorized traffic.
