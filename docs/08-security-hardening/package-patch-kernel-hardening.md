# 08.8 — Package, Patch & Kernel Hardening

## Purpose

This document defines the package-management, patch-management, and kernel-hardening baseline for the Linux-AIOps lab.

The objective is to establish a production-oriented security model for keeping Linux systems:

* patched,
* supportable,
* reproducible,
* monitored,
* recoverable,
* and protected against known package and kernel-level vulnerabilities.

This document covers both:

* **RHEL-family systems**

  * RHEL
  * Rocky Linux
  * AlmaLinux
  * CentOS Stream

* **Debian-family systems**

  * Debian
  * Ubuntu

The document focuses on common Linux security principles first and then explains important implementation differences between the two families.

> **Important:** This document defines the security target and operational procedure. It does not claim that every hardening control described here is already implemented on the lab hosts.

---

# 1. Security Objectives

Package and kernel security must provide more than simply running an update command.

The security objectives are:

1. Obtain packages from trusted repositories.
2. Verify package authenticity and integrity.
3. Apply security updates in a controlled manner.
4. Understand the difference between security updates and general upgrades.
5. Maintain supported package versions.
6. Track the running kernel separately from installed kernels.
7. Preserve a known-good fallback kernel.
8. Avoid uncontrolled automatic changes on infrastructure servers.
9. Verify critical services after patching.
10. Maintain a recovery path if a package or kernel update causes a failure.
11. Automate repeatable patching through Ansible where appropriate.
12. Document exceptions and maintenance decisions.

---

# 2. Current Lab Security Context

The current Linux-AIOps architecture contains infrastructure and automation systems with different operational responsibilities.

| Host      | Address       | Primary role                                 |
| --------- | ------------- | -------------------------------------------- |
| DNS01     | `10.20.20.10` | Primary DNS/BIND, Kea DHCP, Kea DDNS         |
| DNS02     | `10.20.20.11` | Secondary DNS/BIND, DHCP/DNS resiliency role |
| Ansible01 | `10.20.50.10` | Automation/control host                      |
| Jumpbox01 | `10.20.10.10` | Administrative access host                   |

Network context:

* INFRA: `10.20.20.0/24`
* Automation: `10.20.50.0/24`
* DMZ: `10.20.60.0/24`
* WireGuard management path: `10.255.255.0/30`

The lab uses:

* BIND for authoritative DNS.
* Kea as the authoritative DHCP platform.
* Kea DDNS for DHCP/DNS integration.
* Ansible for configuration and automation.
* OPNsense as the network-layer firewall.
* Linux host controls as an additional defense layer.

The current architecture does **not** use OPNsense DHCP reservations as the authoritative IP-allocation mechanism.

---

# 3. Package Security Model

Linux software should be installed and maintained through trusted package-management mechanisms whenever possible.

The preferred model is:

```text
Trusted repository
        |
        v
Repository metadata
        |
        v
Package signature verification
        |
        v
Package installation/update
        |
        v
Service verification
        |
        v
Operational validation
```

A package update is therefore a controlled change, not simply a command.

---

# 4. Package Manager Families

## 4.1 RHEL Family

Typical package-management tools include:

```text
dnf
rpm
```

`dnf` is normally used for dependency-aware package management.

`rpm` provides lower-level package querying and verification.

Examples:

```bash
dnf check-update
dnf list installed
dnf info <package>
dnf update
```

RPM package inspection:

```bash
rpm -q <package>
rpm -qi <package>
rpm -ql <package>
rpm -V <package>
```

The exact command availability and behavior can vary by distribution release.

---

## 4.2 Debian Family

Typical package-management tools include:

```text
apt
apt-get
dpkg
```

`apt` is normally preferred for interactive package management.

`dpkg` provides lower-level package information and state management.

Examples:

```bash
apt update
apt list --upgradable
apt install <package>
apt upgrade
```

Package inspection:

```bash
dpkg -l
dpkg -s <package>
dpkg -L <package>
```

The exact package name can differ between Debian-family and RHEL-family systems.

---

# 5. Repository Trust

Repository security is a critical part of package security.

A system is only as trustworthy as the package source it accepts.

The baseline should therefore include:

* trusted repository sources,
* authenticated repository metadata,
* package signature verification,
* controlled repository configuration,
* documented third-party repositories,
* removal of unnecessary repositories.

Avoid installing production software from:

* random websites,
* unknown package archives,
* unverified GitHub releases,
* unofficial mirrors,
* copied binaries of unknown origin.

A vendor's official repository or the distribution's trusted repositories should normally be preferred.

---

# 6. Repository Configuration Security

Repository configuration should be reviewed before major patching.

Check enabled repositories according to the platform.

RHEL-family example:

```bash
dnf repolist
```

Debian-family example:

```bash
apt policy
```

Repository configuration should be reviewed for:

* unexpected sources,
* obsolete repositories,
* unsigned repositories,
* duplicate repositories,
* development repositories accidentally enabled on production systems,
* third-party repositories that are no longer maintained.

---

# 7. Package Signing

Package signatures provide an important layer of trust.

On RPM-based systems, RPM packages are normally verified using repository/package signing mechanisms.

On Debian-family systems, APT repository metadata is authenticated using repository signing infrastructure.

Security principle:

```text
Repository authentication
        +
Package integrity
        +
Controlled repository configuration
```

These mechanisms do not guarantee that a package is free of vulnerabilities.

They establish that the package came through a trusted signing chain.

---

# 8. Package Authenticity vs Vulnerability

These are different security questions.

### Authenticity

"Did this package come from a trusted source and arrive without unauthorized modification?"

### Vulnerability

"Does this legitimate package contain a known security vulnerability?"

A correctly signed package can still contain a vulnerability.

Therefore:

```text
Signature verification
        !=
Security validation
```

Patch management is required even when package signatures are valid.

---

# 9. Security Updates vs General Updates

A security update addresses a security issue.

A general update may contain:

* security fixes,
* bug fixes,
* performance changes,
* dependency changes,
* feature changes.

Infrastructure systems should distinguish between:

```text
Security remediation
```

and:

```text
General software lifecycle maintenance
```

This distinction helps with:

* change planning,
* maintenance windows,
* risk assessment,
* emergency patching,
* audit records.

---

# 10. CVE and Security Advisory Concepts

A **CVE** identifies a publicly documented vulnerability.

A security advisory may provide additional information such as:

* affected packages,
* fixed versions,
* severity,
* affected distributions,
* remediation instructions.

A CVE should not automatically be interpreted as proof that a particular host is vulnerable.

The administrator should establish:

1. Is the affected package installed?
2. Is the affected version present?
3. Is the vulnerability applicable to this distribution?
4. Has the vendor backported a fix?
5. Is the package exposed to the affected attack path?
6. Is a fixed package available?

---

# 11. Vendor Backports

Linux distributions commonly backport security fixes into supported package versions.

Therefore, version-number comparison alone can be misleading.

For example:

```text
Application upstream version
        |
        v
Distribution package version
        |
        v
Distribution security patch/backport
```

A package may appear older than the upstream release while already containing the vendor's security fix.

Security decisions should therefore use the distribution's security information rather than assuming:

> "Newer version number = safer."

---

# 12. Patch Management Lifecycle

A controlled patch lifecycle should be:

```text
Identify
   |
Assess
   |
Plan
   |
Backup / recovery validation
   |
Patch
   |
Verify
   |
Monitor
   |
Document
```

For infrastructure systems:

```text
Inventory
    |
Security advisory review
    |
Impact assessment
    |
Maintenance window
    |
Controlled update
    |
Service validation
    |
Functional validation
    |
Documentation
```

---

# 13. Pre-Patch Assessment

Before patching an important server, establish the current state.

Useful checks include:

```bash
hostnamectl
uname -r
uptime
systemctl --failed
df -h
free -h
```

Also check the relevant services.

DNS01 should include validation of:

```text
BIND
Kea DHCP
Kea DDNS
```

DNS02 should include validation of:

```text
BIND
Kea DHCP service
```

Ansible01 should include validation of:

```text
SSH
Ansible
network connectivity
```

The exact service names must be verified on the actual distribution.

---

# 14. Check Available Updates

## RHEL Family

A basic check can be performed with:

```bash
dnf check-update
```

Installed package information:

```bash
dnf list installed
```

Security-advisory information may be available through:

```bash
dnf updateinfo
```

The exact advisory functionality depends on the distribution and installed tooling.

---

## Debian Family

Update repository metadata:

```bash
sudo apt update
```

Then inspect available updates:

```bash
apt list --upgradable
```

The administrator should distinguish repository metadata refresh from actually installing packages.

```text
apt update
```

does not normally install the available package upgrades.

---

# 15. Controlled Patching

Infrastructure hosts should not normally receive uncontrolled upgrades during normal operation.

A safer process is:

```text
Review
  ↓
Schedule
  ↓
Backup/recovery check
  ↓
Patch
  ↓
Verify
```

The exact maintenance process depends on:

* system criticality,
* availability requirements,
* HA design,
* maintenance window,
* change-management policy.

---

# 16. High-Availability Relationship

The lab contains DNS and DHCP redundancy considerations.

Where multiple infrastructure nodes provide a service, patching should consider service continuity.

For example:

```text
DNS01
  |
  | maintenance
  v
DNS02 remains available
```

The actual failover behavior must be verified before relying on it during maintenance.

Do not assume that two servers automatically provide application-level HA.

---

# 17. Patch One Critical Node at a Time

For redundant services, a safer pattern is:

```text
Validate peer
      |
Patch one node
      |
Verify patched node
      |
Verify service availability
      |
Continue to next node
```

Avoid simultaneously patching every authoritative infrastructure server unless the architecture explicitly supports it.

---

# 18. Package Update Locking and Concurrent Operations

Package managers should not normally be run concurrently.

Before starting an update, check whether another package-management operation is already active.

Examples include:

```text
dnf
rpm
apt
dpkg
unattended-upgrades
```

Do not delete package-manager lock files simply because an update command reports a lock.

First determine whether another legitimate package operation is running.

Removing a lock while the package database is being modified can cause package-management corruption.

---

# 19. Package Database Health

Package database consistency is important.

On RPM-based systems, package information can be queried with:

```bash
rpm -qa
```

On Debian-family systems:

```bash
dpkg -l
```

Package-manager errors should be treated as an operational issue requiring investigation.

Do not immediately force package removal or manually modify package databases.

---

# 20. Package Integrity Verification

RPM systems provide package verification through:

```bash
rpm -V <package>
```

This can identify differences involving package-managed files.

Possible differences may include:

* permissions,
* ownership,
* checksums,
* timestamps,
* file sizes,
* other package metadata.

A reported difference does not automatically mean compromise.

Configuration files are commonly modified intentionally.

Investigate before taking corrective action.

---

# 21. Package Ownership

When investigating a suspicious file, determine which package owns it.

RPM example:

```bash
rpm -qf /path/to/file
```

Debian-family example:

```bash
dpkg -S /path/to/file
```

This is useful during:

* incident investigation,
* troubleshooting,
* unexpected-file analysis,
* package cleanup,
* configuration verification.

---

# 22. Avoid Unmanaged Software Installation

Prefer package management for system software.

Examples:

```text
dnf
apt
```

Installing software manually under locations such as:

```text
/usr/local
/opt
```

can be valid, but it creates additional lifecycle responsibilities.

The administrator must then manage:

* update mechanism,
* version tracking,
* security advisories,
* ownership,
* integrity,
* rollback,
* removal.

---

# 23. Third-Party Software

Third-party repositories require additional risk assessment.

Before enabling one, determine:

* Who maintains it?
* Is it signed?
* Is it actively maintained?
* Does it replace distribution packages?
* Does it introduce dependency conflicts?
* Is it required?
* Is there an official distribution package instead?

Third-party repositories should be documented.

---

# 24. Package Exclusions and Version Locks

Package exclusions can be useful when a controlled application dependency requires a specific version.

However, exclusions can also prevent security updates.

Therefore every exclusion should have:

* reason,
* owner,
* affected package,
* review date,
* remediation plan.

