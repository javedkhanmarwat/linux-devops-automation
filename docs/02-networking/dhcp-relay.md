# DHCP Relay

## Purpose

This document describes the DHCP relay design and operational model used in the Linux-AIOps lab.

The lab uses Kea DHCP on DNS01 and DNS02 as the authoritative DHCP service. OPNsense provides Layer-3 routing between networks and, where required, forwards DHCP requests from routed client networks to the Kea DHCP servers through DHCP relay.

The purpose of DHCP relay is to allow DHCP clients on routed networks to obtain addresses and DHCP options from the central Kea service without placing a separate DHCP server in every network.

The implementation follows the principle that routing, firewalling, DHCP relay, and DHCP service are separate responsibilities.

---

## DHCP Architecture

The DHCP architecture is based on a central DHCP service located in the INFRA network.

The primary components are:

| Component | Address / Network | Role |
|---|---|---|
| DNS01 | `10.20.20.10` | Kea DHCP and DNS service |
| DNS02 | `10.20.20.11` | Kea DHCP and DNS service |
| OPNsense-INFRA | `10.20.20.1` | INFRA gateway and routing boundary |
| OPNsense Automation interface | `10.20.50.1` | Automation gateway and DHCP relay boundary |
| OPNsense DMZ interface | `10.20.60.1` | DMZ gateway and DHCP relay boundary |
| INFRA network | `10.20.20.0/24` | Core infrastructure network |
| Automation network | `10.20.50.0/24` | Automation network |
| DMZ network | `10.20.60.0/24` | DMZ network |

The authoritative DHCP service remains on DNS01/DNS02.

OPNsense does not replace Kea as the DHCP server.

---

## Why DHCP Relay Is Required

DHCP clients normally begin the DHCP process by sending a broadcast because they do not yet have an IP address or a known DHCP server address.

IPv4 routers do not normally forward DHCP broadcast traffic between different IP subnets.

For example, a client on the Automation network:

`10.20.50.0/24`

cannot simply broadcast a DHCP request across the router and expect a DHCP server on:

`10.20.20.0/24`

to receive it.

The DHCP relay function solves this boundary.

The relay receives the DHCP broadcast on the client-facing interface and forwards the request toward the configured DHCP server.

This allows the DHCP service to remain centralized while supporting multiple routed networks.

---

## Required DHCP Flow

For a client on the Automation network, the required logical flow is:

Client
→ Automation network
→ OPNsense Automation interface
→ DHCP relay
→ DNS01/DNS02 Kea DHCP service
→ DHCP response
→ OPNsense relay
→ Client

For a client on the DMZ network, the corresponding flow is:

Client
→ DMZ network
→ OPNsense DMZ interface
→ DHCP relay
→ DNS01/DNS02 Kea DHCP service
→ DHCP response
→ OPNsense relay
→ Client

The relay therefore acts as the transport mechanism across the Layer-3 boundary.

---

## DHCP Network Boundaries

### INFRA Network

The INFRA network is:

`10.20.20.0/24`

Gateway:

`10.20.20.1`

The Kea DHCP servers are located directly in this network:

- DNS01: `10.20.20.10`
- DNS02: `10.20.20.11`

Because the DHCP servers and INFRA clients share the same Layer-2 broadcast domain, DHCP relay is not required for clients directly connected to INFRA.

The Kea service can receive DHCP broadcasts within the local subnet.

---

### Automation Network

The Automation network is:

`10.20.50.0/24`

Gateway:

`10.20.50.1`

The authoritative DHCP servers are not located in this subnet.

Therefore, DHCP relay is required for clients that obtain their addresses from Kea across this routed boundary.

The relay forwards DHCP requests toward the Kea service in the INFRA network.

---

### DMZ Network

The DMZ network is:

`10.20.60.0/24`

Gateway:

`10.20.60.1`

The authoritative DHCP servers are located in the INFRA network rather than the DMZ.

Therefore, DHCP relay is required for DHCP clients in the DMZ when DHCP service is provided centrally by Kea.

The DMZ remains a separate security boundary even though its DHCP requests are serviced by the centralized Kea infrastructure.

