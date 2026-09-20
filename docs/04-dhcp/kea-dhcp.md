# Kea DHCP — Implementation and Operations

## Purpose

This document describes the implementation and operational procedures for the Linux-AIOps Kea DHCPv4 service running on DNS01.

The DHCP architecture is documented in:

```text
docs/04-dhcp/README.md
```

This document focuses on the actual Kea implementation, configuration, verification, high availability, lease management, DDNS integration, and troubleshooting.

---

## Server

The primary Kea DHCPv4 server runs on:

```text
Hostname: dns01
Address:  10.20.20.10
```

Kea DHCPv4 is installed as:

```text
kea-dhcp4-server
```

Verified package version:

```text
3.0.3-1
```

The installed Kea components include:

```text
kea-admin
kea-common
kea-ctrl-agent
kea-dhcp-ddns-server
kea-dhcp4-server
```

---

## Service

The DHCP service is:

```text
kea-dhcp4-server.service
```

The service is enabled at boot.

Check the service:

```bash
sudo systemctl status kea-dhcp4-server.service
```

Start the service:

```bash
sudo systemctl start kea-dhcp4-server.service
```

Restart the service after a validated configuration change:

```bash
sudo systemctl restart kea-dhcp4-server.service
```

Check whether the service is enabled:

```bash
systemctl is-enabled kea-dhcp4-server.service
```

Check whether it is running:

```bash
systemctl is-active kea-dhcp4-server.service
```

---

## Configuration File

The primary Kea DHCPv4 configuration file is:

```text
/etc/kea/kea-dhcp4.conf
```

The systemd service starts Kea using this configuration:

```text
/usr/sbin/kea-dhcp4 -c /etc/kea/kea-dhcp4.conf
```

Before making configuration changes, preserve the existing configuration and validate the new configuration before restarting the service.

---

## Network Interface

Kea DHCPv4 listens on:

```text
ens33
```

The configuration contains:

```json
"interfaces-config": {
    "interfaces": [
        "ens33"
    ]
}
```

The interface should therefore be checked whenever DHCP communication unexpectedly stops.

Verify the interface:

```bash
ip link show ens33
```

Verify the interface address:

```bash
ip addr show ens33
```

Verify the routing table:

```bash
ip route
```

---

## Control Socket

Kea DHCPv4 uses a local UNIX control socket:

```text
/run/kea/kea4-ctrl-socket
```

Configured as:

```json
"control-socket": {
    "socket-type": "unix",
    "socket-name": "/run/kea/kea4-ctrl-socket"
}
```

The control socket is local to DNS01 and provides a management interface for supported Kea operations.

---

## Lease Database

The current implementation uses the Kea persistent `memfile` lease backend.

Configuration:

```json
"lease-database": {
    "type": "memfile",
    "persist": true,
    "name": "/var/lib/kea/kea-leases4.csv"
}
```

The lease file is:

```text
/var/lib/kea/kea-leases4.csv
```

The database is persistent across service restarts because:

```text
persist = true
```

Check the lease file:

```bash
sudo ls -lh /var/lib/kea/kea-leases4.csv
```

The file is owned by the Kea service account:

```text
_kea:_kea
```

The current implementation uses a file-based lease database rather than an external SQL database.

---

## DHCP Subnets

Kea currently defines three IPv4 DHCP subnets.

| ID | Network         | Purpose    | Gateway      |
| -- | --------------- | ---------- | ------------ |
| 1  | `10.20.20.0/24` | INFRA      | `10.20.20.1` |
| 2  | `10.20.50.0/24` | Automation | `10.20.50.1` |
| 3  | `10.20.60.0/24` | DMZ        | `10.20.60.1` |

The effective DHCP lease lifetime reported by Kea for all three subnets is:

```text
7200 seconds
```

This is approximately two hours.

---

## INFRA Subnet

Subnet ID:

```text
1
```

Network:

```text
10.20.20.0/24
```

DHCP pool:

```text
10.20.20.100 - 10.20.20.200
```

Gateway:

```text
10.20.20.1
```

DNS servers:

```text
10.20.20.10
10.20.20.11
```

The INFRA network is directly served by the Kea DHCP server on DNS01.

---

## Automation Subnet

Subnet ID:

```text
2
```

Network:

```text
10.20.50.0/24
```

Gateway:

```text
10.20.50.1
```

