# Firewall Boundaries

## Purpose

This document describes the firewall security boundaries implemented by the Linux-AIOps lab.

The lab uses OPNsense as the network security and routing boundary between the Management, INFRA, Automation, and DMZ networks.

The firewall controls which traffic is permitted to cross these network boundaries.

The objective is not to provide unrestricted connectivity between all networks.

The objective is to permit only the traffic required for legitimate administrative, infrastructure, automation, DHCP, DNS, monitoring, and application functions.

---

## Security Boundary Model

The lab contains multiple security zones with different operational purposes.

| Network | Address | Primary Purpose | Security Role |
|---|---|---|---|
| Management | `10.20.10.0/24` | Administrative access | Restricted management zone |
| INFRA | `10.20.20.0/24` | Core infrastructure | Protected infrastructure zone |
| Automation | `10.20.50.0/24` | Ansible and automation | Controlled automation zone |
| DMZ | `10.20.60.0/24` | DMZ workloads | Isolated service zone |
| WireGuard | `10.255.255.0/30` | Routed management tunnel | Protected transit boundary |

The zones have different trust and access requirements.

Firewall policy therefore needs to be evaluated according to:

- Source network.
- Destination network.
- Protocol.
- Destination port.
- Direction.
- Business or operational purpose.
- Required return traffic.
- Security boundary being crossed.

---

## OPNsense Responsibilities

OPNsense performs several separate network security functions.

### Layer-3 Routing

OPNsense provides the gateway for the directly connected networks and routes traffic between permitted networks.

### Firewall Enforcement

OPNsense evaluates traffic against firewall policy before allowing it to cross the relevant security boundary.

### DHCP Relay

Where DHCP clients are on routed networks, OPNsense can relay DHCP requests toward the centralized Kea service.

DHCP relay does not bypass firewall policy.

### WireGuard Termination

The OPNsense systems terminate the site-to-site WireGuard tunnel used for management connectivity.

The existence of the tunnel does not automatically authorize every type of traffic between Management and INFRA.

---

## Management Boundary

The Management network is:

`10.20.10.0/24`

The primary management endpoint is Jumpbox01:

`10.20.10.10`

The Management network is intended for administrative access to infrastructure.

The normal administrative path is:

Administrator
→ Jumpbox01
→ OPNsense-MGMT
→ WireGuard
→ OPNsense-INFRA
→ target infrastructure network

Management traffic should be explicitly permitted according to the required destination and service.

The firewall should not treat the existence of a management tunnel as permission for unrestricted access.

---

## INFRA Boundary

The INFRA network is:

`10.20.20.0/24`

Gateway:

`10.20.20.1`

Important infrastructure systems include:

- DNS01 `10.20.20.10`
- DNS02 `10.20.20.11`

The INFRA network contains core infrastructure services and therefore requires controlled access from other zones.

Examples of services that may require explicitly permitted access include:

- DNS.
- DHCP relay traffic.
- SSH administration.
- Ansible management.
- Monitoring.
- Backup traffic.
- Other explicitly approved infrastructure services.

Access should be based on the actual service requirement rather than allowing an entire source network to reach the entire INFRA network.

---

## Automation Boundary

The Automation network is:

`10.20.50.0/24`

Gateway:

`10.20.50.1`

The primary automation host is:

`ansible01.linux-aiops.online`

The Automation network is intended for controlled automation and management functions.

Automation traffic may need access to selected infrastructure services, but this does not require unrestricted access to every network.

For example, Ansible management traffic may require SSH access to managed Linux hosts.

The firewall policy should therefore reflect the actual management requirement rather than treating Automation as an unrestricted trusted network.

---

## DMZ Boundary

The DMZ network is:

`10.20.60.0/24`

Gateway:

`10.20.60.1`

The DMZ is separated from the core INFRA network.

Services placed in the DMZ should not automatically receive access to internal infrastructure.

Where a DMZ workload requires access to an internal service, the required traffic should be explicitly identified and permitted.

This provides a clear security boundary between publicly exposed or service-facing workloads and core infrastructure.

---

## WireGuard Boundary

The WireGuard network is:

`10.255.255.0/30`

The endpoints are:

- OPNsense-MGMT: `10.255.255.2`
- OPNsense-INFRA: `10.255.255.1`

The WireGuard tunnel provides encrypted Layer-3 connectivity between the two OPNsense systems.

The tunnel creates a routed path between the Management and infrastructure environments.

It does not eliminate firewall enforcement.

Traffic entering through the WireGuard path must still be evaluated according to the relevant firewall policy.

---

## Default Security Principle

The firewall design follows a controlled-access model.

The basic principle is:

> Permit required traffic explicitly and avoid unnecessary cross-zone access.

A working route does not mean traffic should be permitted.

A working WireGuard handshake does not mean traffic should be permitted.

A DHCP relay configuration does not mean arbitrary Management-to-DMZ traffic should be permitted.

Each security boundary must have an explicit operational purpose.

---


## Traffic Policy Model

Firewall policy should be designed around communication requirements rather than simply around network reachability.

A useful policy model is:

Source
→ Destination
→ Protocol
→ Port
→ Direction
→ Purpose
→ Logging requirement

For example, administrative SSH access can be described as:

Management or Automation source
→ INFRA target
→ TCP
→ 22
→ inbound toward the managed host
→ Linux administration or Ansible
→ log as appropriate

The exact source and destination should be restricted to the systems that require the access.

---

## Management-to-INFRA Access

The primary administrative path from the Management environment reaches infrastructure through the WireGuard tunnel.

The logical path is:

Jumpbox01
→ OPNsense-MGMT
→ WireGuard
→ OPNsense-INFRA
→ INFRA host

The firewall policy must allow only the required management services.

Typical administrative services may include:

- SSH.
- HTTPS management interfaces.
- Monitoring protocols.
- Backup administration.
- Other explicitly required management services.

A successful WireGuard handshake only proves tunnel-level connectivity.

Application traffic still requires the appropriate firewall policy.

---

## Automation-to-INFRA Access

The Automation network contains Ansible infrastructure.

Ansible may require access to managed Linux systems in INFRA.

For Linux management, SSH is normally the primary transport:

Automation
→ INFRA
→ TCP/22
→ managed Linux host

Additional ports should be opened only when a documented automation task requires them.

The firewall should therefore support automation without turning the Automation network into an unrestricted trusted zone.

---

## Automation-to-DMZ Access

Automation may need to manage workloads in the DMZ.

Such access should be explicitly defined according to the management requirement.

For example:

Automation
→ DMZ host
→ TCP/22
→ Linux administration

This is different from permitting all Automation traffic to all DMZ systems.

The source, destination, service, and purpose should remain identifiable.

---

## INFRA-to-DMZ Access

The DMZ is separated from core infrastructure.

INFRA-to-DMZ communication should therefore be based on a defined service requirement.

Examples could include:

- Monitoring.
- DNS.
- Backup.
- Application dependencies.
- Configuration management.

Each requirement should be represented by an appropriate firewall rule rather than broad network access.

---

## DMZ-to-INFRA Access

DMZ-to-INFRA traffic requires particular care because the DMZ is a separate service boundary.

A DMZ workload should not automatically be able to initiate connections to the core infrastructure network.

Where a service dependency exists, the required communication should be explicitly identified and permitted.

For example, if a DMZ application needs a specific internal DNS service, the policy should allow that DNS communication rather than unrestricted access to the INFRA network.

---

## DHCP Relay Traffic

DHCP relay traffic is a specific infrastructure requirement.

The relevant path is:

Automation or DMZ client
→ OPNsense relay
→ DNS01/DNS02
→ DHCP response
→ OPNsense relay
→ client

The firewall policy must permit the DHCP traffic required by the relay implementation.

The DHCP relay requirement does not imply that Automation or DMZ clients should receive general access to DNS01 or DNS02.

Only the required DHCP communication should be permitted.

The detailed DHCP relay architecture is documented separately in:

`docs/02-networking/dhcp-relay.md`

---

## DNS Traffic

DNS is an infrastructure dependency and should be treated separately from general INFRA access.

The authoritative lab DNS servers are:

- DNS01 `10.20.20.10`
- DNS02 `10.20.20.11`

Clients or infrastructure systems that require DNS should be permitted to communicate with the authorized DNS service.

