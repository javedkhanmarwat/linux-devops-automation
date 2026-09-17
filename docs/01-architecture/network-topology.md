# Network Topology

## 1. Purpose

This document defines the current network topology of the Linux-AIOps practice infrastructure.

It documents:

- VMware network segmentation
- Infrastructure, Automation, DMZ, and Management networks
- OPNsense routing boundaries
- DNS and DHCP service placement
- DHCP relay architecture
- WireGuard management connectivity
- Administrative access paths
- Network addressing relationships
- Security and segmentation boundaries
- Operational verification status

This document describes the current architecture and separates documented design from operational verification.

---

## 2. Network Architecture Overview

The Linux-AIOps lab is distributed across two Windows hosts running VMware.

### Windows 1 — Core / Infrastructure

Windows 1 hosts the core infrastructure environment:

- OPNsense-INFRA
- DNS01
- DNS02
- Ansible01
- Other infrastructure workloads as required

### Windows 2 — Management / Access

Windows 2 hosts the management environment:

- OPNsense-MGMT
- Jumpbox01

The Management environment provides controlled administrative access to the infrastructure environment.


## 3. VMware Network Segmentation

| Network | CIDR | Purpose |
|---|---|---|
| VMnet18 | 10.20.20.0/24 | INFRA |
| VMnet19 | 10.20.50.0/24 | Automation |
| VMnet17 | 10.20.60.0/24 | DMZ |
| Management | 10.20.10.0/24 | Administrative access |
| WireGuard | 10.255.255.0/30 | OPNsense management tunnel |
| VMnet8 | 192.168.190.0/24 | VMware NAT |

VMware DHCP is disabled for the lab infrastructure networks where Kea DHCP is used.


## 4. High-Level Topology