Avoid permanent undocumented exclusions.

---

# 25. Automatic Security Updates

Automatic patching can be useful for some systems.

However, infrastructure servers require careful consideration.

Potential benefits:

* faster security remediation,
* reduced manual workload,
* smaller exposure window.

Potential risks:

* unexpected service restart,
* dependency changes,
* configuration behavior changes,
* reboot requirements,
* operational disruption.

Automatic updates should therefore be a documented policy decision.

Do not assume that unattended updates are enabled on this lab.

---

# 26. RHEL Automatic Update Options

RHEL-family systems may use mechanisms such as:

```text
dnf-automatic
```

depending on distribution and release.

Before enabling automated updates, define:

* update scope,
* security-only vs general updates,
* reboot behavior,
* maintenance window,
* logging,
* failure handling,
* rollback strategy.

---

# 27. Debian Automatic Update Options

Debian-family systems may use:

```text
unattended-upgrades
```

where supported and configured.

The same operational questions apply:

```text
What is updated?
When?
How?
Will services restart?
Will the system reboot?
How is failure detected?
How is rollback performed?
```

---

# 28. Kernel Security

The kernel is one of the most security-sensitive components of a Linux system.

Kernel security includes:

* kernel package updates,
* module management,
* kernel configuration,
* sysctl parameters,
* boot configuration,
* initramfs,
* access to kernel interfaces,
* protection against known kernel vulnerabilities.

---

# 29. Running Kernel vs Installed Kernel

These are different concepts.

Check the running kernel:

```bash
uname -r
```

An updated kernel package may be installed without becoming the currently running kernel until reboot.

Therefore:

```text
Installed kernel
      !=
Running kernel
```

This distinction is essential during patch verification.

---

# 30. RHEL Kernel Inspection

Useful commands include:

```bash
uname -r
rpm -q kernel
```

Depending on the distribution, additional kernel package variants may exist.

Review installed kernels before removing any older version.

---

# 31. Debian Kernel Inspection

Useful commands include:

```bash
uname -r
dpkg -l 'linux-image*'
```

Depending on the distribution, kernel packages may include:

```text
linux-image
linux-headers
linux-modules
```

Do not assume the exact package naming is identical across Debian-family releases.

---

# 32. Preserve a Fallback Kernel

A kernel update should normally leave a known-good fallback path.

Before removing an older kernel, verify:

1. The new kernel is installed.
2. The new kernel appears in the boot configuration.
3. The system has successfully booted the new kernel.
4. Required drivers/modules are available.
5. Critical services operate normally.
6. A fallback kernel remains available.

Do not remove the previous working kernel immediately after an update.

---

# 33. Kernel Reboot Planning

A kernel package update may require a reboot.

Reboot planning should include:

* maintenance window,
* console/VM access,
* backup verification,
* service dependency review,
* network validation,
* DNS validation,
* DHCP validation,
* Ansible connectivity,
* rollback path.

Never treat a production-style infrastructure reboot as equivalent to restarting a normal application.

---

# 34. Determining Whether a Reboot Is Needed

Different distributions provide different tools.

Some systems expose indicators through:

```text
needrestart
```

or distribution-specific mechanisms.

RHEL-family environments may provide tooling such as:

```bash
dnf needs-restarting
```

when the relevant plugin/tooling is installed.

The exact availability must be checked on the host.

Do not install or rely on a command simply because it exists on another distribution.

---

# 35. Kernel Rollback Concept

If a newly installed kernel causes a boot or driver problem, the administrator should have a rollback path.

Typical recovery flow:

```text
Boot menu
    |
Previous known-good kernel
    |
Boot successfully
    |
Investigate failed kernel
    |
Correct / remove affected package
```

The exact bootloader behavior varies by distribution.

The lab should retain console/VM access so a failed kernel update does not depend entirely on network connectivity.

---

# 36. Kernel Modules

Kernel modules extend kernel functionality.

Useful commands include:

```bash
lsmod
```

and:

```bash
modinfo <module>
```

Modules may provide:

* storage drivers,
* network drivers,
* filesystem support,
* virtualization features,
* security functionality.

Unexpected modules should be investigated rather than automatically removed.

---

# 37. Module Blacklisting

A module can sometimes be prevented from loading.

However, blacklisting should only be done after determining:

* what uses the module,
* whether the hardware depends on it,
* whether networking or storage depends on it,
* whether virtualization depends on it,
* whether the change can prevent boot.

Incorrect module blacklisting can make a system unavailable.

---

# 38. Kernel Sysctl Security

Linux exposes many kernel/runtime parameters through `sysctl`.

Inspect a parameter:

```bash
sysctl <parameter>
```

Inspect a broader configuration:

```bash
sysctl -a
```

Persistent configuration commonly uses:

```text
/etc/sysctl.conf
/etc/sysctl.d/
```

The exact supported parameters depend on the running kernel.

---

# 39. Persistent Sysctl Configuration

A security setting should not be considered persistent merely because it was changed at runtime.

For example:

```bash
sysctl -w <parameter>=<value>
```

changes the running system.

Persistent configuration should be placed in an appropriate configuration file.

After reviewing the configuration, systems commonly provide:

```bash
sysctl --system
```

to load persistent configuration.

Always verify the resulting value.

---

# 40. Example Kernel Security Parameters

Some Linux kernels support security-related parameters such as:

```text
kernel.kptr_restrict
kernel.dmesg_restrict
fs.protected_hardlinks
fs.protected_symlinks
kernel.unprivileged_bpf_disabled
```

Support and default values vary by:

* kernel version,
* distribution,
* architecture,
* security policy.

Therefore the correct process is:

```bash
sysctl <parameter>
```

followed by confirmation that the parameter is supported and appropriate for the host.

Do not blindly apply a copied sysctl list from another distribution.

---

# 41. Kernel Hardening Must Preserve Functionality

Security hardening is not successful if it breaks:

* networking,
* storage,
* DNS,
* DHCP,
* virtualization,
* monitoring,
* Ansible,
* logging,
* backup,
* legitimate administrative access.

Every kernel-level change should therefore have:

```text
Security reason
+
Compatibility assessment
+
Verification
+
Rollback
```

---

# 42. Bootloader Security

The boot process is part of the kernel security chain.

Relevant components can include:

```text
Firmware
   |
Bootloader
   |
Kernel
   |
initramfs
   |
Userspace
```

Security considerations may include:

* physical access,
* bootloader modification,
* unauthorized kernel parameters,
* rescue-mode access,
* disk encryption,
* secure boot where supported.

The correct security level depends on the system's physical and virtualization threat model.

---

# 43. initramfs Security

The initramfs provides the early userspace environment needed to boot the operating system.

Kernel updates may generate a new initramfs.

If boot problems occur after a kernel update, investigate:

* kernel package,
* initramfs,
* drivers,
* storage configuration,
* bootloader entries,
* filesystem availability.

Do not delete boot files manually as a first troubleshooting step.

---

# 44. `/boot` Capacity

Kernel updates can consume space under:

```text
/boot
```

A nearly full `/boot` filesystem can cause update failures.

Check:

```bash
df -h /boot
```

where `/boot` exists as a separate filesystem.

Also review installed kernels before cleanup.

---

# 45. Kernel Cleanup

Kernel cleanup should be conservative.

Do not use an aggressive command that removes every older kernel.

Preferred lifecycle:

```text
New kernel installed
       |
Boot successfully
       |
Services verified
       |
Fallback retained
       |
Old kernel cleanup
```

The exact number of retained kernels should follow the distribution's normal package-management policy and organizational requirements.

---

# 46. Package Cleanup

Package cleanup should be controlled.

Before removing packages, determine:

```bash
What depends on this package?
```

For infrastructure systems, removing an apparently unused package can affect:

* service dependencies,
* authentication,
* monitoring,
* network tooling,
* backup tooling,
* Ansible modules.

Do not equate "not directly used" with "safe to remove."

---

# 47. Service Restart Impact

Package updates can restart services.

This matters for:

* BIND,
* Kea,
* SSH,
* systemd components,
* networking,
* logging,
* authentication.

A service restart may be harmless in one environment and disruptive in another.

The maintenance procedure should identify expected service restarts before patching.

---

# 48. Critical Lab Service Validation

After patching DNS01, validate at minimum:

```text
BIND
Kea DHCP
Kea DDNS
```

For DNS02:

```text
BIND
Kea DHCP service
```

For Ansible01:

```text
SSH
Ansible
DNS resolution
network connectivity
```

Validation should be based on actual installed service names.

---

# 49. DNS Validation After Patching

After patching a DNS server, validate:

```bash
systemctl --failed
```

Then verify BIND status using the distribution's service name.

Functional DNS validation should include:

```bash
dig @10.20.20.10 linux-aiops.online SOA
dig @10.20.20.11 linux-aiops.online SOA
```

Also validate important records relevant to the lab.

A service being `active` does not prove that DNS is functionally serving correct answers.

---

# 50. BIND Configuration Validation

Before or after a package change, validate BIND configuration using the appropriate tools.

Common examples include:

```bash
named-checkconf
```

and:

```bash
named-checkzone
```

The zone-file path and zone names must match the actual system.

The current lab includes:

```text
/var/lib/bind/db.linux-aiops.online
```

Do not replace the actual lab configuration with a generic example.

---

# 51. Kea Validation After Patching

Kea should be checked at both service and functional levels.

Service-level checks:

```bash
systemctl --failed
```

Then verify the actual Kea unit on the host.

The current lab has a known platform-specific distinction:

```text
DNS01:
kea-dhcp4-server.service

DNS02:
kea-dhcp4.service
```

Do not assume the service unit name is identical on both hosts.

---

# 52. Kea Runtime Paths

Kea may use runtime resources under:

```text
/run/kea
```

or distribution-specific equivalent paths.

The current lab has previously encountered a path difference involving:

```text
/run/kea
/var/run/kea
```

This illustrates why package/service changes must be validated against the actual installed distribution rather than copied blindly between hosts.

---

# 53. Kea DDNS Validation

DNS01 provides the Kea DDNS service.

The known lab control socket is:

```text
/run/kea/kea-ddns-ctrl-socket
```

After package updates, verify:

* DDNS service status,
* control socket availability,
* BIND communication,
* forward DNS behavior,
* reverse DNS behavior where applicable.

---

# 54. Ansible Validation After Patching

Ansible01 is the automation/control host.

After patching:

```text
DNS resolution
SSH connectivity
Ansible inventory
Ansible connectivity
```

should be validated.

Example:

```bash
ansible all -m ping
```

provided the current inventory and SSH configuration are correct.

Do not treat a successful SSH connection to Ansible01 as proof that all managed nodes are healthy.

---

# 55. Patch Validation Model

A useful validation hierarchy is:

```text
1. Package state
2. Kernel state
3. Service state
4. Configuration state
5. Network state
6. Application/function state
```

Example:

```text
Kernel updated
   ↓
BIND service active
   ↓
BIND configuration valid
   ↓
DNS port reachable
   ↓
SOA query succeeds
```

Each level answers a different question.

---

# 56. Logs After Patching

Review relevant logs after significant updates.

Examples:

```bash
journalctl -p warning..alert -b
```

and service-specific logs.

The objective is not to search every historical log line.

Focus on:

* boot errors,
* service failures,
* authentication failures,
* package errors,
* network failures,
* unexpected restarts.

---

# 57. Failed Services

Always check:

```bash
systemctl --failed
```

after significant system changes.

An empty result is useful evidence.

However:

```text
No failed systemd units
```

does not prove application functionality.

Functional tests remain necessary.

---

# 58. Disk Space After Updates

Check:

```bash
df -h
```

Pay particular attention to:

```text
/
/var
/var/log
/boot
```

depending on the filesystem layout.

Package caches and old kernels can consume significant disk space.

Do not delete files from package-managed directories manually to create space.

---

# 59. Inode Capacity

Disk capacity is not the only filesystem concern.

Check inode usage when appropriate:

```bash
df -i
```

A filesystem can have free bytes but insufficient inodes.

