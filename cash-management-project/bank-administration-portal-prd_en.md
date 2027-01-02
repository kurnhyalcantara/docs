# Product Requirements Document
## Bank Administration Portal — Cash Management Platform (Corporate Banking)

**Document Version:** 0.4.0
**Classification:** Internal — Confidential
**Status:** Draft for Review
**Date:** 2027-01-02
**Related Documents:** `platform-conventions_en.md` (Backend Platform Conventions), `authentication-module-prd_en.md` (Authentication Module PRD), `identity-module-prd_en.md` (Identity Module PRD), `authority-module-prd_en.md` (Authority Module PRD), `corporate-module-prd_en.md` (Corporate Module PRD), `product-license-module-prd_en.md` (Product License Module PRD), `workflow-module-prd_en.md` (Workflow Module PRD)

---

# Table of Contents

1. Executive Summary
2. Business Capability Analysis
3. User and Workflow Discovery
4. Ubiquitous Language
5. Portal Responsibility Boundary
6. Module Integration Map
7. Information Architecture
8. Functional Requirements
9. User Stories & Acceptance Criteria
10. Architecture
11. API Integration
12. Session and State
13. Telemetry and UI Activity Trail
14. Screen States
15. Sequence Diagrams
16. Security Design
17. Non-Functional Requirements
18. Risks
19. Future Enhancements
20. Decision Status and Open Questions

---

# 1. Executive Summary

The Bank Administration Portal is the web application where Bank Administrators do all of the bank's administrative work on the cash management platform: registering corporates, managing users and their authority, granting product licenses, managing workflow definitions, and reviewing and deciding requests.

This document focuses on the **front end**: screens, interface behavior, sessions, and the connection to the APIs. The portal consists of a browser interface (React) and a Laravel server acting as the backend-for-frontend (BFF). Business rules stay in each module's PRD and are only referenced here.

## Background and Problem

Six module PRDs already define endpoints for Bank Administrators, but no document defines how people use them. Each module has its own request flow with slightly different terms and error codes. Without a shared design, signers would have to open several inconsistent screens to find their work, and those differences could lead to a mistaken approval.

## Solution Principles

- **The portal displays, modules decide** — the portal sets no business rules, permissions, or request statuses
- **One pattern for every request** — submitting, reviewing, and deciding look the same in every module
- **Signers approve what they see** — the digest sent always comes from the screen the signer read
- **Tokens never reach the browser** — the browser holds only a session cookie
- **Fail in part, not in whole** — an outage in one module disables only that module's part of the screen

## Scope Boundary

The portal does **not** store business data, has no approval engine of its own, does not decide permissions, does not use gRPC or Kafka, and does not serve corporate users. Corporate Portal and Mobile Approval are separate applications.

## Target Users

| User | Role in Authority | Need |
|---|---|---|
| Bank maker | `bank_maker` | Submit changes quickly and know what happened to them |
| Bank signer | `bank_signer` | Find pending requests, understand the differences, then decide |
| Bank viewer | `bank_viewer` | Look up data and history without being able to change anything |
| Personal data officer | `bank_pii_viewer` | Reveal full identity numbers when needed |

## Key Outcomes

| Outcome | Measure |
|---|---|
| All MVP work can be done without other tools | 100% of the endpoints in §11 have a screen |
| Signers do not approve content they have not seen | 100% of approvals send the digest from the displayed screen |
| Tokens do not leak to the browser | 0 tokens in browser responses, storage, or logs |
| An outage in one module does not stop other work | Other modules' screens remain usable |

## How to Read Requirement Status

| Label | Meaning |
|---|---|
| **[C]** Confirmed | An established requirement, including contracts already written in other PRDs |
| **[A]** Assumption | A temporary assumption that lets the analysis proceed |
| **[P]** Proposed | A design proposal that may still change during review |
| **[OQ]** Open Question | A business decision not yet made; detailed in §20 |
| **[F]** Future | Not available in the MVP; detailed in §19 |

Unlabelled statements in the design sections (§7, §10–§17) are [P]. A `G-xx` code points to a contract gap in another PRD, detailed in §20.4.

---

# 2. Business Capability Analysis

## 2.1 Capability Hierarchy

```
Bank Administration Portal
├── Access
│   ├── Login, MFA, and session
│   └── Own account security
├── Approval
│   ├── Cross-module inbox
│   └── Review and decision
├── Corporate Management
│   ├── Registration, drafts, and onboarding
│   ├── Data, policy, limits, and lifecycle
│   └── Product licenses
├── User Management
│   ├── Bank users
│   ├── Bank assistance for corporate users
│   └── Roles and authority
├── Platform Settings
│   └── Workflow definitions
└── Lookup
    └── History per corporate, user, and license
```

## 2.2 Classification and Priority

| Capability | Source module | Priority | Reason |
|---|---|---|---|
| Login, MFA, and session | Authentication | Must | Prerequisite for every screen |
| Inbox and decisions | All modules with requests | Must | Without a decision, no change takes effect |
| Corporate registration and onboarding | Corporate | Must | The start of every customer relationship |
| Product licenses | Product License | Must | Products cannot be used without a license |
| Bank users and their roles | Identity, Authority | Must | Keeps makers and signers available |
| Bank assistance | Identity, Authority | Must | The recovery path for corporates that cannot manage themselves |
| Workflow definitions | Workflow | Must | Prerequisite for corporate workflow configuration |
| Request drafts | Corporate | Should | Registration is long; other modules have no drafts yet |
| Own account security | Authentication | Should | Manages MFA factors, devices, and sessions |

## 2.3 Capabilities Outside the Portal

| Capability | Owner |
|---|---|
| Dual control, digest, expiry, and request status | The module that owns the request |
| Permission decisions | Authority |
| Token issuance and revocation | Authentication |
| Workflow configuration, matrix, and assignments per corporate | Corporate Portal; the bank does not change them in Phase 1 (OQ-09 in the Workflow PRD) |
| Bootstrap of the first bank admins and roles | Operational commands in Identity and Authority, with no screen |
| Sending email, SMS, and WhatsApp | Notification |
| Cross-module audit storage | Audit; a unified screen is in §19 |

---

# 3. User and Workflow Discovery

## 3.1 Identified Actors

| Actor | Type | Interaction with the portal |
|---|---|---|
| Bank Administrator (maker) | Human | Fills in forms, saves drafts, submits, and cancels |
| Bank Administrator (signer) | Human | Reviews, approves, and rejects |
| Bank Administrator (viewer) | Human | Searches and reads |
| Kong | System | The portal's only route to the modules |
| Backend modules | System | Provide data and enforce rules |
| Notification | System | Sends emails that may contain links to the portal |

## 3.2 Main Workflows

| ID | Workflow | Started by | Finished when |
|---|---|---|---|
| AK-01 | Corporate registration | Maker fills in the form or opens a draft | Onboarding is `COMPLETED` |
| AK-02 | Onboarding correction | Onboarding is `ACTION_REQUIRED` | Onboarding resumes |
| AK-03 | Corporate change | Maker opens the corporate detail | The request is decided |
| AK-04 | License grant | Corporate is `ACTIVE` | The license is applied |
| AK-05 | Adding a bank user | Maker submits an identity | The identity is signed **and** its role is approved |
| AK-06 | Bank assistance | An official corporate letter is received | The request is decided |
| AK-07 | Workflow definition change | Maker submits the full content | The request is decided |
| AK-08 | Daily review | Signer opens the inbox | No request is waiting |

AK-05 needs two requests in two modules, because identities and roles belong to different modules. The portal presents them as two consecutive steps and does not describe the user as ready until both are done.

## 3.3 Discovered Interface Needs

| Finding | Effect on the design |
|---|---|
| Registration contains corporate data, policy, limits, and initial admins | A multi-step form with drafts |
| Changes are sent as a complete state | Forms are always filled from current data, never empty |
| Requests expire in 7 days | The inbox is ordered by deadline |
| A subject may have only one `PENDING` request | Detail screens show the open request and disable the change buttons |
| Modules store only the `identity_id` of makers and signers | Names come from the user lists and details in Identity |
| `SameSite=Strict` cookies are not sent from email links | An intermediate page is needed (§12.4) |

---

# 4. Ubiquitous Language

| Term | Definition | Not |
|---|---|---|
| **Portal** | The browser interface together with the Laravel BFF | Corporate Portal |
| **BFF** | The Laravel server that holds tokens, calls Kong, and prepares screen data | A domain service |
| **Screen** | A page with one address and one purpose, coded `SCR-xx` | A component |
| **View Model** | The data shape the BFF prepares for one screen | A module's domain model |
| **Request** | The single UI term for change request and administrative approval | A transaction |
| **Inbox** | The combined list of requests from all modules | Notifications |
| **Differences** | The before and after values returned by the module | A comparison computed by the portal |
| **Digest** | The fingerprint of a request's content, computed by the module | A digital signature |
| **Portal Session** | The Redis record that holds the tokens, referenced by the cookie | `AuthenticationSession` |
| **Pre-Login Session** | A short-lived record while waiting for MFA | Portal Session |

## 4.1 Aligning Terms Across Modules

API contracts do not change; the BFF maps them to one term.

| In the UI | Identity | Corporate, Authority, Product License | Workflow |
|---|---|---|---|
| Request | `change-requests` | `change-requests` | `approvals` |
| Request ID | `request_id` | `request_id` | `approval_id` |
| Approve | `/sign` | `/approve` | `/approve` |
| Approved | `SIGNED` | `APPROVED` | `APPROVED` |
| Digest | `payload_digest` | `content_digest` | `content_digest` |
| Differences | `payload_before`, `payload_after` | `changes` | `changes` |
| Submitter | Maker | `maker_identity_id` | `submitted_by` |
| Waiting for me | `signable` | `actionable` | `actionable` |

---

# 5. Portal Responsibility Boundary

## 5.1 Definition

| Aspect | Content |
|---|---|
| Purpose | Make the modules' administrative capabilities usable by people, safely and consistently |
| Owns | Screens, navigation, view models, Portal Sessions, error mapping, and UI telemetry |
| Does not own | Corporates, identities, roles, licenses, definitions, and requests |
| Storage | Redis for sessions and short-lived cache; no business database |

## 5.2 Inside and Outside the Portal

| Inside | Outside | Owner |
|---|---|---|
| Hiding buttons that cannot be used | Refusing actions that are not permitted | Modules, through Authority |
| Checking input format before sending | Checking uniqueness and business rules | Modules |
| Displaying differences | Computing differences, warnings, and the digest | Modules |
| Combining request lists for reading | Changing request status | Modules |
| Renewing tokens before they expire | Setting session and token lifetimes | Authentication |

## 5.3 Boundary Rationale

- **No approval engine in the portal.** Each module stores its requests and applies them in a single database transaction (AD-03 in the Corporate PRD). A second approval in the portal would let changes be approved without taking effect.
- **No role table in the portal.** A copy of roles would lag behind Authority. Roles are read only to build the menu.
- **No business database.** Copied data goes stale and adds another place where personal data is stored.

---

# 6. Module Integration Map

