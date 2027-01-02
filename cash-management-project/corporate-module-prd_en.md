# Product Requirements Document
## Corporate Module — Cash Management Platform (Corporate Banking)

**Document Version:** 0.5.0
**Classification:** Internal — Confidential
**Status:** Draft for Review
**Date:** 2026-12-28
**Related Documents:** `platform-conventions_en.md` (Backend Platform Conventions), `identity-module-prd_en.md` (Identity Module PRD), `authentication-module-prd_en.md` (Authentication Module PRD), `workflow-module-prd_en.md` (Workflow Module PRD), `bank-administration-portal-prd_en.md` (Bank Administration Portal PRD)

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

The Corporate Module is the single source of truth for **customer companies**: who the company is, whether it may use the platform, what its transaction limits are, and which policies apply to all of its users. It also leads onboarding, so that a new corporate immediately has admins who can work.

This document is the first of three PRDs: Corporate, Authority, and Product License. The term "Company" in the original request is written as **Corporate**, following the existing PRDs.

## Background and Problem

Identity, Authentication, and Workflow already refer to corporates, but no module owns them yet. Identity is waiting for `CorporateRegistered` and its status changes, Authentication is waiting for the corporate MFA policy, and corporate limits have no owner. Without the Corporate Module, no corporate can be registered, suspended, or closed consistently across the platform.

## Solution Principles

- **One request for onboarding** — corporate data, initial admins, and their roles are submitted and approved together
- **Fixed dual control** — every change is submitted by one person and approved by one other person; it cannot be configured
- **One owner per piece of data** — users belong to Identity, roles to Authority, products to Product License, and accounts to Account Management
- **Corporate status applies everywhere** — suspension and closure are propagated through events, not copied by hand

## Scope Boundary

This module does **not** create identities, set permissions, grant product licenses, register accounts, or count limit usage. During onboarding, Corporate asks Identity and Authority to do their parts; the results still belong to those modules.

## Target Users

| User | Need |
|---|---|
| Bank Administrator | Register and manage corporates under dual control |
| Corporate Admin, Corporate SysAdmin | View their corporate's data, limits, and policies |
| Other services | Obtain trustworthy corporate status, policy, and limits |

## Key Outcomes

| Outcome | Measure |
|---|---|
| No corporate change without dual control | 100% of changes have a distinct submitter and approver |
| New corporates can manage themselves right away | 100% of completed onboardings have at least one maker admin and one different signer admin |
| Corporate status is uniform across modules | 0 unresolved differences in daily reconciliation |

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
    CM["Corporate Management"]
    CM --> A["Registration and Onboarding"]
    CM --> B["Corporate Data"]
    CM --> C["Lifecycle"]
    CM --> D["Corporate Limits"]
    CM --> E["Corporate Policy"]
    CM --> F["Change Control"]
    A --> A1["Registration"]
    A --> A2["Initial admins and roles"]
    B --> B1["Profile, addresses, contacts"]
    C --> C1["Suspension, reactivation, closure"]
    D --> D1["Limits per transaction type and currency"]
    E --> E1["MFA and administration policy"]
    F --> F1["Dual control"]
    F --> F2["History"]
```

## 2.2 Classification and Priority

This classification is relative to the capabilities within the module, not the whole platform (§3.4).

| Capability | Type | Stage | Reason |
|---|---|---|---|
| Registration and onboarding | Core | MVP | Without it there is no corporate and no first admin |
| Corporate lifecycle | Core | MVP | Status determines access for all users |
| Corporate limits | Core | MVP | Bounds risk exposure per corporate |
| MFA and administration policy | Supporting | MVP | Already needed by Authentication and Identity |
| Profile, addresses, contacts | Supporting | MVP | Basic data for identification and correspondence |
| Change submission and approval | Supporting | MVP | Required for dual control |
| Change history | Generic | MVP | Audit need |
| Parent-child hierarchy | Supporting | Future (F-001) | No business need uses it yet |
| Change requests by corporate admins | Supporting | Future (F-002) | Document verification is still done by the bank |
| Core banking integration | Supporting | Future (F-003) | Its contract is not available |

## 2.3 Capabilities Outside Corporate

| Capability | Owner | Reason |
|---|---|---|
| Users, including corporate admins | Identity Module | People have their own lifecycle |
| Roles, permissions, per-user limits, per-account authority | Authority Module | Concerns what a person may do |
| Products held by a corporate | Product License Module | Commercial rights change independently of company data |
| Account registration and removal | Account Management | Will be owned by its own module later |
| Limit usage and transaction execution | Transaction Module | Only Transaction knows in-flight transactions |
| Transaction approval policy | Workflow Module | Described in the Workflow PRD |

---

# 3. Domain Discovery

## 3.1 Identified Actors

| Actor | Type | Interaction |
|---|---|---|
| Bank Administrator (maker) | Human | Bank Administration Portal. Submits registrations and changes |
| Bank Administrator (signer) | Human | Bank Administration Portal. Reviews, approves, or rejects |
| Corporate Admin, Corporate SysAdmin | Human | Corporate Portal. Views only their own corporate |
| Identity Module | System | Creates initial admins; uses corporate status and policy |
| Authority Module | System | Answers permission checks; assigns initial roles |
| Authentication Module | System | Reads the MFA policy at login |
| Transaction Module | System | Reads corporate status and limits |
| Product License Module | System | Uses corporate status; detailed in its own PRD |
| Notification Module, Audit Module | System | Event subscribers |
| Onboarding worker and scheduler | Internal system | Runs onboarding steps; marks expired requests |

## 3.2 Business Processes

| Process | Start | Steps | End |
|---|---|---|---|
| Onboarding | Bank receives corporate documents | Submit data, initial admins, and roles → approve → Identity creates admins → Authority assigns roles | Admins can log in and work |
| Data change | Change request from the corporate | Submit → review differences → approve | Data takes effect and the event is sent |
| Suspension and reactivation | Compliance reason or official request | Submit → approve → status event | All users' access follows the status |
| Closure | End of the customer relationship | Submit → approve → Identity deactivates identities | Final status |
| Limit setting | Bank risk decision | Submit → approve | Limits are used by Transaction |

## 3.3 Discovered Commands and Events

| Command | Actor | Resulting event |
|---|---|---|
| `SubmitChange` | Bank Administrator (maker) | `CorporateChangeSubmitted` |
| `ApproveChange` | Bank Administrator (signer) | `CorporateChangeApproved` + event for the change type |
| `RejectChange` | Bank Administrator (signer) | `CorporateChangeRejected` |
| `CancelChange` | The submitting maker | `CorporateChangeCancelled` |
| `ExpireChanges` | Scheduler | `CorporateChangeExpired` |
| `AdvanceOnboarding` | Onboarding worker | `CorporateOnboardingCompleted`, `CorporateOnboardingActionRequired` |
| `RetryOnboarding` | Bank Administrator | — |
| `SaveDraft`, `DiscardDraft` | Bank Administrator (maker) | — |

There is no `ActivateCorporate` command. A corporate becomes `ACTIVE` as a direct result of registration approval, so activation cannot be run without dual control.

## 3.4 Domain Classification

| Domain | Type | Reason |
|---|---|---|
| Corporate Management | Supporting | Required and has bank-specific rules, but is not the platform's main differentiator compared with transaction processing |
| Administrative dual control | Supporting | A fixed rule in each module; not large enough to be its own domain |
| Audit and notification | Generic | Common needs served by other modules |

---

# 4. Ubiquitous Language

| Term | Definition | Context and relationships | Do not confuse with |
|---|---|---|---|
| **Corporate (Company)** | A customer company that uses the platform | Data isolation boundary; owner of limits and policies | Accounts, users, or a company group |
| **Company Code** | The code users type at login, e.g. `ACME01` | Issued by Corporate; used by Identity for resolution | `corporate_id` or the CIF number |
| **CIF** | The customer number in core banking | Recorded on the corporate; not validated automatically yet | Company Code |
| **Onboarding** | The process from registration approval until initial admins are ready to work | Led by Corporate, carried out with Identity and Authority | Registration, which only records the corporate |
| **Initial Admin** | The first corporate admins, submitted with the registration | Become `CORPORATE_ADMIN` identities in Identity | Corporate contacts |
| **Initial Role** | The initial admin's role: `corporate_admin` (maker) or `corporate_sysadmin` (signer) | Assigned by Authority at Corporate's request | The `CORPORATE_ADMIN` principal type in Identity |
| **Corporate Contact** | A person the bank contacts about the company | Cannot log in | A user's Contact Point in Identity |
| **Corporate Limit** | The amount cap on all of a corporate's transactions per type and currency | Stored by Corporate, enforced by Transaction | Per-user limits (Authority) and approval matrix ranges (Workflow) |
| **MFA Policy** | Whether all of the corporate's users must use MFA | Read by Authentication | A user's MFA factors |
| **Change Request** | A proposed change awaiting approval | One maker, one signer | Transaction approvals in the Transaction Module |
| **Draft** | Input that has not been submitted | Visible only to its author; locks nothing | A `PENDING` request |
| **Maker / Signer (administrative)** | The submitter and approver of administrative data changes | Both are Bank Administrators in the MVP | Transaction Maker, Checker, and Signer |

Terms from other modules are used with these meanings and are detailed in their own PRDs:

| Term | Short meaning | Owner |
|---|---|---|
| User | A person who has an identity and can log in | Identity |
| Role | A named set of permissions | Authority |
| Permission | The right to perform one action | Authority |
| Authority | A user's actual authority: roles, limits, and accounts | Authority |
| Product | A banking service on offer | Product License |
| License | A corporate's right to use a product | Product License |
| Entitlement | The capabilities obtained from a license | Product License |

---

# 5. Bounded Context

## 5.1 Corporate Bounded Context: Definition

**Business responsibility:** maintain each corporate's data, status, limits, and policies, and lead its onboarding.

**Microservice candidate:** one service, Corporate Service, with one database.

| Aspect | Content |
|---|---|
| Owned aggregates | `Corporate`, `CorporateLimitSet`, `CorporateOnboarding`, `CorporateChangeRequest` |
| Exposed capabilities | Corporate management (REST); status, MFA policy, and limits (gRPC); changes (events) |
| Key invariants | BR-CORP-001, BR-CORP-003, BR-CORP-005, BR-CORP-008, BR-CORP-010 |
| Dependencies | Identity, Authority |

## 5.2 Inside and Outside the Context

| Concern | Position | Reason |
|---|---|---|
| Data, status, and Company Code | Inside | The core of the context |
| Corporate limits | Inside [C] | Decided by the product owner |
| Setting initial admins and roles | Inside, as a process [C] | Part of onboarding; the person's data still belongs to Identity and the role to Authority |
| Managing admins after onboarding | Outside | Uses the existing Identity flow |
| Corporate accounts | Outside [C] | Will belong to Account Management |
| Product licenses | Outside | Belongs to Product License |
| Counting limit usage | Outside | Only Transaction knows the usage |

## 5.3 Boundary Justification

**Why one service, not several.** Data, limits, and policies are managed by the same people, change rarely, and use the same approval flow. Splitting them adds coordination without business benefit.

**Why separate from Identity.** A corporate exists even if all of its users change. The login path must also not depend on company data management.

**Why there is no Organization Management.** No process uses branch or group structures yet. Hierarchy is recorded as F-001.

**Why Corporate leads onboarding.** Onboarding starts with creating the corporate [C]. Corporate stores the progress of the process, so a failure in one step is visible and can be resumed.

---

# 6. Context Map

## 6.1 Relationship Overview

```mermaid
flowchart TB
    BFF["Bank Administration Portal BFF<br/>Corporate Portal BFF"]
    GW["API Gateway (Kong)"]
    CO["Corporate Module<br/>(OHS / PL)"]
    ID["Identity Module"]
    AZ["Authority Module"]
    AU["Authentication Module"]
    TX["Transaction Module"]
    PL["Product License Module"]
    AC["Account Management<br/>(later)"]
    NA["Notification, Audit"]

    BFF -->|REST| GW
    GW -->|REST + X-Authenticated-User| CO
    CO -->|"gRPC: create initial admins (ACL)"| ID
    CO -->|"gRPC: permissions and initial roles (ACL)"| AZ
    CO -->|"corporate events"| ID
    AU -->|"gRPC: MFA policy"| CO
    TX -->|"gRPC: status and limits"| CO
    CO -->|"limit and status events"| TX
    CO -->|"status events"| PL
    CO -.->|"status events"| AC
    CO -->|"all integration events"| NA
```

## 6.2 Context Relationships in Detail

### Corporate → Identity
**Relationship:** Customer/Supplier, Corporate is Upstream [C]. Events are the Published Language; Identity uses an Anti-Corruption Layer.
**Asynchronous [C]:** `CorporateRegistered`, `CorporateUpdated`, `CorporateSuspended`, `CorporateReactivated`, `CorporateClosed` (§6.2 of the Identity PRD).
**Reconciliation:** Identity compares its projection daily through `ListCorporates` [P].

### Identity → Corporate (initial admins)
**Relationship:** Customer/Supplier, Identity is Upstream; Corporate uses an Anti-Corruption Layer (`IdentityPort`).
**Synchronous [P]:** `ValidateInitialAdmins`, `CreateInitialAdmins`. Their contracts are in §11.5 of the Identity PRD.
**Why not an event:** admin names, emails, and phone numbers must not be on Kafka, and Corporate needs an accepted or rejected answer.

### Authority → Corporate
**Relationship:** Customer/Supplier, Authority is Upstream; Corporate uses an Anti-Corruption Layer (`AuthorityPort`).
**Synchronous:** `CheckPermission` [C], the same contract used by Identity and Workflow; `AssignInitialRoles` [P].
**When unavailable:** submissions and decisions are refused (fail secure); onboarding waits and is retried.

### Corporate → Authentication
**Relationship:** Customer/Supplier, Corporate is Upstream [C].
**Synchronous:** `GetMfaPolicy` at login; Authentication caches the result with a short TTL. If Corporate is unavailable, Authentication applies the strictest policy [C].

### Corporate → Transaction
**Relationship:** Customer/Supplier, Corporate is Upstream, offered as an Open Host Service.
**Synchronous [P]:** `GetCorporate`, `GetCorporateLimit`. **Asynchronous [P]:** `CorporateLimitChanged` and status events.
**When unavailable:** new transactions are refused (fail closed).

### Corporate → Product License, Account Management, Authority
**Relationship:** Published Language; consumers are Conformist to corporate status events. Each one's needs are set in its own PRD.

### Corporate → Notification, Audit
**Relationship:** Published Language. A consumer failure does not undo a corporate change.

There is no Partnership relationship: no two modules must continuously be released together.

---

# 7. Domain Model

## 7.1 Class Diagram

```mermaid
classDiagram
    class Corporate {
        <<Aggregate Root>>
        CorporateId id
        CompanyCode companyCode
        LegalIdentity legalIdentity
        CorporateStatus status
        MfaPolicy mfaPolicy
        AdministrationPolicy administrationPolicy
        long version
        updateProfile()
        changePolicy()
        suspend()
        reactivate()
        close()
    }
    class CorporateAddress {
        <<Entity>>
        AddressType type
        Address address
    }
    class CorporateContact {
        <<Entity>>
        ContactRole role
        PersonName name
        Email email
        Phone phone
    }
    class CorporateLimitSet {
        <<Aggregate Root>>
        CorporateId corporateId
        long version
        replaceLimits()
        limitFor(type, currency)
    }
    class CorporateLimit {
        <<Value Object>>
        TransactionType type
        Currency currency
        Money perTransaction
        Money daily
    }
    class CorporateOnboarding {
        <<Aggregate Root>>
        OnboardingId id
        CorporateId corporateId
        OnboardingStatus status
        FailedStep failedStep
        recordAdminsCreated()
        recordRolesAssigned()
        requireAction()
        resume()
        cancel()
    }
    class InitialAdmin {
        <<Entity>>
        AdminRef ref
        InitialRole role
        IdentityId identityId
    }
    class CorporateChangeRequest {
        <<Aggregate Root>>
        RequestId id
        ChangeType type
        LockKey lockKey
        ContentDigest digest
        RequestStatus status
        IdentityId makerId
        IdentityId signerId
        approve()
        reject()
        cancel()
        expire()
    }
    Corporate "1" *-- "1..2" CorporateAddress
    Corporate "1" *-- "1..10" CorporateContact
    CorporateLimitSet "1" *-- "0..*" CorporateLimit
    CorporateOnboarding "1" *-- "2..10" InitialAdmin
    CorporateLimitSet ..> Corporate : corporateId
    CorporateOnboarding ..> Corporate : corporateId
    CorporateChangeRequest ..> Corporate : corporateId