DNS access should not be used as a justification for unrestricted access to the DNS server itself.

The required DNS protocol and ports should be permitted according to the service design.

---

## WireGuard Firewall Boundary

The WireGuard tunnel itself requires a separate security consideration.

The tunnel endpoints are:

- OPNsense-INFRA: `10.255.255.1`
- OPNsense-MGMT: `10.255.255.2`

The WireGuard transport requires the appropriate UDP listener and firewall policy on the relevant WAN-facing interfaces.

Once the tunnel is established, routed traffic between the Management and infrastructure networks is a separate policy consideration.

Therefore two different questions must be answered:

1. Can the WireGuard tunnel establish?
2. Is the required traffic permitted through the established tunnel?

A failure in either layer can produce a management connectivity problem.

---

## Default-Deny Boundary

A secure firewall architecture should not depend on broad allow rules for normal operation.

Where the platform's policy model permits it, traffic that does not match an explicit required rule should not be allowed simply because the destination is routable.

This provides a clear boundary between:

- Traffic that is required.
- Traffic that is unnecessary.
- Traffic that is unexpected.

Default-deny behavior also improves troubleshooting because unexpected traffic can be identified through firewall logging and policy evaluation.

---

## Rule Design Principles

Firewall rules should follow these principles:

### Least Privilege

Permit only the minimum communication required for the service.

### Specific Sources

Prefer specific hosts or controlled networks where practical instead of broad source ranges.

### Specific Destinations

Prefer the required service or host instead of allowing access to an entire network.

### Specific Services

Specify the required protocol and port where possible.

### Direction Awareness

Document which side initiates the connection.

### Logging

Use logging where it provides useful operational evidence without creating unnecessary noise.

### Documentation

Every non-obvious rule should have an identifiable operational purpose.

---


---

## Firewall Verification Model

Firewall verification should prove both that required traffic is allowed and that unintended traffic is restricted.

Verification should be performed from the perspective of the actual traffic flow.

The basic model is:

Source
→ Route
→ Firewall policy
→ Destination
→ Return path

A successful ping does not prove that an application service is permitted.

Likewise, a successful TCP connection does not prove that unrelated services are permitted.

Firewall verification should therefore test the specific service required by the operational scenario.

---

## Verification Layers

Firewall troubleshooting should be performed in layers.

### Layer 1 — Source

Identify the system initiating the connection.

Verify:

- Source IP address.
- Source network.
- Correct interface.
- Correct routing configuration.

Example:

`ansible01` should originate from the Automation network.

Expected Automation address:

`10.20.50.10`

---

### Layer 2 — Destination

Identify the exact destination.

Verify:

- Destination IP.
- Destination hostname where applicable.
- Correct network.
- Service availability.

For example:

DNS01:

`10.20.20.10`

DNS02:

`10.20.20.11`

---

### Layer 3 — Routing

Verify that the source has a route toward the destination.

For Linux, inspect the routing table with:

    ip route

For a specific destination:

    ip route get <destination-ip>

The result should identify the expected gateway and interface.

Routing must be correct before firewall policy can be meaningfully evaluated.

---

### Layer 4 — Firewall Policy

Determine whether a firewall rule should allow the traffic.

The rule should be evaluated using:

- Source.
- Destination.
- Protocol.
- Destination port.
- Direction.
- Interface.
- Policy order.

A rule that exists but does not match the actual packet is not an effective allow rule.

---

### Layer 5 — Destination Service

Verify that the destination service is actually listening.

For TCP services:

    ss -lntp

For a specific port:

    ss -lntp | grep ':22'

A firewall cannot make an unavailable service reachable.

---

### Layer 6 — Return Traffic

Stateful firewall operation requires the response traffic to be handled correctly.

Verify:

- Return route.
- Firewall state.
- NAT behavior where applicable.
- Destination host response.

A connection can fail even when the initial packet reaches the destination if the return path is incorrect.

---

## OPNsense Rule Verification

Firewall policy should be verified directly on the OPNsense firewall.

The administrator should confirm:

1. The correct interface contains the rule.
2. The rule source matches the actual source.
3. The rule destination matches the intended destination.
4. The protocol and port are correct.
5. The rule order allows the intended rule to be evaluated.
6. Logging is enabled where useful.
7. The rule is active.
8. The expected firewall state is created when traffic is generated.

