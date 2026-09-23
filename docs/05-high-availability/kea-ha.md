# Kea DHCP High Availability — Implementation, Verification & Recovery

## Purpose

This document describes the implementation, verification, troubleshooting, and recovery procedures for Kea DHCP High Availability (HA) in the Linux-AIOps practice infrastructure.

The current implementation uses Kea DHCPv4 in `hot-standby` mode between:

```text
DNS01 → Primary
DNS02 → Standby
```

The HA configuration is implemented using the Kea High Availability hook.

The document focuses on the actual deployed configuration and verified operational procedures rather than a generic HA design.

---

## HA Server Roles

| Host  | Address       | DHCP HA Role | DNS Role                    |
| ----- | ------------- | ------------ | --------------------------- |
| DNS01 | `10.20.20.10` | Primary      | Primary authoritative DNS   |
| DNS02 | `10.20.20.11` | Standby      | Secondary authoritative DNS |

The DHCP HA and DNS relationships are separate.

```text
DNS01
├── Authoritative DNS: Primary
└── Kea DHCP: Primary

DNS02
├── Authoritative DNS: Secondary
└── Kea DHCP: Standby
```

A problem with DHCP HA should therefore not automatically be interpreted as a DNS synchronization problem.

---

## Kea HA Mode

The configured HA mode is:

```text
hot-standby
```

The configured roles are:

```text
dns01 → primary
dns02 → standby
```

Automatic failover is enabled.

The standby server maintains HA communication with the primary and can assume DHCP service according to Kea's HA state machine and configured failover behavior.

---

## HA Hook

Both servers load the Kea HA hook library.

DNS01:

```text
/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_ha.so
```

DNS02:

```text
/usr/lib64/kea/hooks/libdhcp_ha.so
```

The different filesystem paths are host/package-layout differences and do not change the HA design.

The lease command hook is also installed on both systems.

---

## DNS01 HA Configuration

The relevant HA configuration on DNS01 identifies the local server as:

```text
this-server-name: dns01
```

The peer definitions are:

```text
dns01 → primary
dns02 → standby
```

DNS01 uses:

```text
http://10.20.20.10:8001/
```

for its local Kea DHCP HA endpoint and communicates with DNS02 at:

```text
http://10.20.20.11:8001/
```

The configuration includes:

```text
mode:
hot-standby

heartbeat-delay:
1000 ms

max-response-delay:
6000 ms

max-ack-delay:
5000 ms

max-unacked-clients:
10
```

---

## DNS02 HA Configuration

The relevant HA configuration on DNS02 identifies the local server as:

```text
this-server-name: dns02
```

The peer definitions are:

```text
dns01 → primary
dns02 → standby
```

DNS02 uses:

```text
http://10.20.20.11:8001/
```

for its local Kea DHCP HA endpoint and communicates with DNS01 at:

```text
http://10.20.20.10:8001/
```

The same HA timing parameters are configured:

```text
mode:
hot-standby

heartbeat-delay:
1000 ms

max-response-delay:
6000 ms

max-ack-delay:
5000 ms

max-unacked-clients:
10
```

Keeping the peer definitions and HA parameters consistent is important for predictable HA behavior.

---

## HA Communication

Kea HA communication uses HTTP on TCP port `8001`.

The endpoints are:

```text
DNS01:
10.20.20.10:8001

DNS02:
10.20.20.11:8001
```

The expected communication path is:

```text
             INFRA Network
            10.20.20.0/24

        +-------------------+
        |                   |
        v                   v
   +---------+         +---------+
   |  DNS01  |         |  DNS02  |
   | .20.10  |<------->| .20.11  |
   +---------+  HA     +---------+
       :8001            :8001
```

Verify the listening socket on DNS01:

```bash
sudo ss -lntp | grep ':8001'
```

Expected form:

```text
LISTEN ... 10.20.20.10:8001 ... kea-dhcp4
```

Verify DNS02:

```bash
sudo ss -lntp | grep ':8001'
```

