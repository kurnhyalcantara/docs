# Product Requirements Document
## Authentication Module — Corporate Banking Platform

**Document Version:** 1.4.0
**Classification:** Internal — Confidential
**Status:** Draft for Review
**Date:** 2027-01-02
**Related Documents:** `platform-conventions_en.md` (Backend Platform Conventions), `identity-module-prd_en.md` (Identity Module PRD), `bank-administration-portal-prd_en.md` (Bank Administration Portal PRD)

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

The Authentication Module is a foundational platform capability for the Corporate Banking Ecosystem. It exists as a standalone, independently deployable service responsible for one narrowly defined concern: **proving that a principal is who they claim to be, and issuing verifiable proof of that fact to downstream systems**.

Every application in the Corporate Banking Ecosystem — the Bank Administration Portal, the Corporate Portal, the Mobile Approval application, and the Public API gateway — depends on this module to establish the identity of users and client systems before any business operation is permitted.

## Strategic Intent

Authentication is not a feature. It is an infrastructure capability on the critical path of every interaction in the platform. A failure in authentication is a failure of the entire platform. A security breach in authentication is a breach of the entire banking ecosystem. This demands that the module be designed with:

- **Zero tolerance for security compromise** — every design decision must favor security over convenience
- **Maximum operational availability** — authentication must be more resilient than any downstream service it protects
- **Complete auditability** — every authentication event must be recorded with immutable, tamper-evident logs
- **Protocol standards compliance** — the implementation must conform to OAuth 2.0 (RFC 6749), OpenID Connect 1.0, and FIDO2 to ensure interoperability and avoid proprietary lock-in

## Scope Boundary

This module is **not** responsible for what an authenticated user is allowed to do. Authorization, roles, permissions, product licensing, and corporate structures belong to separate bounded contexts. The Authentication Module issues a cryptographically signed token that downstream systems use to make authorization decisions. The authentication module's job ends the moment a verified token is issued.

## Key Outcomes

| Outcome | Measure |
|---|---|
| Prevent unauthorized access | Zero successful credential-based breaches |
| Support regulatory compliance | Full compliance with PCI-DSS, ISO 27001, local banking regulations |
| Enable frictionless legitimate access | >99.5% of valid login flows complete within 3 seconds |
| Provide auditability | 100% of authentication events captured with sub-second latency |
| Support operational resilience | 99.99% availability SLA |

---

# 2. Business Capability Analysis

## 2.1 Why Authentication Exists

In a corporate banking context, digital interactions carry significant financial and legal consequences. A payment instruction executed by an unauthenticated or impersonated party can result in irreversible financial loss, regulatory sanction, reputational damage, and legal liability.

Authentication exists to solve one fundamental business problem: **establish a trustworthy binding between a digital claim of identity and a verified real-world identity before consequential business operations are permitted**.

Without authentication:
- Any caller could impersonate any user or system
- Downstream services have no reliable identity to make authorization decisions against
- Audit trails cannot be attributed to verified parties
- Regulatory requirements for "know your user" cannot be met

## 2.2 Business Capability Provided

Authentication provides the platform capability of **Identity Verification and Proof Issuance**:

| Capability | Description |
|---|---|
| Credential Verification | Validate that a principal possesses the secret(s) associated with a claimed identity |
| Multi-Factor Challenge | Apply layered verification challenges that increase assurance level |
| Proof of Authentication Issuance | Produce a cryptographically verifiable artifact (token) attesting to successful verification |
| Session Lifecycle Management | Track and govern the duration and validity of verified authentication states |
| Device Trust Establishment | Bind authenticated sessions to verified devices to reduce attack surface |
| Token Lifecycle Management | Issue, rotate, validate, and revoke proof-of-authentication artifacts |
| Audit Trail Generation | Emit immutable event records for every authentication event |
| Account Protection | Detect and respond to credential-based attacks (brute force, credential stuffing) |

## 2.3 Problems Solved

| Problem | Authentication Solution |
|---|---|
| Impersonation risk | Multi-factor credential verification |
| Credential theft exploitation | Short-lived tokens + refresh rotation |
| Brute force attacks | Progressive lockout + rate limiting |
| Session hijacking | Device binding + secure session lifecycle |
| Regulatory non-compliance | Complete audit trails + MFA enforcement |
| Insider threats | Force logout + session revocation |
| Shared credential abuse | Per-device registration + anomaly detection |

## 2.4 Capabilities That Belong Outside Authentication

| Capability | Correct Bounded Context | Reason |
|---|---|---|
| What a user can access | Authority Context | Deciding allowed actions is separate from verifying identity |
| Which roles a user has | Authority Context | Role assignment is a business management concern |
| Which products a corporate can use | Product License Context | Licensing is a commercial, not identity, concern |
| User profile management | Identity Context | User data is owned by Identity, not Authentication |
| Corporate structure | Corporate Management Context | Organizational hierarchy is a business domain |
| Approval workflows | Workflow Context | Multi-party approval is a transaction concern |
| Payment processing | Payment Context | Business transactions follow from identity; they do not constitute it |

---

# 3. Domain Discovery

Domain Discovery was performed using Event Storming methodology, examining the authentication journey from the perspective of every actor in the Corporate Banking Ecosystem.

## 3.1 Actors Identified

| Actor | Type | Interaction Pattern |
|---|---|---|
| Bank Administrator | Human | Web browser via Bank Administration Portal (internal network/VPN only; Laravel as the BFF); logs in without a company code (internal bank realm) |
| Corporate User | Human | Web browser via Corporate Portal; logs in with company code + username |
| Mobile Approver | Human | Native mobile application; logs in with company code + username |
| API Client (Machine) | System | OAuth2 Client Credentials flow |
| Downstream Service | System | Token introspection |
| Fraud/Risk System | System | Event subscriber |
| Audit System | System | Event subscriber |
| Notification Service | System | Event subscriber |

## 3.2 Key Domain Events Discovered (Raw)

1. Login attempt initiated
2. Credential submitted
3. Credential verified / rejected
4. MFA challenge triggered
5. MFA code submitted
6. MFA verified / rejected
7. Authentication succeeded
8. Authentication failed
9. Account locked
10. Session created
11. Token issued
12. Device registered
13. Device trusted
14. Session expired (idle)
15. Session expired (absolute)
16. Session revoked (user-initiated)
17. Session revoked (force logout)
18. Refresh token rotated
19. Refresh token revoked
20. Password change requested
21. Password changed
22. Password reset requested
23. Password reset completed
24. Password expired
25. Account unlocked (automatically or by admin)
26. Password change forced by admin

## 3.3 Commands Identified

| Command | Triggered By |
|---|---|
| SubmitCredentials | User |
| SubmitMFACode | User |
| RegisterDevice | User |
| RevokeDevice | User / Admin |
| LogOut | User |
| ForceLogOut | Admin |
| RefreshAccessToken | Client System |
| RequestPasswordReset | User |
| ChangePassword | User |
| ResetPassword | User (with token) |
| RevokeRefreshToken | System / Admin |
| IntrospectToken | Downstream Service |
| LockAccount | System (policy) |
| UnlockAccount | Admin |

---

# 4. Ubiquitous Language

**Authentication**
The process by which the system verifies that a principal (user or client system) possesses the credentials associated with a claimed identity. Authentication answers the question: *"Are you who you say you are?"* It does not answer *"What are you allowed to do?"*

**Identity**
A stable, unique representation of a real-world entity (person or system) within the platform. Identity is owned by the Identity bounded context. The Authentication Module receives identity references but does not manage identity lifecycle.

**Credential**
A secret or possession held by a principal that can be used to prove control of an Identity. Examples: a password (knowledge factor), an OTP code (possession factor), a biometric (inherence factor), a FIDO2 authenticator (possession factor).

**Authentication Factor**
A category of evidence used to verify identity:
- **Knowledge** — something only the user knows (password, PIN)
- **Possession** — something only the user has (phone, hardware token, authenticator app)
- **Inherence** — something the user is (biometric: fingerprint, face)

**Multi-Factor Authentication (MFA)**
An authentication flow that requires successful verification of credentials from two or more distinct authentication factors.

**OTP (One-Time Password)**
A time-limited, single-use numeric code sent to a registered out-of-band channel (e.g., SMS or email) or generated by a TOTP application.

**TOTP (Time-based One-Time Password)**
An OTP algorithm (RFC 6238) that generates a 6–8 digit code using a shared secret and the current time window.

**FIDO2 / WebAuthn**
A modern, phishing-resistant authentication standard that uses public-key cryptography. The authenticator holds a private key; the server stores only the public key.

**Passkey**
A FIDO2 credential synchronized across a user's devices via a cloud keychain. Enables passwordless authentication without requiring a dedicated hardware token.

**Session**
A server-side record representing a verified, active authentication state for a principal. Created upon successful authentication and terminated upon logout, expiry, or revocation.

**Idle Timeout**
A session expiration policy that terminates a session if no activity is detected within a configured duration (default: 15 minutes).

**Absolute Timeout**
A session expiration policy that terminates a session after a fixed maximum duration regardless of activity (default: 8 hours from creation).

**Access Token**
A short-lived, cryptographically signed credential (JWT) issued upon successful authentication. Carries claims about the authenticated principal. Typical lifetime: 5–15 minutes.

**Refresh Token**
A long-lived, opaque credential that allows a client to obtain a new Access Token without re-authenticating. Subject to rotation and revocation. Typical lifetime: hours to days.

**Refresh Token Rotation**
A security technique where every use of a Refresh Token issues a new Refresh Token and invalidates the previous one.

**Token Introspection**
A server-side capability (RFC 7662) that allows a Resource Server to validate an Access Token and retrieve its claims in real-time.

**Authentication Attempt**
A single, time-stamped record of a credential submission event, recording the outcome, principal identity, source IP, device fingerprint, user agent, and timestamp.

**Account Lockout**
A security policy that temporarily or permanently disables credential verification for an identity after a configured number of failed Authentication Attempts within a time window.

**Device**
A computing endpoint that has been registered and optionally trusted within the Authentication Module.

**Trusted Device**
A Device that has successfully completed device verification and has been granted elevated trust by the user or administrator.

**Device Fingerprint**
A collection of stable, device-specific attributes combined into a hash used to recognize returning devices.

**Password Policy**
A set of configurable rules governing acceptable password characteristics and their lifecycle.

**Password History**
A record of previously used password hashes, used to prevent credential reuse.

**Authentication Assurance Level (AAL)**
A standardized measure (NIST SP 800-63B) of confidence that an authentication event is genuine:
- **AAL1** — Single factor (password only)
- **AAL2** — Multi-factor (password + OTP/TOTP)
- **AAL3** — Hardware-backed multi-factor (FIDO2 with hardware authenticator)

**Force Logout**
An administrative action that immediately invalidates all active Sessions and Refresh Tokens for an identity.

---

# 5. Bounded Context

## 5.1 Authentication Bounded Context: Definition

The **Authentication Bounded Context** is a self-contained domain responsible for:

1. Verifying that a principal possesses valid credentials for a claimed identity
2. Managing the lifecycle of those credentials (passwords, MFA factors)
3. Issuing cryptographically verifiable proof of authentication (Access Tokens, Refresh Tokens)
4. Managing the lifecycle of authentication sessions and tokens
5. Recording all authentication events for audit and security purposes
6. Enforcing authentication security policies (lockout, rate limiting, MFA enforcement)
7. Managing device registration and trust lifecycle

## 5.2 Inside the Authentication Bounded Context

| Concern | Rationale |
|---|---|
| Credential storage and verification | Authentication's primary responsibility |
| Password hashing, history, and policy | Credential lifecycle belongs here |
| MFA factor enrollment and verification | Second-factor verification is an authentication concern |
| Session creation, expiry, revocation | Session is a representation of authenticated state |
| Access Token issuance and signing | Token is the proof of authentication outcome |
| Refresh Token lifecycle | Refresh Token extends the authentication proof |
| Device registration and trust | Device trust affects authentication risk posture |
| Login attempt recording | Attempt records drive lockout and fraud detection |
| Account lockout policy enforcement | Direct response to failed authentication |
| Authentication event emission | Authentication produces domain events for downstream consumption |

## 5.3 Outside the Authentication Bounded Context

| Concern | Why It Belongs Elsewhere |
|---|---|
| User profile (name, email, phone) | Owned by the Identity Context |
| Role assignment | Roles are a business authorization concern |
| Permission evaluation | Evaluated by downstream services using claims in the token |
| Corporate structure | Organizational hierarchy is a business domain |
| Product licensing checks | Commercial entitlements do not belong in identity verification |
| Approval routing | Workflow is a business process |
| OTP/Email notification delivery | Delivered by the Notification Context |
| Fraud scoring | Fraud is a risk domain; Authentication emits events that Fraud subscribes to |

## 5.4 Boundary Justification

The single most important architectural decision is the separation between **Authentication** and **Identity**. Merging them creates coupling that prevents independent scaling, conflates two distinct concerns with different change rates, and makes it impossible to replace the authentication mechanism without affecting user data.

---

# 6. Context Map

## 6.1 Relationship Overview

```
                           ┌──────────────────────────┐
                           │   Authentication Module   │
                           │    (Core Domain)          │
                           └──────────┬───────────────┘
                                      │
          ┌───────────────────────────┼───────────────────────────────┐
          │                           │                               │
          ▼                           ▼                               ▼
  ┌───────────────┐         ┌─────────────────┐            ┌────────────────┐
  │   Identity    │         │   Notification  │            │     Audit      │
  │   Context     │         │   Context       │            │   Context      │
  │ (Upstream)    │         │ (Downstream)    │            │ (Downstream)   │
  └───────────────┘         └─────────────────┘            └────────────────┘
```

## 6.2 Detailed Context Relationships

### Authentication ↔ Identity Context
**Relationship:** Customer/Supplier (Identity is Upstream). Authentication queries Identity to resolve the login identifier into an identity with its status, via an Anti-Corruption Layer. Authentication defines its own `IdentityRef` and `LoginIdentifier` value objects; Identity schema changes only affect the ACL adapter. The full contract is in the Identity PRD (§6.2 and §11.5).

**Resolution port contract (gRPC `probopass.identity.v1.InternalIdentityService`):**
- `resolveIdentity(LoginIdentifier) -> IdentityRef | NOT_FOUND`, where `LoginIdentifier` = (`realm`, `company_code`, `username`). Realm `CORPORATE` for `/auth/login` and `/auth/mobile/login`; realm `BANK` (no `company_code`) for `/auth/admin/login`.
- `resolveClient(client_id) -> IdentityRef | NOT_FOUND` for Client Credentials (FR-TOKEN-008); for API clients, `IdentityRef` also carries `ip_allowlist`.
- `IdentityRef` contains `identity_id`, `principal_type` (`BANK_ADMINISTRATOR`/`CORPORATE_ADMIN`/`CORPORATE_USER`/`API_CLIENT`), `corporate_id` (empty for the bank realm; the source of the `corporate_id` claim), and `effective_status` (`ACTIVE`/`SUSPENDED`/`DEACTIVATED`, combining the identity's status and its corporate's status).
- The Identity Context owns the corporate→user mapping and enforces `username` uniqueness within a single `company_code`; Authentication never stores or validates that mapping itself.
- The port returns the same `NOT_FOUND` whether the corporate does not exist, the corporate is closed, the user does not exist, or the identity has been anonymized — the caller must not be able to tell them apart.

**Account setup:** during FR-LOGIN-007, Authentication calls the Identity RPCs `SendPhoneVerification` and `VerifyPhone` to prove possession of the mobile. Identity still owns the number, the code, and its verification status.

**Account security actions:** before running FR-LOGIN-008, Authentication calls `ValidateIdentities` to get the target user's `principal_type` and `corporate_id`.

**Events:** Authentication subscribes to identity lifecycle events and acts on them (FR-SESSION-007, FR-PWD-008, FR-TOKEN-008). In the other direction, Identity consumes `LoginSucceeded` for dormancy and to mark a new user's email as verified.

### Authentication → Notification Context
**Relationship:** Authentication is Upstream. There are two delivery paths:
- **Secret messages** — SMS/WhatsApp OTP (FR-MFA-004), password reset links (FR-PWD-004), and initial passwords (FR-PWD-008) — are sent through a direct gRPC `SendSecureMessage` call to Notification (internal gRPC; callers restricted per §5 of the Platform Conventions). Their content is never placed in Kafka events, logs, or Notification's message archive. Identity uses the same pattern for contact verification codes (Identity PRD §16.7).
- **Ordinary notices** — security alerts, new device, lockout, force logout — are triggered by asynchronous Kafka events.

A Notification failure does not cause authentication to fail. `SendSecureMessage` is called with a short timeout and bounded retries; if it still fails, the occurrence is logged and alerted, and the user can request a resend (OTP, forgot password). API client `client_secret`s are never sent through Notification (FR-TOKEN-008).

### Authentication → Audit Context
**Relationship:** Authentication is Upstream. All authentication events are emitted asynchronously via Kafka (guaranteed delivery via outbox pattern). Audit Context handles long-term immutable storage and compliance reporting.

### Authentication ↔ Corporate Context
**Relationship:** Corporate is Upstream. Authentication queries Corporate for corporate-level MFA policy at login time through `GetMfaPolicy(corporate_id)` (gRPC). Policies are cached (short TTL). If Corporate is unavailable, the most restrictive policy is applied (fail secure).

### Authentication ↔ Authority Context
**Relationship:** Authority is Upstream. Authentication calls `GetRoles` every time an Access Token is issued or refreshed, and `CheckPermission` before issuing a `client_secret` and before account security actions (FR-LOGIN-008). If `GetRoles` fails, the token is issued with empty `roles`, so login keeps working. If `CheckPermission` fails, secret issuance and account security actions are refused.

### Authentication ↔ Product License Context
**Relationship:** Product License is Upstream. The premium factor is a security key (FIDO2). Its license is checked through `CheckEntitlement(corporate_id, "authentication.premium_factor")` only when the factor is enrolled, not at login or MFA verification, so login does not depend on Product License. Other factors need no license. Bank Administrators are not checked because they do not belong to a corporate.

### Authentication → Fraud/Risk Context
**Relationship:** Authentication is Upstream. Authentication emits `LoginSucceeded`, `LoginFailed`, `AccountLocked`, `NewDeviceRegistered` events. Fraud Context may respond with Force Logout or account lock commands (inbound command from Fraud).

---

# 7. Domain Model

## 7.1 Aggregates

### Aggregate 1: `AuthenticationSession`
Protects invariants: a session cannot be both active and expired; a revoked session cannot be reactivated; expiry times are immutable after creation.

**Contains:** Session ID, Identity Reference, Device Reference, AAL, Session Status (`ACTIVE`/`EXPIRED`/`REVOKED`), Creation Timestamp, Last Activity Timestamp, Idle Timeout, Absolute Expiry, MFA Factors Used.

### Aggregate 2: `CredentialAggregate`
Protects invariants: failed attempt count is always consistent with lockout status; password history depth never exceeds policy maximum; a locked credential cannot be verified.

**Contains:** Credential ID, Identity Reference, Password Hash, Password Salt, Password Algorithm/Version, Password Created/Expires At, Force Password Change flag, Failed Attempt Count, Lockout Status (`UNLOCKED`/`LOCKED_TEMPORARY`/`LOCKED_PERMANENT`), Locked At, Locked Until, Lockout History Count (cumulative lifetime counter for lockout escalation; never reset), Password History (entity collection).

### Aggregate 3: `MFAFactor`
Protects invariants: a factor in `PENDING` state cannot be used for verification; recovery codes are single-use and must be marked consumed atomically.

**Contains:** Factor ID, Identity Reference, Factor Type (`TOTP`/`SMS_OTP`/`FIDO2`/`PASSKEY`), Enrollment Status (`PENDING`/`ACTIVE`/`DISABLED`/`REVOKED`), Factor Secret or Public Key, FIDO2 Counter, Recovery Codes (entity collection).

### Aggregate 4: `RegisteredDevice`
Protects invariants: a revoked device cannot be trusted; device fingerprint is immutable after registration; trust expiry is always in the future at the time of setting.

