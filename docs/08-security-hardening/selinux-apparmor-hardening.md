# 08.6 — SELinux & AppArmor Hardening

## Purpose

This document defines the mandatory access control baseline for the Linux-AIOps lab.

The objective is to understand and document how Linux Mandatory Access Control (MAC) protects services even when traditional:

* user permissions
* group permissions
* file ownership
* sudo controls
* SSH controls
* firewall controls

would otherwise allow an operation.

The two major Linux MAC technologies covered in this document are:

* **SELinux** — commonly used by RHEL-family distributions
* **AppArmor** — commonly used by Debian-family distributions, including Ubuntu

The objective is not to make every Linux distribution use the same MAC technology.

The objective is to understand the security model and then implement the appropriate platform-specific control.

---

# 1. Security Objectives

The MAC security baseline should provide:

1. Mandatory access controls for supported services.
2. Protection against unauthorized service behavior.
3. Separation between service identities and system resources.
4. Controlled access to sensitive files and directories.
5. Security policy enforcement independent of normal UNIX permissions.
6. Audit visibility when a policy blocks an operation.
7. Safe troubleshooting procedures.
8. Controlled policy changes.
9. Compatibility with DNS/BIND, Kea, Ansible, SSH, and backup operations.
10. Recovery procedures for incorrect MAC configuration.

---

# 2. Why MAC Matters

Traditional Linux permissions are primarily discretionary.

For example:

```text
User
 |
 +-- owner permissions
 +-- group permissions
 +-- other permissions
```

If the owner or root changes permissions, access may be granted.

MAC introduces another security layer:

```text
Application
    |
    +-- UNIX permissions
    |
    +-- MAC policy
    |
    v
Resource
```

An operation must satisfy the applicable security controls.

This creates defense in depth.

---

# 3. DAC vs MAC

Linux security commonly involves two important models.

## 3.1 DAC

Discretionary Access Control includes:

* owner
* group
* mode bits
* ACLs
* traditional UNIX permissions

Example:

```bash
ls -l /etc/example.conf
```

---

## 3.2 MAC

Mandatory Access Control uses centrally enforced security policy.

Examples:

```text
SELinux
AppArmor
```

A service may have UNIX permission to access a file while its MAC policy still prevents the operation.

---

# 4. Security Layer Relationship

The Linux host security model can be represented as:

```text
                    Network
                       |
                    OPNsense
                       |
                    Firewall
                       |
                      SSH
                       |
                   Account
                       |
                     sudo
                       |
                 UNIX permissions
                       |
                  SELinux/AppArmor
                       |
                    Service
                       |
                    Resource
```

No single layer should be considered sufficient by itself.

---

# 5. Current Lab Context

The current Linux-AIOps infrastructure includes:

| Host      |       Address | Main Role                  |
| --------- | ------------: | -------------------------- |
| DNS01     | `10.20.20.10` | Primary DNS/BIND and Kea   |
| DNS02     | `10.20.20.11` | Secondary DNS/BIND and Kea |
| Ansible01 | `10.20.50.10` | Ansible controller         |
| Jumpbox01 | `10.20.10.10` | Management/jump host       |

The OPNsense WireGuard management path is operational.

Kea remains the authoritative DHCP platform.

The MAC policy must therefore protect services without breaking:

* DNS
* DHCP
* DDNS
* SSH
* Ansible
* backups
* logging
* recovery

---

# 6. Platform Strategy

The Phase 08 MAC strategy is:

| Platform family | Primary MAC technology              |
| --------------- | ----------------------------------- |
| RHEL            | SELinux                             |
| Rocky Linux     | SELinux                             |
| AlmaLinux       | SELinux                             |
| CentOS Stream   | SELinux                             |
| Debian          | AppArmor where configured/supported |
| Ubuntu          | AppArmor                            |

This is a baseline model.

The actual installed and enabled MAC framework must always be verified on the host.

---

# 7. Do Not Assume the MAC Framework

Never assume:

```text
RHEL = SELinux definitely enforcing
Ubuntu = AppArmor definitely active
```

Verify.

First identify the OS:

```bash
cat /etc/os-release
```

Then identify the security framework.

---

# 8. Identify SELinux

On a RHEL-family system:

```bash
command -v getenforce
```

Then:

```bash
getenforce
```

Possible results include:

```text
Enforcing
Permissive
Disabled
```

A more detailed check:

```bash
sestatus
```

---

# 9. Identify AppArmor

On a Debian-family system:

```bash
command -v aa-status
```

Then:

```bash
sudo aa-status
```

This can show:

* loaded profiles
* enforced profiles
* complain-mode profiles
* unconfined processes

The exact output varies by distribution and version.

---

# 10. MAC State

A security review should record:

```text
Framework
Mode
Loaded policy
Protected services
Recent denials
Policy management method
```

Example conceptual state:

```text
SELinux
Enforcing
named policy active
Kea policy reviewed
denials monitored
```

