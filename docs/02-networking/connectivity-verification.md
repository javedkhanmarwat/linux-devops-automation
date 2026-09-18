# Connectivity Verification

## Purpose

This document defines the verification methodology for the Linux-AIOps lab
network.

The purpose is to provide an evidence-based process for proving that network
connectivity works across the implemented Management, Infrastructure,
Automation, DMZ, and WireGuard boundaries.

Verification is performed from the source toward the destination while
checking each dependency in the path.

The objective is not simply to obtain a successful ping.

A production-quality verification must establish:

- the source is correctly configured,
- the destination is correctly configured,
- the gateway is reachable,
- the required route exists,
- firewall policy permits the traffic,
- the destination service is available,
- return traffic is possible,
- and the observed result matches the expected architecture.

---

## Verification Philosophy

Network verification follows a layered model.

    Source
      |
      v
    Interface
      |
      v
    IP configuration
      |
      v
    Local gateway
      |
      v
    Routing
      |
      v
    Firewall
      |
      v
    Destination
      |
      v
    Destination service
      |
      v
    Return path

A failure at a lower layer can make every higher layer appear broken.

For example:

    No default route
        ->
    remote network unreachable
        ->
    SSH appears unavailable

Therefore the administrator should identify the first failed dependency
rather than changing application configuration prematurely.

---

## Implemented Networks

The lab contains the following routed networks.

| Network | CIDR | Gateway | Primary Role |
|---|---|---|---|
| Management | 10.20.10.0/24 | OPNsense-MGMT | Administrative access |
| INFRA | 10.20.20.0/24 | 10.20.20.1 | Core infrastructure |
| Automation | 10.20.50.0/24 | 10.20.50.1 | Automation services |
| DMZ | 10.20.60.0/24 | 10.20.60.1 | DMZ workloads |
| WireGuard | 10.255.255.0/30 | Tunnel endpoints | Routed management tunnel |

The Management and Infrastructure domains are connected through WireGuard.

---

## Key Infrastructure Addresses

Important addresses used during verification include:

| Component | Address | Network |
|---|---:|---|
| OPNsense-MGMT WireGuard | 10.255.255.2 | WireGuard |
| OPNsense-INFRA WireGuard | 10.255.255.1 | WireGuard |
| Jumpbox01 | 10.20.10.10 | Management |
| OPNsense-INFRA | 10.20.20.1 | INFRA |
| DNS01 | 10.20.20.10 | INFRA |
| DNS02 | 10.20.20.11 | INFRA |
| Ansible01 | 10.20.50.10 | Automation |
| OPNsense-INFRA Automation | 10.20.50.1 | Automation |
| OPNsense-INFRA DMZ | 10.20.60.1 | DMZ |

These addresses are used as reference points during connectivity testing.

---

## Verification From the Correct Source

Testing must be performed from the network where the problem actually
occurs.

For example:

    Management -> INFRA

should be tested from Jumpbox01 or another authorized Management host.

Testing from OPNsense itself may prove that OPNsense can reach the
destination, but it does not necessarily prove that the original client can
reach it.

Similarly:

    Automation -> INFRA

should be tested from an Automation host.

The test source is part of the evidence.

---

## Verification Categories

The networking verification process is divided into:

1. Interface verification
2. IP addressing verification
3. Gateway verification
4. Routing verification
5. WireGuard verification
6. Firewall verification
7. DHCP verification
8. DNS reachability verification
9. TCP/UDP verification
10. Application verification
11. Return-path verification
12. Evidence recording

Each category answers a different question.

---

## Layer 1 — Interface Verification

The first question is whether the local network interface is operational.

On a Linux host, inspect interfaces with:

    ip link

For addressing:

    ip addr

The expected interface should:

- exist,
- be administratively up,
- have the expected address,
- belong to the expected network.

Do not assume that a configured address means the interface is physically or
virtually operational.

---

## Layer 2 — IP Address Verification

Verify the host address and prefix.

Example:

    ip addr show

The address must match the intended subnet.

For example, an Automation host should have an address from:

    10.20.50.0/24

and use:

    10.20.50.1

as its gateway when configured through OPNsense-INFRA.

An incorrect prefix can create apparently local traffic when the destination
is actually remote.

---

## Layer 3 — Gateway Verification

Verify the default route.

On Linux:

    ip route

A typical host should contain a default route similar to:

    default via <gateway>

The exact gateway depends on the network.

