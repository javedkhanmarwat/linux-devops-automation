# BIND Secondary — DNS02

## Role

DNS02 (`10.20.20.11`) is the secondary BIND DNS server for the Linux-AIOps internal DNS infrastructure.

Hostname:

`dns02.linux-aiops.online`

## Responsibilities

DNS02 provides:

* Secondary authoritative DNS service for `linux-aiops.online`.
* Secondary authoritative DNS service for `20.20.10.in-addr.arpa`.
* Secondary authoritative DNS service for `50.20.10.in-addr.arpa`.
* Authenticated zone transfer from DNS01.
* Redundant authoritative DNS service for internal clients.

## Secondary Zones

DNS02 receives authoritative zone data from DNS01 (`10.20.20.10`).

### Forward Zone

`linux-aiops.online`

### INFRA Reverse Zone

`20.20.10.in-addr.arpa`

### Automation Reverse Zone

`50.20.10.in-addr.arpa`

The Automation reverse zone is stored locally as:

```text
/var/named/slaves/db.10.20.50
```

## Primary/Secondary Relationship

DNS01 (`10.20.20.10`) is the primary authoritative server.

DNS02 (`10.20.20.11`) is configured as the secondary.

Zone transfers are authenticated using the configured TSIG key:

```text
master-slave-key
```

DNS01 sends DNS NOTIFY messages to DNS02 when authoritative zone data changes.

DNS02 refreshes its secondary zone data from DNS01 according to the configured BIND secondary-zone parameters.

## Zone Transfer Verification

The Automation reverse zone was successfully transferred from DNS01 to DNS02.

Verified zone:

```text
50.20.10.in-addr.arpa
```

Transferred serial:

```text
2026091901
```

The transfer uses TSIG authentication with `master-slave-key`.

The secondary zone is loaded from:

```text
/var/named/slaves/db.10.20.50
```

## DNS Service Verification

BIND configuration is validated with:

```bash
sudo named-checkconf
```

The complete configuration and configured zones can be validated with:

```bash
sudo named-checkconf -z /etc/named.conf
```

Secondary zone state can be inspected with:

```bash
sudo rndc zonestatus 50.20.10.in-addr.arpa
```

Authoritative SOA responses can be tested with:

```bash
dig @10.20.20.11 SOA linux-aiops.online
dig @10.20.20.11 SOA 20.20.10.in-addr.arpa
dig @10.20.20.11 SOA 50.20.10.in-addr.arpa
```

## Verified Secondary State

The Automation reverse zone is loaded by DNS02 as a secondary zone:

* Zone: `50.20.10.in-addr.arpa`
* Zone file: `/var/named/slaves/db.10.20.50`
* Serial: `2026091901`
* Zone status: secondary
* Master: `10.20.20.10`
* Transfer authentication: `master-slave-key`

The zone transfer from DNS01 completed successfully and the transferred zone was loaded by DNS02.

## Verified Reverse DNS

The Automation reverse DNS record for Ansible01 is available from DNS02.

Host:

```text
ansible01.linux-aiops.online
```

Address:

```text
10.20.50.10
```

PTR verification:

```bash
dig @10.20.20.11 -x 10.20.50.10 +noall +answer
```

Verified authoritative response:

```text
10.50.20.10.in-addr.arpa. 2400 IN PTR ansible01.linux-aiops.online.
```

## Operational Principle

DNS02 maintains a synchronized secondary copy of the authoritative DNS zones hosted by DNS01.

The secondary service provides redundant authoritative DNS availability while keeping DNS01 as the primary source for zone changes.