The rule should be reviewed against the documented traffic requirement rather than assumed to work because it exists in the configuration.

---

## Firewall Logging

Firewall logs provide evidence about traffic decisions.

When troubleshooting, useful evidence includes:

- Timestamp.
- Source IP.
- Destination IP.
- Protocol.
- Source port.
- Destination port.
- Interface.
- Action.
- Rule or policy context where available.

Logging should be enabled selectively.

Excessive logging can make operational analysis difficult and can create unnecessary storage and processing overhead.

The objective is useful evidence, not maximum log volume.

---


---

## Connectivity Testing

Firewall testing should use the protocol appropriate to the service.

### ICMP

ICMP can establish basic Layer-3 reachability.

Example:

    ping <destination-ip>

A successful ping does not prove TCP or UDP service availability.

---

### TCP

For TCP services, test the actual destination port.

Example:

    nc -zv <destination-ip> <port>

For SSH:

    nc -zv <destination-ip> 22

If `nc` is unavailable, use an appropriate native client such as:

    ssh -v <destination-ip>

The objective is to distinguish network reachability from service connectivity.

---

### UDP

UDP requires different verification because there is no TCP-style connection establishment.

For UDP-based services, verification should use the appropriate application protocol or packet capture where necessary.

This is particularly important for:

- DHCP.
- DNS.
- WireGuard.

---

## Packet Capture

When firewall behavior is unclear, packet capture can determine where traffic stops.

A packet capture should answer questions such as:

1. Did the packet leave the source?
2. Did it arrive at the firewall?
3. Did the firewall forward it?
4. Did it arrive at the destination?
5. Did a response return?

For OPNsense, packet capture should be performed on the relevant interface.

The capture should be narrowed by:

- Host.
- Protocol.
- Port.
- Interface.

This prevents large captures from becoming difficult to analyze.

---

## Firewall Failure Scenarios

Firewall incidents should be classified by the layer where the traffic stops.

### Required Traffic Blocked

Symptoms may include:

- Ping succeeds but SSH fails.
- DNS queries fail.
- Ansible cannot connect to managed hosts.
- Management access fails across WireGuard.

Possible causes:

- Missing firewall rule.
- Incorrect source.
- Incorrect destination.
- Incorrect port.
- Wrong interface.
- Rule order.
- Return traffic problem.

---

### Unintended Traffic Allowed

This is a security control failure.

Possible causes include:

- Overly broad source network.
- Overly broad destination.
- Any-to-any rule.
- Incorrect interface placement.
- Rule ordering.
- Temporary troubleshooting rule left enabled.

The correct response is to identify the exact required communication and narrow the rule accordingly.

---

### WireGuard Tunnel Is Up but Management Fails

A working WireGuard handshake does not prove that management traffic is permitted.

Troubleshooting should separate:

1. WireGuard transport.
2. Tunnel addressing.
3. Routing.
4. Firewall policy.
5. Destination service.

This distinction is important because tunnel establishment and application authorization are separate layers.

---

### DHCP Relay Works on One Network but Not Another

If DHCP succeeds on INFRA but fails on Automation or DMZ, investigate the routed DHCP path.

Check:

- Correct relay interface.
- Correct DHCP server destination.
- Firewall policy.
- Kea subnet configuration.
- Return traffic.
- DHCP lease evidence.

Do not replace Kea with OPNsense DHCP merely because the relay path is failing.

The authoritative DHCP architecture remains Kea on DNS01/DNS02.

---

## Firewall Troubleshooting Workflow

Use the following sequence during an incident.

### Step 1 — Define the Expected Flow

Document:

Source
→ Destination
→ Protocol
→ Port
→ Purpose

Do not begin by changing firewall rules.

---

### Step 2 — Verify the Source

Confirm the source IP and interface.

For Linux:

    ip addr
    ip route

---

### Step 3 — Verify the Destination

Confirm the destination IP and service.

For Linux:

    ss -lntp

---

### Step 4 — Verify Routing

Check the route from the source toward the destination.

Example:

    ip route get <destination-ip>