```

## 7.2 Aggregate

### Corporate
**Consistency boundary:** one corporate's data, status, and policies. One change increments `version` once.
**Invariants:** the Company Code never changes; `SUSPENDED` always has a reason; `CLOSED` is final; exactly one registered address and at least one primary contact.

### CorporateLimitSet
**Consistency boundary:** all limits of one corporate, replaced as a whole.
**Why separate from `Corporate`:** limits are read by Transaction and change because of risk decisions, so an address change need not raise the limit version.
**Invariants:** one limit per transaction type and currency; the per-transaction limit does not exceed the daily limit.

### CorporateOnboarding
**Consistency boundary:** the onboarding progress of one corporate. Acts as a process manager.
**Invariants:** at least two admins; at least one `corporate_admin` and one `corporate_sysadmin`; `COMPLETED` only when every admin has an `identity_id` and an assigned role.

### CorporateChangeRequest
**Consistency boundary:** one request and its decision.
**Invariants:** the signer differs from the maker; only `PENDING` can be decided; content does not change after submission.

Approval changes the request and its subject in one database transaction. This deliberately crosses aggregate boundaries: a request marked approved but not in effect is more dangerous than a slightly wider lock.

## 7.3 Value Object

| Value Object | Rules |
|---|---|
| `CompanyCode` | 4–16 characters `A–Z` and `0–9`; normalized (uppercase, trim) [P] |
| `LegalIdentity` | Legal name, tax ID (NPWP), business registration number, CIF |
| `Address` | Street, city, province, postal code, country (ISO 3166-1 alpha-2) |
| `MfaPolicy` | `required`; default `true` [P] |
| `AdministrationPolicy` | `required_signers` (always 1 [C]), `dormancy_days` (default 90, range 30–365 [P]) |
| `CorporateLimit` | Transaction type, currency, per-transaction limit, daily limit |
| `ContentDigest` | SHA-256 of the canonical serialization (RFC 8785) of the `request_id` and request content |

## 7.4 Domain Services and Repositories

| Name | Type | Responsibility |
|---|---|---|
| `ChangeApplier` | Domain Service | Applies an approved request to the right aggregate |
| `InitialAdminPolicy` | Domain Service | Checks the number and role combination of initial admins |
| `CorporateRepository` | Port | Find by ID and Company Code; save with a `version` check |
| `CorporateLimitRepository` | Port | Read and replace one corporate's limits |
| `OnboardingRepository` | Port | Fetch onboardings that are ready to continue |
| `ChangeRequestRepository` | Port | Save, lock, and search requests |
| `DraftRepository` | Port | Save, fetch, and delete one maker's drafts |
| `IdentityPort`, `AuthorityPort`, `CryptoPort` | Port | gRPC to Identity and Authority; personal data encryption (AES-256-GCM, AD-05) |

Domain events are detailed in §13 and lifecycles in §14.

---

# 8. Functional Requirements

Priority: **Must** is required for the MVP, **Should** is expected in the MVP, **Could** may be deferred. Needs outside the MVP are in §19.

"The request flow" below means FR-CHG-001 to FR-CHG-006.

## 8.1 Registration

### FR-REG-001: Submitting a Corporate Registration
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (maker)  
**Description:** Submits corporate data, initial admins with their roles, policies, and limits in one request [C].  
**Business rules:** BR-CORP-003, BR-CORP-004, BR-CORP-005, BR-CORP-006 · **User story:** US-CORP-001  
**Preconditions:** The maker has the `corporate.change.submit` permission.  
**Main flow:**
1. The maker fills in all data and the onboarding document number.
2. The system validates formats, uniqueness, and the role combination.
3. The system calls `ValidateInitialAdmins` on Identity.
4. The `REGISTER_CORPORATE` request is stored as `PENDING`.

**Alternative flow:** Limits left empty: the corporate can still be registered, but transactions are refused until limits are set.  
**Exception flow:** Company Code in use → `ERR-CORP-002`; tax ID already registered → `ERR-CORP-003`; admins do not qualify → `ERR-CORP-005`; refused by Identity → `ERR-CORP-006`.  
**Postconditions:** No corporate or identity has been created yet.

### FR-REG-002: Applying an Approved Registration
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (signer)  
**Description:** Approval immediately creates an `ACTIVE` corporate and starts onboarding.  
**Business rules:** BR-CORP-001, BR-CORP-010, BR-CORP-015 · **User story:** US-CORP-002  
**Preconditions:** The `REGISTER_CORPORATE` request is `PENDING`.  
**Main flow:**
1. The signer approves (FR-CHG-003).
2. In one transaction: the corporate, limits, and onboarding are created; `CorporateRegistered` is written to the outbox.
3. The onboarding worker continues (FR-ONB-002).

**Alternative flow:** —  
**Exception flow:** Company Code or tax ID has been taken meanwhile → the request becomes `STALE`, `ERR-CCR-006`.  
**Postconditions:** Corporate is `ACTIVE`, onboarding is `WAITING_IDENTITY`.

### FR-REG-003: Protecting Corporate Identifiers
**Priority:** Must · **Stage:** MVP · **Actor:** System  
**Description:** The Company Code is normalized, unique, immutable, and never reused.  
**Business rules:** BR-CORP-003, BR-CORP-004 · **User story:** US-CORP-001  
**Preconditions:** —  
**Main flow:**
1. Normalize (uppercase, trim).
2. Check existing corporates, including `CLOSED` ones, and `PENDING` requests.

**Alternative flow:** —  
**Exception flow:** Conflict with a corporate → `ERR-CORP-002`; conflict with a `PENDING` request → `ERR-CCR-010`.  
**Postconditions:** One Company Code always refers to one corporate.

### FR-REG-004: Searching Corporates
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator  
**Description:** A list of corporates filtered by name, Company Code, CIF, status, and onboarding status.  
**Business rules:** BR-CORP-015 · **User story:** US-CORP-005  
**Preconditions:** Has the `corporate.admin.read` permission.  
**Main flow:**
1. The Bank Administrator enters filters.
2. The system returns paged results.

**Alternative flow:** No results → an empty list.  
**Exception flow:** No permission → `ERR-CCR-007`.  
**Postconditions:** No data changes.

## 8.2 Corporate Data

### FR-PRF-001: Viewing Corporate Data
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator, Corporate Admin, Corporate SysAdmin  
**Description:** The bank views any corporate; corporate admins view only their own.  
**Business rules:** BR-CORP-013, BR-CORP-015 · **User story:** US-CORP-005, US-CORP-007  
**Preconditions:** Permission `corporate.admin.read` (bank) or `corporate.profile.read` (corporate).  
**Main flow:**
1. The user opens the corporate data.
2. The system shows the profile, status, policies, and limits.

**Alternative flow:** On the Corporate Portal, the corporate comes from `X-Authenticated-User`, not from input.  
**Exception flow:** Not found → `ERR-CORP-001`.  
**Postconditions:** No data changes.

### FR-PRF-002: Changing Corporate Data
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (maker)  
**Description:** Changes the legal name, legal identifiers, addresses, or contacts. The Company Code is not included.  
**Business rules:** BR-CORP-001, BR-CORP-004, BR-CORP-007, BR-CORP-014 · **User story:** US-CORP-006  
**Preconditions:** The corporate is `ACTIVE` or `SUSPENDED`.  
**Main flow:**
1. The maker sends the new data and the request letter number.
2. The request flow runs.
3. After approval, `version` increments and `CorporateUpdated` is emitted.

**Alternative flow:** —  
**Exception flow:** Corporate is `CLOSED` → `ERR-CORP-004`; no difference → `ERR-CORP-010`.  
**Postconditions:** The new data takes effect and the old values are recorded in the history.

## 8.3 Initial Admin Onboarding

### FR-ONB-001: Initial Admin Rules
**Priority:** Must · **Stage:** MVP · **Actor:** System  
**Description:** A registration contains 2–10 admins, each with a username, name, position, email, mobile number, and one initial role.  
**Business rules:** BR-CORP-005, BR-CORP-006 · **User story:** US-CORP-001, US-CORP-003  
**Preconditions:** —  
**Main flow:**
1. Check the number of admins.
2. Check for at least one `corporate_admin` and one `corporate_sysadmin`.
3. Check that usernames, emails, and mobile numbers do not repeat within the request.

**Alternative flow:** —  
**Exception flow:** Not met → `ERR-CORP-005` with details in `data.violations`.  
**Postconditions:** The admin composition allows dual control from day one.

### FR-ONB-002: Running Onboarding
**Priority:** Must · **Stage:** MVP · **Actor:** Onboarding worker  
**Description:** The worker creates the admins in Identity, then assigns their roles in Authority. Every call carries `onboarding_id` as the idempotency key.  
**Business rules:** BR-CORP-005, BR-CORP-013, BR-CORP-016 · **User story:** US-CORP-003  
**Preconditions:** Onboarding is `WAITING_IDENTITY` or `WAITING_AUTHORITY`.  
**Main flow:**
1. Call `CreateInitialAdmins`; all admins are created or none.
2. Store each `identity_id`; status becomes `WAITING_AUTHORITY`.
3. Call `AssignInitialRoles`.
4. Status becomes `COMPLETED`; `CorporateOnboardingCompleted` is emitted.

**Alternative flow:** Identity has not received `CorporateRegistered` yet, Authority has not received `IdentityCreated` yet, or the target module is unavailable → retried with backoff.  
**Exception flow:** Refused with a business error → `ACTION_REQUIRED` with the step and reason.  
**Postconditions:** Admins receive initial passwords from Authentication and hold their roles.

### FR-ONB-003: Monitoring and Resuming Onboarding
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator  
**Description:** Shows onboarding progress and resumes a failed step without changing approved content.  
**Business rules:** BR-CORP-016 · **User story:** US-CORP-004  
**Preconditions:** To resume: status `ACTION_REQUIRED` and the `corporate.change.submit` permission.  
**Main flow:**
1. The Bank Administrator opens the onboarding.
2. Once the cause is fixed, chooses resume.
3. Status returns to the failed step.

**Alternative flow:** Dual control is not repeated because the content is already approved.  
**Exception flow:** Status is not `ACTION_REQUIRED` → `ERR-CORP-007`.  
**Postconditions:** The worker tries again.

### FR-ONB-004: Correcting Initial Admins
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (maker)  
**Description:** Replaces the initial admin list when Identity refuses it, for example because an email has just been taken by someone else.  
**Business rules:** BR-CORP-001, BR-CORP-005, BR-CORP-016 · **User story:** US-CORP-004  
**Preconditions:** Onboarding is `ACTION_REQUIRED` at the Identity step; no admin has been created.  
**Main flow:**
1. The maker sends the full replacement list.
2. The `CORRECT_INITIAL_ADMINS` request flow runs.
3. After approval, status returns to `WAITING_IDENTITY`.

**Alternative flow:** —  
**Exception flow:** Admins already created → `ERR-CORP-007`; later changes use the Identity flow.  
**Postconditions:** Onboarding continues with the new list.

## 8.4 Lifecycle

### FR-LIF-001: Suspending a Corporate
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (maker)  
**Description:** Temporarily stops access for all of the corporate's users.  
**Business rules:** BR-CORP-001, BR-CORP-008 · **User story:** US-CORP-008  
**Preconditions:** The corporate is `ACTIVE`.  
**Main flow:**
1. The maker selects a reason category and adds an explanation.
2. The request flow runs.
3. Status becomes `SUSPENDED`; `CorporateSuspended` is emitted.

**Alternative flow:** Immediate action without a signer is not available yet (OQ-05); for one person, Fraud can use identity suspension.  
**Exception flow:** Status is not `ACTIVE` → `ERR-CORP-004`.  
**Postconditions:** Identity makes all of the corporate's identities effectively suspended [C].

### FR-LIF-002: Reactivating a Corporate
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (maker)  
**Description:** Returns a suspended corporate to `ACTIVE`.  
**Business rules:** BR-CORP-001, BR-CORP-008 · **User story:** US-CORP-009  
**Preconditions:** The corporate is `SUSPENDED`.  
**Main flow:**
1. The maker enters a reason.
2. The request flow runs.
3. Status becomes `ACTIVE`; `CorporateReactivated` is emitted.

**Alternative flow:** Identities that were individually suspended stay suspended [C].  
**Exception flow:** Status is not `SUSPENDED` → `ERR-CORP-004`.  
**Postconditions:** User access follows each user's own status.

### FR-LIF-003: Closing a Corporate
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (maker)  
**Description:** Permanently ends the corporate's relationship with the platform.  
**Business rules:** BR-CORP-001, BR-CORP-008, BR-CORP-009 · **User story:** US-CORP-010  
**Preconditions:** The corporate is `ACTIVE` or `SUSPENDED`.  
**Main flow:**
1. The maker enters a reason and letter number.
2. The request flow runs with a warning that the action is final.
3. Status becomes `CLOSED`; unfinished onboarding becomes `CANCELLED`; `CorporateClosed` is emitted.

**Alternative flow:** Checking for in-flight transactions is not decided yet (OQ-06).  
**Exception flow:** Already `CLOSED` → `ERR-CORP-004`.  
**Postconditions:** Identity deactivates all of the corporate's identities [C]; corporate data is retained.

## 8.5 Corporate Limits

### FR-LIM-001: Setting Corporate Limits
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (maker)  
**Description:** Sets the per-transaction and daily limits for each transaction type and currency.  
**Business rules:** BR-CORP-001, BR-CORP-010, BR-CORP-011 · **User story:** US-CORP-011  
**Preconditions:** The corporate is `ACTIVE` or `SUSPENDED`.  
**Main flow:**
1. The maker sends the full limit list.
2. The system validates amounts and duplicates.
3. The request flow runs; the signer sees before and after values.
4. The limit version increments and `CorporateLimitChanged` is emitted.

**Alternative flow:** A row left out means its limit is removed, so that transaction type is refused.  
**Exception flow:** Per-transaction limit above daily, amount ≤ 0, or a repeated pair → `ERR-CORP-008`.  
**Postconditions:** The new limits apply from the next read.

### FR-LIM-002: Providing Limits
**Priority:** Must · **Stage:** MVP · **Actor:** Transaction Module  
**Description:** Gives Transaction the applicable limit for one transaction type and currency.  
**Business rules:** BR-CORP-010 · **User story:** US-CORP-012  
**Preconditions:** The caller is registered for this RPC.  
**Main flow:**
1. Transaction calls `GetCorporateLimit`.
2. Corporate returns the corporate status, the limit, and its version.
3. Transaction compares it with the usage it records.

**Alternative flow:** —  
**Exception flow:** Corporate does not exist → `ERR-CORP-001`; limit not set → `ERR-CORP-009`.  
**Postconditions:** Corporate records no usage.

## 8.6 Corporate Policy

### FR-POL-001: Changing Policy
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (maker)  
**Description:** Changes the MFA requirement and the dormancy period.  
**Business rules:** BR-CORP-001, BR-CORP-012, BR-CORP-017 · **User story:** US-CORP-013  
**Preconditions:** The corporate is `ACTIVE` or `SUSPENDED`.  
**Main flow:**
1. The maker sends the new policy.
2. The request flow runs.
3. `CorporateUpdated` is emitted.

**Alternative flow:** MFA turned off: the request detail shows the `MFA_WEAKENED` warning.  
**Exception flow:** `required_signers` other than 1, or dormancy out of range → `ERR-REQUEST-003`.  
**Postconditions:** Identity uses the new dormancy period; Authentication uses the new MFA policy once its cache expires.

### FR-POL-002: Providing the MFA Policy
**Priority:** Must · **Stage:** MVP · **Actor:** Authentication Module  
**Description:** Gives Authentication a corporate's MFA requirement at login.  
**Business rules:** BR-CORP-017 · **User story:** US-CORP-013  
**Preconditions:** The caller is registered for this RPC.  
**Main flow:**
1. Authentication calls `GetMfaPolicy`.
2. Corporate returns the policy and its version.

**Alternative flow:** —  
**Exception flow:** Corporate does not exist → `ERR-CORP-001`; Authentication applies the strictest policy.  
**Postconditions:** No data changes.

## 8.7 Requests and Approvals (Dual Control)

### FR-CHG-001: Submitting a Change
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (maker)  
**Description:** A single entry point for every corporate change.  
**Business rules:** BR-CORP-001, BR-CORP-002, BR-CORP-007, BR-CORP-015 · **User story:** US-CORP-001, US-CORP-006  
**Preconditions:** The `corporate.change.submit` permission.  
**Main flow:**
1. Check the permission with Authority.
2. Validate the content for the change type.
3. Store as `PENDING` with `base_version`, digest, and a 7-day validity.
4. Emit `CorporateChangeSubmitted`.

**Alternative flow:** —  
**Exception flow:** The subject still has a `PENDING` request → `ERR-CCR-010`; Authority unavailable → `ERR-CCR-008`.  
**Postconditions:** The data in effect has not changed.

### FR-CHG-002: Reviewing a Request
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator  
**Description:** Shows the maker, reason, reference document, before and after values, and warnings.  
**Business rules:** BR-CORP-013, BR-CORP-015 · **User story:** US-CORP-014  
**Preconditions:** The `corporate.admin.read` permission.  
**Main flow:**
1. The signer opens the request.
2. The system shows the differences and the digest.

**Alternative flow:** Available warnings: `MFA_WEAKENED`, `NO_LIMITS`, `LIMIT_REMOVED`, and `FINAL_ACTION`. Personal data of initial admins is shown only until it is erased (FR-AUD-002).  
**Exception flow:** Not found → `ERR-CCR-001`.  
**Postconditions:** No data changes.

### FR-CHG-003: Approving a Request
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (signer)  
**Description:** Approval and application happen in one database transaction.  
**Business rules:** BR-CORP-001, BR-CORP-002, BR-CORP-014, BR-CORP-015 · **User story:** US-CORP-002  
**Preconditions:** The request is `PENDING`; the signer is not the maker; permission `corporate.change.approve`; an AAL2 token.  
**Main flow:**
1. Check the permission with Authority without caching.
2. For registrations and admin corrections, repeat `ValidateInitialAdmins`.
3. Lock the request and its subject; check status, validity, digest, and `base_version`.
4. Apply the change, write history, and write events to the outbox.

**Alternative flow:** —  
**Exception flow:** The maker themselves → `ERR-CCR-002`; already decided → `ERR-CCR-003`; digest differs → `ERR-CCR-004`; expired → `ERR-CCR-005`; version changed → `ERR-CCR-006`; AAL1 → `ERR-CCR-009`; admins refused by Identity → `ERR-CORP-006`; Identity unavailable → `ERR-CCR-011`.  
**Postconditions:** The request is `APPROVED` and the change is in effect, or nothing changed.

### FR-CHG-004: Rejecting a Request
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (signer)  
**Description:** The signer rejects with a reason.  
**Business rules:** BR-CORP-001, BR-CORP-015 · **User story:** US-CORP-014  
**Preconditions:** Same as FR-CHG-003.  
**Main flow:**
1. The signer enters a reason.
2. Status becomes `REJECTED` and the maker is notified.

**Alternative flow:** —  
**Exception flow:** No reason → `ERR-REQUEST-003`; the maker themselves → `ERR-CCR-002`.  
**Postconditions:** The data in effect is unchanged; the subject can be submitted again.

### FR-CHG-005: Cancelling a Request
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (maker)  
**Description:** The maker withdraws their own request.  
**Business rules:** BR-CORP-007 · **User story:** US-CORP-014  
**Preconditions:** The request is `PENDING` and belongs to that maker.  
**Main flow:**
1. The maker chooses cancel.
2. Status becomes `CANCELLED`.

**Alternative flow:** —  
**Exception flow:** Not the maker → `ERR-CCR-001`; not `PENDING` → `ERR-CCR-003`.  
**Postconditions:** The subject can be submitted again.

### FR-CHG-006: Expiry and Staleness
**Priority:** Must · **Stage:** MVP · **Actor:** Scheduler, system  
**Description:** A request that is too old or no longer applicable cannot be approved.  
**Business rules:** BR-CORP-007 · **User story:** US-CORP-014  
**Preconditions:** The request is `PENDING`.  
**Main flow:**
1. The scheduler marks those older than 7 days as `EXPIRED`.
2. At approval, a changed `base_version` or a taken identifier makes the status `STALE`.

**Alternative flow:** The scheduler is late: validity is still checked at approval.  
**Exception flow:** —  
**Postconditions:** The maker creates a new request if it is still needed.

### FR-CHG-007: Saving a Draft
**Priority:** Should · **Stage:** MVP · **Actor:** Bank Administrator (maker)  
**Description:** The maker saves unfinished input and continues it later. Applies to all request types.  
**Business rules:** BR-CORP-013, BR-CORP-018 · **User story:** US-CORP-017  
**Preconditions:** The `corporate.change.submit` permission.  
**Main flow:**
1. The maker saves the input; it may be incomplete.
2. The system checks only the format and size, then stores it encrypted.
3. The maker opens the draft, completes it, and submits (FR-CHG-001).
4. The draft is deleted in the same transaction that creates the request.

**Alternative flow:** The maker discards the draft. A draft unchanged for 30 days [P] is deleted automatically.  
**Exception flow:** The draft does not exist or belongs to someone else → `ERR-CCR-012`; `revision` is outdated → `ERR-CCR-013`.  
**Postconditions:** No corporate, identity, request, or event is created, and the Company Code is not reserved.

## 8.8 Integration and Audit

### FR-INT-001: Providing Status and Reconciliation
**Priority:** Must · **Stage:** MVP · **Actor:** Identity, Transaction, other registered modules  
**Description:** Provides one corporate's status and a list of all corporates' versions for reconciliation.  
**Business rules:** BR-CORP-013, BR-CORP-014 · **User story:** US-CORP-016  
**Preconditions:** The caller is registered for the RPC.  
**Main flow:**
1. The caller requests `GetCorporate` or `ListCorporates`.
2. Corporate returns data without personal contacts.

**Alternative flow:** `ListCorporates` uses a cursor so it stays stable as data grows.  
**Exception flow:** Not found → `ERR-CORP-001`.  
**Postconditions:** No data changes.

### FR-AUD-001: Change History
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator  
**Description:** Records every change, decision, and onboarding step with its actor and time.  
**Business rules:** BR-CORP-009, BR-CORP-013 · **User story:** US-CORP-015  
**Preconditions:** The `corporate.admin.read` permission.  
**Main flow:**
1. The Bank Administrator opens the corporate's history.
2. The system shows the newest entries first.

**Alternative flow:** —  
**Exception flow:** Corporate does not exist → `ERR-CORP-001`.  
**Postconditions:** History cannot be changed or deleted.

### FR-AUD-002: Erasing Initial Admin Personal Data
**Priority:** Should · **Stage:** MVP · **Actor:** Scheduler  
**Description:** Initial admin personal data is erased from the request because Identity owns it.  
**Business rules:** BR-CORP-013 · **User story:** US-CORP-015  
**Preconditions:** Onboarding is `COMPLETED` or `CANCELLED`, or the request ended without approval.  
**Main flow:**
1. After 30 days [P], the encrypted content is cleared.
2. The digest, roles, and `identity_id` are kept.

**Alternative flow:** —  
**Exception flow:** —  
**Postconditions:** The request remains auditable without personal data.

## 8.9 Business Rules

| ID | Rule | Status |
|---|---|---|
| BR-CORP-001 | Every change is submitted by one maker and approved by one different signer; the rule cannot be configured | [C] |
| BR-CORP-002 | Maker and signer of corporate changes are Bank Administrators in the MVP | [P] |
| BR-CORP-003 | The Company Code is unique, immutable, and never reused, even after the corporate is closed | [P] |
| BR-CORP-004 | One tax ID belongs to only one corporate that is not `CLOSED` | [P], OQ-01 |
| BR-CORP-005 | A registration contains at least one maker admin and one signer admin, who are two different people | [C] |
| BR-CORP-006 | One initial admin holds exactly one initial role | [P] |
| BR-CORP-007 | A corporate has at most one `PENDING` request | [P] |
| BR-CORP-008 | `SUSPENDED` must have a reason and `CLOSED` cannot be reopened | [P] |
| BR-CORP-009 | Corporate data and history are not deleted when the corporate is closed | [P], OQ-07 |
| BR-CORP-010 | A transaction type without a limit is refused; no limit does not mean unlimited | [P] |
| BR-CORP-011 | The per-transaction limit does not exceed the daily limit | [P] |
| BR-CORP-012 | `required_signers` is always 1 | [C] |
| BR-CORP-013 | Personal data is not written to events, logs, or history | [P] |
| BR-CORP-014 | Every change to a corporate increments `version`, which becomes `source_version` at consumers | [C] |
| BR-CORP-015 | Permissions are checked with Authority without caching and refused when Authority is unavailable | [C] |
| BR-CORP-016 | Approved onboarding content can only be replaced through a new request | [P] |
| BR-CORP-017 | MFA is required by default | [P] |
| BR-CORP-018 | A draft is visible only to its author, locks nothing, and is fully validated on submission | [P] |

---

# 9. User Stories & Acceptance Criteria

All user stories belong to the Corporate bounded context.

## US-CORP-001 — Registering a New Corporate
**As a** Bank Administrator (maker), **I want** to submit corporate data together with its initial admins and their roles, **so that** the corporate is ready to use without a second request.

**Description:** One form produces one `REGISTER_CORPORATE` request.  
**Requirements:** FR-REG-001, FR-REG-003, FR-ONB-001, FR-CHG-001  
**Business rules:** BR-CORP-003, BR-CORP-004, BR-CORP-005, BR-CORP-006  
**Dependencies:** Authority (`CheckPermission`), Identity (`ValidateInitialAdmins`)

**Acceptance Criteria:**
- **Given** Company Code `ACME01` is unused and there is one admin per role, **When** the maker submits, **Then** the request is `PENDING` and no corporate or identity has been created.
- **Given** the code is written as ` acme01 `, **When** the maker submits, **Then** the system stores it as `ACME01`.

**Negative scenarios:**
- Both admins have the `corporate_admin` role → `ERR-CORP-005`.
- The Company Code was used by a closed corporate → `ERR-CORP-002`.
- An admin's email is used by another identity → `ERR-CORP-006`.

## US-CORP-002 — Approving a Registration
**As a** Bank Administrator (signer), **I want** to review and approve a registration submitted by my colleague, **so that** only legitimate corporates enter the platform.

**Description:** Approval activates the corporate immediately.  
**Requirements:** FR-REG-002, FR-CHG-003  
**Business rules:** BR-CORP-001, BR-CORP-002, BR-CORP-015  
**Dependencies:** Authority, Identity

**Acceptance Criteria:**
- **Given** a `PENDING` request from another maker, **When** a signer with AAL2 approves the digest they saw, **Then** the corporate is `ACTIVE`, onboarding starts, and `CorporateRegistered` is sent.
- **Given** approval fails midway through saving, **When** the database transaction rolls back, **Then** the request stays `PENDING` and no corporate is created.

**Negative scenarios:**
- The maker approves their own request → `ERR-CCR-002`.
- An AAL1 token → `ERR-CCR-009`.
- Authority is unavailable → `ERR-CCR-008`.

## US-CORP-003 — Initial Admins Ready to Work
**As a** Corporate Admin, **I want** to receive an account with the right role once my corporate is approved, **so that** I can start managing users right away.

**Description:** Onboarding runs automatically after approval.  
**Requirements:** FR-ONB-001, FR-ONB-002  
**Business rules:** BR-CORP-005, BR-CORP-006  
**Dependencies:** Identity (`CreateInitialAdmins`), Authority (`AssignInitialRoles`), Authentication (initial passwords)

**Acceptance Criteria:**
- **Given** a registration with two admins is approved, **When** onboarding completes, **Then** both identities exist in Identity, each has its role, and initial passwords are sent.
- **Given** Identity created the admins but the reply was lost, **When** the worker retries with the same `onboarding_id`, **Then** there are no duplicate admins and the same `identity_id` values are returned.

**Negative scenarios:**
- Identity has not received `CorporateRegistered` yet → the worker retries; status stays `WAITING_IDENTITY`.

## US-CORP-004 — Handling a Failed Onboarding
**As a** Bank Administrator (maker), **I want** to know why it failed and continue it, **so that** the corporate is not left half finished.

**Description:** Two ways out: resume the same step, or replace the admin list.  
**Requirements:** FR-ONB-003, FR-ONB-004  
**Business rules:** BR-CORP-001, BR-CORP-016  
**Dependencies:** Identity, Authority, Notification

**Acceptance Criteria:**
- **Given** Identity refuses because an email is taken, **When** the maker replaces the admin and the signer approves, **Then** onboarding returns to `WAITING_IDENTITY` with the new list.
- **Given** Authority refuses because the role is not set up, **When** the problem is fixed and the maker resumes, **Then** the Authority step runs again without recreating admins.

**Negative scenarios:**
- Replacing admins after their identities were created → `ERR-CORP-007`.

## US-CORP-005 — Searching and Viewing Corporates
**As a** Bank Administrator, **I want** to find a corporate and see its condition, **so that** I can answer customer questions.

**Description:** A filtered list and a detail page.  
**Requirements:** FR-REG-004, FR-PRF-001  
**Business rules:** BR-CORP-015  
**Dependencies:** Authority

**Acceptance Criteria:**
- **Given** there are three `SUSPENDED` corporates, **When** I filter by that status, **Then** only those three appear.

**Negative scenarios:**
- Without the `corporate.admin.read` permission → `ERR-CCR-007`.

## US-CORP-006 — Changing Corporate Data
**As a** Bank Administrator (maker), **I want** to submit address or contact changes based on an official letter, **so that** corporate data stays correct.

**Description:** Uses an `UPDATE_PROFILE` request.  
**Requirements:** FR-PRF-002, FR-CHG-001  
**Business rules:** BR-CORP-007, BR-CORP-013, BR-CORP-014  
**Dependencies:** Authority

**Acceptance Criteria:**
- **Given** a new address is submitted, **When** the request is still `PENDING`, **Then** the old address is still shown as the data in effect.
- **Given** the request is approved, **When** the data is applied, **Then** `version` increases by one and `CorporateUpdated` is sent without contact data.

**Negative scenarios:**
- The corporate still has another request → `ERR-CCR-010`.
- The new values equal the old values → `ERR-CORP-010`.

## US-CORP-007 — Viewing My Own Corporate
**As a** Corporate Admin / Corporate SysAdmin, **I want** to see my corporate's data, policies, and limits, **so that** I know the limits in force and can ask for corrections.

**Description:** Read-only; changes go through the bank in the MVP.  
**Requirements:** FR-PRF-001  
**Business rules:** BR-CORP-015  
**Dependencies:** Authority

**Acceptance Criteria:**
- **Given** I am logged in as an admin of corporate A, **When** I open the corporate data, **Then** only corporate A's data is shown.

**Negative scenarios:**
- Adding another corporate's `corporate_id` to the request does not change the result.

## US-CORP-008 — Suspending a Corporate
**As a** Bank Administrator (maker), **I want** to temporarily stop a corporate's access, **so that** risk is contained during an investigation.

**Description:** A reason must be selected from the available categories.  
**Requirements:** FR-LIF-001  
**Business rules:** BR-CORP-001, BR-CORP-008  
**Dependencies:** Identity, Authentication, Transaction

**Acceptance Criteria:**
- **Given** the corporate is `ACTIVE`, **When** the suspension is approved, **Then** status is `SUSPENDED` and `CorporateSuspended` is sent, so Identity suspends its users' access.

**Negative scenarios:**
- The corporate is already `SUSPENDED` → `ERR-CORP-004`.
- The reason is empty → `ERR-REQUEST-003`.

## US-CORP-009 — Reactivating a Corporate
**As a** Bank Administrator (maker), **I want** to reactivate a corporate whose investigation is finished, **so that** its users can work again.

**Description:** Users who were suspended individually are not affected.  
**Requirements:** FR-LIF-002  
**Business rules:** BR-CORP-008  
**Dependencies:** Identity

**Acceptance Criteria:**
- **Given** the corporate is `SUSPENDED` and one of its users is suspended by Fraud, **When** the reactivation is approved, **Then** the corporate is `ACTIVE`, while that user stays suspended.

**Negative scenarios:**
- The corporate is `CLOSED` → `ERR-CORP-004`.

## US-CORP-010 — Closing a Corporate
**As a** Bank Administrator (maker), **I want** to close a corporate that is no longer a customer, **so that** no access remains.

**Description:** Final and cannot be undone after approval.  
**Requirements:** FR-LIF-003  
**Business rules:** BR-CORP-008, BR-CORP-009  
**Dependencies:** Identity, Product License, Account Management

**Acceptance Criteria:**
- **Given** the corporate is `ACTIVE` or `SUSPENDED`, **When** the closure is approved, **Then** status is `CLOSED`, `CorporateClosed` is sent, and the bank can still view the data.
- **Given** onboarding is not finished, **When** the closure is approved, **Then** onboarding becomes `CANCELLED` and the worker stops.

**Negative scenarios:**
- Submitting any change after closure → `ERR-CORP-004`.

## US-CORP-011 — Setting Corporate Limits
**As a** Bank Administrator (maker), **I want** to set limits per transaction type and currency, **so that** each corporate's risk exposure is controlled.

**Description:** The limit list is sent in full and replaces the old one.  
**Requirements:** FR-LIM-001  
**Business rules:** BR-CORP-010, BR-CORP-011  
**Dependencies:** Authority

**Acceptance Criteria:**
- **Given** the domestic transfer daily limit is IDR 5 billion, **When** an increase to IDR 10 billion is approved, **Then** the next read returns IDR 10 billion and the limit version increments.

**Negative scenarios:**
- A per-transaction limit of IDR 6 billion with a daily limit of IDR 5 billion → `ERR-CORP-008`.

## US-CORP-012 — Using Corporate Limits
**As a** Transaction Module, **I want** to obtain the limit in force, **so that** transactions above the cap are refused.

**Description:** Transaction compares the limit with its own usage.  
**Requirements:** FR-LIM-002  
**Business rules:** BR-CORP-010  
**Dependencies:** Transaction Module

**Acceptance Criteria:**
- **Given** a limit exists for `DOMESTIC_TRANSFER` IDR, **When** `GetCorporateLimit` is called, **Then** the limit, version, and corporate status are returned.

**Negative scenarios:**
- The limit is not set → `ERR-CORP-009` and the transaction is refused.

## US-CORP-013 — Setting Corporate Policy
**As a** Bank Administrator (maker), **I want** to set the MFA requirement and the dormancy period, **so that** security matches the corporate's risk profile.

**Description:** Applies to all of the corporate's users.  
**Requirements:** FR-POL-001, FR-POL-002  
**Business rules:** BR-CORP-012, BR-CORP-017  
**Dependencies:** Identity, Authentication

**Acceptance Criteria:**
- **Given** MFA is required, **When** the maker submits a request to turn it off, **Then** the signer sees the `MFA_WEAKENED` warning before deciding.
- **Given** the policy is approved, **When** Authentication calls `GetMfaPolicy`, **Then** the new value is returned.

**Negative scenarios:**
- Dormancy of 10 days → `ERR-REQUEST-003`.

## US-CORP-014 — Reviewing, Rejecting, and Cancelling
**As a** Bank Administrator, **I want** to see the differences and then reject, or withdraw my own request, **so that** mistaken proposals do not take effect.

**Description:** Applies to all request types.  
**Requirements:** FR-CHG-002, FR-CHG-004, FR-CHG-005, FR-CHG-006  
**Business rules:** BR-CORP-001, BR-CORP-007  
**Dependencies:** Authority, Notification

**Acceptance Criteria:**
- **Given** a `PENDING` request, **When** the signer rejects with a reason, **Then** status is `REJECTED`, the maker sees the reason, and the data is unchanged.
- **Given** a request older than 7 days, **When** the signer tries to approve, **Then** the system returns `ERR-CCR-005`.

**Negative scenarios:**
- Someone else tries to cancel → `ERR-CCR-001`.
- The request has already been decided → `ERR-CCR-003`.

## US-CORP-015 — Tracing History
**As a** Bank Administrator, **I want** to see who changed what and when, **so that** auditors' questions can be answered.

**Description:** History covers changes, decisions, and onboarding steps.  
**Requirements:** FR-AUD-001, FR-AUD-002  
**Business rules:** BR-CORP-009, BR-CORP-013  
**Dependencies:** Audit

**Acceptance Criteria:**
- **Given** the limits were changed twice, **When** the history is opened, **Then** both changes appear with the maker, signer, reason, and before and after values.
- **Given** onboarding completed 30 days ago, **When** its registration request is opened, **Then** the admins' personal data is erased, while roles and the digest remain.

**Negative scenarios:**
- Changing or deleting history is refused by the database.

## US-CORP-016 — Reconciling Corporate Data
**As an** Identity Module, **I want** to compare my projection with Corporate's data, **so that** lost events can be detected.

**Description:** Run daily by Identity.  
**Requirements:** FR-INT-001  
**Business rules:** BR-CORP-014  
**Dependencies:** Identity

**Acceptance Criteria:**
- **Given** the Identity projection is one version behind, **When** Identity reads `ListCorporates`, **Then** the version difference is visible and the projection can be repaired.

**Negative scenarios:**
- An unregistered caller is refused with `PERMISSION_DENIED`.

## US-CORP-017 — Saving a Draft
**As a** Bank Administrator (maker), **I want** to save an unfinished registration form, **so that** my input is not lost while the corporate's data is incomplete.

**Description:** The same maker can continue the draft from another device.  
**Requirements:** FR-CHG-007  
**Business rules:** BR-CORP-013, BR-CORP-018  
**Dependencies:** Authority

**Acceptance Criteria:**
- **Given** the admin data is incomplete, **When** the maker saves a draft, **Then** the input is stored and no request is created.
- **Given** the draft is complete, **When** the maker submits it, **Then** a `PENDING` request is created and the draft is deleted.
- **Given** validation fails on submission, **When** the system refuses the submission, **Then** the draft is kept.

**Negative scenarios:**
- Another maker opens the draft → `ERR-CCR-012`.
- The draft is changed from two tabs → the second save gets `ERR-CCR-013`.

## 9.1 Traceability

| Requirement | Priority | User stories | Business rules |
|---|---|---|---|
| FR-REG-001 | Must | US-CORP-001 | BR-CORP-003, BR-CORP-004, BR-CORP-005, BR-CORP-006 |
| FR-REG-002 | Must | US-CORP-002 | BR-CORP-001, BR-CORP-010, BR-CORP-015 |
| FR-REG-003 | Must | US-CORP-001 | BR-CORP-003, BR-CORP-004 |
| FR-REG-004 | Must | US-CORP-005 | BR-CORP-015 |
| FR-PRF-001 | Must | US-CORP-005, US-CORP-007 | BR-CORP-013, BR-CORP-015 |
| FR-PRF-002 | Must | US-CORP-006 | BR-CORP-001, BR-CORP-004, BR-CORP-007, BR-CORP-014 |
| FR-ONB-001 | Must | US-CORP-001, US-CORP-003 | BR-CORP-005, BR-CORP-006 |
| FR-ONB-002 | Must | US-CORP-003 | BR-CORP-005, BR-CORP-013, BR-CORP-016 |
| FR-ONB-003 | Must | US-CORP-004 | BR-CORP-016 |
| FR-ONB-004 | Must | US-CORP-004 | BR-CORP-001, BR-CORP-005, BR-CORP-016 |
| FR-LIF-001 | Must | US-CORP-008 | BR-CORP-001, BR-CORP-008 |
| FR-LIF-002 | Must | US-CORP-009 | BR-CORP-001, BR-CORP-008 |
| FR-LIF-003 | Must | US-CORP-010 | BR-CORP-001, BR-CORP-008, BR-CORP-009 |
| FR-LIM-001 | Must | US-CORP-011 | BR-CORP-001, BR-CORP-010, BR-CORP-011 |
| FR-LIM-002 | Must | US-CORP-012 | BR-CORP-010 |
| FR-POL-001 | Must | US-CORP-013 | BR-CORP-001, BR-CORP-012, BR-CORP-017 |
| FR-POL-002 | Must | US-CORP-013 | BR-CORP-017 |
| FR-CHG-001 | Must | US-CORP-001, US-CORP-006 | BR-CORP-001, BR-CORP-002, BR-CORP-007, BR-CORP-015 |
| FR-CHG-002 | Must | US-CORP-014 | BR-CORP-013, BR-CORP-015 |
| FR-CHG-003 | Must | US-CORP-002 | BR-CORP-001, BR-CORP-002, BR-CORP-014, BR-CORP-015 |
| FR-CHG-004 | Must | US-CORP-014 | BR-CORP-001, BR-CORP-015 |
| FR-CHG-005 | Must | US-CORP-014 | BR-CORP-007 |
| FR-CHG-006 | Must | US-CORP-014 | BR-CORP-007 |
| FR-CHG-007 | Should | US-CORP-017 | BR-CORP-013, BR-CORP-018 |
| FR-INT-001 | Must | US-CORP-016 | BR-CORP-013, BR-CORP-014 |
| FR-AUD-001 | Must | US-CORP-015 | BR-CORP-009, BR-CORP-013 |
| FR-AUD-002 | Should | US-CORP-015 | BR-CORP-013 |

---

# 10. Architecture

Architecture style, technology, directory structure, and networking follow §2, §3, and §5 of the Platform Conventions. This section covers only what is specific to Corporate.

## 10.1 System Context Diagram

```mermaid
flowchart LR
    BA(["Bank Administrator"])
    CA(["Corporate Admin / SysAdmin"])
    CO["Corporate Service"]
    PLAT["Other platform modules<br/>Identity, Authority, Authentication, Transaction"]
    SUP["Supporting modules<br/>Notification, Audit"]
    BA -->|"manage corporates"| CO
    CA -->|"view own corporate"| CO
    CO <-->|"onboarding, status, limits, policy"| PLAT
    CO -->|"event"| SUP
