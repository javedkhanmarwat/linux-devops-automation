# Network Topology

## Purpose

This document defines the logical network topology, gateways, security boundaries, routing relationships, infrastructure placement, and administrative paths.

The topology is independent of the physical or virtualization-host implementation.

## 1. Logical Topology

```text
Management 10.20.10.0/24
          |
     OPNsense-MGMT
       10.20.10.1
          |
   WireGuard 10.255.255.0/30
          |
     OPNsense-INFRA
       10.20.20.1
          |
    +-----+-------------------+
    |                         |
Infrastructure            Automation
10.20.20.0/24            10.20.50.0/24
    |                         |
DNS01 DNS02 Identity01   Ansible01 Web01

          DMZ
     10.20.60.0/24
          |
     Application workloads
```

## 2. Management

**CIDR:** `10.20.10.0/24`
**Gateway:** `10.20.10.1`

Primary purpose:

- Controlled administration
- Jumpbox services
- Management tooling

Jumpbox01 (`10.20.10.10`) is the designated administrative entry point.

## 3. Infrastructure

**CIDR:** `10.20.20.0/24`
**Gateway:** `10.20.20.1`

Primary services:

- DNS01 — `10.20.20.10`
- DNS02 — `10.20.20.11`
- Identity01 — `10.20.20.20`

Infrastructure services should expose only required protocols to authorized networks.

## 4. Automation

**CIDR:** `10.20.50.0/24`
**Gateway:** `10.20.50.1`

Primary systems:

- Ansible01 — `10.20.50.10`
- Web01 — `10.20.50.30`

Automation access follows least privilege and required management protocols.

## 5. DMZ

**CIDR:** `10.20.60.0/24`
**Gateway:** `10.20.60.1`

The DMZ contains application-facing workloads. Infrastructure access is explicitly permitted by firewall policy rather than unrestricted east-west connectivity.

## 6. WireGuard Transit

| Endpoint | Address |
|---|---:|
| OPNsense-INFRA | 10.255.255.1 |
| OPNsense-MGMT | 10.255.255.2 |

WireGuard provides encrypted transport between the management and infrastructure security domains. It does not replace host authentication, authorization, or firewall controls.

## 7. Administrative Path

```text
Administrator
     |
Management Network
     |
Jumpbox01
     |
Approved routed path
     |
Target Linux host
     |
Host authentication/authorization
```

Network reachability, authentication, authorization, and privilege elevation are separate controls.

## 8. DHCP and DNS

Kea provides authoritative DHCP. BIND provides authoritative DNS.

Infrastructure addressing follows:

```text
DHCP reservation -> IP -> DNS forward/reverse records -> FQDN
```

DHCP relay is used where DHCP clients and servers are separated by routing boundaries.

## 9. Recovery

Network recovery should restore, in order:

1. Security gateways and routing
2. WireGuard transit
3. Firewall policy
4. DNS
5. DHCP
6. NTP and identity reachability
7. Automation
8. Application paths

Verify both required connectivity and security boundaries after restoration.
