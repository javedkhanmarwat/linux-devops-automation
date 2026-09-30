# Infrastructure Overview

## Purpose

This document defines the high-level Linux-AIOps infrastructure architecture, including virtualization, logical networks, core services, administrative access, security boundaries, and recovery principles.

## 1. Compute and Virtualization

The compute layer uses an enterprise virtualization platform such as VMware ESXi/vSphere. Infrastructure services are deployed as virtual machines or virtual network appliances according to their role.

Service dependencies are defined by network, DNS, identity, authentication, authorization, and application requirements rather than by a particular virtualization host.

Logical workload placement is organized into Management, Infrastructure, Automation, and DMZ/application domains.

## 2. Network Architecture

| Network | CIDR | Purpose |
|---|---|---|
| Management | 10.20.10.0/24 | Controlled administrative access |
| Infrastructure | 10.20.20.0/24 | Core infrastructure services |
| Automation | 10.20.50.0/24 | Automation and operational tooling |
| DMZ | 10.20.60.0/24 | Application workloads |
| WireGuard transit | 10.255.255.0/30 | Secure management/infrastructure routing |

Network boundaries are enforced through routing and firewall policy.

## 3. Core Infrastructure

| System | Address | Role |
|---|---:|---|
| DNS01 | 10.20.20.10 | BIND authoritative DNS, Kea DHCP primary |
| DNS02 | 10.20.20.11 | BIND secondary DNS, Kea DHCP standby |
| Identity01 | 10.20.20.20 | Centralized identity and authentication services |
| Ansible01 | 10.20.50.10 | Ansible control and automation |
| Jumpbox01 | 10.20.10.10 | Controlled administrative entry point |

DNS01/DNS02 provide redundant DNS and DHCP infrastructure. Identity01 is the designated centralized identity and authentication platform for the Phase 09 architecture. Identity services and associated time synchronization will be operationally verified during implementation.

NTP is treated as an independent infrastructure service even when hosted with identity services; it can be separated onto dedicated infrastructure without changing the client-facing architecture.

## 4. Administrative Access

```text
Administrator
     |
     v
Jumpbox01
     |
     v
Approved routed path
     |
     v
Managed Linux host
     |
     v
Central identity / host authorization
```

FreeIPA provides centralized identity. Access is controlled through groups, host groups, HBAC, sudo policies, SSH controls, and audit logging.

The Jumpbox is the controlled access point; it is not the authorization authority.

## 5. Application Access

Application users follow a separate path:

```text
User
 |
 v
Web / Application
 |
 v
Application authentication
 |
 v
Application authorization
 |
 +--> Course material
 +--> Documents / PDFs
 +--> Lab portal
```

Application authentication may integrate with centralized identity through the protocol supported by the application, such as LDAP, SAML, or OIDC.

Application access does not grant infrastructure administrator access.

## 6. Addressing and Naming

```text
Kea reservation
      |
      v
IP address
      |
      v
BIND forward/reverse DNS
      |
      v
FQDN
```

Stable infrastructure addresses use centralized DHCP reservations where appropriate. DNS provides authoritative forward and reverse resolution.

## 7. Security

The architecture applies defense in depth through:

- Network segmentation
- Stateful firewall policy
- Controlled administration
- Centralized identity
- Least-privilege authorization
- SSH hardening
- Host firewalls
- SELinux/AppArmor where applicable
- Logging and auditing
- Patch/configuration management
- Backup and recovery

## 8. Recovery

Critical services require documented backup, restoration, verification, and recovery procedures.

Recovery procedures should define:

1. Preconditions and access
2. Backup/source configuration
3. Restoration order
4. Service dependencies
5. Verification
6. Rollback or escalation

The general dependency order is:

```text
Network/security
      |
      v
DNS/DHCP
      |
      v
Identity/time
      |
      v
Automation
      |
      v
Applications
      |
      v
Monitoring/logging validation
```

Detailed recovery commands belong in service-specific runbooks and must be tested periodically.
