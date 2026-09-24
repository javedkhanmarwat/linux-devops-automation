# 08.3 — SSH Hardening

## Purpose

This document defines the SSH security baseline for the Linux-AIOps lab.

SSH is the primary remote administration protocol for Linux systems in this environment. Hardening must therefore improve security without creating an administrative lockout or breaking Ansible automation.

This document covers:

* SSH authentication
* administrative access control
* root login policy
* password and public-key authentication
* allowed users and groups
* SSH configuration management
* safe configuration changes
* firewall relationship
* logging and troubleshooting
* Ansible integration
* cross-platform considerations
* verification and recovery
* Senior Linux System Administrator interview knowledge

This document defines the **target security baseline**. It does not claim that every control is currently enabled on the lab systems.

---

# 1. SSH Security Objectives

The SSH baseline has five primary objectives:

1. Allow only authorized administrators and automation.
2. Prefer strong authentication methods.
3. Prevent unnecessary direct root access.
4. Reduce unnecessary SSH attack surface.
5. Ensure hardening changes can be safely validated and recovered.

Security changes must never be applied blindly to a remote production-style system.

The administrator must maintain a known-good access path before applying restrictive SSH changes.

---

# 2. Current Lab Management Context

The lab contains multiple administrative paths.

### Primary management architecture

```text
Windows 2
   |
   v
OPNsense-MGMT
   |
   | WireGuard
   v
OPNsense-INFRA
   |
   +----------------------+
   |                      |
   v                      v
Jumpbox01              Infrastructure hosts
10.20.10.10
   |
   v
Linux administration
```

Ansible01 is located on the Automation network:

```text
Automation Network
10.20.50.0/24

OPNsense-INFRA
10.20.50.1
       |
       v
Ansible01
10.20.50.10
```

The authoritative infrastructure hosts include:

| Host      |       Address | Role               |
| --------- | ------------: | ------------------ |
| DNS01     | `10.20.20.10` | BIND + Kea + DDNS  |
| DNS02     | `10.20.20.11` | BIND + Kea         |
| Ansible01 | `10.20.50.10` | Ansible controller |

SSH hardening must preserve the management and automation paths required by these systems.

The exact currently effective SSH configuration must be verified on each host before changing it.

---

# 3. SSH Threat Model

SSH can be attacked through several paths:

* password guessing
* credential reuse
* stolen private keys
* unauthorized administrative accounts
* direct root login
* exposed SSH services
* weak or legacy cryptographic algorithms
* excessive authentication attempts
* unnecessary forwarding features
* compromised management hosts
* firewall exposure
* configuration mistakes
* automation account misuse

SSH hardening therefore cannot be treated as only an `sshd_config` exercise.

The complete control is:

```text
Network exposure
      |
      v
Firewall
      |
      v
sshd listener
      |
      v
Authentication
      |
      v
Authorization
      |
      v
Privilege escalation
      |
      v
Logging + auditing
```

---

# 4. Authentication Model

## 4.1 Preferred authentication

The preferred administrative authentication method is public-key authentication.

The model is:

```text
Administrator
    |
    | private key
    v
SSH client
    |
    | authentication
    v
sshd
    |
    | public key verification
    v
Authorized account
```

The private key remains with the administrator.

The corresponding public key is installed on the target account.

---

## 4.2 Private key protection

Private SSH keys must:

* never be committed to Git
* never be stored inside configuration repositories
* never be copied into documentation
* never be shared between unrelated administrators
* use appropriate filesystem permissions
* be protected with a passphrase where appropriate
* be removed or rotated when no longer authorized

Typical private-key permissions should prevent other users from reading the key.

Example:

```bash
chmod 600 ~/.ssh/id_ed25519
```

The exact key type may differ between environments.

The important security principle is that possession of a private key can provide administrative access.

---

# 5. Public-Key Authentication

The target administrative model is:

```text
named administrator
        |
        v
SSH public-key authentication
        |
        v
normal Linux account
        |
        v
sudo
        |
        v
privileged operation
```