## 6.1 Relationship Overview

```mermaid
flowchart LR
    B["Browser<br/>React"]
    L["Laravel BFF"]
    R[("Redis<br/>sessions and cache")]
    K["Kong"]
    AU["Authentication"]
    ID["Identity"]
    AZ["Authority"]
    CO["Corporate"]
    PL["Product License"]
    WF["Workflow"]

    B -- "Session cookie, HTTPS, VPN" --> L
    L --> R
    L -- "REST" --> K
    K --> AU
    K --> ID
    K --> AZ
    K --> CO
    K --> PL
    K --> WF
```

The portal is always downstream: it conforms to the modules' contracts and does not force a module to follow the needs of one screen. Needs that are not yet met are recorded as gaps in §20.4.

## 6.2 Relationship per Module

### Portal → Authentication
Login through `/auth/admin/login`, MFA verification, refresh, logout, passwords, MFA factors, devices, and sessions. The BFF proves itself as `bank-admin-bff` (§5.3 Platform Conventions). BFF session rules follow §16.7 of the Authentication PRD. **When unavailable:** no new logins; existing sessions last until their Access Token runs out.

### Portal → Identity
Bank users, corporate users, and identity requests (§11.4 Identity PRD). Changes to corporate identities are always bank-assisted. **When unavailable:** maker and signer names are replaced by `identity_id`; other screens keep working.

### Portal → Authority
Roles, authority, authority requests, and manageability status (§11.3 Authority PRD). Roles are also used to build the menu. **When unavailable:** other modules refuse submissions and decisions in a fail-secure way; the portal shows a retryable message.

### Portal → Corporate
Corporates, onboarding, requests, and drafts (§11.2 Corporate PRD). **When unavailable:** corporate names on other screens are replaced by `corporate_id`.

### Portal → Product License
Catalog, licenses, and license requests (§11.2 Product License PRD). **When unavailable:** only the license tab fails.

### Portal → Workflow
Workflow definitions and their requests only (§11.5 Workflow PRD). The transaction type list in limit forms also comes from the definitions. **When unavailable:** limit forms cannot be submitted, because the transaction types cannot be confirmed.

### Notification → Portal
No direct calls. Emails may contain a link to a request screen, opened through an intermediate page (§12.4).

---

# 7. Information Architecture

## 7.1 Navigation

```
Home (Inbox)
Corporates
├── Corporate List ── Detail: Summary │ Policy & Limits │ Onboarding │ Licenses │ Users │ History
├── New Registration
└── My Drafts
Bank Users
Licenses
├── All Licenses
└── Product Catalog
Workflow Definitions
My Account: Profile │ Security
```

The menu follows the work, not the service split. A corporate's licenses and users can be opened from its detail screen.

## 7.2 Screen List

| ID | Screen | Address | Permission to view | Module |
|---|---|---|---|---|
| SCR-01 | Login | `/login` | — | Authentication |
| SCR-02 | MFA verification | `/login/mfa` | Pre-Login Session | Authentication |
| SCR-03 | First account setup | `/login/setup` | Pre-Login Session | Authentication |
| SCR-04 | Forgot and reset password | `/password/*` | — | Authentication |
| SCR-05 | Inbox | `/` | Any read permission | All |
| SCR-06 | Request detail | `/requests/{module}/{id}` | The module's read permission | All |
| SCR-07 | Corporate list | `/corporates` | `corporate.admin.read` | Corporate |
| SCR-08 | Corporate detail | `/corporates/{id}` | `corporate.admin.read` | Corporate, Product License, Identity, Authority |
| SCR-09 | Corporate registration | `/corporates/new` | `corporate.change.submit` | Corporate, Workflow |
| SCR-10 | My drafts | `/corporates/drafts` | `corporate.change.submit` | Corporate |
| SCR-11 | Corporate change form | `/corporates/{id}/change/{type}` | `corporate.change.submit` | Corporate, Workflow |
| SCR-12 | Bank users | `/bank-users` | `identity.admin.read` | Identity, Authority |
| SCR-13 | User detail | `/users/{id}` | `identity.admin.read` | Identity, Authority, Authentication |
| SCR-14 | Identity form | `/users/new`, `/users/{id}/change/{type}` | `identity.request.submit` | Identity |
| SCR-15 | Authority form | `/users/{id}/authority` | `authority.change.submit` | Authority |
| SCR-16 | License list and catalog | `/licenses`, `/licenses/products` | `license.admin.read` | Product License |
| SCR-17 | License detail and form | `/licenses/{id}`, `/licenses/new` | `license.admin.read`; form: `license.change.submit` | Product License |
| SCR-18 | Workflow definitions | `/workflow-definitions` | `workflow.definition.read` | Workflow |
| SCR-19 | Definition form | `/workflow-definitions/new`, `/{id}/change` | `workflow.definition.submit` | Workflow |
| SCR-20 | My account | `/account` | Login only | Authentication, Identity |

On SCR-12 and SCR-13, the authority section still requires `authority.admin.read`. The `bank_viewer`, `bank_maker`, and `bank_signer` roles hold both permissions. The account security panel on SCR-13 requires `auth.admin.read`.

## 7.3 Shared View Models

| View model | Content | Source |
|---|---|---|
| `RequestSummary` | Module, ID, type, subject, corporate, submitter, time, deadline, unified status | Each module's request list |
| `RequestDetail` | `RequestSummary` plus reason, reference, differences, warnings, digest, and possible actions | Each module's request detail |
| `PersonRef` | `identity_id`, and the name when available | Identity |
| `CorporateRef` | `corporate_id`, Company Code, legal name, status | Corporate |
| `Viewer` | `identity_id`, name, roles, list of permissions for display | Authority, Identity |
| `UiError` | Code, category (§11.9), message, field, `trace_id` | Module errors |

## 7.4 Shared Components

| Component | Use | Rule |
|---|---|---|
| Data table | All lists | Filters and page are kept in the URL so they can be shared and restored with the back button |
| Difference view | SCR-06 | Before and after side by side; the kind of change is marked with text and an icon, not color alone |
| Decision panel | SCR-06 | Approve, reject with a reason, or cancel; always contains a summary of the effect |
| Warning banner | SCR-06 | Every module warning code has a sentence (§11.8) |
| Multi-step form | SCR-09 | Steps can be revisited; server errors are attached to their step |
| Amount input | Limits | Stored as a decimal string; thousands separators are display only |
| Status badge | All | One status dictionary for the whole portal (§14.3) |
| Open request marker | Detail screens | Link to the `PENDING` request; change buttons are disabled with the reason |
| Session dialog | All | A warning before the session ends |

---

# 8. Functional Requirements

Priority: **Must** is required for the MVP, **Should** is expected in the MVP, **Could** may be deferred. Requirements outside the MVP are in §19. "Source" points to the requirement in the module PRD that is being presented.

## 8.1 Access and Session

### FR-SES-001: Login
**Priority:** Must · **Screen:** SCR-01 · **Source:** FR-LOGIN-001, FR-LOGIN-003, FR-LOGIN-004 Authentication PRD  
**Description:** A Bank Administrator logs in with a username and password, without a Company Code.  
**Main flow:**
1. The user enters credentials; the browser sends them to the BFF.
2. The BFF calls `/auth/admin/login` with its client credentials and `X-Client-IP`.
3. An `MFA_REQUIRED` result creates a Pre-Login Session and opens SCR-02; a `SETUP_REQUIRED` result opens SCR-03.

**Exception flow:** `ERR-LOGIN-001` → one generic message that does not say which part is wrong; `ERR-LOGIN-003` → the lockout type and when it ends; `ERR-RATE-001` → a `retry_after` countdown. A `COMPLETED` result without MFA is refused by the BFF and recorded as a security event, because MFA is always mandatory (BR-003 Authentication PRD).  
**Postcondition:** No Portal Session exists before MFA is complete.

### FR-SES-002: MFA Verification
**Priority:** Must · **Screen:** SCR-02 · **Source:** FR-MFA-003, FR-MFA-004, FR-MFA-007 Authentication PRD  
**Description:** The user picks a factor from `available_factors` and enters the code.  
**Main flow:**
1. TOTP: the user enters the code directly.
2. OTP: the user picks SMS or WhatsApp, then enters the code sent to `masked_phone`.
3. The BFF calls `/auth/mfa/verify`, creates a Portal Session with a new ID, and deletes the Pre-Login Session.

**Alternative flow:** A `SETUP_REQUIRED` result means the password must be changed; SCR-03 opens before a Portal Session is created.

**Exception flow:** `ERR-MFA-001` and `ERR-MFA-002` → can be retried; `ERR-MFA-004` and `ERR-LOGIN-004` → back to SCR-01; `ERR-MFA-008` → the resend button is disabled; `ERR-MFA-011` → OTP channels are hidden.  
**Postcondition:** The user lands on the screen they originally requested, or on the Inbox.

### FR-SES-003: First Account Setup
**Priority:** Must · **Screen:** SCR-03 · **Source:** FR-LOGIN-007, FR-PWD-007, FR-PWD-008, FR-MFA-002 Authentication PRD; FR-CONTACT-004 Identity PRD  
**Description:** The user completes the steps in `pending_steps` in order before a session is created. A new admin goes through all three: password, phone, and MFA [C]. A user who only has to change their password sees one step.  
**Main flow:**
1. Change the password; the password rules are shown from the start.
2. Enter the phone verification code.
3. Enroll TOTP with a QR code, or choose OTP.
4. For TOTP, save the 10 recovery codes, which are shown once, then confirm they have been saved.
5. The BFF calls `/auth/setup/complete`, creates a Portal Session, and opens the Inbox.

**Alternative flow:** The user leaves midway → the next login continues from the unfinished step; phone possession is proven again when MFA is not enrolled yet.  
**Exception flow:** `ERR-SETUP-001` → back to SCR-01; `ERR-SETUP-002` → the step is adjusted to `data.pending_steps`; `ERR-CONTACT-001..004` → the error appears on the code field, and resending follows `retry_after`; `ERR-PWD-001..009` → the violated rule is marked.  
**Postcondition:** The `setup_token` exists only in the Pre-Login Session and is never sent to the browser.

### FR-SES-004: Keeping and Ending the Session
**Priority:** Must · **Screen:** All · **Source:** FR-SESSION-002, FR-SESSION-005, FR-TOKEN-004 Authentication PRD  
**Description:** The session continues while the user is active and ends on time when they are not.  
**Main flow:**
1. The browser records input and navigation, and tells the BFF at most once per minute.
2. The BFF refreshes at ±80% of the Access Token's lifetime, only if there has been activity since the last refresh.
3. Two minutes before the session ends from inactivity, a dialog offers to continue.
4. Ten minutes before the 8-hour absolute limit, the user is reminded to save their work.

**Alternative flow:** Logout revokes the session in Authentication and deletes the Portal Session; every tab returns to SCR-01.  
**Exception flow:** `code_client` `"05"`, or a token refused by Kong → the Portal Session is deleted and SCR-01 appears with a neutral reason.  
**Postcondition:** Automatic background updates never extend the session.

