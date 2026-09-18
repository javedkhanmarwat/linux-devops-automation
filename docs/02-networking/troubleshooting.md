# Networking Troubleshooting

## Purpose

This document is the consolidated troubleshooting runbook for the
Linux-AIOps lab networking environment.

It combines the troubleshooting methodology for:

- Network interfaces
- VMware virtual networking
- IP addressing
- Gateways
- Routing
- DHCP
- DHCP relay
- Kea
- DNS reachability
- Firewall policy
- WireGuard
- Management connectivity
- TCP and UDP services
- Return paths
- Destination host firewalls
- Service availability

The objective is to provide a repeatable production-style method for
isolating network failures without making unnecessary changes.

---

## Troubleshooting Philosophy

The primary rule is:

    Do not change configuration until the failed layer has been identified.

Network failures often produce misleading symptoms.

For example:

    SSH fails
        |
        +--> routing problem
        +--> firewall problem
        +--> WireGuard problem
        +--> destination firewall
        +--> SSH service problem
        +--> DNS problem

Therefore the troubleshooting process starts with the network path and moves
toward the application.

The administrator should identify:

    Source
    Destination
    Protocol
    Port
    Expected path
    First failed layer

---

## Implemented Network Architecture

The lab contains:

    Management       10.20.10.0/24
    INFRA            10.20.20.0/24
    Automation       10.20.50.0/24
    DMZ              10.20.60.0/24
    WireGuard        10.255.255.0/30

Primary gateways:

    OPNsense-MGMT
    OPNsense-INFRA
      10.20.20.1
      10.20.50.1
      10.20.60.1

Important hosts:

    Jumpbox01        10.20.10.10
    DNS01            10.20.20.10
    DNS02            10.20.20.11
    Ansible01        10.20.50.10

WireGuard:

    OPNsense-INFRA   10.255.255.1/30
    OPNsense-MGMT    10.255.255.2/30

---

## Standard Troubleshooting Workflow

Use the following sequence for most network incidents:

    1. Define the symptom.
    2. Identify the source.
    3. Identify the destination.
    4. Identify the protocol and port.
    5. Draw the expected packet path.
    6. Verify the source interface.
    7. Verify source addressing.
    8. Verify the local gateway.
    9. Verify routing.
    10. Verify WireGuard if applicable.
    11. Verify firewall policy.
    12. Verify destination reachability.
    13. Verify destination service.
    14. Verify return traffic.
    15. Make the smallest required change.
    16. Retest.
    17. Record evidence.

The first failed layer should become the focus of the investigation.

---

## Step 1 — Define the Failure

Before running commands, describe the failure precisely.

Bad description:

    Network is not working.

Useful description:

    Jumpbox01 cannot establish SSH to DNS01 over the Management-to-INFRA
    WireGuard path.

Better description:

    Source: 10.20.10.10
    Destination: 10.20.20.10
    Protocol: TCP
    Port: 22
    Expected path:
      Jumpbox01 -> OPNsense-MGMT -> WireGuard -> OPNsense-INFRA -> DNS01
    Actual result:
      TCP connection fails

This immediately limits the troubleshooting scope.

---

## Step 2 — Identify the Network Boundary

Determine which networks are involved.

Examples:

    Management -> INFRA
    Management -> Automation
    Automation -> INFRA
    Automation -> DMZ
    INFRA -> DMZ
    DMZ -> INFRA

Do not assume that networks should communicate simply because routing exists.

The firewall policy determines which flows are authorized.

---

## Step 3 — Verify the Source Host

On Linux:

    ip link
    ip addr
    ip route

Verify:

- expected interface exists,
- interface is up,
- address is correct,
- subnet prefix is correct,
- default route exists,
- DNS configuration is appropriate if hostname resolution is involved.

A source-side configuration failure should be fixed before troubleshooting
the remote destination.

---

# VMware and Virtual Network Troubleshooting

## VMware Network Attachment Failure

A virtual machine can have a valid Linux configuration but still be attached
to the wrong VMware network.