This is preferable to routine direct root SSH access because administrative actions can be associated with a named account.

---

## 5.1 Verify public-key authentication

Before disabling password authentication, verify that key authentication actually works.

Example:

```bash
ssh -o PreferredAuthentications=publickey user@server
```

The exact username and hostname must match the target environment.

Do not assume that successful SSH access means public-key authentication was used.

Use verbose SSH output when necessary:

```bash
ssh -v user@server
```

Look for authentication messages indicating that the public key was accepted.

---

# 6. Root Login Policy

## 6.1 Target baseline

The security baseline should normally prevent direct SSH login as root:

```text
PermitRootLogin no
```

The preferred administrative model is:

```text
named administrator
        |
        v
SSH
        |
        v
sudo
        |
        v
root privileges when required
```

This provides better accountability than sharing direct root SSH access.

---

## 6.2 Important exception handling

Some environments may require temporary or controlled root SSH access.

Before changing the setting, verify:

* console access exists
* another administrative account works
* sudo works
* automation does not depend on direct root SSH
* recovery procedures are documented

Never disable root SSH access as an isolated change without verifying the replacement administrative path.

---

# 7. Password Authentication

## 7.1 Security target

Password authentication should normally be disabled after reliable public-key authentication has been verified.

Typical target:

```text
PasswordAuthentication no
```

However, this is a **change-control decision**, not a setting to copy blindly.

---

## 7.2 Safe migration sequence

Use this order:

```text
1. Confirm named admin account
        |
        v
2. Confirm sudo access
        |
        v
3. Confirm public-key login
        |
        v
4. Open a second SSH session
        |
        v
5. Validate sshd configuration
        |
        v
6. Apply/reload configuration
        |
        v
7. Test a new SSH session
        |
        v
8. Keep the existing session open
        |
        v
9. Verify Ansible connectivity
```

Only after successful verification should the old authentication method be removed.

---

# 8. User and Group Restrictions

SSH access should be limited to accounts that actually require remote administration.

Two common controls are:

```text
AllowUsers
AllowGroups
```

Use one or both only after understanding the complete account model.

---

## 8.1 AllowUsers

Example:

```text
AllowUsers admin1
```

This explicitly permits selected users.

Advantages:

* simple
* highly explicit
* useful for small environments

Risk:

A mistake can immediately prevent an administrator or automation account from connecting.

---

## 8.2 AllowGroups

Example:

```text
AllowGroups sshadmins
```

This permits users who belong to the specified group.

Advantages:

* easier to manage when multiple administrators exist
* centralizes SSH authorization around group membership

Risk:

The required Ansible account or emergency administrator may be unintentionally excluded.

---

## 8.3 Recommended principle

Use the smallest practical set of SSH-authorized users or groups.

Before applying either control, verify:

```bash
id <username>
```

and:

```bash
getent group <group>
```

Confirm that every required administrative account is covered.

---

# 9. SSH Listening and Network Exposure

SSH should not be unnecessarily exposed to every network.

The security model should be:

```text
Allowed management sources
        |
        v
Host firewall
        |
        v
SSH service
```

The exact allowed source networks must be derived from the actual management architecture.

Do not expose SSH broadly simply because the service is needed for administration.

---

## 9.1 Verify current listener

Use:

```bash
ss -lntp | grep ':22'
```

This verifies whether SSH is listening and on which addresses.

A listener such as:

```text
0.0.0.0:22
```

means SSH is listening on all IPv4 interfaces.

That does not automatically mean SSH is externally reachable because firewall rules may still restrict access.

Therefore always evaluate:

```text
Listener + Routing + Firewall
```

together.

---

# 10. SSH Port Changes

Changing the default SSH port is not a substitute for proper authentication and firewall security.

A non-standard port may reduce automated noise, but it does not replace:

* strong authentication
* firewall restrictions
* account controls
* patching
* logging
* least privilege

Therefore, changing the SSH port is not a mandatory baseline control.