### FR-SES-005: Forgotten and Changed Passwords
**Priority:** Must · **Screen:** SCR-04, SCR-20 · **Source:** FR-PWD-003 to FR-PWD-006 Authentication PRD  
**Description:** The user changes their password, or resets it through an email link.  
**Main flow:**
1. The user enters a username; the portal always shows the same message, whether or not the account exists. The message states that the link only opens over the VPN.
2. The reset link opens the new password form. The page reads the token from the part after `#`, immediately removes it from the address bar, then sends it to the BFF with the new password.
3. Once done, the user logs in again and still goes through MFA or account setup.

**Exception flow:** `ERR-PWD-001..009` → the violated rule is marked on the form; `ERR-PWD-010` → the current password is wrong; `ERR-PWD-011..013` → offer to request a new link.  
**Postcondition:** The reset token does not enter logs, telemetry, or browser history.

### FR-SES-006: Own Account Security
**Priority:** Should · **Screen:** SCR-20 · **Source:** FR-SESSION-004, FR-DEVICE-004, FR-DEVICE-005, US-005 Authentication PRD  
**Description:** The user sees their profile, MFA factors, devices, and active sessions, and can revoke them.  
**Main flow:**
1. Each section loads its own data.
2. The current session is marked and can only be ended by logging out.
3. Security key enrollment uses WebAuthn; its origin is the portal address.

**Dependency:** Logging in with a security key has no contract yet (G-06), so the enrollment button appears only after that gap is closed.

## 8.2 Navigation

### FR-NAV-001: Permission-Based Menu
**Priority:** Must · **Screen:** All · **Source:** FR-ROL-003 Authority PRD  
**Description:** Menus and buttons appear only when the user holds the permission.  
**Main flow:**
1. After login, the BFF calls `GET /authority/me` and uses `permissions` to decide the menus and buttons.
2. The result is stored in the Portal Session and renewed on every token refresh.

**Alternative flow:** Authority is unavailable → a minimal menu (Home, My Account, and logout) with a note and a reload button; it is not mistaken for a user without roles.  
**Exception flow:** No roles → a "Your account does not have a role yet" page with reload and logout buttons.  
**Postcondition:** Opening an address directly still results in a refusal from the module when the permission is missing.

### FR-NAV-002: Opening Direct Links
**Priority:** Must · **Screen:** All  
**Description:** Every screen has a stable address that can be opened from an email or shared between admins.  
**Main flow:**
1. An email link opens the intermediate page (§12.4).
2. If the user is not logged in, the destination is saved and opened after MFA.

**Exception flow:** A destination outside the portal's address list → ignored, and the Inbox opens.

## 8.3 Inbox and Decisions

### FR-INB-001: Cross-Module Inbox
**Priority:** Must · **Screen:** SCR-05 · **Source:** Request list endpoints in the five modules  
**Description:** Shows requests from Corporate, Identity, Authority, Product License, and Workflow in one place.  
**Main flow:**
1. The BFF calls the five lists in parallel, each with its own timeout.
2. The "Waiting for Me" tab uses the `actionable` filter; the "My Requests" tab uses `mine`.
3. The combined view holds at most 20 requests per module, ordered by nearest deadline.
4. To see everything, the user picks one module and uses that module's pagination.

**Alternative flow:** Modules the user has no permission for are not called.  
**Exception flow:** One module fails → the other lists still appear, with a note naming the module that could not be loaded, so that an empty list is not mistaken for no work.

### FR-INB-002: Reviewing a Request
**Priority:** Must · **Screen:** SCR-06 · **Source:** FR-CHG-002 Corporate, Authority, and Product License PRDs; FR-APV-003 Workflow PRD; FR-CR-008 Identity PRD  
**Description:** Shows a request in the same layout for every module.  
**Main flow:**
1. Top section: type, subject, status, submitter, and deadline.
2. Module warnings appear before the differences.
3. Differences are grouped by section, for example policy and limits.
4. The reason and reference document number can be copied.

**Alternative flow:** A registration has no before values, so it is shown as new data. Authority requests also show permissions gained and lost.  
**Exception flow:** A difference path the portal does not know is still shown as is and is never hidden.

### FR-INB-003: Approving
**Priority:** Must · **Screen:** SCR-06 · **Source:** FR-CHG-003 Corporate, Authority, and Product License PRDs; FR-CR-003 Identity PRD; FR-APV-004 Workflow PRD  
**Description:** The signer approves the content they are looking at.  
**Main flow:**
1. The signer presses approve and reads the summary of its effect.
2. The browser sends the digest loaded with the screen; the BFF passes it on without fetching it again.
3. The result and the time it was applied are shown.

**Alternative flow:** A request with `FINAL_ACTION` asks the signer to type the Company Code or product code before the button is enabled.  
**Exception flow:** Digest mismatch or stale → the decision is dropped, the screen reloads, and the signer reads it from the start; already decided → the existing decision is shown; own request → the button is not shown, and a refusal from the module is still explained.  
**Postcondition:** There is no bulk approval in the MVP.

### FR-INB-004: Rejecting and Cancelling
**Priority:** Must · **Screen:** SCR-06 · **Source:** FR-CHG-004 and FR-CHG-005 Corporate, Authority, and Product License PRDs; FR-CR-004 Identity PRD; FR-APV-006 and FR-APV-007 Workflow PRD  
**Description:** The signer rejects with a reason; the maker cancels their own request.  
**Main flow:**
1. A rejection reason is required, 1–500 characters.
2. The maker sees that reason on their request detail.
3. From a rejected, cancelled, expired, or stale request, the maker can open a new form filled with current data plus their proposal.

**Exception flow:** The request has already been decided → the latest status is shown.

## 8.4 Corporates

### FR-CRP-001: Finding and Viewing Corporates
**Priority:** Must · **Screen:** SCR-07, SCR-08 · **Source:** FR-REG-004, FR-PRF-001, FR-AUD-001 Corporate PRD  
**Description:** Search by name, Company Code, CIF, status, or onboarding status, then open the detail.  
**Main flow:**
1. Filters apply without a page reload and are kept in the URL.
2. The detail has tabs; each tab fetches its own data when opened.

**Alternative flow:** A `SUSPENDED` or `CLOSED` corporate shows a status banner on every tab.  
**Exception flow:** `ERR-CORP-001` → not found page.

### FR-CRP-002: Corporate Registration
**Priority:** Must · **Screen:** SCR-09 · **Source:** FR-REG-001, FR-ONB-001 Corporate PRD  
**Description:** A five-step form: corporate data, policy, limits, initial admins, then review.  
**Main flow:**
1. Each step checks its input format: 16-digit NPWP, E.164 phone numbers, and amounts with at most two decimals.
2. The initial admin step requires at least one `corporate_admin` and one `corporate_sysadmin` who are different people.
3. The review step shows all input, the reason, and the document number.
4. After submission, the request detail opens.

**Alternative flow:** Limits may be empty; the portal explains that transactions will be refused until limits are set (BR-CORP-010 Corporate PRD).  
**Exception flow:** `ERR-CORP-006` → each entry in `data.violations` is attached to the admin row by `ref`; `ERR-CORP-002` and `ERR-CORP-003` → attached to the Company Code and NPWP.

### FR-CRP-003: Drafts
**Priority:** Should · **Screen:** SCR-09, SCR-10, SCR-11 · **Source:** FR-CHG-007 Corporate PRD  
**Description:** The maker saves input to Corporate and continues later.  
**Main flow:**
1. The draft is saved with a save button and on every step change.
2. The last saved time is shown.
3. The submission includes `draft_id` and `draft_revision`.

**Exception flow:** `ERR-CCR-013` → the draft was changed in another tab or device; the user chooses to load the latest version or save their input as a new draft. Input is never silently overwritten.  
**Postcondition:** Input is not stored in `localStorage` because it contains personal data.

### FR-CRP-004: Monitoring Onboarding
**Priority:** Must · **Screen:** SCR-08 · **Source:** FR-ONB-003, FR-ONB-004 Corporate PRD  
**Description:** Shows the progress of admin creation and role assignment.  
**Main flow:**
1. While the status is `WAITING_IDENTITY` or `WAITING_AUTHORITY`, the screen updates itself every 10 seconds and stops after 5 minutes.
2. `ACTION_REQUIRED` shows the failed step, the cause, and the admins involved.
3. The maker chooses to resume, or to correct the initial admins through a `CORRECT_INITIAL_ADMINS` request.

**Alternative flow:** Correcting initial admins is offered only when `failed_step` is `IDENTITY`.  
**Exception flow:** `ERR-CORP-007` → the latest status is reloaded.

### FR-CRP-005: Submitting Corporate Changes
**Priority:** Must · **Screen:** SCR-11 · **Source:** FR-PRF-002, FR-LIF-001 to FR-LIF-003, FR-LIM-001, FR-POL-001 Corporate PRD  
**Description:** One form per type: data, policy, limits, suspension, reactivation, and closure.  
**Main flow:**
1. The form is filled from current data.
2. Before submitting, the maker sees the parts they changed.
3. The complete state is sent, not only what changed.

**Alternative flow:** Suspension explains that logins for all of the corporate's users will stop. Closure explains that the action is final.  
**Exception flow:** `ERR-CCR-010` → a link to the request that is still open; `ERR-CORP-010` → there is no change to send.

## 8.5 Users and Authority

### FR-USR-001: Viewing Users
**Priority:** Must · **Screen:** SCR-08, SCR-12, SCR-13 · **Source:** FR-IDN-007 Identity PRD; FR-ROL-002 Authority PRD  
**Description:** Shows bank users, or one corporate's users, with their status and roles.  
**Main flow:**
1. The identity list determines the rows; roles from Authority are joined by `identity_id`.
2. The detail shows identity and authority as two separate sections.

**Alternative flow:** The manageability status from `/scopes` marks corporates that lack a maker or signer.  
**Exception flow:** Authority fails → the role column shows "could not be loaded", not "no roles"; `ERR-IDN-001` → not found page.

### FR-USR-002: Submitting Identity Changes
**Priority:** Must · **Screen:** SCR-14 · **Source:** FR-CR-001, FR-CR-002, FR-BANK-002, FR-BANK-003 Identity PRD  
**Description:** Create, change, suspend, reactivate, or deactivate an identity.  
**Main flow:**
1. For corporate users, the portal marks the form as bank-assisted and requires a letter number.
2. The form explains that the corporate's admins will be notified.
3. The request is sent to Identity.

**Alternative flow:** After a bank identity is signed, the portal shows the next step: submitting its role. That step can run once Authority knows the identity.  
**Exception flow:** `ERR-IDN-002..004` → attached to the related field; `ERR-IDN-006` → explained as the realm losing its minimum admins; `ERR-CR-012` → a request is already open.

### FR-USR-003: Revealing Identity Numbers
**Priority:** Should · **Screen:** SCR-13 · **Source:** FR-IDN-007 Identity PRD  
**Description:** A holder of `identity.pii.reveal` reveals the full number with an explicit action.  
**Main flow:**
1. The user is told that the action is recorded.
2. The number is shown for 30 seconds, then masked again.

