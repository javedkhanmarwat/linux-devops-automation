# WireGuard

## Purpose

This document describes the implemented WireGuard site-to-site management tunnel
between the Management and Infrastructure security domains.

The tunnel provides routed administrative connectivity between:

- OPNsense-MGMT on the Management network
- OPNsense-INFRA on the Infrastructure network

The design keeps administrative access separated from the Infrastructure,
Automation, and DMZ networks while allowing authorized management traffic to
cross the controlled WireGuard boundary.

WireGuard is used as a routed Layer-3 tunnel. It is not treated as a flat
Layer-2 extension of the Management network.

---

## WireGuard Architecture

The implemented topology is:

    Administrator
          |
          v
    Jumpbox01
    10.20.10.10
          |
          v
    OPNsense-MGMT
    WG: 10.255.255.2/30
          |
          | WireGuard tunnel
          | 10.255.255.0/30
          |
          v
    OPNsense-INFRA
    WG: 10.255.255.1/30
          |
          +--------------------+
          |          |         |
          v          v         v
       INFRA     Automation    DMZ
    10.20.20.0  10.20.50.0  10.20.60.0
       /24         /24         /24

The Management network is:

    10.20.10.0/24

The Infrastructure-side networks are:

    10.20.20.0/24    INFRA
    10.20.50.0/24    Automation
    10.20.60.0/24    DMZ

The WireGuard tunnel network is:

    10.255.255.0/30

---

## Tunnel Addressing

The WireGuard tunnel uses a dedicated point-to-point IPv4 subnet.

| Endpoint | WireGuard Address | Role |
|---|---:|---|
| OPNsense-INFRA | 10.255.255.1/30 | Infrastructure tunnel endpoint |
| OPNsense-MGMT | 10.255.255.2/30 | Management tunnel endpoint |

The /30 network provides the two usable endpoint addresses:

    Network:     10.255.255.0/30
    INFRA:       10.255.255.1
    MGMT:        10.255.255.2
    Broadcast:   10.255.255.3

The tunnel addresses are separate from the routed production-style network
segments. This makes the tunnel boundary explicit during troubleshooting.

---

## OPNsense-INFRA

OPNsense-INFRA is the Infrastructure-side WireGuard endpoint.

Relevant addressing:

| Interface/Role | Address |
|---|---:|
| WAN | 192.168.100.8/24 |
| INFRA/LAN | 10.20.20.1/24 |
| Automation gateway | 10.20.50.1/24 |
| DMZ gateway | 10.20.60.1/24 |
| WireGuard | 10.255.255.1/30 |

The Infrastructure firewall terminates the WireGuard tunnel and controls
traffic entering the Infrastructure routing domain from the Management side.

---

## OPNsense-MGMT

OPNsense-MGMT is the Management-side WireGuard endpoint.

Relevant addressing:

| Interface/Role | Address |
|---|---:|
| WAN | 192.168.100.5/24 |
| Management network | 10.20.10.0/24 |
| WireGuard | 10.255.255.2/30 |

The Management firewall terminates the tunnel and provides the controlled
path from Jumpbox01 toward authorized Infrastructure resources.

---

## Peer Configuration

The two OPNsense systems use reciprocal WireGuard peer definitions.

### OPNsense-INFRA Peer

The Infrastructure endpoint has a peer representing OPNsense-MGMT.

The implemented peer configuration includes:

    Peer name: peer-opnsense-mgmt
    Allowed IPs:
      10.255.255.2/32
      10.20.10.0/24
    Endpoint:
      192.168.100.5:51820

The peer's tunnel address is represented by:

    10.255.255.2/32

The Management network is represented by:

    10.20.10.0/24

This tells the Infrastructure-side WireGuard routing model that traffic
destined for the Management network belongs to the Management peer.

---

## OPNsense-MGMT Peer

The Management endpoint has the reciprocal Infrastructure peer.

The implemented peer configuration includes:

    Allowed IPs:
      10.255.255.1/32
      10.20.20.0/24

    Endpoint:
      192.168.100.8:51820

    Listen port:
      51820

The peer's tunnel address is represented by:

    10.255.255.1/32

The Infrastructure network is represented by:

    10.20.20.0/24

This creates the reciprocal routed relationship required for Management
traffic to reach the Infrastructure network.

---

## Allowed IPs and Routing

WireGuard AllowedIPs serve two important functions in this design:

1. They identify addresses reachable through a peer.
2. They participate in determining which peer should receive matching traffic.

They must therefore be treated as part of the routing design, not merely as
cryptographic configuration.

The implemented relationship is:

    OPNsense-MGMT
        |
        | 10.20.20.0/24
        v
    OPNsense-INFRA

