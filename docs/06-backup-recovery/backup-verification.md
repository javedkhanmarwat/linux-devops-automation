# Backup Verification

## 1. Purpose

This procedure verifies that backups exist, are readable, maintain expected integrity, and can be used for recovery.

A successful backup job alone does not prove recoverability.

---

## 2. Verification Levels

Backup verification is performed at four levels:

| Level | Verification |
|---|---|
| 1 | Storage availability |
| 2 | Backup file existence and readability |
| 3 | Integrity verification |
| 4 | Restoration testing |

All four levels are required for reliable recovery assurance.

---

## 3. Storage Verification

Verify that the backup filesystem is mounted before writing backups:

    findmnt /backup
    df -hT /backup

If `/backup` is not mounted, do not write backup data to the underlying directory.

---

## 4. Backup Existence

Verify expected backup files:

    sudo find /backup -maxdepth 2 -type f \
      -printf '%M %u:%g %s %p\n' | sort

Confirm:

- Expected systems have backup data.
- Files are readable by the intended recovery process.
- Permissions are appropriate.
- Backup timestamps are reasonable.

---

## 5. Integrity Verification

Generate a SHA-256 checksum for an actual backup file:

    sudo sha256sum /backup/dns01/<actual-backup-file> \
      | sudo tee /backup/manifests/dns01-<timestamp>.sha256

Verify the checksum later:

    sudo sha256sum -c /backup/manifests/dns01-<timestamp>.sha256

Expected result:

    <actual-backup-file>: OK

A matching checksum confirms file integrity against the recorded checksum. It does not prove that the backup contains everything required for recovery.

---

## 6. Configuration Validation

Configuration backups should be validated using the service's native validation tools.

### BIND

    sudo named-checkconf
    sudo named-checkzone <zone> <zone-file>

### Kea

Validate the applicable Kea configuration using the installed Kea configuration-checking mechanism before restoring active configuration.

### Ansible

    ansible-inventory --graph
    ansible all --list-hosts

Perform a controlled test against the intended inventory after restoration.

---

## 7. Restoration Test

Use an isolated or controlled location whenever possible.

    Select backup
        ↓
    Verify checksum
        ↓
    Restore
        ↓
    Verify ownership and permissions
        ↓
    Validate configuration
        ↓
    Controlled service test
        ↓
    Functional verification
        ↓
    Record result

Do not overwrite a working production configuration merely to prove that a backup exists.

---

## 8. DNS Recovery Verification

After restoring DNS configuration or zone data:

1. Validate BIND configuration.
2. Validate the restored zone.
3. Reload or start BIND as appropriate.
4. Query the authoritative server directly.
5. Verify SOA and NS records.
6. Verify important A and PTR records.
7. Verify DNS01 and DNS02 independently.

Example:

    dig @10.20.20.10 linux-aiops.online SOA +short
    dig @10.20.20.11 linux-aiops.online SOA +short

---

## 9. DHCP / Kea Recovery Verification

After restoring Kea configuration:

1. Validate the configuration.
2. Start or reload the applicable service.
3. Verify service status.
4. Verify configured DHCP scopes.
5. Test DHCP allocation through the appropriate client or relay path.
6. Verify gateway and DNS options.
7. Verify DDNS operation where configured.

Service status alone is not sufficient; functional DHCP testing is required.

---

## 10. Ansible Recovery Verification

After restoring Ansible:

    ansible-inventory --graph
    ansible all --list-hosts
    ansible all -m ping

Then perform a controlled playbook test.

Verify:

- Inventory resolution.
- SSH connectivity.
- Variables.
- Roles.
- Playbooks.
- Required secret references.
- Idempotent execution where applicable.

---

## 11. Backup Security Verification

Review backup permissions:

    sudo find /backup -type f \
      -printf '%M %u:%g %p\n' | sort

Pay particular attention to:

- Private keys.
- API passwords.
- Shared secrets.
- Authentication keys.
- Firewall credentials.

Sensitive material must have restricted permissions and must not be committed to Git.

---

## 12. Restoration Record

Each important restoration test should record:

| Item | Record |
|---|---|
| Backup identifier | Timestamp/name |
| System | DNS01/DNS02/Ansible01/OPNsense |
| Backup type | Configuration/data |
| Checksum verified | Yes/No |
| Restoration tested | Yes/No |
| Configuration validated | Yes/No |
| Functional test | Pass/Fail |
| Date | YYYY-MM-DD |
| Operator | Name |
| Notes | Result or corrective action |

---

## 13. Operational Standard

The recovery workflow is:

    Backup → Verify → Restore → Validate → Functional Test → Record

A backup should be considered recovery-ready only when its integrity and restoration path have been demonstrated.
