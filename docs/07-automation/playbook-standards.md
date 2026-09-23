# Ansible Playbook Standards

## 1. Purpose

This document defines the standards for designing, writing, reviewing, executing, and maintaining Ansible playbooks in the Linux-AIOps practice infrastructure.

The objective is to ensure that automation is:

* predictable
* repeatable
* readable
* idempotent
* validated before deployment
* safe to execute
* easy to troubleshoot
* suitable for production-oriented operational practices

These standards apply to playbooks used against the Linux-AIOps infrastructure.

---

## 2. Automation Design Principles

Ansible automation should follow these principles:

1. Prefer declarative configuration over imperative shell commands.
2. Make tasks idempotent whenever possible.
3. Keep playbooks readable and focused on orchestration.
4. Use modules instead of shell commands when an Ansible module provides the required functionality.
5. Validate configuration before restarting or reloading services.
6. Separate configuration management from verification.
7. Avoid embedding secrets directly in playbooks.
8. Use variables for values that may change between environments.
9. Use handlers for service restarts and reloads triggered by configuration changes.
10. Make failure conditions explicit.
11. Avoid unnecessary changes to managed systems.
12. Test automation against the intended inventory before production-like execution.

---

## 3. Playbook Naming

Playbook filenames should describe their operational purpose.

Recommended examples:

```text
site.yml
dns.yml
dhcp.yml
bind.yml
kea.yml
backup.yml
hardening.yml
monitoring.yml
verification.yml
```

Avoid vague names such as:

```text
test.yml
new.yml
final.yml
final2.yml
working.yml
temp.yml
```

Temporary experimental playbooks should be clearly identified and should not become part of the permanent automation structure without review.

---

## 4. Playbook Structure

A standard playbook should use YAML document syntax and a clear play definition.

Example:

```yaml
---
- name: Configure DNS primary server
  hosts: dns_primary
  become: true

  tasks:
    - name: Ensure required package is installed
      ansible.builtin.package:
        name: bind9
        state: present
```

The playbook should normally contain:

1. YAML document marker.
2. Descriptive play name.
3. Target inventory group.
4. Privilege escalation when required.
5. Variables when required.
6. Tasks.
7. Handlers when required.
8. Tags when useful for operational control.

---

## 5. Descriptive Names

Playbooks, plays, tasks, and handlers should have meaningful names.

Preferred:

```yaml
- name: Ensure BIND package is installed
```

Avoid:

```yaml
- name: Install
```

A good task name should describe the intended state or operation.

This improves:

* execution readability
* troubleshooting
* auditability
* interview demonstration
* operational handover

---

## 6. Inventory Targeting

Playbooks should target logical inventory groups instead of individual IP addresses whenever possible.

Preferred:

```yaml
hosts: dns_primary
```

or:

```yaml
hosts: dns_servers
```

Avoid embedding infrastructure IP addresses directly into playbook targeting:

```yaml
hosts: 10.20.20.10
```

The inventory is responsible for mapping logical host names to infrastructure addresses.

Current DNS inventory groups include:

```text
dns_servers
├── dns_primary
│   └── dns01
└── dns_secondary
    └── dns02
```

This separation allows the same playbook logic to be reused when infrastructure addressing changes.

---

## 7. Idempotency

Idempotency is a core Ansible requirement.

Running the same playbook repeatedly should produce the same desired state without making unnecessary changes.

Preferred:

```yaml
- name: Ensure configuration directory exists
  ansible.builtin.file:
    path: /etc/example
    state: directory
    mode: '0755'
```

Avoid using unrestricted commands such as:

```yaml
- name: Create directory
  ansible.builtin.shell: mkdir -p /etc/example
```

Ansible modules normally provide state-aware behavior and should be preferred.

---

## 8. Module Selection

Use the most specific Ansible module available.

Examples:

| Requirement                             | Preferred module                  |
| --------------------------------------- | --------------------------------- |
| Install package                         | `ansible.builtin.package`         |
| Manage Debian package                   | `ansible.builtin.apt`             |
| Manage file                             | `ansible.builtin.file`            |
| Copy file                               | `ansible.builtin.copy`            |
| Deploy template                         | `ansible.builtin.template`        |
| Manage service                          | `ansible.builtin.service`         |
| Manage systemd unit                     | `ansible.builtin.systemd_service` |
| Manage users                            | `ansible.builtin.user`            |
| Manage groups                           | `ansible.builtin.group`           |
| Execute command when unavoidable        | `ansible.builtin.command`         |
| Execute shell features when unavoidable | `ansible.builtin.shell`           |

