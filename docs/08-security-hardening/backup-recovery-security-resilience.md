# 08.10 — Backup, Recovery & Security Resilience

## Purpose

This document defines the security and resilience requirements for backup, recovery, and restoration activities within the Linux-AIOps lab.

The objective is to ensure that backup and recovery mechanisms protect not only against hardware or configuration failure, but also against:

* accidental deletion
* incorrect configuration changes
* unauthorized access
* credential compromise
* malware or ransomware
* backup corruption
* backup tampering
* incomplete recovery
* restoration of compromised configuration
* loss of critical infrastructure dependencies

This document complements the detailed backup and recovery architecture documented in **Phase 06 — Backup & Recovery**.

Phase 06 explains the backup and recovery design.

This document focuses on the **security properties of those backups and the resilience of the recovery process**.

---

## 1. Security and Resilience Objectives

Backup and recovery must provide three fundamental security properties:

### 1.1 Confidentiality

Backups may contain:

* configuration files
* DNS data
* DHCP configuration
* host information
* automation configuration
* authentication configuration
* SSH configuration
* secrets or references to secrets
* operational information

Therefore, backup data must be protected from unauthorized access.

### 1.2 Integrity

A backup is useful only if the recovered content is trustworthy.

The recovery process must consider:

* accidental corruption
* incomplete backup
* unauthorized modification
* malicious modification
* stale configuration
* incorrect backup selection

### 1.3 Availability

Backups must remain accessible when recovery is required.

Availability depends on:

* backup storage accessibility
* backup retention
* independent recovery paths
* documented procedures
* tested restoration
* known dependencies

Security resilience therefore requires:

> Confidential backups + trustworthy backups + recoverable backups.

---

# 2. Relationship to Phase 06

Phase 06 established the overall backup and recovery architecture.

Phase 08 adds security controls around that architecture.

The relationship is:

```text
Phase 06
Backup & Recovery Architecture
        |
        v
What is backed up?
How is recovery performed?
What is the recovery order?
        |
        v
Phase 08
Security & Resilience
        |
        v
Can unauthorized users access backups?
Can backups be trusted?
Can compromised systems contaminate recovery?
Can restoration be verified safely?
```

The two phases must remain consistent.

Security hardening must not create an undocumented recovery dependency.

Likewise, recovery procedures must not bypass security controls without a controlled reason.

---

# 3. Current Lab Recovery Context

The current infrastructure includes:

```text
                    OPNsense-INFRA
                         |
              +----------+----------+
              |          |          |
           INFRA     Automation    DMZ
              |          |
       +------+-----+    |
       |            |    |
     DNS01        DNS02  Ansible01
       |            |      |
       +------+-----+------+
              |
          Infrastructure
```

Current authoritative systems include:

| System         |                   Address | Primary role                    |
| -------------- | ------------------------: | ------------------------------- |
| DNS01          |               10.20.20.10 | Primary DNS / Kea / DDNS        |
| DNS02          |               10.20.20.11 | Secondary DNS / DHCP HA role    |
| Ansible01      |               10.20.50.10 | Automation                      |
| Jumpbox01      |               10.20.10.10 | Management access               |
| OPNsense-INFRA |                10.20.20.1 | Infrastructure gateway/firewall |
| OPNsense-MGMT  | WireGuard management path | Management connectivity         |

Kea remains the authoritative DHCP platform.

OPNsense DHCP reservations are not part of this architecture.

The operational WireGuard site-to-site path is part of the management/recovery dependency model.

---

# 4. Backup Security Model

Backups should be treated as a security-sensitive copy of the infrastructure.

The backup lifecycle is:

```text
Production System
      |
      v
Backup Selection
      |
      v
Backup Creation
      |
      v
Integrity Verification
      |
      v
Protected Storage
      |
      v
Access Control
      |
      v
Retention
      |
      v
Restore Test
      |
      v
Recovery
      |
      v
Post-Recovery Verification
```

Every stage can introduce a security risk.

A secure backup design therefore considers the complete lifecycle rather than only the backup command.

---

# 5. Backup Trust Boundaries

Backup data crosses trust boundaries.

Typical boundaries include:

```text
Linux Host
    |
    | backup transfer
    v
Backup Storage
    |
    | administrative access
    v
Backup Operator
```

Additional boundaries may exist between:

* production and backup infrastructure
* automation and backup storage
* backup storage and administrators
* online and offline backup copies
* encrypted and decrypted backup data
* staging and production recovery environments

Each boundary should have an explicit access model.

---

# 6. Backup Categories

Not all backup data has the same purpose.

## 6.1 Configuration Backup

Examples include:

* `/etc/ssh/`
* SSH daemon configuration
* firewall configuration
* BIND configuration
* Kea configuration
* system configuration
* service unit overrides
* security configuration

Configuration backups allow a host or service to be rebuilt.

---

## 6.2 Application and Service Data

Examples include:

* BIND zone data
* DHCP lease information where operationally required
* service-specific databases
* operational state required for recovery

Not every runtime file should automatically be backed up.

Runtime state should be classified first.

---

## 6.3 Automation Data

For Ansible01 this may include:

* playbooks
* roles
* inventories
* templates
* variables
* documentation
* automation configuration

Git provides version history for tracked repository content.

Git should not automatically be treated as the complete backup mechanism for the entire automation host.

---

## 6.4 System Image or Snapshot

A system image or VM snapshot can provide a different recovery capability.

It may help recover:

* operating system state
* installed packages
* filesystem structure
* configuration

However, snapshots should not automatically replace independent backups.

A snapshot can remain:

* online
* dependent on the same storage
* dependent on the same virtualization platform
* vulnerable to administrative deletion
* vulnerable to compromise

Therefore:

> Snapshot availability does not eliminate the need for independent backups.

---

# 7. Backup Data Classification

Before selecting protection mechanisms, classify the data.

Example:

| Data                    | Sensitivity | Integrity importance | Recovery importance |
| ----------------------- | ----------- | -------------------- | ------------------- |
| SSH configuration       | High        | High                 | High                |
| BIND zone data          | High        | High                 | High                |
| Kea configuration       | High        | High                 | High                |
| Ansible inventory       | High        | High                 | High                |
| Documentation           | Medium      | Medium               | Medium              |
| Temporary runtime files | Low         | Low                  | Low                 |
| Secrets                 | Very high   | Very high            | Very high           |

The exact classification should be refined according to the actual implementation.

Do not assume that every file under `/etc` requires identical backup treatment.

---

# 8. Backup Confidentiality

Backup storage must be protected with appropriate access controls.

Controls may include:

* filesystem permissions
* dedicated backup accounts
* SSH key restrictions
* encrypted transport
* encryption at rest
* restricted administrator access
* network segmentation
* storage-level access controls

The principle is:

> A user who can administer a Linux service should not automatically receive unrestricted access to every backup.

---

# 9. Encryption in Transit

When backup data crosses a network, transport security should be used.

Examples include:

* SSH/SFTP
* TLS-protected backup systems
* storage systems with authenticated encrypted transport

Avoid transferring sensitive backup data using unauthenticated clear-text protocols.

The selected mechanism must match the actual backup architecture.

---

# 10. Encryption at Rest

Sensitive backup data may require encryption while stored.

Encryption at rest helps protect backups if storage is:

* stolen
* copied
* accessed outside the expected host
* exposed through unauthorized storage access

Encryption does not replace access control.

A compromised account that legitimately has access to decrypted backup data can still expose that data.

Therefore:

```text
Encryption
+
Access Control
+
Authentication
+
Auditability
```

should be considered together.

---

# 11. Backup Access Control

Backup access should follow least privilege.

A backup process should receive only the permissions necessary to:

* read required source data
* create backup data
* transfer backup data
* verify backup data

A backup account should not automatically receive unrestricted administrative privileges.

Similarly, a recovery operator should receive the minimum access required for the recovery task.

---

# 12. Backup Service Accounts

If a dedicated backup service account is used:

* do not permit interactive login unless required
* use strong authentication
* restrict source hosts
* restrict destination paths
* restrict commands where supported
* monitor authentication
* rotate credentials or keys according to the operational design
* document ownership

Service accounts should not be shared between unrelated systems.

---

# 13. SSH Restrictions for Backup Accounts

If SSH is used for backup transfer, the account can potentially be restricted.

Possible controls include:

* key-based authentication
* restricted source addresses
* forced commands where appropriate
* restricted shells
* limited filesystem access
* disabled interactive sessions where supported

The implementation must be tested carefully before deployment.

A backup restriction that prevents legitimate recovery can become an availability problem.

---

# 14. Backup Integrity

A successful backup command does not prove that the backup is usable.

Integrity validation should include:

1. backup process completed successfully
2. expected files exist
3. expected file sizes are reasonable
4. archive can be opened
5. checksums or equivalent integrity validation succeed
6. configuration syntax can be tested where applicable
7. restoration can be performed

Example conceptual flow:

```text
Backup created
     |
     v
Checksum generated
     |
     v
Backup transferred
     |
     v
Checksum verified
     |
     v
Archive inspected
     |
     v
Restore tested
```

---

# 15. Checksums

Checksums can help detect accidental or unauthorized modification.

Common tools include:

```bash
sha256sum backup.tar
```

and:

```bash
sha256sum -c backup.sha256
```

The checksum itself must also be protected.

If an attacker can modify both:

```text
backup.tar
backup.sha256
```

then checksum verification alone does not provide meaningful authenticity.

Integrity protection should therefore consider where and how verification metadata is stored.

---

# 16. Backup Completeness

Backup integrity and backup completeness are different concepts.

A backup may be internally valid but incomplete.

For example:

```text
BIND configuration
+
zone file
-
required include file
```

could produce an incomplete recovery.

Therefore, recovery documentation should identify:

* configuration files
* data files
* include files
* certificates
* keys
* service dependencies
* ownership
* permissions
* MAC labels where applicable
* package requirements

---

# 17. BIND Backup Considerations

BIND recovery may require more than a single zone file.

Potential recovery components include:

* BIND configuration
* zone definitions
* zone data
* DNSSEC-related material where used
* permissions
* ownership
* service configuration
* required include files

For this lab, the authoritative forward zone includes:

```text
linux-aiops.online.
```

The reverse DNS zone is also part of the DNS recovery design.

A known zone file path includes:

```text
/var/lib/bind/db.linux-aiops.online
```

The exact production path must always be verified before restoration.

Do not restore a backup merely because the filename looks correct.

---

# 18. BIND Recovery Verification

After restoring BIND configuration or zone data:

1. verify file ownership
2. verify file permissions
3. validate configuration syntax
4. validate zone syntax
5. verify expected records
6. verify service state
7. query locally
8. query from an authorized client
9. verify forward resolution
10. verify reverse resolution where applicable

Example validation concepts include:

```bash
named-checkconf
```

and:

```bash
named-checkzone
```

The exact commands and paths depend on the installed BIND implementation.

---

# 19. Kea Backup Considerations

Kea recovery must distinguish configuration from runtime state.

Important configuration may include:

* DHCP configuration
* subnet definitions
* pools
* reservations
* DHCP options
* DDNS settings
* HA settings

The lab's authoritative DHCP architecture is Kea.

Do not reconstruct DHCP reservations inside OPNsense as a recovery shortcut.

The source of truth remains Kea.

---

# 20. Kea Runtime State

Kea may maintain runtime information such as lease data.

The recovery requirement for runtime state depends on the recovery scenario.

For example:

```text
Configuration recovery
```

is not necessarily identical to:

```text
Lease database recovery
```

The recovery procedure should determine whether existing lease state must be preserved.

Restoring stale lease information without understanding the current DHCP environment can create operational problems.

---

# 21. Kea HA Recovery

The HA relationship between DNS01 and DNS02 must be considered during recovery.

A recovery plan should identify:

* primary/standby role
* current HA state
* configuration consistency
* lease state
* communication channel
* service health
* synchronization status

Do not blindly restore both HA nodes simultaneously.

