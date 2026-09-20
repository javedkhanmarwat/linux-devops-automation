# BIND Primary — DNS01

## Role

DNS01 (`10.20.20.10`) is the primary BIND DNS server for the Linux-AIOps internal DNS infrastructure.

Hostname:

`dns01.linux-aiops.online`

## Responsibilities

DNS01 provides:

* Primary authoritative DNS service for `linux-aiops.online`.
* Primary authoritative reverse DNS for `20.20.10.in-addr.arpa`.
* Primary authoritative reverse DNS for `50.20.10.in-addr.arpa`.
* Authenticated zone transfer service for DNS02.
* DNS NOTIFY to DNS02 when authoritative zone data changes.
* Internal DNS resolution for configured internal clients.
* Dynamic DNS update integration with Kea DDNS.

## Authoritative Zones

### Forward Zone

`linux-aiops.online`

Zone file:

`/var/lib/bind/db.linux-aiops.online`

### INFRA Reverse Zone

`20.20.10.in-addr.arpa`

Zone file:

`/var/lib/bind/db.10.20.20`

### Automation Reverse Zone

`50.20.10.in-addr.arpa`

Zone file:

`/var/lib/bind/db.10.20.50`

## Primary/Secondary Relationship

DNS01 is the primary authoritative DNS server.

DNS02 (`10.20.20.11`) is configured as the secondary server and transfers authoritative zone data from DNS01 using the configured TSIG key.

DNS01 sends DNS NOTIFY messages to DNS02 when authoritative zone data changes.

## Dynamic DNS Integration

The internal DNS infrastructure is configured for authorized dynamic DNS updates from the Kea DDNS service.

The Automation reverse zone uses the following update policy:

```text
type master;
update-policy { grant dhcp-dns-key zonesub any; };
```

The configured Kea DDNS service uses the `dhcp-dns-key` authentication key for authorized DNS updates.

## Verified Dynamic DNS Record

The Automation reverse DNS record for Ansible01 is present and available from both authoritative DNS servers.

| Host                           | Address       | PTR record                     |
| ------------------------------ | ------------- | ------------------------------ |
| `ansible01.linux-aiops.online` | `10.20.50.10` | `ansible01.linux-aiops.online` |

Verification:

```bash
dig @10.20.20.10 -x 10.20.50.10 +noall +answer
dig @10.20.20.11 -x 10.20.50.10 +noall +answer
```

Both DNS servers return:

```text
10.50.20.10.in-addr.arpa. 2400 IN PTR ansible01.linux-aiops.online.
```

This confirms the reverse DNS record is available through both the BIND primary and secondary servers.


## Configuration Validation

BIND configuration is validated with:

```bash
sudo named-checkconf
```

Individual zone files are validated with:

```bash
sudo named-checkzone <zone> <zone-file>
```

## Operational Verification

Zone state can be inspected with:

```bash
sudo rndc zonestatus linux-aiops.online
sudo rndc zonestatus 20.20.10.in-addr.arpa
sudo rndc zonestatus 50.20.10.in-addr.arpa
```

Authoritative responses can be tested with:

```bash
dig @10.20.20.10 SOA linux-aiops.online
dig @10.20.20.10 SOA 20.20.10.in-addr.arpa
dig @10.20.20.10 SOA 50.20.10.in-addr.arpa
```

## Verified Primary State

The Automation reverse zone is loaded by BIND as a primary dynamic zone:

* Zone: `50.20.10.in-addr.arpa`
* Zone file: `/var/lib/bind/db.10.20.50`
* Serial: `2026091901`
* Dynamic updates: enabled
* Zone status: primary
* BIND state: active and running

The zone successfully passed BIND configuration and zone validation.

DNS02 successfully transferred the Automation reverse zone from DNS01 using the configured TSIG authentication. The transferred zone serial is `2026091901`.

## Operational Principle

DNS01 is the authoritative source for the internal DNS zones.

DNS configuration changes are validated before BIND is reloaded or restarted.
