# 08.12 — Security Verification, Validation & Compliance Runbook

## Purpose

This document defines the operational verification model for Phase 08 — Security & Hardening.

The purpose is to provide a repeatable method to verify that Linux security controls are:

* documented,
* correctly implemented,
* operational,
* verifiable,
* recoverable,
* consistent with the approved architecture,
* and not weakened by configuration drift.

This document does not claim that every security control described in Phase 08 is already implemented.

The Phase 08 documentation establishes the target security baseline. Practical implementation and validation must be performed deliberately against the actual systems.

---

## Scope

This runbook applies to the Linux systems in the Linux-AIOps lab and covers:

* Linux security baseline
* SSH hardening
* account and privilege management
* sudo
* host firewalls
* SELinux and AppArmor
* filesystem permissions
* secure mounts
* package and patch management
* kernel security
* logging
* auditing
* security monitoring
* backup and recovery
* configuration management
* configuration drift
* DNS/BIND security
* Kea/DHCP security
* DDNS security
* Ansible security
* network and WireGuard relationships
* security verification
* evidence collection
* remediation
* rollback
* compliance tracking

Platform scope:

* RHEL-family systems

  * RHEL
  * Rocky Linux
  * AlmaLinux
  * CentOS Stream
* Debian-family systems

  * Debian
  * Ubuntu

---

# 1. Relationship to the Phase 08 Documentation

The verification process uses the previous Phase 08 documents as the control baseline.

| Document                                                 | Verification area           |
| -------------------------------------------------------- | --------------------------- |
| `security-baseline.md`                                   | Overall security baseline   |
| `ssh-hardening.md`                                       | SSH access security         |
| `host-firewall-hardening.md`                             | Host firewall controls      |
| `account-privilege-sudo-hardening.md`                    | Identity and privilege      |
| `selinux-apparmor-hardening.md`                          | Mandatory access control    |
| `filesystem-permissions-mount-hardening.md`              | Filesystem security         |
| `package-patch-kernel-hardening.md`                      | Package and kernel security |
| `logging-auditing-security-monitoring.md`                | Logging and auditing        |
| `backup-recovery-security-resilience.md`                 | Recovery and resilience     |
| `configuration-management-change-control-drift.md`       | Configuration control       |
| `security-verification-validation-compliance-runbook.md` | Integrated verification     |

The verification runbook therefore acts as the operational control layer for the entire Phase 08 documentation set.

---

# 2. Verification Principles

Security verification must follow these principles.

## 2.1 Verify before changing

Before modifying a production-like system:

1. identify the control,
2. inspect the current state,
3. compare it with the documented baseline,
4. identify the gap,
5. determine the change required,
6. identify the rollback method,
7. perform the change,
8. verify the result.

Do not change a system simply because a hardening command appears in documentation.

---

## 2.2 Prefer non-disruptive validation

Use read-only or low-impact checks whenever possible.

Examples:

```bash
systemctl is-active sshd
```

```bash
ss -lntup
```

```bash
findmnt
```

```bash
getenforce
```

```bash
aa-status
```

```bash
systemctl --failed
```

```bash
journalctl --since "1 hour ago"
```

These checks provide useful evidence without unnecessarily restarting services or rebooting systems.

---

## 2.3 Avoid unnecessary restarts

A restart is not a verification method by itself.

For example, after changing `/etc/fstab`, prefer:

```bash
sudo mount -a
```

followed by:

```bash
findmnt
```

rather than rebooting simply to discover whether the configuration works.

Service reloads or restarts should only be performed when required by the actual configuration change.

---

## 2.4 Protect administrative access

Security verification must not create an administrative lockout.

Before SSH or firewall changes:

* keep an existing administrative session available,
* validate configuration syntax first,
* confirm an alternative management path exists,
* apply the change carefully,
* test a new session before closing the existing session.

For this lab, the management architecture must remain consistent with the documented Windows 2 / Jumpbox01 / OPNsense-MGMT access path.

---

# 3. Security Compliance State Model

Every security control should have a defined state.

Recommended states:

| State         | Meaning                                                           |
| ------------- | ----------------------------------------------------------------- |
| `DOCUMENTED`  | Control is documented but implementation has not been established |
| `PLANNED`     | Implementation is intentionally scheduled                         |
| `IMPLEMENTED` | Configuration has been applied                                    |
| `VERIFIED`    | Implementation has been checked successfully                      |
| `DRIFTED`     | Previously verified configuration no longer matches the baseline  |
| `EXCEPTION`   | Control is intentionally different with documented justification  |
| `N/A`         | Control does not apply to the host                                |

A control should not be called compliant merely because it appears in Git.

The strongest operational state is:

```text
DOCUMENTED
    ↓
IMPLEMENTED
    ↓
VERIFIED
```

If the verified configuration later changes unexpectedly:

```text
VERIFIED
    ↓
DRIFTED
```

---

# 4. Current Lab Security Context

The current Phase 08 verification model must use the established architecture.

## 4.1 Core Linux systems

| Host      |       Address | Primary role                              |
| --------- | ------------: | ----------------------------------------- |
| DNS01     | `10.20.20.10` | Authoritative DNS, Kea DHCP/DDNS services |
| DNS02     | `10.20.20.11` | Secondary DNS / HA infrastructure         |
| Ansible01 | `10.20.50.10` | Automation and configuration management   |
| Jumpbox01 | `10.20.10.10` | Management access                         |

## 4.2 Networks

| Network           | Purpose                         |
| ----------------- | ------------------------------- |
| `10.20.20.0/24`   | INFRA                           |
| `10.20.50.0/24`   | Automation                      |
| `10.20.60.0/24`   | DMZ                             |
| `10.255.255.0/30` | OPNsense WireGuard site-to-site |