or:

```text
AppArmor
Enabled
named profile enforced
profiles reviewed
denials monitored
```

Do not document these as implemented until the actual host has been verified.

---

# 11. SELinux Operating Modes

SELinux commonly has three states:

### Enforcing

Policy is actively enforced.

Unauthorized operations are blocked.

### Permissive

Policy violations are logged but generally not blocked.

### Disabled

SELinux is not active.

For a security baseline, the target state is normally:

```text
Enforcing
```

provided the system and services have been validated.

---

# 12. Why Permissive Is Not the Final Security State

Permissive mode can be useful during:

* policy development
* troubleshooting
* controlled migration
* investigation

But it does not provide the same protection as enforcing mode.

A system that merely logs violations is not enforcing the policy.

Therefore:

```text
Permissive
```

should not be described as equivalent to:

```text
Enforcing
```

---

# 13. Check SELinux Configuration

Useful checks include:

```bash
getenforce
```

```bash
sestatus
```

and:

```bash
cat /etc/selinux/config
```

The runtime state and configuration state are related but should not be confused.

A configuration file may indicate a desired state while the current runtime state is different.

---

# 14. SELinux Contexts

SELinux assigns security contexts to processes and resources.

A context may contain components such as:

```text
user:role:type:level
```

For example:

```text
system_u:system_r:named_t:s0
```

The exact context depends on the application and policy.

The most important operational concept is often the **type**.

---

# 15. View SELinux File Context

Use:

```bash
ls -Z /path/to/file
```

Example:

```bash
ls -Z /etc/named.conf
```

For a directory:

```bash
ls -Zd /var/named
```

The `-Z` option displays SELinux security context information.

---

# 16. View Process Context

Use:

```bash
ps -eZ
```

For a specific service:

```bash
ps -eZ | grep named
```

This helps determine whether a service is running under the expected SELinux domain.

---

# 17. SELinux Service Domains

SELinux commonly assigns services dedicated process domains.

For example, BIND may run in a domain such as:

```text
named_t
```

The purpose is to constrain what the service can access.

If a compromised DNS process attempts an operation outside its policy, SELinux can prevent it even when normal UNIX permissions would otherwise allow the operation.

---

# 18. SELinux File Labels

A file's normal owner and permissions are not the only relevant properties.

For example:

```text
owner
group
mode
SELinux context
```

A file may therefore look correct with:

```bash
ls -l
```

but still fail because its SELinux label is incorrect.

Always consider:

```bash
ls -Z
```

when troubleshooting SELinux-protected services.

---

# 19. BIND and SELinux

DNS01 and DNS02 provide BIND services.

BIND requires access to:

* configuration
* zone files
* journal files
* runtime directories
* logs
* DNS sockets

SELinux can restrict those accesses according to the BIND policy.

Therefore a BIND failure on RHEL-family Linux may be caused by:

```text
UNIX permissions
```

or:

```text
SELinux policy/context
```

or both.

---

# 20. Never Disable SELinux as the First Troubleshooting Step

A common but poor troubleshooting approach is:

```bash
setenforce 0
```

and then declaring the problem solved.

This only changes the symptom.

A better process is:

```text
Observe failure
    |
Check service logs
    |
Check SELinux denials
    |
Verify file context
    |
Verify expected policy
    |
Correct root cause
    |
Restore enforcing mode
```

---

# 21. SELinux Audit Logs

SELinux denial events are commonly recorded through the audit subsystem.

A useful first check is:

```bash
sudo ausearch -m AVC -ts recent
```

If `ausearch` is unavailable, inspect the system's configured audit/journal sources.

The exact logging path depends on the distribution and audit configuration.

---

# 22. SELinux AVC Denials

An AVC denial may contain information such as:

```text
source process
target process
source context
target context
requested operation
target object
```

A simplified conceptual example:

```text
named_t
attempted
read
some_file_t
```

The important question is:

> Is the denied operation legitimate for the service?

Do not automatically create a policy exception for every denial.

---

# 23. Analyze Before Allowing

When a denial occurs:

1. Identify the service.
2. Identify the target file/resource.
3. Confirm the operation is legitimate.
4. Check UNIX permissions.
5. Check SELinux context.
6. Check expected policy.
7. Determine whether the application configuration is correct.
8. Only then consider a policy change.

A denial can reveal either:

* a legitimate policy requirement
* an incorrect file label
* an incorrect application configuration
* an attempted unauthorized operation

---

# 24. SELinux Context Restoration

If a file has the wrong context, the solution may be to restore the expected label rather than creating a new policy rule.

Common tools include:

```bash
restorecon
```

Example:

```bash
sudo restorecon -v /path/to/file
```

For a directory:

```bash
sudo restorecon -Rv /path/to/directory
```

Use recursive operations carefully.

---

# 25. Why `restorecon` Matters

Suppose a configuration file was copied from another location.