Expected form:

```text
LISTEN ... 10.20.20.11:8001 ... kea-dhcp4
```

---

## Kea Service Names

The systemd unit names differ between the two hosts.

DNS01:

```text
kea-dhcp4-server.service
```

DNS02:

```text
kea-dhcp4.service
```

Verify DNS01:

```bash
systemctl is-active kea-dhcp4-server.service
```

Verify DNS02:

```bash
systemctl is-active kea-dhcp4.service
```

Expected result:

```text
active
```

The difference in unit naming does not indicate a difference in the HA architecture.

---

## HA Control Interface

The Kea DHCP processes expose the HA HTTP control endpoint on TCP port `8001`.

The `kea-shell` utility available on DNS01 is designed to communicate with the Kea Control Agent REST interface and does not use the `-s` and `-c` options used by some older command examples.

For this lab, direct HTTP requests with `curl` provide a simple and transparent method of querying the DHCP HA endpoint.

---

## List Supported DHCP Commands

Before using HA commands, the available commands can be verified.

DNS01:

```bash
curl -sS -X POST \
  -H 'Content-Type: application/json' \
  --data '{"command":"list-commands","service":"dhcp4"}' \
  http://10.20.20.10:8001/
```

DNS02:

```bash
curl -sS -X POST \
  -H 'Content-Type: application/json' \
  --data '{"command":"list-commands","service":"dhcp4"}' \
  http://10.20.20.11:8001/
```

The response should include HA commands such as:

```text
ha-heartbeat
ha-continue
ha-maintenance-start
ha-maintenance-cancel
ha-reset
ha-scopes
ha-sync
ha-sync-complete-notify
```

This confirms that the DHCP process exposes the HA command set.

---

## HA Heartbeat Verification

The primary HA health check uses:

```text
ha-heartbeat
```

### DNS01

Run:

```bash
curl -sS -X POST \
  -H 'Content-Type: application/json' \
  --data '{"command":"ha-heartbeat","service":"dhcp4"}' \
  http://10.20.20.10:8001/
```

### DNS02

Run:

```bash
curl -sS -X POST \
  -H 'Content-Type: application/json' \
  --data '{"command":"ha-heartbeat","service":"dhcp4"}' \
  http://10.20.20.11:8001/
```

A healthy relationship should report:

```text
state: hot-standby
```

and:

```text
unsent-update-count: 0
```

Example healthy DNS01 response:

```text
state:
hot-standby

unsent-update-count:
0
```

Example healthy DNS02 response:

```text
state:
hot-standby

unsent-update-count:
0
```

---

## Understanding HA Heartbeat Output

The heartbeat response includes:

```text
date-time
scopes
state
unsent-update-count
```

### `state`

This identifies the current HA state reported by the server.

The expected normal state for this implementation is:

```text
hot-standby
```

Other states can occur during startup, synchronization, maintenance, failure, or recovery.

For example:

```text
waiting
```

may occur temporarily while the server establishes or restores its HA relationship.

```text
terminated
```

indicates that the HA relationship is not currently operating in the normal synchronized state and requires investigation.

### `unsent-update-count`

This indicates pending updates that have not yet been sent to the HA peer.

Normal synchronized state:

```text
0
```

A non-zero value requires investigation.

### `scopes`

The returned scope information represents the HA scope state known to the individual server.

It should be interpreted together with:

```text
state
unsent-update-count
```

rather than treated as a standalone health indicator.

---

## DHCP Configuration Validation

Before changing HA configuration or restarting Kea, validate the DHCP configuration.

DNS01:

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

DNS02:

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

The validation should complete without configuration errors.

The current DNS01 validation confirms:

```text
10.20.20.0/24
10.20.50.0/24
10.20.60.0/24
```

and:

```text
valid-lifetime = 7200 seconds
```

It also confirms loading of the configured interface and Kea hook libraries.

Informational messages or warnings do not automatically indicate configuration failure.

---