WireGuard endpoints:

```text
OPNsense-INFRA   10.255.255.1/30
OPNsense-MGMT    10.255.255.2/30
```

Kea remains the authoritative DHCP platform.

OPNsense DHCP reservations are not part of this architecture.

---

# 5. Pre-Verification Safety Check

Before performing security verification or remediation, record:

```text
Host:
Date/time:
Operator:
Control being verified:
Current state:
Expected state:
Change required:
Risk:
Rollback:
Management path:
```

Confirm:

* correct host,
* correct network,
* correct service,
* correct configuration file,
* current backup availability where appropriate,
* active management access,
* rollback path.

Do not perform destructive testing merely to demonstrate that a control works.

---

# 6. Standard Verification Workflow

Use this workflow for each control.

## Step 1 — Identify

Determine:

* host,
* service,
* control,
* expected state.

## Step 2 — Inspect

Collect current configuration and runtime state.

## Step 3 — Validate

Compare current state with the documented baseline.

## Step 4 — Classify

Assign one of:

```text
DOCUMENTED
PLANNED
IMPLEMENTED
VERIFIED
DRIFTED
EXCEPTION
N/A
```

## Step 5 — Remediate

If required, apply the smallest safe change.

## Step 6 — Revalidate

Repeat the verification.

## Step 7 — Record evidence

Record:

* command,
* relevant result,
* date/time,
* host,
* configuration version,
* outcome.

## Step 8 — Update documentation

If the real architecture or approved implementation changes, update the controlled documentation.

---

# 7. SSH Verification

SSH verification must confirm both security and availability.

## 7.1 Service status

RHEL-family systems commonly use:

```bash
systemctl is-active sshd
```

Debian-family systems commonly use:

```bash
systemctl is-active ssh
```

The actual service name must be confirmed on the target system rather than assumed.

---

## 7.2 Configuration validation

Before reload or restart:

```bash
sudo sshd -t
```

A successful syntax validation should be obtained before applying SSH configuration changes.

---

## 7.3 Effective configuration

Use:

```bash
sudo sshd -T
```

Review important controls such as:

* root login,
* password authentication,
* public-key authentication,
* authentication methods,
* allowed users,
* allowed groups,
* forwarding,
* idle timeout,
* protocol configuration.

Do not rely only on comments inside `sshd_config`.

---

## 7.4 Connection verification

Test from the appropriate management source.

Verify:

* expected administrators can connect,
* expected authentication method works,
* unauthorized access is rejected,
* existing administrative access remains available.

Do not close the only known-good administrative session until the replacement session has been tested.

---

# 8. Account and Sudo Verification

## 8.1 User inventory

Review:

```bash
getent passwd
```

Identify:

* human users,
* service accounts,
* system accounts,
* unexpected accounts.

---

## 8.2 UID 0 review

Check accounts using UID 0:

```bash
awk -F: '$3 == 0 {print $1}' /etc/passwd
```

The expected result should normally identify only the approved root identity.

Any additional UID 0 account requires investigation and documented justification.

---

## 8.3 Privileged groups

Review:

```bash
getent group sudo
```

on Debian-family systems and:

```bash
getent group wheel
```

on many RHEL-family systems.

Confirm privileged membership is intentional.

---

## 8.4 Sudo configuration

Validate:

```bash
sudo visudo -c
```

Also inspect:

```bash
sudo ls -la /etc/sudoers.d/
```

Check for:

* excessive privilege,
* unrestricted command access,
* unexpected `NOPASSWD`,
* incorrect file permissions,
* obsolete administrator entries.

---

# 9. Host Firewall Verification

The host firewall must be treated as a separate security layer from OPNsense.

Verification should establish:

1. firewall framework,
2. active state,
3. effective rules,
4. allowed services,
5. source restrictions,
6. persistence,
7. interaction with the application.

Examples depend on platform.

RHEL-family systems commonly use:

```bash
sudo firewall-cmd --state
```

```bash
sudo firewall-cmd --list-all
```

Debian/Ubuntu systems may use:

```bash
sudo ufw status verbose
```

or direct nftables inspection:

```bash
sudo nft list ruleset
```

Do not assume that a firewall management command represents the complete kernel firewall state.

---

# 10. Firewall Negative Verification

Security testing should include controlled negative tests where safe.

Examples:

* attempt access from an unauthorized source,
* verify an unnecessary service is not reachable,
* verify only intended ports are exposed.

Do not perform broad network scans against the environment unless the activity is explicitly planned and safe.

The objective is to prove the intended security boundary, not to generate unnecessary traffic.

---

# 11. SELinux Verification

On systems using SELinux:

```bash
getenforce
```

Review:

```bash
sestatus
```

Verify:

* policy is loaded,
* expected enforcement mode is active,
* no unexplained denials are affecting required services,
* contexts are correct where relevant.

Search recent AVC events when investigating a service problem.

Do not disable SELinux simply because an application fails.

---

# 12. AppArmor Verification

On systems using AppArmor:

```bash
sudo aa-status
```

Review:

* loaded profiles,
* enforcement state,
* complain-mode profiles,
* unexpected profile changes.

Application failures must be investigated against policy before changing AppArmor enforcement.

Do not use permanent security-policy disabling as the first troubleshooting method.

---

# 13. Filesystem and Permission Verification

Review critical directories and files.

Examples:

```bash
ls -ld /etc /etc/ssh
```

```bash
stat /etc/ssh/sshd_config
```

Review service-specific paths for:

* owner,
* group,
* mode,
* ACLs,
* security context,
* sensitive content.

Check:

```bash
findmnt
```

and:

```bash
findmnt -no TARGET,FSTYPE,OPTIONS
```