---

## DHCP Responsibility Model

The lab separates DHCP responsibilities into distinct layers.

### Client

The client:

- Broadcasts the initial DHCP discovery.
- Accepts the DHCP offer.
- Requests the selected address.
- Configures the received network parameters.

### OPNsense

OPNsense:

- Provides the Layer-3 gateway for the client network.
- Receives DHCP broadcasts on the relevant interface.
- Provides DHCP relay functionality where required.
- Routes permitted traffic toward the DHCP infrastructure.
- Enforces firewall policy between network zones.

OPNsense is not the authoritative DHCP server in this design.

### DNS01 and DNS02

DNS01 and DNS02:

- Run Kea DHCP.
- Provide DHCP address allocation.
- Provide DHCP options.
- Maintain the authoritative DHCP configuration.
- Participate in the DHCP high-availability design.

The Kea configuration defines the available DHCP subnets and their address allocation behavior.

---

## Design Principle

Centralizing DHCP on DNS01 and DNS02 provides a consistent service model across the lab while keeping network segmentation intact.

The relay does not remove the network boundary.

It provides controlled DHCP communication across that boundary while the OPNsense firewall continues to enforce the relevant security policy.

---


## DHCP Relay Operation

### Relay Boundary

The DHCP relay is required at the Layer-3 boundary between the client network and the centralized DHCP service.

The relay listens for DHCP requests on the client-facing interface and forwards them toward the configured DHCP server.

The relay must therefore be associated with the correct OPNsense interface for each routed DHCP network.

The relevant client-facing interfaces are:

- Automation: `10.20.50.1`
- DMZ: `10.20.60.1`

The DHCP servers remain:

- DNS01: `10.20.20.10`
- DNS02: `10.20.20.11`

---

## DHCP Server Selection

The relay must forward DHCP requests toward the authoritative Kea service.

The design uses DNS01 and DNS02 as the DHCP service endpoints.

Where DHCP high availability is enabled, the two Kea servers operate as members of the configured HA relationship rather than as unrelated independent DHCP servers.

The relay therefore does not need to implement DHCP address allocation logic.

Its responsibility is to transport the DHCP request between the client subnet and the DHCP service.

---

## Kea Subnet Selection

Kea must have a matching subnet definition for each network from which DHCP requests are expected.

The lab contains the following DHCP subnet definitions:

| Network | Gateway | DHCP Service |
|---|---|---|
| `10.20.20.0/24` | `10.20.20.1` | Kea |
| `10.20.50.0/24` | `10.20.50.1` | Kea via relay |
| `10.20.60.0/24` | `10.20.60.1` | Kea via relay |

For a relayed request, Kea uses the relay information to identify the client subnet and select the appropriate subnet configuration.

This is important because the DHCP server is located in a different IP network from the client.

A relay configuration without a corresponding Kea subnet definition does not provide a complete DHCP service path.

---

## DHCP Options

The DHCP subnet configuration should provide the network parameters required by clients.

Typical parameters include:

- Address allocation range.
- Default gateway.
- DNS server addresses.
- Lease lifetime.
- Other site-specific DHCP options where required.

For the INFRA network, the current documented DHCP design uses:

- Address pool: `10.20.20.100 - 10.20.20.200`
- Router: `10.20.20.1`
- DNS servers: `10.20.20.10`, `10.20.20.11`

Automation and DMZ scopes must provide the corresponding gateway and DNS parameters for their respective networks.

---

## Firewall Requirements

DHCP relay traffic crosses a network security boundary and must therefore be permitted by the relevant firewall policy.

The firewall must allow the relay to communicate with the authorized DHCP service.

The exact rule implementation depends on the OPNsense interface and relay configuration.

The operational requirement is:

Client DHCP request
→ OPNsense relay
→ permitted DHCP traffic
→ DNS01/DNS02
→ DHCP response
→ permitted return traffic
→ relay
→ client

A DHCP failure can therefore result from either the relay configuration or firewall policy.

The DHCP service itself should not be changed until the network path has been verified.

---

