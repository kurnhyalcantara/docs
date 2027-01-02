# Product Requirements Document
## Authority Module — Cash Management Platform (Corporate Banking)

**Document Version:** 0.7.0
**Classification:** Internal — Confidential
**Status:** Draft for Review
**Date:** 2027-01-02
**Related Documents:** `platform-conventions_en.md` (Backend Platform Conventions), `corporate-module-prd_en.md` (Corporate Module PRD), `identity-module-prd_en.md` (Identity Module PRD), `authentication-module-prd_en.md` (Authentication Module PRD), `workflow-module-prd_en.md` (Workflow Module PRD), `bank-administration-portal-prd_en.md` (Bank Administration Portal PRD)

---

# Table of Contents

1. Executive Summary
2. Business Capability Analysis
3. Domain Discovery
4. Ubiquitous Language
5. Bounded Context
6. Context Map
7. Domain Model
8. Functional Requirements
9. User Stories & Acceptance Criteria
10. Architecture
11. REST API Design and Internal Contracts
12. Database Design
13. Domain Events
14. State Machines
15. Sequence Diagrams
16. Security Design
17. Non-Functional Requirements
18. Risks
19. Future Enhancements
20. Decision Status and Open Questions

---

# 1. Executive Summary

The Authority Module is the single source of truth for **what each user may do**: their roles, the permissions those roles give, their transaction limits, and the accounts they may use. Other modules ask Authority before carrying out a sensitive action.

This document is the second of three PRDs: Corporate, Authority, and Product License. Earlier versions of the Identity and Authentication PRDs called this context "Authorization".

## Background and Problem

Identity, Workflow, and Corporate already require `CheckPermission`, but no module answers it. Tokens carry `roles`, but their source has not been set. Per-user limits also have no owner (OQ-05 of the Workflow PRD). Without Authority, no maker-signer action can run, because every module refuses an action when permissions cannot be checked.

## Solution Principles

- **No role means no permission** — a new user can do nothing until authority is granted
- **Nobody changes their own authority** — the submitter, the approver, and the subject are three different people
- **Revocation takes effect immediately** — permission decisions are not cached by callers
- **Decisions without synchronous dependencies** — Authority answers from its own data, so an outage in another module does not stop permission checks

## Scope Boundary

This module does **not** create, deactivate, or store user profiles; verify logins; decide who approves which transaction; register accounts; grant products; or count limit usage.

## Target Users

| User | Need |
|---|---|
| Corporate Admin | Submit roles, limits, and accounts for their corporate's users |
| Corporate SysAdmin | Review and decide those requests |
| Bank Administrator | Manage bank admins' authority and help corporates that have lost their admins |
| Corporate User | Know what they may do |
| Other services | Fast, up-to-date permission answers |

## Key Outcomes

| Outcome | Measure |
|---|---|
| No authority changes without dual control | 100% of human changes have a distinct maker, signer, and subject |
| Revoked rights cannot be used | 0 permissions granted after a revocation is committed |
| Every corporate stays manageable | Every corporate that loses its maker or signer is detected and notified |

## How to Read Requirement Status

| Label | Meaning |
|---|---|
| **[C]** Confirmed | An established requirement, including contracts already written in other PRDs |
| **[A]** Assumption | A temporary assumption that lets the analysis proceed |
| **[P]** Proposed | A design proposal that may still change during review |
| **[OQ]** Open Question | A business decision not yet made; detailed in §20 |
| **[F]** Future | Not available in the MVP; detailed in §19 |

Unlabelled statements in the design sections (§7, §10–§17) are [P].

---

# 2. Business Capability Analysis

## 2.1 Capability Hierarchy

```mermaid
flowchart TB
    AM["Authority Management"]
    AM --> A["Role and Permission Catalog"]
    AM --> B["User Authority"]
    AM --> C["Change Control"]
    AM --> D["Permission Decisions"]
    AM --> E["Administrability"]
    B --> B1["Role assignment"]
    B --> B2["Per-user limits"]
    B --> B3["Per-account authority"]
    C --> C1["Dual control"]
    C --> C2["History"]
    D --> D1["Administrative permissions"]
    D --> D2["Transaction authority"]
    E --> E1["Initial roles and bootstrap"]
    E --> E2["Maker and signer monitoring"]
```

## 2.2 Classification and Priority

| Capability | Type | Stage | Reason |
|---|---|---|---|
| Permission decisions | Core | MVP | Needed by every module |
| Role assignment | Core | MVP | The basis for permission decisions |
| Per-user limits | Core | MVP | Bounds risk per person |
| Per-account authority | Core | MVP, once Account Management is available | Account data comes from there |
| Change submission and approval | Supporting | MVP | Required for dual control |
| Initial roles and bootstrap | Supporting | MVP | Without it no first admin has permissions |
| Role and permission catalog | Supporting | MVP (read-only) | Predefined roles are enough for existing flows |
| History | Generic | MVP | Audit need |
| Corporate-defined roles | Supporting | Future (F-001) | No need beyond the predefined roles yet |
| Temporary authority and delegation | Supporting | Future (F-002) | No validity rules yet |

## 2.3 Evaluation of Capabilities in the Brief

The brief places several user capabilities in Authority. This is the evaluation:

| Capability in the brief | Decision | Owner |
|---|---|---|
| User registration, invitation, activation, suspension, termination, and profile | Outside [C] | Identity |
| Roles, assignment, and revocation | Inside | Authority |
| Function-based authority | Inside, through permissions | Authority |
| Account-based authority | Inside [C] | Authority; accounts belong to Account Management |
| Per-user limits | Inside | Authority; enforced by Transaction |
| Corporate limits | Outside [C] | Corporate |
| Maker, Checker, Signer authority | Permission inside; assignment outside [C] | Authority and Workflow |
| User Admin and User SysAdmin | Two roles: `corporate_admin` and `corporate_sysadmin` [C] | Authority |

---

# 3. Domain Discovery

## 3.1 Identified Actors

| Actor | Type | Interaction |
|---|---|---|
| Corporate Admin | Human | Corporate Portal. Submits authority changes |
| Corporate SysAdmin | Human | Corporate Portal. Approves or rejects |
| Bank Administrator | Human | Bank Administration Portal. Maker or signer for bank admins and corporate assistance |
| Corporate User | Human | Views their own authority |
| Identity Module | System | Checks permissions; emits the identity lifecycle |
| Corporate Module | System | Checks permissions; requests initial roles; emits corporate status |
| Workflow Module | System | Checks permissions, one by one and in bulk |
| Transaction Module | System | Checks transaction authority |
| Authentication Module | System | Fetches role names for tokens |
| Account Management | System (later) | Emits registered and removed accounts |
| Notification Module, Audit Module | System | Event subscribers |
| Scheduler | Internal system | Marks expired requests |

## 3.2 Business Processes

| Process | Start | Steps | End |
|---|---|---|---|
| Granting authority | A new user is created in Identity | Submit roles, limits, accounts → review → approve | The user can work within their authority |
| Changing or revoking | Change of duties | Submit the new state → review differences → approve | The next check uses the new state |
| Initial roles | Corporate onboarding is approved | Corporate requests → Authority checks and assigns | The corporate has a maker and a signer |
| Automatic revocation | An identity or account is no longer valid | Receive event → revoke | The authority cannot be used |
| Permission check | Another module is about to act | Ask → answer with a reason | The action runs or is refused |

## 3.3 Discovered Commands and Events

| Command | Actor | Resulting event |
|---|---|---|
| `SubmitAuthorityChange` | Corporate Admin; Bank Administrator (maker) | `AuthorityChangeSubmitted` |
| `ApproveAuthorityChange` | Corporate SysAdmin; Bank Administrator (signer) | `AuthorityChangeApproved`, `UserAuthorityChanged` |
| `RejectAuthorityChange` | Corporate SysAdmin; Bank Administrator (signer) | `AuthorityChangeRejected` |
| `CancelAuthorityChange` | The submitting maker | `AuthorityChangeCancelled` |
| `AssignInitialRoles` | Corporate Module | `UserAuthorityChanged` |
| `BootstrapBankRoles` | Operations staff, through an in-container command | `BankRolesBootstrapped`, `UserAuthorityChanged` |
| `RevokeForIdentity`, `RevokeForAccount` | System, from events | `UserAuthorityChanged` |

The brief's candidates `UserAuthorityAssigned` and `UserAuthorityRevoked` are merged into `UserAuthorityChanged`, because one approval can add and revoke at the same time.

## 3.4 Domain Classification

| Domain | Type | Reason |
|---|---|---|
| Authority Management | Supporting | Maker, signer, limit, and account rules are specific to banking, but not the main reason customers choose the platform |
| RBAC mechanics | Generic | A common pattern: roles, permissions, assignments |
| Audit and notification | Generic | Served by other modules |

---

# 4. Ubiquitous Language

| Term | Definition | Context and relationships | Do not confuse with |
|---|---|---|---|
| **Permission (Permission)** | The right to perform one action, e.g. `identity.request.sign` | Named by the module that owns the action | An assignment in Workflow |
| **Role (Role)** | A named set of permissions, e.g. `corporate_admin` | A user can hold several roles | The principal type in Identity |
| **Authority (Authority)** | All of one user's rights: roles, limits, and accounts | Modelled as `UserAuthority` | A corporate's entitlement |
| **Permission Scope** | Which corporate can be reached: `OWN_CORPORATE`, `ANY_CORPORATE`, or `BANK` | Checked on every decision | Amount limits |
| **User Limit** | Per-transaction and per-day amount caps for one user | Applies together with the corporate limit; the smaller wins | Corporate limits (Corporate) and matrix ranges (Workflow) |
| **Account Authority** | One user's right over one account: `VIEW` or `TRANSACT` | `TRANSACT` includes `VIEW` | Account registration in Account Management |
| **Transaction Authority** | The combination of permission, limit, and account for one transaction | Asked by Transaction in one call | Maker/Checker/Signer assignment in Workflow |
| **Coverage** | The state of a scope that has a maker and a different signer | Scope: one corporate, or the bank realm | The minimum two admins rule in Identity |
| **Subject** | The user whose authority is changed | Cannot be that request's maker or signer | The caller |
| **Bank-assisted** | A corporate authority change carried out by the bank on the basis of an official letter | The same pattern as in the Identity PRD | The bank bootstrap |

## 4.1 Actor Terms That Are Easily Confused

| Term | Principal type in Identity | Role in Authority | Note |
|---|---|---|---|
| Corporate User | `CORPORATE_USER` | `payment_*` | Performs transactions |
| Corporate Admin | `CORPORATE_ADMIN` | `corporate_admin` | Administrative maker |
| Corporate SysAdmin | `CORPORATE_ADMIN` | `corporate_sysadmin` | Administrative signer |
| Maker (transaction) | `CORPORATE_USER` | `payment_maker` | Creates transactions; must also be assigned in Workflow |
| Checker | `CORPORATE_USER` | `payment_checker` | Checks; must also be assigned in Workflow |
| Signer (transaction) | `CORPORATE_USER` | `payment_signer` | Final approval; must also be assigned in Workflow |

Company, Product, License, and Entitlement follow §4 of the Corporate PRD. A license decides what a corporate may use; authority decides who inside it may use it.

---

# 5. Bounded Context

## 5.1 Authority Bounded Context: Definition

**Business responsibility:** set and answer what each user may do.

**Microservice candidate:** one service, Authority Service, with one database.

| Aspect | Content |
|---|---|
| Owned aggregates | `UserAuthority`, `AuthorityChangeRequest`, `Role` (read-only) |
| Exposed capabilities | Permission decisions (gRPC); authority management (REST); changes (events) |
| Key invariants | BR-AZ-001, BR-AZ-002, BR-AZ-004, BR-AZ-006 |
| Dependencies | Events from Identity, Corporate, and Account Management; no outgoing synchronous calls |

## 5.2 Inside and Outside the Context

| Concern | Position | Reason |
|---|---|---|
| Roles, permissions, and their assignment | Inside | The core of the context |
| User limits and account authority | Inside | Granted and revoked together with a person's roles |
| Dual control of authority changes | Inside [C] | Must be atomic with the change |
| User data and status | Outside | Belongs to Identity; Authority keeps a minimal projection |
| Who approves which transaction | Outside [C] | Approval policy belongs to Workflow |
| Limit usage | Outside | Only Transaction knows it |
| Account registration | Outside [C] | Belongs to Account Management |
| Licensed products | Outside | A corporate's right, not a person's |

## 5.3 Boundary Justification

**Why Role Management is not separate.** A role has no use without assignments, and both are read together on every decision. Splitting them adds a network call on the most used path.

**Why separate from Identity.** A person can change duties without changing identity. Login resolution must also not stop because permission checks are disrupted.

**Why separate from Workflow.** A permission answers "may be a Signer"; an assignment answers "Signer for which rule". Both are required [C] and change at different times.

---

# 6. Context Map

## 6.1 Relationship Overview

```mermaid
flowchart TB
    BFF["Corporate Portal BFF<br/>Bank Administration Portal BFF"]
    GW["API Gateway (Kong)"]
    AZ["Authority Module<br/>(OHS / PL)"]
    ID["Identity Module"]
    CO["Corporate Module"]
    WF["Workflow Module"]
    TX["Transaction Module"]
    AU["Authentication Module"]
    AC["Account Management<br/>(later)"]
    NA["Notification, Audit"]

    BFF -->|REST| GW
    GW -->|REST + X-Authenticated-User| AZ
    ID -->|"gRPC: check permission, last maker/signer"| AZ
    CO -->|"gRPC: check permission, initial roles"| AZ
    WF -->|"gRPC: check permission"| AZ
    TX -->|"gRPC: transaction authority"| AZ
    AU -->|"gRPC: GetRoles, CheckPermission"| AZ
    ID -->|"identity events"| AZ
    CO -->|"corporate status events"| AZ
    AC -.->|"account events"| AZ
    AZ -->|"all integration events"| NA
```

## 6.2 Context Relationships in Detail

### Authority → Identity, Corporate, Workflow (permission decisions)
**Relationship:** Customer/Supplier, Authority is Upstream, offered as an Open Host Service [C].
**Synchronous:** `CheckPermission` [C]; `CheckPermissions` for Workflow [P].
**Consistency:** strong; callers do not cache the result [C].
**When Authority is unavailable:** callers refuse the action (fail secure) [C].