The UNIX ownership might be correct:

```text
root:root
```

and permissions might look correct.

But its SELinux context could be wrong.

Restoring the expected label may resolve the service failure without weakening the security policy.

---

# 26. Persistent SELinux File Contexts

If a custom path must be used, its SELinux labeling may need to be made persistent.

A common approach is:

```bash
semanage fcontext
```

followed by:

```bash
restorecon
```

Example conceptual workflow:

```bash
sudo semanage fcontext -a -t <expected_type> '/custom/path(/.*)?'
sudo restorecon -Rv /custom/path
```

The actual SELinux type must be determined from the service's documented policy and existing system configuration.

Never invent a type merely to make an error disappear.

---

# 27. SELinux Booleans

SELinux policies may expose configurable booleans.

List them:

```bash
getsebool -a
```

Search for relevant settings:

```bash
getsebool -a | grep -i named
```

A boolean can enable a documented policy capability without disabling SELinux.

However, each boolean should be enabled only when the service requirement is understood.

---

# 28. Persistent Boolean Changes

When a documented boolean is required, the persistent configuration can commonly be set with:

```bash
sudo setsebool -P <boolean> on
```

The `-P` option makes the change persistent.

Do not enable broad booleans simply because they make an application work.

Understand the security consequence first.

---

# 29. SELinux Policy Modules

Custom policy modules may sometimes be required.

They should be treated as an advanced control.

Before creating a custom policy:

1. Verify the application is correctly configured.
2. Verify file contexts.
3. Verify standard booleans.
4. Review existing policy.
5. Confirm the denied action is legitimate.
6. Minimize the custom rule.
7. Document why it exists.
8. Test it.
9. Include it in configuration management where appropriate.

Avoid generating large policy exceptions without understanding the underlying denial.

---

# 30. SELinux Troubleshooting Tools

Depending on installed packages, useful tools may include:

```bash
ausearch
audit2why
audit2allow
semanage
restorecon
matchpathcon
getsebool
setsebool
```

These tools do not all have the same purpose.

In particular:

`audit2why`

helps explain possible policy reasons.

`audit2allow`

can generate candidate policy rules.

It should **not** be treated as an automatic "make everything allowed" tool.

---

# 31. `audit2allow` Caution

A dangerous troubleshooting pattern is:

```bash
audit2allow
```

followed by blindly installing the generated policy.

The generated rule may allow behavior that should actually remain blocked.

Before accepting a generated rule:

* understand the denial
* understand the application
* verify the target
* determine whether the access is necessary
* prefer correcting labels/configuration where possible

---

# 32. AppArmor Model

AppArmor uses application profiles.

Instead of primarily labeling every object with SELinux contexts, AppArmor commonly defines rules describing what an application may access.

Conceptually:

```text
Application
    |
    +-- AppArmor profile
           |
           +-- allowed files
           +-- allowed capabilities
           +-- allowed operations
```

---

# 33. AppArmor Modes

Profiles commonly operate in:

### Enforce

The profile actively blocks prohibited operations.

### Complain

Violations are logged but generally not blocked.

Complain mode can be useful for:

* profile development
* migration
* troubleshooting

But it is not equivalent to enforcement.

---

# 34. AppArmor Status

Check:

```bash
sudo aa-status
```

Depending on distribution/version, useful commands may include:

```bash
sudo apparmor_status
```

The actual available command should be verified on the target system.

---

# 35. AppArmor Profiles

Profiles are commonly stored under:

```text
/etc/apparmor.d/
```

List them:

```bash
ls -la /etc/apparmor.d/
```

Search for relevant service profiles:

```bash
ls /etc/apparmor.d/ | grep -Ei 'bind|named|kea'
```

Do not assume that a profile exists simply because the package is installed.

---

# 36. AppArmor Profile Status

A profile can be:

* loaded
* enforced
* complain
* disabled
* absent

These states must be distinguished.

For example:

```text
Profile exists
```

does not prove:

```text
Profile is enforcing
```

---

# 37. BIND and AppArmor

On Debian-family systems, BIND may be protected by AppArmor depending on distribution and package configuration.

The profile may restrict access to:

* BIND configuration
* zone files
* runtime files
* log files
* additional data directories

If BIND fails after moving a zone or adding a custom path, AppArmor should be considered alongside UNIX permissions.

---

# 38. Custom BIND Paths

A common operational change is moving or adding data under a custom path.

For example:

```text
/srv/dns/
```

A traditional permission check may show:

```text
bind:bind
```

with suitable mode bits.

AppArmor may still block access.

The correct solution may be to update the profile deliberately rather than disabling AppArmor.

---

# 39. AppArmor Logs

AppArmor denials are commonly visible through kernel/system logging.

Useful checks include:

```bash
sudo journalctl -k | grep -i apparmor
```

and:

```bash
sudo journalctl | grep -i apparmor
```

