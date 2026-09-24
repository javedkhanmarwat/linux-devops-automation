# 08.4 — Host Firewall Hardening

## Purpose

This document defines the Linux host firewall security baseline for the Linux-AIOps lab.

The host firewall provides a security boundary directly on each Linux server. It complements, but does not replace, the existing OPNsense firewall and network segmentation.

The objective is to ensure that a Linux server accepts only the network traffic required for its role.

This document covers:

* host-based firewall architecture
* relationship with OPNsense
* default-deny principles
* inbound and outbound policy
* SSH protection
* DNS and DHCP dependencies
* Ansible connectivity
* RHEL-family firewall implementation
* Debian-family firewall implementation
* firewalld
* nftables
* UFW
* rule ordering
* zones and interfaces
* logging
* safe implementation
* validation
* troubleshooting
* recovery
* Ansible implications
* interview scenarios

This document defines the **target baseline**. It does not claim that the controls have already been implemented on every lab host.

---

# 1. Host Firewall Security Objectives

The Linux host firewall should provide the following controls:

1. Block unnecessary inbound traffic.
2. Allow only required services.
3. Restrict administrative access to approved management sources.
4. Protect infrastructure services if upstream network controls fail.
5. Preserve required DNS, DHCP, DDNS, SSH, and Ansible operation.
6. Provide auditable and understandable rules.
7. Avoid accidental administrative lockout.
8. Keep firewall configuration reproducible.

The security model is:

```text
Network segmentation
        |
        v
OPNsense firewall
        |
        v
Linux host firewall
        |
        v
Application/service
```

Each layer has a different responsibility.

---

# 2. Current Lab Firewall Architecture

The Linux-AIOps environment already uses network segmentation through OPNsense.

The relevant networks are:

| Network    | Purpose                 |      Gateway |
| ---------- | ----------------------- | -----------: |
| INFRA      | Infrastructure services | `10.20.20.1` |
| Automation | Ansible automation      | `10.20.50.1` |
| DMZ        | DMZ services            | `10.20.60.1` |

Important infrastructure hosts include:

| Host      |       Address | Primary role       |
| --------- | ------------: | ------------------ |
| DNS01     | `10.20.20.10` | BIND + Kea + DDNS  |
| DNS02     | `10.20.20.11` | BIND + Kea         |
| Ansible01 | `10.20.50.10` | Ansible controller |

The host firewall must be designed around the actual role of each system.

---

# 3. OPNsense vs Linux Host Firewall

These are separate security controls.

## OPNsense

OPNsense controls traffic between network segments and through the network perimeter.

Examples:

```text
INFRA
  |
  v
OPNsense
  |
  +---- Automation
  |
  +---- DMZ
  |
  +---- Management/WireGuard
```

## Linux host firewall

The Linux firewall controls traffic arriving at an individual server.

Example:

```text
OPNsense
   |
   v
DNS01
   |
   v
Host firewall
   |
   v
BIND / Kea / DDNS
```

A permitted packet at OPNsense does not automatically mean the Linux host should accept it.

---

# 4. Defense in Depth

A secure architecture should not rely on one firewall.

For example:

```text
Client
  |
  v
Network firewall
  |
  v
Routing
  |
  v
Linux host firewall
  |
  v
Listening service
```

If a network rule is accidentally broadened, the host firewall provides another security boundary.

If the host firewall is misconfigured, the upstream network firewall still provides another layer.

This is defense in depth.

---

# 5. Host Firewall Scope

The host firewall should answer one question:

> Which traffic does this particular Linux host actually need?

Do not begin by allowing entire networks without identifying the services.

For example, DNS01 may need:

* DNS queries
* DNS zone transfers
* DHCP traffic
* DDNS communication
* SSH administration
* Ansible management

Ansible01 may need:

* SSH administration
* outbound access required by automation
* DNS
* other explicitly required management services

The exact policy must be derived from the services actually running on each host.

---

# 6. Default-Deny Principle

The preferred inbound security model is:

```text
Default
  |
  v
DROP/REJECT unnecessary inbound traffic
  |
  +---- allow SSH from management sources
  |
  +---- allow DNS from approved clients
  |
  +---- allow DHCP where required
  |
  +---- allow required infrastructure services
  |
  +---- allow monitoring where required
```

