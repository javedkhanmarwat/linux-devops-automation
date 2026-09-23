# Ansible Configuration Standards and Operations

## 1. Purpose

This document defines the Ansible controller configuration standard used by the Linux-AIOps automation platform.

It documents:

* The project-local `ansible.cfg`
* Configuration precedence
* Inventory selection
* SSH behavior
* Host key verification
* Python interpreter discovery
* Connection settings
* Output behavior
* Privilege escalation
* Configuration validation
* Safe configuration changes
* Troubleshooting procedures
* Current verified configuration
* Operational standards for future automation

The objective is to keep the Ansible controller predictable, secure, auditable, and suitable for production-like Linux administration practice.

---

## 2. Controller Environment

The Ansible controller is:

| Component         | Value                          |
| ----------------- | ------------------------------ |
| Controller        | Ansible01                      |
| Hostname          | `ansible01.linux-aiops.online` |
| Management IP     | `10.20.50.10`                  |
| Network           | Automation                     |
| Network CIDR      | `10.20.50.0/24`                |
| Repository        | `~/devops-lab`                 |
| GitHub repository | `linux-devops-automation`      |
| Active branch     | `main`                         |
| Inventory         | `inventory/hosts.yml`          |
| Configuration     | `ansible.cfg`                  |

Ansible01 is the automation controller for the current Linux-AIOps environment.

The controller is connected to the infrastructure through the dedicated Automation network.

---

## 3. Project Configuration

The project uses a repository-local configuration file:

```text
~/devops-lab/ansible.cfg
```

Current configuration:

```ini
[defaults]
inventory = ./inventory/hosts.yml
host_key_checking = True
stdout_callback = default
interpreter_python = auto_silent

[ssh_connection]
pipelining = False
```

This configuration is intentionally small.

Only settings required for the current environment are explicitly defined.

This reduces configuration ambiguity and makes the repository easier to reproduce.

---

## 4. Configuration Precedence

Ansible can obtain configuration values from multiple locations.

The effective configuration can be influenced by:

1. Command-line options
2. Environment variables
3. Project-local `ansible.cfg`
4. User-level configuration
5. System-wide configuration
6. Ansible built-in defaults

The project-local configuration is used so that the repository has an explicit automation baseline.

Always verify the effective configuration rather than assuming that the repository file is the only possible source.

Useful commands:

```bash
ansible-config list
```

```bash
ansible-config dump
```

```bash
ansible-config view
```

To identify the configuration currently being used:

```bash
ansible --version
```

The output should identify the configuration file used by the current Ansible execution.

---

## 5. Inventory Configuration

The active inventory is:

```text
inventory/hosts.yml
```

The project configuration selects it with:

```ini
inventory = ./inventory/hosts.yml
```

This allows normal commands to be executed without repeatedly specifying:

```bash
-i inventory/hosts.yml
```

For example:

```bash
ansible all --list-hosts
```

and:

```bash
ansible-inventory --graph
```

Both use the project inventory.

---

## 6. Host Key Verification

The current configuration explicitly enables:

```ini
host_key_checking = True
```

This is an important SSH security control.

Ansible therefore does not automatically accept an unknown SSH host key.

Known host keys should be established through a controlled SSH process before automation is used against a new system.

Verify SSH known-host information with:

```bash
ssh-keygen -F 10.20.20.10
```

and:

```bash
ssh-keygen -F 10.20.20.11
```

Host key verification should not be disabled simply to bypass an SSH error.

The correct approach is to investigate why the host key is unknown, changed, or inconsistent.

---

## 7. SSH Authentication

The current inventory uses the `javed` account for the managed DNS servers.

Current hosts:

```text
dns01 -> 10.20.20.10
dns02 -> 10.20.20.11
```

The inventory specifies:

```yaml
ansible_user: javed
ansible_ssh_private_key_file: ~/.ssh/id_ed25519
```

SSH public-key authentication has been verified independently of Ansible.

The validation model is:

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

Expected hostnames:

```text
dns01.linux-aiops.online
dns02.linux-aiops.online
```

Ansible should use the same controlled SSH authentication model.

---

## 8. SSH Private Key Handling

The private key:

```text
~/.ssh/id_ed25519
```

is sensitive credential material.

It must not be:

* committed to Git
* copied into the repository
* included in documentation
* embedded into playbooks
* printed in troubleshooting output
* uploaded to public repositories

The inventory may reference the key path because the path itself is not the private key material.

The private key remains on the controller.

Recommended permission:

```bash
chmod 600 ~/.ssh/id_ed25519
```

Verify:

```bash
stat -c '%A %U:%G %n' ~/.ssh/id_ed25519
```

---

## 9. Standard Ansible Connectivity Test

Before running a playbook, verify connectivity.

Inventory:

```bash
ansible-inventory --graph
```

Host list:

```bash
ansible all --list-hosts
```

Connectivity:

```bash
ansible all -m ansible.builtin.ping
```

Current verified result:

```text
dns01 | SUCCESS
dns02 | SUCCESS
```

This confirms that Ansible can:

* load the inventory
* resolve the target connection information
* establish SSH connectivity
* authenticate
* execute the Ansible module
* use a suitable Python interpreter

---

## 10. Python Interpreter Discovery

The configuration contains:

```ini
interpreter_python = auto_silent
```

This allows Ansible to automatically discover a suitable Python interpreter on managed systems without unnecessarily displaying interpreter discovery warnings.

The currently discovered interpreters were verified as:

```text
dns01 -> /usr/bin/python3.14
dns02 -> /usr/bin/python3.9
```

The different Python versions are acceptable because Ansible communicates with each managed host using its available supported Python environment.

Do not hard-code a Python path unless there is a documented operational requirement.

If a managed system changes its Python installation, verify:

```bash
ansible <host> -m ansible.builtin.setup -a 'filter=ansible_python*'
```

---

## 11. Standard Output Configuration

The current configuration uses:

```ini
stdout_callback = default
```

This preserves Ansible's standard output behavior.

The default callback is currently sufficient for the Linux-AIOps environment because the primary requirement is clear task-level execution output during administration and validation.

Output formatting should not hide failures or make troubleshooting harder.

If a different callback is introduced later, it should be tested against:

* task visibility
* failure visibility
* changed/ok status
* CI or log parsing
* operator readability

---

## 12. SSH Pipelining

The current configuration contains:

```ini
[ssh_connection]
pipelining = False
```

Pipelining is currently disabled.

This is the established configuration for the present lab.

Do not change this setting merely for theoretical performance improvement.

If pipelining is enabled in the future, validate it against:

* SSH behavior
* privilege escalation
* sudo configuration
* module execution
* managed-node security policy
* performance improvement

Configuration changes should be measured and verified rather than assumed to be beneficial.

---

## 13. Privilege Escalation

Ansible normally connects using the configured remote user:

```text
javed
```

Administrative tasks can use privilege escalation where required.

Example:

```yaml
become: true
```

A playbook should request privilege escalation only when the operation requires administrative permissions.

Examples that commonly require `become`:

* modifying `/etc`
* managing system services
* installing packages
* changing ownership
* modifying system configuration
* managing firewall configuration
* creating system users

Examples that normally should not require `become`:

* reading user-owned files
* managing files under the user's home directory
* collecting non-privileged information
* repository operations performed as the normal user

Least privilege should be maintained whenever practical.

---

## 14. Configuration Validation Before Execution

Ansible configuration should be validated before a change is executed.

### Check Ansible version

```bash
ansible --version
```

### Validate inventory

```bash
ansible-inventory --graph
```

```bash
ansible-inventory --list
```

### Test connectivity

```bash
ansible all -m ansible.builtin.ping
```

### Validate playbook syntax

```bash
ansible-playbook --syntax-check playbooks/<playbook>.yml
```

### Preview changes

Where supported:

```bash
ansible-playbook playbooks/<playbook>.yml --check
```

For configuration changes:

```bash
ansible-playbook playbooks/<playbook>.yml --check --diff
```

Check mode is a validation aid, not a guarantee that every module will perfectly predict runtime behavior.

---

## 15. Configuration Inspection

When Ansible behaves differently from expected, inspect the effective configuration.

Useful commands:

```bash
ansible --version
```

```bash
ansible-config dump
```

```bash
ansible-config view
```

For a particular setting:

```bash
ansible-config dump | grep -i host_key_checking
```

```bash
ansible-config dump | grep -i interpreter_python
```

```bash
ansible-config dump | grep -i pipelining
```

