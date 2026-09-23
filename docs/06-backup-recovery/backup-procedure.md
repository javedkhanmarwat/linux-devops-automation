# Backup Procedure

## 1. Purpose

This document defines the operational backup procedure for the Linux-AIOps practice infrastructure.

The procedure covers:

* Backup scope
* Backup storage
* Backup execution
* Integrity verification
* Sensitive data handling
* Retention
* Restore preparation
* Operational safeguards

The objective is to create backups that are usable for recovery rather than simply creating backup files.

---

## 2. Backup Principles

The backup process follows these principles:

1. Configuration is backed up before significant changes.
2. Backup data is stored separately from active configuration.
3. Backup integrity is verified using SHA-256 checksums.
4. Services should remain available during routine backups where the application supports safe online backup.
5. Application-specific runtime data must use an appropriate synchronization or export method.
6. Secrets and private keys require restricted handling.
7. Backup success must be verified.
8. Restore testing is required to establish recoverability.
9. Local backup storage is not considered disaster recovery.
10. Backup procedures must be documented and repeatable.

---

## 3. Backup Sources

| System         | Primary backup content                                                                                        |
| -------------- | ------------------------------------------------------------------------------------------------------------- |
| DNS01          | BIND configuration, authoritative zone data, Kea configuration, required Kea state                            |
| DNS02          | BIND configuration, slave zone data, Kea configuration, required Kea state                                    |
| Ansible01      | Ansible configuration, inventory, playbooks, roles, scripts, Git repository and required system configuration |
| OPNsense       | Firewall/routing configuration and WireGuard configuration/export                                             |
| Infrastructure | Backup manifests, checksums, operational logs                                                                 |

Backup scope must be reviewed whenever the infrastructure architecture changes.

---

## 4. Backup Location

Local backup storage is provided by Ansible01:

```text
/backup/
├── ansible01/
├── dns01/
├── dns02/
├── logs/
├── manifests/
└── opnsense/
```

The `/backup` filesystem is a dedicated XFS logical volume.

Backup storage must be mounted before any backup operation begins.

Verify:

```bash
findmnt /backup
df -hT /backup
```

If `/backup` is not mounted, do not write backup data to the underlying directory.

---

## 5. Backup Workflow

The standard workflow is:

```text
Check storage
     ↓
Collect source data
     ↓
Create backup
     ↓
Verify backup exists
     ↓
Generate SHA-256 checksum
     ↓
Record backup metadata
     ↓
Review logs
     ↓
Perform recovery verification
```

A backup is not considered successful merely because the backup command returned exit code zero.

---

## 6. DNS01 Backup

DNS01 contains authoritative DNS and the primary Kea DHCP/DHCP-DDNS services.

The backup should include the required configuration files and authoritative zone data.

Important paths include:

```text
/etc/bind/
/var/lib/bind/
/etc/kea/
```

Before backing up active BIND dynamic data, determine whether the relevant zone contains an active journal.

Dynamic BIND zone data must be handled using a BIND-supported synchronization or controlled procedure rather than blindly copying a live journal.

After collection, validate the configuration where practical:

```bash
sudo named-checkconf
```

For an authoritative zone:

```bash
sudo named-checkzone <zone> <zone-file>
```

The backup should preserve file ownership and permissions where recovery requires them.

---

## 7. DNS02 Backup

DNS02 contains the secondary BIND configuration and standby Kea DHCP configuration.

Important paths include:

```text
/etc/named.conf
/etc/keys.conf
/etc/rndc.key
/etc/kea/
/var/named/slaves/
```

Secondary zone files must be treated as service data.

The preferred recovery source for a secondary DNS server is the documented DNS architecture and the authoritative DNS01 data.

A DNS02 restore must therefore verify:

1. BIND configuration.
2. TSIG/authentication configuration.
3. Secondary zone definitions.
4. Ability to transfer required zones from DNS01.
5. DNS service availability.

---

## 8. Kea Backup

Kea configuration is backed up separately from dynamic lease state.

Important configuration includes:

```text
/etc/kea/kea-dhcp4.conf
/etc/kea/kea-dhcp-ddns.conf
/etc/kea/kea-ctrl-agent.conf
/etc/kea/kea-api-password
```

Kea lease data may change continuously and must not automatically be copied as if it were static configuration.

Where lease-state recovery is required, use the supported Kea mechanism appropriate to the installed version and deployment.

The HA relationship between DNS01 and DNS02 provides service continuity but is not a substitute for configuration backup.

After restoring Kea configuration:

```text
Validate configuration
       ↓
Start/reload service
       ↓
Verify HA state
       ↓
Verify DHCP scope configuration
       ↓
Perform controlled DHCP test
       ↓
Verify DNS/DDNS where applicable
```

---

## 9. Ansible01 Backup

The Ansible01 Git repository is already version controlled.

The backup should protect both the repository and local automation dependencies that are not represented in Git.

Important content includes:

```text
~/devops-lab/
```

The backup should include:

* Playbooks
* Roles
* Inventory
* `ansible.cfg`
* Scripts
* Documentation
* Backup automation
* Required non-secret configuration

Secrets should be referenced through protected secret-management mechanisms rather than stored directly in Git.

Before recovery testing, verify:

```bash
ansible-inventory --graph
ansible all --list-hosts
```

Then perform a controlled connectivity test.

---

## 10. OPNsense Backup

OPNsense configuration must be backed up using the supported configuration export/recovery mechanism.

The backup should cover:

* Interfaces
* Firewall rules
* Routes
* DHCP relay configuration
* WireGuard configuration
* Required certificates
* Required authentication material

The exact export mechanism must be verified against the installed OPNsense implementation before automation is introduced.

Do not assume that copying internal OPNsense runtime files is equivalent to a supported configuration backup.

---

## 11. Secrets and Private Keys

Backup files may contain sensitive credentials.

Examples include:

* BIND TSIG keys
* RNDC keys
* Kea API credentials
* DHCP/DDNS keys
* WireGuard private keys
* TLS private keys
* SSH private keys
* Firewall credentials

Sensitive files must:

* Remain outside Git.
* Use restrictive permissions.
* Be readable only by the required recovery administrator/process.
* Never be printed in documentation.
* Never be included in terminal output unnecessarily.

Private keys must be backed up only when there is a defined recovery requirement.

Host SSH private keys require special consideration because restoring them can restore the host's cryptographic identity.

---

## 12. Backup Integrity

Every completed backup should have a SHA-256 checksum.

Example:

```bash
sudo sha256sum /backup/dns01/<actual-backup-file> \
  | sudo tee /backup/manifests/dns01-<timestamp>.sha256
```

Verification:

```bash
sudo sha256sum -c /backup/manifests/dns01-<timestamp>.sha256
```

Expected result:

```text
<actual-backup-file>: OK
```

A matching checksum proves that the backup file has not changed relative to the recorded checksum.

It does not prove that the backup contains every required recovery component.

---

## 13. Backup Retention

The initial lab retention policy should be defined as an operational target rather than assumed to be already implemented.

A reasonable starting target is:

| Backup class      | Target retention                |
| ----------------- | ------------------------------- |
| Daily             | 7 copies                        |
| Weekly            | 4 copies                        |
| Monthly           | 3 copies                        |
| Pre-change backup | Retain until change is verified |

Retention must be adjusted after measuring actual backup size and available `/backup` capacity.

Old backups must be removed deliberately and only after verifying that required recovery points remain available.

---

## 14. Backup Scheduling

Automated backup scheduling should use a controlled mechanism such as a systemd timer.

The implementation must provide:

* Defined execution schedule
* Explicit service dependencies
* Logging
* Failure detection
* Retention handling
* Checksum generation
* Safe permissions
* Manual execution capability

A scheduled job must never silently overwrite the only known-good recovery point.

The schedule must be verified after implementation rather than documented as operational before it exists.

---

## 15. Failure Handling

If a backup fails:

1. Preserve the previous known-good backup.
2. Review the backup log.
3. Check `/backup` availability.
4. Check source-system connectivity.
5. Check permissions.
6. Correct the failure.
7. Run the backup again.
8. Verify the resulting backup.
9. Record the corrective action.

Do not delete existing recovery points merely because a new backup failed.

---

## 16. Restore Preparation

Before restoring a system:

1. Identify the required recovery point.
2. Verify its checksum.
3. Confirm the backup contains the required configuration/data.
4. Establish a rollback point where possible.
5. Confirm service dependencies.
6. Identify the expected post-restore verification.
7. Record the recovery operation.

The restore procedure must not depend on an unverified backup.

---

## 17. Restore Validation

After restoration:

```text
Restore
  ↓
Check ownership/permissions
  ↓
Validate configuration
  ↓
Start/reload service
  ↓
Check service status
  ↓
Check logs
  ↓
Perform functional test
  ↓
Record result
```

Examples:

### BIND

```bash
sudo named-checkconf
dig @10.20.20.10 linux-aiops.online SOA +short
```

### Kea

Verify service state, HA state, DHCP scopes, lease allocation, and DDNS behavior where applicable.

### Ansible

```bash
ansible-inventory --graph
ansible all --list-hosts
ansible all -m ping
```

### OPNsense

Verify interfaces, routing, firewall policy, WireGuard connectivity, DHCP relay, and required management access.

---

## 18. Local Backup Limitation

The current backup destination is local to Ansible01.

Therefore:

```text
Local backup
    ≠
Complete disaster recovery
```

Loss of the Ansible01 VM, its virtual disk, or the underlying host could also result in loss of the local backup repository.

An independent off-host backup destination is therefore a future disaster-recovery requirement.

---

## 19. Operational Safety

Backup operations should be non-disruptive wherever possible.

Avoid unnecessary:

* Reboots
* Service restarts
* Configuration changes
* Network changes
* Filesystem remounts

If an application requires a controlled synchronization, reload, freeze, export, or stop operation to create a consistent backup, that requirement must be documented and verified before production use.

---

## 20. Backup Readiness Standard

A backup is considered recovery-ready only when:

* The backup exists.
* The backup is readable.
* Integrity has been verified.
* Required configuration/data is present.
* Sensitive material is appropriately protected.
* The restoration process is documented.
* A restoration test has been successfully performed.

The operational lifecycle is:

```text
Backup → Verify → Restore → Validate → Functional Test → Record
```
