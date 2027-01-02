# Product Requirements Document
## Identity Module — Cash Management Platform (Corporate Banking)

**Document Version:** 0.4.0
**Classification:** Internal — Confidential
**Status:** Draft for Review
**Date:** 2027-01-02
**Related Documents:** `platform-conventions_en.md` (Backend Platform Conventions), `authentication-module-prd_en.md` (Authentication Module PRD), `bank-administration-portal-prd_en.md` (Bank Administration Portal PRD)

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
11. REST API Design
12. Database Design
13. Domain Events
14. State Machines
15. Sequence Diagrams
16. Security Design
17. Non-Functional Requirements
18. Risks
19. Future Enhancements

---

# 1. Executive Summary

The Identity Module is the single source of truth for **who exists** in the Cash Management Platform: corporate users, internal bank users, and corporate-owned client systems (API clients). It is a standalone, independently deployable service responsible for one concern: **recording every principal, keeping it unique, managing its lifecycle, and providing trusted identity references to other contexts**.

The Authentication Module proves that someone *is* a given identity; the Identity Module decides which identities *exist*, which corporate they belong to, and whether they may still be used. Every login, every `sub` and `corporate_id` claim in a token, and every OTP destination depends on data owned by this module.

## Strategic Intent

In cash management, a single identity that is created wrongly, not deactivated on time, or whose contact is changed without control can be used to divert corporate funds. The module must therefore be designed with:

- **Dual control on every change** — no single person can create, change, or deactivate an identity alone; every change goes through a **maker-signer** flow. For a corporate's initial admins, approval happens in Corporate during onboarding (FR-BANK-001)
- **Corporate self-service** — corporate admins manage their own users without depending on the bank, so staff turnover at the corporate is reflected on the platform immediately
- **Availability on the login path** — identity resolution is on the critical path of every login; the module must be as resilient as the Authentication Module
- **Personal data protection** — identity data is personal data under Law No. 27 of 2022 on Personal Data Protection (UU PDP); its collection, storage, access, and deletion must be accountable
- **Complete auditability** — every identity change is recorded with its maker, its signer, and the before and after values

## Scope Boundary

This module does **not** verify credentials, issue tokens, or decide what an identity may do. Credentials and MFA belong to the Authentication Module; roles, permissions, transaction limits, and transaction approval matrices belong to the authorization and workflow contexts; corporate structure and accounts belong to the Corporate Context. The Identity Module's job ends at the existence, attributes, and status of identities.

## Key Outcomes

| Outcome | Measure |
|---|---|
| No identity is created or changed without dual control | 100% of identity changes have a distinct, recorded maker and signer |
| Users who leave a corporate lose access promptly | Deactivation applies at the next login and triggers force logout within < 1 minute of signing |
| Corporates are self-sufficient in user management | ≥ 95% of corporate user changes completed by corporate admins without a ticket to the bank |
| Login is not slowed by identity resolution | `ResolveIdentity` p99 latency < 20 ms; 99.99% availability |
| Personal data protection compliance | 100% of access to sensitive personal data logged; deletion requests handled within the UU PDP SLA |

---

# 2. Business Capability Analysis

## 2.1 Why Identity Exists

The cash management platform serves many corporates, each with tens to hundreds of users holding different authority over accounts and transactions. The bank does not know corporate employees directly; it is the corporate that knows who has joined, who has changed roles, and who has left.

Identity exists to solve one fundamental business problem: **keeping each corporate's list of legitimate principals accurate, unique, and controlled, so that every other context can rely on one shared identity reference**.

Without Identity:
- Authentication cannot tell whether a `company_code` + `username` refers to someone who still works at that corporate
- Former employees keep their access until someone at the bank notices
- The OTP destination can be changed by one person, opening the way to account takeover
- Roles, limits, and transaction approvals have no stable subject to bind to
- The audit trail cannot answer "who gave this person access, and who approved it"

## 2.2 Business Capabilities Provided

Identity provides the platform capability of **Principal Registry and Identity Lifecycle Governance**:

| Capability | Description |
|---|---|
| Identity Registry | Records every principal (corporate user, bank user, API client) with a unique, stable identifier (`identity_id`) |
| Identity Resolution | Translates a login identifier (`company_code` + `username`, or `client_id`) into an identity reference with its status, for Authentication |
| Lifecycle Governance | Manages creation, suspension, reactivation, deactivation, and anonymization of identities |
| Dual Control (Maker-Signer) | Ensures every identity change is proposed by one party (maker) and signed by another (signer) before it takes effect |
| Profile and Contact Management | Stores profile data and verified contacts (email, mobile number) used as OTP and notification channels |
| API Client Registry | Records corporate client systems (ERP, treasury, host-to-host) with their owner, corporate, and status |
| Dormancy Control | Suspends identities unused beyond the policy time limit |
| Audit Trail Generation | Emits immutable events for every identity change, including maker, signer, and before/after values |

## 2.3 Problems Solved

| Problem | Identity Solution |
|---|---|
| Abuse of authority by a single admin | Mandatory maker-signer; a maker cannot sign their own request |
| Account takeover through contact change | Email/mobile changes go through maker-signer and must be verified on the new contact before use |
| Lingering access of former employees | Self-service deactivation by the corporate; event triggers force logout in Authentication |
| Unused accounts becoming a gap | Automatic dormancy suspension based on last login |
| Cross-corporate impersonation | `username` uniqueness per `company_code`; identities in different corporates are never confused |
| Reuse of a former user's username | A username cannot be reused in the same corporate, including after deactivation |
| Corporate dependence on the bank for routine changes | Corporate admin self-service; the bank only handles initial onboarding and emergencies |
| Personal data protection non-compliance | Data classification, encryption of sensitive columns, access logging, and anonymization after retention |

## 2.4 Capabilities Outside Identity

| Capability | Correct Bounded Context | Reason |
|---|---|---|
| Password verification, MFA, sessions, tokens | Authentication Context | Proving control of an identity differs from recording the identity |
| Storage of API client `client_secret` | Authentication Context | A secret is a credential; Identity only records the client's existence and status |
| Account lockout from failed logins | Authentication Context | Lockout is a response to authentication attempts, not an identity status |
| Roles and permissions (including admin maker/signer rights) | Authority Context | Deciding allowed actions is separate from an identity's existence |
| Transaction limits | Corporate Context (corporate limits), Authority Context (per-user limits) | Amount limits are corporate policy and user authority |
| Transaction approval matrices | Workflow Context | Amount-based approval of financial transactions is a transaction business process |
| Corporate registration, `company_code`, accounts | Corporate Management Context | A corporate is a separate business entity with its own lifecycle |
| Products a corporate may use (e.g., Fund Transfer) | Product License Context | Commercial entitlement is not an identity attribute |
| Email/SMS delivery | Notification Context | Identity only provides contacts and emits events |
| Fraud scoring | Fraud/Risk Context | Fraud can order a suspension, but scoring is outside Identity |
| Long-term audit storage | Audit Context | Identity emits events; Audit stores and reports |

---

# 3. Domain Discovery

Domain Discovery was performed using the Event Storming methodology, examining the identity lifecycle from each actor's perspective, from corporate onboarding by the bank to a user leaving the corporate.

## 3.1 Identified Actors

| Actor | Type | Interaction Pattern |
|---|---|---|
| Bank Administrator | Human | Bank Administration Portal (VPN, through the Laravel BFF). Registers the first corporate admins through onboarding in Corporate, manages bank-realm users, and acts on behalf of a corporate in emergencies (bank-assisted). Acts as maker or signer on the bank side |
| Corporate Admin — Maker | Human | Corporate Portal (through the Next.js BFF). Proposes creation, changes, suspension, reactivation, and deactivation of the corporate's users and API clients |
| Corporate Admin — Signer | Human | Corporate Portal or the Mobile Approval app. Reviews, then signs or rejects requests from a maker in the same corporate |
| Corporate User | Human | Corporate Portal / Mobile Approval. Views their own profile and verifies new contacts; cannot change their own identity directly |
| API Client (Machine) | System | Registered by a corporate admin; resolved by Authentication during the OAuth2 Client Credentials flow |
| Authentication Service | System | Calls `ResolveIdentity` / `ResolveClient` (gRPC) on every login; subscribes to identity lifecycle events; emits `LoginSucceeded`, which Identity uses for dormancy |
| Corporate Management Service | System | Creates initial corporate admins through `CreateInitialAdmins`; source of `company_code`, corporate status, and corporate administration policy; its events are consumed by Identity |
| Authority Service | System | Answers `CheckPermission` from Identity on every maker-signer action; subscribes to identity lifecycle events |
| Notification Service | System | Subscribes to Identity events (invitations, contact verification, requests awaiting signature); reads contacts through `GetContactPoints` |
| Fraud/Risk System | System | Sends identity suspension commands; subscribes to Identity events |
| Audit System | System | Event subscriber |
| Internal Scheduler | System | Triggers dormancy evaluation, request expiry, and anonymization after retention |

## 3.2 Key Domain Events Discovered (Raw)

1. Corporate registered (from Corporate Context)
2. Corporate onboarding with the initial list of corporate admins proposed in Corporate by a Bank Administrator (bank maker)
3. Corporate onboarding signed in Corporate by a Bank Administrator (bank signer); Corporate asks Identity to create the admins, then each admin's initial password is sent
4. Identity change request submitted (maker)
5. Identity change request signed (signer)
6. Identity change request rejected
7. Identity change request cancelled by the maker
8. Identity change request expired
9. Identity change request stale (target changed since the request was submitted)
10. Identity created
11. Identity profile changed
12. Contact change requested
13. New contact verified
14. Contact verification expired
15. Identity suspended (admin, fraud, or dormancy)
16. Identity reactivated
17. Identity deactivated
18. Identity anonymized after retention
19. API client registered
20. API client suspended / reactivated / revoked
21. Successful login recorded (from Authentication; updates last login time)
22. Identity detected as dormant
23. Corporate suspended / closed (from Corporate Context)
24. Bank-assisted action performed on behalf of a corporate

## 3.3 Identified Commands

| Command | Triggered By |
|---|---|
| SubmitChangeRequest | Corporate Admin (Maker) / Bank Administrator (Maker) |
| SignChangeRequest | Corporate Admin (Signer) / Bank Administrator (Signer) |
| RejectChangeRequest | Corporate Admin (Signer) / Bank Administrator (Signer) |
| CancelChangeRequest | Submitting maker |
| ExpireChangeRequest | System (scheduler) |
| CreateIdentity | System (result of a signed request) |
| UpdateProfile | System (result of a signed request) |
| RequestContactChange | System (result of a signed request) |
| VerifyContact | Corporate User (owner of the new contact) |
| SuspendIdentity | System (result of a request) / Fraud Context / System (dormancy) |
| ReactivateIdentity | System (result of a signed request) |
| DeactivateIdentity | System (result of a signed request) |
| AnonymizeIdentity | System (retention scheduler) |
| RegisterApiClient | System (result of a signed request) |
| RevokeApiClient | System (result of a signed request) / Fraud Context |
| ResolveIdentity | Authentication Service |
| ResolveClient | Authentication Service |
| GetContactPoints | Notification Service |
| RecordLastLogin | System (consuming the `LoginSucceeded` event) |

Humans never change identities directly: they only submit, sign, reject, or cancel Change Requests; commands on identities are executed by the system when a request is signed.

---

# 4. Ubiquitous Language

**Identity**
A stable, unique representation of a real-world entity (person or system) within the platform, identified by an `identity_id` that never changes and is never reused. One person who is a user in two corporates has two separate identities.

**Principal**
A party that can be authenticated: a person (corporate user or bank user) or a system (API client). Every principal has exactly one identity.

**Principal Type**
An identity classification that cannot change after creation:
- **BANK_ADMINISTRATOR** — internal bank user in the bank realm; not bound to a corporate; MFA always mandatory in Authentication (BR-003 of the Authentication PRD)
- **CORPORATE_ADMIN** — corporate user who manages other users of their corporate; their maker/signer rights are set in the Authority Context. May not perform cash management transactions (segregation of duties); a person who also transacts needs a separate CORPORATE_USER identity with a different email and mobile number (see Contact Point)
- **CORPORATE_USER** — corporate user who performs cash management operations (creating, approving, releasing transactions)
- **API_CLIENT** — corporate-owned system calling the Public API through OAuth2 Client Credentials

**Realm**
The namespace in which a login identifier is unique. A corporate realm is determined by `company_code`; the bank realm has no `company_code` and contains only BANK_ADMINISTRATOR identities.

**Company Code**
The corporate code a user enters at login. Owned and issued by the Corporate Context; Identity keeps a projection of it for resolution and uniqueness.

**Username**
A user's login identifier within one realm. Unique per `company_code` (case-insensitive after normalization), immutable, and never reused in the same corporate, including after its owner's identity is deactivated.

**Client ID**
The public identifier of an API client, generated by the system and globally unique. Its secret (`client_secret`) is stored and verified by Authentication, not by Identity.

**Identity Status**
The lifecycle state of an identity, owned by Identity:
- **ACTIVE** — may be authenticated
- **SUSPENDED** — temporarily may not be authenticated; can be reactivated. Always carries a reason (`ADMIN`, `FRAUD`, `DORMANT`). A corporate suspension does not change identity status; its effect is reflected in the Effective Status
- **DEACTIVATED** — permanently may not be authenticated; data is kept for the retention period
- **ANONYMIZED** — personal data has been removed after the retention period; only the `identity_id` and non-personal traces remain

**Suspension vs. Lockout**
Suspension is a governance decision owned by Identity (admin, fraud, dormancy). Lockout is a security response to failed logins owned by Authentication. They are independent: unlocking does not activate a suspended identity, and reactivation does not lift a lockout.

**Effective Status**
The status returned to Authentication: the identity status combined with its corporate's status, taking the most restrictive. An ACTIVE user in a suspended corporate has an effective status of SUSPENDED.

**Change Request**
A proposed change to one identity (or the creation of a new identity) submitted by a maker, which does not take effect until signed by a signer. It carries before and after values, a reason, and the target's version at submission time.

**Maker**
The party who submits a Change Request. A maker cannot sign their own request.

**Signer**
The party who signs or rejects a Change Request. The signer must differ from the maker, be in the same realm/corporate as the target (except for bank-assisted actions), and must not be the subject of the request.

**Maker-Signer (Dual Control)**
The principle that every identity change requires two different people: one proposes, one signs. Applies to corporate admins and Bank Administrators alike.

**Stale Request**
A Change Request whose target has changed after the request was submitted. A stale request cannot be signed; the maker must resubmit based on current data. Because a target may have only one request awaiting signature (see Pending Request Lock), a request becomes stale only through system-driven changes: Fraud suspension, dormancy, or corporate events.

**Pending Request Lock**
The invariant that a target (identity or API client) may have only one Change Request awaiting signature. A second request on the same target is rejected until the first is signed, rejected, cancelled, or expired.

**Bank-Assisted Action**
An identity change for a corporate performed by Bank Administrators on the basis of an official request letter from the corporate. Always available to every corporate, but only with such a letter, whose reference number must be recorded on the request. Still maker-signer on the bank side (both maker and signer are Bank Administrators).

**Contact Point**
An email address or mobile number belonging to an identity, used as an OTP and notification channel. A new contact is **UNVERIFIED** until its owner proves control of it; only **VERIFIED** contacts are used for OTP. Mobile numbers and emails must each be globally unique among identities not yet deactivated (ACTIVE or SUSPENDED), across corporates. When an identity is deactivated, its contacts are released, so the same person can be registered again at another corporate with the same contacts. Shared emails (e.g., `finance@corporate.co.id`) are not allowed, because email receives the initial password and password reset links and is prepared as a Phase 2 login identifier (FR-LOGIN-002 of the Authentication PRD).