If the port is changed for an operational reason, all dependent systems must be updated.

For example:

```text
SSH client
Ansible inventory
Firewall
Monitoring
Documentation
Recovery procedures
```

must all agree on the new port.

---

# 11. SSH Configuration Files

The primary OpenSSH server configuration is normally:

```text
/etc/ssh/sshd_config
```

Modern OpenSSH installations may also use configuration fragments under:

```text
/etc/ssh/sshd_config.d/
```

The exact include structure must be verified on the target operating system.

Do not assume that editing the main file is always the correct method.

---

## 11.1 Configuration precedence

SSH configuration can contain multiple files and conditional sections.

The effective configuration should therefore be verified instead of being inferred from a single file.

Use:

```bash
sshd -T
```

This displays the effective server configuration.

For conditional `Match` rules, the effective configuration can also be evaluated using connection context where supported:

```bash
sshd -T -C user=<user>,addr=<client-ip>,host=<hostname>
```

This is useful when configuration behaves differently for different users or source addresses.

---

# 12. Drop-In Configuration Strategy

Where the operating system and OpenSSH packaging support it, configuration fragments can make hardening easier to manage.

Typical structure:

```text
/etc/ssh/
├── sshd_config
└── sshd_config.d/
    └── security-hardening.conf
```

Advantages:

* clearer separation of security policy
* easier auditing
* easier automation
* lower risk of modifying vendor-managed configuration unnecessarily

However, drop-ins must be understood before use.

Do not create a fragment simply because the directory exists.

First verify:

```bash
sshd -T
```

and inspect the effective include behavior.

---

# 13. Recommended SSH Baseline Controls

The following controls should be evaluated as part of the baseline.

| Control                   | Target                          | Purpose                              |
| ------------------------- | ------------------------------- | ------------------------------------ |
| Public-key authentication | Enabled                         | Strong administrative authentication |
| Direct root SSH           | Disabled                        | Reduce privileged remote exposure    |
| Password authentication   | Disabled after key verification | Reduce password attacks              |
| Authorized users/groups   | Restricted                      | Least privilege                      |
| SSH exposure              | Management sources only         | Reduce attack surface                |
| Weak algorithms           | Avoid                           | Cryptographic security               |
| Authentication attempts   | Limited                         | Reduce brute-force attempts          |
| Login grace period        | Reasonable                      | Reduce unauthenticated connections   |
| Idle sessions             | Controlled where appropriate    | Reduce stale sessions                |
| X11 forwarding            | Disabled if unnecessary         | Reduce attack surface                |
| TCP forwarding            | Disabled if unnecessary         | Reduce tunneling capability          |
| Tunnel/device forwarding  | Disabled if unnecessary         | Reduce attack surface                |
| Logging                   | Enabled                         | Investigation and auditing           |
| Configuration validation  | Required before reload          | Prevent lockout                      |

Not every optional control should be enabled without checking application, administration, and automation requirements.

---

# 14. Authentication Attempt Controls

OpenSSH provides controls that can limit repeated authentication attempts.

Examples include:

```text
MaxAuthTries
LoginGraceTime
```

The purpose is to reduce opportunities for repeated authentication attempts.

Values should be selected according to operational requirements rather than copied blindly from generic hardening guides.

The administrator should understand the effect before applying the setting.

---

# 15. Session Management

OpenSSH supports keepalive-related settings such as:

```text
ClientAliveInterval
ClientAliveCountMax
```

These can help detect disconnected or stale sessions.

They must be selected carefully.

Very aggressive values can terminate legitimate administrative sessions during:

* network interruptions
* slow connections
* maintenance
* long-running operations

Therefore the target should balance security and operational reliability.

---

# 16. SSH Forwarding Controls

SSH supports multiple forwarding capabilities.

Examples include:

* TCP forwarding
* X11 forwarding
* agent forwarding
* tunnel interfaces

If a feature is not required, disabling it can reduce attack surface.

Examples of settings that may require review include:

```text
X11Forwarding
AllowTcpForwarding
PermitTunnel
```