This can affect:

* package installation,
* logging,
* temporary files,
* service startup.

---

# 60. Snapshot and Backup Relationship

A VM snapshot is not a complete backup strategy.

Before high-risk maintenance, recovery planning may include:

```text
Configuration backup
+
Application/data backup
+
VM snapshot where appropriate
+
Known-good fallback
```

Snapshots should be used carefully because long-lived snapshots can affect storage performance and lifecycle management.

---

# 61. Do Not Snapshot Everything Indefinitely

Snapshots are useful for controlled change windows.

They should not become the permanent backup system.

A better model is:

```text
Backup
  +
Recovery procedure
  +
Temporary snapshot when justified
```

---

# 62. Patch Rollback

Rollback options depend on the failure.

Possible recovery paths include:

### Package rollback

Use distribution-supported package-management mechanisms where available.

### Configuration rollback

Restore the previous configuration from version control or backup.

### Kernel rollback

Boot a known-good previous kernel.

### VM recovery

Use a controlled snapshot or backup where appropriate.

Do not assume every package can safely be downgraded.

Dependency relationships can make package downgrades more complicated.

---

# 63. Configuration Version Control

Configuration changes should be tracked where appropriate.

The lab's Git repository provides documentation and automation version control.

However, Git should not automatically contain:

* passwords,
* private keys,
* API tokens,
* sensitive secrets,
* unencrypted credentials.

Patch-management documentation should record the change without exposing secrets.

---

# 64. Security Updates and Ansible

Ansible can provide consistent package-management workflows.

A generic cross-platform approach can use:

```text
ansible.builtin.package
```

for package operations supported by the target platform.

Distribution-specific modules can be used when more control is required.

---

# 65. Generic Ansible Package Model

Conceptually:

```yaml
- name: Ensure required package is installed
  ansible.builtin.package:
    name: <package>
    state: present
```

This allows Ansible to use the appropriate package backend.

However, generic modules do not eliminate distribution differences.

For security patching, the playbook must still account for:

* repository state,
* maintenance windows,
* reboot requirements,
* service validation,
* exclusions,
* application dependencies.

---

# 66. Distribution-Specific Ansible Tasks

Use distribution-specific logic when necessary.

Examples:

```text
ansible_facts.os_family
```

can distinguish:

```text
RedHat
Debian
```

This allows a playbook to select appropriate package, repository, or configuration behavior.

Do not create a single command block that assumes:

```text
dnf exists everywhere
```

or:

```text
apt exists everywhere
```

---

# 67. Reboot Automation

Automatic rebooting is a high-impact operation.

Ansible should not reboot infrastructure hosts merely because a kernel update was installed unless the playbook explicitly defines that behavior.

A controlled model is:

```text
Patch
   |
Determine reboot required
   |
Confirm maintenance condition
   |
Reboot
   |
Wait for host
   |
Validate services
```

For critical infrastructure, the reboot policy should be explicit.

---

# 68. Ansible Reboot Validation

Where reboot automation is intentionally designed, the workflow should include:

```text
reboot
↓
wait for connection
↓
verify kernel
↓
verify failed services
↓
verify application
```

A successful SSH reconnection is only one part of validation.

---

# 69. Preventing Accidental Mass Patching

Automation should include safeguards.

Examples:

* explicit inventory groups,
* maintenance variables,
* confirmation controls,
* serial execution,
* tags,
* check mode where supported,
* staged rollout.

For example, patching all infrastructure servers simultaneously is usually less controlled than patching them sequentially when redundancy exists.

---

# 70. Serial Patching

Ansible supports controlled serial execution.

Conceptually:

```yaml
serial: 1
```

means one host is processed at a time.

This can be useful for redundant infrastructure.

The correct value depends on:

* number of hosts,
* redundancy,
* service dependencies,
* maintenance objectives.

---

# 71. Check Mode

Ansible check mode can help preview some changes:

```bash
ansible-playbook site.yml --check
```

However, check mode does not perfectly predict every runtime effect.

It should be treated as an additional validation layer, not a guarantee.

---

# 72. Idempotency

Patch automation should be idempotent where practical.

Desired state:

```text
First run:
system reaches required state

Second run:
no unnecessary changes
```

Idempotency reduces:

* configuration drift,
* accidental repeated changes,
* operational uncertainty.

---

# 73. Package Drift

Package drift occurs when systems that should be equivalent have different package states.

Examples:

```text
DNS01:
BIND version A

DNS02:
BIND version B
```

Differences may be intentional, but they should be understood.

Ansible can help establish and maintain expected package baselines.

---

# 74. Security Baseline Inventory

A useful package-security inventory should record:

* OS distribution,
* OS release,
* running kernel,
* installed kernels,
* package manager,
* enabled repositories,
* critical package versions,
* patch status,
* reboot requirement,
* last maintenance date.

This information supports troubleshooting and interviews.

---

# 75. Patch Compliance

Patch compliance should not simply mean:

```text
apt upgrade was executed
```

A stronger definition is:

```text
Required repositories configured
+
Applicable security updates assessed
+
Approved updates installed
+
Required reboot completed
+
Services validated
+
Exceptions documented
```

---

# 76. Security Exceptions

Not every update can necessarily be installed immediately.

An exception should document:

* package,
* vulnerability/advisory,
* reason for delay,
* affected host,
* compensating control,
* owner,
* planned remediation date.

An undocumented exception becomes technical debt and security risk.

---

# 77. Emergency Security Patching

A critical vulnerability may require patching outside the normal maintenance schedule.

Emergency patching should still include:

```text
Impact assessment
Recovery check
Controlled update
Functional verification
Documentation
```

Emergency does not mean uncontrolled.

---

# 78. Network Dependency During Patching

Package updates commonly require network connectivity.

For infrastructure servers, confirm:

```text
DNS
routing
gateway
repository access
firewall policy
```

before troubleshooting the package manager.

A package manager failure does not automatically mean the repository is broken.

---

# 79. DNS Dependency

Because DNS01 and DNS02 provide DNS services, patching one DNS server can affect the other hosts' ability to resolve names.