**Postcondition:** The number does not enter the cache, telemetry, or browser history.

### FR-USR-004: Submitting Authority Changes
**Priority:** Must · **Screen:** SCR-15 · **Source:** FR-ASG-001, FR-ASG-003, FR-LIM-001 Authority PRD  
**Description:** Sets roles and limits as a complete state.  
**Main flow:**
1. The form loads the current authority with its `version`.
2. The roles offered are filtered by principal type.
3. Limits appear only for `CORPORATE_USER`.
4. The loaded `version` is sent as `base_version`.

**Alternative flow:** Account access is shown read-only and sent back unchanged, because the account list is not available yet (G-08). Without sending it back, that access would be removed.  
**Exception flow:** `ERR-AZ-011` → maker and signer cannot be combined; `ERR-AZ-006` → `data.missing_function` is named; `ERR-AZ-010` → Authority does not know the identity yet, try again shortly; `ERR-ACR-003` → users cannot change their own authority.

### FR-USR-005: Security Status and Force Logout
**Priority:** Should · **Screen:** SCR-13 · **Source:** FR-LOGIN-008, FR-SESSION-003 Authentication PRD  
**Description:** The "Account security" panel shows the account status, and an admin can end all of the user's sessions. This takes effect immediately, without a request.  
**Main flow:**
1. The panel shows the lock status, password expiry, MFA factors, and number of active sessions.
2. The force logout button opens a dialog that names the user and the effect, and asks for a reason.
3. Once done, the status is reloaded and the number of revoked sessions is shown.

**Alternative flow:** The buttons for all three actions appear only when the user holds the permission, and never on one's own account or an API client.  
**Exception flow:** The panel fails to load → a "could not be loaded" note without blocking other sections; `ERR-ADM-001` → the user has no credential yet; `ERR-ADM-007` → offer to try again.

### FR-USR-006: Force Password Change
**Priority:** Should · **Screen:** SCR-13 · **Source:** FR-LOGIN-008, FR-PWD-007 Authentication PRD  
**Description:** An admin requires a user to change their password at next login.  
**Main flow:**
1. The dialog explains that the current password still works for login and active sessions do not end, then asks for a reason.
2. Once done, the panel shows "password change required".

**Alternative flow:** When the requirement is already in effect, the button is disabled with a note.

### FR-USR-007: Unlocking an Account
**Priority:** Must · **Screen:** SCR-13 · **Source:** FR-LOGIN-008, FR-LOGIN-004 Authentication PRD  
**Description:** An admin unlocks a temporarily or permanently locked account, including that of a fellow Bank Administrator.  
**Main flow:**
1. The button is active only while the account is locked.
2. The dialog names the lockout type and reminds the admin to confirm the requester's identity, then asks for a reason.
3. Once done, the status is reloaded.

**Alternative flow:** When the account is also suspended, the dialog explains that the user still cannot log in.  
**Exception flow:** `ERR-ADM-005` → reload the status; `ERR-ADM-006` → show the waiting time from `retry_after`; `ERR-ADM-004` → explain that another admin is needed.

## 8.6 Licenses

### FR-LCS-001: Viewing the Catalog and Licenses
**Priority:** Must · **Screen:** SCR-08, SCR-16, SCR-17 · **Source:** FR-CAT-001, FR-LIC-001, FR-AUD-001 Product License PRD  
**Description:** Search licenses by corporate, product, effective status, or end date.  
**Main flow:**
1. The effective status is shown as returned by the module and is not recomputed in the portal.
2. The ready-made "ending within 30 days" filter uses `ends_before`.

**Alternative flow:** When the corporate is not `ACTIVE`, its status appears next to the license status.  
**Exception flow:** `ERR-PL-001` → not found page.

### FR-LCS-002: Submitting License Changes
**Priority:** Must · **Screen:** SCR-17 · **Source:** FR-LIC-003 to FR-LIC-007 Product License PRD  
**Description:** Grant, change, extend, suspend, reactivate, or terminate a license.  
**Main flow:**
1. `RETIRED` products and products already owned cannot be selected.
2. Included features appear checked and locked; optional features can be selected.
3. Dates are chosen in Asia/Jakarta; an empty end date is written as "no end date".

**Exception flow:** `ERR-PL-003` → a link to the existing license through `data.license_id`; `ERR-PL-004` → attached to the dates; `ERR-PLR-010` → the agreement reference is required.

## 8.7 Workflow Definitions

### FR-WFD-001: Viewing Definitions
**Priority:** Must · **Screen:** SCR-18 · **Source:** FR-DEF-001, FR-DEF-002 Workflow PRD  
**Description:** Shows definitions per transaction type, including inactive ones, with their versions.  
**Main flow:**
1. Stages are shown in order with their quorum bounds.
2. Earlier versions can be opened for reading.

**Exception flow:** `ERR-WFL-003` → not found page.

### FR-WFD-002: Submitting Definition Changes
**Priority:** Must · **Screen:** SCR-19 · **Source:** FR-DEF-004, FR-DEF-005 Workflow PRD  
**Description:** Create, change, or deactivate a definition with its full content.  
**Main flow:**
1. The transaction type cannot be changed after creation.
2. The form explains that configurations already active stay in effect.
3. The request is sent with a reason.

**Alternative flow:** There are no server drafts; the portal warns when the user leaves a filled form.  
**Exception flow:** `ERR-WFL-007` → each violation is attached to its stage; `ERR-WFA-010` → a link to the open request.

## 8.8 Business Rules

The following are portal behavior rules. Domain business rules stay in the module PRDs.

| ID | Rule | Status |
|---|---|---|
| BR-BAP-001 | The portal never decides permissions; a module's refusal always stands | [C] |
| BR-BAP-002 | Access Tokens and Refresh Tokens are never sent to the browser | [C] |
| BR-BAP-003 | An approval always uses the digest from the displayed screen, never one fetched again by the BFF | [P] |
| BR-BAP-004 | Calls that change data are never retried automatically | [P] |
| BR-BAP-005 | A failure to load is always distinguished from empty data | [P] |
| BR-BAP-006 | Background updates do not count as user activity | [C] |
| BR-BAP-007 | Amounts are never converted to floating-point numbers | [P] |
| BR-BAP-008 | Times are shown in Asia/Jakarta and labelled WIB | [P] |
| BR-BAP-009 | Personal data is not written to URLs, logs, telemetry, or browser storage | [P] |
| BR-BAP-010 | Values the portal does not know (status, warning, path) are shown as is, not hidden | [P] |
| BR-BAP-011 | Every request on a corporate user is marked bank-assisted and requires a letter number | [C] |

---

# 9. User Stories & Acceptance Criteria

## US-BAP-001 — Entering the Portal
**As a** Bank Administrator, **I want** to log in with a password and MFA, **so that** only I can use my account.

**Requirements:** FR-SES-001, FR-SES-002

**Acceptance Criteria:**
- **Given** correct credentials, **When** I enter a valid TOTP code, **Then** the Inbox opens and a new session cookie is created.
- **Given** I am logged in, **When** I inspect browser storage and responses, **Then** there is no Access Token or Refresh Token.

**Negative scenarios:**
- Wrong username or password → the same message for both.
- The MFA step is left for more than 10 minutes → back to login.

## US-BAP-002 — Staying Logged In While Working
**As a** Bank Administrator, **I want** the session to continue while I work, **so that** my input is not lost.

**Requirements:** FR-SES-004

**Acceptance Criteria:**
- **Given** I fill in a form for 20 minutes without changing pages, **When** I submit, **Then** the submission succeeds without logging in again.
- **Given** I leave my computer on an onboarding screen that updates itself, **When** 15 minutes pass, **Then** the session still ends.

**Negative scenarios:**
- Two tabs refresh at once → only one refresh is sent to Authentication and the session is not revoked.

## US-BAP-003 — Finding Work
**As a** signer, **I want** to see every request waiting for me in one place, **so that** none of them expire.

**Requirements:** FR-INB-001

**Acceptance Criteria:**
- **Given** there are requests in Corporate and Product License, **When** I open the Inbox, **Then** both appear, ordered by nearest deadline.
- **Given** Product License is unavailable, **When** I open the Inbox, **Then** Corporate requests still appear with a note that license requests could not be loaded.

**Negative scenarios:**
- Requests I created myself → not in the "Waiting for Me" tab.

## US-BAP-004 — Approving with Confidence
**As a** signer, **I want** to see differences and warnings before approving, **so that** I know the effect of my decision.

**Requirements:** FR-INB-002, FR-INB-003

**Acceptance Criteria:**
- **Given** a request turns off mandatory MFA, **When** I open it, **Then** the `MFA_WEAKENED` warning appears as a sentence above the differences.
- **Given** the content I see is unchanged, **When** I approve, **Then** the digest from that screen is sent and the result is shown.

**Negative scenarios:**
- Digest mismatch → nothing is approved and the latest content is loaded to be read again.
- Another signer has already decided → that decision is shown, not a generic error.

## US-BAP-005 — Registering a Corporate
**As a** maker, **I want** to fill in the registration in steps and save it, **so that** I can wait for missing documents.

**Requirements:** FR-CRP-002, FR-CRP-003

**Acceptance Criteria:**
- **Given** I have filled in only two steps, **When** I save and open it tomorrow, **Then** my input is back as it was.
- **Given** the second admin's email is already used, **When** I submit, **Then** the error appears on the second admin's email and the other input remains.

**Negative scenarios:**
- The same draft is changed in another tab → I am asked to choose, and no input is lost.

## US-BAP-006 — Completing Onboarding
**As a** maker, **I want** to know why onboarding stopped, **so that** I can fix it.

**Requirements:** FR-CRP-004

**Acceptance Criteria:**
- **Given** onboarding is `ACTION_REQUIRED` at the Identity step, **When** I open the onboarding tab, **Then** the rejected admins and fields are named along with the option to correct them.

**Negative scenarios:**
- Another admin has already resumed onboarding → the latest status appears.

## US-BAP-007 — Adding a Bank Admin
**As a** maker, **I want** to be guided through creating the identity and then its role, **so that** the new admin can actually work.

**Requirements:** FR-USR-002, FR-USR-004

**Acceptance Criteria:**
- **Given** the identity has been signed, **When** I open its detail, **Then** the portal shows that it has no role yet and offers to submit one.

**Negative scenarios:**
- Selecting both `bank_maker` and `bank_signer` → refused on the form, and the module still refuses it if sent.

## US-BAP-008 — Helping a Corporate
**As a** maker, **I want** to change a corporate user based on an official letter, **so that** a corporate that lost its admins can recover.

**Requirements:** FR-USR-002, FR-USR-004, FR-USR-005, FR-USR-006, FR-USR-007

**Acceptance Criteria:**
- **Given** I open a corporate user, **When** I submit a change, **Then** the letter number is required and the form is marked bank-assisted.
- **Given** the user has account access, **When** their role change is approved, **Then** their account access does not change.
- **Given** the user's account is permanently locked, **When** I unlock it with a reason, **Then** the user can log in again without a request.

