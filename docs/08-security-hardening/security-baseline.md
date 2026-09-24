# 08.2 — Security Baseline

## Purpose

This document defines the baseline security requirements for the Linux-AIOps environment.

The baseline provides a common security model before individual controls such as SSH hardening, firewall configuration, access control, mandatory access control, and kernel hardening are implemented.

The baseline is designed to support both:

* Red Hat-family Linux systems
* Debian-family Linux systems

The controls described here are security requirements and design guidance. They are not automatically applied to the lab during the documentation phase.

---

## Security Objectives

The Linux-AIOps security baseline has the following objectives:

1. Reduce unnecessary attack surface.
2. Protect administrative access.
3. Apply least privilege.
4. Restrict unnecessary network exposure.
5. Protect system and service configuration.
6. Protect credentials and secrets.
7. Maintain useful security logs and audit information.
8. Keep software appropriately patched.
9. Preserve service availability while applying security controls.
10. Provide repeatable security verification.
11. Support secure automation through Ansible.
12. Maintain recoverability after configuration failure or security incidents.

Security must be implemented without breaking the DNS, DHCP, HA, backup, recovery, or automation functions already established in the lab.

---

# 1. Security Model

The lab uses a layered security model.

```text
                    External / Untrusted Network
                              |
                              v
                     Network Perimeter
                              |
                              v
                     Routed Lab Networks
                              |
                              v
                    Host Firewall / ACL
                              |
                              v
                     Exposed Services
                              |
                    +---------+---------+
                    |                   |
                    v                   v
              Authentication     Authorization
                    |                   |
                    +---------+---------+
                              |
                              v
                     Filesystem Security
                              |
                              v
                    SELinux / AppArmor
                              |
                              v
                    Logging / Auditing
                              |
                              v
                     Backup / Recovery
```

No single security mechanism is considered sufficient by itself.

For example:

* A firewall does not replace authentication.
* SSH keys do not replace authorization.
* File permissions do not replace mandatory access control.
* Logging does not prevent an attack.
* Backups do not prevent compromise.
* Ansible automation does not replace security verification.

---

# 2. Existing Lab Security Context

The baseline applies to the existing systems.

| System    |       Address | Primary Role                        |
| --------- | ------------: | ----------------------------------- |
| DNS01     | `10.20.20.10` | Primary DNS / DHCP infrastructure   |
| DNS02     | `10.20.20.11` | Secondary DNS / DHCP infrastructure |
| Ansible01 | `10.20.50.10` | Ansible automation controller       |

The existing network architecture remains authoritative.

The security baseline must operate within the established network structure rather than creating a replacement design.

---

# 3. Trust Boundaries

Security decisions must consider the trust boundary between networks, hosts, services, and users.

The existing environment contains separate infrastructure and automation network segments.

Important boundaries include:

```text
Management / Administrative Access
              |
              v
        Infrastructure
              |
       +------+------+
       |             |
      DNS           DHCP
       |             |
       +------+------+
              |
        Automation
              |
          Ansible01
```

Traffic crossing a network boundary should be explicitly justified.

A service should not be exposed on every interface merely because the service is required on one network.

---

# 4. Attack Surface

The security baseline treats the following as major attack-surface categories.

## 4.1 Network services

Examples include:

* DNS
* DHCP
* SSH
* Ansible-related communication
* Management services
* Monitoring services where introduced

Only required services should listen on required interfaces.

## 4.2 Administrative access

Administrative access is a high-value security boundary.

Controls include:

* Controlled SSH access
* Strong authentication
* Least privilege
* Restricted administrative paths
* Logging of administrative activity

## 4.3 Operating-system packages

Unnecessary packages increase the potential attack surface.

Packages should be:

* Required
* Supported
* Appropriately patched
* Obtained from trusted repositories

## 4.4 Running services

Services should be reviewed periodically.

The administrator should understand:

* Why a service is running
* Which user runs it
* Which ports it listens on
* Which interfaces it binds to
* Which files it can access
* Which network dependencies it requires

## 4.5 Credentials and secrets

Credentials can provide direct access to infrastructure.

Secrets therefore require protection throughout their lifecycle:

```text
Creation
   ↓
Storage
   ↓
Use
   ↓
Rotation
   ↓
Revocation
   ↓
Secure disposal
```

---

# 5. Minimum Host Security Baseline

Each Linux host should meet the following minimum baseline.

## 5.1 Supported operating system

The operating system should be within a supported lifecycle where practical.

Security updates should be available from trusted repositories.

## 5.2 Appropriate patch level

Security-sensitive updates should be applied according to an established maintenance process.

The objective is not simply to run the newest package version.

The objective is to maintain an appropriate supported and patched state without introducing unnecessary operational risk.

## 5.3 Minimized services

Only required services should be enabled.

Unnecessary network-facing services should not remain active.

## 5.4 Host firewall

A host firewall should enforce the intended network policy.

Rules must be based on actual service requirements rather than simply allowing broad network access.

## 5.5 Secure administrative access

Administrative access should:

* Use controlled authentication.
* Prefer SSH keys where appropriate.
* Restrict unnecessary authentication methods.
* Apply least privilege.
* Avoid unnecessary direct root access.
* Be auditable.

## 5.6 File permissions

Sensitive files should have appropriate:

* Ownership
* Group ownership
* Permission modes
* ACLs where required

Service configuration files should not be writable by unauthorized users.

## 5.7 Mandatory access control

Where the platform provides an active mandatory access-control framework, it should be understood and managed rather than unnecessarily disabled.

RHEL-family systems commonly use SELinux.

Debian/Ubuntu systems commonly use AppArmor, although the exact security configuration depends on the distribution and deployment.

## 5.8 Logging

Important system and security events should be logged.

At minimum, administrators should be able to investigate:

* Authentication activity
* Privileged activity
* Service failures
* Security policy violations
* Important system events

## 5.9 Time synchronization

Accurate system time is important for:

* Log correlation
* Authentication
* Troubleshooting
* Incident investigation
* Distributed services

Time synchronization should therefore be maintained on infrastructure hosts.

---

# 6. Identity and Access Baseline

Access should follow least privilege.

## User accounts

Each administrative user should have an identifiable account.

Shared administrative accounts should be avoided unless there is a documented operational requirement.

## Privileged access

Administrative privileges should be granted only when required.

Where possible:

```text
Normal user
    |
    +----> authorized sudo operation
                 |
                 v
          privileged command
```

rather than operating continuously as root.

## Service accounts

Services should run with dedicated service identities where supported.

A service account should not receive unnecessary interactive or administrative privileges.

## Account lifecycle

Accounts should have a defined lifecycle:

```text
Create
  ↓
Authorize
  ↓
Use
  ↓
Review
  ↓
Disable / Remove
```

Unused accounts should not remain indefinitely enabled.

---

# 7. SSH Security Baseline

SSH is a primary administrative control and therefore requires dedicated hardening.

The baseline requires review of:

* Listening interfaces
* Listening port
* Authentication methods
* Root login policy
* Password authentication
* Public-key authentication
* Allowed users/groups
* SSH protocol configuration
* Session controls
* Logging

Detailed implementation is documented in:

```text
docs/08-security-hardening/ssh-hardening.md
```

Any SSH change must preserve a verified administrative recovery path before existing access is restricted.

---

# 8. Firewall Security Baseline

The firewall should follow a least-access model.

The process is:

```text
Required service
      ↓
Required protocol
      ↓
Required source
      ↓
Required destination
      ↓
Required port
      ↓
Firewall rule
```

Avoid rules such as:

```text
Allow everything from everywhere
```

when a narrower rule can satisfy the requirement.

Firewall configuration must consider legitimate infrastructure traffic, including:

* DNS
* DHCP
* SSH
* HA communication
* Ansible management
* Required management traffic
* Backup/recovery traffic where applicable

The exact rules must be derived from the actual architecture and service requirements.

---

# 9. DNS and DHCP Security Dependencies

Security controls must not break the established DNS and DHCP architecture.

## DNS

DNS security considerations include:

* Restricting unnecessary recursive access
* Protecting zone data
* Controlling zone transfers
* Protecting dynamic-update mechanisms
* Restricting administrative access
* Monitoring service logs