This helps determine whether the expected project configuration is actually active.

---

## 16. Safe Configuration Change Procedure

Do not modify `ansible.cfg` casually.

Use this workflow:

### Step 1 — Record current state

```bash
ansible --version
```

```bash
ansible-config dump
```

### Step 2 — Edit the configuration

```bash
nano ansible.cfg
```

### Step 3 — Re-check configuration

```bash
ansible --version
```

```bash
ansible-config dump
```

### Step 4 — Validate inventory

```bash
ansible-inventory --graph
```

### Step 5 — Validate connectivity

```bash
ansible all -m ansible.builtin.ping
```

### Step 6 — Run the smallest appropriate test

Do not immediately execute a large production-like playbook after changing the controller configuration.

### Step 7 — Review Git changes

```bash
git diff -- ansible.cfg
```

```bash
git diff --check
```

This creates an auditable configuration-change process.

---

## 17. Do Not Disable Security Controls to Hide Errors

Avoid changes such as:

```ini
host_key_checking = False
```

simply because SSH is reporting a host-key problem.

Likewise, do not solve authentication problems by weakening SSH policy without understanding the cause.

Troubleshoot in this order:

1. DNS/name resolution
2. Network reachability
3. TCP/22 connectivity
4. SSH host key
5. SSH authentication
6. Remote account permissions
7. Python availability
8. Ansible configuration
9. Playbook/module behavior

This prevents an Ansible problem from being incorrectly diagnosed as a playbook problem.

---

## 18. Controller-Side Troubleshooting

When Ansible cannot connect to a host, begin with direct SSH.

Example:

```bash
ssh -o PreferredAuthentications=publickey \
    -o PasswordAuthentication=no \
    -i ~/.ssh/id_ed25519 \
    javed@10.20.20.10 'hostname -f'
```

If direct SSH fails, troubleshoot SSH first.

If direct SSH works but Ansible fails, inspect:

```bash
ansible --version
```

```bash
ansible-inventory --host dns01
```

```bash
ansible dns01 -m ansible.builtin.ping -vvv
```

Use `-vvv` or higher verbosity only when required.

Avoid permanently enabling excessive verbosity.

---

## 19. Managed-Node Troubleshooting

If SSH succeeds but module execution fails, inspect the managed host.

Check Python:

```bash
command -v python3
```

```bash
python3 --version
```

Check the remote user:

```bash
id
```

Check sudo availability when required:

```bash
sudo -n true
```

If sudo requires an interactive password, the Ansible privilege-escalation model must be configured appropriately rather than bypassed.

---

## 20. Inventory and Configuration Relationship

The controller configuration selects the inventory, while the inventory defines the managed infrastructure.

The separation is intentional:

```text
ansible.cfg
    |
    +---- selects inventory
              |
              +---- dns01
              |
              +---- dns02
```

The configuration should not contain host-specific infrastructure data that belongs in the inventory or group/host variables.

Likewise, the inventory should not be used to hide global Ansible controller behavior.

This separation improves maintainability.

---

## 21. Repository Configuration Standard

The repository should contain only configuration required to reproduce or operate the automation platform.

Appropriate repository content includes:

* `ansible.cfg`
* inventory definitions
* playbooks
* roles
* templates
* non-sensitive defaults
* documentation
* validation procedures

Sensitive material must remain outside Git unless it is intentionally encrypted using an approved secret-management mechanism.

Examples of sensitive information:

* private SSH keys
* API credentials
* passwords
* tokens
* private certificates
* service private keys
* secret variables

---

## 22. Configuration and Secrets Separation

Do not place secrets directly inside:

```text
ansible.cfg
```

or ordinary inventory files.

For future secret-bearing automation, use an appropriate mechanism such as Ansible Vault or an external secret-management system.

Example Ansible Vault workflow:

```bash
ansible-vault create group_vars/<group>/vault.yml
```

The exact secret-management design will be established when the Linux-AIOps automation begins managing credentials.

No claim is made that centralized secret management is currently implemented.

---

## 23. Performance Considerations

Current configuration prioritizes predictability and clear behavior over premature optimization.

Performance should be improved only after identifying a real bottleneck.

Potential future areas include:

* SSH connection reuse
* pipelining
* fact caching
* forks
* asynchronous tasks
* strategy plugins
* execution batching

