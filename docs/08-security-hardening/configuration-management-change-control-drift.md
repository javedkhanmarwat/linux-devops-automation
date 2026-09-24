# 08.11 — Security Configuration Management, Change Control & Configuration Drift

## Purpose

This document defines how security-related configuration should be managed, reviewed, verified, changed, and recovered across the Linux-AIOps environment.

Security hardening is not a one-time activity.

A system can begin in a secure state and gradually become less secure because of:

* manual changes
* package updates
* configuration changes
* temporary troubleshooting
* unauthorized modification
* inconsistent host configuration
* incomplete automation
* configuration drift
* undocumented recovery actions

The objective is therefore to maintain a **known, controlled, and verifiable security state**.

This document connects the Phase 08 security controls with:

* Git
* Ansible
* configuration management
* change control
* verification
* rollback
* configuration drift detection
* operational documentation
* backup and recovery

---

# 1. Security Configuration Management Objectives

The security configuration management process should provide:

1. **Consistency**
2. **Traceability**
3. **Repeatability**
4. **Reviewability**
5. **Recoverability**
6. **Drift detection**
7. **Controlled change**
8. **Verification**

The goal is not to prevent every configuration change.

The goal is to ensure that important changes are:

```text
Known
  |
  v
Authorized
  |
  v
Implemented
  |
  v
Verified
  |
  v
Documented
```

---

# 2. Relationship to Earlier Phase 08 Documents

This document is the management layer connecting the security controls already documented.

```text
Security Baseline
      |
      +--> SSH Hardening
      |
      +--> Host Firewall
      |
      +--> Accounts / Sudo
      |
      +--> SELinux / AppArmor
      |
      +--> Filesystem
      |
      +--> Packages / Kernel
      |
      +--> Logging / Auditing
      |
      +--> Backup / Recovery
      |
      v
Configuration Management
      |
      v
Verification + Drift Detection
```

A security control that cannot be maintained is not a reliable long-term control.

---

# 3. Current Lab Management Context

The current authoritative infrastructure includes:

| System    |     Address | Role              |
| --------- | ----------: | ----------------- |
| DNS01     | 10.20.20.10 | DNS / Kea / DDNS  |
| DNS02     | 10.20.20.11 | DNS / Kea HA role |
| Ansible01 | 10.20.50.10 | Automation        |
| Jumpbox01 | 10.20.10.10 | Management access |

Current networks include:

* INFRA: `10.20.20.0/24`
* Automation: `10.20.50.0/24`
* DMZ: `10.20.60.0/24`

Kea remains the authoritative DHCP platform.

OPNsense DHCP reservations are not part of this architecture.

The operational WireGuard site-to-site path remains part of the management architecture.

---

# 4. Configuration as a Security Control

Configuration is itself a security control.

Examples include:

* SSH configuration
* sudo configuration
* firewall rules
* PAM configuration
* SELinux policy
* AppArmor profiles
* filesystem permissions
* mount options
* sysctl settings
* package repositories
* logging configuration
* audit configuration
* BIND configuration
* Kea configuration

An unauthorized configuration change can therefore be a security event.

---

# 5. Desired Configuration State

A managed host should have a documented expected state.

Conceptually:

```text
Desired State
     |
     v
Actual State
     |
     v
Comparison
     |
     +---- Match ----> Compliant
     |
     +---- Difference -> Drift
```

The desired state should be based on:

* approved architecture
* security baseline
* service requirements
* operational requirements
* platform requirements

---

# 6. Configuration Sources of Truth

Different configuration types may have different authoritative sources.

Examples:

| Configuration        | Possible source of truth                        |
| -------------------- | ----------------------------------------------- |
| Ansible playbooks    | Git repository                                  |
| Documentation        | Git repository                                  |
| Network architecture | Architecture documentation                      |
| DNS configuration    | Managed configuration + host verification       |
| Kea configuration    | Managed configuration + host verification       |
| SSH configuration    | Security baseline + managed configuration       |
| Firewall policy      | Security/network design + managed configuration |
| Runtime state        | Host/service state                              |

Do not assume that every running configuration is automatically the desired configuration.

---

# 7. Desired State vs Running State

There are several configuration states:

```text
Git / documented state
        |
        v
Ansible intended state
        |
        v
Filesystem configuration
        |
        v
Running service
```

These states can become inconsistent.

For example:

```text
Git
  !=
/etc/ssh/sshd_config
  !=
running sshd
```

This should trigger investigation.

---

# 8. Configuration Drift

Configuration drift occurs when the actual system state gradually differs from the intended state.

Common causes include:

* manual edits
* emergency changes
* package installation
* package upgrades
* troubleshooting
* temporary exceptions
* incomplete automation
* administrator error
* recovery activity

Drift is not automatically evidence of malicious activity.

It is a condition that requires investigation.

---

# 9. Security Drift

Security drift is configuration drift that affects security controls.

Examples:

* password authentication enabled unexpectedly
* firewall rule added without documentation
* excessive sudo permission
* incorrect file permissions
* SELinux moved from enforcing to permissive
* AppArmor profile disabled
* unnecessary service enabled
* insecure package repository added
* audit configuration changed

Security drift should receive appropriate priority based on impact.

---

