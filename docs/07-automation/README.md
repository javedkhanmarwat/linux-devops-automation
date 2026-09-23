# Automation

## 1. Purpose

This section documents the Ansible automation architecture used by the Linux-AIOps practice infrastructure.

The objective is to manage infrastructure configuration through repeatable, controlled, idempotent automation rather than relying on manual configuration changes.

The automation design covers:

* Inventory management
* Ansible configuration
* Playbook structure
* Roles and reusable automation
* Variables and group/host organization
* Privilege escalation
* SSH-based management
* Secrets protection
* Validation and testing
* Idempotency
* Change control
* Troubleshooting
* Operational execution standards

---

## 2. Automation Controller

The current Ansible control node is Ansible01.

| Item          | Value                        |
| ------------- | ---------------------------- |
| Host          | ansible01                    |
| FQDN          | ansible01.linux-aiops.online |
| Repository    | `~/devops-lab`               |
| Inventory     | `inventory/hosts.yml`        |
| Configuration | `ansible.cfg`                |
| Playbooks     | `playbooks/`                 |
| Documentation | `docs/`                      |

Ansible01 is connected to the Automation network:

```text
Automation network
10.20.50.0/24

Ansible01
10.20.50.10
```

The Automation network is routed through OPNsense-INFRA.

---

## 3. Current Managed Nodes

The current Ansible inventory manages the DNS infrastructure.

| Host  | FQDN                     | Address     | Primary Function            |
| ----- | ------------------------ | ----------- | --------------------------- |
| dns01 | dns01.linux-aiops.online | 10.20.20.10 | BIND primary, Kea DHCP/DDNS |
| dns02 | dns02.linux-aiops.online | 10.20.20.11 | BIND secondary, Kea DHCP    |

SSH key-based authentication from Ansible01 to both managed nodes has been verified.

Ansible connectivity has also been verified using:

```bash
ansible -i inventory/hosts.yml dns_servers -m ansible.builtin.ping
```

Both DNS servers returned:

```text
SUCCESS
```

---

## 4. Repository Structure

The current repository is organized as follows:

```text
devops-lab/
├── ansible.cfg
├── inventory/
│   ├── hosts.yml
│   └── hosts-phase1.yml
├── playbooks/
│   └── phase1-test.yml
├── docs/
│   ├── 01-architecture/
│   ├── 02-networking/
│   ├── 03-dns/
│   ├── 04-dhcp/
│   ├── 05-high-availability/
│   ├── 06-backup-recovery/
│   ├── 07-automation/
│   ├── 08-security/
│   ├── 09-cloudflare/
│   ├── 10-operations/
│   ├── 11-disaster-recovery/
│   └── 12-interview-runbooks/
└── python/
```

The automation repository will evolve toward reusable roles and structured playbooks as additional infrastructure components are introduced.

---

## 5. Automation Principles

The Linux-AIOps automation standard follows these principles:

* Infrastructure should be represented as code where practical.
* Playbooks should describe desired state.
* Tasks should be idempotent whenever possible.
* Use Ansible modules instead of shell commands when an appropriate module exists.
* Use fully qualified collection names for modules.
* Separate inventory data from automation logic.
* Keep secrets outside normal plaintext configuration.
* Validate changes before applying them where practical.
* Use check mode for safe pre-change validation.
* Limit automation execution to the intended inventory scope.
* Record significant operational changes.
* Test automation before production-like execution.
* Avoid unnecessary service disruption.

---

## 6. Inventory Model

The active inventory is:

```text
inventory/hosts.yml
```

The inventory follows the current Linux-AIOps network and service architecture.

The current hierarchy is:

```text
linux_aiops
└── infrastructure
    └── dns_servers
        ├── dns_primary
        │   └── dns01
        └── dns_secondary
            └── dns02
```

This structure allows automation to target individual hosts or functional groups.

Examples:

```text
dns01
dns02
dns_primary
dns_secondary
dns_servers
infrastructure
linux_aiops
```

The previous Phase 1 inventory is retained separately:

```text
inventory/hosts-phase1.yml
```

It is historical and is not the active inventory.

---

## 7. SSH Management

Ansible01 manages the current DNS servers through SSH.

