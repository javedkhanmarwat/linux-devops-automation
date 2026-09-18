# Network Segmentation

## Purpose

This document describes the network segmentation implemented in the Linux-AIOps practice infrastructure.

The design separates administrative access, core infrastructure services, automation workloads, and DMZ workloads into distinct IPv4 networks.

The objective is to demonstrate controlled network boundaries, predictable routing, and reduced lateral movement between operational zones.

---

## Segmentation Model

The environment uses dedicated networks for different operational responsibilities.

| Zone | Network | Primary Function | Gateway |
|---|---|---|---|
| Management | `10.20.10.0/24` | Administrative access | OPNsense-MGMT |
| INFRA | `10.20.20.0/24` | Core infrastructure services | `10.20.20.1` |
| Automation | `10.20.50.0/24` | Automation workloads | `10.20.50.1` |
| DMZ | `10.20.60.0/24` | DMZ workloads | `10.20.60.1` |
| WireGuard | `10.255.255.0/30` | Routed management tunnel | Point-to-point |

---

## Management Network

### Network

`10.20.10.0/24`

### Purpose

The Management network is the administrative access zone.

It is hosted on the Windows 2 / Management environment and is separated from the infrastructure workload networks.

### Primary Components

| Component | Address | Role |
|---|---|---|
| OPNsense-MGMT | `10.20.10.1` | Management gateway |
| Jumpbox01 | `10.20.10.10` | Administrative access point |

### Security Role

The Management network is the controlled entry point for infrastructure administration.

The intended administrative flow is:

Administrator → Jumpbox01 → OPNsense-MGMT → WireGuard → OPNsense-INFRA → Target Network

Infrastructure hosts should not require direct administrative exposure to the external network.

---

## INFRA Network

### Network

`10.20.20.0/24`

### Purpose

The INFRA network contains core infrastructure services required by the lab.

### Gateway

`10.20.20.1`

The gateway is provided by OPNsense-INFRA.

### Primary Components

| Component | Address | Role |
|---|---|---|
| OPNsense-INFRA | `10.20.20.1` | Network gateway and firewall |
| DNS01 | `10.20.20.10` | Primary infrastructure DNS/DHCP host |
| DNS02 | `10.20.20.11` | Secondary infrastructure DNS/DHCP host |

DNS01 and DNS02 provide the authoritative DNS and DHCP infrastructure used by the lab.

The INFRA network is therefore a core services zone rather than a general-purpose client network.

---

## Automation Network

### Network

`10.20.50.0/24`

### Purpose

The Automation network is dedicated to automation workloads and control-plane activities.

### Gateway

`10.20.50.1`

The gateway is provided by OPNsense-INFRA.

### Primary Component

| Component | Address | Role |
|---|---|---|
| Ansible01 | `10.20.50.10` | Automation control point |

Ansible01 is intentionally separated from the core DNS/DHCP infrastructure network.

This separation allows automation traffic to be controlled independently through routing and firewall policy.

---


## DMZ Network

### Network

`10.20.60.0/24`

### Purpose

The DMZ network is a separate workload zone intended for services that require controlled access from other networks.

### Gateway

`10.20.60.1`

The gateway is provided by OPNsense-INFRA.

### Security Role

The DMZ is separated from the core INFRA network so that traffic between the zones can be controlled through firewall policy.

The presence of a route between networks does not automatically grant unrestricted access.

Required application flows should be explicitly permitted according to the service requirement.

---

## WireGuard Network

### Network

`10.255.255.0/30`

### Purpose

The WireGuard network provides a point-to-point routed tunnel between the Management and Core / Infrastructure environments.

### Endpoints

| Endpoint | Tunnel Address | Role |
|---|---|---|
| OPNsense-MGMT | `10.255.255.2/30` | Management-side tunnel endpoint |
| OPNsense-INFRA | `10.255.255.1/30` | Infrastructure-side tunnel endpoint |

### Routing Role

The WireGuard tunnel provides the path from the Management environment toward the infrastructure-side networks.

It is a routed management connection rather than a flat Layer 2 extension.

---

## Traffic Flow

The primary administrative traffic path is:

Administrator
→ Jumpbox01
→ OPNsense-MGMT
→ WireGuard
→ OPNsense-INFRA
→ Target infrastructure network
→ Target host

Automation traffic originates from Ansible01 on the Automation network and reaches managed infrastructure through the appropriate routed and firewall-controlled path.

Infrastructure services operate primarily within the INFRA network unless communication with another network is required.

DMZ services use explicitly permitted flows to communicate with other zones.

---

## DHCP Relay Boundary

Kea DHCP is hosted on DNS01 and DNS02 in the INFRA network.

DHCP discovery uses broadcast traffic, and normal routers do not forward Layer 2 broadcasts between different IP networks.

Therefore, clients on the Automation and DMZ networks require DHCP relay.

The required logical flow is:

DHCP Client
→ Local Network
→ OPNsense DHCP Relay
→ INFRA Network
→ DNS01 / DNS02
→ Kea DHCP

When enabled on the routed client networks, the relay forwards DHCP requests toward the authoritative Kea service.

OPNsense DHCP reservations are not used as a replacement for the authoritative Kea DHCP architecture.

---


## Security Boundaries

Each network represents a separate operational or security boundary.

### Management Boundary

Administrative access originates from the Management network and uses Jumpbox01 as the controlled entry point.

### INFRA Boundary

Core DNS and DHCP services are kept in the INFRA network.

### Automation Boundary

Automation workloads are isolated from core infrastructure and communicate through controlled routed paths.

### DMZ Boundary

DMZ workloads are separated from core infrastructure and should receive only the network access required for their services.

### Tunnel Boundary

The WireGuard tunnel provides controlled routed connectivity between the two OPNsense environments.

---

## Segmentation Verification

Segmentation verification should confirm both configuration and actual packet flow.

Required checks include:

- Correct interface-to-network mapping
- Correct IP addressing
- Correct default gateways
- Correct routing tables
- Expected routes between network zones
- Firewall policy enforcement
- DHCP relay behavior
- WireGuard tunnel state
- End-to-end connectivity for approved traffic
- Rejection of traffic that should not be permitted

A network is not considered operationally verified simply because an interface or route exists.

Verification must demonstrate the expected traffic path and confirm that security boundaries behave as designed.

---

## Operational Troubleshooting

When troubleshooting a connectivity issue between network zones, use the following order:

1. Confirm the source interface and IP address.
2. Confirm the source default gateway.
3. Confirm the destination address.
4. Check the source routing table.
5. Check the destination routing path.
6. Check firewall rules on the relevant OPNsense interface.
7. If DHCP is involved, check relay and Kea service state.
8. If DNS is involved, verify DNS connectivity and resolution separately.
9. If the path uses WireGuard, check handshake and packet counters.
10. Test the application only after network connectivity is confirmed.

This prevents application symptoms from being mistaken for the original network failure.


## Related Documentation

The networking section is part of the wider infrastructure documentation structure.

Related architecture documentation:

- `docs/01-architecture/README.md`
- `docs/01-architecture/infrastructure-overview.md`
- `docs/01-architecture/network-topology.md`

Detailed networking topics will be documented separately for routing, DHCP relay, firewall boundaries, WireGuard, connectivity verification, and troubleshooting.

---

## Operational Principle

The networking implementation follows a simple operational rule:

> Configuration is not proof of availability.

A production-oriented administrator verifies the complete path:

Interface → Address → Gateway → Route → Firewall → Tunnel → Service → Application

This approach makes troubleshooting repeatable and provides evidence that the infrastructure is functioning as designed.

---