**Negative scenarios:**
- No letter number → cannot be submitted.

## US-BAP-009 — Granting and Extending Licenses
**As a** maker, **I want** to see licenses that end soon, **so that** the corporate's service is not interrupted.

**Requirements:** FR-LCS-001, FR-LCS-002

**Acceptance Criteria:**
- **Given** a license ends in 20 days, **When** I choose "ending within 30 days", **Then** that license appears and can be extended directly.

**Negative scenarios:**
- The product is already owned → the portal offers to open the existing license.

## US-BAP-010 — Managing Workflow Definitions
**As a** maker, **I want** to change workflow bounds per transaction type, **so that** the bank's minimum controls are met.

**Requirements:** FR-WFD-001, FR-WFD-002

**Acceptance Criteria:**
- **Given** I raise the minimum quorum, **When** I submit, **Then** the portal explains that active configurations do not change immediately.

**Negative scenarios:**
- Leaving a filled form → a warning appears first.

## US-BAP-011 — Working Within My Role
**As a** viewer, **I want** to see only what I can use, **so that** I do not attempt actions that will be refused.

**Requirements:** FR-NAV-001

**Acceptance Criteria:**
- **Given** I hold only `bank_viewer`, **When** I open a corporate detail, **Then** there are no change, approve, or cancel buttons.

**Negative scenarios:**
- I open a form address directly → a not-authorized page, and the module still refuses if a call is sent.

## 9.1 Traceability

| Requirement | Priority | User story | Rule |
|---|---|---|---|
| FR-SES-001 | Must | US-BAP-001 | BR-BAP-002 |
| FR-SES-002 | Must | US-BAP-001 | BR-BAP-002 |
| FR-SES-003 | Must | US-BAP-007 | BR-BAP-009 |
| FR-SES-004 | Must | US-BAP-002 | BR-BAP-006 |
| FR-SES-005 | Must | US-BAP-001 | BR-BAP-009 |
| FR-SES-006 | Should | US-BAP-001 | BR-BAP-002 |
| FR-NAV-001 | Must | US-BAP-011 | BR-BAP-001 |
| FR-NAV-002 | Must | US-BAP-003 | BR-BAP-009 |
| FR-INB-001 | Must | US-BAP-003 | BR-BAP-005 |
| FR-INB-002 | Must | US-BAP-004 | BR-BAP-010 |
| FR-INB-003 | Must | US-BAP-004 | BR-BAP-003, BR-BAP-004 |
| FR-INB-004 | Must | US-BAP-004 | BR-BAP-004 |
| FR-CRP-001 | Must | US-BAP-005 | BR-BAP-005 |
| FR-CRP-002 | Must | US-BAP-005 | BR-BAP-004, BR-BAP-007 |
| FR-CRP-003 | Should | US-BAP-005 | BR-BAP-009 |
| FR-CRP-004 | Must | US-BAP-006 | BR-BAP-006 |
| FR-CRP-005 | Must | US-BAP-005 | BR-BAP-004, BR-BAP-007 |
| FR-USR-001 | Must | US-BAP-007, US-BAP-008 | BR-BAP-005 |
| FR-USR-002 | Must | US-BAP-007, US-BAP-008 | BR-BAP-011 |
| FR-USR-003 | Should | US-BAP-008 | BR-BAP-009 |
| FR-USR-004 | Must | US-BAP-007, US-BAP-008 | BR-BAP-007, BR-BAP-011 |
| FR-USR-005 | Should | US-BAP-008 | BR-BAP-001 |
| FR-USR-006 | Should | US-BAP-008 | BR-BAP-001 |
| FR-USR-007 | Must | US-BAP-008 | BR-BAP-001 |
| FR-LCS-001 | Must | US-BAP-009 | BR-BAP-008 |
| FR-LCS-002 | Must | US-BAP-009 | BR-BAP-004, BR-BAP-008 |
| FR-WFD-001 | Must | US-BAP-010 | BR-BAP-010 |
| FR-WFD-002 | Must | US-BAP-010 | BR-BAP-004 |

---

# 10. Architecture

Networking, Kong, and the response contract follow the Platform Conventions. The Go service structure (§2 Platform Conventions) does not apply to the portal; its replacement is in §10.3.

## 10.1 Architectural Style

The portal is a single Laravel application that serves React pages through Inertia. Routes, sessions, and display authorization live on the server; React handles interaction. The browser never calls Kong or a module, and the portal has no public API.

```mermaid
flowchart TB
    subgraph Browser
        P["React pages"]
        C["Shared components"]
    end
    subgraph Laravel["Laravel BFF"]
        M["Middleware: session, CSRF, token refresh"]
        H["Controller per screen"]
        V["View model builder"]
        A["API client per module"]
    end
    R[("Redis")]
    K["Kong"]
    P --> C
    P -- "Inertia, session cookie" --> M
    M --> H
    H --> V
    V --> A
    M --> R
    A --> K
```

## 10.2 Technology Stack

| Layer | Technology | Reason |
|---|---|---|
| BFF | Laravel (PHP) | Already set in §3 Platform Conventions |
| UI bridge | Inertia | React pages without building a separate API for the browser |
| UI | React and TypeScript | Multi-step forms and the difference view need rich interaction [C] |
| Build | Vite | Ships with Laravel |
| Tables and forms | TanStack Table, React Hook Form, Zod | Types and format validation in one place |
| Styling | Tailwind CSS with Radix UI-based components | Basic accessibility is already handled |
| Sessions and cache | Redis 7 | Same as the platform |
| Testing | Pest, Vitest, Testing Library, Playwright, axe | From unit tests to full flows |
| Observability | OpenTelemetry | One trace from the portal to the modules |

Versions are set when the repository is created: the stable release still supported at that time.

## 10.3 Directory Structure

```
app/
  Http/Controllers/{Auth,Inbox,Corporate,User,License,Workflow,Account}/
  Http/Middleware/            # EnsurePortalSession, RefreshAccessToken, SecurityHeaders
  Integrations/
    Kong/                     # Base HTTP client: headers, timeouts, envelope, errors
    {Authentication,Identity,Authority,Corporate,ProductLicense,Workflow}/
                              # Client, DTO, Mapper per module
  Requests/                   # RequestSummary, RequestDetail, request adapter per module
  Session/                    # Portal Session, refresh lock, Pre-Login Session
resources/js/
  pages/                      # One folder per screen
  components/                 # Shared components (§7.4)
  lib/                        # Money and date formats, status and error dictionaries
  locales/{id,en}/
tests/{Feature,Contract,Browser}/
```

Requests from the five modules are handled through one adapter interface (`list`, `get`, `approve`, `reject`, `cancel`). A new module only needs one more adapter and its dictionary.

## 10.4 API Client Rules

| Rule | Value |
|---|---|
| Address | Kong only, through environment configuration |
| Headers | `Authorization: Bearer` (or `Basic` on routes without a token, §5.3 Platform Conventions), `X-Client-IP`, `X-Request-Id`, `traceparent`, and the user's `User-Agent` and `Accept-Language` |
| Timeouts | Connect 2 seconds; read 5 seconds; write 15 seconds |
| Retries | `GET` is retried once on network errors, 502, and 503; writes are never retried |
| Success test | `code` equals `"00"`, not the HTTP status, because business errors use HTTP 200 |
| Data types | DTOs convert strings to the right types; amounts remain strings |
| Parallelism | Calls that do not depend on each other are sent together |

**Uncertain write results.** When a write times out, the portal does not report a failure. It shows "status could not be confirmed yet", then checks the request list or its detail. Modules prevent duplicate requests, because a subject may have only one `PENDING` request.

## 10.5 Deployment

- One `bank-admin-portal` container in `docker-compose`, plus an ingress reachable only from the bank's VPN.
- The application is stateless; all state is in Redis, so instances can be added.
- The `bank-admin-bff` secret is supplied through an environment variable and is not written in the repository.
- Browser assets are named by content and served from the same origin; no third-party CDN.
- After a release, Inertia detects the new asset version and reloads the page on the next navigation, not while a form is being filled in.

---

# 11. API Integration

This section maps screens to endpoints. Request and response shapes and validation rules are in §11 of the module PRDs and are not copied. The BFF calls every endpoint through Kong.

## 11.1 Authentication

Reference: §11.1–§11.6 and §11.8 Authentication PRD. Prefix `/api/v1/auth`.

| Screen | Endpoint | Errors handled specifically |
|---|---|---|
| SCR-01 | `POST /admin/login` | `ERR-LOGIN-001`, `ERR-LOGIN-003`, `ERR-RATE-001` |
| SCR-02 | `POST /mfa/otp/sms`, `POST /mfa/otp/wa` | `ERR-MFA-004`, `ERR-MFA-008`, `ERR-MFA-011` |
| SCR-02 | `POST /mfa/verify` | `ERR-MFA-001`, `ERR-MFA-002`, `ERR-MFA-004`, `ERR-LOGIN-004` |
| SCR-03 | `POST /setup/password` | `ERR-SETUP-001`, `ERR-SETUP-002`, `ERR-PWD-001..009` |
| SCR-03 | `POST /setup/phone/send`, `POST /setup/phone/verify` | `ERR-SETUP-001`, `ERR-SETUP-002`, `ERR-CONTACT-001..004` |
| SCR-03 | `POST /setup/mfa/enroll`, `POST /setup/mfa/confirm`, `POST /setup/complete` | `ERR-SETUP-001`, `ERR-SETUP-002`, `ERR-MFA-001` |
| SCR-04 | `POST /admin/password/forgot` | `ERR-RATE-001` |
| SCR-04 | `POST /password/reset` | `ERR-PWD-001..009`, `ERR-PWD-011..013` |
| All | `POST /token/refresh` | `ERR-TOKEN-001..003` |
| All | `POST /logout` | — |
| SCR-20 | `POST /password/change` | `ERR-PWD-001..010` |
| SCR-20 | `GET /mfa/factors`, `POST /mfa/totp/enroll`, `POST /mfa/totp/confirm`, `DELETE /mfa/factors/{factor_id}` | — |
| SCR-20 | `POST /mfa/fido2/register/begin`, `POST /mfa/fido2/register/complete` | — |
| SCR-20 | `GET /devices`, `PATCH /devices/{device_id}`, `DELETE /devices/{device_id}` | — |
| SCR-20 | `GET /sessions`, `DELETE /sessions/{session_id}` | — |
| SCR-13 | `GET /admin/users/{identity_id}/security` | `ERR-ADM-001`, `ERR-ADM-007` |
| SCR-13 | `DELETE /admin/users/{identity_id}/sessions`, `POST /admin/users/{identity_id}/force-password-change` | `ERR-ADM-001..004`, `ERR-ADM-007` |
| SCR-13 | `POST /admin/users/{identity_id}/unlock` | `ERR-ADM-001..007` |

`POST /admin/login`, `POST /mfa/verify`, `POST /setup/*`, `POST /admin/password/forgot`, `POST /password/reset`, and `POST /token/refresh` use the `bank-admin-bff` client credentials.