Some systems may also log through traditional audit facilities.

Always verify the logging mechanism on the actual distribution.

---

# 40. AppArmor Denial Analysis

A denial should be investigated similarly to SELinux:

1. Identify the process.
2. Identify the target path.
3. Identify the requested operation.
4. Confirm whether it is legitimate.
5. Check UNIX permissions.
6. Check application configuration.
7. Check AppArmor profile.
8. Correct the smallest necessary control.

---

# 41. Do Not Disable AppArmor as the First Troubleshooting Step

Avoid using:

```bash
sudo aa-disable <profile>
```

as a first troubleshooting action.

Disabling the profile removes the protection rather than identifying the actual problem.

Use complain mode only when it is part of a controlled profile-development or troubleshooting procedure.

---

# 42. AppArmor Profile Changes

AppArmor profiles are normally managed under:

```text
/etc/apparmor.d/
```

After changing a profile, the profile should be reloaded using the distribution's supported AppArmor tooling.

Common commands may include:

```bash
sudo apparmor_parser -r /etc/apparmor.d/<profile>
```

or service-specific AppArmor reload mechanisms.

Verify the exact command on the target distribution.

---

# 43. AppArmor Profile Design

A profile should permit only the resources the application requires.

Conceptually:

```text
/usr/sbin/service {
    /etc/service/** r,
    /var/lib/service/** rw,
    /var/log/service/** rw,
}
```

This is illustrative only.

Do not copy example rules into a production profile without checking the actual application behavior and distribution profile.

---

# 44. Profile Includes and Local Overrides

AppArmor distributions may provide mechanisms for local policy adjustments without modifying vendor-managed profiles directly.

A local override can make package upgrades easier to manage.

The exact directory and include structure should be verified on the target system.

The principle is:

> Keep locally managed security policy separate from vendor-managed policy where the platform supports it.

---

# 45. SELinux vs AppArmor

| Area                 | SELinux                        | AppArmor                  |
| -------------------- | ------------------------------ | ------------------------- |
| Common platform      | RHEL family                    | Debian/Ubuntu             |
| Main model           | Label/type-based policy        | Path/profile-based policy |
| Service confinement  | Yes                            | Yes                       |
| File contexts        | Important                      | Path rules                |
| Process domains      | Important                      | Profile attachment        |
| Enforcing mode       | Yes                            | Yes                       |
| Audit/denials        | AVC/audit                      | AppArmor audit messages   |
| Policy tooling       | `semanage`, `restorecon`, etc. | `aa-*`, `apparmor_parser` |
| Troubleshooting      | Context + policy + AVC         | Profile + path + denial   |
| Disable as first fix | No                             | No                        |

The technologies differ, but the operational security principle is similar.

---

# 46. Common Security Principle

For both technologies:

```text
Do not weaken the security framework
until you understand why it blocked the operation.
```

The first question should be:

> What legitimate operation is the service trying to perform?

Then determine why the security policy does not permit it.

---

# 47. UNIX Permissions Still Matter

MAC does not replace UNIX permissions.

A service may require both:

```text
UNIX permission
+
MAC permission
```

If either denies the operation, the operation can fail.

Therefore troubleshooting should check both layers.

---

# 48. ACL Interaction

POSIX ACLs can add another access-control layer.

Check ACLs when necessary:

```bash
getfacl /path/to/file
```

A complete access investigation may therefore include:

```text
Owner/group/mode
        |
        v
ACL
        |
        v
SELinux/AppArmor
        |
        v
Application policy
```

---

# 49. Service Troubleshooting Order

When a protected service fails:

### Step 1

Check service status:

```bash
systemctl status <service>
```

### Step 2

Check service logs:

```bash
journalctl -u <service>
```

### Step 3

Check UNIX permissions.

### Step 4

Check ACLs if applicable.

### Step 5

Check SELinux/AppArmor state.

### Step 6

Check security denials.

### Step 7

Correct the smallest required control.

### Step 8

Retest.

---

# 50. DNS Troubleshooting Example

Suppose BIND fails to read a zone file.

Start with:

```bash
sudo systemctl status named
```

Then:

```bash
sudo journalctl -u named
```

Check:

```bash
ls -l <zone-file>
```

On SELinux systems:

```bash
ls -Z <zone-file>
```

On AppArmor systems:

```bash
sudo journalctl -k | grep -i apparmor
```

The goal is to distinguish:

```text
configuration problem
permission problem
MAC problem
```

rather than changing security controls blindly.

---

# 51. Kea Troubleshooting Example

If Kea cannot read its configuration:

```bash
systemctl status <kea-service>
```

Then:

```bash
journalctl -u <kea-service>
```

Check configuration ownership and permissions.

On SELinux:

```bash
ls -Z <kea-config>
```

On AppArmor:

```bash
sudo journalctl -k | grep -i apparmor
```

Again, identify the root cause before changing policy.

---