## Time Synchronization

Accurate and stable system time is an important infrastructure dependency.

Check both servers:

```bash
timedatectl
```

The important fields include:

```text
System clock synchronized: yes
NTP service: active
```

Chrony can provide additional source and offset information:

```bash
chronyc sources -v
```

The two servers should maintain closely aligned system clocks.

Time synchronization should therefore be checked early when HA enters an unexpected state.

---

## Verified HA Recovery Incident

During the lab verification, the Kea HA relationship entered:

```text
terminated
```

The heartbeat output also showed:

```text
DNS01:
unsent-update-count: 7

DNS02:
unsent-update-count: 0
```

The investigation identified system time synchronization as an important condition to verify.

At the time of verification, both servers were checked using:

```bash
timedatectl
```

and:

```bash
chronyc sources -v
```

Both systems subsequently reported synchronized clocks.

The Kea services were then restarted as part of the recovery procedure.

---

## HA Recovery Procedure

When HA is in an unhealthy state, do not immediately modify the HA configuration.

Use the following recovery sequence.

### Step 1 — Check system time

On DNS01:

```bash
timedatectl
chronyc sources -v
```

On DNS02:

```bash
timedatectl
chronyc sources -v
```

Confirm:

```text
System clock synchronized: yes
NTP service: active
```

and verify that the servers are closely synchronized.

---

### Step 2 — Check Kea services

DNS01:

```bash
systemctl is-active kea-dhcp4-server.service
```

DNS02:

```bash
systemctl is-active kea-dhcp4.service
```

If a service is inactive, inspect its status and logs before restarting.

---

### Step 3 — Check HA endpoint

On DNS01:

```bash
sudo ss -lntp | grep ':8001'
```

On DNS02:

```bash
sudo ss -lntp | grep ':8001'
```

Both endpoints should be listening on their respective INFRA addresses.

---

### Step 4 — Query HA state

DNS01:

```bash
curl -sS -X POST \
  -H 'Content-Type: application/json' \
  --data '{"command":"ha-heartbeat","service":"dhcp4"}' \
  http://10.20.20.10:8001/
```

DNS02:

```bash
curl -sS -X POST \
  -H 'Content-Type: application/json' \
  --data '{"command":"ha-heartbeat","service":"dhcp4"}' \
  http://10.20.20.11:8001/
```

Record:

```text
state
unsent-update-count
scopes
```

---

### Step 5 — Restart the affected Kea service

DNS02:

```bash
sudo systemctl restart kea-dhcp4.service
```

DNS01:

```bash
sudo systemctl restart kea-dhcp4-server.service
```

Restart only the service requiring recovery unless the evidence indicates that both peers require service recovery.

---

### Step 6 — Verify service state

DNS02:

```bash
sudo systemctl is-active kea-dhcp4.service
```

DNS01:

```bash
sudo systemctl is-active kea-dhcp4-server.service
```

Expected:

```text
active
```

---

### Step 7 — Recheck HA state

Run the `ha-heartbeat` query again.

A server may temporarily report:

```text
waiting
```

during recovery.

Allow the HA relationship to establish before declaring recovery unsuccessful.

---

### Step 8 — Restart the primary if required

If the peer relationship remains unhealthy after recovering the affected standby, restart the primary Kea service only after confirming the configuration is valid.

DNS01:

```bash
sudo systemctl restart kea-dhcp4-server.service
```

Then verify:

```bash
sudo systemctl is-active kea-dhcp4-server.service
```

---

### Step 9 — Verify both peers

Query both endpoints again.

The desired final state is:

```text
DNS01:
state = hot-standby
unsent-update-count = 0

DNS02:
state = hot-standby
unsent-update-count = 0
```

This is the final HA recovery verification.

---

## Verified Recovery Result

The lab recovery was successfully completed.

DNS02 initially returned:

```text
state:
terminated
```

After restarting its Kea DHCP service, DNS02 returned:

```text
state:
waiting

unsent-update-count:
0
```