**Contact Verification**
Proof that the identity's owner controls a new contact, through a one-time code or link sent to that contact.

**Dormancy**
The condition of an identity that has not logged in successfully for the policy period (default 90 days). A dormant identity is suspended with reason `DORMANT` and can only be reactivated through maker-signer.

**Last Login**
The time of an identity's last successful login, updated from Authentication's `LoginSucceeded` event. Used only for dormancy and admin display.

**Retention Period**
How long data of a deactivated identity is kept before anonymization, following the bank's retention policy.

**Minimum Admin Rule**
The invariant that every active corporate has at least two ACTIVE CORPORATE_ADMIN identities, so that maker-signer remains possible. When a corporate cannot meet it, user changes for that corporate are made through a Bank-Assisted Action.

**Identity Reference (`IdentityRef`)**
An opaque reference to an identity used by other contexts. Other contexts must not keep a copy of profile data as a source of truth.

---

# 5. Bounded Context

## 5.1 Identity Bounded Context: Definition

The **Identity Bounded Context** is a self-contained domain responsible for:

1. Recording every principal on the platform with a unique, stable `identity_id`
2. Keeping login identifiers unique (`username` per `company_code`, `client_id` globally)
3. Managing the identity lifecycle (ACTIVE, SUSPENDED, DEACTIVATED, ANONYMIZED)
4. Enforcing maker-signer on every human-initiated identity change
5. Storing profiles and verified contacts and providing them to entitled contexts
6. Providing identity resolution to Authentication on the login path
7. Emitting identity lifecycle events for downstream consumption
8. Enforcing personal data protection policy on identity data

## 5.2 Inside the Identity Bounded Context

| Concern | Reason |
|---|---|
| Identity registry and `identity_id` | Primary responsibility of Identity |
| Identity → corporate mapping and `username` uniqueness per `company_code` | Assigned to Identity by the Authentication PRD (§6.2) |
| Principal type (including the Bank Administrator marker) | A classification inherent to the identity, needed by Authentication for BR-003 |
| Identity status, suspension, reactivation, deactivation | Identity lifecycle |
| Change requests and maker-signer | Request contents are identity data (including personal data) that must be applied atomically with invariant checks |
| Profile (name, position, ID number) and contacts | User data is owned by Identity (Authentication PRD §2.4) |
| Contact verification | An unproven contact must not become an OTP channel |
| API client registry (owner, corporate, status) | An API client is a principal; its existence is an identity fact |
| Dormancy | An identity status decision based on usage |
| Retention and anonymization | Identity owns users' personal data |
| Identity event emission | Identity produces domain events for downstream consumption |

## 5.3 Outside the Identity Bounded Context

| Concern | Why It Belongs Elsewhere |
|---|---|
| Passwords, MFA factors, `client_secret` | Credentials are owned by Authentication |
| Lockout from failed logins | A security response to authentication attempts |
| Sessions, tokens, devices | Authenticated state is owned by Authentication |
| Admin maker vs. signer rights, transaction roles | Permissions are owned and evaluated by Authority; Identity only asks |
| Transaction approval matrices | Workflow Context |
| Transaction limits | Corporate Context (corporate limits), Authority Context (per-user limits) |
| Corporate data, `company_code`, accounts | Corporate Management Context |
| Product licensing | Product License Context |
| Email/SMS delivery | Notification Context |
| Long-term immutable audit storage | Audit Context |

## 5.4 Boundary Justification

**Identity is separate from Authentication.** This decision is already made in the Authentication PRD (§5.4) and is kept here: who exists changes through business events (employees joining/leaving), while how identity is proven changes through security events (lockout, credential rotation). The two have different rates of change, owners, and regulations.

**Identity maker-signer lives in Identity, not in the Workflow Context.** The Workflow Context is designed for amount-based approval of financial transactions and approval matrices. Identity changes have different rules (signer cannot be the subject, minimum admin rule, stale requests) that can only be checked against identity data, and requests contain personal data that must not leave Identity. Keeping it in Identity keeps change application atomic within one database transaction.

**Principal type in Identity, admin rights in Authority.** Identity only knows that someone is a CORPORATE_ADMIN, which is enough to enforce the minimum admin rule. Whether that admin may be a maker or a signer (never both, BR-AZ-017 of the Authority PRD) is set in the Authority Context. Identity asks Authority synchronously every time a request is submitted, signed, or rejected, instead of reading `roles` from the access token. The reason: an access token is valid for up to 15 minutes, so a revoked signer right would still be carried by the old token; for dual control in cash management, revocation must take effect immediately. This dependency exists only on low-frequency maker-signer actions, not on the login path.

**API client in Identity, secret in Authentication.** An API client is a principal like a human user: it belongs to a corporate, has someone responsible for it, and must be suspendable when the corporate asks. Its secret is a credential, so it is generated, stored, and rotated by Authentication.

**Dormancy in Identity, login records in Authentication.** Authentication remains the owner of login attempt records; Identity keeps only one derived value (last login) from the `LoginSucceeded` event to decide status.

---

# 6. Context Map

## 6.1 Relationship Overview

```
                     ┌──────────────────────────┐
                     │    Corporate Management   │
                     │       (Upstream)          │
                     └────────────┬─────────────┘
                                  │ corporate events (ACL + local projection)
                                  ▼
 ┌──────────────┐   OHS/PL  ┌──────────────────────────┐   event   ┌──────────────────┐
 │Authentication│◄─────────►│      Identity Module      │◄─────────►│    Authority     │
 │ (Customer)   │ gRPC+event│      (Core Domain)        │CheckPerm. │  (two-way)       │
 └──────────────┘           └──┬─────────┬─────────┬───┘           └──────────────────┘
                               │         │         │
          event + GetContact   │   event │         │ event / suspension command
                               ▼         ▼         ▼
                     ┌──────────────┐ ┌───────┐ ┌──────────────┐
                     │ Notification │ │ Audit │ │  Fraud/Risk  │
                     │ (Downstream) │ │       │ │              │
                     └──────────────┘ └───────┘ └──────────────┘

  Corporate Portal BFF / Bank Administration Portal BFF ──► Identity REST (through the internal API Gateway)
```

## 6.2 Context Relationships in Detail

### Identity → Authentication
**Relationship:** Customer/Supplier with Identity as Upstream (Supplier), exposed as an Open Host Service with a Published Language. Authentication consumes it through its own Anti-Corruption Layer (`IdentityRef`, `LoginIdentifier`), so Identity schema changes do not propagate into Authentication.

**Resolution contract (synchronous, internal gRPC):**
- `ResolveIdentity(company_code, username) -> IdentityRef | NOT_FOUND` for the corporate realm; `ResolveIdentity(realm = BANK, username)` for the bank realm.
- `ResolveClient(client_id) -> IdentityRef | NOT_FOUND` for the Client Credentials flow.
- `IdentityRef` contains `identity_id`, `principal_type`, `corporate_id` (empty for the bank realm), and `effective_status`. This `corporate_id` is the source of the `corporate_id` claim in the access token.
- `NOT_FOUND` is identical whether the corporate does not exist, the user does not exist, or the identity has been anonymized. SUSPENDED or DEACTIVATED identities are still returned with their status; Authentication makes the response to the user uniform so it does not enable enumeration.

**Account security actions:** Authentication calls `ValidateIdentities` to learn the target user's principal type and corporate before checking the Bank Administrator's permission (FR-LOGIN-008 Authentication PRD).

**Events (asynchronous, Kafka):** Authentication subscribes to `IdentitySuspended`, `IdentityDeactivated`, `IdentityReactivated`, and `ContactVerified`; all four also apply to API clients (`principal_type = API_CLIENT`). Suspension and deactivation trigger force logout and refresh token revocation; a verified contact change becomes the next OTP channel. Authentication's status cache (5-minute TTL, R-003 of the Authentication PRD) is invalidated by these events, so deactivation does not wait for the TTL to expire.

**Reverse direction:** Identity subscribes to `LoginSucceeded` from Authentication only to update last login (dormancy). Identity never calls Authentication synchronously.

**Initial password:** when an identity creation request is signed, Identity emits `IdentityCreated`. Authentication consumes it, generates an initial password for that identity, and forwards it to the Notification Context for delivery to the new user's contact. Identity never sees that password. This applies to:
- a new CORPORATE_USER (or additional CORPORATE_ADMIN), when a corporate admin signer signs the user creation request;
- the initial list of CORPORATE_ADMINs for a corporate, when Corporate calls `CreateInitialAdmins` after the onboarding is signed in Corporate. One call contains several new admins; each admin receives their own initial password.

Details of this flow (generation, 72-hour validity, and mandatory change at first login) are specified in the Authentication PRD (FR-PWD-008).

### Corporate Management → Identity
**Relationship:** Customer/Supplier with Corporate as Upstream. Identity does not call Corporate on the login path: Identity maintains a local projection `company_code → corporate_id, corporate status, administration policy` from the `CorporateRegistered`, `CorporateUpdated`, `CorporateSuspended`, `CorporateReactivated`, and `CorporateClosed` events, through an Anti-Corruption Layer. A corporate suspension changes the effective status of all its identities without changing each identity's status; a corporate closure triggers deactivation of all its identities.

Administration policy read from Corporate: the number of signers required (Phase 1: one) and the dormancy period if the corporate uses a value other than the default (90 days).

**Initial admins (synchronous, gRPC):** Corporate calls `ValidateInitialAdmins` when an onboarding is submitted and approved, then `CreateInitialAdmins` once it is approved (FR-BANK-001). Admins' personal data never passes through Kafka.

**Reconciliation:** Identity compares its projection with Corporate's `ListCorporates` every day.

### Identity → Workflow
**Relationship:** Identity is Upstream. Workflow calls `ValidateIdentities` (gRPC) to check a set of assigned users, and subscribes to `IdentitySuspended`, `IdentityReactivated`, and `IdentityDeactivated`.

### Identity ↔ Authority
**Relationship:** Two-way.
The name "Authorization" in earlier versions refers to the same module.
- **Events (Identity Upstream):** Authority subscribes to `IdentityCreated`, `IdentitySuspended`, `IdentityReactivated`, `IdentityDeactivated`, `IdentityAnonymized`, and `BreakGlassBootstrapExecuted` to maintain its identity projection, withhold or clean up authority, and allow the bank role bootstrap.
- **Permission check (Authority Upstream, Customer/Supplier):** Identity calls `CheckPermission(identity_id, action, corporate_id)` (internal gRPC) through an Anti-Corruption Layer on every `SubmitChangeRequest`, `SignChangeRequest`, and `RejectChangeRequest`, with actions such as `identity.request.submit` and `identity.request.sign`. Results are not cached, so revocation of maker/signer rights takes effect immediately.
- **Last maker/signer check:** Identity calls `CheckAdminRemoval(identity_id)` before an admin is suspended or deactivated (FR-LIFE-005), because only Authority knows how roles are assigned.
- **When Authority is unavailable:** maker-signer actions are rejected (fail secure) with a retryable error. Identity resolution for login is unaffected because it does not depend on Authority.
- `roles` in the access token may still be used by the API Gateway for coarse filtering (e.g., only tokens with an admin role may reach Identity admin endpoints), but it is not the basis for maker-signer decisions.

### Identity → Notification
**Relationship:** Identity is Upstream. The `ChangeRequestSubmitted` event (notice to signers), initial password delivery from Authentication (triggered by `IdentityCreated`), `ContactChangeRequested` (notice to the old contact), and status changes trigger notifications. Notification reads contacts through `GetContactPoints(identity_id, purpose)` (gRPC), which returns only VERIFIED contacts except for `purpose = INITIAL_CREDENTIAL` (the unverified email of a new user). Contact verification codes are never put on Kafka: Identity sends them through a direct gRPC call to Notification (`SendSecureMessage`), just as Authentication does for OTPs, reset links, and initial passwords (Authentication PRD §6.2). Notification failure does not roll back an identity change.

### Identity → Audit
**Relationship:** Identity is Upstream. All identity events are emitted through the outbox pattern to Kafka keyed by `identity_id`. Events carry the maker, signer, reason, and before/after values; sensitive personal data is written in masked form.

### Fraud/Risk ↔ Identity
**Relationship:** Identity is Upstream for events (Fraud subscribes to contact change and deactivation events as risk signals). Fraud may send a `SuspendIdentity` command with reason `FRAUD`; this command is the only identity change without maker-signer, because it must take effect immediately. Reactivation from a `FRAUD` suspension can only be done by Bank Administrators (bank maker-signer), not by corporate admins.

### Portal BFF → Identity
**Relationship:** The Corporate Portal BFF (Next.js) and Bank Administration Portal BFF (Laravel) call Identity REST through the internal API Gateway with the user's access token. Identity determines the caller's identity, realm, and corporate from token claims (`sub`, `corporate_id`, `aud`), never from the request body; maker/signer rights are checked with Authority as above. No Identity endpoint is reachable from the internet without going through a gateway.

---

# 7. Domain Model

## 7.1 Aggregates

### Aggregate 1: `Identity`
Protects the invariants:
- `principal_type`, `realm`, `corporate_id`, and `username` do not change after the identity is created
- status transitions follow §14.1 only; DEACTIVATED and ANONYMIZED are final
- SUSPENDED always carries exactly one reason
- reactivation from reason `FRAUD` may only come from a bank request
- every change increments `version` exactly once (the basis for stale request detection)

**Contains:** Identity ID, Principal Type (`BANK_ADMINISTRATOR`/`CORPORATE_ADMIN`/`CORPORATE_USER`/`API_CLIENT`), Realm (`BANK`/`CORPORATE`), Corporate ID (empty for the bank realm), Username (empty for API clients), Status (`ACTIVE`/`SUSPENDED`/`DEACTIVATED`/`ANONYMIZED`), Status Reason, Version, Last Login At, Profile (entity), Contact Points (entity collection), API Client Detail (entity, `API_CLIENT` only).

### Aggregate 2: `ChangeRequest`
Protects the invariants:
- only `PENDING` requests can be signed, rejected, or cancelled
- the signer differs from the maker and is not the subject of the request
- only the submitting maker can cancel
- a request past `expires_at` cannot be signed
- `target_version` does not change after submission
- a bank-assisted request always carries a `request_letter_ref`

**Contains:** Request ID, Request Type, Realm, Corporate ID, Target Identity ID (empty for creation), Target Version, Payload Before, Payload After, Reason, Maker Identity ID, Signer Identity ID, Status (`PENDING`/`SIGNED`/`REJECTED`/`CANCELLED`/`EXPIRED`/`STALE`), Decision Reason, Bank Assisted, Request Letter Ref, Expires At, Submitted At, Decided At.

### Aggregate 3: `CorporateAdministration`
A consistency aggregate for rules across identities within one realm (one corporate, or the bank realm). Not stored as its own table; loaded from the corporate projection and identity counts, with a row lock on the projection row.

Protects the invariants:
- at least two ACTIVE admins per realm: CORPORATE_ADMIN for a corporate, BANK_ADMINISTRATOR for the bank realm (Minimum Admin Rule), except for changes from bank-assisted actions, Fraud, dormancy, or corporate events
- `username` is unique and never reused within the realm
- new identities can only be created in an ACTIVE corporate

**Contains:** Corporate ID, Company Code, Corporate Status, Required Signers, Dormancy Days, Active Admin Count.

## 7.2 Entities (within Aggregates)