```text
                         Windows 1
                   Core / Infrastructure
                           |
                    VMware Networks
                           |
          +----------------+----------------+
          |                |                |
       INFRA           Automation           DMZ
   10.20.20.0/24    10.20.50.0/24      10.20.60.0/24
          |                |                |
          +----------------+----------------+
                           |
                    OPNsense-INFRA
                       10.20.20.1
                           |
              +------------+------------+
              |            |            |
            DNS01        DNS02       Ansible01
         10.20.20.10  10.20.20.11   10.20.50.10


                         Windows 2
                   Management / Access
                           |
                    OPNsense-MGMT
                           |
                       Jumpbox01
                     10.20.10.10


             OPNsense-INFRA <=====> OPNsense-MGMT
                    WireGuard 10.255.255.0/30




## 5. Network Roles and Addressing

The lab uses separate network segments for infrastructure services, automation workloads, DMZ workloads, and administrative access.

### INFRA Network

~~~text
Network:     10.20.20.0/24
Gateway:     10.20.20.1
Router:      OPNsense-INFRA
DNS01:       10.20.20.10
DNS02:       10.20.20.11
~~~

The INFRA network hosts core infrastructure services, including the authoritative DNS and centralized DHCP services.

### Automation Network

~~~text
Network:     10.20.50.0/24
Gateway:     10.20.50.1
Router:      OPNsense-INFRA
Ansible01:   10.20.50.10
~~~

The Automation network is used for automation and management workloads such as Ansible01.

### DMZ Network

~~~text
Network:     10.20.60.0/24
Gateway:     10.20.60.1
Router:      OPNsense-INFRA
~~~

The DMZ provides a separate security boundary for workloads that should not reside directly on the INFRA network.

### Management Network

~~~text
Network:     10.20.10.0/24
Jumpbox01:   10.20.10.10
~~~

The Management network is hosted on Windows 2 and provides the administrative access environment.


## 6. OPNsense Routing Boundaries

OPNsense provides the routing and firewall boundary between the network segments.

### OPNsense-INFRA

OPNsense-INFRA is the primary infrastructure router.

    INFRA:          10.20.20.1/24
    Automation:     10.20.50.1/24
    DMZ:            10.20.60.1/24
    WireGuard:      10.255.255.1/30

OPNsense-INFRA provides:

- Inter-network routing
- Firewall enforcement
- DHCP relay for remote DHCP segments
- WireGuard connectivity to OPNsense-MGMT

### OPNsense-MGMT

OPNsense-MGMT provides the management-side network boundary.

    Management:     10.20.10.0/24
    WireGuard:      10.255.255.2/30

Management traffic to infrastructure networks traverses the WireGuard tunnel between the two OPNsense firewalls.


## 7. DNS Architecture

DNS is provided by dedicated Linux infrastructure servers on the INFRA network.

### DNS01 — Primary DNS

DNS01 provides the primary authoritative DNS service for the lab.

    Hostname:       dns01.linux-aiops.online
    IP Address:     10.20.20.10
    Network:        INFRA
    DNS Role:       Primary / Authoritative

DNS01 hosts the primary BIND configuration and authoritative zone data.

### DNS02 — Secondary DNS

DNS02 provides the secondary authoritative DNS service.

    Hostname:       dns02.linux-aiops.online
    IP Address:     10.20.20.11
    Network:        INFRA
    DNS Role:       Secondary / Authoritative

DNS02 maintains a secondary copy of the authoritative DNS zones and provides DNS service redundancy.

### DNS Service Design

The lab uses a primary/secondary DNS architecture rather than relying on OPNsense or VMware DNS services.

DNS responsibilities include:

- Authoritative resolution for the lab domain
- Forward and reverse DNS zones
- Name resolution for infrastructure hosts
- Support for DHCP-driven DNS registration where DDNS is configured
- DNS redundancy through DNS01 and DNS02

DHCP clients should receive DNS01 and DNS02 as their DNS servers through the Kea DHCP configuration.


## 8. DHCP and DHCP Relay

DHCP is provided by the Linux-based Kea DHCP infrastructure on the INFRA network.

### Kea DHCP Servers

DNS01 and DNS02 host the Kea DHCP services.

    DNS01:          10.20.20.10
    DNS02:          10.20.20.11
    DHCP Platform:  Kea DHCP

Kea provides DHCP addressing and network configuration to clients across the lab networks.

The DHCP design includes scopes for:

- INFRA: 10.20.20.0/24
- Automation: 10.20.50.0/24
- DMZ: 10.20.60.0/24

DHCP options provide clients with the appropriate default gateway and DNS servers.

### DHCP Relay

Clients on the Automation and DMZ networks cannot reach the DHCP servers through local broadcast traffic because DHCP broadcasts do not cross routed network boundaries.

OPNsense-INFRA therefore provides DHCP relay functionality for the remote DHCP segments.

    Automation gateway: 10.20.50.1
    DMZ gateway:        10.20.60.1
    DHCP servers:       10.20.20.10, 10.20.20.11

The relay forwards DHCP requests from the remote network segments to the Kea DHCP servers on the INFRA network.

### DHCP Ownership

The architecture intentionally separates DHCP responsibilities:

- Kea provides DHCP services and address scopes.
- OPNsense provides DHCP relay and routing.
- VMware DHCP is disabled for the lab networks using Kea.
- OPNsense DHCP server/reservations are not used as the primary DHCP implementation.

This prevents multiple DHCP authorities from operating on the same lab networks.


## 9. Management and Administrative Access

Administrative access to the infrastructure is performed through the dedicated Management network hosted on Windows 2.

### Jumpbox01

Jumpbox01 is the primary administrative access host.

    Hostname:       jumpbox01.linux-aiops.online
    IP Address:     10.20.10.10
    Network:        Management
    Purpose:        Administrative access / jump host

Administrators use Jumpbox01 as the controlled entry point for accessing infrastructure systems.

### Management Access Path

The intended management path is:

    Administrator
        |
        v
    Jumpbox01
    10.20.10.10
        |
        v
    OPNsense-MGMT
        |
        | WireGuard
        v
    OPNsense-INFRA
        |
        +------------------+
        |                  |
        v                  v
    INFRA Network      Automation Network
    10.20.20.0/24      10.20.50.0/24

This design keeps administrative access separate from the infrastructure and automation networks.

### SSH Administration

SSH is the primary remote administration protocol for Linux systems.

Administrative access should use:

- Jumpbox01 as the management entry point
- SSH key-based authentication
- Hostname-based access where DNS is available
- Controlled firewall rules between management and infrastructure networks

The management architecture is designed so that infrastructure hosts do not need to be directly exposed to the external network.


## 10. WireGuard Management Connectivity

WireGuard provides the secure routed connection between the Management environment on Windows 2 and the Core / Infrastructure environment on Windows 1.

### WireGuard Tunnel

The point-to-point WireGuard network is:

    Network:        10.255.255.0/30
    OPNsense-INFRA: 10.255.255.1/30
    OPNsense-MGMT:  10.255.255.2/30

The tunnel provides a controlled routing path between the Management and Infrastructure environments.

### OPNsense-INFRA WireGuard Endpoint

OPNsense-INFRA uses the WireGuard address:

    10.255.255.1/30

The INFRA side provides the routing boundary toward the infrastructure networks.

Relevant routed network:

    INFRA:       10.20.20.0/24
    Automation:  10.20.50.0/24

### OPNsense-MGMT WireGuard Endpoint

OPNsense-MGMT uses the WireGuard address:

    10.255.255.2/30

The Management side provides the administrative access path from:

    Management: 10.20.10.0/24

### Routing Design

The intended routing relationship is:

    Management Network
    10.20.10.0/24
            |
            v
    OPNsense-MGMT
    10.255.255.2
            |
            | WireGuard
            |
    10.255.255.1
    OPNsense-INFRA
            |
            +----------------------+
            |                      |
            v                      v
    INFRA Network            Automation Network
    10.20.20.0/24            10.20.50.0/24

WireGuard is used for routed management connectivity rather than exposing infrastructure services directly to the external network.

### Operational Status

The architecture defines the intended WireGuard connectivity. Tunnel handshake, packet flow, routing, and firewall behavior are verified separately as part of operational validation.


## 11. Operational Verification Status

This section separates the documented architecture from the current operational state of the lab.

The architecture described in this document represents the intended lab network design and the infrastructure configuration being implemented. Individual services and connectivity paths are verified through dedicated operational tests and troubleshooting procedures.

### Verification Areas

The following infrastructure areas require operational verification:

- Kea DHCP service availability on DNS01 and DNS02
- Kea DHCP scope configuration for INFRA, Automation, and DMZ
- DHCP relay operation on OPNsense-INFRA
- BIND authoritative DNS service on DNS01
- BIND secondary DNS service on DNS02
- DNS zone synchronization between DNS01 and DNS02
- DHCP/DDNS integration where configured
- OPNsense routing between network segments
- OPNsense firewall policy enforcement
- WireGuard tunnel handshake and packet flow
- Management-to-INFRA routing
- Management-to-Automation routing
- SSH access through Jumpbox01
- Ansible01 connectivity and administrative access

### Verification Principle

Operational verification must be performed against the actual running configuration rather than assumed from the architecture documentation.

A service is considered operational only after the relevant configuration, service state, connectivity, and functional behavior have been verified.

### Documentation Boundary

This document defines the network architecture and its intended relationships.

Detailed implementation procedures, command output, troubleshooting records, configuration changes, and recovery procedures should be maintained in the appropriate service-specific documentation.

Examples include:

- DNS and BIND documentation
- Kea DHCP documentation
- OPNsense routing and firewall documentation
- WireGuard documentation
- SSH and management access documentation
- Ansible automation documentation

This separation keeps the architecture document stable while allowing operational runbooks to evolve independently.
