# DNS Documentation

## Purpose

This section documents the internal and external DNS architecture used by the Linux-AIOps practice environment.

The design separates public DNS from internal authoritative DNS while providing redundant internal name resolution through a BIND primary/secondary architecture.

## DNS Architecture

The lab uses the following DNS roles:

* **Cloudflare** — public/external authoritative DNS for `linux-aiops.online`.
* **DNS01** — internal BIND primary server.
* **DNS02** — internal BIND secondary server.
* **Kea DHCP** — provides DHCP services for the lab networks and integrates with the internal DNS architecture.

Public DNS and internal DNS are deliberately separated.

```text
                              INTERNET
                                  |
                                  v
                         +----------------+
                         |   Cloudflare   |
                         |  Public DNS    |
                         +----------------+
                                  |
                       Public DNS records
                                  |
                         linux-aiops.online
                                  |
                    +-------------+-------------+
                    |                           |
             External clients            Internal clients
                                             |
                              +--------------+--------------+
                              |                             |
                       10.20.20.0/24                  10.20.50.0/24
                              |                             |
                              +--------------+--------------+
                                             |
                              +--------------+--------------+
                              |                             |
                       +-------------+               +-------------+
                       |    DNS01    |               |    DNS02    |
                       | 10.20.20.10 |               | 10.20.20.11 |
                       | BIND Primary|               | BIND Secondary|
                       +------+------+               +------+------+
                              |                             |
                              +------ AXFR/NOTIFY ----------+
```

## Internal DNS

DNS01 and DNS02 provide redundant internal authoritative DNS service.

### DNS01

| Attribute     | Value                                            |
| ------------- | ------------------------------------------------ |
| Hostname      | `dns01.linux-aiops.online`                       |
| Address       | `10.20.20.10`                                    |
| DNS role      | BIND primary                                     |
| Forward zone  | `linux-aiops.online`                             |
| Reverse zones | `20.20.10.in-addr.arpa`, `50.20.10.in-addr.arpa` |

### DNS02

| Attribute     | Value                                            |
| ------------- | ------------------------------------------------ |
| Hostname      | `dns02.linux-aiops.online`                       |
| Address       | `10.20.20.11`                                    |
| DNS role      | BIND secondary                                   |
| Forward zone  | `linux-aiops.online`                             |
| Reverse zones | `20.20.10.in-addr.arpa`, `50.20.10.in-addr.arpa` |

## Zone Replication

DNS01 is authoritative for the internal zones.

DNS02 receives zone data from DNS01 using authenticated zone transfer. DNS01 also sends DNS NOTIFY messages to DNS02 when zone data changes.

The primary/secondary model provides DNS redundancy while keeping authoritative zone management centralized on DNS01.

## Reverse DNS

Reverse DNS is implemented separately for each routed IPv4 subnet.

| Network         | Reverse zone            |
| --------------- | ----------------------- |
| `10.20.20.0/24` | `20.20.10.in-addr.arpa` |
| `10.20.50.0/24` | `50.20.10.in-addr.arpa` |

The Automation reverse zone is authoritative on DNS01 and configured as a secondary zone on DNS02.

## DNS Resolution Model

Internal systems use DNS01 and DNS02 as their DNS resolvers.

The Automation network uses the same internal DNS infrastructure:

```text
Ansible01
10.20.50.10
     |
     +---- DNS01 10.20.20.10
     |
     +---- DNS02 10.20.20.11
```

DNS queries for internal authoritative zones are answered by the internal BIND infrastructure.

External/public DNS remains under the Cloudflare-managed public DNS architecture.

## Operational Principles

The DNS implementation follows these principles:

1. Public and internal DNS responsibilities are separated.
2. DNS01 is the authoritative primary for internal zones.
3. DNS02 provides secondary authoritative service.
4. Zone transfers are authenticated.
5. DNS NOTIFY is used to propagate zone changes promptly.
6. Forward and reverse DNS zones are maintained independently.
7. Internal clients use the redundant DNS01/DNS02 resolver pair.
8. DNS configuration is validated before service reloads or restarts.
9. Zone state and authoritative responses are verified using standard DNS tooling such as `dig` and BIND `rndc`.

## Verification Standard

A DNS change is considered production-ready for this lab only after:

* BIND configuration validation succeeds.
* The affected zone passes `named-checkzone`.
* The zone loads successfully.
* The authoritative server returns the expected SOA/NS records.
* The secondary successfully transfers the zone where applicable.
* Client-side DNS queries return the expected records.

This documentation represents the implemented architecture and verified operational state of the Linux-AIOps DNS infrastructure.