## DHCP Relay Verification Model

DHCP verification should be performed in layers rather than treating a client receiving an address as the only proof of correct operation.

### Layer 1 — Client Interface

Verify that the client interface is:

- Enabled.
- Connected to the expected network.
- Configured for DHCP.

Confirm the client is actually attached to the intended VLAN or virtual network.

---

### Layer 2 — Client Broadcast

Confirm that the client is generating DHCP traffic when requesting an address.

The initial DHCP discovery is a broadcast and exists only within the local Layer-2 segment until received by the relay.

This confirms that the problem has not originated on the client itself.

---

### Layer 3 — Relay Interface

Verify that the appropriate OPNsense interface:

- Has the expected gateway address.
- Is operational.
- Is associated with the expected network.
- Has DHCP relay configured where required.

For the lab:

Automation gateway:

`10.20.50.1`

DMZ gateway:

`10.20.60.1`

---

### Layer 4 — Routing

Verify that OPNsense can reach the DHCP service network.

The relevant destination addresses are:

- `10.20.20.10`
- `10.20.20.11`

A relay cannot successfully deliver DHCP traffic if the Layer-3 path to the DHCP servers is unavailable.

---

### Layer 5 — Firewall

Verify that the relevant OPNsense firewall policy permits the required DHCP relay traffic.

Check the interface rules and firewall logs when requests are not reaching the DHCP service.

Do not assume that a working IP route means the firewall is allowing the application traffic.

---

### Layer 6 — Kea Service

Verify the Kea DHCP service on DNS01 and DNS02.

DNS01 uses the service:

`kea-dhcp4-server.service`

DNS02 uses the service:

`kea-dhcp4.service`

The service naming difference is platform/package-specific and must not be treated as a configuration error by itself.

The important verification points are:

- Service is active.
- Configuration loads successfully.
- Expected DHCP subnets are present.
- HA state is healthy where applicable.
- DHCP requests are being processed.

---

### Layer 7 — Client Lease

Finally, verify that the client receives:

- An address from the correct subnet.
- The expected default gateway.
- The expected DNS servers.
- A valid lease lifetime.

For example, an Automation client should receive an address from:

`10.20.50.0/24`

and use:

`10.20.50.1`

as its default gateway.

A DMZ client should receive an address from:

`10.20.60.0/24`

and use:

`10.20.60.1`

as its default gateway.

---

## Evidence-Based Verification

A successful DHCP lease is useful evidence, but production troubleshooting should collect evidence from more than one layer.

Useful evidence includes:

- Client interface state.
- Client DHCP lease information.
- OPNsense interface status.
- OPNsense DHCP relay configuration.
- OPNsense firewall logs.
- Route information.
- Kea service status.
- Kea configuration validation.
- Kea service logs.
- DHCP lease information.
- HA state on DNS01/DNS02.

The objective is to identify the first failed layer rather than repeatedly restarting services.

---

## Configuration Versus Availability

A configured DHCP relay does not prove that DHCP is operational.

Likewise:

- A configured Kea subnet does not prove that requests reach Kea.
- A running Kea service does not prove that the relay can reach it.
- A reachable DHCP server does not prove that firewall policy permits DHCP traffic.
- A successful DHCP lease does not by itself prove that DNS or application connectivity is working.

The complete service path must be verified.

---


## DHCP Failure Scenarios

DHCP failures should be investigated from the client toward the DHCP service rather than immediately restarting Kea or changing configuration.

The first objective is to identify the first layer where expected traffic or state disappears.

---

### Client Receives No Address

Possible causes include:

- Client interface is down.
- Client is connected to the wrong network.
- DHCP client is not running.
- DHCP broadcast is not reaching the relay.
- DHCP relay is not configured on the correct interface.
- Firewall policy blocks DHCP traffic.
- Routing toward the DHCP servers is unavailable.
- Kea service is unavailable.
- Kea does not have a matching subnet definition.
- DHCP HA state is unhealthy.

The correct response is to isolate the failure layer rather than changing several components simultaneously.

---

### Client Receives an Address From the Wrong Network