| Entity | Aggregate | Key Attributes |
|---|---|---|
| `Profile` | Identity | full_name, position, national_id (encrypted, optional), national_id_type |
| `ContactPoint` | Identity | contact_type (`EMAIL`/`PHONE`), value (encrypted), status (`UNVERIFIED`/`VERIFIED`/`SUPERSEDED`/`EXPIRED`/`RELEASED`), verified_at |
| `ContactVerification` | Identity | contact_point_id, code_hash, expires_at, attempt_count, send_count |
| `ApiClientDetail` | Identity | client_id, name, description, technical_contact_identity_id, ip_allowlist |

## 7.3 Value Objects

| Value Object | Used In | Why a Value Object |
|---|---|---|
| `IdentityRef` | Resolution, events, other contexts | Opaque reference with `principal_type`, `corporate_id`, `effective_status`; equality by value |
| `LoginIdentifier` | Resolution | Normalized (`realm`, `company_code`, `username`) tuple; only meaningful as a whole |
| `Username` | Identity | Encapsulates format and normalization (lowercase, trim); immutable |
| `EmailAddress` / `PhoneNumber` | ContactPoint | Encapsulates normalization (lowercase email; E.164 mobile) and format validation |
| `StatusReason` | Identity | Enum (`ADMIN`/`FRAUD`/`DORMANT`); equality by value |
| `EffectiveStatus` | Resolution | Computed from identity status and corporate status; not stored |
| `ChangePayload` | ChangeRequest | Before/after values, immutable after submission |
| `RequestLetterRef` | ChangeRequest | Number of the corporate's official request letter for bank-assisted actions |
| `CidrBlock` | ApiClientDetail | Standard IP range; immutable |

## 7.4 Domain Services

| Service | Responsibility |
|---|---|
| `ChangeRequestPolicyService` | Checks maker-signer rules (maker ≠ signer, signer not the subject, same realm/corporate or bank-assisted, pending request lock, expiry, staleness) |
| `ChangeApplicationService` | Applies a signed request to the `Identity` aggregate in one transaction, including re-checking `CorporateAdministration` invariants |
| `IdentityResolutionService` | Normalizes the `LoginIdentifier`, looks up the identity, and computes the `EffectiveStatus` |
| `ContactVerificationService` | Generates and verifies contact verification codes; applies attempt and resend limits |
| `DormancyPolicyService` | Determines identities that exceed the dormancy period |
| `RetentionPolicyService` | Determines identities past the retention period and anonymizes them |
| `UniquenessService` | Checks `username` uniqueness per realm (including tombstones) and global email and mobile uniqueness |

## 7.5 Repositories (Ports)

| Repository Port | Operations |
|---|---|
| `IdentityRepository` | Find by ID, Find by LoginIdentifier, Find by client_id, List by corporate and filter, Save (with `version` optimistic lock) |
| `ChangeRequestRepository` | Find by ID, Find pending by target, List by corporate/realm and status, Save |
| `CorporateProjectionRepository` | Find by company_code, Find by corporate_id (with row lock), Upsert from event |
| `ContactPointRepository` | Find active by type and value hash, Save |
| `UsernameTombstoneRepository` | Exists, Save |

Outbound ports to other contexts:

| Port | Adapter | Operations |
|---|---|---|
| `AuthorityPort` | gRPC to Authority | `CheckPermission(identity_id, action, corporate_id, attributes)`, `CheckAdminRemoval(identity_id)` |
| `SecureMessagingPort` | gRPC to Notification | `SendSecureMessage(identity_id, contact_point, template, params)` for verification codes |
| `EventPublisherPort` | Outbox → Kafka | Domain event publication |

---

# 8. Functional Requirements

## 8.1 Identity Registry and Resolution

**FR-IDN-001: Identity Identifier**
Every identity receives an `identity_id` (UUID) at creation. The `identity_id` never changes, is never reused, and survives anonymization. It is the value of the `sub` claim in access tokens.

**FR-IDN-002: Principal Type and Realm**
- `BANK_ADMINISTRATOR` exists only in the `BANK` realm and has no `corporate_id`.
- `CORPORATE_ADMIN`, `CORPORATE_USER`, and `API_CLIENT` exist only in the `CORPORATE` realm and must have a `corporate_id`.
- Principal type cannot change. Moving someone from admin to transaction user (or vice versa) is done by deactivating the old identity and creating a new one.
- A CORPORATE_ADMIN may not perform cash management transactions. Identity guarantees this through `principal_type`; enforcement in transaction services is done by Authority and downstream services based on that type.

**FR-IDN-003: Username Rules**
- 3–64 characters: letters, digits, dot, underscore, hyphen; starts with a letter or digit.
- Normalized to lowercase and trimmed before storage, lookup, or comparison.
- Unique per realm: per `company_code` for corporate realms, and global for the bank realm.
- Immutable and never reused within the same realm, including after its owner's identity is deactivated or anonymized. After anonymization, uniqueness is kept through a tombstone holding an HMAC of the username.
- API clients have no username; their identifier is the `client_id`.

**FR-IDN-004: Identity Resolution for Login**
`ResolveIdentity(realm, company_code, username)` (gRPC, Authentication only) returns an `IdentityRef` or `NOT_FOUND`.
- `company_code` and `username` are normalized before lookup. For the `BANK` realm, `company_code` is ignored.
- `IdentityRef` contains `identity_id`, `principal_type`, `corporate_id` (empty for the bank realm), and `effective_status`.
- `NOT_FOUND` is returned identically when the corporate is unknown, the corporate is CLOSED, the username does not exist, or the identity is ANONYMIZED. The caller cannot tell the four apart.
- SUSPENDED and DEACTIVATED identities are returned with their `effective_status`; Authentication makes the response to the user uniform.
- Resolution is served from the Identity database without calling other contexts.

**FR-IDN-005: API Client Resolution**
`ResolveClient(client_id)` returns an `IdentityRef` for `principal_type = API_CLIENT` with its `ip_allowlist`, or `NOT_FOUND`. `NOT_FOUND` and `effective_status` rules are the same as FR-IDN-004.

**FR-IDN-006: Effective Status**
`effective_status` is computed at resolution:

| Identity status | Corporate status | Effective status |
|---|---|---|
| ACTIVE | ACTIVE | ACTIVE |
| ACTIVE | SUSPENDED | SUSPENDED |
| SUSPENDED | any | SUSPENDED |
| DEACTIVATED | any | DEACTIVATED |

For the bank realm, effective status equals identity status. Only `ACTIVE` may proceed to credential verification in Authentication.

**FR-IDN-007: Identity Queries by Admins**
- Corporate admins can list and view identities in their own corporate, filtering by principal type, status, and name/username search.
- Bank Administrators who hold the `identity.admin.read` permission can view bank-realm identities and identities of any corporate, together with their API clients and change requests (§11.4).
- The ID number (NIK/passport) is masked by default; showing the full value requires an explicit action recorded in audit (`SensitiveDataViewed`).

## 8.2 Maker-Signer

**FR-CR-001: Request Types**

| Type | Target | Submitted by |
|---|---|---|
| `CREATE_IDENTITY` | New identity (CORPORATE_ADMIN, CORPORATE_USER, or BANK_ADMINISTRATOR) | Corporate admin (for their corporate), Bank Administrator (bank realm or bank-assisted) |
| `UPDATE_PROFILE` | Human identity | As above |
| `CHANGE_CONTACT` | Human identity | As above |
| `SUSPEND_IDENTITY` | Identity or API client | As above |
| `REACTIVATE_IDENTITY` | SUSPENDED identity or API client | As above; for reason `FRAUD` only Bank Administrators |
| `DEACTIVATE_IDENTITY` | Identity or API client | As above |
| `CREATE_API_CLIENT` | New API client | Corporate admin, Bank Administrator (bank-assisted) |
| `UPDATE_API_CLIENT` | API client | Corporate admin, Bank Administrator (bank-assisted) |

**FR-CR-002: Request Submission (Maker)**
1. Identity determines the maker's identity, realm, and corporate from token claims (`sub`, `corporate_id`), not from the body.
2. Identity calls `CheckPermission(maker, "identity.request.submit", corporate_id, {request_type, target_principal_type})` on Authority. Denied → `ERR-CR-007`. Authority unavailable → `ERR-CR-008` (retryable).
3. Validate the payload by type (format, provisional uniqueness, target existence, valid status transition).
4. Pending request lock: if the target already has a `PENDING` request → `ERR-CR-012`. For `CREATE_IDENTITY`, the lock applies to the proposed (realm, username) pair.
5. Store with status `PENDING`, `target_version` = the target's current version, and `expires_at` = now + 7 days.
6. Emit `ChangeRequestSubmitted`.

**FR-CR-003: Signing (Signer)**
1. The signer's token must be AAL2 or higher; otherwise → `ERR-CR-009` (MFA step-up).
2. `CheckPermission(signer, "identity.request.sign", corporate_id, {request_type, target_principal_type})`; result not cached.
3. `ChangeRequestPolicyService` checks: status `PENDING` (`ERR-CR-004`), not expired (`ERR-CR-006`), signer ≠ maker (`ERR-CR-002`), signer not the subject (`ERR-CR-003`), signer in the same realm/corporate unless bank-assisted (`ERR-CR-007`).
4. Compare the `payload_digest` sent by the signer with the stored payload digest (§16.6); different → `ERR-CR-005`. Then compare `target_version` with the target's current version. Different → the request is marked `STALE`, `ChangeRequestStale` is emitted, and the signer receives `ERR-CR-005`.
5. In one transaction: lock the corporate projection row, re-check invariants (uniqueness, Minimum Admin Rule, corporate ACTIVE), apply the change, increment the target's `version`, set status `SIGNED`, write events to the outbox.
6. An invariant violation in step 5 → the transaction is rolled back, the request stays `PENDING`, and the signer receives the invariant error code (e.g., `ERR-IDN-006`). The maker may cancel and resubmit.

**FR-CR-004: Rejection and Cancellation**
- A signer may reject a `PENDING` request with a mandatory reason (`RejectChangeRequest`); permission and AAL checks are the same as for signing.
- The submitting maker may cancel their own request while it is `PENDING`.
- Both release the pending request lock.

**FR-CR-005: Expiry**
The scheduler marks `PENDING` requests past `expires_at` (default 7 days) as `EXPIRED` and emits `ChangeRequestExpired`.

**FR-CR-006: Stale Requests from System Changes**
System changes (Fraud suspension, dormancy, corporate closure) increment the target's `version`. `PENDING` requests on that target are not changed immediately; they become `STALE` when someone tries to sign them (FR-CR-003 step 4). Deactivation of the target by the system immediately marks its `PENDING` requests `STALE`.

**FR-CR-007: Number of Signers**
Phase 1: exactly one signer per request. The `required_signers` column in the corporate projection is prepared for multi-signer (F-002) and is currently always 1.

**FR-CR-008: Request Trail**
Every request stores the maker, signer, timestamps, reason, channel (portal/mobile), and before and after values. Personal data in the payload is encrypted at column level (§12.1). Requests are never deleted during the retention period of their target identity.

## 8.3 Identity Lifecycle

**FR-LIFE-001: Identity Creation**
When `CREATE_IDENTITY` is signed: the identity is created `ACTIVE`, email stored `UNVERIFIED`, mobile stored `UNVERIFIED`, and `IdentityCreated` is emitted. Authentication consumes this event to generate and send the initial password (see §6.2). The identity cannot be used before the initial password is received, because Authentication has no credential for it yet.

**FR-LIFE-002: Suspension**
- By an admin (`SUSPEND_IDENTITY`, reason `ADMIN`) through maker-signer.
- By the Fraud Context (`SuspendIdentity` gRPC, reason `FRAUD`), immediately without maker-signer; must carry a `case_ref` from Fraud.
- By dormancy (reason `DORMANT`, FR-DORM-001).
- An identity already SUSPENDED cannot be suspended again with a different reason, except `FRAUD`, which always overrides other reasons (the previous reason is kept in history).
- Emits `IdentitySuspended`; Authentication performs force logout and revokes refresh tokens.

**FR-LIFE-003: Reactivation**
- Through `REACTIVATE_IDENTITY` (maker-signer).
- Reason `FRAUD`: only requests from Bank Administrators. A corporate admin submitting one → `ERR-CR-007`.
- Reasons `ADMIN` and `DORMANT`: corporate admin or bank-assisted.
- Reactivation does not lift a lockout in Authentication.
- Emits `IdentityReactivated`.

**FR-LIFE-004: Deactivation**
- Through `DEACTIVATE_IDENTITY` (maker-signer), or automatically when the corporate is closed (`CorporateClosed`).
- Final: a DEACTIVATED identity cannot be activated again. The same person returning must get a new identity with a new username.
- The identity's contacts become `RELEASED` so their email and mobile can be used by other identities.
- `PENDING` requests on this identity are marked `STALE`.
- Emits `IdentityDeactivated`; Authentication revokes all sessions, refresh tokens, credentials, and MFA factors of that identity.

**FR-LIFE-005: Minimum Admin Rule**
`SUSPEND_IDENTITY` or `DEACTIVATE_IDENTITY` on an admin (CORPORATE_ADMIN, or BANK_ADMINISTRATOR for the bank realm) is rejected with `ERR-IDN-006` if it would leave fewer than two ACTIVE admins in that realm. Exceptions, because they cannot be deferred: bank-assisted actions, Fraud suspension, dormancy suspension, and corporate closure. When an exception leaves a corporate with fewer than two active admins, Identity emits `AdminDeficitDetected` so bank operations contacts the corporate.

The same rule protects how roles are split: an admin who is the last active maker or signer in their realm cannot be suspended or deactivated. Because Authority owns roles, Identity calls `CheckAdminRemoval` at submission and again at signing, before the database transaction starts.
- An answer of `LAST_MAKER` or `LAST_SIGNER` → `ERR-IDN-006`. A replacement is given the role first, or the corporate uses bank-assisted.
- Authority unavailable → `ERR-CR-008` (retryable).
- The exceptions are the same as above; for exceptions, `CheckAdminRemoval` is not called.
- Two changes signed at nearly the same time can still get through before Authority receives the first event. Authority detects this as `AT_RISK` and notifies the bank.

**FR-LIFE-006: Impact of Corporate Status**
- `CorporateSuspended`: identity statuses do not change; the effective status of all the corporate's identities becomes SUSPENDED. Identity emits `CorporateIdentitiesSuspended` (one event per corporate, not per identity) so Authentication performs a bulk force logout.
- `CorporateReactivated`: effective status follows identity status again; `CorporateIdentitiesReactivated` is emitted.
- `CorporateClosed`: all the corporate's identities are deactivated by the system (FR-LIFE-004).

## 8.4 Profile and Contacts

**FR-PROFILE-001: Profile Data**
- Mandatory: full name, position, email, mobile number.
- Optional: ID number (NIK or passport) with its type, only when requested by the corporate or by regulation. Stored encrypted.
- Date of birth and other personal data outside this list are not collected.
- API clients have no human profile; they have a name, description, and technical owner (FR-CLIENT-001).

**FR-PROFILE-002: Profile Changes**
All profile changes go through `UPDATE_PROFILE` (maker-signer). Users cannot change their own profile directly; they can view it through `GET /api/v1/identity/me`.

**FR-CONTACT-001: Contact Uniqueness**
Email and mobile number are each globally unique among `UNVERIFIED` or `VERIFIED` contacts of ACTIVE or SUSPENDED identities. Uniqueness lookups use an HMAC of the normalized value (blind index), not the plain value. Shared emails are rejected by this uniqueness rule. There is no exception for the same person: a CORPORATE_ADMIN's contacts cannot be used to create a CORPORATE_USER, so a person holding both identities must have a different email and mobile for each. A contact can be used by another identity once its holder's identity is deactivated (contact status `RELEASED`).