DNS01 was then restarted.

DNS01 subsequently returned:

```text
state:
hot-standby

unsent-update-count:
0
```

DNS02 was then queried again and returned:

```text
state:
hot-standby

unsent-update-count:
0
```

The final result was:

```text
DNS01
Primary
hot-standby
unsent updates: 0

DNS02
Standby
hot-standby
unsent updates: 0
```

This verifies recovery of the intended Kea DHCP HA relationship.

---

## HA Troubleshooting Decision Tree

Use the following sequence when HA is unhealthy:

```text
HA state abnormal
       |
       v
Check system time
       |
       +---- time unhealthy ----> correct time synchronization
       |
       v
Check Kea service
       |
       +---- service down ------> inspect logs / recover service
       |
       v
Check TCP :8001
       |
       +---- not listening -----> investigate Kea service
       |
       v
Check network connectivity
       |
       +---- unreachable -------> troubleshoot routing/firewall
       |
       v
Check HA heartbeat
       |
       v
Check state
       |
       +---- waiting -----------> allow relationship to establish
       |
       +---- terminated --------> investigate HA condition
       |
       v
Check unsent updates
       |
       +---- non-zero ----------> investigate synchronization
       |
       v
Confirm both peers
       |
       v
hot-standby + 0 updates
       |
       v
HA recovered
```

---

## Log Analysis

DNS01:

```bash
sudo journalctl -u kea-dhcp4-server.service --since "15 minutes ago"
```

DNS02:

```bash
sudo journalctl -u kea-dhcp4.service --since "15 minutes ago"
```

For a larger investigation:

```bash
sudo journalctl -u kea-dhcp4-server.service -n 100 --no-pager
```

and:

```bash
sudo journalctl -u kea-dhcp4.service -n 100 --no-pager
```

Look for:

```text
HA
heartbeat
synchronization
peer
connection
timeout
state
```

Do not treat every warning as an HA failure. Correlate the log messages with the actual HA state and service behavior.

---

## Network Verification

The HA peers communicate over the INFRA network:

```text
10.20.20.0/24
```

DNS01:

```text
10.20.20.10
```

DNS02:

```text
10.20.20.11
```

Verify local addressing:

```bash
ip addr
```

Verify routes:

```bash
ip route
```

Test TCP connectivity to the peer:

From DNS01:

```bash
nc -zv 10.20.20.11 8001
```

From DNS02:

```bash
nc -zv 10.20.20.10 8001
```

If `nc` is unavailable, the HTTP heartbeat query itself provides a functional test of TCP connectivity and the Kea endpoint.

---

## HA and DHCP Functional Verification

A healthy HA heartbeat does not by itself prove that a client can obtain a DHCP lease.

After HA recovery, DHCP functionality should be verified separately.

For Ansible01, the expected reservation is:

```text
MAC:
00:0c:29:4c:b6:7d

Address:
10.20.50.10
```

Expected network configuration:

```text
Address:
10.20.50.10

Gateway:
10.20.50.1

DNS:
10.20.20.10
10.20.20.11
```

The detailed DHCP verification procedure is maintained in:

```text
docs/04-dhcp/kea-dhcp.md
```

---

## HA and DDNS

Kea DHCP DDNS is a separate service integration.

The DHCP server communicates with the local Kea DHCP DDNS service through:

```text
127.0.0.1:53001
```

The DHCP HA state should therefore be verified independently from DDNS.

If DHCP HA is healthy but a hostname is not registered in DNS, troubleshoot DDNS/BIND separately.

Related documentation:

```text
docs/03-dns/kea-ddns.md
```

---

## Configuration Change Procedure

Before modifying HA configuration:

### 1. Back up the current configuration

```bash
sudo cp /etc/kea/kea-dhcp4.conf \
/etc/kea/kea-dhcp4.conf.bak
```

### 2. Make the change

```bash
sudo nano /etc/kea/kea-dhcp4.conf
```

### 3. Validate

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

