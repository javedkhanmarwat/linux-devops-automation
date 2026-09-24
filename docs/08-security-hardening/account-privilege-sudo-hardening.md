# 08.5 — Account, Privilege & Sudo Hardening

## Purpose

This document defines the account, privilege, and sudo security baseline for the Linux-AIOps lab.

The objective is to reduce the risk of unauthorized administrative access while preserving required operational access for:

* Linux system administration
* DNS/BIND administration
* Kea DHCP administration
* Ansible automation
* SSH-based management
* Backup and recovery
* Troubleshooting

The baseline follows common Linux security principles:

* Least privilege
* Named user accounts
* Controlled administrative access
* Separation of human and service identities
* Auditable privilege escalation
* Minimal sudo permissions
* Safe configuration changes
* Controlled emergency recovery

This document describes the **target security baseline and implementation approach**. It does not claim that every control described here has already been implemented on the lab systems.

---

# 1. Security Objectives

The account and privilege model should provide the following protections:

1. Every administrator uses an identifiable personal account.
2. Shared administrative accounts are avoided.
3. Privilege escalation is controlled through `sudo`.
4. Direct root SSH access is not required for normal administration.
5. Administrative groups are explicitly controlled.
6. Service accounts are separated from human accounts.
7. Disabled or obsolete accounts are removed or locked.
8. Sudo permissions are limited to operational requirements.
9. Privileged configuration files are protected from unauthorized modification.
10. Administrative activity remains auditable.
11. Ansible automation retains only the privileges required for its tasks.
12. Recovery procedures exist for accidental privilege misconfiguration.

---

# 2. Current Lab Management Context

The current lab contains the following important management paths:

| System    |       Address | Role                                |
| --------- | ------------: | ----------------------------------- |
| DNS01     | `10.20.20.10` | Primary DNS/BIND and Kea services   |
| DNS02     | `10.20.20.11` | Secondary DNS/BIND and Kea services |
| Ansible01 | `10.20.50.10` | Ansible automation controller       |
| Jumpbox01 | `10.20.10.10` | Management/jump host                |

The infrastructure firewall and routing architecture is provided by OPNsense.

The OPNsense WireGuard management path is operational.

Kea remains the authoritative DHCP platform for the lab.

This document concerns Linux host identities and privileges. It does not replace network-level access controls implemented by OPNsense.

---

# 3. Core Principle — Least Privilege

Least privilege means a user, service, or automation process receives only the permissions required to perform its assigned task.

For example:

A DNS administrator may require permission to:

* inspect BIND status
* inspect DNS logs
* validate configuration
* restart BIND
* modify controlled DNS configuration files

That does not automatically mean the account should receive unrestricted permissions to modify every file on the server.

Similarly, an Ansible automation account may require administrative privilege for configuration management, but its access should still be:

* authenticated
* authorized
* auditable
* protected
* documented

Least privilege should be applied to:

* users
* groups
* sudo rules
* service accounts
* SSH access
* automation accounts
* file ownership
* scheduled jobs

---

# 4. Named User Accounts

## 4.1 Use individual accounts

Administrative access should use named accounts.

Example:

```text
javed
admin01
sysadmin01
```

rather than:

```text
admin
administrator
sharedadmin
linuxadmin
```

A named account provides better accountability.

Administrative logs can then associate an action with a specific user.

---

## 4.2 Avoid shared administrative accounts

Shared accounts create several problems:

* unclear accountability
* difficult auditing
* password-sharing risk
* difficult offboarding
* difficult access review
* inability to distinguish administrators

If multiple administrators need the same privilege level, each administrator should normally have an individual account and receive access through an appropriate group or sudo policy.

---

# 5. Account Inventory

Before changing accounts, establish the current state.

Useful commands include:

```bash
getent passwd
```

and:

```bash
getent group
```

For a specific account:

```bash
id <username>
```

Example:

```bash
id javed
```

Check the account database directly when required:

```bash
getent passwd javed
```

This is preferable to assuming that every system stores all accounts only in `/etc/passwd`.

Enterprise Linux systems may obtain identities through additional mechanisms such as LDAP, SSSD, or other identity providers.

---

# 6. Identify Human and Service Accounts

Linux systems normally contain several different account categories.

## 6.1 Human accounts

Used by people for:

* SSH access
* administration
* troubleshooting
* configuration work

Example:

```text
javed
```

---

## 6.2 Service accounts

Used by applications and daemons.

Examples may include:

```text
bind
kea
www-data
named
```

The exact account name depends on the distribution and package implementation.

Service accounts should not automatically receive interactive administrative privileges.

---

## 6.3 System accounts

Linux distributions create system identities for operating system components and services.

These accounts should not be modified casually.

Before changing a system account, verify:

* which package created it
* which service uses it
* its UID/GID
* its shell
* its home directory
* its file ownership
* whether it is required at boot

---

# 7. UID 0 Review

UID `0` represents root-level privilege.

Check for accounts with UID 0:

```bash
awk -F: '$3 == 0 {print $1 ":" $3 ":" $7}' /etc/passwd
```

Expected normal result:

```text
root:0:/bin/bash
```

The exact root shell may differ by distribution.

Any additional UID 0 account requires deliberate investigation.

A second UID 0 account effectively has root-level privileges and should not exist without a documented operational reason.

---

# 8. Duplicate UID Review

Duplicate UIDs can create confusing ownership and authorization behavior.

Check for duplicate UIDs:

```bash
awk -F: '{print $3}' /etc/passwd | sort | uniq -d
```

If output exists, investigate before changing anything.

Do not automatically modify duplicate UIDs on a production system.

First determine:

* which accounts use the UID
* whether the identity is local or centrally managed
* which files are owned by the UID
* whether services depend on it

---

# 9. Administrative Groups

Linux distributions commonly use groups to control administrative access.

Examples include:

```text
wheel
sudo
```

The exact group depends on the distribution.

RHEL-family systems commonly use `wheel`.

Debian-family systems commonly use `sudo`.

Do not assume the group name without verification.

Check groups:

```bash
getent group
```

Check a user's groups:

```bash
id <username>
```

Example:

```bash
id javed
```

---

# 10. RHEL-Family Administrative Access

On many RHEL-family installations, administrative sudo access is commonly associated with:

```text
wheel
```

Example:

```bash
getent group wheel
```

Adding a user to the group may be performed with:

```bash
sudo usermod -aG wheel <username>
```

Verify:

```bash
id <username>
```

However, group membership alone does not prove that sudo access is working.

Verify actual sudo authorization with:

```bash
sudo -l -U <username>
```

The exact authorization may also depend on sudoers configuration and system policy.

---

# 11. Debian-Family Administrative Access

On many Debian-family installations, administrative access is commonly associated with:

```text
sudo
```

Check:

```bash
getent group sudo
```

A user may be added with:

```bash
sudo usermod -aG sudo <username>
```

Verify:

```bash
id <username>
```

Then verify effective sudo authorization:

```bash
sudo -l -U <username>
```

Again, group membership should not be treated as proof of effective privilege.

---

# 12. Group Membership Changes

Use append mode when adding a secondary group:

```bash
sudo usermod -aG <group> <username>
```

The `-a` option is important.

Without `-a`, a command such as:

```bash
usermod -G <group> <username>
```

can replace the user's existing supplementary group list.

That can unintentionally remove required group memberships.

Verify after modification:

```bash
id <username>
```

A new login session may be required before the user's current shell sees the new group membership.

---

# 13. Root Account Model

Root is the built-in UID 0 administrative identity.

The security objective is not necessarily to delete or disable the root account.

Instead, normal administration should use:

```text
named user
    |
    +-- SSH authentication
    |
    +-- sudo
          |
          +-- privileged command
```

This improves accountability.

---

# 14. Direct Root SSH Access

Normal administrative SSH access should not depend on direct root login.

The SSH policy should therefore normally prevent direct root SSH access.

This is controlled separately in SSH configuration and documented in:

`ssh-hardening.md`

The important distinction is:

> Disabling direct root SSH access is not the same as disabling the root account.

The root account may still be required locally for:

* system recovery
* emergency console access
* boot recovery
* maintenance operations

The exact recovery design depends on the environment.

---

# 15. Sudo as the Privilege Boundary

`sudo` provides controlled privilege escalation.

Typical workflow:

```text
Normal user
    |
    | sudo
    v
Privileged command
```

Example:

```bash
sudo systemctl status named
```

or:

```bash
sudo systemctl restart named
```

The user remains logged in as the named account.

The privileged command is executed with elevated permissions.

---

# 16. Inspect Effective Sudo Access

For the current user:

```bash
sudo -l
```

For another user:

```bash
sudo -l -U <username>
```

Example:

```bash
sudo -l -U javed
```

This is an important security verification command.

It shows what sudo permissions are actually available rather than only showing group membership.

---

# 17. Sudo Authentication Validation

The following can validate the current user's sudo credentials:

```bash
sudo -v
```

This does not execute an administrative command.

It refreshes or validates the sudo authentication timestamp.

This is useful during controlled testing.

---

# 18. Sudoers Configuration

The primary sudo policy is commonly:

```text
/etc/sudoers
```

Additional policy files are commonly stored under:

```text
/etc/sudoers.d/
```

The exact include behavior should be verified on the target system.

Never assume that manually editing sudoers is safe.

---

# 19. Always Validate Sudoers

Use:

```bash
sudo visudo -c
```

Expected output should indicate that the sudoers configuration parses successfully.

For a specific drop-in:

```bash
sudo visudo -cf /etc/sudoers.d/<file>
```

Example:

```bash
sudo visudo -cf /etc/sudoers.d/ansible
```

Configuration validation must happen before closing the last known-good administrative session.

---

# 20. Why `visudo` Matters

A syntax error in sudoers can prevent normal users from obtaining administrative privileges.

Therefore:

```text
Edit
  |
Validate
  |
Test
  |
Keep recovery session available
```

is safer than:

```text
Edit
  |
Hope
```

`visudo` is designed to provide syntax validation and safer sudoers editing.

---

# 21. Avoid Direct Blind Editing

Avoid making uncontrolled edits such as:

```bash
sudo nano /etc/sudoers
```

when `visudo` can be used instead.

Use:

```bash
sudo visudo
```

For a drop-in:

```bash
sudo visudo -f /etc/sudoers.d/<file>
```

This makes validation part of the configuration workflow.

---

# 22. Sudoers Drop-In Design

For maintainability, organization-specific or role-specific rules can be separated into files under:

```text
/etc/sudoers.d/
```

Example conceptual structure:

```text
/etc/sudoers.d/
├── linux-admins
├── automation
└── monitoring
```

The actual naming convention should be consistent across managed systems.

Avoid creating many fragmented files without documentation.

---

# 23. Least-Privilege Sudo Rules

Avoid unnecessarily broad rules such as:

```text
user ALL=(ALL) ALL
```

unless unrestricted administrative access is genuinely required.

A more controlled rule may limit access to specific commands.

Conceptual example:

```text
user ALL=(root) /usr/bin/systemctl restart named
```

The exact command path must be verified on the target operating system.