# 10. Configuration Management Lifecycle

A controlled lifecycle is:

```text
Plan
 |
 v
Review
 |
 v
Change
 |
 v
Validate
 |
 v
Deploy
 |
 v
Verify
 |
 v
Document
 |
 v
Monitor
```

This lifecycle should be applied especially to security-sensitive changes.

---

# 11. Change Planning

Before changing security configuration, identify:

* target host
* target service
* current state
* desired state
* reason
* expected impact
* dependencies
* rollback method
* validation method

Avoid changing multiple unrelated security controls simultaneously unless there is a clear reason.

---

# 12. Change Scope

A change should have a defined scope.

Example:

```text
Change:
SSH authentication configuration

Target:
DNS01

Expected effect:
Disable an unnecessary authentication method

Validation:
sshd configuration validation
service state
authorized SSH login
```

This is easier to verify than an undefined instruction such as:

```text
"Secure SSH."
```

---

# 13. Risk Classification

Security changes can be classified by operational risk.

### Low-risk examples

* documentation update
* adding comments
* read-only verification
* Git metadata changes

### Medium-risk examples

* changing firewall rules
* changing sudo permissions
* changing SSH authentication

### Higher-risk examples

* changing network access
* changing root access
* changing authentication mechanisms
* changing MAC enforcement
* kernel/security policy changes

The classification should reflect the actual environment.

---

# 14. Pre-Change Verification

Before a change, establish the current state.

Examples:

```bash
systemctl is-active ssh
```

```bash
ss -lntp
```

```bash
sudo firewall-cmd --list-all
```

or the appropriate platform-specific firewall command.

For configuration files, inspect the current version before modifying it.

The purpose is to establish a baseline for comparison.

---

# 15. Back Up Before High-Risk Changes

Before replacing critical security configuration, preserve the current state where practical.

Examples:

* SSH configuration
* sudoers configuration
* firewall configuration
* BIND configuration
* Kea configuration

The backup should be stored somewhere appropriate and protected.

The Phase 08.10 backup/recovery principles apply.

---

# 16. Git as a Configuration Control

Git provides:

* version history
* change visibility
* rollback capability
* comparison
* documentation history
* collaboration support

The Linux-AIOps repository is:

```text
linux-devops-automation
```

with the working repository under:

```text
~/devops-lab
```

Git should be used for appropriate configuration and documentation artifacts.

---

# 17. Git Does Not Manage Everything

Not every host state belongs in Git.

Avoid blindly committing:

* private keys
* passwords
* live secrets
* transient runtime state
* temporary files
* generated logs
* lease databases unless intentionally required
* sensitive backup archives

The repository should contain what is necessary to reproduce and manage the intended configuration without unnecessarily exposing sensitive data.

---

# 18. Secrets and Git

Before committing a security-related file, check for:

* passwords
* tokens
* private keys
* API credentials
* secret variables
* certificates with sensitive private material

Use appropriate secret-management mechanisms where required.

Do not assume that a private Git repository makes plaintext secrets safe.

---

# 19. Git Review Workflow

A controlled workflow is:

```text
Edit
 |
 v
git diff
 |
 v
Review
 |
 v
Validation
 |
 v
git status
 |
 v
Commit
```

Before committing:

```bash
git status
```

Then inspect:

```bash
git diff
```

The purpose is to ensure that unrelated changes are not accidentally included.

---

# 20. Security-Focused Git Review

When reviewing a security change, ask:

* Did the intended control change?
* Did anything unrelated change?
* Were secrets introduced?
* Did the architecture change?
* Does the documentation match the implementation?
* Is rollback possible?
* Is the verification procedure documented?

A small diff can still represent a major security change.

---

# 21. Commit Quality

A useful commit message should explain the purpose.

Examples:

```text
docs: add security baseline
```

```text
docs: add SSH hardening guidance
```

```text
docs: add backup security resilience guidance
```

Avoid vague messages such as:

```text
update
```

or:

```text
changes
```

Clear commits improve operational history.

---

# 22. Ansible as Configuration Enforcement

Ansible can help maintain the desired state.

It can manage:

* packages
* services
* users
* groups
* SSH configuration
* sudo rules
* firewall configuration
* file permissions
* configuration files
* logging
* security settings

Automation reduces repeated manual configuration.

---

# 23. Ansible and Security Baselines

A security baseline can be represented as controlled automation.

Conceptually:

```text
Security Baseline
      |
      v
Ansible Role / Playbook
      |
      v
Target Host
      |
      v
Verification
```

The playbook should implement the documented baseline rather than inventing undocumented security behavior.

---

# 24. Idempotency

Ansible security tasks should be idempotent.

Running the same playbook repeatedly should produce the same desired state without unnecessary changes.

For example:

```text
First run:
change required

Second run:
no change required
```

This reduces configuration churn.

---

# 25. Why Idempotency Matters for Security

Non-idempotent automation can:

* repeatedly modify files
* create duplicate rules
* restart services unnecessarily
* change permissions unexpectedly
* make auditing difficult

Idempotent automation provides more predictable security management.

---

# 26. Check Mode

Before a significant Ansible change, check mode may help identify expected changes.

Example:

```bash
ansible-playbook site.yml --check
```