### Authority → Transaction
**Relationship:** Customer/Supplier, Authority is Upstream.
**Synchronous [P]:** `CheckTransactionAuthority`, combining permission, limit, and account in one answer.

### Authority → Authentication
**Relationship:** Customer/Supplier, Authority is Upstream.
**Synchronous [P]:** `GetRoles` when an Access Token is issued or refreshed. On failure the token is issued with empty `roles`: the user stays logged in, but the coarse filter closes admin endpoints until the token is refreshed.
`CheckPermission` is called before a `client_secret` is issued (`auth.client_secret.issue`) and before account security actions by Bank Administrators (`auth.admin.read`, `auth.session.revoke`, `auth.password.force_change`, `auth.account.unlock`).

### Identity → Authority
**Relationship:** Identity is Upstream [C]; Authority uses an Anti-Corruption Layer.
**Asynchronous:** `IdentityCreated`, `IdentityDeactivated`, `IdentityAnonymized` [C]; `IdentitySuspended`, `IdentityReactivated`, `BreakGlassBootstrapExecuted` [P].
**Synchronous [P]:** Identity calls `CheckAdminRemoval` before an admin is suspended or deactivated (FR-ASG-006).

### Corporate → Authority
**Relationship:** two-way, per §6.2 of the Corporate PRD.
**Asynchronous [P]:** `CorporateRegistered`, `CorporateSuspended`, `CorporateReactivated`, `CorporateClosed`. **Synchronous [P]:** Corporate calls `AssignInitialRoles`.

### Account Management → Authority
**Relationship:** Account Management is Upstream [C]; the module does not exist yet.
**Asynchronous [P]:** `AccountRegistered`, `AccountDeregistered`. The minimum need is in §11.6.

### Authority → Notification, Audit
**Relationship:** Published Language. A consumer failure does not undo an authority change.

There is no Partnership or Shared Kernel relationship.

---

# 7. Domain Model

## 7.1 Class Diagram

```mermaid
classDiagram
    class UserAuthority {
        <<Aggregate Root>>
        IdentityId identityId
        long version
        replaceWith(AuthorityContent)
        revokeAll(cause)
        revokeAccount(accountId)
        can(Permission, scope)
        limitFor(type, currency)
    }
    class RoleAssignment {
        <<Entity>>
        RoleCode role
        Instant assignedAt
    }
    class UserLimit {
        <<Value Object>>
        TransactionType type
        Currency currency
        Money perTransaction
        Money daily
    }
    class AccountAuthority {
        <<Value Object>>
        AccountId accountId
        AccessLevel level
    }
    class Role {
        <<Aggregate Root>>
        RoleCode code
        PrincipalType principalType
        AdminFunction adminFunction
    }
    class Permission {
        <<Value Object>>
        PermissionCode code
        PermissionScope scope
    }
    class AuthorityChangeRequest {
        <<Aggregate Root>>
        RequestId id
        IdentityId subjectId
        ScopeKey scope
        AuthorityContent proposed
        long baseVersion
        ContentDigest digest
        RequestStatus status
        IdentityId makerId
        IdentityId signerId
        approve()
        reject()
        cancel()
        expire()
    }
    class AuthorityScope {
        <<Entity>>
        ScopeKey key
        CoverageStatus coverage
    }
    UserAuthority "1" *-- "0..*" RoleAssignment
    UserAuthority "1" *-- "0..*" UserLimit
    UserAuthority "1" *-- "0..*" AccountAuthority
    Role "1" *-- "1..*" Permission
    RoleAssignment ..> Role : roleCode
    AuthorityChangeRequest ..> UserAuthority : subjectId
    AuthorityChangeRequest ..> AuthorityScope : scope
```

## 7.2 Aggregate

### UserAuthority
**Consistency boundary:** all of one user's authority, replaced as a whole under one `version`.
**Invariants:** roles match the principal type; never both an administrative maker and signer role; limits and accounts only for `CORPORATE_USER`; the per-transaction limit does not exceed the daily limit; accounts belong to the same corporate.
**Why one aggregate:** the signer must see and approve the combination. A role without its limit, or a limit without its role, does not show the full risk.

### AuthorityChangeRequest
**Consistency boundary:** one request and its decision.
**Invariants:** maker, signer, and subject differ; only `PENDING` can be decided; content does not change after submission.

### Role
**Consistency boundary:** one role and its permissions. Changed through releases, not through the application.

`AuthorityScope` stores the coverage status of one corporate or the bank realm. Its row is locked during approval, so two concurrent approvals cannot remove the last maker and signer together.

## 7.3 Value Object

| Value Object | Rules |
|---|---|
| `AuthorityContent` | Roles, limits, and accounts as one complete content |
| `PermissionCode` | `<module>.<object>.<action>` |
| `PermissionScope` | `OWN_CORPORATE`, `ANY_CORPORATE`, `BANK` |
| `AdminFunction` | `MAKER`, `SIGNER`, or `NONE`; a user holds at most one function (BR-AZ-017) |
| `AccessLevel` | `VIEW`, `TRANSACT` |
| `ScopeKey` | `corporate_id` or `BANK` |
| `ContentDigest` | SHA-256 of the canonical serialization (RFC 8785) of the `request_id` and request content |

## 7.4 Domain Services and Repositories

| Name | Type | Responsibility |
|---|---|---|
| `PermissionEvaluator` | Domain Service | Decides permissions from roles, scope, and user status |
| `TransactionAuthorityEvaluator` | Domain Service | Combines permission, limit, and account |
| `CoveragePolicy` | Domain Service | Computes whether a scope still has a maker and a different signer |
| `UserAuthorityRepository` | Port | Fetch and save with a `version` check |
| `ChangeRequestRepository` | Port | Save, lock, and search requests |
| `RoleRepository`, `ScopeRepository` | Port | Read the role catalog; lock and update scopes |
| `ProjectionRepository` | Port | Identity, corporate, and account projections from events |

---

# 8. Functional Requirements

Priority: **Must** is required for the MVP, **Should** is expected in the MVP, **Could** may be deferred. Needs outside the MVP are in §19.

"The request flow" below means FR-CHG-001 to FR-CHG-006. "An authorized admin" means a Corporate Admin for their own corporate, or a Bank Administrator for the bank realm and bank-assisted cases.

## 8.1 Role and Permission Catalog

### FR-ROL-001: Predefined Role Catalog
**Priority:** Must · **Stage:** MVP · **Actor:** An authorized admin  
**Description:** Provides the list of roles with their permissions, principal type, and scope (§11.1).  
**Business rules:** BR-AZ-003, BR-AZ-015 · **User story:** US-AZ-001  
**Preconditions:** Permission `authority.user.read` or `authority.admin.read`.  
**Main flow:**
1. The admin opens the role list.
2. The system shows the roles for their scope with an explanation of the permissions.

**Alternative flow:** Corporate admins do not see bank roles.  
**Exception flow:** —  
**Postconditions:** No data changes. Role content changes only through releases.

### FR-ROL-002: Viewing User Authority
**Priority:** Must · **Stage:** MVP · **Actor:** An authorized admin  
**Description:** Shows users with their roles, limits, accounts, and open request.  
**Business rules:** BR-AZ-011 · **User story:** US-AZ-015  
**Preconditions:** Permission `authority.user.read` (corporate) or `authority.admin.read` (bank).  
**Main flow:**
1. The admin selects a user or filters by role.
2. The system shows the authority in effect.

**Alternative flow:** Users without authority are marked `NO_AUTHORITY`. The BFF gets user names from Identity.  
**Exception flow:** The user does not exist or belongs to another corporate → `ERR-AZ-001`.  
**Postconditions:** No data changes.

### FR-ROL-003: Viewing My Own Authority
**Priority:** Must · **Stage:** MVP · **Actor:** All users  
**Description:** Every user, including Bank Administrators, can see their own roles, permissions, limits, and accounts. Portals use these permissions to show menus.  
**Business rules:** BR-AZ-011 · **User story:** US-AZ-015  
**Preconditions:** The user is logged in.  
**Main flow:**
1. The user opens the authority page.
2. The system reads the identity from the token context.

**Alternative flow:** —  
**Exception flow:** —  
**Postconditions:** No data changes.

## 8.2 Authority Assignment

### FR-ASG-001: Changing a User's Authority
**Priority:** Must · **Stage:** MVP · **Actor:** An authorized admin (maker)  
**Description:** Sets one user's roles, limits, and accounts as one complete state. Revoking means sending a state without that right.  
**Business rules:** BR-AZ-001, BR-AZ-002, BR-AZ-003, BR-AZ-004, BR-AZ-017 · **User story:** US-AZ-001, US-AZ-003  
**Preconditions:** The user is not deactivated; the maker is not that user.  
**Main flow:**
1. The maker selects a user and composes the new state.
2. The system validates role eligibility, limits, accounts, and coverage.
3. The request flow runs.
4. After approval, the state is replaced and `UserAuthorityChanged` is emitted.

**Alternative flow:** An empty state revokes all authority.  
**Exception flow:** Role does not match → `ERR-AZ-002`; both administrative maker and signer roles → `ERR-AZ-011`; user deactivated → `ERR-AZ-007`; no difference → `ERR-AZ-008`; the maker is the subject → `ERR-ACR-003`.  
**Postconditions:** The next permission check uses the new state.

### FR-ASG-002: Assigning Initial Roles
**Priority:** Must · **Stage:** MVP · **Actor:** Corporate Module  
**Description:** Applies initial admin roles at Corporate's request during onboarding. Dual control has already happened in Corporate [C].  
**Business rules:** BR-AZ-003, BR-AZ-004, BR-AZ-012, BR-AZ-017 · **User story:** US-AZ-004  
**Preconditions:** The corporate has never received initial roles; the caller is Corporate.  
**Main flow:**
1. Corporate calls `AssignInitialRoles`.
2. The system verifies that each identity is a `CORPORATE_ADMIN`, active, and belongs to that corporate.
3. The system accepts only `corporate_admin` and `corporate_sysadmin`.
4. All roles are applied in one transaction.

**Alternative flow:** The same `onboarding_id` and content are sent again → the same success result. `IdentityCreated` not received yet → `ERR-AZ-010`, retryable.  
**Exception flow:** The corporate already received initial roles from another onboarding → `ERR-AZ-009`; one admin receives both roles → `ERR-AZ-011`; the composition does not meet coverage → `ERR-AZ-006`.  
**Postconditions:** The corporate is `COVERED`.

### FR-ASG-003: Bank Assistance
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (maker, signer)  
**Description:** The bank changes the authority of users in a corporate that cannot manage itself, on the basis of an official letter.  
**Business rules:** BR-AZ-001, BR-AZ-002, BR-AZ-013 · **User story:** US-AZ-005  
**Preconditions:** Bank permissions with `ANY_CORPORATE` scope.  
**Main flow:**
1. The maker enters the letter number and the new state.
2. The request flow is run by two Bank Administrators.
3. The corporate's active admins are notified.

**Alternative flow:** —  
**Exception flow:** Without a letter number → `ERR-ACR-011`.  
**Postconditions:** History marks the change as bank-assisted.

### FR-ASG-004: Bank Role Bootstrap
**Priority:** Must · **Stage:** MVP · **Actor:** Operations staff  
**Description:** Gives roles to the first bank admins, completing Identity's break-glass procedure (FR-BANK-004 of the Identity PRD).  
**Business rules:** BR-AZ-004, BR-AZ-014, BR-AZ-017 · **User story:** US-AZ-006  
**Preconditions:** The bank realm is not `COVERED`; written approval from two officers is available.  
**Main flow:**
1. Staff run the `bootstrap-bank-roles` command inside the container.
2. The system verifies that both identities are `BANK_ADMINISTRATOR` created by Identity's break-glass.
3. Staff specify who receives `bank_maker` and who receives `bank_signer`.
4. `BankRolesBootstrapped` is emitted and the security team is alerted.

**Alternative flow:** —  
**Exception flow:** The bank realm is already `COVERED` → the command refuses to run.  
**Postconditions:** The bank realm has one maker and one signer, and can then add other admins through the normal flow.

### FR-ASG-005: Automatic Revocation
**Priority:** Must · **Stage:** MVP · **Actor:** System  
**Description:** Revokes or withholds authority based on events from other modules.  
**Business rules:** BR-AZ-007, BR-AZ-008 · **User story:** US-AZ-007  
**Preconditions:** —  
**Main flow:**
1. `IdentityDeactivated` → all authority is revoked and the open request becomes `STALE`.
2. `IdentitySuspended` or `CorporateSuspended` → authority stays stored, but every check is denied.
3. `CorporateClosed` → all authority in that corporate is revoked.
4. Coverage is recomputed.

**Alternative flow:** Reactivation restores withheld rights without a new request.  
**Exception flow:** Old or repeated events are ignored.  
**Postconditions:** No rights remain for people who have left.

### FR-ASG-006: Protecting Coverage
**Priority:** Must · **Stage:** MVP · **Actor:** System  
**Description:** Prevents admins from leaving a corporate or the bank realm without a maker or signer.  
**Business rules:** BR-AZ-004, BR-AZ-005 · **User story:** US-AZ-003, US-AZ-005, US-AZ-008  
**Preconditions:** —  
**Main flow:**
1. At submission and approval, compute coverage after the change.
2. Refuse if the state changes from `COVERED` to not covered.
3. For an admin suspension or deactivation in Identity, `CheckAdminRemoval` answers `LAST_MAKER` or `LAST_SIGNER` when a `COVERED` scope would lose that function; Identity then refuses it.
4. If lost because of an event, change to `AT_RISK` and emit `AdministrativeCoverageChanged`.

**Alternative flow:** A scope already `AT_RISK` can still be repaired step by step.  
**Exception flow:** The change removes coverage → `ERR-AZ-006`.  
**Postconditions:** The bank knows which corporates need help.

## 8.3 User Limits

### FR-LIM-001: Setting User Limits
**Priority:** Must · **Stage:** MVP · **Actor:** An authorized admin (maker)  
**Description:** Sets per-transaction and daily limits per transaction type and currency, as part of FR-ASG-001.  
**Business rules:** BR-AZ-003, BR-AZ-009, BR-AZ-010, BR-AZ-018, BR-AZ-019 · **User story:** US-AZ-009  
**Preconditions:** The subject is a `CORPORATE_USER`.  
**Main flow:**
1. The maker enters limits for each transaction type the user may work on.
2. The system validates amounts and duplicates.
3. The request flow runs.