# 52. DDNS Troubleshooting

Kea DDNS can interact with:

* Kea DHCP
* BIND
* sockets
* configuration files
* zone files
* network access

A MAC denial may therefore appear indirectly.

For example:

```text
Kea
 |
 +-- DDNS request
 |
 +-- BIND update
 |
 +-- protected zone resource
```

If the update fails, inspect the complete chain.

Do not assume that DNS failure automatically means BIND configuration is wrong.

---

# 53. Ansible and MAC

Ansible can manage:

* packages
* configuration files
* services
* users
* firewall configuration
* SELinux settings
* AppArmor configuration

But Ansible itself does not bypass MAC.

A task executed as root can still be denied by SELinux or AppArmor.

Therefore:

```text
Ansible become: true
```

does not mean:

```text
MAC restrictions are bypassed
```

---

# 54. Ansible SELinux Management

Ansible can manage SELinux-related state through appropriate modules and commands.

The desired state should be represented explicitly.

For example, a playbook may manage:

* SELinux mode
* file contexts
* booleans
* packages
* policy configuration

The exact module and parameters should match the Ansible version and target platform.

---

# 55. Ansible AppArmor Management

AppArmor can similarly be managed through:

* packages
* profile files
* templates
* handlers
* reload operations
* service state

Profile deployment should be idempotent.

After changing a profile:

```text
deploy
  |
validate
  |
reload
  |
verify enforcement
```

---

# 56. Security Automation Principle

Do not automate a policy that has not first been manually understood and tested.

Recommended sequence:

```text
Manual investigation
        |
Manual validated fix
        |
Document desired state
        |
Automate
        |
Verify idempotency
```

This prevents automation from repeatedly deploying a flawed security exception.

---

# 57. SELinux File Context Automation

If a service uses a documented custom directory, the desired SELinux file context should be managed explicitly.

Conceptually:

```text
Custom directory
       |
       v
Expected SELinux type
       |
       v
Persistent policy
       |
       v
restorecon
```

Do not repeatedly run ad-hoc `chcon` commands as a permanent solution.

---

# 58. `chcon` and Persistent Contexts

`chcon` can change a file's current SELinux context.

However, manually changing the context may not create the persistent labeling rule needed after relabeling or restoration.

For persistent custom paths, use the appropriate file-context management mechanism.

The common pattern is:

```text
semanage fcontext
+
restorecon
```

where appropriate.

---

# 59. AppArmor Custom Path Automation

If an application needs a custom path:

1. Verify the application requires it.
2. Identify the relevant profile.
3. Add the smallest required rule.
4. Validate the profile.
5. Reload it.
6. Test the service.
7. Verify enforcement.
8. Document the local override.

---

# 60. MAC and Backups

Backup operations can interact with MAC.

A backup process may need access to:

* configuration files
* zone data
* application data
* logs
* security metadata

Do not weaken MAC simply because a backup tool cannot access a directory.

Determine whether the backup process requires:

* additional privilege
* correct file context
* approved policy access
* a documented service profile

---

# 61. MAC and Recovery

A security policy can affect recovery operations.

Recovery documentation should identify:

* how to determine MAC state
* how to enter rescue mode
* how to inspect contexts/profiles
* how to restore policy
* how to recover service configuration

Recovery should preserve the security model wherever possible.

---

# 62. Avoid Permanent Permissive/Complain Mode

Temporary troubleshooting state must not silently become permanent.

After controlled troubleshooting:

SELinux:

```bash
getenforce
```

should normally return:

```text
Enforcing
```

when enforcing is the desired state.

AppArmor:

```bash
sudo aa-status
```

should show required profiles enforced.

---

# 63. Security State Documentation

For each Linux host document:

```text
OS
MAC framework
MAC runtime state
Protected services
Relevant profiles/policies
Custom paths
Custom policy
Known exceptions
Verification method
Recovery method
```

Example:

```text
Host: DNS01
OS: <verified OS>
MAC: <verified framework>
Mode: <verified mode>
Services: BIND, Kea, DDNS
Custom policy: <if any>
```

Do not fill in unverified values.

---

# 64. Security Exceptions

A MAC exception should have:

* reason
* affected service
* affected resource
* exact rule
* owner
* date
* verification
* rollback method

Avoid undocumented exceptions such as:

```text
"SELinux disabled because BIND failed."
```

That removes the security control without documenting the root cause.

---

# 65. Change Management

A MAC policy change should follow:

```text
Identify requirement
       |
Validate application behavior
       |
Review existing policy
       |
Make minimal change
       |
Validate policy
       |
Test service
       |
Monitor denials
       |
Document
```

This is safer than making broad policy changes.

---

# 66. Package Updates

Security policy can change during package upgrades.

After major updates, verify:

* MAC service state
* protected service profiles
* custom local policy
* service startup
* configuration access
* audit logs

Vendor policy changes should be reviewed before overriding them.

---