```

## 10.2 Container Diagram

```mermaid
flowchart TB
    BPB["Bank Administration Portal BFF<br/>(Laravel)"]
    CPB["Corporate Portal BFF<br/>(Next.js)"]
    KG["Kong"]
    subgraph CORP["Corporate Service"]
        API["Corporate Service (Go)<br/>REST + gRPC + worker"]
        DB[("PostgreSQL<br/>corporate")]
    end
    RD[("Redis")]
    KF{{"Kafka"}}
    IDS["Identity Service"]
    AZS["Authority Service"]
    BPB --> KG
    CPB --> KG
    KG -->|REST| API
    API --> DB
    API -->|"response catalog"| RD
    API -->|outbox relay| KF
    API -->|gRPC| IDS
    API -->|gRPC| AZS
```

There are no new infrastructure components: all of them are already in the Platform Conventions.

## 10.3 Component Diagram

```mermaid
flowchart TB
    subgraph D["delivery"]
        H["REST handler"]
        G["gRPC handler"]
        S["scheduler, onboarding worker"]
    end
    subgraph U["usecase"]
        U1["requests and decisions"]
        U2["onboarding progress"]
        U3["read corporate, limits, policy"]
    end
    subgraph M["domain"]
        M1["Corporate, CorporateLimitSet"]
        M2["CorporateOnboarding"]
        M3["CorporateChangeRequest"]
    end
    subgraph R["repository"]
        R1["postgres, outbox"]
        R2["grpcclient: Identity, Authority"]
        R3["crypto"]
    end
    H --> U1
    H --> U3
    G --> U3
    S --> U1
    S --> U2
    U1 --> M1
    U1 --> M2
    U1 --> M3
    U2 --> M2
    U3 --> M1
    U1 --> R1
    U1 --> R2
    U1 --> R3
    U2 --> R1
    U2 --> R2
    U3 --> R1