**Alternative flow:** `payment_maker` or `payment_signer` without limits: accepted with the `NO_LIMITS` warning, but actions that require a limit will be denied.  
**Exception flow:** Invalid amount or repeated pair → `ERR-AZ-004`; the subject is not a `CORPORATE_USER` → `ERR-AZ-003`.  
**Postconditions:** A user limit may exceed the corporate limit; the smaller one applies.

## 8.4 Account Authority

### FR-ACC-001: Setting Account Authority
**Priority:** Should · **Stage:** MVP · **Actor:** An authorized admin (maker)  
**Description:** Sets which accounts may be viewed or transacted on, as part of FR-ASG-001. Available once Account Management exists.  
**Business rules:** BR-AZ-003, BR-AZ-010 · **User story:** US-AZ-010  
**Preconditions:** The account has been received through `AccountRegistered`; the subject is a `CORPORATE_USER`.  
**Main flow:**
1. The maker selects accounts and access levels.
2. The system verifies that the account is active and belongs to the same corporate.
3. The request flow runs.

**Alternative flow:** —  
**Exception flow:** Unknown account or one belonging to another corporate → `ERR-AZ-005`.  
**Postconditions:** Accounts not listed cannot be used by that user.

### FR-ACC-002: Revoking When an Account Is Removed
**Priority:** Should · **Stage:** MVP · **Actor:** System  
**Description:** Removes all users' authority over an account removed in Account Management [C].  
**Business rules:** BR-AZ-008 · **User story:** US-AZ-010  
**Preconditions:** —  
**Main flow:**
1. Receive `AccountDeregistered`.
2. Mark the account inactive, so checks are denied at once.
3. Remove its authority from each user, in batches.

**Alternative flow:** —  
**Exception flow:** Repeated events are ignored.  
**Postconditions:** `UserAuthorityChanged` is emitted per user.

## 8.5 Requests and Approvals (Dual Control)

### FR-CHG-001: Submitting a Change
**Priority:** Must · **Stage:** MVP · **Actor:** An authorized admin (maker)  
**Description:** One request changes one user.  
**Business rules:** BR-AZ-001, BR-AZ-002, BR-AZ-006 · **User story:** US-AZ-001  
**Preconditions:** Permission `authority.change.submit` for the subject's scope.  
**Main flow:**
1. Check the maker's permission from Authority's own data.
2. Validate the content (FR-ASG-001).
3. Store `PENDING` with `base_version`, digest, and a 7-day validity.
4. Emit `AuthorityChangeSubmitted`.

**Alternative flow:** —  
**Exception flow:** The subject still has a request → `ERR-ACR-010`; no permission → `ERR-ACR-008`.  
**Postconditions:** The authority in effect has not changed.

### FR-CHG-002: Reviewing a Request
**Priority:** Must · **Stage:** MVP · **Actor:** An authorized admin  
**Description:** Shows differences in roles, limits, and accounts, and which permissions are gained or lost.  
**Business rules:** BR-AZ-011 · **User story:** US-AZ-002  
**Preconditions:** Read permission for the subject's scope.  
**Main flow:**
1. The signer opens the request.
2. The system shows the differences, warnings, and digest.

**Alternative flow:** Available warnings: `NO_LIMITS`, `NO_ACCOUNTS`, `LIMIT_RAISED`, and `ADMIN_ROLE_GRANTED`.  
**Exception flow:** Missing or out of scope → `ERR-ACR-001`.  
**Postconditions:** No data changes.

### FR-CHG-003: Approving a Request
**Priority:** Must · **Stage:** MVP · **Actor:** Corporate SysAdmin; Bank Administrator (signer)  
**Description:** Approval and the authority change happen in one transaction.  
**Business rules:** BR-AZ-001, BR-AZ-002, BR-AZ-004, BR-AZ-016 · **User story:** US-AZ-002  
**Preconditions:** The request is `PENDING`; permission `authority.change.approve`; an AAL2 token.  
**Main flow:**
1. Lock the request, the scope, and the subject's authority.
2. Check the signer's permission, status, validity, digest, and `base_version`.
3. Repeat content and coverage validation.
4. Replace the authority, increment `version`, write history and outbox.

**Alternative flow:** —  
**Exception flow:** The maker themselves → `ERR-ACR-002`; the signer is the subject → `ERR-ACR-003`; already decided → `ERR-ACR-004`; digest differs → `ERR-ACR-005`; expired → `ERR-ACR-006`; version changed → `ERR-ACR-007`; AAL1 → `ERR-ACR-009`; coverage lost → `ERR-AZ-006`.  
**Postconditions:** New rights and revocations apply from the next check.

### FR-CHG-004: Rejecting a Request
**Priority:** Must · **Stage:** MVP · **Actor:** Corporate SysAdmin; Bank Administrator (signer)  
**Description:** The signer rejects with a reason.  
**Business rules:** BR-AZ-001, BR-AZ-002, BR-AZ-016 · **User story:** US-AZ-014  
**Preconditions:** Same as FR-CHG-003.  
**Main flow:**
1. The signer enters a reason.
2. Status becomes `REJECTED` and the maker is notified.

**Alternative flow:** —  
**Exception flow:** No reason → `ERR-REQUEST-003`.  
**Postconditions:** The authority in effect is unchanged.

### FR-CHG-005: Cancelling a Request
**Priority:** Must · **Stage:** MVP · **Actor:** The submitting maker  
**Description:** The maker withdraws their own request.  
**Business rules:** BR-AZ-006 · **User story:** US-AZ-014  
**Preconditions:** The request is still `PENDING`.  
**Main flow:**
1. The maker chooses cancel.
2. Status becomes `CANCELLED`.

**Alternative flow:** —  
**Exception flow:** Not the maker → `ERR-ACR-001`; not `PENDING` → `ERR-ACR-004`.  
**Postconditions:** The subject can be submitted again.

### FR-CHG-006: Expiry and Staleness
**Priority:** Must · **Stage:** MVP · **Actor:** Scheduler, system  
**Description:** A request that is too old or no longer applicable cannot be approved.  
**Business rules:** BR-AZ-006 · **User story:** US-AZ-014  
**Preconditions:** The request is `PENDING`.  
**Main flow:**
1. Requests older than 7 days become `EXPIRED`.
2. The subject's authority changed or their identity was deactivated → `STALE`.

**Alternative flow:** Validity is still checked at approval.  
**Exception flow:** —  
**Postconditions:** The maker creates a new request if it is still needed.

## 8.6 Permission Decisions

### FR-DEC-001: Checking a Permission
**Priority:** Must · **Stage:** MVP · **Actor:** Identity, Corporate, Workflow  
**Description:** Answers whether one user may perform one action on one corporate or the bank realm [C].  
**Business rules:** BR-AZ-007, BR-AZ-011, BR-AZ-015 · **User story:** US-AZ-011  
**Preconditions:** The caller is registered for this RPC.  
**Main flow:**
1. Receive `identity_id`, `action`, `corporate_id`, and `attributes`.
2. Verify that the user and their corporate are active.
3. Look for the permission across all roles and check the scope.
4. Return allow or deny with a reason code.

**Alternative flow:** A denial is not an error: the RPC still succeeds with `allowed = false`. Unknown attributes are ignored and logged.  
**Exception flow:** Unknown user or permission → denied with `UNKNOWN_IDENTITY` or `UNKNOWN_PERMISSION`.  
**Postconditions:** The decision reflects committed data.

### FR-DEC-002: Checking Permissions in Bulk
**Priority:** Should · **Stage:** MVP · **Actor:** Workflow Module  
**Description:** Answers one action for many users, used by Workflow for the `PERMISSION_MISSING` warning.  
**Business rules:** BR-AZ-011 · **User story:** US-AZ-011  
**Preconditions:** At most 200 users per call [P].  
**Main flow:**
1. Receive the list of users.
2. Apply the FR-DEC-001 rules to each.

**Alternative flow:** —  
**Exception flow:** Above the maximum → `ERR-REQUEST-003`.  
**Postconditions:** The result is only for warnings, not a basis for running a transaction.

### FR-DEC-003: Checking Transaction Authority
**Priority:** Must · **Stage:** MVP · **Actor:** Transaction Module  
**Description:** Answers permission, limit, and account access for one transaction action in one call.  
**Business rules:** BR-AZ-007, BR-AZ-009, BR-AZ-010, BR-AZ-018 · **User story:** US-AZ-012  
**Preconditions:** The caller is registered for this RPC.  
**Main flow:**
1. Check the permission as in FR-DEC-001.
2. Check `TRANSACT` access to the source account.
3. For Maker and Signer, fetch the limit by transaction type and currency.
4. Return the decision, limits, and `authority_version`.

**Alternative flow:** Limits apply to Maker and Signer actions. Checker actions do not use a limit [C], BR-AZ-018.  
**Exception flow:** Denied with reason `NO_PERMISSION`, `NO_LIMIT`, `NO_ACCOUNT_ACCESS`, or `IDENTITY_NOT_ACTIVE`.  
**Postconditions:** Transaction compares the amount with the user and corporate limits, then checks the assignment in Workflow.

### FR-DEC-004: Providing Role Names for Tokens
**Priority:** Must · **Stage:** MVP · **Actor:** Authentication Module  
**Description:** Gives Authentication the list of role names for the `roles` claim.  
**Business rules:** BR-AZ-015 · **User story:** US-AZ-013  
**Preconditions:** The caller is registered for this RPC.  
**Main flow:**
1. Authentication calls `GetRoles` when issuing or refreshing a token.
2. Authority returns the role names.

**Alternative flow:** A user without authority or an API client → an empty list.  
**Exception flow:** —  
**Postconditions:** The claim is used only for coarse filtering, not for decisions [C].

## 8.7 Audit

### FR-AUD-001: Authority History
**Priority:** Must · **Stage:** MVP · **Actor:** An authorized admin  
**Description:** Records every change with its cause, maker, signer, and the before and after states.  
**Business rules:** BR-AZ-011, BR-AZ-016 · **User story:** US-AZ-015  
**Preconditions:** Read permission for the subject's scope.  
**Main flow:**
1. The admin opens a user's history.
2. The system shows the newest entries first.

**Alternative flow:** Automatic changes appear with their cause, e.g. `IDENTITY_DEACTIVATED`.  
**Exception flow:** Out of scope → `ERR-AZ-001`.  
**Postconditions:** A person's authority at a given time can be reconstructed.

## 8.8 Business Rules

| ID | Rule | Status |
|---|---|---|
| BR-AZ-001 | Every human change is submitted by one maker and approved by one different signer; it cannot be configured | [C] |
| BR-AZ-002 | A subject cannot be maker or signer for their own authority | [C] |
| BR-AZ-003 | A role can only be given to the matching principal type; a `CORPORATE_ADMIN` cannot receive transaction permissions, limits, or accounts | [C] |
| BR-AZ-004 | A `COVERED` scope has at least one holder of the maker function and one of the signer function, who are two different active people | [P] |
| BR-AZ-005 | A request must not turn a `COVERED` scope into one that is not | [P] |
| BR-AZ-006 | A subject has at most one `PENDING` request | [P] |
| BR-AZ-007 | A user who is suspended, deactivated, or whose corporate is not active is always denied | [P] |
| BR-AZ-008 | Identity deactivation, corporate closure, and account removal revoke the related authority without a request | [C] |
| BR-AZ-009 | User and corporate limits apply together; the effective cap is the smaller | [P] |
| BR-AZ-010 | No limit or no account access means denied, not unlimited | [P] |
| BR-AZ-011 | Corporate admins see and change only their own corporate's users; the corporate comes from the token | [C] |
| BR-AZ-012 | Initial roles can be assigned only once per corporate and only by Corporate | [P] |
| BR-AZ-013 | Bank-assisted changes require a letter number, and both maker and signer are Bank Administrators | [P] |
| BR-AZ-014 | The bootstrap runs only when the bank realm is not `COVERED` | [P] |
| BR-AZ-015 | Decisions use Authority's data, not the `roles` claim in the token | [C] |
| BR-AZ-016 | Approval and rejection require AAL2 | [P] |
| BR-AZ-017 | One person must not hold both administrative maker and signer roles, in a corporate or in the bank realm | [C] |
| BR-AZ-018 | User limits apply to transaction Makers and Signers, not to Checkers | [C] |
| BR-AZ-019 | The daily limit is counted across all accounts combined, per transaction type and currency | [C] |

## 8.9 Role Combinations

| Combination | Allowed? | Reason |
|---|---|---|
| `corporate_admin` + `corporate_sysadmin` | No [C] | BR-AZ-017; administrative makers and signers are different people |
| `bank_maker` + `bank_signer` | No [C] | BR-AZ-017 |
| `corporate_*` + `payment_*` | No [C] | Different principal types; the person needs two identities |
| `payment_maker` + `payment_signer` | Yes, as permissions | Workflow forbids both on the same transaction [C] |
| `payment_checker` + `payment_signer` | Yes [C] | Allowed by the Workflow PRD |
| `payment_maker` + `payment_checker` | Yes, as permissions | Maker ≠ Checker is enforced by Workflow and Transaction [C] |
| `bank_*` + `corporate_*` | No | Different realms |

---

# 9. User Stories & Acceptance Criteria

All user stories belong to the Authority bounded context.

## US-AZ-001 — Granting Authority to a New User
**As a** Corporate Admin, **I want** to set a new user's roles, limits, and accounts together, **so that** they can work according to their duties.

**Description:** The user exists in Identity and has no authority yet.  
**Requirements:** FR-ROL-001, FR-ASG-001, FR-CHG-001  
**Business rules:** BR-AZ-001, BR-AZ-002, BR-AZ-003, BR-AZ-011, BR-AZ-017  
**Dependencies:** Identity (`IdentityCreated`)

**Acceptance Criteria:**
- **Given** Budi is a `CORPORATE_USER` without authority, **When** I submit `payment_maker` with a limit of IDR 500 million per transaction, **Then** the request is `PENDING` and Budi cannot create transactions yet.
- **Given** Budi has only `payment_maker`, **When** I submit a state with only `payment_checker`, **Then** the difference shows one role added and one revoked.

**Negative scenarios:**
- Giving `payment_maker` to an admin → `ERR-AZ-002`.
- Giving `corporate_admin` and `corporate_sysadmin` to one person → `ERR-AZ-011`.
- Another corporate's user → `ERR-AZ-001`.
- Submitting for oneself → `ERR-ACR-003`.

