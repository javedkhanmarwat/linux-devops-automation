# DNS Verification and Operational Runbook

## Purpose

This runbook provides a practical procedure for verifying the Linux-AIOps internal DNS infrastructure.

It covers BIND primary/secondary operation, forward and reverse DNS, Kea DHCP/DDNS services, and zone synchronization.

## DNS Servers

| Server | Address       | Role                             |
| ------ | ------------- | -------------------------------- |
| DNS01  | `10.20.20.10` | BIND primary, Kea DHCP, Kea DDNS |
| DNS02  | `10.20.20.11` | BIND secondary                   |

Internal DNS domain:

`linux-aiops.online`

Automation network:

`10.20.50.0/24`

Ansible01:

`ansible01.linux-aiops.online` → `10.20.50.10`

---

## 1. Check DNS Services

### DNS01

```bash
sudo systemctl status bind9
sudo systemctl status kea-dhcp4-server.service
sudo systemctl status kea-dhcp-ddns-server.service
```

On systems using the `named` service:

```bash
sudo systemctl status named
```

### DNS02

```bash
sudo systemctl status named
```

All required services should show an active/running state.

---

## 2. Validate BIND Configuration

Run on DNS01 and DNS02:

```bash
sudo named-checkconf
```

Validate configured zones:

```bash
sudo named-checkconf -z /etc/named.conf
```

For individual zone files:

```bash
sudo named-checkzone <zone> <zone-file>
```

These checks should pass before applying BIND configuration changes.

---

## 3. Verify Forward DNS

Query the authoritative primary:

```bash
dig @10.20.20.10 ansible01.linux-aiops.online A +noall +answer
```

Expected record:

```text
ansible01.linux-aiops.online. 2400 IN A 10.20.50.10
```

This confirms the forward DNS record on DNS01.

---

## 4. Verify Reverse DNS

Query DNS01:

```bash
dig @10.20.20.10 -x 10.20.50.10 +noall +answer
```

Query DNS02:

```bash
dig @10.20.20.11 -x 10.20.50.10 +noall +answer
```

Expected response:

```text
10.50.20.10.in-addr.arpa. 2400 IN PTR ansible01.linux-aiops.online.
```

This verifies reverse DNS through both authoritative servers.

---

## 5. Verify Authoritative SOA Records

DNS01:

```bash
dig @10.20.20.10 SOA linux-aiops.online +noall +answer
```

DNS02:

```bash
dig @10.20.20.11 SOA linux-aiops.online +noall +answer
```

For the Automation reverse zone:

```bash
dig @10.20.20.10 SOA 50.20.10.in-addr.arpa +noall +answer
dig @10.20.20.11 SOA 50.20.10.in-addr.arpa +noall +answer
```

Compare the SOA serial returned by the primary and secondary.

Matching serials indicate that the secondary has the current transferred zone version.

---

## 6. Verify Secondary Zone State

On DNS01:

```bash
sudo rndc zonestatus 50.20.10.in-addr.arpa
```

The zone should show:

```text
primary
```

On DNS02:

```bash
sudo rndc zonestatus 50.20.10.in-addr.arpa
```

The zone should show:

```text
secondary
```

The secondary should identify DNS01 (`10.20.20.10`) as its master.

---

## 7. Verify DNS Zone Transfer

Check the secondary zone state:

```bash
sudo rndc zonestatus 50.20.10.in-addr.arpa
```

Confirm:

* Zone name is correct.
* DNS01 is the master.
* DNS02 is the secondary.
* SOA serial is current.
* The secondary zone file is present.

Automation reverse zone:

```text
DNS01
/var/lib/bind/db.10.20.50

        |
        | Authenticated zone transfer
        v

DNS02
/var/named/slaves/db.10.20.50
```

Zone transfer authentication uses:

```text
master-slave-key
```

---

## 8. Verify Kea DHCP

On DNS01:

```bash
sudo systemctl status kea-dhcp4-server.service
```

Check the current DHCP lease information:

```bash
networkctl status ens33
```

For Ansible01, verify:

```text
Address: 10.20.50.10
Gateway: 10.20.50.1
DNS: 10.20.20.10 10.20.20.11
```

The Automation network receives DHCP through the OPNsense relay.

---

## 9. Verify Kea DDNS

On DNS01:

```bash
sudo systemctl status kea-dhcp-ddns-server.service
```

The service should be active/running.

The DDNS architecture is:

```text
DHCP Client
     |
     v
OPNsense DHCP Relay
     |
     v
Kea DHCP — DNS01
     |
     v
Kea DDNS
     |
     v
BIND Primary — DNS01
     |
     | Authenticated zone transfer
     v
BIND Secondary — DNS02
```

---

## 10. End-to-End DNS Verification

For Ansible01, perform the following sequence:

### Forward lookup

```bash
dig @10.20.20.10 ansible01.linux-aiops.online A +noall +answer
```

### Reverse lookup against DNS01

```bash
dig @10.20.20.10 -x 10.20.50.10 +noall +answer
```

### Reverse lookup against DNS02

```bash
dig @10.20.20.11 -x 10.20.50.10 +noall +answer
```

### SOA comparison

```bash
dig @10.20.20.10 SOA 50.20.10.in-addr.arpa +noall +answer
dig @10.20.20.11 SOA 50.20.10.in-addr.arpa +noall +answer
```

This provides a compact end-to-end check of:

```text
Client address
     ↓
DHCP
     ↓
DNS record
     ↓
Primary DNS
     ↓
Zone transfer
     ↓
Secondary DNS
```

---

## 11. Troubleshooting Sequence

When DNS problems occur, troubleshoot from the service layer outward.

### Step 1 — Check services

```bash
sudo systemctl status bind9
sudo systemctl status kea-dhcp4-server.service
sudo systemctl status kea-dhcp-ddns-server.service
```

### Step 2 — Validate BIND

```bash
sudo named-checkconf
sudo named-checkconf -z /etc/named.conf
```

### Step 3 — Check zone state

```bash
sudo rndc zonestatus linux-aiops.online
sudo rndc zonestatus 50.20.10.in-addr.arpa
```

### Step 4 — Query DNS01 directly

```bash
dig @10.20.20.10 ansible01.linux-aiops.online A +noall +answer
```

### Step 5 — Query DNS02 directly

```bash
dig @10.20.20.11 -x 10.20.50.10 +noall +answer
```

### Step 6 — Compare SOA serials

```bash
dig @10.20.20.10 SOA 50.20.10.in-addr.arpa +noall +answer
dig @10.20.20.11 SOA 50.20.10.in-addr.arpa +noall +answer
```

This identifies whether the issue is primarily:

* DNS service availability
* BIND configuration
* Zone loading
* DNS record availability
* Primary/secondary synchronization
* DHCP/DDNS service operation

---

## Operational Standard

DNS changes should be validated before service reloads or restarts.

The authoritative servers should be queried directly when troubleshooting so that recursive caching does not hide the actual state of the DNS infrastructure.

The primary/secondary SOA serial should be compared when validating zone synchronization.

This runbook is designed to provide a repeatable operational verification procedure for the Linux-AIOps DNS infrastructure.