The important principle is:

> Allow required traffic explicitly rather than allowing everything and trying to identify unwanted traffic later.

---

# 7. Inbound vs Outbound Policy

Host firewall policies normally control both inbound and outbound traffic.

## Inbound

Inbound traffic should be restricted to required services.

Examples:

```text
TCP/22
UDP/53
TCP/53
UDP/67
TCP/953
```

Only ports actually required by the host should be allowed.

The list above is illustrative, not a universal rule set.

---

## Outbound

Outbound traffic should be evaluated separately.

A common server baseline is:

```text
Inbound:
    restricted

Outbound:
    permitted by default
    unless stronger egress control is required
```

Strict outbound filtering can improve security but can also break:

* DNS resolution
* package updates
* NTP
* monitoring
* Ansible
* repository access
* application dependencies

Therefore outbound restrictions must be based on known requirements.

---

# 8. Stateful Firewall Behavior

Modern Linux firewall frameworks are normally stateful.

The basic model is:

```text
Client
   |
   | New connection
   v
Server
   |
   | Accepted
   v
Established connection
   |
   v
Return traffic
```

Established and related traffic should normally be handled by the firewall's connection-tracking mechanism.

This avoids having to create separate rules for every return packet.

---

# 9. SSH Firewall Requirement

SSH is a critical administrative dependency.

The host firewall should permit SSH only from required administrative sources where practical.

The policy should look conceptually like:

```text
Management source
      |
      | TCP/22
      v
Linux host
```

rather than:

```text
Any source
      |
      | TCP/22
      v
Linux host
```

The exact source network must be determined from the actual management architecture.

Do not invent a source network merely to create a firewall rule.

---

# 10. SSH Lockout Prevention

SSH firewall changes are high risk.

Before modifying the firewall:

```text
1. Confirm current SSH session.
2. Open a second SSH session.
3. Confirm console/recovery access.
4. Identify the current firewall implementation.
5. Record the existing rules.
6. Add required allow rules first.
7. Validate.
8. Test a new SSH connection.
9. Only then apply restrictive defaults.
```

Never apply a default-deny firewall policy remotely without first confirming that the required management traffic is allowed.

---

# 11. Identify the Firewall Implementation

Do not assume every Linux distribution uses the same firewall management tool.

First inspect the system.

Useful commands:

```bash
sudo systemctl list-unit-files | grep -E 'firewalld|ufw|nftables'
```

Also check:

```bash
sudo firewall-cmd --state
```

if `firewalld` is installed.

For UFW:

```bash
sudo ufw status verbose
```

For nftables:

```bash
sudo nft list ruleset
```

The command that succeeds indicates which implementation requires further investigation.

Do not enable a second firewall framework without understanding what is already managing the host firewall.

---

# 12. RHEL Family — firewalld

RHEL-family systems commonly use `firewalld`.

Examples include:

* RHEL
* Rocky Linux
* AlmaLinux
* CentOS Stream

Check service state:

```bash
sudo systemctl status firewalld
```

Check runtime state:

```bash
sudo firewall-cmd --state
```

List active zones:

```bash
sudo firewall-cmd --get-active-zones
```

List current configuration:

```bash
sudo firewall-cmd --list-all
```

These commands are for inspection and should be used before making changes.

---

# 13. firewalld Zones

firewalld uses zones to apply different trust policies to interfaces and sources.

Typical concepts include:

```text
trusted
internal
external
public
```

The actual zone assignment must be inspected.

Use:

```bash
sudo firewall-cmd --get-active-zones
```

Then inspect a specific zone:

```bash
sudo firewall-cmd --zone=<zone> --list-all
```

Do not assign an interface to a highly trusted zone merely to make connectivity work.

The zone should reflect the intended security boundary.

---

# 14. firewalld Runtime vs Permanent Configuration

firewalld separates runtime configuration from permanent configuration.

A change may exist only in the current runtime state unless it is made permanent.

Therefore administrators must understand the distinction between:

```text
Runtime configuration
```

and:

```text
Permanent configuration
```

Inspect both when validating a change.

Examples:

```bash
sudo firewall-cmd --zone=<zone> --list-all
```

and:

```bash
sudo firewall-cmd --zone=<zone> --permanent --list-all
```

A firewall that works now but loses the rule after reload or reboot is not operationally complete.

---

# 15. firewalld Service-Based Rules

firewalld can allow services rather than manually defining ports.

Example:

```bash
sudo firewall-cmd --zone=<zone> --add-service=ssh
```

For a permanent configuration:

```bash
sudo firewall-cmd --zone=<zone> --permanent --add-service=ssh
```

The exact service definition should be inspected before relying on it.

Service-based rules are useful when the distribution provides an accurate service definition.

---

# 16. firewalld Port-Based Rules

Specific ports can also be allowed.

Example:

```bash
sudo firewall-cmd --zone=<zone> --add-port=<port>/<protocol>
```

For permanent configuration:

```bash
sudo firewall-cmd --zone=<zone> --permanent --add-port=<port>/<protocol>
```

Do not use port rules simply because a port appears in a generic hardening guide.

First establish:

```text
Which application?
Which protocol?
Which source?
Which destination?
Why is it required?
```

---

# 17. firewalld Source Restrictions

For administrative services such as SSH, source restrictions can provide stronger control.

Conceptually:

```text
Approved management source
        |
        | TCP/22
        v
Host
```

rather than allowing TCP/22 from every source.

The exact implementation should be designed against the current management topology.

---

# 18. RHEL Family — nftables

nftables is the modern Linux packet-filtering framework.

firewalld may use nftables as its backend.

Therefore:

```text
firewalld
    |
    v
nftables
    |
    v
Linux networking stack
```

may be the actual architecture.

Do not assume that seeing nftables rules means firewalld is not involved.

First determine which component owns the configuration.

Inspect:

```bash
sudo nft list ruleset
```

If firewalld is active, avoid independently modifying nftables rules unless the management architecture explicitly requires it.

---

# 19. Debian Family — UFW

Ubuntu commonly provides UFW as a simplified firewall management interface.

Check:

```bash
sudo ufw status verbose
```

If UFW is being used, its configuration should be managed through UFW rather than directly modifying underlying nftables rules without a clear reason.

Example inspection:

```bash
sudo ufw status numbered
```

---

# 20. UFW Default Policy

A common host firewall model is:

```text
incoming: deny
outgoing: allow
```

This is a policy decision, not an automatic requirement.

Before applying it, identify required services.

Example inspection:

```bash
sudo ufw status verbose
```

Do not enable a default-deny policy before allowing the required management access.

---

# 21. UFW SSH Protection

A safe conceptual order is:

```text
1. Allow required SSH source
2. Verify rule
3. Verify current SSH access
4. Apply default policy
5. Enable/reload firewall
6. Test a new connection
```

Do not begin with:

```bash
sudo ufw enable
```

on a remote system without first understanding its current rules.

---

# 22. Debian Family — nftables

Debian can also use nftables directly.

Inspect:

```bash
sudo nft list ruleset
```

Check service state:

```bash
sudo systemctl status nftables
```

If nftables is directly managed, the rule set should be treated as infrastructure configuration.

Rules should be:

* documented
* version-controlled where appropriate
* validated before deployment
* backed up
* recoverable

---

# 23. Do Not Run Multiple Firewall Managers Blindly

A common operational mistake is enabling multiple firewall management systems without understanding their interaction.

For example:

```text
firewalld
   +
ufw
   +
direct nftables
```

can create confusing or conflicting policy ownership.

The correct question is:

> Which component is the authoritative firewall configuration manager on this host?

Identify that first.

---

# 24. DNS01 Host Firewall Requirements

DNS01 provides multiple infrastructure services.

Its firewall policy must account for the actual services configured on the host.

Potential dependencies include:

```text
DNS queries
DNS zone transfers
DHCP
DHCP relay traffic
DDNS
SSH
Ansible administration
```

The actual ports and sources must be derived from the deployed BIND, Kea, DDNS, and management configuration.

Do not open an entire protocol range merely because one component uses a particular port.

