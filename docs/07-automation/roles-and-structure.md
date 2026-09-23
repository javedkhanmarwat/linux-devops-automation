# Ansible Roles and Repository Structure Standards

## 1. Purpose

This document defines the repository structure and role-development standards for the Linux-AIOps Ansible automation platform.

The objectives are:

* Keep automation organized and predictable.
* Separate inventory, playbooks, roles, variables, templates, and documentation.
* Establish a scalable structure for future Linux infrastructure automation.
* Define when to use a simple playbook and when to introduce a role.
* Prevent duplication between automation tasks.
* Support testing, verification, troubleshooting, and Git-based change control.
* Clearly distinguish currently implemented automation from planned automation.

The repository is being developed as a production-like Linux administration and DevOps practice environment.

---

## 2. Current Repository

The Ansible controller repository is:

```text
~/devops-lab
```

The GitHub repository is:

```text
linux-devops-automation
```

The current automation area is:

```text
docs/07-automation/
```

The active Ansible inventory is:

```text
inventory/hosts.yml
```

The controller configuration is:

```text
ansible.cfg
```

---

## 3. Current Repository Structure

The repository contains multiple infrastructure documentation and automation areas.

The current high-level structure is:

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
│   └── 07-automation/
└── ...
```

The exact repository contents may expand as additional automation phases are implemented.

Documentation should describe verified repository state rather than anticipated future files.

---

## 4. Ansible Configuration

The repository-level controller configuration is:

```text
ansible.cfg
```

It currently defines:

```ini
[defaults]
inventory = ./inventory/hosts.yml
host_key_checking = True
stdout_callback = default
interpreter_python = auto_silent

[ssh_connection]
pipelining = False
```

This configuration establishes the controller behavior shared by the project.

The configuration itself is separate from:

* inventory data
* playbooks
* roles
* host variables
* secrets

This separation should remain in place as the automation platform grows.

---

## 5. Inventory Structure

The active inventory is:

```text
inventory/hosts.yml
```

The current inventory hierarchy is:

```text
all
├── dns_servers
│   ├── dns_primary
│   │   └── dns01
│   └── dns_secondary
│       └── dns02
├── infrastructure
│   └── dns_servers
└── linux_aiops
    └── infrastructure
```

The current managed nodes are:

```text
dns01 -> 10.20.20.10
dns02 -> 10.20.20.11
```

Inventory organization is covered in detail by:

```text
docs/07-automation/inventory-design.md
```

The inventory should describe **what systems exist and how Ansible connects to them**.

It should not become a place for large amounts of automation logic.

---

## 6. Playbooks

Playbooks define automation workflows.

A playbook normally answers:

> What should Ansible do, and against which systems?

Examples include:

```text
configure_dns.yml
configure_ssh.yml
install_monitoring.yml
backup_configuration.yml
```

These names are examples of future automation and do not mean that those playbooks currently exist.

The repository currently contains the earlier Phase 1 test playbook:

```text
playbooks/phase1-test.yml
```

Its purpose was basic Ansible playbook validation.

It is retained as historical Phase 1 material unless explicitly retired later.

---

## 7. When to Use a Playbook

A simple playbook is appropriate when:

* the workflow is small
* the logic is used once or rarely
* the task does not justify reuse
* the operation is tightly scoped
* introducing a role would add unnecessary complexity

Example:

```yaml
---
- name: Verify DNS servers
  hosts: dns_servers
  become: true

  tasks:
    - name: Check BIND service
      ansible.builtin.service_facts:
```

A small playbook should remain simple rather than being converted into a role without a practical reason.

---

## 8. When to Introduce a Role

A role becomes appropriate when automation contains reusable functionality.

Typical indicators:

* multiple playbooks need the same tasks
* the same configuration must be applied to several host groups
* templates and handlers are required
* variables need structured defaults
* the automation has a clear functional boundary
* testing the automation independently becomes useful
* task duplication starts appearing

Examples of potential future roles:

```text
roles/
├── common/
├── bind/
├── kea/
├── ssh_hardening/
├── backup/
└── monitoring/
```

These are examples of the intended design and are not currently claimed as implemented roles.

---

## 9. Role Standard

A standard Ansible role should follow a predictable structure.

Example:

```text
roles/
└── bind/
    ├── defaults/
    │   └── main.yml
    ├── handlers/
    │   └── main.yml
    ├── tasks/
    │   └── main.yml
    ├── templates/
    ├── files/
    ├── vars/
    │   └── main.yml
    ├── meta/
    │   └── main.yml
    └── README.md
```

Each directory has a specific responsibility.

Avoid placing unrelated automation into a single large role.

---

## 10. Role Defaults

Role defaults belong in:

```text
defaults/main.yml
```

Defaults should contain values that are intentionally easy to override.

Example:

```yaml
bind_service_name: named
```

Defaults should not contain secrets.

They should also avoid environment-specific values unless those values genuinely represent a safe default.

---

## 11. Role Variables

Role variables belong in:

```text
vars/main.yml
```

Variables in this location have stronger precedence than role defaults.

Use them carefully.

Do not place environment-specific values into `vars/main.yml` merely because they are convenient.

The Linux-AIOps design should favor clear variable ownership and predictable precedence.

---

## 12. Tasks

Role tasks belong in:

```text
tasks/main.yml
```

Tasks should be:

* focused
* readable
* idempotent
* ordered logically
* named clearly
* based on Ansible modules where possible

Example:

```yaml
- name: Ensure BIND package is installed
  ansible.builtin.package:
    name: bind9
    state: present
```

Task names should describe the desired operation.

Avoid vague names such as:

```text
Do stuff
Run command
Configure server
```

Prefer:

```text
Ensure BIND package is installed
Ensure authoritative zone configuration exists
Validate BIND configuration
Restart BIND when configuration changes
```

---

## 13. Handlers

Handlers are appropriate for actions that should occur only when a related configuration changes.

Example:

```yaml
handlers:
  - name: Restart BIND
    ansible.builtin.service:
      name: named
      state: restarted
```

A configuration task can notify the handler:

```yaml
notify:
  - Restart BIND
```

This is preferable to restarting a service unconditionally on every playbook execution.

Unnecessary service restarts can create avoidable service interruption.

---

## 14. Templates

Dynamic configuration files should normally use:

```text
templates/
```

Example:

```text
templates/named.conf.j2
```

Templates allow infrastructure-specific values to be supplied through variables while keeping the configuration structure version controlled.

Templates should:

* remain readable
* avoid embedding secrets
* use meaningful variable names
* preserve correct file ownership and permissions
* be validated before service reload/restart

---

## 15. Static Files

Files that do not require templating may be stored under:

```text
files/
```

Examples may include:

* static configuration fragments
* service support files
* predefined policy files

Do not use `files/` simply because it is available.

If the file contains environment-specific values, a template may be more appropriate.

---

## 16. Meta Information

Role metadata belongs in:

```text
meta/main.yml
```

It can define:

* role dependencies
* supported metadata
* role information

Role dependencies should be explicit.

Avoid hidden dependencies where one role assumes that another role has already performed required configuration.

---

## 17. Role Dependencies

If one role genuinely depends on another role, that dependency should be documented.

Example relationship:

```text
common
   |
   +---- bind
   |
   +---- kea