DNS01 and DNS02 must retain the communication required for the established DNS and HA design.

## DHCP

Kea is the authoritative DHCP implementation in this environment.

Security controls must preserve:

* DHCP client communication
* DHCP relay traffic where applicable
* Kea service communication
* HA communication where configured
* DDNS communication
* Administrative access

OPNsense DHCP reservations are not part of this architecture.

---

# 10. Ansible Security Baseline

Ansible01 is an administrative automation system and therefore requires additional protection.

Security considerations include:

* Protecting the Ansible controller
* Restricting SSH access
* Protecting private keys
* Protecting inventory data
* Protecting variables containing sensitive information
* Avoiding plaintext secrets
* Reviewing playbook privileges
* Using least privilege where practical
* Controlling who can execute automation

Automation credentials should not be committed to Git.

Where secrets are required, an appropriate mechanism such as Ansible Vault should be considered.

---

# 11. Filesystem Security Baseline

Security-sensitive areas require controlled permissions.

Examples include:

```text
/etc
/etc/ssh
/etc/sudoers*
/var/lib
/var/log
/root
/home
service-specific configuration directories
private key locations
```

The exact ownership and permissions depend on the service and operating system.

Do not blindly apply a single permission model to every file.

For service data, the service's documented runtime identity and access requirements must be considered.

---

# 12. SELinux and AppArmor Baseline

Mandatory access control provides an additional security layer beyond traditional Unix permissions.

## RHEL family

SELinux is commonly the primary mandatory access-control framework.

The security baseline should favor:

* Enforcing mode where supported and appropriate
* Correct contexts
* Policy-based access
* Proper troubleshooting rather than disabling SELinux as the first response

## Debian family

AppArmor is commonly available and widely used on Debian-derived systems, particularly Ubuntu.

The baseline should favor:

* Active profiles where appropriate
* Understanding profile restrictions
* Reviewing denials
* Adjusting policy correctly rather than disabling protection unnecessarily

The correct framework depends on the actual distribution and deployment.

---

# 13. Package and Patch Security

Package management is part of the security lifecycle.

The administrator should regularly review:

* Operating-system updates
* Security advisories
* Installed packages
* Unnecessary packages
* Repository configuration
* Package integrity where required

### RHEL family

Typical package-management tooling includes:

```text
dnf
```

### Debian family

Typical package-management tooling includes:

```text
apt
```

The commands differ, but the security objective is the same:

```text
Trusted repository
      ↓
Security update
      ↓
Controlled installation
      ↓
Verification
      ↓
Service validation
```

---

# 14. Kernel and Network Baseline

Kernel and network settings should be hardened only when the security or operational requirement is understood.

Potential areas include:

* IP forwarding
* Reverse-path filtering
* Source routing
* ICMP behavior
* TCP/IP controls
* Network exposure
* Kernel security settings

The lab must not blindly apply generic internet hardening scripts.

Some kernel/network settings can interfere with:

* Routing
* DHCP relay
* DNS
* WireGuard
* HA communication
* Ansible connectivity

Therefore, each setting must be evaluated against the existing architecture.

---

# 15. Logging and Auditing Baseline

Logging should support both operations and security investigation.

Important categories include:

### Authentication

Examples:

* Successful login
* Failed login
* sudo activity
* SSH events

### Services

Examples:

* Service start/stop
* Service failure
* Configuration errors
* Unexpected termination

### Security controls

Examples:

* Firewall events
* SELinux denials
* AppArmor denials
* Audit events

### Infrastructure services

Examples:

* BIND events
* Kea events
* DDNS events
* HA-related events

Logs should be retained long enough to support meaningful troubleshooting and investigation, subject to the environment's storage and operational requirements.

---

# 16. Secrets Management Baseline

The following must not be committed as plaintext secrets:

* Passwords
* SSH private keys
* API tokens
* VPN private keys
* Cloud credentials
* Database credentials
* Service credentials
* Ansible Vault passwords

The Git repository should contain:

* Sanitized configuration examples
* Templates
* Documentation
* Automation code
* Non-sensitive defaults

Sensitive values should be supplied through an appropriate secure mechanism.