```

Arrows from use cases to repositories go through ports; the domain does not know the adapters.

## 10.4 Service Dependency Diagram

```mermaid
flowchart LR
    AU["Authentication"] -->|GetMfaPolicy| CO["Corporate"]
    TX["Transaction"] -->|"GetCorporate, GetCorporateLimit"| CO
    CO -->|"ValidateInitialAdmins, CreateInitialAdmins"| ID["Identity"]
    CO -->|"CheckPermission, AssignInitialRoles"| AZ["Authority"]
    ID -->|"ListCorporates (daily)"| CO
    ID -->|CheckPermission| AZ
```

Corporate and Identity call each other, but never within one request: Identity's call to Corporate is only the daily reconciliation. The login path depends only on `GetMfaPolicy`, which has a cache and a fallback value.

## 10.5 Consistency, Failures, and Idempotency

| Need | Approach |
|---|---|
| Approval and application | One database transaction; strong consistency |
| Propagating status and limits | Outbox and Kafka; eventual consistency |
| Onboarding | An orchestrated saga: progress is stored after each step, with no distributed transaction |
| Calls to other modules | Made outside database transactions so locks do not wait on the network |
| Repeated onboarding calls | `onboarding_id` is the idempotency key; the receiver returns the same result |
| Duplicate submissions | One `PENDING` request per `lock_key`, enforced by a unique index |
| Workers on several instances | `SELECT … FOR UPDATE SKIP LOCKED` with a lease |
| Compensation | No automatic rollback: created admins are not deleted; onboarding resumes after the fix |

Observability follows the Platform Conventions; module-specific metrics are in §17.1.

---

# 11. REST API Design and Internal Contracts

The response contract follows §7 of the Platform Conventions: business errors use HTTP 200 and all scalars are strings. Unless stated otherwise, these rules apply to every endpoint:

- **Header:** `Authorization: Bearer <token>` to Kong; the service receives `X-Authenticated-User`. `Content-Type: application/json` for bodies.
- **HTTP status:** 200 for success and business errors; 401 when the user context is invalid; 429 and 5xx per the Platform Conventions.
- **Common errors:** `ERR-CCR-007`, `ERR-CCR-008`, `ERR-REQUEST-*` are not repeated in the tables.

## 11.1 Permissions and Error Codes

| Permission | Granted to |
|---|---|
| `corporate.admin.read` | Bank Administrator |
| `corporate.change.submit` | Bank Administrator (maker) |
| `corporate.change.approve` | Bank Administrator (signer) |
| `corporate.profile.read` | Corporate Admin, Corporate SysAdmin |

| Code | Meaning |
|---|---|
| `ERR-CORP-001` | Corporate not found |
| `ERR-CORP-002` | Company Code is or was in use |
| `ERR-CORP-003` | Tax ID is already registered to another corporate |
| `ERR-CORP-004` | The corporate status does not allow this action |
| `ERR-CORP-005` | The initial admin composition does not qualify |
| `ERR-CORP-006` | Initial admins refused by Identity; details in `data.violations` |
| `ERR-CORP-007` | The onboarding status does not allow this action |
| `ERR-CORP-008` | Invalid limits |
| `ERR-CORP-009` | Limit not set |
| `ERR-CORP-010` | No difference from the data in effect |
| `ERR-CCR-001` | Request not found |
| `ERR-CCR-002` | A maker cannot decide their own request |
| `ERR-CCR-003` | The request is no longer `PENDING` |
| `ERR-CCR-004` | The digest does not match the request content |
| `ERR-CCR-005` | The request has expired |
| `ERR-CCR-006` | The request is stale because the data in effect has changed |
| `ERR-CCR-007` | Not authorized |
| `ERR-CCR-008` | Permission check unavailable; try again |
| `ERR-CCR-009` | MFA required (AAL2) |
| `ERR-CCR-010` | The subject still has a `PENDING` request |
| `ERR-CCR-011` | Admin check with Identity unavailable; try again |
| `ERR-CCR-012` | Draft not found or not owned by the caller |
| `ERR-CCR-013` | Outdated draft `revision` |

## 11.2 Bank Administrator API

Accepts only tokens whose `aud` is the Bank Administration Portal. All paths start with `/api/v1/corporate/admin`.

| ID | Method and path | Purpose | Permission | Specific errors |
|---|---|---|---|---|
| API-CORP-01 | `GET /corporates` | List. Query: `name`, `company_code`, `cif_number`, `status`, `onboarding_status`, `page`, `page_size` (max. 100) | `corporate.admin.read` | — |
| API-CORP-02 | `GET /corporates/{corporate_id}` | Detail, policies, limits, and open request | `corporate.admin.read` | `ERR-CORP-001` |
| API-CORP-03 | `GET /corporates/{corporate_id}/history` | History. Query: `page`, `page_size` | `corporate.admin.read` | `ERR-CORP-001` |
| API-CORP-04 | `GET /corporates/{corporate_id}/onboarding` | Onboarding progress | `corporate.admin.read` | `ERR-CORP-001` |
| API-CORP-05 | `POST /corporates/{corporate_id}/onboarding/resume` | Resume the failed step. Body `{}` | `corporate.change.submit` | `ERR-CORP-001`, `ERR-CORP-007` |
| API-CORP-06 | `POST /change-requests` | Submit a change | `corporate.change.submit` | `ERR-CORP-001..008`, `ERR-CORP-010`, `ERR-CCR-010..013` |
| API-CORP-07 | `GET /change-requests` | Request list. Query: `status`, `request_type`, `corporate_id`, `mine`, `actionable`, `page`, `page_size` | `corporate.admin.read` | — |
| API-CORP-08 | `GET /change-requests/{request_id}` | Content, differences, warnings, and digest | `corporate.admin.read` | `ERR-CCR-001` |
| API-CORP-09 | `POST /change-requests/{request_id}/approve` | Approve and apply | `corporate.change.approve` | `ERR-CCR-001..006`, `ERR-CCR-009`, `ERR-CCR-011`, `ERR-CORP-006` |
| API-CORP-10 | `POST /change-requests/{request_id}/reject` | Reject. Body: `reason` | `corporate.change.approve` | `ERR-CCR-001..003`, `ERR-CCR-005`, `ERR-CCR-009` |
| API-CORP-11 | `POST /change-requests/{request_id}/cancel` | Cancel. Body `{}` | `corporate.change.submit` | `ERR-CCR-001`, `ERR-CCR-003` |

### Drafts

| ID | Method and path | Purpose | Permission | Specific errors |
|---|---|---|---|---|
| API-CORP-13 | `POST /change-request-drafts` | Create a draft | `corporate.change.submit` | — |
| API-CORP-14 | `GET /change-request-drafts` | List the caller's drafts. Query: `page`, `page_size` | `corporate.change.submit` | — |
| API-CORP-15 | `GET /change-request-drafts/{draft_id}` | Draft content | `corporate.change.submit` | `ERR-CCR-012` |
| API-CORP-16 | `PUT /change-request-drafts/{draft_id}` | Replace the draft content | `corporate.change.submit` | `ERR-CCR-012`, `ERR-CCR-013` |
| API-CORP-17 | `POST /change-request-drafts/{draft_id}/discard` | Discard the draft. Body `{}` | `corporate.change.submit` | `ERR-CCR-012` |

The body of API-CORP-13 and 16 is the same as API-CORP-06, but fields may be empty; API-CORP-16 adds `revision`. To submit a draft, call API-CORP-06 with the full content plus `draft_id` and `draft_revision`.

**API-CORP-16 — Request:**
```json
{
  "revision": "2",
  "request_type": "REGISTER_CORPORATE",
  "corporate_id": "",
  "reason": "",
  "reference_document": "",
  "payload": { "corporate": { "company_code": "ACME01", "legal_name": "PT Acme Nusantara" } }
}
```
**Response 200 (`data`):**
```json
{ "draft_id": "9d2e4f60-1a7b-4c35-8e90-2b3c4d5e6f04", "revision": "3", "updated_at": "2026-12-26T02:40:00Z" }
```

### Request types

| `request_type` | `corporate_id` | `payload` content | `reference_document` |
|---|---|---|---|
| `REGISTER_CORPORATE` | Empty | `corporate`, `policy`, `limits`, `initial_admins` | Required |
| `UPDATE_PROFILE` | Required | full `corporate` without `company_code` | Required |
| `UPDATE_POLICY` | Required | `policy` | Optional |
| `UPDATE_LIMITS` | Required | `limits` | Optional |
| `SUSPEND_CORPORATE` | Required | `reason_category` (`COMPLIANCE`, `CORPORATE_REQUEST`, `BANK_DECISION`) | Optional |
| `REACTIVATE_CORPORATE` | Required | `{}` | Optional |
| `CLOSE_CORPORATE` | Required | `{}` | Required |
| `CORRECT_INITIAL_ADMINS` | Required | `initial_admins` | Required |

### API-CORP-06 — POST /api/v1/corporate/admin/change-requests
**Validation:** `reason` 1–500 characters; 16-digit tax ID; valid email and mobile number (E.164); positive decimal amounts with at most 2 decimals; initial `role` is one of `corporate_admin`, `corporate_sysadmin`.
**Request:**
```json
{
  "request_type": "REGISTER_CORPORATE",
  "corporate_id": "",
  "reason": "New cash management customer",
  "reference_document": "ONB/2026/12/00123",
  "payload": {
    "corporate": {
      "company_code": "ACME01",
      "legal_name": "PT Acme Nusantara",
      "tax_id": "0012345678901000",
      "registration_number": "9120001234567",
      "cif_number": "1000234567",
      "addresses": [
        {
          "type": "REGISTERED",
          "street": "Jl. Jenderal Sudirman Kav. 1",
          "city": "Jakarta Selatan",
          "province": "DKI Jakarta",
          "postal_code": "12190",
          "country": "ID"
        }
      ],
      "contacts": [
        {
          "role": "PRIMARY",
          "name": "Dewi Lestari",
          "email": "dewi@acme.example",
          "phone": "+6281200000001"
        }
      ]
    },
    "policy": { "mfa_required": "true", "required_signers": "1", "dormancy_days": "90" },
    "limits": [
      {
        "transaction_type": "DOMESTIC_TRANSFER",
        "currency": "IDR",
        "per_transaction": "1000000000.00",
        "daily": "5000000000.00"
      }
    ],
    "initial_admins": [
      {
        "ref": "A1",
        "username": "budi.santoso",
        "full_name": "Budi Santoso",
        "position": "Finance Manager",
        "email": "budi@acme.example",
        "phone": "+6281200000002",
        "role": "corporate_admin"
      },
      {
        "ref": "A2",
        "username": "sari.wijaya",
        "full_name": "Sari Wijaya",
        "position": "Finance Director",
        "email": "sari@acme.example",
        "phone": "+6281200000003",
        "role": "corporate_sysadmin"
      }
    ]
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
    "request_id": "0f4b6c1e-1c1d-4a53-9a35-6a3c7e2d1b01",
    "status": "PENDING",
    "content_digest": "sha256:7c1d9a4e2b6f8035c1e4a7d0b3f6928e5c8b1d4f7a0e3c6b9d2f5a8e1c4b7d0a",
    "expires_at": "2027-01-02T03:00:00Z"
  }
}
```
**Response 200 (error):**
```json
{
  "code": "ERR-CORP-006",
  "code_client": "06",
  "title": "Initial Admin Not Accepted",
  "detail": "One or more initial admins cannot be registered.",
  "type": "https://corporate.bank.com/errors/ERR-CORP-006",
  "instance": "/api/v1/corporate/admin/change-requests",
  "trace_id": "a3f9b2c1-1234-5678-abcd-ef1234567890",
  "data": { "violations": [ { "ref": "A2", "field": "email", "reason": "ALREADY_USED" } ] }
}
```

### API-CORP-02 — GET /api/v1/corporate/admin/corporates/{corporate_id}
**Response 200 (`data`):**
```json
{
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "company_code": "ACME01",
  "legal_name": "PT Acme Nusantara",
  "tax_id": "0012345678901000",
  "registration_number": "9120001234567",
  "cif_number": "1000234567",
  "status": "ACTIVE",
  "suspension_reason": "",
  "onboarding_status": "COMPLETED",
  "policy": { "mfa_required": "true", "required_signers": "1", "dormancy_days": "90" },
  "limits": [
    {
      "transaction_type": "DOMESTIC_TRANSFER",
      "currency": "IDR",
      "per_transaction": "1000000000.00",
      "daily": "5000000000.00"
    }
  ],
  "limits_version": "1",
  "addresses": [
    {
      "type": "REGISTERED",
      "street": "Jl. Jenderal Sudirman Kav. 1",
      "city": "Jakarta Selatan",
      "province": "DKI Jakarta",
      "postal_code": "12190",
      "country": "ID"
    }
  ],
  "contacts": [
    { "role": "PRIMARY", "name": "Dewi Lestari", "email": "dewi@acme.example", "phone": "+6281200000001" }
  ],
  "open_request_id": "",
  "version": "1",
  "created_at": "2026-12-26T04:10:00Z"
}
```

### API-CORP-04 — GET /api/v1/corporate/admin/corporates/{corporate_id}/onboarding
**Response 200 (`data`):**
```json
{
  "onboarding_id": "b7f0c9d2-3e4a-4c8b-8d10-5a6e7f8c9d02",
  "status": "ACTION_REQUIRED",
  "failed_step": "IDENTITY",
  "failure_code": "ALREADY_USED",
  "failures": [ { "ref": "A2", "field": "email" } ],
  "admins": [
    { "ref": "A1", "role": "corporate_admin", "identity_id": "", "role_assigned": "false" },
    { "ref": "A2", "role": "corporate_sysadmin", "identity_id": "", "role_assigned": "false" }
  ],
  "updated_at": "2026-12-26T04:11:00Z"
}
```

### API-CORP-08 — GET /api/v1/corporate/admin/change-requests/{request_id}
**Response 200 (`data`):**
```json
{
  "request_id": "3a9e5d70-8b2c-4f61-9c4d-7e1f2a3b4c03",
  "request_type": "UPDATE_POLICY",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "status": "PENDING",
  "reason": "Requested by the corporate",
  "reference_document": "SRT/2026/12/0045",
  "maker_identity_id": "5b1e0c1a-0021-4c1e-9a10-000000000021",
  "submitted_at": "2026-12-26T05:00:00Z",
  "expires_at": "2027-01-02T05:00:00Z",
  "base_version": "1",
  "content_digest": "sha256:1b4e7a0d3c6f9258e1b4d7a0c3f6e9b2d5a8c1f4e7b0d3a6c9f2e5b8a1d4c7f0",
  "changes": [ { "path": "policy.mfa_required", "before": "true", "after": "false" } ],
  "warnings": [ { "code": "MFA_WEAKENED" } ]
}
```

### API-CORP-09 — POST /api/v1/corporate/admin/change-requests/{request_id}/approve
**Validation:** `content_digest` is required and must equal the digest shown to the signer.
**Request:**
```json
{ "content_digest": "sha256:1b4e7a0d3c6f9258e1b4d7a0c3f6e9b2d5a8c1f4e7b0d3a6c9f2e5b8a1d4c7f0" }
```
**Response 200 (`data`):**
```json
{
  "request_id": "3a9e5d70-8b2c-4f61-9c4d-7e1f2a3b4c03",
  "status": "APPROVED",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "corporate_version": "2",
  "applied_at": "2026-12-26T06:00:00Z"
}
```

### Other body examples
**API-CORP-06, `UPDATE_LIMITS`:**
```json
{
  "request_type": "UPDATE_LIMITS",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "reason": "Higher payment volume",
  "reference_document": "",
  "payload": {
    "limits": [
      {
        "transaction_type": "DOMESTIC_TRANSFER",
        "currency": "IDR",
        "per_transaction": "1000000000.00",
        "daily": "10000000000.00"
      }
    ]
  }
}
```
**API-CORP-10:**
```json
{ "reason": "The tax ID does not match the document" }
```

Lists (API-CORP-01, 03, 07) return `items`, `page`, `page_size`, and `total`. List items contain a summary without personal contacts. API-CORP-05, 10, and 11 return the ID and the latest status.

## 11.3 Corporate Portal API

Accepts only tokens that carry a `corporate_id`. There is no corporate parameter.

| ID | Method and path | Purpose | Permission | Specific errors |
|---|---|---|---|---|
| API-CORP-12 | `GET /api/v1/corporate/me` | Own corporate's profile, status, policies, and limits | `corporate.profile.read` | `ERR-CORP-001` |

`data` is the same as API-CORP-02, without `cif_number`, `open_request_id`, `onboarding_status`, and the suspension explanation.

## 11.4 Provided gRPC Contracts (`probopass.corporate.v1.InternalCorporateService`)

| RPC | Caller | Request | Response | Errors |
|---|---|---|---|---|
| `GetMfaPolicy` | Authentication | `corporate_id` | `mfa_required`, `version` | `ERR-CORP-001` |
| `GetCorporate` | Transaction | `corporate_id` | `corporate_id`, `company_code`, `legal_name`, `status`, `version` | `ERR-CORP-001` |
| `GetCorporateLimit` | Transaction | `corporate_id`, `transaction_type`, `currency` | `corporate_status`, `per_transaction`, `daily`, `limits_version` | `ERR-CORP-001`, `ERR-CORP-009` |
| `ListCorporates` | Identity | `cursor`, `page_size` | `items` (same content as the §13.2 payload), `next_cursor` | — |

Amounts are sent as decimal strings. New callers, such as Product License, are added when their PRD sets the need.

## 11.5 Required gRPC Contracts

| RPC | Owner | Request | Response | Status |
|---|---|---|---|---|
| `CheckPermission` | Authority | `identity_id`, `action`, `corporate_id`, `attributes` | allow / deny | [C] |
| `AssignInitialRoles` | Authority | `onboarding_id`, `corporate_id`, `assignments[]` (`identity_id`, `role`), `maker_identity_id`, `signer_identity_id` | success, safe to repeat; `IDENTITY_NOT_PROJECTED` is retryable | [P], Authority PRD |
| `ValidateInitialAdmins` | Identity | `company_code`, `admins[]` | `violations[]` | [P], Identity PRD §11.5 |
| `CreateInitialAdmins` | Identity | `onboarding_id`, `corporate_id`, `admins[]`, `reference_document`, `maker_identity_id`, `signer_identity_id` | `ref` → `identity_id`; `CORPORATE_NOT_PROJECTED` is retryable | [P], Identity PRD §11.5 |

`ValidateInitialAdmins` is only an early check and does not reserve usernames or emails. The final decision is still made by `CreateInitialAdmins`.

---

# 12. Database Design

## 12.1 Design Principles

- A PostgreSQL database dedicated to the Corporate Service; other modules do not access it.
- UUID primary keys; foreign keys only within this database. IDs from other modules are stored as plain values.
- Columns ending in `_enc` are encrypted by the service with AES-256-GCM because they hold personal data (§16.3).
- No hard deletes on corporates, requests, onboardings, and history; only drafts are permanently deleted. Addresses, contacts, and limits are replaced as a whole; old values remain in the requests.
- `version` for optimistic locking, and row locks at decision time.

## 12.2 Data Ownership

| Data | Table |
|---|---|
| Corporate, status, policy | `corporates` |
| Addresses and contacts | `corporate_addresses`, `corporate_contacts` |
| Limit | `corporate_limit_sets`, `corporate_limits` |
| Onboarding | `corporate_onboardings`, `corporate_onboarding_admins` |
| Requests and history | `change_requests`, `change_request_drafts`, `corporate_history` |
| Outbox and response catalog | `outbox`, `rc_feature`, `rc_general` (§7.4 and §9 of the Platform Conventions) |

This module consumes no events in the MVP, so `processed_events` is not needed yet.

## 12.3 Table Definitions

### change_requests
**Purpose:** all dual control requests. **Invariants:** signer differs from maker; one `PENDING` per `lock_key`; a rejection has a reason.

```sql
CREATE TABLE change_requests (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    request_type        VARCHAR(32) NOT NULL CHECK (request_type IN (
                            'REGISTER_CORPORATE', 'UPDATE_PROFILE', 'UPDATE_POLICY', 'UPDATE_LIMITS',
                            'SUSPEND_CORPORATE', 'REACTIVATE_CORPORATE', 'CLOSE_CORPORATE',
                            'CORRECT_INITIAL_ADMINS')),
    corporate_id        UUID,                    -- NULL for a registration not yet approved
    lock_key            VARCHAR(64) NOT NULL,    -- corporate_id, or 'code:' + Company Code for a registration
    base_version        BIGINT,                  -- corporate version, or limit version for UPDATE_LIMITS, at submission
    before_enc          BYTEA,
    after_enc           BYTEA NOT NULL,          -- request content without initial admins
    initial_admins_enc  BYTEA,                   -- cleared per FR-AUD-002
    summary             JSONB NOT NULL DEFAULT '{}',  -- changed fields without personal data
    content_digest      VARCHAR(80) NOT NULL,
    reason              VARCHAR(500) NOT NULL,
    reference_document  VARCHAR(128) NOT NULL DEFAULT '',
    status              VARCHAR(16) NOT NULL DEFAULT 'PENDING' CHECK (status IN (
                            'PENDING', 'APPROVED', 'REJECTED', 'CANCELLED', 'EXPIRED', 'STALE')),
    maker_id            UUID NOT NULL,           -- reference to Identity, not a foreign key
    submitted_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at          TIMESTAMPTZ NOT NULL,
    signer_id           UUID,
    decided_at          TIMESTAMPTZ,
    decision_reason     VARCHAR(500),
    CHECK (request_type = 'REGISTER_CORPORATE' OR (corporate_id IS NOT NULL AND base_version IS NOT NULL)),
    CHECK (status NOT IN ('APPROVED', 'REJECTED') OR (signer_id IS NOT NULL AND signer_id <> maker_id)),
    CHECK (status <> 'REJECTED' OR decision_reason IS NOT NULL)
);
CREATE UNIQUE INDEX uq_change_pending ON change_requests(lock_key) WHERE status = 'PENDING';
CREATE INDEX idx_change_corporate ON change_requests(corporate_id, submitted_at DESC);
CREATE INDEX idx_change_status ON change_requests(status, submitted_at DESC);
CREATE INDEX idx_change_expiry ON change_requests(expires_at) WHERE status = 'PENDING';
```

### corporates
**Purpose:** corporate identity, status, and policy. **Invariants:** Company Code is unique forever; tax ID is unique among those not closed; a reason exists only while `SUSPENDED`.

```sql
CREATE TABLE corporates (
    id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_code         VARCHAR(16) NOT NULL UNIQUE CHECK (company_code ~ '^[A-Z0-9]{4,16}$'),
    legal_name           VARCHAR(200) NOT NULL,
    tax_id               VARCHAR(16) NOT NULL CHECK (tax_id ~ '^[0-9]{16}$'),
    registration_number  VARCHAR(64) NOT NULL,
    cif_number           VARCHAR(32) NOT NULL,
    status               VARCHAR(16) NOT NULL DEFAULT 'ACTIVE' CHECK (status IN ('ACTIVE', 'SUSPENDED', 'CLOSED')),
    suspension_category  VARCHAR(32) CHECK (suspension_category IN ('COMPLIANCE', 'CORPORATE_REQUEST', 'BANK_DECISION')),
    status_changed_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    mfa_required         BOOLEAN NOT NULL DEFAULT TRUE,
    required_signers     INT NOT NULL DEFAULT 1 CHECK (required_signers = 1),
    dormancy_days        INT NOT NULL DEFAULT 90 CHECK (dormancy_days BETWEEN 30 AND 365),
    version              BIGINT NOT NULL DEFAULT 1,
    created_by_request   UUID NOT NULL UNIQUE REFERENCES change_requests(id),
    created_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    CHECK ((status = 'SUSPENDED') = (suspension_category IS NOT NULL))
);
CREATE UNIQUE INDEX uq_corporates_tax_id ON corporates(tax_id) WHERE status <> 'CLOSED';
CREATE INDEX idx_corporates_name ON corporates(lower(legal_name) text_pattern_ops);
CREATE INDEX idx_corporates_cif ON corporates(cif_number);
CREATE INDEX idx_corporates_status ON corporates(status, id);
```

### change_request_drafts
**Purpose:** input not yet submitted. Kept apart from `change_requests` because it may be incomplete and may be permanently deleted.

```sql
CREATE TABLE change_request_drafts (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    maker_id      UUID NOT NULL,
    request_type  VARCHAR(32) NOT NULL,
    corporate_id  UUID REFERENCES corporates(id),
    content_enc   BYTEA NOT NULL,
    revision      INT NOT NULL DEFAULT 1,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_drafts_maker ON change_request_drafts(maker_id, updated_at DESC);
CREATE INDEX idx_drafts_cleanup ON change_request_drafts(updated_at);
```

### corporate_addresses, corporate_contacts
**Purpose:** addresses and people the bank contacts. The need for a registered address and a primary contact is checked in the domain.

```sql
CREATE TABLE corporate_addresses (
    corporate_id  UUID NOT NULL REFERENCES corporates(id),
    address_type  VARCHAR(16) NOT NULL CHECK (address_type IN ('REGISTERED', 'CORRESPONDENCE')),
    street        VARCHAR(255) NOT NULL,
    city          VARCHAR(100) NOT NULL,
    province      VARCHAR(100) NOT NULL,
    postal_code   VARCHAR(16) NOT NULL,
    country       CHAR(2) NOT NULL DEFAULT 'ID',
    PRIMARY KEY (corporate_id, address_type)
);

CREATE TABLE corporate_contacts (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    corporate_id  UUID NOT NULL REFERENCES corporates(id),
    contact_role  VARCHAR(16) NOT NULL CHECK (contact_role IN ('PRIMARY', 'FINANCE', 'TECHNICAL')),
    name_enc      BYTEA NOT NULL,
    email_enc     BYTEA NOT NULL,
    phone_enc     BYTEA NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_contacts_corporate ON corporate_contacts(corporate_id);
```

### corporate_limit_sets, corporate_limits
**Purpose:** limits in force and their version. **Invariants:** one limit per transaction type and currency; the per-transaction limit does not exceed the daily limit.

```sql
CREATE TABLE corporate_limit_sets (
    corporate_id  UUID PRIMARY KEY REFERENCES corporates(id),
    version       BIGINT NOT NULL DEFAULT 1,
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE corporate_limits (
    corporate_id      UUID NOT NULL REFERENCES corporate_limit_sets(corporate_id),
    transaction_type  VARCHAR(64) NOT NULL,      -- code owned by Transaction (OQ-08 of the Workflow PRD)
    currency          CHAR(3) NOT NULL,
    per_transaction   NUMERIC(20,2) NOT NULL CHECK (per_transaction > 0),
    daily             NUMERIC(20,2) NOT NULL,
    PRIMARY KEY (corporate_id, transaction_type, currency),
    CHECK (daily >= per_transaction)
);
```

### corporate_onboardings, corporate_onboarding_admins
**Purpose:** onboarding progress. `source_request_id` points to the request holding the admin list in force. **Invariants:** one onboarding per corporate; the failed step is set only while `ACTION_REQUIRED`.

```sql
CREATE TABLE corporate_onboardings (
    id                 UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    corporate_id       UUID NOT NULL UNIQUE REFERENCES corporates(id),
    source_request_id  UUID NOT NULL REFERENCES change_requests(id),
    status             VARCHAR(20) NOT NULL DEFAULT 'WAITING_IDENTITY' CHECK (status IN (
                           'WAITING_IDENTITY', 'WAITING_AUTHORITY', 'ACTION_REQUIRED', 'COMPLETED', 'CANCELLED')),
    failed_step        VARCHAR(16) CHECK (failed_step IN ('IDENTITY', 'AUTHORITY')),
    failure            JSONB,                     -- code and admin refs, without personal data
    attempt_count      INT NOT NULL DEFAULT 0,
    next_attempt_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at       TIMESTAMPTZ,
    updated_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    CHECK ((status = 'ACTION_REQUIRED') = (failed_step IS NOT NULL)),
    CHECK ((status = 'COMPLETED') = (completed_at IS NOT NULL))
);
CREATE INDEX idx_onboarding_due ON corporate_onboardings(next_attempt_at)
    WHERE status IN ('WAITING_IDENTITY', 'WAITING_AUTHORITY');

CREATE TABLE corporate_onboarding_admins (
    onboarding_id     UUID NOT NULL REFERENCES corporate_onboardings(id),
    admin_ref         VARCHAR(8) NOT NULL,
    initial_role      VARCHAR(32) NOT NULL CHECK (initial_role IN ('corporate_admin', 'corporate_sysadmin')),
    identity_id       UUID UNIQUE,                -- set after Identity creates it
    role_assigned_at  TIMESTAMPTZ,
    PRIMARY KEY (onboarding_id, admin_ref),
    CHECK (role_assigned_at IS NULL OR identity_id IS NOT NULL)
);
```

### corporate_history
**Purpose:** an append-only trail. `UPDATE` and `DELETE` are refused through database privileges.

```sql
CREATE TABLE corporate_history (
    id            BIGSERIAL PRIMARY KEY,
    corporate_id  UUID NOT NULL REFERENCES corporates(id),
    request_id    UUID REFERENCES change_requests(id),
    action        VARCHAR(40) NOT NULL,
    actor_id      UUID,                           -- NULL for the system
    summary       JSONB NOT NULL DEFAULT '{}',    -- without personal data
    occurred_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_history_corporate ON corporate_history(corporate_id, id DESC);
```

## 12.4 ERD

```mermaid
erDiagram
    change_requests ||--o| corporates : "creates"
    corporates ||--|{ corporate_addresses : "has"
    corporates ||--|{ corporate_contacts : "has"
    corporates ||--|| corporate_limit_sets : "has"
    corporate_limit_sets ||--o{ corporate_limits : "contains"
    corporates ||--|| corporate_onboardings : "has"
    corporate_onboardings ||--|{ corporate_onboarding_admins : "contains"
    change_requests ||--o{ corporate_onboardings : "admin source"
    corporates ||--o{ corporate_history : "records"
    corporates |o--o{ change_request_drafts : "referenced by"
    change_requests ||--o{ corporate_history : "referenced by"
```

`change_requests.corporate_id` is deliberately not a foreign key: a registration is submitted before its corporate exists, and the value is set at approval.

## 12.5 Cross-Service References

| Reference | Owner | How it is maintained |
|---|---|---|
| `maker_id`, `signer_id` | Identity | From `X-Authenticated-User`, never from the body |
| `corporate_onboarding_admins.identity_id` | Identity | From the `CreateInitialAdmins` reply |
| `transaction_type` | Transaction | Format is checked; the code's existence is not validated yet (OQ-04) |
| `cif_number` | Core banking | Recorded from documents; not validated automatically yet (OQ-02) |

## 12.6 Data Lifecycle and Migration

- `CLOSED` corporates are kept until the retention period is decided (OQ-07).
- Migrations are ordered SQL files in the service repository and must be compatible with the previous application version.
- Moving existing corporates from a legacy system, if any, is still OQ-08.

---

# 13. Domain Events

The envelope, outbox, retries, and inbox follow §9 of the Platform Conventions with prefix `corporate.`, `source_service` `corporate-module`, and `event_version` `1.0`. The Kafka record key is `corporate_id`, so one corporate's events are always in order. For registration requests the key is `request_id` because no corporate exists yet.

## 13.1 Event List

| ID | Event | Trigger | Producer | Consumers |
|---|---|---|---|---|
| EVT-CORP-01 | `CorporateRegistered` | Registration approved | Corporate | Identity [C], Authority, Product License, Audit |
| EVT-CORP-02 | `CorporateUpdated` | Profile or policy changed | Corporate | Identity [C], Audit |
| EVT-CORP-03 | `CorporateSuspended` | Suspension approved | Corporate | Identity [C], Authority, Transaction, Product License, Audit |
| EVT-CORP-04 | `CorporateReactivated` | Reactivation approved | Corporate | Identity [C], Authority, Transaction, Product License, Audit |
| EVT-CORP-05 | `CorporateClosed` | Closure approved | Corporate | Identity [C], Transaction, Authority, Product License, Audit |
| EVT-CORP-06 | `CorporateLimitChanged` | Limits approved | CorporateLimitSet | Transaction, Audit |
| EVT-CORP-07 | `CorporateOnboardingCompleted` | All initial roles assigned | CorporateOnboarding | Notification, Audit |
| EVT-CORP-08 | `CorporateOnboardingActionRequired` | A step refused with a business error | CorporateOnboarding | Notification, Audit |
| EVT-CORP-09 | `CorporateChangeSubmitted` | Request created | CorporateChangeRequest | Notification, Audit |
| EVT-CORP-10 | `CorporateChangeApproved`, `CorporateChangeRejected`, `CorporateChangeCancelled`, `CorporateChangeExpired`, `CorporateChangeStale` | Request ended | CorporateChangeRequest | Notification, Audit |

There is no `CorporateActivated` event: `CorporateRegistered` already means active. The user, role, and license events in the brief belong to other modules.

## 13.2 CorporateRegistered / CorporateUpdated / CorporateSuspended / CorporateReactivated / CorporateClosed
**Business Meaning:** the corporate's latest state. All five use the same complete payload, so a consumer that misses one event recovers with the next.

```json
{
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "company_code": "ACME01",
  "legal_name": "PT Acme Nusantara",
  "status": "ACTIVE",
  "suspension_category": null,
  "required_signers": 1,
  "dormancy_days": 90,
  "mfa_required": true,
  "source_version": 1
}
```

Consumers ignore events whose `source_version` is not newer than theirs [C].

## 13.3 CorporateLimitChanged
**Business Meaning:** the limits in force have been replaced; types not listed no longer have a limit.

```json
{
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "limits_version": 2,
  "limits": [
    {
      "transaction_type": "DOMESTIC_TRANSFER",
      "currency": "IDR",
      "per_transaction": "1000000000.00",
      "daily": "10000000000.00"
    }
  ]
}
```

Limits provided at registration also emit this event.

## 13.4 CorporateOnboardingCompleted / CorporateOnboardingActionRequired
**Business Meaning:** initial admins are ready to work, or the bank must act.

```json
{
  "onboarding_id": "b7f0c9d2-3e4a-4c8b-8d10-5a6e7f8c9d02",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "status": "ACTION_REQUIRED",
  "failed_step": "IDENTITY",
  "failure_code": "ALREADY_USED",
  "maker_identity_id": "5b1e0c1a-0021-4c1e-9a10-000000000021"
}
```

## 13.5 CorporateChange*
**Business Meaning:** a request awaits a decision, or its final outcome. Only `CorporateChangeApproved` comes with a change.

```json
{
  "request_id": "3a9e5d70-8b2c-4f61-9c4d-7e1f2a3b4c03",
  "request_type": "UPDATE_POLICY",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "status": "APPROVED",
  "maker_identity_id": "5b1e0c1a-0021-4c1e-9a10-000000000021",
  "signer_identity_id": "5b1e0c1a-0022-4c1e-9a10-000000000022",
  "reason": "Requested by the corporate",
  "decision_reason": null,
  "changed_fields": ["policy.mfa_required"]
}
```

---

# 14. State Machines

## 14.1 Corporate Lifecycle

```mermaid
stateDiagram-v2
    [*] --> ACTIVE : Registration approved
    ACTIVE --> SUSPENDED : Suspension approved
    SUSPENDED --> ACTIVE : Reactivation approved
    ACTIVE --> CLOSED : Closure approved
    SUSPENDED --> CLOSED : Closure approved
    CLOSED --> [*]
```

| Transition | Guard | Side effects |
|---|---|---|
| → `ACTIVE` (registration) | Unique identifiers; qualifying initial admins | Onboarding created; `CorporateRegistered` |
| `ACTIVE` → `SUSPENDED` | Reason category provided | `CorporateSuspended` |
| `SUSPENDED` → `ACTIVE` | — | Reason category cleared; `CorporateReactivated` |
| → `CLOSED` | Reference document provided | Open onboarding cancelled; `CorporateClosed` |

**Invalid transitions:** all transitions from `CLOSED`, and transitions to the same status (`ERR-CORP-004`).

Awaiting approval is not a corporate status but the status of its request. Admin readiness is also not a corporate status but the onboarding status.

## 14.2 Onboarding Lifecycle

```mermaid
stateDiagram-v2
    [*] --> WAITING_IDENTITY : Registration approved
    WAITING_IDENTITY --> WAITING_AUTHORITY : All admins created
    WAITING_AUTHORITY --> COMPLETED : All roles assigned
    WAITING_IDENTITY --> ACTION_REQUIRED : Refused by Identity
    WAITING_AUTHORITY --> ACTION_REQUIRED : Refused by Authority
    ACTION_REQUIRED --> WAITING_IDENTITY : Admins replaced or resumed
    ACTION_REQUIRED --> WAITING_AUTHORITY : Resumed
    WAITING_IDENTITY --> CANCELLED : Corporate closed
    WAITING_AUTHORITY --> CANCELLED : Corporate closed
    ACTION_REQUIRED --> CANCELLED : Corporate closed
    COMPLETED --> [*]
    CANCELLED --> [*]
```

| Transition | Guard | Side effects |
|---|---|---|
| → `WAITING_AUTHORITY` | Every admin has an `identity_id` | History recorded |
| → `COMPLETED` | Every role is assigned | `CorporateOnboardingCompleted` |
| → `ACTION_REQUIRED` | A business error, not a network problem | `CorporateOnboardingActionRequired` |
| `ACTION_REQUIRED` → `WAITING_IDENTITY` | `failed_step` = `IDENTITY` | Attempts reset |
| `ACTION_REQUIRED` → `WAITING_AUTHORITY` | `failed_step` = `AUTHORITY` | Attempts reset |

**Invalid transitions:** replacing admins after `WAITING_AUTHORITY`, and all transitions from `COMPLETED` or `CANCELLED` (`ERR-CORP-007`).

If a corporate is closed while a `CreateInitialAdmins` call is running, any admins created are deactivated by Identity through `CorporateClosed`.

## 14.3 Change Request Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING : Submitted by the maker
    PENDING --> APPROVED : Approved by another signer
    PENDING --> REJECTED : Rejected by the signer
    PENDING --> CANCELLED : Cancelled by the maker
    PENDING --> EXPIRED : Older than 7 days
    PENDING --> STALE : Data in effect changed
    APPROVED --> [*]
    REJECTED --> [*]
    CANCELLED --> [*]
    EXPIRED --> [*]
    STALE --> [*]
```

| Transition | Guard | Side effects |
|---|---|---|
| → `APPROVED` | Signer ≠ maker, permission, AAL2, matching digest, not expired | Change applied in the same transaction |
| → `REJECTED` | Signer ≠ maker, permission, AAL2, reason provided | Maker notified |
| → `CANCELLED` | The actor is the maker | — |
| → `EXPIRED`, `STALE` | System | Maker notified |

**Invalid transitions:** all transitions from a final status (`ERR-CCR-003`).

---

# 15. Sequence Diagrams

The diagrams simplify the BFF and Kong into one participant, and the outbox relay into an arrow to Kafka. Role assignment and product license flows are in the Authority and Product License PRDs.

## 15.1 Submitting a Registration

```mermaid
sequenceDiagram
    actor MK as Bank Administrator (maker)
    participant GW as BFF + Kong
    participant CO as Corporate Service
    participant AZ as Authority
    participant ID as Identity
    participant DB as PostgreSQL
    MK->>GW: Send registration form
    GW->>CO: POST /corporate/admin/change-requests
    CO->>AZ: CheckPermission(corporate.change.submit)
    AZ-->>CO: allow
    CO->>CO: Validate formats and admin composition
    CO->>ID: ValidateInitialAdmins
    alt An admin is refused
        ID-->>CO: violations
        CO-->>MK: ERR-CORP-006
    else All accepted
        ID-->>CO: OK
        CO->>DB: Store PENDING and outbox
        CO-->>MK: request_id and digest
    end
```

## 15.2 Approving a Registration and Activating the Corporate

```mermaid
sequenceDiagram
    actor SG as Bank Administrator (signer)
    participant CO as Corporate Service
    participant AZ as Authority
    participant ID as Identity
    participant DB as PostgreSQL
    participant KF as Kafka
    SG->>CO: POST …/approve (content_digest)
    CO->>AZ: CheckPermission(corporate.change.approve), no cache
    alt Authority unavailable
        CO-->>SG: ERR-CCR-008
    else Allowed
        AZ-->>CO: allow
        CO->>ID: ValidateInitialAdmins
        ID-->>CO: OK
        CO->>DB: BEGIN, lock the request
        CO->>CO: Check signer, status, validity, digest
        alt The signer is the maker
            CO->>DB: ROLLBACK
            CO-->>SG: ERR-CCR-002
        else Valid
            CO->>DB: Store corporate, limits, onboarding, history, outbox
            CO->>DB: COMMIT
            CO-->>SG: APPROVED, corporate_id
            CO->>KF: CorporateRegistered
            KF->>ID: Create corporate projection
        end
    end
```

## 15.3 Running Onboarding

```mermaid
sequenceDiagram
    participant WK as Onboarding worker
    participant DB as PostgreSQL
    participant ID as Identity
    participant AZ as Authority
    participant KF as Kafka
    participant AU as Authentication
    WK->>DB: Fetch WAITING_IDENTITY onboarding
    WK->>ID: CreateInitialAdmins(onboarding_id, admins)
    alt Corporate not projected yet
        ID-->>WK: CORPORATE_NOT_PROJECTED
        WK->>DB: Schedule the next attempt
    else All admins created
        ID-->>WK: ref and identity_id
        ID->>KF: IdentityCreated
        KF->>AU: Send initial passwords
        WK->>DB: WAITING_AUTHORITY
        WK->>AZ: AssignInitialRoles(onboarding_id, assignments)
        AZ-->>WK: OK
        WK->>DB: COMPLETED and outbox
        WK->>KF: CorporateOnboardingCompleted
    end
```

The initial password may arrive shortly before the role is assigned. An admin who logs in during that gap has no permissions yet, so this state is safe.

## 15.4 Failed and Corrected Onboarding

```mermaid
sequenceDiagram
    participant WK as Onboarding worker
    participant ID as Identity
    participant CO as Corporate Service
    actor MK as Bank Administrator (maker)
    actor SG as Bank Administrator (signer)
    WK->>ID: CreateInitialAdmins(onboarding_id, admins)
    ID-->>WK: ALREADY_USED (A2.email), no admin created
    WK->>CO: ACTION_REQUIRED (IDENTITY)
    CO-->>MK: Notice through Notification
    MK->>CO: CORRECT_INITIAL_ADMINS (full list)
    SG->>CO: Approve
    CO->>CO: Replace the admin list, back to WAITING_IDENTITY
    WK->>ID: CreateInitialAdmins(onboarding_id, new admins)
    ID-->>WK: identity_id
```

Identity stores the idempotency result only for successful calls, so the same `onboarding_id` can be used again after a refusal.

## 15.5 Updating the Profile

```mermaid
sequenceDiagram
    actor MK as Bank Administrator (maker)
    actor SG as Bank Administrator (signer)
    participant CO as Corporate Service
    participant DB as PostgreSQL
    participant KF as Kafka
    MK->>CO: UPDATE_PROFILE
    alt A PENDING request exists
        CO-->>MK: ERR-CCR-010
    else Accepted
        CO->>DB: Store PENDING, base_version = 1
        SG->>CO: Review differences, then approve
        CO->>DB: Lock the corporate, check version = 1
        alt Version has changed
            CO->>DB: STALE
            CO-->>SG: ERR-CCR-006
        else Same version
            CO->>DB: Apply, version = 2, history, outbox
            CO-->>SG: APPROVED
            CO->>KF: CorporateUpdated (source_version 2)
        end
    end
```

## 15.6 Suspending a Corporate

```mermaid
sequenceDiagram
    actor SG as Bank Administrator (signer)
    participant CO as Corporate Service
    participant KF as Kafka
    participant ID as Identity
    participant AU as Authentication
    participant TX as Transaction
    SG->>CO: Approve SUSPEND_CORPORATE
    CO->>CO: ACTIVE → SUSPENDED and outbox
    CO-->>SG: APPROVED
    CO->>KF: CorporateSuspended
    par
        KF->>ID: Effective identity status becomes SUSPENDED
        ID->>KF: CorporateIdentitiesSuspended
        KF->>AU: Revoke all of the corporate's sessions
    and
        KF->>TX: Refuse new transactions
    end
```

## 15.7 Closing a Corporate

```mermaid
sequenceDiagram
    actor SG as Bank Administrator (signer)
    participant CO as Corporate Service
    participant KF as Kafka
    participant ID as Identity
    SG->>CO: Approve CLOSE_CORPORATE
    alt Already CLOSED
        CO-->>SG: ERR-CCR-006
    else Still open
        CO->>CO: CLOSED, cancel open onboarding, outbox
        CO-->>SG: APPROVED
        CO->>KF: CorporateClosed
        KF->>ID: Deactivate all identities
    end
```

## 15.8 Changing and Using Limits

```mermaid
sequenceDiagram
    actor SG as Bank Administrator (signer)
    participant CO as Corporate Service
    participant KF as Kafka
    participant TX as Transaction
    SG->>CO: Approve UPDATE_LIMITS
    CO->>CO: Replace limits, limits_version = 2, outbox
    CO->>KF: CorporateLimitChanged
    KF->>TX: Clear the limit cache
    TX->>CO: GetCorporateLimit(DOMESTIC_TRANSFER, IDR)
    alt Limit exists
        CO-->>TX: per_transaction, daily, limits_version 2
        TX->>TX: Compare with daily usage
    else Not set
        CO-->>TX: ERR-CORP-009
        TX->>TX: Refuse the transaction
    end
```

## 15.9 MFA Policy at Login

```mermaid
sequenceDiagram
    participant AU as Authentication
    participant CO as Corporate Service
    AU->>AU: Check the policy cache
    alt Cache still valid
        AU->>AU: Use the cached value
    else Cache expired
        AU->>CO: GetMfaPolicy(corporate_id)
        alt Corporate answers
            CO-->>AU: mfa_required, version
        else Unavailable
            AU->>AU: Apply the strictest policy
        end
    end
```

---

# 16. Security Design

## 16.1 Threat Model

| Threat | Scenario | Control |
|---|---|---|
| Fictitious corporate | One insider registers a corporate and its admins | Dual control, reference documents, and history |
| Privilege escalation during onboarding | A role other than the initial roles is injected | Only two initial roles are accepted; Authority checks them again |
| Misuse of the onboarding RPCs | Another service creates admins without approval | Identity and Authority restrict the caller to Corporate, and only once per corporate |
| Content changed after review | The approved request is not what the signer saw | Digest required at approval |
| Weakened controls | MFA turned off or limits raised quietly | Dual control, warnings, and events to Audit |
| Cross-corporate access | An admin of corporate A reads B's data | The corporate comes only from the token context |

## 16.2 Authentication, Authorization, and Business Authority

| Layer | Question | Enforced by |
|---|---|---|
| Authentication | Who is the caller? | Authentication and Kong |
| Authorization | May they perform this action? | Authority (RBAC through `CheckPermission`) |
| Business authority | May they do so for this request? | Corporate: signer ≠ maker, status, and validity |

- **RBAC / ABAC.** RBAC is enough for the MVP. Maker and signer separation is a domain rule, so it holds even if one person has both permissions.
- **Tenant isolation.** `/admin/*` endpoints accept only bank portal tokens; the `/me` endpoint uses only the token's `corporate_id`.
- **`roles` in the token.** Not used for decisions because it can lag behind Authority.
- **Service to service.** Follows §5.2 of the Platform Conventions; callers are restricted per RPC (§11.4).

## 16.3 Data Protection

- Names, emails, and phone numbers are encrypted in `_enc` columns; connections use TLS per the Platform Conventions.
- Encryption uses AES-256-GCM inside the service, behind `CryptoPort` (AD-05). Each ciphertext carries its key ID and is bound to its column and row, so it cannot be opened after being moved elsewhere.
- Keys are kept in the service configuration file, which is not committed. A new key becomes active without re-encrypting old data; old keys are kept while any data still uses them.
- Events, logs, and history contain no personal data (BR-CORP-013).
- Initial admin data is erased from Corporate once it is no longer needed (FR-AUD-002).
- The digest is computed together with the `request_id` so personal values cannot be guessed by matching hashes.

## 16.4 Audit

Every change can be traced to its maker, signer, reason, reference document, and resulting version. Attempts to approve one's own request and denied access are logged as security events.

---

# 17. Non-Functional Requirements

Figures without another note are proposed targets [P], not SLAs. Values without a basis are marked TBD.

| ID | Aspect | Requirement | Target |
|---|---|---|---|
| NFR-CORP-01 | Performance | `GetMfaPolicy`; is on the login path, which targets < 3 seconds (US-001 of the Authentication PRD) | p99 < 50 ms |
| NFR-CORP-02 | Performance | `GetCorporate`, `GetCorporateLimit` | p99 < 50 ms |
| NFR-CORP-03 | Performance | Submission and approval, including calls to other modules | p99 < 1 second |
| NFR-CORP-04 | Availability | RPCs for Authentication and Transaction | 99.95% per month, same as Workflow |
| NFR-CORP-05 | Scalability | Stateless service; number of corporates and peak transactions | TBD (OQ-09) |
| NFR-CORP-06 | Reliability | Onboarding without business errors completes automatically after an outage ends | 100% |
| NFR-CORP-07 | Data consistency | Status changes reach Identity under normal conditions | < 5 seconds |
| NFR-CORP-08 | Security | Penetration tests cover self-approval, cross-corporate access, and the onboarding RPCs | No open critical or high findings |
| NFR-CORP-09 | Auditability | Every corporate version links to one request | 100% |
| NFR-CORP-10 | Maintainability | gRPC contracts stay backward compatible within `v1` | `buf breaking` passes |
| NFR-CORP-11 | Backup, restore, and disaster recovery | RPO, RTO, and restore test schedule | TBD (OQ-10) |

## 17.1 Corporate-Specific Observability

| Metric | Proposed alert |
|---|---|
| Onboardings in `ACTION_REQUIRED` | Not handled for > 1 business day |
| Age of the oldest `WAITING_*` onboarding | > 15 minutes |
| Self-approval attempts | Unusual increase |
| `GetMfaPolicy` failures | > 1% in 5 minutes |
| `ERR-CORP-009` from Transaction | Sudden increase after a limit change |
| Oldest outbox age | > 60 seconds |

---

# 18. Risks

| ID | Type | Risk | Impact | Likelihood | Mitigation | Owner |
|---|---|---|---|---|---|---|
| R-01 | Business | Wrong corporate data because CIF and tax ID are not validated automatically | High | Medium | Required reference document and signer review; F-003 | Corporate Banking Operations |
| R-02 | Technical | Onboarding stuck between modules | Medium | Medium | Stored progress, idempotent retries, and alerts | Platform Engineering |
| R-03 | Security | Onboarding RPCs bypass dual control in Identity | High | Low | Restricted caller, once per corporate, maker and signer passed on for audit | Security Architecture |
| R-04 | Data consistency | Corporate status differs in other modules | High | Low | Full payloads, `source_version`, and daily reconciliation | Platform Engineering |
| R-05 | Integration | The Identity and Authority RPCs are specified but not built yet | High | Medium | Build those RPCs before onboarding is tested end to end | Chief Architect |
| R-06 | Operational | Limits not set, so a new corporate's transactions are refused | Medium | Medium | A `NO_LIMITS` warning when the registration is reviewed | Corporate Banking Operations |
| R-07 | Security | Two insiders collude | High | Low | History and events to Audit; residual risk accepted | CISO |
| R-08 | Operational | Urgent suspension delayed while waiting for a signer | High | Medium | Decide OQ-05; meanwhile Fraud suspends identities one by one | Fraud, Corporate Banking Operations |
| R-09 | Security | The encryption key leaks with the configuration file, or is lost so personal data cannot be opened | High | Low | File not committed and access restricted, a separate key backup, key rotation; F-007 | Security Architecture |

---

# 19. Future Enhancements

All items belong to the Corporate bounded context.

| ID | Feature | Reason for deferral | What to prepare |
|---|---|---|---|
| F-001 | Parent-child corporate hierarchy | No process uses it yet | Add a relationship between corporates; each child stays a full corporate, so consumers do not change |
| F-002 | Change requests by corporate admins | No document verification rules yet | `change_requests` already stores maker and signer without tying them to the bank realm |
| F-003 | CIF and legal data validation with core banking | The core banking contract is not available | A new outbound port; the corporate model does not change |
| F-004 | Emergency suspension without a signer | Waiting for OQ-05 | A mandatory after-the-fact review |
| F-005 | Monthly, temporary, and hourly limits | No rules yet | Add columns and validity periods to limits |
| F-006 | More than one signer | Fixed at one signer | `required_signers` already exists in the contract |
| F-007 | Encryption keys in Vault | Vault is not available in the infrastructure yet | A new `CryptoPort` adapter; re-encrypt existing `_enc` data |

---

# 20. Decision Status and Open Questions

## 20.1 Decisions

| ID | Decision | Status | Reference |
|---|---|---|---|
| D-01 | Three separate PRDs; the term Corporate is used for Company | Confirmed | §1 |
| D-02 | User data still belongs to Identity | Confirmed | §2.3 |
| D-03 | Initial admins and their roles are set in onboarding when the corporate is created | Confirmed | §8.3 |
| D-04 | Corporate limits belong to Corporate | Confirmed | §8.5 |
| D-05 | Per-account authority belongs to Authority; account registration and removal belong to Account Management | Confirmed | §2.3 |
| D-06 | Fixed dual control: one maker and one signer, enforced in this module | Confirmed | BR-CORP-001 |
| D-07 | Services communicate through gRPC and Kafka | Confirmed | §10 |
| D-08 | Limits are enforced and usage is counted by Transaction | Proposed | FR-LIM-002 |
| D-09 | All corporate changes in the MVP are made by the bank | Proposed | BR-CORP-002 |
| D-10 | Product licensing is not part of onboarding in the MVP | Confirmed | Product License PRD, D-07 |

## 20.2 Architectural Decisions

| ID | Decision | Alternative not chosen | Status |
|---|---|---|---|
| AD-01 | Onboarding as a saga orchestrated by Corporate | Event choreography: process status is not visible in one place | Proposed |
| AD-02 | Initial admin data is sent through gRPC | Kafka: keeps personal data in the event log | Proposed |
| AD-03 | Approval and application in one transaction | A separate approval service: may be approved but not in effect | Proposed |
| AD-04 | Status events carry the full state | Only the changes: consumers must receive every event | Proposed |
| AD-05 | Personal data is encrypted in the service with AES-256-GCM, with keys in the configuration file | Vault, as in the Platform Conventions: not available in the infrastructure yet; see F-007 | Confirmed |

## 20.3 Assumptions and Open Questions

| ID | Assumption | Consequence if wrong |
|---|---|---|
| A-01 | Confirmed: "Authorization" in the earlier Identity PRD is the Authority Module | — |
| A-02 | A corporate has one CIF | CIF becomes a list |
| A-03 | All corporates are Indonesian legal entities with a tax ID (NPWP) | Add legal identifier types |

| ID | Question | Interim proposal |
|---|---|---|
| OQ-01 | May one legal entity be registered as more than one corporate? | No; one tax ID per corporate that is not closed |
| OQ-02 | Must the CIF be validated with core banking before approval? | Not in the MVP; the signer checks the documents |
| OQ-04 | Where does the list of valid transaction types for limits come from? | The Transaction Module, same as OQ-08 of the Workflow PRD |
| OQ-05 | May a corporate be suspended immediately without a signer in a fraud case? | Not in the MVP |
| OQ-06 | May a corporate be closed while transactions are in flight? | Yes, with a warning; Transaction decides how they are resolved |
| OQ-07 | How long is a closed corporate's data kept? | Not deleted until Compliance decides |
| OQ-08 | Are there corporates from a legacy system to migrate? | Assumed none |
| OQ-09 | What are the number of corporates and the peak load? | TBD |
| OQ-10 | What are the RPO and RTO targets? | TBD |
| OQ-11 | When does the limit day start, and in which time zone? | 00:00 WIB, enforced by Transaction |
| OQ-12 | May corporate admins tighten the MFA policy themselves? | Not in the MVP; through the bank |

## 20.4 Changes Needed in Other PRDs

All of the following changes were applied on 2026-12-26.

| PRD | Section | Change | Applied in |
|---|---|---|---|
| Identity | FR-BANK-001, `ONBOARD_CORPORATE` | The `ONBOARD_CORPORATE` request is replaced by the `CreateInitialAdmins` RPC from Corporate, because approval has already happened in Corporate | v0.2.0 |
| Identity | §6.2, §11 | Add `ValidateInitialAdmins` and `CreateInitialAdmins`; record them as an exception to dual control in Identity | v0.2.0 |
| Authentication | §6.2 | Name the MFA policy RPC: `GetMfaPolicy` | v1.1.0 |
| Workflow | OQ-05 | Record that corporate limits belong to Corporate; per-user limits are answered by the Authority PRD | v0.2.0 |
| Platform Conventions | §6 | The `corporate_id` example in the header uses a `corp_` prefix, while the DDL uses UUIDs; align the format | v0.2.0 |

---

**Document Control**

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1.0 | 2026-12-26 | Platform Architecture Team | Initial draft |
| 0.2.0 | 2026-12-26 | Platform Architecture Team | Draft saving (FR-CHG-007); Authority consumes status events |
| 0.3.0 | 2026-12-26 | Platform Architecture Team | Confirmed that product licensing is not part of onboarding (D-10) |
| 0.4.0 | 2026-12-26 | Platform Architecture Team | The changes in the Identity, Authentication, Workflow, and Platform Conventions PRDs have been applied |
| 0.5.0 | 2026-12-28 | Platform Architecture Team | `_enc` columns are encrypted in the service with AES-256-GCM instead of Vault (AD-05, R-09, F-007) |

**Review Required From:** Security Architecture, Platform Engineering, Corporate Banking Operations, Compliance, QA Lead

**Approval Required From:** Chief Architect, CISO, Head of Product — Banking Platform