Expected gateways include:

    Management:  OPNsense-MGMT
    INFRA:       10.20.20.1
    Automation:  10.20.50.1
    DMZ:         10.20.60.1

First verify the local gateway before testing a remote network.

---

## Local Gateway Test

The gateway is the first Layer-3 dependency outside the host.

Example:

    ping -c 4 <gateway>

A failure to reach the local gateway should normally be investigated before
testing remote networks.

Potential causes include:

- incorrect IP address,
- incorrect subnet mask,
- wrong VLAN/network attachment,
- interface failure,
- firewall policy,
- virtual network configuration,
- gateway interface failure.

---

## Layer 4 — Route Verification

Once the local network is confirmed, verify the route toward the destination.

Linux:

    ip route

For a specific destination:

    ip route get <destination-ip>

This is particularly useful because it shows the route Linux intends to use.

Example:

    ip route get 10.20.20.10

The result should identify the expected interface and next hop.

A route test is often more informative than a ping when diagnosing routing
problems.

---

## Routing Verification Principles

For every remote connectivity test, establish:

    Source network
    Destination network
    Next hop
    Interface
    Return path

For example:

    Management
        |
        v
    OPNsense-MGMT
        |
        v
    WireGuard
        |
        v
    OPNsense-INFRA
        |
        v
    INFRA

The reverse path must also exist.

---

## WireGuard Verification

WireGuard requires independent verification.

Check:

- interface state,
- tunnel address,
- peer configuration,
- endpoint,
- AllowedIPs,
- latest handshake,
- transmitted bytes,
- received bytes.

A successful interface status alone is insufficient.

The key distinction is:

    Interface enabled
        !=
    Peer connected
        !=
    Routed traffic working
        !=
    Application working

Each state requires separate evidence.

---

## WireGuard Tunnel Addresses

The tunnel endpoints are:

    OPNsense-INFRA: 10.255.255.1/30
    OPNsense-MGMT:  10.255.255.2/30

The tunnel can therefore be tested independently from the larger routed
networks.

A tunnel-level failure should be isolated before troubleshooting a destination
host.

---

## WireGuard Handshake Verification

The latest handshake should be recent when the peer is actively communicating.

Also inspect transfer counters.

Expected behavior during active testing:

    sent bytes increase
    received bytes increase

If there is:

    no handshake
    no transfer
    no packet flow

investigate the WireGuard endpoint and UDP transport before testing SSH,
DNS, or Ansible.

If there is:

    recent handshake
    increasing transfer counters
    failed destination access

move to routing and firewall verification.

---

## Management-to-INFRA Verification

The primary administrative path is:

    Administrator
        ->
    Jumpbox01
        ->
    OPNsense-MGMT
        ->
    WireGuard
        ->
    OPNsense-INFRA
        ->
    INFRA host

A useful verification sequence is:

    1. Verify Jumpbox01 network configuration.
    2. Verify Management gateway.
    3. Verify WireGuard handshake.
    4. Verify route to 10.20.20.0/24.
    5. Test the Infrastructure gateway.
    6. Test an authorized Infrastructure host.
    7. Test the required management service.

Do not skip directly to SSH if the tunnel itself has not been verified.

---

## Management-to-INFRA Example

For a permitted Infrastructure host:

    ping -c 4 10.20.20.10

If ICMP is intentionally blocked, use an authorized TCP service test instead.

For SSH:

    nc -vz 10.20.20.10 22

The exact test depends on the service being validated.

A failed ping does not automatically prove that the host is unreachable.

ICMP and TCP are separate protocols and may have different firewall policy.

---

## Automation Network Verification

The Automation network is:

    10.20.50.0/24

Gateway:

    10.20.50.1

Ansible01 is:

    10.20.50.10

Verification should establish:

    Ansible01
        ->
    10.20.50.1
        ->
    required Infrastructure destination

If the host receives its address through DHCP, also verify that the lease
contains the expected:

- address,
- subnet,
- gateway,
- DNS servers.

The DHCP relay path must be verified when the DHCP server is located on the
INFRA network.

---

## DMZ Network Verification

The DMZ network is:

    10.20.60.0/24

Gateway:

    10.20.60.1

DMZ traffic must be verified according to the intended firewall policy.

A successful route does not mean that the firewall should permit unrestricted
DMZ-to-INFRA or INFRA-to-DMZ communication.

Verification must therefore test both:

    expected permitted traffic

and:

    expected denied traffic

This is an important security validation.

---

## DHCP Verification

DHCP verification should establish more than the existence of a DHCP
configuration.