Do not copy command paths from another distribution without verification.

---

# 24. Command Path Verification

Before creating a restricted sudo rule, determine the actual executable path:

```bash
command -v systemctl
```

Example:

```text
/usr/bin/systemctl
```

Verify the command:

```bash
command -v named-checkconf
```

and:

```bash
command -v named-checkzone
```

The purpose is to prevent a sudo rule from referencing the wrong binary path.

---

# 25. Avoid Shell-Based Privilege Escalation

A restricted sudo policy can become unrestricted if it grants access to commands that can launch another shell.

Examples include programs with:

* shell escape functionality
* arbitrary command execution
* scripting interpreters
* editors capable of launching shells

Therefore, least privilege must consider what the allowed program can actually do.

Granting:

```text
sudo vi ...
```

for example, may effectively provide broader privilege than intended because editors can have shell escape capabilities.

The same principle applies to interpreters such as:

```text
python
perl
ruby
bash
sh
```

---

# 26. Avoid Blanket NOPASSWD Rules

Avoid broad policies such as:

```text
user ALL=(ALL) NOPASSWD: ALL
```

This removes an important authentication checkpoint for unrestricted privilege escalation.

For automation, passwordless sudo can sometimes be operationally required.

If it is used, it should be:

* deliberate
* documented
* restricted
* limited to the required account
* limited to the required hosts
* limited to required commands where practical
* protected by SSH controls

---

# 27. Ansible and Sudo

Ansible01 is the automation controller:

```text
ansible01.linux-aiops.online
10.20.50.10
```

Ansible commonly connects to managed systems through SSH and uses privilege escalation with:

```text
become
```

Conceptually:

```text
Ansible01
   |
   | SSH
   v
Managed Linux host
   |
   | become
   v
root privileges
```

The automation account therefore requires carefully designed privilege access.

---

# 28. Ansible Privilege Model

A typical Ansible task may use:

```yaml
become: true
```

The exact authentication mechanism depends on the Ansible configuration.

The important security principle is:

> Ansible should receive the privileges required to perform its documented automation responsibilities, not unnecessary privileges unrelated to automation.

---

# 29. Do Not Break Automation During Hardening

Account hardening can accidentally break Ansible.

Before changing administrative groups, sudo policy, SSH authentication, or account shells, verify:

* Ansible SSH user
* SSH key
* target username
* sudo/become requirements
* privilege escalation method
* required group membership
* required service permissions

Test from Ansible01 after changes.

For example:

```bash
ansible all -m ping
```

Then test a controlled privileged operation where appropriate.

---

# 30. Automation Account Design

An automation identity should be distinguishable from human accounts.

Conceptually:

```text
Human administrator
    -> personal account

Automation
    -> automation account
```

Do not use a personal administrator account as a permanent automation identity unless there is a documented reason.

This improves:

* auditability
* lifecycle management
* credential rotation
* access reviews
* troubleshooting

---

# 31. Service Accounts

Service accounts should normally be non-interactive unless interactive access is explicitly required.

Check an account's shell:

```bash
getent passwd <service-account>
```

A common non-interactive shell is:

```text
/usr/sbin/nologin
```

or:

```text
/bin/false
```

However, do not change a service account's shell without verifying application requirements.

Some software requires a functional shell for:

* service startup
* maintenance scripts
* package operations
* application-specific workflows

---

# 32. Service Account SSH Access

Service accounts should generally not be permitted to log in through SSH.

Review:

* shell
* SSH `AllowUsers`
* SSH `AllowGroups`
* authorized keys
* account state
* sudo permissions

A service account with an SSH key and unrestricted sudo represents a high-risk privilege path.

---

# 33. Authorized SSH Keys

Review authorized keys for privileged users.

Common location:

```text
~/.ssh/authorized_keys
```

For a user:

```bash
ls -la ~/.ssh/
```

Check:

```bash
cat ~/.ssh/authorized_keys
```

Do not expose private keys during auditing.

Only public keys should appear in `authorized_keys`.

---

# 34. Ownership of SSH Files

Typical ownership expectations are:

```text
~/.ssh
~/.ssh/authorized_keys
```

owned by the appropriate user.

Example checks:

```bash
ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
```

Incorrect ownership or permissions can cause SSH failures or create security risks.

The exact acceptable permissions should be verified against the SSH implementation and security baseline.

---

# 35. Locking an Account

An account can be locked when it should no longer authenticate using its password.

A commonly used command is:

```bash
sudo usermod -L <username>
```

Verify account state with:

```bash
sudo passwd -S <username>
```

However, account locking behavior can vary depending on authentication method.

If the account uses:

* SSH keys
* LDAP
* SSSD
* Kerberos
* another identity provider

then password locking alone may not disable all authentication paths.

Always verify the actual authentication mechanism.

---

# 36. Disabling an Interactive Shell

For a service account that should not have an interactive shell:

```bash
sudo usermod -s /usr/sbin/nologin <username>
```

Verify:

```bash
getent passwd <username>
```

Do this only after confirming that the service does not require the existing shell.

---

# 37. Removing an Obsolete Account

Before deleting an account, investigate:

* ownership of files
* running processes
* scheduled jobs
* SSH keys
* sudo rules
* service configuration
* automation references
* backups
* application dependencies

Useful checks include:

```bash
id <username>
```

and:

```bash
ps -u <username>
```

and:

```bash
sudo find / -xdev -user <username> -ls
```

The last command can be expensive on large systems and should be used carefully.

Do not delete an account merely because it appears unused.

---

# 38. Account Expiration

Account lifecycle controls may include:

* creation date
* review date
* expiration date
* lock state
* removal date