Review sensitive mount options where applicable.

---

# 14. `/etc/fstab` Verification

Before changing `/etc/fstab`:

```bash
sudo cp /etc/fstab /etc/fstab.backup
```

After a controlled configuration change:

```bash
sudo mount -a
```

Then verify:

```bash
findmnt
```

This provides a safer validation path than rebooting simply to test the file.

If `mount -a` reports an error:

1. stop,
2. identify the affected entry,
3. correct the configuration,
4. rerun validation,
5. document the result.

---

# 15. SUID and SGID Verification

Review privileged binaries periodically.

Example:

```bash
sudo find / -xdev -type f -perm /6000 -ls
```

Results should be compared against the expected operating-system baseline.

An unexpected SUID/SGID binary should be investigated rather than automatically removed.

Potential causes include:

* legitimate package installation,
* application requirements,
* configuration changes,
* compromise,
* incorrect permissions.

---

# 16. Package Security Verification

Identify the package manager.

RHEL-family:

```bash
rpm -qa
```

```bash
dnf check-update
```

Debian-family:

```bash
dpkg-query -W
```

```bash
apt list --upgradable
```

The exact command depends on the platform and repository configuration.

Verify:

* approved repositories,
* supported operating-system release,
* security updates,
* package signatures,
* unnecessary packages,
* package ownership of important binaries.

---

# 17. Kernel Verification

Check the running kernel:

```bash
uname -r
```

Check installed kernel packages using the platform package manager.

Verify:

* running kernel is approved,
* pending security kernel updates are understood,
* reboot requirement is known,
* fallback kernel remains available where appropriate.

Do not reboot only to prove that a kernel package exists.

A kernel update should be treated as a controlled change requiring:

* maintenance planning,
* access verification,
* rollback/fallback awareness,
* service validation after reboot.

---

# 18. Kernel and Network Security Parameters

Review relevant sysctl configuration.

Examples:

```bash
sysctl -a
```

For targeted verification:

```bash
sysctl net.ipv4.ip_forward
```

```bash
sysctl net.ipv4.conf.all.rp_filter
```

Do not blindly apply a generic hardening list to every host.

DNS, DHCP, routing, virtualization, containers, and other workloads may require different values.

The correct value must be determined from the host role and architecture.

---

# 19. Logging Verification

Confirm the logging framework.

For systemd-based systems:

```bash
journalctl --disk-usage
```

```bash
journalctl --since "1 hour ago"
```

Review important events such as:

* SSH authentication,
* sudo activity,
* service failures,
* firewall events,
* security-policy denials,
* package changes.

---

# 20. Audit Verification

If auditd is deployed, verify service status:

```bash
systemctl is-active auditd
```

Review rules according to the documented baseline.

Audit data should be treated as security evidence.

Verify:

* retention,
* permissions,
* timestamp accuracy,
* sufficient storage,
* forwarding where implemented,
* protection from unauthorized modification.

Do not claim centralized auditing unless it has actually been implemented and verified.

---

# 21. Time Synchronization Verification

Security logs are only useful when timestamps are trustworthy.

Identify the active time synchronization service.

Common verification:

```bash
timedatectl status
```

If chrony is used:

```bash
chronyc tracking
```

Verify:

* synchronized time,
* expected time source,
* reasonable offset,
* consistent timestamps across infrastructure.

Time synchronization should be treated as a security dependency.

---

# 22. Backup and Recovery Verification

Security verification must include recoverability.

Verify that critical configuration is included in the appropriate backup design.

Examples include:

* BIND configuration and zones,
* Kea configuration,
* DDNS configuration,
* SSH configuration,
* firewall configuration,
* Ansible repository,
* security policy configuration,
* important system configuration.

Do not confuse:

```text
backup exists
```

with:

```text
backup can be restored successfully
```

A meaningful recovery verification requires a controlled restore test.

---

# 23. Recovery Evidence

A recovery test should record:

```text
Backup source:
Backup date:
System:
Restore target:
Files restored:
Services validated:
DNS validated:
DHCP validated:
SSH validated:
Security controls validated:
Result:
Issues:
Follow-up:
```

The restore target should be controlled so that testing does not damage the active infrastructure.

---

# 24. Configuration Management Verification

For Ansible-managed systems, verify both:

* repository state,
* live system state.

A Git repository is not proof that the server matches the repository.

Verify:

```text
Git desired state
        ↓
Ansible configuration
        ↓
Live host
        ↓
Verification
```

Differences must be investigated.

---

# 25. Configuration Drift Verification

Configuration drift does not automatically mean compromise.

Possible causes include:

* emergency change,
* manual administration,
* package update,
* service-generated configuration,
* failed automation,
* approved temporary exception,
* unauthorized modification.

For every drift event:

1. detect,
2. identify,
3. determine cause,
4. determine authorization,
5. remediate,
6. update controlled configuration if appropriate,
7. verify,
8. document.

Never automatically overwrite unexplained production configuration without understanding the cause.

---

# 26. Ansible Security Verification

Verify the Ansible control plane.

Review:

* inventory,
* SSH identity,
* privilege escalation,
* variables,
* secrets,
* file permissions,
* repository state,
* playbook syntax,
* idempotency.

Syntax validation:

```bash
ansible-playbook --syntax-check playbook.yml
```

For controlled validation:

```bash
ansible-playbook playbook.yml --check
```

Check mode is useful but does not guarantee that every module accurately predicts runtime behavior.

Where appropriate, use a controlled test host before applying changes to infrastructure services.

---

# 27. Secrets Verification

Review repositories and automation content for:

* passwords,
* private keys,
* API tokens,
* plaintext secrets,
* embedded credentials.

Never commit production secrets to Git.