and:

    OPNsense-INFRA
        |
        | 10.20.10.0/24
        v
    OPNsense-MGMT

The tunnel endpoint addresses are also explicitly represented:

    10.255.255.1/32
    10.255.255.2/32

This allows the tunnel itself to be tested independently from application
traffic.

---

## Management Traffic Path

An administrative connection to an Infrastructure host follows the logical
path:

    Administrator
        |
        v
    Jumpbox01
    10.20.10.10
        |
        v
    OPNsense-MGMT
        |
        v
    WireGuard
    10.255.255.2 -> 10.255.255.1
        |
        v
    OPNsense-INFRA
        |
        v
    Infrastructure destination

The return path is equally important:

    Infrastructure destination
        |
        v
    OPNsense-INFRA
        |
        v
    WireGuard
        |
        v
    OPNsense-MGMT
        |
        v
    Jumpbox01
        |
        v
    Administrator
A successful forward path without a valid return path does not constitute
successful end-to-end connectivity.

---

## WireGuard Firewall Boundary

WireGuard requires two separate classes of firewall consideration.

### 1. Tunnel Establishment

UDP traffic must be permitted to the WireGuard listening port.

The implemented environment uses:

    UDP/51820

The WAN firewall rules permit the required WireGuard UDP traffic between the
two OPNsense WAN endpoints.

The relevant WAN addresses are:

    OPNsense-INFRA WAN: 192.168.100.8
    OPNsense-MGMT WAN:  192.168.100.5

The WireGuard service must be reachable on UDP/51820 before a handshake can
occur.

### 2. Traffic Through the Tunnel

A successful WireGuard handshake does not automatically authorize every
network behind the tunnel.

Separate firewall policy controls traffic routed through the tunnel.

Therefore:

    Handshake successful
            !=
    Application traffic automatically permitted

This distinction is critical during troubleshooting.

---

## WireGuard Security Boundary

The WireGuard tunnel is a controlled management boundary.

The design does not expose Infrastructure administration directly to an
external network.

Instead:

    Administrator
        |
        v
    Management network
        |
        v
    WireGuard
        |
        v
    Infrastructure network

Firewall rules remain responsible for determining which management traffic
may cross this boundary.

The tunnel should therefore be considered an authenticated transport path,
not a replacement for firewall policy.

---

## Handshake Verification

A WireGuard tunnel has several independent operational states.

At minimum, verify:

1. WireGuard service/interface is enabled.
2. The interface has the expected tunnel address.
3. The peer configuration is present.
4. The endpoint is reachable.
5. UDP/51820 is permitted.
6. A recent handshake exists.
7. Bytes are being transmitted and received.
8. Routed traffic reaches the destination.
9. Return traffic reaches the source.

A green or enabled WireGuard interface alone is not sufficient evidence.

---

## What a Successful Handshake Proves

A recent handshake provides evidence that the WireGuard peers have
successfully exchanged cryptographic handshake traffic.

It does not prove that:

- the desired route exists,
- the firewall permits the routed traffic,
- the destination service is listening,
- return traffic is permitted,
- or the application connection will succeed.

Therefore handshake verification must be followed by routed connectivity
verification.

---

## WireGuard Operational Evidence

When troubleshooting, collect evidence from both endpoints.

Useful information includes:

    Interface status
    Peer configuration
    Allowed IPs
    Endpoint address
    Listen port
    Latest handshake
    Transfer received
    Transfer sent
    Routing table
    Firewall rules
    Firewall logs
    Packet capture
The same observation should not be interpreted in isolation.

For example:

    latest handshake = none

is different from:

    latest handshake = recent
    transfer = increasing
    application traffic = blocked

These represent different failure layers.

---

## Actual Incident: No Handshake and No Packet Flow

The lab experienced a real WireGuard connectivity failure during the
infrastructure build.

The observed state included:

- WireGuard was enabled on both OPNsense systems.
- The WireGuard interface appeared operational.
- The tunnel addresses were configured.
- Peer definitions existed on both sides.
- The expected WAN endpoints were configured.
- No recent handshake was observed.
- Send/receive counters did not show the expected traffic.
- Connectivity tests across the tunnel showed 100% packet loss.
- Packet capture did not initially show the expected WireGuard packet flow.

This was treated as a tunnel-path incident rather than immediately assuming
that a Windows host required rebooting.

The important operational lesson is that an enabled WireGuard interface does
not prove that the peer path is functioning.

---

## Incident Troubleshooting Model

The incident was approached from the lowest useful layer toward the
application layer.

The troubleshooting order was:

    1. Confirm endpoint addresses
    2. Confirm peer configuration
    3. Confirm UDP/51820 firewall policy
    4. Confirm WireGuard interface state
    5. Check handshake state
    6. Check transfer counters
    7. Check routing
    8. Check firewall policy for tunnel traffic
    9. Check packet flow
    10. Retest end-to-end connectivity