Inspect account aging:

```bash
sudo chage -l <username>
```

`chage` availability and exact behavior should be verified on the target distribution.

---

# 39. Password Aging

Password aging can be configured using mechanisms such as:

```bash
chage
```

and PAM-related configuration.

However, password policy is distribution- and version-dependent.

RHEL-family systems may use:

* PAM
* `authselect`
* system authentication profiles
* `login.defs`
* `pwquality`
* related controls

Debian-family systems may use:

* PAM
* `pam-auth-update`
* `login.defs`
* `pwquality`
* distribution-specific authentication configuration

Do not copy a PAM configuration from one distribution into another without understanding the target authentication stack.

---

# 40. Password Policy Baseline

A security baseline should define requirements for:

* minimum password quality
* failed authentication handling
* account lockout behavior
* password reuse
* password aging where required
* privileged account protection

Exact values should be selected according to:

* organizational policy
* regulatory requirements
* system role
* authentication architecture
* operational requirements

Do not blindly apply a single password-aging value to every Linux system.

---

# 41. PAM Change Safety

PAM controls authentication.

A syntax or logic mistake in PAM configuration can prevent users from logging in.

Therefore PAM changes require the same discipline as sudoers changes:

1. Keep an existing administrative session open.
2. Make one controlled change.
3. Validate configuration.
4. Test a new login.
5. Confirm recovery access.
6. Only then close the original session.

Never test a major PAM change by disconnecting the only working administrative session first.

---

# 42. Account Lockout and `faillock`

Some Linux distributions use `faillock` or equivalent PAM mechanisms.

Check whether it exists:

```bash
command -v faillock
```

If available, review its configuration and behavior before modifying it.

Do not assume `faillock` exists or is configured identically across:

* RHEL
* Rocky Linux
* AlmaLinux
* CentOS Stream
* Debian
* Ubuntu

Authentication controls must be verified on the target distribution.

---

# 43. Login History

Useful account review commands may include:

```bash
last
```

and:

```bash
lastlog
```

Availability and output differ between distributions.

These commands can help identify:

* recent logins
* unused accounts
* unexpected access
* administrative activity

They should be considered supporting evidence, not a complete security audit.

---

# 44. Sudo Auditability

Sudo activity should be logged according to the operating system's logging configuration.

Possible locations include:

```text
/var/log/auth.log
```

or:

```text
/var/log/secure
```

depending on distribution and configuration.

Systemd-based systems may also expose relevant events through:

```bash
journalctl
```

For example:

```bash
sudo journalctl _COMM=sudo
```

If `_COMM` filtering does not return useful results, inspect the broader authentication log:

```bash
sudo journalctl | grep sudo
```

Use the logging mechanism actually configured on the target system.

---

# 45. Privilege Review

Regularly review:

* users
* groups
* UID 0 accounts
* sudo rules
* SSH keys
* service accounts
* expired accounts
* locked accounts
* automation identities

Useful checks include:

```bash
getent passwd
```

```bash
getent group
```

```bash
sudo -l -U <username>
```

```bash
awk -F: '$3 == 0 {print}' /etc/passwd
```

---

# 46. Orphaned Privilege

An account should not retain administrative privilege after its administrative requirement ends.

Review:

```bash
getent group wheel
```

or:

```bash
getent group sudo
```

depending on distribution.

Also review:

```text
/etc/sudoers
/etc/sudoers.d/
```

An administrator can lose operational responsibility while their account continues to retain privileged access.

Access review must therefore be lifecycle-based.

---

# 47. File Ownership and Privileged Configuration

Privileged configuration files should have controlled:

* owner
* group
* permissions

Examples include:

```text
/etc/sudoers
/etc/ssh/sshd_config
/etc/bind/
/etc/kea/
```

Exact paths vary by distribution and package.

Review ownership with:

```bash
ls -l <file>
```

and:

```bash
namei -l <path>
```

`namei` is useful for inspecting permissions across every directory component in a path.

---

# 48. Protect Sudoers Files

Check:

```bash
sudo ls -l /etc/sudoers
```

and:

```bash
sudo ls -ld /etc/sudoers.d
```

The sudo configuration should not be writable by ordinary users.

Do not change permissions to arbitrary values without understanding the sudo implementation and distribution defaults.

---

# 49. Umask

`umask` controls default permissions for newly created files and directories.

Check the current setting:

```bash
umask
```

A security baseline may define a restrictive default appropriate to the environment.

However, the correct value depends on:

* user role
* collaboration requirements
* service behavior
* distribution defaults
* organizational policy

Do not assume that one `umask` value is universally correct for every account.

---

# 50. Root-Owned Configuration

Privileged configuration should normally be writable only by appropriately authorized administrators.

For example:

```text
/etc/ssh/sshd_config
/etc/sudoers
/etc/sudoers.d/*
```

should not be writable by ordinary users.

Verify:

```bash
ls -l /etc/ssh/sshd_config
ls -l /etc/sudoers
ls -la /etc/sudoers.d/
```

---

# 51. Sudo Environment Security

Sudo may restrict environment variables because environment manipulation can become a privilege-escalation path.

Avoid disabling normal sudo environment protections without a documented reason.

Be particularly careful with:

* `PATH`
* dynamic library variables
* interpreter variables
* application-specific environment variables

If an application requires a specific environment, document the requirement and constrain it.

---

# 52. Secure PATH

Privileged execution should not depend on writable directories appearing before system directories in `PATH`.

Review:

```bash
echo "$PATH"
```

For a privileged context:

```bash
sudo env | grep '^PATH='
```

Do not automatically modify the environment without understanding how the distribution configures sudo.

---