---

# 17. Backup and Recovery Relationship

Security and recovery are closely related.

A secure system still requires recovery capability.

The existing backup and recovery architecture must therefore remain usable after security hardening.

Security controls should not prevent legitimate recovery operations.

At the same time, backup data should receive appropriate protection because compromised backups can undermine recovery.

Security considerations include:

* Backup access control
* Backup permissions
* Credential protection
* Backup integrity
* Restore verification
* Separation of administrative privileges where practical

Detailed backup procedures remain documented in Phase 06.

---

# 18. Git Security

The Git repository is part of the infrastructure management process.

Before committing security-related changes:

```text
Review files
     ↓
Search for secrets
     ↓
Review configuration changes
     ↓
Check permissions / ownership examples
     ↓
Review Ansible variables
     ↓
Commit
```

A clean Git working tree does not prove that a repository is free of secrets.

Secret scanning and manual review should be part of the workflow where appropriate.

---

# 19. Security Change Management

Security changes must follow controlled change management.

For a potentially disruptive change:

### Step 1 — Identify dependency

Determine which service, host, network, or management path depends on the configuration.

### Step 2 — Review current state

Understand the existing configuration before changing it.

### Step 3 — Preserve recovery access

Ensure an alternative administrative path exists before changing remote-access controls.

### Step 4 — Apply one logical change

Avoid changing SSH, firewall, PAM, SELinux, and kernel settings simultaneously.

### Step 5 — Validate

Check configuration syntax and service state.

### Step 6 — Functional test

Confirm the service still performs its intended function.

### Step 7 — Review logs

Look for errors, denials, or unexpected behavior.

### Step 8 — Document

Record the final configuration and verification result.

---

# 20. Security Verification Model

Security controls must be verified at multiple levels.

## Configuration verification

Determine whether the intended configuration exists.

## Runtime verification

Determine whether the running system is actually using that configuration.

## Functional verification

Determine whether required services still work.

## Security verification

Determine whether the intended restriction or protection is actually effective.

## Operational verification

Determine whether monitoring, logging, automation, backup, and recovery still function.

The model is:

```text
Configuration
     ↓
Runtime
     ↓
Function
     ↓
Security
     ↓
Operations
```

---

# 21. Baseline Control Matrix

| Security Area | Baseline Requirement                   | Verification                         |
| ------------- | -------------------------------------- | ------------------------------------ |
| OS            | Supported and appropriately patched    | Package/update review                |
| SSH           | Controlled administrative access       | SSH configuration + login test       |
| Accounts      | Least privilege                        | User/group/sudo review               |
| Firewall      | Required traffic only                  | Rules + connectivity tests           |
| Services      | Unnecessary services minimized         | Service/listening-port review        |
| Permissions   | Sensitive files protected              | Ownership/mode/ACL review            |
| MAC           | SELinux/AppArmor appropriately managed | Status + policy review               |
| Packages      | Trusted repositories and updates       | Package/repository review            |
| Kernel        | Required hardening only                | sysctl/configuration review          |
| Logging       | Security-relevant events available     | Journal/log review                   |
| Auditing      | Appropriate audit coverage             | Audit configuration review           |
| Secrets       | No plaintext secrets in Git            | Repository review                    |
| Ansible       | Controlled automation access           | Inventory/playbook/credential review |
| Backup        | Recovery remains possible              | Restore verification                 |
| DNS           | Required DNS operation preserved       | DNS functional tests                 |
| DHCP          | Required DHCP operation preserved      | Lease/relay verification             |
| HA            | HA communication preserved             | HA status verification               |

---

# 22. Security Baseline by Platform

The security principles remain the same across distributions.

| Area                      | RHEL Family               | Debian Family                    |
| ------------------------- | ------------------------- | -------------------------------- |
| Package management        | `dnf`                     | `apt`                            |
| Common firewall framework | `firewalld` / nftables    | nftables / UFW where appropriate |
| Mandatory access control  | SELinux commonly used     | AppArmor commonly used           |
| Service manager           | systemd                   | systemd                          |
| SSH server                | OpenSSH                   | OpenSSH                          |
| Logging                   | journald + system logging | journald + system logging        |
| Auditing                  | audit framework           | audit framework                  |
| Kernel controls           | sysctl                    | sysctl                           |
| File permissions          | POSIX permissions / ACL   | POSIX permissions / ACL          |

