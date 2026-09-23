# Backup Inventory

## 1. Purpose

This document defines the backup inventory for the Linux-AIOps practice infrastructure.

The inventory identifies what must be protected, where backups are stored, and which data requires special handling during recovery.

The backup design follows these principles:

* Critical configuration is backed up before changes.
* Backups are stored separately from active configuration.
* Backup integrity is verified using SHA-256 checksums.
* Secrets and private key material must not be committed to Git.
* Backups must be tested for recoverability, not only for existence.
* Retired configuration is archived before removal.
* Backup procedures should avoid unnecessary service disruption.

---

## 2. Backup Storage

The primary local backup filesystem is hosted on Ansible01.

| Item              | Value                                  |
| ----------------- | -------------------------------------- |
| Host              | `ansible01`                            |
| Backup mount      | `/backup`                              |
| Device            | `/dev/backup-vg/backup-lv`             |
| Volume group      | `backup-vg`                            |
| Logical volume    | `backup-lv`                            |
| Filesystem        | XFS                                    |
| Size              | 25 GB                                  |
| Label             | `BACKUP`                               |
| UUID              | `fe12a436-177a-4673-9b73-4eb5c053f43d` |
| Mount persistence | `/etc/fstab`                           |
| Mount permissions | `700 root:root`                        |

The backup filesystem is separate from the operating-system filesystem and is mounted at `/backup`.

The mount was validated using `findmnt` and `df`.

---

## 3. Backup Directory Structure

The following directories have been created on Ansible01:

```text
/backup/
├── ansible01/
├── dns01/
├── dns02/
├── logs/
├── manifests/
└── opnsense/
```

The directory structure separates backup data by system and keeps manifests and operational logs separate from the backup payload.

---

## 4. DNS01 Backup Inventory

DNS01 is the primary infrastructure server for authoritative DNS and centralized Kea DHCP.

The backup should include:

### BIND

* `/etc/bind/named.conf`
* `/etc/bind/named.conf.local`
* `/etc/bind/named.conf.options`
* `/etc/bind/named.conf.root-hints`
* `/etc/bind/keys.conf`
* `/etc/bind/rndc.key`
* Active authoritative zone files under `/var/lib/bind/`
* Required dynamic zone state where recovery requires it

### Kea

* `/etc/kea/kea-dhcp4.conf`
* `/etc/kea/kea-dhcp-ddns.conf`
* `/etc/kea/kea-ctrl-agent.conf`
* `/etc/kea/kea-api-password`

Kea lease/state data requires application-aware handling and must not be treated as an ordinary static configuration file.

### Other configuration

* Required DNS/DHCP authentication material
* Required time-synchronization configuration
* Backup-related system configuration when required for recovery

Private keys and secrets must remain restricted.

---

## 5. DNS02 Backup Inventory

DNS02 provides secondary DNS service and the standby Kea DHCP role.

The backup should include:

### BIND

* `/etc/named.conf`
* `/etc/keys.conf`
* `/etc/rndc.key`
* Required secondary-zone configuration
* Secondary zone data under `/var/named/slaves/`
* Required dynamic zone state where recovery requires it

### Kea

* `/etc/kea/kea-dhcp4.conf`
* `/etc/kea/kea-ctrl-agent.conf`
* `/etc/kea/kea-api-password`

Kea lease/state data requires application-aware handling.

### Other configuration

* Required DNS/DHCP authentication material
* Required time-synchronization configuration
* Required service configuration

---

## 6. Ansible01 Backup Inventory

Ansible01 is the automation and local backup host.

The backup should protect:

* `~/devops-lab`
* Ansible inventory
* `ansible.cfg`
* Playbooks
* Roles
* Variables that do not contain exposed secrets
* Automation scripts
* System configuration required to rebuild the automation environment
* Backup scripts and systemd units created for this project

GitHub provides version-controlled recovery for committed documentation and configuration.

