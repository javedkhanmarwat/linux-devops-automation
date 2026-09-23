# High Availability

## Purpose

This section documents the high-availability design and operational procedures for the Linux-AIOps infrastructure.

The current implementation uses **Kea DHCP High Availability (HA)** in `hot-standby` mode between DNS01 and DNS02.

The objective is to demonstrate practical Linux infrastructure HA skills, including:

* Primary/standby service architecture
* Health and heartbeat monitoring
* Automatic failover configuration
* HA state verification
* Synchronization monitoring
* Failure recovery
* Time synchronization requirements
* Service restoration
* Post-recovery verification
* Operational troubleshooting

This section focuses specifically on high availability. Detailed DHCP implementation is documented separately under:

```text
docs/04-dhcp/
```

Backup and recovery strategy is documented under:

```text
docs/06-backup-recovery/
```

---

## HA Architecture

The Linux-AIOps lab uses two infrastructure servers for DHCP high availability:

```text
                    INFRA Network
                  10.20.20.0/24
                         |
             +-----------+-----------+
             |                       |
             v                       v
        +---------+             +---------+
        |  DNS01  |             |  DNS02  |
        | .20.10  |             | .20.11  |
        +---------+             +---------+
             |                       |
             |     Kea HA            |
             +-----------------------+
                 HTTP :8001

              Primary / Standby
                 Hot-Standby
```

The HA relationship is:

```text
DNS01
10.20.20.10
Primary
    |
    | Kea HA
    |
    v
DNS02
10.20.20.11
Standby
```

DNS01 and DNS02 are both authoritative DNS infrastructure servers. Their DNS roles are separate from their Kea DHCP HA roles.

---

## HA Mode

The configured Kea HA mode is:

```text
hot-standby
```

The roles are:

```text
DNS01 → primary
DNS02 → standby
```

The standby server maintains HA state with the primary and can take over DHCP service when required according to the configured HA behavior.

Automatic failover is enabled.

---

## HA Communication

The Kea HA peers communicate through HTTP endpoints on TCP port `8001`.

DNS01:

```text
http://10.20.20.10:8001/
```

DNS02:

```text
http://10.20.20.11:8001/
```

The HA communication path is:

```text
DNS01
10.20.20.10:8001
      |
      | Kea HA heartbeat / synchronization
      |
      v
DNS02
10.20.20.11:8001
```

Port `8001` is used by the Kea DHCP process for the configured HA HTTP endpoint.

---

## HA Configuration

Both servers use the Kea HA hook:

```text
libdhcp_ha.so
```

DNS01 identifies itself as:

```text
this-server-name: dns01
```

DNS02 identifies itself as:

```text
this-server-name: dns02
```

Both configurations define the same peer relationship:

```text
dns01 → primary
dns02 → standby
```

Automatic failover is enabled for both peer definitions.

---

## HA Timing Parameters

The current HA configuration uses:

| Parameter             |     Value |
| --------------------- | --------: |
| `heartbeat-delay`     | `1000 ms` |
| `max-response-delay`  | `6000 ms` |
| `max-ack-delay`       | `5000 ms` |
| `max-unacked-clients` |      `10` |

These values control heartbeat frequency and the conditions used by Kea when determining HA communication and peer responsiveness.

---

## DHCP Scope Relationship

The HA servers are intended to provide DHCP service for the configured lab networks.

Current DHCP networks are:

```text
10.20.20.0/24    INFRA
10.20.50.0/24    Automation
10.20.60.0/24    DMZ
```

The detailed DHCP subnet, reservation, relay, and option configuration is maintained in:

```text
docs/04-dhcp/kea-dhcp.md
```

HA documentation should therefore describe the availability mechanism rather than duplicate the complete DHCP configuration.

---

## HA and DNS

DNS01 and DNS02 also provide authoritative DNS functionality.

Their DNS roles are:

```text
DNS01 → primary authoritative DNS
DNS02 → secondary authoritative DNS
```

Their DHCP HA roles are:

```text
DNS01 → Kea DHCP primary
DNS02 → Kea DHCP standby
```

These are separate service relationships.

A failure or synchronization issue in one service must therefore be investigated independently.

---

## Time Synchronization Requirement

Reliable time synchronization is an important operational dependency for the infrastructure.

Both DNS01 and DNS02 use:

```text
systemd-timesyncd / NTP-compatible time synchronization
```

and are verified using:

```bash
timedatectl
```

and:

```bash
chronyc sources -v
```

The servers should maintain closely synchronized system clocks.

During a previous HA recovery exercise, the HA relationship entered a terminated state while the servers required time synchronization recovery.

After correcting the underlying condition and restarting the affected Kea DHCP service, HA returned to:

```text
hot-standby
```

with:

```text
unsent-update-count: 0
```

