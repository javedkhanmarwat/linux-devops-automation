# Routing and Gateways

## Purpose

This document describes the Layer 3 routing and gateway model implemented in the Linux-AIOps practice infrastructure.

The objective is to demonstrate how traffic moves between the Management, INFRA, Automation, and DMZ networks through defined gateways, routed interfaces, firewall boundaries, and the site-to-site WireGuard connection.

The document focuses on routing behavior rather than repeating the complete network segmentation design.

---

## Routing Model

The lab uses separate IPv4 networks for different operational responsibilities.

| Network | CIDR | Gateway | Gateway Device |
|---|---|---|---|
| Management | `10.20.10.0/24` | `10.20.10.1` | OPNsense-MGMT |
| INFRA | `10.20.20.0/24` | `10.20.20.1` | OPNsense-INFRA |
| Automation | `10.20.50.0/24` | `10.20.50.1` | OPNsense-INFRA |
| DMZ | `10.20.60.0/24` | `10.20.60.1` | OPNsense-INFRA |
| WireGuard | `10.255.255.0/30` | Point-to-point | OPNsense-MGMT / OPNsense-INFRA |

Each routed network has a defined Layer 3 gateway.

Hosts use their local network gateway to reach destinations outside their own subnet.

---

## Gateway Responsibilities

A default gateway provides the Layer 3 next hop for traffic destined outside the local subnet.

In this lab:

- OPNsense-MGMT is the gateway for the Management network.
- OPNsense-INFRA is the gateway for the INFRA network.
- OPNsense-INFRA is also the gateway for the Automation network.
- OPNsense-INFRA is also the gateway for the DMZ network.

The gateway performs routing decisions and applies the relevant firewall policy before traffic is forwarded.

A host having a valid default gateway does not automatically mean that every destination is reachable.

Reachability also depends on:

- Destination routes
- Return routes
- Firewall policy
- WireGuard state where applicable
- Endpoint configuration
- Service availability

---

## OPNsense-INFRA Routing Domain

OPNsense-INFRA provides Layer 3 connectivity for the infrastructure-side networks:

- `10.20.20.0/24` — INFRA
- `10.20.50.0/24` — Automation
- `10.20.60.0/24` — DMZ

Its interface addresses are:

| Network | OPNsense-INFRA Address |
|---|---|
| INFRA | `10.20.20.1/24` |
| Automation | `10.20.50.1/24` |
| DMZ | `10.20.60.1/24` |
| WireGuard | `10.255.255.1/30` |

These directly connected networks provide the local Layer 3 boundaries for the infrastructure environment.

---

## OPNsense-MGMT Routing Domain

OPNsense-MGMT provides Layer 3 connectivity for the Management environment.

Its primary internal addresses are:

| Network | OPNsense-MGMT Address |
|---|---|
| Management | `10.20.10.1/24` |
| WireGuard | `10.255.255.2/30` |

Management-side traffic destined for infrastructure networks uses the routed WireGuard connection toward OPNsense-INFRA.

---

## Management to Infrastructure Path

The intended management path is:

`Administrator → Jumpbox01 → OPNsense-MGMT → WireGuard → OPNsense-INFRA → Target Network → Target Host`

Jumpbox01 is located on the Management network:

- Host: `jumpbox01.linux-aiops.online`
- Address: `10.20.10.10`
- Gateway: `10.20.10.1`

When Jumpbox01 communicates with a host outside `10.20.10.0/24`, traffic is sent to OPNsense-MGMT.

OPNsense-MGMT then routes the traffic toward the WireGuard tunnel when the destination belongs to an infrastructure-side network.

OPNsense-INFRA receives the tunneled traffic and routes it toward the appropriate infrastructure network.

The target host sends return traffic through its own local gateway.

---

## Return Path

Successful routed communication requires a valid return path.

For example, communication from Jumpbox01 to a host on the INFRA network requires:

`Jumpbox01 → OPNsense-MGMT → WireGuard → OPNsense-INFRA → INFRA Host`

The response must return through a valid path:

`INFRA Host → OPNsense-INFRA → WireGuard → OPNsense-MGMT → Jumpbox01`

A forward route without a valid return path can produce one-way connectivity or complete connection failure.

Therefore, troubleshooting must verify both directions.

---

## Automation Network Routing

Ansible01 is located on the Automation network:

- Host: `ansible01.linux-aiops.online`
- Address: `10.20.50.10`
- Gateway: `10.20.50.1`

Traffic leaving the Automation subnet is sent to OPNsense-INFRA.

The gateway then determines whether the destination is:

- Another directly connected infrastructure network
- Reachable through another configured route
- Intended for external connectivity
- Blocked by firewall policy