# 67. SELinux and Kernel Updates

SELinux is integrated deeply with the Linux security architecture.

Kernel or policy updates can change behavior.

After significant updates:

```bash
getenforce
```

and:

```bash
sestatus
```

should be checked.

Then validate critical services.

---

# 68. AppArmor and Kernel Updates

AppArmor is also integrated with the Linux kernel.

After significant system updates:

```bash
sudo aa-status
```

should be checked.

Then verify critical service profiles.

---

# 69. MAC Security Verification

A successful verification should prove:

1. MAC framework exists.
2. Desired mode is active.
3. Relevant service is protected.
4. Required resources are accessible.
5. Unauthorized resources remain restricted.
6. Denials are visible in logs.
7. Automation still works.
8. Recovery remains possible.

---

# 70. SELinux Verification Checklist

On a RHEL-family host:

```bash
getenforce
```

```bash
sestatus
```

```bash
ps -eZ
```

```bash
ls -Z <important-file>
```

```bash
sudo ausearch -m AVC -ts recent
```

Then verify the protected service.

---

# 71. AppArmor Verification Checklist

On a Debian-family host:

```bash
sudo aa-status
```

```bash
ls -la /etc/apparmor.d/
```

```bash
sudo journalctl -k | grep -i apparmor
```

Then verify the protected service.

---

# 72. Negative Testing

Security testing should include controlled negative tests where appropriate.

The objective is to verify that prohibited access is actually blocked.

For example:

```text
Service
  |
attempt unauthorized resource
  |
expected:
denied + logged
```

Negative testing must be performed carefully.

Do not deliberately disrupt production-critical services merely to prove a control.

---

# 73. Safe Lab Negative Testing

The Linux-AIOps lab provides an appropriate environment for controlled testing.

A safe approach is:

1. Choose a non-critical test path.
2. Confirm backup/recovery.
3. Create a temporary test condition.
4. Perform one access attempt.
5. Verify the denial.
6. Verify the audit event.
7. Restore the original state.

Do not test by disabling the entire security framework.

---

# 74. Common SELinux Mistakes

### Mistake 1

Disabling SELinux immediately.

### Mistake 2

Using `chcon` permanently without understanding persistent labels.

### Mistake 3

Blindly accepting `audit2allow` output.

### Mistake 4

Ignoring file contexts.

### Mistake 5

Confusing UNIX permissions with SELinux permissions.

### Mistake 6

Leaving permissive mode enabled indefinitely.

---

# 75. Common AppArmor Mistakes

### Mistake 1

Disabling a profile instead of investigating the denial.

### Mistake 2

Leaving profiles in complain mode permanently.

### Mistake 3

Adding broad filesystem access.

### Mistake 4

Editing vendor profiles without understanding package updates.

### Mistake 5

Ignoring AppArmor logs.

### Mistake 6

Assuming root bypasses AppArmor.

---

# 76. Root Does Not Automatically Bypass MAC

A critical interview concept is:

> Root-level UNIX privilege does not automatically mean unrestricted access through a mandatory access control framework.

A privileged process can still be restricted by SELinux or AppArmor.

This is one reason MAC is valuable as defense in depth.

---

# 77. MAC and Containers

Modern Linux environments may also use MAC controls to protect container workloads.

Containerized services can interact with:

* SELinux
* AppArmor
* namespaces
* capabilities
* seccomp

The Linux-AIOps lab is currently focused on traditional Linux hosts, but the MAC concepts are directly relevant to containerized environments.

---

# 78. Capabilities

Linux capabilities divide some traditional root privileges into smaller units.

Examples include:

```text
CAP_NET_BIND_SERVICE
CAP_NET_ADMIN
CAP_SYS_ADMIN
```

Capabilities should be reviewed when a service requires privileged operations.

A service may need one capability rather than unrestricted root privileges.

This can complement MAC and service-account hardening.

---

# 79. systemd Security Relationship

systemd can provide additional service restrictions such as:

* filesystem isolation
* capability restrictions
* namespace restrictions
* device restrictions
* privilege controls

This creates another layer:

```text
systemd restrictions
+
UNIX permissions
+
SELinux/AppArmor
```

Do not assume that one control replaces another.

---

# 80. Service Hardening Stack

A mature Linux service security model may look like:

```text
Network firewall
      |
SSH/access control
      |
Account/sudo
      |
systemd restrictions
      |
UNIX permissions
      |
ACL
      |
SELinux/AppArmor
      |
Application configuration
```

Each layer should have a specific purpose.

---

# 81. Avoid Security Theater

A security control is valuable only when it is:

* enabled
* correctly configured
* tested
* monitored
* maintained

For example:

```text
"SELinux is installed"
```

is not equivalent to:

```text
"SELinux is enforcing and protecting the required service."
```

Likewise:

```text
"AppArmor profile exists"
```

is not equivalent to:

```text
"AppArmor profile is loaded and enforcing."
```

---

# 82. Documentation vs Implementation

This document defines the target security architecture.

It does not mean:

```text
SELinux is already enforcing everywhere
```

or:

```text
AppArmor is already enforcing everywhere
```

The actual state must be established through verification.

This distinction is important for an accurate portfolio.

---

# 83. Lab Implementation Strategy

The implementation should proceed host by host.

Recommended order:

```text
DNS01
   |
DNS02
   |
Ansible01
   |
Jumpbox01
```

For each host:

1. Identify OS.
2. Identify MAC framework.
3. Record current state.
4. Identify protected services.
5. Verify normal operation.
6. Review denials.
7. Correct required labels/profiles.
8. Enable desired enforcement.
9. Test services.
10. Test Ansible.
11. Document exceptions.

---

# 84. Do Not Change Multiple Hosts Simultaneously

MAC changes can create service outages.

Therefore avoid:

```text
Change DNS01
Change DNS02
Change Ansible01
Change Jumpbox01
```

all at once.

Use staged implementation.

This makes troubleshooting much easier.

---

# 85. DNS High Availability Consideration

DNS01 and DNS02 provide redundant DNS services.

MAC changes should therefore be coordinated with service availability.

Before modifying DNS01:

* verify DNS02 is operational
* verify DNS resolution
* verify required services
* maintain recovery access

After modifying DNS01:

* verify DNS service
* verify zone loading
* verify DNS queries
* verify DDNS where applicable

Then proceed to DNS02.

---

# 86. DHCP Consideration

Kea remains authoritative DHCP.

If MAC policy changes affect Kea:

* verify service state
* verify configuration access
* verify logs
* verify DHCP allocation
* verify DDNS integration if applicable

Do not modify MAC policy while simultaneously changing DHCP architecture.

---

# 87. Ansible Consideration

Ansible01 is the automation control point.

After MAC hardening on a managed host:

```bash
ansible all -m ping
```

should remain successful.

Then test the required privileged automation.

A MAC change that breaks Ansible should be investigated rather than bypassed.

---

# 88. Backup Consideration

Before enforcing a new MAC policy on a critical host:

* ensure configuration backups exist
* ensure recovery documentation exists
* ensure console/recovery access is available
* record the current security state

This aligns Phase 08 with the existing Backup & Recovery documentation.

---

# 89. Recovery Procedure — SELinux

If a legitimate service is blocked:

1. Keep recovery access available.
2. Confirm SELinux state.
3. Review service logs.
4. Review AVC denials.
5. Verify file context.
6. Correct labeling or configuration.
7. Test.
8. Keep SELinux enforcing when possible.
9. Document any policy exception.

Temporary permissive mode should only be used as a controlled diagnostic measure.

---

# 90. Recovery Procedure — AppArmor

If a legitimate service is blocked:

1. Keep recovery access available.
2. Confirm AppArmor state.
3. Review service logs.
4. Review AppArmor denials.
5. Verify profile.
6. Verify application path/configuration.
7. Make the smallest required profile change.
8. Reload the profile.
9. Test.
10. Return to enforcement.
11. Document the exception.

---

# 91. Security Baseline Matrix

| Control                  | RHEL Family             | Debian Family          |
| ------------------------ | ----------------------- | ---------------------- |
| Primary MAC              | SELinux                 | AppArmor               |
| Runtime state            | Verify                  | Verify                 |
| Desired production state | Enforcing               | Enforcing              |
| Process policy           | SELinux domain          | AppArmor profile       |
| File security metadata   | SELinux context         | Profile/path rules     |
| Denial investigation     | AVC/audit               | kernel/audit logs      |
| File labeling            | `restorecon`/`semanage` | AppArmor profile       |
| Policy exceptions        | SELinux policy          | AppArmor local profile |
| Service verification     | Required                | Required               |
| Ansible integration      | Required                | Required               |

---

# 92. Security Verification Matrix

| Check              | Command / Method                    |
| ------------------ | ----------------------------------- |
| OS                 | `cat /etc/os-release`               |
| SELinux mode       | `getenforce`                        |
| SELinux details    | `sestatus`                          |
| SELinux context    | `ls -Z`                             |
| SELinux process    | `ps -eZ`                            |
| SELinux denials    | `ausearch -m AVC -ts recent`        |
| AppArmor state     | `aa-status`                         |
| AppArmor profiles  | `/etc/apparmor.d/`                  |
| AppArmor denials   | `journalctl -k \| grep -i apparmor` |
| Service state      | `systemctl status`                  |
| Service logs       | `journalctl -u`                     |
| Ansible validation | `ansible all -m ping`               |

Commands must be selected according to the platform and installed tooling.

---

# 93. Final Verification Checklist

## Framework

* [ ] OS identified
* [ ] MAC framework identified
* [ ] Runtime state verified
* [ ] Desired enforcement state documented

## SELinux