However, check mode does not simulate every operation perfectly.

It should be treated as an additional validation tool, not absolute proof.

---

# 27. Diff Mode

Where supported:

```bash
ansible-playbook site.yml --check --diff
```

can show configuration differences.

Be careful with sensitive data.

Never expose secrets through output merely to obtain a diff.

---

# 28. Ansible Become

Security automation often requires elevated privileges.

Ansible `become` should be used deliberately.

Example concept:

```yaml
become: true
```

The automation account should not automatically receive unrestricted access beyond what is required.

Sudo policy and Ansible privilege escalation should therefore be designed together.

---

# 29. Ansible Credential Security

Ansible authentication material should be protected.

Consider:

* SSH private keys
* vault-protected variables
* environment secrets
* file permissions
* credential rotation
* limited access

Avoid storing plaintext credentials in:

```text
inventory
playbooks
group_vars
host_vars
```

unless the environment explicitly requires it and appropriate protection is applied.

---

# 30. Manual Changes

Manual changes are sometimes necessary.

Examples:

* emergency recovery
* troubleshooting
* service restoration
* initial host installation

However, a manual change that becomes part of the desired state should eventually be:

```text
Documented
+
Automated where appropriate
+
Version controlled
```

Otherwise, future automation may overwrite it.

---

# 31. Emergency Changes

Emergency changes should prioritize service restoration while maintaining security awareness.

A simplified workflow:

```text
Incident
   |
   v
Immediate safe action
   |
   v
Restore service
   |
   v
Verify
   |
   v
Document
   |
   v
Update desired configuration
```

An emergency change should not become an undocumented permanent exception.

---

# 32. Temporary Security Exceptions

Sometimes a temporary exception is required.

Examples:

* temporarily allowing an administrative port
* temporarily changing a security policy for troubleshooting
* temporarily permitting a management source

Document:

* reason
* affected host
* affected service
* exact exception
* start time
* expected removal
* rollback method

Temporary should have a defined end condition.

---

# 33. Exception Expiration

An exception that remains indefinitely becomes normal configuration.

Therefore:

```text
Temporary exception
       |
       v
Review
       |
       +--> Remove
       |
       +--> Permanently approve and document
```

Do not leave temporary firewall or SSH exceptions indefinitely.

---

# 34. Configuration Drift Detection

Drift detection compares actual state with expected state.

Examples:

```text
Expected SSH configuration
        vs
Actual SSH configuration
```

```text
Expected firewall rules
        vs
Actual firewall rules
```

```text
Expected package state
        vs
Actual package state
```

---

# 35. Manual Drift Detection

Manual checks can be useful for smaller environments.

Examples:

```bash
systemctl is-enabled ssh
```

```bash
ss -lntp
```

```bash
getent passwd
```

```bash
sudo -l
```

Use platform-appropriate commands.

Manual verification is useful for troubleshooting and learning but may not scale.

---

# 36. Automated Drift Detection

Ansible can help identify drift.

A playbook can:

* inspect configuration
* compare expected values
* report differences
* optionally remediate them

The first stage should often be reporting rather than automatic remediation.

---

# 37. Detect Before Remediate

A safe model is:

```text
Detect
  |
  v
Understand
  |
  v
Validate
  |
  v
Remediate
  |
  v
Verify
```

Automatic remediation without understanding the difference can overwrite legitimate emergency changes.

---

# 38. Drift Severity

Not all drift has the same impact.

### Informational

Example:

* documentation mismatch

### Operational

Example:

* service setting differs from expected configuration

### Security-relevant

Example:

* unexpected SSH authentication method

### Critical

Example:

* firewall disabled
* unauthorized privileged account
* MAC enforcement disabled unexpectedly

Severity should be based on actual impact.

---

# 39. Drift Investigation

When drift is discovered, determine:

1. what changed
2. when it changed
3. who changed it if evidence exists
4. why it changed
5. whether it was authorized
6. whether service impact occurred
7. whether security impact occurred
8. whether the change should remain

Do not automatically assume that every difference is malicious.

---

# 40. Drift Sources

Possible evidence includes:

* Git history
* Ansible logs
* system logs
* audit logs
* shell history where available
* package logs
* configuration timestamps
* monitoring
* backup history

No single source should automatically be treated as complete evidence.

---

# 41. File Modification Monitoring

Security-sensitive files may warrant monitoring.

Examples:

* SSH configuration
* sudo configuration
* firewall configuration
* BIND configuration
* Kea configuration
* PAM configuration

Monitoring can help identify unexpected modifications.

The actual monitoring technology should be selected according to requirements.

---

# 42. Auditd Relationship

On systems using auditd, audit rules can help record security-relevant events.

Potential areas include:

* authentication
* privilege changes
* sensitive file modifications
* account changes
* security policy changes

Audit configuration should be designed carefully.

Excessive auditing can produce large volumes of data.

---

# 43. Logging vs Configuration Management

Logging answers:

> What happened?

Configuration management answers:

> What should the system look like?

Drift detection compares the two concepts:

```text
Expected state
      +
Observed state
      =
Drift assessment
```

---

# 44. Package Drift

Package state can change because of:

* security updates
* feature updates
* dependency changes
* manual installation
* automation
* distribution updates