If a client receives an address outside the expected subnet, investigate:

1. Client network attachment.
2. OPNsense interface assignment.
3. DHCP relay interface.
4. Relay destination.
5. Kea subnet definitions.
6. DHCP options.
7. Existing leases or stale client state.

For example, an Automation client should not receive an address from the INFRA pool merely because the DHCP server is located in INFRA.

The relay information must allow Kea to identify the originating client subnet correctly.

---

### DHCP Relay Configured but No Lease

If the relay is configured but clients still do not receive leases, verify the path in this order:

1. Client interface.
2. Client DHCP broadcast.
3. OPNsense relay configuration.
4. OPNsense interface state.
5. Route to DNS01/DNS02.
6. Firewall policy.
7. Kea service state.
8. Kea subnet configuration.
9. Kea logs.
10. DHCP lease state.

This order reduces unnecessary configuration changes and helps establish the first failed layer.

---

### Kea Service Running but DHCP Fails

A running systemd service is not sufficient evidence that DHCP is operational.

Verify:

- Configuration validation succeeds.
- The expected subnet definitions are loaded.
- The service is listening as expected.
- DHCP logs show normal operation.
- HA state is healthy where applicable.
- Requests from the relay are being processed.

A service can be active while a specific subnet, relay path, firewall rule, or DHCP option remains incorrect.

---

### Firewall Blocks DHCP Traffic

If client broadcasts reach the relay but the DHCP servers do not receive the request, inspect firewall policy.

Check:

- Source interface.
- Source network.
- Destination DHCP server.
- DHCP protocol/ports.
- Applicable interface rules.
- Firewall logs.
- Return traffic.

Do not weaken firewall policy broadly as a troubleshooting shortcut.

The rule should permit only the traffic required by the intended DHCP architecture.

---

### Routing Failure

If OPNsense cannot reach DNS01 or DNS02, DHCP relay cannot complete the service path.

Verify:

- OPNsense interface addresses.
- Routing table.
- Destination network.
- Gateway state.
- Reachability of `10.20.20.10`.
- Reachability of `10.20.20.11`.

Routing must be corrected before troubleshooting the DHCP application layer.

---

## DHCP Troubleshooting Workflow

Use the following workflow for a production-style DHCP incident.

### Step 1 — Identify the Affected Network

Determine whether the client is on:

- INFRA `10.20.20.0/24`
- Automation `10.20.50.0/24`
- DMZ `10.20.60.0/24`

This immediately establishes whether DHCP relay should be involved.

---

### Step 2 — Verify Client Connectivity

Confirm:

- Network interface is present.
- Interface is enabled.
- Link is active.
- Client is attached to the expected network.
- DHCP is enabled.

Do not begin by changing the DHCP server configuration.

---

### Step 3 — Verify the Gateway

Confirm the client-facing OPNsense interface has the expected address:

Automation:

`10.20.50.1`

DMZ:

`10.20.60.1`

If the gateway interface itself is unavailable, DHCP relay troubleshooting should stop at this layer until the gateway problem is resolved.

---

### Step 4 — Verify Relay Configuration

Confirm that DHCP relay is configured for the affected routed network.

Verify:

- Correct source interface.
- Correct DHCP server destination.
- Correct interface assignment.
- No conflicting DHCP service configuration.

---

### Step 5 — Verify the Network Path

Verify that the relay can reach the Kea service network.

The DHCP servers are:

`10.20.20.10`

`10.20.20.11`

Confirm the routing path before investigating application-level behavior.

---

### Step 6 — Verify Firewall Policy

Check whether OPNsense permits the required DHCP traffic.

Use firewall logs when necessary to determine whether packets are being blocked.

A firewall rule that exists in the configuration is not proof that the expected traffic is actually passing.

---

### Step 7 — Verify Kea

On DNS01, verify:

`kea-dhcp4-server.service`

On DNS02, verify:

`kea-dhcp4.service`

Then verify the configuration and logs.

Confirm that the expected subnet definitions are loaded.

---

### Step 8 — Verify DHCP HA