## 11.2 Corporate

Reference: §11.2 Corporate PRD. Prefix `/api/v1/corporate/admin`.

| Screen | Endpoint | ID | Permission |
|---|---|---|---|
| SCR-07 | `GET /corporates` | API-CORP-01 | `corporate.admin.read` |
| SCR-08, SCR-11 | `GET /corporates/{corporate_id}` | API-CORP-02 | `corporate.admin.read` |
| SCR-08 | `GET /corporates/{corporate_id}/history` | API-CORP-03 | `corporate.admin.read` |
| SCR-08 | `GET /corporates/{corporate_id}/onboarding` | API-CORP-04 | `corporate.admin.read` |
| SCR-08 | `POST /corporates/{corporate_id}/onboarding/resume` | API-CORP-05 | `corporate.change.submit` |
| SCR-09, SCR-11 | `POST /change-requests` | API-CORP-06 | `corporate.change.submit` |
| SCR-05 | `GET /change-requests` | API-CORP-07 | `corporate.admin.read` |
| SCR-06 | `GET /change-requests/{request_id}` | API-CORP-08 | `corporate.admin.read` |
| SCR-06 | `POST /change-requests/{request_id}/approve` | API-CORP-09 | `corporate.change.approve` |
| SCR-06 | `POST /change-requests/{request_id}/reject` | API-CORP-10 | `corporate.change.approve` |
| SCR-06 | `POST /change-requests/{request_id}/cancel` | API-CORP-11 | `corporate.change.submit` |
| SCR-09, SCR-10, SCR-11 | `/change-request-drafts` (create, list, read, save, discard) | API-CORP-13..17 | `corporate.change.submit` |

## 11.3 Identity

Reference: §11.3 and §11.4 Identity PRD. Prefix `/api/v1/identity`.

| Screen | Endpoint | Permission |
|---|---|---|
| SCR-12 | `GET /admin/bank-users` | `identity.admin.read` |
| SCR-08 | `GET /admin/corporates/{corporate_id}/users` | `identity.admin.read` |
| SCR-08 | `GET /admin/corporates/{corporate_id}/api-clients` and `/{identity_id}` | `identity.admin.read` |
| SCR-08 | `GET /admin/corporates/{corporate_id}/change-requests` | `identity.admin.read` |
| SCR-13, SCR-14 | `GET /admin/users/{identity_id}` | `identity.admin.read` |
| SCR-13 | `POST /admin/users/{identity_id}/national-id/reveal` | `identity.pii.reveal` |
| SCR-05 | `GET /admin/change-requests` | `identity.admin.read` |
| SCR-06 | `GET /admin/change-requests/{request_id}` | `identity.admin.read` |
| SCR-14 | `POST /admin/change-requests` | `identity.request.submit` |
| SCR-06 | `POST /admin/change-requests/{request_id}/sign`, `/reject` | `identity.request.sign` |
| SCR-06 | `POST /admin/change-requests/{request_id}/cancel` | `identity.request.submit` |
| SCR-20 | `GET /me`, `POST /me/contacts/verify`, `POST /me/contacts/resend` | Login only |

Requests created by corporate admins can be read, but their decision buttons are not shown. The proposed email and phone are shown in full only while the request is `PENDING`.

## 11.4 Authority

Reference: §11.2 and §11.3 Authority PRD. Prefix `/api/v1/authority/admin`, except `GET /me`.

| Screen | Endpoint | ID | Permission |
|---|---|---|---|
| All | `GET /api/v1/authority/me` | API-AZ-01 | Login only |
| SCR-15 | `GET /roles` | API-AZ-12 | `authority.admin.read` |
| SCR-08, SCR-12 | `GET /users` | API-AZ-13 | `authority.admin.read` |
| SCR-13, SCR-15 | `GET /users/{identity_id}` and `/history` | API-AZ-14 | `authority.admin.read` |
| SCR-08, SCR-12 | `GET /scopes` | API-AZ-15 | `authority.admin.read` |
| SCR-15 | `POST /change-requests` | API-AZ-16 | `authority.change.submit` |
| SCR-05, SCR-06 | `GET /change-requests` and `/{request_id}` | API-AZ-17 | `authority.admin.read` |
| SCR-06 | `POST /change-requests/{request_id}/approve`, `/reject`, `/cancel` | API-AZ-18 | `authority.change.approve`, `authority.change.submit` |

API-AZ-18 applies only to requests created by the bank. Requests created by corporate admins can be read, but their decision buttons are not shown.

## 11.5 Product License

Reference: §11.2 Product License PRD. Prefix `/api/v1/license/admin`.

| Screen | Endpoint | ID | Permission |
|---|---|---|---|
| SCR-16, SCR-17 | `GET /products` | API-PL-01 | `license.admin.read` |
| SCR-08, SCR-16 | `GET /licenses` | API-PL-02 | `license.admin.read` |
| SCR-17 | `GET /licenses/{license_id}` and `/history` | API-PL-03, API-PL-04 | `license.admin.read` |
| SCR-17 | `POST /change-requests` | API-PL-05 | `license.change.submit` |
| SCR-05, SCR-06 | `GET /change-requests` and `/{request_id}` | API-PL-06, API-PL-07 | `license.admin.read` |
| SCR-06 | `POST /change-requests/{request_id}/approve`, `/reject` | API-PL-08, API-PL-09 | `license.change.approve` |
| SCR-06 | `POST /change-requests/{request_id}/cancel` | API-PL-10 | `license.change.submit` |

## 11.6 Workflow

Reference: §11.5 Workflow PRD. Prefix `/api/v1/workflow/admin`.

| Screen | Endpoint | Permission |
|---|---|---|
| SCR-09, SCR-11, SCR-15, SCR-18 | `GET /definitions` | `workflow.definition.read` |
| SCR-18 | `GET /definitions/{definition_id}/versions` | `workflow.definition.read` |
| SCR-19 | `POST /definition-changes` | `workflow.definition.submit` |
| SCR-05, SCR-06 | `GET /approvals` and `/{approval_id}` | `workflow.definition.read` |
| SCR-06 | `POST /approvals/{approval_id}/approve`, `/reject` | `workflow.definition.approve` |
| SCR-06 | `POST /approvals/{approval_id}/cancel` | `workflow.definition.submit` |

## 11.7 Request Error Mapping

| Situation | Identity | Corporate | Authority | Product License | Workflow | Portal behavior |
|---|---|---|---|---|---|---|
| Not found | `ERR-CR-001` | `ERR-CCR-001` | `ERR-ACR-001` | `ERR-PLR-001` | `ERR-WFA-001` | Not found page |
| Own request | `ERR-CR-002` | `ERR-CCR-002` | `ERR-ACR-002` | `ERR-PLR-002` | `ERR-WFA-002` | Explain that the signer must be someone else |
| Signer is the subject | `ERR-CR-003` | — | `ERR-ACR-003` | — | — | Explain that another signer is needed |
| Already decided | `ERR-CR-004` | `ERR-CCR-003` | `ERR-ACR-004` | `ERR-PLR-003` | `ERR-WFA-003` | Reload and show the decision |
| Digest mismatch | `ERR-CR-005` | `ERR-CCR-004` | `ERR-ACR-005` | `ERR-PLR-004` | `ERR-WFA-004` | Reload and ask for a fresh read |
| Stale | `ERR-CR-005` | `ERR-CCR-006` | `ERR-ACR-007` | `ERR-PLR-006` | `ERR-WFA-006` | Offer the maker a new request |
| Expired | `ERR-CR-006` | `ERR-CCR-005` | `ERR-ACR-006` | `ERR-PLR-005` | `ERR-WFA-005` | Offer the maker a new request |
| Not authorized | `ERR-CR-007` | `ERR-CCR-007` | `ERR-ACR-008` | `ERR-PLR-007` | `ERR-WFA-007` | Explain and renew the permission list |
| Permission cannot be checked | `ERR-CR-008` | `ERR-CCR-008` | — | `ERR-PLR-007` | `ERR-WFA-008` | Offer to try again |
| AAL2 required | `ERR-CR-009` | `ERR-CCR-009` | `ERR-ACR-009` | `ERR-PLR-008` | `ERR-WFA-009` | Ask for a new login with MFA |
| Request still open | `ERR-CR-012` | `ERR-CCR-010` | `ERR-ACR-010` | `ERR-PLR-009` | `ERR-WFA-010` | Link to the open request |
| Letter number missing | `ERR-CR-010` | — | `ERR-ACR-011` | — | — | Mark the letter number field |

Identity uses one code for digest mismatch and stale. The portal reloads the detail, then tells them apart from the request status. Product License uses one code for not authorized and permission that cannot be checked, so the message names both possibilities.

## 11.8 Warning Dictionary

| Code | Module | Sentence on screen |
|---|---|---|
| `MFA_WEAKENED` | Corporate | Mandatory MFA for this corporate will be turned off |
| `NO_LIMITS` | Corporate, Authority | There are no limits yet; transactions will be refused |
| `LIMIT_REMOVED` | Corporate | A limit is being removed; transactions of that type will be refused |
| `FINAL_ACTION` | Corporate, Product License | This action cannot be undone |
| `NO_ACCOUNTS` | Authority | The user has no account access yet |
| `LIMIT_RAISED` | Authority | The user's limit is being raised |
| `ADMIN_ROLE_GRANTED` | Authority | The user will become an admin |
| `NO_END_DATE` | Product License | The license has no end date |
| `FEATURE_REMOVED` | Product License | A feature will no longer be available |
| `PERIOD_SHORTENED` | Product License | The validity period is getting shorter |

Codes not yet in the dictionary are still shown with their code (BR-BAP-010).

## 11.9 General Error Categories

| Category | Trigger | Portal behavior |
|---|---|---|
| Validation | `ERR-REQUEST-003` | Attached to fields using `data`; focus moves to the first error |
| Business rule | Other module codes | Message above the form; input is kept |
| Session ended | HTTP 401, `code_client` `"05"` | Log in again, then return to the original screen |
| Rate limit | HTTP 429 | Countdown before the user can try again |
| Module outage | HTTP 5xx, timeout | That part of the screen shows a retry button and `trace_id` |
| Misconfiguration | HTTP 401 or 403 from Kong's `basic-auth` or `acl` | A generic outage message and an alert to the portal team |

The portal picks error text by `code` so that it is available in both languages. When a `code` is not in the dictionary, the module's `title` and `detail` are used.

---

# 12. Session and State

## 12.1 Storage in Redis

| Key | Content | Lifetime |
|---|---|---|
| `bap:prelogin:{id}` | `mfa_session_token` or `setup_token`, available factors, remaining steps, destination after login | 10 minutes for MFA (`mfa_session_expires_in`); 30 minutes for account setup (`setup_expires_in`) |
| `bap:session:{id}` | Access Token, Refresh Token, expiry times, `session_id`, `identity_id`, roles, permissions, last activity time | Until the session's absolute limit, at most 8 hours |
| `bap:refresh-lock:{id}` | Lock so that only one refresh runs per session | 20 seconds |
| `bap:cache:{group}:{key}` | Reference data (§12.3) | Per group |