## US-AZ-002 — Reviewing and Approving
**As a** Corporate SysAdmin, **I want** to see permission changes before approving, **so that** no excessive right slips through.

**Description:** The signer sees the effect of the change, not only role names.  
**Requirements:** FR-CHG-002, FR-CHG-003  
**Business rules:** BR-AZ-001, BR-AZ-002, BR-AZ-016  
**Dependencies:** Authentication (AAL)

**Acceptance Criteria:**
- **Given** a request raises a limit, **When** I open it, **Then** the old value, new value, and a `LIMIT_RAISED` warning are shown.
- **Given** I have AAL2 and am neither maker nor subject, **When** I approve, **Then** the authority applies from the next check.

**Negative scenarios:**
- I am the request's maker → `ERR-ACR-002`.
- I am the subject → `ERR-ACR-003`.
- The subject's authority changed since submission → `ERR-ACR-007`.

## US-AZ-003 — Revoking Authority
**As a** Corporate Admin, **I want** to revoke the rights of someone who changes duties, **so that** their old rights cannot be used.

**Description:** The identity stays active; only the authority changes.  
**Requirements:** FR-ASG-001, FR-ASG-006  
**Business rules:** BR-AZ-004, BR-AZ-005, BR-AZ-015  
**Dependencies:** —

**Acceptance Criteria:**
- **Given** the revocation of Sari's `corporate_sysadmin` is approved, **When** Sari tries to sign with an old token, **Then** `CheckPermission` answers deny.
- **Given** Sari is the only signer, **When** the revocation is submitted, **Then** the system returns `ERR-AZ-006`.
- **Given** Sari is the only signer, **When** Identity calls `CheckAdminRemoval` to deactivate them, **Then** the answer is `LAST_SIGNER` and the deactivation is refused.

**Negative scenarios:**
- Submitting the same state → `ERR-AZ-008`.

## US-AZ-004 — Receiving Initial Roles
**As a** Corporate Module, **I want** to assign initial admin roles during onboarding, **so that** a new corporate can manage itself right away.

**Description:** Called by the onboarding worker after Identity creates the admins.  
**Requirements:** FR-ASG-002  
**Business rules:** BR-AZ-003, BR-AZ-004, BR-AZ-012  
**Dependencies:** Corporate, Identity

**Acceptance Criteria:**
- **Given** both admins have been received through `IdentityCreated`, **When** `AssignInitialRoles` is called, **Then** both roles are applied together and the corporate becomes `COVERED`.
- **Given** the same call is repeated, **When** its content is identical, **Then** the same success result is returned without changes.

**Negative scenarios:**
- The `bank_maker` role is injected → `ERR-AZ-002`.
- A second onboarding for the same corporate → `ERR-AZ-009`.
- The identity is not known yet → `ERR-AZ-010` and the caller retries.

## US-AZ-005 — Helping a Corporate Without a Signer
**As a** Bank Administrator, **I want** to change a corporate admin's authority on the basis of an official letter, **so that** a corporate that has lost its signer can operate again.

**Description:** Carried out by two Bank Administrators.  
**Requirements:** FR-ASG-003, FR-ASG-006  
**Business rules:** BR-AZ-001, BR-AZ-013, BR-AZ-017  
**Dependencies:** Notification

**Acceptance Criteria:**
- **Given** a corporate is `AT_RISK` because its only signer left, and a new admin has been created in Identity, **When** the bank maker and signer give `corporate_sysadmin` to the new admin, **Then** the status returns to `COVERED` and the corporate admins are notified.

**Negative scenarios:**
- Without a letter number → `ERR-ACR-011`.
- Adding `corporate_sysadmin` to the remaining maker without revoking `corporate_admin` → `ERR-AZ-011`.

## US-AZ-006 — Setting Up the First Bank Admins
**As an** Operations officer, **I want** to give roles to the two bank admins created by break-glass, **so that** the platform can start being used.

**Description:** Not available through an API.  
**Requirements:** FR-ASG-004  
**Business rules:** BR-AZ-014, BR-AZ-017  
**Dependencies:** Identity (FR-BANK-004)

**Acceptance Criteria:**
- **Given** the bank realm has no role holders, **When** the command is run with a written approval number, **Then** one admin receives `bank_maker`, the other `bank_signer`, and an alert is sent.

**Negative scenarios:**
- The bank realm is already `COVERED` → the command refuses.

## US-AZ-007 — Rights Removed When an Employee Leaves
**As a** Compliance officer, **I want** authority to disappear automatically when an identity is deactivated, **so that** no rights are left behind.

**Description:** Triggered by Identity and Corporate events.  
**Requirements:** FR-ASG-005  
**Business rules:** BR-AZ-007, BR-AZ-008  
**Dependencies:** Identity, Corporate

**Acceptance Criteria:**
- **Given** Budi's identity is deactivated, **When** the event is received, **Then** all of Budi's authority is revoked and the open request becomes `STALE`.
- **Given** Budi's identity is only suspended, **When** Budi is reactivated, **Then** the previous authority applies again without a new request.

**Negative scenarios:**
- The same event is received twice → no second change.

## US-AZ-008 — Being Told When a Corporate Cannot Be Managed
**As a** Bank Administrator, **I want** to know which corporates have lost their maker or signer, **so that** the bank can help before they are blocked.

**Description:** The loss is caused by events that Authority cannot refuse.  
**Requirements:** FR-ASG-006  
**Business rules:** BR-AZ-004  
**Dependencies:** Notification

**Acceptance Criteria:**
- **Given** a corporate's only signer is suspended, **When** the event is received, **Then** the status becomes `AT_RISK` and the bank and remaining admins are notified.

**Negative scenarios:**
- The status does not change → no repeated notice.

## US-AZ-009 — Setting Limits per Person
**As a** Corporate Admin, **I want** to cap the amount each person can handle, **so that** one person's mistake has limited impact.

**Description:** Limits are set per transaction type and currency.  
**Requirements:** FR-LIM-001  
**Business rules:** BR-AZ-003, BR-AZ-009, BR-AZ-010, BR-AZ-019  
**Dependencies:** Transaction, Corporate

**Acceptance Criteria:**
- **Given** Budi's limit is IDR 500 million and the corporate limit is IDR 1 billion, **When** Budi creates a transaction of IDR 600 million, **Then** Transaction refuses it based on Budi's limit.
- **Given** Budi's daily limit is IDR 2 billion and Budi has sent IDR 1.5 billion from account A, **When** Budi sends IDR 600 million from account B, **Then** Transaction refuses it because usage across all accounts is combined.

**Negative scenarios:**
- A per-transaction limit above the daily limit → `ERR-AZ-004`.
- Giving a limit to an admin → `ERR-AZ-003`.

## US-AZ-010 — Managing Account Access
**As a** Corporate Admin, **I want** to decide which accounts each person may use, **so that** sensitive accounts are reached only by certain people.

**Description:** Available once Account Management exists.  
**Requirements:** FR-ACC-001, FR-ACC-002  
**Business rules:** BR-AZ-008, BR-AZ-010  
**Dependencies:** Account Management, Transaction

**Acceptance Criteria:**
- **Given** Budi has `VIEW` on the payroll account, **When** Budi tries to transact from it, **Then** it is denied with `NO_ACCOUNT_ACCESS`.
- **Given** an account is removed in Account Management, **When** the event is received, **Then** no user still has authority over it.

**Negative scenarios:**
- An account of another corporate → `ERR-AZ-005`.

## US-AZ-011 — Checking Permission Before an Action
**As a** Calling module (Identity, Corporate, Workflow), **I want** to get an up-to-date permission answer, **so that** only entitled people perform the action.

**Description:** The caller refuses the action if Authority does not answer.  
**Requirements:** FR-DEC-001, FR-DEC-002  
**Business rules:** BR-AZ-007, BR-AZ-011, BR-AZ-015  
**Dependencies:** —

**Acceptance Criteria:**
- **Given** Sari holds `corporate_sysadmin` in corporate A, **When** the `identity.request.sign` permission is checked for corporate A, **Then** the answer is allow.
- **Given** the same check for corporate B, **When** it is called, **Then** the answer is deny with `OUT_OF_SCOPE`.

**Negative scenarios:**
- A mistyped permission name → denied with `UNKNOWN_PERMISSION` and logged.

## US-AZ-012 — Checking Transaction Authority
**As a** Transaction Module, **I want** to get permission, limit, and account access in one answer, **so that** checks are consistent and fast.

**Description:** Called when creating, checking, and signing a transaction.  
**Requirements:** FR-DEC-003  
**Business rules:** BR-AZ-009, BR-AZ-010, BR-AZ-018  
**Dependencies:** Transaction, Workflow

**Acceptance Criteria:**
- **Given** the user meets all three, **When** `CheckTransactionAuthority` is called, **Then** the answer is allow with the limit and `authority_version`.
- **Given** a Checker has no limit, **When** the check action is asked, **Then** the answer is allow if permission and account access are met.

**Negative scenarios:**
- No Maker or Signer limit for that currency → denied with `NO_LIMIT`.

## US-AZ-013 — Including Roles in Tokens
**As an** Authentication Module, **I want** to fetch role names when issuing a token, **so that** the gateway can filter access early.

**Description:** Role names only, without permission details.  
**Requirements:** FR-DEC-004  
**Business rules:** BR-AZ-015  
**Dependencies:** Authentication

**Acceptance Criteria:**
- **Given** the user holds `payment_maker`, **When** a token is issued, **Then** the `roles` claim contains `payment_maker`.

**Negative scenarios:**
- Authority is unavailable → the token is issued with empty `roles`.

## US-AZ-014 — Rejecting and Cancelling
**As a** Corporate SysAdmin / Corporate Admin, **I want** to reject a mistaken proposal, or withdraw my own, **so that** wrong rights never take effect.

**Description:** Also applies to bank requests.  
**Requirements:** FR-CHG-004, FR-CHG-005, FR-CHG-006  
**Business rules:** BR-AZ-001, BR-AZ-006  
**Dependencies:** Notification

**Acceptance Criteria:**
- **Given** a `PENDING` request, **When** the signer rejects with a reason, **Then** status is `REJECTED` and the authority is unchanged.
- **Given** a request older than 7 days, **When** the signer tries to approve, **Then** the system returns `ERR-ACR-006`.

**Negative scenarios:**
- Someone else cancels → `ERR-ACR-001`.

## US-AZ-015 — Viewing Authority and Its History
**As a** Corporate Admin / Corporate User, **I want** to see the authority in effect and its history, **so that** I can explain who may do what and since when.

**Description:** Ordinary users see only their own; admins see their corporate.  
**Requirements:** FR-ROL-002, FR-ROL-003, FR-AUD-001  
**Business rules:** BR-AZ-011  
**Dependencies:** Identity (user names, through the BFF)

**Acceptance Criteria:**
- **Given** Budi's authority changed three times, **When** the admin opens the history, **Then** all three appear with maker, signer, and differences.
- **Given** I am an ordinary user, **When** I open my authority, **Then** my roles, limits, and accounts are shown.

**Negative scenarios:**
- An ordinary user opens someone else's → `ERR-ACR-008`.

## 9.1 Traceability

| Requirement | Priority | User stories | Business rules |
|---|---|---|---|
| FR-ROL-001 | Must | US-AZ-001 | BR-AZ-003, BR-AZ-015 |
| FR-ROL-002 | Must | US-AZ-015 | BR-AZ-011 |
| FR-ROL-003 | Must | US-AZ-015 | BR-AZ-011 |
| FR-ASG-001 | Must | US-AZ-001, US-AZ-003 | BR-AZ-001, BR-AZ-002, BR-AZ-003, BR-AZ-004, BR-AZ-017 |
| FR-ASG-002 | Must | US-AZ-004 | BR-AZ-003, BR-AZ-004, BR-AZ-012, BR-AZ-017 |
| FR-ASG-003 | Must | US-AZ-005 | BR-AZ-001, BR-AZ-002, BR-AZ-013 |
| FR-ASG-004 | Must | US-AZ-006 | BR-AZ-004, BR-AZ-014, BR-AZ-017 |
| FR-ASG-005 | Must | US-AZ-007 | BR-AZ-007, BR-AZ-008 |
| FR-ASG-006 | Must | US-AZ-003, US-AZ-005, US-AZ-008 | BR-AZ-004, BR-AZ-005 |
| FR-LIM-001 | Must | US-AZ-009 | BR-AZ-003, BR-AZ-009, BR-AZ-010, BR-AZ-018, BR-AZ-019 |
| FR-ACC-001 | Should | US-AZ-010 | BR-AZ-003, BR-AZ-010 |
| FR-ACC-002 | Should | US-AZ-010 | BR-AZ-008 |
| FR-CHG-001 | Must | US-AZ-001 | BR-AZ-001, BR-AZ-002, BR-AZ-006 |
| FR-CHG-002 | Must | US-AZ-002 | BR-AZ-011 |
| FR-CHG-003 | Must | US-AZ-002 | BR-AZ-001, BR-AZ-002, BR-AZ-004, BR-AZ-016 |
| FR-CHG-004 | Must | US-AZ-014 | BR-AZ-001, BR-AZ-002, BR-AZ-016 |
| FR-CHG-005 | Must | US-AZ-014 | BR-AZ-006 |
| FR-CHG-006 | Must | US-AZ-014 | BR-AZ-006 |
| FR-DEC-001 | Must | US-AZ-011 | BR-AZ-007, BR-AZ-011, BR-AZ-015 |
| FR-DEC-002 | Should | US-AZ-011 | BR-AZ-011 |
| FR-DEC-003 | Must | US-AZ-012 | BR-AZ-007, BR-AZ-009, BR-AZ-010, BR-AZ-018 |
| FR-DEC-004 | Must | US-AZ-013 | BR-AZ-015 |
| FR-AUD-001 | Must | US-AZ-015 | BR-AZ-011, BR-AZ-016 |

---

# 10. Architecture

Architecture style, technology, directory structure, and networking follow §2, §3, and §5 of the Platform Conventions. This section covers only what is specific to Authority.

## 10.1 System Context Diagram

```mermaid
flowchart LR
    CA(["Corporate Admin / SysAdmin"])
    BA(["Bank Administrator"])
    CU(["Corporate User"])
    AZ["Authority Service"]
    ASK["Modules that ask<br/>Identity, Corporate, Workflow, Transaction, Authentication"]
    SRC["Event sources<br/>Identity, Corporate, Account Management"]
    SUP["Notification, Audit"]
    CA -->|"manage authority"| AZ
    BA -->|"manage admins, help corporates"| AZ
    CU -->|"view own authority"| AZ
    ASK -->|"allowed?"| AZ
    SRC -->|event| AZ
    AZ -->|event| SUP
```