Where the Kea HA relationship is enabled, verify that DNS01 and DNS02 have healthy HA communication and an expected operational state.

Do not assume that two running Kea services automatically means DHCP HA is healthy.

---

### Step 9 — Verify the Lease

After the network and DHCP service path is confirmed, verify the client lease.

Confirm:

- Correct address.
- Correct subnet.
- Correct gateway.
- Correct DNS servers.
- Expected lease lifetime.

---

## Operational Recovery

The recovery procedure should change only the layer that has been identified as faulty.

Examples:

| Failure | Correct Recovery Direction |
|---|---|
| Client interface failure | Restore client network connectivity |
| Wrong OPNsense interface | Correct interface/network assignment |
| Relay missing | Configure relay on the affected routed interface |
| Incorrect relay destination | Correct authorized DHCP server destination |
| Route missing | Restore the required Layer-3 route |
| Firewall block | Correct the specific required policy |
| Kea configuration error | Correct and validate Kea configuration |
| Kea service failure | Restore the appropriate Kea service |
| HA communication failure | Restore connectivity/control-agent/HA configuration |
| Wrong DHCP scope | Correct the matching Kea subnet definition |

Avoid making unrelated changes during recovery.

The objective is controlled restoration with evidence of the original failure and verification of the corrected state.

---

## Change Validation

Any DHCP relay or Kea configuration change should be validated before being considered complete.

At minimum verify:

1. Configuration syntax.
2. Relevant service state.
3. Relevant OPNsense interface state.
4. Network reachability.
5. Firewall behavior.
6. DHCP request processing.
7. Client lease.
8. DHCP options.
9. HA state where applicable.

A change is complete only after the service path has been tested from the affected client network.

---

## Interview Scenario

### Scenario

A Linux VM on the Automation network suddenly stops receiving a DHCP address.

The Kea service on DNS01 appears to be running.

How would you troubleshoot the problem?

### Senior Troubleshooting Approach

Start by identifying the affected subnet.

The client is on:

`10.20.50.0/24`

Therefore DHCP relay is expected to be involved because the authoritative Kea servers are in:

`10.20.20.0/24`

I would first verify the client interface and confirm that it is actually connected to the Automation network.

Next I would verify the Automation gateway:

`10.20.50.1`

Then I would verify the DHCP relay configuration and confirm that the relay is forwarding requests toward DNS01/DNS02.

I would check the Layer-3 path and firewall policy before making changes to Kea.

After the network path is confirmed, I would check the Kea service, loaded subnet configuration, logs, and HA state.

Finally, I would renew the client lease and verify that it receives an address from the Automation scope with the expected gateway and DNS options.

### Interview Answer

> I would troubleshoot DHCP from the client toward the DHCP service instead of immediately restarting Kea. Because the client is on the Automation subnet, I would first verify the client interface and the `10.20.50.1` gateway, then verify DHCP relay configuration and the route and firewall path to DNS01 and DNS02. Once network forwarding is confirmed, I would verify Kea service state, the matching `10.20.50.0/24` subnet configuration, logs, and HA state. I would finish by renewing the client lease and validating the assigned address, gateway, and DNS options. This isolates the first failed layer and avoids making unrelated changes.

---

## Operational Principle

The DHCP relay implementation follows a simple operational rule:

> Do not troubleshoot DHCP as an isolated service.

DHCP depends on the complete path:

Client
→ Layer-2 network
→ Gateway
→ DHCP relay
→ Route
→ Firewall
→ Kea
→ DHCP response
→ Relay
→ Client

A production-oriented administrator verifies each dependency and uses evidence to identify the first failed layer.

---

## Related Documentation

Related networking documentation:

- `docs/02-networking/README.md`
- `docs/02-networking/network-segmentation.md`
- `docs/02-networking/routing-and-gateways.md`

Related architecture documentation:

- `docs/01-architecture/README.md`
- `docs/01-architecture/infrastructure-overview.md`
- `docs/01-architecture/network-topology.md`

The DHCP service implementation and high-availability behavior will be documented in the DHCP and high-availability sections of the wider infrastructure documentation.

---