Where secret-management tooling is used, verify:

* encryption,
* access control,
* rotation,
* backup,
* recovery.

A secret being hidden from normal output does not automatically make it secure.

---

# 28. DNS Security Verification

For DNS01 and DNS02 verify:

* BIND service state,
* authoritative zones,
* zone ownership,
* zone-file permissions,
* listening addresses,
* recursion policy,
* transfer policy,
* DNSSEC status where applicable,
* logging,
* DDNS relationship.

Examples:

```bash
systemctl is-active named
```

or on Debian-family systems where applicable:

```bash
systemctl is-active bind9
```

Check listeners:

```bash
ss -lntup | grep ':53'
```

Verify authoritative response:

```bash
dig @10.20.20.10 linux-aiops.online SOA
```

```bash
dig @10.20.20.11 linux-aiops.online SOA
```

Both authoritative DNS systems should be tested according to their documented role.

---

# 29. DNS Negative Verification

Where appropriate, verify that unauthorized DNS behavior is rejected.

Examples include:

* unauthorized zone transfer,
* unintended recursion,
* unexpected query exposure,
* unauthorized dynamic update.

Testing must be controlled and limited to the lab.

Do not treat a failed unauthorized test as evidence of a complete DNS security assessment.

---

# 30. Kea DHCP Security Verification

Kea remains the authoritative DHCP platform.

Verify:

* service state,
* configuration syntax,
* listening interfaces,
* subnet definitions,
* pools,
* reservations,
* lease database,
* HA relationship,
* DDNS relationship,
* permissions,
* logging.

Example service checks:

```bash
systemctl is-active kea-dhcp4-server
```

where applicable on DNS01.

DNS02 must be checked against its actual deployed Kea service name.

Do not assume service names are identical across hosts.

---

# 31. DHCP Security Boundaries

Verify that:

* expected DHCP networks receive service,
* unintended networks do not,
* reservations match approved inventory,
* DNS options point to authoritative DNS,
* DHCP does not bypass the established architecture.

OPNsense DHCP reservations must not be introduced as an alternative to the documented Kea architecture.

---

# 32. DDNS Verification

Verify the relationship between:

```text
Kea DHCP
    ↓
Kea DDNS
    ↓
BIND
```

Review:

* DDNS service,
* control socket,
* localhost communication,
* update permissions,
* forward records,
* reverse records,
* update logs.

A successful DHCP lease does not automatically prove successful DNS registration.

Both must be verified independently.

---

# 33. Network Security Relationship

Linux host security does not replace network security.

The architecture has multiple security layers:

```text
Management
    ↓
WireGuard
    ↓
OPNsense
    ↓
Network segmentation
    ↓
Linux host firewall
    ↓
SELinux/AppArmor
    ↓
Service authentication
    ↓
Filesystem permissions
```

A control at one layer must not be assumed to provide the protection of another layer.

---

# 34. WireGuard Verification Relationship

WireGuard is part of the management/network security path.

Verify:

* tunnel state,
* peer configuration,
* expected endpoint relationship,
* routing,
* firewall policy,
* management reachability.

The current lab has operational site-to-site WireGuard between:

```text
OPNsense-INFRA
10.255.255.1/30
```

and:

```text
OPNsense-MGMT
10.255.255.2/30
```

Security verification must not incorrectly classify this tunnel as pending.

---

# 35. Service Exposure Verification

For each important Linux host, identify listening services.

Example:

```bash
sudo ss -lntup
```

Build an expected service matrix.

Example:

| Host      | Service          | Expected       | Exposure                            |
| --------- | ---------------- | -------------- | ----------------------------------- |
| DNS01     | DNS              | Yes            | Approved DNS networks               |
| DNS01     | DHCP             | Yes            | Approved DHCP interfaces/relay path |
| DNS01     | SSH              | Yes            | Management sources                  |
| DNS02     | DNS              | Yes            | Approved DNS networks               |
| Ansible01 | SSH              | Yes            | Management/automation sources       |
| Ansible01 | Ansible services | Role dependent | Approved sources                    |

The actual exposed ports must be verified from the running system.

---

# 36. Service-Minimization Verification

For each host ask:

1. What service is listening?
2. Why is it required?
3. Who should access it?
4. What network should reach it?
5. What control protects it?
6. What evidence proves that control works?

Unnecessary services should be reviewed before removal.

Do not disable an unknown service without determining whether it is required by the operating system or workload.

---

# 37. Positive Security Testing

Positive testing verifies that required functionality continues to work.

Examples:

* authorized SSH succeeds,
* DNS resolution succeeds,
* authoritative DNS answers correctly,
* DHCP clients receive expected configuration,
* Ansible can reach approved hosts,
* required services start successfully,
* backup can be accessed,
* recovery procedure works.

Security is not successful if hardening breaks required infrastructure.

---

# 38. Negative Security Testing

Negative testing verifies that prohibited behavior is blocked.

Examples:

* unauthorized SSH source rejected,
* unnecessary port blocked,
* unauthorized sudo command rejected,
* unauthorized DNS recursion rejected,
* unauthorized zone transfer rejected,
* unauthorized file access denied,
* unauthorized service access rejected.

Negative testing must be:

* controlled,
* documented,
* reversible,
* limited to approved systems.

---

# 39. Do Not Use Destructive Security Testing as Routine Verification

Avoid routine tests that can:

* lock out administrators,
* delete configuration,
* corrupt databases,
* exhaust disk space,
* stop critical infrastructure,
* intentionally break DNS/DHCP,
* disable security controls,
* reboot systems unnecessarily.

Production-quality security verification proves controls with the smallest safe test.

---

# 40. Evidence Collection

Security verification should produce evidence that another administrator can understand.