Recovery should preserve the intended HA relationship.

---

# 22. Kea Runtime Path Considerations

The lab has service-specific runtime path differences.

Known examples include:

```text
/run/kea
```

and, on the DNS02 implementation:

```text
/var/run/kea
```

The recovery process must not assume that runtime paths are identical across hosts.

Runtime directories may be recreated by the service.

They should not automatically be treated as ordinary persistent configuration.

---

# 23. Kea DDNS Recovery

Kea DDNS recovery must include its relationship with BIND.

The architecture includes:

```text
Kea DHCP
   |
   v
Kea DDNS
   |
   v
BIND
```

Relevant operational details include:

```text
DDNS port: 53001
```

and the control socket:

```text
/run/kea/kea-ddns-ctrl-socket
```

Recovery should verify:

* DDNS service
* BIND service
* DDNS communication
* zone availability
* required permissions
* resulting DNS records

---

# 24. Ansible Backup Considerations

Ansible01 is part of the recovery system because automation can help rebuild infrastructure.

Important content may include:

* repository
* inventory
* playbooks
* roles
* templates
* variables
* documentation
* configuration management data

Git provides version control for tracked repository content.

A separate backup should still be considered for:

* host-specific configuration
* SSH configuration
* local automation state
* credentials or secret references
* uncommitted operational data

---

# 25. Secrets in Backups

Secrets require special treatment.

Potential sensitive material includes:

* private SSH keys
* API credentials
* passwords
* tokens
* certificates
* private keys
* encrypted secret stores
* Ansible Vault data

Secrets should not be casually copied into ordinary unencrypted backup archives.

Where secrets are backed up, protection should include:

* access control
* encryption
* restricted recovery access
* documented ownership
* integrity protection
* recovery testing

---

# 26. Ansible Vault and Backup

If Ansible Vault is used, the encrypted vault file can be backed up.

The vault password or decryption mechanism must be protected separately.

This is important because:

```text
Encrypted secret backup
+
backup of decryption secret
```

stored together with identical access controls can significantly reduce the security benefit.

The recovery design should therefore separate:

* encrypted data
* authentication material
* recovery authorization

---

# 27. Git and Backup Relationship

Git and backup solve different problems.

Git provides:

* version history
* change tracking
* collaboration
* rollback of tracked content
* reviewable configuration changes

Backups provide:

* recovery from storage loss
* recovery of host-level state
* recovery of untracked data
* recovery independent of the Git repository

Therefore:

```text
Git != Complete Backup
```

Git should be part of the resilience strategy, not the entire strategy.

---

# 28. Configuration Versioning

Security-sensitive configuration should be version controlled where appropriate.

Examples include:

* Ansible files
* firewall configuration templates
* SSH configuration templates
* documentation
* BIND configuration templates
* Kea configuration templates

Do not commit plaintext secrets simply because the file is required for automation.

---

# 29. Immutable Backup Concept

An immutable backup is designed so that stored backup data cannot easily be modified or deleted during its protected retention period.

Possible technologies include:

* immutable object storage
* WORM storage
* snapshot retention controls
* backup repositories with immutability
* offline media

The lab does not claim that immutable backup storage is currently implemented.

It is a resilience design concept.

---

# 30. Offline Backup Concept

An offline backup is not continuously reachable from production systems.

This can reduce exposure to:

* ransomware
* compromised administrator credentials
* automated deletion
* malware propagation

Offline copies are especially valuable for disaster recovery.

However, offline media introduces additional operational requirements:

* secure storage
* physical protection
* inventory
* periodic validation
* controlled restoration

---

# 31. Backup Isolation

Backup storage should not unnecessarily share the same trust boundary as production systems.

A stronger design can separate:

```text
Production
    |
    | controlled backup channel
    v
Backup Infrastructure
    |
    +--> Online Recovery Copy
    |
    +--> Protected Copy
    |
    +--> Offline/Immutable Copy
```

The exact design depends on available infrastructure.

---

# 32. Ransomware Resilience

A resilient backup design should assume that a compromised administrator account or host may attempt to:

* delete backups
* encrypt backups
* modify backups
* steal backup data
* disable backup jobs
* alter retention
* compromise recovery credentials

Defenses include:

* separate credentials
* least privilege
* immutable storage
* offline copies
* monitoring
* audit logging
* independent backup verification
* tested restoration

---

# 33. Compromised Host Recovery

A compromised host should not automatically be restored by copying its entire filesystem back onto itself.

The recovery decision should first determine:

* what happened
* which files may be compromised
* whether credentials were exposed
* whether persistence exists
* whether backups predate the compromise
* whether the operating system should be rebuilt
* whether secrets must be rotated

A clean rebuild may be safer than attempting to clean an extensively compromised system.

---

# 34. Recovery Source Selection

When selecting a backup for recovery, consider:

```text
Backup timestamp
+
Known-good state
+
Integrity
+
Completeness
+
Security status
+
Application compatibility
```

The newest backup is not automatically the correct recovery point.

For example:

```text
Latest backup
     |
     v
Compromised configuration
```

may be less useful than:

```text
Older verified backup
     |
     v
Known-good configuration
```

The recovery decision must be based on evidence.

---

# 35. Backup Retention

Retention should balance:

* recovery requirements
* storage capacity
* security exposure
* compliance requirements where applicable
* operational cost

This lab does not invent an organizational retention policy.

The actual retention schedule should be documented when the implementation is finalized.

A useful design separates:

* short-term operational recovery
* longer-term recovery
* protected recovery
* disaster recovery

---

# 36. RPO

Recovery Point Objective describes the maximum acceptable amount of data loss measured in time.

Example:

```text
RPO = 24 hours
```

means the recovery design targets no more than approximately 24 hours of data loss.

RPO must be defined according to service requirements.

Different services may require different RPO values.

---

# 37. RTO

Recovery Time Objective describes the target time required to restore service.

Example:

```text
RTO = 4 hours
```

means the recovery design targets restoration within approximately four hours.

RTO depends on:

* backup availability
* automation
* documentation
* staff capability
* dependencies
* hardware/VM availability
* verification time

