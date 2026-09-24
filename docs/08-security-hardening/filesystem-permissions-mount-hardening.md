# 08.7 — Filesystem, Permissions & Secure Mount Hardening

## Purpose

Filesystem security is a core part of Linux host hardening.

A secure network and firewall configuration can still be undermined if:

* sensitive files are writable by the wrong users
* service directories have excessive permissions
* privileged executables are unnecessary or unsafe
* temporary directories are misconfigured
* filesystem mounts expose unnecessary device, SUID, or execution capabilities
* `/etc/fstab` contains unsafe or incorrect mount configuration
* backup data does not preserve required permissions or security metadata
* disk or inode exhaustion causes critical services to fail
* administrators make recursive permission changes without understanding application ownership

This document defines the filesystem, permissions, ownership, ACL, temporary-directory, and mount-security baseline for the Linux-AIOps lab.

The objective is not to apply every possible hardening option blindly.

The objective is to understand:

1. how Linux filesystem permissions work
2. how service ownership should be designed
3. how privileged files and directories should be audited
4. when ACLs are appropriate
5. how secure mount options reduce attack surface
6. how filesystem security interacts with SELinux/AppArmor
7. how filesystem controls affect DNS, DHCP, DDNS, Ansible, SSH, backups, and recovery
8. how to implement these controls safely and reversibly
9. how to verify filesystem security in production-like environments

---

# 1. Security Objectives

The filesystem security baseline has the following objectives.

### Objective 1 — Protect system configuration

Sensitive configuration under paths such as:

```text
/etc
/etc/ssh
/etc/sudoers
/etc/sudoers.d
```

must not be writable by unauthorized users.

---

### Objective 2 — Protect service data

Service-specific data should be owned by the appropriate service account or administrative group.

Examples in this lab include:

```text
/var/lib/bind
/var/log
/run/kea
```

The exact ownership and permissions must always be verified against the installed package and active service configuration before modification.

---

### Objective 3 — Minimize privileged filesystem behavior

Unnecessary:

* SUID files
* SGID files
* world-writable directories
* world-writable files
* writable privileged directories

should be identified and reviewed.

Not every SUID or SGID object is automatically insecure.

The objective is controlled exposure, not indiscriminate deletion.

---

### Objective 4 — Protect temporary storage

Temporary directories such as:

```text
/tmp
/var/tmp
```

must prevent users from modifying or deleting files belonging to other users.

The sticky bit is an important control.

---

### Objective 5 — Reduce mount attack surface

Where technically appropriate, separate filesystems can use options such as:

```text
nodev
nosuid
noexec
ro
```

These controls must be applied based on the purpose of the filesystem.

They should not be added blindly to the root filesystem or to paths required by applications.

---

### Objective 6 — Preserve service availability

Security controls must not break:

* BIND
* Kea DHCP
* Kea DHCP-DDNS
* SSH
* Ansible
* systemd
* logging
* backup and recovery

Hardening must therefore include compatibility testing and rollback planning.

---

# 2. Current Lab Security Context

The current Linux-AIOps lab contains the following important Linux systems.

| Host      | Address       | Role                                       |
| --------- | ------------- | ------------------------------------------ |
| DNS01     | `10.20.20.10` | Authoritative DNS, Kea DHCP, Kea DHCP-DDNS |
| DNS02     | `10.20.20.11` | Secondary DNS / DHCP infrastructure        |
| Ansible01 | `10.20.50.10` | Ansible automation/controller              |
| Jumpbox01 | `10.20.10.10` | Management access                          |

The network architecture includes:

```text
INFRA
10.20.20.0/24

Automation
10.20.50.0/24

DMZ
10.20.60.0/24
```

OPNsense provides network-layer segmentation and firewalling.

Linux host firewalling and filesystem security provide additional defense in depth.

---

# 3. Current Service-Specific Filesystem Context

Filesystem security must account for the services actually used by the lab.

## 3.1 BIND

DNS01 contains the authoritative zone data.

A known zone-file path is:

```text
/var/lib/bind/db.linux-aiops.online
```

The file is expected to be controlled by the BIND service account according to the installed distribution's packaging and configuration.

Before changing permissions:

```bash
sudo stat /var/lib/bind/db.linux-aiops.online
```

Also inspect:

```bash
sudo ls -ld /var/lib/bind
sudo ls -la /var/lib/bind
```

Do not use:

```bash
chmod -R
chown -R
```

against the BIND data directory without first understanding the package's expected ownership and the files BIND must write.

---

## 3.2 Kea

Kea uses service-specific runtime and configuration directories.

The lab includes:

```text
/run/kea
```

for runtime state on systems where that path is used.

The exact runtime directory can differ between distributions and package layouts.

Inspect the actual system:

```bash
sudo systemctl show kea-dhcp4-server.service -p RuntimeDirectory
```

or, where applicable:

```bash
sudo systemctl show kea-dhcp4.service -p RuntimeDirectory
```

Then inspect:

```bash
sudo ls -ld /run/kea
```

Do not manually convert `/run/kea` into a persistent filesystem directory.

`/run` is normally runtime-managed storage.

---

## 3.3 Kea DHCP-DDNS

The lab uses Kea DHCP-DDNS.

A known control socket is:

```text
/run/kea/kea-ddns-ctrl-socket
```

This is runtime state.

Its permissions should be controlled by the service and system configuration.

Do not make runtime sockets persistent by placing them manually in `/var` or `/etc`.

---

## 3.4 Ansible repository

The automation repository is:

```text
~/devops-lab
```

The repository should normally belong to the administrator or automation user who manages it.

Check:

```bash
ls -ld ~/devops-lab
find ~/devops-lab -maxdepth 2 -type f -printf '%M %u:%g %p\n' | head
```

Avoid making the entire repository root-owned if the normal workflow requires the administrator to:

* edit files
* run Git commands
* create branches
* commit changes
* execute local validation

---

# 4. Linux Filesystem Security Model

Linux filesystem access is based on multiple layers.

The most important are:

1. ownership
2. permission bits
3. ACLs
4. filesystem attributes
5. mount options
6. SELinux/AppArmor
7. process privileges
8. namespaces and container boundaries where applicable

Filesystem security is therefore not simply:

```text
chmod
```

A secure design considers the complete access path.

---

# 5. File Ownership

Every normal Linux filesystem object has:

* user owner
* group owner
* permission mode

Inspect ownership with:

```bash
ls -l /path/to/file
```

For example:

```text
-rw-r----- 1 root named 1234 Sep 24 07:00 example.conf
```

This means:

```text
owner = root
group = named
```

The owner and group should reflect the intended administration and service model.

---

# 6. Permission Classes

Traditional Linux permissions apply to:

```text
user
group
other
```

For a file:

```text
-rw-r-----
```

the interpretation is:

```text
owner  = rw-
group  = r--
other  = ---
```

The permission values are:

| Permission | Numeric value |
| ---------- | ------------: |
| read       |             4 |
| write      |             2 |
| execute    |             1 |

Therefore:

```text
750
```

means:

```text
owner = rwx
group = r-x
other = ---
```

---

# 7. Directory Permissions

Directory permissions have different meanings from regular files.

For directories:

### Read

Allows listing directory entries.

### Write

Allows creating, deleting, or renaming entries, subject to additional controls.

### Execute

Allows traversal/search of the directory.

This is why a directory can have:

```text
rwx
```

while a regular configuration file might require only:

```text
rw-
```

---

# 8. Why Directory Execute Permission Matters

Suppose:

```text
/opt/application/config.conf
```

has correct file permissions.

If the parent directory does not allow traversal, the user may still be unable to access the file.

Inspect the complete path with:

```bash
namei -l /opt/application/config.conf
```