## 10.2 Container Diagram

```mermaid
flowchart TB
    CPB["Corporate Portal BFF<br/>(Next.js)"]
    BPB["Bank Administration Portal BFF<br/>(Laravel)"]
    KG["Kong"]
    subgraph AUTHZ["Authority Service"]
        API["Authority Service (Go)<br/>REST + gRPC + consumer + scheduler"]
        DB[("PostgreSQL<br/>authority")]
    end
    RD[("Redis")]
    KF{{"Kafka"}}
    CALL["Calling services"]
    CPB --> KG
    BPB --> KG
    KG -->|REST| API
    CALL -->|gRPC| API
    API --> DB
    API -->|"response catalog"| RD
    API -->|outbox relay| KF
    KF -->|"identity, corporate, account events"| API
```

There are no new infrastructure components. A separate policy engine is not used because the rules are still role and scope lookups.

## 10.3 Component Diagram

```mermaid
flowchart TB
    subgraph D["delivery"]
        H["REST handler"]
        G["gRPC handler"]
        E["event consumer"]
        S["scheduler, bootstrap command"]
    end
    subgraph U["usecase"]
        U1["requests and decisions"]
        U2["permission checks"]
        U3["synchronization and revocation"]
        U4["initial roles and bootstrap"]
    end
    subgraph M["domain"]
        M1["UserAuthority, Role"]
        M2["AuthorityChangeRequest"]
        M3["PermissionEvaluator, CoveragePolicy"]
    end
    subgraph R["repository"]
        R1["postgres"]
        R2["outbox, inbox"]
    end
    H --> U1
    G --> U2
    G --> U4
    E --> U3
    S --> U1
    S --> U4
    U1 --> M2
    U1 --> M1
    U1 --> M3
    U2 --> M3
    U3 --> M1
    U4 --> M1
    U1 --> R1
    U2 --> R1
    U3 --> R1
    U4 --> R1
    U1 --> R2
    U3 --> R2
```

## 10.4 Service Dependency Diagram

```mermaid
flowchart LR
    ID["Identity"] -->|"CheckPermission, CheckAdminRemoval"| AZ["Authority"]
    CO["Corporate"] -->|"CheckPermission, AssignInitialRoles"| AZ
    WF["Workflow"] -->|"CheckPermission, CheckPermissions"| AZ
    TX["Transaction"] -->|CheckTransactionAuthority| AZ
    AU["Authentication"] -->|"GetRoles, CheckPermission"| AZ
```

Authority sits at the end of the chain: many services call it, but it calls none synchronously. Data from other modules arrives through events and is stored as minimal projections.

## 10.5 Consistency, Failures, and Idempotency

| Need | Approach |
|---|---|
| Permission decisions | Read directly from the PostgreSQL primary; replicas and caches are not used, so revocation is immediate |
| Approval and change | One database transaction |
| Two concurrent approvals | The scope row is locked before coverage is computed |
| User and corporate status | Eventual consistency through events. During the gap, a suspended user's sessions are still revoked by Authentication |
| Repeated or late events | Inbox by `event_id`; source version or time only moves forward |
| Removing one account for many users | The account is marked inactive first, then cleaned up in batches |
| `AssignInitialRoles` repeated | Idempotency key `onboarding_id` and content digest |
| Authority unavailable | Callers refuse the action; login keeps working (§6.2) |

---

# 11. REST API Design and Internal Contracts

The response contract follows §7 of the Platform Conventions: business errors use HTTP 200 and all scalars are strings. Unless stated otherwise, these rules apply to every endpoint:

- **Header:** `Authorization: Bearer <token>` to Kong; the service receives `X-Authenticated-User`. `Content-Type: application/json` for bodies.
- **HTTP status:** 200 for success and business errors; 401 when the user context is invalid; 429 and 5xx per the Platform Conventions.
- **Common errors:** `ERR-ACR-008` and `ERR-REQUEST-*` are not repeated in the tables.

## 11.1 Roles, Permissions, and Error Codes

Permission names follow the owning module's PRD. The `transaction.payment.*` permissions are proposals until the Transaction PRD exists (A-02). The `license.*` permissions come from the Product License PRD. The `auth.*` permissions come from the Authentication PRD; bank makers and signers both hold the account security permissions so that a locked admin can be unlocked by a colleague.

| Role | Principal type | Admin function | Permissions | Scope |
|---|---|---|---|---|
| `bank_viewer` | `BANK_ADMINISTRATOR` | — | `identity.admin.read`, `corporate.admin.read`, `authority.admin.read`, `workflow.definition.read`, `license.admin.read`, `auth.admin.read` | `BANK`, `ANY_CORPORATE` |
| `bank_maker` | `BANK_ADMINISTRATOR` | `MAKER` | `bank_viewer` permissions plus `identity.request.submit`, `corporate.change.submit`, `authority.change.submit`, `workflow.definition.submit`, `license.change.submit`, `auth.session.revoke`, `auth.password.force_change`, `auth.account.unlock` | `BANK`, `ANY_CORPORATE` |
| `bank_signer` | `BANK_ADMINISTRATOR` | `SIGNER` | `bank_viewer` permissions plus `identity.request.sign`, `corporate.change.approve`, `authority.change.approve`, `workflow.definition.approve`, `license.change.approve`, `auth.session.revoke`, `auth.password.force_change`, `auth.account.unlock` | `BANK`, `ANY_CORPORATE` |
| `bank_pii_viewer` | `BANK_ADMINISTRATOR` | — | `identity.pii.reveal` | `BANK`, `ANY_CORPORATE` |
| `corporate_admin` | `CORPORATE_ADMIN` | `MAKER` | `corporate.profile.read`, `license.corporate.read`, `identity.request.submit`, `authority.user.read`, `authority.change.submit`, `workflow.definition.read`, `workflow.config.read`, `workflow.config.manage`, `workflow.config.submit`, `auth.client_secret.issue` | `OWN_CORPORATE` |
| `corporate_sysadmin` | `CORPORATE_ADMIN` | `SIGNER` | `corporate.profile.read`, `license.corporate.read`, `identity.request.sign`, `authority.user.read`, `authority.change.approve`, `workflow.definition.read`, `workflow.config.read`, `workflow.config.approve`, `auth.client_secret.issue` | `OWN_CORPORATE` |
| `payment_viewer` | `CORPORATE_USER` | — | `transaction.payment.read` | `OWN_CORPORATE` |
| `payment_maker` | `CORPORATE_USER` | — | `transaction.payment.read`, `transaction.payment.create` | `OWN_CORPORATE` |
| `payment_checker` | `CORPORATE_USER` | — | `transaction.payment.read`, `transaction.payment.check` | `OWN_CORPORATE` |
| `payment_signer` | `CORPORATE_USER` | — | `transaction.payment.read`, `transaction.payment.sign` | `OWN_CORPORATE` |

`identity.pii.reveal` is kept in its own role so bank makers and signers cannot automatically open ID numbers [P].

| Code | Meaning |
|---|---|
| `ERR-AZ-001` | User not found or outside the caller's scope |
| `ERR-AZ-002` | Role does not exist or does not match the principal type |
| `ERR-AZ-003` | Limits and accounts are only for `CORPORATE_USER` |
| `ERR-AZ-004` | Invalid limits |
| `ERR-AZ-005` | Account is unknown, inactive, or belongs to another corporate |
| `ERR-AZ-006` | The change removes a required maker or signer |
| `ERR-AZ-007` | The user has been deactivated |
| `ERR-AZ-008` | No difference from the authority in effect |
| `ERR-AZ-009` | Initial roles for this corporate have already been assigned |
| `ERR-AZ-010` | Identity not received yet (`IDENTITY_NOT_PROJECTED`); try again |
| `ERR-AZ-011` | A user must not hold both administrative maker and signer roles |
| `ERR-ACR-001` | Request not found or outside the caller's scope |
| `ERR-ACR-002` | A maker cannot decide their own request |
| `ERR-ACR-003` | The subject cannot be maker or signer |
| `ERR-ACR-004` | The request is no longer `PENDING` |
| `ERR-ACR-005` | The digest does not match the request content |
| `ERR-ACR-006` | The request has expired |
| `ERR-ACR-007` | The request is stale because the subject's authority changed |
| `ERR-ACR-008` | Not authorized |
| `ERR-ACR-009` | MFA required (AAL2) |
| `ERR-ACR-010` | The subject still has a `PENDING` request |
| `ERR-ACR-011` | Bank-assisted requires a letter number |

## 11.2 Corporate Portal API

All paths start with `/api/v1/authority`. The corporate comes from the token.

| ID | Method and path | Purpose | Permission | Specific errors |
|---|---|---|---|---|
| API-AZ-01 | `GET /me` | Own authority. Also accepts Bank Administration Portal tokens | Login only | — |
| API-AZ-02 | `GET /roles` | Roles that can be given in the corporate | `authority.user.read` | — |
| API-AZ-03 | `GET /users` | Authority list. Query: `role`, `principal_type`, `authority_status`, `page`, `page_size` (max. 100) | `authority.user.read` | — |
| API-AZ-04 | `GET /users/{identity_id}` | One user's authority | `authority.user.read` | `ERR-AZ-001` |
| API-AZ-05 | `GET /users/{identity_id}/history` | History. Query: `page`, `page_size` | `authority.user.read` | `ERR-AZ-001` |
| API-AZ-06 | `POST /change-requests` | Submit a change | `authority.change.submit` | `ERR-AZ-001..008`, `ERR-AZ-011`, `ERR-ACR-003`, `ERR-ACR-010` |
| API-AZ-07 | `GET /change-requests` | List. Query: `status`, `subject_identity_id`, `mine`, `actionable`, `page`, `page_size` | `authority.user.read` | — |
| API-AZ-08 | `GET /change-requests/{request_id}` | Differences, warnings, and digest | `authority.user.read` | `ERR-ACR-001` |
| API-AZ-09 | `POST /change-requests/{request_id}/approve` | Approve and apply | `authority.change.approve` | `ERR-ACR-001..007`, `ERR-ACR-009`, `ERR-AZ-002..007`, `ERR-AZ-011` |
| API-AZ-10 | `POST /change-requests/{request_id}/reject` | Reject. Body: `reason` | `authority.change.approve` | `ERR-ACR-001..004`, `ERR-ACR-006`, `ERR-ACR-009` |
| API-AZ-11 | `POST /change-requests/{request_id}/cancel` | Cancel. Body `{}` | `authority.change.submit` | `ERR-ACR-001`, `ERR-ACR-004` |

### API-AZ-04 — GET /api/v1/authority/users/{identity_id}
**Response 200 (`data`):**
```json
{
  "identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001",
  "principal_type": "CORPORATE_USER",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "authority_status": "EFFECTIVE",
  "roles": [ { "code": "payment_maker", "assigned_at": "2026-12-26T07:00:00Z" } ],
  "limits": [
    {
      "transaction_type": "DOMESTIC_TRANSFER",
      "currency": "IDR",
      "per_transaction": "500000000.00",
      "daily": "2000000000.00"
    }
  ],
  "accounts": [ { "account_id": "e1a2b3c4-0001-4d5e-8f60-000000000101", "access": "TRANSACT" } ],
  "open_request_id": "",
  "version": "1"
}
```

### API-AZ-06 — POST /api/v1/authority/change-requests
**Validation:** `reason` 1–500 characters; no repeated roles, limits, or accounts; positive decimal amounts with at most 2 decimals; `access` is one of `VIEW`, `TRANSACT`; `base_version` is the version the maker saw (`"0"` when there is no authority yet).
**Request:**
```json
{
  "subject_identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001",
  "base_version": "1",
  "reason": "Moved to the review team",
  "authority": {
    "roles": ["payment_checker"],
    "limits": [],
    "accounts": [ { "account_id": "e1a2b3c4-0001-4d5e-8f60-000000000101", "access": "TRANSACT" } ]
  }
}
```
**Response 200:**
```json
{
  "code": "00",
  "code_client": "00",
  "title": "Success",
  "detail": "The request was processed successfully.",
  "data": {
    "request_id": "2c8d7e60-4f1a-4b92-8d3c-6e5f4a3b2c05",
    "status": "PENDING",
    "content_digest": "sha256:9e2a5c8f1b4d7e0a3c6f9b2e5d8a1c4f7b0e3d6a9c2f5b8e1d4a7c0f3b6e9d2a",
    "expires_at": "2027-01-02T08:00:00Z"
  }
}
```
**Response 200 (error):**
```json
{
  "code": "ERR-AZ-006",
  "code_client": "06",
  "title": "Required Approver Would Be Removed",
  "detail": "The change would leave the corporate without a required maker or signer.",
  "type": "https://authority.bank.com/errors/ERR-AZ-006",
  "instance": "/api/v1/authority/change-requests",
  "trace_id": "a3f9b2c1-1234-5678-abcd-ef1234567890",
  "data": { "missing_function": "SIGNER" }
}
```

### API-AZ-08 — GET /api/v1/authority/change-requests/{request_id}
**Response 200 (`data`):**
```json
{
  "request_id": "2c8d7e60-4f1a-4b92-8d3c-6e5f4a3b2c05",
  "subject_identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001",
  "status": "PENDING",
  "bank_assisted": "false",
  "reason": "Moved to the review team",
  "maker_identity_id": "5b1e0c1a-0010-4c1e-9a10-000000000010",
  "submitted_at": "2026-12-26T08:00:00Z",
  "expires_at": "2027-01-02T08:00:00Z",
  "base_version": "1",
  "content_digest": "sha256:9e2a5c8f1b4d7e0a3c6f9b2e5d8a1c4f7b0e3d6a9c2f5b8e1d4a7c0f3b6e9d2a",
  "changes": [
    { "path": "roles.payment_checker", "change": "ADDED", "before": "", "after": "payment_checker" },
    { "path": "roles.payment_maker", "change": "REMOVED", "before": "payment_maker", "after": "" }
  ],
  "permissions_gained": ["transaction.payment.check"],
  "permissions_lost": ["transaction.payment.create"],
  "warnings": []
}
```