Verify:

    Client interface
        ->
    DHCP broadcast
        ->
    OPNsense relay
        ->
    DNS01/DNS02
        ->
    Kea subnet selection
        ->
    DHCP lease
        ->
    Client configuration

The authoritative DHCP service in this lab is Kea on DNS01/DNS02.

OPNsense provides routing and DHCP relay functionality where required. It
does not replace the authoritative Kea DHCP service with static firewall
reservations.

---

## DHCP Lease Verification

On a Linux client, inspect the resulting configuration.

Useful commands include:

    ip addr
    ip route
    resolvectl status

The resulting configuration should correspond to the client's network.

For example, an Automation client should not receive an address from the
INFRA client pool.

Receiving an address from the wrong subnet is a DHCP architecture failure,
not simply a client configuration issue.

---

## DHCP Relay Verification

For Automation and DMZ clients, verify the relay boundary.

Expected flow:

    Client broadcast
        ->
    OPNsense interface
        ->
    DHCP relay
        ->
    DNS01/DNS02
        ->
    Kea
        ->
    DHCP response
        ->
    relay
        ->
    client

If a client has no lease, determine which stage stopped the flow.

Do not immediately restart Kea.

---

## DNS Reachability Verification

DNS verification belongs to connectivity testing because many applications
depend on name resolution.

Test the configured DNS servers directly.

Example:

    dig @10.20.20.10 ansible01.linux-aiops.online

and:

    dig @10.20.20.11 ansible01.linux-aiops.online

The purpose is to separate:

    network reachability

from:

    DNS service availability

and:

    DNS record correctness

If direct DNS queries work but application name resolution fails, investigate
the client's resolver configuration.

---

## DNS Is Not a Substitute for Network Testing

A failed hostname lookup does not prove that the network path is broken.

Separate the questions:

    Can I reach the DNS server?
    Can the DNS server answer?
    Is the record correct?
    Can the client resolve the name?
    Can the client reach the resolved address?

This prevents DNS symptoms from being incorrectly classified as routing or
firewall failures.

---

## TCP Verification

When a specific service is involved, test the service port directly.

Example:

    nc -vz <destination-ip> <port>

For SSH:

    nc -vz 10.20.20.10 22

For HTTP:

    nc -vz <destination-ip> 80

A successful TCP connection provides stronger evidence for that service than
an ICMP ping.

A failed TCP test should then be investigated through:

    routing
    firewall
    destination firewall
    service listener
    return path

---

## UDP Verification

UDP requires different reasoning because it has no connection establishment
equivalent to TCP.

For UDP services, verify:

- source address,
- destination address,
- destination port,
- firewall policy,
- packet capture,
- service logs.

WireGuard itself uses UDP.

Therefore UDP/51820 verification is central when troubleshooting tunnel
establishment.

---

## Application-Level Verification

The final verification layer is the actual workload.

Examples include:

    SSH
    HTTP/HTTPS
    DNS
    Ansible connectivity
    monitoring agents
    API endpoints

A successful application test confirms that the lower layers and the service
itself are working together.

However, application failure should only be investigated after the required
network dependencies have been verified.

---

## Return-Path Verification

Every remote connection requires a return path.

For:

    Management -> INFRA

the return traffic must travel:

    INFRA
        ->
    OPNsense-INFRA
        ->
    WireGuard
        ->
    OPNsense-MGMT
        ->
    Management

If the destination receives the request but the client receives no response,
verify:

- destination gateway,
- destination routing,
- firewall state,
- WireGuard peer AllowedIPs,
- reverse routing,
- destination host firewall.

This is especially important for asymmetric routing incidents.

---

## Firewall Verification

Firewall verification must identify:

    Source
    Destination
    Protocol
    Port
    Direction
    Interface
    Rule
    Action

A rule should be evaluated against the actual packet flow.

Do not assume that a firewall rule is effective simply because it exists in
the configuration.

Verify the rule through:

- rule order,
- interface,
- source,
- destination,
- protocol,
- port,
- logs,
- packet capture when necessary.

---

## Expected-Deny Verification

Security boundaries must also be tested for traffic that should not pass.

For example, if a DMZ-to-INFRA flow is not authorized, a controlled test
should demonstrate that the firewall blocks it.

This provides evidence that segmentation is enforced rather than merely
documented.

The result should be recorded as:

    Expected: blocked
    Actual: blocked
    Evidence: firewall log / packet capture / connection failure

