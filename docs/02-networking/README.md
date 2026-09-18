# Linux-AIOps Networking

## Purpose

This section documents the implemented networking architecture and operational networking practices of the Linux-AIOps practice infrastructure.

The objective is to demonstrate production-oriented Linux infrastructure networking, including network segmentation, routing, firewall boundaries, DHCP relay, WireGuard connectivity, verification, and troubleshooting.

The documentation separates architectural intent from implementation details and operational verification.

---

## Scope

The networking documentation covers:

- Network segmentation
- IPv4 addressing
- Network gateways
- Routing boundaries
- DHCP relay
- Firewall boundaries
- WireGuard site-to-site connectivity
- Management traffic flow
- Infrastructure connectivity verification
- Network troubleshooting
- Operational failure and recovery procedures

---

## Network Architecture

The lab is divided into dedicated security and operational zones.

| Network | CIDR | Primary Purpose | Gateway |
|---|---|---|---|
| Management | `10.20.10.0/24` | Administrative access | OPNsense-MGMT |
| INFRA | `10.20.20.0/24` | Core infrastructure services | `10.20.20.1` |
| Automation | `10.20.50.0/24` | Automation workloads | `10.20.50.1` |
| DMZ | `10.20.60.0/24` | DMZ workloads | `10.20.60.1` |
| WireGuard | `10.255.255.0/30` | Routed management tunnel | Point-to-point |

---

## Primary Network Components

### OPNsense-INFRA

OPNsense-INFRA is the network boundary for the Core / Infrastructure environment.

It provides:

- INFRA gateway services
- Automation network gateway
- DMZ network gateway
- Firewall policy enforcement
- Inter-network routing
- WireGuard infrastructure endpoint

Primary addresses:

INFRA:       10.20.20.1/24
Automation:  10.20.50.1/24
DMZ:         10.20.60.1/24
WireGuard:   10.255.255.1/30

### OPNsense-MGMT

OPNsense-MGMT provides the Management environment and the management-side WireGuard endpoint.

Primary addresses:

MGMT:        10.20.10.1/24
WireGuard:   10.255.255.2/30

### Jumpbox01

Jumpbox01 is the controlled administrative entry point for infrastructure management.

Hostname: jumpbox01.linux-aiops.online
Address:  10.20.10.10
Network:  Management

Administrative SSH access is initiated from the management environment rather than exposing infrastructure hosts directly to the external network.

### Ansible01

Ansible01 is located on the dedicated Automation network.

Hostname: ansible01.linux-aiops.online
Address:  10.20.50.10
Network:  Automation

Ansible01 provides the automation and infrastructure documentation control point.

---


## Network Design Principles

The networking design follows these principles:

1. Network zones have defined security and operational purposes.
2. Infrastructure services are placed in dedicated networks rather than a flat network.
3. Inter-network communication is controlled through explicit routing and firewall boundaries.
4. DHCP is provided by the authoritative Kea infrastructure rather than OPNsense DHCP.
5. DHCP relay is used where the DHCP server and client network are separated by a routed boundary.
6. Management access is isolated from infrastructure workloads.
7. WireGuard provides routed connectivity between the Management and Core / Infrastructure environments.
8. Administrative access uses Jumpbox01 as the controlled management entry point.
9. Network changes are verified before being documented as operationally complete.
10. Troubleshooting procedures document both diagnosis and recovery rather than only configuration.

---

## DHCP Network Integration

Kea DHCP is hosted on DNS01 and DNS02 in the INFRA network.

The current DHCP design includes scopes for:

| Network | DHCP Service | DHCP Server Location |
|---|---|---|
| INFRA `10.20.20.0/24` | Kea DHCP | DNS01 / DNS02 |
| Automation `10.20.50.0/24` | Kea DHCP via relay | DNS01 / DNS02 |
| DMZ `10.20.60.0/24` | Kea DHCP via relay | DNS01 / DNS02 |