### API-AZ-09 — POST /api/v1/authority/change-requests/{request_id}/approve
**Request:**
```json
{ "content_digest": "sha256:9e2a5c8f1b4d7e0a3c6f9b2e5d8a1c4f7b0e3d6a9c2f5b8e1d4a7c0f3b6e9d2a" }
```
**Response 200 (`data`):**
```json
{
  "request_id": "2c8d7e60-4f1a-4b92-8d3c-6e5f4a3b2c05",
  "status": "APPROVED",
  "subject_identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001",
  "authority_version": "2",
  "applied_at": "2026-12-26T09:00:00Z"
}
```

**API-AZ-10 — Request:**
```json
{ "reason": "The limit is too high for the position" }
```

Lists return `items`, `page`, `page_size`, and `total`. API-AZ-10 and 11 return `request_id` and `status`.

### API-AZ-01 — GET /api/v1/authority/me
The identity is taken only from `X-Authenticated-User`; this endpoint has no parameters. Its content is the same as API-AZ-04 without `open_request_id`, plus `permissions`.

**Response 200 (`data`), Bank Administrator example:**
```json
{
  "identity_id": "5b1e0c1a-0021-4c1e-9a10-000000000021",
  "principal_type": "BANK_ADMINISTRATOR",
  "corporate_id": "",
  "authority_status": "EFFECTIVE",
  "roles": [ { "code": "bank_viewer", "assigned_at": "2026-12-26T07:00:00Z" } ],
  "permissions": ["auth.admin.read", "authority.admin.read", "corporate.admin.read", "identity.admin.read", "license.admin.read", "workflow.definition.read"],
  "limits": [],
  "accounts": [],
  "version": "1"
}
```
- `permissions` is the union of the permissions of every role, without duplicates and in alphabetical order.
- `permissions` is for display only. Access decisions still use `CheckPermission` (BR-AZ-015).

## 11.3 Bank Administrator API

Accepts only tokens whose `aud` is the Bank Administration Portal. All paths start with `/api/v1/authority/admin`. Bodies and responses match §11.2 except where stated.

| ID | Method and path | Difference | Permission | Specific errors |
|---|---|---|---|---|
| API-AZ-12 | `GET /roles` | All roles | `authority.admin.read` | — |
| API-AZ-13 | `GET /users` | Extra query: `corporate_id`; empty means the bank realm | `authority.admin.read` | — |
| API-AZ-14 | `GET /users/{identity_id}` and `/history` | Any user | `authority.admin.read` | `ERR-AZ-001` |
| API-AZ-15 | `GET /scopes` | Coverage status. Query: `coverage`, `page`, `page_size` | `authority.admin.read` | — |
| API-AZ-16 | `POST /change-requests` | Adds `request_letter_ref`; required when the subject is a corporate user | `authority.change.submit` | Same as API-AZ-06, `ERR-ACR-011` |
| API-AZ-17 | `GET /change-requests` and `/{request_id}` | Extra query: `corporate_id` | `authority.admin.read` | `ERR-ACR-001` |
| API-AZ-18 | `POST /change-requests/{request_id}/approve`, `/reject`, `/cancel` | Only for requests created by the bank | `authority.change.approve`, `authority.change.submit` | Same as API-AZ-09..11 |

## 11.4 Provided gRPC Contracts (`probopass.authority.v1.InternalAuthorityService`)

| RPC | Caller | Request | Response | Status |
|---|---|---|---|---|
| `CheckPermission` | Identity, Authentication, Corporate, Workflow, Product License | `identity_id`, `action`, `corporate_id` (empty for the bank realm), `attributes` | `allowed`, `reason` | [C] |
| `CheckPermissions` | Workflow | `identity_ids[]`, `action`, `corporate_id`, `attributes` | `results[]` (`identity_id`, `allowed`, `reason`) | [P] |
| `CheckTransactionAuthority` | Transaction | `identity_id`, `corporate_id`, `action`, `transaction_type`, `currency`, `account_id` | `allowed`, `reason`, `per_transaction`, `daily`, `authority_version` | [P] |
| `GetRoles` | Authentication | `identity_id` | `roles[]` | [P] |
| `CheckAdminRemoval` | Identity | `identity_id` | `allowed`, `reason` (`LAST_MAKER`, `LAST_SIGNER`) | [P] |
| `AssignInitialRoles` | Corporate | `onboarding_id`, `corporate_id`, `assignments[]` (`identity_id`, `role`), `maker_identity_id`, `signer_identity_id` | Success; errors `ERR-AZ-002`, `ERR-AZ-006`, `ERR-AZ-009`, `ERR-AZ-010`, `ERR-AZ-011` | [P] |

Denial reasons: `UNKNOWN_IDENTITY`, `IDENTITY_NOT_ACTIVE`, `CORPORATE_NOT_ACTIVE`, `UNKNOWN_PERMISSION`, `NO_PERMISSION`, `OUT_OF_SCOPE`, `NO_LIMIT`, `NO_ACCOUNT_ACCESS`. Reasons are only for the caller's logs and are not shown to users.

## 11.5 Use of `attributes`

Identity sends `request_type` and `target_principal_type`. In the MVP only one rule uses them: `target_principal_type = BANK_ADMINISTRATOR` requires `BANK` scope. Other attributes are logged for later development.

## 11.6 Required Event Contracts

| Event | Owner | Minimum data | Status |
|---|---|---|---|
| `IdentityCreated` | Identity | `identity_id`, `principal_type`, `realm`, `corporate_id` | [C], exists |
| `IdentitySuspended`, `IdentityReactivated`, `IdentityDeactivated`, `IdentityAnonymized` | Identity | `identity_id`, time of occurrence | [C], exists |
| `BreakGlassBootstrapExecuted` | Identity | Two `identity_id` values | [C], exists |
| `CorporateRegistered`, `CorporateSuspended`, `CorporateReactivated`, `CorporateClosed` | Corporate | `corporate_id`, `status`, `source_version` | [P], Corporate PRD |
| `AccountRegistered`, `AccountDeregistered` | Account Management | `account_id`, `corporate_id`, `source_version` | [P], no PRD yet |

---

# 12. Database Design

## 12.1 Design Principles

- A PostgreSQL database dedicated to the Authority Service; other modules do not access it.
- Foreign keys only within this database. Foreign keys to projection tables ensure that authority refers only to identities and accounts already received.
- Projections contain only IDs, types, and statuses; no names or contacts.
- The state in effect is stored in relational tables; old states are in the history.
- `version` for optimistic locking, and row locks at approval.

## 12.2 Data Ownership

| Data | Table |
|---|---|
| Role catalog | `roles`, `permissions`, `role_permissions` |
| User authority | `user_authorities`, `user_roles`, `user_limits`, `user_accounts` |
| Scopes and initial roles | `authority_scopes`, `initial_role_grants` |
| Requests and history | `change_requests`, `authority_history` |
| Projections | `identity_projections`, `corporate_projections`, `account_projections` |
| Outbox, inbox, response catalog | `outbox`, `processed_events`, `rc_feature`, `rc_general` (§7.4 and §9 of the Platform Conventions) |

## 12.3 Table Definitions

### roles, permissions, role_permissions
**Purpose:** the role catalog, filled by migrations and read-only for the application.

```sql
CREATE TABLE roles (
    code            VARCHAR(32) PRIMARY KEY CHECK (code ~ '^[a-z][a-z_]+$'),
    name            VARCHAR(100) NOT NULL,
    description     TEXT NOT NULL DEFAULT '',
    principal_type  VARCHAR(32) NOT NULL CHECK (principal_type IN ('BANK_ADMINISTRATOR', 'CORPORATE_ADMIN', 'CORPORATE_USER')),
    admin_function  VARCHAR(8) NOT NULL DEFAULT 'NONE' CHECK (admin_function IN ('MAKER', 'SIGNER', 'NONE')),
    UNIQUE (code, principal_type, admin_function)
);

CREATE TABLE permissions (
    code         VARCHAR(64) PRIMARY KEY CHECK (code ~ '^[a-z]+\.[a-z_]+\.[a-z_]+$'),
    description  TEXT NOT NULL DEFAULT ''
);

CREATE TABLE role_permissions (
    role_code        VARCHAR(32) NOT NULL REFERENCES roles(code),
    permission_code  VARCHAR(64) NOT NULL REFERENCES permissions(code),
    scope            VARCHAR(16) NOT NULL CHECK (scope IN ('OWN_CORPORATE', 'ANY_CORPORATE', 'BANK')),
    PRIMARY KEY (role_code, permission_code, scope)
);
```

### identity_projections, corporate_projections, account_projections
**Purpose:** statuses from other modules needed when deciding permissions. Not a source of truth.

```sql
CREATE TABLE corporate_projections (
    corporate_id    UUID PRIMARY KEY,
    status          VARCHAR(16) NOT NULL CHECK (status IN ('ACTIVE', 'SUSPENDED', 'CLOSED')),
    source_version  BIGINT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE identity_projections (
    identity_id     UUID PRIMARY KEY,
    principal_type  VARCHAR(32) NOT NULL CHECK (principal_type IN ('BANK_ADMINISTRATOR', 'CORPORATE_ADMIN', 'CORPORATE_USER', 'API_CLIENT')),
    corporate_id    UUID,                          -- NULL for the bank realm; no foreign key because events may arrive out of order
    status          VARCHAR(16) NOT NULL DEFAULT 'ACTIVE' CHECK (status IN ('ACTIVE', 'SUSPENDED', 'DEACTIVATED')),
    source_at       TIMESTAMPTZ NOT NULL,          -- occurred_at of the last applied event
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (identity_id, principal_type),
    CHECK ((principal_type = 'BANK_ADMINISTRATOR') = (corporate_id IS NULL))
);
CREATE INDEX idx_identity_corporate ON identity_projections(corporate_id, principal_type);

CREATE TABLE account_projections (
    account_id      UUID PRIMARY KEY,
    corporate_id    UUID NOT NULL,
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    source_version  BIGINT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_account_corporate ON account_projections(corporate_id);
```

### user_authorities, user_roles, user_limits, user_accounts
**Purpose:** the authority in effect. `principal_type` and `admin_function` are copied so the database refuses roles that do not match or must not be combined. **Invariants:** roles match the principal type; limits and accounts only for `CORPORATE_USER`.

```sql
CREATE TABLE user_authorities (
    identity_id     UUID PRIMARY KEY,
    principal_type  VARCHAR(32) NOT NULL CHECK (principal_type <> 'API_CLIENT'),
    version         BIGINT NOT NULL DEFAULT 1,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (identity_id, principal_type),
    FOREIGN KEY (identity_id, principal_type) REFERENCES identity_projections(identity_id, principal_type)
);

CREATE TABLE user_roles (
    identity_id     UUID NOT NULL,
    principal_type  VARCHAR(32) NOT NULL,
    role_code       VARCHAR(32) NOT NULL,
    admin_function  VARCHAR(8) NOT NULL,           -- copied from roles, kept correct by the foreign key
    assigned_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (identity_id, role_code),
    FOREIGN KEY (identity_id, principal_type) REFERENCES user_authorities(identity_id, principal_type),
    FOREIGN KEY (role_code, principal_type, admin_function) REFERENCES roles(code, principal_type, admin_function)
);
-- one administrative function per person (BR-AZ-017)
CREATE UNIQUE INDEX uq_user_admin_function ON user_roles(identity_id) WHERE admin_function <> 'NONE';
CREATE INDEX idx_user_roles_role ON user_roles(role_code);

CREATE TABLE user_limits (
    identity_id       UUID NOT NULL,
    principal_type    VARCHAR(32) NOT NULL DEFAULT 'CORPORATE_USER' CHECK (principal_type = 'CORPORATE_USER'),
    transaction_type  VARCHAR(64) NOT NULL,
    currency          CHAR(3) NOT NULL,
    per_transaction   NUMERIC(20,2) NOT NULL CHECK (per_transaction > 0),
    daily             NUMERIC(20,2) NOT NULL,
    PRIMARY KEY (identity_id, transaction_type, currency),
    FOREIGN KEY (identity_id, principal_type) REFERENCES user_authorities(identity_id, principal_type),
    CHECK (daily >= per_transaction)
);

CREATE TABLE user_accounts (
    identity_id     UUID NOT NULL,
    principal_type  VARCHAR(32) NOT NULL DEFAULT 'CORPORATE_USER' CHECK (principal_type = 'CORPORATE_USER'),
    account_id      UUID NOT NULL REFERENCES account_projections(account_id),
    access          VARCHAR(16) NOT NULL CHECK (access IN ('VIEW', 'TRANSACT')),
    PRIMARY KEY (identity_id, account_id),
    FOREIGN KEY (identity_id, principal_type) REFERENCES user_authorities(identity_id, principal_type)
);
CREATE INDEX idx_user_accounts_account ON user_accounts(account_id);
```

That the user and account belong to the same corporate is checked in the domain.

### authority_scopes, initial_role_grants
**Purpose:** the coverage status, which is also the locking point, and a record of initial roles so they are applied only once.

```sql
CREATE TABLE authority_scopes (
    scope_key     VARCHAR(36) PRIMARY KEY,          -- 'BANK' or corporate_id
    coverage      VARCHAR(16) NOT NULL DEFAULT 'NOT_READY' CHECK (coverage IN ('NOT_READY', 'COVERED', 'AT_RISK')),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE initial_role_grants (
    corporate_id        UUID PRIMARY KEY,
    onboarding_id       UUID NOT NULL UNIQUE,
    content_digest      VARCHAR(80) NOT NULL,
    maker_identity_id   UUID NOT NULL,
    signer_identity_id  UUID NOT NULL,
    granted_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    CHECK (maker_identity_id <> signer_identity_id)
);
```

### change_requests
**Purpose:** dual control requests. **Invariants:** maker, signer, and subject differ; one `PENDING` per subject; bank-assisted has a letter number.