---

# 25. DNS02 Host Firewall Requirements

DNS02 provides DNS and DHCP-related infrastructure services.

Its firewall policy must preserve:

* DNS service
* required BIND replication/zone-transfer traffic
* DHCP traffic
* SSH administration
* Ansible management
* required monitoring or operational services

Again, the exact ports and sources must be verified against the actual deployment.

---

# 26. DNS Security and Host Firewall

BIND normally requires both UDP and TCP DNS.

Therefore, if DNS service is intentionally exposed to a client network, the host firewall must account for:

```text
UDP/53
TCP/53
```

TCP is important for DNS operations such as larger responses and zone transfers.

The firewall should not permit DNS from arbitrary networks unless the architecture requires it.

---

# 27. BIND Zone Transfer Consideration

Zone transfers are different from normal DNS queries.

If DNS01 and DNS02 exchange zone data, the firewall policy should restrict transfer traffic to the authorized DNS peer.

Conceptually:

```text
DNS01
  |
  | zone transfer
  v
DNS02
```

The rule should not allow unrestricted zone-transfer traffic from arbitrary clients.

The exact port and transport must be verified against the current BIND configuration.

---

# 28. DHCP Firewall Consideration

DHCP is different from ordinary client/server TCP applications.

DHCP uses UDP and relies on broadcast or relay behavior depending on network design.

The Linux host firewall must therefore be evaluated together with:

```text
Client
   |
   v
DHCP relay
   |
   v
Kea
```

For the Linux-AIOps architecture, Kea is authoritative for DHCP.

Do not replace the Kea design with OPNsense DHCP rules or reservations.

The host firewall must permit the traffic required by the existing Kea and relay architecture.

---

# 29. DDNS Firewall Consideration

Kea DDNS communication must be distinguished from normal DNS client traffic.

The current architecture includes the Kea DHCP DDNS service on DNS01.

Its control interface and DHCP-to-DDNS communication must not be exposed unnecessarily.

Local control interfaces should remain local where the service is designed for localhost communication.

For example, a service bound to:

```text
127.0.0.1
```

does not require a firewall rule permitting remote access to that interface.

---

# 30. Ansible01 Host Firewall Requirements

Ansible01 is the Ansible controller on:

```text
10.20.50.10
```

Its host firewall should permit the traffic actually required for:

* administrative SSH
* outbound Ansible connections
* DNS resolution
* package management where required
* Git/repository access where required
* monitoring if configured

Ansible's normal SSH connections are outbound from Ansible01.

Therefore, an inbound rule allowing SSH to Ansible01 is not automatically required for Ansible to manage other hosts.

However, administrators may still need inbound SSH access to Ansible01.

That access must be explicitly considered.

---

# 31. Ansible and Host Firewall Changes

Firewall hardening can break automation even when SSH configuration is correct.

For example:

```text
Ansible01
   |
   | TCP/22
   v
DNS01
```

requires the destination host firewall to permit the connection.

If the rule is missing:

```text
Ansible
   |
   X
Host firewall
```

Ansible will fail before authentication is reached.

Therefore, firewall troubleshooting must distinguish:

```text
Network
Firewall
SSH
Authentication
Ansible
```

---

# 32. Firewall Rule Design

Every rule should have a clear purpose.

A useful design table is:

| Source            | Destination | Protocol |                Port | Purpose       | Required?      |
| ----------------- | ----------- | -------- | ------------------: | ------------- | -------------- |
| Management source | Linux host  | TCP      |                  22 | SSH           | Yes            |
| Approved clients  | DNS host    | UDP      |                  53 | DNS           | Role dependent |
| Approved clients  | DNS host    | TCP      |                  53 | DNS           | Role dependent |
| DHCP/relay path   | Kea         | UDP      | Required DHCP ports | DHCP          | Role dependent |
| DNS peer          | DNS peer    | Required |            Required | Zone transfer | Role dependent |

The exact source, protocol, and port must be verified before implementation.

---

# 33. Least-Privilege Firewall Rules

Avoid broad rules such as:

```text
allow all
```

or:

```text
allow entire network to every service
```

Prefer:

```text
specific source
+
specific destination
+
specific protocol
+
specific port
+
specific purpose
```

This makes the rule understandable and auditable.

---

# 34. Rule Naming and Documentation

Firewall rules should have meaningful descriptions where the platform supports them.

Good description:

```text
Allow SSH from management network
```

Poor description:

```text
rule1
```

For infrastructure services:

```text
Allow DNS from approved client networks
Allow DNS zone transfer from DNS peer
Allow DHCP relay traffic to Kea
```

Clear names reduce troubleshooting time.

---

# 35. Firewall Rule Order

Some firewall frameworks evaluate rules in order.

Others use chains and policies with different processing semantics.

Never assume that the order behaves identically across:

* firewalld
* UFW
* nftables
* iptables-based systems

The effective policy must be verified with the platform's own inspection tools.

A broad allow rule placed before a restrictive rule can invalidate the intended restriction.

---

# 36. Logging

Firewall logging can help identify blocked traffic.

However, logging every dropped packet at high volume can create:

* excessive log volume
* disk usage
* CPU overhead
* difficult-to-read logs

Logging should therefore be deliberate.

The objective is:

```text
Useful security visibility
        |
        v
without
        |
        v
uncontrolled log volume
```

---

# 37. Firewall Verification

After a change, verify:

### Service state

```bash
systemctl status <firewall-service>
```

### Active rules

Use the appropriate firewall tool:

```bash
sudo firewall-cmd --list-all
```

or:

```bash
sudo ufw status verbose
```

or:

```bash
sudo nft list ruleset
```

### Listening services

```bash
sudo ss -lntup
```

The firewall should be evaluated against actual listening services.

---

# 38. Port Verification

From an authorized management system, test only the required services.

For example:

```bash
nc -vz <host> 22
```

For UDP services, use appropriate protocol-aware tests rather than assuming a generic TCP test is sufficient.

For DNS:

```bash
dig @<dns-server> linux-aiops.online SOA
```

This verifies both network access and application response.

---

# 39. DNS Firewall Verification

For DNS01 and DNS02, verify from an authorized client:

```bash
dig @10.20.20.10 linux-aiops.online SOA
```

and:

```bash
dig @10.20.20.11 linux-aiops.online SOA
```

Both should continue to work if the DNS service is intended to be reachable from that client.

The test should be performed after firewall changes.

---

# 40. SSH Firewall Verification

From an authorized management host:

```bash
ssh <user>@<host>
```

Then verify that an unauthorized source cannot access SSH where source restriction is part of the design.

Do not test unauthorized access from systems that you do not control.

---

# 41. Ansible Verification

After host firewall changes:

```bash
ansible all -m ping
```

Then verify an appropriate privileged operation if the automation requires `become`.

A successful firewall implementation must preserve the automation workflow.

---

# 42. Safe Firewall Change Procedure

Use this procedure for remote systems.

## Step 1 — Identify firewall manager

Determine whether the host uses:

```text
firewalld
UFW
nftables
other supported mechanism
```

---

## Step 2 — Record current policy

Capture:

```text
active zones
interfaces
allowed services
allowed ports
source restrictions
default policies
logging configuration
```

---

## Step 3 — Identify current SSH path

Confirm:

```text
source
destination
protocol
port
routing
firewall path
```

---

## Step 4 — Open a second SSH session

Keep the first session open.

---

## Step 5 — Add required allow rules

Do this before restrictive changes.

---

## Step 6 — Validate

Inspect the active rules.

---

## Step 7 — Test

Verify:

* SSH
* DNS
* DHCP where applicable
* Ansible
* required application traffic

---

## Step 8 — Apply restrictive policy

Only after required traffic is known to work.

---

## Step 9 — Make configuration persistent

For the chosen firewall framework, ensure required rules survive service reload and reboot.

---

## Step 10 — Document

Record:

* rule
* source
* destination
* protocol
* port
* purpose
* implementation
* verification result

---

# 43. Recovery Procedure

If firewall changes cause lockout:

Use the available recovery path:

```text
Existing SSH session
       |
       v
Second SSH session
       |
       v
Console / hypervisor access
       |
       v
Firewall rollback
```