Recommended evidence:

```text
Host
Date/time
Control
Expected state
Command/test
Observed result
Status
Operator
Reference document
Remediation
```

Example:

```text
Host: dns01
Control: SSH configuration
Expected: root SSH login disabled
Test: sshd -T
Observed: permitrootlogin no
Status: VERIFIED
Reference: 08.3 SSH Hardening
```

---

# 41. Evidence Quality

Good evidence is:

* specific,
* repeatable,
* timestamped,
* attributable,
* relevant,
* minimal,
* protected from unauthorized modification.

Avoid collecting enormous terminal dumps when a focused result proves the control.

---

# 42. Compliance Control Matrix

Use a matrix similar to:

| Control       | Host             | Expected                   | State  | Evidence           |
| ------------- | ---------------- | -------------------------- | ------ | ------------------ |
| SSH hardening | DNS01            | Approved baseline          | VERIFY | `sshd -T`          |
| Sudo policy   | Ansible01        | Approved admins            | VERIFY | `visudo`, sudoers  |
| Host firewall | DNS01            | Approved ports             | VERIFY | firewall rules     |
| MAC           | DNS01            | Expected policy            | VERIFY | SELinux/AppArmor   |
| Filesystem    | DNS01            | Secure ownership/modes     | VERIFY | `stat`, `findmnt`  |
| Packages      | All              | Supported/security updates | VERIFY | package manager    |
| Kernel        | All              | Approved running kernel    | VERIFY | `uname -r`         |
| Logging       | All              | Required events recorded   | VERIFY | `journalctl`       |
| Auditing      | Applicable hosts | Approved audit controls    | VERIFY | audit status/rules |
| Backup        | Critical systems | Recoverable backup         | VERIFY | restore evidence   |
| Configuration | Managed hosts    | No unexplained drift       | VERIFY | Git/Ansible        |
| DNS           | DNS01/DNS02      | Authoritative service      | VERIFY | `dig`              |
| DHCP          | DNS01/DNS02      | Approved scopes            | VERIFY | Kea state          |
| DDNS          | DNS01/DNS02      | Correct update path        | VERIFY | DNS/log evidence   |

The actual state must be determined from verification. Do not pre-mark controls as verified.

---

# 43. Remediation Workflow

When a control fails:

```text
Detect
  ↓
Confirm
  ↓
Assess impact
  ↓
Identify cause
  ↓
Plan remediation
  ↓
Backup/current-state capture
  ↓
Apply smallest safe change
  ↓
Validate
  ↓
Verify service
  ↓
Verify security control
  ↓
Document
```

The remediation process must not bypass change control simply because the desired state is more secure.

---

# 44. Security Exceptions

Sometimes a baseline control cannot be applied immediately.

Example:

```text
Control:
Host:
Reason:
Risk:
Temporary mitigation:
Owner:
Approval:
Review date:
Expiration:
Remediation plan:
```

Exceptions must not silently become permanent configuration.

---

# 45. Rollback

Every meaningful security change should have a rollback strategy.

Possible rollback mechanisms include:

* restore configuration backup,
* revert Git commit,
* restore Ansible variables,
* restore package version where supported,
* revert firewall rule,
* restore SSH configuration,
* restore security policy,
* restore filesystem configuration,
* restore from backup.

Rollback must be tested where practical.

---

# 46. Cross-Platform Verification

Security concepts are common across Linux distributions, but implementation differs.

## RHEL-family

Common technologies include:

* `dnf`
* `rpm`
* `firewalld`
* SELinux
* `sshd`
* `sudo`
* `auditd`
* `journald`

## Debian-family

Common technologies include:

* `apt`
* `dpkg`
* UFW and/or nftables
* AppArmor
* `sshd`
* `sudo`
* `auditd`
* `journald`

The exact deployed stack must be verified before applying commands.

---

# 47. Do Not Treat Distribution Examples as Universal Commands

For example:

```bash
systemctl is-active named
```

may be appropriate for one distribution/service packaging model, while another may use:

```bash
systemctl is-active bind9
```

Similarly:

```bash
firewall-cmd
```

and:

```bash
ufw
```

are not interchangeable commands.

The correct verification method is:

1. identify the operating system,
2. identify the installed security framework,
3. identify the active service,
4. verify the actual runtime state.

---

# 48. Phase 08 Verification Sequence

Recommended verification order:

```text
1. Host identity
2. Network identity
3. Time synchronization
4. Accounts
5. SSH
6. Sudo
7. Firewall
8. SELinux/AppArmor
9. Filesystem
10. Packages
11. Kernel
12. Logging
13. Auditing
14. Monitoring
15. DNS
16. DHCP/Kea
17. DDNS
18. Ansible
19. Backup
20. Recovery
21. Configuration drift
22. Positive tests
23. Negative tests
24. Evidence collection
```

This order reduces the chance of diagnosing higher-level security problems while lower-level dependencies remain unknown.

---

# 49. Host Verification Checklist

For every Linux host:

```text
[ ] Correct hostname
[ ] Correct IP address
[ ] Correct network
[ ] Correct DNS resolver
[ ] Correct time synchronization
[ ] Expected users
[ ] Expected privileged users
[ ] Sudo validated
[ ] SSH validated
[ ] Host firewall validated
[ ] SELinux/AppArmor validated
[ ] Filesystem permissions reviewed
[ ] Mount configuration reviewed
[ ] Packages reviewed
[ ] Kernel reviewed
[ ] Logging reviewed
[ ] Auditing reviewed
[ ] Listening services reviewed
[ ] Backup coverage verified
[ ] Configuration drift reviewed
[ ] Security evidence recorded
```

---

# 50. DNS01 Verification Checklist