The configured authentication uses the existing Ansible01 SSH key:

```text
~/.ssh/id_ed25519
```

The private key is stored outside the Git repository.

Key-based authentication has been tested independently using:

```bash
ssh -o PreferredAuthentications=publickey \
    -o PasswordAuthentication=no \
    -i ~/.ssh/id_ed25519 \
    javed@10.20.20.10 'hostname -f'
```

and:

```bash
ssh -o PreferredAuthentications=publickey \
    -o PasswordAuthentication=no \
    -i ~/.ssh/id_ed25519 \
    javed@10.20.20.11 'hostname -f'
```

The expected FQDNs are:

```text
dns01.linux-aiops.online
dns02.linux-aiops.online
```

---

## 8. Ansible Configuration

The active Ansible configuration is:

```text
ansible.cfg
```

Current settings include:

```text
inventory = ./inventory/hosts.yml
host_key_checking = True
stdout_callback = default
interpreter_python = auto_silent
```

SSH connection settings currently include:

```text
pipelining = False
```

The controller-wide configuration should be changed deliberately because configuration changes can affect every playbook execution.

---

## 9. Playbook Model

Playbooks define automation workflows.

The existing Phase 1 playbook is retained as an initial test artifact:

```text
playbooks/phase1-test.yml
```

Future production-oriented automation should use a structured approach:

```text
playbooks/
├── site.yml
├── dns.yml
├── dhcp.yml
└── system-baseline.yml
```

Where appropriate, reusable implementation should be moved into roles rather than duplicating tasks between playbooks.

---

## 10. Roles

As automation expands, reusable configuration should be implemented as roles.

A future role structure may contain:

```text
roles/
├── common/
├── bind/
├── kea/
├── monitoring/
└── security/
```

Roles should encapsulate related:

* Tasks
* Handlers
* Defaults
* Variables
* Templates
* Files
* Metadata

Roles should remain focused on a defined operational responsibility.

---

## 11. Variables

Variables should be separated according to their scope.

Typical locations include:

```text
group_vars/
host_vars/
roles/<role>/defaults/
roles/<role>/vars/
```

Environment-specific or host-specific values should not be duplicated unnecessarily inside individual tasks.

Sensitive values must not be stored as ordinary plaintext variables in Git.

---

## 12. Privilege Escalation

Tasks requiring administrative privileges should use Ansible privilege escalation.

Example:

```yaml
become: true
```

Privilege escalation should be applied at the smallest practical scope.

The automation should not require unnecessary root privileges for tasks that can safely operate as the normal management user.

---

## 13. Idempotency

Automation must converge the managed system toward the desired state.

A correctly designed playbook should normally behave like this:

```text
First execution
    ↓
Required changes applied
    ↓
changed > 0

Second execution
    ↓
System already matches desired state
    ↓
changed = 0
```

Idempotency must be verified through repeated execution.

A playbook that reports changes on every execution should be investigated rather than accepted as normal behavior.

---

## 14. Validation Lifecycle

The standard automation lifecycle is:

```text
Plan
  ↓
Review
  ↓
Validate inventory
  ↓
Validate playbook syntax
  ↓
Check mode
  ↓
Controlled execution
  ↓
Service verification
  ↓
Functional verification
  ↓
Record result
```

For infrastructure changes, the operator should understand:

* Which hosts are targeted
* Which tasks will execute
* Which configuration will change
* Which services may be affected
* How the change will be verified
* How the change will be rolled back

---

## 15. Inventory Validation

Before executing automation, validate the inventory.

Graph view:

```bash
ansible-inventory -i inventory/hosts.yml --graph
```

Resolved inventory:

```bash
ansible-inventory -i inventory/hosts.yml --list
```

Connectivity:

```bash
ansible -i inventory/hosts.yml dns_servers -m ansible.builtin.ping
```

The target group must be checked before running changes against infrastructure.

---

## 16. Playbook Validation

Before execution, validate playbook syntax:

```bash
ansible-playbook --syntax-check playbooks/<playbook>.yml
```

Where appropriate, perform a dry run:

```bash
ansible-playbook \
  -i inventory/hosts.yml \
  playbooks/<playbook>.yml \
  --check
```