If an existing SSH session is still active, use it to restore the last known-good firewall policy.

If SSH is unavailable, use the VM console or other approved administrative access.

Do not reboot blindly.

---

# 44. Firewall Backup

Before major changes, preserve the current firewall configuration.

The backup method depends on the firewall manager.

The backup should include:

* firewall configuration
* rule definitions
* zone assignments
* interface assignments
* persistent configuration
* automation files where applicable

Backups must not contain unnecessary secrets.

---

# 45. Persistence Verification

A firewall configuration is incomplete if it works only until the next reload.

After configuration changes, verify:

```text
Runtime configuration
        |
        v
Persistent configuration
        |
        v
Reload
        |
        v
Verify again
```

Where practical, use a non-disruptive reload/restart validation rather than rebooting the entire server.

The goal is to verify persistence without unnecessary downtime.

---

# 46. Firewall and SELinux/AppArmor

A firewall controls network traffic.

SELinux and AppArmor control application behavior and access to system resources.

They are different layers.

Example:

```text
Packet
  |
  v
Firewall
  |
  v
Network socket
  |
  v
Application
  |
  v
SELinux/AppArmor
```

A connection can therefore fail because of:

* firewall
* service configuration
* application policy
* SELinux
* AppArmor

Do not assume every connection failure is a firewall problem.

---

# 47. Troubleshooting Model

When a service cannot be reached, use this sequence:

```text
1. Is the service running?
        |
2. Is it listening?
        |
3. Is the host reachable?
        |
4. Is routing correct?
        |
5. Is the firewall allowing traffic?
        |
6. Is the application accepting the request?
        |
7. Is SELinux/AppArmor blocking it?
```

Useful commands:

```bash
systemctl status <service>
```

```bash
ss -lntup
```

```bash
ip route
```

Then inspect the firewall rules.

---

# 48. Troubleshooting — SSH Timeout

If SSH times out:

```text
Client
  |
  v
Routing
  |
  v
OPNsense
  |
  v
Linux host firewall
  |
  v
sshd
```

Check each layer.

Do not change SSH authentication settings until TCP connectivity is confirmed.

---

# 49. Troubleshooting — SSH Refused

A connection refused response can indicate that:

* SSH is not listening
* the service is stopped
* the firewall is actively rejecting traffic
* the wrong port is being used

Check:

```bash
sudo ss -lntp | grep ssh
```

and:

```bash
systemctl status <actual-ssh-service>
```

Then inspect the firewall.

---

# 50. Troubleshooting — DNS Failure After Firewall Change

Check:

```bash
systemctl status named
```

or the actual BIND service name.

Then:

```bash
ss -lntup | grep ':53'
```

Then test locally:

```bash
dig @127.0.0.1 linux-aiops.online SOA
```

Then test through the server's network address:

```bash
dig @10.20.20.10 linux-aiops.online SOA
```

If local DNS works but remote DNS fails, investigate the network and host firewall layers.

---

# 51. Troubleshooting — Ansible Failure After Firewall Change

Check from Ansible01:

```bash
ansible all -m ping
```

If it fails, determine whether the failure is:

```text
DNS
   |
routing
   |
TCP/22
   |
host firewall
   |
sshd
   |
authentication
```

Use SSH directly from Ansible01 to isolate Ansible from the network problem:

```bash
ssh <user>@<target>
```

If direct SSH fails, fix connectivity before troubleshooting Ansible itself.

---

# 52. Host Firewall and DNS Dependencies

The lab's DNS design is important to firewall planning.

Ansible01 uses the authoritative DNS infrastructure.

Therefore, firewall changes must not unintentionally block required DNS queries to:

```text
DNS01 10.20.20.10
DNS02 10.20.20.11
```

The same principle applies to infrastructure hosts that depend on DNS resolution.

A host firewall should protect DNS traffic without accidentally breaking the DNS dependency chain.

---

# 53. Host Firewall and DHCP Dependencies

The lab uses Kea as the authoritative DHCP implementation.

Firewall changes must therefore preserve the existing:

```text
DHCP client
    |
    v
OPNsense relay
    |
    v
Kea
```