Tokens are encrypted with the application key before being written to Redis. The portal's Redis uses its own credentials. When Redis is unavailable, the portal refuses logins and new calls; there is no fallback to tokens in cookies.

## 12.2 Cookies

| Cookie | Content | Attributes |
|---|---|---|
| `__Host-bap_prelogin` | Pre-Login Session ID | `HttpOnly`, `Secure`, `SameSite=Strict`, same lifetime as the Pre-Login Session |
| `__Host-bap_session` | Portal Session ID | `HttpOnly`, `Secure`, `SameSite=Strict`, never past the absolute limit |

The pre-login cookie is separate from the session cookie, so the rules in §16.7 of the Authentication PRD still hold: the session cookie is written only after MFA and account setup are complete, and its ID is always new.

## 12.3 Browser State and Cache

| Data | Location | Rule |
|---|---|---|
| Filters, page, and tab | URL | No personal data; user name searches are sent to the BFF in the body |
| Form input | Page memory | Lost when the tab closes; drafts exist only in Corporate |
| Product catalog, role catalog | Redis cache | 5 minutes |
| Transaction types from definitions | Redis cache | 5 minutes |
| Corporate names and user names | Redis cache | 1 minute |
| Requests, authority, status, and limits | Not cached | Always fetched from the module |

Pages with a session are sent with `Cache-Control: no-store`, so the back button after logout does not show data.

## 12.4 Links from Email

`SameSite=Strict` cookies are not sent when the portal is opened from a web-based email application, so a logged-in user would appear logged out. Email links therefore go to `/open?to=<address>`: a page with no data that moves the user to their destination from within the portal's origin, so the cookie is sent. The `to` value is accepted only when it is a path in the screen list in §7.2.

---

# 13. Telemetry and UI Activity Trail

The portal publishes no domain events and is not connected to Kafka. Evidence of who changed what is in the modules' histories. The telemetry below is only for understanding usage and outages.

| Event | Emitted when | Attributes |
|---|---|---|
| `portal.login_completed` | A Portal Session is created | Factor type |
| `portal.session_ended` | A session ends | Cause: logout, idle, absolute, revoked |
| `portal.screen_viewed` | A screen is opened | `SCR-xx`, load time |
| `portal.request_submitted` | A module accepts a request | Module, type |
| `portal.request_decided` | A module accepts a decision | Module, decision, how long the request was open |
| `portal.digest_mismatch` | A digest is refused | Module |
| `portal.api_failed` | A call fails | Module, endpoint, `code`, `trace_id` |
| `portal.unknown_value` | An unknown value is displayed | Kind and value |
| `portal.mfa_bypass_rejected` | Authentication returns a login without MFA | — (security event) |

**Rules:**
- Attributes contain only codes and IDs; no names, emails, numbers, form content, or reasons.
- `identity_id` exists only in server logs, not in browser telemetry.
- Telemetry is sent to the portal's own origin; no third-party analytics tools.
- `X-Request-Id` and `traceparent` connect one click to the modules. The `trace_id` is shown on errors so it can be quoted to the support team.

---

# 14. Screen States

## 14.1 Screen Section Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Loading
    Loading --> Filled : Data received
    Loading --> Empty : Success without data
    Loading --> Error : Failure or timeout
    Loading --> NotAuthorized : Refused by module
    Error --> Loading : Retry
    Filled --> Loading : Filter changed or reloaded
```

| State | Display |
|---|---|
| Loading | Page skeleton after 300 ms; old content stays visible during a reload |
| Empty | An explanation and the next step; distinguishes no data yet from a filter without results |
| Error | Message, retry button, and `trace_id`; other sections keep working |
| Not authorized | The permission needed, without revealing the data |

## 14.2 Request Form Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Editing
    Editing --> Reviewing : Format valid
    Reviewing --> Editing : Back
    Reviewing --> Sending : Submit
    Sending --> Submitted : Code 00
    Sending --> Editing : Validation or rule error
    Sending --> Uncertain : Timeout
    Uncertain --> Submitted : Request found
    Uncertain --> Reviewing : Request does not exist
    Submitted --> [*]
```

During `Sending`, the button is disabled. Users who leave the form in `Editing` or `Reviewing` are warned.

## 14.3 Request Status Dictionary

| Status in the UI | Identity | Other modules | Possible actions |
|---|---|---|---|
| Waiting for a decision | `PENDING` | `PENDING` | Signer: approve, reject. Maker: cancel |
| Approved | `SIGNED` | `APPROVED` | Open the subject |
| Rejected | `REJECTED` | `REJECTED` | Maker: submit again |
| Cancelled | `CANCELLED` | `CANCELLED` | Maker: submit again |
| Expired | `EXPIRED` | `EXPIRED` | Maker: submit again |
| Stale | `STALE` | `STALE` | Maker: submit again |

## 14.4 Portal Session Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PreLogin : Password correct
    PreLogin --> Setup : SETUP_REQUIRED
    PreLogin --> Active : MFA complete
    PreLogin --> [*] : 10 minutes pass
    Setup --> Active : All steps complete
    Setup --> [*] : 30 minutes pass
    Active --> Active : Refresh because of activity
    Active --> Warning : 2 minutes before idle runs out
    Warning --> Active : Continue
    Warning --> Ended : No response
    Active --> Ended : Logout, revoked, or absolute limit
    Ended --> [*]
```

A session that ends while a form is filled opens a login dialog on top of the page, so input in memory remains as long as the tab is not closed. The input is reused only when the user who logs in is the same person.

---

# 15. Sequence Diagrams

Kong is left out of some diagrams for brevity; every BFF call still goes through it.

## 15.1 Login with MFA

```mermaid
sequenceDiagram
    actor U as Bank Administrator
    participant W as Browser
    participant L as Laravel BFF
    participant R as Redis
    participant A as Authentication
    U->>W: Username and password
    W->>L: POST /login
    L->>A: POST /auth/admin/login (Basic, X-Client-IP)
    A-->>L: MFA_REQUIRED, mfa_session_token
    L->>R: Store Pre-Login Session
    L-->>W: Pre-login cookie, open SCR-02
    U->>W: TOTP code
    W->>L: POST /login/mfa
    L->>A: POST /auth/mfa/verify (Basic)
    A-->>L: Access Token, Refresh Token
    L->>R: Delete Pre-Login Session, store Portal Session
    L-->>W: New session cookie, open Inbox
```

## 15.2 Concurrent Refresh

```mermaid
sequenceDiagram
    participant T1 as Call 1
    participant T2 as Call 2
    participant R as Redis
    participant A as Authentication
    T1->>R: Take refresh lock
    R-->>T1: Acquired
    T2->>R: Take refresh lock
    R-->>T2: Waiting
    T1->>A: POST /auth/token/refresh (Basic)
    A-->>T1: New tokens
    T1->>R: Store tokens, release lock
    T2->>R: Lock acquired, read session again
    R-->>T2: Tokens already new, no refresh
```

## 15.3 Inbox

```mermaid
sequenceDiagram
    actor S as Signer
    participant L as Laravel BFF
    participant C as Corporate
    participant I as Identity
    participant Z as Authority
    participant P as Product License
    participant F as Workflow
    S->>L: Open Inbox
    par Parallel, 5-second limit per module
        L->>C: GET /change-requests?actionable=true
    and
        L->>I: GET /admin/change-requests?signable=true
    and
        L->>Z: GET /change-requests?actionable=true
    and
        L->>P: GET /change-requests?actionable=true
    and
        L->>F: GET /admin/approvals?actionable=true
    end
    P--xL: Timeout
    L->>L: Unify, combine, order by expires_at
    L-->>S: Four modules shown, one marked as failed to load
```

## 15.4 Reviewing and Approving

```mermaid
sequenceDiagram
    actor S as Signer
    participant W as Browser
    participant L as Laravel BFF
    participant C as Corporate
    S->>W: Open request
    W->>L: GET /requests/corporate/{id}
    L->>C: GET /change-requests/{id}
    C-->>L: changes, warnings, content_digest D1
    L-->>W: Differences, warnings, D1
    S->>W: Approve
    W->>L: POST with D1
    L->>C: POST /change-requests/{id}/approve (D1)
    alt Digest matches
        C-->>L: APPROVED
        L-->>W: Result and applied time
    else ERR-CCR-004 or ERR-CCR-006
        C-->>L: Error
        L-->>W: Reload, ask for a fresh read
    end
```

## 15.5 Registration with Drafts

```mermaid
sequenceDiagram
    actor M as Maker
    participant L as Laravel BFF
    participant C as Corporate
    M->>L: Finish step 1
    L->>C: POST /change-request-drafts
    C-->>L: draft_id, revision 1
    M->>L: Finish step 2
    L->>C: PUT /change-request-drafts/{id} (revision 1)
    C-->>L: revision 2
    M->>L: Submit
    L->>C: POST /change-requests (full content, draft_id, draft_revision 2)
    alt Initial admin rejected
        C-->>L: ERR-CORP-006, violations
        L-->>M: Error on the related admin row
    else Accepted
        C-->>L: request_id, PENDING
        L-->>M: Request detail
    end