```

However, dependencies should remain minimal.

A role should not depend on unrelated infrastructure simply because both happen to run on the same server.

---

## 18. Common Role Design

A future `common` role could contain genuinely common Linux configuration such as:

* baseline packages
* approved administrative tools
* time synchronization prerequisites
* common account configuration
* standard configuration directories

It should not become a large miscellaneous role containing every Linux administration task.

A role called `common` must have a clearly defined scope.

---

## 19. Service-Specific Roles

Service-specific automation should be separated where practical.

For example:

```text
roles/
├── bind/
├── kea/
└── backup/
```

The `bind` role should manage BIND-specific configuration.

The `kea` role should manage Kea-specific configuration.

The `backup` role should manage backup-specific automation.

This separation makes changes easier to test and troubleshoot.

---

## 20. Role Naming

Use descriptive lowercase names with underscores when required.

Preferred:

```text
bind
kea
ssh_hardening
backup
monitoring_agent
```

Avoid:

```text
Role1
LinuxStuff
myrole
testrole
everything
```

A role name should communicate its functional responsibility.

---

## 21. Role Granularity

Roles should be neither excessively large nor artificially fragmented.

Avoid a single role such as:

```text
linux_everything/
```

containing:

* DNS
* DHCP
* SSH
* backups
* monitoring
* firewall
* users
* application deployment

At the same time, avoid creating separate roles for trivial one-task operations unless reuse or ownership justifies it.

The correct boundary is usually a meaningful operational function.

---

## 22. Variables and Environment Separation

Environment-specific values should not be hard-coded into role tasks.

For example, a DNS role may consume variables such as:

```yaml
dns_domain: linux-aiops.online
dns_primary_address: 10.20.20.10
dns_secondary_address: 10.20.20.11
```

The values should be supplied through an appropriate inventory/group/host variable structure.

This allows the same role to be reused without rewriting its task logic.

The exact variable hierarchy will be established when service roles are implemented.

---

## 23. Secrets

Roles must never contain plaintext secrets in ordinary files.

Do not place passwords, private keys, API tokens, or other credentials inside:

```text
tasks/
templates/
files/
defaults/
vars/
```

unless the content is protected using an approved secret-management mechanism.

For Ansible-managed secrets, the future standard may use:

```text
Ansible Vault
```

or an external secret-management system.

The current repository does not claim that centralized secret management has already been implemented.

---

## 24. Idempotency

Every role should be designed to be idempotent.

Running the same role repeatedly should converge the system toward the desired state without producing unnecessary changes.

Example:

```yaml
- name: Ensure configuration directory exists
  ansible.builtin.file:
    path: /etc/example
    state: directory
    mode: '0755'
```

A second execution should normally report:

```text
ok
```

rather than repeatedly changing the system.

Idempotency is a core Ansible design principle.

---

## 25. Module Selection

Prefer dedicated Ansible modules over shell commands.

Preferred:

```yaml
ansible.builtin.package
ansible.builtin.service
ansible.builtin.file
ansible.builtin.template
ansible.builtin.copy
ansible.builtin.user
ansible.builtin.command
```

Use `ansible.builtin.shell` only when shell interpretation is actually required.

Do not use:

```yaml
shell: systemctl restart named
```

when a service module can perform the operation.

Modules provide clearer intent and generally improve idempotency and error handling.

---

## 26. Command and Shell Exceptions

Some Linux operations genuinely require command execution.

Examples may include:

* vendor utilities
* application-specific administrative commands
* tools without suitable Ansible modules
* controlled verification commands

When using `command` or `shell`, document why.

For example:

```yaml
- name: Validate BIND configuration
  ansible.builtin.command:
    cmd: named-checkconf
  changed_when: false
```

Verification commands should normally report:

```text
changed: false
```

when they do not modify the system.

---

## 27. Configuration Validation

Service configuration should be validated before a reload or restart whenever the service provides a validation utility.

Examples:

```text
named-checkconf
named-checkzone
kea-dhcp4 -t
```

The exact command must match the installed service and version.

A role should avoid introducing a broken configuration and then restarting the service without validation.

Preferred sequence:

```text
Deploy configuration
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
```

---

## 28. Verification Tasks

Automation should verify important outcomes.

Examples include:

* service is active
* expected file exists
* configuration passes validation
* expected port is listening
* expected DNS record resolves
* expected API responds
* expected package version is installed

Verification should test the desired operational result rather than only confirming that an Ansible task completed.

---

## 29. Playbook-to-Role Relationship

The recommended architecture is:

```text
Playbook
    |
    +---- Role A
    |
    +---- Role B
    |
    +---- Role C