architecture.

The firewall must not be designed around:

```text
OPNsense DHCP reservations
```

because that is not the current architecture.

---

# 54. Automation Strategy

Firewall configuration should eventually be reproducible through Ansible where practical.

The desired model is:

```text
Git
 |
 v
Ansible
 |
 v
Firewall configuration
 |
 v
Verification
```

This provides:

* repeatability
* reviewability
* consistency
* rollback support
* reduced manual configuration drift

However, firewall automation must include a recovery strategy.

A bad firewall playbook can disconnect the automation controller from the target.

---

# 55. Ansible Firewall Safety

Firewall automation should be implemented carefully.

A safe deployment sequence is conceptually:

```text
Discover current state
        |
        v
Add required management access
        |
        v
Validate
        |
        v
Apply service rules
        |
        v
Apply restrictive policy
        |
        v
Verify connectivity
```

Avoid a playbook that removes all existing firewall rules before adding the required SSH rule.

---

# 56. Idempotency

Ansible firewall tasks should be idempotent.

Running the playbook twice should not create duplicate or contradictory rules.

The desired result is:

```text
First run:
configuration changes

Second run:
no unnecessary changes
```

This is an important production automation principle.

---

# 57. Configuration Drift

Manual firewall changes can create drift.

Example:

```text
Git policy
     |
     | expected
     v
Ansible configuration

Host
     |
     | actual
     v
Manual firewall change
```

The two states can diverge.

Therefore firewall changes should follow the repository's configuration-management process once practical automation is implemented.

---

# 58. Security Logging

Firewall events should be correlated with:

* SSH logs
* DNS logs
* system logs
* authentication logs
* Ansible execution logs

For example:

```text
Firewall accepts TCP/22
        |
        v
sshd receives connection
        |
        v
Authentication succeeds/fails
        |
        v
System log records event
```

This provides a useful troubleshooting chain.

---

# 59. Host Firewall Verification Matrix

| Host      | Primary services               | Firewall verification                |
| --------- | ------------------------------ | ------------------------------------ |
| DNS01     | BIND, Kea, DDNS, SSH           | DNS + DHCP + DDNS dependencies + SSH |
| DNS02     | BIND, Kea, SSH                 | DNS + DHCP dependencies + SSH        |
| Ansible01 | Ansible, SSH, DNS dependencies | SSH + outbound management + DNS      |

The exact rules must be based on the actual deployed services.

---

# 60. Host Firewall Security Checklist

### Discovery

* [ ] Firewall manager identified.
* [ ] Active firewall service identified.
* [ ] Active interfaces identified.
* [ ] Current rules recorded.
* [ ] Current listening services recorded.

### SSH

* [ ] Administrative source identified.
* [ ] SSH access verified before changes.
* [ ] Second SSH session opened.
* [ ] SSH firewall rule tested.
* [ ] Recovery path confirmed.

### Infrastructure

* [ ] DNS01 DNS traffic verified.
* [ ] DNS02 DNS traffic verified.
* [ ] Required DNS peer traffic verified.
* [ ] Kea DHCP traffic verified.
* [ ] DDNS dependencies verified.

### Automation

* [ ] Ansible01 can reach managed hosts.
* [ ] Required SSH connectivity works.
* [ ] Required DNS connectivity works.
* [ ] Privileged automation remains functional.

### Configuration

* [ ] Required rules are explicit.
* [ ] Unnecessary services are not exposed.
* [ ] Runtime configuration verified.
* [ ] Persistent configuration verified.
* [ ] Rule ownership is understood.

### Recovery

* [ ] Configuration backup exists.
* [ ] Console/recovery access confirmed.
* [ ] Rollback procedure documented.

---

# 61. Security Baseline Matrix

| Control                     | Target                              |
| --------------------------- | ----------------------------------- |
| Host firewall enabled       | Yes                                 |
| Unnecessary inbound traffic | Blocked                             |
| Required management traffic | Explicitly allowed                  |
| SSH source restriction      | Applied where practical             |
| DNS exposure                | Restricted to required clients      |
| DHCP exposure               | Restricted to required architecture |
| Zone transfers              | Restricted to DNS peers             |
| Unnecessary ports           | Closed                              |
| Outbound policy             | Defined according to requirements   |
| Firewall logging            | Appropriate level                   |
| Persistent configuration    | Required                            |
| Firewall ownership          | Single authoritative manager        |
| Configuration backup        | Required before major changes       |
| Automation compatibility    | Verified                            |

