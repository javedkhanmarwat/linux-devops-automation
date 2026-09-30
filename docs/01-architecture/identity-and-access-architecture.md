# Identity and Access Architecture

## 1. Purpose

This document defines the identity, authentication, authorization, and administrative access architecture for the Linux-AIOps infrastructure.

The design separates:

* Infrastructure administration
* Automation access
* Security administration
* Application access
* Student access
* Service identities

The objective is centralized identity with role-based authorization and least privilege.

## 2. Identity Platform

FreeIPA / Identity Management provides centralized identity services for supported Linux infrastructure.

Identity01 provides:

* Identity management
* LDAP directory services
* Kerberos authentication
* Certificate Authority services
* Host enrollment
* Group and role management
* Host-based access control
* Sudo policy management

The identity platform is authoritative for infrastructure identities managed through FreeIPA.

## 3. Administrative Access Architecture

Infrastructure administration follows this model:

```text
Administrator
      |
      v
Management Network
      |
      v
Jumpbox01
      |
      v
Approved routed path
      |
      v
Managed Linux Host
      |
      +---- SSSD
      |
      +---- FreeIPA / Kerberos
      |
      +---- HBAC
      |
      +---- Sudo Policy
```

Jumpbox01 is the controlled administrative entry point.

The Jumpbox does not replace the identity service. Authentication and authorization remain enforced by the target system and centralized identity policies.

## 4. Authentication

Linux systems enrolled into FreeIPA use SSSD to integrate with centralized identity services.

The authentication relationship is:

```text
User
 |
 v
Linux Host
 |
 v
SSSD
 |
 +---- LDAP / Identity information
 |
 +---- Kerberos authentication
 |
 v
FreeIPA
```

Authentication confirms the identity of the user.

Authentication alone does not grant unrestricted access.

## 5. Authorization

Authorization determines which systems a user can access and which privileged operations they can perform.

The authorization model uses:

* FreeIPA users
* FreeIPA groups
* Host groups
* HBAC rules
* Sudo rules

The preferred model is group-based authorization rather than assigning privileges individually to users.

```text
User
 |
 v
Group Membership
 |
 +---- Host Group
 |
 +---- HBAC Policy
 |
 +---- Sudo Policy
 |
 v
Authorized Access
```

## 6. Administrative Roles

The infrastructure defines the following logical roles.

### Senior Linux Administrator

Typical responsibilities:

* Linux infrastructure administration
* Service configuration
* Troubleshooting
* Controlled privileged operations
* Infrastructure recovery

Access should be granted to the Linux systems required for the role.

Privileged access should be controlled through approved sudo policies rather than unrestricted permanent root access.

### Junior Linux Administrator

Typical responsibilities:

* Routine Linux administration
* Service checks
* Operational troubleshooting
* Approved maintenance tasks

Access should be limited to designated systems and approved administrative commands.

### DevOps Engineer

Typical responsibilities:

* Automation
* Configuration management
* Deployment operations
* CI/CD-related infrastructure
* Application infrastructure

Access should focus on automation and designated workload systems.

Unrestricted root access should not be granted unless the operational requirement explicitly justifies it.

### Security Administrator

Typical responsibilities:

* Security configuration
* Security monitoring
* Audit review
* Incident investigation
* Security tooling

Access should be granted according to the systems and security responsibilities assigned to the role.

### Student

Students are application users rather than infrastructure administrators.

The normal student path is:

```text
Student
   |
   v
Web / LMS
   |
   v
Application Authentication
   |
   v
Application Authorization
   |
   +---- Courses
   +---- Reading Material
   +---- PDFs
   +---- Lab Portal
   +---- Assigned Lab Resources
```

Students should not receive general infrastructure SSH access simply because they have an application account.

### Service Account

Service accounts represent non-human workloads.

They should:

* Have a defined owner
* Have a documented purpose
* Use least privilege
* Be restricted to required systems
* Avoid interactive administrative access
* Have credentials managed separately from human accounts

## 7. Group-Based Authorization Model

The identity architecture uses groups to represent responsibilities.

The logical group structure is:

```text
linux-admins
 |
 +---- senior-linux-admins
 +---- junior-linux-admins

devops

security-admins

students

service-accounts
```

The exact FreeIPA group names may be refined during implementation, but authorization should remain role-based.

Users should normally receive access by membership in the appropriate role group rather than through individual exceptions.

## 8. Host Groups

Host groups provide a logical method of applying access policies to classes of systems.

Example structure:

```text
linux-infrastructure
 |
 +---- dns-servers
 +---- identity-servers
 +---- automation-servers
 +---- management-servers
 +---- application-servers
```

Host groups allow HBAC and sudo policies to be applied consistently across systems.

## 9. HBAC

Host-Based Access Control determines which users or groups are allowed to authenticate to which hosts or host groups.

Conceptually:

```text
User Group
     |
     v
   HBAC
     |
     +------> Allowed Host Group
     |
     v
Authentication permitted
```

Examples:

* Senior Linux Administrators → approved infrastructure hosts
* Junior Linux Administrators → designated operational hosts
* DevOps → automation and designated application infrastructure
* Security Administrators → approved security/infrastructure systems
* Students → no general infrastructure SSH access