**FR-CONTACT-002: Contact Change**
1. A maker submits `CHANGE_CONTACT` (email, mobile, or both); a signer signs.
2. The new contact is stored `UNVERIFIED`; the old contact stays `VERIFIED` and remains the OTP channel.
3. Identity generates a 6-digit code for the new contact and sends it through `SendSecureMessage` to Notification. The code is never placed in a Kafka event.
4. Identity emits `ContactChangeRequested`; Notification sends a "your contact is being changed" notice to the old contact.
5. The identity's owner logs in as usual (MFA OTP still goes to the old contact) and enters the code in the portal.
6. Correct code → the new contact becomes `VERIFIED`, the old one `SUPERSEDED`, and `ContactVerified` is emitted.
7. Not verified within 7 days → the new contact becomes `EXPIRED`, the old contact remains valid, and `ContactChangeExpired` is emitted.

**FR-CONTACT-003: Verification Code Rules**
- 6 cryptographically random digits; only its hash is stored.
- Valid for 30 minutes from sending.
- At most 5 wrong attempts per code; after that the code is void and the user must request a new one.
- Resend: at most 5 times per contact change, with at least 60 seconds between sends.
- Can only be entered by the identity's owner in an authenticated session (token `sub` = the contact's owner), or through Authentication during account setup (FR-CONTACT-004).

**FR-CONTACT-004: New User Contacts**
- A new user's email becomes `VERIFIED` when their account setup is complete (from the `LoginSucceeded` event, which is emitted only after every step is done), because the initial password is only sent to that email.
- A new user's mobile is verified at first login, after the mandatory password change and before MFA enrollment, with the same code as FR-CONTACT-003.
- During account setup the user has no Access Token, so they cannot call `/me/contacts/*`. Authentication requests and checks the code through the `SendPhoneVerification` and `VerifyPhone` RPCs (§11.5), after the user's password has been proven correct (FR-LOGIN-007 Authentication PRD).
- If the mobile is already `VERIFIED`, both RPCs still send and check a code as proof of possession; the contact status does not change and `ContactVerified` is not emitted again.

**FR-CONTACT-005: Providing Contacts to Notification**
`GetContactPoints(identity_id, purpose)` (gRPC, Notification and Authentication only) returns `VERIFIED` contacts. Exception: `purpose = INITIAL_CREDENTIAL` and `PASSWORD_RESET` return the `UNVERIFIED` email of an identity that has never logged in, so a user whose initial password has expired can still receive a reset link. DEACTIVATED or ANONYMIZED identities return no contacts.

## 8.5 API Clients

**FR-CLIENT-001: API Client Registration**
- Through `CREATE_API_CLIENT` (maker-signer) by a corporate admin or bank-assisted.
- Data: name (unique per corporate), description, technical owner (an ACTIVE CORPORATE_ADMIN or CORPORATE_USER in the same corporate), and allowed IP CIDR list (optional).
- API client registration does not require a product license.
- `client_id` is generated by the system at signing (`cli_` + 24 random characters), globally unique.
- `IdentityCreated` with `principal_type = API_CLIENT` is emitted. Generating and handing over the `client_secret` is the responsibility of Authentication: the secret is shown once in the Corporate Portal to a corporate admin and is never sent by email or through Kafka (FR-TOKEN-008 of the Authentication PRD).

**FR-CLIENT-002: API Client Changes**
Name, description, technical owner, and CIDR list are changed through `UPDATE_API_CLIENT`. The CIDR list is enforced by Authentication when issuing Client Credentials tokens; its latest value is obtained from `ResolveClient`.

**FR-CLIENT-003: API Client Lifecycle**
Suspension, reactivation, and deactivation of API clients follow FR-LIFE-002 to FR-LIFE-004. Dormancy does not apply to API clients in Phase 1. If the technical owner is deactivated, the API client stays active but is flagged `technical_contact_missing` and `ApiClientOwnerMissing` is emitted so the corporate admins appoint a new owner.

## 8.6 Onboarding, Bank Realm, and Bank Assistance

**FR-BANK-001: Initial Corporate Admins**
Onboarding is submitted and signed in Corporate (Corporate PRD FR-ONB-001 and FR-ONB-002). Identity does not repeat maker-signer; it only serves two RPCs from Corporate.
1. `ValidateInitialAdmins` checks the format and uniqueness of usernames, emails, and mobile numbers, then returns every violation (`ref`, `field`, `reason`). It reserves nothing.
2. `CreateInitialAdmins` requires the corporate to be projected already (otherwise → `CORPORATE_NOT_PROJECTED`, retryable) and ACTIVE, at least two CORPORATE_ADMINs, and a bank maker and signer who are different people.
3. All admins are created in one transaction; one failure (e.g., non-unique email) → all are rolled back and the violations are returned.
4. `IdentityCreated` is emitted per admin; Authentication sends each an initial password.
5. `onboarding_id` is the idempotency key: a repeated call after success returns the same `identity_id` values. Refused calls are not stored, so the same `onboarding_id` can be used again once the data is corrected.
6. Only one onboarding per corporate (`ERR-IDN-008`); further admins are added through `CREATE_IDENTITY` by corporate admins or bank-assisted.
7. The document number, maker, and signer from Corporate are stored as evidence of approval.

**FR-BANK-002: Bank Realm Management**
BANK_ADMINISTRATORs are created, changed, suspended, and deactivated through maker-signer by other Bank Administrators. The Minimum Admin Rule applies to the bank realm.

**FR-BANK-003: Bank Assistance (Bank-Assisted)**
- A Bank Administrator may submit any request on any corporate's identities with `bank_assisted = true` and a mandatory `request_letter_ref` (without it → `ERR-CR-010`).
- Maker and signer are both Bank Administrators.
- May break the Minimum Admin Rule (FR-LIFE-005).
- Bank Administrators can only sign, reject, or cancel requests created by Bank Administrators. Requests created by corporate admins are read-only to them.
- Bank-assisted requests are visible to the corporate's admins (read-only) and trigger a notification to all active admins of that corporate.

**FR-BANK-004: Break-Glass Bootstrap**
- An administrative command `identity-service bootstrap-bank-admins`, run inside the Identity container (`docker compose exec`); there is no REST or gRPC endpoint for it.
- Can only run when the bank realm has fewer than two ACTIVE BANK_ADMINISTRATORs.
- Admins locked out by failed logins remain ACTIVE, so this procedure does not apply to them. They are unlocked through the Authentication emergency command (FR-LOGIN-008 Authentication PRD).
- Creates exactly two BANK_ADMINISTRATORs at once; must cite the written approval numbers of two officers (e.g., CISO and Head of Operations).
- Emits `BreakGlassBootstrapExecuted` and an alert to the security team.
- Neither identity has a role yet. The bootstrap continues in Authority with the `bootstrap-bank-roles` command, which gives one person the maker role and the other the signer role (Authority PRD).
- The full procedure (dual custody, approval storage) is written in the operational runbook.

## 8.7 Dormancy and Retention

**FR-DORM-001: Dormancy**
- `last_login_at` is updated from `LoginSucceeded` (idempotent consumer; the value only moves forward).
- A daily scheduler suspends ACTIVE human identities whose `last_login_at` (or `created_at` if never logged in) is older than the dormancy period (default 90 days; can be overridden per corporate through the corporate projection), with reason `DORMANT`.
- A warning notification is sent 14 days before dormancy (`DormancyWarning`).
- Does not apply to API clients in Phase 1.

**FR-RET-001: Retention and Anonymization**
- DEACTIVATED identities are kept for the retention period (default 10 years from deactivation, referring to Law No. 8 of 1997 on Company Documents; to be confirmed by Compliance).
- After the retention period, the scheduler anonymizes: profile, contacts, and personal data values in request payloads are removed; the username is replaced by an HMAC tombstone; `identity_id`, type, corporate, and status history (without personal data) are kept.
- Emits `IdentityAnonymized`.

**FR-RET-002: Data Subject Requests (UU PDP)**
A deletion request from an active user is processed as `DEACTIVATE_IDENTITY` by the corporate admins; data is kept for the retention period on the basis of legal obligation, then anonymized. Requests to access personal data are served through `GET /api/v1/identity/me`.

## 8.8 Business Rules

| ID | Rule |
|---|---|
| BR-IDN-001 | No human-initiated identity change without maker-signer. Exceptions: suspension by the Fraud Context, and creation of initial corporate admins, whose maker-signer already happened in Corporate (FR-BANK-001) |
| BR-IDN-002 | A maker cannot sign their own request; the signer must not be the subject of the request |
| BR-IDN-003 | A target may have only one `PENDING` request |
| BR-IDN-004 | Signing requires AAL2 and a direct, uncached permission check with Authority |
| BR-IDN-005 | Principal type, realm, corporate, and username are immutable; a username is never reused in the same realm |
| BR-IDN-006 | A CORPORATE_ADMIN may not perform cash management transactions |
| BR-IDN-007 | Every realm has at least two ACTIVE admins, including at least one maker and one signer (FR-LIFE-005), except as a result of bank-assisted actions, Fraud, dormancy, or corporate closure |
| BR-IDN-008 | Reactivation from a `FRAUD` suspension only by Bank Administrators |
| BR-IDN-009 | Email and mobile are globally unique among ACTIVE/SUSPENDED identities, with no exception for the same person; shared emails are not allowed; contacts are released when the identity is deactivated |
| BR-IDN-010 | Only `VERIFIED` contacts are used for OTP; new contacts are verified by their owner in an authenticated session or during account setup |
| BR-IDN-011 | Verification codes and initial passwords are never placed in Kafka events |
| BR-IDN-012 | Bank assistance is always available and always requires the corporate's official request letter number |
| BR-IDN-013 | A corporate identity's corporate is determined from the caller's token claims, never from the request body |

---

# 9. User Stories & Acceptance Criteria

## US-001: Adding a New Transaction User
**As a** corporate admin (maker), **I want** to submit a new user, **so that** a new employee can perform transactions once another admin approves.

**Acceptance Criteria:**
- Submitting a valid username, name, position, email, and mobile produces a `PENDING` request
- A username ever used in the same corporate (including by an inactive user) is rejected
- An email or mobile used by another active identity (in any corporate) is rejected
- Signer admins receive a notification of a request awaiting signature
- The user does not exist (cannot log in) before the request is signed

## US-002: Signing a Request
**As a** corporate admin (signer), **I want** to review the before and after values and then sign, **so that** the change takes effect under dual control.

**Acceptance Criteria:**
- Request detail shows the maker, time, reason, and before/after comparison
- Signing one's own request is rejected (`ERR-CR-002`)
- Signing a request whose subject is oneself is rejected (`ERR-CR-003`)
- A token without MFA (AAL1) is asked to step up (`ERR-CR-009`)
- A signer right just revoked in Authority immediately causes signing to be rejected
- After signing, the new user receives an initial password by email

## US-003: Rejecting or Cancelling a Request
**As a** corporate admin, **I want** to reject (as signer) or cancel (as maker) a request, **so that** a mistaken proposal does not take effect.

**Acceptance Criteria:**
- Rejection requires a reason, visible to the maker
- Only the submitting maker can cancel
- After rejection or cancellation, a new request on the same target can be submitted

## US-004: Deactivating a Departing Employee
**As a** corporate admin, **I want** to deactivate a user who has left, **so that** they lose access immediately.

**Acceptance Criteria:**
- After signing, the user's active sessions are revoked within < 1 minute
- The next login with that username fails
- The username cannot be used again in the same corporate
- Their email and mobile can be used for another identity
- Deactivating an admin that would leave fewer than two active admins is rejected (`ERR-IDN-006`)
- Deactivating the only active maker or signer is also rejected (`ERR-IDN-006`)

## US-005: Changing a Mobile Number
**As a** corporate user, **I want** my new mobile number to be used for OTP, **so that** I can still log in after changing numbers.

**Acceptance Criteria:**
- The change is submitted by a maker and signed by a signer; the user cannot change it themselves
- A verification code is sent to the new number; a notice is sent to the old number
- Login OTP still goes to the old number until the new number is verified
- The code can only be entered after the user logs in
- 5 wrong codes void the code; the code is valid for 30 minutes
- Not verified within 7 days → the change expires and the old number remains valid

## US-006: First Login of a New User
**As a** new user, **I want** to set up my account at first login, **so that** my account is secure from the start.

**Acceptance Criteria:**
- Logging in with the initial password from email opens account setup; the email becomes verified once every step is complete
- The user must change the password before continuing
- The user must verify their mobile number before MFA enrollment
- An initial password past its validity cannot be used

## US-007: Registering an API Client
**As a** corporate admin, **I want** to register our ERP system as an API client, **so that** the ERP can call the Public API.

**Acceptance Criteria:**
- The technical owner must be an active user in the same corporate
- After signing, a `client_id` is issued and visible in the API client list
- A changed CIDR list applies from the next token issuance

## US-008: Corporate Onboarding by the Bank
**As a** Bank Administrator, **I want** to register a new corporate's initial admins, **so that** the corporate can manage its own users.

**Acceptance Criteria:**
- Onboarding is submitted and signed in Corporate; Identity receives `CreateInitialAdmins`
- A call with fewer than two admins is rejected
- A corporate that is not projected yet results in `CORPORATE_NOT_PROJECTED` and can be retried
- All admins are created together or not at all
- Each admin receives their own initial password
- A second onboarding for the same corporate is rejected
- A repeated call with the same `onboarding_id` does not create the admins twice

## US-009: Bank Assistance
**As a** Bank Administrator, **I want** to reset a corporate's admins on the basis of an official letter, **so that** a corporate that has lost its admins can operate again.

**Acceptance Criteria:**
- A request without a letter number is rejected (`ERR-CR-010`)
- Maker and signer are both Bank Administrators
- All active admins of the corporate are notified
- The request appears in the corporate's history marked as bank-assisted

## US-010: Suspension by Fraud
**As a** fraud analyst (through the Fraud Context), **I want** to suspend an identity immediately, **so that** funds cannot be diverted during an investigation.

**Acceptance Criteria:**
- The suspension applies without maker-signer, with a mandatory `case_ref`
- The user's sessions are revoked within < 1 minute
- Corporate admins cannot reactivate; only Bank Administrators can
- `PENDING` requests on that identity become stale when signed

## US-011: Dormancy
**As a** compliance officer, **I want** unused accounts to be suspended automatically, **so that** abandoned accounts do not become a gap.

**Acceptance Criteria:**
- A user with no login for 90 days is suspended with reason `DORMANT`
- A warning is sent 14 days before
- Reactivation through corporate admin maker-signer
- API clients are not subject to dormancy

## US-012: Viewing One's Own Profile
**As a** corporate user, **I want** to see the personal data stored about me, **so that** I can make sure it is correct.

**Acceptance Criteria:**
- Shows name, position, email and mobile (with verification status), and principal type
- The ID number is shown masked
- No direct edit action; guidance to contact the corporate admins is shown

---

# 10. Architecture

## 10.1 Architectural Style
Follows §2 of the Platform Conventions: Hexagonal Architecture (Ports and Adapters) + Clean Architecture, an independently deployable microservice, with `domain`, `usecase`, `repository`, and `delivery` layers.