Before patching a DNS server, verify that the alternate resolver remains functional where applicable.

Example:

```bash
dig @10.20.20.11 linux-aiops.online SOA
```

before maintenance on DNS01.

The reverse should be considered before DNS02 maintenance.

---

# 80. DHCP Dependency

DNS01 provides Kea DHCP functionality in the current architecture.

Before patching DNS01, understand the current DHCP availability design.

Do not assume that DNS redundancy automatically means DHCP redundancy.

The DHCP service architecture and failover behavior must be documented separately.

---

# 81. Patching Ansible01

Ansible01 is the automation host.

Before patching it, consider:

* current automation jobs,
* SSH access,
* inventory availability,
* credentials,
* repository state,
* local Git state,
* Ansible execution dependencies.

Patching Ansible01 should not unexpectedly interrupt an active automation workflow.

---

# 82. Patching Jumpbox01

Jumpbox01 is an administrative access path.

Before patching it, ensure that another administrative path exists.

A jump host should not become the only recovery path for infrastructure maintenance unless that dependency is intentional and protected.

---

# 83. Security Hardening and Kernel Parameters

Kernel security settings should be treated as configuration management items.

Recommended model:

```text
Document desired setting
        |
Check kernel support
        |
Apply controlled change
        |
Verify runtime value
        |
Verify persistence
        |
Test application behavior
```

Avoid copying a large "Linux hardening sysctl list" without understanding each parameter.

---

# 84. Unsupported Kernel Parameters

If:

```bash
sysctl <parameter>
```

returns an error, do not automatically create the parameter.

The parameter may:

* not exist on the current kernel,
* have been renamed,
* be distribution-specific,
* require a module,
* have been removed.

Research the actual supported mechanism before applying it.

---

# 85. Kernel Security vs Application Security

Kernel hardening protects the operating-system layer.

It does not replace:

* SSH hardening,
* firewall controls,
* SELinux/AppArmor,
* least privilege,
* secure application configuration,
* patch management,
* logging,
* backups.

Security is layered.

---

# 86. Package Security vs Configuration Security

Updating BIND does not automatically make a BIND configuration secure.

Updating Kea does not automatically make DHCP configuration secure.

Updating OpenSSH does not automatically produce a hardened SSH configuration.

Therefore:

```text
Patch management
+
Configuration hardening
```

must be treated as separate but related controls.

---

# 87. Critical Package Categories

For this lab, special attention should be given to packages providing:

```text
OpenSSH
BIND
Kea
systemd
kernel
sudo
Python
Ansible
firewall components
logging/auditing components
```

The actual package names differ between distributions.

---

# 88. Package Updates and Configuration Files

Package updates can sometimes change configuration-file behavior.

Administrators should review package-manager prompts and configuration changes carefully.

Do not automatically overwrite a customized infrastructure configuration with a vendor default.

For important services:

```text
Backup
+
Compare
+
Validate
+
Restart only when appropriate
```

---

# 89. BIND Package Updates

BIND updates should be followed by:

```text
service status
configuration validation
zone validation
DNS functional testing
```

The lab's authoritative zone:

```text
linux-aiops.online.
```

should remain correctly served.

---

# 90. Kea Package Updates

Kea updates should be followed by:

```text
configuration validation
service validation
socket/runtime validation
DHCP functional validation
DDNS validation where applicable
```

Do not assume a successful package installation means Kea is operational.

---

# 91. SSH Package Updates

OpenSSH updates can affect:

* daemon behavior,
* supported cryptographic algorithms,
* configuration syntax,
* authentication behavior.

Before restarting SSH after an update, validate the configuration where the installed SSH implementation supports it.

A common OpenSSH validation command is:

```bash
sshd -t
```

Use the correct binary/path for the installed platform.

Keep an existing administrative session open while testing SSH changes.

---

# 92. Sudo Package Updates

Sudo is security-critical.

After updates, validate:

* sudo command behavior,
* `/etc/sudoers`,
* included files,
* administrative access.

Always use:

```bash
visudo
```

for manual sudoers editing.

Do not test sudo changes by closing your only working administrative session.

---

# 93. Package Manager Logs

Package managers maintain transaction/history information.

This is useful for:

* auditing,
* troubleshooting,
* identifying recent changes,
* understanding package dependencies.

The exact commands differ by platform.

RHEL-family systems may provide:

```bash
dnf history
```

Debian-family systems may rely on APT/dpkg logs such as:

```text
/var/log/apt/
 /var/log/dpkg.log
```

The exact logging layout depends on the distribution.

---

# 94. Change Correlation

When a service fails after patching, correlate:

```text
Change time
+
Package transaction
+
Service restart
+
Journal logs
+
Configuration differences
```

This is often more useful than immediately reinstalling the service.

---

# 95. Patch Failure Workflow

If an update fails:

```text
STOP
 |
Collect error
 |
Check package-manager state
 |
Check disk space
 |
Check repository connectivity
 |
Check dependency conflict
 |
Check logs
 |
Determine recovery path
 |
Resume only after cause is understood
```

Do not repeatedly rerun a failing command without understanding the failure.

---

# 96. Dependency Conflict

Package dependency errors can occur when:

* repositories are inconsistent,
* third-party packages are installed,
* packages are pinned,
* versions are incompatible,
* a repository is missing,
* partial updates occurred.

Do not force dependency resolution blindly on infrastructure systems.

---

# 97. Partial Package Update

A partial update can leave a system in an inconsistent state.

If a package manager reports an interrupted transaction:

```text
Do not reboot blindly.
```

First establish the package-manager state and use the distribution-supported recovery procedure.

The correct repair commands differ between RPM and Debian package systems.

---

# 98. Repository Availability Failure

If updates fail because repositories cannot be reached, test the underlying layers:

```text
DNS resolution
   ↓
Routing
   ↓
TCP connectivity
   ↓
TLS/certificate
   ↓
Repository availability
```

This is a standard Linux troubleshooting model.

---

# 99. Security Patch Verification

After applying security updates:

1. Confirm package transaction success.
2. Confirm the expected package version.
3. Confirm kernel state if applicable.
4. Check failed services.
5. Check logs.
6. Test critical applications.
7. Check network connectivity.
8. Document the change.