```sql
CREATE TABLE change_requests (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_id          UUID NOT NULL REFERENCES identity_projections(identity_id),
    scope_key           VARCHAR(36) NOT NULL REFERENCES authority_scopes(scope_key),
    base_version        BIGINT NOT NULL,            -- 0 when the subject has no authority yet
    before_state        JSONB NOT NULL,
    proposed_state      JSONB NOT NULL,
    content_digest      VARCHAR(80) NOT NULL,
    reason              VARCHAR(500) NOT NULL,
    bank_assisted       BOOLEAN NOT NULL DEFAULT FALSE,
    request_letter_ref  VARCHAR(128),
    status              VARCHAR(16) NOT NULL DEFAULT 'PENDING' CHECK (status IN (
                            'PENDING', 'APPROVED', 'REJECTED', 'CANCELLED', 'EXPIRED', 'STALE')),
    maker_id            UUID NOT NULL,
    submitted_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at          TIMESTAMPTZ NOT NULL,
    signer_id           UUID,
    decided_at          TIMESTAMPTZ,
    decision_reason     VARCHAR(500),
    CHECK (maker_id <> subject_id),
    CHECK (signer_id IS NULL OR (signer_id <> maker_id AND signer_id <> subject_id)),
    CHECK (status NOT IN ('APPROVED', 'REJECTED') OR signer_id IS NOT NULL),
    CHECK (status <> 'REJECTED' OR decision_reason IS NOT NULL),
    CHECK (NOT bank_assisted OR request_letter_ref IS NOT NULL)
);
CREATE UNIQUE INDEX uq_change_pending ON change_requests(subject_id) WHERE status = 'PENDING';
CREATE INDEX idx_change_scope ON change_requests(scope_key, status, submitted_at DESC);
CREATE INDEX idx_change_expiry ON change_requests(expires_at) WHERE status = 'PENDING';
```

### authority_history
**Purpose:** an append-only trail of every authority version. `UPDATE` and `DELETE` are refused through database privileges.

```sql
CREATE TABLE authority_history (
    id            BIGSERIAL PRIMARY KEY,
    identity_id   UUID NOT NULL,
    version       BIGINT NOT NULL,
    cause         VARCHAR(32) NOT NULL CHECK (cause IN (
                      'CHANGE_REQUEST', 'ONBOARDING', 'BANK_BOOTSTRAP',
                      'IDENTITY_DEACTIVATED', 'CORPORATE_CLOSED', 'ACCOUNT_DEREGISTERED')),
    cause_ref     VARCHAR(128) NOT NULL,            -- request_id, onboarding_id, event_id, or approval number
    maker_id      UUID,
    signer_id     UUID,
    before_state  JSONB NOT NULL,
    after_state   JSONB NOT NULL,
    occurred_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (identity_id, version)
);
```

## 12.4 ERD

```mermaid
erDiagram
    roles ||--|{ role_permissions : "contains"
    permissions ||--o{ role_permissions : "referenced by"
    identity_projections ||--o| user_authorities : "has"
    user_authorities ||--o{ user_roles : "contains"
    roles ||--o{ user_roles : "granted as"
    user_authorities ||--o{ user_limits : "contains"
    user_authorities ||--o{ user_accounts : "contains"
    account_projections ||--o{ user_accounts : "referenced by"
    identity_projections ||--o{ change_requests : "subject of"
    authority_scopes ||--o{ change_requests : "scopes"
    user_authorities ||..o{ authority_history : "records"
    corporate_projections ||..o{ identity_projections : "corporate status"
    corporate_projections ||..o| initial_role_grants : "initial roles"
```

Dashed lines are logical relationships without a foreign key.

## 12.5 Cross-Service References and Data Lifecycle

- `identity_id`, `corporate_id`, and `account_id` come from their owners' events; there are no cross-database foreign keys.
- Revoked roles, limits, and accounts are deleted from the tables in effect; their trail is in `authority_history`.
- On `IdentityAnonymized` there is no personal data to erase, because Authority stores only IDs.
- The history retention period is not decided yet (OQ-03).
- Role catalog changes are migrations reviewed by Security. New permissions are added before the module that uses them.

---

# 13. Domain Events

The envelope, outbox, retries, and inbox follow §9 of the Platform Conventions with prefix `authority.`, `source_service` `authority-module`, and `event_version` `1.0`. The Kafka record key is the subject's `identity_id`, except scope events, which use `scope_key`.

## 13.1 Event List

| ID | Event | Trigger | Producer | Consumers |
|---|---|---|---|---|
| EVT-AZ-01 | `UserAuthorityChanged` | A new authority version, whatever the cause | UserAuthority | Audit, Notification |
| EVT-AZ-02 | `AdministrativeCoverageChanged` | The scope status changed | AuthorityScope | Notification, Audit |
| EVT-AZ-03 | `AuthorityChangeSubmitted` | Request created | AuthorityChangeRequest | Notification, Audit |
| EVT-AZ-04 | `AuthorityChangeApproved`, `AuthorityChangeRejected`, `AuthorityChangeCancelled`, `AuthorityChangeExpired`, `AuthorityChangeStale` | Request ended | AuthorityChangeRequest | Notification, Audit |
| EVT-AZ-05 | `BankRolesBootstrapped` | The bootstrap command was run | UserAuthority | Audit, security alerts |

Other modules must not build a copy of authority from these events to decide permissions; decisions always go through the RPCs.

## 13.2 UserAuthorityChanged
**Business Meaning:** a user's authority has changed and is in effect.

```json
{
  "identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "authority_version": 2,
  "cause": "CHANGE_REQUEST",
  "cause_ref": "2c8d7e60-4f1a-4b92-8d3c-6e5f4a3b2c05",
  "roles": ["payment_checker"],
  "roles_added": ["payment_checker"],
  "roles_removed": ["payment_maker"],
  "limits_changed": true,
  "accounts_changed": false,
  "maker_identity_id": "5b1e0c1a-0010-4c1e-9a10-000000000010",
  "signer_identity_id": "5b1e0c1a-0011-4c1e-9a10-000000000011"
}
```

## 13.3 AdministrativeCoverageChanged
**Business Meaning:** a corporate or the bank realm has lost, or regained, a maker and a different signer.

```json
{
  "scope_key": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "from": "COVERED",
  "to": "AT_RISK",
  "missing_function": "SIGNER",
  "cause": "IDENTITY_SUSPENDED"
}
```

## 13.4 AuthorityChange*
**Business Meaning:** a request awaits a decision, or its final outcome. Only `AuthorityChangeApproved` comes with `UserAuthorityChanged`.

```json
{
  "request_id": "2c8d7e60-4f1a-4b92-8d3c-6e5f4a3b2c05",
  "subject_identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "status": "APPROVED",
  "bank_assisted": false,
  "request_letter_ref": null,
  "maker_identity_id": "5b1e0c1a-0010-4c1e-9a10-000000000010",
  "signer_identity_id": "5b1e0c1a-0011-4c1e-9a10-000000000011",
  "reason": "Moved to the review team",
  "decision_reason": null
}
```

## 13.5 BankRolesBootstrapped
**Business Meaning:** bank roles were given outside the application's dual control on the basis of written approval.

```json
{
  "assignments": [
    { "identity_id": "5b1e0c1a-0021-4c1e-9a10-000000000021", "role": "bank_maker" },
    { "identity_id": "5b1e0c1a-0022-4c1e-9a10-000000000022", "role": "bank_signer" }
  ],
  "approval_ref": "SK/IT-SEC/2026/001"
}
```

## 13.6 Consumed Events

| Event | Action |
|---|---|
| `identity.IdentityCreated` | Create the identity projection; no authority yet |
| `identity.IdentitySuspended`, `identity.IdentityReactivated` | Update status; recompute coverage |
| `identity.IdentityDeactivated` | Revoke all authority; the open request becomes `STALE` |
| `identity.IdentityAnonymized` | Mark the projection `DEACTIVATED` if not already |
| `identity.BreakGlassBootstrapExecuted` | Record the two identities eligible for the bootstrap |
| `corporate.CorporateRegistered` | Create the projection and a `NOT_READY` scope |
| `corporate.CorporateSuspended`, `corporate.CorporateReactivated` | Update the projection status |
| `corporate.CorporateClosed` | Revoke the authority of all the corporate's users, in batches |
| `account.AccountRegistered`, `account.AccountDeregistered` | Add or deactivate the account projection (FR-ACC-002) |

---

# 14. State Machines

## 14.1 User Authority Lifecycle

```mermaid
stateDiagram-v2
    [*] --> NO_AUTHORITY : Identity received
    NO_AUTHORITY --> EFFECTIVE : First authority applied
    EFFECTIVE --> EFFECTIVE : Content changed
    EFFECTIVE --> NO_AUTHORITY : All content revoked
    EFFECTIVE --> WITHHELD : Identity or corporate suspended
    WITHHELD --> EFFECTIVE : Both active again
    NO_AUTHORITY --> REVOKED : Identity deactivated
    EFFECTIVE --> REVOKED : Identity deactivated
    WITHHELD --> REVOKED : Identity deactivated
    REVOKED --> [*]
```

| State | Permission check result | How it is determined |
|---|---|---|
| `NO_AUTHORITY` | Deny | No roles, limits, or accounts |
| `EFFECTIVE` | According to content | Has content; identity and corporate are active |
| `WITHHELD` | Deny | Has content, but the identity or corporate is suspended |
| `REVOKED` | Deny | Identity is `DEACTIVATED` |

The state is computed from the content and projections, not stored as a column, so it cannot contradict the data. It is not the identity status: an active user without roles is still `NO_AUTHORITY`.

**Invalid transitions:** giving authority to a `REVOKED` identity (`ERR-AZ-007`).

## 14.2 Change Request Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING : Submitted by the maker
    PENDING --> APPROVED : Approved by another signer
    PENDING --> REJECTED : Rejected by the signer
    PENDING --> CANCELLED : Cancelled by the maker
    PENDING --> EXPIRED : Older than 7 days
    PENDING --> STALE : The subject's authority changed
    APPROVED --> [*]
    REJECTED --> [*]
    CANCELLED --> [*]
    EXPIRED --> [*]
    STALE --> [*]
```

| Transition | Guard | Side effects |
|---|---|---|
| → `APPROVED` | Maker, signer, and subject differ; permission; AAL2; matching digest and version; coverage kept | Authority replaced and `UserAuthorityChanged` written in the same transaction |
| → `REJECTED` | Maker, signer, and subject differ; permission; AAL2; reason provided | Maker notified |
| → `CANCELLED` | The actor is the maker | — |
| → `EXPIRED`, `STALE` | System | Maker notified |

**Invalid transitions:** all transitions from a final status (`ERR-ACR-004`).

## 14.3 Scope Coverage Status

```mermaid
stateDiagram-v2
    [*] --> NOT_READY : Corporate registered, or bank realm created
    NOT_READY --> COVERED : Initial roles or bootstrap applied
    COVERED --> AT_RISK : Maker or signer lost through an event
    AT_RISK --> COVERED : A maker and a different signer exist again
```

| Transition | Guard | Side effects |
|---|---|---|
| → `COVERED` | Two different active people fill both functions | `AdministrativeCoverageChanged` |
| → `AT_RISK` | Not caused by a request (BR-AZ-005) | `AdministrativeCoverageChanged`; the bank and remaining admins are notified |

**Invalid transitions:** `COVERED` → `AT_RISK` through a request (`ERR-AZ-006`).

---

# 15. Sequence Diagrams

The diagrams simplify the BFF and Kong, and show the outbox relay as an arrow to Kafka. Corporate registration is in §15 of the Corporate PRD and user registration is in the Identity PRD.

## 15.1 Granting Authority to a New User

```mermaid
sequenceDiagram
    participant KF as Kafka
    actor AD as Corporate Admin
    participant GW as BFF + Kong
    participant AZ as Authority Service
    participant DB as PostgreSQL
    KF->>AZ: IdentityCreated (CORPORATE_USER)
    AZ->>DB: Create projection, state NO_AUTHORITY
    AD->>GW: Choose roles, limits, accounts
    GW->>AZ: POST /authority/change-requests
    AZ->>DB: Check maker permission and subject projection
    alt The maker is the subject
        AZ-->>AD: ERR-ACR-003
    else Role does not match
        AZ-->>AD: ERR-AZ-002
    else Valid
        AZ->>DB: Store PENDING and outbox
        AZ-->>AD: request_id
        AZ->>KF: AuthorityChangeSubmitted
    end
```

## 15.2 Approving a Change

```mermaid
sequenceDiagram
    actor SA as Corporate SysAdmin
    participant AZ as Authority Service
    participant DB as PostgreSQL
    participant KF as Kafka
    SA->>AZ: GET /change-requests/{id}
    AZ-->>SA: Differences, warnings, digest
    SA->>AZ: POST …/approve (content_digest)
    AZ->>DB: BEGIN, lock request, scope, authority
    AZ->>AZ: Check signer, AAL2, digest, version
    AZ->>AZ: Revalidate content and coverage
    alt Subject version changed
        AZ->>DB: STALE, COMMIT
        AZ-->>SA: ERR-ACR-007
    else Coverage lost
        AZ->>DB: ROLLBACK
        AZ-->>SA: ERR-AZ-006
    else Valid
        AZ->>DB: Replace authority, history, outbox, COMMIT
        AZ-->>SA: APPROVED
        AZ->>KF: AuthorityChangeApproved, UserAuthorityChanged
    end
```

## 15.3 Revocation Takes Effect Immediately

```mermaid
sequenceDiagram
    actor SG as Admin whose right was revoked
    participant ID as Identity
    participant AZ as Authority Service
    Note over AZ: Revocation of corporate_sysadmin is committed
    SG->>ID: Sign a request (old token, roles still present)
    ID->>AZ: CheckPermission(identity.request.sign)
    AZ-->>ID: allowed = false, NO_PERMISSION
    ID-->>SG: ERR-CR-007
```

## 15.4 Assigning Initial Roles

```mermaid
sequenceDiagram
    participant CO as Corporate (onboarding worker)
    participant AZ as Authority Service
    participant DB as PostgreSQL
    participant KF as Kafka
    CO->>AZ: AssignInitialRoles(onboarding_id, corporate_id, assignments)
    AZ->>DB: Look up initial_role_grants for the corporate
    alt Same onboarding_id and digest
        AZ-->>CO: Success, no change
    else Another onboarding
        AZ-->>CO: ERR-AZ-009
    else None yet
        AZ->>DB: Check identity projections
        alt Not received yet
            AZ-->>CO: ERR-AZ-010 (retryable)
        else Available and matching
            AZ->>DB: Apply all roles, scope COVERED, outbox
            AZ-->>CO: Success
            AZ->>KF: UserAuthorityChanged, AdministrativeCoverageChanged
        end
    end