```
┌────────────────────────────────────────────────────────────────────┐
│                        Identity Service                            │
│                                                                    │
│  ┌──────────────┐    ┌────────────────────────────────────────┐   │
│  │   Delivery   │───▶│                Usecase                 │   │
│  │  (Inbound)   │    └────────────────┬───────────────────────┘   │
│  │ - REST (chi) │                     │                            │
│  │ - gRPC       │    ┌────────────────▼───────────────────────┐   │
│  │   (internal) │    │                Domain                  │   │
│  │ - Event      │    │  (Identity, ChangeRequest,             │   │
│  │   Consumer   │    │   CorporateAdministration, Events)     │   │
│  │ - Scheduler  │    └────────────────┬───────────────────────┘   │
│  └──────────────┘                     │                            │
│  ┌──────────────┐                     │                            │
│  │  Repository  │◀───────────────────┘                            │
│  │  (Outbound)  │                                                  │
│  │ - PostgreSQL │  - Authority client (gRPC)                       │
│  │ - Kafka      │  - Notification client (gRPC)                    │
│  │ - Vault      │                                                  │
│  └──────────────┘                                                  │
└────────────────────────────────────────────────────────────────────┘
```

## 10.2 Technology Stack

Follows §3 of the Platform Conventions: Go, `go-chi/chi` v5 for REST (handwritten, no code generator), `grpc-go` for internal RPC, contracts in `probopass` (package `probopass.identity.v1`), the `kingler` platform library, PostgreSQL 16, Redis 7, Kafka, Vault, Kong, Docker Compose, OpenTelemetry. Identity-specific additions:

| Layer | Technology | Rationale |
|---|---|---|
| Column encryption | Vault Transit Engine (envelope encryption) | Personal data (NIK, email, mobile, request payloads) is encrypted in the application; keys never sit in the database |
| Blind index | HMAC-SHA256 with a key from Vault | Uniqueness lookups for email, mobile, and username tombstones without storing searchable plain values |
| Scheduler | Internal job with leader election (PostgreSQL advisory lock) | Request expiry, dormancy, retention; only one instance runs it |

## 10.3 Statelessness Design

All containers are stateless:
- **Identities, requests, contacts, corporate projection** → PostgreSQL
- **Contact verification rate limit counters** → Redis
- **Encryption and HMAC keys** → Vault (HMAC key cached in memory; encryption through Transit)
- Identity resolution is served directly from PostgreSQL; the resolution cache lives on the Authentication side (R-003 of the Authentication PRD)

## 10.4 Outbox and Inbox Pattern

Follows §9 of the Platform Conventions (`kingler/pkg/platform/outbox` and `inbox`). The Kafka record key is `identity_id`; for corporate-level events (`CorporateIdentitiesSuspended`, `AdminDeficitDetected`) it is `corporate_id`. Consumers of events from the Corporate Context and Authentication are idempotent by `event_id` (`processed_events` table). The corporate projection only accepts events with a newer version than the stored one, so out-of-order events do not overwrite the latest status.

## 10.5 API Transport

Transport, contract, and port rules follow §4 of the Platform Conventions:

| Need | Transport | Caller |
|---|---|---|
| Identity queries, request submission/signing, contact verification | REST (§11) | Corporate Portal BFF and Bank Administration Portal BFF via the internal API Gateway; Mobile Approval via the public API Gateway (request queries, sign, and reject only) |
| `ResolveIdentity`, `ResolveClient` | gRPC `InternalIdentityService` | Authentication |
| `GetContactPoints` | gRPC `InternalIdentityService` | Notification, Authentication |
| `SendPhoneVerification`, `VerifyPhone` | gRPC `InternalIdentityService` | Authentication |
| `SuspendIdentity` | gRPC `InternalIdentityService` | Fraud/Risk |
| `ValidateInitialAdmins`, `CreateInitialAdmins` | gRPC `InternalIdentityService` | Corporate |
| `ValidateIdentities` | gRPC `InternalIdentityService` | Workflow, Authentication |
| `CheckPermission`, `CheckAdminRemoval`, `ListCorporates`, `SendSecureMessage` | Outbound gRPC | Identity as client |

- The REST port is only for Kong; the gRPC port is only for Authentication, Notification, Corporate, Workflow, and Fraud/Risk. Callers per RPC: `ResolveIdentity`/`ResolveClient` only Authentication; `GetContactPoints` only Notification and Authentication; `SendPhoneVerification`/`VerifyPhone` only Authentication; `SuspendIdentity` only Fraud/Risk; `ValidateInitialAdmins`/`CreateInitialAdmins` only Corporate; `ValidateIdentities` only Workflow and Authentication. This is a design rule (§5.2 of the Platform Conventions); Docker Compose has no network enforcement, so any container on the internal network can technically call any RPC.
- The REST caller's identity comes from the `X-Authenticated-User` header forwarded by the API Gateway (§6 of the Platform Conventions); Identity rejects requests without a valid header.
- Error handling, code parity, and observability follow §8 of the Platform Conventions.

---

# 11. REST API Design

The response contract follows §7 of the Platform Conventions, with the `/api/v1/identity` prefix. All endpoints require an access token; the caller's corporate and identity are taken from `X-Authenticated-User` (§6 of the Platform Conventions).

## Identity Error Code Catalog