RTO is not achieved merely by documenting a target.

It should be validated through recovery exercises.

---

# 38. Recovery Dependencies

Infrastructure recovery has dependencies.

A simplified recovery relationship is:

```text
Network / Routing
       |
       v
DNS
       |
       v
DHCP / DDNS
       |
       v
Automation
       |
       v
Managed Systems
```

However, the exact recovery sequence may differ depending on the failure.

For example, Ansible01 may be used to automate recovery but cannot be the only recovery mechanism if Ansible01 itself is unavailable.

---

# 39. Recovery Dependency Principle

A recovery system must not depend exclusively on the component being recovered.

Example:

```text
Ansible01 failed
     |
     X
Cannot depend entirely on Ansible01
for Ansible01 recovery
```

Therefore, recovery documentation should always retain a manual fallback path.

This is an important operational resilience principle.

---

# 40. DNS Recovery Order

A DNS recovery process should consider:

1. network connectivity
2. host availability
3. filesystem availability
4. package availability
5. BIND configuration
6. zone files
7. ownership and permissions
8. MAC policy
9. service startup
10. local DNS verification
11. remote DNS verification

DNS should be validated before treating dependent automation as fully operational.

---

# 41. DHCP Recovery Order

Kea recovery should consider:

1. network path
2. interface configuration
3. Kea configuration
4. lease-state requirements
5. permissions
6. service runtime paths
7. DHCP service
8. HA relationship
9. DHCP allocation
10. DDNS operation
11. DNS record verification

A DHCP service being `active` does not alone prove that clients can obtain correct leases.

---

# 42. Ansible Recovery Order

Ansible recovery should consider:

1. network access
2. SSH access
3. repository availability
4. inventory
5. credentials
6. required collections
7. configuration variables
8. connectivity tests
9. controlled playbook execution
10. target verification

Start with read-only or check-mode validation where appropriate.

---

# 43. SSH Recovery

SSH is a critical recovery dependency.

A hardening change can accidentally lock administrators out.

Recovery planning should therefore include:

* console access where available
* hypervisor console
* OPNsense management path
* alternate administrative path
* documented rollback
* validated configuration syntax

Never make SSH hardening changes without considering how access will be recovered if the SSH daemon rejects the new configuration.

---

# 44. Controlled Restore Principle

Do not immediately overwrite production configuration with a backup.

Prefer:

```text
Backup
  |
  v
Temporary restore location
  |
  v
Inspect
  |
  v
Validate
  |
  v
Compare
  |
  v
Controlled production replacement
  |
  v
Service validation
```

This reduces the risk of restoring a bad or incompatible configuration.

---

# 45. Configuration Comparison

Before replacing configuration, compare:

* current file
* backup file
* expected architecture
* ownership
* permissions
* syntax
* service dependencies

Useful tools may include:

```bash
diff -u current.conf restored.conf
```

or:

```bash
cmp current.conf restored.conf
```

Use the appropriate comparison method for the file type.

---

# 46. Restore Permissions

Restoration must preserve more than file contents.

Verify:

* owner
* group
* mode
* ACLs
* extended attributes
* SELinux context where applicable

For example:

```bash
ls -l
```

does not display every possible security attribute.

Additional tools may be required depending on the platform and filesystem.

---

# 47. SELinux and Backup Recovery

On SELinux-enabled systems, restoring a file may result in an incorrect security context.

A configuration can therefore be:

```text
Correct contents
+
Correct UNIX permissions
+
Incorrect SELinux context
```

and still fail.

Recovery procedures must include MAC validation where applicable.

Do not disable SELinux merely to make a restored service work.

---

# 48. AppArmor and Backup Recovery

AppArmor profiles may affect restored applications.

A recovered service should be tested under its intended security profile.

If access is denied:

1. identify the application
2. identify the denied operation
3. inspect the profile
4. verify whether the access is legitimate
5. update policy if justified
6. test again

Do not immediately disable AppArmor as a recovery shortcut.

---

# 49. Firewall and Recovery

Restored services may be operational locally but inaccessible through the network.

Recovery verification should therefore include:

```text
Service
   |
   v
Local listener
   |
   v
Host firewall
   |
   v
Network firewall
   |
   v
Client
```

For example:

```text
DNS service active
```

does not automatically mean:

```text
DNS reachable from authorized clients
```

Both must be verified.

---

# 50. Backup Verification

Backup verification should operate at multiple levels.

## Level 1 — Job Verification

Did the backup process complete?

## Level 2 — File Verification

Are the expected files present?

## Level 3 — Integrity Verification

Can the backup be validated?

## Level 4 — Configuration Verification

Can recovered configuration be parsed?

## Level 5 — Service Verification

Can the recovered service start?

## Level 6 — Functional Verification

Does the service actually perform its intended function?

---

# 51. Restore Testing

A backup should not be considered reliable merely because it exists.

Restore tests provide evidence that recovery is possible.

A controlled restore test can use:

* temporary directory
* staging VM
* isolated network
* disposable test host
* controlled service instance

Avoid testing restoration directly on production unless the procedure explicitly requires it and the risk has been assessed.

---

# 52. Recovery Evidence

A recovery exercise should record:

* date
* system
* backup used
* backup timestamp
* integrity result
* restore duration
* errors
* corrective actions
* service verification
* lessons learned

This provides evidence that recovery capability is real rather than theoretical.

---

# 53. Backup Monitoring

Backup failures should be visible.

Monitoring should consider:

* job failure
* job duration
* missing backup
* unexpected backup size
* storage capacity
* checksum failure
* transfer failure
* authentication failure
* retention failure
* restore-test failure

A silent backup failure is a resilience failure.

---

# 54. Backup Logging

Backup operations should produce useful logs.

Log information may include:

* start time
* completion time
* source
* destination
* result
* error
* transferred size
* verification result

Logs should be protected from unauthorized modification where practical.

---

# 55. Time Synchronization

Accurate time is important for:

* backup timestamps
* audit records
* log correlation
* certificate validation
* incident investigation
* recovery point identification