```

## 15.5 Revocation Because an Identity Is Deactivated

```mermaid
sequenceDiagram
    participant ID as Identity
    participant KF as Kafka
    participant AZ as Authority Service
    participant DB as PostgreSQL
    participant NF as Notification
    ID->>KF: IdentityDeactivated
    KF->>AZ: Consume (inbox)
    AZ->>DB: Lock scope, revoke all, open request becomes STALE
    AZ->>AZ: Recompute coverage
    AZ->>KF: UserAuthorityChanged (IDENTITY_DEACTIVATED)
    opt The last signer is gone
        AZ->>KF: AdministrativeCoverageChanged (AT_RISK)
        KF->>NF: Notify the bank and remaining admins
    end
```

## 15.6 Transaction Authority

```mermaid
sequenceDiagram
    actor US as Corporate User
    participant TX as Transaction
    participant AZ as Authority Service
    participant CO as Corporate
    participant WF as Workflow
    US->>TX: Create a transfer of IDR 600 million
    TX->>AZ: CheckTransactionAuthority(create, DOMESTIC_TRANSFER, IDR, account)
    alt Denied
        AZ-->>TX: allowed = false, NO_ACCOUNT_ACCESS
        TX-->>US: Not authorized
    else Allowed
        AZ-->>TX: user limit
        TX->>CO: GetCorporateLimit
        CO-->>TX: corporate limit
        TX->>TX: Compare amount and usage with the smaller cap
        TX->>WF: GetActiveConfiguration
        WF-->>TX: assignments and rules
        TX->>TX: Verify the user is assigned as Maker
    end
```

The order of checks in Transaction is only an illustration; the Transaction PRD decides it.

## 15.7 Bank Role Bootstrap

```mermaid
sequenceDiagram
    actor OP as Operations officer
    participant ID as Identity
    participant KF as Kafka
    participant AZ as Authority Service
    OP->>ID: bootstrap-bank-admins (approval number)
    ID->>KF: IdentityCreated ×2, BreakGlassBootstrapExecuted
    KF->>AZ: Project and record eligibility
    OP->>AZ: bootstrap-bank-roles (maker, signer, approval number)
    alt Bank realm already COVERED
        AZ-->>OP: Refused
    else Not COVERED
        AZ->>AZ: Give bank_maker to one admin, bank_signer to the other
        AZ->>KF: BankRolesBootstrapped
        AZ-->>OP: Done
    end
```

---

# 16. Security Design

## 16.1 Threat Model

| Threat | Scenario | Control |
|---|---|---|
| Self privilege escalation | An admin adds a role for themselves | The subject cannot be maker or signer; enforced by the domain and database |
| Collusive promotion | A maker and signer give excessive rights to a third person | Warnings, history, Audit events, and periodic reviews (F-004) |
| Old tokens | A right is revoked but the token still carries the role | Decisions from Authority's data, not the token |
| Cross-corporate access | An admin of corporate A changes a user of B | Permission scope and `corporate_id` from the token; results masked as not found |
| Misuse of `AssignInitialRoles` | Another service assigns roles without dual control | Only Corporate may call, two roles only, once per corporate |
| Bootstrap misuse | Staff give bank roles at any time | Only when the bank realm is not `COVERED`, only for break-glass identities, and always triggers an alert |
| Permission probing | Trying actions to read someone's rights | RPCs only for registered services; denial reasons are not shown to users |

## 16.2 Access Model

- **RBAC.** Permissions come only through roles; no permission is given directly to a user.
- **ABAC (limited).** Corporate scope, target principal type, limits, and accounts are attributes checked by fixed rules. A general policy language is not needed yet.
- **Least privilege.** The default is deny; sensitive permissions have their own role.
- **Tenant isolation.** `/admin/*` endpoints accept only bank portal tokens. Corporate signers cannot decide bank requests, and vice versa.

| Layer | Question | Enforced by |
|---|---|---|
| Authentication | Who is the caller? | Authentication and Kong |
| Authorization | May they perform this action? | Authority decides; the module owning the action enforces |
| Business authority | May they for this amount, account, and transaction? | Transaction, with data from Authority, Corporate, and Workflow |

## 16.3 Separation of Duties

- User managers and transaction performers are separated by principal type (BR-AZ-003).
- Administrative makers and signers are different people (BR-AZ-017). Because the subject also cannot take part, changing a maker's authority needs another maker, and changing a signer's authority needs another signer.
- A corporate can manage all of its own admins when it has two makers and two signers. Below that, changing the only maker or signer needs bank assistance. Managing Corporate Users still needs only one maker and one signer.
- The bank realm has no other party that can help. A second maker and a second signer should be added soon after the bootstrap.

## 16.4 Data Protection and Audit

- Authority stores no names, emails, or phone numbers.
- Limits and accounts are business confidential: they are not logged, and events carry only a change flag.
- Permission denials are written as structured logs with caller, action, and reason. Allowed decisions are only counted as metrics.
- Service-to-service access follows §5.2 of the Platform Conventions; callers are restricted per RPC (§11.4).

---

# 17. Non-Functional Requirements

Figures without another note are proposed targets [P], not SLAs. Values without a basis are marked TBD.

| ID | Aspect | Requirement | Target |
|---|---|---|---|
| NFR-AZ-01 | Performance | `CheckPermission`, `GetRoles`; part of Identity's P95 < 500 ms target | p99 < 50 ms |
| NFR-AZ-02 | Performance | `CheckTransactionAuthority` | p99 < 50 ms |
| NFR-AZ-03 | Performance | `CheckPermissions` for 200 users | p99 < 200 ms |
| NFR-AZ-04 | Performance | Submission and approval | p99 < 500 ms |
| NFR-AZ-05 | Availability | Decision RPCs; an outage stops every sensitive action | 99.95% per month, same as Workflow |
| NFR-AZ-06 | Scalability | Number of users and checks per second | TBD (OQ-04) |
| NFR-AZ-07 | Data consistency | Committed changes are visible in the next check | 100% |
| NFR-AZ-08 | Data consistency | Identity and corporate events applied under normal conditions | < 5 seconds |
| NFR-AZ-09 | Security | Penetration tests cover self-escalation, cross-corporate access, and the initial roles RPC | No open critical or high findings |
| NFR-AZ-10 | Auditability | Every authority version has a cause and reference | 100% |
| NFR-AZ-11 | Maintainability | Every permission used by other modules is in the catalog; checked in CI | 100% |
| NFR-AZ-12 | Backup, restore, and disaster recovery | RPO, RTO, and restore test schedule. Restoring to an old point can bring back revoked rights, so a review procedure is needed | TBD (OQ-05) |

## 17.1 Authority-Specific Observability

| Metric | Proposed alert |
|---|---|
| Decision RPC latency and failures | Failures > 1% in 5 minutes |
| `UNKNOWN_PERMISSION` | One occurrence; usually a release error |
| `UNKNOWN_IDENTITY` | Unusual increase; indicates lagging events |
| `AT_RISK` scopes | Not handled for > 1 business day; bank realm immediately |
| Attempts to change one's own authority | Unusual increase |
| Event consumption lag | > 60 seconds |
| `BankRolesBootstrapped` | Every occurrence |

---

# 18. Risks

| ID | Type | Risk | Impact | Likelihood | Mitigation | Owner |
|---|---|---|---|---|---|---|
| R-01 | Technical | Authority becomes a single point of failure for sensitive actions | High | Medium | No synchronous dependencies, several instances, and alerts | Platform Engineering |
| R-02 | Security | Wrong role content gives excessive rights to many people | High | Low | Catalog changes through migrations reviewed by Security | Security Architecture |
| R-03 | Business | Corporates with one maker or one signer need bank help when that person is replaced | Medium | High | Recommend two makers and two signers; monitor the number of bank-assisted cases | Corporate Banking Operations |
| R-04 | Data consistency | A suspension event is late, so permission is still granted briefly | Medium | Low | Authentication revokes sessions; monitor consumption lag | Platform Engineering |
| R-05 | Integration | Account Management does not exist, so account authority cannot be used yet | Medium | High | Agree on the §11.6 events when the Account PRD is written | Chief Architect |
| R-06 | Integration | Permission names in other modules differ from the catalog | Medium | Medium | CI check and `UNKNOWN_PERMISSION` alert | Platform Engineering |
| R-07 | Operational | Permission exists but is not assigned in Workflow, or the reverse | Medium | High | The `PERMISSION_MISSING` warning in Workflow; the portal shows both | Product Owner |
| R-08 | Security | Maker and signer collude | High | Low | History, Audit, and periodic reviews; residual risk accepted | CISO |

---

# 19. Future Enhancements

All items belong to the Authority bounded context.

| ID | Feature | Reason for deferral | What to prepare |
|---|---|---|---|
| F-001 | Corporate-defined roles | Predefined roles are enough for existing flows | A role owner per corporate; decisions stay per permission, so callers do not change |
| F-002 | Temporary authority and delegation | No validity rules yet | Validity periods on roles and limits; aligned with F-006 of the Workflow PRD |
| F-003 | Bulk changes and templates | Users per corporate are not known yet | One request with many subjects |
| F-004 | Periodic access reviews | No review period policy yet | Per-version history already exists |
| F-005 | Authority for API clients | Waiting for the host-to-host decision (OQ-01) | A new principal type on roles |
| F-006 | Decisions through Mobile Approval | The web flow comes first | Decision endpoints already do not depend on the portal |

---

# 20. Decision Status and Open Questions

## 20.1 Decisions

| ID | Decision | Status | Reference |
|---|---|---|---|
| D-01 | User data and lifecycle still belong to Identity | Confirmed | §2.3 |
| D-02 | Authority gives Maker, Checker, and Signer permissions; Workflow sets their assignment | Confirmed | §5.3 |
| D-03 | Per-account authority belongs to Authority; account registration and removal belong to Account Management | Confirmed | §8.4 |
| D-04 | Per-user limits are stored by Authority and enforced by Transaction | Confirmed | §8.3 |
| D-05 | Fixed dual control: one maker and one signer, enforced in this module | Confirmed | BR-AZ-001 |
| D-06 | Initial roles are set through onboarding in Corporate | Confirmed | FR-ASG-002 |
| D-07 | Nobody can change their own authority | Confirmed | BR-AZ-002 |
| D-08 | MVP roles are predefined and cannot be changed through the application | Proposed | FR-ROL-001 |
| D-09 | No limit or account access means denied | Proposed | BR-AZ-010 |
| D-10 | One person must not hold both administrative maker and signer roles | Confirmed | BR-AZ-017 |
| D-11 | User limits apply to Makers and Signers, not Checkers | Confirmed | BR-AZ-018 |
| D-12 | The daily limit is counted across all accounts combined | Confirmed | BR-AZ-019 |

## 20.2 Architectural Decisions

| ID | Decision | Alternative not chosen | Status |
|---|---|---|---|
| AD-01 | Other modules' data arrives through events and is projected | Calling Identity when deciding: adds latency and creates a circular dependency | Proposed |
| AD-02 | Decisions always through RPC, without caching | Permissions in tokens: revocation delayed by up to 15 minutes | Confirmed |
| AD-03 | Authority is submitted as a complete state | Individual add or revoke commands: the signer does not see the combination | Proposed |
| AD-04 | RBAC with fixed rules, without a policy engine | A policy engine: a new component without a clear need | Proposed |

## 20.3 Assumptions and Open Questions

| ID | Assumption | Consequence if wrong |
|---|---|---|
| A-01 | Confirmed: "Authorization" and "Role Management" in earlier versions of other PRDs are the Authority Module | — |
| A-02 | Transaction permission names follow the `transaction.payment.*` pattern | The catalog is adjusted before Transaction is released |
| A-03 | A `DEACTIVATED` identity cannot be reactivated | Revocation would need to be reversible |

| ID | Question | Interim proposal |
|---|---|---|
| OQ-01 | May API clients have transaction authority? | Not in the MVP, in line with OQ-06 of the Workflow PRD |
| OQ-02 | Is urgent revocation without a signer needed? | No; identity suspension by Fraud already stops all rights |
| OQ-03 | How long is authority history kept? | Not deleted until Compliance decides |
| OQ-04 | What are the number of users and the peak permission check load? | TBD |
| OQ-05 | What are the RPO and RTO targets? | TBD |

## 20.4 Changes Needed in Other PRDs

All of the following changes were applied on 2026-12-26.

| PRD | Section | Change | Applied in |
|---|---|---|---|
| Authentication | FR-TOKEN-001 | State the source of the `roles` claim: `GetRoles` on Authority, and an empty value on failure | v1.1.0 |
| Identity | §6.2, FR-BANK-004 | State that Authority also uses `IdentitySuspended`, `IdentityReactivated`, and `BreakGlassBootstrapExecuted`, and that the bootstrap continues in Authority | v0.2.0 |
| Identity | §7.4 | The `CheckPermission` contract already matches; the name "Authorization" can be aligned to Authority | v0.2.0 |
| Identity | FR-LIFE-005 | Call `CheckAdminRemoval` so the last maker or signer is not suspended or deactivated | v0.2.0 |
| Workflow | OQ-05, §6.3 | Per-user limits belong to Authority; `CheckPermissions` is now available | v0.2.0 |
| Workflow | §16.4 | The sentence about a person holding both Corporate Admin and SysAdmin permissions no longer applies (BR-AZ-017) | v0.2.0 |

---

**Document Control**

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1.0 | 2026-12-26 | Platform Architecture Team | Initial draft |
| 0.2.0 | 2026-12-26 | Platform Architecture Team | Set the separation of maker and signer roles (BR-AZ-017), limits for Makers and Signers (BR-AZ-018), and the combined daily limit (BR-AZ-019) |
| 0.3.0 | 2026-12-26 | Platform Architecture Team | Added the `license.*` permissions to the role catalog |
| 0.4.0 | 2026-12-26 | Platform Architecture Team | Added `CheckAdminRemoval` and the `auth.client_secret.issue` permission; the changes in other PRDs have been applied |
| 0.5.0 | 2027-01-02 | Platform Architecture Team | Added the `identity.admin.read` permission to `bank_viewer`, so `bank_maker` and `bank_signer` also hold it |
| 0.6.0 | 2027-01-02 | Platform Architecture Team | `GET /me` accepts Bank Administration Portal tokens and returns `permissions`; FR-ROL-003 becomes Must |
| 0.7.0 | 2027-01-02 | Platform Architecture Team | Added the `auth.admin.read` permission to `bank_viewer`, and `auth.session.revoke`, `auth.password.force_change`, and `auth.account.unlock` to `bank_maker` and `bank_signer` |

**Review Required From:** Security Architecture, Platform Engineering, Corporate Banking Operations, Compliance, QA Lead

**Approval Required From:** Chief Architect, CISO, Head of Product — Banking Platform