Do not disable forwarding globally until its operational requirement is known.

Some administrative workflows and automation environments may legitimately depend on forwarding.

---

# 17. Cryptographic Configuration

SSH cryptographic algorithms should follow the supported modern defaults of the installed OpenSSH version unless organizational policy requires a specific configuration.

Avoid enabling obsolete algorithms merely for compatibility.

Before explicitly defining:

* ciphers
* MACs
* key-exchange algorithms
* host-key algorithms

verify what the installed OpenSSH version supports.

Useful commands include:

```bash
ssh -Q cipher
ssh -Q mac
ssh -Q kex
ssh -Q key
```

Client and server versions should be considered when troubleshooting compatibility.

The security objective is to remove genuinely weak legacy algorithms without unnecessarily breaking supported clients.

---

# 18. SSH Host Keys

SSH server host keys provide server identity to clients.

Typical host-key files may include:

```text
/etc/ssh/ssh_host_*
```

Do not delete or regenerate host keys casually.

Regenerating a host key changes the server identity presented to SSH clients and can trigger host-key verification warnings.

Before rotating host keys:

* document the reason
* understand client impact
* back up required configuration
* plan the change
* verify the new identity

Private host keys must never be committed to Git.

---

# 19. Firewall Relationship

SSH hardening is incomplete if the network firewall allows unrestricted SSH access.

The target model is:

```text
Management network
       |
       v
Firewall policy
       |
       v
TCP/22
       |
       v
sshd
```

The host firewall should allow SSH only from the required management sources where practical.

The exact rules must be based on the actual architecture.

Do not assume:

```text
TCP/22 open = secure
```

and do not assume:

```text
sshd configured securely = network exposure solved
```

Both layers must be reviewed.

---

# 20. RHEL Family Considerations

Applicable systems may include:

* RHEL
* Rocky Linux
* AlmaLinux
* CentOS Stream

Common SSH service naming is:

```bash
systemctl status sshd
```

Configuration is commonly under:

```text
/etc/ssh/
```

SELinux may also enforce security policy.

After SSH configuration changes, verify both:

```text
OpenSSH configuration
+
SELinux policy
```

Do not disable SELinux merely to make an SSH configuration work.

If SELinux blocks an operation, investigate the policy and denial first.

---

# 21. Debian Family Considerations

Applicable systems may include:

* Debian
* Ubuntu

The SSH service is commonly named:

```bash
ssh
```

Check the actual service:

```bash
systemctl status ssh
```

The configuration is normally under:

```text
/etc/ssh/
```

Modern Debian-family OpenSSH packages may also use:

```text
/etc/ssh/sshd_config.d/
```

AppArmor may provide additional security controls on some Debian-family systems.

As with SELinux, do not disable AppArmor simply to bypass a configuration problem.

---

# 22. Cross-Platform Service Verification

Do not assume the service name.

First identify the installed SSH service:

```bash
systemctl list-unit-files | grep -E '^(ssh|sshd)\.service'
```

Then verify the actual service:

```bash
systemctl status <actual-service>
```

Common examples:

```bash
systemctl status sshd
```

or:

```bash
systemctl status ssh
```

The same principle applies to configuration paths and package-management commands.

---

# 23. Safe SSH Change Procedure

SSH changes are high-risk because an incorrect configuration can lock out remote administrators.

Use the following procedure.

## Step 1 — Confirm current access

Maintain an existing working SSH session.

Do not close the only known-good session.

---

## Step 2 — Open a second session

Before applying restrictive changes, open another terminal and verify:

```bash
ssh <user>@<server>
```

The second session is the recovery safety net.

---

## Step 3 — Back up configuration

Create a controlled backup before modifying configuration.

Example:

```bash
sudo cp -a /etc/ssh/sshd_config \
    /etc/ssh/sshd_config.backup.$(date +%Y%m%d-%H%M%S)
```

If using drop-in files, back up the specific files being modified as well.

Do not commit private keys or sensitive credentials into the repository.

