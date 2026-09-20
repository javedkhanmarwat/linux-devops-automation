# Kea DHCP — Architecture and Operations

## Purpose

This section documents the Linux-AIOps centralized DHCP infrastructure using ISC Kea DHCPv4.

The design provides centralized DHCP address management for the lab networks while using OPNsense as the DHCP relay for routed networks.

The authoritative DNS infrastructure is provided separately by BIND DNS01 and DNS02. Kea DDNS integrates DHCP-managed host information with the internal DNS infrastructure.

## DHCP Architecture

The Linux-AIOps DHCP architecture is:

```text
                         +----------------------+
                         |       DNS01          |
                         |    10.20.20.10       |
                         |                      |
                         |    Kea DHCPv4        |
                         +----------+-----------+
                                    |
                    +---------------+---------------+
                    |               |               |
                    |               |               |
              INFRA DHCP      Relay DHCP       Relay DHCP
                    |               |               |
                    v               v               v
             10.20.20.0/24   10.20.50.0/24   10.20.60.0/24
                                    |               |
                              Automation           DMZ
                                    |
                                    v
                              Ansible01
                              10.20.50.10
```

Kea DHCP is centralized on DNS01.

The INFRA network is directly served by Kea.

The Automation and DMZ networks are routed networks and use DHCP relay through OPNsense-INFRA.

## DHCP Components

| Component   | Host           | Address       | Role                   |
| ----------- | -------------- | ------------- | ---------------------- |
| Kea DHCPv4  | DNS01          | `10.20.20.10` | Central DHCP server    |
| DHCP relay  | OPNsense-INFRA | `10.20.50.1`  | Automation DHCP relay  |
| DHCP relay  | OPNsense-INFRA | `10.20.60.1`  | DMZ DHCP relay         |
| DHCP client | Ansible01      | `10.20.50.10` | Automation DHCP client |

## Configured DHCP Networks

The Kea DHCP configuration contains scopes for the following networks:

| Network         | Purpose    | Gateway      |
| --------------- | ---------- | ------------ |
| `10.20.20.0/24` | INFRA      | `10.20.20.1` |
| `10.20.50.0/24` | Automation | `10.20.50.1` |
| `10.20.60.0/24` | DMZ        | `10.20.60.1` |

The DHCP design keeps address management centralized on DNS01 rather than using OPNsense DHCP reservations.

## INFRA DHCP

The INFRA network is:

```text
10.20.20.0/24
```

Gateway:

```text
10.20.20.1
```

The configured DHCP pool is:

```text
10.20.20.100 - 10.20.20.200
```

DNS servers supplied to DHCP clients:

```text
10.20.20.10
10.20.20.11
```

Kea DHCP serves this network directly from DNS01.

## Automation DHCP

The Automation network is:

```text
10.20.50.0/24
```

Gateway:

```text
10.20.50.1
```

The network is served by Kea DHCP on DNS01 through the OPNsense-INFRA DHCP relay.

The traffic path is:

```text
Automation Client
       |
       | DHCP broadcast
       v
OPNsense-INFRA
10.20.50.1
       |
       | DHCP relay
       v
Kea DHCP
DNS01
10.20.20.10
```

### Ansible01

Ansible01 is connected to the Automation network.

Verified address:

```text
10.20.50.10
```

Hostname:

```text
ansible01.linux-aiops.online
```

Verified DHCP-related network parameters include:

```text
Gateway: 10.20.50.1
DNS01:   10.20.20.10
DNS02:   10.20.20.11
```

The Automation DHCP path has been verified through the relay and Kea DHCP service.

## DMZ DHCP

The DMZ network is:

```text
10.20.60.0/24
```

Gateway:

```text
10.20.60.1
```

The DMZ network is configured as a Kea DHCP scope and uses the OPNsense-INFRA DHCP relay to reach DNS01.

The architecture therefore supports DHCP service for future DMZ hosts without requiring a separate DHCP server.

## DHCP Relay

DHCP relay is required because DHCP clients on routed networks cannot normally reach a DHCP server using their original broadcast traffic across Layer-3 boundaries.

OPNsense-INFRA provides the relay function for the routed DHCP networks.

### Automation Relay

```text
10.20.50.0/24
        |
        v
OPNsense-INFRA
10.20.50.1
        |
        | DHCP Relay
        v
DNS01
10.20.20.10
        |
        v
Kea DHCP
```

### DMZ Relay

```text
10.20.60.0/24
        |
        v
OPNsense-INFRA
10.20.60.1
        |
        | DHCP Relay
        v
DNS01
10.20.20.10
        |
        v
Kea DHCP
```

## DHCP and DNS Integration

DHCP address management and authoritative DNS are separate services.

```text
Kea DHCP
   |
   | DHCP lease management
   v
Kea DDNS
   |
   | authenticated DNS update
   v
BIND DNS01
   |
   | authenticated zone transfer
   v
BIND DNS02
```

Kea DDNS is documented separately in:

```text
docs/03-dns/kea-ddns.md
```