Check mode should be used when the modules involved support meaningful check-mode behavior.

---

## 17. Execution Control

Automation should be executed against the smallest appropriate target.

Examples:

```bash
ansible-playbook -i inventory/hosts.yml playbooks/<playbook>.yml --limit dns01
```

or:

```bash
ansible-playbook -i inventory/hosts.yml playbooks/<playbook>.yml --limit dns_servers
```

Avoid running infrastructure-wide automation when the intended change only affects one host or one functional group.

---

## 18. Secrets Management

The following must not be committed to Git in plaintext:

* Passwords
* Private SSH keys
* API tokens
* Service credentials
* Encryption keys
* Other sensitive authentication material

Ansible Vault should be used where encrypted Ansible-managed secrets are required.

Private SSH keys remain outside the repository.

The `.gitignore` policy should also prevent accidental inclusion of sensitive local material.

---

## 19. Change Safety

Before changing an important infrastructure service:

1. Confirm the correct inventory.
2. Confirm the target host or group.
3. Review the intended configuration.
4. Validate the playbook.
5. Run check mode where appropriate.
6. Create or confirm a recovery point.
7. Execute the change.
8. Verify service health.
9. Perform functional testing.
10. Record the result.

This aligns automation with the backup and recovery standards documented in:

```text
docs/06-backup-recovery/
```

---

## 20. Verification Standard

Successful Ansible execution is not sufficient by itself.

After automation changes, verification should include the appropriate combination of:

```text
Ansible task result
        ↓
Service state
        ↓
Configuration validation
        ↓
Network/DNS/DHCP verification
        ↓
Functional test
```

For example, a successful BIND configuration task should be followed by configuration validation and DNS queries where the change affects DNS.

---

## 21. Troubleshooting Standard

When an Ansible task fails, investigate in this order:

```text
Inventory
   ↓
SSH connectivity
   ↓
Authentication
   ↓
Privilege escalation
   ↓
Python/interpreter
   ↓
Module/task arguments
   ↓
Remote configuration
   ↓
Service state
   ↓
Application/function test
```

Useful commands include:

```bash
ansible-inventory -i inventory/hosts.yml --host dns01
```

```bash
ansible dns_servers -m ansible.builtin.ping
```

```bash
ansible dns_servers -m ansible.builtin.setup
```

```bash
ansible-playbook \
  -i inventory/hosts.yml \
  playbooks/<playbook>.yml \
  -vv
```

Troubleshooting should identify the failing layer rather than repeatedly rerunning the same command without changing the diagnostic approach.

---

## 22. Current Automation Status

The following foundation is currently operational:

* Ansible controller available on Ansible01
* Active YAML inventory created
* DNS01 defined at `10.20.20.10`
* DNS02 defined at `10.20.20.11`
* Linux-AIOps DNS naming represented in the inventory
* SSH key authentication configured
* SSH connectivity verified
* Ansible connectivity verified
* Active inventory hierarchy established
* Legacy Phase 1 inventory preserved separately
* Automation documentation area established

The current Ansible connectivity test returns successful responses from both DNS servers.

---

## 23. Future Automation Scope

The automation implementation will progressively cover:

* Linux baseline configuration
* BIND configuration management
* Kea DHCP configuration management
* Kea DDNS configuration management
* Service deployment and validation
* Configuration backups before controlled changes
* Security baseline
* Monitoring components
* Operational maintenance
* Disaster-recovery automation where appropriate

Automation should be introduced only after the corresponding architecture and operational requirements are understood.

---

## 24. Related Documentation

The automation documentation depends on and complements:

```text
docs/01-architecture/
docs/02-networking/
docs/03-dns/
docs/04-dhcp/
docs/05-high-availability/
docs/06-backup-recovery/
```

Future operational automation procedures will also be referenced from:

```text
docs/10-operations/
docs/12-interview-runbooks/
```

---

## 25. Operational Standard

The Linux-AIOps automation standard is:

```text
Understand
    ↓
Plan
    ↓
Validate
    ↓
Automate
    ↓
Verify
    ↓
Document
```

Automation is considered production-ready only when the change is repeatable, controlled, verifiable, and recoverable.