Symptoms may include:

- no DHCP lease,
- unexpected IP address,
- inability to reach the gateway,
- inability to reach other hosts,
- interface appears up but traffic does not leave the VM.

Verify the VM's virtual network adapter assignment.

The lab uses:

    VMnet18 -> INFRA
    VMnet19 -> Automation
    VMnet17 -> DMZ
    VMnet8  -> NAT/legacy lab connectivity

VMware DHCP is disabled for the lab networks where Kea is authoritative.

Therefore a missing DHCP lease must not automatically be interpreted as a
Kea failure.

First confirm:

    VM network adapter
        ->
    correct VMnet
        ->
    expected subnet

---

## Wrong VMnet

Example:

    Expected:
      Ansible01 -> VMnet19 -> 10.20.50.0/24

Observed:

      Ansible01 -> wrong VMnet

Symptoms:

    no 10.20.50.x address
    wrong gateway
    no expected DHCP traffic

Corrective action:

    Attach the VM to the intended VMnet.
    Verify the interface.
    Renew DHCP if appropriate.
    Verify the resulting address and route.

Do not modify Kea configuration until the virtual network attachment is
confirmed.

---

## VMware DHCP Disabled

The lab intentionally uses Kea as the authoritative DHCP service.

Therefore VMware DHCP must not be treated as the DHCP authority for:

    INFRA
    Automation
    DMZ

A client receiving an address from an unexpected DHCP source should trigger
an investigation of DHCP authority and network attachment.

---

# Linux Interface Troubleshooting

## Interface Missing

Symptoms:

    ip link

does not show the expected interface.

Investigate:

- VM hardware configuration,
- virtual NIC attachment,
- operating system device detection,
- network configuration.

Do not immediately change IP settings when the interface itself is missing.

---

## Interface Down

Check:

    ip link

If the expected interface exists but is down, verify why before changing
persistent configuration.

For a temporary administrative test, an interface may be brought up when
appropriate.

Then verify:

    ip link
    ip addr

Persistent configuration should be corrected separately.

---

## Incorrect IP Address

Symptoms:

- local gateway unreachable,
- wrong subnet,
- wrong DHCP scope,
- remote network unavailable.

Verify:

    ip addr
    ip route

Compare the result with the intended network.

---

# Gateway Troubleshooting

## Local Gateway Unreachable

Example:

    Ansible01
        ->
    10.20.50.1

fails.

Investigate in this order:

    interface
    IP address
    subnet mask
    virtual network
    gateway interface
    firewall policy

Do not troubleshoot WireGuard or DNS first.

If the client cannot reach its own gateway, remote routing is not the first
problem.

---

## Incorrect Default Gateway

Symptoms:

- local subnet works,
- remote networks fail,
- traffic exits through an unexpected router.

Verify:

    ip route

The default gateway must match the network design.

Expected gateways include:

    INFRA       10.20.20.1
    Automation  10.20.50.1
    DMZ         10.20.60.1

The Management gateway belongs to OPNsense-MGMT.

---

# Routing Troubleshooting

## Missing Route

Symptoms:

- gateway reachable,
- destination network unreachable,
- packets use the wrong interface.

Verify:

    ip route
    ip route get <destination>

Determine whether the expected next hop is being selected.

---

## Incorrect Route

Symptoms:

- traffic reaches the wrong router,
- asymmetric traffic,
- intermittent connectivity,
- destination never receives traffic.

Compare:

    source routing
    destination routing
    return routing

Correct the smallest routing configuration necessary.

---

## Missing Return Route

Symptoms:

    Request reaches destination
    Response never reaches source

Investigate:

- destination default gateway,
- routing table,
- firewall state,
- WireGuard AllowedIPs,
- OPNsense routes.

Never conclude that routing works only because the destination receives
packets.

The return path is part of the connection.

---

# DHCP Troubleshooting

## DHCP Architecture

The authoritative DHCP service is:

    DNS01
    DNS02