**Contains:** Device ID, Identity Reference, Device Fingerprint, Device Name, Trust Status (`REGISTERED`/`TRUSTED`/`REVOKED`), Trust Expires At, Registered At, Last Seen At, Registration IP.

### Aggregate 5: `RefreshTokenFamily`
Protects invariants: only one token in a family can be `ACTIVE` at a time; once a family is `COMPROMISED`, all tokens must be `REVOKED`; a token can only be used once.

**Contains:** Family ID, Session Reference, Identity Reference, Family Status (`ACTIVE`/`REVOKED`/`COMPROMISED`), Token Chain (ordered `RefreshToken` entity collection).

## 7.2 Entities (within Aggregates)

| Entity | Aggregate | Key Attributes |
|---|---|---|
| `PasswordHistoryEntry` | CredentialAggregate | hash, created_at |
| `RecoveryCode` | MFAFactor | code_hash, is_used, used_at |
| `RefreshToken` | RefreshTokenFamily | token_hash, status, issued_at, expires_at, used_at |

## 7.3 Value Objects

| Value Object | Used In | Why a Value Object |
|---|---|---|
| `IdentityRef` | All aggregates | Opaque reference with `principal_type`, `corporate_id`, and `effective_status` from Identity; equality by value |
| `LoginIdentifier` | Login, Identity ACL | Normalized (`company_code`, `username`) tuple; only meaningful as a whole |
| `PasswordHash` | CredentialAggregate | Encapsulates Argon2id hashing logic |
| `DeviceFingerprint` | RegisteredDevice | Computed from attributes; immutable |
| `AuthenticationAssuranceLevel` | AuthenticationSession | Enum-like; equality by value |
| `TokenClaims` | Domain Service | Immutable bag of JWT claims |
| `IPAddress` | Login Attempt | Immutable; equality by value |

## 7.4 Domain Services

| Service | Responsibility |
|---|---|
| `CredentialVerificationService` | Verifies a submitted password against the stored credential via hashing port |
| `MFAVerificationService` | Verifies OTP/TOTP/FIDO2 assertions; manages time-window comparison; validates FIDO2 counter |
| `TokenIssuanceService` | Creates and cryptographically signs Access Tokens (JWTs) |
| `SessionPolicyEnforcementService` | Evaluates idle and absolute timeout at refresh and resource access |
| `LockoutPolicyService` | Evaluates whether a failed attempt should trigger lockout |
| `PasswordPolicyService` | Validates proposed passwords against active policy |

## 7.5 Repositories (Ports)

| Repository Port | Operations |
|---|---|
| `AuthenticationSessionRepository` | Find by ID, Find active by identity, Save, Delete |
| `CredentialRepository` | Find by identity_id, Save |
| `MFAFactorRepository` | Find by identity_id and type, Find active by identity, Save |
| `RegisteredDeviceRepository` | Find by device_id, Find by identity_id and fingerprint, Save |
| `RefreshTokenFamilyRepository` | Find by token_hash, Find by session_id, Save |
| `LoginAttemptRepository` | Save, Count failures by identity in window |

---

# 8. Functional Requirements

## 8.1 Login

**FR-LOGIN-001: Company Code/Username/Password Authentication**
Accept a **Company Code**, **Username**, and password. The system resolves the (`company_code`, `username`) pair into a single `identity_id` via the Anti-Corruption Layer to the Identity Context, then verifies the password against the stored hash using Argon2id and returns the authentication result.

**Identifier rules:**
- `username` is **unique only within the scope of a single `company_code`**. Two different corporates may have identical `username`s. Therefore `username` alone is never sufficient to identify a principal.
- `company_code` is case-insensitive and normalized (uppercase, trim) before resolution and before being used as a rate-limit key.
- Identifier resolution must happen **before** password verification, because lockout policy and MFA policy are evaluated per identity.

**Actors without a corporate (Bank Administrator):**
A Bank Administrator is not owned by any corporate and logs in via a separate endpoint, `POST /api/v1/auth/admin/login` (§11.1), which has no `company_code` field. This endpoint is reachable only from the bank's internal network, so corporate users cannot reach it. Network restriction and caller verification details are in §11.1. Omitting `company_code` on `POST /api/v1/auth/login` (corporate) is still `ERR-REQUEST-003` (see §13.0).

**Corporate enumeration prevention:**
An unknown `company_code` must produce a response, status code, and timing profile identical to a wrong password (see FR-LOGIN-003). The system must not reveal whether a corporate is registered.

**Identity status and principal type (from `IdentityRef`):**
- Only `effective_status = ACTIVE` may produce a session. For `SUSPENDED` or `DEACTIVATED`, the password is still verified (so the timing profile is identical), then the response is always `ERR-LOGIN-001`; the actual reason is recorded as `ACCOUNT_INACTIVE` in `LoginFailed` and audit, not in the response.
- `principal_type` must match the endpoint: `/auth/admin/login` only `BANK_ADMINISTRATOR`; `/auth/login` and `/auth/mobile/login` only `CORPORATE_ADMIN` or `CORPORATE_USER`; `API_CLIENT` never logs in through a user endpoint (FR-TOKEN-008 only). Mismatch → treated as `NOT_FOUND`.
- `principal_type = BANK_ADMINISTRATOR` makes MFA mandatory (BR-003), together with the calling endpoint (BR-013).
- The token's `corporate_id` is taken from `IdentityRef`, never from input.

**FR-LOGIN-001a: Login Caller Identity**
Each client has its own login endpoint (§11.1). The client's identity is determined by the endpoint and proof of the caller, never by a value in the request body:
- `/auth/login` accepts only the Corporate Portal BFF (Next.js), and `/auth/admin/login` accepts only the Bank Administration Portal BFF (Laravel). Both are proven by BFF client credentials verified by Kong (the `basic-auth` and `acl` plugins, §5.3 of the Platform Conventions); the Authentication Service reads the client identity from `X-Consumer-Username`. Requests without valid credentials are already rejected by Kong.
- `/auth/mobile/login` serves Mobile Approval. Its `client_id` is self-declared and unauthenticated, so its use is limited by BR-013.
- The identity determined here sets the realm, the `aud` claim, and the session policy (FR-LOGIN-006, FR-SESSION-002).

**FR-LOGIN-002: Email/Password Authentication (Future-Ready)**
Architecture must support email as a login identifier without schema changes. Credential lookup must be identifier-type agnostic: the resolution port accepts a `LoginIdentifier` value object and does not assume a `username` shape. Implementation deferred to Phase 2.

Because email is globally unique, the Phase 2 email-based flow may omit `company_code`. The rule is determined by identifier type, not by client: `USERNAME` requires `company_code`, `EMAIL` does not.

**FR-LOGIN-003: Failed Login Handling**
- Increment failed attempt counter on each failure
- Return a generic error message that does not distinguish between "unknown corporate", "user not found", and "wrong password"
- Apply configurable lockout policy after N consecutive failures within a time window (default: 5 failures in 15 minutes)
- Emit `LoginFailed` domain event
- Do not disclose the locked status to a caller who has not proven knowledge of the password: a wrong password always yields `ERR-LOGIN-001`, whether or not the account is locked (see FR-LOGIN-004)

**FR-LOGIN-004: Account Lockout**
Two lockout modes:
- **Temporary Lockout:** Locked for configurable duration (default: 30 minutes), then auto-unlocked
- **Permanent Lockout:** Locked indefinitely; requires administrator to unlock

**Client notification:** The locked status is disclosed only after the password has been verified as correct. In that case the system returns `ERR-LOGIN-003` with `lockout_type` and `locked_until` inside `data` (§11.1). For a Temporary Lockout, `locked_until` holds the time the lock ends. For a Permanent Lockout, it is an empty string. While the account is locked, attempts with a wrong password still receive `ERR-LOGIN-001` (identical to a wrong password on an unlocked account) and do **not** increment `failed_attempt_count` or trigger a new lockout. This prevents an attacker without the correct password from inferring that an account exists and is locked. The legitimate account owner is informed by a notification when the lockout occurs (`AccountLocked` event), not through the login response.

Escalation policy (configurable): First lockout → Temporary (30 min); Second → Temporary (2 hours); Third → Permanent.

The escalation tier is determined by `lockout_history_count` on the credential:
- Initialized to `0` when the credential is created and incremented by 1 every time a new lockout is triggered (at any tier)
- **Never reset** — neither when a Temporary Lockout expires automatically nor when unlocked by an administrator; it is a cumulative lifetime counter
- The tier is chosen from the value **before** incrementing: `0` → Temporary 30 minutes; `1` → Temporary 2 hours; `>= 2` → Permanent

On unlock (automatically after `locked_until` has passed, or by an administrator), `failed_attempt_count` is reset to `0` and the `AccountUnlocked` domain event is emitted (see US-003).

**FR-LOGIN-005: Login Audit**
Every login attempt (success and failure) must be persisted as a `LoginAttempt` record containing: identity_id, company_code_used, username_used, timestamp, outcome, failure_reason, ip_address, user_agent, device_fingerprint, session_id (if successful).

`company_code_used` and `username_used` are recorded **from the request input** (after normalization), not from the resolved identity data, so they are still populated when resolution fails and `identity_id` is NULL. Without them, attempts against non-existent corporates cannot be investigated.

**FR-LOGIN-006: Simultaneous Session Policy**
Configurable policies: Allow all concurrent sessions; Limit N (oldest invalidated); Single session (prior revoked on new login).

**FR-LOGIN-007: Account Setup Before Tokens Are Issued**
Applies to all three login endpoints. When the credentials are correct but the account is not ready for use, the system issues no tokens. The response contains `authentication_result` `SETUP_REQUIRED`, a `setup_token`, and the `pending_steps` to complete in order:

| Step | Required when |
|---|---|
| `CHANGE_PASSWORD` | `force_password_change` is set (initial password or admin reset), or the password has expired (FR-PWD-003) |
| `VERIFY_PHONE` | The mobile is not `VERIFIED` in Identity, or `ENROLL_MFA` is required |
| `ENROLL_MFA` | MFA is mandatory (BR-003 or corporate policy) and there is no active factor |

- **Has an active factor and MFA is mandatory:** MFA is verified first. `SETUP_REQUIRED` is then returned by `/auth/mfa/verify`, so the password alone is not enough to change it.
- **Has no factor yet:** `VERIFY_PHONE` always precedes `ENROLL_MFA`, even when the mobile is already verified. Someone who only knows the password therefore cannot enroll their own factor.
- **`setup_token`:** opaque, cryptographically random, valid for 30 minutes, and usable only on `/auth/setup/*`. Its state is stored in Redis with the identity of the client that started the login; requests from another client are refused. It is not an Access Token and Kong does not accept it on other endpoints.
- **Order:** steps out of order are refused (`ERR-SETUP-002`).
- **Stopping midway:** the results of completed steps remain in effect. The next login recalculates `pending_steps` from the state of the account.
- **Completion:** the identity's status is checked with Identity again. If it is still `ACTIVE`, the `setup_token` is deleted, then the session and tokens are issued as in a normal login. `LoginSucceeded` is emitted only at this point. The session's AAL is `AAL2` when MFA was verified or enrolled in this flow, otherwise `AAL1`.
- **Mobile Approval:** account setup comes before app-lock onboarding (FR-SESSION-006).

**FR-LOGIN-008: Account Security Actions by Bank Administrators**
Bank Administrators can view another user's account security status and run three actions (§11.8):

| Action | Effect | Permission |
|---|---|---|
| Force logout | All sessions and Refresh Tokens are revoked with reason `ADMIN_FORCE_LOGOUT` (FR-SESSION-003) | `auth.session.revoke` |
| Force password change | FR-PWD-007 | `auth.password.force_change` |
| Unlock | `lockout_status` becomes `UNLOCKED` and `failed_attempt_count` becomes `0` (FR-LOGIN-004) | `auth.account.unlock` |

- **Immediate effect:** there is no maker-signer request. The first two actions only narrow access; unlocking gives no access without the user's password, and MFA when required.
- **Conditions:** a token with the Bank Administration Portal `aud` and AAL2, a `reason` of 1–500 characters, and a permission checked directly through `CheckPermission`, uncached, for the target user's corporate. If Identity or Authority is unavailable, the action is refused.
- **Target:** never the caller's own account, and never an API client. At this stage corporate admins do not have these actions; they ask the bank for help.
- **Repetition:** a force logout with no active sessions and a force password change already in effect return success with no new effect.
- **Unlock limit:** applies to Temporary and Permanent Lockout, at most 3 times per account in 24 hours. `lockout_history_count` does not change, so the next lockout can be permanent again right away.
- **Not affected:** unlocking does not change the password, MFA factors, or the suspension status in Identity.
- **Trail:** the actor, target, and `reason` are recorded through events, and the user is notified.

**Emergency path.** When no Bank Administrator can unlock a colleague, the technical team runs `auth-service unlock-bank-admin` inside the Authentication container; there is no REST or gRPC endpoint for this.
- It only applies to a BANK_ADMINISTRATOR who is currently locked, one account per command.
- It must state the number of a written approval from two officers (e.g. CISO and Head of Operations).
- It emits `AccountUnlocked` with `unlock_source` `EMERGENCY` and alerts the security team. The limit of 3 per 24 hours does not apply.
- The full procedure is written in the operational runbook, like break-glass in the Identity PRD (FR-BANK-004).

## 8.2 Multi-Factor Authentication

**FR-MFA-001: MFA Factor Types**
- SMS OTP (Phase 1)
- TOTP via authenticator app (Phase 1)
- FIDO2/WebAuthn (Phase 1 for web, Phase 2 for mobile)
- Passkey (Phase 2)