This is one of the most useful commands for troubleshooting permission problems.

---

# 9. Inspecting Permissions Safely

Useful commands include:

```bash
ls -l /path
```

```bash
ls -ld /path
```

```bash
stat /path
```

```bash
namei -l /path/to/file
```

For recursive investigation:

```bash
find /path -maxdepth 2 -printf '%M %u:%g %p\n'
```

Avoid recursively changing permissions before understanding the existing state.

---

# 10. `stat` for Detailed Verification

`stat` provides detailed metadata.

Example:

```bash
stat /etc/ssh/sshd_config
```

Useful fields include:

```text
Access
Uid
Gid
Access
Modify
Change
```

For security verification:

```bash
stat -c '%A %a %U %G %n' /etc/ssh/sshd_config
```

This provides:

```text
symbolic permissions
numeric permissions
owner
group
path
```

---

# 11. Protecting `/etc`

`/etc` contains critical system configuration.

Examples include:

```text
/etc/passwd
/etc/group
/etc/shadow
/etc/sudoers
/etc/ssh/
/etc/fstab
```

The exact permissions are distribution-dependent.

Do not force a single permission value across all files in `/etc`.

Instead:

1. inspect package defaults
2. understand file sensitivity
3. preserve required service access
4. remove unnecessary write access
5. verify service operation

---

# 12. Protecting `/etc/passwd`

`/etc/passwd` contains account information.

It normally needs to be readable by normal processes because many applications resolve usernames and UIDs through it.

Do not make it private to root simply because it is an authentication-related file.

Security hardening must preserve normal system functionality.

---

# 13. Protecting `/etc/shadow`

`/etc/shadow` contains password-hash information and must receive significantly stronger protection than `/etc/passwd`.

Inspect:

```bash
sudo stat /etc/shadow
```

and:

```bash
sudo ls -l /etc/shadow
```

Do not make `/etc/shadow` broadly readable.

---

# 14. Protecting Sudo Configuration

Important paths include:

```text
/etc/sudoers
/etc/sudoers.d/
```

Validate sudo configuration using:

```bash
sudo visudo -c
```

For an individual file:

```bash
sudo visudo -cf /etc/sudoers.d/example
```

Do not edit `/etc/sudoers` using a normal text editor when `visudo` can be used.

`visudo` helps prevent syntax errors from locking administrators out of sudo.

---

# 15. Protecting SSH Configuration

Important files include:

```text
/etc/ssh/sshd_config
/etc/ssh/sshd_config.d/
```

Inspect:

```bash
sudo ls -ld /etc/ssh
sudo ls -l /etc/ssh/sshd_config
```

After configuration changes, validate the syntax before restarting SSH.

Example:

```bash
sudo sshd -t
```

The exact command can differ depending on distribution/package layout.

---

# 16. Home Directory Security

User home directories can contain:

* SSH keys
* shell history
* configuration
* tokens
* credentials
* Git configuration
* application secrets

Inspect:

```bash
ls -ld /home/*
```

For a specific user:

```bash
ls -ld /home/<user>
```

Sensitive files should not be broadly writable or readable.

---

# 17. SSH Private Key Permissions

A private SSH key normally requires restrictive permissions.

Typical example:

```text
600
```

The `.ssh` directory is commonly:

```text
700
```

Verify:

```bash
stat -c '%A %a %U %G %n' ~/.ssh
```

and:

```bash
stat -c '%A %a %U %G %n' ~/.ssh/id_*
```

Do not change ownership or permissions recursively without checking whether the directory contains files with different intended purposes.

---

# 18. `.ssh/authorized_keys`

The file:

```text
~/.ssh/authorized_keys
```

contains public keys that may allow access to the account.

Inspect:

```bash
stat ~/.ssh/authorized_keys
```

The file should not be writable by unrelated users.

SSH may also reject insecure ownership or permissions depending on configuration.

---

# 19. Umask

`umask` controls the default permissions removed when new files and directories are created.

Inspect:

```bash
umask
```

For the current shell:

```bash
umask -S
```

The effective value depends on the process and its service/session configuration.

Do not assume that the interactive shell's `umask` is automatically the same as a systemd service's umask.

---

# 20. Umask Security Principle

A restrictive umask can reduce accidental exposure.

For example:

```text
027
```

may result in more restrictive default group/other permissions than a permissive value.

However, the correct value depends on:

* application requirements
* shared group workflows
* service behavior
* distribution defaults
* organizational policy

Do not change the global umask without understanding its effect.

---

# 21. SUID

SUID on a regular executable causes the process to run with the file owner's effective privileges.

Find SUID files:

```bash
sudo find / -xdev -type f -perm -4000 -ls
```

This should be treated as an audit, not an automatic removal operation.

Some SUID programs are legitimate and required by the operating system.

---

# 22. SUID Review Process

For each unexpected SUID file:

1. identify the package
2. determine why it exists
3. determine whether it is required
4. check package documentation
5. check whether it is modified
6. remove or restrict it only if justified
7. verify system functionality

Find the package owner using the distribution's package manager.

---

# 23. SGID Files

SGID on an executable can cause execution with the file's group privileges.

Find SGID files:

```bash
sudo find / -xdev -type f -perm -2000 -ls
```

Again, review before changing anything.

---

# 24. SGID Directories

SGID on a directory causes newly created files to inherit the directory's group in common Linux filesystem behavior.

This can be useful for controlled collaboration.

Example:

```text
drwxrws---
```

A shared operations directory may intentionally use SGID.

The group should be tightly controlled.

---

# 25. Sticky Bit

The sticky bit on a directory restricts deletion/renaming of entries to the file owner, directory owner, or privileged user.

A common example is:

```text
/tmp
```

Check:

```bash
ls -ld /tmp
```

A typical secure result resembles:

```text
drwxrwxrwt
```

The final:

```text
t
```

represents the sticky bit.

---

# 26. World-Writable Directories

Audit directories writable by everyone:

```bash
sudo find / -xdev -type d -perm -0002 -ls
```

Not every world-writable directory is automatically unsafe.

For each result determine:

* why it is writable
* whether the sticky bit is present
* whether it is application-required
* whether a narrower permission model is possible

---

# 27. World-Writable Files

Audit world-writable regular files:

```bash
sudo find / -xdev -type f -perm -0002 -ls
```

These require review because an attacker who can modify a privileged application's configuration, script, or executable may be able to influence privileged execution.

Do not automatically delete or chmod every result.

---

# 28. SUID, SGID and World-Writable Audit Limitations

The following commands are useful:

```bash
find / -xdev ...
```

but they have limitations.

They:

* scan only one filesystem because of `-xdev`
* may produce large output
* may encounter permission errors
* may find package-managed files that are legitimate
* should be interpreted in context

For large systems, target known filesystems first.

---

# 29. Linux ACLs

Traditional permissions provide:

```text
owner
group
other
```

Access Control Lists provide additional per-user and per-group permissions.

Useful commands include:

```bash
getfacl /path
```

and:

```bash
setfacl
```

Availability depends on installed filesystem/ACL support and distribution packaging.

---

# 30. When ACLs Are Useful

ACLs can be useful when:

* one additional administrator needs access
* multiple operational groups need controlled access
* changing the primary group would be undesirable
* a service needs narrowly scoped access

Example:

```text
root
named
operations
backup
```

The correct solution may sometimes be an ACL rather than broadening normal group permissions.

---

# 31. ACL Risk

ACLs can make permissions harder to understand.

A simple:

```text
640
```

is easier to audit than a complex ACL with many entries.

Therefore:

> Use ACLs when they solve a real access-control requirement, not merely because they are available.

Always inspect ACLs when troubleshooting unexpected access.

```bash
getfacl /path/to/file
```