---

## Step 4 — Make one logical change

Avoid changing many unrelated SSH settings simultaneously.

For example:

```text
Change root-login policy
        |
        v
Validate
        |
        v
Reload
        |
        v
Test
```

Then make the next change.

This makes troubleshooting much easier.

---

## Step 5 — Validate syntax

Before reloading SSH:

```bash
sudo sshd -t
```

No output normally indicates that syntax validation succeeded.

If an error appears, do not reload the service.

Fix the configuration first.

---

## Step 6 — Inspect effective configuration

Use:

```bash
sudo sshd -T
```

Verify that the intended policy is actually active.

For example:

```bash
sudo sshd -T | grep -Ei \
'permitrootlogin|passwordauthentication|pubkeyauthentication|allowusers|allowgroups'
```

---

## Step 7 — Reload SSH

Prefer a reload when appropriate because existing sessions can normally remain established.

Use the actual service name:

```bash
sudo systemctl reload <actual-service>
```

Examples:

```bash
sudo systemctl reload sshd
```

or:

```bash
sudo systemctl reload ssh
```

Do not guess the service name.

---

## Step 8 — Test a new connection

From a separate terminal:

```bash
ssh <user>@<server>
```

Verify the intended authentication method and access restrictions.

---

## Step 9 — Verify automation

From Ansible01:

```bash
ansible all -m ping
```

If the inventory contains multiple host groups, verify the relevant group or host explicitly.

Do not consider SSH hardening complete until required automation connectivity has been checked.

---

# 24. Configuration Validation Commands

Useful commands include:

### Syntax

```bash
sudo sshd -t
```

### Effective configuration

```bash
sudo sshd -T
```

### Listening sockets

```bash
sudo ss -lntp | grep ssh
```

### Service status

```bash
systemctl status <actual-service>
```

### Recent SSH service logs

```bash
sudo journalctl -u <actual-service> --since "30 minutes ago"
```

### Recent authentication messages

RHEL-family systems commonly use:

```bash
sudo tail -f /var/log/secure
```

Debian/Ubuntu systems commonly use:

```bash
sudo tail -f /var/log/auth.log
```

The actual logging configuration must be verified rather than assumed.

---

# 25. SSH Troubleshooting Model

When SSH fails, separate the problem into layers.

```text
1. DNS
   |
2. Routing
   |
3. Firewall
   |
4. TCP listener
   |
5. SSH protocol
   |
6. Authentication
   |
7. Authorization
   |
8. sudo / privilege
```

This prevents administrators from changing SSH configuration when the real problem is networking.

---

# 26. Troubleshooting: Connection Refused

Possible causes:

* sshd is stopped
* no SSH listener
* firewall rejects connection
* incorrect destination address
* SSH is listening on another port

Check:

```bash
ss -lntp | grep ssh
```

Then:

```bash
systemctl status <actual-service>
```

Then verify firewall rules.

---

# 27. Troubleshooting: Connection Timeout

A timeout often indicates a network-path or filtering problem.

Investigate:

```text
Client
  |
  v
Routing
  |
  v
Firewall
  |
  v
Target
```

Check:

```bash
ip route
```

and the relevant firewall configuration.

Do not immediately modify `sshd_config` when TCP connectivity has not been established.

---

# 28. Troubleshooting: Permission Denied

If TCP connection succeeds but authentication fails, investigate:

* username
* authentication method
* public key
* file permissions
* authorized keys
* `AllowUsers`
* `AllowGroups`
* `PasswordAuthentication`
* `PubkeyAuthentication`
* PAM
* SELinux/AppArmor
* account status

Client-side verbose output:

```bash
ssh -vvv user@server
```

Server-side logs should be checked at the same time.

---

# 29. Troubleshooting: Public Key Rejected

Check:

```text
1. Correct username
2. Correct private key
3. Correct public key
4. authorized_keys
5. File ownership
6. File permissions
7. SELinux/AppArmor
8. sshd effective configuration
```