# 53. Administrative Command Wrappers

When limited administrative access is required, a controlled wrapper can sometimes provide a safer boundary than allowing a powerful command directly.

For example:

```text
administrator
    |
    sudo
    |
    +-- controlled script
           |
           +-- performs one approved operation
```

The wrapper itself must be:

* root-owned
* not writable by the user
* reviewed
* tested
* protected against argument injection
* documented

A poorly designed wrapper can create unrestricted privilege escalation.

---

# 54. Avoid Writable Privileged Scripts

Never grant sudo access to a script that the same user can modify.

Bad design:

```text
sudo /usr/local/bin/admin-script
```

while:

```text
/usr/local/bin/admin-script
```

is writable by that user.

The user could modify the script to execute arbitrary commands as root.

Review:

```bash
ls -l /usr/local/bin/admin-script
```

and its parent directories.

---

# 55. Sudo and Environment-Based Scripts

A script executed through sudo should not trust unvalidated:

* environment variables
* user-controlled paths
* temporary files
* relative paths
* writable configuration files
* user-supplied command arguments

Privileged automation must assume that the calling user may be untrusted.

---

# 56. Administrative Group Design

Avoid putting every account into a single unrestricted administrator group.

Instead, consider role-based groups such as:

```text
linux-admins
dns-admins
automation-admins
monitoring
```

The exact groups should reflect real operational roles.

Each role should receive only the privileges it requires.

---

# 57. DNS Administrator Example

A DNS-focused role may need controlled access to:

```text
named-checkconf
named-checkzone
systemctl status named
systemctl restart named
DNS configuration files
DNS logs
```

The actual commands and file paths must be verified on the specific distribution.

Do not grant full root access simply because one DNS operation requires privilege.

---

# 58. Kea Administrator Example

A Kea administrator may require access to:

```text
Kea configuration
Kea service status
Kea logs
Kea service restart
DHCP/DDNS operational verification
```

Again, exact service names can differ.

For example, this lab contains different Kea service naming between DNS01 and DNS02.

Therefore automation and sudo policies must verify the actual service names rather than assuming they are identical.

---

# 59. Service Name Verification

Before creating a privilege rule:

```bash
systemctl list-unit-files | grep -i kea
```

and:

```bash
systemctl list-unit-files | grep -Ei 'bind|named'
```

Then confirm:

```bash
systemctl status <actual-service>
```

This prevents a security policy from referencing an incorrect service name.

---

# 60. Account Security and Ansible

Hardening must not create an undocumented exception for automation.

The Ansible model should remain:

```text
Ansible01
   |
   | authenticated SSH
   v
Managed host
   |
   | controlled become
   v
Required privilege
```

The SSH key must be protected on Ansible01.

The private key must never be committed into Git.

---

# 61. Ansible Vault and Credentials

Sensitive automation data should not be stored as plaintext in Git.

Examples include:

* passwords
* private keys
* API tokens
* privileged credentials
* secret variables

Ansible Vault can be used for sensitive Ansible data when appropriate.

The repository should contain:

* automation logic
* templates
* documentation
* sanitized examples

but not real production secrets.

---

# 62. Git and Privilege Configuration

Sudo configuration may be documented in Git as sanitized examples.

Do not commit:

```text
private keys
passwords
authentication tokens
real secrets
```

A safe repository may contain:

```text
templates/sudoers-example
docs/security/
```

while actual host-specific secrets remain outside Git.

---

# 63. Account Hardening Before SSH Hardening

Account hardening and SSH hardening must be treated as related controls.

A secure SSH configuration can still be weakened by:

* unnecessary privileged accounts
* unrestricted sudo
* leaked SSH keys
* service accounts with shells
* stale administrative accounts

Likewise, strong sudo policy cannot compensate for uncontrolled SSH access.

The controls must work together.

---

# 64. Account Lifecycle

A secure account lifecycle is:

```text
Request
   |
Approval
   |
Create
   |
Assign required groups
   |
Configure authentication
   |
Verify access
   |
Periodic review
   |
Remove/lock when no longer required
```

For the lab, this provides a realistic model for interview discussions even where formal enterprise IAM tooling is not implemented.

---

# 65. Joiner / Mover / Leaver Model

### Joiner

When a new administrator joins:

* create a named account
* assign required group membership
* configure SSH authentication
* apply required sudo privileges
* verify access
* document the role

### Mover

When responsibilities change:

* remove old privileges
* add new required privileges
* verify resulting access
* review SSH keys and sudo permissions

### Leaver

When access is no longer required:

* disable or remove authentication
* remove privileged group membership
* revoke SSH keys
* remove sudo access
* verify scheduled jobs and service dependencies
* document the change

---

# 66. Emergency Administrative Access

Security controls must not eliminate legitimate recovery.

A recovery design should identify:

* console access
* root recovery
* rescue mode
* existing privileged session
* backup sudo configuration
* recovery documentation

Before changing sudoers or PAM, always ensure an independent recovery path exists.

---

# 67. Sudo Lockout Prevention

Before modifying sudo:

1. Open an existing privileged session.
2. Create or modify the configuration.
3. Validate syntax.
4. Test the new privilege.
5. Open a second independent session.
6. Verify access.
7. Only then close the original session.

This is particularly important for remote systems.

---

# 68. Sudo Recovery Procedure

If sudo configuration becomes invalid:

1. Do not close the existing root or privileged session if one remains.
2. Validate the configuration:

```bash
visudo -c
```

3. Identify the invalid file.
4. Restore the last known-good configuration.
5. Validate again.
6. Test sudo from a new session.
7. Record the cause.
8. Correct the deployment process to prevent recurrence.

