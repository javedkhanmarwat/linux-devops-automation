# 08 — Security & Hardening

## Purpose

Phase 08 establishes the security and hardening baseline for the Linux-AIOps lab.

The objective is to document practical, industry-aligned Linux security controls while preserving the existing architecture and the operational dependencies established in Phases 01–07.

Practical hardening exercises will be performed separately after the documentation baseline is complete.

---

## Scope

Phase 08 covers:

* Linux security baseline
* SSH hardening
* Host firewalling
* Identity and access control
* Filesystem permissions
* SELinux / AppArmor
* Package and security updates
* Kernel and network hardening
* Logging and auditing
* Service hardening
* Secrets and credentials
* Security verification
* Incident-response baseline
* Security interview scenarios

---

## Platform Scope

The documentation is designed for both major Linux families.

### Red Hat family

* RHEL
* Rocky Linux
* AlmaLinux
* CentOS Stream

### Debian family

* Debian
* Ubuntu

Security principles are documented as common Linux concepts first.

Where implementation differs, the documentation will identify the appropriate platform-specific approach.

Typical differences include:

* Package management
* Firewall tooling
* Mandatory access control
* PAM configuration
* Configuration paths
* Service management details
* Security tooling
* Verification commands

No RHEL-specific or Debian-specific command should be presented as a universal Linux command when the implementation differs between distributions.

---

## Existing Lab Architecture

Phase 08 uses the existing Linux-AIOps architecture.

| System    | FQDN                           |       Address | Primary Role                        |
| --------- | ------------------------------ | ------------: | ----------------------------------- |
| DNS01     | `dns01.linux-aiops.online`     | `10.20.20.10` | Primary DNS / DHCP infrastructure   |
| DNS02     | `dns02.linux-aiops.online`     | `10.20.20.11` | Secondary DNS / DHCP infrastructure |
| Ansible01 | `ansible01.linux-aiops.online` | `10.20.50.10` | Automation / Ansible controller     |

The architecture established in previous phases remains authoritative.

Phase 08 does **not** introduce or restore:

* The old `192.168.190.x` test network
* OPNsense DHCP reservations
* A replacement DHCP architecture
* A replacement DNS architecture
* A different management path

Kea remains the authoritative DHCP implementation established in Phase 04.

---

## Security Design Principles

### Least privilege

Users, services, applications, and automation receive only the permissions required for their intended functions.

### Defense in depth

Security is implemented through multiple independent or complementary controls rather than relying on a single mechanism.

### Minimize attack surface

Unnecessary services, ports, packages, accounts, and privileges should not remain exposed.

### Secure administration

Administrative access should use controlled authentication and authorization mechanisms, with SSH keys used where appropriate.

### Accountability

Security-relevant administrative and system activity should generate useful logs and, where appropriate, audit records.

### Secure configuration

Security configuration should be documented, reproducible, and maintainable.

### Patch management

Operating systems and security-sensitive packages should remain appropriately patched and supported.

### Secret protection

Passwords, private keys, API tokens, VPN credentials, and other secrets must not be committed to Git.

### Continuous verification

A configuration change is not considered successful until its intended security state has been verified.

---

## Security Layers

The Phase 08 security model uses multiple layers:

```text
Network Security
       ↓
Host Firewall
       ↓
Service Exposure
       ↓
Authentication
       ↓
Authorization
       ↓
Filesystem Permissions
       ↓
SELinux / AppArmor
       ↓
Logging / Auditing
       ↓
Backup / Recovery
```

Each layer addresses a different part of the security boundary.

---

## Relationship to Previous Phases

Phase 08 builds on the existing infrastructure:

```text
01 Architecture
      ↓
02 Networking
      ↓
03 DNS / BIND / DDNS
      ↓
04 DHCP / Kea
      ↓
05 High Availability
      ↓
06 Backup & Recovery
      ↓
07 Ansible Automation
      ↓
08 Security & Hardening
```

Security controls must preserve the functionality established by these phases.

Examples:

* Firewall rules must permit required DNS and DHCP traffic.
* SSH hardening must preserve the established administration path.
* Service hardening must not break HA communication.
* Filesystem permissions must remain compatible with BIND and Kea.
* Ansible must retain the access required to manage intended systems.
* Backup and recovery procedures must remain usable after hardening.

---

## Change-Safety Model

Security changes can unintentionally cause service or management outages.

Potentially disruptive changes include:

* SSH authentication changes
* Firewall restrictions
* Disabling services
* PAM changes
* SELinux/AppArmor changes
* Kernel parameter changes
* Permission changes
* Network security changes