A recovery investigation becomes more difficult when different systems have inconsistent clocks.

Time synchronization should therefore be part of the infrastructure baseline.

---

# 56. Backup Storage Permissions

Backup storage should be checked for excessive permissions.

Avoid configurations such as:

```text
world-readable backup archives
```

especially when archives contain:

* credentials
* private keys
* configuration
* network topology
* user information

Use the minimum permissions required by the backup process.

---

# 57. Backup Deletion Protection

Deletion permissions should be separated where practical.

The account that creates backups should not automatically have unrestricted ability to delete every historical backup.

This reduces the impact of:

* compromised credentials
* accidental deletion
* malicious automation
* ransomware

---

# 58. Recovery Credential Security

Recovery often requires elevated access.

Recovery credentials should be:

* protected
* limited
* auditable
* tested
* available through an emergency process where appropriate

Emergency access should not become permanent unrestricted access.

---

# 59. Recovery from Credential Compromise

If backup credentials are compromised:

1. restrict or disable the compromised credential
2. determine affected systems
3. inspect backup access logs
4. determine whether backup data was modified
5. validate backup integrity
6. rotate credentials
7. restore access using controlled credentials
8. document the incident

Do not assume backups are trustworthy merely because the backup job still reports success.

---

# 60. Recovery from Backup Tampering

If backup tampering is suspected:

```text
Stop automatic restoration
        |
        v
Preserve evidence
        |
        v
Identify known-good backup
        |
        v
Validate integrity
        |
        v
Review access logs
        |
        v
Recover in controlled environment
```

Do not overwrite potentially useful evidence during investigation.

---

# 61. Security Backup Layers

A resilient design can use multiple layers:

```text
Production
    |
    +--> Local operational backup
    |
    +--> Independent backup
    |
    +--> Protected/immutable copy
    |
    +--> Offline/disaster-recovery copy
```

The exact number of copies depends on requirements and available infrastructure.

The important principle is independence.

---

# 62. The 3-2-1 Principle

A commonly used backup strategy is the 3-2-1 model:

```text
3 copies of data
2 different storage media/types
1 copy off-site
```

Modern environments may extend this with:

* immutable copies
* offline copies
* geographically separated copies

This is a design principle rather than a claim that all these mechanisms currently exist in this lab.

---

# 63. Backup Network Segmentation

Backup traffic should be evaluated separately from ordinary application traffic.

Where infrastructure supports it, backup traffic may use:

* dedicated network
* dedicated VLAN
* restricted firewall rules
* restricted source hosts
* restricted destination hosts

Do not introduce a new network into the lab architecture solely for documentation unless the architecture is actually changed.

---

# 64. OPNsense Relationship

OPNsense provides network-layer security and routing.

Linux hosts provide their own:

* firewall
* authentication
* permissions
* service security
* logging

Backup recovery must consider both layers.

For example:

```text
Backup host
    |
    v
Linux host firewall
    |
    v
OPNsense
    |
    v
Backup destination
```

A change at either layer can affect recovery.

---

# 65. WireGuard Recovery Dependency

The operational site-to-site WireGuard path is part of the management connectivity model.

If recovery depends on remote management through WireGuard, the recovery plan should document:

* tunnel dependency
* management addresses
* firewall requirements
* alternate access path

The WireGuard tunnel should not be described as pending; it is part of the current operational architecture.

---

# 66. Backup Automation with Ansible

Ansible can automate:

* backup preparation
* configuration collection
* archive creation
* checksum generation
* transfer
* permission validation
* verification
* restore testing

Automation should be idempotent where practical.

A backup automation task should not silently destroy previous backups.

---

# 67. Restore Automation with Ansible

Restore automation should be more cautious than backup automation.

A safe pattern is:

```text
Validate input
     |
     v
Create temporary restore area
     |
     v
Extract backup
     |
     v
Validate content
     |
     v
Compare configuration
     |
     v
Require controlled production action
     |
     v
Verify service
```

Avoid automatically replacing production configuration without a deliberate control point.

---

# 68. Ansible Check Mode

Where supported, Ansible check mode can help evaluate changes before applying them.

Example:

```bash
ansible-playbook playbook.yml --check
```

However, check mode is not equivalent to a full production test.

Some modules cannot fully simulate their changes.

Always understand module behavior before relying on check mode for recovery validation.

---

# 69. Recovery Automation Safety

Recovery automation should protect against:

* wrong host
* wrong backup
* wrong environment
* wrong inventory
* wrong date
* wrong configuration version
* accidental overwrite

Useful safeguards include:

* explicit inventory
* environment-specific variables
* confirmation steps
* backup-before-restore
* validation
* controlled execution

---

# 70. Backup Before Restoration

Before replacing important production configuration, create a current backup where practical.

Conceptually:

```text
Current production
       |
       v
Emergency backup
       |
       v
Restore selected backup
       |
       v
Verify
```

This provides a rollback point if the restoration does not produce the expected result.

---

# 71. Rollback

A restoration process should define rollback.

Rollback may involve:

* restoring the pre-change configuration
* reverting Git-managed configuration
* restoring the previous backup
* reverting package state
* restoring service-specific data

The rollback method must be known before making the change.

---

# 72. Recovery Validation

After recovery, validate at four levels.

### Host

```text
Host reachable
Disk healthy
Required mounts present
Security controls active
```

### Service

```text
Service active
Configuration valid
Logs clean
```

### Network

```text
Port reachable
Firewall permits expected traffic
Routing works
```

### Application

```text
DNS resolves
DHCP allocates correctly
DDNS updates correctly
Ansible connects
```

---

# 73. DNS Recovery Validation Example

A conceptual validation sequence:

```bash
systemctl is-active named
```

Then validate configuration and zone syntax.

Then query:

```text
linux-aiops.online
```

and expected host records.

Finally validate from an authorized client.

Do not consider recovery complete based only on:

```text
systemctl status
```

---

# 74. DHCP Recovery Validation Example

After Kea recovery:

```text
Kea process
    |
    v
Configuration valid
    |
    v
Service active
    |
    v
DHCP request
    |
    v
Expected address
    |
    v
Expected gateway/DNS options
    |
    v
DDNS update
    |
    v
DNS record
```

This validates the complete service chain.

---

# 75. Ansible Recovery Validation Example

After Ansible01 recovery:

```text
SSH connectivity
      |
      v
Ansible inventory
      |
      v
ansible ping
      |
      v
Check-mode test
      |
      v
Controlled playbook
      |
      v
Target verification
```

This is stronger evidence than simply verifying that the repository exists.

---

# 76. Security Configuration Recovery

Security configuration should be treated as production-sensitive.

Examples:

* SSH
* firewall
* sudo
* PAM
* SELinux/AppArmor
* permissions
* audit configuration

Restoring these controls incorrectly can either:

* create a security weakness
* lock administrators out

Therefore security configuration requires both security validation and availability validation.

---

# 77. Avoid Security Downgrade During Recovery

Recovery pressure can lead to unsafe shortcuts.

Avoid permanently:

* disabling SELinux
* disabling AppArmor
* disabling firewall
* enabling unrestricted root SSH
* enabling password authentication unnecessarily
* granting broad sudo access
* making sensitive files world-readable

If a temporary recovery exception is absolutely required, document:

```text
Reason
Scope
Duration
Rollback
Verification
```

---

# 78. Recovery Staging

A staging recovery environment should reproduce the relevant dependencies without exposing production.

Example:

```text
Backup
   |
   v
Staging VM
   |
   +--> BIND validation
   |
   +--> Kea configuration validation
   |
   +--> SSH validation
   |
   +--> Firewall validation
```

This allows recovery procedures to be tested without unnecessarily disrupting production.

---

# 79. Backup Restore Testing Frequency

The frequency of restore testing should reflect service importance and operational requirements.

A backup that has never been restored should be treated as unverified.

Testing can be:

* scheduled
* event-driven
* after major architecture changes
* after backup-system changes
* after security changes

The exact schedule should be documented when the lab's operational policy is defined.

---

# 80. Disaster Recovery

Disaster recovery considers loss beyond a single file or service.

Examples:

* VM loss
* host loss
* storage failure
* network failure
* configuration corruption
* compromised infrastructure
* loss of management access

Disaster recovery should identify:

```text
What is lost?
What remains?
What must be rebuilt?
What is the dependency order?
What is the recovery source?
How is success verified?
```

---

# 81. Recovery from DNS01 Loss

If DNS01 is unavailable, recovery planning should consider:

* DNS02 availability
* DNS HA state
* DHCP HA state
* DDNS operation
* DNS zone availability
* management access
* backup source

Do not automatically rebuild DNS01 before understanding the current HA state.

The recovery objective is service continuity first, followed by restoration of redundancy.

---

# 82. Recovery from DNS02 Loss

DNS02 recovery should preserve the existing HA architecture.

The recovery process should validate:

* BIND configuration
* Kea configuration
* service state
* HA communication
* synchronization
* DNS service
* DHCP service

The recovered node should not be returned to HA blindly.

First verify configuration consistency.

---

# 83. Recovery from Ansible01 Loss

Ansible01 can be rebuilt from:

* operating system installation
* package installation
* repository
* inventory
* configuration backup
* SSH credentials
* required automation dependencies

The lab should retain enough documentation to rebuild Ansible01 without depending exclusively on the failed Ansible01 host.

---

# 84. Recovery from Management Path Loss

If the normal management path fails, recovery should consider:

* local console
* hypervisor console
* OPNsense management
* alternate host
* direct infrastructure access

The exact path depends on the environment.

A recovery plan should not assume that normal SSH access is always available.

---

# 85. Backup Security Checklist

Before considering a backup design secure, verify:

* [ ] Backup scope is documented.
* [ ] Sensitive data is identified.
* [ ] Backup access is restricted.
* [ ] Backup transport is protected.
* [ ] Backup storage is protected.
* [ ] Backup integrity can be verified.
* [ ] Backup retention is documented.
* [ ] Backup deletion is controlled.
* [ ] Recovery credentials are protected.
* [ ] Restore procedures are documented.
* [ ] Restore testing is performed.
* [ ] Recovery evidence is retained.
* [ ] Backup failures are monitored.
* [ ] Backup configuration is version controlled where appropriate.

---

# 86. Recovery Security Checklist

Before declaring recovery complete:

* [ ] Host is reachable.
* [ ] Correct backup was selected.
* [ ] Backup integrity was verified.
* [ ] Configuration was validated.
* [ ] File ownership is correct.
* [ ] File permissions are correct.
* [ ] ACLs were considered.
* [ ] SELinux/AppArmor was considered.
* [ ] Firewall rules were verified.
* [ ] Service starts successfully.
* [ ] Logs were checked.
* [ ] Functional testing succeeded.
* [ ] Monitoring was restored.
* [ ] Credentials were reviewed.
* [ ] Temporary recovery changes were removed.
* [ ] Documentation was updated.

---

# 87. Backup vs Snapshot vs Git

These mechanisms should not be confused.

| Mechanism    | Primary purpose                |
| ------------ | ------------------------------ |
| Git          | Configuration version control  |
| Backup       | Data/system recovery           |
| Snapshot     | Rapid point-in-time rollback   |
| Image        | System rebuild/redeployment    |
| Offline copy | Disaster/ransomware resilience |

A resilient architecture may use more than one.

---

# 88. Recovery Security Principles

The following principles should guide recovery:

### Principle 1 — Verify Before Restore

Never blindly trust the newest backup.

### Principle 2 — Restore to Controlled Location First

Validate before production replacement where practical.

### Principle 3 — Preserve Security Controls

Recovery should not permanently weaken security.

### Principle 4 — Maintain an Alternate Recovery Path

Do not depend entirely on the failed system.

### Principle 5 — Test Restoration

A backup without tested recovery provides limited evidence.

### Principle 6 — Protect Recovery Credentials

Recovery access can be more powerful than normal administration.

### Principle 7 — Document Evidence

Recovery should produce verifiable operational evidence.

---

