# Ansible Verification and Troubleshooting

## 1. Purpose

This document defines the standard verification and troubleshooting process for Ansible automation in the Linux-AIOps lab.

The objective is to provide a repeatable operational method for determining whether a failure is caused by:

* Inventory configuration
* DNS or network connectivity
* SSH authentication
* Python availability
* Privilege escalation
* Ansible configuration
* YAML or playbook syntax
* Module execution
* Target system state
* Service configuration
* Permissions
* Idempotency or automation logic

The procedure is designed to prevent repeated testing of the same layer without evidence.

---

# 2. Scope

This runbook applies to the current Ansible controller and managed infrastructure:

| Component | Role                              |       Address |
| --------- | --------------------------------- | ------------: |
| Ansible01 | Automation controller             | `10.20.50.10` |
| DNS01     | Primary DNS/DHCP infrastructure   | `10.20.20.10` |
| DNS02     | Secondary DNS/DHCP infrastructure | `10.20.20.11` |

Current inventory groups include:

```text
linux_aiops
└── infrastructure
    └── dns_servers
        ├── dns_primary
        │   └── dns01
        └── dns_secondary
            └── dns02
```

The authoritative inventory is:

```text
inventory/hosts.yml
```

The previous Phase 1 inventory is retained separately as:

```text
inventory/hosts-phase1.yml
```

The Phase 1 inventory is historical reference material and is not the active inventory.

---

# 3. Verification Philosophy

Troubleshooting must follow the dependency chain.

The normal order is:

```text
Controller
    |
    v
Inventory
    |
    v
Network
    |
    v
SSH
    |
    v
Python
    |
    v
Privilege escalation
    |
    v
Ansible module
    |
    v
Target application/service
    |
    v
Functional result
```

Do not jump directly to application troubleshooting when a lower dependency has not been verified.

For example:

```text
Ansible ping fails
        |
        +-- Inventory incorrect?
        |
        +-- Network unreachable?
        |
        +-- SSH authentication failure?
        |
        +-- Python unavailable?
        |
        +-- Become failure?
```

Only after these layers pass should the investigation move to the application being automated.

---

# 4. Controller Verification

Run commands from Ansible01 unless explicitly stated otherwise.

## 4.1 Verify repository

```bash
cd ~/devops-lab
pwd
git status
```

Expected repository location:

```text
/home/javed/devops-lab
```

The active branch is:

```text
main
```

---

## 4.2 Verify Ansible installation

```bash
ansible --version
```

Record:

* Ansible version
* Python version
* configuration file location
* module search path
* collection locations

The output should identify the expected project configuration.

---

## 4.3 Verify project configuration

```bash
ansible-config view
```

The project configuration is:

```text
ansible.cfg
```

Important settings currently include:

```ini
[defaults]
inventory = ./inventory/hosts.yml
host_key_checking = True
stdout_callback = default
interpreter_python = auto_silent

[ssh_connection]
pipelining = False
```

The active inventory must resolve to:

```text
./inventory/hosts.yml
```

---

# 5. Inventory Verification

Inventory problems should be eliminated before testing SSH or playbooks.

## 5.1 Display inventory graph

```bash
ansible-inventory -i inventory/hosts.yml --graph
```

Expected structure:

```text
@all:
  |--@dns_servers:
  |  |--@dns_primary:
  |  |  |--dns01
  |  |--@dns_secondary:
  |     |--dns02
  |--@infrastructure:
  |  |--@dns_servers
  |--@linux_aiops:
     |--@infrastructure
```

---

## 5.2 Display complete inventory

```bash
ansible-inventory -i inventory/hosts.yml --list
```

Verify:

```text
dns01
dns02
```

and their expected addresses:

```text
dns01 -> 10.20.20.10
dns02 -> 10.20.20.11
```

Verify the SSH user:

```text
javed
```

and the configured private key:

```text
~/.ssh/id_ed25519
```

---

## 5.3 Inspect one host