The standard workflow is:

```text
Identify dependency
       ↓
Review current configuration
       ↓
Preserve recovery access
       ↓
Apply one logical change
       ↓
Validate configuration
       ↓
Verify runtime state
       ↓
Test dependent services
       ↓
Document result
```

Changes should be performed incrementally and verified before proceeding.

---

## Documentation Map

### 08.1 — Security Baseline

Defines the overall security model, baseline controls, scope, and platform approach.

### 08.2 — SSH Hardening

Covers:

* SSH configuration
* Authentication
* Administrative access
* Root-login policy
* Key authentication
* SSH exposure
* Verification
* Troubleshooting

### 08.3 — Host Firewall

Covers:

* Host firewall concepts
* Required network access
* Inbound and outbound policy
* RHEL-family implementation
* Debian-family implementation
* Verification

### 08.4 — Identity and Access

Covers:

* Users
* Groups
* sudo
* Privilege separation
* Administrative access
* PAM concepts

### 08.5 — Filesystem and Permissions

Covers:

* Ownership
* Permission modes
* ACLs
* Sensitive files
* Service permissions
* Verification

### 08.6 — SELinux / AppArmor

Covers:

* Mandatory access control
* SELinux
* AppArmor
* Enforcement modes
* Policy troubleshooting
* Platform differences

### 08.7 — Patch and Package Security

Covers:

* Security updates
* Package management
* Repository security
* Update strategy
* Package verification

### 08.8 — Kernel and Network Hardening

Covers:

* sysctl
* Network exposure
* IP forwarding
* TCP/IP security considerations
* Kernel security controls

### 08.9 — Logging and Auditing

Covers:

* journald
* Authentication logs
* audit framework
* Security events
* Log retention
* Basic investigation

### 08.10 — Service Hardening

Covers:

* systemd services
* Service exposure
* Service privileges
* Service isolation
* Unnecessary services
* Verification

### 08.11 — Secrets and Credentials

Covers:

* Secret handling
* SSH private keys
* Ansible Vault
* Repository hygiene
* Credential rotation concepts

### 08.12 — Security Verification

Defines repeatable procedures for verifying the security baseline.

### 08.13 — Incident-Response Baseline

Defines the initial workflow for identifying, containing, investigating, recovering from, and documenting Linux security incidents.

### 08.14 — Interview Runbook

Converts Phase 08 knowledge into practical Senior Linux System Administrator interview scenarios.

---

## Configuration Management

Security configuration should be reproducible where practical.

The existing Ansible automation from Phase 07 will eventually be used to automate appropriate security controls.

The workflow is:

```text
Document
   ↓
Understand
   ↓
Manually validate
   ↓
Test safely
   ↓
Troubleshoot
   ↓
Automate
   ↓
Verify
```

Automation should follow successful manual validation rather than replace understanding of the underlying security mechanism.

---

## Git and Secrets

The Git repository contains infrastructure documentation and automation.

The following must never be committed as real values:

* Passwords
* Private SSH keys
* API tokens
* Cloud credentials
* VPN private keys
* Database credentials
* Service credentials
* Ansible Vault passwords

Documentation may contain sanitized examples and configuration patterns.

Sensitive automation data should use an appropriate secret-management mechanism such as Ansible Vault.

---

## Verification Model

Each documented security control should have a corresponding verification procedure.

The general model is:

```text
Expected State
      ↓
Configuration Check
      ↓
Runtime Check
      ↓
Functional Test
      ↓
Log Review
      ↓
Document Result
```

Successful command execution alone does not prove that a security control is correctly implemented.

---

## Phase Completion Criteria

Phase 08 will be considered complete when:

* The security baseline is documented.
* RHEL-family and Debian-family differences are documented where required.
* Security controls are mapped to the existing lab architecture.
* SSH security is documented and verified.
* Host firewalling is documented and verified.
* Identity and access controls are documented.
* Filesystem security is documented.
* SELinux/AppArmor differences are documented.
* Package and patch security is documented.
* Kernel and network hardening is documented.
* Logging and auditing are documented.
* Service hardening is documented.
* Secrets handling is documented.
* Security verification procedures are documented.
* Incident-response procedures are documented.
* Interview scenarios are documented.
* Practical exercises are completed separately and safely.
* Appropriate security controls are identified for future Ansible automation.
* The completed Phase 08 documentation is committed to the repository after review.

---

## Phase 08 Principle

> **Secure the system without breaking the system.**

Security controls must be deliberate, testable, documented, recoverable, and compatible with the existing Linux-AIOps architecture.