If no privileged session remains, use the documented console or recovery mechanism.

---

# 69. Never Guess During Recovery

Do not randomly change:

```text
/etc/sudoers
/etc/pam.d/*
/etc/ssh/*
```

during an authentication outage.

First identify:

* the exact failure
* the last change
* the active configuration
* the available recovery path

Then make the smallest reversible correction.

---

# 70. Privilege Verification Model

For each privileged account verify:

```text
Identity
   |
   +-- Correct username
   |
   +-- Correct groups
   |
   +-- Correct SSH access
   |
   +-- Correct sudo access
   |
   +-- Correct file permissions
   |
   +-- Correct audit trail
```

A security control is not complete until its effective behavior is verified.

---

# 71. Cross-Platform Verification

## RHEL Family

Check:

```bash
cat /etc/redhat-release
```

or:

```bash
cat /etc/os-release
```

Check administrative group:

```bash
getent group wheel
```

Check sudo:

```bash
sudo -l
```

---

## Debian Family

Check:

```bash
cat /etc/os-release
```

Check administrative group:

```bash
getent group sudo
```

Check sudo:

```bash
sudo -l
```

Do not use the distribution family alone to infer the complete authentication configuration.

---

# 72. Authentication Stack Verification

Before modifying account policy, identify the authentication stack.

Useful checks include:

```bash
cat /etc/nsswitch.conf
```

and:

```bash
ls -la /etc/pam.d/
```

On systems using SSSD:

```bash
systemctl status sssd
```

if installed and relevant.

The goal is to determine whether identity and authentication are:

* local
* LDAP-based
* AD-integrated
* SSSD-based
* another external mechanism

This changes how account hardening should be implemented.

---

# 73. Local vs Central Identity

A local Linux account is different from an externally managed identity.

Examples of centralized identity include:

```text
LDAP
Active Directory
Kerberos
SSSD
```

If centralized identity is used, deleting a local account does not necessarily revoke centralized access.

Access must be revoked at the authoritative identity source.

---

# 74. Security Review Commands

Useful non-destructive review commands include:

```bash
cat /etc/os-release
```

```bash
getent passwd
```

```bash
getent group
```

```bash
id <username>
```

```bash
sudo -l -U <username>
```

```bash
sudo visudo -c
```

```bash
find /etc/sudoers.d -maxdepth 1 -type f -print
```

```bash
awk -F: '$3 == 0 {print $1 ":" $3 ":" $7}' /etc/passwd
```

---

# 75. Privilege Review Checklist

For each administrative host:

* [ ] OS identified
* [ ] Authentication source identified
* [ ] Named administrative accounts identified
* [ ] Shared administrative accounts reviewed
* [ ] UID 0 accounts reviewed
* [ ] Administrative groups reviewed
* [ ] Sudo configuration reviewed
* [ ] `/etc/sudoers.d/` reviewed
* [ ] SSH keys reviewed
* [ ] Service accounts reviewed
* [ ] Interactive service-account access reviewed
* [ ] Obsolete accounts identified
* [ ] Account aging reviewed
* [ ] Sudo logging reviewed
* [ ] Recovery access confirmed

---

# 76. Lab-Specific Account Review

The Linux-AIOps lab should eventually perform this review on:

```text
DNS01
DNS02
Ansible01
```

Jumpbox01 is part of the management architecture and should also follow the same account-security principles.

The review should verify actual state rather than assuming that all systems have identical configuration.

---

# 77. DNS01 Account Considerations

DNS01 provides:

* authoritative DNS
* Kea DHCP
* Kea DDNS

Administrative privileges therefore have significant infrastructure impact.

Account controls should protect:

```text
BIND configuration
Kea configuration
DDNS configuration
service management
DNS zone data
system logs
```

A compromised privileged account on DNS01 could affect multiple infrastructure services.

---

# 78. DNS02 Account Considerations

DNS02 provides secondary DNS and its configured Kea responsibilities.

Because DNS02 has a different Kea service naming/path history from DNS01, privilege rules must be verified against the actual host.

Do not copy DNS01-specific sudo rules blindly to DNS02.

---

# 79. Ansible01 Account Considerations

Ansible01 is the automation control point.

Security controls should protect:

* SSH private keys
* Ansible inventory
* Vault passwords
* playbooks
* credentials
* Git working tree
* automation account
* controller access

A compromise of Ansible01 could potentially affect multiple managed hosts.

Therefore Ansible01 requires strong account and privilege controls.

---

# 80. Separation of Duties

Where practical, separate:

```text
human administration
automation
service execution
```

For example:

```text
Human
  |
  +-- named account

Ansible
  |
  +-- automation identity

BIND
  |
  +-- service identity

Kea
  |
  +-- service identity
```

This reduces ambiguity and improves auditability.

---

# 81. Privilege Escalation Chain

The intended model is:

```text
User
 |
 | SSH
 v
Named account
 |
 | sudo / become
 v
Root-level operation
 |
 v
Protected service/configuration
```

Each transition should be authenticated and authorized.

---

# 82. Common Misconfigurations

Common privilege-management problems include:

### Problem 1 — Multiple UID 0 accounts

Risk:

```text
Multiple identities have root-equivalent privilege.
```

### Problem 2 — Shared administrator account

Risk:

```text
Poor accountability.
```

### Problem 3 — Blanket NOPASSWD

Risk:

```text
Unrestricted privilege escalation without sudo password confirmation.
```

### Problem 4 — Writable privileged script

Risk:

```text
User modifies script and executes it as root.
```

### Problem 5 — Stale administrator account

Risk:

```text
Former access remains active.
```