Negative testing is part of production-quality network validation.

---

## Verification Matrix

The following matrix can be used during lab acceptance testing.

| Test | Source | Destination | Expected |
|---|---|---|---|
| Management gateway | Jumpbox01 | OPNsense-MGMT | Reachable |
| WireGuard endpoint | OPNsense-MGMT | 10.255.255.2 | Reachable |
| WireGuard endpoint | OPNsense-INFRA | 10.255.255.1 | Reachable |
| Management to INFRA | Jumpbox01 | Authorized INFRA host | Permitted |
| Automation gateway | Ansible01 | 10.20.50.1 | Reachable |
| Automation to authorized service | Ansible01 | Authorized destination | Permitted |
| DMZ gateway | DMZ host | 10.20.60.1 | Reachable |
| Unauthorized DMZ-to-INFRA | DMZ host | Protected INFRA host | Blocked |
| DNS01 | Authorized client | 10.20.20.10 | DNS service reachable |
| DNS02 | Authorized client | 10.20.20.11 | DNS service reachable |
| SSH | Authorized source | Authorized SSH host | TCP/22 permitted |

The exact destination host and service should be selected according to the
current implementation.

---

## Evidence Recording

A production-style verification record should contain:

    Date/time
    Source host
    Source address
    Destination
    Destination address
    Protocol
    Port
    Expected result
    Actual result
    Evidence
    Status
    Notes

Example:

    Source: Jumpbox01
    Source IP: 10.20.10.10
    Destination: DNS01
    Destination IP: 10.20.20.10
    Protocol: TCP
    Port: 22
    Expected: permitted
    Actual: permitted
    Evidence: successful TCP connection
    Status: PASS

The evidence should be reproducible by another administrator.

---

## Verification Before Change

Before modifying a network configuration, record the current state when
practical.

Examples:

    ip addr
    ip route
    WireGuard peer status
    firewall rule state
    service state

This creates a baseline against which the change can be evaluated.

---

## Verification After Change

After a network change:

1. Verify the changed component.
2. Verify the immediate dependency.
3. Verify the complete traffic path.
4. Verify the application.
5. Verify that unrelated connectivity was not broken.

Do not stop after confirming that the changed service restarted.

A successful service restart is configuration evidence, not end-to-end
connectivity evidence.

---

## Failure Isolation

When a test fails, classify the failure before changing anything.

### Host Failure

Possible indicators:

    Interface down
    Incorrect address
    Incorrect gateway
    Local firewall
    Service not listening

### Network Failure

Possible indicators:

    Missing route
    Incorrect route
    Gateway unreachable
    VLAN/network attachment issue

### Firewall Failure

Possible indicators:

    Packet reaches firewall
    Firewall log shows block
    Expected rule is missing or mismatched

### WireGuard Failure

Possible indicators:

    No handshake
    No transfer counters
    UDP/51820 unavailable

### Service Failure

Possible indicators:

    Network path works
    TCP port closed
    Service not listening

This classification prevents random troubleshooting.

---

## Verification Sequence

Use this sequence for a new connectivity incident:

    1. Identify source and destination.
    2. Confirm the expected network path.
    3. Verify source interface.
    4. Verify source IP and prefix.
    5. Verify local gateway.
    6. Verify route to destination.
    7. Verify WireGuard if the path uses the tunnel.
    8. Verify firewall policy.
    9. Test destination reachability.
    10. Test destination service.
    11. Verify return traffic.
    12. Record evidence.

The first failed step is usually more valuable than the final symptom.

---

## Controlled Testing

Tests should be:

- targeted,
- repeatable,
- low risk,
- reversible,
- relevant to the suspected failure.

Avoid making several configuration changes before retesting.

For example, if WireGuard has no handshake, changing DNS records does not
help isolate the problem.

If TCP/22 is blocked while the WireGuard handshake is healthy, changing the
WireGuard keys is unlikely to address the observed failure.

---

## Troubleshooting by Evidence

Use observed evidence to select the next layer.

### No Local Gateway

Investigate:

    interface
    IP address
    subnet
    virtual network
    gateway interface

### Gateway Works, Remote Network Fails

Investigate:

    route
    firewall
    WireGuard
    return path

### Handshake Missing

Investigate:

    endpoint
    UDP/51820
    peer configuration
    WAN firewall
    packet capture

### Handshake Works, Remote Host Fails

Investigate:

    AllowedIPs
    routing
    tunnel firewall
    destination firewall
    return path