Useful local checks:

```bash
ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
```

The account must own its SSH files appropriately.

---

# 30. Troubleshooting: AllowGroups Lockout

If:

```text
AllowGroups sshadmins
```

is configured but the user is not a member of `sshadmins`, SSH access can fail even though:

* the password is correct
* the key is correct
* sshd is running
* the network works

Verify:

```bash
id <username>
```

and:

```bash
getent group sshadmins
```

Always test group-based access before closing the original administrative session.

---

# 31. Troubleshooting: SSH Works but Ansible Fails

SSH hardening can break Ansible if any of the following changes:

* username
* SSH port
* authentication method
* private key
* allowed users/groups
* host firewall
* privilege escalation requirements

Verify the Ansible inventory and variables.

Typical concepts include:

```text
ansible_host
ansible_user
ansible_port
ansible_ssh_private_key_file
become
```

The exact inventory syntax must match the repository's current design.

---

# 32. Ansible SSH Security Model

Ansible normally uses SSH to reach managed Linux systems.

The security model should therefore be:

```text
Ansible01
   |
   | SSH public-key authentication
   v
Managed Linux host
   |
   | sudo / become
   v
Privileged operation
```

The Ansible controller should not require unnecessary direct root SSH access.

---

## 32.1 Automation account

The automation account should have only the privileges required to perform its intended tasks.

Where appropriate:

```text
SSH
 |
 v
automation account
 |
 v
sudo/become
 |
 v
required administrative task
```

Do not grant unrestricted privileges merely because Ansible is being used.

---

## 32.2 Before SSH hardening

Before changing authentication policy, verify:

```bash
ansible all -m ping
```

Record the successful baseline.

After the change:

```bash
ansible all -m ping
```

must be tested again.

If privileged automation is used, also test an appropriate harmless privileged task.

---

# 33. SSH Hardening and Secrets

SSH security depends heavily on secret handling.

Never place these into Git:

```text
private SSH keys
passwords
API tokens
cloud credentials
Ansible vault passwords
host private keys
```

Public SSH keys may normally be documented when required, but private keys must remain protected.

Use an appropriate secrets-management mechanism for sensitive automation credentials.

---

# 34. SSH Configuration and Git

Configuration files can be version-controlled when they contain no secrets.

A safe repository structure could contain:

```text
docs/
configs/
runbooks/
```

while excluding:

```text
private keys
password files
machine-specific secrets
temporary credentials
```

Before committing:

```bash
git status
```

and inspect the files being committed.

Use:

```bash
git diff --cached
```

before committing sensitive configuration changes.

---

# 35. Recovery Procedure

If an SSH configuration change prevents new connections:

## Preferred recovery paths

Use an available:

* existing SSH session
* VMware console
* hypervisor console
* physical console
* approved management path

Then restore the last known-good configuration.

Example:

```bash
sudo cp -a /etc/ssh/sshd_config.backup.<timestamp> \
    /etc/ssh/sshd_config
```

Validate:

```bash
sudo sshd -t
```

Then reload:

```bash
sudo systemctl reload <actual-service>
```

Do not reboot merely to recover from an SSH configuration error if a configuration rollback and service reload are sufficient.

---

# 36. SSH Recovery Principle

The administrator should always maintain at least one verified recovery path before making high-risk SSH changes.

The recovery hierarchy is:

```text
Existing SSH session
        |
        v
Second SSH session
        |
        v
Out-of-band / console access
        |
        v
Configuration rollback
```

A reboot should be the last resort when a configuration reload can solve the problem.

---

# 37. SSH Logging

SSH events should be correlated with:

* successful authentication
* failed authentication
* invalid users
* authorization failures
* configuration errors
* connection termination
* privilege escalation

Use the system's normal logging framework.

Systemd-based systems commonly support:

```bash
journalctl
```

Example:

```bash
sudo journalctl -u <actual-service> --since today
```

Authentication logs may additionally exist in:

```text
RHEL family:
    /var/log/secure

Debian/Ubuntu:
    /var/log/auth.log
```