using Kea.

OPNsense provides:

    routing
    DHCP relay
    firewall enforcement

where required.

OPNsense does not replace Kea with DHCP reservations.

---

## DHCP Failure Classification

A DHCP failure can occur at several stages:

    Client
      ->
    Layer-2 broadcast
      ->
    OPNsense relay
      ->
    Routed path
      ->
    DNS01/DNS02
      ->
    Kea
      ->
    DHCP response
      ->
    Relay
      ->
    Client

The investigation should identify the first missing stage.

---

## Client Gets No Address

Check:

    ip addr
    ip link

Then determine whether the client is actually attached to the expected
network.

Next verify:

    OPNsense relay
    firewall policy
    Kea service
    Kea subnet configuration
    DHCP lease activity

Do not immediately restart Kea.

---

## Client Gets Address From Wrong Scope

Symptoms:

    Client is on Automation
    but receives an INFRA address

or:

    Client is on DMZ
    but receives an unrelated address

Investigate:

- VMnet attachment,
- network interface,
- DHCP relay interface,
- relay destination,
- Kea subnet definitions,
- unexpected DHCP server,
- stale lease.

The first question is:

    Which network is the client actually connected to?

---

## Automation DHCP Failure

Expected network:

    10.20.50.0/24

Expected gateway:

    10.20.50.1

Expected Ansible01 address in the implemented lab:

    10.20.50.10

The path is:

    Ansible01
        ->
    OPNsense-INFRA Automation interface
        ->
    DHCP relay
        ->
    DNS01/DNS02
        ->
    Kea Automation subnet

Verify the relay before changing the Kea scope.

---

## DMZ DHCP Failure

Expected network:

    10.20.60.0/24

Expected gateway:

    10.20.60.1

The same relay methodology applies.

Do not copy the Automation configuration blindly.

Verify the actual DMZ interface, relay configuration, and Kea subnet.

---

# Kea Troubleshooting

## Kea Configuration Test

Always validate Kea configuration before restarting the service after a
configuration change.

Use the configuration validation method appropriate to the installed Kea
version.

The principle is:

    validate
        ->
    restart/reload
        ->
    verify service
        ->
    verify leases

Do not assume that a successful file edit means Kea will accept the
configuration.

---

## Kea Service Name Differences

The lab contains a real service-name difference between DNS01 and DNS02.

DNS01 uses:

    kea-dhcp4-server.service

DNS02 uses:

    kea-dhcp4.service

Therefore troubleshooting must verify the actual unit name on each host.

Do not assume both hosts use identical systemd unit names.

---

## Kea Service Running but DHCP Fails

A running service does not prove correct DHCP operation.

Investigate:

- configured subnets,
- interface/relay path,
- lease database,
- firewall,
- logs,
- HA state,
- client request arrival.

A service can be active while the network path prevents clients from reaching
it.

---

## Kea Subnet Selection

Kea must select the correct subnet for the incoming DHCP request.

For relayed requests, the relay information is important.

Verify that:

    Automation -> Automation subnet
    DMZ -> DMZ subnet
    INFRA -> INFRA subnet

A valid Kea configuration with an incorrectly identified client network can
still produce an incorrect operational result.

---

# Kea HA Troubleshooting

## HA Failure Model

The lab uses DNS01 and DNS02 as DHCP servers with HA.

When troubleshooting HA, distinguish:

    DHCP service failure

from:

    HA synchronization failure

from:

    client-to-server network failure

These are separate problems.

---

## One Server Active, Other Unavailable

Check:

- DHCP service state,
- HA control agent,
- network connectivity between DNS01/DNS02,
- HA state,
- logs,
- lease synchronization.

Do not change client DHCP configuration simply because one server is
temporarily unavailable.

---

## HA Appears Healthy but Client Has No Lease

A healthy HA state does not prove that the client can reach the DHCP
servers.

Trace:

    client
      ->
    relay
      ->
    DHCP server
      ->
    Kea

Then verify HA separately.