---

# 100. Example Verification Structure

A production-style verification record can look like:

```text
Host:
Maintenance window:
Packages updated:
Kernel before:
Kernel after:
Reboot required:
Reboot completed:
Failed units:
Critical services:
Functional tests:
Issues:
Rollback required:
Final status:
```

This creates an auditable maintenance trail.

---

# 101. Security Patch Evidence

Useful evidence includes:

```bash
uname -r
```

package queries:

```bash
rpm -q <package>
```

or:

```bash
dpkg -s <package>
```

service state:

```bash
systemctl --failed
```

and functional application tests.

Evidence should be stored according to the lab's documentation and change-management approach.

---

# 102. Do Not Claim Patch Compliance Without Evidence

Statements such as:

```text
All servers are fully patched.
```

require evidence.

A better operational statement is:

```text
The approved maintenance window was completed and the recorded package baseline was verified on the specified hosts.
```

Only make that statement after actually performing and recording the verification.

---

# 103. Security Maintenance Frequency

Patch frequency should be based on:

* vulnerability severity,
* vendor advisory,
* exposure,
* business impact,
* maintenance availability,
* operational risk.

There is no universal rule that every Linux server must be patched on exactly the same schedule.

---

# 104. Kernel Live Patching

Some enterprise environments provide live-kernel patching technologies.

Examples include distribution/vendor-specific mechanisms such as:

```text
kpatch
Ksplice
Livepatch
```

Availability and licensing vary.

Live patching can reduce reboot requirements for certain kernel security fixes.

It does not eliminate the need for:

* normal package updates,
* planned reboots,
* full kernel lifecycle management,
* compatibility testing.

Do not claim that live patching is enabled in this lab unless it has actually been implemented and verified.

---

# 105. Live Patching vs Normal Kernel Update

Normal model:

```text
Install kernel
     |
Reboot
     |
New kernel running
```

Live-patch model:

```text
Install supported live patch
     |
Affected kernel code updated
     |
System continues running
```

Live patching is not universal and does not apply to every kernel change.

---

# 106. Kernel Security Maintenance Strategy

A practical strategy is:

```text
Routine security updates
        |
Controlled kernel updates
        |
Planned reboot
        |
Post-reboot validation
        |
Fallback retained
```

Live patching can be considered as an advanced operational capability, not a mandatory baseline for this lab.

---

# 107. Patch Management and Backups

Before a significant package or kernel change, confirm that the recovery mechanism is available.

For the lab this may include:

```text
configuration backups
Git history
service configuration backups
VM-level recovery mechanisms
known-good kernel
```

The exact recovery mechanism should match the failure being addressed.

---

# 108. Patch Management and Git

Git provides version history for:

```text
documentation
Ansible automation
configuration templates
runbooks
```

It does not automatically back up:

```text
runtime state
package databases
private keys
service data
```

Therefore Git is one part of recovery, not the complete backup solution.

---

# 109. Security Baseline by Platform

## RHEL Family

Primary tools:

```text
dnf
rpm
firewalld
SELinux
systemctl
sysctl
```

Common security considerations:

* SELinux policy,
* firewalld zones,
* RPM signatures,
* DNF repositories,
* kernel packages,
* systemd services.

---

## Debian Family

Primary tools commonly include:

```text
apt
dpkg
ufw
nftables
AppArmor
systemctl
sysctl
```

Common security considerations:

* AppArmor,
* APT repository authentication,
* package state,
* kernel packages,
* systemd services,
* nftables/UFW policy.

These are common patterns, not mandatory configurations for every release.

---

# 110. Cross-Platform Rule

Never interpret:

```text
RHEL command
```

as:

```text
Linux command
```

Likewise:

```text
Ubuntu command
```

does not automatically apply to every Debian-family system.

Always determine:

```bash
cat /etc/os-release
```

before applying distribution-specific procedures.

---

# 111. Platform Identification

A basic platform check:

```bash
cat /etc/os-release
```

Additional information:

```bash
uname -r
```

Then select the appropriate package-management and security procedure.

This is especially important in Ansible automation.

---

# 112. Controlled Patching in the Current Lab

A future production-style patch exercise should follow:

```text
Inventory
   |
Identify OS
   |
Check package state
   |
Check kernel
   |
Check services
   |
Confirm recovery
   |
Patch one host
   |
Verify
   |
Patch next host
```

This should be performed only after the documentation phase defines the exact implementation plan.

---

# 113. Current Lab: Target vs Implemented State

The following should **not** currently be assumed:

* unattended security updates are enabled,
* live kernel patching is enabled,
* automatic reboots are configured,
* kernel sysctl hardening has been implemented,
* package exclusions are configured,
* all hosts are fully patched,
* a formal patch compliance system is operational.

These are documented capabilities or future implementation areas unless independently verified.

---

# 114. Security Hardening Implementation Principle

When Phase 08 moves from documentation into practical implementation, changes should be staged.

Recommended sequence:

```text
Baseline
   |
Backup
   |
One control
   |
Verify
   |
Document
   |
Automate
   |
Repeat
```

This reduces the chance of combining several unknown changes into one troubleshooting problem.

---

# 115. Do Not Apply Generic Internet Hardening Scripts

Avoid blindly running:

```text
Linux hardening scripts
```

from unknown sources.

Reasons include:

* distribution mismatch,
* unsupported sysctl settings,
* firewall lockout,
* SSH lockout,
* application breakage,
* SELinux/AppArmor conflicts,
* undocumented changes.

Security hardening should be understood and controlled.

---

# 116. Package Hardening Checklist

Before considering package security complete:

* [ ] OS identified.
* [ ] Trusted repositories identified.
* [ ] Unexpected repositories reviewed.
* [ ] Package manager identified.
* [ ] Security update process documented.
* [ ] General update process documented.
* [ ] Package signing model understood.
* [ ] Package exclusions documented.
* [ ] Package history available.
* [ ] Critical packages identified.
* [ ] Recovery process documented.

---

# 117. Kernel Hardening Checklist