This prevents application-level testing from hiding a lower-level tunnel
failure.

---

## No-Handshake Troubleshooting

When the latest handshake is absent, first investigate the tunnel itself.

Check:

    Peer endpoint
    Peer public key
    Local listen port
    Remote listen port
    Allowed IPs
    WAN reachability
    UDP/51820 firewall rules
    WireGuard interface state

Do not begin by troubleshooting SSH, DNS, Ansible, or the destination
application.

Those services depend on the tunnel and cannot prove that the tunnel itself
is functioning.

---

## Handshake Present but Traffic Fails

If a recent handshake exists but routed traffic fails, move to the next
layers.

Check:

    AllowedIPs
    Routing table
    OPNsense firewall rules
    Destination host firewall
    Destination service
    Return route
    Return firewall policy

This separates cryptographic tunnel establishment from routed network
connectivity.

---

## Packet Capture

Packet capture is particularly useful when counters and handshake state do
not explain the failure.

For WireGuard establishment, verify whether UDP/51820 traffic is visible at
the expected WAN interface.

For routed traffic after the tunnel is established, verify whether traffic
appears on:

    Management interface
    WireGuard interface
    Infrastructure interface

The objective is to determine where the packet disappears.

A packet capture should answer a specific question rather than being used as
an unrestricted data collection exercise.

---
## Recovery Without Rebooting Windows Hosts

The incident was ultimately restored without rebooting the Windows hosts.

This is operationally important because infrastructure troubleshooting
should not default to rebooting unrelated systems.

The correct recovery principle is:

    Identify the failed layer
        |
        v
    Correct the smallest affected configuration
        |
        v
    Reload/reapply the affected network service
        |
        v
    Verify handshake
        |
        v
    Verify packet counters
        |
        v
    Verify routed connectivity
        |
        v
    Verify application access

A Windows host reboot should not be used as a substitute for identifying the
actual network failure.

---

## Post-Recovery Verification

After the tunnel recovered, verification should be performed in layers.

### Layer 1 — Tunnel

Verify:

    WireGuard interface = enabled/operational
    Peer = present
    Latest handshake = recent

### Layer 2 — Counters

Verify:

    Transmitted bytes increase
    Received bytes increase

Counters should change when controlled traffic is generated.

### Layer 3 — Tunnel Reachability

Verify:

    10.255.255.1
    10.255.255.2

The tunnel addresses provide a direct test of the WireGuard endpoint path.

### Layer 4 — Routed Network

Verify the Infrastructure network from the Management side:

    10.20.20.0/24

The test should use an authorized destination rather than assuming that
ICMP is always permitted.

### Layer 5 — Management Service

Finally verify the actual administrative service, such as SSH, from the
authorized Management path.

This confirms that the complete chain works:

    Management
        ->
    WireGuard
        ->
    Routing
        ->
    Firewall
        ->
    Destination service

---

## Common WireGuard Failure Scenarios

### Peer Configuration Error

Symptoms:

    No handshake
    No transfer counters
    No tunnel connectivity

Potential causes:

    Incorrect public key
    Incorrect endpoint
    Incorrect port
    Incorrect peer definition

---

### UDP/51820 Blocked

Symptoms:

    No handshake
    No received packets
    No tunnel establishment

Verification should focus on:

    WAN firewall rule
    Source address
    Destination address
    UDP protocol
    Destination port 518200
    Packet capture

---

### Incorrect AllowedIPs

Symptoms:

    Handshake exists
    Tunnel counters may increase
    Routed destination is unreachable

Possible cause:

    Traffic is not associated with the expected peer or route.

Verify AllowedIPs on both sides against the intended routing design.

---

### Firewall Blocks Tunnel Traffic

Symptoms:

    Handshake may exist
    Tunnel endpoint may respond
    Infrastructure destination remains unreachable

Verify the firewall policy for traffic crossing the WireGuard boundary.

---

### Return Path Failure

Symptoms:

    Requests leave the source
    Destination may receive traffic
    Client does not receive the response

Verify the destination gateway and return routing path.

---

### Destination Host Firewall

Symptoms:

    WireGuard handshake is healthy
    Routing appears correct
    Destination does not respond

Check the destination host firewall and service state before changing
WireGuard configuration.

---

## Troubleshooting Workflow

Use the following sequence for a production-style incident.

### Step 1 — Define the Expected Path

Write the exact source, destination, protocol, and expected path.

Example:

    Jumpbox01
      ->
    OPNsense-MGMT
      ->
    WireGuard
      ->
    OPNsense-INFRA
      ->
    Infrastructure host

### Step 2 — Verify the Tunnel