### Problem 6 — Service account with interactive shell

Risk:

```text
Unnecessary login path.
```

### Problem 7 — Broken sudoers

Risk:

```text
Administrative lockout.
```

---

# 83. Troubleshooting — User Cannot Run Sudo

Check:

```bash
id <username>
```

Then:

```bash
sudo -l -U <username>
```

Check group:

```bash
getent group sudo
```

or:

```bash
getent group wheel
```

depending on distribution.

Check sudoers:

```bash
sudo visudo -c
```

Check authentication logs.

Do not immediately add unrestricted sudo access.

First identify why the expected privilege is missing.

---

# 84. Troubleshooting — User Was Added to Group but Access Did Not Change

Possible cause:

The current login session does not contain the new supplementary group membership.

Verify:

```bash
id
```

Start a new login session and check again:

```bash
id
```

Do not repeatedly modify `/etc/sudoers` when the actual problem is simply stale session credentials.

---

# 85. Troubleshooting — Sudoers Syntax Error

Run:

```bash
sudo visudo -c
```

If sudo itself is unavailable, use an existing root session or console recovery path.

Identify the invalid file.

Restore the last known-good configuration.

Validate again.

Never leave an invalid sudoers configuration in place.

---

# 86. Troubleshooting — Ansible Become Fails

Check from Ansible01:

```bash
ansible all -m ping
```

Then inspect the target:

```bash
id <ansible-user>
```

Check:

```bash
sudo -l -U <ansible-user>
```

Verify:

* SSH authentication
* account state
* group membership
* sudo policy
* become configuration
* target OS behavior

Do not immediately grant:

```text
NOPASSWD: ALL
```

as a troubleshooting shortcut.

---

# 87. Troubleshooting — Service Account Cannot Start

If a service fails after account hardening, check:

```bash
systemctl status <service>
```

Then inspect:

```bash
journalctl -u <service>
```

Check:

* service user
* group
* shell
* file ownership
* configuration permissions
* capabilities
* SELinux/AppArmor status
* systemd restrictions

Do not simply restore root execution without identifying the underlying permission problem.

---

# 88. Security Verification After Changes

After an account or sudo change:

1. Verify syntax.
2. Verify group membership.
3. Verify effective sudo privileges.
4. Verify SSH access.
5. Verify required services.
6. Verify Ansible access if affected.
7. Verify logs.
8. Verify recovery access.

Example:

```bash
sudo visudo -c
```

```bash
id <username>
```

```bash
sudo -l -U <username>
```

---

# 89. Production-Safe Change Pattern

Use:

```text
Backup
   |
Inspect
   |
Change one control
   |
Validate
   |
Test new session
   |
Verify service
   |
Verify automation
   |
Document
```

Avoid making multiple authentication changes simultaneously.

If several controls must change, make them in controlled stages.

---

# 90. Rollback Strategy

Before modifying privileged access:

* preserve the previous configuration
* know the recovery path
* keep an active administrative session
* validate syntax
* document the change

For sudoers, retain a known-good copy outside the active configuration path where appropriate.

Do not automatically restore old configurations without verifying that they are still valid for the current system.

---

# 91. Automation and Idempotency

Account management through Ansible should be idempotent.

Desired state examples include:

```yaml
state: present
```

for required users and:

```yaml
state: absent
```

for accounts that should not exist.

Group membership should be managed explicitly.

Sudo configuration should be deployed through controlled templates or managed files.

After deployment:

```bash
sudo visudo -c
```

must be part of verification.

---

# 92. Avoid Destructive Automation

Ansible should not automatically:

* delete unknown users
* remove arbitrary groups
* disable root
* remove all SSH keys
* replace sudoers without validation
* lock service accounts without dependency checks

unless the desired state is explicitly defined and the consequences are understood.

Security automation must be predictable.

---

# 93. Account Hardening Documentation

Each production-style account policy should document:

* account purpose
* owner
* authentication method
* required groups
* sudo privileges
* SSH access
* expiration/review requirements
* service dependency
* recovery method

For service identities:

* service name
* service account
* required directories
* required permissions
* whether interactive access is allowed

---

# 94. Security Baseline Matrix

| Control               | RHEL Family        | Debian Family      | Verification                        |
| --------------------- | ------------------ | ------------------ | ----------------------------------- |
| Named users           | Yes                | Yes                | `getent passwd`                     |
| Admin group           | Commonly `wheel`   | Commonly `sudo`    | `getent group`                      |
| Sudo                  | Common             | Common             | `sudo -l`                           |
| Sudo validation       | `visudo`           | `visudo`           | `visudo -c`                         |
| Account aging         | `chage`/PAM        | `chage`/PAM        | `chage -l`                          |
| Authentication stack  | PAM/SSSD/etc.      | PAM/SSSD/etc.      | `/etc/nsswitch.conf`, `/etc/pam.d/` |
| Login audit           | journald/log files | journald/log files | `journalctl`, log files             |
| Service shell control | Yes                | Yes                | `getent passwd`                     |

The table represents common mechanisms, not a guarantee that every distribution/version uses the same implementation.

---

# 95. Implementation Order

A safe implementation sequence is:

### Step 1

Inventory current accounts.

### Step 2

Identify authentication sources.

### Step 3

Identify administrative groups.

### Step 4

Review UID 0 accounts.

### Step 5

Review sudoers.

### Step 6

Review SSH keys.

### Step 7

Review service accounts.

### Step 8

Identify obsolete accounts.

### Step 9

Define required administrative roles.

### Step 10

Implement changes one control at a time.

### Step 11

Verify access.

### Step 12

Verify Ansible automation.

### Step 13