```bash
ansible-inventory -i inventory/hosts.yml --host dns01
```

and:

```bash
ansible-inventory -i inventory/hosts.yml --host dns02
```

This is useful when a host appears in the inventory but does not behave as expected.

---

# 6. Network Verification

Ansible depends on network connectivity to the managed host.

Verify the controller's network:

```bash
ip addr
ip route
```

The controller should have connectivity from the Automation network:

```text
10.20.50.0/24
```

toward the DNS infrastructure network:

```text
10.20.20.0/24
```

The routing path uses the established OPNsense-INFRA architecture.

Do not modify routes simply because an Ansible test fails.

First determine which layer is failing.

---

# 7. SSH Verification

Ansible currently uses SSH public-key authentication.

The controller key is:

```text
~/.ssh/id_ed25519
```

## 7.1 Verify DNS01

```bash
ssh -o PreferredAuthentications=publickey \
    -o PasswordAuthentication=no \
    -i ~/.ssh/id_ed25519 \
    javed@10.20.20.10 'hostname -f'
```

Expected:

```text
dns01.linux-aiops.online
```

---

## 7.2 Verify DNS02

```bash
ssh -o PreferredAuthentications=publickey \
    -o PasswordAuthentication=no \
    -i ~/.ssh/id_ed25519 \
    javed@10.20.20.11 'hostname -f'
```

Expected:

```text
dns02.linux-aiops.online
```

These tests prove that:

* Network connectivity works
* SSH is reachable
* The correct username works
* Public-key authentication works
* The selected private key works
* The remote host accepts the key

---

# 8. Ansible Connectivity Verification

Once direct SSH works, verify Ansible.

```bash
ansible all -m ansible.builtin.ping
```

Expected:

```text
dns01 | SUCCESS => ...
dns02 | SUCCESS => ...
```

The Ansible `ping` module does not perform ICMP ping.

It verifies that Ansible can:

1. Connect through SSH
2. Start the remote Python interpreter
3. Execute an Ansible module
4. Return a valid result

---

# 9. Python Verification

Ansible requires a usable Python interpreter on Linux managed nodes.

Run:

```bash
ansible dns_servers -m ansible.builtin.setup \
    -a 'filter=ansible_python*'
```

The current environment has:

```text
DNS01 -> /usr/bin/python3.14
DNS02 -> /usr/bin/python3.9
```

Different supported Python versions are acceptable unless a specific automation task requires a common version.

Do not change the operating system Python version simply to make the inventory look uniform.

---

# 10. Privilege Escalation Verification

Tasks that modify system configuration normally require root privileges.

Test:

```bash
ansible dns_servers -b -m ansible.builtin.command -a 'id'
```

Expected result should show:

```text
uid=0(root)
```

If this fails, determine whether the problem is:

* sudo configuration
* password requirement
* user privilege
* become configuration
* target security policy

Do not immediately modify sudo configuration.

---

# 11. Playbook Syntax Verification

Before executing a playbook:

```bash
ansible-playbook --syntax-check playbooks/<playbook>.yml
```

A successful result should contain:

```text
playbook: ...
```

Syntax verification should be performed before troubleshooting runtime failures.

---

# 12. Check Mode

Where supported by the modules:

```bash
ansible-playbook \
    -i inventory/hosts.yml \
    playbooks/<playbook>.yml \
    --check
```

Check mode helps identify intended changes without applying them.

Important:

Check mode is not a complete simulation of every task.

Some modules and tasks may not be able to determine their exact runtime behavior without making changes.

---

# 13. Diff Mode

For configuration changes:

```bash
ansible-playbook \
    -i inventory/hosts.yml \
    playbooks/<playbook>.yml \
    --check \
    --diff
```

Use this when reviewing:

* Configuration files
* Templates
* Managed text files
* Service configuration changes

Do not expose secrets through terminal output or committed logs.

---

# 14. Controlled Playbook Execution

