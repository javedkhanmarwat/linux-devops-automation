# Backup, Restore & Disaster Recovery

## Purpose

This section documents the backup, restoration, and disaster-recovery strategy for the Linux-AIOps practice infrastructure.

The objective is to demonstrate operational recovery skills expected from a Linux System Administrator and Junior DevOps Engineer.

The recovery design covers:

* DNS / BIND
* DHCP / Kea
* Kea HA configuration
* DNS dynamic-update state where applicable
* OPNsense configuration
* Ansible automation repository
* Linux system configuration
* Recovery validation
* Disaster-recovery procedures

The procedures are based on the actual Linux-AIOps lab architecture and should distinguish between:

1. Configuration backup
2. Application/service state
3. Persistent operational data
4. Complete system recovery

---

## Infrastructure Covered

| Component      | Role                                       | Network    | Address       |
| -------------- | ------------------------------------------ | ---------- | ------------- |
| DNS01          | Primary DNS / Kea DHCP                     | INFRA      | `10.20.20.10` |
| DNS02          | Secondary DNS / Kea HA standby             | INFRA      | `10.20.20.11` |
| OPNsense-INFRA | Infrastructure routing/firewall/DHCP relay | INFRA      | `10.20.20.1`  |
| Ansible01      | Automation host                            | Automation | `10.20.50.10` |
| OPNsense-INFRA | Automation gateway/relay                   | Automation | `10.20.50.1`  |
| OPNsense-INFRA | DMZ gateway/relay                          | DMZ        | `10.20.60.1`  |
| Jumpbox01      | Management access                          | Management | `10.20.10.10` |

---

## Recovery Objectives

The recovery design prioritizes restoration of core infrastructure services in the following order:

1. Network connectivity
2. OPNsense routing/firewall
3. DNS
4. DHCP
5. DHCP/DNS integration
6. Ansible automation
7. External access services
8. Supporting services

The exact recovery order may change during an incident depending on the failed component.

---

## Backup Principles

Backups must be:

* Consistent
* Recoverable
* Versioned where practical
* Stored separately from the original configuration
* Easy to verify
* Documented
* Tested through restoration

A backup that has never been restored should not be treated as a verified recovery mechanism.

---

## Configuration vs Operational Data

The recovery plan separates configuration from operational data.

### Configuration

Examples include:

* BIND configuration
* BIND zone configuration
* Kea DHCP configuration
* Kea HA configuration
* Kea DDNS configuration
* OPNsense configuration
* SSH configuration
* systemd service configuration
* Ansible configuration and playbooks

### Operational Data

Examples include:

* BIND zone databases
* BIND journals
* Kea lease database
* Service state
* Logs required for incident investigation

Operational data must be evaluated individually before restoration because restoring stale runtime state can sometimes be worse than rebuilding it.

---

## Recovery Model

The Linux-AIOps lab uses multiple recovery levels.

### Level 1 — Service Recovery

Used when the operating system and configuration remain available but a service has failed.

Example:

```text
systemd service failure
        |
        v
service status
        |
        v
configuration validation
        |
        v
service restart
        |
        v
functional verification
```

### Level 2 — Configuration Recovery

Used when configuration has been damaged or accidentally changed.

Example:

```text
known-good backup
        |
        v
restore configuration
        |
        v
validate configuration
        |
        v
restart service
        |
        v
functional verification
```

### Level 3 — Host Recovery

Used when an individual server must be rebuilt.

Example:

```text
rebuild operating system
        |
        v
restore required packages
        |
        v
restore configuration/data
        |
        v
start services
        |
        v
verify service dependencies
```

### Level 4 — Infrastructure Disaster Recovery

Used when multiple infrastructure components are unavailable.

Recovery follows dependency order:

```text
Network
   |
   v
OPNsense
   |
   v
DNS
   |
   v
DHCP
   |
   v
Automation
   |
   v
External services
```

---

## Recovery Verification

Every restoration procedure must include verification.

Verification should answer:

* Is the service running?
* Is the configuration valid?
* Is the service listening on the expected address/port?
* Can dependent systems communicate with it?
* Does the application perform its intended function?
* Is HA state healthy where applicable?
* Are there outstanding synchronization or update errors?

For DNS and DHCP, functional verification is more important than simply checking that the systemd service is `active`.

---

## Backup Testing Standard

The project will use the following lifecycle:

```text
Backup
  |
  v
Integrity check
  |
  v
Restore
  |
  v
Configuration validation
  |
  v
Service validation
  |
  v
Functional test
  |
  v
Document result
```

The documentation should clearly distinguish between:

* Backup created
* Backup verified
* Backup successfully restored

These are different levels of confidence.

---

## Related Documentation

The backup and recovery procedures complement:

* `docs/01-architecture/`
* `docs/02-networking/`
* `docs/03-dns/`
* `docs/04-dhcp/`

The final disaster-recovery procedures will also be referenced from:

* `docs/12-interview-runbooks/`

---

## Operational Rule

**Do not modify or delete production-like configuration during a recovery exercise until a known-good backup or rollback point has been established.**

Recovery procedures should be performed deliberately, with verification after each dependency is restored.