```

The playbook should define the workflow and target hosts.

Roles should provide reusable implementation.

For example:

```yaml
---
- name: Configure DNS infrastructure
  hosts: dns_servers
  become: true

  roles:
    - bind
```

The playbook remains easy to read because the implementation details are contained within the role.

---

## 30. Example Future Service Layout

A mature automation structure could eventually look like:

```text
devops-lab/
├── ansible.cfg
├── inventory/
│   ├── hosts.yml
│   ├── group_vars/
│   └── host_vars/
├── playbooks/
│   ├── site.yml
│   ├── dns.yml
│   ├── dhcp.yml
│   └── backup.yml
├── roles/
│   ├── common/
│   ├── bind/
│   ├── kea/
│   └── backup/
├── templates/
├── files/
├── docs/
└── tests/
```

This is a future scalable structure.

It should not be created simply for appearance.

Directories should be introduced when the automation requires them.

---

## 31. Group Variables

Group variables are useful when multiple hosts share configuration.

Example future structure:

```text
inventory/
├── hosts.yml
└── group_vars/
    ├── dns_servers.yml
    └── infrastructure.yml
```

For example, common DNS-server variables could be maintained in:

```text
group_vars/dns_servers.yml
```

Host-specific values can be maintained in:

```text
host_vars/dns01.yml
host_vars/dns02.yml
```

The final variable structure should follow actual automation requirements.

---

## 32. Host Variables

Host variables should contain information unique to a specific host.

Examples include:

* host-specific addresses
* service-specific identifiers
* host-specific interfaces
* unique service settings

Do not duplicate the same value in multiple locations.

If a value is shared by an entire functional group, group variables are normally more appropriate.

---

## 33. Variable Precedence

Ansible variable precedence is powerful but can make automation difficult to understand when overused.

Avoid defining the same variable at multiple precedence levels without a clear reason.

A variable should have one obvious owner.

When debugging a variable:

```bash
ansible-inventory --host dns01
```

can help identify inventory-provided values.

For more complex cases, inspect the effective host variables through Ansible facts or controlled debugging.

---

## 34. Directory Naming Standard

Use predictable directory names:

```text
inventory/
playbooks/
roles/
group_vars/
host_vars/
templates/
files/
tests/
docs/
```

Avoid creating multiple directories with overlapping purposes.

For example, do not create both:

```text
automation/
ansible/
```

for the same class of content unless their responsibilities are clearly different.

---

## 35. Documentation Near Automation

Reusable roles should include role-level documentation where appropriate.

Example:

```text
roles/
└── bind/
    └── README.md
```

The role documentation should explain:

* purpose
* supported variables
* dependencies
* expected target hosts
* required privileges
* validation
* verification
* known limitations

Repository-level architecture and operational documentation remains under:

```text
docs/
```

---

## 36. Testing Structure

As roles become more complex, testing should become part of the role lifecycle.

A future testing structure may include:

```text
tests/
├── syntax/
├── integration/
└── molecule/
```

The exact testing framework will be selected when role development begins.

Testing should cover:

* syntax
* idempotency
* configuration validity
* service state
* expected functionality
* failure handling

---

## 37. Git and Role Development

Role changes are infrastructure changes and must be reviewed through Git.

Before committing:

```bash
git status --short
```

```bash
git diff --check
```

For existing tracked files:

```bash
git diff
```

For newly created files:

```bash
git status --short
```

Then validate the affected automation.

A role should not be committed solely because its YAML syntax is valid.

Functional validation is also required.

---

## 38. Safe Role Development Workflow

Use the following workflow:

```text
Define requirement
       |
       v
Design role boundary
       |
       v
Define variables
       |
       v
Implement tasks
       |
       v
Add templates/files if required
       |
       v
Add handlers
       |
       v
Validate syntax
       |
       v
Run check mode where practical
       |
       v
Execute against controlled target
       |
       v
Verify service/function
       |
       v
Test idempotency
       |
       v
Review Git diff
       |
       v