Package drift should be assessed against the intended baseline.

Do not automatically treat every package version difference as a security incident.

---

# 45. Kernel Drift

Kernel changes can affect:

* security patches
* drivers
* networking
* system behavior
* reboot requirements

Kernel changes should be documented and verified.

Where rollback is available, retain a known-good kernel until the new kernel has been validated according to the platform's normal package lifecycle.

---

# 46. Firewall Drift

Firewall drift is particularly important.

Compare:

* expected rules
* actual rules
* listening services
* network requirements
* OPNsense policy

Remember that host firewall and OPNsense firewall operate at different layers.

An expected host rule does not automatically imply that network-layer access exists.

---

# 47. SSH Drift

SSH drift can include:

* changed port
* password authentication enabled
* root login changed
* unexpected user
* changed allowed groups
* modified cryptographic settings

After an SSH configuration change:

```text
Validate configuration
       |
       v
Reload/restart as appropriate
       |
       v
Test existing session
       |
       v
Test new authorized session
```

Never close the only working administrative session before validating the new path.

---

# 48. Sudo Drift

Sudo drift can include:

* unexpected administrator
* excessive privilege
* unexpected NOPASSWD
* changed command restrictions
* modified group membership

Validate both:

```text
sudo configuration
```

and:

```text
actual user privilege
```

Configuration alone does not always tell the complete privilege picture.

---

# 49. Filesystem Permission Drift

Security-sensitive paths should maintain appropriate:

* owner
* group
* mode
* ACL
* extended attributes

Examples include:

```text
/etc/ssh
/etc/sudoers
/etc/sudoers.d
service configuration directories
private key locations
```

Avoid applying broad recursive permission changes without understanding the application requirements.

---

# 50. SELinux Drift

SELinux drift can include:

* enforcing → permissive
* unexpected policy change
* incorrect file context
* unexpected boolean change

A security verification should consider both:

```text
SELinux mode
+
SELinux policy/context
```

Do not conclude that SELinux is healthy merely because it is installed.

---

# 51. AppArmor Drift

AppArmor drift can include:

* profile disabled
* profile removed
* unexpected profile change
* application running outside expected confinement

Verification should consider:

* profile state
* application state
* policy logs

Do not disable AppArmor merely to hide policy failures.

---

# 52. Service Drift

Unexpected services increase attack surface.

Periodically review:

```bash
systemctl list-unit-files --state=enabled
```

and active services where appropriate.

A service should have a documented reason to exist.

Removing or disabling a service requires dependency analysis first.

---

# 53. Listening-Port Drift

Listening ports are a useful operational security indicator.

Example:

```bash
ss -lntup
```

Compare the result with the expected service inventory.

Unexpected listeners should be investigated.

A listening port is not automatically malicious, but it represents an exposed service that should be understood.

---

# 54. Security Baseline Compliance

The Phase 08 baseline can be converted into a compliance model.

Example:

| Control          | Expected | Actual   | Status       |
| ---------------- | -------- | -------- | ------------ |
| SSH policy       | Defined  | Verified | Pending/Pass |
| Host firewall    | Defined  | Verified | Pending/Pass |
| Sudo             | Defined  | Verified | Pending/Pass |
| MAC              | Defined  | Verified | Pending/Pass |
| File permissions | Defined  | Verified | Pending/Pass |
| Packages         | Defined  | Verified | Pending/Pass |
| Logging          | Defined  | Verified | Pending/Pass |
| Backup           | Defined  | Verified | Pending/Pass |

The actual status must be based on real verification.

Do not mark a control as implemented merely because it is documented.

---

# 55. Compliance Evidence

Useful evidence can include:

* command output
* configuration files
* Ansible results
* Git commits
* package inventory
* service state
* firewall state
* audit records
* test results

Evidence should be reproducible where practical.

---

# 56. Documentation Drift

Documentation can drift just like systems.

Examples:

```text
Documentation:
DNS01 = 10.20.20.10

Actual:
DNS01 = 10.20.20.10
```

is consistent.

But:

```text
Documentation:
Ansible01 = old address

Actual:
Ansible01 = 10.20.50.10
```

creates operational risk.

Documentation must therefore be reviewed when architecture changes.

---

# 57. Architecture Documentation as Source

The authoritative lab architecture must remain consistent across:

* README files
* topology documentation
* DNS documentation
* DHCP documentation
* Ansible inventory
* security documentation
* runbooks

Avoid introducing obsolete network information into new security documents.

The old `192.168.190.x` test network must not be reintroduced as the current infrastructure architecture.

---

# 58. Security Configuration and DHCP

Security configuration should respect the current DHCP architecture.

Kea remains authoritative.

Therefore, configuration management should manage Kea:

```text
Kea configuration
      |
      v
DHCP scopes
      |
      v
Reservations where required
      |
      v
DDNS relationship
```

Do not create conflicting DHCP sources.

---

# 59. Security Configuration and DNS

DNS configuration management should preserve:

* authoritative zones
* forward records
* reverse records
* primary/secondary relationships
* DDNS dependencies
* permissions
* service security

Changes should be validated before deployment.

---

# 60. Security Configuration and Ansible

Ansible01 is itself a security-sensitive system because it can modify other hosts.

