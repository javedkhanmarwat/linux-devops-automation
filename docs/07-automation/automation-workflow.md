# Ansible Automation Workflow and Operational Lifecycle

## 1. Purpose

This document defines the standard operational workflow for designing, validating, executing, verifying, troubleshooting, and documenting Ansible automation in the Linux-AIOps environment.

The workflow provides a repeatable lifecycle:

```text
Requirement
    |
    v
Understand Architecture
    |
    v
Identify Target Hosts
    |
    v
Select Playbook or Role
    |
    v
Define Variables
    |
    v
Validate Inventory
    |
    v
Validate Automation
    |
    v
Preview Changes
    |
    v
Execute
    |
    v
Verify Result
    |
    v
Troubleshoot if Required
    |
    v
Review Git Changes
    |
    v
Document
    |
    v
Commit
```

The objective is to make automation controlled and predictable rather than simply executing commands remotely.

---

## 2. Scope

This workflow applies to Ansible automation operated from:

```text
ansible01.linux-aiops.online
```

Repository:

```text
~/devops-lab
```

Current managed infrastructure:

```text
dns01 -> 10.20.20.10
dns02 -> 10.20.20.11
```

The workflow can later be extended to additional Linux infrastructure.

---

## 3. Core Principle

Ansible automation should implement a known desired state.

The operator should understand:

1. What needs to change.
2. Why it needs to change.
3. Which hosts are affected.
4. What configuration will be modified.
5. What validation is available.
6. What operational impact is possible.
7. How success will be verified.
8. How the change can be reversed if required.

The goal is not:

```text
Run a command remotely.
```

The goal is:

```text
Declare and verify the desired infrastructure state.
```

---

## 4. Automation Layers

The Linux-AIOps automation model separates responsibilities into layers:

```text
Architecture
    |
    v
Inventory
    |
    v
Variables
    |
    v
Playbooks
    |
    v
Roles
    |
    v
Modules
    |
    v
Managed Linux Systems
```

Each layer has a defined purpose.

### Architecture

Defines how the infrastructure is designed.

### Inventory

Defines which systems Ansible manages.

### Variables

Define environment- or host-specific values.

### Playbooks

Define automation workflows.

### Roles

Provide reusable implementation.

### Modules

Perform individual operations.

### Managed systems

Provide the actual infrastructure state.

---

## 5. Start With the Requirement

Before writing automation, define the requirement.

Example:

```text
Requirement:
Ensure the DNS service configuration is deployed consistently
to the intended DNS servers.
```

The requirement should identify:

* desired state
* target systems
* expected result
* operational risk
* validation method

Do not start by writing shell commands.

First determine what the desired infrastructure state actually is.

---

## 6. Review Existing Architecture

Before automating an infrastructure component, review the existing architecture documentation.

Relevant areas include:

```text
docs/01-architecture/
docs/02-networking/
docs/03-dns/
docs/04-dhcp/
docs/05-high-availability/
docs/06-backup-recovery/
```

This prevents automation from accidentally conflicting with the established architecture.

For example, the Linux-AIOps environment uses:

```text
Kea
    |
    +---- DHCP
    |
    +---- DDNS

BIND
    |
    +---- Authoritative DNS

OPNsense
    |
    +---- Routing
    +---- Firewall
    +---- DHCP relay where required
```

Automation must preserve these architectural responsibilities.

---

## 7. Confirm the Target Hosts

Identify the correct inventory group before executing automation.

View the inventory:

```bash
ansible-inventory --graph
```

List all hosts:

```bash
ansible all --list-hosts
```

Inspect a specific host:

```bash
ansible-inventory --host dns01
```

Example targeting:

```text
dns_servers
dns_primary
dns_secondary
```

Do not target `all` simply because it is convenient.

Use the smallest appropriate inventory group.

---

## 8. Targeting Principle

The target should be as narrow as practical.

For example:

```bash
ansible dns01 -m ansible.builtin.ping
```