Check:

    Interface
    Peer
    Endpoint
    Latest handshake
    Transfer counters

### Step 3 — Verify Routing

Check that:

    10.20.20.0/24

is routed toward the Infrastructure WireGuard peer from the Management side,
and that:

    10.20.10.0/24

is routed toward the Management WireGuard peer from the Infrastructure side.

### Step 4 — Verify Firewall Policy

Confirm both:

    WireGuard establishment traffic

and:

    traffic crossing the tunnel

are permitted according to the intended policy.

### Step 5 — Generate Controlled Traffic

Use a known destination and a known protocol.

Do not make multiple unrelated changes while testing.

### Step 6 — Observe Counters and Logs

Determine whether traffic is:

    leaving
    arriving
    being blocked
    being routed incorrectly
    reaching the destination

### Step 7 — Use Packet Capture

If the previous evidence is inconclusive, capture traffic at the relevant
interface and identify the point where traffic disappears.

### Step 8 — Make the Smallest Required Change

Change only the configuration responsible for the observed failure.

### Step 9 — Retest

Verify:

    handshake
    counters
    tunnel reachability
    routed network
    management service

### Step 10 — Document the Incident

Record:

    symptom
    evidence
    affected layer
    corrective action
    verification result

This creates reusable operational knowledge.

---

## Security Considerations

WireGuard provides strong peer authentication and encrypted transport, but
security still depends on the surrounding network design.

Important controls include:

- Keep peer definitions limited to required networks.
- Avoid unnecessarily broad AllowedIPs.
- Restrict UDP/51820 exposure to expected peers where practical.
- Apply firewall policy to traffic crossing the tunnel.
- Keep administrative access behind the Management network.
- Do not expose infrastructure management services directly to the WAN.
- Log security-relevant firewall decisions where operationally appropriate.
- Review peer configuration after network changes.
- Remove temporary troubleshooting rules after recovery.

A temporary rule created during troubleshooting must not silently become a
permanent security boundary.

---

## Operational Principles

The following principles apply to this lab:

1. WireGuard is a routed Layer-3 management tunnel.
2. A successful handshake does not prove application connectivity.
3. An enabled interface does not prove peer connectivity.
4. AllowedIPs are part of the routing design.
5. Firewall policy remains independent of WireGuard encryption.
6. Both forward and return paths must be verified.
7. Troubleshooting should proceed from tunnel establishment toward the
   application layer.
8. Packet capture should answer a specific troubleshooting question.
9. Correct the smallest affected configuration.
10. Avoid unnecessary host reboots during network incidents.
11. Temporary troubleshooting changes must be reviewed and removed.
12. Every recovery should end with evidence-based verification.

---

## Interview Scenario

### Scenario

You are responsible for a site-to-site WireGuard tunnel between a Management
firewall and an Infrastructure firewall.

The WireGuard interfaces are enabled, but administrators cannot reach
Infrastructure systems from the Management network.

The peer shows no recent handshake and packet loss is 100%.

### Senior Troubleshooting Approach

A senior administrator should not immediately reboot hosts or change
multiple firewall rules.

Start by separating the problem into layers:

    WireGuard state
        ->
    Peer configuration
        ->
    Endpoint reachability
        ->
    UDP/51820 firewall policy
        ->
    Handshake
        ->
    AllowedIPs/routing
        ->
    Tunnel firewall policy
        ->
    Destination service
        ->
    Return path

Each layer should be verified with evidence before moving to the next.

### Interview Answer

> I would first separate tunnel establishment from routed application
> traffic. Since there is no recent handshake and the packet loss is 100%, I
> would start with the WireGuard peer configuration, endpoint addresses,
> listening port, and UDP/51820 firewall policy. I would then verify the
> handshake and transfer counters on both peers. Once the tunnel is
> established, I would verify AllowedIPs and routing in both directions,
> followed by firewall policy and the destination service. I would use packet
> capture if the counters or logs did not identify where traffic was being
> lost. I would make the smallest required change and retest each layer rather
> than rebooting unrelated hosts.

---

## Related Documentation

- docs/02-networking/README.md
- docs/02-networking/network-segmentation.md
- docs/02-networking/routing-and-gateways.md
- docs/02-networking/dhcp-relay.md
- docs/02-networking/firewall-boundaries.md
- docs/02-networking/connectivity-verification.md
- docs/02-networking/troubleshooting.md

---

## Operational Principle

WireGuard should be operated as one component of a layered network security
and routing design.

The tunnel provides authenticated encrypted transport between the two
firewalls. Routing determines where traffic should go, firewall policy
determines whether it is permitted, and the destination service determines
whether the request can actually be completed.

Successful operations therefore require verification of the complete path,
not merely the WireGuard interface status.

---