Protect:

* SSH credentials
* inventory
* playbooks
* secrets
* repository
* automation account
* sudo privileges

A compromise of automation infrastructure can have a wider impact than compromise of a single service host.

---

# 61. Automation Blast Radius

Automation privileges should be considered in terms of blast radius.

If Ansible can administer:

```text
DNS01
DNS02
Other hosts
```

then compromise of Ansible credentials may affect all those systems.

Therefore:

* restrict credentials
* protect the control node
* use least privilege
* review automation changes
* protect secrets
* monitor execution

---

# 62. Ansible Repository Security

The repository should be protected against:

* accidental secret commits
* unauthorized changes
* destructive playbooks
* incorrect inventory
* undocumented architecture changes

Before executing a major playbook:

```text
Review
 |
 v
Check
 |
 v
Diff
 |
 v
Execute
 |
 v
Verify
```

---

# 63. Inventory Drift

Inventory drift occurs when Ansible inventory no longer reflects the actual environment.

Current authoritative inventory includes:

```text
dns01     10.20.20.10
dns02     10.20.20.11
Ansible01 10.20.50.10
```

Inventory changes should be reflected consistently in:

* DNS
* documentation
* automation
* monitoring
* recovery procedures

---

# 64. Hostname and DNS Drift

Hostname, inventory, and DNS records should remain consistent.

For example:

```text
dns01
dns01.linux-aiops.online
10.20.20.10
```

should represent the same system.

Inconsistency can cause:

* SSH failures
* automation failures
* certificate problems
* monitoring confusion
* recovery errors

---

# 65. Security Change Testing

Before production-style deployment, test:

### Syntax

Does the configuration parse?

### Service

Can the service start/reload?

### Connectivity

Can authorized clients connect?

### Security

Are unauthorized connections still blocked?

### Function

Does the application still work?

All five dimensions may matter.

---

# 66. Negative Security Testing

Security validation should include both allowed and denied behavior.

Example:

```text
Authorized source
     |
     v
Expected access = PASS
```

and:

```text
Unauthorized source
     |
     v
Expected access = BLOCK
```

Testing only successful access does not verify the security boundary.

---

# 67. SSH Negative Testing

For SSH, test:

* authorized user can connect
* unauthorized user cannot connect
* unauthorized authentication method is rejected
* root access follows policy
* firewall blocks unauthorized sources where expected

Do not test lockout scenarios against the only administrative access path without a recovery mechanism.

---

# 68. Firewall Negative Testing

Verify:

* required service reachable
* unnecessary service blocked
* management access restricted
* host firewall and OPNsense policy are consistent

Avoid broad scanning or disruptive testing against infrastructure without a defined scope.

---

# 69. Sudo Negative Testing

Verify:

* authorized administrative command succeeds
* unauthorized administrative command fails
* user cannot bypass intended restrictions
* NOPASSWD exists only where deliberately configured

The goal is to verify the effective privilege boundary.

---

# 70. MAC Negative Testing

Where SELinux or AppArmor is enabled, security testing should confirm that intended restrictions remain effective.

Use controlled test cases.

Do not deliberately create broad security violations merely to generate logs.

---

# 71. Change Rollback

Every high-risk change should have a rollback strategy.

Possible mechanisms:

* Git revert
* restore configuration backup
* Ansible rollback
* package rollback where supported
* previous kernel
* firewall rollback
* service configuration restoration

Rollback should be tested when practical.

---

# 72. Git Revert

For repository-managed changes:

```bash
git log --oneline
```

can identify the relevant commit.

A controlled revert can restore the previous repository state.

However, reverting Git does not automatically revert the running host.

The configuration must still be deployed and verified.

---

# 73. Configuration Rollback

A configuration rollback should follow:

```text
Identify bad change
      |
      v
Preserve evidence/current state
      |
      v
Restore known-good configuration
      |
      v
Validate syntax
      |
      v
Apply safely
      |
      v
Verify service
```

Avoid blindly restoring old configuration without considering changes that occurred afterward.

---

# 74. Ansible Rollback

Ansible rollback can be implemented through:

* previous role version
* previous template
* Git revert
* explicit rollback tasks
* restored configuration

Rollback automation should itself be tested.

An undocumented rollback playbook is not a reliable recovery mechanism.

---

# 75. Package Rollback

Package rollback depends on:

* package manager
* repository availability
* package retention
* dependency relationships
* distribution policy

Do not assume every package can safely be downgraded.

For security updates, rollback may reintroduce a vulnerability.

Rollback decisions must therefore consider both operational and security impact.

---

# 76. Kernel Rollback

Kernel rollback can be useful when a new kernel introduces an operational problem.

The recovery approach depends on the distribution and bootloader.

A previous known-good kernel may provide a recovery path.

However, remaining indefinitely on an old vulnerable kernel is not a secure final state.

---

# 77. Change Verification

After any significant security change:

```text
Configuration validation
        |
        v
Service validation
        |
        v
Connectivity validation
        |
        v
Security validation
        |
        v
Functional validation
```

The validation method should be defined before making the change.

---

# 78. Non-Disruptive Verification

Prefer non-disruptive validation when it provides sufficient evidence.

Examples:

```bash
ss -lntp
```

```bash
systemctl is-active service-name
```

```bash
mount -a
```

where appropriate and safe.

Avoid rebooting a system simply because a configuration can be verified without rebooting.

---

# 79. Service Reload vs Restart

Where supported, prefer reload when configuration can be safely reloaded.

However, not every service supports safe reload for every change.

The correct action depends on:

* service behavior
* configuration type
* operational risk
* documented service requirements

Do not use restart automatically as a substitute for understanding the service lifecycle.

---

# 80. Security Change Windows

Changes to critical security controls should be performed during an appropriate operational window where practical.

This provides time for:

* validation
* troubleshooting
* rollback
* monitoring

The lab does not claim a formal organizational change-management process unless one is actually implemented.

The principle is operational safety.

---

# 81. Change Dependencies

Before changing a security control, identify dependencies.

Example:

```text
SSH change
   |
   +--> Firewall
   +--> User account
   +--> Sudo
   +--> Network path
   +--> Management access
```

Another example:

```text
BIND change
   |
   +--> Filesystem
   +--> SELinux/AppArmor
   +--> Firewall
   +--> DDNS
   +--> DNS clients
```

---

# 82. Change Ordering

Dependent changes should be introduced in a safe sequence.

For example:

```text
Create required account
      |
      v
Grant required privilege
      |
      v
Test account
      |
      v
Change SSH policy
      |
      v
Test SSH
```

Do not remove the only working access path before establishing the replacement.

---

# 83. Two-Path Principle

For critical administrative changes, maintain a second recovery path where possible.

Example:

```text
Primary SSH
     +
Console / alternate management
```

This is especially important when changing:

* SSH
* firewall
* routing
* authentication
* network interfaces

---

# 84. Configuration Management Failure

If Ansible fails halfway through a change, determine:

* which tasks completed
* which tasks failed
* current configuration
* service state
* whether partial configuration exists

Do not simply rerun a complex playbook repeatedly without understanding the failure.

---

# 85. Partial Deployment

A partially applied security baseline can be dangerous.

Example:

```text
Firewall updated
SSH not updated
Sudo not updated
```

The final state may differ significantly from both the old and desired state.

After partial failure:

1. inspect actual state
2. identify completed tasks
3. determine desired state
4. continue or rollback deliberately
5. verify

---

# 86. Configuration Locking

Some configuration files may be modified by:

* administrator
* Ansible
* package manager
* service
* distribution update

The management model should identify ownership.

Avoid having multiple systems independently rewrite the same configuration without coordination.

---

# 87. Single Ownership Principle

For important configuration, define who owns the desired state.

For example:

```text
Git
  |
  v
Ansible
  |
  v
Host configuration
```

If an administrator manually changes the file:

```text
Host configuration
       ^
       |
Manual change
```

then drift may occur.

The solution is not necessarily to forbid manual changes, but to reconcile them with the intended management model.

---

# 88. Configuration Reconciliation

When manual changes are legitimate:

```text
Manual change
      |
      v
Review
      |
      v
Document
      |
      v
Update automation
      |
      v
Commit
```

This converts a temporary manual state into a controlled desired state when appropriate.

---

# 89. Security Baseline Reconciliation

After completing Phase 08 implementation exercises, each control should eventually have:

```text
Documented baseline
+
Implemented configuration
+
Verification evidence
+
Automation where appropriate
+
Rollback method
```

This is the transition from documentation to operational hardening.

---

# 90. Configuration Drift Reporting

A useful drift report can contain:

| Host      | Control  | Expected | Actual         | Severity | Action |
| --------- | -------- | -------- | -------------- | -------- | ------ |
| DNS01     | SSH      | Baseline | Verified state | —        | Review |
| DNS02     | Firewall | Baseline | Verified state | —        | Review |
| Ansible01 | Sudo     | Baseline | Verified state | —        | Review |

Actual values must come from real verification.

Do not fabricate compliance results.

---

# 91. Security Compliance States

Use clear states such as:

* **Documented**
* **Planned**
* **Implemented**
* **Verified**
* **Drifted**
* **Exception**
* **Not applicable**

Avoid treating "documented" as equivalent to "implemented."

---

# 92. Security Exception Documentation

An exception should include:

```text
Control:
Reason:
Affected host:
Risk:
Temporary or permanent:
Compensating control:
Review date:
Rollback:
Owner:
```

The exact organizational fields can vary.

The important requirement is that exceptions are visible and reviewable.

---

# 93. Configuration Management and Backups

Configuration management and backups complement each other.

```text
Git / Ansible
     |
     v
Desired configuration
```

while:

```text
Backup
     |
     v
Recovery capability
```

A robust environment uses both.

---

# 94. Recovery After Drift

If severe drift is discovered, recovery options include:

* reconcile manually
* redeploy through Ansible
* restore known-good configuration
* rebuild host

The correct option depends on:

* extent of drift
* trust in current system
* security impact
* availability requirements

---

# 95. When to Rebuild

Rebuild rather than repair may be appropriate when:

* host integrity is uncertain
* unauthorized privileged changes are extensive
* malware is suspected
* configuration is severely inconsistent
* recovery is faster and safer than manual correction

A rebuild should use a known-good source.

---