---

# Kea Control-Agent Socket Troubleshooting

A real DNS02 configuration issue occurred with the Kea control-agent socket
path.

The affected configuration used:

    /run/kea/kea4-ctrl-socket

The installed DNS02 Kea environment reported that the supported path was:

    /var/run/kea

This caused a configuration/startup failure.

The operational lesson is:

    Do not assume identical package/runtime paths across different systems.

When a service fails after a configuration change:

1. Read the actual error.
2. Identify the unsupported setting.
3. Compare it with the installed environment.
4. Correct only that setting.
5. Validate the configuration.
6. Restart the service.
7. Verify service and HA state.

This is preferable to replacing the entire configuration without evidence.

---

# DNS Reachability Troubleshooting

## DNS Server Unreachable

First test the DNS server IP directly.

For example:

    ping -c 4 10.20.20.10

or an appropriate TCP/UDP service test.

If the DNS server itself is unreachable, investigate:

    routing
    firewall
    host interface
    destination host

Do not begin by changing DNS records.

---

## DNS Server Reachable but Name Resolution Fails

Separate:

    network reachability

from:

    DNS service

from:

    DNS record

Test the server directly.

Example:

    dig @10.20.20.10 ansible01.linux-aiops.online

Then compare with:

    dig @10.20.20.11 ansible01.linux-aiops.online

If direct queries work but the host cannot resolve names normally, inspect
the client resolver configuration.

---

## DNS Name Resolves but Connection Fails

This indicates that DNS may be working while another layer is failing.

Determine:

    resolved address
        ->
    route
        ->
    firewall
        ->
    destination service

Do not modify DNS merely because the application connection fails.

---

# Firewall Troubleshooting

## Firewall Rule Exists but Traffic Fails

A rule existing in the configuration does not prove that it matches the
packet.

Verify:

    interface
    direction
    source
    destination
    protocol
    port
    rule order
    logging

Then generate controlled traffic and inspect the result.

---

## Required Traffic Blocked

Identify the exact flow.

Example:

    Jumpbox01
      ->
    DNS01
      TCP/22

Then determine which firewall boundary handles the traffic.

Check both:

    Management firewall
    Infrastructure firewall

where applicable.

---

## Unintended Traffic Allowed

If traffic that should be blocked succeeds:

1. Identify the matching rule.
2. Check rule order.
3. Check source/destination scope.
4. Check protocol/port.
5. Remove or narrow the unnecessary permission.
6. Retest both permitted and denied flows.

Do not solve an over-permission problem by disabling the firewall.

---

## Temporary Firewall Rules

During troubleshooting, a temporary rule may be required to isolate a
failure.

Such a rule must be:

    clearly identified
    narrowly scoped
    logged where appropriate
    tested
    removed or formalized after troubleshooting

Temporary access must not silently become permanent production access.

---

# WireGuard Troubleshooting

## WireGuard Architecture

The tunnel is:

    OPNsense-MGMT
        10.255.255.2/30
             |
             |
        WireGuard
             |
             |
    OPNsense-INFRA
        10.255.255.1/30

WAN endpoints:

    OPNsense-MGMT:  192.168.100.5
    OPNsense-INFRA: 192.168.100.8

WireGuard uses:

    UDP/51820

---

## WireGuard Failure Layers

Troubleshoot in this order:

    Interface
      ->
    Peer
      ->
    Endpoint
      ->
    UDP/51820
      ->
    Handshake
      ->
    Transfer counters
      ->
    AllowedIPs
      ->
    Routing
      ->
    Firewall
      ->
    Destination
      ->
    Service

This prevents mixing tunnel-establishment problems with application
problems.

---

## Real Incident: No Handshake

The lab experienced a real incident where:

- WireGuard was enabled on both OPNsense systems.
- Interfaces appeared operational.
- Peer configurations were present.
- No recent handshake was observed.
- Expected transfer counters were not increasing.
- Connectivity tests showed 100% packet loss.
- Packet capture did not initially show the expected packet flow.