* [ ] Running kernel identified.
* [ ] Installed kernels identified.
* [ ] Fallback kernel retained.
* [ ] `/boot` capacity checked.
* [ ] Kernel update process documented.
* [ ] Reboot requirements understood.
* [ ] Kernel modules reviewed where required.
* [ ] Sysctl baseline documented.
* [ ] Supported kernel parameters verified.
* [ ] Boot recovery path documented.
* [ ] Kernel rollback procedure documented.

---

# 118. Post-Patch Verification Checklist

### Operating system

* [ ] Package transaction completed.
* [ ] No package-manager error remains.
* [ ] Disk space healthy.
* [ ] Kernel verified.

### Services

* [ ] No unexpected failed units.
* [ ] Critical services running.
* [ ] Logs reviewed.

### Network

* [ ] DNS resolution works.
* [ ] Required routes work.
* [ ] Required firewall access works.

### Applications

* [ ] BIND functional.
* [ ] Kea functional.
* [ ] DDNS functional where applicable.
* [ ] Ansible connectivity functional.

### Recovery

* [ ] Fallback remains available.
* [ ] Change documented.

---

# 119. Interview Knowledge — Package Management

A senior Linux administrator should be able to explain:

> "How do you safely patch a Linux server?"

A strong answer should include:

1. Identify the OS and package manager.
2. Review repositories and applicable security updates.
3. Check service dependencies and maintenance impact.
4. Confirm backup/recovery.
5. Apply approved updates.
6. Reboot if required.
7. Verify kernel and services.
8. Perform functional tests.
9. Review logs.
10. Document the result.

---

# 120. Interview Knowledge — Kernel Updates

Question:

> "Why can `uname -r` still show the old kernel after a kernel update?"

Answer:

Because the package may have installed a newer kernel without rebooting into it.

The running kernel is loaded at boot.

Therefore:

```text
Installed kernel
```

and:

```text
Running kernel
```

are separate states.

---

# 121. Interview Knowledge — Package Signing

Question:

> "Does a signed package mean it is secure?"

Answer:

No.

A valid signature establishes package authenticity and integrity within the trusted package-signing model.

It does not mean that the software contains no vulnerabilities.

Security advisories and patch management are still required.

---

# 122. Interview Knowledge — Kernel Rollback

Question:

> "What would you do if the server fails after a kernel update?"

Answer:

> I would use the available console or VM access to boot the previously known-good kernel, verify system recovery, collect logs, and investigate the new kernel, initramfs, drivers, or related package changes. I would keep the working fallback until the new kernel is proven stable.

---

# 123. Interview Knowledge — Automatic Updates

Question:

> "Should production Linux servers automatically install every update?"

Answer:

> It depends on the operational policy and system role. Automatic security updates can reduce exposure, but infrastructure servers may require controlled maintenance because updates can restart services, introduce dependencies, or require a reboot. The policy should define what is automated, what is staged, and how failures are detected and recovered.

---

# 124. Interview Knowledge — Cross-Platform Patching

Question:

> "How do you write one patching strategy for Ubuntu and RHEL?"

Answer:

> I keep the security policy common but separate implementation details. The policy defines patch scope, maintenance windows, verification, rollback, and documentation. The implementation detects the OS family and uses the appropriate package manager, repository configuration, kernel tooling, and service validation.

---

# 125. Senior Administrator Troubleshooting Scenario

### Problem

A package update fails.

### Approach

```text
1. Read the exact error.
2. Identify package-manager state.
3. Check repository connectivity.
4. Check DNS.
5. Check disk space.
6. Check dependency conflicts.
7. Check package-manager logs/history.
8. Avoid forceful cleanup.
9. Repair using the distribution-supported method.
10. Verify package and service state.
```

This demonstrates controlled troubleshooting rather than trial-and-error commands.

---

# 126. Senior Administrator Troubleshooting Scenario

### Problem

A server rebooted after kernel maintenance but DNS is unavailable.

Investigate in layers:

```text
Boot
 ↓
Kernel
 ↓
Network
 ↓
Firewall
 ↓
BIND service
 ↓
BIND configuration
 ↓
Zone
 ↓
DNS query
```

This prevents jumping directly to application configuration.

---

# 127. Senior Administrator Troubleshooting Scenario

### Problem

Kea does not start after a package update.

Check:

```text
1. Service status
2. Journal
3. Configuration validation
4. Runtime directory/socket
5. File ownership/permissions
6. SELinux/AppArmor if applicable
7. Port/socket conflicts
8. Recent package/configuration changes
```

The exact service name and runtime paths must be verified on the host.

---

# 128. Senior Administrator Troubleshooting Scenario

### Problem

Ansible cannot reconnect after patching.

Check:

```text
1. Host reachable?
2. DNS resolves?
3. SSH service running?
4. Firewall allowing SSH?
5. SSH configuration valid?
6. Authentication working?
7. Python/Ansible dependencies available?
8. Inventory still correct?
```

Do not immediately rebuild the host.

---

# 129. Security Operations Principle

The safest patch-management model is not:

```text
Update everything immediately.
```

It is:

```text
Know what changed.
Know why it changed.
Know how to verify it.
Know how to recover it.
```

---

# 130. Phase 08.8 Outcome

After completing this document, the Linux-AIOps lab has a defined model for:

* trusted package sources,
* package signing,
* security advisories,
* patch lifecycle,
* controlled updates,
* package integrity,
* kernel lifecycle,
* kernel rollback,
* sysctl security,
* reboot planning,
* automatic-update considerations,
* Ansible-based patch automation,
* cross-platform package management,
* post-patch verification,
* infrastructure-service validation,
* recovery and troubleshooting.

The next implementation phase should apply these principles carefully to the actual lab hosts rather than assuming the target baseline is already enabled.

---

# 131. Final Baseline

The package, patch, and kernel security baseline is:

```text
Trusted repositories
        +
Authenticated packages
        +
Controlled patching
        +
Known kernel state
        +
Fallback kernel
        +
Validated services
        +
Documented recovery
        +
Cross-platform automation
```

Security maintenance is complete only when the system is both **patched and operationally verified**.