# 96. Rebuild Dependencies

A rebuild process may require:

```text
OS
 |
 v
Network
 |
 v
Packages
 |
 v
Security baseline
 |
 v
DNS / DHCP dependencies
 |
 v
Ansible
 |
 v
Application/service
 |
 v
Verification
```

The recovery documentation should account for these dependencies.

---

# 97. Golden Configuration Concept

A golden configuration is a known-good reference state.

It may include:

* package baseline
* SSH policy
* firewall policy
* users/groups
* sudo
* MAC policy
* filesystem permissions
* logging
* monitoring

The lab should treat the documented baseline as the reference design.

Actual implementation must still be verified.

---

# 98. Golden Image vs Configuration Baseline

A golden image and configuration baseline are different.

### Golden image

Provides:

* operating system
* packages
* predefined configuration

### Configuration baseline

Defines:

* desired security state
* required controls
* expected configuration

An image may become outdated.

Configuration management can bring a system toward the current baseline.

---

# 99. Configuration Drift and Patching

Patching can legitimately change system state.

For example:

```text
Package update
      |
      v
Configuration behavior changes
```

Therefore, after major updates:

* validate services
* validate security controls
* inspect configuration
* review unexpected changes

Patching should not automatically be treated as configuration drift.

---

# 100. Configuration Drift and Recovery

Recovery itself can introduce drift.

Examples:

* restoring old SSH configuration
* restoring old firewall rules
* restoring old package state
* restoring old DNS records

After recovery, compare restored state with the current desired baseline.

Recovery is not complete until the recovered host is brought back into the intended security state.

---

# 101. Post-Recovery Hardening

After restoring a host:

```text
Restore
  |
  v
Verify
  |
  v
Patch
  |
  v
Harden
  |
  v
Verify again
```

Do not assume that a backup represents the latest security state.

---

# 102. Configuration Management and Monitoring

Monitoring can identify deviations that configuration management later investigates.

Example:

```text
Monitoring:
SSH policy changed
       |
       v
Drift detection
       |
       v
Configuration investigation
       |
       v
Remediation
```

Monitoring and configuration management therefore complement each other.

---

# 103. Security Change Logging

Security-sensitive changes should be traceable through available evidence.

Useful evidence includes:

* Git commit
* Ansible execution
* administrator action
* system audit event
* service log
* change documentation

The objective is to answer:

> What changed, when, and why?

without inventing attribution where evidence does not exist.

---

# 104. Change Correlation

A useful investigation can correlate:

```text
Git commit
+
Ansible run
+
System log
+
Audit event
+
Service log
```

For example, an unexpected firewall rule might be explained by a documented Ansible deployment.

Correlation reduces false alarms.

---

# 105. Security Configuration Review

Periodic review should consider:

* users
* groups
* sudo
* SSH
* firewall
* listening services
* packages
* kernel
* MAC
* permissions
* logs
* backups
* Ansible
* DNS
* DHCP

The review should focus on actual risk and documented requirements.

---

# 106. Review Frequency

The exact review frequency should be defined according to operational requirements.

Useful triggers include:

* scheduled review
* major architecture change
* security incident
* major package update
* new service
* recovery event
* configuration-management redesign

Do not invent a formal organizational schedule that does not exist.

---

# 107. Security Configuration Review Evidence

A review should produce enough evidence to show:

* what was checked
* what was found
* what changed
* what remains outstanding

A simple checklist is often sufficient for a lab.

---

# 108. Phase 08 Documentation Model

The Phase 08 documentation now forms a layered model:

```text
08.2 Security Baseline
        |
08.3 SSH
        |
08.4 Host Firewall
        |
08.5 Accounts / Sudo
        |
08.6 SELinux / AppArmor
        |
08.7 Filesystem / Mounts
        |
08.8 Packages / Kernel
        |
08.9 Logging / Auditing
        |
08.10 Backup / Recovery
        |
08.11 Configuration Management / Drift
```

The later sections maintain the controls established by the earlier sections.

---

# 109. Documentation vs Implementation

This document is a design and operational guidance document.

It does not claim that:

* all security controls are implemented
* all hosts are compliant
* Ansible currently enforces every control
* automated drift detection is already deployed
* centralized configuration management is already deployed
* formal change management exists

Those claims require actual implementation evidence.

---

# 110. Practical Implementation Sequence

When Phase 08 moves from documentation to practical hardening, a safe sequence is:

```text
Baseline
   |
   v
Inventory current state
   |
   v
Identify gaps
   |
   v
Prioritize
   |
   v
Implement one control
   |
   v
Verify
   |
   v
Automate where appropriate
   |
   v
Commit/document
   |
   v
Monitor drift
```

Avoid applying the entire security baseline blindly in one operation.

---

# 111. Practical Verification Model

For each security control:

### 1. Define

What should the system do?

### 2. Inspect

What does it do now?

### 3. Change

What must be modified?

### 4. Verify

Did the change work?

### 5. Test

Does authorized behavior work and unauthorized behavior remain restricted?

### 6. Record

What evidence proves the result?

---

# 112. Interview Scenario — Configuration Drift

### Question

> You discover that a server differs from the Ansible baseline. What do you do?

### Strong answer