* [ ] SELinux state checked
* [ ] Service domains reviewed
* [ ] File contexts reviewed
* [ ] AVC denials reviewed
* [ ] Required booleans reviewed
* [ ] Custom contexts documented
* [ ] No unnecessary policy modules created

## AppArmor

* [ ] AppArmor state checked
* [ ] Relevant profiles identified
* [ ] Profiles verified as enforced
* [ ] Denials reviewed
* [ ] Custom rules documented
* [ ] Vendor/local policy separation reviewed

## Services

* [ ] BIND verified
* [ ] Kea verified
* [ ] DDNS verified
* [ ] SSH verified
* [ ] Ansible verified

## Recovery

* [ ] Recovery access confirmed
* [ ] Configuration backup available
* [ ] Rollback documented
* [ ] Temporary troubleshooting state removed

---

# 94. Interview Questions

## What is SELinux?

SELinux is a Linux Mandatory Access Control framework that uses security policy to control what processes and users can access, beyond traditional UNIX permissions.

## What is AppArmor?

AppArmor is a Linux Mandatory Access Control framework that commonly confines applications through security profiles describing permitted operations and resources.

## What is the difference between DAC and MAC?

DAC primarily uses ownership and permissions controlled by users/administrators.

MAC applies centrally enforced security policy that can restrict access even when normal UNIX permissions would permit it.

## What is SELinux enforcing mode?

It means SELinux policy is actively enforced and unauthorized operations are blocked.

## What is AppArmor complain mode?

It allows policy violations to be logged without normally blocking them. It is useful for controlled profile development and troubleshooting but is not equivalent to enforcement.

---

# 95. Interview Scenario — BIND Works After Disabling SELinux

**Question:**

BIND works when SELinux is disabled. What do you do?

A senior troubleshooting approach is:

1. Restore the intended security state where safely possible.
2. Check BIND logs.
3. Check AVC denials.
4. Check file ownership and permissions.
5. Check SELinux contexts.
6. Check expected BIND policy.
7. Correct the underlying configuration or labeling.
8. Retest while keeping SELinux enforcing.

The objective is to fix the policy mismatch rather than permanently disabling MAC.

---

# 96. Interview Scenario — File Permission Looks Correct

**Question:**

The BIND zone file is owned by the correct user and has correct mode bits, but BIND cannot read it. What else do you check on RHEL?

Check:

```bash
ls -Z <zone-file>
```

Then review:

```bash
ausearch -m AVC -ts recent
```

The issue may be an incorrect SELinux context or policy restriction.

---

# 97. Interview Scenario — Ubuntu Service Failure

**Question:**

A service works with AppArmor disabled but fails when the profile is enforced. What do you investigate?

Check:

* service logs
* AppArmor profile
* AppArmor denial events
* filesystem path
* UNIX permissions
* application configuration

Then add only the required profile access.

---

# 98. Interview Scenario — Why Not Disable MAC?

A strong senior-level explanation is:

> Disabling SELinux or AppArmor removes a defense-in-depth security control. I would first determine whether the denial is caused by an incorrect file context, application path, service configuration, or legitimate policy requirement. I would then make the smallest supported policy change and keep enforcement enabled.

---

# 99. Interview Scenario — Ansible

**Question:**

Ansible connects successfully but a task fails after SELinux hardening. What do you check?

Check:

```text
SSH
  |
Ansible become
  |
UNIX permissions
  |
SELinux/AppArmor
  |
service logs
```

A successful `become` operation does not guarantee that MAC will permit the service operation.

---

# 100. Interview Scenario — Production Safety

**Question:**

How do you safely enable enforcing mode?

A safe process is:

1. Identify the OS and MAC framework.
2. Review current policy.
3. Review recent denials.
4. Verify critical service configuration.
5. Test in the lab.
6. Make a backup.
7. Ensure recovery access.
8. Enable enforcement.
9. Verify critical services.
10. Verify monitoring and automation.
11. Document the final state.

---

# 101. Senior-Level Principle

The most important MAC troubleshooting principle is:

```text
Do not ask:
"How do I make SELinux/AppArmor stop blocking this?"

Ask:
"Why is this operation being blocked, and should it actually be allowed?"
```

That distinction separates troubleshooting from security bypass.

---

# 102. Phase 08.6 Outcome

This document establishes the Linux-AIOps MAC baseline covering:

* DAC vs MAC
* SELinux
* AppArmor
* enforcement modes
* security contexts
* profiles
* BIND
* Kea
* DDNS
* SSH
* Ansible
* audit logs
* policy troubleshooting
* custom paths
* security exceptions
* recovery
* automation
* cross-platform implementation
* verification
* interview scenarios

The next Phase 08 control should build on the existing:

```text
Security baseline
      |
SSH hardening
      |
Host firewall
      |
Account / sudo
      |
SELinux / AppArmor
```

foundation rather than changing the established architecture.