is more controlled than:

```bash
ansible all -m ansible.builtin.ping
```

For a DNS-specific operation:

```yaml
hosts: dns_servers
```

is preferable to:

```yaml
hosts: all
```

unless the operation genuinely applies to every managed host.

Narrow targeting reduces accidental changes.

---

## 9. Select Playbook or Role

Choose the appropriate automation structure.

### Simple operation

Use a playbook when the operation is small and isolated.

### Reusable functionality

Use a role when:

* multiple playbooks require the same logic
* configuration is becoming complex
* templates are required
* handlers are required
* the function has a clear operational boundary

The design should avoid both extremes:

```text
One enormous playbook
```

and:

```text
Hundreds of unnecessary tiny roles
```

---

## 10. Define Desired State

Before implementation, describe the desired state.

Example:

```text
DNS01:
- BIND package installed
- authoritative configuration present
- zone configuration valid
- service enabled
- service active
```

This provides a clear automation target.

Each desired state should have an associated verification method.

---

## 11. Define Variables

Separate reusable logic from environment-specific values.

Example:

```yaml
dns_domain: linux-aiops.online
dns_primary_address: 10.20.20.10
dns_secondary_address: 10.20.20.11
```

The exact variable placement depends on scope.

Possible locations include:

```text
inventory/group_vars/
inventory/host_vars/
role defaults/
role vars/
```

Do not duplicate the same value across multiple files without a reason.

---

## 12. Check Existing Configuration First

Before changing a production-like system, inspect its current state.

Examples:

```bash
ansible dns_servers -m ansible.builtin.service_facts
```

For files:

```bash
ansible dns_servers -m ansible.builtin.stat \
  -a 'path=/etc/bind/named.conf'
```

For packages:

```bash
ansible dns_servers -m ansible.builtin.package_facts
```

The exact module should match the information required.

Automation should be based on observed state rather than assumptions.

---

## 13. Establish a Baseline

For important changes, record the current state.

Examples:

```bash
ansible dns_servers -m ansible.builtin.command \
  -a 'hostname -f' \
  -o
```

Service state:

```bash
ansible dns_servers -m ansible.builtin.service_facts
```

Configuration validation:

```bash
ansible dns_servers -m ansible.builtin.command \
  -a 'named-checkconf' \
  -o
```

Commands that only inspect state should normally be marked `changed_when: false` when implemented inside a playbook.

---

## 14. Build the Automation

Implement the smallest automation that achieves the desired state.

Prefer:

```text
Ansible module
```

over:

```text
shell command
```

For example:

```yaml
- name: Ensure configuration directory exists
  ansible.builtin.file:
    path: /etc/example
    state: directory
    mode: '0755'
```

Use `command` or `shell` only where a dedicated module is not appropriate.

---

## 15. Configuration File Workflow

For service configuration, use this pattern:

```text
Template or copy configuration
          |
          v
Validate configuration
          |
          v
Notify handler
          |
          v
Reload/restart service
          |
          v
Verify service
          |
          v
Verify functionality
```

Do not automatically restart a service after every playbook execution.

A service restart should normally be connected to an actual configuration change.

---

## 16. Syntax Validation

Before executing a playbook:

```bash
ansible-playbook --syntax-check playbooks/<playbook>.yml
```

This detects YAML and playbook-structure problems.

Syntax validation does not prove that:

* the target hosts are correct
* variables contain correct values
* modules will succeed
* the configuration will be valid
* the service will operate correctly

It is one validation layer, not the complete test.

---

## 17. Inventory Validation

Before execution:

```bash
ansible-inventory --graph
```

Then:

```bash
ansible-inventory --list
```

For a specific host:

```bash
ansible-inventory --host dns01
```

Confirm:

* host exists
* address is correct
* user is correct
* group membership is correct
* connection variables are correct

---

## 18. Connectivity Validation

Test Ansible connectivity:

```bash
ansible <target> -m ansible.builtin.ping
```