```text
[ ] Host identity verified
[ ] SSH baseline verified
[ ] Account/sudo baseline verified
[ ] Host firewall verified
[ ] SELinux/AppArmor state verified
[ ] BIND state verified
[ ] Authoritative DNS verified
[ ] Zone permissions verified
[ ] DNS listeners verified
[ ] Recursion policy verified
[ ] Zone transfer policy verified
[ ] Kea DHCP service verified
[ ] Kea scopes verified
[ ] Lease database permissions verified
[ ] DDNS service verified
[ ] DDNS-to-BIND path verified
[ ] Logging verified
[ ] Backup coverage verified
[ ] Recovery path verified
```

---

# 51. DNS02 Verification Checklist

```text
[ ] Host identity verified
[ ] SSH baseline verified
[ ] Account/sudo baseline verified
[ ] Host firewall verified
[ ] SELinux/AppArmor state verified
[ ] BIND state verified
[ ] Authoritative/secondary DNS role verified
[ ] Zone synchronization verified
[ ] DNS listeners verified
[ ] Kea role verified
[ ] Actual Kea service name verified
[ ] Kea configuration verified
[ ] DDNS relationship verified where applicable
[ ] Logging verified
[ ] Backup coverage verified
[ ] Recovery path verified
```

The DNS02 service name must be checked against the deployed system rather than copied blindly from DNS01.

---

# 52. Ansible01 Verification Checklist

```text
[ ] Host identity verified
[ ] Automation network verified
[ ] SSH access verified
[ ] Administrative privilege verified
[ ] Ansible installation verified
[ ] Inventory verified
[ ] Repository state verified
[ ] Secrets reviewed
[ ] Playbook syntax verified
[ ] Check mode used where appropriate
[ ] Managed-host access verified
[ ] Configuration drift reviewed
[ ] Git state reviewed
[ ] Backup/recovery relationship verified
```

---

# 53. Management Path Verification

Verify that the administrative path remains functional:

```text
Windows 2
    ↓
Management access
    ↓
OPNsense-MGMT
    ↓
WireGuard
    ↓
OPNsense-INFRA
    ↓
Approved infrastructure networks
    ↓
Linux hosts
```

The management path must be tested after security changes that affect:

* SSH,
* host firewalls,
* routing,
* WireGuard,
* access control.

---

# 54. Security Verification After a Firewall Change

Use this sequence:

1. validate firewall configuration,
2. confirm existing management session,
3. apply controlled change,
4. verify firewall runtime state,
5. test new administrative connection,
6. test required application access,
7. test intended blocked access,
8. record evidence.

Do not close the original session until successful access has been confirmed.

---

# 55. Security Verification After SSH Change

Use:

```bash
sudo sshd -t
```

Then:

```bash
sudo sshd -T
```

Confirm expected effective settings.

Apply the required reload if necessary.

Open a second SSH connection.

Only after successful authentication should the original session be closed.

---

# 56. Security Verification After Filesystem Change

Use:

```bash
sudo mount -a
```

where appropriate.

Then:

```bash
findmnt
```

Verify:

* mount exists,
* expected options are present,
* service can access required paths,
* security context remains correct.

Do not reboot merely because a mount configuration changed.

---

# 57. Security Verification After Package Changes

After package updates:

1. confirm package transaction completed,
2. verify service status,
3. inspect logs,
4. verify configuration,
5. verify application behavior,
6. verify security controls,
7. determine whether reboot is required.

A package installation completing successfully does not prove service functionality.

---

# 58. Security Verification After Kernel Changes

After a kernel update:

1. confirm installed kernel,
2. identify active kernel,
3. confirm fallback kernel availability,
4. schedule reboot if required,
5. verify management access,
6. verify services,
7. verify security controls,
8. record active kernel.

Do not perform the reboot during routine documentation work unless explicitly required by the practical lab exercise.

---

# 59. Security Monitoring Review

A security baseline is stronger when important changes become visible.

Review:

* authentication failures,
* privilege escalation,
* service failures,
* firewall changes,
* security-policy denials,
* package changes,
* configuration changes,
* unexpected network listeners,
* backup failures.

Monitoring should support investigation rather than generate uncontrolled alert volume.

---

# 60. Incident Indicator vs Normal Drift

Not every difference is an incident.

Potentially suspicious examples include:

* unexpected privileged account,
* unexpected UID 0 account,
* unexpected SSH key,
* unexpected listening port,
* unexpected firewall rule,
* unexpected SUID binary,
* unexplained configuration modification,
* disabled security policy,
* unexplained service installation.

Each finding requires investigation and correlation with change records where available.

---

# 61. Security Baseline Revalidation

Revalidation should occur:

* after significant infrastructure changes,
* after package upgrades,
* after security remediation,
* after recovery,
* after major Ansible changes,
* after configuration drift,
* during periodic maintenance.

The exact frequency should be defined by operational requirements rather than invented as a universal number.

---

# 62. Periodic Review Model

A practical review can use:

```text
Daily/Operational
    ↓
Service and security-event review

Change-Based
    ↓
Verify affected controls

Periodic
    ↓
Full baseline review

Recovery Event
    ↓
Security revalidation

Major Architecture Change
    ↓
Full security model review
```

---

# 63. Compliance Review Questions

For each control ask:

### What is the control?

Example:

```text
SSH root login policy
```

### Why does it exist?

Example:

```text
Reduce direct privileged remote access.
```

### What is the expected state?

Example:

```text
Direct root SSH login disabled.
```

### How is it verified?

Example:

```bash
sshd -T
```

### What is the evidence?

Example:

```text
permitrootlogin no
```

### What happens if it fails?

Example:

```text
Investigate configuration drift and remediate safely.
```

---

# 64. Security Control Lifecycle