GitHub is not considered a complete infrastructure backup because it does not contain all runtime state, secrets, local configuration, or infrastructure-specific data.

---

## 7. OPNsense Backup Inventory

The OPNsense systems provide routing, firewalling, DHCP relay, and WireGuard connectivity.

The backup should protect the OPNsense configuration using the platform's supported configuration-export mechanism.

The inventory includes:

* OPNsense-INFRA configuration
* OPNsense-MGMT configuration
* Firewall rules
* Interface configuration
* Routing configuration
* DHCP relay configuration
* WireGuard configuration
* Required certificates and keys where applicable

OPNsense configuration backup must use the supported OPNsense recovery/export procedure rather than copying internal runtime files blindly.

---

## 8. Sensitive Key Material

Backup content may contain sensitive authentication material.

Examples include:

* BIND TSIG keys
* RNDC keys
* Kea API credentials
* DHCP/DDNS authentication keys
* WireGuard private keys
* SSH private keys
* TLS private keys
* Firewall credentials

Private keys and secrets must:

1. Be stored only in restricted backup locations.
2. Never be committed to Git.
3. Never be placed directly into documentation.
4. Have permissions appropriate to their sensitivity.
5. Be included in recovery only when required.
6. Be protected from unauthorized backup access.

Public keys are not equivalent to private keys and may be handled separately when appropriate.

Host SSH private keys should not automatically be included in routine application backups. Their recovery requirement should be evaluated separately because restoring host identity keys has security implications.

---

## 9. Runtime State

Runtime state requires special handling because some files are actively modified by services.

Examples include:

* BIND journals (`*.jnl`)
* Kea lease databases
* Service runtime databases
* Temporary runtime files

These files must not automatically be copied as ordinary static configuration.

Where runtime state is required, the backup procedure must use the application's supported synchronization, dump, export, or controlled-stop mechanism.

---

## 10. Retired Configuration

Configuration removed from active service may be retained temporarily for rollback and audit purposes.

Example:

```text
/backup/dns01/bind-retired/
```

The retired `alnafi.com` configuration was archived before removal from the active DNS configuration.

Retired configuration must be clearly separated from active backup data so it cannot be accidentally restored as current configuration.

---

## 11. Backup Metadata

Each completed backup should have associated metadata.

Recommended metadata includes:

* Backup timestamp
* Source system
* Backup type
* Backup version or identifier
* File list
* SHA-256 checksum
* Backup size
* Backup result
* Verification result

Metadata should be stored under:

```text
/backup/manifests/
```

Operational logs should be stored under:

```text
/backup/logs/
```

---

## 12. Backup and Recovery Relationship

The following distinction must remain clear:

| Mechanism       | Purpose                                            |
| --------------- | -------------------------------------------------- |
| Git             | Version-controlled configuration and documentation |
| HA              | Service availability and failover                  |
| Local backup    | Recovery from configuration/data loss              |
| Off-host backup | Protection against host/storage failure            |
| Restore testing | Proof that backups are usable                      |

HA does not replace backups.

Git does not replace infrastructure backups.

A local backup on the same host does not provide protection against loss of that host.

---

## 13. Disaster-Recovery Limitation

The current `/backup` filesystem is local to Ansible01.

Therefore it protects against selected configuration and data-loss scenarios but does not provide complete disaster recovery if Ansible01 or its physical/virtual host is lost.

A future improvement is an independent off-host backup destination.

The off-host design should provide:

* Independent storage
* Restricted access
* Integrity verification
* Retention
* Restore testing
* Protection from accidental deletion
* Separation from the primary infrastructure failure domain

---

## 14. Inventory Review

The backup inventory must be reviewed whenever:

* A new infrastructure service is deployed.
* A server role changes.
* A new authentication mechanism is introduced.
* DNS or DHCP architecture changes.
* OPNsense configuration changes significantly.
* New automation dependencies are added.
* A recovery test identifies missing data.

The backup inventory is considered part of the infrastructure documentation and must remain aligned with the actual lab architecture.