After syntax and pre-check validation:

```bash
ansible-playbook \
    -i inventory/hosts.yml \
    playbooks/<playbook>.yml
```

For a specific host:

```bash
ansible-playbook \
    -i inventory/hosts.yml \
    playbooks/<playbook>.yml \
    --limit dns01
```

For a specific group:

```bash
ansible-playbook \
    -i inventory/hosts.yml \
    playbooks/<playbook>.yml \
    --limit dns_servers
```

Using `--limit` is preferred when validating a new change on a single managed node.

---

# 15. Idempotency Verification

A production-quality Ansible task should normally be idempotent.

Run the same playbook twice.

First execution:

```text
changed > 0
```

Second execution should normally produce:

```text
changed=0
```

for already converged resources.

Example:

```bash
ansible-playbook -i inventory/hosts.yml playbooks/<playbook>.yml
ansible-playbook -i inventory/hosts.yml playbooks/<playbook>.yml
```

Unexpected repeated changes should be investigated.

Common causes include:

* `command` or `shell` used unnecessarily
* Timestamp-based content
* Incorrect file ownership
* Incorrect file mode
* Template differences
* Non-idempotent scripts
* Services restarted unconditionally
* Generated files being overwritten

---

# 16. Service Verification

After automation changes a service, verify the target service independently.

For systemd services:

```bash
ansible dns_servers -b -m ansible.builtin.systemd_service \
    -a 'name=<service> state=started'
```

Then verify:

```bash
ansible dns_servers -b \
    -m ansible.builtin.command \
    -a 'systemctl is-active <service>'
```

For configuration changes, use the application's native configuration validator before restarting whenever one exists.

Examples from this lab include:

```bash
named-checkconf
```

and appropriate Kea configuration validation.

Application-specific validation should remain in the service's operational documentation.

---

# 17. DNS-Specific Verification

The Linux-AIOps lab uses:

```text
DNS01 = 10.20.20.10
DNS02 = 10.20.20.11
```

After DNS automation, verify both servers independently.

Example:

```bash
dig @10.20.20.10 linux-aiops.online SOA
dig @10.20.20.11 linux-aiops.online SOA
```

For an individual record:

```bash
dig @10.20.20.10 <hostname> A
dig @10.20.20.11 <hostname> A
```

If the expected result is missing, determine whether the failure is:

```text
Ansible
  |
  +-- configuration deployment
  |
  +-- service state
  |
  +-- BIND configuration
  |
  +-- zone data
  |
  +-- DDNS update
  |
  +-- DNS query path
```

Do not assume that a successful Ansible task proves DNS functionality.

Automation success and application success are separate verification layers.

---

# 18. Kea-Specific Verification

Kea provides DHCP services for the established lab networks.

After a configuration change:

1. Validate configuration.
2. Verify service state.
3. Verify HA state where applicable.
4. Verify DHCP behavior.
5. Verify DDNS behavior separately.

For service status:

```bash
systemctl status kea-dhcp4-server.service
```

on DNS01.

DNS02 uses:

```bash
systemctl status kea-dhcp4.service
```

The service name is platform/package specific and must not be blindly assumed to be identical on both systems.

---

# 19. HA Verification

Kea HA uses the established:

```text
TCP 8001
```

API/heartbeat channel.

After an automation change affecting HA:

* Verify both services.
* Verify TCP 8001 connectivity.
* Verify HA state.
* Verify synchronization counters.
* Confirm both peers recognize each other.

Do not use HA reset commands as a generic troubleshooting step.

Commands such as state reset or forced synchronization can change HA state and should only be used when the documented recovery procedure requires them.

Refer to:

```text
docs/05-high-availability/kea-ha.md
```

for the established recovery process.

---

# 20. Troubleshooting Decision Tree

## 20.1 Ansible says UNREACHABLE

Start with:

```bash
ansible-inventory -i inventory/hosts.yml --host <host>
```

Then test direct SSH:

```bash
ssh -o PreferredAuthentications=publickey \
    -o PasswordAuthentication=no \
    <user>@<address> 'hostname -f'
```

Interpretation:

```text
Inventory wrong
    -> Fix inventory

SSH fails
    -> Troubleshoot network/SSH

SSH works but Ansible fails
    -> Check ansible.cfg, Python, inventory variables

Ansible connects but module fails
    -> Continue to module/application troubleshooting
```

---

# 21. SSH Authentication Failure

Typical message:

```text
Permission denied (publickey)
```

Verify:

```bash
ls -l ~/.ssh/id_ed25519
ls -l ~/.ssh/id_ed25519.pub
```

Test:

```bash
ssh -vv \
    -o PreferredAuthentications=publickey \
    -o PasswordAuthentication=no \
    -i ~/.ssh/id_ed25519 \
    javed@<address>
```

On the managed host, verify the authorized key if required:

```bash
cat ~/.ssh/authorized_keys
```

Do not copy private keys to managed nodes.

Only the public key should normally be installed in:

```text
~/.ssh/authorized_keys
```

---

# 22. Host Key Failure

If SSH reports a host-key mismatch, do not immediately remove entries from `known_hosts`.

First determine whether:

* The server was rebuilt.
* The SSH host keys legitimately changed.
* The address was reassigned.
* A DNS/IP mapping changed.
* A security event may have occurred.

Verify the host identity through an independent trusted method before replacing a known host key.

---

# 23. Python Failure

Typical symptoms include:

```text
python interpreter not found
```

or:

```text
MODULE FAILURE
```

Verify manually:

```bash
ssh javed@<host> 'command -v python3'
```

Then:

```bash
ansible <host> -m ansible.builtin.setup \
    -a 'filter=ansible_python*'
```

If Python is installed at a non-standard location, define the interpreter explicitly in inventory only when required.

Do not hard-code interpreter paths without evidence.

---

# 24. Become / Sudo Failure

Typical symptoms:

```text
Missing sudo password
```

or:

```text
Sorry, user ... is not allowed to execute ...
```

Verify:

```bash
ansible <host> -b -m ansible.builtin.command -a 'id'
```

Then investigate the target's sudo policy.

Do not solve privilege problems by using root SSH unless there is a documented operational requirement.

---

# 25. YAML or Playbook Failure

For syntax errors:

```bash
ansible-playbook --syntax-check playbooks/<playbook>.yml
```

Common causes:

* Incorrect indentation
* Missing colon
* Incorrect list structure
* Incorrect variable syntax
* Invalid module parameters
* Incorrect quoting

Use YAML-aware editor support where possible.

Avoid making multiple unrelated changes while fixing one syntax problem.

---

# 26. Module Failure

If SSH and Python work but a module fails:

Run the task with increased verbosity:

```bash
ansible-playbook \
    -i inventory/hosts.yml \
    playbooks/<playbook>.yml \
    -vv
```

Use higher verbosity only when necessary:

```bash
-vvv
```

Avoid permanently running automation at maximum verbosity because logs can become difficult to analyze and may expose sensitive information.

---

# 27. Permission Failure

Typical symptoms:

```text
Permission denied
```

Check:

```bash
ls -ld <directory>
ls -l <file>
```

For system services:

```bash
namei -l <path>
```

This helps identify permission problems in parent directories.

Check:

* Owner
* Group
* Mode
* Parent directory permissions
* SELinux/AppArmor where applicable
* Service account

Do not simply use:

```bash
chmod 777
```

as a troubleshooting solution.

---

# 28. Service Does Not Start

After configuration deployment:

```bash
systemctl status <service>
```

Then:

```bash
journalctl -u <service> -n 100 --no-pager
```

If the service provides a native configuration test, run it before restarting again.

The troubleshooting sequence should be:

```text
Configuration syntax
        |
        v
File permissions
        |
        v
Service dependency
        |
        v
Port/socket availability
        |
        v
Service logs
        |
        v
Service restart
        |
        v
Functional verification
```

---

# 29. Configuration Drift

If Ansible reports a change that was not expected:

1. Identify the exact file/resource.
2. Compare the desired state with the actual state.
3. Determine whether the manual change was intentional.
4. Determine whether the change belongs in Git.
5. Update automation only after the desired state is confirmed.

Do not blindly overwrite manual changes.

The purpose of configuration management is controlled desired state, not uncontrolled replacement.

---

# 30. Ansible and Git Verification

Before committing automation changes:

```bash
git status
```

Then:

```bash
git diff --check
```

Review the actual changes:

```bash
git diff
```

For a new untracked file:

```bash
git diff --no-index /dev/null <file>
```

Do not commit:

* Private SSH keys
* Passwords
* API secrets
* TSIG secrets
* WireGuard private keys
* Temporary credentials
* Runtime state
* Unnecessary logs

Public keys may be handled separately when their inclusion is appropriate.

---

# 31. Secret Handling

Automation repositories must distinguish between configuration and secrets.

Examples of sensitive material in this infrastructure include:

* SSH private keys
* BIND TSIG keys
* Kea API credentials
* WireGuard private keys
* Other service authentication secrets

Secrets must not be copied into:

```text
inventory/
playbooks/
roles/
docs/
```

unless they are securely referenced through an approved secret-management mechanism.

Never place real secrets in GitHub documentation.

If a secret has been exposed, treat it as compromised and evaluate rotation.

---

# 32. Safe Evidence Collection

When troubleshooting, collect evidence from the smallest relevant scope.

Recommended sequence:

```bash
date
hostname -f
git status
ansible --version
ansible-inventory -i inventory/hosts.yml --graph
ansible <host> -m ansible.builtin.ping
```

Then collect only the application-specific evidence required.

For systemd:

```bash
systemctl status <service> --no-pager
journalctl -u <service> -n 100 --no-pager
```

For network:

```bash
ip addr
ip route
```

For DNS:

```bash
dig @<server> <name> <type>
```

Avoid collecting large unrelated logs.

---

# 33. Change Isolation

When troubleshooting an automation failure:

* Change one logical variable at a time.
* Record the original state.
* Test the smallest affected scope.
* Verify the result.
* Keep successful changes.
* Revert only the change that introduced the failure.

This makes the failure reproducible and prevents troubleshooting from becoming another source of configuration drift.

---

# 34. Rollback Principle

Rollback should restore the last known-good configuration.

Before high-impact automation changes:

1. Identify the affected configuration.
2. Verify a recovery path.
3. Validate the new configuration.
4. Apply to the smallest safe scope.
5. Verify the service.
6. Verify functionality.
7. Expand the scope only after success.

For critical DNS/DHCP/HA services, use the service-specific recovery procedures rather than an improvised rollback.

---

# 35. Current Verified Ansible Baseline

The following baseline has been verified for the current Linux-AIOps environment.

### Controller

```text
Ansible01
10.20.50.10
```

### Managed nodes

```text
DNS01
10.20.20.10
dns01.linux-aiops.online

DNS02
10.20.20.11
dns02.linux-aiops.online
```

### SSH

Public-key authentication is operational from Ansible01 to both DNS servers using:

```text
~/.ssh/id_ed25519
```

### Ansible

Ansible successfully reaches both managed DNS servers using the current inventory.

### Python

The managed nodes have working Python interpreters:

```text
DNS01 -> /usr/bin/python3.14
DNS02 -> /usr/bin/python3.9
```

### Inventory

The active inventory is:

```text
inventory/hosts.yml
```

and represents the current Linux-AIOps infrastructure hierarchy.

### Repository

The project repository is:

```text
~/devops-lab
```

with the automation documentation located under:

```text
docs/07-automation/
```

---

# 36. Standard Verification Checklist

Use this checklist before declaring an automation change successful.

