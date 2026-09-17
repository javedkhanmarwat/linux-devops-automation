# Linux-AIOps Infrastructure Overview

## Purpose

This document describes the physical, virtual, and logical infrastructure architecture of the Linux-AIOps practice environment.

It identifies the major infrastructure hosts, VMware networks, network gateways, service systems, and administrative access components.

This document describes architecture and current known state. Detailed configuration procedures are maintained separately in the appropriate runbooks.

---

## 1. High-Level Architecture

The Linux-AIOps environment is distributed across two Windows VMware hosts.

### Windows 1 — Core / Infrastructure Host

Windows 1 hosts the core infrastructure virtual machines and networks.

Primary infrastructure networks:

- INFRA: `10.20.20.0/24`
- Automation: `10.20.50.0/24`
- DMZ: `10.20.60.0/24`
- VMware NAT: `192.168.190.0/24`

The primary infrastructure gateway is OPNsense-INFRA.

Core infrastructure services include:

- DNS01
- DNS02
- Ansible01

### Windows 2 — Management / Access Host

Windows 2 provides the separate management and administrative access environment.

The management network is:

- MGMT: `10.20.10.0/24`

The management environment contains:

- OPNsense-MGMT
- Jumpbox01

Administrative access to the infrastructure is performed through the management environment.

---

## 2. Physical / Virtual Host Architecture

| Host | Role | Primary Function |
|---|---|---|
| Windows 1 | Core / Infrastructure VMware host | Hosts core infrastructure VMs and networks |
| Windows 2 | Management / Access VMware host | Hosts management and administrative access VMs |

The Windows hosts provide the VMware virtualization layer for the Linux-AIOps practice infrastructure.

---

## 3. Core Infrastructure

### OPNsense-INFRA

OPNsense-INFRA provides the primary infrastructure gateway and firewall function for the core infrastructure environment.

Primary INFRA address:

`10.20.20.1/24`

It provides network connectivity between the infrastructure network and other configured network segments.

It also provides the routing/firewall point used by the infrastructure environment.

### DNS01

DNS01 is a core infrastructure Linux server providing:

- Primary BIND DNS
- Kea DHCP

INFRA address:

`10.20.20.10/24`

### DNS02

DNS02 is the secondary infrastructure Linux server providing:

- Secondary BIND DNS
- Kea DHCP

INFRA address:

`10.20.20.11/24`

DNS01 and DNS02 are designed to provide redundant DNS and DHCP infrastructure.

Operational HA status is documented and verified separately from this architecture overview.

### Ansible01

Ansible01 is the automation and infrastructure documentation server.

Automation address:

`10.20.50.10/24`

Primary functions:

- Ansible automation
- Git repository
- Infrastructure documentation
- Automation control point

The repository used for this infrastructure is:

`linux-devops-automation`

---

## 4. Management Infrastructure

### OPNsense-MGMT

OPNsense-MGMT provides the management-side gateway and WireGuard endpoint.

Its WireGuard tunnel address is:

`10.255.255.2/30`

The management-side network is:

`10.20.10.0/24`

WireGuard operational status is maintained separately and must not be assumed to be functional solely from the architectural configuration.

### Jumpbox01

Jumpbox01 is the primary administrative access host within the management environment.

MGMT address:

`10.20.10.10/24`

Administrative SSH access to infrastructure systems can be initiated from the jumpbox.

---

## 5. VMware Network Segmentation

The VMware environment uses separate virtual networks to isolate infrastructure functions.

| VMware Network | Logical Network | CIDR | Primary Purpose |
|---|---|---|---|
| VMnet18 | INFRA | `10.20.20.0/24` | Core infrastructure services |
| VMnet19 | Automation | `10.20.50.0/24` | Automation services |
| VMnet17 | DMZ | `10.20.60.0/24` | DMZ workloads |
| VMnet8 | NAT | `192.168.190.0/24` | NAT-based connectivity |

VMware DHCP is disabled for the infrastructure networks where Kea provides DHCP.

Kea is the authoritative DHCP service for the configured lab scopes.

---

## 6. Network Roles

### INFRA Network

CIDR:

`10.20.20.0/24`

Primary role:

Core infrastructure services.

Known systems include:

- OPNsense-INFRA
- DNS01
- DNS02

### Automation Network

CIDR:

`10.20.50.0/24`

Primary role:

Automation services.

Known system:

- Ansible01

### DMZ Network

CIDR:

`10.20.60.0/24`

Primary role:

DMZ workloads.

The network exists as a separate security and workload segment.

### MGMT Network

CIDR:

`10.20.10.0/24`

Primary role:

Administrative management.

Known system:

- Jumpbox01

### WireGuard Network

CIDR:

`10.255.255.0/30`

Primary role:

Site-to-site management connectivity between the two OPNsense instances.

Known tunnel endpoints:

- OPNsense-INFRA: `10.255.255.1`
- OPNsense-MGMT: `10.255.255.2`

The tunnel's operational handshake/connectivity status is verified separately.

---

## 7. Administrative Access Path

The intended administrative access architecture is:

```text
Administrator
    |
    v
Windows 2
    |
    v
OPNsense-MGMT
    |
    v
WireGuard
    |
    v
OPNsense-INFRA
    |
    +--------------------+
    |                    |
    v                    v
Jumpbox01            Infrastructure Networks
    |
    v
SSH
    |
    +-------------------+
    |                   |
    v                   v
Ansible01           Other Linux Hosts

```
---

## 8. Service Ownership Model

Core infrastructure services are intentionally separated by function.

| Service | Authoritative System |
|---|---|
| DNS | BIND on DNS01 / DNS02 |
| DHCP | Kea on DNS01 / DNS02 |
| Routing / Firewall | OPNsense |
| Automation | Ansible01 |
| Git Repository | Ansible01 / Git remote |
| Administrative Access | Windows 2 / Jumpbox01 |
| Site-to-Site Management Tunnel | WireGuard between OPNsense instances |

This separation prevents infrastructure roles from being unnecessarily coupled.

---

## 9. Documentation Boundary

This document defines **what the infrastructure is** and **how the major components relate to each other**.

The following are documented separately:

- Detailed IP allocation
- Routing tables
- Firewall rules
- BIND configuration
- Kea configuration
- DHCP relay configuration
- WireGuard configuration
- Backup and recovery procedures
- Ansible implementation
- Cloudflare configuration
- Troubleshooting procedures

---

## 10. Verification Status

The architecture described here is based on the current Linux-AIOps lab design and verified infrastructure information available during documentation.

Operational functionality must be verified independently.

In particular:

- DNS service health requires service-level verification.
- DHCP HA requires Kea HA verification.
- DHCP relay requires end-to-end DHCP testing.
- WireGuard requires handshake and traffic verification.
- Routing and firewall paths require connectivity testing.

Architecture presence must not be interpreted as proof of operational availability.

---

## 11. Related Documentation

- [Architecture Index](README.md)
- [Network Topology](network-topology.md)
- [IP Addressing](ip-addressing.md)
- [Management Access](management-access.md)
- [Design Decisions](design-decisions.md)