The exact logging location must be verified on the target host.

---

# 38. SSH Monitoring

For a production-style environment, administrators should monitor:

* repeated authentication failures
* unexpected successful logins
* root login attempts
* new administrative accounts
* SSH configuration changes
* unusual source addresses
* unexpected SSH listeners
* changes to authorized keys

Monitoring should complement, not replace, correct SSH configuration and network controls.

---

# 39. SSH Hardening Verification Checklist

Before considering a host hardened, verify:

### Authentication

* [ ] Public-key authentication works.
* [ ] Intended administrative account works.
* [ ] Sudo works where required.
* [ ] Password authentication is not disabled until key access is verified.
* [ ] Root SSH policy is explicitly defined.
* [ ] Unauthorized accounts cannot authenticate.

### Authorization

* [ ] `AllowUsers`/`AllowGroups` requirements are documented if used.
* [ ] Automation accounts are included where required.
* [ ] Administrative groups are correct.
* [ ] No unnecessary SSH accounts are enabled.

### Network

* [ ] SSH is listening on the intended address/port.
* [ ] Host firewall restricts SSH appropriately.
* [ ] Network firewall exposure is understood.
* [ ] Management paths remain reachable.

### Configuration

* [ ] `sshd -t` succeeds.
* [ ] `sshd -T` shows the intended policy.
* [ ] Configuration fragments are understood.
* [ ] No weak legacy algorithms are unnecessarily enabled.

### Operations

* [ ] Existing SSH session remains available.
* [ ] New SSH session succeeds.
* [ ] Ansible connectivity succeeds.
* [ ] Logs show expected authentication behavior.
* [ ] Recovery procedure is documented.

---

# 40. Platform Verification Matrix

| Area                     | RHEL Family                | Debian Family                |
| ------------------------ | -------------------------- | ---------------------------- |
| Package manager          | `dnf`                      | `apt`                        |
| Common SSH service       | `sshd`                     | `ssh`                        |
| SSH configuration        | `/etc/ssh/`                | `/etc/ssh/`                  |
| Drop-ins                 | Common on modern systems   | Common on modern systems     |
| Mandatory access control | SELinux commonly           | AppArmor commonly            |
| Authentication log       | `/var/log/secure` commonly | `/var/log/auth.log` commonly |
| Service verification     | `systemctl status sshd`    | `systemctl status ssh`       |
| Config validation        | `sshd -t`                  | `sshd -t`                    |
| Effective config         | `sshd -T`                  | `sshd -T`                    |

These are common defaults, not assumptions about every installation.

Always verify the actual host.

---

# 41. Production-Safe SSH Change Checklist

Before changing SSH:

```text
[ ] Current SSH access confirmed
[ ] Second session opened
[ ] Console/recovery path known
[ ] Current configuration backed up
[ ] Required admin account verified
[ ] Public-key authentication verified
[ ] Sudo verified
[ ] Ansible connectivity verified
[ ] Change documented
```

During the change:

```text
[ ] One logical change at a time
[ ] sshd -t executed
[ ] sshd -T reviewed
[ ] Service reloaded safely
```

After the change:

```text
[ ] New SSH connection tested
[ ] Authentication method verified
[ ] Existing session retained
[ ] Ansible tested
[ ] Logs reviewed
[ ] Configuration documented
```

---

# 42. What Not to Do

Avoid these practices:

### Do not disable password authentication first

If public-key authentication has not been verified, this can cause lockout.

### Do not close the only SSH session

Keep an existing session open until the new configuration is verified.

### Do not restart blindly

Validate first:

```bash
sshd -t
```

### Do not disable SELinux/AppArmor to solve an SSH problem

Investigate the actual denial.

### Do not copy random hardening configurations from the Internet

Different OpenSSH versions and environments have different requirements.

### Do not enable every security option

Every setting must have an operational reason.

### Do not commit private keys

Git is not a secrets store.

### Do not change the SSH port without updating dependencies