The correct response was to troubleshoot the tunnel path rather than
immediately rebooting Windows hosts.

The exact root cause should only be documented as confirmed if supported by
the captured evidence.

The operational evidence establishes that the tunnel was not exchanging the
expected traffic at that stage.

---

## No Handshake Troubleshooting

Check:

    peer public key
    endpoint address
    endpoint port
    local listen port
    AllowedIPs
    WAN firewall
    UDP/51820
    interface state
    packet capture

Do not begin with SSH or DNS.

The tunnel must establish before routed management traffic can be evaluated.

---

## Handshake Exists but Management Fails

If the handshake is recent and transfer counters increase, move to:

    AllowedIPs
    routing
    firewall policy
    destination firewall
    destination service
    return path

This is a different failure class from a missing handshake.

---

## WireGuard AllowedIPs Problem

The implemented peer relationship includes:

    OPNsense-INFRA peer:
      10.255.255.2/32
      10.20.10.0/24

    OPNsense-MGMT peer:
      10.255.255.1/32
      10.20.20.0/24

Incorrect AllowedIPs can cause traffic to be associated with the wrong
routing decision.

Verify them against the actual architecture before changing them.

---

## WireGuard Packet Capture

If there is no handshake:

    inspect WAN UDP/51820 traffic

If the handshake exists but routed traffic fails:

    inspect WireGuard interface
    inspect destination interface
    inspect return path

The goal is to identify where the packet disappears.

---

## WireGuard Recovery Without Host Reboot

The lab's WireGuard incident was recovered without rebooting the Windows
hosts.

The preferred operational approach is:

    identify failed layer
        ->
    correct affected network configuration
        ->
    reload/reapply affected service
        ->
    verify handshake
        ->
    verify counters
        ->
    verify routing
        ->
    verify application

A reboot should not be the default response to a network configuration
failure.

---

# Management Connectivity Troubleshooting

## Expected Management Path

The intended administrative path is:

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

A failure anywhere in this chain can appear as:

    SSH unavailable

Therefore test from the beginning of the path.

---

## Jumpbox Reachable but INFRA Unreachable

Verify:

    Jumpbox IP
    Management gateway
    WireGuard handshake
    Management route
    INFRA route
    firewall policy
    destination host

Do not change SSH configuration until network connectivity is proven.

---

## SSH Failure

First test the IP address.

Then test the TCP service:

    nc -vz <destination-ip> 22

If TCP/22 is reachable but SSH authentication fails, the problem has moved
above the network layer.

If TCP/22 is not reachable, continue investigating:

    route
    firewall
    destination firewall
    SSH listener

---

# TCP Troubleshooting

## TCP Connection Refused

Usually indicates that the destination is reachable but no application is
accepting the connection on that port.

Investigate:

    service status
    listening socket
    host firewall
    application configuration

Do not automatically modify network routing.

---

## TCP Connection Timeout

A timeout can indicate:

    firewall drop
    routing failure
    destination unreachable
    return-path problem

Use packet capture and firewall logs to distinguish these cases.

---

# UDP Troubleshooting

UDP has no TCP-style connection establishment.

Therefore a UDP failure must be evaluated using:

    packet capture
    firewall logs
    service logs
    counters
    application behavior

WireGuard is the primary UDP example in this lab.

---

# Destination Host Troubleshooting

## Destination Host Reachable but Service Unavailable

Verify:

    ss -lntup

or an equivalent available command.

Then verify:

    service state
    host firewall
    application logs

A reachable host does not prove that the requested application is healthy.

---

## Destination Host Firewall

The network firewall may permit traffic while the destination operating
system blocks it.

The complete path can therefore be:

    source
      ->
    OPNsense
      ->
    destination host
      ->
    host firewall
      X

When this occurs, changing OPNsense rules may not solve the problem.

---

# Return-Path Troubleshooting

## Request Leaves but Response Does Not Return