DNS servers:

```text
10.20.20.10
10.20.20.11
```

The Automation network is served through the OPNsense-INFRA DHCP relay.

### Ansible01 Reservation

Ansible01 uses a host reservation rather than a dynamic DHCP pool.

MAC address:

```text
00:0c:29:4c:b6:7d
```

Reserved address:

```text
10.20.50.10
```

Hostname:

```text
ansible01.linux-aiops.online
```

The relevant reservation is:

```json
{
    "hw-address": "00:0c:29:4c:b6:7d",
    "ip-address": "10.20.50.10",
    "hostname": "ansible01.linux-aiops.online"
}
```

This provides deterministic DHCP addressing for the Ansible automation host.

The reservation is defined in Kea rather than in OPNsense.

---

## DMZ Subnet

Subnet ID:

```text
3
```

Network:

```text
10.20.60.0/24
```

Gateway:

```text
10.20.60.1
```

DNS servers:

```text
10.20.20.10
10.20.20.11
```

The DMZ subnet is configured in Kea for future DHCP clients.

It is reached through the OPNsense-INFRA DHCP relay.

---

## DHCP Options

The configured DHCP options provide clients with their default gateway and DNS servers.

### INFRA

```text
Router: 10.20.20.1
DNS:    10.20.20.10, 10.20.20.11
```

### Automation

```text
Router: 10.20.50.1
DNS:    10.20.20.10, 10.20.20.11
```

### DMZ

```text
Router: 10.20.60.1
DNS:    10.20.20.10, 10.20.20.11
```

This keeps client network configuration centralized within the DHCP service.

---

## DHCP Relay Path

For routed networks, the DHCP traffic path is:

```text
DHCP Client
     |
     | DHCP broadcast
     v
OPNsense-INFRA
     |
     | DHCP relay
     v
DNS01
10.20.20.10
     |
     v
Kea DHCPv4
```

For the Automation network:

```text
10.20.50.0/24
       |
       v
10.20.50.1
OPNsense-INFRA
       |
       | relay
       v
10.20.20.10
DNS01
       |
       v
Kea DHCP
```

For the DMZ network:

```text
10.20.60.0/24
       |
       v
10.20.60.1
OPNsense-INFRA
       |
       | relay
       v
10.20.20.10
DNS01
       |
       v
Kea DHCP
```

---

## DHCP and DDNS Integration

Kea DHCPv4 has DHCP Dynamic DNS updates enabled.

Configuration:

```json
"dhcp-ddns": {
    "enable-updates": true,
    "server-ip": "127.0.0.1",
    "server-port": 53001
}
```

The DHCP server sends DDNS information to the local Kea DDNS service:

```text
Kea DHCPv4
     |
     | DDNS update
     v
127.0.0.1:53001
     |
     v
Kea DHCP DDNS
     |
     v
BIND DNS01
```

The complete DDNS implementation is documented separately under:

```text
docs/03-dns/kea-ddns.md
```

---

## High Availability

Kea DHCPv4 has the High Availability hook library enabled.

Hook:

```text
/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_ha.so
```

The configured HA mode is:

```text
hot-standby
```

The HA configuration identifies:

```text
Primary:
dns01
10.20.20.10

Standby:
dns02
10.20.20.11
```

The HA peers communicate using the Kea HA HTTP endpoints:

```text
http://10.20.20.10:8001/
http://10.20.20.11:8001/
```

The configured server roles are:

```text
dns01 → primary
dns02 → standby
```

Automatic failover is enabled for both peers.

The HA configuration also defines:

```text
heartbeat-delay:       1000 ms
max-response-delay:    6000 ms
max-ack-delay:         5000 ms
max-unacked-clients:   10
```

The purpose of the HA configuration is to maintain DHCP service availability if the primary DHCP server becomes unavailable.

The authoritative DNS role of DNS02 is separate from its Kea DHCP standby role.

---

## HA Hook

The HA hook is loaded from:

```text
/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_ha.so
```

The lease command hook is also enabled:

```text
/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so
```

The installed package set confirms that the Kea HA implementation is using the installed hook libraries.

---

## Configuration Validation

Always validate the Kea configuration before restarting the DHCP service.

Run on DNS01:

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

A successful validation should complete without configuration errors.

Kea may report informational messages and warnings during validation.

For example, the current configuration reports warnings related to:

```text
multi-threading
queue control
host reservation lookup order
```

These messages do not indicate a configuration syntax failure.

The validation output also confirms the three configured subnets and their effective lease lifetime:

```text
10.20.20.0/24 → 7200 seconds
10.20.50.0/24 → 7200 seconds
10.20.60.0/24 → 7200 seconds
```

It also confirms that Kea can load:

```text
ens33
memfile lease backend
lease command hook
HA hook
```

## HA Recovery — Terminated State

### Overview

Kea HA can enter the `terminated` state when the HA relationship encounters a failure condition. A server in the `terminated` state does not automatically return to normal HA operation merely because the underlying condition has been corrected.

The Linux-AIOps lab has verified the following recovery sequence:

1. Verify system time synchronization on both DNS servers.
2. Verify that both Kea DHCP services are running.
3. Verify that both HA endpoints on TCP/8001 are reachable.
4. Verify that the HA configuration is consistent between DNS01 and DNS02.
5. If the HA state remains `terminated` after the underlying issue has been corrected, restart the standby server first.
6. Confirm that DNS02 transitions to `waiting`.
7. Restart the primary server.
8. Confirm that DNS01 returns to `hot-standby`.
9. Confirm that DNS02 also returns to `hot-standby`.
10. Confirm that `unsent-update-count` is `0` on both servers.

### Verified Recovery Sequence

DNS02 is the standby server:

```bash
sudo systemctl restart kea-dhcp4.service
sudo systemctl is-active kea-dhcp4.service
```

Verify the HA state:

```bash
curl -sS -X POST \
  -H 'Content-Type: application/json' \
  --data '{"command":"ha-heartbeat","service":"dhcp4"}' \
  http://10.20.20.11:8001/
```

Expected intermediate state:

```text
state: "waiting"
unsent-update-count: 0
```

After DNS02 has returned to `waiting`, restart the primary DNS01:

```bash
sudo systemctl restart kea-dhcp4-server.service
sudo systemctl is-active kea-dhcp4-server.service
```

Verify DNS01:

```bash
curl -sS -X POST \
  -H 'Content-Type: application/json' \
  --data '{"command":"ha-heartbeat","service":"dhcp4"}' \
  http://10.20.20.10:8001/
```

Expected operational state:

```text
state: "hot-standby"
unsent-update-count: 0
```

Finally verify DNS02:

```bash
curl -sS -X POST \
  -H 'Content-Type: application/json' \
  --data '{"command":"ha-heartbeat","service":"dhcp4"}' \
  http://10.20.20.11:8001/
```

Expected operational state:

```text
state: "hot-standby"
unsent-update-count: 0
```

### Time Synchronization Requirement

Time synchronization must be checked before performing HA recovery:

```bash
timedatectl
chronyc sources -v
```

Both DNS servers should report:

```text
System clock synchronized: yes
NTP service: active
```

Clock synchronization is a prerequisite for reliable HA operation. However, the presence of synchronized clocks during a recovery does not by itself prove that clock skew was the original cause of an earlier HA failure.

### Recovery Safety

Do not immediately execute HA administrative commands such as:

```text
ha-reset
ha-sync
ha-continue
```

unless the cause of the HA failure and the required recovery action are understood.

Do not restart both DHCP servers simultaneously. Restart the standby first and then the primary so that DHCP service availability is preserved as far as possible during recovery.

### Verified Linux-AIOps Lab Recovery

This recovery procedure was verified on 20 September 2026.

Initial state:

```text
DNS01: hot-standby → terminated
DNS02: waiting/terminated relationship
DNS01 unsent updates: 7
```

After restarting DNS02:

```text
DNS02 service: active
DNS02 HA state: waiting
DNS02 unsent updates: 0
```

After restarting DNS01:

```text
DNS01 service: active
DNS01 HA state: hot-standby
DNS01 unsent updates: 0
```

Final peer verification:

```text
DNS02 HA state: hot-standby
DNS02 unsent updates: 0
```

The HA relationship was therefore restored successfully without changing the HA configuration.

### Operational Rule

For future incidents:

```text
HA terminated
     ↓
Check NTP/time synchronization
     ↓
Check Kea services
     ↓
Check TCP/8001 peer connectivity
     ↓
Check HA configuration
     ↓
Restart standby DNS02
     ↓
Verify waiting
     ↓
Restart primary DNS01
     ↓
Verify hot-standby
     ↓
Verify both peers have 0 unsent updates
```