Any performance change must be validated against security, correctness, and operational behavior.

---

## 24. Configuration Change Control

Changes to `ansible.cfg` are infrastructure changes and should be version controlled.

Recommended workflow:

```bash
git status --short
```

```bash
git diff -- ansible.cfg
```

```bash
git diff --check
```

Then validate:

```bash
ansible --version
```

```bash
ansible-inventory --graph
```

```bash
ansible all -m ansible.builtin.ping
```

Only after validation should the configuration change be included in a Git commit.

Commit messages should clearly describe the change.

Example:

```text
chore: update ansible controller configuration
```

---

## 25. Current Verified Configuration

The current Linux-AIOps controller configuration is:

```ini
[defaults]
inventory = ./inventory/hosts.yml
host_key_checking = True
stdout_callback = default
interpreter_python = auto_silent

[ssh_connection]
pipelining = False
```

The following state has been verified:

| Area                        | Current state         |
| --------------------------- | --------------------- |
| Project-local configuration | Present               |
| Active inventory            | `inventory/hosts.yml` |
| Host key checking           | Enabled               |
| Output callback             | Default               |
| Python discovery            | Automatic/silent      |
| SSH authentication          | Public key            |
| Managed user                | `javed`               |
| DNS01 connectivity          | Verified              |
| DNS02 connectivity          | Verified              |
| DNS01 Python                | `/usr/bin/python3.14` |
| DNS02 Python                | `/usr/bin/python3.9`  |
| SSH pipelining              | Disabled              |
| Controller repository       | `~/devops-lab`        |

---

## 26. Current Operational Model

The current automation path is:

```text
Windows 2 / Management Access
             |
             | WireGuard / management path
             v
        Ansible01
     10.20.50.10
             |
             | SSH / Automation
       +-----+-----+
       |           |
       v           v
     DNS01       DNS02
  10.20.20.10  10.20.20.11
```

Ansible01 is the controller.

DNS01 and DNS02 are the currently managed Linux infrastructure nodes.

The controller configuration provides the common execution behavior while the inventory defines the target infrastructure.

---

## 27. Future Configuration Scope

The following may be introduced later as the automation platform expands:

* role-specific variables
* encrypted Ansible Vault data
* fact caching
* controlled parallel execution
* CI validation
* linting
* automated syntax validation
* Molecule or equivalent role testing
* centralized execution logging
* scheduled automation
* additional managed infrastructure

These are future capabilities and must not be represented as currently implemented.

---

## 28. Operational Standard

The Linux-AIOps Ansible controller follows these standards:

1. Keep `ansible.cfg` small and explicit.
2. Use the repository-local configuration as the project baseline.
3. Keep host-specific data in inventory or variables.
4. Keep secrets outside ordinary Git-tracked configuration.
5. Keep SSH host-key verification enabled.
6. Use SSH public-key authentication.
7. Validate direct SSH before troubleshooting Ansible.
8. Validate inventory before executing playbooks.
9. Use syntax checking before playbook execution.
10. Use check mode and diff mode where appropriate.
11. Use privilege escalation only when required.
12. Do not disable security controls to hide errors.
13. Change controller configuration through Git-controlled change management.
14. Validate every configuration change.
15. Prefer predictable behavior over premature performance tuning.
16. Document verified behavior rather than theoretical capability.
17. Do not claim future automation features as implemented.

---

## 29. Related Documentation

Related Linux-AIOps documentation:

```text
docs/01-architecture/
docs/02-networking/
docs/03-dns/
docs/04-dhcp/
docs/05-high-availability/
docs/06-backup-recovery/
docs/07-automation/
```

Related Phase 07 documents:

```text
docs/07-automation/README.md
docs/07-automation/inventory-design.md
docs/07-automation/playbook-standards.md
docs/07-automation/ansible-configuration.md
```

---

## 30. Document Status

**Status:** Active

**Scope:** Ansible controller configuration and operational standards

**Controller:** `ansible01.linux-aiops.online`

**Repository:** `~/devops-lab`

**Managed infrastructure:** DNS01 and DNS02

**Configuration source:** `ansible.cfg`

This document describes the currently verified Ansible configuration. Future improvements must be implemented, tested, and documented separately rather than being presented as existing functionality.