---

# 32. Default ACLs

Directories can have default ACLs that affect newly created files.

Inspect:

```bash
getfacl /path/to/directory
```

A default ACL is security-relevant because it changes future object permissions.

Do not add default ACLs to broad system directories without a specific requirement.

---

# 33. Extended Attributes

Linux filesystems may support extended attributes.

Inspect:

```bash
getfattr -d /path/to/file
```

Some security frameworks and applications depend on extended attributes.

Do not remove extended attributes blindly.

---

# 34. Immutable Attribute

Some files may have the immutable attribute.

Inspect:

```bash
lsattr /path/to/file
```

An immutable file can resist normal modification operations.

The attribute can be changed with:

```bash
chattr
```

but this should be used carefully.

Immutable flags can interfere with:

* configuration management
* package updates
* log rotation
* backups
* service operation

They are not a replacement for correct ownership and permissions.

---

# 35. Protecting Service Configuration

Service configuration should normally follow the principle:

```text
administrator writes
service reads
unrelated users cannot modify
```

However, some services need to write configuration-related state.

The actual requirement must be determined per application.

For example, BIND dynamic updates may require writable zone/journal locations.

Therefore:

> Never apply a generic `chmod` policy to service directories without understanding the service's read/write requirements.

---

# 36. BIND Filesystem Security

For BIND, inspect:

```bash
sudo ls -ld /var/lib/bind
```

and:

```bash
sudo find /var/lib/bind -maxdepth 2 -printf '%M %u:%g %p\n'
```

Also inspect:

```bash
sudo systemctl status named
```

or, depending on distribution:

```bash
sudo systemctl status bind9
```

The service account and group names can differ between distributions.

---

# 37. BIND Zone File Security

The known zone file:

```text
/var/lib/bind/db.linux-aiops.online
```

must remain writable only where required.

Because this lab uses dynamic DNS/DDNS, write access may be necessary for the BIND process.

Before changing permissions, verify:

```bash
sudo stat /var/lib/bind/db.linux-aiops.online
```

and inspect:

```bash
sudo named-checkzone linux-aiops.online /var/lib/bind/db.linux-aiops.online
```

where the distribution's BIND tooling supports that path and syntax.

---

# 38. BIND Journal Files

Dynamic DNS may create journal files associated with a zone.

Do not delete journals simply because they are not present in the static zone file.

A journal may contain dynamic updates not yet merged into the zone file.

Always understand BIND's dynamic-update workflow before modifying:

```text
*.jnl
```

files.

---

# 39. Kea Filesystem Security

Kea may use:

* configuration files
* lease databases
* runtime directories
* control sockets
* log files

The exact paths depend on distribution packaging and configuration.

Inspect the active service:

```bash
sudo systemctl status kea-dhcp4-server.service
```

or where applicable:

```bash
sudo systemctl status kea-dhcp4.service
```

Then inspect the process:

```bash
ps -ef | grep '[k]ea'
```

---

# 40. Kea Runtime Paths

The lab uses runtime paths under:

```text
/run/kea
```

including the known DDNS control socket:

```text
/run/kea/kea-ddns-ctrl-socket
```

`/run` is normally temporary runtime storage.

Do not create permanent backup copies inside `/run`.

If the service fails because a runtime directory is missing, investigate the systemd unit and service configuration instead of manually creating permanent filesystem structures.

---

# 41. Ansible Filesystem Security

The Ansible controller contains:

```text
~/devops-lab
```

This repository contains infrastructure configuration and automation code.

Sensitive material must not be unnecessarily readable by other local users.

Potentially sensitive files include:

```text
inventory
group_vars
host_vars
vault files
private keys
temporary files
credentials
```

The exact permissions should follow the actual security design.

---

# 42. Git Repository Ownership

Verify:

```bash
ls -ld ~/devops-lab
```

and:

```bash
find ~/devops-lab -maxdepth 2 -type d -printf '%M %u:%g %p\n'
```

The working tree should normally be controlled by the administrator who performs Git operations.

Avoid mixing:

```text
root-owned files
```

with:

```text
user-owned repository files
```

unless there is a deliberate reason.

---

# 43. Private Keys in the Automation Environment

Private keys should be protected.

Example:

```bash
stat -c '%A %a %U %G %n' ~/.ssh/*
```

Do not commit private keys into Git.

Filesystem protection and Git protection are separate controls.

A file can be:

```text
chmod 600
```

and still accidentally be committed to a repository.

Both controls are required.

---

# 44. `/var/log`

Logs can contain:

* usernames
* source addresses
* authentication events
* service information
* operational data

Protect log directories and files against unauthorized modification.

Inspect:

```bash
sudo ls -ld /var/log
sudo find /var/log -maxdepth 1 -type f -printf '%M %u:%g %p\n'
```

Do not broadly change permissions on `/var/log`.

The logging system and package defaults should be preserved.

---

# 45. Log Integrity

An attacker who can modify logs can hide activity.

Therefore:

```text
log readability
```

and:

```text
log writability
```

must be treated differently.

Most users may need to read selected logs through controlled mechanisms, but should not have direct write access.

---

# 46. `/var/lib`

`/var/lib` contains application state.

Examples may include:

```text
/var/lib/bind
```

and other service-specific data.

Do not assume every directory under `/var/lib` should have the same permissions.

Each application should have its own ownership model.

---

# 47. `/var/cache`

Cache data is normally less sensitive than service configuration, but it still should not be made universally writable.

Inspect:

```bash
sudo find /var/cache -maxdepth 2 -type d -printf '%M %u:%g %p\n'
```

Preserve package-manager and application defaults unless there is a documented security reason to change them.

---

# 48. `/var/tmp`

`/var/tmp` is intended for temporary data that may persist longer than `/tmp`.

Inspect:

```bash
ls -ld /var/tmp
```

The sticky bit is commonly expected.

A typical permission pattern is:

```text
drwxrwxrwt
```

Do not assume every distribution uses exactly the same implementation.

---

# 49. `/tmp`

Inspect:

```bash
ls -ld /tmp
findmnt /tmp
```

If `/tmp` is a separate mount or `tmpfs`, inspect its options.

```bash
findmnt -no TARGET,FSTYPE,OPTIONS /tmp
```

Potential mount options may include:

```text
nodev
nosuid
noexec
```

but these should only be enabled after compatibility testing.

---

# 50. Why `noexec` Requires Testing

`noexec` prevents normal execution of binaries from the mounted filesystem.

This can reduce the usefulness of an attacker-controlled executable placed there.

However, applications may legitimately execute programs from a temporary path.

Therefore:

> `noexec` is a hardening candidate, not a universal default.

Before enabling it:

1. identify applications using the path
2. test installation workflows
3. test automation
4. test service startup
5. test recovery tools
6. document the decision

---

# 51. `nodev`

`nodev` prevents device nodes on the filesystem from being interpreted as devices.

It is often appropriate for filesystems that should contain ordinary data only.

Typical candidates may include separate:

```text
/home
/tmp
/var/tmp
```

depending on system design.

Do not blindly apply `nodev` to filesystems that legitimately require device nodes.

---

# 52. `nosuid`

`nosuid` prevents SUID/SGID privilege behavior on the mounted filesystem.

It can reduce privilege-escalation opportunities on data-only filesystems.

Again, application compatibility must be tested.

Do not apply it blindly to:

```text
/
```

or other filesystems containing system executables that legitimately require SUID/SGID behavior.

---

# 53. Read-Only Mounts

A filesystem that does not need to be modified by normal runtime activity can potentially be mounted:

```text
ro
```

Read-only storage can reduce the impact of unauthorized writes.

However, many Linux paths require runtime writes.

Do not convert a filesystem to read-only without identifying:

* services
* logs
* runtime state
* package updates
* temporary files
* database activity

---

# 54. Secure Mount Options Are Context Dependent

The following table summarizes common options.

| Option        | Security purpose                           | Compatibility concern                            |
| ------------- | ------------------------------------------ | ------------------------------------------------ |
| `nodev`       | Ignore device nodes                        | Some workloads require devices                   |
| `nosuid`      | Disable SUID/SGID behavior                 | Some privileged tools may require it             |
| `noexec`      | Prevent normal executable execution        | Applications/installers may execute from path    |
| `ro`          | Prevent normal writes                      | Services may require writes                      |
| `relatime`    | Reduces metadata write frequency           | Mostly performance/metadata behavior             |
| `nosymfollow` | Restrict symlink traversal where supported | Application compatibility and filesystem support |

Not every filesystem supports every option.

---

# 55. `nosymfollow`

Some Linux environments/filesystems support:

```text
nosymfollow
```

This restricts symbolic-link traversal on a mount.

Availability and behavior depend on:

* kernel version
* filesystem
* distribution
* mount implementation

Verify support before relying on it.

---

# 56. Do Not Harden the Root Filesystem Blindly

The root filesystem contains:

```text
/bin
/etc
/lib
/usr
/var
/home
/run
```

depending on distribution and filesystem layout.

Applying:

```text
noexec
nosuid
nodev
```

to `/` can break the operating system.

Hardening options should normally target separate filesystems where the security objective is appropriate.

---

# 57. Filesystem Separation

Separate filesystems can provide security and operational advantages.

Possible separation includes:

```text
/home
/var
/var/log
/tmp
/var/tmp
```

But this is a design decision.

Creating separate filesystems is not automatically required for every server.

The decision should consider:

* server role
* storage size
* backup strategy
* service requirements
* operational complexity
* recovery requirements

---

# 58. `/home` Separation

A separate `/home` filesystem can prevent user data from consuming the entire root filesystem.

It can also support mount controls such as:

```text
nodev
nosuid
```

where appropriate.

`noexec` may also be considered, but it can interfere with legitimate user applications.

Test before deployment.

---

# 59. `/var` Separation

A separate `/var` filesystem can contain growth from:

* logs
* package data
* service state
* caches

This can protect `/` from becoming full.

However, the exact storage requirements depend heavily on the server role.

---

# 60. `/var/log` Separation

Separating `/var/log` can reduce the risk that log growth fills the root filesystem.

It can also support more restrictive mount options.

However, logging must continue working correctly during:

* boot
* recovery
* rotation
* package updates
* service restart

---

# 61. `/tmp` as `tmpfs`

Some systems configure `/tmp` as `tmpfs`.

This means temporary data resides in memory-backed temporary storage rather than persistent disk storage.

Advantages may include:

* automatic cleanup at reboot
* reduced persistent storage
* potential reduction in some forensic persistence

Considerations include:

* RAM consumption
* application compatibility
* systemd configuration
* crash/recovery behavior
* size limits

Do not assume `tmpfs` is automatically more secure in every environment.

---

# 62. `/run` and `tmpfs`

`/run` is normally runtime storage.

It commonly contains:

```text
PID files
sockets
runtime directories
temporary service state
```

It is normally not persistent across reboot.

Examples in this lab include Kea runtime state.

Do not add `/run` to `/etc/fstab` as a normal persistent filesystem without a specific design requirement.

---

# 63. Inspecting Mounts

Useful commands:

```bash
findmnt
```

```bash
mount
```

```bash
cat /proc/mounts
```

For a specific path:

```bash
findmnt /tmp
```

or:

```bash
findmnt -no TARGET,FSTYPE,OPTIONS /tmp
```

`findmnt` is generally easier to interpret than parsing raw `/proc/mounts`.

---

# 64. Filesystem Types

Common Linux filesystems include:

```text
ext4
xfs
btrfs
```

RHEL-family systems commonly use XFS in many deployments.

Debian-family systems commonly use ext4 in many installations.

The filesystem choice affects:

* feature support
* quotas
* snapshots
* recovery tooling
* mount options
* administration procedures

Do not treat filesystem type as merely a formatting choice.

---

# 65. Filesystem Capacity

A secure filesystem that becomes full can become an availability incident.

Check:

```bash
df -h
```

Also check:

```bash
df -i
```

The second command checks inode usage.

A filesystem can have free disk space while still running out of inodes.

---

# 66. Why Inode Exhaustion Matters

If inodes are exhausted, the system may be unable to create new files even when:

```text
df -h
```

shows free capacity.

This can affect:

* logs
* temporary files
* package installation
* BIND
* Kea
* Ansible
* SSH sessions
* systemd services

Therefore both:

```bash
df -h
df -i
```

should be part of troubleshooting.

---

# 67. Directory Disk Usage

Use:

```bash
du -xhd1 /
```

where supported.

For a specific service directory:

```bash
sudo du -xhd1 /var/lib
```

The `-x` option keeps the analysis on the same filesystem.

This prevents unrelated mounted filesystems from being included.

---

# 68. Finding Large Files

A targeted audit can use:

```bash
sudo find /var -xdev -type f -size +500M -ls
```

Adjust the threshold for the environment.

Do not delete files simply because they are large.

Determine:

* ownership
* application
* retention requirements
* backup requirements
* whether the file is active

---

# 69. Symlink Security

Symbolic links can introduce security problems when privileged processes follow links into attacker-controlled locations.

Inspect:

```bash
find /path -type l -ls
```

For an individual path:

```bash
readlink -f /path
```

Use:

```bash
namei -l /path
```

to inspect every component.

---

# 70. Hard Links

Hard links can also have security implications.

Linux kernels provide controls such as:

```text
fs.protected_hardlinks
```

and:

```text
fs.protected_symlinks
```

Inspect:

```bash
sysctl fs.protected_hardlinks
sysctl fs.protected_symlinks
```

These protections can reduce certain link-based attacks.

Do not modify kernel security settings without understanding the current distribution defaults and application requirements.

---

# 71. Symlink and Temporary-File Principle

Privileged programs should avoid predictable temporary filenames.

Applications should use secure temporary-file mechanisms.

Filesystem hardening cannot fully compensate for insecure application behavior.

This is why filesystem security belongs inside the broader application and OS security model.

---

# 72. `/etc/fstab`

`/etc/fstab` defines persistent filesystem mounts.

It is a security-sensitive configuration file.

Inspect:

```bash
sudo cat /etc/fstab
```

Before modifying it:

```bash
sudo cp -a /etc/fstab /etc/fstab.bak.$(date +%Y%m%d-%H%M%S)
```

The backup provides a simple recovery reference.

---

# 73. UUID-Based Mounts

Persistent mounts should generally use stable identifiers such as:

```text
UUID=
```

or another deliberate persistent identifier rather than assuming a device name such as:

```text
/dev/sdb1
```

will always remain unchanged.

Inspect filesystem identifiers:

```bash
lsblk -f
```

---

# 74. `findmnt` and `/etc/fstab`

To inspect the actual mounted state:

```bash
findmnt
```

To compare filesystem configuration with active mounts:

```bash
findmnt --verify
```

Where supported, this helps identify configuration problems before reboot.

---

# 75. `mount -a`

After changing `/etc/fstab`, a common validation step is:

```bash
sudo mount -a
```

This attempts to mount entries configured for normal automatic mounting.

It is preferable to validate mount configuration without rebooting when the same validation can be performed safely.

However:

> `mount -a` is not a harmless text-only validation command.

It can actually mount filesystems.

Therefore:

1. review the change
2. back up `/etc/fstab`
3. confirm the target devices/UUIDs
4. understand the mount options
5. run the command intentionally
6. inspect the result with `findmnt`