```text
[ ] Git working tree reviewed
[ ] Inventory verified
[ ] Target host/group confirmed
[ ] Network path available
[ ] Direct SSH verified
[ ] Ansible ping successful
[ ] Python interpreter available
[ ] Become verified where required
[ ] Playbook syntax checked
[ ] Check mode reviewed where supported
[ ] Diff reviewed where useful
[ ] Playbook executed on intended scope
[ ] Service state verified
[ ] Application configuration validated
[ ] Functional test completed
[ ] Idempotency checked
[ ] Logs reviewed if required
[ ] Secrets excluded from output and Git
[ ] Git diff reviewed
[ ] git diff --check clean
[ ] Documentation updated
```

---

# 37. Troubleshooting Decision Summary

Use the following decision model:

```text
                    Automation failure
                           |
                           v
                    Inventory valid?
                      /          \
                    No            Yes
                    |              |
             Fix inventory        v
                              Network works?
                               /        \
                             No          Yes
                             |            |
                       Fix network        v
                                      SSH works?
                                      /      \
                                    No        Yes
                                    |          |
                              Fix SSH          v
                                           Python works?
                                           /       \
                                         No         Yes
                                         |           |
                                   Fix Python        v
                                                Become works?
                                                /       \
                                              No         Yes
                                              |           |
                                         Fix sudo         v
                                                   Module works?
                                                   /       \
                                                 No         Yes
                                                 |           |
                                            Debug task      v
                                                        Service/
                                                       functional
                                                        validation
```

This model prevents unrelated layers from being changed during troubleshooting.

---

# 38. Operational Standard

The Ansible controller should be treated as an automation platform, not as an interactive replacement for administration.

Manual commands remain useful for:

* Investigation
* Verification
* Emergency recovery
* Evidence collection

However, repeatable configuration should eventually be represented as:

```text
Inventory
    +
Variables
    +
Roles
    +
Playbooks
    +
Documentation
```

The desired long-term state is that another administrator can reproduce the environment from the repository and documented recovery procedures without relying on undocumented manual changes.

---

# 39. Interview Explanation

A concise senior-level explanation of the verification process is:

> "I troubleshoot Ansible from the dependency layer upward. I first validate the inventory and target scope, then network connectivity and SSH authentication, followed by Python and privilege escalation. After that I validate the playbook syntax and use check mode or diff mode where supported before execution. Once the playbook runs, I verify the actual service and application behavior because an Ansible task reporting changed does not necessarily prove that the application is functioning. Finally, I run an idempotency check and review the Git diff so the automation and documentation remain reproducible."

---

# 40. Future Improvements

The current automation foundation can later be extended with:

* Dedicated Ansible roles for DNS
* Dedicated roles for Kea
* Service validation handlers
* Molecule testing where appropriate
* CI syntax and lint validation
* Ansible Vault or an external secret manager
* Automated backup orchestration
* Scheduled configuration compliance checks
* Centralized automation logs
* Automated infrastructure health reports
* Controlled deployment pipelines

These are future improvements and are not considered implemented until they are actually built and verified.

---

# 41. Related Documentation

Automation documentation is organized under:

```text
docs/07-automation/
```

Key documents include:

```text
README.md
inventory-design.md
playbook-standards.md
ansible-configuration.md
roles-and-structure.md
automation-workflow.md
verification-and-troubleshooting.md
```

Related infrastructure documentation includes:

```text
docs/01-architecture/
docs/02-networking/
docs/03-dns/
docs/04-dhcp/
docs/05-high-availability/
docs/06-backup-recovery/
```

---

# 42. Final Operational Principle

The core rule for this automation environment is:

```text
Verify first.
Change deliberately.
Test at the smallest safe scope.
Verify the application, not only the automation.
Document the final state.
Commit only reviewed changes.
```

Ansible automation is considered successful only when the managed infrastructure reaches the intended state and the resulting service behavior has been independently verified.