## Service

The primary Kea DHCP service runs on DNS01.

Service:

```text
kea-dhcp4-server.service
```

Check the service with:

```bash
sudo systemctl status kea-dhcp4-server.service
```

The service should report an active/running state.

## Configuration Validation

Kea configuration should be validated before applying configuration changes.

The validation procedure should be performed on DNS01 before restarting the DHCP service.

After validation, restart the service only when the configuration is confirmed valid.

```bash
sudo systemctl restart kea-dhcp4-server.service
```

Verify the resulting service state:

```bash
sudo systemctl status kea-dhcp4-server.service
```

## DHCP Verification

### Check the Kea service

On DNS01:

```bash
sudo systemctl status kea-dhcp4-server.service
```

### Check the DHCP lease

For Ansible01, verify:

```text
Address: 10.20.50.10
Gateway: 10.20.50.1
DNS:     10.20.20.10 10.20.20.11
```

### Check the client network state

On Ansible01:

```bash
networkctl status ens33
```

Use the output to confirm the expected network address, gateway, and DNS configuration.

## Verified DHCP State

The current lab has the following verified DHCP state:

| Item                 | Verified State             |
| -------------------- | -------------------------- |
| Kea DHCP server      | DNS01 (`10.20.20.10`)      |
| Automation network   | `10.20.50.0/24`            |
| Automation gateway   | `10.20.50.1`               |
| Ansible01 address    | `10.20.50.10`              |
| DNS01                | `10.20.20.10`              |
| DNS02                | `10.20.20.11`              |
| DHCP relay           | OPNsense-INFRA             |
| Automation DHCP path | Client → relay → DNS01/Kea |

## Troubleshooting

When DHCP fails, troubleshoot from the client toward the DHCP server.

### 1. Check the client interface

```bash
networkctl status ens33
```

Confirm that the interface is connected to the expected Automation network.

### 2. Check the gateway

```bash
ip route
```

Expected Automation gateway:

```text
10.20.50.1
```

### 3. Check Kea

On DNS01:

```bash
sudo systemctl status kea-dhcp4-server.service
```

### 4. Check Kea logs

```bash
sudo journalctl -u kea-dhcp4-server.service --since "15 minutes ago"
```

Look for DHCPDISCOVER, DHCPOFFER, DHCPREQUEST, and DHCPACK activity when testing a client lease.

### 5. Check the relay

Verify that the appropriate OPNsense interface has DHCP relay configured for the routed network.

For Automation:

```text
Client network: 10.20.50.0/24
Relay:           10.20.50.1
DHCP server:     10.20.20.10
```

### 6. Check routing

Confirm that DNS01 is reachable from the relay path.

```bash
ping 10.20.20.10
```

### 7. Check DNS separately

If the client receives an address but hostname resolution fails, troubleshoot DNS independently.

```bash
dig @10.20.20.10 ansible01.linux-aiops.online A +noall +answer
```

DHCP availability and DNS availability should be treated as separate troubleshooting layers.

## Recovery and DR

The DHCP service is centralized on DNS01. Therefore, DNS01 is a critical infrastructure host.

Recovery priorities are:

1. Restore DNS01 network connectivity.
2. Confirm the Kea DHCP service is running.
3. Validate the Kea configuration.
4. Restore the required Kea configuration from the repository or backup.
5. Restart Kea DHCP.
6. Verify DHCP service operation.
7. Verify the OPNsense relay path.
8. Renew a client lease and verify the assigned network parameters.
9. Verify DNS/DDNS operation separately.

The Git repository provides version-controlled documentation and configuration history for infrastructure recovery.

DHCP recovery should preserve the configured network scopes and avoid introducing a second independent DHCP server unless the architecture is intentionally redesigned.

## Operational Standards

The Linux-AIOps DHCP implementation follows these operational principles:

1. DHCP address management is centralized through Kea.
2. OPNsense provides DHCP relay for routed DHCP networks.
3. DHCP scopes are defined centrally on DNS01.
4. OPNsense is not used as the authoritative DHCP server for these networks.
5. DHCP and authoritative DNS responsibilities remain separated.
6. Kea DDNS provides the DHCP-to-DNS integration.
7. DHCP configuration should be validated before service restart.
8. Service state should be checked after configuration changes.
9. DHCP logs should be checked when lease allocation fails.
10. Client, relay, server, and routing layers should be troubleshot separately.
11. Infrastructure configuration should remain version-controlled.
12. Recovery procedures should restore the existing architecture rather than introduce ad-hoc DHCP services.

## Current Operational State

The Linux-AIOps environment has a centralized Kea DHCP architecture on DNS01.

Configured DHCP networks are:

```text
10.20.20.0/24  INFRA
10.20.50.0/24  Automation
10.20.60.0/24  DMZ
```

The Automation DHCP path through OPNsense-INFRA has been established, and Ansible01 has the verified Automation address:

```text
10.20.50.10
```

The DHCP infrastructure integrates with the BIND authoritative DNS architecture through Kea DDNS.