# 89. Cross-Platform Considerations

The security principles are common across Linux distributions, but implementation differs.

## RHEL Family

Examples:

* RHEL
* Rocky Linux
* AlmaLinux
* CentOS Stream

Common considerations include:

* `dnf`
* `firewalld`
* SELinux
* systemd
* audit tooling

## Debian Family

Examples:

* Debian
* Ubuntu

Common considerations include:

* `apt`
* UFW and/or nftables
* AppArmor, depending on distribution and configuration
* systemd
* audit tooling

Do not treat one distribution's command set as universal Linux syntax.

---

# 90. Cross-Platform Backup Validation

The recovery process should verify:

```text
Package manager
Service name
Configuration path
Runtime path
Filesystem ownership
Security policy
Firewall
Logging
```

For example, a service may have different unit names on two distributions.

The recovery document should use the actual host's service discovery and verified configuration rather than assuming identical paths.

---

# 91. Package Recovery

A configuration backup does not necessarily contain the required software package.

Recovery may require:

1. operating system availability
2. package repository availability
3. package installation
4. configuration restoration
5. security policy restoration
6. service startup
7. functional verification

This is why package inventory should be considered part of disaster recovery planning.

---

# 92. Package Version Considerations

Restoring an old configuration against a newer package version can introduce compatibility problems.

Before restoring:

```text
Backup configuration version
        +
Required package version
        +
Current platform
```

should be considered together.

Do not assume configuration compatibility across major software versions.

---

# 93. Recovery and Configuration Drift

A recovery exercise can reveal configuration drift.

Example:

```text
Git configuration
      !=
Running configuration
      !=
Backup configuration
```

This should trigger investigation.

The objective is to identify which state is authoritative.

Do not silently choose one state without understanding the difference.

---

# 94. Recovery and Git History

Git history can help answer:

* when a configuration changed
* who committed it
* what changed
* whether a known-good configuration exists

Git history should be combined with:

* operational logs
* backup timestamps
* monitoring
* change records where available

No single source necessarily provides the complete recovery history.

---

# 95. Security Incident and Recovery

If a recovery follows a suspected security incident, the process should include:

```text
Contain
   |
   v
Preserve evidence
   |
   v
Identify known-good recovery point
   |
   v
Rebuild/restore
   |
   v
Rotate credentials
   |
   v
Harden
   |
   v
Verify
   |
   v
Monitor
```

The exact incident-response process may be documented separately if the lab later adds a dedicated incident-response phase.

---

# 96. Credential Rotation After Recovery

Recovery from compromise may require rotating:

* SSH keys
* passwords
* API tokens
* service credentials
* Ansible secrets
* certificates where appropriate

The decision depends on what was exposed.

Restoring a system without addressing compromised credentials may leave the original attack path available.

---

# 97. Backup Integrity Monitoring

Integrity monitoring can detect unexpected changes to backup content.

Potential controls include:

* checksums
* signed manifests
* storage immutability
* access logs
* backup-system alerts
* independent verification

The stronger the threat model, the more independent the verification should be.

---

# 98. Recovery Testing Matrix

A useful test matrix is:

| Scenario                | Backup required | Restore test | Functional test         |
| ----------------------- | --------------- | ------------ | ----------------------- |
| BIND config loss        | Yes             | Yes          | DNS query               |
| DNS zone loss           | Yes             | Yes          | Forward/reverse query   |
| Kea config loss         | Yes             | Yes          | DHCP allocation         |
| DDNS configuration loss | Yes             | Yes          | DHCP-to-DNS update      |
| Ansible repository loss | Yes/Git         | Yes          | Ansible connectivity    |
| SSH config loss         | Yes             | Yes          | SSH login               |
| Firewall config loss    | Yes             | Yes          | Authorized connectivity |
| Host loss               | Yes/image       | Yes          | Service validation      |

---

# 99. Recovery Test Evidence

A test should produce evidence such as:

```text
System: DNS01
Recovery source: verified backup
Backup timestamp: documented
Integrity: PASS
Configuration validation: PASS
Service validation: PASS
DNS functional test: PASS
Recovery duration: documented
Issues: documented
```

Evidence is more valuable than an undocumented statement that recovery was successful.

---

# 100. Production-Safe Recovery Philosophy

The lab follows a production-oriented recovery mindset:

```text
Understand
   |
   v
Verify
   |
   v
Back up current state
   |
   v
Restore in controlled manner
   |
   v
Validate
   |
   v
Monitor
   |
   v
Document
```

Avoid unnecessary:

* reboots
* service restarts
* configuration replacement
* firewall changes
* permission changes

when a non-disruptive validation can answer the question.

---

# 101. Recovery Change Control

Even in a lab, recovery actions should be documented.

Before a potentially disruptive restore, identify:

* affected system
* affected service
* reason
* expected result
* current backup
* rollback method
* validation method

This builds the same operational thinking expected in production environments.

---

# 102. Security Resilience Model

The overall model is:

```text
Prevent
  |
  v
Protect
  |
  v
Detect
  |
  v
Recover
  |
  v
Verify
  |
  v
Improve
```

Backup and recovery primarily support:

```text
Recover
Verify
Improve
```

but they also contribute to prevention and detection through integrity monitoring and historical evidence.

---

# 103. Phase 08 Integration

This document connects the previous Phase 08 controls:

```text
Security Baseline
      |
      +--> SSH
      |
      +--> Firewall
      |
      +--> Accounts/Sudo
      |
      +--> SELinux/AppArmor
      |
      +--> Filesystem
      |
      +--> Packages/Kernel
      |
      +--> Logging/Auditing
      |
      +--> Backup/Recovery
```

Security is therefore treated as a system rather than a collection of isolated commands.

---

# 104. Security Control Relationship

A simplified dependency model is:

```text
Identity
   |
   v
Privilege
   |
   v
SSH
   |
   v
Firewall
   |
   v
MAC
   |
   v
Filesystem
   |
   v
Packages/Kernel
   |
   v
Logging
   |
   v
Backup/Recovery
```

Failure in one layer can affect the others.