Commit
```

This provides a repeatable engineering process.

---

## 39. Idempotency Test

A role should ideally be executed at least twice during development.

First run:

```text
changed > 0
```

Second run:

```text
changed = 0
```

The exact result depends on the role and environment, but unnecessary repeated changes should be investigated.

For example, a service should not restart on every execution if its configuration has not changed.

---

## 40. Failure Handling

Roles should fail safely.

Examples:

* validate configuration before service restart
* avoid destructive operations by default
* use explicit conditions
* preserve important files before replacement when required
* avoid unbounded shell commands
* verify critical operations

Destructive actions should require an explicit operational reason and appropriate safeguards.

---

## 41. Production-Like Separation

The Linux-AIOps project should maintain a separation between:

### Configuration

Defines desired state.

### Automation

Implements desired state.

### Verification

Confirms the state exists.

### Documentation

Explains architecture and operations.

### Git

Provides change history and review.

This separation prevents the automation repository from becoming an unstructured collection of scripts.

---

## 42. Current Implementation Status

The following is currently implemented and verified:

```text
Ansible controller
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

The following Phase 07 documentation is being established:

```text
docs/07-automation/
├── README.md
├── inventory-design.md
├── playbook-standards.md
├── ansible-configuration.md
└── roles-and-structure.md
```

The role directories described elsewhere in this document are design targets and are not claimed to be implemented unless they actually exist in the repository.

---

## 43. Current Automation Maturity

The project is transitioning from basic Ansible connectivity and playbook practice toward structured infrastructure automation.

The progression is:

```text
Basic Ansible connectivity
        |
        v
Inventory design
        |
        v
Playbook standards
        |
        v
Controller configuration
        |
        v
Role design
        |
        v
Reusable infrastructure automation
        |
        v
Testing and verification
        |
        v
Operational automation
```

Each stage should be implemented and verified before being treated as operational capability.

---

## 44. Standards for Future Roles

Every future production-like role should answer these questions:

1. What infrastructure function does this role manage?
2. Which hosts can use it?
3. What variables does it require?
4. Which variables have safe defaults?
5. Does it require `become`?
6. Does it contain templates?
7. Does it contain handlers?
8. Is it idempotent?
9. How is configuration validated?
10. How is successful operation verified?
11. What happens if validation fails?
12. Does it contain or require secrets?
13. How is it tested?
14. How is it documented?
15. How is it changed and reviewed in Git?

If these questions cannot be answered clearly, the role is not yet ready for production-like use.

---

## 45. Operational Standard

The Linux-AIOps Ansible repository follows these role and structure principles:

1. Keep repository structure predictable.
2. Keep inventory separate from automation logic.
3. Keep controller configuration separate from inventory data.
4. Use simple playbooks when roles are unnecessary.
5. Introduce roles when reuse or functional complexity justifies them.
6. Keep roles focused on a meaningful operational function.
7. Prefer Ansible modules over shell commands.
8. Design tasks to be idempotent.
9. Use handlers for change-triggered service actions.
10. Validate service configuration before reload/restart.
11. Keep secrets out of plaintext repository files.
12. Use variables instead of hard-coded environment-specific values.
13. Avoid unnecessary variable precedence complexity.
14. Test role behavior and idempotency.
15. Document role purpose and operational behavior.
16. Keep future design clearly separated from implemented functionality.
17. Use Git to review and control automation changes.
18. Verify the actual infrastructure state after automation.

---

## 46. Related Documentation

Related Phase 07 documentation:

```text
docs/07-automation/README.md
docs/07-automation/inventory-design.md
docs/07-automation/playbook-standards.md
docs/07-automation/ansible-configuration.md
docs/07-automation/roles-and-structure.md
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

## 47. Document Status

**Status:** Active

**Scope:** Ansible repository structure, role design, and development standards

**Controller:** `ansible01.linux-aiops.online`

**Repository:** `~/devops-lab`

**Current managed infrastructure:** DNS01 and DNS02

This document defines the structure and standards for expanding the Linux-AIOps automation platform. Future roles and supporting directories must be implemented, tested, and verified before they are described as operational capabilities.
