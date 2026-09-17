# Linux-AIOps Infrastructure Architecture

## Purpose

This section defines the authoritative architecture for the Linux-AIOps practice infrastructure.

The architecture documentation describes the infrastructure topology, network segmentation, addressing model, management access, system roles, and major design decisions.

This repository is maintained on Ansible01 and is version-controlled with Git.

---

## Architecture Documents

| Document | Purpose |
|---|---|
| [Infrastructure Overview](infrastructure-overview.md) | Physical, virtual, and logical infrastructure overview |
| [Network Topology](network-topology.md) | Network segments, gateways, routing, and connectivity |
| [IP Addressing](ip-addressing.md) | Authoritative IP addressing and network allocation |
| [Management Access](management-access.md) | Administrative access paths and management architecture |
| [Design Decisions](design-decisions.md) | Important architectural decisions and constraints |

---

## Infrastructure Hosts

| Component | Primary Role | Network / Address | Status |
|---|---|---|---|
| Windows 1 | Core / Infrastructure VMware host | Host system | Verified |
| Windows 2 | Management / Access VMware host | Host system | Verified |
| OPNsense-INFRA | Infrastructure gateway / firewall | INFRA `10.20.20.1` | Verified |
| DNS01 | Primary DNS / DHCP | INFRA `10.20.20.10` | Verified |
| DNS02 | Secondary DNS / DHCP | INFRA `10.20.20.11` | Verified |
| Ansible01 | Ansible automation / Git repository | Automation `10.20.50.10` | Verified |
| OPNsense-MGMT | Management gateway / WireGuard endpoint | WireGuard `10.255.255.2` | Verified |
| Jumpbox01 | Administrative access host | MGMT `10.20.10.10` | Verified |

---

## Network Segments

| Network | Purpose | CIDR |
|---|---|---|
| INFRA | Core infrastructure services | `10.20.20.0/24` |
| Automation | Automation services | `10.20.50.0/24` |
| DMZ | DMZ workloads | `10.20.60.0/24` |
| MGMT | Administrative management | `10.20.10.0/24` |
| WireGuard | Site-to-site management tunnel | `10.255.255.0/30` |

---

## Authoritative Services

The Linux-AIOps infrastructure uses dedicated Linux services for core infrastructure functions.

### DNS

BIND is provided by:

- DNS01
- DNS02

### DHCP

Kea DHCP is provided by:

- DNS01
- DNS02

DHCP scopes are maintained in Kea.

OPNsense DHCP reservations are not used as a replacement for the authoritative Kea DHCP design.

### Automation

Ansible01 provides:

- Ansible automation
- Git repository access
- Infrastructure documentation repository

### Management

Administrative access is provided through:

- Windows 2
- OPNsense-MGMT
- Jumpbox01
- SSH

---

## Documentation Principles

The repository follows these principles:

1. Infrastructure design is documented separately from implementation procedures.
2. Configuration is version-controlled where appropriate.
3. Secrets and private credentials must never be committed to Git.
4. Operational procedures are maintained as runbooks.
5. Changes are validated before being documented as operationally complete.
6. Unverified information is explicitly marked as pending verification.
7. The repository represents the documented desired and operational state of the lab.
8. Git history provides the change history for infrastructure documentation and automation.

---

## Verification Status

Architecture documentation uses explicit verification status.

**Verified** means that the relevant state has been confirmed through direct infrastructure inspection or an established operational test.

**Pending Verification** means that the information is part of the documented architecture but the corresponding current-state verification has not yet been completed.

A component marked **Pending Verification** must not be treated as operationally confirmed until the corresponding verification procedure has been completed.

---

## Change Control

Significant infrastructure changes must follow this workflow:

1. Assess the change.
2. Identify affected components.
3. Implement the change.
4. Verify the resulting state.
5. Update the relevant documentation.
6. Update runbooks where required.
7. Commit the change to Git with a descriptive commit message.

---

## Repository

The infrastructure repository is hosted locally on Ansible01 and synchronized with the configured GitHub remote.

Repository:

`linux-devops-automation`

Default branch:

`main`