This demonstrates that time synchronization must be considered during HA troubleshooting.

---

## HA Verification

HA status can be queried through the Kea control interface.

The HTTP endpoint can be queried with:

```bash
curl -sS -X POST \
  -H 'Content-Type: application/json' \
  --data '{"command":"ha-heartbeat","service":"dhcp4"}' \
  http://10.20.20.10:8001/
```

For DNS02:

```bash
curl -sS -X POST \
  -H 'Content-Type: application/json' \
  --data '{"command":"ha-heartbeat","service":"dhcp4"}' \
  http://10.20.20.11:8001/
```

A healthy primary/standby relationship should report:

```text
state: hot-standby
```

and:

```text
unsent-update-count: 0
```

The `scopes` value reflects the HA scope state returned by the individual server and should be interpreted together with the reported HA state.

---

## Service Verification

DNS01:

```bash
systemctl is-active kea-dhcp4-server.service
```

DNS02:

```bash
systemctl is-active kea-dhcp4.service
```

Both services should report:

```text
active
```

The service names differ because the installed system packages and systemd unit naming are different on the two hosts.

---

## HA Health Model

HA verification should not rely on a single test.

A complete health check should verify:

```text
Kea service
    |
    v
HTTP :8001
    |
    v
HA heartbeat
    |
    v
HA state
    |
    v
unsent updates
    |
    v
DHCP functional service
```

The desired operational state is:

```text
DNS01
  service: active
  role: primary
  state: hot-standby
  unsent updates: 0

DNS02
  service: active
  role: standby
  state: hot-standby
  unsent updates: 0
```

---

## Failure Handling

When an HA problem occurs, troubleshoot in layers.

### Layer 1 — System Time

Check both servers:

```bash
timedatectl
```

and:

```bash
chronyc sources -v
```

Confirm that time synchronization is active and that the clocks are closely aligned.

### Layer 2 — Kea Service

DNS01:

```bash
sudo systemctl status kea-dhcp4-server.service --no-pager
```

DNS02:

```bash
sudo systemctl status kea-dhcp4.service --no-pager
```

### Layer 3 — HA Endpoint

Check TCP port `8001`:

```bash
sudo ss -lntp | grep ':8001'
```

### Layer 4 — HA State

Query:

```text
ha-heartbeat
```

and inspect:

```text
state
unsent-update-count
scopes
```

### Layer 5 — Kea Logs

DNS01:

```bash
sudo journalctl -u kea-dhcp4-server.service --since "15 minutes ago"
```

DNS02:

```bash
sudo journalctl -u kea-dhcp4.service --since "15 minutes ago"
```

Look for HA-related messages, synchronization failures, connection errors, and service startup problems.

---

## Recovery Principle

Do not immediately modify the HA configuration when the HA state is unhealthy.

First determine whether the problem is caused by:

```text
Time synchronization
        |
        v
Network connectivity
        |
        v
Port 8001
        |
        v
Kea service
        |
        v
HA state
        |
        v
Configuration
```

This prevents unnecessary configuration changes when the underlying problem is environmental or service-related.

---

## Related Documentation

The following documentation provides supporting information:

```text
docs/01-architecture/
docs/02-networking/
docs/03-dns/
docs/04-dhcp/
docs/06-backup-recovery/
```

The HA procedures will also be referenced from the future interview runbooks:

```text
docs/12-interview-runbooks/
```

---

## Current Verified State

The current Linux-AIOps lab HA implementation has been verified as follows:

```text
Kea HA mode:
hot-standby

Primary:
DNS01
10.20.20.10

Standby:
DNS02
10.20.20.11

HA communication:
HTTP TCP/8001

Automatic failover:
enabled

Heartbeat delay:
1000 ms

Max response delay:
6000 ms

Max ACK delay:
5000 ms

Max unacknowledged clients:
10
```

The HA recovery exercise successfully returned both servers to:

```text
hot-standby
```

with:

```text
unsent-update-count: 0
```

This confirms the intended primary/standby HA relationship is operational following recovery.

---

## Operational Standard

The Linux-AIOps HA implementation follows these principles:

1. Kea DHCP uses a primary/standby HA architecture.
2. DNS01 is the configured primary DHCP server.
3. DNS02 is the configured standby DHCP server.
4. HA communication uses HTTP on TCP port `8001`.
5. Automatic failover is enabled.
6. HA health is verified through the Kea HA control command.
7. `hot-standby` is the expected healthy HA state.
8. `unsent-update-count: 0` is the expected synchronized state.
9. System time synchronization is checked during HA troubleshooting.
10. DHCP HA and authoritative DNS synchronization are treated as separate service relationships.
11. Service state, HA state, and functional DHCP operation are verified independently.
12. Configuration changes are made only after the underlying failure condition has been identified.
13. Recovery procedures are documented and version-controlled.