---

# 76. Safer `fstab` Validation Workflow

A production-style workflow is:

```bash
sudo cp -a /etc/fstab /etc/fstab.bak.$(date +%Y%m%d-%H%M%S)
```

Then:

```bash
sudo findmnt --verify
```

Then, after reviewing the change:

```bash
sudo mount -a
```

Then:

```bash
findmnt
```

and:

```bash
df -h
```

Finally verify the affected service.

---

# 77. Mount Option Verification

For a target filesystem:

```bash
findmnt -no TARGET,FSTYPE,OPTIONS /path
```

Example:

```bash
findmnt -no TARGET,FSTYPE,OPTIONS /tmp
```

This verifies the actual runtime mount options rather than relying only on `/etc/fstab`.

---

# 78. Systemd Mount Units

Modern Linux systems may use systemd mount units.

Inspect:

```bash
systemctl list-units --type=mount
```

and:

```bash
systemctl list-unit-files --type=mount
```

A mount managed by systemd may not be represented only by a manually written `fstab` entry.

Understand the source of truth before changing configuration.

---

# 79. Bind Mounts

Bind mounts expose an existing directory at another path.

Example concept:

```text
/path/source
        |
        +---- bind mounted at /path/target
```

Inspect:

```bash
findmnt
```

Bind mounts can be useful for service isolation but add complexity.

Security controls must consider both the original filesystem and the bind-mounted view.

---

# 80. Read-Only Bind Mounts

Modern Linux mount mechanisms can support read-only bind-mounted views.

This can provide an additional isolation layer for specific application paths.

However, exact behavior depends on kernel and mount implementation.

Always verify the actual result with:

```bash
findmnt
```

---

# 81. Mount Security and SELinux

Mount options do not replace SELinux.

For example:

```text
filesystem permissions
        +
mount options
        +
SELinux
```

provide different controls.

A file can have correct UNIX permissions and still be denied by SELinux.

Conversely, SELinux does not make unsafe UNIX permissions irrelevant.

Both layers must be understood.

---

# 82. Mount Security and AppArmor

AppArmor also operates as a separate mandatory access-control layer.

A process may have:

```text
UNIX permissions = allowed
AppArmor profile = denied
```

The application can therefore fail even when ordinary filesystem permissions look correct.

Troubleshooting must inspect both layers.

---

# 83. Filesystem Permissions and SELinux Contexts

On SELinux systems, inspect file contexts with:

```bash
ls -Z /path
```

For a directory:

```bash
ls -Zd /path
```

A permission change may not be enough if the SELinux context is incorrect.

Use distribution-supported tools to restore expected contexts rather than manually inventing labels.

---

# 84. Filesystem Permissions and AppArmor

AppArmor is generally path/profile oriented.

When a file access fails:

1. check normal permissions
2. check ownership
3. inspect ACLs
4. inspect the AppArmor profile
5. inspect denial logs
6. determine whether the access is expected

Do not disable AppArmor merely because a profile denied an access.

---

# 85. Backup Requirements

Filesystem security metadata may include:

* ownership
* modes
* ACLs
* extended attributes
* SELinux contexts
* symbolic links
* hard links

A backup solution must be evaluated for which metadata it preserves.

A backup that restores file contents but loses ownership and permissions may not be a complete system recovery.

---

# 86. Backup Verification

When testing recovery, verify:

```text
owner
group
mode
ACL
extended attributes
SELinux context where applicable
```

For example:

```bash
stat /path/to/file
```

```bash
getfacl /path/to/file
```

```bash
ls -Z /path/to/file
```

where the corresponding security framework is in use.

---

# 87. Filesystem Security and Disaster Recovery

A filesystem hardening change must be reversible.

Examples:

```text
incorrect mount option
wrong ownership
wrong ACL
incorrect mode
wrong SELinux context
```

can prevent a service from starting.

Every change should therefore have:

1. known previous state
2. documented intended state
3. validation method
4. rollback method

---

# 88. Recovery from Incorrect Permissions

If a service stops working after a permission change:

1. identify the affected path
2. inspect ownership
3. inspect mode
4. inspect ACL
5. inspect MAC controls
6. compare with package defaults
7. review service logs
8. restore the documented known-good state
9. restart or reload the service
10. verify functionality

Useful commands:

```bash
namei -l /path/to/file
```

```bash
stat /path/to/file
```

```bash
getfacl /path/to/file
```

---

# 89. Recovery from Incorrect `/etc/fstab`

If a mount configuration prevents normal boot:

1. use the system console or approved recovery path
2. access the root filesystem according to the distribution's recovery procedure
3. restore the known-good `/etc/fstab`
4. correct the faulty entry
5. validate with `findmnt --verify`
6. test the mount
7. reboot only after the configuration is confirmed

Do not repeatedly reboot a system with an unverified `fstab`.

---

# 90. Recovery Principle

The safest filesystem recovery process is:

```text
preserve evidence
        ↓
identify exact failure
        ↓
restore minimum required access
        ↓
validate
        ↓
document root cause
        ↓
apply controlled permanent fix
```

Avoid broad emergency commands such as:

```bash
chmod -R 777
```

or:

```bash
chown -R root:root /
```

These are destructive troubleshooting practices.

---

# 91. Never Use `chmod -R 777` as a Fix

A permission problem should be diagnosed, not hidden.

`777` gives:

```text
read
write
execute
```

to owner, group, and everyone else.

Using it as a troubleshooting shortcut can create a larger security vulnerability.

Instead:

```bash
namei -l /path
stat /path
getfacl /path
```

and identify the actual missing permission.

---

# 92. Never Use Recursive Ownership Changes Blindly

Avoid commands such as:

```bash
chown -R root:root /
```

or:

```bash
chmod -R 755 /var
```

They can destroy the ownership model of:

* services
* devices
* runtime directories
* databases
* package files
* security metadata

Recursive changes must always be narrowly scoped and justified.

---

# 93. Secure Mount Design Example

A separate data filesystem might conceptually use:

```text
nodev,nosuid
```

if:

* it stores ordinary data
* no device nodes are required
* no SUID/SGID execution is required

A temporary filesystem might potentially use:

```text
nodev,nosuid,noexec
```

if application compatibility has been validated.

These are examples of design patterns, not commands to apply blindly to this lab.

---

# 94. Filesystem Hardening Decision Process

For every proposed mount option ask:

### Question 1

What is stored here?

### Question 2

Who needs access?

### Question 3

Does the application execute files from this location?

### Question 4

Does the application require device nodes?

### Question 5

Does the application require SUID/SGID behavior?

### Question 6

Does the application write here?

### Question 7

What happens during boot and recovery?

### Question 8

How will the change be rolled back?

---

# 95. Security Baseline for System Paths

A practical baseline is:

| Path            | Primary security concern       |
| --------------- | ------------------------------ |
| `/etc`          | Configuration integrity        |
| `/etc/ssh`      | Remote access integrity        |
| `/etc/sudoers*` | Privilege escalation           |
| `/home`         | User credentials/data          |
| `/tmp`          | Temporary-file attacks         |
| `/var/tmp`      | Persistent temporary data      |
| `/var/log`      | Log integrity                  |
| `/var/lib`      | Service state                  |
| `/run`          | Runtime state and sockets      |
| `/boot`         | Boot integrity                 |
| `/usr`          | System executable integrity    |
| `/opt`          | Locally installed applications |
| `/srv`          | Service/application data       |

---

# 96. `/boot` Security

The boot filesystem contains files used to start the operating system.

Inspect:

```bash
ls -ld /boot
sudo find /boot -maxdepth 2 -printf '%M %u:%g %p\n'
```

