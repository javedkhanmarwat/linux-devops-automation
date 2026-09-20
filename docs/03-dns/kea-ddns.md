# Kea DHCP and Dynamic DNS — DDNS Integration

## Overview

The Linux-AIOps lab uses ISC Kea DHCP and Kea DHCP Dynamic DNS (DDNS) to provide centralized DHCP services and integrate DHCP-managed host information with the internal BIND DNS infrastructure.

The architecture separates DHCP address management, dynamic DNS update processing, and authoritative DNS service:

```text
                         +----------------------+
                         |        Kea DHCP      |
                         |       DNS01          |
                         |    10.20.20.10       |
                         +----------+-----------+
                                    |
                                    | DDNS integration
                                    v
                         +----------------------+
                         |      Kea DDNS        |
                         |        D2            |
                         |       DNS01          |
                         +----------+-----------+
                                    |
                         Authenticated DNS update
                                    |
                                    v
                         +----------------------+
                         |      BIND DNS01      |
                         |   Primary Authority  |
                         |    10.20.20.10       |
                         +----------+-----------+
                                    |
                              Authenticated
                              zone transfer
                                    |
                                    v
                         +----------------------+
                         |      BIND DNS02      |
                         |  Secondary Authority |
                         |    10.20.20.11        |
                         +----------------------+
```

## Components

| Component  | Host           | Address       | Role                           |
| ---------- | -------------- | ------------- | ------------------------------ |
| Kea DHCPv4 | DNS01          | `10.20.20.10` | DHCP service                   |
| Kea DDNS   | DNS01          | `10.20.20.10` | Dynamic DNS update service     |
| BIND       | DNS01          | `10.20.20.10` | Primary authoritative DNS      |
| BIND       | DNS02          | `10.20.20.11` | Secondary authoritative DNS    |
| DHCP Relay | OPNsense-INFRA | `10.20.50.1`  | Relays Automation DHCP traffic |
| Ansible01  | Ansible01      | `10.20.50.10` | DHCP-managed client            |

## DHCP Architecture

Kea DHCP provides centralized DHCP services for the lab networks.

Configured DHCP networks include:

| Network         | Purpose    |
| --------------- | ---------- |
| `10.20.20.0/24` | INFRA      |
| `10.20.50.0/24` | Automation |
| `10.20.60.0/24` | DMZ        |

The Automation and DMZ networks use DHCP relay through OPNsense-INFRA to reach the Kea DHCP service on DNS01.

For the Automation network:

```text
Ansible01
10.20.50.10
      |
      | DHCP
      v
OPNsense-INFRA
10.20.50.1
      |
      | DHCP Relay
      v
Kea DHCP
10.20.20.10
```

## Kea DDNS

Kea DDNS, also known as D2, runs on DNS01 and provides the configured dynamic DNS update service.

The DDNS service is integrated with the internal BIND authoritative DNS infrastructure.

The integration uses authenticated DNS updates for the configured internal DNS zones.

## DNS Update Authentication

Dynamic DNS update authorization uses the configured TSIG key:

```text
dhcp-dns-key
```

The Automation reverse zone on DNS01 uses the corresponding BIND update policy:

```text
type master;
update-policy { grant dhcp-dns-key zonesub any; };
```

This authorizes the configured Kea DDNS service to submit dynamic updates to the zone.

## DNS Zones

The Kea DDNS integration is configured with the internal BIND DNS architecture.

### Forward Zone

```text
linux-aiops.online
```

Primary server:

```text
10.20.20.10
```

### Automation Reverse Zone

```text
50.20.10.in-addr.arpa
```

Primary server:

```text
10.20.20.10
```

Secondary server:

```text
10.20.20.11
```

## Verified DHCP Lease

Ansible01 is a DHCP-managed host on the Automation network.

Verified lease information:

| Attribute      | Value                          |
| -------------- | ------------------------------ |
| Hostname       | `ansible01.linux-aiops.online` |
| Address        | `10.20.50.10`                  |
| Network        | `10.20.50.0/24`                |
| DHCP server    | `10.20.20.10`                  |
| Gateway        | `10.20.50.1`                   |
| DNS01          | `10.20.20.10`                  |
| DNS02          | `10.20.20.11`                  |
| Lease lifetime | 2 hours                        |

The DHCP client identifier corresponds to the Ansible01 network interface identity.

## Verified Forward DNS Record

The forward DNS record for Ansible01 is present on DNS01:

```text
ansible01.linux-aiops.online. 2400 IN A 10.20.50.10
```

Verification:

```bash
dig @10.20.20.10 ansible01.linux-aiops.online A +noall +answer
```

Verified result:

```text
ansible01.linux-aiops.online. 2400 IN A 10.20.50.10
```

## Verified Reverse DNS Record

The corresponding reverse DNS record is present on both authoritative DNS servers.

Verification against DNS01:

```bash
dig @10.20.20.10 -x 10.20.50.10 +noall +answer
```

Verification against DNS02:

```bash
dig @10.20.20.11 -x 10.20.50.10 +noall +answer
```

Verified result:

```text
10.50.20.10.in-addr.arpa. 2400 IN PTR ansible01.linux-aiops.online.
```

## BIND Integration

DNS01 provides the primary authoritative DNS service for the dynamic zones.

The Automation reverse zone uses the following configuration:

```text
zone "50.20.10.in-addr.arpa" {
    type master;
    file "/var/lib/bind/db.10.20.50";
    update-policy { grant dhcp-dns-key zonesub any; };
    allow-transfer { key "master-slave-key"; };
    also-notify { 10.20.20.11; };
};
```

DNS02 is configured as the secondary:

```text
zone "50.20.10.in-addr.arpa" {
    type slave;
    masters { 10.20.20.10 key "master-slave-key"; };
    file "slaves/db.10.20.50";
};
```

This architecture separates:

* DHCP address management
* Dynamic DNS update authorization
* Primary authoritative DNS
* Secondary authoritative DNS

## Zone Replication

DNS02 receives the Automation reverse zone from DNS01 through authenticated zone transfer.

Verified transfer state:

| Attribute           | Value                           |
| ------------------- | ------------------------------- |
| Zone                | `50.20.10.in-addr.arpa`         |
| Serial              | `2026091901`                    |
| Master              | `10.20.20.10`                   |
| Secondary           | `10.20.20.11`                   |
| TSIG key            | `master-slave-key`              |
| Secondary zone file | `/var/named/slaves/db.10.20.50` |

The zone transfer completed successfully and the transferred zone was loaded by DNS02.

## Service Verification

Kea DHCP service:

```bash
sudo systemctl status kea-dhcp4-server.service
```

Kea DDNS service:

```bash
sudo systemctl status kea-dhcp-ddns-server.service
```

BIND service:

```bash
sudo systemctl status bind9
```

or:

```bash
sudo systemctl status named
```

## BIND Configuration Verification

BIND configuration:

```bash
sudo named-checkconf
```

Configured zones:

```bash
sudo named-checkconf -z /etc/named.conf
```

Individual zone validation:

```bash
sudo named-checkzone <zone> <zone-file>
```

## Operational DNS Verification

Forward lookup:

```bash
dig @10.20.20.10 ansible01.linux-aiops.online A +noall +answer
```

Reverse lookup through DNS01:

```bash
dig @10.20.20.10 -x 10.20.50.10 +noall +answer
```

Reverse lookup through DNS02:

```bash
dig @10.20.20.11 -x 10.20.50.10 +noall +answer
```

Secondary zone state:

```bash
sudo rndc zonestatus 50.20.10.in-addr.arpa
```

## Operational Design Principles

The Kea and DNS implementation follows these principles:

1. DHCP address management is centralized through Kea.
2. DHCP relay is used for routed DHCP networks.
3. Kea DDNS provides the configured dynamic DNS update service.
4. Authoritative DNS is provided by BIND.
5. Dynamic DNS updates use authenticated authorization.
6. DNS01 is the primary authoritative DNS server.
7. DNS02 provides secondary authoritative DNS service.
8. Zone transfers use TSIG authentication.
9. DNS NOTIFY is used to accelerate secondary zone synchronization.
10. Forward and reverse DNS are provided through the internal authoritative DNS architecture.
11. BIND configuration and zone state are validated using standard tooling.
12. DNS records are verified directly against the authoritative DNS servers.

## Verified Integration State

The Linux-AIOps environment has a configured and operational Kea DHCP, Kea DDNS, and BIND DNS architecture.

Ansible01 (`ansible01.linux-aiops.online`) has the verified DHCP address `10.20.50.10`.

The corresponding forward DNS record is present on DNS01, and the reverse DNS record is present on both DNS01 and DNS02.

The Automation reverse zone is replicated from DNS01 to DNS02 through authenticated zone transfer.