Example:

```bash
ansible dns_servers -m ansible.builtin.ping
```

Current verified managed nodes:

```text
dns01 | SUCCESS
dns02 | SUCCESS
```

If connectivity fails, do not immediately modify the playbook.

First troubleshoot the connection path.

---

## 19. Connection Troubleshooting Order

Use this sequence:

```text
1. Inventory
2. DNS/name resolution
3. Network reachability
4. TCP/22
5. SSH host key
6. SSH authentication
7. Remote user
8. Python interpreter
9. Ansible configuration
10. Module/playbook behavior
```

This prevents a network or SSH problem from being incorrectly diagnosed as an Ansible automation problem.

---

## 20. Direct SSH Verification

If Ansible connectivity fails, test SSH directly.

Example:

```bash
ssh -o PreferredAuthentications=publickey \
    -o PasswordAuthentication=no \
    -i ~/.ssh/id_ed25519 \
    javed@10.20.20.10 'hostname -f'
```

If direct SSH fails:

```text
Troubleshoot SSH first.
```

If direct SSH succeeds:

```text
Continue with Ansible-specific troubleshooting.
```

---

## 21. Check Mode

Where supported, preview the playbook:

```bash
ansible-playbook playbooks/<playbook>.yml --check
```

This can show which tasks would change.

For configuration files:

```bash
ansible-playbook playbooks/<playbook>.yml --check --diff
```

Check mode is useful but not a complete simulation.

Some modules or external commands cannot accurately predict all runtime behavior.

Critical changes still require real validation.

---

## 22. Diff Review

When using:

```bash
--diff
```

review the proposed configuration changes.

Look for:

* unexpected files
* unexpected values
* credentials or secrets
* incorrect addresses
* incorrect service settings
* unintended formatting changes

Do not expose sensitive values through terminal output or commit history.

---

## 23. Execute the Change

After validation:

```bash
ansible-playbook playbooks/<playbook>.yml
```

For controlled execution, target a specific group:

```bash
ansible-playbook playbooks/<playbook>.yml \
  --limit dns_servers
```

For a single host:

```bash
ansible-playbook playbooks/<playbook>.yml \
  --limit dns01
```

Use `--limit` carefully.

A restrictive limit can prevent required dependent hosts from being configured.

---

## 24. Execution Output

During execution, review:

```text
ok
changed
failed
skipped
unreachable
rescued
ignored
```

Important distinctions:

### `ok`

The desired state was already present or the task completed without changing it.

### `changed`

Ansible modified the target.

### `failed`

The task executed but did not achieve its expected result.

### `unreachable`

Ansible could not communicate with the host.

### `skipped`

The task condition did not require execution.

Do not treat `ok` alone as proof that the infrastructure is functionally correct.

---

## 25. Immediate Post-Change Verification

After execution, verify the affected system.

For example:

```bash
ansible dns_servers -m ansible.builtin.ping
```

Then verify the relevant service.

For BIND:

```bash
ansible dns_servers -m ansible.builtin.command \
  -a 'named-checkconf' \
  -o
```

Then verify the service:

```bash
ansible dns_servers -m ansible.builtin.service_facts
```

The exact verification commands must match the service being automated.

---

## 26. Functional Verification

Service status is not enough.

A service can be:

```text
active
```

while still failing its actual function.

For DNS automation, functional verification may include:

```bash
dig @10.20.20.10 linux-aiops.online SOA
```

and:

```bash
dig @10.20.20.11 linux-aiops.online SOA
```

For DHCP automation, verification may include:

* service state
* configuration validation
* lease behavior
* HA state
* client acquisition
* relevant logs

Functional verification should be defined for every important automation workflow.

---

## 27. Idempotency Verification

Run the same automation again after the first successful execution.

Example:

```bash
ansible-playbook playbooks/<playbook>.yml
```

The second run should normally produce fewer changes.

Expected pattern:

```text
First run:
changed > 0

Second run:
changed = 0
```

The exact result depends on the automation.

Unexpected repeated changes should be investigated.

---

## 28. Service Restart Verification

If a role or playbook changed a service configuration:

1. Confirm the configuration was changed.
2. Confirm validation succeeded.
3. Confirm the handler executed if required.
4. Confirm the service is active.
5. Confirm the service function works.

Do not assume:

```text
restart succeeded = application works
```

Application-level verification remains necessary.

---

## 29. Failure Handling

If a playbook fails, first identify the failure category.

### Unreachable

Likely connection problem.

### Module failure

Likely remote execution or module problem.

### Configuration validation failure

Likely invalid desired state.

### Service failure

Likely runtime or dependency problem.

### Functional verification failure

The service may be active but not operating correctly.

The response should address the actual failure layer rather than repeatedly rerunning the same playbook.

---

## 30. Failed Automation Procedure

When automation fails:

```text
Stop
 |
 v
Capture failure
 |
 v
Identify affected host/task
 |
 v
Determine failure layer
 |
 v
Inspect current state
 |
 v
Correct cause
 |
 v
Validate correction
 |
 v
Re-run smallest safe scope
 |
 v
Verify
```

Do not repeatedly execute a failed playbook without understanding the failure.

---

## 31. Verbose Troubleshooting

Use higher Ansible verbosity only when required.

Example:

```bash
ansible dns01 -m ansible.builtin.ping -vvv
```

For playbook troubleshooting:

```bash
ansible-playbook playbooks/<playbook>.yml -vvv
```

Avoid permanently using very high verbosity.

Verbose output can contain information that should not be copied into documentation or issue reports.

---

## 32. Controller Troubleshooting

If the same automation fails against multiple hosts, inspect the controller first.

Check:

```bash
ansible --version
```

```bash
ansible-config dump
```

```bash
ansible-inventory --graph
```

```bash
ansible all -m ansible.builtin.ping
```

Also review:

```bash
git diff
```

for recent configuration changes.

A controller-side problem can affect every target simultaneously.

---

## 33. Host-Specific Troubleshooting

If only one host fails while other hosts succeed, compare the affected host with a working host.

Compare:

* network reachability
* SSH access
* user permissions
* Python version
* package state
* service state
* configuration
* filesystem permissions

Example:

```bash
ansible dns01 -m ansible.builtin.ping
ansible dns02 -m ansible.builtin.ping
```

This helps isolate whether the problem is host-specific or controller-wide.

---

## 34. Change Scope Reduction

When troubleshooting, reduce the execution scope.

Instead of:

```bash
ansible-playbook playbooks/site.yml
```

use:

```bash
ansible-playbook playbooks/site.yml --limit dns01
```

when safe and appropriate.

If a single task is responsible, isolate it through:

* tags
* smaller playbooks
* controlled host limits
* check mode
* direct verification

The objective is to minimize the blast radius during troubleshooting.

---

## 35. Tags

Tags may be used when a playbook contains logically separable operations.

Example:

```yaml
tags:
  - configuration
```

and:

```yaml
tags:
  - verification
```

Run a selected tag:

```bash
ansible-playbook playbooks/<playbook>.yml --tags configuration
```

Tags should represent meaningful operational boundaries.

Do not add tags to every task simply because the feature exists.

---

## 36. Secrets During Execution

Do not expose secrets through:

* terminal output
* `debug` tasks
* `--diff`
* Git commits
* logs
* documentation

Sensitive variables should use appropriate secret handling.

Where necessary, tasks may use:

```yaml
no_log: true
```

However, `no_log` should not be used to hide ordinary failures.

It should be used specifically where sensitive information could be exposed.

---

## 37. Backup Before High-Risk Changes

High-risk configuration changes should have an appropriate recovery plan.

Examples:

* DNS configuration
* DHCP configuration
* SSH configuration
* firewall rules
* authentication configuration
* storage configuration