Do not modify `/boot` permissions or mount behavior without understanding:

* bootloader requirements
* kernel updates
* initramfs generation
* Secure Boot configuration
* distribution-specific packaging

---

# 97. `/usr` Security

Modern Linux systems commonly place operating system executables and libraries under:

```text
/usr
```

It should not be broadly writable by normal users.

A compromised writable executable path can become a privilege-escalation vector.

Audit unexpected writable directories under system executable paths.

---

# 98. `/opt`

`/opt` may contain locally installed applications.

Inspect:

```bash
sudo find /opt -maxdepth 3 -printf '%M %u:%g %p\n'
```

Applications installed there should have a deliberate ownership model.

Do not make `/opt` universally writable simply because applications are installed there.

---

# 99. `/srv`

`/srv` may contain service data depending on system design.

Its security model should be based on the application using it.

For example:

```text
web service
file service
application service
```

may each require different ownership.

---

# 100. Mount Security and DNS

DNS services require reliable access to:

* configuration
* zone files
* runtime directories
* logs
* libraries
* sockets

A mount restriction that prevents BIND from reading or writing required data can cause:

```text
DNS startup failure
DDNS update failure
zone loading failure
journal update failure
```

Therefore verify DNS after filesystem changes.

---

# 101. DNS Verification After Filesystem Changes

For BIND:

```bash
sudo systemctl is-active named
```

or:

```bash
sudo systemctl is-active bind9
```

Then:

```bash
dig @10.20.20.10 linux-aiops.online SOA
```

and:

```bash
dig @10.20.20.11 linux-aiops.online SOA
```

The exact service unit varies by distribution.

---

# 102. DDNS Verification After Filesystem Changes

Because DDNS uses runtime state and writable DNS data, verify:

```bash
sudo systemctl is-active kea-dhcp-ddns-server.service
```

Then inspect:

```bash
sudo ls -ld /run/kea
```

and, where appropriate:

```bash
sudo ls -l /run/kea/
```

Do not assume a runtime socket should remain after a service is stopped.

---

# 103. DHCP Verification After Filesystem Changes

For the active Kea service:

```bash
sudo systemctl is-active kea-dhcp4-server.service
```

or on systems using the alternate unit:

```bash
sudo systemctl is-active kea-dhcp4.service
```

Then inspect service logs:

```bash
sudo journalctl -u kea-dhcp4-server.service --since "10 minutes ago"
```

Use the actual service name on the target system.

---

# 104. Ansible Verification After Filesystem Changes

Verify the repository remains usable:

```bash
cd ~/devops-lab
git status
```

Then:

```bash
ansible-inventory --graph
```

and, where appropriate:

```bash
ansible all -m ping
```

Filesystem permissions must not prevent the normal automation user from reading the repository or required configuration.

---

# 105. Cross-Platform Principle

Filesystem security concepts are common across:

* RHEL
* Rocky Linux
* AlmaLinux
* CentOS Stream
* Debian
* Ubuntu

However, implementation details differ.

Differences may include:

* default filesystem
* package names
* service users
* BIND paths
* Kea paths
* SELinux/AppArmor defaults
* systemd unit names
* ACL package availability
* default mount layout

Always verify the target operating system.

---

# 106. RHEL-Family Considerations

RHEL-family systems commonly use:

```bash
dnf
```

for package management.

Filesystem and security administration may commonly involve:

```text
XFS
SELinux
firewalld
systemd
```

but these are not absolute rules for every installation.

Verify:

```bash
cat /etc/os-release
```

and:

```bash
findmnt /
```

---

# 107. Debian-Family Considerations

Debian-family systems commonly use:

```bash
apt
```

for package management.

Common environments may use:

```text
ext4
AppArmor
ufw
nftables
systemd
```

but again, actual configuration must be verified.

Use:

```bash
cat /etc/os-release
```

and:

```bash
findmnt /
```

---

# 108. ACL Package Differences

The commands:

```bash
getfacl
setfacl
```

may require an ACL package.

Check availability:

```bash
command -v getfacl
command -v setfacl
```

If unavailable, identify the correct package for the target distribution before installing anything.

Do not assume the package name is identical across distributions.

---

# 109. Filesystem Tool Differences

Common tools include:

```text
ls
stat
find
findmnt
mount
df
du
namei
getfacl
setfacl
lsattr
chattr
```

Some may be provided by different packages.

Verify with:

```bash
command -v <command>
```

before building automation around them.

---

# 110. Package Ownership Verification

When investigating a suspicious or unexpected file, identify the package that owns it.

The exact command differs by package manager.

RHEL-family example:

```bash
rpm -qf /path/to/file
```

Debian-family example:

```bash
dpkg -S /path/to/file
```

This is safer than deleting an unknown file based only on its filename.

---

# 111. Filesystem Hardening and Package Updates

Package updates may legitimately change:

* ownership
* permissions
* ACLs
* file locations
* service users
* mount requirements

Do not permanently override package-managed permissions without understanding future update behavior.

After major updates, re-run security verification.

---

# 112. Ansible Filesystem Management

Ansible can manage:

* files
* directories
* ownership
* modes
* ACLs where supported
* mounts
* templates
* configuration backups

Common modules include:

```text
ansible.builtin.file
ansible.posix.mount
ansible.posix.acl
```

Module availability depends on the installed Ansible collections.

---

# 113. Ansible `file` Module

A controlled example concept is:

```yaml
- name: Ensure application directory exists
  ansible.builtin.file:
    path: /opt/example
    state: directory
    owner: root
    group: root
    mode: "0755"
```

The important principle is:

```text
explicit owner
explicit group
explicit mode
```

Do not rely on implicit defaults for security-sensitive paths.

---

# 114. Ansible Mount Management

Mount configuration can be managed with:

```text
ansible.posix.mount
```

A production-quality task should explicitly define:

* path
* source
* filesystem type
* options
* state

The exact implementation must match the target OS and storage design.

---

# 115. Ansible Mount Idempotency

Ansible automation should be idempotent.

Running the same playbook repeatedly should not:

* duplicate mount entries
* change permissions unnecessarily
* destroy existing ACLs
* remount filesystems unexpectedly
* break services

Always test mount automation in a controlled environment before production use.

---

# 116. Ansible and `/etc/fstab`

When Ansible manages `/etc/fstab`, protect against configuration errors.

A safe workflow should include:

1. render intended configuration
2. validate syntax
3. apply controlled change
4. verify mount
5. verify service
6. provide rollback

Do not treat `/etc/fstab` as an ordinary text file.

---

# 117. Ansible and File Modes

Use quoted mode strings:

```yaml
mode: "0640"
```

rather than relying on YAML numeric interpretation.

This makes the intended file mode explicit.

---

# 118. Ansible and Sensitive Files

For sensitive files, use restrictive modes.

Example:

```yaml
mode: "0600"
```

where appropriate.

However, the correct mode must be based on the service's actual access requirements.

Do not blindly apply `0600` to configuration files that a service group must read.

---

# 119. Ansible and ACLs

ACL management can be useful for narrowly scoped access.

However, ACLs should be documented because future administrators may otherwise see:

```text
chmod permissions
```

and miss:

```text
ACL permissions
```

Always verify with:

```bash
getfacl
```

after automation changes.

---

# 120. Security Verification Model

Filesystem security verification should follow:

```text
Configuration
     ↓
Filesystem state
     ↓
Permissions
     ↓
ACLs
     ↓
Mount options
     ↓
MAC controls
     ↓
Service operation
     ↓
Logs
```

A single successful command does not prove the complete control works.

---

# 121. Baseline Verification Commands

Useful baseline commands include:

```bash
df -h
```

```bash
df -i
```

```bash
findmnt
```