| Code | Meaning |
|---|---|
| `ERR-IDN-001` | Identity not found (or outside the caller's corporate) |
| `ERR-IDN-002` | Username already used or previously used in this realm |
| `ERR-IDN-003` | Email already used by another active identity |
| `ERR-IDN-004` | Mobile number already used by another active identity |
| `ERR-IDN-005` | Invalid status transition |
| `ERR-IDN-006` | Violates the Minimum Admin Rule, or the target is the last active maker/signer |
| `ERR-IDN-007` | Corporate not active or not registered |
| `ERR-IDN-008` | Corporate already onboarded |
| `ERR-CR-001` | Request not found |
| `ERR-CR-002` | Maker cannot sign their own request |
| `ERR-CR-003` | Signer is the subject of the request |
| `ERR-CR-004` | Request is no longer PENDING |
| `ERR-CR-005` | Request is stale; the target has changed |
| `ERR-CR-006` | Request expired |
| `ERR-CR-007` | Not authorized for this action |
| `ERR-CR-008` | Permission check unavailable; try again |
| `ERR-CR-009` | MFA (AAL2) required for this action |
| `ERR-CR-010` | Bank-assisted requires a request letter number |
| `ERR-CR-012` | Target still has a request awaiting signature |
| `ERR-CONTACT-001` | Wrong verification code |
| `ERR-CONTACT-002` | Verification code expired or voided |
| `ERR-CONTACT-003` | Resend limit reached or too soon |
| `ERR-CONTACT-004` | No pending contact verification |

Request validation errors use the common `ERR-REQUEST-*` family (§7.5 of the Platform Conventions).

## 11.1 Corporate Identity API (Corporate Admins)

### GET /api/v1/identity/users
Lists identities in the caller's corporate. Query: `principal_type`, `status`, `q` (name/username), `page`, `page_size`. Returns `identity_id`, `username`, `principal_type`, `status`, `status_reason`, `full_name`, `position`, `last_login_at`, `has_pending_request`.

### GET /api/v1/identity/users/{identity_id}
Identity detail, including contacts (partially masked) with their verification status and status history. An identity outside the caller's corporate → `ERR-IDN-001`.

### POST /api/v1/identity/users/{identity_id}/national-id/reveal
Shows the full ID number. Requires the `identity.pii.reveal` permission; recorded as `SensitiveDataViewed`.

### GET /api/v1/identity/api-clients
### GET /api/v1/identity/api-clients/{identity_id}
List and detail of the caller's corporate's API clients: `client_id`, name, description, technical owner, CIDR list, status.

## 11.2 Change Request API

### POST /api/v1/identity/change-requests
**Request (`CREATE_IDENTITY` example):**
```json
{
  "request_type": "CREATE_IDENTITY",
  "reason": "New treasury division employee",
  "payload": {
    "principal_type": "CORPORATE_USER",
    "username": "budi.santoso",
    "full_name": "Budi Santoso",
    "position": "Treasury Staff",
    "email": "budi.santoso@acme.co.id",
    "phone": "+6281234567890"
  }
}
```
**Request (`DEACTIVATE_IDENTITY` example):** `{ "request_type": "DEACTIVATE_IDENTITY", "target_identity_id": "…", "reason": "Resigned effective 2026-12-31" }`
**Response 200:** `data` contains `request_id`, `status` (`PENDING`), `expires_at`.
**Response 200 (error):** `ERR-CR-007`, `ERR-CR-008`, `ERR-CR-012`, `ERR-IDN-002..007`, `ERR-REQUEST-*`.

### GET /api/v1/identity/change-requests
Lists requests in the caller's corporate. Query: `status`, `request_type`, `mine` (submitted by me), `signable` (ones I may sign: not mine and not about me).

### GET /api/v1/identity/change-requests/{request_id}
Request detail with `payload_before`, `payload_after`, `payload_digest`, maker, signer, reason, and the bank-assisted marker.

### POST /api/v1/identity/change-requests/{request_id}/sign
**Request:** `{ "payload_digest": "sha256:9f2c…" }` — the digest from the request detail shown to the signer (§16.6); mismatch → `ERR-CR-005`.
**Response 200:** `data` contains `request_id`, `status` (`SIGNED`), and `identity_id` (for identity or API client creation), plus `client_id` for API clients.
**Response 200 (error):** `ERR-CR-002..009`, `ERR-IDN-002..007`.

### POST /api/v1/identity/change-requests/{request_id}/reject
**Request:** `{ "reason": "Wrong position data" }`
**Response 200:** `data` contains `request_id`, `status` (`REJECTED`).

### POST /api/v1/identity/change-requests/{request_id}/cancel
**Response 200:** `data` contains `request_id`, `status` (`CANCELLED`). Not the submitting maker → `ERR-CR-007`.

The request list/detail `GET` endpoints, `sign`, and `reject` are also reachable from Mobile Approval through the public API Gateway.

## 11.3 Own Profile and Contact Verification API

### GET /api/v1/identity/me
The caller's profile: name, position, principal type, corporate, contacts with verification status, and whether a contact change is awaiting verification.

### POST /api/v1/identity/me/contacts/verify
**Request:** `{ "contact_type": "PHONE", "code": "482913" }`
**Response 200:** `data` contains `contact_type`, `status` (`VERIFIED`).
**Response 200 (error):** `ERR-CONTACT-001`, `ERR-CONTACT-002`, `ERR-CONTACT-004`.

### POST /api/v1/identity/me/contacts/resend
**Request:** `{ "contact_type": "PHONE" }`
**Response 200:** `data` `{}`. Over the limit → `ERR-CONTACT-003` with `retry_after` in `data`.

## 11.4 Bank Administrator API

Reachable only from the Bank Administration Portal BFF through the internal API Gateway; the token must have the Bank Administration Portal `aud`.

- **Permissions:** every `GET` endpoint requires `identity.admin.read`; submitting and cancelling `identity.request.submit`; signing and rejecting `identity.request.sign`. Without the permission → `ERR-CR-007`; Authority unavailable → `ERR-CR-008`.
- **Lists** return `items`, `page`, `page_size` (max. 100), and `total`.

### GET /api/v1/identity/admin/users/{identity_id}
Detail of one identity in the bank realm or any corporate. The content is the same as the detail in §11.1, plus `realm`, `corporate_id` (empty for the bank realm), `version`, and `open_request_id` (empty when there is no `PENDING` request). Contacts and the ID number are masked. Not found → `ERR-IDN-001`.

### POST /api/v1/identity/admin/users/{identity_id}/national-id/reveal
Same as §11.1 for any identity. Requires the `identity.pii.reveal` permission; recorded as `SensitiveDataViewed`.

### GET /api/v1/identity/admin/corporates/{corporate_id}/api-clients
### GET /api/v1/identity/admin/corporates/{corporate_id}/api-clients/{identity_id}
List and detail of one corporate's API clients, with the same content as §11.1. An API client of another corporate → `ERR-IDN-001`.

### GET /api/v1/identity/admin/corporates/{corporate_id}/users
### GET /api/v1/identity/admin/corporates/{corporate_id}/change-requests
Same as §11.1 and §11.2 for a given corporate.

### GET /api/v1/identity/admin/bank-users
Lists BANK_ADMINISTRATORs.

### GET /api/v1/identity/admin/change-requests
Lists requests across corporates and the bank realm, ordered by nearest `expires_at`. Query: `realm` (`BANK`, `CORPORATE`), `corporate_id`, `status`, `request_type`, `mine`, `signable`, `page`, `page_size`. `signable` contains only `PENDING` requests created by another Bank Administrator and not about the caller.

**Response 200 (`data`):**
```json
{
  "items": [
    {
      "request_id": "b2f6c1d4-7e35-4a09-9c81-0d4e5f6a7b08",
      "request_type": "CHANGE_CONTACT",
      "realm": "CORPORATE",
      "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
      "target_identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001",
      "status": "PENDING",
      "bank_assisted": "true",
      "maker_identity_id": "5b1e0c1a-0021-4c1e-9a10-000000000021",
      "submitted_at": "2027-01-02T02:00:00Z",
      "expires_at": "2027-01-09T02:00:00Z"
    }
  ],
  "page": "1",
  "page_size": "20",
  "total": "1"
}
```

### GET /api/v1/identity/admin/change-requests/{request_id}
Same as the detail in §11.2, plus `realm`, `corporate_id`, `bank_assisted`, and `request_letter_ref`. While the request is `PENDING`, the proposed email and mobile are shown in full so the signer can match them against the letter; once decided, both are masked. The ID number is always masked. Not found → `ERR-CR-001`.

### POST /api/v1/identity/admin/change-requests
Same as §11.2, plus:
- `corporate_id` is required for corporate targets;
- `bank_assisted` (`"true"`) and `request_letter_ref` are required for changes to corporate identities.

### POST /api/v1/identity/admin/change-requests/{request_id}/sign | /reject | /cancel
Same as §11.2, but only for requests created by a Bank Administrator. Requests created by a corporate admin → `ERR-CR-007`.

## 11.5 Internal gRPC Contract (`probopass.identity.v1.InternalIdentityService`)

| RPC | Caller | Request | Response |
|---|---|---|---|
| `ResolveIdentity` | Authentication | `realm`, `company_code`, `username` | `identity_id`, `principal_type`, `corporate_id`, `effective_status`; or `NOT_FOUND` error |
| `ResolveClient` | Authentication | `client_id` | `identity_id`, `corporate_id`, `effective_status`, `ip_allowlist`; or `NOT_FOUND` |
| `GetContactPoints` | Notification, Authentication | `identity_id`, `purpose` | list of `contact_type`, `value`, `status` |
| `SendPhoneVerification` | Authentication | `identity_id` | `masked_phone`; or `ERR-CONTACT-003` with `retry_after` |
| `VerifyPhone` | Authentication | `identity_id`, `code` | `status` (`VERIFIED`); or `ERR-CONTACT-001`, `ERR-CONTACT-002`, `ERR-CONTACT-004` |
| `SuspendIdentity` | Fraud/Risk | `identity_id`, `case_ref`, `note` | `identity_id`, `status`, `status_reason` |
| `ValidateInitialAdmins` | Corporate | `company_code`, `admins[]` (`ref`, username, profile, email, mobile) | `violations[]` (`ref`, `field`, `reason`) |
| `CreateInitialAdmins` | Corporate | `onboarding_id`, `corporate_id`, `admins[]`, `reference_document`, `maker_identity_id`, `signer_identity_id` | `ref` → `identity_id`; or `violations[]`, `CORPORATE_NOT_PROJECTED` (retryable), `ERR-IDN-007`, `ERR-IDN-008` |
| `ValidateIdentities` | Workflow, Authentication | `identity_ids[]` | per identity: `principal_type`, `corporate_id`, `effective_status`; or `NOT_FOUND` |

---

# 12. Database Design

## 12.1 Design Principles

- Follows §12.1 of the Authentication PRD: 3NF, UUID primary keys, foreign keys for integrity.
- Personal data is encrypted in the application (Vault Transit, `*_enc` columns); lookup columns use HMAC (`*_hmac`), not plain values.
- No hard delete of identities and requests; personal data is removed through anonymization (FR-RET-001).
- Optimistic locking through the `version` column on `identities`.

## 12.2 Table Definitions

### corporate_projection

```sql
CREATE TABLE corporate_projection (
    corporate_id        UUID PRIMARY KEY,
    company_code        VARCHAR(32) NOT NULL UNIQUE,   -- normalized (uppercase, trim)
    status              VARCHAR(16) NOT NULL,          -- ACTIVE / SUSPENDED / CLOSED
    required_signers    INT NOT NULL DEFAULT 1,        -- always 1 in Phase 1 (FR-CR-007)
    dormancy_days       INT NOT NULL DEFAULT 90,
    onboarded_at        TIMESTAMPTZ,                   -- set when CreateInitialAdmins succeeds
    source_version      BIGINT NOT NULL,               -- version of the last applied Corporate event
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### identities

```sql
CREATE TABLE identities (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    principal_type      VARCHAR(32) NOT NULL,          -- BANK_ADMINISTRATOR / CORPORATE_ADMIN / CORPORATE_USER / API_CLIENT
    realm               VARCHAR(16) NOT NULL,          -- BANK / CORPORATE
    corporate_id        UUID REFERENCES corporate_projection(corporate_id),
    username            VARCHAR(64),                   -- normalized; NULL for API clients and after anonymization
    status              VARCHAR(16) NOT NULL DEFAULT 'ACTIVE',
    status_reason       VARCHAR(16),                   -- ADMIN / FRAUD / DORMANT; only when SUSPENDED
    status_changed_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    version             BIGINT NOT NULL DEFAULT 1,
    last_login_at       TIMESTAMPTZ,
    created_by_request  UUID,                          -- NULL for break-glass and initial corporate admins
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deactivated_at      TIMESTAMPTZ,
    anonymized_at       TIMESTAMPTZ,
    CHECK ((realm = 'BANK') = (corporate_id IS NULL)),
    CHECK ((status = 'SUSPENDED') = (status_reason IS NOT NULL))
);
CREATE UNIQUE INDEX uq_identities_corp_username ON identities(corporate_id, username) WHERE realm = 'CORPORATE' AND username IS NOT NULL;
CREATE UNIQUE INDEX uq_identities_bank_username ON identities(username) WHERE realm = 'BANK' AND username IS NOT NULL;
CREATE INDEX idx_identities_corp_status ON identities(corporate_id, principal_type, status);
CREATE INDEX idx_identities_dormancy ON identities(last_login_at) WHERE status = 'ACTIVE' AND principal_type <> 'API_CLIENT';
CREATE INDEX idx_identities_retention ON identities(deactivated_at) WHERE status = 'DEACTIVATED';
```

### identity_status_history

```sql
CREATE TABLE identity_status_history (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identity_id     UUID NOT NULL REFERENCES identities(id),
    from_status     VARCHAR(16),
    to_status       VARCHAR(16) NOT NULL,
    reason          VARCHAR(16),
    source          VARCHAR(32) NOT NULL,              -- CHANGE_REQUEST / FRAUD / DORMANCY / CORPORATE_EVENT / BREAK_GLASS / ONBOARDING
    source_ref      VARCHAR(128),                      -- request_id, case_ref, onboarding_id, or event_id
    changed_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_status_history_identity ON identity_status_history(identity_id, changed_at DESC);
```

### identity_profiles

```sql
CREATE TABLE identity_profiles (
    identity_id         UUID PRIMARY KEY REFERENCES identities(id),
    full_name_enc       BYTEA,                         -- NULL after anonymization
    position_enc        BYTEA,
    national_id_type    VARCHAR(16),                   -- NIK / PASSPORT; optional
    national_id_enc     BYTEA,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### contact_points

```sql
CREATE TABLE contact_points (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identity_id     UUID NOT NULL REFERENCES identities(id),
    contact_type    VARCHAR(8) NOT NULL,               -- EMAIL / PHONE
    value_enc       BYTEA,                             -- NULL after anonymization
    value_hmac      BYTEA NOT NULL,                    -- blind index of the normalized value
    status          VARCHAR(16) NOT NULL,              -- UNVERIFIED / VERIFIED / SUPERSEDED / EXPIRED / RELEASED
    verified_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
-- Global uniqueness (BR-IDN-009): a value may be held by only one contact still in force
CREATE UNIQUE INDEX uq_contact_active_value ON contact_points(contact_type, value_hmac) WHERE status IN ('UNVERIFIED', 'VERIFIED');
CREATE INDEX idx_contact_identity ON contact_points(identity_id, contact_type, status);
```

While a contact change is pending, one identity holds two contacts in force for the same type (old `VERIFIED`, new `UNVERIFIED`); they have different values, so this does not conflict with the unique index.

### contact_verifications

```sql
CREATE TABLE contact_verifications (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contact_point_id UUID NOT NULL REFERENCES contact_points(id),
    code_hash        VARCHAR(255) NOT NULL,
    code_expires_at  TIMESTAMPTZ NOT NULL,             -- 30 minutes from sending
    attempt_count    INT NOT NULL DEFAULT 0,           -- max 5 per code
    send_count       INT NOT NULL DEFAULT 1,           -- max 5 per change
    last_sent_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    change_expires_at TIMESTAMPTZ NOT NULL,            -- 7 days from request signing
    verified_at      TIMESTAMPTZ
);
CREATE UNIQUE INDEX uq_verification_contact ON contact_verifications(contact_point_id);
```

### api_clients

```sql
CREATE TABLE api_clients (
    identity_id                   UUID PRIMARY KEY REFERENCES identities(id),
    client_id                     VARCHAR(32) NOT NULL UNIQUE,
    name                          VARCHAR(128) NOT NULL,
    description                   TEXT,
    technical_contact_identity_id UUID REFERENCES identities(id),
    technical_contact_missing     BOOLEAN NOT NULL DEFAULT FALSE,
    ip_allowlist                  CIDR[] NOT NULL DEFAULT '{}',
    updated_at                    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Name uniqueness per corporate is enforced in the application at signing (under the corporate projection row lock).

### change_requests

```sql
CREATE TABLE change_requests (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    request_type        VARCHAR(32) NOT NULL,
    realm               VARCHAR(16) NOT NULL,
    corporate_id        UUID REFERENCES corporate_projection(corporate_id),
    target_identity_id  UUID REFERENCES identities(id),   -- NULL for creation
    lock_key            VARCHAR(160) NOT NULL,             -- identity_id or proposed realm+username
    target_version      BIGINT,
    payload_before_enc  BYTEA,
    payload_after_enc   BYTEA NOT NULL,
    payload_summary     JSONB NOT NULL,                    -- changed fields without personal data values, for lists and audit
    reason              TEXT NOT NULL,
    maker_identity_id   UUID NOT NULL REFERENCES identities(id),
    maker_channel       VARCHAR(16) NOT NULL,              -- CORPORATE_PORTAL / BANK_PORTAL
    signer_identity_id  UUID REFERENCES identities(id),
    signer_channel      VARCHAR(16),                       -- CORPORATE_PORTAL / BANK_PORTAL / MOBILE
    status              VARCHAR(16) NOT NULL DEFAULT 'PENDING',
    decision_reason     TEXT,
    bank_assisted       BOOLEAN NOT NULL DEFAULT FALSE,
    request_letter_ref  VARCHAR(128),
    submitted_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at          TIMESTAMPTZ NOT NULL,
    decided_at          TIMESTAMPTZ,
    CHECK (NOT bank_assisted OR request_letter_ref IS NOT NULL)
);
-- Pending Request Lock (BR-IDN-003)
CREATE UNIQUE INDEX uq_change_requests_pending_lock ON change_requests(lock_key) WHERE status = 'PENDING';
CREATE INDEX idx_change_requests_corp_status ON change_requests(corporate_id, status, submitted_at DESC);
CREATE INDEX idx_change_requests_expiry ON change_requests(expires_at) WHERE status = 'PENDING';
CREATE INDEX idx_change_requests_status_expiry ON change_requests(status, expires_at, id);   -- cross-corporate list (§11.4)
```

### corporate_onboardings

```sql
CREATE TABLE corporate_onboardings (
    onboarding_id       UUID PRIMARY KEY,                  -- idempotency key from Corporate
    corporate_id        UUID NOT NULL UNIQUE REFERENCES corporate_projection(corporate_id),
    result              JSONB NOT NULL,                    -- ref → identity_id
    reference_document  VARCHAR(128) NOT NULL,
    maker_identity_id   UUID NOT NULL REFERENCES identities(id),
    signer_identity_id  UUID NOT NULL REFERENCES identities(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CHECK (maker_identity_id <> signer_identity_id)
);
```

A row is written only when all admins are created, in the same transaction.

### username_tombstones

```sql
CREATE TABLE username_tombstones (
    realm_key       VARCHAR(64) NOT NULL,              -- 'BANK' or corporate_id
    username_hmac   BYTEA NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (realm_key, username_hmac)
);
```

### outbox and processed_events
Follows §9.1 of the Platform Conventions (`outbox`) and the `kingler` inbox table (`processed_events`).

## 12.3 Entity-Relationship Summary

```
corporate_projection (1) ──── (N) identities
identities (1) ─────────────── (1) identity_profiles
identities (1) ─────────────── (N) contact_points
contact_points (1) ─────────── (0..1) contact_verifications
identities (1) ─────────────── (0..1) api_clients
identities (1) ─────────────── (N) identity_status_history
identities (1) ─────────────── (N) change_requests (as target, maker, or signer)
corporate_projection (1) ──── (N) change_requests
```

---

# 13. Domain Events

The envelope follows §9.5 of the Platform Conventions, with `event_type` prefixed `identity.` and `source_service` `identity-module`. Payloads never carry full personal data values: email and mobile are written masked (`b***@acme.co.id`, `+62812****7890`), and the ID number is never included.

## 13.1 ChangeRequestSubmitted
**Business Meaning:** A maker proposed an identity change; the change has not taken effect.
**Producer:** ChangeRequest
**Consumers:** Notification (notice to prospective signers), Audit

```json
{
  "request_id": "cr_01JF…",
  "request_type": "CREATE_IDENTITY",
  "realm": "CORPORATE",
  "corporate_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "target_identity_id": null,
  "maker_identity_id": "identity_01H9…",
  "bank_assisted": false,
  "changed_fields": ["username", "full_name", "position", "email", "phone"],
  "expires_at": "2026-12-28T09:00:00Z",
  "occurred_at": "2026-12-21T09:00:00Z"
}
```

## 13.2 ChangeRequestSigned / ChangeRequestRejected / ChangeRequestCancelled / ChangeRequestExpired / ChangeRequestStale
**Business Meaning:** A decision on a request. Only `ChangeRequestSigned` is followed by an identity change (the identity events below are emitted in the same transaction).
**Producer:** ChangeRequest
**Consumers:** Notification (notice to the maker), Audit

```json
{
  "request_id": "cr_01JF…",
  "request_type": "DEACTIVATE_IDENTITY",
  "corporate_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "target_identity_id": "identity_01H9…",
  "maker_identity_id": "identity_01H7…",
  "signer_identity_id": "identity_01H8…",
  "decision_reason": null,
  "bank_assisted": false,
  "request_letter_ref": null,
  "occurred_at": "2026-12-21T10:00:00Z"
}
```

## 13.3 IdentityCreated
**Business Meaning:** A new principal exists on the platform.
**Producer:** Identity
**Consumers:** Authentication (initial password or `client_secret` generation), Authority (role assignment), Audit

```json
{
  "identity_id": "identity_01H9…",
  "principal_type": "CORPORATE_USER",
  "realm": "CORPORATE",
  "corporate_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "username": "budi.santoso",
  "client_id": null,
  "request_id": "cr_01JF…",
  "maker_identity_id": "identity_01H7…",
  "signer_identity_id": "identity_01H8…",
  "occurred_at": "2026-12-21T10:00:00Z"
}
```

## 13.4 IdentityProfileUpdated
**Business Meaning:** Profile data changed.
**Producer:** Identity
**Consumers:** Audit
Payload: `identity_id`, `changed_fields`, `request_id`, maker, signer.

## 13.5 ContactChangeRequested / ContactVerified / ContactChangeExpired
**Business Meaning:** The contact change cycle. `ContactVerified` means the OTP channel changed.
**Producer:** Identity
**Consumers:** Notification (notice to the old contact), Authentication (`ContactVerified`: contact cache invalidation), Fraud/Risk (risk signal), Audit

```json
{
  "identity_id": "identity_01H9…",
  "contact_type": "PHONE",
  "masked_new_value": "+62812****7890",
  "masked_old_value": "+62813****1122",
  "request_id": "cr_01JF…",
  "occurred_at": "2026-12-21T10:05:00Z"
}
```

## 13.6 IdentitySuspended
**Business Meaning:** The identity temporarily may not be authenticated.
**Producer:** Identity
**Consumers:** Authentication (force logout, refresh token revocation, cache invalidation), Authority, Notification, Audit

```json
{
  "identity_id": "identity_01H9…",
  "principal_type": "CORPORATE_USER",
  "corporate_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "reason": "FRAUD",
  "source": "FRAUD",
  "source_ref": "case_7781",
  "occurred_at": "2026-12-21T11:00:00Z"
}
```

## 13.7 IdentityReactivated
**Business Meaning:** The identity may be authenticated again.
**Producer:** Identity
**Consumers:** Authentication (cache invalidation), Notification, Audit
Payload: `identity_id`, `previous_reason`, `request_id`, maker, signer, `bank_assisted`.

## 13.8 IdentityDeactivated
**Business Meaning:** The identity has permanently ended.
**Producer:** Identity
**Consumers:** Authentication (revocation of sessions, tokens, credentials, MFA factors), Authority (role cleanup), Audit
Payload: `identity_id`, `principal_type`, `corporate_id`, `source` (`CHANGE_REQUEST`/`CORPORATE_EVENT`), `source_ref`.

## 13.9 IdentityAnonymized
**Business Meaning:** The identity's personal data has been removed after the retention period.
**Producer:** Identity
**Consumers:** Authority, Audit, other contexts keeping a display copy of the name
Payload: `identity_id`, `occurred_at`.

## 13.10 CorporateIdentitiesSuspended / CorporateIdentitiesReactivated
**Business Meaning:** The effective status of all identities of one corporate changed because of the corporate's status.
**Producer:** CorporateAdministration
**Consumers:** Authentication (bulk force logout, per-corporate cache invalidation), Audit
Payload: `corporate_id`, `corporate_event_id`. Kafka key: `corporate_id`.

## 13.11 AdminDeficitDetected
**Business Meaning:** A realm has fewer than two active admins.
**Producer:** CorporateAdministration
**Consumers:** Notification (bank operations), Audit
Payload: `realm`, `corporate_id`, `active_admin_count`, `cause`.

## 13.12 DormancyWarning
**Business Meaning:** The identity will be suspended for dormancy in 14 days.
**Producer:** Identity
**Consumers:** Notification
Payload: `identity_id`, `dormant_at`.

## 13.13 ApiClientOwnerMissing
**Business Meaning:** An API client's technical owner is no longer active.
**Producer:** Identity
**Consumers:** Notification (corporate admins), Audit
Payload: `identity_id` (API client), `client_id`, `corporate_id`, `former_contact_identity_id`.

## 13.14 SensitiveDataViewed
**Business Meaning:** A full ID number was shown to an admin.
**Producer:** Identity
**Consumers:** Audit
Payload: `viewer_identity_id`, `subject_identity_id`, `field`, `channel`.

## 13.15 BreakGlassBootstrapExecuted
**Business Meaning:** Bank Administrators were created outside maker-signer through the emergency procedure.
**Producer:** Identity (administrative command)
**Consumers:** Audit, Notification (security team)
Payload: `created_identity_ids`, `approval_refs`, `operator`, `host`.

## 13.16 Events Consumed by Identity

| Event | Producer | Identity Action |
|---|---|---|
| `auth.LoginSucceeded` | Authentication | Update `last_login_at`; first login → email `VERIFIED` |
| `corporate.CorporateRegistered` / `CorporateUpdated` | Corporate | Upsert the corporate projection |
| `corporate.CorporateSuspended` / `CorporateReactivated` | Corporate | Update projection status; emit §13.10 |
| `corporate.CorporateClosed` | Corporate | Deactivate all the corporate's identities (FR-LIFE-004) |

---

# 14. State Machines

## 14.1 Identity Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active : CREATE_IDENTITY / CREATE_API_CLIENT signed, CreateInitialAdmins, or break-glass

    Active --> Suspended : SUSPEND_IDENTITY signed (ADMIN)
    Active --> Suspended : Fraud command (FRAUD)
    Active --> Suspended : Dormancy period exceeded (DORMANT)
    Suspended --> Suspended : Fraud command overrides other reason (FRAUD)

    Suspended --> Active : REACTIVATE_IDENTITY signed (FRAUD only by the bank)

    Active --> Deactivated : DEACTIVATE_IDENTITY signed / corporate closed
    Suspended --> Deactivated : DEACTIVATE_IDENTITY signed / corporate closed

    Deactivated --> Anonymized : Retention period ends
    Anonymized --> [*]
```

Effective status has no state of its own: it is computed from the status above and the corporate's status (FR-IDN-006).

## 14.2 Change Request Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Pending : Maker submits

    Pending --> Signed : Signer signs; invariants hold; target version unchanged
    Pending --> Pending : Signing fails on an invariant (e.g., Minimum Admin Rule)
    Pending --> Rejected : Signer rejects (reason required)
    Pending --> Cancelled : Maker cancels
    Pending --> Expired : 7 days pass
    Pending --> Stale : Target version changed (detected at signing) / target deactivated by system

    Signed --> [*] : Change applied
    Rejected --> [*]
    Cancelled --> [*]
    Expired --> [*]
    Stale --> [*] : Maker may resubmit
```

## 14.3 Contact Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Unverified : Identity created / CHANGE_CONTACT signed

    Unverified --> Verified : Correct code in the owner's session / first login (email)
    Unverified --> Expired : 7 days without verification

    Verified --> Superseded : New contact of the same type verified
    Verified --> Released : Identity deactivated
    Unverified --> Released : Identity deactivated

    Superseded --> [*]
    Expired --> [*]
    Released --> [*] : Value usable by other identities; removed at anonymization
```

## 14.4 Corporate Status Projection

```mermaid
stateDiagram-v2
    [*] --> Active : CorporateRegistered
    Active --> Suspended : CorporateSuspended (identity effective status = SUSPENDED)
    Suspended --> Active : CorporateReactivated
    Active --> Closed : CorporateClosed (all identities deactivated)
    Suspended --> Closed : CorporateClosed
    Closed --> [*]
```

---

# 15. Sequence Diagrams

## 15.1 Creating Initial Corporate Admins

```mermaid
sequenceDiagram
    participant CO as Corporate (onboarding worker)
    participant ID as Identity Service
    participant KB as Kafka
    participant AS as Auth Service
    participant NF as Notification

    Note over CO: Onboarding already signed in Corporate
    CO->>ID: CreateInitialAdmins(onboarding_id, corporate_id, admins[2+]) [gRPC]
    alt onboarding_id already succeeded
        ID-->>CO: Stored ref → identity_id
    else Corporate not projected yet
        ID-->>CO: CORPORATE_NOT_PROJECTED (retry)
    else Violations found
        ID-->>CO: violations[], no admin created
    else Valid
        ID->>ID: Lock corporate projection, create all CORPORATE_ADMINs (one transaction), set onboarded_at
        ID->>KB: IdentityCreated × N (outbox)
        ID-->>CO: ref → identity_id
        KB->>AS: IdentityCreated
        AS->>AS: Generate initial password
        AS->>NF: SendSecureMessage (gRPC, initial password to email)
        NF->>NF: Send email to each admin
    end
```

Corporate then assigns the initial roles through Authority (Corporate PRD §15.3).

## 15.2 Adding a Corporate User (Maker-Signer)

```mermaid
sequenceDiagram
    participant MK as Admin Maker
    participant SG as Admin Signer
    participant ID as Identity Service
    participant AZ as Authority
    participant KB as Kafka
    participant AS as Auth Service
    participant NF as Notification

    MK->>ID: POST /identity/change-requests (CREATE_IDENTITY)
    ID->>AZ: CheckPermission(maker, submit)
    AZ-->>ID: ALLOW
    ID->>ID: Validate, check pending request lock (realm+username)
    ID->>KB: ChangeRequestSubmitted
    ID-->>MK: 200 (PENDING)
    KB->>NF: Notify prospective signers

    SG->>ID: POST /identity/change-requests/{id}/sign [AAL2]
    ID->>AZ: CheckPermission(signer, sign) — uncached
    AZ-->>ID: ALLOW
    alt signer = maker / signer = subject / expired
        ID-->>SG: 200 (ERR-CR-002 / 003 / 006)
    else target version changed
        ID->>KB: ChangeRequestStale
        ID-->>SG: 200 (ERR-CR-005)
    else valid
        ID->>ID: Transaction: re-check uniqueness, create ACTIVE identity, UNVERIFIED contacts
        ID->>KB: ChangeRequestSigned + IdentityCreated
        ID-->>SG: 200 (SIGNED, identity_id)
        KB->>AS: IdentityCreated → initial password via Notification
    end
```

## 15.3 Identity Resolution at Login

```mermaid
sequenceDiagram
    participant AS as Auth Service
    participant RD as Redis (Auth cache)
    participant ID as Identity Service
    participant DB as Identity DB

    AS->>RD: Look up IdentityRef (company_code, username)
    alt cache hit (5-minute TTL)
        RD-->>AS: IdentityRef
    else cache miss
        AS->>ID: ResolveIdentity(CORPORATE, company_code, username) [gRPC]
        ID->>DB: Corporate projection by company_code + identity by username
        alt missing / corporate CLOSED / ANONYMIZED
            ID-->>AS: NOT_FOUND
        else found
            ID->>ID: effective_status = most restrictive(identity, corporate)
            ID-->>AS: identity_id, principal_type, corporate_id, effective_status
            AS->>RD: Store (5-minute TTL)
        end
    end
    Note over AS: Only effective_status = ACTIVE proceeds to password verification
```

## 15.4 Contact Change and Verification

```mermaid
sequenceDiagram
    participant MK as Admin Maker
    participant SG as Admin Signer
    participant U as User (Budi)
    participant ID as Identity Service
    participant NF as Notification
    participant AS as Auth Service
    participant KB as Kafka

    MK->>ID: CHANGE_CONTACT (new mobile)
    SG->>ID: sign [AAL2]
    ID->>ID: New contact UNVERIFIED, old contact stays VERIFIED
    ID->>NF: SendSecureMessage (6-digit code to new mobile)
    ID->>KB: ContactChangeRequested
    KB->>NF: Notice to old mobile

    U->>AS: Login (MFA OTP to old mobile)
    AS-->>U: AAL2 token
    U->>ID: POST /identity/me/contacts/verify (code)
    alt code correct & not expired
        ID->>ID: New VERIFIED, old SUPERSEDED
        ID->>KB: ContactVerified
        KB->>AS: Contact cache invalidation
        ID-->>U: 200 (VERIFIED)
    else wrong
        ID-->>U: 200 (ERR-CONTACT-001), attempts +1
    end
```

## 15.5 First Login of a New User

```mermaid
sequenceDiagram
    participant U as New User
    participant AS as Auth Service
    participant ID as Identity Service
    participant NF as Notification
    participant KB as Kafka

    U->>AS: Login with initial password
    AS->>ID: ResolveIdentity
    ID-->>AS: ACTIVE
    AS-->>U: SETUP_REQUIRED, setup_token
    U->>AS: Change password
    U->>AS: Request mobile verification code
    AS->>ID: SendPhoneVerification
    ID->>NF: SendSecureMessage (code to mobile)
    U->>AS: Mobile verification code
    AS->>ID: VerifyPhone
    ID->>KB: ContactVerified
    ID-->>AS: VERIFIED
    U->>AS: MFA enrollment (TOTP/SMS to the verified mobile)
    U->>AS: Complete setup
    AS->>KB: LoginSucceeded
    KB->>ID: First login → email VERIFIED, last_login_at set
```

## 15.6 Deactivation and Force Logout

```mermaid
sequenceDiagram
    participant SG as Admin Signer
    participant ID as Identity Service
    participant KB as Kafka
    participant AS as Auth Service
    participant AZ as Authority

    SG->>ID: sign DEACTIVATE_IDENTITY [AAL2]
    ID->>ID: Check Minimum Admin Rule (if target is an admin)
    ID->>AZ: CheckAdminRemoval(target) (if target is an admin)
    AZ-->>ID: Allowed, or LAST_MAKER / LAST_SIGNER
    ID->>ID: Status DEACTIVATED, contacts RELEASED, other PENDING requests → STALE
    ID->>KB: ChangeRequestSigned + IdentityDeactivated
    ID-->>SG: 200 (SIGNED)
    KB->>AS: IdentityDeactivated
    AS->>AS: Revoke sessions, refresh tokens, credentials, MFA factors, invalidate cache
    KB->>AZ: IdentityDeactivated → clean up roles
```

## 15.7 Suspension by Fraud

```mermaid
sequenceDiagram
    participant FR as Fraud/Risk
    participant ID as Identity Service
    participant KB as Kafka
    participant AS as Auth Service

    FR->>ID: SuspendIdentity(identity_id, case_ref) [gRPC]
    ID->>ID: Status SUSPENDED (FRAUD), version +1
    ID->>KB: IdentitySuspended
    ID-->>FR: SUSPENDED
    KB->>AS: Force logout + cache invalidation
    Note over ID: Reactivation only through REACTIVATE_IDENTITY by Bank Administrators
```

## 15.8 Dormancy Evaluation

```mermaid
sequenceDiagram
    participant SC as Scheduler (leader)
    participant ID as Identity Service
    participant KB as Kafka

    SC->>ID: Run daily evaluation
    ID->>ID: Find ACTIVE identities (not API clients) with last_login_at < now - (dormancy_days - 14)
    ID->>KB: DormancyWarning (for those exactly 14 days away)
    ID->>ID: Those past dormancy_days → SUSPENDED (DORMANT), in batches
    ID->>KB: IdentitySuspended (per identity)
    ID->>KB: AdminDeficitDetected (if corporate admins < 2)
```

## 15.9 Corporate Suspension and Closure

```mermaid
sequenceDiagram
    participant CO as Corporate Context
    participant KB as Kafka
    participant ID as Identity Service
    participant AS as Auth Service

    CO->>KB: CorporateSuspended
    KB->>ID: Consume (idempotent, check source_version)
    ID->>ID: Corporate projection → SUSPENDED
    ID->>KB: CorporateIdentitiesSuspended (key corporate_id)
    KB->>AS: Force logout all the corporate's identities, invalidate cache

    CO->>KB: CorporateClosed
    KB->>ID: Consume
    ID->>ID: Projection → CLOSED, deactivate all identities (in batches)
    ID->>KB: IdentityDeactivated × N
```

## 15.10 Break-Glass Bootstrap

```mermaid
sequenceDiagram
    participant OP as Operator (dual custody)
    participant ID as Identity Service (container)
    participant KB as Kafka
    participant AS as Auth Service
    participant SEC as Security Team

    OP->>ID: identity-service bootstrap-bank-admins --approval-ref … (2 admins)
    ID->>ID: Ensure ACTIVE BANK_ADMINISTRATOR < 2
    ID->>ID: Create 2 BANK_ADMINISTRATORs
    ID->>KB: IdentityCreated × 2 + BreakGlassBootstrapExecuted
    KB->>AS: Initial password via Notification
    KB->>SEC: Break-glass alert
```

---

# 16. Security Design

## 16.1 Threat Model

| Threat | Example | Primary Control |
|---|---|---|
| Abuse by a single admin | An admin creates a fictitious user to release transactions | Mandatory maker-signer (BR-IDN-001), signer ≠ maker (BR-IDN-002) |
| Maker and signer collusion | Two admins change a user's mobile to an attacker's number | New contact verification only in the owner's session (BR-IDN-010); notice to the old contact; signal to Fraud |
| Admin account takeover | An attacker holds an admin password and signs requests | Signing requires AAL2 (BR-IDN-004); a request still needs a second admin |
| Use of an already revoked signer right | An admin whose right was revoked signs with an old token | Direct, uncached `CheckPermission` (BR-IDN-004) |
| Signer signs something other than what they saw | Payload changes between display and signing | Immutable payload; `payload_digest` required at signing (§16.6) |
| Identity enumeration | Trying `company_code`/username to discover accounts | Uniform `NOT_FOUND` (FR-IDN-004); login response made uniform by Authentication |
| Cross-corporate contact enumeration | Corporate A's admin checks whether an email is registered at another corporate | Generic uniqueness error and rate limiting (§16.5) |
| Personal data leak | Database or log dump | Column encryption, HMAC blind index, no personal data in logs (§16.4) |
| Break-glass abuse | An operator creates Bank Administrators outside procedure | Only when bank admins < 2, two-officer approval, security alert (§16.8) |
| Spoofed internal caller | Another service calls `SuspendIdentity` or `ResolveIdentity` | Accepted risk: the internal Docker network is trusted and there is no real customer data (§5.1 of the Platform Conventions). `SuspendIdentity` is still audited with its `case_ref` |

## 16.2 Dual Control and Segregation of Duties

- Every human-initiated identity change requires two different people (BR-IDN-001, BR-IDN-002); there is no corporate "super admin" role that can bypass it.
- The signer must not be the subject of the request, so an admin cannot approve a change about themselves.
- A CORPORATE_ADMIN cannot transact (BR-IDN-006) and their contacts cannot be used for a CORPORATE_USER identity (BR-IDN-009), so user managers and transaction performers are always distinguishable.
- Only three paths in Identity have no maker-signer: Fraud suspension (which only narrows access), break-glass (only when the bank realm cannot function), and initial corporate admins (their maker-signer already happened in Corporate).

## 16.3 Caller Authentication and Authorization

- **REST:** only from the public/internal API Gateways (§5 of the Platform Conventions). The caller's identity comes from the `X-Authenticated-User` header (§6 of the Platform Conventions): `identity_id`, `corporate_id`, `aud`, `aal`. `/api/v1/identity/admin/*` endpoints only accept tokens with the Bank Administration Portal `aud` and `principal_type` BANK_ADMINISTRATOR (re-checked against the Identity database, not only from the token).
- **gRPC:** callers per RPC (§10.5), as a design rule without network enforcement. `SuspendIdentity` only from Fraud/Risk; `ResolveIdentity`/`ResolveClient` only from Authentication; `GetContactPoints` only from Notification and Authentication; `SendPhoneVerification`/`VerifyPhone` only from Authentication; `ValidateInitialAdmins`/`CreateInitialAdmins` only from Corporate; `ValidateIdentities` only from Workflow and Authentication.
- **Action authorization:** `CheckPermission` with Authority to submit, sign, reject, reveal ID numbers, and for every read under `/admin/*` (`identity.admin.read`). Fail secure when Authority is unavailable.
- **Caller status:** a caller whose identity is no longer ACTIVE is rejected even if their token is still valid, because Identity checks the caller's status in its own database on every write action.

## 16.4 Personal Data Protection

| Data | Classification | Storage | Display |
|---|---|---|---|
| ID number (NIK/passport) | Specific/sensitive personal data | Encrypted (Vault Transit) | Masked; full value only through an audited `reveal` action |
| Email, mobile number | Personal data | Encrypted + HMAC blind index | Partially masked in lists; full in detail for admins of the same corporate. For Bank Administrators: masked in the identity detail, full only in the detail of a request that is still `PENDING` |
| Full name, position | Personal data | Encrypted | Shown to admins of the same corporate and Bank Administrators |
| Username, `identity_id`, status | Operational data | Plain | Shown |

- Encryption keys and the HMAC key are separate, both managed by Vault. Encryption keys rotate yearly with re-wrap; rotating the HMAC key requires rebuilding the blind index and is planned as a controlled operation.
- Identity resolution needs no decryption (username and status are stored in plain form), so a Vault outage does not block login.
- Application logs, traces, and events must not carry full personal data values; the logging middleware masks known fields (email, phone, national_id).
- Change request payloads are encrypted; `payload_summary` only contains the names of changed fields.
- Bank Administrator access to corporate data is recorded as an audit event.

## 16.5 Enumeration Prevention

- Login resolution: uniform `NOT_FOUND` for an unknown corporate, a CLOSED corporate, a nonexistent username, and an ANONYMIZED identity (FR-IDN-004).
- Username uniqueness: `ERR-IDN-002` only reveals usernames in the caller's own corporate, which that admin can already see.
- Cross-corporate email/mobile uniqueness: `ERR-IDN-003`/`ERR-IDN-004` do not name the holding corporate and do not distinguish whether the holder is in the same or another corporate. Uniqueness failures are limited to 10 per maker per hour; exceeding the limit triggers an alert to Fraud/Risk.

## 16.6 Change Request Integrity

- The request payload is immutable after submission.
- Request detail (`GET /change-requests/{id}`) returns a `payload_digest` (SHA-256 over the canonical payload). At signing, the signer must send the `payload_digest` they saw; a mismatch → `ERR-CR-005`. This binds the signature to the content actually displayed.
- Applying the change, changing the request status, and writing events happen in one database transaction.

## 16.7 Verification Codes and Secure Channel

- Verification codes are generated with a CSPRNG, stored as a hash, and sent directly to Notification through gRPC `SendSecureMessage`, not through Kafka (BR-IDN-011).
- Codes can only be used by the identity's owner in an authenticated session; attempts and resends are limited (FR-CONTACT-003).
- Notification does not keep secure message contents in logs or message archives.

## 16.8 Break-Glass Controls

- The command exists only in the Identity image and is run through `docker compose exec` by the machine owner.
- The precondition is checked inside the command (ACTIVE bank admins < 2) and cannot be bypassed with a flag.
- Every execution produces `BreakGlassBootstrapExecuted`, a critical alert to the security team, and must be reviewed within 1 business day.

## 16.9 Rate Limiting

| Operation | Limit | Key |
|---|---|---|
| Request submission | 60 per hour | maker |
| Email/mobile uniqueness failures | 10 per hour | maker |
| Contact code verification | 5 attempts per code | contact |
| Code resend | 5 per change, 60-second gap | contact |
| ID number `reveal` | 20 per day | admin |
| `ResolveIdentity` | No per-caller limit; protected by capacity and Authentication's login rate limits | – |

Counters are kept in Redis; if Redis is unavailable, contact verification and `reveal` are rejected (fail secure), while request submission keeps working.

## 16.10 Security Decision Summary

| Decision | Choice | Rationale | Trade-off |
|---|---|---|---|
| Dual control | Maker-signer in Identity for all changes | No identity change by one person | Changes need two admins; small corporates depend on bank assistance |
| Signer authorization | Synchronous, uncached `CheckPermission` | Revocation of rights takes effect immediately | Dependency on Authority for maker-signer actions |
| Signing assurance level | AAL2 required | A leaked admin password is not enough to sign | MFA step-up adds a step |
| Contact change | Verification by the owner in an authenticated session | Closes the maker-signer collusion scenario | A user who lost the old mobile needs bank assistance |
| Personal data | Column encryption + HMAC blind index | A database dump does not expose personal data | HMAC key rotation complexity |
| Codes and initial passwords | Direct gRPC channel, not Kafka | Kafka topics are read by many consumers and retained long | Synchronous delivery needs retries at the caller |

---

# 17. Non-Functional Requirements

## 17.1 Performance

| Metric | Target |
|---|---|
| `ResolveIdentity` / `ResolveClient` P99 latency | < 20 ms |
| `GetContactPoints` P95 latency | < 30 ms |
| REST query (list/detail) P95 latency | < 300 ms |
| Request submission and signing P95 latency | < 500 ms (including `CheckPermission`) |
| Resolution throughput | 2,000 resolutions/second sustained per instance |
| Deactivation → force logout | < 1 minute from signing to session revocation (p99) |

## 17.2 Scalability

- Stateless containers, so more than one instance can run without code changes.
- Kafka is partitioned by `identity_id` (or `corporate_id` for corporate-level events).
- Bulk operations (dormancy, corporate closure, anonymization) run in batches of 500 identities so they do not lock tables or flood Authentication.

## 17.3 Availability

| Component | SLA | Strategy |
|---|---|---|
| Identity Service (resolution path) | 99.99% | One container, `restart: unless-stopped`, and a healthcheck |
| Identity Service (admin REST) | 99.9% | Same; may degrade when dependencies are unavailable |
| PostgreSQL | 99.99% | One container with a persistent volume |

**Degraded modes:**

| Unavailable dependency | Impact |
|---|---|
| Authority | Submit/sign/reject rejected with `ERR-CR-008`; resolution and queries keep working |
| Corporate | Daily reconciliation is delayed; the local projection remains in use |
| Vault | Resolution keeps working; profile display and changes touching encrypted data fail |
| Notification | Changes are still applied; verification codes can be resent after recovery |
| Kafka | Events held in the outbox; force logout delayed, bounded by Authentication's cache TTL (5 minutes) |
| Redis | Contact verification and `reveal` rejected; other actions unaffected |

## 17.4 Security NFRs

Follows §17.4 of the Authentication PRD (TLS 1.3, cert-manager, weekly vulnerability scanning, yearly penetration testing, tamper-evident audit log), plus:

| Requirement | Detail |
|---|---|
| Personal data encryption key rotation | Yearly, with re-wrap |
| Break-glass review | Every execution reviewed within 1 business day |
| Maker-signer control testing | In scope of the yearly penetration test (maker-signer bypass, cross-corporate IDOR) |

## 17.5 Compliance

| Standard/Regulation | Requirement | Implementation |
|---|---|---|
| Law No. 27/2022 (PDP) | Data minimization, security, data subject rights, retention | FR-PROFILE-001, §16.4, FR-RET-001/002 |
| POJK No. 11/POJK.03/2022 (IT for Commercial Banks) | User access management, audit trail | Maker-signer, audit events, status history |
| Law No. 8/1997 (Company Documents) | 10-year document retention | Default retention period in FR-RET-001 (to be confirmed by Compliance) |
| PCI-DSS v4.0 Req 8.2.1 | Unique ID per user | `identity_id`, usernames never reused |
| PCI-DSS v4.0 Req 8.2.4 | Additions/changes/deletions of IDs are authorized | Maker-signer with a complete trail |
| PCI-DSS v4.0 Req 8.2.6 | Inactive accounts disabled within 90 days | Dormancy default 90 days (FR-DORM-001) |
| ISO/IEC 27001:2022 A.5.16, A.5.18 | Identity management and access rights | Identity lifecycle, separate Authority |

## 17.6 Observability

**Metrics:**
- Number of requests by type and status; age of `PENDING` requests
- Rejection and stale request ratios
- `ResolveIdentity` latency and outcome (found / NOT_FOUND / inactive)
- `CheckPermission` latency and availability
- Failed and expired contact verifications
- Suspensions by reason; corporates with fewer than 2 admins
- `outbox.oldest_unsent_age`, consumer lag for `LoginSucceeded` and Corporate events

**Alert Thresholds:**

| Alert | Threshold | Severity |
|---|---|---|
| `ResolveIdentity` P99 | > 50 ms for 5 minutes | Critical |
| `ResolveIdentity` error rate | > 0.5% within 1 minute | Critical |
| `CheckPermission` failures | > 5% within 5 minutes | Warning |
| Oldest outbox age | > 60 seconds | Critical |
| `LoginSucceeded` consumer lag | > 1 hour | Warning (and holds dormancy evaluation, R-009) |
| Break-glass executed | Every occurrence | Critical |
| Dormancy suspensions in one run | > 2% of active identities | Critical (run stopped, R-009) |
| `AdminDeficitDetected` | Every occurrence | Warning |

## 17.7 Disaster Recovery and Backup

Follows §17.7 and §17.8 of the Authentication PRD. Identity PostgreSQL backups are encrypted with keys in Vault; restoring a backup does not expose personal data without access to the Vault Transit keys. Anonymization already performed still holds after a restore: the anonymization job is re-run immediately after restore for identities past their retention period.

---

# 18. Risks

## R-001: Maker and Signer Collusion

**Risk:** Two corporate admins conspire to create fictitious users or change user data.
**Likelihood:** Low | **Impact:** High
**Mitigation:** Contact changes still need their owner (BR-IDN-010); notice to the old contact; events to Fraud/Risk; new users still need roles from Authority, which has its own controls; periodic access review (F-004).

## R-002: Corporate Admin Account Takeover

**Risk:** An attacker takes over an admin account and submits or signs requests.
**Likelihood:** Medium | **Impact:** High
**Mitigation:** AAL2 for signing; requests still need a second admin; all corporate admins are notified of requests; Fraud can suspend immediately.

## R-003: Cross-Corporate Contact Enumeration

**Risk:** A corporate admin uses uniqueness errors to learn whether an email/mobile is registered on the platform.
**Likelihood:** Medium | **Impact:** Medium
**Mitigation:** Generic error without naming the corporate; limit of 10 failures per maker per hour; alert to Fraud/Risk (§16.5).

## R-004: Identity Unavailability Blocks Login

**Risk:** An Identity outage prevents Authentication from resolving identities.
**Likelihood:** Low | **Impact:** High
**Mitigation:** 5-minute cache in Authentication (R-003 of the Authentication PRD); a resolution path with no dependency on Vault, Authority, or other contexts; 99.99% SLA.

## R-005: Authority Unavailability Halts Maker-Signer

**Risk:** Admins cannot submit or sign while Authority is down, including deactivating users who have left.
**Likelihood:** Low | **Impact:** Medium
**Mitigation:** Retryable error; alerting; for urgent cases, Fraud/Risk can suspend an identity without going through Authority.

## R-006: Database Leak

**Risk:** An Identity database dump leaks.
**Likelihood:** Low | **Impact:** High
**Mitigation:** Personal data encrypted with keys in Vault; the blind index uses a keyed HMAC, so it cannot be reversed with an email/mobile dictionary without the key.

## R-007: A Corporate Loses All Its Admins

**Risk:** Corporate admins leave or are suspended so maker-signer cannot run.
**Likelihood:** Medium | **Impact:** Medium
**Mitigation:** Minimum Admin Rule; `AdminDeficitDetected` to bank operations; bank-assisted actions with an official letter.

## R-008: Late Events Delay Force Logout

**Risk:** A Kafka or outbox disruption leaves a deactivated user with a session.
**Likelihood:** Low | **Impact:** High
**Mitigation:** At-least-once outbox with an alert on outbox age > 60 seconds; the upper bound of the delay is Authentication's cache TTL (5 minutes) for new logins and the access token lifetime (15 minutes) for running sessions.

## R-009: Mistaken Mass Dormancy Suspension

**Risk:** The `LoginSucceeded` consumer lags or stops, so `last_login_at` goes stale and dormancy evaluation suspends many active users.
**Likelihood:** Medium | **Impact:** High
**Mitigation:** Evaluation does not run when consumer lag > 1 hour; a run stops if suspensions exceed 2% of active identities; dormancy suspensions can be reverted in bulk by Bank Administrators through a runbook.

## R-010: Corporate Projection Out of Sync

**Risk:** Corporate events are lost or out of order, so status or `company_code` in Identity is wrong.
**Likelihood:** Low | **Impact:** High
**Mitigation:** Versioned events (`source_version`), idempotent consumers, daily reconciliation against the Corporate Context with an alert on any difference.

---

# 19. Future Enhancements

## Phase 2

**F-001: Bulk User Upload**
Corporate admins upload a list of users (CSV) as one request containing many identities, signed once by a signer.

**F-002: Multi-Signer**
The number of signers per request type can be configured per corporate (`required_signers` > 1), for example two signers for creating a new admin.

**F-003: API Client Dormancy**
API client dormancy based on the last Client Credentials token issuance time from Authentication.

**F-004: Periodic Access Review (Recertification)**
Corporate admins periodically confirm the list of active users (e.g., quarterly); unconfirmed users are submitted for suspension.

**F-005: ID Number Verification with Dukcapil**
Validate the NIK against population records at identity creation, when required by the corporate or by regulation.

**F-006: Bank Directory Synchronization**
BANK_ADMINISTRATORs are provisioned from the bank's internal directory (e.g., Active Directory/SCIM); deactivating a bank employee automatically deactivates their identity.

**F-007: SCIM Provisioning for Corporates**
Large corporates synchronize users from their own IdP through SCIM 2.0, while keeping maker-signer on the corporate side.

**F-008: Email as Login Identifier**
Support email-based resolution for F-006 of the Authentication PRD; global email uniqueness (BR-IDN-009) is already its prerequisite.

---

**Document Control**

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1.0 | 2026-12-21 | Platform Architecture Team | Initial draft |
| 0.2.0 | 2026-12-26 | Platform Architecture Team | Initial admins are created through `CreateInitialAdmins` from Corporate, replacing `ONBOARD_CORPORATE`; API client license removed; last maker/signer protected through `CheckAdminRemoval`; added `ValidateIdentities`; Authorization renamed to Authority |
| 0.3.0 | 2027-01-02 | Platform Architecture Team | Bank admin endpoints for identity detail, API clients, and cross-corporate request list and detail; the `identity.admin.read` permission; `SendPhoneVerification` and `VerifyPhone` RPCs for account setup; `LoginSucceeded` is emitted at the end of the first login; reset links may be sent to the email of a user who has never logged in |
| 0.4.0 | 2027-01-02 | Platform Architecture Team | Authentication becomes a caller of `ValidateIdentities` for account security actions; clarified that break-glass does not apply to locked admins |

**Review Required From:** Security Architecture, Platform Engineering, Compliance (Personal Data Protection), Corporate Banking Operations, QA Lead

**Approval Required From:** Chief Architect, CISO, Data Protection Officer, Head of Product — Banking Platform