HBAC should use explicit allow rules.

Broad catch-all access should be avoided.

## 10. Sudo Authorization

Successful authentication does not automatically provide root privileges.

Sudo policies define which administrative commands a role may execute.

Conceptually:

```text
User
 |
 v
Role Group
 |
 v
Sudo Rule
 |
 +---- Allowed host(s)
 |
 +---- Allowed command(s)
 |
 v
Controlled privilege elevation
```

Examples of privilege boundaries may include:

* Service restart
* Log inspection
* Package maintenance
* Network diagnostics
* Configuration management

Highly privileged operations should be restricted to roles that require them.

## 11. SSH Access

SSH is the primary administrative protocol for Linux infrastructure.

The intended model is:

```text
Administrator
      |
      v
Jumpbox01
      |
      v
SSH
      |
      v
Target Linux Host
      |
      v
FreeIPA / SSSD authorization
```

SSH access should progressively use:

* Key-based authentication
* Centralized identity
* Restricted administrative paths
* Host-based authorization
* Controlled sudo
* Security logging

Password-based SSH should not remain the preferred long-term administrative method.

## 12. Jumpbox Security Model

Jumpbox01 is a security boundary for infrastructure administration.

The Jumpbox should eventually enforce:

* SSH key-based administrator access
* Centralized identity where appropriate
* Restricted administrative source networks
* Least-privilege sudo
* Host firewall controls
* Security logging
* Session/audit visibility where required
* Removal or restriction of unnecessary services

The Jumpbox should not become a general-purpose workstation or unrestricted shared account environment.

## 13. Infrastructure Administration vs Application Access

These two access models must remain separate.

### Infrastructure

```text
Administrator
   |
   v
Jumpbox01
   |
   v
SSH
   |
   v
Linux Host
   |
   v
FreeIPA authorization
```

### Application

```text
Student/User
   |
   v
Web / LMS
   |
   v
Application authentication
   |
   v
Application RBAC
   |
   v
Course / Lab resources
```

A successful application login must not provide infrastructure-level access.

## 14. Identity Lifecycle

Identity management should follow a controlled lifecycle:

```text
Request
  |
  v
Approval
  |
  v
Account Creation
  |
  v
Group Assignment
  |
  v
Host / Application Authorization
  |
  v
Periodic Review
  |
  v
Disable / Remove
```

Changes to privileged roles should be reviewed and auditable.

When a user changes role, group membership and associated access policies must be reviewed.

When an account is no longer required, access should be disabled promptly.

## 15. Access Review

Privileged access should be reviewed periodically.

Reviews should cover:

* Active accounts
* Group membership
* Privileged groups
* HBAC rules
* Sudo rules
* Service accounts
* Disabled accounts
* Host enrollment
* Administrative access paths

The objective is to ensure that access remains aligned with current responsibilities.

## 16. Identity Service Dependencies

Linux authentication depends on several infrastructure services:

```text
Network
   |
   v
DNS
   |
   v
NTP / Time Synchronization
   |
   v
Kerberos / LDAP
   |
   v
SSSD
   |
   v
Authentication / Authorization
```

Correct DNS and time synchronization are especially important for Kerberos authentication.

Identity recovery therefore depends on the availability or restoration of:

1. Network connectivity
2. DNS
3. Time synchronization
4. FreeIPA services
5. Certificates
6. SSSD configuration on enrolled clients

## 17. Recovery Considerations

Identity recovery must protect both the directory data and the Certificate Authority.

Recovery planning should include:

* FreeIPA configuration backup
* Directory data protection
* Certificate Authority backup
* Recovery credentials
* Host enrollment procedures
* Client re-enrollment procedures
* DNS dependency verification
* NTP dependency verification
* Kerberos verification
* SSSD verification

A restored identity service should not be considered operational until authentication and authorization have been tested from an enrolled client.

Minimum verification should include:

```text
DNS resolution
     |
     v
NTP synchronization
     |
     v
Kerberos authentication
     |
     v
LDAP/SSSD identity lookup
     |
     v
HBAC authorization
     |
     v
Sudo authorization
```

Detailed FreeIPA backup and restoration procedures belong in the backup/recovery and disaster-recovery documentation.

## 18. Security Principles

The identity architecture follows these principles:

* Centralize identity where practical.
* Separate authentication from authorization.
* Use role-based groups.
* Apply least privilege.
* Use explicit HBAC policies.
* Use controlled sudo policies.
* Separate human and service identities.
* Avoid shared administrative accounts.
* Avoid permanent unrestricted root access.
* Restrict infrastructure administration to controlled paths.
* Log and review privileged activity.
* Review access periodically.
* Protect identity and CA backups.

## 19. Implementation Boundary

The architecture defines the intended identity and authorization model.

The implementation phase will establish and verify:

1. FreeIPA groups
2. Role-based users
3. Host groups
4. HBAC policies
5. Sudo policies
6. Linux client enrollment
7. Administrative SSH access
8. Privilege boundaries
9. Access-denied testing
10. Recovery procedures

Each control will be implemented, verified, documented, and then incorporated into the operational runbooks.