```bash
lsblk -f
```

```bash
ls -ld /tmp /var/tmp
```

```bash
namei -l /etc/ssh/sshd_config
```

```bash
stat /etc/fstab
```

---

# 122. Privileged File Audit

Run:

```bash
sudo find / -xdev -type f -perm -4000 -ls
```

and:

```bash
sudo find / -xdev -type f -perm -2000 -ls
```

Review results rather than automatically changing them.

Document any intentionally retained privileged executable that is relevant to the system baseline.

---

# 123. Writable Path Audit

Run:

```bash
sudo find / -xdev -type d -perm -0002 -ls
```

and:

```bash
sudo find / -xdev -type f -perm -0002 -ls
```

For each finding:

```text
identify owner
identify package/application
identify purpose
determine whether writable access is required
document exception
```

---

# 124. Temporary Directory Verification

Check:

```bash
ls -ld /tmp /var/tmp
```

Then:

```bash
findmnt /tmp
findmnt /var/tmp
```

Verify:

* ownership
* permissions
* sticky bit
* mount options
* filesystem type

---

# 125. Service Directory Verification

For DNS01:

```bash
sudo stat /var/lib/bind/db.linux-aiops.online
```

For Kea runtime state:

```bash
sudo ls -ld /run/kea
```

For Ansible:

```bash
stat ~/devops-lab
```

Do not change these values until the expected service behavior is documented.

---

# 126. Filesystem Verification After Hardening

After applying a filesystem security change, verify at least:

### Operating system

```bash
systemctl --failed
```

### Storage

```bash
df -h
df -i
```

### Mounts

```bash
findmnt
```

### Security metadata

```bash
stat <path>
getfacl <path>
```

where applicable.

### Service

```bash
systemctl is-active <service>
```

---

# 127. DNS Service Verification

After filesystem changes on DNS01/DNS02:

```bash
sudo systemctl is-active named
```

or:

```bash
sudo systemctl is-active bind9
```

Then:

```bash
dig @10.20.20.10 linux-aiops.online SOA
```

and:

```bash
dig @10.20.20.11 linux-aiops.online SOA
```

This confirms both service availability and DNS response.

---

# 128. DHCP Service Verification

After filesystem changes affecting Kea:

```bash
sudo systemctl is-active kea-dhcp4-server.service
```

or:

```bash
sudo systemctl is-active kea-dhcp4.service
```

Then review recent logs:

```bash
sudo journalctl -u <actual-kea-unit> --since "10 minutes ago"
```

The goal is to confirm that configuration and runtime paths remain accessible.

---

# 129. DDNS Verification

After filesystem changes affecting Kea DHCP-DDNS:

```bash
sudo systemctl is-active kea-dhcp-ddns-server.service
```

Then inspect:

```bash
sudo ls -ld /run/kea
```

and the control socket where applicable.

The service should be able to create and access its runtime state normally.

---

# 130. Ansible Verification

After filesystem changes on Ansible01:

```bash
cd ~/devops-lab
git status
```

Then:

```bash
ansible-inventory --graph
```

and:

```bash
ansible all -m ping
```

where appropriate.

The automation workflow should continue to function without requiring root ownership of the entire repository.

---

# 131. Change Management

Filesystem security changes should be treated as controlled infrastructure changes.

Record:

```text
date
host
path
old state
new state
reason
risk
validation
rollback
```

For example:

```text
Host:
DNS01

Path:
/var/lib/bind/db.linux-aiops.online

Change:
permission adjustment

Reason:
reduce unnecessary write access

Validation:
BIND active
SOA query successful
DDNS verified

Rollback:
restore documented previous ownership/mode
```

---

# 132. Security Exceptions

Not every system can use the strictest theoretical setting.

Document exceptions such as:

```text
/tmp requires execution for application X
/var/lib/application requires write access
SUID binary required by package Y
service directory requires group write access
```

A documented exception is preferable to silently disabling a security control.

---

# 133. Avoiding Security Theater

A hardening control is useful only if it reduces real risk without creating uncontrolled operational risk.

Examples of poor hardening include:

```text
noexec everywhere
chmod 600 on files services must read
chmod 700 on directories services must traverse
removing every SUID binary
disabling all temporary execution without testing
making every filesystem read-only
```

Good hardening is:

```text
risk-driven
tested
documented
measurable
reversible
```

---

# 134. Security vs Availability

Filesystem hardening must balance:

```text
confidentiality
integrity
availability
```

For infrastructure systems, availability is particularly important.

For example:

```text
secure DNS files
```

are not useful if:

```text
named
```

cannot read them.

Similarly:

```text
secure Kea runtime directory
```

is not useful if the DHCP service cannot create its runtime socket.

---

# 135. Interview Knowledge — Permissions

A senior Linux administrator should be able to explain:

> Linux filesystem permissions use owner, group, and other permission classes. Directory permissions have different operational meanings from file permissions, and ACLs can provide more granular access when traditional permissions are insufficient. Security decisions should consider ownership, permissions, ACLs, mount options, and mandatory access controls together.

---

# 136. Interview Knowledge — `chmod 777`

A strong answer:

> I would not use `chmod 777` as a troubleshooting method. First I would identify the exact path and determine whether the problem is ownership, mode, ACL, SELinux/AppArmor, or the service account. Then I would apply the minimum required permission and verify the application.

---

# 137. Interview Knowledge — SUID

A strong answer:

> SUID allows an executable to run with the file owner's effective privileges. I would audit SUID files, identify which package owns them, determine whether they are required, and investigate unexpected ones. I would not remove SUID bits indiscriminately because legitimate system utilities may depend on them.

---

# 138. Interview Knowledge — `nodev`, `nosuid`, `noexec`

A strong answer:

> These are mount-level hardening controls. `nodev` prevents device nodes from being used, `nosuid` disables SUID/SGID privilege behavior, and `noexec` restricts executable execution from the filesystem. I would use them selectively on appropriate filesystems after compatibility testing rather than applying them blindly to the root filesystem.

---

# 139. Interview Knowledge — `/etc/fstab`

A strong answer:

> I treat `/etc/fstab` as production-sensitive configuration. Before changing it I back it up, verify the filesystem identifiers and options, validate the configuration, and test mounts without relying on a reboot. Afterward I verify the actual mount state with `findmnt` and confirm affected services still work.

---

# 140. Interview Knowledge — Permission Troubleshooting

Question:

> A service says "permission denied." What do you check?

Answer:

```text
1. service account
2. file ownership
3. file mode
4. parent directory traversal
5. ACL
6. SELinux/AppArmor
7. mount options
8. service configuration
9. service logs
```

Useful commands include:

```bash
namei -l
stat
getfacl
findmnt
journalctl
```

---

# 141. Interview Knowledge — Full Filesystem

Question:

> DNS suddenly stops writing data. What do you check?

Answer:

```bash
df -h
df -i
```

Then identify the affected filesystem:

```bash
findmnt
```

and investigate large files:

```bash
du -xhd1
```

The important point is to check both disk blocks and inodes.

---

# 142. Interview Knowledge — BIND Permissions

Question:

> How would you change permissions on a BIND zone directory?

Answer:

> First I would identify the distribution, BIND service account, active zone configuration, and whether dynamic updates require write access. I would inspect ownership and ACLs before changing anything. I would make the minimum required change and verify BIND and DDNS afterward.

---

# 143. Interview Knowledge — Ansible Permissions

Question:

> How do you enforce filesystem permissions with Ansible?

Answer:

> I use explicit owner, group, and mode settings with the appropriate Ansible modules. For mounts I use the mount module and validate the resulting runtime state. For ACLs I use the appropriate ACL module where supported. The playbook should be idempotent and include validation for security-sensitive changes.

---