**FR-MFA-002: TOTP Enrollment**
1. Generate cryptographically random 20-byte shared secret
2. Encode as Base32, present as QR code (otpauth:// URI)
3. Require valid TOTP code before enrollment is confirmed
4. Store secret encrypted at rest
5. Generate and present 10 single-use recovery codes
6. Transition factor status to `ACTIVE`

**FR-MFA-003: TOTP Verification**
- Accept 6-digit code
- Validate against current and ±1 time windows (30-second windows; allows 30s clock skew)
- Reject previously used codes within the same time window (replay prevention)
- Track consecutive TOTP failures and apply lockout policy

**FR-MFA-004: SMS OTP**
- Generate cryptographically random 6-digit numeric code
- Store hashed OTP with expiry (default: 5 minutes)
- Sent through `SendSecureMessage` (gRPC) to Notification (§6.2); the code is never placed in Kafka events or logs
- One-time use; invalidate on use or expiry
- Rate limit: 3 OTP sends per 10-minute window per identity
- Delivery channel: SMS or WhatsApp, chosen by the user. Both deliver the same credential: a new send on either channel invalidates the previous OTP, the rate limit is counted across both, and the factor type stays `SMS_OTP`

**FR-MFA-005: FIDO2/WebAuthn Enrollment**
- Follow W3C WebAuthn Level 2 specification
- Support platform and roaming authenticators
- Store credential public key, credential ID, and AAGUID
- Initialize counter to 0 at enrollment
- Require user presence (UP) flag; optionally user verification (UV) flag
- Premium factor: for corporate users, the Premium MFA license is checked before enrollment starts (§6.2). Not licensed → `ERR-MFA-012`; Product License unavailable → `ERR-MFA-013`
- Security keys already enrolled keep working after the license ends; only new enrollments are refused

**FR-MFA-006: FIDO2/WebAuthn Verification**
- Generate server-side challenge (minimum 16 random bytes)
- Validate: rpIdHash, flags (UP required), counter (must be > stored counter)
- Validate client data JSON: challenge matches, origin matches, type is `webauthn.get`
- Update stored counter on successful verification

**FR-MFA-007: MFA Recovery**
- 10 recovery codes per factor (8 characters alphanumeric, stored hashed)
- Each code is single-use
- When fewer than 3 codes remain, prompt user to regenerate
- Recovery code use emits `MFARecoveryCodeUsed` event

**FR-MFA-008: MFA Enrollment Lifecycle**
States: `PENDING` → `ACTIVE` → `DISABLED` or `REVOKED`

**FR-MFA-009: MFA Policy Enforcement**
Corporate-level policy can mandate MFA. If mandatory and user has no active factor, they must enroll before completing login, through the `ENROLL_MFA` step (FR-LOGIN-007).

## 8.3 Session Management

**FR-SESSION-001: Session Creation**
On successful authentication, create `AuthenticationSession` with unique session ID, identity reference, device reference, AAL, timestamps, idle timeout, absolute expiry, status `ACTIVE`.

**FR-SESSION-002: Session Expiration**
Both idle timeout and absolute timeout are independently enforced. Their values are set per client when the session is created, based on the login endpoint called, and stored in `idle_timeout_secs` and `absolute_expires_at`:

| Client | Idle timeout | Absolute timeout |
|---|---|---|
| Corporate Portal, Bank Administration Portal (web) | 15 min | 8 hours |
| Mobile Approval (`/auth/mobile/login`) | 24 hours | 7 days |

The long Mobile Approval session is only safe because the app is locked with a PIN/biometrics (FR-SESSION-006). Expiry is evaluated lazily (at token refresh) and eagerly (background sweeper).

- **Lazy:** before issuing new tokens, refresh rejects a session whose `last_activity_at + idle_timeout_secs` or `absolute_expires_at` has passed, and marks it `EXPIRED`.
  - **Minimum remaining threshold:** refresh is also rejected when the time left until `absolute_expires_at` is below a minimum threshold (default: 30 seconds, configurable). The session is marked `EXPIRED` immediately with reason `SESSION_EXPIRED_ABSOLUTE`, instead of issuing an Access Token that expires almost at once (see FR-TOKEN-001).
- **Eager:** a periodic sweeper marks `EXPIRED` every `ACTIVE` session past either limit, including sessions whose client never comes back.
- **Access Token revocation on expiry:** whenever a session is marked `EXPIRED` (lazy or eager), the `jti` of its latest Access Token (`current_at_jti`) is added to the Redis revocation list with TTL = its remaining lifetime (same as FR-TOKEN-005). This prevents the Access Token from remaining valid for up to 15 minutes after its session has ended.
- Every expiry publishes `SessionRevoked` with reason `SESSION_EXPIRED_IDLE` or `SESSION_EXPIRED_ABSOLUTE` (§13.5).

**FR-SESSION-003: Session Revocation**
Immediately revokable via: user-initiated logout, admin force logout, security event. Revocation immediately invalidates all associated Refresh Tokens.

**FR-SESSION-004: Session Query**
Authenticated user can list their own active sessions. Bank Administrators can see the number of active sessions and revoke all sessions of any identity (FR-LOGIN-008).

**FR-SESSION-005: Session Activity Update**
On every successful access token refresh, update `last_activity_at` to reset the idle timeout clock.

API calls with an Access Token are verified at the API Gateway and do **not** update `last_activity_at`; refresh is the only activity signal. Because the idle timeout (15 min) equals the Access Token lifetime (15 min), clients must perform **proactive refresh**:

- The client refreshes before the Access Token expires, at ~80% of its lifetime (default: minute 12), rather than waiting for expiry or an `ERR-TOKEN-004` response.
- Proactive refresh happens only if there has been user activity (UI input/navigation) since the last refresh. With no activity, the client does not refresh, so the session ends by idle timeout as intended; background timers or polling must not count as activity.
- On the web portals, the BFF (Next.js for the Corporate Portal, Laravel for the Bank Administration Portal) performs the refresh. The page in the browser only detects user activity and calls the BFF; it never receives a token (§16.7). On Mobile Approval, refresh happens every time the app lock is opened (FR-SESSION-006) and proactively while the app is in the foreground. With a 24-hour idle timeout, an approver only needs to open the app once a day to keep the session alive.

**FR-SESSION-006: Mobile Approval App Lock (PIN & Biometrics)**
The app lock replaces frequent re-login on Mobile Approval; it does **not** replace MFA, which remains mandatory on every full login.

- **Mandatory onboarding:** after the first full login (password + MFA) on a device, the app shows app-lock onboarding before the home screen:
  1. Create a 6-digit app PIN (mandatory). Sequential or repeated PINs (e.g. `123456`, `111111`) are rejected.
  2. Enable biometrics (Face ID / fingerprint): offered, optional, and can be enabled later from settings. The PIN remains the fallback when biometrics fail.
  If the user exits before the PIN has been created, the app does not store the Refresh Token, so the user must do a full login again the next time they open the app. Skipping the biometric step does not cancel onboarding.
- **Refresh Token storage:** in platform secure storage (iOS Keychain / Android Keystore, hardware-backed where available) with an access control that requires the app lock to be opened before the token can be read. The Refresh Token is never stored in plain text.
- **When the app lock is required:** on app launch (cold start) and when returning from the background after ≥ 5 minutes (configurable).
- **Wrong PIN:** after 5 consecutive wrong attempts, the app deletes the Refresh Token and local session data; the user must do a full login and redo onboarding. The server-side session ends by idle timeout, or the user can revoke it from the session list (FR-SESSION-004).
- **Biometric change:** if the device's biometric data changes (e.g. a new fingerprint is added), the platform invalidates the biometric key; the user unlocks with the PIN and re-enables biometrics.
- **Forgotten PIN:** full login (password + MFA), then create a new PIN; old local session data is deleted.
- **Phase 1 limitation:** the PIN and biometrics are verified locally on the device; the server cannot prove the app lock is actually in place. Hardening (a device-bound key usable only after the app lock is opened that signs every refresh, or app attestation) is part of F-001.

**FR-SESSION-007: Response to Identity Events**
Authentication consumes Identity events idempotently (`processed_events`) and acts on them within < 1 minute of publication:

| Event | Action |
|---|---|
| `identity.IdentitySuspended` | Revoke all the identity's sessions and refresh tokens (reason `IDENTITY_SUSPENDED`); `current_at_jti` to the revocation list; invalidate the `IdentityRef` cache |
| `identity.IdentityDeactivated` | As above (reason `IDENTITY_DEACTIVATED`), then delete credentials, MFA factors, and registered devices; for API clients, revoke all `client_secret`s |
| `identity.IdentityReactivated` | Invalidate the cache; lockout is not lifted |
| `identity.CorporateIdentitiesSuspended` | Revoke sessions of all that corporate's identities in batches (reason `CORPORATE_SUSPENDED`); invalidate the corporate's cache |
| `identity.CorporateIdentitiesReactivated` | Invalidate the corporate's cache |
| `identity.ContactVerified` | Invalidate the contact cache; the next OTP goes to the new contact |
| `identity.IdentityCreated` | FR-PWD-008 (human) or FR-TOKEN-008 (API client) |

The `IdentityRef` cache in Redis is namespaced by `corporate_id` so it can be invalidated per corporate at once.

## 8.4 Device Management

**FR-DEVICE-001: Device Registration**
Capture device fingerprint on login. Match against existing registered devices. If no match, register new device automatically.

**FR-DEVICE-002: New Device Alert**
Emit `NewDeviceDetected` event on unrecognized device. Notification Context delivers security alert to user.

**FR-DEVICE-003: Trusted Device**
User can mark device as Trusted. Trust has expiry (default: 30 days). Trusted devices may qualify for reduced MFA step-up frequency subject to policy.

**FR-DEVICE-004: Device Revocation**
User or administrator can revoke a device. Immediately invalidates all sessions associated with that device.

**FR-DEVICE-005: Device List**
Authenticated user can view all registered devices and revoke any of them.

## 8.5 Password Management

**FR-PWD-001: Password Policy** (configurable per-corporate)
- Minimum length: 12 characters
- Must contain: uppercase, lowercase, digit, special character
- Maximum length: 128 characters (DoS prevention)
- Common password blocklist (minimum 100,000 entries)
- Username and company code must not be contained in password

**FR-PWD-002: Password History**
Prevent reuse of last N passwords (default: 12). History entries store hashes only.

**FR-PWD-003: Password Expiration**
Default: 90 days (bank admin), 180 days (corporate users). Warnings at 14, 7, 3, 1 day before expiry. On expiry, user is forced to change password before accessing protected resources.

**FR-PWD-004: Forgot Password**
1. User submits `company_code` and `username`; system always returns the same response, including when the corporate is unknown (prevents both corporate and user enumeration)
2. If identity exists: generate short-lived single-use reset token (60-minute TTL)
3. Send the reset link through `SendSecureMessage` (gRPC) to Notification with `purpose = PASSWORD_RESET` (§6.2), then emit `PasswordResetRequested` without the token for audit. Delivery runs in the background after the response is returned, so the response timing profile is identical whether or not the identity is found

- **Bank realm:** Bank Administrators use `/auth/admin/password/forgot` with only a `username`, and the identity is looked up with `realm = BANK`. `/auth/password/forgot` is for the corporate realm only, so the public path cannot trigger an email to a Bank Administrator.
- **Link address:** built from per-realm configuration (Corporate Portal or Bank Administration Portal), never from a request header or body. Its form is `https://<portal>/password/reset#token=<token>`. Browsers do not send the part after `#` to the server, so the token does not enter access logs.

**FR-PWD-005: Password Reset (via Reset Token)**
1. Validate token (exists, not expired, not used, and its realm matches the caller)
2. Validate new password against policy and history
3. Update password hash; mark token consumed; renew `password_expires_at` per FR-PWD-003; clear `force_password_change` and `force_password_change_by`
4. Revoke all active sessions
5. Emit `PasswordResetCompleted`

- **Token realm:** a bank realm token is accepted only from `bank-admin-bff`; a corporate realm token only from `corporate-portal-bff` or an anonymous request. On a mismatch the result is `ERR-PWD-011`, the token is not marked as used, and the event is recorded in the security log.
- **After the reset:** no session or token is issued. The user logs in as usual and still goes through MFA or account setup (FR-LOGIN-007).
- **Locked accounts:** a reset does not unlock the account (FR-LOGIN-004).
- **Token expires unused:** the password and its expiry do not change.

**FR-PWD-006: Change Password (Authenticated)**
1. Verify current password
2. Validate new password against policy and history
3. Update hash; add old password to history
4. Revoke other sessions (configurable; default: revoke all except current)
5. Emit `PasswordChanged`

**FR-PWD-007: Admin-Initiated Password Reset**
Bank Administrators can force a password reset for any identity except themselves, through `POST /auth/admin/users/{identity_id}/force-password-change` (FR-LOGIN-008). User must set new password on next login.
- Sets `force_password_change = TRUE`; the current password can still be used to log in (US-007); the next login returns `SETUP_REQUIRED` with the `CHANGE_PASSWORD` step (FR-LOGIN-007)
- Emits `AdminInitiatedPasswordReset` (once; repeating the action while the flag is already set emits no new event)
- Stores the triggering admin identity in `force_password_change_by`
- The subsequent password change emits `PasswordChanged` with `change_type = FORCED`, `force_reason = ADMIN_RESET`, and `forced_by` = the triggering admin; `force_password_change` and `force_password_change_by` are then cleared

**FR-PWD-008: Initial Password**
Triggered by the `identity.IdentityCreated` event (Identity PRD §13.3) for human principals: new CORPORATE_USERs and CORPORATE_ADMINs (including the admin list from corporate onboarding) and BANK_ADMINISTRATORs.
1. Idempotent consumer: if a credential already exists for the `identity_id`, the event is ignored.
2. Generate a random 16-character password (CSPRNG) that satisfies FR-PWD-001.
3. Store the credential (Argon2id) with `force_password_change = TRUE`, `force_reason = INITIAL`, and `password_expires_at` = now + 72 hours.
4. Send it through `SendSecureMessage` (gRPC) to Notification with `purpose = INITIAL_CREDENTIAL`; Notification gets the destination email from Identity (`GetContactPoints`). The password is never written to logs, events, or the database in plain form. Delivery is retried with backoff; permanent failure is logged and alerted.
5. Emit `InitialCredentialIssued` (without the password).

Login rules with an initial password:
- The first login requires a password change before a full token is issued (the `CHANGE_PASSWORD` step, FR-LOGIN-007). `PasswordChanged` is emitted with `change_type = FORCED` and `force_reason = INITIAL`.
- An initial password older than 72 hours cannot be used to log in. The user uses Forgot Password (FR-PWD-004), which sends a reset link to the same email.
- After the password change, the user verifies their mobile number through the `VERIFY_PHONE` step (FR-LOGIN-007; Identity PRD FR-CONTACT-004) before MFA enrollment. SMS OTP enrollment only uses a mobile number that is VERIFIED in Identity.

## 8.6 Token Management

**FR-TOKEN-001: Access Token Structure**
JWT (RFC 7519); the signing algorithm per phase follows FR-TOKEN-002. Claims: `iss`, `sub` (identity_id), `aud`, `iat`, `exp` (15 min default, and never beyond the session's `absolute_expires_at`: `exp = min(iat + 15 min, absolute_expires_at)`), `jti`, `session_id`, `aal`, `amr`, `device_id`, `roles`, `corporate_id`. The `amr` claim (RFC 8176) lists the authentication methods used in the session: password → `pwd`, `TOTP` → `otp`, `SMS_OTP` (SMS or WhatsApp channel) → `sms`, `FIDO2` → `hwk`, `PASSKEY` → `swk`, recovery code → `otp`, plus `mfa` when more than one factor was used. It is taken from the session, so it stays the same after a refresh. Client credentials tokens (FR-TOKEN-008) have an empty `amr` (`[]`). The `roles` claim (string array) is taken from Authority through `GetRoles` every time an Access Token is issued, including on refresh, and is empty when that call fails; its use is limited by §16.3.

`expires_in` in the response is computed as `exp - iat` (seconds), not a constant 900, so the client's proactive refresh schedule (FR-SESSION-005) follows the real lifetime. If `absolute_expires_at - iat` is below the minimum remaining threshold (FR-SESSION-002), no token is issued.

**FR-TOKEN-002: Access Token Signing**
Phased (see §16.3):
- **Phase 1 — HS256.** Random secret of at least 32 bytes (256-bit), held only by the Auth Module and the API Gateway (the only JWT verifier in Phase 1). Other downstream services do not verify JWTs themselves; if they need token status, they use introspection (FR-TOKEN-006). `kid` header is mandatory. Secret rotated every 90 days or immediately on incident.
- **Phase 2 — RS256** (RSA 2048-bit minimum; RSA 4096-bit preferred). Public key at `/.well-known/jwks.json`. Key rotation every 90 days. Private key in HSM/Vault (F-011).

**FR-TOKEN-003: Refresh Token**
Opaque, cryptographically random (minimum 32 bytes). Store only SHA-256 hash server-side. Bound to the session: the Refresh Token's `expires_at` follows its session's `absolute_expires_at` (8 hours for web, 7 days for Mobile Approval; FR-SESSION-002) and never exceeds it. The Refresh Token is revoked immediately when its session ends, whatever the cause: idle or absolute expiry, user logout, admin force logout, password change or reset, device revocation, a security event, or detected token reuse (FR-TOKEN-004). All tokens in its family are revoked, and any token submitted afterwards is rejected. Storage on Mobile Approval follows FR-SESSION-006.

**FR-TOKEN-004: Refresh Token Rotation**
On exchange: validate token, validate session, mark old token `USED`, generate new token, issue new Access Token.
**Client identity:** for the web portals, taken from `X-Consumer-Username`, the same as at login (FR-LOGIN-001a), not from the request body. An anonymous request (`X-Anonymous-Consumer: true`) is Mobile Approval, which sends `client_id`, subject to BR-013.
**Client matching:** before the token status is checked, the client identity is matched against the `client_id` stored on the Refresh Token. An anonymous request is always treated as `mobile-approval`, whatever `client_id` it sends. An anonymous request for a web portal token, or a BFF request for another client's token, is rejected with `ERR-TOKEN-001` without exchanging the token or changing the token or session status; the event is recorded in the security log.
**Reuse detection:** If a `USED` token is submitted, revoke entire token family and associated session. Emit `RefreshTokenFamilyCompromised`.

**FR-TOKEN-005: Token Revocation**
RFC 7009 endpoint.
- **Access Token:** the `jti` is added to the Redis revocation list with TTL = remaining lifetime. The API Gateway and introspection check this list; a listed `jti` is rejected (introspection returns `active` = `false`). The entry disappears automatically when the token expires.
- **Refresh Token:** the token status is set to `REVOKED` (`revoked_at` filled) in PostgreSQL. Its family also becomes `REVOKED`, the related session is revoked, and the session's `current_at_jti` is added to the revocation list.
- Per RFC 7009, an unknown or already-revoked token still returns success.

**FR-TOKEN-006: Token Introspection**
RFC 7662 endpoint. Resource servers submit token; receive active status and claims.

**FR-TOKEN-007: JWKS Endpoint** *(Phase 2)*
Publish signing public keys at `/.well-known/jwks.json` (RFC 7517). Not available in Phase 1 because HS256 has no public key.

**FR-TOKEN-008: Client Credentials and API Client `client_secret`**
API clients are registered and their lifecycle managed by Identity (Identity PRD FR-CLIENT-001); Authentication holds their secrets.
- **On `IdentityCreated` (`API_CLIENT`):** create a client credential record with status `PENDING_ISSUE`, without a secret.
- **No maker-signer:** issuing and rotating a secret takes a single corporate admin, because the client's registration already went through maker-signer in Identity and the secret is only visible to the admin who issues it.
- **Secret issuance:** a corporate admin calls `POST /api/v1/auth/clients/{client_id}/secret` (§11.7). Requirements: an AAL2 token, the client belongs to the caller's corporate and is ACTIVE, and the `auth.client_secret.issue` permission from Authority (`CheckPermission`, checked directly, uncached). The server generates a random 32-byte secret, stores its SHA-256 hash (the secret has high entropy, so slow hashing is unnecessary), and returns the secret once in the response. The secret cannot be read again and is never sent by email, Notification, or Kafka.
- **Rotation:** calling the same endpoint when a secret already exists produces a new secret; the old secret stays valid for 24 hours (configurable) and is then revoked. At most two active secrets per client.
- **Token issuance:** `POST /api/v1/auth/oauth/token` with `grant_type=client_credentials` and client credentials via HTTP Basic. Authentication calls `resolveClient`; `NOT_FOUND` or `effective_status` ≠ ACTIVE → `ERR-CLIENT-001`. Wrong secret → `ERR-CLIENT-001` (generic). A source IP (trusted client IP from the API Gateway) outside a non-empty `ip_allowlist` → `ERR-CLIENT-002`. Access Token: `sub` = the client's `identity_id`, `corporate_id`, `aud` = Public API, `roles` from Authority (empty for API clients in the MVP), 15-minute lifetime, no Refresh Token.
- Emits `ClientSecretIssued` / `ClientSecretRotated` (without the secret). Suspension and deactivation follow FR-SESSION-007.

## 8.7 Business Rules

**BR-003: Mandatory MFA for Bank Administrators**
MFA is always mandatory for Bank Administrators and cannot be disabled by policy.

**BR-013: Limits on the Use of `client_id`**
A self-declared `client_id` may be used only for non-security purposes: Refresh Token TTL policy, `aud` labeling, and audit. It must never be the sole basis for a mandatory-MFA or session-policy decision.

---

# 9. User Stories & Acceptance Criteria

## US-001: Standard Login
**As a** Corporate User, **I want to** log in with Company Code, Username, and password, **So that** I can access the Corporate Portal.

**Acceptance Criteria:**
- Valid credentials return Access Token and Refresh Token within 3 seconds
- Invalid credentials return generic error (no company code/username/password distinction)
- An unknown `company_code` returns an error and response time identical to a wrong password
- The same `username` in two different corporates resolves to different identities that do not affect each other
- A request without `company_code` from a corporate client is rejected with 400
- 5 consecutive failures within 15 minutes triggers account lockout; the lockout is limited to one identity and does not affect the same `username` in another corporate
- Every attempt is recorded in the audit log with company code, username, IP, user agent, and timestamp

## US-002: Login with MFA Required
**As a** Bank Administrator, **I want to** complete MFA after entering my password, **So that** my privileged account is protected by a second factor.

**Acceptance Criteria:**
- Successful password + MFA policy active → system issues MFA challenge token (not full access token)
- Valid TOTP code → full Access Token with AAL2
- Expired MFA session (10-minute window) → MFA challenge rejected; user must restart login
- No active MFA factor + MFA mandatory → user directed to enrollment through account setup (FR-LOGIN-007)

## US-003: Account Lockout Recovery
**As a** temporarily locked-out user, **I want to** be automatically unlocked after the lockout period, **So that** I can resume access without administrator intervention.

**Acceptance Criteria:**
- Temporary lockout lifted automatically after configured duration
- Permanent lockout requires administrator action
- Failed attempt counter resets on unlock
- Unlock event recorded in audit log

## US-004: TOTP Enrollment
**As a** Corporate User, **I want to** enroll my authenticator app, **So that** my account is protected by a second factor.

**Acceptance Criteria:**
- QR code presented with valid OTP provisioning URI
- Enrollment only confirmed by submitting valid TOTP code from QR
- 10 single-use recovery codes displayed on successful enrollment
- Recovery codes can be used if device is lost

## US-005: FIDO2 Registration
**As a** Bank Administrator, **I want to** register a security key, **So that** I am protected against phishing attacks.

**Acceptance Criteria:**
- FIDO2 registration flow initiated from security settings
- System challenges key with server-generated random challenge
- Successful response stores public key and activates factor
- Factor appears in active MFA factors list
- A corporate user without the Premium MFA license is rejected (`ERR-MFA-012`) and can still use other factors

## US-006: Forgot Password
**As a** user who forgot their password, **I want to** reset it via email link, **So that** I can regain access.

**Acceptance Criteria:**
- Submitting any company code/username combination always shows "if that account exists, you'll receive an email"
- Reset link is single-use and valid for 60 minutes
- New password must meet password policy
- All other sessions are invalidated after reset
- A Bank Administrator enters only a username and receives a link to the Bank Administration Portal
- After a reset, the next login does not ask for another password change
- A reset link that expires unused does not change the current password

## US-007: Force Password Change by Admin
**As a** Bank Administrator, **I want to** force a user to change their password at next login.

**Acceptance Criteria:**
- User can still log in with current password after admin action
- User is redirected to password change screen before accessing any resource
- User cannot bypass the forced change
- Action recorded in audit log

## US-008: New Device Alert
**As a** Corporate User, **I want to** receive an alert when my account logs in from a new device.

**Acceptance Criteria:**
- Login from unregistered device fingerprint → security notification within 60 seconds
- Notification includes device name, IP, and approximate location
- User can revoke new device directly from notification

## US-009: Session Management Dashboard
**As a** Corporate User, **I want to** see and manage all my active sessions.

**Acceptance Criteria:**
- List of active sessions with device name, last activity, and IP
- Any individual session can be revoked
- Revocation immediately invalidates associated tokens
- Current session is clearly identified

## US-010: Mobile Approval App Lock Onboarding
**As a** Mobile Approver, **I want to** open the app with biometrics or a PIN, **So that** I don't have to log in with a password and MFA every time I approve a transaction.

**Acceptance Criteria:**
- After the first login on a device, app-lock onboarding appears before the home screen and cannot be skipped
- Creating a 6-digit PIN is mandatory; sequential or repeated PINs are rejected
- Enabling biometrics is offered and can be skipped; it can be enabled later from settings
- If the user exits before the PIN has been created, the session is not stored and the user must do a full login the next time they open the app
- After onboarding, opening the app only asks for biometrics/PIN while the session is valid (max. 7 days, or 24 hours without opening the app)
- 5 consecutive wrong PINs delete the local session and require a full login

## US-011: Account Setup at First Login
**As a** new user, **I want to** complete the password, mobile verification, and MFA in one flow, **So that** my account is secure and ready to use right away.

**Acceptance Criteria:**
- Login with the initial password → `SETUP_REQUIRED`, with no Access Token or Refresh Token
- Steps sent out of order are refused with `ERR-SETUP-002` and the remaining steps
- Once every step is complete, the session is issued without logging in again; a session that enrolled MFA has AAL2
- Stopping after the password change, then logging in with the new password → the flow continues from mobile verification
- A `setup_token` that is past 30 minutes, already completed, or sent by another client → `ERR-SETUP-001`

## US-012: Unlocking a User's Account
**As a** Bank Administrator, **I want to** unlock a user's locked account, **So that** the user can work again.

**Acceptance Criteria:**
- A permanently locked account can log in again after being unlocked, with the same password
- Unlocking one's own account is refused with `ERR-ADM-004`
- An account that is not locked returns `ERR-ADM-005`
- A fourth attempt within 24 hours is refused with `ERR-ADM-006` and `retry_after`
- A suspended account still cannot log in after being unlocked
- The actor and reason are recorded, and the user receives a notification

---

# 10. Architecture

## 10.1 Architectural Style
Follows §2 of the Platform Conventions: Hexagonal Architecture + Clean Architecture, with `domain`, `usecase`, `repository`, and `delivery` layers. Service name: `auth-service`.

```
┌────────────────────────────────────────────────────────────────────┐
│                    Authentication Service                          │
│                                                                    │
│  ┌──────────────┐    ┌────────────────────────────────────────┐   │
│  │   Delivery   │    │                Usecase                 │   │
│  │  (Inbound)   │───▶│               Layer                    │   │
│  │              │    │   (Use Cases / Application Services)   │   │
│  │              │    └────────────────┬───────────────────────┘   │
│  │ - REST API   │                     │                            │
│  │   (chi)      │                     │                            │
│  │ - gRPC (svc- │    ┌────────────────▼───────────────────────┐   │
│  │   to-svc &   │    │                                        │   │
│  │   streaming) │    │                                        │   │
│  │ - Event      │    │               Domain                   │   │
│  │   Consumer   │    │                Layer                   │   │
│  └──────────────┘    │   (Aggregates, Domain Services,        │   │
│                      │    Repositories [Ports], Events)       │   │
│  ┌──────────────┐    └────────────────┬───────────────────────┘   │
│  │  Repository  │                     │                            │
│  │  (Outbound)  │◀───────────────────┘                            │
│  │              │                                                  │
│  │ - PostgreSQL │                                                  │
│  │ - Redis      │                                                  │
│  │ - Kafka      │                                                  │
│  │ - Vault      │                                                  │
│  │ - Identity   │                                                  │
│  │   Client     │                                                  │
│  └──────────────┘                                                  │
└────────────────────────────────────────────────────────────────────┘
```

## 10.2 Technology Stack

Follows §3 of the Platform Conventions. Authentication-specific usage:

| Layer | Usage |
|---|---|
| Redis 7 | Hot session cache, token revocation list, and rate limit counters (§10.3) |
| HashiCorp Vault | Access Token signing keys (FR-TOKEN-002; HSM and Transit in Phase 2) |
| gRPC contract | Package `probopass.auth.v1` in `probopass` |

## 10.3 Statelessness Design

All containers are stateless. State is externalized:
- **Session state** → PostgreSQL + Redis (Redis caches hot sessions)
- **Token revocation list** → Redis (TTL matches token lifetime)
- **Refresh token state** → PostgreSQL (durable)
- **Signing keys** → Vault (fetched at startup, cached in memory)
- **Rate limit counters** → Redis

## 10.4 Outbox and Inbox Pattern

Follows §9 of the Platform Conventions (`kingler/pkg/platform/outbox` and `inbox`). The Kafka record key is set to `identity_id` to keep per-identity event ordering; when `identity_id` is null (e.g. `LoginFailed` when identifier resolution fails), the key is left empty.

## 10.5 API Transport Strategy: REST by Default, gRPC for Service-to-Service and Streaming

Transport, contract, and port rules follow §4 of the Platform Conventions. This section holds only what is specific to the Authentication Module.

### 10.5.1 Transport Usage

- Every endpoint in §11 is REST, under `/api/v1/auth`.
- gRPC is only for service-to-service internal RPCs (`probopass.auth.v1.InternalAuthService`) and the streaming `service`s, kept separate from each other. Candidates are in §10.5.3.

### 10.5.2 gRPC Server

The gRPC server does not run until the first RPC in §10.5.3 ships (§4.3 of the Platform Conventions). Until then, the Authentication Module opens only the REST port.

### 10.5.3 Candidate gRPC RPCs (Illustrative)

The list below is **not a scope commitment** for this release; it only illustrates needs that justify using gRPC:

| Pattern | Candidate RPC | Consumer | Purpose |
|---|---|---|---|
| Unary (service-to-service) | `ForceLogout` | Fraud Context | Force logout of all of a principal's sessions when fraud is detected (inbound command from Fraud, see §6) |
| Unary (service-to-service) | `LockAccount` | Fraud Context | Account lock on instruction from the Fraud Context |
| Server streaming | `WatchSessionRevocations` | Stream consumer service (Phase 2, F-013), API Gateway | Push session/token revocation notifications (force logout from Fraud Context, user revocation) in real time without polling |
| Server streaming | `WatchMfaChallenge` | Stream consumer service (Phase 2, F-013) | Wait for the push-MFA approval result from the Mobile Approval app without long-polling |
| Client streaming | `BulkRevokeSessions` | Deferred — no consumer in Phase 1 | Upload a large list of sessions/users to revoke, answered with one result summary. Implemented once the Bank Administration Portal needs bulk revocation; the consumer is its BFF |
| Bidirectional streaming | `ValidateTokens` | API Gateway | Long-lived, low-latency token validation/introspection channel, reducing per-request overhead |

### 10.5.4 Transport Security and Error Handling

Caller authorization follows §5 of the Platform Conventions; gRPC error handling, stream management, and observability follow §8 of the Platform Conventions.

- **REST port** — only Kong. BFFs and Mobile Approval call every endpoint through Kong.
- **gRPC port** — each RPC is only for the consumers listed for it in §10.5.3 (a design rule, §5.2 of the Platform Conventions).
- **Authenticated endpoints** read the user context from `X-Authenticated-User` (§6 of the Platform Conventions), like every other service.

**Kong routes with BFF client credentials** (§5.3 of the Platform Conventions):

| Route | Plugin | Allowed consumers |
|---|---|---|
| `POST /api/v1/auth/login` | `basic-auth` + `acl` | `corporate-portal-bff` |
| `POST /api/v1/auth/admin/login`, `POST /api/v1/auth/admin/password/forgot` | `basic-auth` + `acl` | `bank-admin-bff` |
| `POST /api/v1/auth/mfa/verify`, `POST /api/v1/auth/token/refresh`, `POST /api/v1/auth/setup/*`, `POST /api/v1/auth/password/reset` | `basic-auth` with an `anonymous` consumer | Both BFFs; requests without credentials (Mobile Approval) are forwarded as anonymous |

The Authentication Service reads `X-Consumer-Username` only on the routes above. `POST /api/v1/auth/oauth/token` and `POST /api/v1/auth/token/introspect` do not use Kong `basic-auth`: the credentials there belong to API clients and to Kong itself, and the Authentication Service verifies them (FR-TOKEN-008, §11.2).

---

# 11. REST API Design

The response contract (success envelope, RFC 7807 errors, HTTP status, string fields, and response code catalog) follows §7 of the Platform Conventions. All APIs are versioned under `/api/v1/auth`.

- **HTTP status exceptions specific to this module:** `ERR-SESSION-002` and `ERR-TOKEN-004` (verified via API gateway token introspection) keep their real HTTP status, in addition to the general exceptions in §7.1 of the Platform Conventions.
- **Extra error data:** e.g. `lockout_type` is rendered inside the `data` object.
- **Catalog:** the full error and `code_client` catalogs have not been written yet; until then, the applicable codes are those listed for each endpoint in this section.

---

## 11.1 Login APIs

Login is split into **three distinct endpoints**, one per calling client, each with a different mechanism for establishing client identity (see FR-LOGIN-001 & FR-LOGIN-001a):

| Endpoint | Caller | Client identity established via |
|---|---|---|
| `POST /api/v1/auth/login` | Corporate Portal BFF (Next.js server), through Kong | BFF client credentials (`Authorization: Basic`), verified by Kong; Authentication reads `X-Consumer-Username`. Does not accept a `client_id` body field. |
| `POST /api/v1/auth/admin/login` | Bank Administration Portal BFF (Laravel), through Kong; the portal is reachable only from the VPN | BFF client credentials (`Authorization: Basic`), verified by Kong; Authentication reads `X-Consumer-Username`. Does not accept a `client_id` body field. Does not accept `company_code` — resolution is always in the internal bank realm. |
| `POST /api/v1/auth/mobile/login` | Mobile Approval app (native, from outside through the API Gateway) | Self-declared `client_id` field — **unauthenticated**. See BR-013 for the resulting constraint on its use. |

**Client IP:** every caller of the REST port must send the end user's IP in `X-Client-IP`, following the rules in §16.9. It is the IP used for rate limiting, audit, and risk signals.

### POST /api/v1/auth/login

**Request:**
```json
{
  "company_code": "ACME01",
  "username": "john.smith",
  "password": "S3cur3P@ssword!",
  "device_fingerprint": {
    "user_agent": "Mozilla/5.0...",
    "screen_resolution": "1920x1080",
    "timezone": "Asia/Jakarta",
    "language": "en-US",
    "platform": "Win32"
  }
}
```

**Response 200 — MFA not required:**
```json
{
  "code": "00",
  "code_client": "00",
  "title": "Success",
  "detail": "The request was processed successfully.",
  "data": {
    "authentication_result": "COMPLETED",
    "access_token": "eyJhbGciOiJSUzI1NiIsInR...",
    "token_type": "Bearer",
    "expires_in": "900",
    "refresh_token": "dGhpcyBpcyBhIHNlY3...",
    "session_id": "sess_01H9XZ7K2...",
    "aal": "AAL1"
  }
}
```

**Response 200 — Account setup required** (`data`, FR-LOGIN-007):
```json
{
  "authentication_result": "SETUP_REQUIRED",
  "setup_token": "setup_4Kp9...",
  "setup_expires_in": "1800",
  "pending_steps": ["CHANGE_PASSWORD", "VERIFY_PHONE", "ENROLL_MFA"]
}
```

**Response 200 — MFA required:**
```json
{
  "code": "00",
  "code_client": "00",
  "title": "Success",
  "detail": "The request was processed successfully.",
  "data": {
    "authentication_result": "MFA_REQUIRED",
    "mfa_session_token": "mfa_sess_7Xyz...",
    "mfa_session_expires_in": "600",
    "available_factors": ["TOTP", "SMS_OTP"],
    "masked_phone": "+62-***-****-7890"
  }
}
```

**Response 200 (code: ERR-REQUEST-003):** `company_code` missing, or identifier format invalid.
**Response 200 (code: ERR-LOGIN-001):** Generic invalid credentials error — returned identically for an unknown company code, an unknown username, and a wrong password.
**Response 200 (code: ERR-LOGIN-003):** Account locked. Returned only after the password has been verified as correct; includes `lockout_type` and `locked_until` (empty string for `PERMANENT`) inside `data`. A wrong password on a locked account is still `ERR-LOGIN-001`.
**Response 429 (code: ERR-RATE-001):** Rate limited (includes `retry_after`, in seconds).

**Caller verification:** This endpoint only accepts requests from the Corporate Portal BFF (the Next.js server), proven by the `corporate-portal-bff` client credentials verified by Kong (`basic-auth` + `acl`), not by anything in the body. This verified client identity is what the server uses for concurrent session policy and the JWT `aud` claim — see FR-LOGIN-001a.

### POST /api/v1/auth/admin/login

**Request:**
```json
{
  "username": "admin.jane",
  "password": "S3cur3P@ssword!",
  "device_fingerprint": {
    "user_agent": "Mozilla/5.0...",
    "screen_resolution": "1920x1080",
    "timezone": "Asia/Jakarta",
    "language": "en-US",
    "platform": "Win32"
  }
}
```

There is no `company_code` field. A Bank Administrator is not owned by any corporate, and resolution always happens in the internal bank realm because this endpoint is dedicated to it.

**Response 200 — MFA required / account setup required:** same shape as `/auth/login` above. This endpoint never returns `COMPLETED`, because MFA is always mandatory (BR-003).
**Response 200 (code: ERR-LOGIN-001):** Generic invalid credentials error.
**Response 200 (code: ERR-LOGIN-003):** Account locked. Returned only after the password has been verified as correct; includes `lockout_type` and `locked_until` inside `data`.
**Response 429 (code: ERR-RATE-001):** Rate limited.

**Note on MFA:** For a Bank Administrator identity, MFA is always mandatory (BR-003) — both because the identity itself is flagged as a Bank Administrator in the Identity Context, and because the request arrived via this endpoint. Both conditions are deliberately redundant (defense-in-depth, BR-013), not relied on individually.

**Caller verification:** This endpoint only accepts requests from the Bank Administration Portal BFF (Laravel), proven by the `bank-admin-bff` client credentials verified by Kong (`basic-auth` + `acl`). The `aud` claim and Bank Administrator session policy are derived from that identity. Authenticated API calls from the BFF also go through Kong, which acts as the JWT verifier (§16.3).

**Network boundary:** The portal itself remains reachable only from the internal network (VPN). This restriction and mandatory MFA above apply in addition to caller verification.

**Token storage:** The Access Token and Refresh Token are held in the Laravel server-side session and are never sent to the browser (§16.7).

### POST /api/v1/auth/mobile/login

**Request:**
```json
{
  "company_code": "ACME01",
  "username": "john.smith",
  "password": "S3cur3P@ssword!",
  "device_fingerprint": {
    "user_agent": "Mozilla/5.0...",
    "screen_resolution": "1920x1080",
    "timezone": "Asia/Jakarta",
    "language": "en-US",
    "platform": "Win32"
  },
  "client_id": "mobile-approval"
}
```

Response shape is the same as `/auth/login`. `client_id` here is **unauthenticated** — it is used only for non-security bookkeeping (refresh token TTL policy, `aud` labeling, audit) and is never the sole basis for a mandatory-MFA or session-policy decision (BR-013). Candidate hardening: PKCE or app attestation (§16.1).

### POST /api/v1/auth/mfa/otp/sms

Triggers delivery of the OTP code (for the `SMS_OTP` factor) via SMS. Called when the login response's `available_factors` includes `SMS_OTP` and the user chooses to receive the code by SMS.

**Request:**
```json
{
  "mfa_session_token": "mfa_sess_7Xyz..."
}
```

**Response 200:** Standard success response with `data` `{}` — code sent.
**Response 200 (code: ERR-MFA-004):** `mfa_session_token` invalid/expired.
**Response 200 (code: ERR-MFA-011):** No phone number registered; OTP channel unavailable.
**Response 429 (code: ERR-MFA-008):** Too many OTP requests (counter shared with `/mfa/otp/wa`, see note below).

### POST /api/v1/auth/mfa/otp/wa

Triggers delivery of the same OTP code via WhatsApp, as an alternative channel to `/mfa/otp/sms`.

**Request:**
```json
{
  "mfa_session_token": "mfa_sess_7Xyz..."
}
```

**Response 200:** Standard success response with `data` `{}` — code sent.
**Response 200 (code: ERR-MFA-004):** `mfa_session_token` invalid/expired.
**Response 200 (code: ERR-MFA-011):** No phone number registered; OTP channel unavailable.
**Response 429 (code: ERR-MFA-008):** Too many OTP requests (counter shared with `/mfa/otp/sms`).

**Note on `/mfa/otp/sms` and `/mfa/otp/wa`:** Both endpoints deliver the **same** OTP code (one credential, two delivery channels) — triggering either one invalidates any still-pending OTP from the other channel (only the most recently sent code is valid), and the "max 3 per 10 minutes" rate limit (`ERR-MFA-008`) is counted jointly across both endpoints per `identity_id`, so a user cannot bypass the limit by alternating channels. When verifying, `factor_type` submitted to `/mfa/verify` remains `SMS_OTP` for either channel — the delivery channel is transparent to verification (see FR-MFA-004).

### POST /api/v1/auth/mfa/verify

**Request:**
```json
{
  "mfa_session_token": "mfa_sess_7Xyz...",
  "factor_type": "TOTP",
  "code": "482931"
}
```

**Response 200:** Standard success response with `data` holding the full access token response (same as `/auth/login` with `authentication_result` `COMPLETED`) and `aal: "AAL2"`. If the password must still be changed, `data` contains `SETUP_REQUIRED` as in `/auth/login`, with `pending_steps` `["CHANGE_PASSWORD"]` (FR-LOGIN-007).
**Response 200 (code: ERR-MFA-001):** Invalid MFA code.
**Response 200 (code: ERR-MFA-002):** MFA code already used.
**Response 200 (code: ERR-LOGIN-004):** MFA session token invalid, or sent by a different client than the one used at login.
**Response 200 (code: ERR-MFA-004):** MFA session expired.

**Caller verification:** the client identity is stored in the MFA session state at login and matched before the code is checked. An anonymous request (Mobile Approval) for a web portal MFA session, or a BFF request for another client's MFA session, is rejected with `ERR-LOGIN-004` without checking the code or changing the MFA session state; the event is recorded in the security log.

### Account Setup: /api/v1/auth/setup/*

Used after a `SETUP_REQUIRED` response (FR-LOGIN-007). Every request carries the `setup_token` in the body; BFFs also send their client credentials as on `/mfa/verify`. Except for `/setup/complete` and where stated otherwise, a success response contains the remaining `pending_steps`.

| Endpoint | Request (besides `setup_token`) | Additional `data` | Specific errors |
|---|---|---|---|
| `POST /api/v1/auth/setup/password` | `new_password` | — | `ERR-PWD-001..009` |
| `POST /api/v1/auth/setup/phone/send` | — | `masked_phone` | `ERR-CONTACT-003` (`retry_after`) |
| `POST /api/v1/auth/setup/phone/verify` | `code` | — | `ERR-CONTACT-001`, `ERR-CONTACT-002`, `ERR-CONTACT-004` |
| `POST /api/v1/auth/setup/mfa/enroll` | `factor_type` (`TOTP` or `SMS_OTP`) | TOTP: `enrollment_id`, `otpauth_uri`, `qr_code_data_url`, `expires_in` | — |
| `POST /api/v1/auth/setup/mfa/confirm` | `enrollment_id`, `code` | `factor_id`, `recovery_codes` (array of 10) | `ERR-MFA-001` |
| `POST /api/v1/auth/setup/complete` | — | Same as a `COMPLETED` login | `ERR-SETUP-002` when steps remain |

| Code | Meaning |
|---|---|
| `ERR-SETUP-001` | The `setup_token` is invalid, expired, already completed, or sent by another client; the user logs in again |
| `ERR-SETUP-002` | The step is out of order or steps remain; `data.pending_steps` contains the unfinished steps |

Both codes apply to every endpoint above and use HTTP 200.

- **Password:** the old password is not requested again because it has just been verified. The identity's other sessions are revoked and `PasswordChanged` is emitted with `change_type` `FORCED`.
- **Mobile:** Identity creates, sends, and checks the code (`SendPhoneVerification`, `VerifyPhone`); `ERR-CONTACT-*` codes are passed on unchanged.
- **`SMS_OTP`:** active immediately on `/setup/mfa/enroll`, because possession of the mobile was just proven in the previous step. The SMS or WhatsApp channel is chosen at each login. This factor does not need `/setup/mfa/confirm`.
- **`TOTP`:** active after `/setup/mfa/confirm`. Recovery codes are shown only once.
- **FIDO2:** not available in this flow; it is enrolled from security settings after login.
- **Client check:** a `setup_token` from a different client is refused without changing any state and is recorded in the security log.

### POST /api/v1/auth/logout

**Headers:** `Authorization: Bearer <access_token>`
**Request:** `{ "refresh_token": "..." }`
**Response 200:** Standard success response with `data` `{}`.

## 11.2 Token APIs

### POST /api/v1/auth/token/refresh

**Request (from the Corporate Portal BFF or the Bank Administration Portal BFF):** `{ "refresh_token": "..." }` — the BFF sends the same client credentials as at login (`Authorization: Basic`); Authentication reads the client identity from `X-Consumer-Username`, not a body field (FR-TOKEN-004).
**Request (from Mobile Approval):** `{ "refresh_token": "...", "client_id": "mobile-approval" }`
**Response 200:** Standard success response with `data` holding the new access token + new refresh token.
**Response 200 (code: ERR-TOKEN-003, reuse detected):** All sessions revoked; error message indicates security anomaly; `code_client: "05"` (client must clear session and redirect to login).
**Response 200 (code: ERR-TOKEN-001/ERR-TOKEN-002):** Refresh token invalid, expired, revoked, or belonging to another client (`ERR-TOKEN-001`, FR-TOKEN-004); `code_client: "05"`.

### POST /api/v1/auth/token/revoke (RFC 7009)

**Request:** `{ "token": "...", "token_type_hint": "refresh_token" }`
**Response:** Always 200 (prevents enumeration): standard success response with `data` `{}`.

### POST /api/v1/auth/token/introspect (RFC 7662)

**Headers:** `Authorization: Basic <client_id:client_secret>`
**Request:** `{ "token": "...", "token_type_hint": "access_token" }`

**Response 200 — Active:**
```json
{
  "code": "00",
  "code_client": "00",
  "title": "Success",
  "detail": "The request was processed successfully.",
  "data": {
    "active": "true",
    "sub": "identity_01H9XZ...",
    "iss": "https://auth.bank.com",
    "aud": ["corporate-portal"],
    "iat": "1719720000",
    "exp": "1719720900",
    "jti": "token_abc123...",
    "session_id": "sess_01H9XZ7K2...",
    "aal": "AAL2",
    "amr": ["pwd", "otp", "mfa"],
    "device_id": "dev_xyz789...",
    "corporate_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "roles": ["payment_maker"]
  }
}
```

**Response 200 — Inactive:** standard success response with `"data": { "active": "false" }`.

All fields are strings, including `active`, `iat`, and `exp`, and the introspection claims are inside `data`, not at the top level. Both differ from RFC 7662 (booleans and numbers at the top level), so the verifier at the API gateway must read `data` and parse these values; a stock RFC 7662 introspection plugin cannot be used without adjustment.

### GET /.well-known/jwks.json *(Phase 2)*

Returns current and previous signing public keys in JWK Set format.

## 11.3 MFA APIs

### GET /api/v1/auth/mfa/factors
Lists enrolled MFA factors for authenticated user.

### POST /api/v1/auth/mfa/totp/enroll
Returns `enrollment_id`, `otpauth_uri`, `qr_code_data_url`, `expires_in`.

### POST /api/v1/auth/mfa/totp/confirm
Confirms enrollment; returns `factor_id`, `status`, `recovery_codes` (array of 10).

### POST /api/v1/auth/mfa/fido2/register/begin
Returns `enrollment_id` and `public_key_credential_creation_options`.
**Response 200 (code: ERR-MFA-012):** The corporate does not have a Premium MFA license.
**Response 200 (code: ERR-MFA-013):** The license cannot be checked right now; retryable.

### POST /api/v1/auth/mfa/fido2/register/complete
Accepts WebAuthn attestation response. Returns `factor_id`, `status`.

### DELETE /api/v1/auth/mfa/factors/{factor_id}
Revokes an MFA factor. Requires re-authentication.

## 11.4 Device APIs

### GET /api/v1/auth/devices
Lists registered devices with trust status, last seen, registration IP.

### PATCH /api/v1/auth/devices/{device_id}
Updates device name or trust status.

### DELETE /api/v1/auth/devices/{device_id}
Revokes device and all associated sessions. Returns the standard success response with `data` `{}`.

## 11.5 Password APIs

### POST /api/v1/auth/password/change
**Request:** `{ "current_password": "...", "new_password": "..." }`
**Response 200:** Standard success response with `data` `{}`.
**Response 200 (code: ERR-PWD-010):** Current password incorrect.
**Response 200 (code: ERR-PWD-001..009):** New password violates policy.

### POST /api/v1/auth/password/forgot
**Request:** `{ "company_code": "ACME01", "username": "john.smith" }`
**Response:** Always 200 with the standard success response and `data` `{}` — including when `company_code` is unknown (prevents account enumeration). The generic message is in `detail`.

### POST /api/v1/auth/admin/password/forgot
**Request:** `{ "username": "rina.bank" }`. A body containing `company_code` is rejected with 400, as on `/auth/admin/login`.
**Response:** Same as `/auth/password/forgot`, whether or not the account exists.

**Caller verification:** Accepts only the `bank-admin-bff` client credentials verified by Kong (§10.5.4).

### POST /api/v1/auth/password/reset
**Request:** `{ "reset_token": "...", "new_password": "..." }`
**Response 200:** Standard success response with `data` `{}`.
**Response 200 (code: ERR-PWD-011/012/013):** Reset token invalid (including when its realm does not match the caller), already used, or expired.
**Response 200 (code: ERR-PWD-001..009):** New password violates policy.

## 11.6 Session APIs

### GET /api/v1/auth/sessions
Lists active sessions with device name, timestamps, IP, AAL.

### DELETE /api/v1/auth/sessions/{session_id}
Revokes specific session (cannot revoke current session via this endpoint).

Force logout by Bank Administrators is in §11.8.

## 11.7 Client Credentials APIs

### POST /api/v1/auth/oauth/token
Only through the public API Gateway (FR-TOKEN-008).
**Header:** `Authorization: Basic <client_id:client_secret>`
**Request:** `{ "grant_type": "client_credentials" }`
**Response 200:** `data` contains `access_token`, `token_type` (`Bearer`), `expires_in`, `scope` (the standard OAuth field; holds the token's `roles`, space-separated).
**Response 200 (code: ERR-CLIENT-001):** Unknown client, inactive client, or wrong secret (not distinguished).
**Response 200 (code: ERR-CLIENT-002):** Source IP not in the allowed list.

### POST /api/v1/auth/clients/{client_id}/secret
From the Corporate Portal BFF, by a corporate admin of the owning corporate; the token must be AAL2.
**Request:** `{}`
**Response 200:** `data` contains `client_id`, `client_secret` (this one time only), `issued_at`, and `previous_secret_expires_at` (on rotation).
**Response 200 (code: ERR-CLIENT-003):** Client not found in the caller's corporate or not active.
**Response 200 (code: ERR-CLIENT-004):** MFA (AAL2) required.
**Response 200 (code: ERR-CLIENT-005):** Not authorized (denied by Authority).

## 11.8 Account Security APIs (Bank Administrator)

Every path is prefixed with `/api/v1/auth/admin/users/{identity_id}` and only accepts tokens with the Bank Administration Portal `aud`. The rules are in FR-LOGIN-008.

| Method and path | Purpose | Permission | Specific errors |
|---|---|---|---|
| `GET /security` | Account security status | `auth.admin.read` | `ERR-ADM-001` |
| `DELETE /sessions` | Force logout. Required query: `reason` | `auth.session.revoke` | `ERR-ADM-001`, `ERR-ADM-003`, `ERR-ADM-004` |
| `POST /force-password-change` | Requires a password change at next login. Body: `reason` | `auth.password.force_change` | `ERR-ADM-001`, `ERR-ADM-003`, `ERR-ADM-004` |
| `POST /unlock` | Unlocks the account. Body: `reason` | `auth.account.unlock` | `ERR-ADM-001`, `ERR-ADM-003..006` |

`ERR-ADM-002`, `ERR-ADM-007`, and `ERR-REQUEST-*` apply to all of them. Every code uses HTTP 200.

| Code | Meaning |
|---|---|
| `ERR-ADM-001` | The user does not exist, has no credential yet, or is an API client |
| `ERR-ADM-002` | Not authorized |
| `ERR-ADM-003` | MFA (AAL2) required |
| `ERR-ADM-004` | Cannot be done on one's own account |
| `ERR-ADM-005` | The account is not currently locked |
| `ERR-ADM-006` | Unlock limit exceeded; `data.retry_after` in seconds |
| `ERR-ADM-007` | The permission or user check is unavailable; try again |

### GET /api/v1/auth/admin/users/{identity_id}/security
**Response 200 (`data`):**
```json
{
  "identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001",
  "lockout_type": "PERMANENT",
  "locked_at": "2027-01-02T02:10:00Z",
  "locked_until": "",
  "password_expires_at": "2027-04-01T00:00:00Z",
  "force_password_change": "false",
  "mfa_factor_types": ["TOTP"],
  "active_session_count": "0"
}
```
`lockout_type` is `TEMPORARY`, `PERMANENT`, or an empty string when not locked.

### DELETE /api/v1/auth/admin/users/{identity_id}/sessions
`reason` is sent as a query so it does not depend on a `DELETE` body. Its value is not written to the Kong or service access logs.
**Response 200:** `data` contains `revoked_session_count`.

### POST /api/v1/auth/admin/users/{identity_id}/force-password-change
**Request:** `{ "reason": "Requested by the security unit" }`
**Response 200:** `data` contains `force_password_change` (`"true"`).

### POST /api/v1/auth/admin/users/{identity_id}/unlock
**Request:** `{ "reason": "The user contacted the call center" }`
**Response 200:** `data` contains `previous_lockout_type`.

---

# 12. Database Design

## 12.1 Design Principles

- Normalized relational schema (3NF minimum)
- No sensitive data in plaintext (passwords, OTP secrets, token values are hashed or encrypted)
- Hard delete with audit trail (no soft delete on security-sensitive tables)
- UUIDs as primary keys (prevents enumeration)
- Foreign keys enforce referential integrity

## 12.2 Table Definitions

### credentials

```sql
CREATE TABLE credentials (
    id                    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identity_id           UUID NOT NULL UNIQUE,
    password_hash         VARCHAR(255) NOT NULL,
    password_salt         VARCHAR(64) NOT NULL,
    password_algorithm    VARCHAR(32) NOT NULL DEFAULT 'argon2id',
    password_version      INT NOT NULL DEFAULT 1,
    password_created_at   TIMESTAMPTZ NOT NULL,
    password_expires_at   TIMESTAMPTZ,
    force_password_change BOOLEAN NOT NULL DEFAULT FALSE,
    force_password_change_by UUID,           -- admin identity that triggered FR-PWD-007; NULL when the flag is not set
    failed_attempt_count  INT NOT NULL DEFAULT 0,
    last_failed_at        TIMESTAMPTZ,
    lockout_status        VARCHAR(32) NOT NULL DEFAULT 'UNLOCKED',
    locked_at             TIMESTAMPTZ,
    locked_until          TIMESTAMPTZ,
    lockout_history_count INT NOT NULL DEFAULT 0, -- cumulative lifetime; never reset (FR-LOGIN-004)
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at            TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_credentials_identity_id ON credentials(identity_id);
CREATE INDEX idx_credentials_lockout_status ON credentials(lockout_status) WHERE lockout_status != 'UNLOCKED';
```

### password_history

```sql
CREATE TABLE password_history (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    credential_id  UUID NOT NULL REFERENCES credentials(id) ON DELETE CASCADE,
    password_hash  VARCHAR(255) NOT NULL,
    password_salt  VARCHAR(64) NOT NULL,
    algorithm      VARCHAR(32) NOT NULL,
    password_version INT NOT NULL DEFAULT 1,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_password_history_credential ON password_history(credential_id, created_at DESC);
```

### mfa_factors

```sql
CREATE TABLE mfa_factors (
    id                        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identity_id               UUID NOT NULL,
    factor_type               VARCHAR(32) NOT NULL,
    status                    VARCHAR(32) NOT NULL DEFAULT 'PENDING',
    display_name              VARCHAR(128),
    totp_secret_encrypted     VARCHAR(512),
    totp_algorithm            VARCHAR(16) DEFAULT 'SHA1',
    totp_digits               INT DEFAULT 6,
    totp_period               INT DEFAULT 30,
    phone_number_masked       VARCHAR(32),
    fido2_credential_id       BYTEA,
    fido2_public_key          BYTEA,
    fido2_aaguid              UUID,
    fido2_counter             BIGINT DEFAULT 0,
    fido2_user_present        BOOLEAN,
    fido2_user_verified       BOOLEAN,
    fido2_attestation_type    VARCHAR(64),
    enrolled_at               TIMESTAMPTZ,
    last_used_at              TIMESTAMPTZ,
    last_failed_at            TIMESTAMPTZ,
    failed_count              INT NOT NULL DEFAULT 0,
    created_at                TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at                TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_mfa_factors_identity ON mfa_factors(identity_id, status);
CREATE UNIQUE INDEX idx_mfa_fido2_credential ON mfa_factors(fido2_credential_id) WHERE fido2_credential_id IS NOT NULL;
```

### mfa_recovery_codes

```sql
CREATE TABLE mfa_recovery_codes (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    factor_id   UUID NOT NULL REFERENCES mfa_factors(id) ON DELETE CASCADE,
    code_hash   VARCHAR(255) NOT NULL,
    is_used     BOOLEAN NOT NULL DEFAULT FALSE,
    used_at     TIMESTAMPTZ,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_mfa_recovery_codes_factor ON mfa_recovery_codes(factor_id, is_used);
```

### mfa_pending_otps

```sql
CREATE TABLE mfa_pending_otps (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identity_id   UUID NOT NULL,
    factor_id     UUID REFERENCES mfa_factors(id),
    otp_hash      VARCHAR(255) NOT NULL,
    purpose       VARCHAR(32) NOT NULL,
    is_used       BOOLEAN NOT NULL DEFAULT FALSE,
    expires_at    TIMESTAMPTZ NOT NULL,
    attempt_count INT NOT NULL DEFAULT 0,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_mfa_otps_identity_purpose ON mfa_pending_otps(identity_id, purpose, is_used, expires_at);
```

### authentication_sessions

```sql
CREATE TABLE authentication_sessions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identity_id         UUID NOT NULL,
    device_id           UUID REFERENCES registered_devices(id),
    status              VARCHAR(32) NOT NULL DEFAULT 'ACTIVE',
    aal                 VARCHAR(8) NOT NULL DEFAULT 'AAL1',
    mfa_factors_used    JSONB,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_activity_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    idle_timeout_secs   INT NOT NULL DEFAULT 900,
    absolute_expires_at TIMESTAMPTZ NOT NULL,
    current_at_jti      VARCHAR(64),          -- jti of the latest Access Token issued for this session; updated on login & refresh
    current_at_expires_at TIMESTAMPTZ,        -- exp of that Access Token; sets the revocation-list entry TTL
    revoked_at          TIMESTAMPTZ,
    revoke_reason       VARCHAR(64),
    creation_ip         INET NOT NULL,
    creation_user_agent TEXT
);
CREATE INDEX idx_sessions_identity_status ON authentication_sessions(identity_id, status) WHERE status = 'ACTIVE';
CREATE INDEX idx_sessions_device ON authentication_sessions(device_id) WHERE device_id IS NOT NULL;
CREATE INDEX idx_sessions_expires ON authentication_sessions(absolute_expires_at) WHERE status = 'ACTIVE';
CREATE INDEX idx_sessions_idle ON authentication_sessions(last_activity_at) WHERE status = 'ACTIVE';
```

### refresh_token_families

```sql
CREATE TABLE refresh_token_families (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id   UUID NOT NULL REFERENCES authentication_sessions(id),
    identity_id  UUID NOT NULL,
    status       VARCHAR(32) NOT NULL DEFAULT 'ACTIVE',
    revoked_at   TIMESTAMPTZ,
    revoke_reason VARCHAR(64),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_rtf_session ON refresh_token_families(session_id);
CREATE INDEX idx_rtf_identity_status ON refresh_token_families(identity_id, status);
```

### refresh_tokens

```sql
CREATE TABLE refresh_tokens (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    family_id   UUID NOT NULL REFERENCES refresh_token_families(id) ON DELETE CASCADE,
    token_hash  VARCHAR(64) NOT NULL UNIQUE,
    status      VARCHAR(32) NOT NULL DEFAULT 'ACTIVE',
    client_id   VARCHAR(128) NOT NULL,
    issued_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at  TIMESTAMPTZ NOT NULL,
    used_at     TIMESTAMPTZ,
    revoked_at  TIMESTAMPTZ,
    issuer_ip   INET
);
CREATE INDEX idx_refresh_tokens_hash ON refresh_tokens(token_hash);
CREATE INDEX idx_refresh_tokens_family ON refresh_tokens(family_id);
CREATE INDEX idx_refresh_tokens_expires ON refresh_tokens(expires_at) WHERE status = 'ACTIVE';
```

### registered_devices

```sql
CREATE TABLE registered_devices (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identity_id         UUID NOT NULL,
    fingerprint_hash    VARCHAR(64) NOT NULL,
    fingerprint_version INT NOT NULL DEFAULT 1,
    display_name        VARCHAR(128),
    user_agent          TEXT,
    trust_status        VARCHAR(32) NOT NULL DEFAULT 'REGISTERED',
    trust_expires_at    TIMESTAMPTZ,
    registered_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_seen_at        TIMESTAMPTZ,
    registration_ip     INET,
    revoked_at          TIMESTAMPTZ
);
CREATE INDEX idx_devices_identity ON registered_devices(identity_id, trust_status);
CREATE UNIQUE INDEX idx_devices_fingerprint ON registered_devices(identity_id, fingerprint_hash) WHERE trust_status != 'REVOKED';
```

### login_attempts

```sql
CREATE TABLE login_attempts (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identity_id         UUID,
    company_code_used   VARCHAR(64),
    username_used       VARCHAR(256) NOT NULL,
    outcome             VARCHAR(32) NOT NULL,
    failure_reason      VARCHAR(64),
    session_id          UUID REFERENCES authentication_sessions(id),
    device_id           UUID REFERENCES registered_devices(id),
    ip_address          INET NOT NULL,
    user_agent          TEXT,
    device_fingerprint  VARCHAR(64),
    attempted_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    mfa_factor_type     VARCHAR(32)
) PARTITION BY RANGE (attempted_at);

CREATE INDEX idx_login_attempts_identity ON login_attempts(identity_id, attempted_at DESC);
CREATE INDEX idx_login_attempts_company ON login_attempts(company_code_used, attempted_at DESC);
CREATE INDEX idx_login_attempts_ip ON login_attempts(ip_address, attempted_at DESC);
CREATE INDEX idx_login_attempts_outcome ON login_attempts(outcome, attempted_at DESC);
```

### password_reset_tokens

```sql
CREATE TABLE password_reset_tokens (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identity_id   UUID NOT NULL,
    realm         VARCHAR(16) NOT NULL,      -- CORPORATE / BANK
    token_hash    VARCHAR(64) NOT NULL UNIQUE,
    is_used       BOOLEAN NOT NULL DEFAULT FALSE,
    expires_at    TIMESTAMPTZ NOT NULL,
    used_at       TIMESTAMPTZ,
    requested_ip  INET,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_reset_tokens_hash ON password_reset_tokens(token_hash) WHERE NOT is_used;
CREATE INDEX idx_reset_tokens_expires ON password_reset_tokens(expires_at) WHERE NOT is_used;
```

### outbox

The schema follows §9.1 of the Platform Conventions. The `key` column is set to `identity_id` (§10.4). The `processed_events` inbox table follows `kingler`.

## 12.3 Entity-Relationship Summary

```
credentials (1) ─────────── (N) password_history
credentials (1) ─────────── (N) password_reset_tokens
mfa_factors (1) ─────────── (N) mfa_recovery_codes
mfa_factors (1) ─────────── (N) mfa_pending_otps
identity_id ─────────────── (N) mfa_factors
authentication_sessions (1) ─ (N) refresh_token_families
refresh_token_families (1) ── (N) refresh_tokens
registered_devices (1) ────── (N) authentication_sessions
authentication_sessions (1) ─ (N) login_attempts
```

---

# 13. Domain Events

The envelope follows §9.5 of the Platform Conventions, with `event_type` prefixed `auth.` and `source_service` set to `authentication-module`.

## 13.1 LoginSucceeded

**Business Meaning:** Principal successfully proved identity. All configured verification steps completed. Trigger for session creation and token issuance.
**Producer:** CredentialAggregate
**Consumers:** Audit, Fraud/Risk, Notification (new device alert)

```json
{
  "identity_id": "identity_01H9XZ...",
  "company_code": "ACME01",
  "session_id": "sess_01H9XZ...",
  "device_id": "dev_xyz789...",
  "is_new_device": false,
  "ip_address": "203.0.113.42",
  "user_agent": "Mozilla/5.0...",
  "aal": "AAL2",
  "mfa_factors_used": ["TOTP"],
  "occurred_at": "2026-06-30T09:00:00Z"
}
```

## 13.2 LoginFailed

**Business Meaning:** Login attempt did not succeed. Drives lockout policy, fraud detection, and security alerting.
**Producer:** CredentialAggregate
**Consumers:** Audit, Fraud/Risk

```json
{
  "identity_id": "identity_01H9XZ...",
  "company_code": "ACME01",
  "failure_reason": "INVALID_CREDENTIALS",
  "failed_attempt_count": 3,
  "ip_address": "203.0.113.42",
  "user_agent": "Mozilla/5.0...",
  "device_fingerprint": "fp_hash_abc...",
  "occurred_at": "2026-06-30T09:00:00Z"
}
```

`identity_id` is null when identifier resolution fails; `company_code` is still populated as submitted so the Fraud Context can detect cross-corporate sweeping.

Failure reasons: `INVALID_CREDENTIALS`, `ACCOUNT_LOCKED`, `ACCOUNT_NOT_FOUND`, `UNKNOWN_COMPANY_CODE`, `INVALID_MFA_CODE`, `MFA_SESSION_EXPIRED`, `ACCOUNT_INACTIVE`

`UNKNOWN_COMPANY_CODE` is internal: it is recorded in events and audit, but never reflected in the API response (see FR-LOGIN-003).

## 13.3 AccountLocked

**Business Meaning:** Identity's credential locked due to policy violation. Principal can no longer authenticate.
**Producer:** CredentialAggregate
**Consumers:** Audit, Fraud/Risk, Notification

```json
{
  "identity_id": "identity_01H9XZ...",
  "lockout_type": "TEMPORARY",
  "locked_until": "2026-06-30T09:30:00Z",
  "trigger_ip": "203.0.113.42",
  "failed_attempt_count": 5,
  "occurred_at": "2026-06-30T09:00:00Z"
}
```

`lockout_type` values: `TEMPORARY`, `PERMANENT` (`locked_until` is null). This is the public event contract; internally the domain uses `lockout_status` (`LOCKED_TEMPORARY`/`LOCKED_PERMANENT`), and the mapping `LOCKED_TEMPORARY → TEMPORARY`, `LOCKED_PERMANENT → PERMANENT` happens when the event is serialized to the outbox — not inside the domain.

## 13.4 SessionCreated

**Business Meaning:** New verified authentication session established.
**Producer:** AuthenticationSession aggregate
**Consumers:** Audit

```json
{
  "session_id": "sess_01H9XZ...",
  "identity_id": "identity_01H9XZ...",
  "device_id": "dev_xyz789...",
  "aal": "AAL2",
  "ip_address": "203.0.113.42",
  "idle_timeout_secs": 900,
  "absolute_expires_at": "2026-06-30T17:00:00Z",
  "occurred_at": "2026-06-30T09:00:00Z"
}
```

## 13.5 SessionRevoked

**Business Meaning:** Active session deliberately terminated. All associated tokens are invalid.
**Producer:** AuthenticationSession aggregate
**Consumers:** Audit, downstream services (revocation propagation)

```json
{
  "session_id": "sess_01H9XZ...",
  "identity_id": "identity_01H9XZ...",
  "revoke_reason": "USER_LOGOUT",
  "revoked_by": "identity_01H9XZ...",
  "occurred_at": "2026-06-30T10:00:00Z"
}
```

Revoke reasons: `USER_LOGOUT`, `ADMIN_FORCE_LOGOUT`, `PASSWORD_CHANGED`, `PASSWORD_RESET`, `DEVICE_REVOKED`, `SECURITY_EVENT`, `SESSION_EXPIRED_IDLE`, `SESSION_EXPIRED_ABSOLUTE`, `IDENTITY_SUSPENDED`, `IDENTITY_DEACTIVATED`, `CORPORATE_SUSPENDED`

## 13.6 PasswordChanged

**Business Meaning:** User successfully changed their password. Other sessions potentially compromised and revoked.
**Producer:** CredentialAggregate
**Consumers:** Audit, Notification

```json
{
  "identity_id": "identity_01H9XZ...",
  "changed_by": "identity_01H9XZ...",
  "change_type": "FORCED",
  "force_reason": "ADMIN_RESET",
  "forced_by": "identity_admin01...",
  "sessions_revoked_count": 3,
  "occurred_at": "2026-06-30T10:00:00Z"
}
```

Change types: `USER_INITIATED` (voluntary change), `FORCED` (when `force_password_change` is set because of `AdminInitiatedPasswordReset`, or the password has expired).

| Field | Present when | Value |
|---|---|---|
| `force_reason` | `change_type = FORCED` | `ADMIN_RESET` (`force_password_change` flag set, FR-PWD-007) or `PASSWORD_EXPIRED` (`password_expires_at` has passed), or `INITIAL` (initial password, FR-PWD-008). If `ADMIN_RESET` and `PASSWORD_EXPIRED` apply at once, `ADMIN_RESET` is used. |
| `forced_by` | `force_reason = ADMIN_RESET` | The triggering admin identity, taken from `force_password_change_by`; equals `initiated_by` on `AdminInitiatedPasswordReset` (§13.16) |

For `USER_INITIATED`, both fields are omitted. `changed_by` remains the identity that actually set the new password.

## 13.7 PasswordResetRequested

**Business Meaning:** Password reset flow initiated; the reset link is sent through `SendSecureMessage` (FR-PWD-004), not through this event.
**Producer:** CredentialAggregate
**Consumers:** Audit, Fraud/Risk

**Note:** Neither the raw reset token nor the link is ever in the event payload. `reset_token_id` is only for audit correlation; `notification_channel` records the channel used by `SendSecureMessage`.

```json
{
  "identity_id": "identity_01H9XZ...",
  "reset_token_id": "token_abc...",
  "expires_at": "2026-06-30T11:00:00Z",
  "request_ip": "203.0.113.42",
  "notification_channel": "EMAIL",
  "occurred_at": "2026-06-30T10:00:00Z"
}
```

## 13.8 PasswordResetCompleted

**Business Meaning:** Password successfully reset via self-service flow. All sessions revoked.
**Producer:** CredentialAggregate
**Consumers:** Audit, Notification

## 13.9 MFAEnabled / MFADisabled

**Business Meaning:** MFA activated or deactivated. Security posture change.
**Producer:** MFAFactor aggregate
**Consumers:** Audit, Notification

```json
{
  "identity_id": "identity_01H9XZ...",
  "factor_id": "factor_abc123...",
  "factor_type": "TOTP",
  "action": "ENABLED",
  "performed_by": "identity_01H9XZ...",
  "occurred_at": "2026-06-30T09:00:00Z"
}
```

## 13.10 DeviceRegistered

**Business Meaning:** New device registered to an identity. May indicate new access from unfamiliar device.
**Producer:** RegisteredDevice aggregate
**Consumers:** Audit, Notification (security alert), Fraud/Risk

```json
{
  "device_id": "dev_xyz789...",
  "identity_id": "identity_01H9XZ...",
  "display_name": "Chrome on Windows",
  "registration_ip": "203.0.113.42",
  "user_agent": "Mozilla/5.0...",
  "was_automatic": true,
  "occurred_at": "2026-06-30T09:00:00Z"
}
```

## 13.11 DeviceRevoked

**Business Meaning:** Device removed. All sessions from this device immediately invalid.
**Producer:** RegisteredDevice aggregate
**Consumers:** Audit, Notification

## 13.12 RefreshTokenIssued

**Business Meaning:** New Refresh Token issued. First token in a new family (on login).
**Producer:** RefreshTokenFamily aggregate
**Consumers:** Audit

## 13.13 RefreshTokenRotated

**Business Meaning:** Refresh Token exchanged for new one via rotation. Previous token consumed.
**Producer:** RefreshTokenFamily aggregate
**Consumers:** Audit

## 13.14 RefreshTokenFamilyCompromised

**Business Meaning:** A USED Refresh Token was submitted again — indicates likely token theft. Entire family and associated session immediately revoked. **Security-critical event.**
**Producer:** RefreshTokenFamily aggregate
**Consumers:** Audit (priority), Fraud/Risk, Notification (immediate user alert)

```json
{
  "family_id": "rtf_xyz...",
  "session_id": "sess_01H9XZ...",
  "identity_id": "identity_01H9XZ...",
  "reused_token_id": "rt_abc123...",
  "suspicious_ip": "198.51.100.42",
  "tokens_revoked_count": 4,
  "occurred_at": "2026-06-30T11:00:00Z"
}
```

## 13.15 AccountUnlocked

**Business Meaning:** An identity's credential lockout has been lifted — either automatically because a Temporary Lockout expired, or by an administrator (`UnlockAccount` command). The principal can authenticate again.
**Producer:** CredentialAggregate
**Consumers:** Audit, Fraud/Risk, Notification

```json
{
  "identity_id": "identity_01H9XZ...",
  "unlocked_by": "identity_admin01...",
  "unlock_source": "ADMIN",
  "reason": "The user contacted the call center",
  "approval_reference": null,
  "previous_lockout_type": "PERMANENT",
  "occurred_at": "2026-06-30T12:00:00Z"
}
```

`unlock_source` is `AUTOMATIC`, `ADMIN`, or `EMERGENCY` (FR-LOGIN-008). `unlocked_by` is null for automatic and emergency unlocks; `reason` is null for automatic unlocks; `approval_reference` is set only for emergency unlocks. Notification tells the user only for `ADMIN` and `EMERGENCY`. For automatic unlocks, `occurred_at` is the `locked_until` value (the moment the lock actually ended), not the time it was detected. `lockout_history_count` is not changed by an unlock. `previous_lockout_type` uses the same values and mapping as `lockout_type` in AccountLocked (§13.3).

## 13.16 AdminInitiatedPasswordReset

**Business Meaning:** An administrator requires an identity to change its password at next login (FR-PWD-007). The current password is not yet invalidated.
**Producer:** CredentialAggregate
**Consumers:** Audit, Notification

```json
{
  "identity_id": "identity_01H9XZ...",
  "initiated_by": "identity_admin01...",
  "reason": "Requested by the security unit",
  "occurred_at": "2026-06-30T12:00:00Z"
}
```

## 13.17 InitialCredentialIssued

**Business Meaning:** An initial password was generated and sent for a new identity (FR-PWD-008).
**Producer:** CredentialAggregate
**Consumers:** Audit

```json
{
  "identity_id": "identity_01H9XZ...",
  "expires_at": "2026-12-24T10:00:00Z",
  "delivery_status": "SENT",
  "occurred_at": "2026-12-21T10:00:00Z"
}
```

## 13.18 ClientSecretIssued / ClientSecretRotated

**Business Meaning:** An API client `client_secret` was issued or rotated (FR-TOKEN-008).
**Producer:** Client Credential
**Consumers:** Audit, Fraud/Risk

```json
{
  "client_identity_id": "identity_01JA...",
  "client_id": "cli_8f3k...",
  "corporate_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "issued_by": "identity_01H7...",
  "previous_secret_expires_at": "2026-12-22T10:00:00Z",
  "occurred_at": "2026-12-21T10:00:00Z"
}
```

## 13.19 Events Consumed from Identity

See FR-SESSION-007. Envelope and payloads follow Identity PRD §13. Session revoke reasons gain `IDENTITY_SUSPENDED`, `IDENTITY_DEACTIVATED`, `CORPORATE_SUSPENDED` (§13.5). `force_reason` gains `INITIAL` (§13.6).

## 13.20 AdminForceLogout

**Business Meaning:** A Bank Administrator ended all sessions of one identity (FR-LOGIN-008). Emitted once per action, alongside `SessionRevoked` for each session. Not emitted when there is no active session.
**Producer:** AuthenticationSession
**Consumers:** Audit, Notification

```json
{
  "identity_id": "identity_01H9XZ...",
  "initiated_by": "identity_admin01...",
  "reason": "The user lost a device",
  "revoked_session_count": 2,
  "occurred_at": "2027-01-02T03:00:00Z"
}
```

---

# 14. State Machines

## 14.1 Login Lifecycle

```mermaid
stateDiagram-v2
    [*] --> CredentialSubmitted : User submits credentials
    CredentialSubmitted --> VerifyingCredentials : System processes

    VerifyingCredentials --> MFAChallengeIssued : Credentials valid & MFA required
    VerifyingCredentials --> AuthenticationComplete : Credentials valid & MFA not required
    VerifyingCredentials --> CredentialFailed : Credentials invalid

    MFAChallengeIssued --> VerifyingMFA : User submits MFA code
    MFAChallengeIssued --> MFASessionExpired : Challenge window elapsed (10 min)

    VerifyingMFA --> AuthenticationComplete : MFA code valid
    VerifyingCredentials --> SetupRequired : Credentials valid & account not ready
    VerifyingMFA --> SetupRequired : MFA code valid & password change required
    SetupRequired --> SetupRequired : One step completed
    SetupRequired --> AuthenticationComplete : All steps completed
    SetupRequired --> SetupExpired : 30 minutes elapsed
    SetupExpired --> [*] : setup_token discarded; user logs in again
    VerifyingMFA --> MFAFailed : MFA code invalid
    VerifyingMFA --> MFASessionExpired : Challenge window elapsed

    CredentialFailed --> CredentialSubmitted : User retries (below threshold)
    CredentialFailed --> AccountLocked : Threshold exceeded

    MFAFailed --> MFAChallengeIssued : User retries (below threshold)
    MFAFailed --> AccountLocked : Threshold exceeded

    MFASessionExpired --> [*] : Session discarded; user must restart
    AuthenticationComplete --> [*] : Access token & session issued
    AccountLocked --> [*] : User notified; lockout timer starts
```

## 14.2 Session Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active : Login succeeded; session created

    Active --> Active : Activity detected (idle timer reset)
    Active --> IdleExpired : No activity for idle_timeout duration
    Active --> AbsoluteExpired : absolute_expires_at reached
    Active --> Revoked : User logout
    Active --> Revoked : Admin force logout
    Active --> Revoked : Password changed
    Active --> Revoked : Device revoked
    Active --> Revoked : Security event triggered

    IdleExpired --> [*] : Session archived; tokens invalidated
    AbsoluteExpired --> [*] : Session archived; tokens invalidated
    Revoked --> [*] : Session archived; tokens invalidated
```

## 14.3 Token Lifecycle

```mermaid
stateDiagram-v2
    [*] --> AccessTokenActive : Login or refresh; AT issued
    [*] --> RefreshTokenActive : Login; RT issued

    AccessTokenActive --> AccessTokenExpired : exp claim reached (15 min)
    AccessTokenActive --> AccessTokenRevoked : Explicit revocation

    AccessTokenExpired --> [*] : JTI removed from revocation list
    AccessTokenRevoked --> [*] : JTI expires from revocation list

    RefreshTokenActive --> RefreshTokenUsed : Submitted for rotation
    RefreshTokenUsed --> [*] : New RT issued; old marked USED

    RefreshTokenActive --> RefreshTokenRevoked : Session revoked
    RefreshTokenActive --> RefreshTokenExpired : TTL elapsed

    RefreshTokenUsed --> FamilyCompromised : Same RT submitted again (reuse detected)
    FamilyCompromised --> [*] : All family tokens revoked; session revoked; alert emitted
```

## 14.4 Password Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active : Password created/reset

    Active --> ExpiryWarning : Days until expiry <= 14
    ExpiryWarning --> ExpiryWarning : Daily reminders sent
    ExpiryWarning --> Active : User changes password before expiry

    Active --> Expired : password_expires_at reached
    ExpiryWarning --> Expired : password_expires_at reached
    Expired --> Active : User completes forced password change

    Active --> Active : User voluntarily changes password
    Active --> ResetRequested : Forgot password flow initiated
    Expired --> ResetRequested : Forgot password flow initiated
    ResetRequested --> Active : Reset token used successfully
    ResetRequested --> Active : Token expires & password still valid
    ResetRequested --> Expired : Token expires & password_expires_at already passed

    Active --> LockedOut : Credential lockout triggered
    LockedOut --> Active : Lockout lifted (auto or admin)
```

## 14.5 MFA Enrollment Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Pending : Enrollment initiated

    Pending --> Active : Verification code confirmed
    Pending --> Abandoned : Enrollment window expired (5 min)

    Active --> Disabled : User or admin disables factor
    Active --> Revoked : User or admin removes factor
    Disabled --> Active : Re-enabled

    Abandoned --> [*] : Pending enrollment discarded
    Revoked --> [*] : Factor permanently removed
```

## 14.6 Device Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Registered : First login from device

    Registered --> Trusted : User marks device as trusted
    Trusted --> Registered : Trust expiry reached (30 days)

    Registered --> Revoked : User or admin revokes device
    Trusted --> Revoked : User or admin revokes device

    Revoked --> [*] : Device record retained for audit
```

---

# 15. Sequence Diagrams

## 15.1 Standard Login (No MFA)

```mermaid
sequenceDiagram
    participant U as User
    participant BFF as Web Portal BFF (Next.js / Laravel)
    participant AS as Auth Service
    participant CR as Credentials DB
    participant ID as Identity Context
    participant SD as Session DB
    participant RD as Redis
    participant KB as Kafka (Outbox)

    U->>BFF: Login {company_code, username, password, device_fp}
    BFF->>AS: POST /auth/login through Kong (BFF client credentials, X-Client-IP)
    AS->>AS: Normalize company_code (realm already determined by the endpoint called + X-Consumer-Username from Kong, not a client_id in the body — see FR-LOGIN-001a)
    AS->>RD: Check rate limit for IP + company_code + username
    RD-->>AS: OK
    AS->>ID: resolveIdentity(company_code, username) via ACL
    alt Not resolved (unknown corporate/user)
        ID-->>AS: NOT_FOUND
        AS->>AS: Run dummy hash verification (constant response time)
        AS->>KB: Publish LoginFailed (outbox, identity_id null)
        AS-->>BFF: 200 (ERR-LOGIN-001)
        BFF-->>U: 200 (ERR-LOGIN-001)
    else Resolved
        ID-->>AS: identity_id
    end
    AS->>CR: Find credential by identity_id
    CR-->>AS: Credential record
    AS->>AS: Verify password hash (Argon2id)
    alt Password invalid
        opt Account not currently locked
            AS->>CR: Increment failed_attempt_count
        end
        AS->>KB: Publish LoginFailed (outbox)
        AS-->>BFF: 200 (ERR-LOGIN-001)
        BFF-->>U: 200 (ERR-LOGIN-001)
    else Password valid but account locked
        AS-->>BFF: 200 (ERR-LOGIN-003, lockout_type, locked_until)
        BFF-->>U: 200 (ERR-LOGIN-003)
    else Password valid
        AS->>AS: Evaluate device fingerprint
        AS->>SD: Create AuthenticationSession
        AS->>SD: Create RefreshTokenFamily + RefreshToken
        AS->>AS: Sign Access Token (JWT, HS256 Phase 1 / RS256 Phase 2)
        AS->>KB: Publish LoginSucceeded + SessionCreated + RefreshTokenIssued (outbox)
        AS-->>BFF: 200 {access_token, refresh_token, session_id}
        BFF->>BFF: Create BFF session (new session ID, tokens kept in Redis)
        BFF-->>U: 200 OK + Set-Cookie session ID (no tokens)
    end
```

**Note:** The diagram shows the web portals. The browser calls its portal BFF, which calls the Authentication Service through Kong with its client credentials (FR-LOGIN-001a). The diagram omits Kong for brevity. The Corporate Portal uses `/auth/login`; the Bank Administration Portal uses `/auth/admin/login` without `company_code`, and MFA is always required there (§15.2). Mobile Approval calls `/auth/mobile/login` through the API Gateway and receives the tokens itself.

## 15.2 Login with MFA (TOTP)

```mermaid
sequenceDiagram
    participant U as User
    participant BFF as Web Portal BFF (Next.js / Laravel)
    participant AS as Auth Service
    participant CR as Credentials DB
    participant MFA as MFA Store
    participant RD as Redis
    participant KB as Kafka

    U->>BFF: Login {company_code, username, password}
    BFF->>AS: POST /auth/login through Kong (BFF client credentials, X-Client-IP)
    AS->>AS: Resolve (company_code, username) -> identity_id via ACL
    AS->>CR: Verify password
    CR-->>AS: Valid
    AS->>MFA: Check active MFA factors
    MFA-->>AS: TOTP factor active
    AS->>RD: Store MFA session state + client identity (TTL=10min)
    AS-->>BFF: 200 {MFA_REQUIRED, mfa_session_token}
    BFF-->>U: Prompt for TOTP code

    U->>BFF: MFA {mfa_session_token, TOTP, code}
    BFF->>AS: POST /auth/mfa/verify through Kong (BFF client credentials, X-Client-IP)
    AS->>RD: Retrieve MFA session state
    RD-->>AS: Valid (identity_id, factor_id, client)
    AS->>AS: Match calling client with MFA session client (mismatch: ERR-LOGIN-004)
    AS->>MFA: Get TOTP factor secret
    MFA-->>AS: Encrypted secret
    AS->>AS: Decrypt, compute expected TOTP codes (±1 window)
    alt Code invalid
        AS->>RD: Increment MFA failure count
        AS-->>BFF: 200 (ERR-MFA-001)
        BFF-->>U: 200 (ERR-MFA-001)
    else Code valid
        AS->>RD: Delete MFA session state
        AS->>AS: Create Session (AAL2), sign Access Token
        AS->>KB: Publish LoginSucceeded (AAL2), SessionCreated
        AS-->>BFF: 200 {access_token, refresh_token, aal: AAL2}
        BFF->>BFF: Create BFF session (new session ID, tokens kept in Redis)
        BFF-->>U: 200 OK + Set-Cookie session ID (no tokens)
    end
```

**Note:** As in §15.1, the diagram shows the web portals. Mobile Approval calls the same MFA endpoint through the API Gateway and receives the tokens itself.

## 15.3 Logout

```mermaid
sequenceDiagram
    participant U as User
    participant BFF as Web Portal BFF (Next.js / Laravel)
    participant AP as API Gateway
    participant AS as Auth Service
    participant SD as Session DB
    participant RD as Redis
    participant KB as Kafka

    U->>BFF: Logout (session cookie)
    BFF->>BFF: Load AT and refresh_token from BFF session
    BFF->>AP: POST /auth/logout {refresh_token} [Bearer AT]
    AP->>AS: Forward (AT validated at gateway)
    AS->>AS: Extract session_id and jti from Access Token
    AS->>SD: Load Session by session_id
    SD-->>AS: Active session
    AS->>SD: Revoke Session (REVOKED, USER_LOGOUT)
    AS->>SD: Revoke all RefreshTokens in family
    AS->>RD: Add jti to revocation list (TTL = remaining AT lifetime)
    AS->>KB: Publish SessionRevoked (outbox)
    AS-->>AP: 200 (00)
    AP-->>BFF: 200 (00)
    BFF->>BFF: Delete BFF session, even if the call above fails
    BFF-->>U: Clear cookie, redirect to login
```

**Note:** The diagram shows the web portals. Logout carries an Access Token, so the BFF calls it through the API Gateway, which verifies the JWT (§16.3). Mobile Approval calls the API Gateway directly with its own tokens and deletes them from secure storage.

## 15.4 Refresh Token Exchange

```mermaid
sequenceDiagram
    participant U as Browser
    participant BFF as Web Portal BFF (Next.js / Laravel)
    participant AS as Auth Service
    participant SD as Session DB
    participant RD as Redis
    participant KB as Kafka

    U->>BFF: Request with session cookie
    BFF->>BFF: Access Token due for refresh: acquire per-session lock, re-read session
    BFF->>AS: POST /auth/token/refresh {refresh_token} through Kong (BFF client credentials, X-Client-IP)
    AS->>AS: Hash submitted token (SHA-256)
    AS->>SD: Find RefreshToken by hash
    SD-->>AS: RefreshToken record
    AS->>AS: Match calling client with token client_id (mismatch: ERR-TOKEN-001)

    alt Token is USED (reuse detected)
        AS->>SD: Mark family as COMPROMISED, revoke all tokens
        AS->>SD: Revoke associated session
        AS->>RD: Flush cached session data
        AS->>KB: Publish RefreshTokenFamilyCompromised (outbox)
        AS-->>BFF: 200 (ERR-TOKEN-003)
        BFF->>BFF: Delete BFF session
        BFF-->>U: Redirect to login
    else Token REVOKED or EXPIRED
        AS-->>BFF: 200 (ERR-TOKEN-002)
        BFF->>BFF: Delete BFF session
        BFF-->>U: Redirect to login
    else Token ACTIVE
        AS->>SD: Validate session is ACTIVE
        AS->>SD: Mark current token as USED
        AS->>SD: Create new RefreshToken in same family
        AS->>SD: Update session last_activity_at
        AS->>AS: Sign new Access Token
        AS->>KB: Publish RefreshTokenRotated (outbox)
        AS-->>BFF: 200 {access_token, refresh_token}
        BFF->>BFF: Update tokens in BFF session, release lock
        BFF-->>U: 200 OK (cookie unchanged)
    end
```

**Note:** The diagram shows the web portals. The refresh trigger follows FR-SESSION-005 and the BFF session rules follow §16.7. Mobile Approval sends `refresh_token` and `client_id` through the API Gateway and stores the new tokens itself (FR-SESSION-006).

## 15.5 Forgot Password

```mermaid
sequenceDiagram
    participant U as User
    participant AP as API Gateway
    participant AS as Auth Service
    participant CR as Credentials DB
    participant ID as Identity Context
    participant KB as Kafka
    participant NF as Notification Context

    U->>AP: POST /auth/password/forgot {company_code, username}
    AP->>AS: Forward request
    AS->>ID: resolveIdentity(company_code, username) via ACL
    alt Identity not found
        AS->>AS: Log attempt, no further action
    else Identity found
        AS->>CR: Generate reset token, store SHA-256(token) with TTL=60min
        AS->>KB: Publish PasswordResetRequested without token (outbox)
        Note over AS,NF: In the background, after the response is returned
        AS->>NF: SendSecureMessage (gRPC, reset link)
        NF->>U: Email with reset link
    end
    AS-->>AP: 200 (always same response)
    AP-->>U: 200 "If that account exists, a reset link has been sent"
```

**Note:** For Bank Administrators, the Laravel BFF calls `/auth/admin/password/forgot {username}` and the identity is looked up with `realm = BANK`. The other steps are the same.

## 15.6 Reset Password

```mermaid
sequenceDiagram
    participant U as User
    participant AP as API Gateway
    participant AS as Auth Service
    participant CR as Credentials DB
    participant SD as Session DB
    participant KB as Kafka

    U->>AP: POST /auth/password/reset {reset_token, new_password}
    AP->>AS: Forward request
    AS->>AS: Hash submitted token (SHA-256)
    AS->>CR: Find reset token by hash
    alt Token invalid/expired/used/realm mismatch
        AS-->>AP: 200 (ERR-PWD-011)
        AP-->>U: 200 (ERR-PWD-011)
    else Token valid
        AS->>AS: Validate new_password (policy + history)
        alt Policy violation
            AS-->>AP: 200 (ERR-PWD-001..009)
            AP-->>U: 200 (ERR-PWD-001..009)
        else Policy OK
            AS->>CR: Update password hash & expiry, clear force_password_change, mark token used, add old to history
            AS->>SD: Revoke all sessions for identity
            AS->>KB: Publish PasswordResetCompleted + SessionRevoked (outbox)
            AS-->>AP: 200 (00)
            AP-->>U: 200 (00)
        end
    end
```

## 15.7 Change Password (Authenticated)

```mermaid
sequenceDiagram
    participant U as User
    participant BFF as Web Portal BFF (Next.js / Laravel)
    participant AP as API Gateway
    participant AS as Auth Service
    participant CR as Credentials DB
    participant SD as Session DB
    participant KB as Kafka

    U->>BFF: Change password {current_password, new_password} (session cookie)
    BFF->>BFF: Load AT from BFF session (refresh first if due, §15.4)
    BFF->>AP: POST /auth/password/change {current_password, new_password} [Bearer AT]
    AP->>AS: Forward (AT validated at gateway)
    AS->>AS: Extract identity_id from AT claims
    AS->>CR: Load credential, verify current_password
    alt Current password invalid
        AS->>CR: Increment failed_attempt_count
        AS-->>AP: 200 (ERR-PWD-010)
        AP-->>BFF: 200 (ERR-PWD-010)
        BFF-->>U: 200 (ERR-PWD-010)
    else Valid
        AS->>AS: Validate new_password (policy + history)
        alt Policy violation
            AS-->>AP: 200 (ERR-PWD-001..009)
            AP-->>BFF: 200 (ERR-PWD-001..009)
            BFF-->>U: 200 (ERR-PWD-001..009)
        else OK
            AS->>CR: Update hash, add old to history
            AS->>SD: Revoke all sessions EXCEPT current
            AS->>KB: Publish PasswordChanged + SessionRevoked (outbox)
            AS-->>AP: 200 (00)
            AP-->>BFF: 200 (00)
            BFF-->>U: 200 (00)
        end
    end
```

**Note:** The diagram shows the web portals. Mobile Approval calls the API Gateway directly with its own Access Token.

## 15.8 Device Registration (Automatic, during login)

```mermaid
sequenceDiagram
    participant AS as Auth Service
    participant DV as Device Store
    participant KB as Kafka
    participant NF as Notification Context

    AS->>AS: Compute device fingerprint from request attributes
    AS->>DV: Find device by (identity_id, fingerprint_hash)
    alt Device found
        AS->>DV: Update last_seen_at
        AS->>AS: Associate session with existing device
    else New device
        AS->>DV: Create RegisteredDevice (REGISTERED)
        AS->>KB: Publish DeviceRegistered (was_automatic=true)
        KB->>NF: DeviceRegistered event consumed
        NF->>U: "New device signed in" security alert
        AS->>AS: Associate session with new device
    end
```

## 15.9 Force Logout (Admin)

```mermaid
sequenceDiagram
    participant A as Admin
    participant AP as API Gateway
    participant AS as Auth Service
    participant ID as Identity
    participant AZ as Authority
    participant SD as Session DB
    participant RD as Redis
    participant KB as Kafka
    participant NF as Notification Context

    A->>AP: DELETE /auth/admin/users/{identity_id}/sessions?reason=... [Bearer Admin AT]
    AP->>AS: Forward with X-Authenticated-User
    AS->>AS: Check aud, AAL2, and not own account
    AS->>ID: ValidateIdentities (gRPC)
    AS->>AZ: CheckPermission auth.session.revoke (gRPC)
    AS->>SD: Load all ACTIVE sessions for identity_id
    loop For each active session
        AS->>SD: Revoke session (ADMIN_FORCE_LOGOUT)
        AS->>SD: Revoke all associated RefreshTokens
        AS->>RD: Add AT jti to revocation list
    end
    AS->>KB: Publish SessionRevoked + AdminForceLogout (outbox)
    KB->>NF: AdminForceLogout consumed
    NF->>Target: "You have been signed out by an administrator"
    AS-->>AP: 200 (00)
    AP-->>A: 200 (00)
```

## 15.10 Account Setup at First Login

```mermaid
sequenceDiagram
    participant U as User
    participant BFF as Web Portal BFF (Next.js / Laravel)
    participant AS as Auth Service
    participant RD as Redis
    participant ID as Identity
    participant KB as Kafka

    U->>BFF: Login with initial password
    BFF->>AS: POST /auth/login or /auth/admin/login
    AS->>RD: Store setup state + client identity (TTL=30 minutes)
    AS-->>BFF: 200 {SETUP_REQUIRED, setup_token, pending_steps}
    U->>BFF: New password
    BFF->>AS: POST /auth/setup/password
    AS->>KB: Publish PasswordChanged (outbox)
    BFF->>AS: POST /auth/setup/phone/send
    AS->>ID: SendPhoneVerification (gRPC)
    ID-->>U: Code through Notification
    U->>BFF: Mobile code
    BFF->>AS: POST /auth/setup/phone/verify
    AS->>ID: VerifyPhone (gRPC)
    ID-->>AS: VERIFIED
    BFF->>AS: POST /auth/setup/mfa/enroll {TOTP}
    AS-->>BFF: otpauth_uri, qr_code_data_url
    U->>BFF: TOTP code
    BFF->>AS: POST /auth/setup/mfa/confirm
    AS-->>BFF: recovery_codes
    BFF->>AS: POST /auth/setup/complete
    AS->>ID: ResolveIdentity (status still ACTIVE)
    AS->>RD: Delete setup state
    AS->>KB: Publish LoginSucceeded (AAL2), SessionCreated (outbox)
    AS-->>BFF: 200 {COMPLETED, access_token, refresh_token}
    BFF-->>U: New session cookie
```

**Note:** Kong is left out for brevity. Mobile Approval runs the same flow directly through the API Gateway, then continues to app-lock onboarding.

---

# 16. Security Design

## 16.1 OAuth 2.0

**Grant Types Supported:**

| Grant Type | Used By | Note |
|---|---|---|
| Resource Owner Password Credentials (ROPC), confidential client | Corporate Portal BFF (`/auth/login`) | Client receives raw password from its own end user, but the calling BFF's identity is verified through its client credentials (FR-LOGIN-001a) rather than a self-declared `client_id` — see BR-013. Phase 1. |
| Resource Owner Password Credentials (ROPC), confidential client | Bank Administration Portal BFF (`/auth/admin/login`) | Same as the Corporate Portal row: the Laravel BFF is verified through its client credentials. MFA is always mandatory for Bank Administrators (BR-003), and the portal is reachable only from the VPN. Phase 1. |
| Resource Owner Password Credentials (ROPC), unauthenticated client | Mobile Approval (`/auth/mobile/login`) | Client receives raw password; calling app identified only by a self-declared `client_id` (no client authentication yet). Phase 1, transitional — candidate for PKCE or app attestation. |
| Authorization Code + PKCE | Mobile (candidate, Phase 2) | Removes the unauthenticated `client_id` gap on Mobile Approval; not needed for the Corporate Portal or the Bank Administration Portal since their BFFs authenticate as confidential clients. |
| Client Credentials | Machine-to-machine API access | System-level clients; no user context |
| Refresh Token | All clients | Token lifetime extension |

**Trade-off:** the BFF-mediated ROPC rows are acceptable long-term — client authentication there is real (confidential client credentials), not merely assumed. The unauthenticated-client ROPC row (Mobile Approval) remains a transitional trade-off, acceptable only because MFA-mandatory and session-policy decisions no longer depend on its self-declared `client_id` (BR-013); it should still be hardened (PKCE or app attestation) rather than left as-is indefinitely.

## 16.2 OpenID Connect (OIDC)

Authentication Module acts as an OpenID Provider (OP). Endpoints:
- ID Token: JWT with identity claims alongside Access Token
- UserInfo: `GET /oidc/userinfo`
- Discovery: `GET /.well-known/openid-configuration`
- JWKS: `GET /.well-known/jwks.json` (Phase 2)

**Why OIDC vs bespoke:** Standards compliance reduces integration friction and enables future SSO federation.

## 16.3 JWT (Access Token)

**Algorithm: HS256 in Phase 1, RS256 (RSASSA-PKCS1-v1_5 with SHA-256) in Phase 2**

**RS256 vs HS256:**
- RS256: private key only in Auth Module; any downstream service verifies with public key only. No shared secret to distribute.
- HS256: requires sharing the signing secret with every verifier. One compromised verifier exposes all tokens.
- **Decision: RS256 mandatory as the end state (Phase 2).**

**Phase 1 exception — HS256:**
To simplify early operations (no keypair, JWKS, or Vault Transit management), Phase 1 uses HS256. This exception is valid only because **the API Gateway is the only JWT verifier**, so the secret is shared with exactly one party outside the Auth Module, not with every downstream service. Conditions that must hold throughout Phase 1:
- Cryptographically random secret of ≥ 32 bytes; must never be committed to a repository or baked into an image.
- No service other than the API Gateway verifies JWTs locally. A new service that needs to do so triggers an accelerated migration to RS256.
- `kid` header mandatory on every token. Verifiers pin the algorithm per `kid` and do not trust the `alg` from the token header (prevents *algorithm confusion* while HS256 and RS256 are active at the same time).

**Migration to RS256 (F-011):** API Gateway configured to accept both the old HS256 `kid` and the new RS256 `kid` → Auth Module switches to RS256 → after ≥ the Access Token lifetime (15 minutes) and Restricted Token lifetime, the HS256 `kid` is removed from the Gateway and the secret destroyed.

**ES256 (ECDSA P-256) is an acceptable alternative** with shorter signatures and equivalent security. RS256 recommended initially for broader library support.

**Token Size:** Minimize claims. Access Tokens carry only role names (`roles`), with no user profile data or detailed permissions. Resource servers use `identity_id` to query more detailed authorization data.

**Limits of the `roles` claim:** a revoked role is still carried by an old Access Token until that token expires (15 minutes at most). `roles` is therefore used only for initial filtering; sensitive actions such as maker-signer must be checked directly with Authority.

## 16.4 Refresh Token Rotation & Reuse Detection

Full rotation on every exchange. Family-based reuse detection: if a USED token is submitted, the entire token family is revoked and an alert is raised. Details in FR-TOKEN-004.

**Trade-off:** Higher DB write frequency. Mitigation: Redis for RT state with async persistence.

## 16.5 PKCE (Proof Key for Code Exchange)

Required for all Authorization Code flows (RFC 7636). `code_challenge = SHA-256(code_verifier)`. Prevents authorization code interception in public clients. PKCE validation logic implemented in Phase 1 to avoid a Phase 2 retrofit.

## 16.6 Secret Management

| Secret Type | Storage | Rotation |
|---|---|---|
| JWT signing HS256 secret (Phase 1) | Secret configuration of the Auth Module + API Gateway (not in repository/image) | Every 90 days or on incident |
| JWT signing private key (Phase 2) | Vault Transit Engine (HSM-backed) | Every 90 days |
| Database credentials | Vault Dynamic Secrets | Every 1 hour |
| TOTP factor secrets | AES-256-GCM (key in Vault) | On demand |
| Client secrets | Vault KV v2 | Per incident |

Vault is cloud-agnostic. Avoids coupling to a specific cloud provider's secrets service.

## 16.7 Secure Cookies

Both web portals use the BFF pattern: the Next.js server for the Corporate Portal and Laravel for the Bank Administration Portal. The browser never receives an Access Token or Refresh Token.

- **Browser:** holds only a cookie containing an opaque, cryptographically random BFF session ID, set as `HttpOnly` + `Secure` + `SameSite=Strict`.
  - `HttpOnly`: prevents JS from reading the session ID
  - `Secure`: HTTPS only
  - `SameSite=Strict`: prevents the cookie from being sent on cross-site requests
- **BFF:** keeps the Access Token and Refresh Token in a server-side session store (Redis), keyed by that session ID. Tokens must not appear in `localStorage`, `sessionStorage`, client component props, or any response to the browser.

**Session rules (both BFFs):**
1. The session cookie is written only when login is complete (after MFA and account setup, when required) and deleted at logout. The `mfa_session_token` and `setup_token` are kept on the server; while waiting, the browser holds only a separate short-lived pre-login cookie with the same attributes. A new session ID is always generated at login. In Next.js, both happen in a Route Handler or Server Action, because a Server Component cannot write cookies during render.
2. Token refresh updates only the session store; the cookie does not change, so a refresh may happen during render.
3. Refresh is serialized per session with a distributed lock, and the session is re-read after the lock is acquired. Otherwise parallel requests could trigger reuse detection (FR-TOKEN-004).
4. The cookie and the stored session never outlive the session's `absolute_expires_at` (FR-SESSION-002).
5. When the API Gateway rejects the Access Token as revoked, or a refresh fails with `code_client: "05"`, the BFF deletes the session and redirects to login. This is how revocation reaches the BFF in Phase 1; push notification follows in F-013.

**Trade-off:** The BFF becomes stateful and its session store becomes a sensitive asset that must be protected. XSS can no longer steal tokens, but it can still send requests from the victim's browser while the page is open, so CSP and output encoding remain mandatory.

## 16.8 CSRF Protection

1. `SameSite=Strict` on cookies (primary defense for modern browsers)
2. Custom header requirement (`X-Requested-With: XMLHttpRequest`) for state-changing API calls
3. Mandatory `state` parameter in OAuth authorization code flow (RFC 6749 §10.12)
4. JSON body endpoints not vulnerable to HTML form-based CSRF (content-type mismatch)

## 16.9 Rate Limiting

| Layer | Limit | Window | Key |
|---|---|---|---|
| API Gateway | 100 requests | 1 minute | IP address |
| Login endpoint | 10 attempts | 5 minutes | IP address |
| Login endpoint | 5 attempts | 15 minutes | Identity + IP |
| Login endpoint | 20 attempts | 15 minutes | `company_code` + IP (username sweeping) |
| OTP resend | 3 sends | 10 minutes | Identity |
| Unlock by admin | 3 actions | 24 hours | Unlocked identity |
| Password reset | 3 requests | 60 minutes | `company_code` + `username` (hashed); the bank realm uses `BANK` + `username` |
| Token introspection | 1000 requests | 1 minute | Resource server client_id |

Redis-backed sliding window counters. Returns `429 Too Many Requests` with `Retry-After` header.

**Tenant isolation:** Every rate-limit and lockout key that includes a user identifier must include `company_code`. Without it, an attacker guessing a common `username` (e.g. `admin`) could lock out same-named accounts across all corporates at once — one tenant could cause a denial of service for other tenants.

**Trusted client IP:** Behind a BFF, the connection IP seen by the Authentication Service belongs to the BFF, not the user. Every "IP" in this document (rate limits, `LoginAttempt`, device and session records, risk signals) therefore means the end user's IP, carried as follows:
1. **Edge:** the ingress in front of each portal discards any `X-Client-IP` and `X-Forwarded-For` received from outside and sets the IP from the actual connection. Kong sets `X-Client-IP` as described in point 5. If a load balancer sits in front, only its configured address ranges are trusted to supply the original IP.
2. **BFF:** takes the user's IP only from its ingress (in Laravel, `TrustProxies` limited to the ingress, never `*`) and sends it to Kong as `X-Client-IP`, containing exactly one IPv4 or IPv6 address. It also forwards the browser's `User-Agent` and `Accept-Language`. Values from the request body or from browser JavaScript are never used.
3. **Authentication Service:** reads the `X-Client-IP` forwarded by Kong (the REST port only accepts Kong, §10.5.4). It never takes the first entry of `X-Forwarded-For`, because the user can forge it.
4. **Missing or invalid header:** the request is rejected with `ERR-SYSTEM-001` and alerted on. There is no fallback to the connection IP, because that would put all portal users under a single limit.
5. **Kong:** how Kong recognizes a BFF depends on the kind of endpoint:
   - **Endpoints without a token** (login, MFA verification, account setup, refresh): the BFF is recognized from its `basic-auth` consumer (§10.5.4). For BFF consumers, Kong forwards `X-Client-IP` and keys the rate limit on it; for anonymous requests, Kong fills it with the connection IP. Web portal logins also pass through Kong, so the 100 requests/minute limit applies in one place.
   - **Endpoints with an Access Token:** the BFF sends no Basic credentials. `X-Client-IP` is trusted only when the token's `aud` is a web portal, because only the BFF server holds that token; otherwise (Mobile Approval, API clients) Kong fills it with the connection IP. The rate limit is counted per user (`identity_id`), not per IP.
   - **Accepted risk:** whoever holds a leaked portal token can forge `X-Client-IP`. The token leak itself is already the bigger incident.
6. **Audit:** the user's IP and the caller's identity (the BFF `client_id`) are logged together.

## 16.10 Device Fingerprinting

**Fingerprint Components:** User-Agent, browser language, timezone offset, screen resolution, color depth, canvas fingerprint hash, IP /24 subnet, platform.

**Algorithm:** Collect attributes → canonicalize → SHA-256 → `fingerprint_hash`. Algorithm is versioned (`fingerprint_version`).

**Privacy:** No raw hardware identifiers stored. Fingerprint is probabilistic for anomaly detection, not absolute tracking.

## 16.11 Risk-Based Authentication

**Risk Signals:**

| Signal | Risk Impact |
|---|---|
| New device fingerprint | Medium |
| Login from new geographic region | Medium |
| IP in malicious blocklist | High |
| Multiple failed attempts before success | High |
| Same IP with multiple failed identities | Critical |

**Risk Score → Action:**

| Score | Action |
|---|---|
| 0–30 (Low) | Allow; no additional verification |
| 31–60 (Medium) | Require MFA step-up |
| 61–80 (High) | Require MFA step-up + notify user |
| 81–100 (Critical) | Block; require out-of-band verification |

Phase 1: static rules. Phase 2: ML-based risk scoring from Fraud Context.

## 16.12 Trust Boundary

- From outside, the only entry points are Kong and the two frontends; backend services do not publish ports to the host (§5.1 of the Platform Conventions)
- Containers on the internal Docker network trust each other, with no encryption or identity verification between services; this risk is accepted because there is no real customer data
- Access Tokens validated on every request — no persistent "logged-in" state at resource servers
- Token introspection available for services needing real-time revocation awareness
- Network policies restrict which services can call Authentication Module
- Admin endpoints require an admin role in the Access Token's `roles` claim, not just network proximity

## 16.13 User Context from the API Gateway (`X-Authenticated-User`)

The `X-Authenticated-User` header contract (fields, trust rules, and propagation between services) follows §6 of the Platform Conventions. Its contents come from this module's Access Token claims (FR-TOKEN-001), including `amr` and `roles`.

## 16.14 Security Decision Summary

| Decision | Choice | Rationale | Trade-off |
|---|---|---|---|
| Token signing | HS256 (Phase 1) → RS256 (Phase 2) | Phase 1: simple operations, single verifier (API Gateway). Phase 2: no shared secret with consumers | Phase 1: secret held by two parties; Phase 2: larger key size than EC |
| Password hashing | Argon2id | Memory-hard; best GPU attack resistance | Higher CPU/memory per verify |
| Refresh Token storage | Server-side (hashed) | Immediate revocability | DB lookup on every refresh |
| Refresh Token rotation | Full rotation with reuse detection | Detects theft | More DB writes |
| Cookie security | HttpOnly + Secure + SameSite=Strict | Eliminates XSS RT theft | Server-side logout required |
| CSRF protection | SameSite + custom header | Lightweight, effective for modern browsers | Legacy browser gap |
| Rate limiting | Redis sliding window | Accurate, low-latency enforcement | Redis availability dependency |
| Secret management | Vault (HSM-backed for signing keys) | Cloud-agnostic, auditable, rotatable | Operational complexity |
| User context for domain services | `X-Authenticated-User` header (JSON) from the API Gateway | No call to Authentication per request; services hold no JWT secret | Header is unsigned, so it relies on Kong being the only entry point (§5.1 of the Platform Conventions) and on dropping client-supplied headers |

---

# 17. Non-Functional Requirements

## 17.1 Performance

| Metric | Target |
|---|---|
| Login endpoint P95 latency | < 500ms at service boundary |
| Login endpoint P99 latency | < 2000ms (includes Argon2id computation) |
| Token refresh P95 latency | < 100ms (Redis cache hit path) |
| Token introspection P95 latency | < 50ms |
| Throughput | 1,000 login requests/second sustained per instance |
| Argon2id configuration | t=3, m=65536, p=4 (~300ms per hash on target hardware) |

The 300ms hash time is intentional: makes brute-force computationally expensive while remaining acceptable UX latency.

## 17.2 Scalability

- Stateless containers, so more than one instance can run without code changes
- Kafka partitioned by `identity_id` for ordered per-identity processing

## 17.3 Availability

| Component | SLA | Strategy |
|---|---|---|
| Authentication Service | 99.99% | One container, `restart: unless-stopped`, and a healthcheck |
| PostgreSQL | 99.99% | One container with a persistent volume |
| Redis | 99.99% | One container; when unavailable, falls back to the degraded mode below |
| Kafka | 99.95% | One broker (KRaft mode) with a persistent volume |

**Degraded mode:** Redis unavailable → fall back to PostgreSQL (higher latency, functional). Identity Context unavailable → return 503 (do not silently bypass security).

## 17.4 Security NFRs

| Requirement | Standard/Detail |
|---|---|
| TLS | TLS 1.3 minimum; 1.0/1.1/1.2 disabled |
| Certificate management | Auto-rotation via cert-manager |
| Vulnerability scanning | Weekly (Trivy + Dependabot/Snyk) |
| Penetration testing | Annual third-party, OWASP Top 10 |
| Secret rotation | DB credentials: 1 hour; signing keys: 90 days |
| Incident response | < 15 min to detect token compromise via RefreshTokenFamilyCompromised alert |
| Audit log integrity | Tamper-evident, append-only with hash chaining |

## 17.5 Compliance

| Standard | Requirement | Implementation |
|---|---|---|
| PCI-DSS v4.0 | MFA for all admin access (Req 8.4) | MFA mandatory for Bank Admin Portal |
| PCI-DSS v4.0 | Unique IDs per user (Req 8.2) | Identity reference per user |
| PCI-DSS v4.0 | Password complexity and history | Configurable policy (Section 8.5) |
| ISO 27001 | Access control (A.9) | AAL + MFA |
| GDPR / Local Privacy Law | Minimal data collection | No unnecessary PII in auth module |
| Banking Regulator (local) | Audit trail for all access | Immutable login_attempts + domain events |
| SOC 2 Type II | Availability and security controls | SLA targets + incident response |

## 17.6 Observability

**Metrics (Prometheus / Grafana):**
- Login success/failure rate by reason
- Active session count
- Token issuance rate
- Argon2id hash computation duration (histogram)
- Rate limit trigger rate by endpoint
- MFA verification success/failure by factor type
- Account lockout rate
- Token family compromise events (critical alert on any increment)

**Logging:** Structured JSON → ELK/Loki. Every request logged with trace_id, identity_id, endpoint, status_code, latency_ms. Security events escalated to SIEM.

**Tracing:** OpenTelemetry → Jaeger/Tempo. Full distributed traces for login flows.

**Alerting Thresholds:**

| Alert | Threshold | Severity |
|---|---|---|
| Login failure rate | > 20% over 5-minute window | Warning |
| Account lockout rate | > 50 lockouts/minute | Critical |
| Token family compromise | Any occurrence | Critical (PagerDuty) |
| Service error rate (5xx) | > 1% over 1 minute | Critical |
| Redis latency | P99 > 50ms | Warning |
| Certificate expiry | < 30 days remaining | Warning |

## 17.7 Disaster Recovery

| Scenario | RTO | RPO | Strategy |
|---|---|---|---|
| Single container failure | < 30 seconds | 0 (stateless) | Docker restarts the container (`restart: unless-stopped`) |
| PostgreSQL container failure | < 1 minute | 0 | Docker restarts the container; data stays on the persistent volume |
| Complete data loss | < 4 hours | < 1 hour | PITR from encrypted backups |

## 17.8 Backup Strategy

| Data | Frequency | Retention | Encryption |
|---|---|---|---|
| PostgreSQL | Continuous WAL + daily base backup | WAL: 90 days; snapshots: 30 days | AES-256, keys in Vault |
| Redis | RDB every 15 min + AOF | 7 days | Encrypted at rest |
| Vault | Daily snapshot | 90 days | Vault native encryption |
| Kafka audit topic | Continuous (persistent volume) | 365 days | TLS in transit + encrypted at rest |

---

# 18. Risks

## R-001: Argon2id Denial of Service

**Risk:** Attacker floods login endpoint with unique identifiers, exhausting CPU via hash computation.
**Likelihood:** High | **Impact:** High
**Mitigation:** Rate limiting at API Gateway before hash computation; CAPTCHA after N failures per IP; lightweight pre-check before invoking Argon2id.

## R-002: Refresh Token Rotation False Positive

**Risk:** Network error causes client to retry with a USED token, triggering false-positive compromise detection and revoking legitimate sessions.
**Likelihood:** Low | **Impact:** High
**Mitigation:** 5-second grace window where USED token can be resubmitted if new token not yet delivered (server returns same new token). Client-side idempotent retry.

## R-003: Identity Context Unavailability Blocking Login

**Risk:** Identity Context downtime blocks all logins requiring identity verification.
**Likelihood:** Medium | **Impact:** High
**Mitigation:** Cache identity status in Redis (TTL: 5 minutes). On cache miss with Identity unavailable: configurable policy (default: block login). Immediate alerting on Identity degradation. The cache is invalidated by Identity events (FR-SESSION-007), so suspension and deactivation do not wait for the TTL to expire. Identity's resolution path does not depend on Vault, Authority, or other contexts (Identity PRD R-004).

## R-004: JWT Signing Key Compromise

**Risk:** Compromised RSA private key allows issuance of arbitrary valid tokens.
**Likelihood:** Very Low | **Impact:** Critical
**Mitigation:** Signing performed inside Vault Transit Engine (private key never in application memory); immediate key rotation capability; short AT lifetime (15 min); token introspection for real-time revocation. *(Applies to Phase 2; for Phase 1 see R-008.)*

## R-005: Session Fixation

**Risk:** Attacker tricks user into using pre-established session ID, then hijacks after authentication.
**Likelihood:** Low | **Impact:** High
**Mitigation:** Session IDs always generated server-side post-authentication; cryptographically random (UUID v4); MFA session token separate from final session (discarded after auth completes).

## R-006: TOTP Secret Exfiltration via Database Breach

**Risk:** Database breach exposes TOTP secrets, allowing attacker to generate valid codes for all users.
**Likelihood:** Low | **Impact:** Critical
**Mitigation:** TOTP secrets encrypted (AES-256-GCM); decryption key in Vault, never touches DB; short-lived DB credentials (1-hour TTL via Vault dynamic secrets); row-level access controls on `mfa_factors`.

## R-007: Insufficient Audit Log Integrity

**Risk:** Audit logs modified or deleted to cover a security breach.
**Likelihood:** Medium | **Impact:** High
**Mitigation:** Audit events emitted to append-only Kafka topic simultaneously with DB writes; Kafka data retained 365 days, write-only for Auth Service; hash chaining on audit records (tampering is detectable).

## R-008: HS256 Secret Leak in Phase 1

**Risk:** The HS256 secret is held by both the Auth Module and the API Gateway; a leak from either allows forging valid Access Tokens and Restricted Tokens.
**Likelihood:** Low | **Impact:** Critical
**Mitigation:** Verification limited to the API Gateway only (no distribution to downstream services); secret ≥ 32 bytes, stored as secret configuration and never committed; `kid` header enables immediate rotation; short AT lifetime (15 min); the `jti` revocation list and introspection still apply. Risk closed by the migration to RS256 (F-011).

---

# 19. Future Enhancements

## Phase 2

**F-001: Authorization Code + PKCE Flow (or app attestation) for Mobile Approval**
The Corporate Portal and the Bank Administration Portal do not need this migration (§11.1/§16.1) — their BFFs authenticate to the Authentication Service as confidential clients, which already removes the unauthenticated-`client_id` gap ROPC had. `POST /api/v1/auth/mobile/login` (Mobile Approval) is the one client where the calling app is not cryptographically verified **and** that is reachable from the internet; harden it via Authorization Code + PKCE or platform app attestation (Play Integrity / App Attest), eliminating reliance on a self-declared `client_id` there too. At the same time, replace the local app lock (FR-SESSION-006) with a device-bound key: a private key in the Secure Enclave/StrongBox usable only after the PIN/biometrics that signs every refresh, so the server can prove the app lock was actually opened.

**F-002: Passkey / Passwordless Login**
Full passkey support (FIDO2 discoverable credentials synchronized via platform keychain). Users log in with biometrics and no password.

**F-003: Risk-Based Authentication (ML)**
Replace static risk rules with ML-based scoring trained on behavioral patterns. Fraud Context produces real-time risk score; Authentication adjusts required factors dynamically.

**F-004: Continuous Authentication**
Periodic re-verification signals (mouse movement entropy, typing cadence) for high-privilege sessions, implementing continuous identity assurance beyond initial login.

**F-005: Federation with External Identity Providers**
SAML 2.0 and OIDC federation allowing corporate customers to use their own enterprise IdP (Azure AD, Okta) as upstream provider. Authentication Module acts as broker.

**F-006: Email as Login Identifier**
Activate email/password login (architecture already accommodates this without schema changes).

**F-007: Push Notification MFA**
Mobile push notification factor: Auth Module sends challenge to Mobile Approval app; user approves or denies via biometric confirmation.

**F-008: Hardware Security Key Provisioning**
Enterprise provisioning workflow allowing administrators to pre-register FIDO2 hardware keys for users before initial login.

**F-009: Adaptive Session Lifetime**
Adjust session and refresh token lifetimes based on risk score — high-risk contexts get shorter tokens; low-risk trusted devices get longer lifetimes within policy bounds.

**F-010: OpenID Connect Discovery**
Publish complete `.well-known/openid-configuration` document for auto-configuration of OIDC clients.

**F-011: JWT Signing Migration from HS256 to RS256**
Replace the Phase 1 HS256 secret with RS256 whose private key lives in the Vault Transit Engine (HSM-backed), publish JWKS (FR-TOKEN-007), and allow downstream services to verify tokens locally. `kid`-based cutover per §16.3; closes R-008.

**F-012: BFF for the Bank Administration Portal** *(moved to Phase 1)*
Delivered in Phase 1 by Laravel acting as the BFF (§11.1, §16.7). The number is kept so existing references stay valid.

**F-013: Stream Consumer Service**
A standalone backend service, at the same level as the Authentication Module, that consumes `WatchSessionRevocations` and `WatchMfaChallenge` (§10.5.3) so that BFFs do not hold gRPC streams. It is a separate gRPC caller listed among the callers of the streaming `service` (§5 of the Platform Conventions).
- **Session revocation:** the service forwards revocation events to the BFFs, and each BFF deletes its own session; the service does not write to a BFF's session store. This only speeds up logout. A missed event must not keep a revoked session usable: token revocation and refresh rejection (§16.7) remain the enforcement.
- **Push MFA:** depends on F-007. The service relays only the challenge status (e.g. `APPROVED`), never a token. The BFF then completes the login with the Authentication Service and creates the session.
- **To be designed:** service name, delivery channel to the BFFs and the browser, and how a browser that is not yet logged in is authorized to follow its own challenge.

---

**Document Control**

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0.0 | 2026-06-30 | Platform Architecture Team | Initial draft |
| 1.1.0 | 2026-12-26 | Platform Architecture Team | Set the security key (FIDO2) as the licensed premium factor; named `GetMfaPolicy`, `GetRoles`, and `CheckPermission`; renamed the secret issuance permission to `auth.client_secret.issue` |
| 1.2.0 | 2027-01-02 | Platform Architecture Team | Account setup before tokens are issued (FR-LOGIN-007, `/auth/setup/*`, `SETUP_REQUIRED`) for mandatory password changes, mobile verification, and MFA enrollment |
| 1.3.0 | 2027-01-02 | Platform Architecture Team | Forgot password for Bank Administrators (`/auth/admin/password/forgot`); reset tokens bound to a realm; a reset renews the expiry and clears `force_password_change`; an expired reset token no longer changes the password state |
| 1.4.0 | 2027-01-02 | Platform Architecture Team | Account security actions by Bank Administrators (FR-LOGIN-008, §11.8): force logout, force password change, and unlock; the `unlock-bank-admin` emergency command; `AdminForceLogout` defined; the admin version of `DELETE /auth/sessions` replaced |

**Review Required From:** Security Architecture, Platform Engineering, Compliance, QA Lead, Mobile Engineering Lead

**Approval Required From:** Chief Architect, CISO, Head of Product — Banking Platform