### Remote Host Reachable, Service Fails

Investigate:

    service state
    listening socket
    host firewall
    application configuration

---

## Operational Acceptance Criteria

A network path should be considered operational only when all required
conditions are satisfied.

### Basic Connectivity

- Source interface is operational.
- Source address is correct.
- Gateway is reachable.
- Destination route exists.

### Security

- Required firewall policy exists.
- Unauthorized traffic remains blocked.
- No unnecessary broad rule was introduced.

### WireGuard

- Interface is operational.
- Peer configuration is correct.
- Recent handshake exists when active.
- Transfer counters change during testing.

### Services

- Destination host is reachable.
- Required service port is reachable.
- Application-level test succeeds.

### Resilience

- Return path is confirmed.
- Failure behavior is understood.
- Recovery procedure is documented.

---

## Networking Section Acceptance Checklist

Before closing the networking phase, verify:

### Segmentation

- [ ] Management network documented
- [ ] INFRA network documented
- [ ] Automation network documented
- [ ] DMZ network documented
- [ ] WireGuard network documented

### Routing

- [ ] Gateways documented
- [ ] Inter-network routing documented
- [ ] Return paths documented
- [ ] Routing troubleshooting documented

### DHCP

- [ ] Kea identified as authoritative DHCP
- [ ] DHCP relay boundary documented
- [ ] Automation scope documented
- [ ] DMZ scope documented
- [ ] DHCP verification documented

### Firewall

- [ ] Security boundaries documented
- [ ] Required traffic identified
- [ ] Default-deny principle documented
- [ ] Verification process documented
- [ ] Negative testing documented

### WireGuard

- [ ] Tunnel addresses documented
- [ ] Peer configuration documented
- [ ] AllowedIPs documented
- [ ] Handshake verification documented
- [ ] Real incident documented
- [ ] Recovery process documented

### Connectivity

- [ ] Source-to-destination testing documented
- [ ] TCP/UDP testing documented
- [ ] DNS verification documented
- [ ] Return-path verification documented
- [ ] Evidence model documented

---

## Interview Scenario

### Scenario

An administrator reports:

> The server is powered on and its IP address looks correct, but I cannot
> connect to it from the Management network.

### Senior Troubleshooting Approach

First identify the exact source, destination, protocol, and expected path.

Then verify:

    Source interface
        ->
    Source IP
        ->
    Gateway
        ->
    Route
        ->
    WireGuard if applicable
        ->
    Firewall
        ->
    Destination
        ->
    Destination service
        ->
    Return path

This prevents the common mistake of assuming that every connectivity issue
is a firewall or application problem.

### Interview Answer

> I would start by defining the exact source, destination, protocol, and
> expected network path. Then I would verify the source interface and IP
> configuration, the local gateway, and the route toward the destination. If
> the path crosses WireGuard, I would verify the peer handshake and transfer
> counters. After that I would check firewall policy and logs, then test the
> destination service directly. Finally, I would verify the return path. I
> would make changes only after identifying the first failed layer and would
> record the evidence and final verification result.

---

## Operational Principles

1. Test from the actual source network.
2. Verify lower layers before higher layers.
3. Treat routing and firewalling as separate concerns.
4. Treat WireGuard handshake and routed connectivity as separate states.
5. Verify both forward and return paths.
6. Test the actual service, not only ICMP.
7. Include negative security tests where appropriate.
8. Record reproducible evidence.
9. Make the smallest required change.
10. Retest after every corrective change.
11. Verify that unrelated connectivity remains healthy.
12. Close an incident only after end-to-end verification.

---

## Related Documentation

- docs/02-networking/README.md
- docs/02-networking/network-segmentation.md
- docs/02-networking/routing-and-gateways.md
- docs/02-networking/dhcp-relay.md
- docs/02-networking/firewall-boundaries.md
- docs/02-networking/wireguard.md
- docs/02-networking/troubleshooting.md

---

## Final Principle

Connectivity is an end-to-end property.

A working interface does not prove routing.
A working route does not prove firewall permission.
A working WireGuard handshake does not prove application connectivity.
A reachable host does not prove that its service is healthy.

Production-quality network verification therefore follows the complete path:

    Source
      ->
    Interface
      ->
    Addressing
      ->
    Gateway
      ->
    Routing
      ->
    Security policy
      ->
    Tunnel where applicable
      ->
    Destination
      ->
    Service
      ->
    Return path

Only the complete chain provides reliable evidence that the intended network
path is operational.

---