Verify logging.

### Step 14

Document the final state.

---

# 96. What This Document Does Not Claim

This document does not claim that the following controls have already been implemented:

* root SSH disabled
* password authentication disabled
* specific sudo rules deployed
* specific accounts removed
* specific accounts locked
* password aging configured
* service accounts converted to `nologin`
* Ansible NOPASSWD configured
* centralized identity configured
* account lockout configured

These are implementation decisions that must be verified on each actual host.

---

# 97. Verification Checklist

Before declaring account hardening complete:

## Identity

* [ ] Named administrator accounts identified
* [ ] Shared administrator accounts reviewed
* [ ] Service accounts identified
* [ ] UID 0 accounts reviewed
* [ ] Duplicate UIDs investigated

## Groups

* [ ] Administrative groups identified
* [ ] Unnecessary memberships removed
* [ ] Required memberships verified

## Sudo

* [ ] `/etc/sudoers` reviewed
* [ ] `/etc/sudoers.d/` reviewed
* [ ] `visudo -c` passes
* [ ] Unnecessary unrestricted rules removed
* [ ] NOPASSWD rules reviewed
* [ ] Effective privileges tested

## SSH

* [ ] Administrative SSH users reviewed
* [ ] Authorized keys reviewed
* [ ] Service-account SSH access reviewed
* [ ] Root SSH policy verified

## Service Accounts

* [ ] Interactive shells reviewed
* [ ] SSH access reviewed
* [ ] Ownership reviewed
* [ ] Service dependencies verified

## Lifecycle

* [ ] Stale accounts identified
* [ ] Expired accounts reviewed
* [ ] Leaver access revoked
* [ ] Privileged access documented

## Automation

* [ ] Ansible SSH access verified
* [ ] Ansible become verified
* [ ] Automation credentials protected
* [ ] No secrets committed to Git

## Recovery

* [ ] Existing privileged session retained during changes
* [ ] Console/recovery path known
* [ ] Sudo recovery procedure documented

---

# 98. Interview Knowledge

A senior Linux administrator should be able to explain:

### Why use named accounts?

Because individual accounts provide accountability and simplify lifecycle management.

### Why use sudo instead of direct root login?

Because administrators can work from identifiable accounts while privilege escalation is controlled and logged.

### Why use `/etc/sudoers.d/`?

To separate privilege policies into manageable, role-specific configuration files.

### Why use `visudo`?

Because sudoers syntax errors can cause administrative lockout, and `visudo` provides validation.

### Why avoid blanket `NOPASSWD: ALL`?

Because it provides unrestricted privilege escalation without the normal sudo authentication checkpoint.

### Why are service accounts different from human accounts?

Service accounts exist to run applications and should receive only the permissions required by those applications.

### Why can group membership be insufficient for verification?

Because effective authorization also depends on sudoers configuration, authentication sources, and the user's current login session.

### What happens if sudoers is broken?

Existing privileged access or console/recovery access should be used to restore a valid configuration and validate it before testing a new session.

---

# 99. Senior-Level Scenario

**Scenario:**

An administrator asks you to add a new user to the Linux admin group.

A safe process is:

1. Confirm the user's identity and purpose.
2. Confirm the target system.
3. Identify the correct administrative group for that distribution.
4. Add the user using the appropriate group-management command.
5. Verify group membership.
6. Verify effective sudo privileges.
7. Test from a new login session.
8. Confirm SSH access.
9. Record the change.

Do not simply add the user and assume the request is complete.

---

# 100. Senior-Level Scenario — Sudo Lockout

**Scenario:**

You deploy a sudo configuration and administrators can no longer use sudo.

A senior response is:

1. Preserve any existing root/privileged session.
2. Validate sudoers.
3. Identify the invalid configuration.
4. Restore the last known-good configuration.
5. Validate syntax.
6. Test a new administrative session.
7. Investigate why the deployment allowed invalid configuration.
8. Add validation to the automation pipeline.

The lesson is:

> Authentication and privilege configuration must always have a tested rollback path.

---

# 101. Senior-Level Scenario — Ansible Hardening

**Scenario:**

After hardening sudo, Ansible can connect but `become` fails.

A structured investigation is:

```text
SSH authentication
       |
       v
Correct user?
       |
       v
Correct groups?
       |
       v
Sudo authorization?
       |
       v
Become configuration?
       |
       v
Target OS behavior?
```

Do not solve the problem by blindly granting unrestricted sudo.

---

# 102. Senior-Level Scenario — Former Administrator

**Scenario:**

An administrator leaves the project.

The access-removal process should review:

* local account
* centralized identity
* SSH keys
* sudoers
* administrative groups
* automation credentials
* scheduled jobs
* repository access
* secrets
* service accounts

Removing only the Linux username may not remove every access path.

---

# 103. Phase 08.5 Outcome

The account, privilege, and sudo hardening model now provides a structured security baseline covering:

* Linux account lifecycle
* named users
* service identities
* administrative groups
* root privilege
* sudo
* sudoers validation
* least privilege
* SSH relationship
* Ansible privilege escalation
* password and account controls
* auditability
* recovery
* cross-platform implementation
* operational verification

The next security-hardening control should build on this identity and privilege foundation rather than replacing it.

---

# 104. Final Control Statement

The Linux-AIOps security model should follow this principle:

```text
Identify the user
        |
Authenticate the user
        |
Authorize only required access
        |
Escalate privilege only when required
        |
Log the privileged action
        |
Verify the result
        |
Remove access when no longer required
```

This provides the foundation for secure Linux administration without unnecessarily disrupting DNS, DHCP, automation, networking, or recovery operations.