Changing only `sshd_config` can break Ansible, monitoring, firewall rules, and documentation.

---

# 43. Documentation vs Practical Implementation

This document defines the SSH hardening baseline.

It does not mean that every control has already been applied to:

* DNS01
* DNS02
* Ansible01

The practical implementation phase should be performed separately.

For each host:

```text
Document
   |
   v
Inspect current state
   |
   v
Identify gap
   |
   v
Change one control
   |
   v
Validate
   |
   v
Verify automation
   |
   v
Document result
```

This distinction prevents the portfolio from claiming that a security control is operational when it has only been documented.

---

# 44. Senior Linux System Administrator Interview Knowledge

## Scenario 1 — You disabled password authentication and lost SSH access. What do you do?

A strong answer:

> I would not close the existing administrative session before making that change. If access is already lost, I would use an existing session or console/out-of-band access, restore the last known-good configuration, validate it with `sshd -t`, reload the SSH service, and then verify public-key authentication before attempting the hardening change again.

---

## Scenario 2 — SSH connection times out. Do you immediately inspect `sshd_config`?

A strong answer:

> No. A timeout usually requires checking the network path first. I would verify DNS if a hostname is involved, routing, firewall policy, the destination address, and whether the SSH service is listening. I would separate network connectivity problems from SSH authentication problems.

---

## Scenario 3 — SSH says "Permission denied" but the server is reachable.

A strong answer:

> I would treat that as an authentication or authorization problem. I would verify the username, authentication method, public key, authorized_keys permissions, effective sshd configuration, AllowUsers or AllowGroups restrictions, PAM, and SELinux or AppArmor where applicable. I would correlate client `ssh -vvv` output with server authentication logs.

---

## Scenario 4 — Ansible worked before SSH hardening but fails afterward.

A strong answer:

> I would compare the SSH policy before and after the change. I would verify the Ansible user, key, port, allowed users or groups, firewall rules, and privilege escalation requirements. I would test basic connectivity with `ansible all -m ping` before troubleshooting higher-level Ansible tasks.

---

## Scenario 5 — Why avoid direct root SSH?

A strong answer:

> Direct root SSH reduces accountability because multiple administrators can potentially share the same privileged identity. I prefer named administrative accounts with public-key authentication and controlled sudo access. This gives better attribution and allows individual access to be revoked.

---

## Scenario 6 — Why use `sshd -T`?

A strong answer:

> The configuration file is not always enough to understand the active policy because OpenSSH can use included files and conditional configuration. `sshd -T` shows the effective configuration, so I can verify what the daemon will actually use.

---

## Scenario 7 — Why validate before reloading SSH?

A strong answer:

> SSH is a remote management service, so a syntax or configuration error can remove administrative access. `sshd -t` allows me to validate the configuration before applying it.

---

## Scenario 8 — Is changing SSH from port 22 to another port a security control?

A strong answer:

> It can reduce automated scanning noise, but it does not replace authentication, authorization, firewall restrictions, patching, or logging. I would not treat a non-standard port as the primary SSH security control.

---

# 45. Phase 08.3 Outcome

After completing this document, the lab has a defined SSH security baseline covering:

* public-key authentication
* named administrative access
* root-login policy
* password-authentication migration
* user/group restrictions
* network exposure
* firewall relationship
* configuration validation
* safe reload procedures
* recovery
* logging
* Ansible compatibility
* RHEL-family differences
* Debian-family differences
* verification
* troubleshooting
* interview scenarios

The next practical implementation must be performed only after inspecting the current SSH state of the relevant lab hosts.

---

# 46. Final Principle

SSH hardening is not about applying the largest possible number of settings.

The Senior Linux System Administrator approach is:

```text
Understand access
      |
      v
Identify risk
      |
      v
Apply minimum required control
      |
      v
Validate configuration
      |
      v
Preserve recovery access
      |
      v
Verify authentication
      |
      v
Verify automation
      |
      v
Monitor and document


The objective is **secure remote administration without losing operational control**.