---

### Step 5 — Verify Firewall Policy

Check the relevant OPNsense interface and determine whether the packet matches an allow or block rule.

Do not assume the rule is being evaluated simply because it exists.

---

### Step 6 — Generate Controlled Test Traffic

Use the actual required protocol where possible.

Examples:

    ping <destination-ip>

    nc -zv <destination-ip> <port>

    ssh -v <destination-ip>

---

### Step 7 — Review Firewall Logs

Correlate the test with firewall log entries.

Look for:

- Source.
- Destination.
- Port.
- Interface.
- Action.
- Timestamp.

---

### Step 8 — Use Packet Capture if Required

If logs do not clearly identify the failure, capture the traffic on the relevant interfaces.

Determine whether the packet is:

- Leaving the source.
- Reaching the firewall.
- Being forwarded.
- Reaching the destination.
- Returning successfully.

---

### Step 9 — Correct the Smallest Required Control

Change only the firewall rule or related configuration required to restore the documented traffic flow.

Avoid broad temporary rules such as unrestricted any-to-any access.

---

### Step 10 — Retest and Document

After the change:

1. Retest the intended service.
2. Verify the firewall log.
3. Verify the destination service.
4. Confirm unrelated access remains restricted.
5. Record the change and reason.

---

## Operational Recovery

Firewall changes should be treated as controlled operational changes.

Before changing an existing production-like rule:

- Record the current rule.
- Understand the intended traffic flow.
- Identify the affected interface.
- Identify the expected rollback.
- Make the smallest necessary change.

After the change:

- Test the affected service.
- Test the management path if the change affects management.
- Check firewall logs.
- Confirm no unrelated access was introduced.
- Record the final state.

If a change causes a management outage, restore the last known-good firewall policy before making additional unrelated changes.

---

## Firewall Verification Evidence

The following evidence is useful for this lab and for interview discussion:

- OPNsense interface assignments.
- Firewall rule configuration.
- Firewall logs.
- Packet captures.
- Linux routing output.
- Linux service listening state.
- Successful application-level connection.
- Failed connection showing the expected security boundary.
- Before-and-after configuration when a rule change is required.

The objective is to demonstrate that firewall behavior was verified from source to destination rather than inferred from configuration alone.

---

## Interview Scenario

### Scenario

Ansible can reach some infrastructure systems, but SSH connections to a particular INFRA host fail.

The network gateway responds to ping, but TCP/22 is unavailable.

### Senior Troubleshooting Approach

A senior administrator should not immediately create a broad firewall allow rule.

The investigation should proceed through the traffic path:

1. Confirm the Ansible source address.
2. Confirm the destination address.
3. Verify the route from Automation to INFRA.
4. Verify that SSH is listening on the destination.
5. Check the OPNsense rule on the relevant interface.
6. Review firewall logs while generating a controlled SSH test.
7. Use packet capture if the policy result remains unclear.
8. Correct only the rule or service causing the failure.
9. Retest SSH.
10. Confirm unrelated traffic remains restricted.

This approach separates routing, firewall policy, and service availability instead of treating every connectivity problem as a firewall problem.

### Interview Answer

A strong answer would be:

"I troubleshoot firewall connectivity from source to destination rather than changing rules immediately. First I verify the source and destination addresses, then the routing path and the destination service. After that I check the OPNsense policy for the exact source, destination, protocol, port, interface, and rule order. I generate a controlled test and correlate it with firewall logs or packet capture. Once I identify the failing layer, I make the smallest required change, retest the service, and verify that I did not introduce unnecessary access."

---

## Operational Principle

A firewall should enforce the documented communication model of the infrastructure.

The objective is not to make every network reachable.

The objective is to make required communication reliable, observable, and controlled while preserving the security boundaries between Management, INFRA, Automation, DMZ, and the WireGuard transport.

---

## Related Documentation

- `docs/02-networking/README.md`
- `docs/02-networking/network-segmentation.md`
- `docs/02-networking/routing-and-gateways.md`
- `docs/02-networking/dhcp-relay.md`
- `docs/02-networking/wireguard.md`
- `docs/02-networking/connectivity-verification.md`
- `docs/02-networking/troubleshooting.md`

---