The fully qualified collection name should be preferred for built-in modules:

```yaml
ansible.builtin.file
ansible.builtin.template
ansible.builtin.service
```

---

## 9. Shell and Command Usage

Shell and command tasks should be used only when an appropriate module does not provide the required functionality.

Avoid:

```yaml
- name: Restart BIND
  ansible.builtin.shell: systemctl restart bind9
```

Prefer:

```yaml
- name: Ensure BIND is running
  ansible.builtin.service:
    name: bind9
    state: started
```

When a command is unavoidable, document why it is required.

For read-only verification commands, `ansible.builtin.command` is generally preferable to `shell` when shell interpretation is unnecessary.

---

## 10. Configuration Validation

Configuration validation should occur before a service restart or reload.

For example, when managing BIND configuration:

```text
Deploy configuration
        |
        v
Validate configuration
        |
   +----+----+
   |         |
  PASS      FAIL
   |         |
   v         v
Reload    Stop change
service   and investigate
```

The automation should avoid knowingly restarting a service with invalid configuration.

Where supported, use module validation mechanisms or explicit validation commands.

---

## 11. Handlers

Service restarts and reloads should normally be triggered by handlers rather than executed unconditionally.

Example:

```yaml
tasks:
  - name: Deploy BIND configuration
    ansible.builtin.template:
      src: named.conf.local.j2
      dest: /etc/bind/named.conf.local
      owner: root
      group: bind
      mode: '0644'
    notify: Reload BIND

handlers:
  - name: Reload BIND
    ansible.builtin.service:
      name: bind9
      state: reloaded
```

This prevents unnecessary service disruption when the configuration has not changed.

---

## 12. File Permissions and Ownership

Automation must explicitly manage ownership and permissions for important configuration files.

Example:

```yaml
- name: Deploy application configuration
  ansible.builtin.template:
    src: application.conf.j2
    dest: /etc/application/application.conf
    owner: root
    group: root
    mode: '0644'
```

Sensitive files should use restrictive permissions.

Private keys, credentials, and other secrets must not be stored in plain text inside the Git repository.

---

## 13. Variables

Values that may change between systems should be represented as variables rather than repeated literals.

Example:

```yaml
dns_domain: linux-aiops.online
dns_primary_ip: 10.20.20.10
dns_secondary_ip: 10.20.20.11
```

Variables should have descriptive names.

Avoid unnecessarily creating variables for values that are constant and used only once.

---

## 14. Secrets

Secrets must not be hard-coded into playbooks.

Examples of sensitive data include:

* passwords
* API tokens
* private keys
* authentication credentials
* WireGuard private keys
* encryption keys

Use an appropriate secret-management mechanism such as Ansible Vault when secrets are required by automation.

Example:

```text
group_vars/
└── all/
    ├── vars.yml
    └── vault.yml
```

The encrypted vault file may be stored in Git when managed correctly, but the vault password must remain outside the repository.

---

## 15. Check Mode and Diff Mode

Automation should be tested with Ansible check mode where supported:

```bash
ansible-playbook -i inventory/hosts.yml playbooks/example.yml --check
```

For configuration changes, diff mode can help identify the intended modification:

```bash
ansible-playbook -i inventory/hosts.yml playbooks/example.yml --check --diff
```

Check mode does not replace functional testing. Some modules and commands cannot fully simulate their final behavior in check mode.

---

## 16. Syntax Validation

Playbooks should be syntax-checked before execution:

```bash
ansible-playbook \
  -i inventory/hosts.yml \
  playbooks/example.yml \
  --syntax-check
```

A syntax check confirms that Ansible can parse the playbook.

It does not prove that:

* SSH access works
* variables are correct
* modules will succeed
* configuration is valid
* the resulting service works

---

## 17. Inventory Validation

Before executing a playbook, validate the inventory.

Examples:

```bash
ansible-inventory -i inventory/hosts.yml --graph
```

and:

```bash
ansible-inventory -i inventory/hosts.yml --list
```

The inventory should represent the current infrastructure architecture.

For the Linux-AIOps environment, the active inventory currently maps:

```text
dns01 -> 10.20.20.10
dns02 -> 10.20.20.11
```

with DNS roles represented by logical inventory groups.

---

## 18. Connectivity Verification

Before configuration automation, verify Ansible connectivity:

```bash
ansible \
  -i inventory/hosts.yml \
  dns_servers \
  -m ansible.builtin.ping
```

Expected result:

```text
dns01 | SUCCESS
dns02 | SUCCESS
```

Connectivity verification confirms that Ansible can establish the required remote management connection and execute the Ansible Python module.