Every important control should follow:

```text
Design
  ↓
Document
  ↓
Implement
  ↓
Verify
  ↓
Monitor
  ↓
Detect Drift
  ↓
Remediate
  ↓
Reverify
```

This is more valuable operationally than a one-time hardening exercise.

---

# 65. Documentation Accuracy

Phase 08 documentation must not claim:

* a firewall is enabled when it has not been verified,
* SELinux is enforcing when it has not been verified,
* AppArmor is enforcing when it has not been verified,
* centralized logging exists when it has not been implemented,
* immutable backups exist when they have not been implemented,
* automated drift detection exists when it has not been implemented,
* security compliance exists simply because a document was created.

Documentation must represent the actual state.

---

# 66. Security Documentation Change Process

When a verified configuration changes:

1. update the implementation,
2. verify it,
3. update controlled documentation,
4. commit the change,
5. record why the change was made.

Git history should help answer:

```text
What changed?
Why?
When?
Who changed it?
What was verified?
```

---

# 67. Security Evidence and Git

Git provides configuration history, not runtime proof.

For example:

```text
Git:
sshd_config says PermitRootLogin no
```

does not by itself prove:

```text
running sshd uses PermitRootLogin no
```

Runtime verification is still required:

```bash
sudo sshd -T
```

The same principle applies to:

* firewall configuration,
* BIND,
* Kea,
* Ansible,
* sudo,
* security policies,
* system services.

---

# 68. Security Verification and Ansible Idempotency

A good Ansible security role should be safe to run repeatedly.

Verification should determine:

* first run changes expected configuration,
* second run produces no unexpected changes,
* runtime services remain healthy,
* security controls remain active.

Idempotency does not remove the need for runtime verification.

---

# 69. Remediation Priority

When multiple findings exist, classify them by operational and security impact.

Consider:

* exposure,
* privilege level,
* affected service,
* exploitability,
* availability impact,
* data sensitivity,
* recovery complexity,
* compensating controls.

Do not use a generic severity ranking without considering the actual host role and architecture.

---

# 70. Security Change Approval Model

Before significant security changes, document:

```text
Change:
Reason:
Affected host:
Affected service:
Security benefit:
Availability risk:
Dependencies:
Validation:
Rollback:
Owner:
```

This is especially important for:

* SSH,
* firewall,
* kernel,
* authentication,
* SELinux/AppArmor,
* filesystem mounts,
* DNS,
* DHCP,
* network routing.

---

# 71. Emergency Security Change

If immediate action is required:

1. preserve evidence,
2. protect administrative access,
3. apply the minimum required control,
4. validate service availability,
5. record what changed,
6. reconcile the change into controlled configuration,
7. perform formal review afterward.

Emergency action must not become permanent undocumented configuration.

---

# 72. Security Recovery After Compromise

If compromise is suspected, normal remediation may not be sufficient.

A controlled recovery process may require:

```text
Contain
  ↓
Preserve evidence
  ↓
Identify affected systems
  ↓
Protect credentials
  ↓
Assess backup integrity
  ↓
Rebuild or restore
  ↓
Patch
  ↓
Harden
  ↓
Restore services
  ↓
Validate
  ↓
Monitor
```

Do not assume a compromised host can be trusted merely because suspicious files were removed.

---

# 73. Recovery Security Validation

After recovery verify:

```text
[ ] Host identity
[ ] Operating-system integrity
[ ] Packages
[ ] Kernel
[ ] Accounts
[ ] SSH keys
[ ] Sudo
[ ] Firewall
[ ] SELinux/AppArmor
[ ] Filesystem permissions
[ ] DNS
[ ] DHCP
[ ] DDNS
[ ] Ansible management
[ ] Logging
[ ] Monitoring
[ ] Backup
[ ] Configuration drift
```

Recovery is not complete until security controls have been revalidated.

---

# 74. Security Verification Report

A completed review should produce a concise report.

Recommended structure:

```text
Phase:
Review date:
Hosts:
Reviewer:

Summary:
Verified controls:
Failed controls:
Exceptions:
Drift:
Security risks:
Availability risks:
Remediation:
Rollback requirements:
Evidence location:
Follow-up:
```

---

# 75. Example Verification Record

```text
Host: ansible01
Control: SSH authentication
Expected state: Public-key authentication according to approved baseline
Verification: sshd -T
Observed state: Matches approved baseline
Compliance state: VERIFIED
Evidence: Effective SSH configuration captured
Follow-up: None
```

The example demonstrates the format only. It does not claim that the actual host has already been verified.

---

# 76. Example Drift Record

```text
Host: dns01
Control: Host firewall
Expected: Approved DNS/SSH/DHCP-related exposure
Observed: Additional unexpected rule
State: DRIFTED
Action:
    1. Preserve current rules
    2. Identify source
    3. Check approved changes
    4. Determine impact
    5. Remediate if unauthorized
    6. Verify
    7. Update controlled configuration
```

---

# 77. Phase 08 Final Security Review

Before declaring Phase 08 documentation complete, confirm:

```text
[ ] README complete
[ ] Security baseline complete
[ ] SSH hardening complete
[ ] Host firewall hardening complete
[ ] Account/privilege/sudo hardening complete
[ ] SELinux/AppArmor hardening complete
[ ] Filesystem/permissions/mount hardening complete
[ ] Package/patch/kernel hardening complete
[ ] Logging/auditing/monitoring complete
[ ] Backup/recovery/resilience complete
[ ] Configuration/change/drift management complete
[ ] Verification/validation runbook complete
```

---

# 78. Architecture Consistency Check

Confirm that Phase 08 documentation still uses:

```text
DNS01       10.20.20.10
DNS02       10.20.20.11
Ansible01   10.20.50.10
Jumpbox01   10.20.10.10
```

and:

```text
INFRA       10.20.20.0/24
AUTOMATION  10.20.50.0/24
DMZ         10.20.60.0/24
```

and:

```text
WireGuard:
10.255.255.1/30
10.255.255.2/30
```

Kea remains the authoritative DHCP platform.

No OPNsense DHCP reservations should be introduced into the architecture.

The obsolete `192.168.190.x` network must not be represented as the current infrastructure architecture.

---

# 79. Phase 08 Security Model

The completed Phase 08 model is:

```text
                    Security Baseline
                           |
          +----------------+----------------+
          |                |                |
       Identity          Network          Host
          |                |                |
       SSH/Sudo       OPNsense/WG       Firewall
          |                |                |
          +----------------+----------------+
                           |
                    Mandatory Access
                    SELinux/AppArmor
                           |
                    Filesystem Security
                           |
                 Packages + Kernel Security
                           |
                  Logging + Auditing
                           |
                Backup + Recovery
                           |
             Configuration Management
                           |
                    Drift Detection
                           |
                 Verification + Evidence
```

Security is therefore treated as a layered operational process rather than a single configuration change.

---

# 80. Phase 08 Completion Criteria

Phase 08 documentation is considered complete when:

1. all required documents exist,
2. architecture references are consistent,
3. cross-platform differences are documented,
4. implementation status is not overstated,
5. verification methods are defined,
6. rollback considerations are documented,
7. recovery relationships are documented,
8. security evidence requirements are defined,
9. configuration drift is addressed,
10. positive and negative validation methods are documented,
11. the final verification runbook integrates the complete phase.

Practical hardening exercises remain separate from documentation completion.

---

# 81. Interview Knowledge — Security Verification

A senior Linux administrator should be able to explain:

### Question

**How do you verify that a Linux server is securely configured?**

### Answer

> I start with the host role and approved security baseline. I verify identity and access controls, SSH, sudo, firewall rules, SELinux or AppArmor, filesystem permissions, packages, kernel, logging and auditing. Then I verify application-specific controls such as DNS or DHCP where applicable. I compare the live runtime state with the controlled configuration, investigate any drift, perform safe positive and negative tests, and record evidence. I also verify that the system remains recoverable and that security changes have a rollback path.

---

# 82. Interview Knowledge — SSH Lockout

### Question

**How would you harden SSH without locking yourself out?**

### Answer

> I first confirm the existing management path and keep the current administrative session open. I validate the SSH configuration with `sshd -t`, inspect the effective configuration with `sshd -T`, and apply the change carefully. I then establish a second SSH session from the approved management source before closing the original session. If firewall rules are also involved, I validate those separately and keep a rollback path.

---

# 83. Interview Knowledge — Firewall

### Question

**Why use a host firewall if OPNsense already protects the network?**

### Answer

> OPNsense provides network-level segmentation and filtering, while the Linux host firewall provides defense in depth at the operating-system boundary. If traffic reaches the host through another path or the network firewall configuration changes, the host still has its own security policy. I therefore define and verify both layers rather than treating them as interchangeable.

---

# 84. Interview Knowledge — SELinux/AppArmor

### Question

**What would you do if a service fails after hardening?**

### Answer

> I would first verify whether the failure is actually related to the security control. I would check service logs, permissions, firewall state, and SELinux or AppArmor denials. I would identify the exact blocked operation and determine whether the application requires a legitimate policy adjustment. I would avoid permanently disabling the security mechanism as a first response.

---

# 85. Interview Knowledge — Configuration Drift

### Question

**What is configuration drift?**

### Answer

> Configuration drift is a difference between the approved or controlled configuration and the actual system state. It can result from manual changes, emergency fixes, package updates, automation failures, or unauthorized activity. I investigate the cause first, determine whether the change was authorized, remediate it if necessary, and update the controlled configuration when the new state is approved.

---

# 86. Interview Knowledge — Security Compliance

### Question

**Does having a security hardening document mean the server is compliant?**

### Answer

> No. Documentation defines the expected state. Compliance requires evidence that the controls are implemented and verified. I distinguish documented, implemented, verified, drifted, exception, and not-applicable states. A Git file alone is not proof of the live runtime state.

---

# 87. Interview Knowledge — Recovery

### Question

**How do security and backup/recovery relate?**

### Answer

> Security protects confidentiality and integrity, while recovery protects availability and resilience. Backups also need security because compromised or unauthorized backups can expose sensitive configuration. I therefore verify backup integrity, access control, restore capability, and recovery of the security baseline rather than treating backup as only a storage task.

---

# 88. Phase 08 Operational Principle

The final operational principle is:

> **Secure the system, verify the live state, preserve access, collect evidence, control configuration, and maintain a tested recovery path.**

A hardening change is not complete until its effect is verified.

A security control is not trustworthy until its expected behavior can be demonstrated.

A secure configuration is not sustainable unless it can be monitored, recovered, and maintained without uncontrolled drift.

---

# 89. Final Phase 08 Outcome

After completion of this phase, the Linux-AIOps project should have a documented security model covering:

```text
Security Baseline
        ↓
SSH
        ↓
Accounts + Sudo
        ↓
Host Firewall
        ↓
SELinux/AppArmor
        ↓
Filesystem Security
        ↓
Packages + Kernel
        ↓
Logging + Auditing
        ↓
Backup + Recovery
        ↓
Configuration Management
        ↓
Drift Detection
        ↓
Verification
        ↓
Evidence
        ↓
Remediation
        ↓
Recovery
```

This creates the foundation for practical security-hardening exercises and senior Linux administration interview scenarios without claiming that undocumented controls have already been implemented.