Verify:

    destination gateway
    destination route
    OPNsense return route
    WireGuard AllowedIPs
    firewall state
    destination firewall

This is especially important across routed networks.

---

# Packet Capture Methodology

Packet capture should be used to answer a specific question.

Examples:

    Did UDP/51820 leave the WAN interface?

    Did the DHCP request reach the relay?

    Did the relay forward the DHCP request?

    Did TCP/22 reach the destination?

    Did the destination send a response?

Capture at the narrowest useful point.

Do not collect large captures without a hypothesis.

---

# Log Correlation

Network troubleshooting should correlate evidence from multiple layers.

Useful evidence sources include:

    Linux kernel/network logs
    systemd service logs
    Kea logs
    BIND logs
    OPNsense firewall logs
    WireGuard status
    packet capture
    service logs

A single log message should not automatically be treated as the root cause.

Correlate:

    timestamp
    source
    destination
    protocol
    observed action

---

# Common Symptom Matrix

| Symptom | First Areas to Check |
|---|---|
| No IP address | VMnet, interface, DHCP |
| Wrong IP subnet | VMnet, DHCP scope, relay |
| Gateway unreachable | interface, IP, prefix, VMnet, gateway |
| Gateway works but remote network fails | route, firewall, WireGuard |
| No WireGuard handshake | endpoint, UDP/51820, peer, firewall |
| Handshake works but remote host fails | AllowedIPs, route, firewall |
| Ping fails but TCP works | ICMP policy |
| TCP timeout | firewall, route, return path |
| TCP refused | destination service/listener |
| DNS server unreachable | route, firewall, host |
| DNS server reachable but lookup fails | DNS service/configuration |
| DHCP relay configured but no lease | relay, firewall, Kea, subnet |
| Kea active but no lease | relay path, subnet selection, logs |
| One DHCP HA node fails | service, HA, control agent |
| Remote host receives request but no response | return path, host firewall |
| Application fails after network test succeeds | service/application layer |

---

# Change Discipline

Never make several unrelated changes at once during an incident.

Bad approach:

    change firewall
    change route
    restart Kea
    restart WireGuard
    reboot host

This destroys evidence.

Better approach:

    identify failed layer
        ->
    make one targeted change
        ->
    retest
        ->
    compare evidence

This preserves causality.

---

# Recovery Discipline

When a corrective change is made:

1. Record the original state.
2. Make the smallest change.
3. Validate configuration.
4. Reload/restart only the affected service if required.
5. Verify immediate state.
6. Verify end-to-end connectivity.
7. Verify unrelated paths.
8. Remove temporary changes.
9. Document the final state.

---

# Incident Documentation

Every significant networking incident should record:

    Date/time
    Symptom
    Source
    Destination
    Expected path
    Observed result
    First failed layer
    Evidence
    Root cause if confirmed
    Corrective action
    Verification
    Preventive action

If the root cause cannot be conclusively proven, document:

    Confirmed observations

separately from:

    Possible causes

Do not convert a hypothesis into a documented fact.

---

# Real Lab Incident Summary

## Incident 1 — WireGuard No Handshake

Observed:

    WireGuard enabled
    No recent handshake
    No expected transfer
    100% packet loss
    No expected packet flow in capture

Response:

    Verify endpoint
    Verify peer
    Verify UDP/51820
    Verify firewall
    Verify tunnel state
    Inspect packet flow
    Correct affected configuration
    Retest

Recovery was achieved without rebooting the Windows hosts.

---

## Incident 2 — DHCP Automation Network

The Automation network required a Kea subnet because DHCP authority is provided
by DNS01/DNS02 rather than VMware DHCP.

The intended network is:

    10.20.50.0/24

Gateway:

    10.20.50.1

The relay boundary is:

    Automation
        ->
    OPNsense-INFRA
        ->
    DNS01/DNS02
        ->
    Kea

The operational lesson is that creating a subnet in Kea is necessary but
does not by itself prove that a client can obtain a lease.

The complete relay path must be verified.

---