---

## 19. Privilege Escalation

Use privilege escalation only when required.

Example:

```yaml
- name: Configure DNS server
  hosts: dns_servers
  become: true
```

Avoid using root privileges for tasks that do not require them.

This follows the principle of least privilege and makes automation behavior easier to understand.

---

## 20. Tags

Tags may be used when a playbook contains multiple operational areas.

Example:

```yaml
tasks:

  - name: Configure BIND
    ansible.builtin.template:
      ...
    tags:
      - dns
      - bind

  - name: Verify DNS service
    ansible.builtin.command:
      ...
    tags:
      - verification
```

Tags can allow targeted execution:

```bash
ansible-playbook \
  -i inventory/hosts.yml \
  playbooks/dns.yml \
  --tags verification
```

Tags should be meaningful and should not be added merely to increase complexity.

---

## 21. Error Handling

Automation should fail safely.

Do not hide errors with unrestricted use of:

```yaml
failed_when: false
```

or:

```yaml
ignore_errors: true
```

If an error is intentionally acceptable, document the reason and define an appropriate success condition.

Example:

```yaml
failed_when:
  - result.rc != 0
  - "'already configured' not in result.stdout"
```

Failure handling should make operational intent explicit.

---

## 22. Verification Tasks

Configuration automation should be followed by verification.

Examples include:

```bash
systemctl is-active bind9
```

or:

```bash
dig @10.20.20.10 linux-aiops.online SOA +short
```

An automation workflow should distinguish between:

1. configuration deployment
2. service state validation
3. functional verification

A successful Ansible run alone does not prove that the application or infrastructure service is functioning correctly.

---

## 23. Change Safety

For high-risk infrastructure changes, automation should follow:

```text
Backup
  ↓
Validate
  ↓
Deploy
  ↓
Service reload/restart
  ↓
Verify
  ↓
Functional test
  ↓
Record result
```

Examples of high-risk changes include:

* DNS zone changes
* BIND configuration changes
* DHCP configuration changes
* firewall changes
* routing changes
* WireGuard changes
* authentication changes

Existing backup and recovery procedures must be followed for changes that could affect service availability.

---

## 24. Production-Like Execution Workflow

The recommended workflow is:

```text
1. Review change
       ↓
2. Confirm inventory
       ↓
3. Confirm connectivity
       ↓
4. Backup critical configuration
       ↓
5. Syntax-check playbook
       ↓
6. Run check mode where appropriate
       ↓
7. Execute playbook
       ↓
8. Review changed/failed tasks
       ↓
9. Validate service configuration
       ↓
10. Verify service state
       ↓
11. Perform functional test
       ↓
12. Record result
```

This workflow separates preparation, automation, and verification.

---

## 25. Git and Change Control

Automation changes should be tracked in Git.

Before committing:

```bash
git diff --check
git status
```

Review the actual changes:

```bash
git diff
```

After validation:

```bash
git add <files>
git commit -m "automation: <description>"
```

Commit messages should describe the purpose of the change.

Avoid committing:

* passwords
* private keys
* unencrypted secrets
* temporary credentials
* generated runtime state
* unnecessary backup contents

---

## 26. Review Checklist

Before considering a playbook ready, verify:

* [ ] Playbook has a clear purpose.
* [ ] Target inventory group is correct.
* [ ] Task names are descriptive.
* [ ] Built-in modules use FQCN where appropriate.
* [ ] Tasks are idempotent.
* [ ] Shell/command usage is justified.
* [ ] Variables are used appropriately.
* [ ] Secrets are protected.
* [ ] File permissions are explicit where required.
* [ ] Handlers are used for configuration-triggered service reloads/restarts.
* [ ] Configuration validation is performed before service disruption.
* [ ] Syntax check passes.
* [ ] Check mode has been considered.
* [ ] Inventory has been validated.
* [ ] Connectivity has been verified.
* [ ] Functional verification exists.
* [ ] Changes are reviewed in Git.
* [ ] Documentation reflects the actual implementation.

---

## 27. Linux-AIOps Standard

For this practice infrastructure, Ansible automation should follow:

```text
Inventory
    ↓
Connectivity
    ↓
Validation
    ↓
Backup
    ↓
Automation
    ↓
Configuration Validation
    ↓
Service Validation
    ↓
Functional Verification
    ↓
Git Change Record
```

The objective is not simply to demonstrate that Ansible can execute a task.

The objective is to demonstrate an operational automation lifecycle that is repeatable, auditable, recoverable, and suitable for production-oriented infrastructure management.
