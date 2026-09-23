# Ansible Inventory Design

## 1. Purpose

This document defines the inventory design used by the Linux-AIOps Ansible environment.

The inventory represents the current infrastructure architecture and provides controlled logical targeting for automation.

---

## 2. Active Inventory

The active inventory is:

```text
inventory/hosts.yml
```

The default inventory is configured through:

```text
ansible.cfg
```

The active inventory reflects the current Linux-AIOps infrastructure rather than the previous Phase 1 test-node addressing.

---

## 3. Current Inventory Hierarchy

```text
all
└── linux_aiops
    └── infrastructure
        └── dns_servers
            ├── dns_primary
            │   └── dns01
            └── dns_secondary
                └── dns02
```

The hierarchy provides both host-level and functional targeting.

---

## 4. Managed Hosts

| Inventory Host | IP Address  | FQDN                     | Function                    |
| -------------- | ----------- | ------------------------ | --------------------------- |
| dns01          | 10.20.20.10 | dns01.linux-aiops.online | BIND primary, Kea DHCP/DDNS |
| dns02          | 10.20.20.11 | dns02.linux-aiops.online | BIND secondary, Kea DHCP    |

The inventory names are stable logical identifiers.

The `ansible_host` value represents the actual management address.

---

## 5. Functional Groups

### dns_primary

Contains:

```text
dns01
```

This group is intended for automation that applies specifically to the primary DNS/DHCP node.

### dns_secondary

Contains:

```text
dns02
```

This group is intended for automation that applies specifically to the secondary DNS/DHCP node.

### dns_servers

Contains both DNS roles:

```text
dns_primary
dns_secondary
```

This group should be used when the same operation must be applied to both DNS servers.

### infrastructure

Contains:

```text
dns_servers
```

This provides a higher-level infrastructure grouping.

### linux_aiops

Contains:

```text
infrastructure
```

This represents the complete current Linux-AIOps managed infrastructure scope.

---

## 6. Host Connection Variables

The current host definitions contain the connection variables required by Ansible:

```yaml
ansible_host
ansible_user
ansible_ssh_private_key_file
```

The active configuration uses:

```text
ansible_host:
  dns01 = 10.20.20.10
  dns02 = 10.20.20.11

ansible_user:
  javed

ansible_ssh_private_key_file:
  ~/.ssh/id_ed25519
```

The SSH private key remains outside the Git repository.

---

## 7. SSH Authentication

SSH key authentication from Ansible01 to DNS01 and DNS02 has been verified.

The public key was installed on both managed hosts.

Passwordless public-key authentication was tested with:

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

Expected results:

```text
dns01.linux-aiops.online
dns02.linux-aiops.online
```

---

## 8. Inventory Validation

The inventory structure should be validated with:

```bash
ansible-inventory -i inventory/hosts.yml --graph
```

The resolved inventory data can be inspected with:

```bash
ansible-inventory -i inventory/hosts.yml --list
```

A specific host's resolved variables can be inspected with:

```bash
ansible-inventory -i inventory/hosts.yml --host dns01
```

---

## 9. Connectivity Validation

Connectivity to both DNS servers is tested using:

```bash
ansible -i inventory/hosts.yml dns_servers -m ansible.builtin.ping
```

Current verified result:

```text
dns01 | SUCCESS
dns02 | SUCCESS
```

This confirms that the active inventory, SSH authentication, remote Python availability, and Ansible connectivity are functioning for the current managed nodes.

---

## 10. Targeting Examples

Target DNS01 only:

```bash
ansible dns01 -m ansible.builtin.ping
```

Target DNS02 only:

```bash
ansible dns02 -m ansible.builtin.ping
```

Target the primary group:

```bash
ansible dns_primary -m ansible.builtin.ping
```

Target the secondary group:

```bash
ansible dns_secondary -m ansible.builtin.ping
```

Target both DNS servers:

```bash
ansible dns_servers -m ansible.builtin.ping
```

Target the infrastructure group:

```bash
ansible infrastructure -m ansible.builtin.ping
```

Target the Linux-AIOps group:

```bash
ansible linux_aiops -m ansible.builtin.ping
```

---

## 11. Group Design Principle

Groups should represent infrastructure function or operational responsibility.

Examples of future groups may include:

```text
dns_servers
dhcp_servers
automation
monitoring
application_servers
security
```

Groups should be added when the corresponding infrastructure components are actually introduced into the managed environment.

The inventory should not contain speculative hosts simply to make the structure appear larger.

---

## 12. Inventory and Network Architecture

The inventory does not replace the network architecture documentation.

The network architecture remains documented in:

```text
docs/01-architecture/
docs/02-networking/
```

The inventory represents the hosts that Ansible manages within that architecture.

Current DNS management addresses are:

```text
DNS01
10.20.20.10

DNS02
10.20.20.11
```

The Automation controller is:

```text
Ansible01
10.20.50.10
```

---

## 13. Legacy Phase 1 Inventory

The previous test inventory is retained as:

```text
inventory/hosts-phase1.yml
```

It contains the earlier Phase 1 test-node addressing.

It is not the active inventory.

The file is retained for historical reference and should not be used for current Linux-AIOps infrastructure automation.

---

## 14. Inventory Safety

Before running an infrastructure change:

1. Confirm the inventory file.
2. Confirm the target host or group.
3. Confirm the resolved addresses.
4. Confirm SSH connectivity.
5. Confirm privilege requirements.
6. Validate the playbook.
7. Use check mode where appropriate.
8. Execute only against the intended target.

Useful commands:

```bash
ansible-inventory -i inventory/hosts.yml --graph
```

```bash
ansible-inventory -i inventory/hosts.yml --list
```

```bash
ansible -i inventory/hosts.yml dns_servers -m ansible.builtin.ping
```

---

## 15. Inventory Expansion

When new infrastructure is introduced, add it according to the actual architecture.

The normal process is:

```text
New infrastructure component
        ↓
Architecture defined
        ↓
Management address established
        ↓
SSH/access validated
        ↓
Host added to inventory
        ↓
Functional group assigned
        ↓
Connectivity tested
        ↓
Automation introduced
```

This prevents the inventory from becoming disconnected from the real infrastructure.

---

## 16. Variables and Secrets

Inventory should contain non-sensitive connection information where appropriate.

Sensitive information should not be stored directly in:

```text
inventory/hosts.yml
```

Examples of information that must be protected include:

* Passwords
* API tokens
* Private keys
* Service credentials
* Encryption keys

Where Ansible must manage encrypted secrets, Ansible Vault should be used.

---

## 17. Operational Standard

The inventory is the source of truth for Ansible host targeting.

The network architecture is the source of truth for actual infrastructure topology and addressing.

Therefore:

```text
Architecture
     ↓
Network addressing
     ↓
Inventory
     ↓
Playbooks
     ↓
Roles
```

Changes to infrastructure addressing or host roles must be reflected in the appropriate documentation and inventory.

---

## 18. Current Status

The active inventory is operational.

Verified:

```text
dns01
10.20.20.10
dns01.linux-aiops.online
```

```text
dns02
10.20.20.11
dns02.linux-aiops.online
```

Ansible SSH key authentication is operational.

Ansible ping against `dns_servers` returns successful results for both hosts.

The previous Phase 1 inventory remains preserved separately.

---

## 19. Related Documentation

Inventory design is related to:

```text
docs/01-architecture/
docs/02-networking/
docs/03-dns/
docs/04-dhcp/
docs/06-backup-recovery/
docs/07-automation/
```

Future host additions should update both the inventory and the relevant infrastructure documentation where required.