## Incident 3 — DHCP DMZ Scope

The DMZ network also required its own Kea subnet:

    10.20.60.0/24

The same principle applies:

    network attachment
        ->
    relay
        ->
    Kea
        ->
    lease

A correct Kea configuration does not eliminate the need to verify the
network path.

---

## Incident 4 — DNS02 Kea Control-Agent Socket

DNS02 experienced a Kea startup failure after a control-agent socket path
was configured under:

    /run/kea

The installed environment reported support for:

    /var/run/kea

The issue was resolved by aligning the configuration with the actual runtime
environment.

The lesson is to use the service's actual error message and installed
environment rather than assuming that paths are identical across hosts.

---

# Avoiding Unnecessary Reboots

A reboot should not be the first troubleshooting step for:

- WireGuard failure
- DHCP relay failure
- firewall policy failure
- routing failure
- DNS service failure
- Kea configuration failure

First identify whether the problem can be resolved through:

    configuration correction
    service reload
    service restart
    interface reconfiguration
    firewall rule correction
    route correction

Reboot only when there is a justified operational reason.

---

# Verification After Recovery

A recovery is incomplete until the original failure is retested.

Verify:

    source
    gateway
    route
    tunnel if applicable
    firewall
    destination
    service
    return path

Also verify that the corrective change did not break another network.

---

# Production Troubleshooting Checklist

## Source

- [ ] Correct host identified
- [ ] Correct source IP confirmed
- [ ] Interface operational
- [ ] Correct subnet confirmed

## Gateway

- [ ] Local gateway reachable
- [ ] Correct default route
- [ ] Expected next hop confirmed

## Routing

- [ ] Destination route exists
- [ ] Return route exists
- [ ] No unexpected route overrides traffic

## DHCP

- [ ] Correct network attachment
- [ ] Correct relay
- [ ] Correct Kea subnet
- [ ] Correct lease
- [ ] HA state verified when relevant

## DNS

- [ ] DNS server reachable
- [ ] DNS service responds
- [ ] Record is correct
- [ ] Client resolver is correct

## Firewall

- [ ] Source verified
- [ ] Destination verified
- [ ] Protocol verified
- [ ] Port verified
- [ ] Correct interface
- [ ] Correct rule order
- [ ] Logs reviewed when required

## WireGuard

- [ ] Interface enabled
- [ ] Peer present
- [ ] Endpoint correct
- [ ] UDP/51820 permitted
- [ ] Handshake recent
- [ ] Transfer counters increase
- [ ] AllowedIPs correct
- [ ] Routed network reachable

## Destination

- [ ] Host reachable
- [ ] Service listening
- [ ] Host firewall checked
- [ ] Application responding

## Recovery

- [ ] Corrective change recorded
- [ ] End-to-end test passed
- [ ] Return path verified
- [ ] Temporary rules removed
- [ ] Evidence recorded

---

# Senior Troubleshooting Method

A senior administrator should demonstrate controlled reasoning rather than
command memorization.

The approach is:

    Observe
      ->
    Define
      ->
    Isolate
      ->
    Verify
      ->
    Change
      ->
    Retest
      ->
    Document

The administrator should be able to explain why each test is being
performed.

For example:

    ip route get

is useful because it answers:

    Which route will the host use for this destination?

A WireGuard handshake check answers:

    Are the peers establishing the encrypted tunnel?

A firewall log answers:

    Did the firewall evaluate and block or allow the traffic?

A TCP test answers:

    Can the specific service port be reached?

Each tool should therefore answer a specific operational question.

---

# Interview Scenario 1 — No Connectivity

### Scenario

A Linux administrator reports that an Infrastructure server cannot be reached
from the Management network.

### Approach

    Identify source
    Identify destination
    Verify source interface
    Verify gateway
    Verify route
    Verify WireGuard
    Verify firewall
    Verify destination
    Verify service
    Verify return path

### Interview Answer