Automation traffic must therefore follow the same routing and security boundaries as other infrastructure traffic.

The presence of Ansible01 on a dedicated network does not bypass firewall controls.

---

## DMZ Network Routing

The DMZ network uses OPNsense-INFRA as its Layer 3 gateway:

- Network: `10.20.60.0/24`
- Gateway: `10.20.60.1`

Traffic between the DMZ and other networks is routed through OPNsense-INFRA.

Firewall policy determines whether a routed flow is permitted.

The routing table determines where traffic can be forwarded.

The firewall determines whether the flow is allowed.

These are separate responsibilities and must be investigated separately during troubleshooting.

---


## Routing Verification

Routing should be verified from both the source and destination sides.

On Linux hosts, the following commands are useful:

- `ip addr` — verify interface addressing.
- `ip route` — inspect the routing table.
- `ip route get <destination>` — determine the route Linux will use for a specific destination.
- `ping <gateway>` — verify basic Layer 3 reachability to the local gateway.
- `ping <destination>` — test IP-level reachability where ICMP is permitted.
- `ss -tulpn` — verify whether the expected service is listening locally.

For example, from a Linux host:

`ip route get 10.20.20.10`

This is more useful than looking only at the complete routing table when troubleshooting a specific destination because it shows the route selected for that destination.

---

## Gateway Verification

Gateway verification should confirm three things:

1. The host has the expected gateway configured.
2. The gateway is reachable from the local subnet.
3. The gateway has a valid route toward the destination network.

For a host on the Automation network, the expected local gateway is:

`10.20.50.1`

For a host on the INFRA network, the expected local gateway is:

`10.20.20.1`

For a host on the Management network, the expected local gateway is:

`10.20.10.1`

A successful ping to the gateway proves local Layer 3 reachability to that gateway, but it does not prove end-to-end connectivity to another network.

---

## Route Verification on OPNsense

OPNsense routing should be inspected when traffic does not reach the expected network.

The administrator should verify:

- Active interface addresses
- Directly connected networks
- Static routes where required
- WireGuard-related routes
- Gateway state
- Routing decisions
- Firewall policy affecting the flow

The important question is not only:

`Does a route exist?`

It is:

`Does the device have the correct route for this source-to-destination flow, and can the return traffic follow a valid path?`

---

## WireGuard Routing Boundary

WireGuard provides the routed connection between the Management and infrastructure environments.

The tunnel endpoints are:

| Device | Tunnel Address |
|---|---|
| OPNsense-INFRA | `10.255.255.1/30` |
| OPNsense-MGMT | `10.255.255.2/30` |

The tunnel itself is only one part of the complete routing path.

For Management traffic to reach an infrastructure network, the following must all be correct:

- Management host gateway
- OPNsense-MGMT routing
- WireGuard peer configuration
- Allowed IPs
- WireGuard handshake
- OPNsense-INFRA routing
- Destination host gateway
- Firewall policy
- Return path

A WireGuard interface being enabled does not prove that routed traffic is working.

---

## Example Packet Path

Consider a management connection from Jumpbox01 to DNS01.

Source:

`Jumpbox01 — 10.20.10.10`

Destination:

`DNS01 — 10.20.20.10`

The expected Layer 3 path is:

`10.20.10.10 → 10.20.10.1 → WireGuard → 10.20.20.1 → 10.20.20.10`

The response follows the reverse path:

`10.20.20.10 → 10.20.20.1 → WireGuard → 10.20.10.1 → 10.20.10.10`

The exact application protocol, such as SSH, is evaluated only after this network path is functioning.

---

## Routing Failure Scenarios

### Missing Default Gateway

**Symptom:**

A host can communicate with devices on its local subnet but cannot reach other networks.

**Likely cause:**

The host has no valid default gateway or the gateway is incorrectly configured.

**Verification:**

`ip route`

**Recovery:**

Correct the host's network configuration and verify the local gateway before testing remote destinations.

---

### Incorrect Gateway

**Symptom:**

The host has an IP address but traffic is sent toward the wrong router.

**Likely cause:**

Incorrect DHCP option, static configuration, or network profile.

**Verification:**

`ip route`

and:

`ip route get <destination>`

**Recovery:**

Correct the gateway configuration and retest the selected route.

---

### Missing Infrastructure Route

**Symptom:**

Management hosts can reach OPNsense-MGMT but cannot reach infrastructure networks.

**Likely cause:**

The route toward the infrastructure network is missing or incorrect.

**Verification:**

Inspect the routing table and WireGuard-related routing configuration on OPNsense-MGMT.

**Recovery:**

Correct the route or peer configuration, then verify the complete path.

---

### Missing Return Route

**Symptom:**