```

---

# 16. Security Design

## 16.1 Threat Model

| Threat | Example | Control |
|---|---|---|
| Token theft | XSS reads a token | Tokens only on the server (BR-BAP-002); `HttpOnly` cookies |
| XSS | A corporate name contains a script | React escaping, a ban on `dangerouslySetInnerHTML`, and CSP |
| CSRF | Another site triggers an approval | `SameSite=Strict`, Laravel CSRF token, and `X-Requested-With` |
| Session fixation | A session ID is planted before login | New ID after MFA; separate pre-login cookie |
| Clickjacking | Another site frames the portal | `frame-ancestors 'none'` |
| Approval of different content | Content changes after being read | Digest from the screen (BR-BAP-003) |
| Open redirect | `/open?to=` points to another site | Only paths in the screen list |
| Forged IP | An attacker sends `X-Forwarded-For` | `TrustProxies` limited to the ingress; a single `X-Client-IP` (§16.9 Authentication PRD) |
| Leaks through URLs or logs | A user name in a query | BR-BAP-009 |
| Malicious dependency | A compromised npm or Composer package | Lockfiles, CI scanning, and no third-party scripts |

XSS can still send calls on the user's behalf while the page is open. CSP is therefore mandatory, and dual control in the modules is the last layer.

## 16.2 Security Headers

| Header | Value |
|---|---|
| `Content-Security-Policy` | `default-src 'self'; script-src 'self' 'nonce-…'; style-src 'self' 'nonce-…'; img-src 'self' data:; connect-src 'self'; frame-ancestors 'none'; base-uri 'none'; form-action 'self'; object-src 'none'` |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `no-referrer` |
| `Permissions-Policy` | Camera, microphone, and location are off; WebAuthn only for the portal origin |
| `Cache-Control` | `no-store` for pages with a session |

`img-src data:` is needed for the TOTP QR code (`qr_code_data_url`).

## 16.3 Authorization

| Layer | Task |
|---|---|
| Ingress | Accepts only the bank's VPN network |
| Kong | Validates tokens and limits rates |
| BFF | Ensures a session exists; hides what cannot be used |
| Modules and Authority | The actual permission decision |

The BFF does not verify JWT signatures: in Phase 1 the HS256 secret is held only by Authentication and Kong. The BFF reads only tokens it received directly from Authentication.

## 16.4 Personal Data

- Personal data is loaded only on screens that need it; lists contain no contacts.
- Contacts and identity numbers are masked as returned by the modules.
- Recovery codes and full identity numbers are never stored by the portal.
- Inertia props contain only the fields the screen uses, because all props can be read from the browser.

---

# 17. Non-Functional Requirements

Figures without other notes are proposed targets [P], not SLAs. Values without a basis yet are written as TBD.

| ID | Aspect | Requirement | Target |
|---|---|---|---|
| NFR-BAP-01 | Performance | Largest Contentful Paint on the office network | p75 < 2.5 seconds |
| NFR-BAP-02 | Performance | Interaction to Next Paint | p75 < 200 ms |
| NFR-BAP-03 | Performance | Time added by the BFF beyond module time | p95 < 100 ms |
| NFR-BAP-04 | Performance | Inbox, including one slow module | Shown in ≤ 6 seconds |
| NFR-BAP-05 | Performance | Initial JavaScript after compression | < 250 KB |
| NFR-BAP-06 | Availability | Portal during bank working hours | 99.9% per month |
| NFR-BAP-07 | Reliability | One module being down does not break other modules' screens | 100% of test scenarios |
| NFR-BAP-08 | Accessibility | WCAG 2.2 level AA; every flow works with a keyboard | No serious violations in axe |
| NFR-BAP-09 | Compatibility | Last two versions of Chrome, Edge, and Firefox; screen width from 1280 px, still readable at 768 px | 100% of Must flows |
| NFR-BAP-10 | Language | Indonesian (default) and English | 100% of portal text |
| NFR-BAP-11 | Security | Penetration tests cover XSS, CSRF, sessions, and token extraction | No open critical or high findings |
| NFR-BAP-12 | Scalability | Number of Bank Administrators active at once | TBD (OQ-03) |

## 17.1 Testing Strategy

| Layer | Coverage |
|---|---|
| Unit | Money and date formats, status and error dictionaries, and DTO mappers |
| Component | Difference view, decision panel, and forms, including error states |
| Contract | JSON examples from §11 of the module PRDs become API client fixtures; a mismatched change to an example fails CI |
| Feature | Controllers against a fake Kong: concurrent refresh, timeouts, and failing modules |
| Full flow | Playwright for AK-01 to AK-08 with two different users |
| Security | Checks that no response contains a token, plus header checks |
| Accessibility | axe on every screen; manual screen reader tests for SCR-06 and SCR-09 |

## 17.2 Portal-Specific Observability

| Metric | Proposed alert |
|---|---|
| Call failures per module | > 5% in 5 minutes |
| `portal.mfa_bypass_rejected` | Every occurrence |
| `ERR-TOKEN-003` on refresh | Every occurrence; indicates a failed refresh lock or a stolen token |
| `basic-auth` or `acl` refusals | Every occurrence |
| Unhandled JavaScript errors | An increase after a release |
| Redis unreachable | > 30 seconds |

---

# 18. Risks

| ID | Type | Risk | Impact | Likelihood | Mitigation | Owner |
|---|---|---|---|---|---|---|
| R-01 | Integration | The remaining contract gap (§20.4) is closed late, leaving security key login unavailable | Medium | Low | Close G-06 before security key enrollment is opened | Chief Architect |
| R-02 | Security | Signers approve without reading | High | Medium | Warnings above the differences; special confirmation for final actions; no bulk approval | Corporate Banking Operations |
| R-03 | Technical | Module contracts change without automatic detection (§4.2 Platform Conventions) | Medium | Medium | Contract tests from JSON examples and `portal.unknown_value` telemetry | Platform Engineering |
| R-04 | Security | The session store leaks | High | Low | Encrypted tokens, separate credentials, and mass revocation in Authentication | Security Architecture |
| R-05 | Technical | Two concurrent refreshes revoke the whole session | Medium | Medium | Per-session lock and a second read (§15.2) | Platform Engineering |
| R-06 | Operational | A list that failed to load is mistaken for empty | High | Medium | BR-BAP-005 | QA Lead |
| R-07 | Operational | The team must know both PHP and TypeScript | Medium | Medium | Keep the BFF thin; display logic in TypeScript | Platform Engineering |
| R-08 | Operational | Business rules are gradually rewritten in the portal | Medium | Medium | Portal validation is limited to format; checked in code review | Chief Architect |

---

# 19. Future Enhancements

| ID | Feature | Reason deferred | What to prepare |
|---|---|---|---|
| F-001 | Cross-module audit search | No Audit PRD yet | History per subject remains the main path |
| F-002 | Live updates without reloading | The stream consumer service does not exist yet (F-013 Authentication PRD) | The Inbox and onboarding are already separate from how their data is updated |
| F-003 | Bulk approval | Conflicts with per-request review | A risk decision from Security Architecture |
| F-004 | Changing account access | No Account Management PRD yet (G-08) | The authority form already carries account data |
| F-005 | Exporting lists to CSV | No policy yet on personal data in exported files | — |
| F-006 | Drafts in every module | Only Corporate has a draft API | The draft component is not tied to Corporate |
| F-007 | Summary dashboard | No aggregate endpoints yet | — |
| F-008 | A design system shared with Corporate Portal | Corporate Portal has not been designed | The components in §7.4 contain no bank logic |

---

# 20. Decision Status and Open Questions

## 20.1 Decisions

| ID | Decision | Status | Reference |
|---|---|---|---|
| D-01 | The portal uses Laravel as its BFF | Confirmed | §3 Platform Conventions |
| D-02 | The UI uses Inertia, React, and TypeScript | Confirmed | §10.2 |
| D-03 | Requests and approvals stay in the modules; the portal has no approval engine | Confirmed | §5.3 |
| D-04 | Every call goes through Kong over REST | Confirmed | §4.1 and §5.2 Platform Conventions |
| D-05 | Contract gaps are recorded in this document; module PRDs are changed after the details are approved | Confirmed | §20.4 |
| D-06 | One inbox for all modules | Proposed | FR-INB-001 |
| D-07 | No bulk approval in the MVP | Proposed | FR-INB-003 |
| D-08 | Two languages, with Indonesian as the default | Proposed | NFR-BAP-10 |

## 20.2 Architecture Decisions

| ID | Decision | Alternative not chosen | Status |
|---|---|---|---|
| AD-01 | Inertia and React | Livewire or Filament: fast for CRUD, limited for multi-step forms and the difference view | Confirmed |
| AD-02 | The inbox is combined when read | Copying requests into the portal: stale data and duplicated personal data | Proposed |
| AD-03 | No business database in the portal | Local role and audit tables: two sources of truth | Proposed |
| AD-04 | Pre-Login Session separate from the Portal Session | One session from the login page: conflicts with §16.7 Authentication PRD | Proposed |

## 20.3 Assumptions and Open Questions

| ID | Assumption | Effect if wrong |
|---|---|---|
| A-01 | Bank Administrators work from computers on the VPN | A phone layout must be designed |
| A-02 | `GET /authority/admin/roles` includes each role's permissions | SCR-15 shows only role names without their permissions; menus are not affected because they use `GET /authority/me` |
| A-03 | Notification can include portal links in request emails | Signers rely on the Inbox alone |

| ID | Question | Interim proposal |
|---|---|---|
| OQ-01 | Does the bank have brand guidelines and a design system? | Use a neutral, replaceable theme |
| OQ-02 | Should signers log in again before final actions? | No; bank admin sessions are always AAL2 |
| OQ-03 | How many Bank Administrators are there, and how many are active at once? | TBD |
| OQ-04 | Who unlocks a permanently locked Bank Administrator account? | Closed: another bank maker or signer (FR-USR-007); if all are locked, the emergency command in FR-LOGIN-008 Authentication PRD |

## 20.4 Changes Needed in Other PRDs

G-01 to G-05, G-07, and G-09 were applied on 2027-01-02:

| ID | PRD | Section | Change | Applied in |
|---|---|---|---|---|
| G-01 | Identity | §11.4 | Bank admin endpoints for identity detail, request detail and lists across corporates and the bank realm, API clients, and revealing identity numbers | Identity v0.3.0 |
| G-02 | Identity, Authority | §11.4; §11.1 | The `identity.admin.read` permission for reading identities, held by `bank_viewer`, `bank_maker`, and `bank_signer` | Identity v0.3.0, Authority v0.5.0 |
| G-03 | Authority | FR-ROL-003, §11.2 | `GET /me` accepts Bank Administration Portal tokens and returns `permissions` | Authority v0.6.0 |
| G-04 | Authentication, Identity | FR-LOGIN-007, §11.1; §11.5 | The `SETUP_REQUIRED` response, `/auth/setup/*` endpoints, and the `SendPhoneVerification` and `VerifyPhone` RPCs | Authentication v1.2.0, Identity v0.3.0 |
| G-05 | Authentication | FR-PWD-004, FR-PWD-005, §11.5 | `POST /admin/password/forgot` for the bank realm, reset tokens bound to a realm, and a link address per portal | Authentication v1.3.0 |
| G-07 | Authentication, Authority, Identity | FR-LOGIN-008, §11.8; §11.1; §11.5 | Account security status, force logout, force password change, unlock, and their permissions | Authentication v1.4.0, Authority v0.7.0, Identity v0.4.0 |
| G-09 | Workflow | §11.5 | `status`, `mine`, `actionable`, `page`, and `page_size` queries on `GET /admin/approvals` | Workflow v0.3.0 |

The following gaps are still open. The "Blocks" column shows requirements that cannot be completed until the gap is closed.

| ID | PRD | Section | Change needed | Blocks |
|---|---|---|---|---|
| G-06 | Authentication | §11.1 | Add FIDO2 challenge and verification endpoints for login; `/mfa/verify` only shows `code` | FR-SES-006 |
| G-08 | Account Management | No PRD yet | Provide a corporate's account list | F-004 |

---

**Document Control**

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1.0 | 2027-01-02 | Platform Architecture Team | Initial draft |
| 0.2.0 | 2027-01-02 | Platform Architecture Team | G-01, G-02, and G-04 closed: account setup flow, Identity endpoints for bank admins, and the `identity.admin.read` permission |
| 0.3.0 | 2027-01-02 | Platform Architecture Team | G-03, G-05, and G-09 closed: menus from `GET /authority/me`, bank realm forgot password, and Workflow submission filters |
| 0.4.0 | 2027-01-02 | Platform Architecture Team | G-07 and OQ-04 closed: account security panel, force logout, force password change, and unlock (FR-USR-005 to FR-USR-007) |

**Review Required From:** Security Architecture, Platform Engineering, Corporate Banking Operations, Compliance, QA Lead

**Approval Required From:** Chief Architect, CISO, Head of Product — Banking Platform