For example:

```text
SSH hardening
    +
Firewall hardening
    +
Sudo restriction
```

must still leave a documented recovery path.

---

# 105. Baseline vs Implementation

This document defines security and resilience requirements.

It does **not** claim that the following are already implemented:

* encrypted backups
* immutable backups
* offline backups
* centralized backup storage
* automated restore testing
* backup monitoring
* backup integrity monitoring
* dedicated backup networks
* formal RPO/RTO targets

These should be marked implemented only after actual deployment and verification.

---

# 106. Practical Implementation Readiness

Before implementing backup security controls, identify:

```text
Current backup mechanism
Current storage
Current credentials
Current network path
Current retention
Current verification
Current recovery procedure
Current restore-test capability
```

Then implement controls incrementally.

Do not introduce a complex backup platform without first understanding the actual recovery requirement.

---

# 107. Interview Knowledge — Backup Security

A senior Linux administrator should be able to explain:

* why backups are security-sensitive
* difference between backup and snapshot
* difference between backup and Git
* encryption at rest
* encryption in transit
* least privilege for backup accounts
* immutable backups
* offline backups
* backup integrity
* restore testing
* RPO
* RTO
* ransomware resilience
* recovery from compromised hosts

---

# 108. Interview Scenario — Backup Exists but Restore Fails

### Question

> The backup job reports success, but the restore fails. What do you investigate?

### Strong answer

I would not assume the backup is valid just because the backup job completed.

I would check:

1. backup logs
2. backup completeness
3. archive integrity
4. checksum validation
5. storage errors
6. file permissions
7. configuration dependencies
8. package/version compatibility
9. SELinux/AppArmor context
10. restore procedure
11. backup timestamp
12. whether the backup was actually tested previously

Then I would restore the data into a controlled environment and determine exactly which recovery step failed.

---

# 109. Interview Scenario — Ransomware Deletes Backups

### Question

> What controls reduce the impact if an attacker can delete online backups?

### Strong answer

I would separate backup credentials from normal production credentials and use independent backup storage where possible.

I would also consider:

* immutable copies
* offline copies
* restricted deletion permissions
* separate administrative credentials
* monitoring
* integrity verification
* regular restore testing

The key principle is that a compromised production administrator should not automatically be able to destroy every recovery copy.

---

# 110. Interview Scenario — Restore DNS01

### Question

> DNS01 is lost. How would you recover it?

### Strong answer

First I would determine the current state of DNS02 and the DNS HA relationship.

I would then identify a known-good backup and verify its integrity.

I would rebuild or prepare DNS01, restore the required BIND configuration and zone data, verify ownership, permissions and MAC controls, validate the configuration, start the service, and test DNS locally and remotely.

After that I would restore the intended HA relationship and verify synchronization.

I would avoid blindly restoring both DNS nodes simultaneously.

---

# 111. Interview Scenario — Restore Kea

### Question

> How would you restore Kea after configuration loss?

### Strong answer

I would first verify the current DHCP/HA state and determine whether lease information must be preserved.

Then I would restore the known-good Kea configuration, validate syntax and permissions, verify runtime directories, start the service, and test DHCP allocation.

Because this lab uses Kea as the authoritative DHCP system, I would not recreate DHCP reservations in OPNsense as a recovery workaround.

I would also verify DDNS and the resulting DNS records.

---

# 112. Interview Scenario — Backup Security

### Question

> What makes a backup secure?

### Strong answer

A secure backup needs more than successful file copying.

I would consider:

* confidentiality
* integrity
* availability
* access control
* encrypted transport
* encryption at rest
* protected retention
* independent copies
* integrity verification
* restore testing
* monitoring
* recovery credential security

The final objective is not merely having a backup file; it is being able to recover trustworthy infrastructure.

---

# 113. Interview Scenario — Why Restore Testing?

### Question

> Why is restore testing necessary if backups are successful?

### Strong answer

Because backup success only proves that the backup process completed.

It does not prove that:

* the backup is complete
* the archive is readable
* configuration dependencies exist
* permissions are correct
* the software version is compatible
* the service can start
* the application actually works

A controlled restore test provides evidence that recovery is operationally possible.

---

# 114. Operational Checklist

## Backup

* [ ] Identify critical data.
* [ ] Classify sensitivity.
* [ ] Define backup source.
* [ ] Define destination.
* [ ] Restrict access.
* [ ] Protect transport.
* [ ] Protect storage.
* [ ] Verify integrity.
* [ ] Monitor failures.
* [ ] Document retention.

## Recovery

* [ ] Identify failure.
* [ ] Select recovery point.
* [ ] Verify backup integrity.
* [ ] Preserve current state where possible.
* [ ] Restore to controlled location.
* [ ] Validate configuration.
* [ ] Validate permissions.
* [ ] Validate MAC policy.
* [ ] Validate firewall.
* [ ] Validate service.
* [ ] Validate application.
* [ ] Document result.

## Security

* [ ] Protect backup credentials.
* [ ] Separate recovery privileges.
* [ ] Consider immutable storage.
* [ ] Consider offline storage.
* [ ] Monitor backup access.
* [ ] Rotate compromised credentials.
* [ ] Avoid security downgrades.
* [ ] Test recovery.

---

# 115. Phase 08.10 Outcome

After completing this section, the administrator should understand how to design backup and recovery as a security control rather than treating backup as simple file copying.

The administrator should be able to:

* classify backup data
* protect backup confidentiality
* protect backup integrity
* protect backup availability
* apply least privilege
* understand encryption requirements
* distinguish backups from snapshots and Git
* design immutable/offline recovery layers
* protect against backup tampering
* recover compromised systems safely
* validate BIND recovery
* validate Kea recovery
* validate DDNS recovery
* validate Ansible recovery
* preserve SSH recovery paths
* account for SELinux/AppArmor
* verify firewall dependencies
* understand RPO/RTO
* perform controlled restore testing
* document recovery evidence
* explain backup resilience in a senior Linux interview

The key operational principle is:

> **A backup is not a recovery capability until it has been protected, verified, and successfully restored.**