A connection reaches the destination network but responses do not return to the source.

**Likely cause:**

The destination host or intermediate gateway does not have a valid route back to the source network.

**Verification:**

Check routing from both directions.

**Recovery:**

Restore the correct return path and retest bidirectional connectivity.

---

### WireGuard Tunnel Failure

**Symptom:**

The Management gateway is reachable locally, but infrastructure networks are unreachable through the tunnel.

**Likely causes include:**

- No handshake
- Incorrect peer configuration
- Incorrect Allowed IPs
- Firewall policy
- Incorrect tunnel addressing
- Missing route
- Incorrect endpoint connectivity

**Verification:**

Check the WireGuard interface, peer state, handshake timestamp, packet counters, routing, and firewall policy.

**Recovery:**

Correct the failed layer first and then retest end-to-end connectivity.

---

### Firewall Blocking Routed Traffic

**Symptom:**

Routes appear correct but the connection is blocked.

**Likely cause:**

A firewall rule is denying the traffic.

**Verification:**

Review the relevant OPNsense interface rules and firewall logs or packet diagnostics where appropriate.

**Recovery:**

Allow only the required source, destination, protocol, and port according to the intended security policy.

Do not treat disabling the firewall as a normal troubleshooting solution.

---

## Routing Troubleshooting Workflow

When a routed connection fails, use this sequence:

1. Identify the source host and source IP.
2. Identify the destination host and destination IP.
3. Verify the source interface and address.
4. Verify the source default gateway.
5. Test the local gateway.
6. Run `ip route get <destination>`.
7. Verify the source-side routing path.
8. If WireGuard is involved, verify tunnel state and peer counters.
9. Verify destination-side routing.
10. Verify the destination host's gateway.
11. Verify firewall policy.
12. Test the application protocol.

This workflow isolates routing failures before application troubleshooting begins.

---

## Evidence-Based Verification

A routing change should be considered operationally complete only when the expected traffic path has been demonstrated.

Useful evidence includes:

- Correct interface addresses
- Correct routing tables
- Successful gateway reachability
- Correct route selection for the destination
- WireGuard handshake and packet counters when applicable
- Successful end-to-end connectivity
- Successful return traffic
- Firewall behavior matching the intended policy

Configuration output alone is not sufficient evidence of successful routing.

---

## Operational Failure and Recovery

The lab intentionally treats network failures as operational troubleshooting scenarios.

A production-oriented recovery process should:

1. Identify the failed layer.
2. Preserve the known-good configuration where possible.
3. Make the smallest required change.
4. Validate configuration syntax or service state.
5. Test the affected network path.
6. Confirm return traffic.
7. Confirm that unrelated connectivity remains functional.
8. Document the root cause and recovery.
9. Record the final verified state.

This approach reduces the risk of introducing additional failures while correcting the original issue.

---

## Interview Scenario

### Scenario

An administrator reports:

> "Jumpbox01 can reach OPNsense-MGMT, but it cannot SSH to DNS01."

### Senior Troubleshooting Approach

First identify the complete path:

`Jumpbox01 → OPNsense-MGMT → WireGuard → OPNsense-INFRA → DNS01`

Then verify each dependency in order:

- Jumpbox01 address and gateway
- Route selected for `10.20.20.10`
- OPNsense-MGMT route toward `10.20.20.0/24`
- WireGuard handshake and packet counters
- OPNsense-INFRA route toward `10.20.20.10`
- DNS01 gateway and return route
- Firewall policy
- SSH service on DNS01

This avoids immediately assuming that SSH itself is the problem.

### Interview Answer

A concise production-oriented answer would be:

> "I would trace the connection hop by hop rather than assuming SSH is the failure. I would first verify the source address and gateway on Jumpbox01, then check the route selected for DNS01. Because the path crosses WireGuard, I would verify the peer handshake and packet counters. I would then confirm the infrastructure-side route, DNS01's return path, and the relevant firewall rules. Only after the network path is proven would I troubleshoot the SSH service."

This demonstrates structured Layer 3 troubleshooting rather than trial-and-error configuration changes.

---

## Related Documentation

- `docs/02-networking/README.md`
- `docs/02-networking/network-segmentation.md`
- `docs/01-architecture/network-topology.md`

The following networking documents will build on this routing model:

- DHCP relay
- Firewall boundaries
- WireGuard
- Connectivity verification
- Network troubleshooting

---

## Operational Principle

Routing troubleshooting should always answer four questions:

1. Where is the traffic coming from?
2. Where is it going?
3. Which gateway and route should carry it?
4. Can the response return through a valid path?

If those four questions are answered with evidence, most Layer 3 connectivity failures can be isolated systematically.

---