I would first identify exactly what differs and determine whether the difference is intentional.

I would compare the current state with the documented and automated desired state, review available Git, Ansible, audit, and system evidence, and determine whether the change was authorized.

Then I would either update the desired configuration or remediate the host.

I would verify the final state and document the result.

I would not automatically overwrite the server before understanding why the drift exists.

---

# 113. Interview Scenario — Manual Emergency Change

### Question

> An administrator made an emergency firewall change manually. What happens next?

### Strong answer

First I would verify that the emergency change restored the required service safely.

Then I would document what changed and why.

If the change is still required, I would update the managed configuration and automation so the intended state is reproducible.

If it is no longer required, I would remove it safely.

The important point is that an emergency manual change should not remain an undocumented permanent configuration.

---

# 114. Interview Scenario — Git vs Running Configuration

### Question

> Git says the SSH configuration is secure, but the server is allowing password authentication. Which one do you trust?

### Strong answer

I would not immediately assume either one is correct.

Git represents the intended version-controlled state, while the running host represents the actual state.

I would inspect the effective SSH configuration and determine why the host differs from the repository.

Then I would reconcile the difference, correct the configuration if necessary, and verify the effective behavior.

---

# 115. Interview Scenario — Ansible Remediation

### Question

> Would you automatically let Ansible fix every configuration drift?

### Strong answer

Not without understanding the drift.

Automatic remediation can overwrite legitimate emergency changes or create an outage.

I would normally detect and assess the difference first, determine whether it is authorized, and then remediate according to the desired state.

For critical controls, I would use controlled deployment and verification.

---

# 116. Interview Scenario — Security Baseline

### Question

> How do you maintain a Linux security baseline over time?

### Strong answer

I would define the baseline, establish the current state, manage important configuration through version control and automation, verify security controls after changes, monitor for drift, and periodically review the baseline.

I would also maintain backup and rollback procedures so that changes can be safely reversed when required.

---

# 117. Interview Scenario — Automation Compromise

### Question

> Why is Ansible01 particularly important from a security perspective?

### Strong answer

Ansible01 can have administrative access to multiple systems.

Therefore, compromise of the automation host or its credentials could have a larger blast radius than compromise of a single application host.

I would protect the automation account, SSH credentials, secrets, repository, inventory, and sudo privileges, and I would review automation changes before deployment.

---

# 118. Security Configuration Checklist

## Desired State

* [ ] Security baseline documented.
* [ ] Authoritative architecture documented.
* [ ] Configuration ownership defined.
* [ ] Critical configuration identified.

## Version Control

* [ ] Appropriate configuration stored in Git.
* [ ] Sensitive secrets excluded or protected.
* [ ] Changes reviewed.
* [ ] Commit history meaningful.

## Automation

* [ ] Ansible tasks are idempotent.
* [ ] Privilege escalation is controlled.
* [ ] Credentials are protected.
* [ ] Check mode is used where appropriate.
* [ ] Automation changes are verified.

## Drift

* [ ] Actual state can be inspected.
* [ ] Expected state can be identified.
* [ ] Differences can be reported.
* [ ] Security-relevant drift is investigated.
* [ ] Legitimate changes are reconciled.

## Recovery

* [ ] Current configuration can be backed up.
* [ ] Rollback method exists.
* [ ] Recovery path is documented.
* [ ] Post-recovery security validation exists.

---

# 119. Configuration Change Checklist

Before change:

* [ ] Identify target.
* [ ] Identify reason.
* [ ] Inspect current state.
* [ ] Identify dependencies.
* [ ] Back up critical configuration.
* [ ] Define rollback.
* [ ] Define validation.

During change:

* [ ] Apply only intended changes.
* [ ] Preserve management access.
* [ ] Monitor service behavior.
* [ ] Avoid unnecessary disruption.

After change:

* [ ] Validate configuration.
* [ ] Validate service.
* [ ] Validate network access.
* [ ] Validate security behavior.
* [ ] Check logs.
* [ ] Check for unintended changes.
* [ ] Update documentation.
* [ ] Commit managed configuration.

---

# 120. Configuration Drift Checklist

When drift is detected:

* [ ] Identify exact difference.
* [ ] Determine when it appeared.
* [ ] Identify available evidence.
* [ ] Determine whether it was authorized.
* [ ] Assess operational impact.
* [ ] Assess security impact.
* [ ] Decide whether to retain or remove.
* [ ] Update automation if required.
* [ ] Verify final state.
* [ ] Document the outcome.

---

# 121. Phase 08.11 Outcome

After completing this section, the administrator should understand that security hardening is a continuous configuration-management problem.

The administrator should be able to:

* define a security desired state
* distinguish desired and actual configuration
* identify configuration drift
* investigate security drift
* use Git appropriately
* use Ansible to enforce configuration
* apply idempotent automation
* protect automation credentials
* manage emergency changes
* document temporary exceptions
* design rollback
* verify security changes
* distinguish configuration management from backup
* maintain architecture consistency
* identify automation blast radius
* perform controlled post-recovery reconciliation
* explain configuration drift in a senior Linux interview

The key operational principle is:

> **A secure configuration is not a one-time setting; it is a controlled state that must remain known, reproducible, verified, and recoverable.**