# 144. Interview Scenario — SSH Broken After Permission Change

### Situation

SSH access stops working after changing permissions on:

```text
~/.ssh
```

### Investigation

Check:

```bash
ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
namei -l ~/.ssh/authorized_keys
```

Then inspect SSH logs.

The issue could be:

* wrong owner
* overly permissive permissions
* inaccessible parent directory
* wrong key file
* SELinux context
* SSH configuration

---

# 145. Interview Scenario — DNS Stops After Mount Hardening

### Situation

BIND was working before a mount option was added.

### Investigation

Check:

```bash
findmnt
```

Then:

```bash
systemctl status named
```

and:

```bash
journalctl -u named
```

Inspect the affected paths:

```bash
namei -l /var/lib/bind/db.linux-aiops.online
```

Then check:

```bash
stat /var/lib/bind/db.linux-aiops.online
```

Determine whether:

```text
noexec
ro
nosuid
nodev
```

or another change conflicts with BIND's requirements.

---

# 146. Interview Scenario — Kea Runtime Failure

### Situation

Kea starts failing after filesystem changes.

Check:

```bash
systemctl status kea-dhcp4-server.service
```

or the actual active Kea unit.

Then:

```bash
journalctl -u <actual-kea-unit>
```

Inspect:

```bash
ls -ld /run/kea
```

and:

```bash
findmnt /run
```

The goal is to distinguish:

```text
missing runtime directory
wrong permissions
wrong service account
socket failure
configuration failure
mount problem
```

---

# 147. Interview Scenario — `fstab` Problem

### Situation

A server does not boot normally after an `fstab` change.

The correct operational response is not to repeatedly reboot.

Use the console/recovery process to:

1. access the system
2. inspect `/etc/fstab`
3. identify the faulty entry
4. restore or correct the configuration
5. validate
6. test the mount
7. continue boot

This demonstrates controlled recovery.

---

# 148. Practical Filesystem Security Workflow

For a new hardening task:

```text
1. Identify the asset
2. Identify the path
3. Identify the service/user
4. Record current state
5. Define required access
6. Choose minimum permissions
7. Consider ACL
8. Consider mount controls
9. Consider SELinux/AppArmor
10. Apply change
11. Verify filesystem state
12. Verify service
13. Verify logs
14. Document rollback
```

---

# 149. Production-Safe Validation Principle

Prefer validation that does not require unnecessary rebooting.

Examples:

```bash
findmnt --verify
```

```bash
mount -a
```

when reviewed and appropriate

```bash
systemctl is-active <service>
```

```bash
journalctl -u <service>
```

```bash
dig
```

```bash
ansible all -m ping
```

A reboot should be used when the change actually requires reboot validation.

---

# 150. Baseline Checklist

## Ownership

* [ ] Sensitive files have correct owners.
* [ ] Service data has correct service ownership.
* [ ] Ansible repository is controlled by the intended administrator.
* [ ] Private keys are protected.

## Permissions

* [ ] Sensitive configuration is not world-writable.
* [ ] `/etc/shadow` is protected.
* [ ] SSH configuration is protected.
* [ ] Sudo configuration is protected.
* [ ] Home directories are reviewed.
* [ ] Temporary directories have appropriate permissions.

## Special permissions

* [ ] SUID files audited.
* [ ] SGID files audited.
* [ ] SGID directories understood.
* [ ] World-writable directories reviewed.
* [ ] World-writable files reviewed.
* [ ] Sticky-bit directories verified.

## ACL

* [ ] ACLs are understood where present.
* [ ] Unnecessary ACL entries are removed.
* [ ] Default ACLs are documented.
* [ ] Backup strategy preserves ACLs where required.

## Mounts

* [ ] `/etc/fstab` is backed up before changes.
* [ ] UUID/device mappings are verified.
* [ ] Mount options are reviewed.
* [ ] `findmnt` confirms actual state.
* [ ] `nodev` is used only where appropriate.
* [ ] `nosuid` is used only where appropriate.
* [ ] `noexec` is compatibility-tested.
* [ ] `ro` is used only where appropriate.

## Availability

* [ ] DNS remains operational.
* [ ] DHCP remains operational.
* [ ] DDNS remains operational.
* [ ] SSH remains operational.
* [ ] Ansible remains operational.
* [ ] Logs remain writable where required.
* [ ] Backup and recovery remain functional.

---

# 151. Phase 08.7 Verification Commands

The following commands form a practical audit starting point.

```bash
cat /etc/os-release
```

```bash
findmnt
```

```bash
lsblk -f
```

```bash
df -h
```

```bash
df -i
```

```bash
ls -ld /tmp /var/tmp
```

```bash
sudo find / -xdev -type f -perm -4000 -ls
```

```bash
sudo find / -xdev -type f -perm -2000 -ls
```

```bash
sudo find / -xdev -type d -perm -0002 -ls
```

```bash
sudo find / -xdev -type f -perm -0002 -ls
```

```bash
namei -l /etc/ssh/sshd_config
```

```bash
stat /etc/fstab
```

```bash
findmnt --verify
```

Use these commands as an audit starting point rather than treating every result as a vulnerability.

---

# 152. Current Lab-Specific Verification

For DNS01:

```bash
sudo stat /var/lib/bind/db.linux-aiops.online
```

For Kea runtime:

```bash
sudo ls -ld /run/kea
```

For the Ansible repository:

```bash
stat ~/devops-lab
```

For filesystem state:

```bash
df -h
df -i
findmnt
```

For DNS service verification:

```bash
dig @10.20.20.10 linux-aiops.online SOA
```

```bash
dig @10.20.20.11 linux-aiops.online SOA
```

Do not modify permissions merely to make these commands succeed.

---

# 153. What This Document Does Not Claim

This document defines a security baseline and operational methodology.

It does **not** claim that:

* all filesystem permissions have been hardened
* all SUID files have been reviewed
* all mount options have been hardened
* `/tmp` uses `noexec`
* `/home` is a separate filesystem
* `/var/log` is a separate filesystem
* LUKS encryption is enabled
* ACLs have been deployed everywhere
* SELinux/AppArmor has been configured on every host
* Ansible has already automated every filesystem control

Implementation must be verified separately.

---

# 154. Recommended Implementation Order

When the practical hardening phase begins, use this order:

```text
1. Audit current state
2. Record baseline
3. Protect sensitive files
4. Review service ownership
5. Review special permissions
6. Review temporary directories
7. Review ACLs
8. Review filesystem capacity
9. Design mount controls
10. Test mount changes
11. Verify services
12. Automate stable controls
13. Test recovery
14. Document exceptions
```

This avoids making large uncontrolled changes.

---

# 155. Phase 08.7 Outcome

After completing this phase, the administrator should be able to:

* explain Linux ownership and permission models
* troubleshoot file and directory permission failures
* use `stat`, `namei`, `findmnt`, and `getfacl`
* audit SUID and SGID files
* identify risky world-writable paths
* understand sticky, SUID, and SGID bits
* use ACLs appropriately
* understand secure mount options
* validate `/etc/fstab` changes safely
* understand `/run` and runtime directories
* protect BIND and Kea service data
* protect Ansible repository data and private keys
* troubleshoot disk and inode exhaustion
* understand filesystem interaction with SELinux/AppArmor
* automate filesystem controls with Ansible
* recover from permission and mount mistakes
* explain filesystem hardening clearly in a senior Linux administrator interview

---

# 156. Senior Linux Administrator Principle

The key principle for filesystem hardening is:

> **Do not secure Linux by applying the most restrictive permission everywhere. Secure it by giving each user, service, process, and filesystem only the access it actually requires, then verify that the security control does not break the service.**

This is the foundation of production-quality filesystem security.