The required backup depends on the component.

The existing backup and recovery standards are documented under:

```text
docs/06-backup-recovery/
```

Ansible automation should not bypass established recovery procedures.

---

## 38. DNS Automation Considerations

The Linux-AIOps environment uses BIND as authoritative DNS.

Automation affecting BIND must account for:

* authoritative zone configuration
* primary/secondary relationship
* dynamic DNS
* zone files
* journals
* TSIG authentication
* configuration validation
* service reload/restart
* functional DNS verification

Do not blindly overwrite live dynamic zone data with a static file.

Application-aware handling is required.

---

## 39. Kea Automation Considerations

The environment uses Kea for DHCP.

Automation affecting Kea must account for:

* DHCP configuration
* DHCP service
* HA relationship
* DHCP scopes
* relay paths
* lease state
* DDNS integration
* configuration validation
* HA state
* functional DHCP verification

A Kea configuration change should not be treated as an ordinary text-file deployment without considering HA and lease state.

---

## 40. HA-Aware Automation

The DNS01/DNS02 Kea deployment uses a hot-standby HA relationship.

Therefore, automation must respect service dependencies and HA state.

Before changing HA-related configuration:

1. Identify the current HA state.
2. Determine which node is active.
3. Confirm the intended maintenance scope.
4. Apply the change in the correct sequence.
5. Validate the configuration.
6. Verify HA state.
7. Verify DHCP functionality.

Do not use generic restart procedures for HA services without understanding their cluster state.

---

## 41. Sequential Infrastructure Changes

For HA systems, sequential changes are generally safer than changing all nodes simultaneously.

Example concept:

```text
DNS01
  |
  | validate
  v
DNS02
  |
  | validate
  v
HA state
  |
  v
Functional verification
```

The exact sequence must depend on the service and current HA state.

The purpose is to avoid taking both members out of service simultaneously.

---

## 42. Git Validation

After automation development or modification:

```bash
git status --short
```

Review tracked changes:

```bash
git diff
```

Check whitespace errors:

```bash
git diff --check
```

Review newly created files:

```bash
git status --short
```

Do not commit generated secrets, private keys, temporary files, or unrelated changes.

---

## 43. Change Isolation

A commit should represent one logical change.

Good example:

```text
docs: add automation workflow
```

Another example:

```text
feat: add bind configuration role
```

Avoid combining unrelated changes such as:

```text
Update DNS role
Fix Windows SSH
Change backup filesystem
Update documentation
```

in a single commit unless they are genuinely one change.

---

## 44. Pre-Commit Validation

Before committing automation:

```text
1. Validate YAML
2. Validate inventory
3. Validate connectivity
4. Run syntax check
5. Run check mode where appropriate
6. Execute controlled test
7. Verify target state
8. Test idempotency
9. Review Git diff
10. Run git diff --check
```

Then commit.

---

## 45. Commit and Push

After validation:

```bash
git status --short
```

```bash
git diff --check
```

Then:

```bash
git add <specific-files>
```

Review staged changes:

```bash
git diff --cached
```

Commit:

```bash
git commit -m "feat: ..."
```

Push only after confirming the commit contains the intended changes:

```bash
git push origin main
```

The exact commit message should describe the logical change.

---

## 46. Documentation After Implementation

Automation documentation should follow implementation.

Do not document a feature as operational merely because it has been designed.

The correct sequence is:

```text
Design
   |
   v
Implement
   |
   v
Verify
   |
   v
Document verified state
```

If a feature is only planned, label it as future scope.

---

## 47. Change Record

Important infrastructure automation should record:

* date
* operator
* affected hosts
* purpose
* files changed
* expected impact
* validation performed
* verification result
* recovery procedure if relevant

Git provides part of this history.

Operational documentation should provide the additional context required to understand the change.

---

## 48. Rollback Thinking

Before a significant automation change, identify how the change can be reversed.

Examples:

```text
Configuration file:
restore previous known-good configuration

Package:
remove or downgrade only when supported and safe

Service:
restore previous configuration and reload

DNS:
restore valid zone/configuration using application-aware recovery

Kea:
follow HA-aware recovery procedure

Firewall:
restore known-good firewall configuration
```

Rollback should be planned before the change, not invented after failure.

---

## 49. Verification Matrix

Each automation function should have a verification method.

| Automation area    | Configuration validation     | Runtime verification | Functional verification |
| ------------------ | ---------------------------- | -------------------- | ----------------------- |
| BIND               | `named-checkconf`            | Service state        | `dig`                   |
| Kea DHCP           | Kea configuration test       | Service/HA state     | DHCP lease              |
| SSH                | SSH configuration validation | SSH connection       | Authenticated session   |
| Backup             | File/config validation       | Backup job result    | Restore test            |
| Ansible controller | Config/inventory validation  | Ansible ping         | Successful automation   |

The exact command depends on the installed software and implementation.

---

## 50. Operational Verification Levels

Verification should occur at multiple levels.

### Level 1 — Syntax

Does the automation parse?

```text
YAML
Playbook
Configuration
```

### Level 2 — Connectivity

Can Ansible reach the host?

```text
ansible.builtin.ping
```

### Level 3 — Task result

Did the requested task complete?

```text
ok / changed
```

### Level 4 — Service state

Is the service operating?

```text
active
```

### Level 5 — Functional behavior

Does the application actually work?

```text
DNS query
DHCP lease
SSH login
Backup restore
```

Higher-risk infrastructure changes should reach the highest applicable verification level.

---

## 51. Automation Lifecycle

The complete lifecycle is:

```text
                    +------------------+
                    |    Requirement   |
                    +--------+---------+
                             |
                             v
                    +------------------+
                    | Review Architecture|
                    +--------+---------+
                             |
                             v
                    +------------------+
                    | Identify Targets |
                    +--------+---------+
                             |
                             v
                    +------------------+
                    | Design Variables |
                    +--------+---------+
                             |
                             v
                    +------------------+
                    | Playbook / Role  |
                    +--------+---------+
                             |
                             v
                    +------------------+
                    | Syntax Validation|
                    +--------+---------+
                             |
                             v
                    +------------------+
                    | Inventory Test   |
                    +--------+---------+
                             |
                             v
                    +------------------+
                    | Connectivity Test|
                    +--------+---------+
                             |
                             v
                    +------------------+
                    | Check / Diff     |
                    +--------+---------+
                             |
                             v
                    +------------------+
                    | Controlled Run   |
                    +--------+---------+
                             |
                             v
                    +------------------+
                    | Service Verify   |
                    +--------+---------+
                             |
                             v
                    +------------------+
                    | Functional Test  |
                    +--------+---------+
                             |
                             v
                    +------------------+
                    | Idempotency Test |
                    +--------+---------+
                             |
                             v
                    +------------------+
                    | Git Review       |
                    +--------+---------+
                             |
                             v
                    +------------------+
                    | Commit / Push    |
                    +------------------+
```

This lifecycle should become the standard operating model for Linux-AIOps automation.

---

## 52. Troubleshooting Decision Tree

When an automation run fails:

```text
Ansible failure
      |
      +---- UNREACHABLE?
      |        |
      |        +---- Check inventory
      |        +---- Check network
      |        +---- Check SSH
      |        +---- Check authentication
      |
      +---- MODULE FAILURE?
      |        |
      |        +---- Check Python
      |        +---- Check permissions
      |        +---- Check module arguments
      |
      +---- CONFIGURATION FAILURE?
      |        |
      |        +---- Check generated configuration
      |        +---- Run native validation
      |        +---- Compare expected state
      |
      +---- SERVICE FAILURE?
      |        |
      |        +---- Check service status
      |        +---- Check logs
      |        +---- Validate configuration
      |
      +---- FUNCTION FAILURE?
               |
               +---- Test application directly
               +---- Check dependencies
               +---- Check network path
               +---- Check DNS / HA / routing
```