The Automation and DMZ networks require DHCP relay because their clients are located on routed networks separate from the Kea servers.

OPNsense provides the routing and relay function. It does not replace the authoritative Kea DHCP service.

---

## Routing Model

OPNsense-INFRA provides routing between the infrastructure-side networks:

- INFRA `10.20.20.0/24`
- Automation `10.20.50.0/24`
- DMZ `10.20.60.0/24`

OPNsense-MGMT provides the Management network gateway:

- Management `10.20.10.0/24`

The Management environment reaches infrastructure networks through the site-to-site WireGuard connection between OPNsense-MGMT and OPNsense-INFRA.

The routing model therefore separates:

- Management traffic
- Infrastructure service traffic
- Automation traffic
- DMZ workload traffic

Routing availability does not by itself imply application availability. Firewall policy, service state, DNS resolution, and endpoint configuration must also be verified.

---

## Firewall Boundaries

Firewall policy is used to control traffic between security and operational zones.

The intended model is:

- Management traffic is permitted only where required for administration.
- Infrastructure services are not directly exposed to the external network.
- Automation access is controlled through defined network paths.
- DMZ workloads are isolated from the core infrastructure according to required service flows.
- WireGuard traffic is permitted only through the required tunnel and firewall policy.
- Administrative services such as SSH should be reachable only through approved management paths.

Firewall rules should follow the principle of least privilege.

A rule should have a documented source, destination, protocol, port, purpose, and operational requirement.

---

## WireGuard Management Connectivity

The site-to-site WireGuard tunnel connects the two OPNsense environments.

| Endpoint | Address |
|---|---|
| OPNsense-INFRA | `10.255.255.1/30` |
| OPNsense-MGMT | `10.255.255.2/30` |

The tunnel provides the routed path from the Management environment toward infrastructure networks.

Expected management path:

Administrator → Jumpbox01 → OPNsense-MGMT → WireGuard → OPNsense-INFRA → Target infrastructure host

WireGuard operational validation requires more than configuration presence. Verification should include:

- Interface state
- Peer configuration
- Handshake state
- Packet transmit/receive counters
- Routing
- Firewall rules
- End-to-end connectivity

A configured WireGuard tunnel must not be documented as operational solely because the configuration exists.

---

## Verification Model

Networking verification should be performed from the lowest relevant layer toward the application layer.

Recommended sequence:

1. Physical / virtual interface state
2. Interface addressing
3. Default gateway
4. Local subnet connectivity
5. Routing table
6. Firewall policy
7. DHCP operation
8. DNS resolution
9. WireGuard handshake and packet flow
10. End-to-end service connectivity

Typical verification commands include:

- `ip addr`
- `ip route`
- `ip link`
- `ping`
- `ss`
- `resolvectl`
- `dig`
- `nslookup`
- `systemctl status`
- OPNsense interface and firewall diagnostics
- WireGuard peer and handshake status

Commands should be selected according to the failure domain rather than executed as an indiscriminate checklist.

---

## Troubleshooting Approach

Network troubleshooting follows a layered approach.

### Layer 1 — Link

Confirm that the virtual or physical interface is present and operational.

### Layer 2 — Addressing

Confirm that the expected IP address, subnet mask, and gateway are configured.

### Layer 3 — Routing

Confirm that the destination network has a valid route and that return traffic has a valid path.

### Layer 4 — Firewall

Confirm that required traffic is permitted in both directions where applicable.

### Layer 5 — DHCP

Confirm DHCP relay, server reachability, scope configuration, leases, and client addressing.

### Layer 6 — DNS

Confirm DNS server reachability, resolution, and authoritative service state.

### Layer 7 — Tunnel

For WireGuard, verify interface state, peer configuration, handshake, counters, and routed traffic.

### Layer 8 — Application

Only after the underlying network path is confirmed should application-level connectivity be investigated.

---