This table describes common implementations, not mandatory configurations.

The actual operating system must always be checked before applying platform-specific commands.

---

# 23. Security Baseline Checklist

Before considering a host aligned with the baseline, verify:

### Operating system

* [ ] Supported operating system
* [ ] Appropriate security updates applied
* [ ] Trusted repositories configured
* [ ] Unnecessary packages reviewed

### Services

* [ ] Running services reviewed
* [ ] Unnecessary services disabled where appropriate
* [ ] Listening ports reviewed
* [ ] Service identities reviewed

### Access

* [ ] Administrative accounts reviewed
* [ ] SSH configuration reviewed
* [ ] Root access policy reviewed
* [ ] sudo access reviewed
* [ ] Authentication methods reviewed

### Network

* [ ] Host firewall reviewed
* [ ] Required ports documented
* [ ] Required source networks documented
* [ ] Unnecessary network exposure removed

### Filesystem

* [ ] Sensitive files reviewed
* [ ] Ownership reviewed
* [ ] Permissions reviewed
* [ ] ACLs reviewed where required

### Mandatory access control

* [ ] SELinux/AppArmor status understood
* [ ] Policy denials investigated correctly
* [ ] Protection not disabled unnecessarily

### Logging

* [ ] Authentication logging available
* [ ] Service logging available
* [ ] Security events reviewable
* [ ] Audit requirements identified

### Secrets

* [ ] No private keys committed
* [ ] No passwords committed
* [ ] No API tokens committed
* [ ] Ansible secrets protected

### Recovery

* [ ] Backup remains accessible
* [ ] Restore procedure remains usable
* [ ] Administrative recovery path exists

---

# 24. Documentation vs Practical Implementation

This phase intentionally separates documentation from implementation.

During the documentation stage:

```text
Define
  ↓
Document
  ↓
Review
  ↓
Identify dependencies
```

During the later practical stage:

```text
Inspect current state
       ↓
Back up configuration
       ↓
Apply controlled change
       ↓
Verify
       ↓
Troubleshoot if required
       ↓
Document actual result
       ↓
Automate where appropriate
```

The documented baseline is therefore not evidence that a control has already been implemented.

Practical verification will provide that evidence later.

---

# 25. Interview Knowledge

A Senior Linux System Administrator should be able to explain:

### Why is hardening layered?

Because no single security control provides complete protection.

### Why should unnecessary services be removed?

Every enabled service can increase attack surface and introduce additional software, configuration, and authentication paths.

### Why is least privilege important?

It limits the potential impact of compromised accounts, services, and processes.

### Why should firewall rules be specific?

Specific rules reduce unnecessary network exposure and make the security policy easier to understand and audit.

### Why should SELinux/AppArmor not simply be disabled when a service fails?

Because the denial may identify an incorrect service configuration or missing policy requirement. Disabling the security mechanism removes protection instead of addressing the underlying problem.

### Why must security changes be tested carefully?

Because security controls can also break legitimate administration and infrastructure services.

### Why is logging important?

Logs provide operational visibility and evidence for troubleshooting and security investigation.

### Why should secrets never be stored in Git?

Git history can preserve sensitive data even after the file is deleted from the current working tree.

---

# 26. Phase 08 Security Baseline Outcome

This document establishes the common security requirements that the remaining Phase 08 documents will implement in greater detail.

The next documents will address each control individually:

```text
Security Baseline
       ↓
SSH Hardening
       ↓
Host Firewall
       ↓
Identity & Access
       ↓
Filesystem & Permissions
       ↓
SELinux / AppArmor
       ↓
Patch & Package Security
       ↓
Kernel & Network Hardening
       ↓
Logging & Auditing
       ↓
Service Hardening
       ↓
Secrets & Credentials
       ↓
Security Verification
       ↓
Incident Response
       ↓
Interview Runbook


The existing Linux-AIOps architecture remains the reference architecture throughout the process.