This procedure should be preferred over making configuration changes during an HA incident unless verification identifies an actual configuration problem.

---

## Safe Configuration Change Procedure

When changing the Kea configuration:

### 1. Back up the current configuration

```bash
sudo cp /etc/kea/kea-dhcp4.conf \
/etc/kea/kea-dhcp4.conf.bak
```

### 2. Edit the configuration

```bash
sudo nano /etc/kea/kea-dhcp4.conf
```

### 3. Validate the configuration

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

### 4. Restart only after successful validation

```bash
sudo systemctl restart kea-dhcp4-server.service
```

### 5. Verify service state

```bash
sudo systemctl status kea-dhcp4-server.service --no-pager
```

### 6. Check recent logs

```bash
sudo journalctl -u kea-dhcp4-server.service --since "10 minutes ago"
```

### 7. Verify the affected DHCP client

For example, verify Ansible01:

```bash
networkctl status ens33
```

This procedure reduces the risk of introducing an invalid DHCP configuration into the active infrastructure.

---

## DHCP Verification

### Check the service

```bash
sudo systemctl is-active kea-dhcp4-server.service
```

Expected:

```text
active
```

### Check the service is enabled

```bash
sudo systemctl is-enabled kea-dhcp4-server.service
```

Expected:

```text
enabled
```

### Validate the configuration

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

### Check the lease database

```bash
sudo ls -lh /var/lib/kea/kea-leases4.csv
```

### Check the interface

```bash
ip addr show ens33
```

### Check the route

```bash
ip route
```

---

## Ansible01 Verification

The Automation host has a Kea reservation based on its MAC address.

Expected:

```text
Hostname: ansible01.linux-aiops.online
Address:  10.20.50.10
Gateway:  10.20.50.1
DNS01:    10.20.20.10
DNS02:    10.20.20.11
```

On Ansible01:

```bash
networkctl status ens33
```

Verify:

```text
10.20.50.10
```

and:

```text
10.20.50.1
```

as the expected gateway.

DNS can be checked separately:

```bash
dig @10.20.20.10 ansible01.linux-aiops.online A +noall +answer
```

---

## Lease and DHCP Log Verification

Kea DHCP activity can be inspected through systemd journal logs.

```bash
sudo journalctl -u kea-dhcp4-server.service --since "15 minutes ago"
```

During a DHCP transaction, look for messages associated with:

```text
DHCPDISCOVER
DHCPOFFER
DHCPREQUEST
DHCPACK
```

The exact log format depends on the Kea logging configuration.

For relay-based clients, verify that the DHCP request reaches DNS01 through the OPNsense relay.

---

## Troubleshooting Workflow

DHCP troubleshooting should proceed layer by layer.

### Layer 1 — Client

Check:

```bash
networkctl status ens33
```

Then:

```bash
ip addr
```

and:

```bash
ip route
```

Confirm the client is attached to the expected network.

### Layer 2 — Relay

For Automation:

```text
Client → 10.20.50.1 → DHCP relay → DNS01
```

For DMZ:

```text
Client → 10.20.60.1 → DHCP relay → DNS01
```

Verify the appropriate OPNsense DHCP relay configuration.

### Layer 3 — Server

On DNS01:

```bash
sudo systemctl status kea-dhcp4-server.service --no-pager
```

Then:

```bash
sudo journalctl -u kea-dhcp4-server.service --since "15 minutes ago"
```

### Layer 4 — Configuration

Validate:

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

Check:

```text
subnet
pool
reservation
gateway
DNS options
relay path
```

### Layer 5 — DNS

If DHCP succeeds but hostname resolution fails, troubleshoot DNS independently.

```bash
dig @10.20.20.10 ansible01.linux-aiops.online A +noall +answer
```

DHCP success does not automatically prove DNS/DDNS success.

---

## Common Failure Patterns

### Client receives no address

Check in this order:

```text
Client interface
    ↓
Correct VLAN/network
    ↓
OPNsense relay
    ↓
DNS01 connectivity
    ↓
Kea service
    ↓
Kea subnet configuration
    ↓
Kea logs
```

### Ansible01 receives the wrong address

Verify:

```text
MAC address
DHCP reservation
subnet selection
existing lease
```