### 4. Restart the affected service

DNS01:

```bash
sudo systemctl restart kea-dhcp4-server.service
```

DNS02:

```bash
sudo systemctl restart kea-dhcp4.service
```

### 5. Verify service state

```bash
systemctl is-active <kea-service>
```

### 6. Verify HA state

Run the appropriate `ha-heartbeat` query.

### 7. Verify DHCP functionality

Test an appropriate DHCP client or reservation.

Configuration changes should not be used as the first response to an environmental failure such as time synchronization or network connectivity.

---

## Recovery Safety Rules

During an HA incident:

1. Do not modify both peer configurations simultaneously without a documented reason.
2. Establish a known-good configuration before making changes.
3. Check time synchronization early.
4. Check service state before changing configuration.
5. Verify TCP/8001 before diagnosing HA synchronization.
6. Use `ha-heartbeat` to observe the actual HA state.
7. Investigate non-zero unsent updates.
8. Restart only the affected service where possible.
9. Recheck both peers after recovery.
10. Confirm DHCP functionality separately.
11. Record the cause and recovery procedure.
12. Commit intentional documentation/configuration changes to version control.

---

## Current Verified Configuration

The current verified HA design is:

```text
HA mode:
hot-standby

Primary:
DNS01
10.20.20.10

Standby:
DNS02
10.20.20.11

HA endpoint:
TCP/8001

Heartbeat delay:
1000 ms

Max response delay:
6000 ms

Max ACK delay:
5000 ms

Max unacknowledged clients:
10

Automatic failover:
enabled
```

Kea DHCP services:

```text
DNS01:
kea-dhcp4-server.service

DNS02:
kea-dhcp4.service
```

Final verified HA state:

```text
DNS01:
hot-standby
unsent-update-count: 0

DNS02:
hot-standby
unsent-update-count: 0
```

---

## Operational Verification Checklist

Use this checklist during routine verification:

```text
[ ] DNS01 Kea service active
[ ] DNS02 Kea service active
[ ] DNS01 listening on TCP/8001
[ ] DNS02 listening on TCP/8001
[ ] DNS01 system time synchronized
[ ] DNS02 system time synchronized
[ ] DNS01 HA state = hot-standby
[ ] DNS02 HA state = hot-standby
[ ] DNS01 unsent-update-count = 0
[ ] DNS02 unsent-update-count = 0
[ ] DHCP functional test successful
[ ] DNS/DDNS verified separately where required
```

---

## Interview Explanation

A concise interview explanation of this implementation is:

> "I implemented Kea DHCP HA between two Linux infrastructure servers using hot-standby mode. DNS01 is the primary and DNS02 is the standby, with HA communication over TCP 8001. I verify the Kea services, HA endpoint, heartbeat state, and unsent update count rather than relying only on systemd status. During testing, the HA relationship entered a terminated state. I checked time synchronization, service health, and the HA endpoint, then recovered the affected Kea service and verified both peers returned to hot-standby with zero unsent updates. I also keep DHCP HA separate from the authoritative DNS synchronization layer."

This demonstrates:

```text
Architecture
    +
Configuration
    +
Monitoring
    +
Troubleshooting
    +
Recovery
    +
Functional verification
```

rather than only demonstrating how to configure a Kea HA pair.

---

## Related Documentation

```text
docs/03-dns/
docs/04-dhcp/
docs/06-backup-recovery/
docs/02-networking/
```

Future operational and interview procedures will reference this document from:

```text
docs/12-interview-runbooks/
```

---

## Final Operational State

The Linux-AIOps Kea DHCP HA implementation is currently operational in:

```text
hot-standby
```

with:

```text
DNS01 → primary
DNS02 → standby
```

and:

```text
unsent-update-count: 0
```

on both peers.

The HA recovery procedure has been exercised successfully, including investigation of time synchronization and controlled Kea service recovery.

The implementation is therefore documented as an operational primary/standby Kea DHCP HA environment.