This prevents repeated blind execution.

---

## 53. Current Linux-AIOps Workflow

The current controller workflow is:

```text
Ansible01
    |
    +---- ansible.cfg
    |
    +---- inventory/hosts.yml
    |
    +---- SSH public-key authentication
    |
    +---- DNS01
    |
    +---- DNS02
```

The controller uses the Automation network:

```text
10.20.50.0/24
```

with Ansible01:

```text
10.20.50.10
```

The managed DNS systems are on the Infrastructure network:

```text
10.20.20.0/24
```

with:

```text
DNS01 -> 10.20.20.10
DNS02 -> 10.20.20.11
```

---

## 54. Current Verified Automation Baseline

The following capabilities have been verified:

* Ansible controller is operational.
* Project-local `ansible.cfg` is active.
* Active inventory is `inventory/hosts.yml`.
* DNS01 is defined in the inventory.
* DNS02 is defined in the inventory.
* SSH public-key authentication works.
* Ansible connectivity to DNS01 works.
* Ansible connectivity to DNS02 works.
* Automatic Python interpreter discovery works.
* DNS01 Python interpreter was discovered as `/usr/bin/python3.14`.
* DNS02 Python interpreter was discovered as `/usr/bin/python3.9`.

These statements describe verified controller behavior.

They do not imply that all future service automation has already been implemented.

---

## 55. Future Automation Expansion

The workflow can later be applied to:

```text
BIND automation
Kea automation
Backup automation
Linux baseline configuration
SSH hardening
Monitoring
Log management
System maintenance
Configuration compliance
Disaster recovery automation
```

Each area must pass through the same lifecycle.

---

## 56. Production-Like Safety Rules

The Linux-AIOps automation workflow follows these rules:

1. Understand the architecture before changing it.
2. Target the smallest appropriate host group.
3. Validate inventory before execution.
4. Validate SSH before troubleshooting playbook logic.
5. Prefer modules over shell commands.
6. Use syntax checking before execution.
7. Use check mode where practical.
8. Review diffs before applying configuration changes.
9. Validate service configuration before restarting services.
10. Use handlers for change-triggered restarts.
11. Treat HA services differently from standalone services.
12. Protect secrets.
13. Avoid unnecessary destructive operations.
14. Verify the service after automation.
15. Verify actual application functionality.
16. Test idempotency.
17. Review Git changes before committing.
18. Document verified behavior.
19. Keep future functionality separate from implemented functionality.
20. Do not repeatedly rerun a failed change without identifying the failure cause.

---

## 57. Operational Standard

The standard Linux-AIOps automation workflow is:

```text
Understand
    ->
Design
    ->
Validate
    ->
Preview
    ->
Execute
    ->
Verify
    ->
Troubleshoot
    ->
Review
    ->
Document
    ->
Commit
```

This workflow is the foundation for future Ansible implementation in the Linux-AIOps environment.

---

## 58. Related Documentation

Phase 07 automation documentation:

```text
docs/07-automation/README.md
docs/07-automation/inventory-design.md
docs/07-automation/playbook-standards.md
docs/07-automation/ansible-configuration.md
docs/07-automation/roles-and-structure.md
docs/07-automation/automation-workflow.md
```

Related infrastructure documentation:

```text
docs/01-architecture/
docs/02-networking/
docs/03-dns/
docs/04-dhcp/
docs/05-high-availability/
docs/06-backup-recovery/
```

---

## 59. Document Status

**Status:** Active

**Scope:** Ansible automation lifecycle and operational workflow

**Controller:** `ansible01.linux-aiops.online`

**Repository:** `~/devops-lab`

**Current managed infrastructure:** DNS01 and DNS02

This document defines the operational lifecycle for Linux-AIOps automation. Individual automation functions must still be implemented and verified before they are considered operational.