Expected reservation:

```text
00:0c:29:4c:b6:7d
        ↓
10.20.50.10
```

### Client has an address but no network access

Check:

```bash
ip route
```

Verify the correct gateway for the client subnet.

### Client has network access but DNS fails

Test the DNS servers directly:

```bash
dig @10.20.20.10 ansible01.linux-aiops.online A
```

and:

```bash
dig @10.20.20.11 ansible01.linux-aiops.online A
```

Treat this as a DNS/DDNS troubleshooting issue rather than a DHCP lease-allocation issue.

### Kea fails after a configuration change

Immediately check:

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

Then:

```bash
sudo journalctl -u kea-dhcp4-server.service -n 100 --no-pager
```

Restore the previous configuration if necessary and validate it before restarting.

---

## Recovery

If the Kea DHCP service becomes unavailable:

### 1. Check DNS01 connectivity

```bash
ip addr
ip route
```

### 2. Check the service

```bash
sudo systemctl status kea-dhcp4-server.service --no-pager
```

### 3. Validate configuration

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

### 4. Check logs

```bash
sudo journalctl -u kea-dhcp4-server.service -n 100 --no-pager
```

### 5. Restore configuration if required

Use the version-controlled repository or the appropriate backup.

### 6. Restart Kea

```bash
sudo systemctl restart kea-dhcp4-server.service
```

### 7. Verify service state

```bash
sudo systemctl is-active kea-dhcp4-server.service
```

### 8. Verify the relay path

Confirm the relevant OPNsense DHCP relay is forwarding requests to:

```text
10.20.20.10
```

### 9. Verify a client

For Ansible01:

```text
10.20.50.10
```

### 10. Verify DNS/DDNS separately

DHCP recovery is complete only when DHCP operation is confirmed. DNS/DDNS should then be verified as a separate layer.

---

## Backup and Version Control

The active Kea configuration is:

```text
/etc/kea/kea-dhcp4.conf
```

Infrastructure documentation and configuration history are maintained in the Git repository.

Before making significant configuration changes, preserve a backup and commit intentional configuration changes to version control.

Avoid keeping unnecessary duplicate backup files indefinitely on the server.

---

## Operational Standards

The Kea DHCP implementation follows these operational principles:

1. Kea is the centralized DHCP service.
2. DHCP scopes are maintained centrally on DNS01.
3. OPNsense provides relay functionality for routed DHCP networks.
4. OPNsense is not the authoritative DHCP server.
5. DHCP reservations are maintained in Kea.
6. DHCP and authoritative DNS remain separate services.
7. Kea DDNS provides DHCP-to-DNS integration.
8. Configuration is validated before service restart.
9. DHCP logs are checked during troubleshooting.
10. DHCP, relay, routing, and DNS failures are investigated as separate layers.
11. DHCP HA provides a primary/standby architecture using DNS01 and DNS02.
12. Infrastructure configuration and documentation remain version-controlled.
13. Recovery procedures preserve the established architecture.

---

## Current Verified State

As of the current lab verification:

```text
Kea version:
3.0.3-1

DHCP server:
DNS01
10.20.20.10

DHCP service:
kea-dhcp4-server.service

Service state:
active (running)

Startup:
enabled

Interface:
ens33

Lease backend:
memfile

Lease file:
/var/lib/kea/kea-leases4.csv

Lease persistence:
enabled

Lease lifetime:
7200 seconds
```

Configured networks:

```text
10.20.20.0/24  INFRA
10.20.50.0/24  Automation
10.20.60.0/24  DMZ
```

Automation reservation:

```text
MAC:
00:0c:29:4c:b6:7d

Address:
10.20.50.10

Hostname:
ansible01.linux-aiops.online
```

DHCP HA:

```text
Primary:
dns01 / 10.20.20.10

Standby:
dns02 / 10.20.20.11

Mode:
hot-standby
```

DDNS:

```text
Enabled
127.0.0.1:53001
```

The Kea configuration was successfully validated with:

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

The active service was verified with:

```bash
systemctl status kea-dhcp4-server.service --no-pager
```

The DHCP implementation therefore currently consists of centralized Kea DHCPv4 on DNS01, relay-based service for routed networks, persistent lease storage, deterministic Automation host reservation, DDNS integration, and Kea HA configuration with DNS02 as standby.