---

# 62. Documentation vs Practical Implementation

This document defines the target host firewall security baseline.

It does not claim that the firewall has already been hardened on:

* DNS01
* DNS02
* Ansible01

The implementation phase must first inspect the actual state.

For each host:

```text
Inspect
   |
   v
Identify firewall manager
   |
   v
Record current rules
   |
   v
Map services
   |
   v
Design minimum required rules
   |
   v
Implement safely
   |
   v
Verify
   |
   v
Automate where appropriate
```

This prevents the documentation from claiming controls that have not actually been implemented.

---

# 63. Senior Linux System Administrator Interview Knowledge

## Scenario 1 — You enabled a default-deny firewall and lost SSH.

A strong answer:

> I would use the existing session or console access to recover the firewall configuration. Before making firewall changes remotely, I keep a second SSH session open and confirm console access. I would restore the required management rule, validate the firewall configuration, and then test a new SSH connection before closing the recovery session.

---

## Scenario 2 — SSH is configured correctly but Ansible cannot connect.

A strong answer:

> I would separate the problem into layers. First I would test connectivity from Ansible01 to the target, then verify routing and TCP port 22, inspect the target host firewall, and finally test SSH authentication. I would use direct SSH to isolate Ansible from the underlying network or firewall problem.

---

## Scenario 3 — DNS works locally but not remotely.

A strong answer:

> I would verify that BIND is listening on the expected address and both TCP and UDP 53 where required. If local queries succeed but remote queries fail, I would investigate routing and the host and network firewalls. I would also verify that the client source network is authorized by the DNS and firewall policy.

---

## Scenario 4 — Why use both OPNsense and a Linux host firewall?

A strong answer:

> They provide different layers of defense. OPNsense controls traffic between network segments and at the network boundary, while the Linux firewall protects an individual host. Using both provides defense in depth and reduces the impact of an overly broad rule at one layer.

---

## Scenario 5 — Why should you identify the firewall manager before changing rules?

A strong answer:

> Different Linux systems can use firewalld, UFW, nftables, or another mechanism. If I modify the underlying firewall directly while another manager owns the configuration, my changes may conflict with it or disappear after a reload. I first identify the authoritative configuration manager.

---

## Scenario 6 — Why is a port scan not enough to validate a firewall?

A strong answer:

> A port scan can show whether a TCP service appears reachable, but it does not prove that the application is functioning correctly or that UDP traffic is allowed correctly. I combine firewall inspection with service status, socket inspection, protocol-specific tests, and application-level verification.

---

## Scenario 7 — Why should DHCP be treated differently from SSH?

A strong answer:

> SSH is normally a TCP client/server connection, while DHCP relies on UDP and can involve broadcast or relay behavior. Therefore DHCP firewall rules must account for the actual relay architecture and packet flow rather than applying a generic TCP service rule.

---

## Scenario 8 — Why not simply allow the whole internal network?

A strong answer:

> A trusted network is not necessarily a trusted application source. Least-privilege firewall rules should allow only the traffic required for the service. Restricting source, destination, protocol, and port reduces the attack surface and makes the security policy easier to audit.

---

# 64. Final Principle

A Linux host firewall should be treated as part of the server's security architecture, not as an isolated command-line configuration.

The Senior Linux System Administrator approach is:

```text
Understand the network
        |
        v
Understand the host role
        |
        v
Identify required services
        |
        v
Identify required traffic
        |
        v
Allow minimum required access
        |
        v
Block unnecessary traffic
        |
        v
Validate safely
        |
        v
Verify applications
        |
        v
Verify Ansible
        |
        v
Automate and document
```

The goal is not to create the most restrictive firewall possible.

The goal is to create a **predictable, least-privilege, recoverable host firewall policy that protects the Linux server without breaking required operations**.