> I would first define the source, destination, protocol, and expected path.
> Then I would verify the source interface, IP configuration, gateway, and
> route. If the traffic crosses WireGuard, I would verify the peer handshake
> and transfer counters. After that I would check firewall policy and logs,
> then test the destination service. Finally I would verify the return path.
> I would make the smallest required change based on evidence and retest the
> complete path.

---

# Interview Scenario 2 — DHCP Client Has No Address

### Scenario

An Automation VM does not receive a DHCP address.

### Approach

    Confirm VMnet19
      ->
    Confirm interface
      ->
    Confirm DHCP request
      ->
    Confirm OPNsense relay
      ->
    Confirm firewall
      ->
    Confirm DNS01/DNS02
      ->
    Confirm Kea subnet
      ->
    Confirm lease

### Interview Answer

> I would first confirm that the VM is attached to the correct Automation
> network because VMware DHCP is not the authoritative DHCP service in this
> environment. Then I would verify the client interface and DHCP request,
> followed by the OPNsense relay and firewall path. On DNS01 and DNS02 I would
> verify the Kea service, subnet configuration, and lease activity. I would
> avoid changing the DHCP configuration until I knew which stage of the
> request path was failing.

---

# Interview Scenario 3 — WireGuard Has No Handshake

### Scenario

Both OPNsense systems show WireGuard enabled, but there is no recent
handshake.

### Interview Answer

> I would treat this as a tunnel-establishment problem first. I would verify
> the peer public keys, endpoint addresses, UDP/51820, listening ports, WAN
> firewall rules, and interface state. I would then use packet counters and
> packet capture to determine whether WireGuard traffic is leaving and
> arriving. Once the handshake is restored, I would move to AllowedIPs,
> routing, firewall policy, and finally application connectivity.

---

# Interview Scenario 4 — Handshake Works but SSH Fails

### Scenario

WireGuard shows a recent handshake and increasing counters, but Jumpbox01
cannot SSH to an Infrastructure host.

### Interview Answer

> Since the handshake is healthy, I would move above the tunnel-establishment
> layer. I would verify the Management route to the Infrastructure subnet,
> the Infrastructure return route, firewall policy on both sides, the
> destination host firewall, and whether TCP/22 is listening. I would not
> replace the WireGuard configuration unless the evidence showed a tunnel
> routing problem.

---

# Operational Principles

1. Start with evidence.
2. Define the exact traffic flow.
3. Troubleshoot from the source toward the destination.
4. Find the first failed layer.
5. Do not confuse symptoms with root causes.
6. Do not assume service failure when network failure is possible.
7. Do not assume firewall failure when routing has not been verified.
8. Do not assume DHCP failure before checking network attachment and relay.
9. Do not assume DNS failure when the DNS server itself is unreachable.
10. Do not assume WireGuard is healthy because the interface is enabled.
11. Do not assume a handshake proves application connectivity.
12. Always verify the return path.
13. Make one controlled change at a time.
14. Avoid unnecessary reboots.
15. Remove temporary troubleshooting changes.
16. Record evidence and confirmed root cause separately from hypotheses.
17. Retest the original failure after recovery.
18. Verify that unrelated network paths remain healthy.

---

## Related Documentation

- docs/02-networking/README.md
- docs/02-networking/network-segmentation.md
- docs/02-networking/routing-and-gateways.md
- docs/02-networking/dhcp-relay.md
- docs/02-networking/firewall-boundaries.md
- docs/02-networking/wireguard.md
- docs/02-networking/connectivity-verification.md

---

## Final Principle

A senior network troubleshooting process is not a collection of commands.

It is a controlled method for answering:

    What should happen?
    What actually happened?
    Where did the expected flow stop?
    What evidence proves it?
    What is the smallest safe correction?
    Did the correction restore the intended behavior?

The Linux-AIOps lab uses this method across virtual networking, routing,
DHCP, DNS reachability, firewalling, WireGuard, and application connectivity.

The goal is repeatable diagnosis, controlled recovery, and evidence that can
be explained during a production incident or technical interview.

---
