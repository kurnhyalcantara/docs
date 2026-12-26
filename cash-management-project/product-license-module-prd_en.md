# Product Requirements Document
## Product License Module — Cash Management Platform (Corporate Banking)

**Document Version:** 0.1.0
**Classification:** Internal — Confidential
**Status:** Draft for Review
**Date:** 2026-12-26
**Related Documents:** `platform-conventions_en.md` (Backend Platform Conventions), `authority-module-prd_en.md` (Authority Module PRD), `corporate-module-prd_en.md` (Corporate Module PRD), `identity-module-prd_en.md` (Identity Module PRD), `authentication-module-prd_en.md` (Authentication Module PRD), `workflow-module-prd_en.md` (Workflow Module PRD)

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

The Product License Module is the single source of truth for **which bank products each corporate may use**: which product, with which features, and until when. Other modules ask it before opening a licensed capability.

This document is the last of three PRDs: Corporate, Authority, and Product License. The Identity and Authentication PRDs call the same context "Product Licensing". The module's technical name is shortened to `license` in paths, the gRPC package, events, and permissions.

## Background and Problem

Identity already requires `HasProduct` before an API client is registered, and Authentication requires a license check for premium MFA factors. No module answers either. Without this module, commercial rights would be hard-coded or mixed with user permissions, and the bank could not stop one product without touching every person's rights.

## Solution Principles

- **A license is not a permission** — a license gives a right to the corporate; who inside it may use the product is decided by Authority
- **No license means not available** — no product is active automatically when a corporate is created
- **Validity is computed when asked** — a license ends on time even if a scheduled process is late
- **Every change goes through dual control** — one Bank Administrator submits, another approves

## Scope Boundary

This module does **not** decide user permissions, limits, or transaction approval flows; compute prices, billing, or product usage; process transactions; or manage corporate data.

## Target Users

| User | Need |
|---|---|
| Bank Administrator | Grant, renew, suspend, and terminate licenses |
| Corporate Admin, Corporate SysAdmin | See which products they have and when they end |
| Corporate User | See only features available to their corporate |
| Other services | A fast answer on whether a product or feature is available |

## Key Outcomes

| Outcome | Measure |
|---|---|
| Products are used only by entitled corporates | 0 "available" answers for suspended, expired, or terminated licenses |
| No license changes without dual control | 100% of human changes have a different maker and signer |
| Licenses do not end without warning | Reminders are sent before every end date |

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
    PM["Product License Management"]
    PM --> A["Product Catalog"]
    PM --> B["License Management"]
    PM --> C["Change Control"]
    PM --> D["Entitlement Decisions"]
    A --> A1["Products and features"]
    B --> B1["Granting and renewal"]
    B --> B2["Suspension and termination"]
    B --> B3["Validity and reminders"]
    C --> C1["Dual control"]
    C --> C2["History"]
    D --> D1["Product available?"]
    D --> D2["Feature available?"]
```

## 2.2 Classification and Priority

| Capability | Type | Stage | Reason |
|---|---|---|---|
| Entitlement decisions | Supporting | MVP | Already required by Identity and Authentication |
| Granting, changing, and renewal | Supporting | MVP | The source of every decision |
| Suspension, reactivation, and termination | Supporting | MVP | The bank must be able to stop one product |
| Validity and reminders | Supporting | MVP | Licenses are tied to agreements |
| Change submission and approval | Supporting | MVP | Required for dual control |
| Product catalog | Supporting | MVP (read-only) | New products and features need a code release anyway |
| History | Generic | MVP | Audit and dispute needs |
| Catalog management through the portal | Supporting | Future (F-001) | Few products so far |
| Product-specific configuration | Supporting | Future (F-002) | No module needs it yet |
| Product requests by corporates | Supporting | Future (F-003) | The bank handles it outside the system first |

## 2.3 Evaluation of Capabilities in the Brief

| Capability in the brief | Decision |
|---|---|
| Product catalog and definition | MVP, read-only; a separate aggregate in the same service [C] |
| Registration, provisioning, and license assignment | One action: granting a license |
| Activation and deactivation | Activation follows the start date; deactivation means suspension or termination |
| Subscription or entitlement | Entitlements are computed from licenses; billing is out of scope |
| Product-specific configuration | Future; in the MVP only optional features can be chosen |
| Status, validity, renewal, suspension, termination, and history | MVP |
| Relationship of company, product, and authority | Three separate questions (§4.1) |

---

# 3. Domain Discovery

## 3.1 Identified Actors

| Actor | Type | Interaction |
|---|---|---|
| Bank Administrator | Human | Bank Administration Portal. Maker or signer of license changes |
| Corporate Admin, Corporate SysAdmin | Human | Corporate Portal. View their corporate's licenses |
| Corporate User | Human | Corporate Portal. The menu follows available features |
| Identity Module | System | Checks `API_ACCESS` when registering an API client |
| Authentication Module | System | Checks the license when a premium MFA factor is registered |
| Transaction Module | System | Checks the feature for a transaction type |
| Corporate Module | System | Emits corporate status |
| Authority Module | System | Answers permissions of Bank Administrators and corporate admins |
| Notification Module, Audit Module | System | Event subscribers |
| Scheduler | Internal system | Announces license start and end, reminders, and expired requests |

## 3.2 Business Processes

| Process | Start | Steps | End |
|---|---|---|---|
| Granting a license | A product agreement is signed outside the system | Submit product, features, validity → review → approve | The product is available from the start date |
| Renewing | A reminder before the end | Submit a new end date → approve | The license continues |
| Suspending | A commercial or risk reason | Submit → approve | The product is unavailable; the license can still be restored |
| Terminating | The agreement ends early, or the corporate is closed | Submit → approve; or automatically from an event | The license ends permanently |
| Checking an entitlement | Another module is about to open a capability | Ask → answer with a reason | The capability is opened or refused |

## 3.3 Discovered Commands and Events

| Command | Actor | Resulting event |
|---|---|---|
| `SubmitLicenseChange` | Bank Administrator (maker) | `LicenseChangeSubmitted` |
| `ApproveLicenseChange` | Bank Administrator (signer) | `LicenseChangeApproved` and one license event |
| `RejectLicenseChange`, `CancelLicenseChange` | Signer; the submitting maker | `LicenseChangeRejected`, `LicenseChangeCancelled` |
| `AnnounceLicensePeriod` | Scheduler | `LicenseActivated`, `LicenseExpiring`, `LicenseExpired` |
| `TerminateForCorporate` | System, from `CorporateClosed` | `LicenseTerminated` |

## 3.4 Domain Classification

| Domain | Type | Reason |
|---|---|---|
| Product Licensing | Supporting | Needed to sell the platform, but not its main differentiator |
| Product Catalog | Supporting | Still small and always read together with licenses |
| Audit and notification | Generic | Served by other modules |

---

# 4. Ubiquitous Language

| Term | Definition | Context and relationships | Do not confuse with |
|---|---|---|---|
| **Product (Product)** | A bank service on offer, e.g. `API_ACCESS` | Defined in the catalog; contains features | An account or a transaction type |
| **Feature** | The smallest capability a product can open | Included automatically (`INCLUDED`) or chosen (`OPTIONAL`) | A user permission |
| **License (License)** | One corporate's right to use one product for a given period | Granted through dual control | A user's permission or role |
| **Entitlement** | The features a corporate may use right now, computed from its licenses | Not stored | A license, which still exists while suspended |
| **Validity Period** | The start and end dates, both inclusive | By date in Asia/Jakarta | The validity of a request, which is 7 days |
| **Administrative Status** | The bank's decision: `GRANTED`, `SUSPENDED`, `TERMINATED` | Stored | The effective status |
| **Effective Status** | The state at the time of asking: `SCHEDULED`, `ACTIVE`, `SUSPENDED`, `EXPIRED`, `TERMINATED` | Computed from the administrative status and dates | The corporate status |
| **Renewal** | Changing the end date of the same license | Applies to licenses that are not terminated | Granting a new license after termination |
| **Agreement Reference** | The number of the commercial agreement outside the system | Required when granting a license | The bank-assisted letter number in Authority |

## 4.1 Three Different Questions

| Question | Who answers | Example |
|---|---|---|
| May the **corporate** use this feature? | Product License | ACME has the domestic transfer product |
| May this **person** perform this action? | Authority | Budi holds `payment_maker` with a limit of IDR 500 million |
| Who must approve this **transaction**? | Workflow | Budi is assigned as Maker, Sari as Signer |

All three must be satisfied. Ending a license does not delete anyone's roles or assignments; they simply have no use for that product any more.

---

# 5. Bounded Context

## 5.1 Product License Bounded Context: Definition

**Business responsibility:** set and answer which products and features each corporate may use.

**Microservice candidate:** one service, Product License Service, with one database.

| Aspect | Content |
|---|---|
| Owned aggregates | `Product` (read-only), `ProductLicense`, `LicenseChangeRequest` |
| Exposed capabilities | Entitlement decisions (gRPC); license management (REST); changes (events) |
| Key invariants | BR-PL-001, BR-PL-002, BR-PL-003, BR-PL-005 |
| Dependencies | Authority (gRPC) for administrators' permissions; Corporate events for corporate status |

## 5.2 Inside and Outside the Context

| Concern | Position | Reason |
|---|---|---|
| Products, features, licenses, and validity | Inside | The core of the context |
| Dual control of license changes | Inside [C] | Must be atomic with the change |
| User permission to use a product | Outside [C] | Belongs to Authority |
| Corporate status and data | Outside | Belongs to Corporate; only the status is projected |
| Prices, billing, and usage quotas | Outside | Needs usage data this module does not own |
| How a feature works | Outside | Belongs to the module providing the feature |

## 5.3 Boundary Justification

**Why Product Catalog is not its own service [C].** The catalog is used only when granting licenses and computing entitlements, has few products, and rarely changes. Splitting it would add a network call to every decision. `Product` is still a separate aggregate, so it can be moved if the catalog is later used for pricing or marketing.

**Why separate from Corporate.** Licenses change with commercial agreements per product, while corporate data follows its legal status. One corporate has many licenses with different periods.

**Why separate from Authority.** Licenses are decided by the bank, while authority is decided by the corporate. Merging them would let corporate admins affect commercial rights.

---

# 6. Context Map

## 6.1 Relationship Overview

```mermaid
flowchart TB
    BFF["Corporate Portal BFF<br/>Bank Administration Portal BFF"]
    GW["API Gateway (Kong)"]
    PL["Product License Module<br/>(OHS / PL)"]
    CO["Corporate Module"]
    AZ["Authority Module"]
    ID["Identity Module"]
    AU["Authentication Module"]
    TX["Transaction Module"]
    NA["Notification, Audit"]

    BFF -->|REST| GW
    GW -->|REST + X-Authenticated-User| PL
    CO -->|"corporate status events"| PL
    PL -->|"gRPC: check permission"| AZ
    ID -->|"gRPC: HasProduct"| PL
    AU -->|"gRPC: HasProduct"| PL
    TX -->|"gRPC: CheckEntitlement"| PL
    PL -->|"all integration events"| NA
```

## 6.2 Context Relationships in Detail

### Product License → Identity
**Relationship:** Customer/Supplier, Product License is Upstream [C], offered as an Open Host Service.
**Synchronous [C]:** `HasProduct(corporate_id, "API_ACCESS")` when an API client is submitted and signed. Not at login.
**When unavailable:** API client registration is refused; other actions keep working [C].

### Product License → Authentication
**Relationship:** Customer/Supplier, Product License is Upstream [C].
**Synchronous:** `HasProduct(corporate_id, "PREMIUM_MFA")` when a premium factor is registered, not at login [C]. The product code is a proposal [P].
**When unavailable:** premium factor registration is refused; ordinary factors and login are unaffected [P].

### Product License → Transaction
**Relationship:** Customer/Supplier, Product License is Upstream.
**Synchronous [P]:** `CheckEntitlement(corporate_id, feature_code)`. Transaction maps transaction types to a `feature_code`.
**When unavailable:** new transactions are refused (fail closed).

### Corporate → Product License
**Relationship:** Corporate is Upstream; Product License is a Conformist to status events.
**Asynchronous [P]:** `CorporateRegistered`, `CorporateSuspended`, `CorporateReactivated`, `CorporateClosed`.

### Authority → Product License
**Relationship:** Customer/Supplier, Authority is Upstream.
**Synchronous:** `CheckPermission` with the `license.*` permissions (§11.1). On failure, management actions are refused; decision RPCs are unaffected.

### Product License → Notification, Audit
**Relationship:** Published Language. A consumer failure does not undo a license change.

There is no Partnership or Shared Kernel relationship. Workflow does not need licenses; a configuration for an unlicensed product is harmless because Transaction still refuses it.

---

# 7. Domain Model

## 7.1 Class Diagram

```mermaid
classDiagram
    class Product {
        <<Aggregate Root>>
        ProductCode code
        String name
        ProductStatus status
    }
    class ProductFeature {
        <<Value Object>>
        FeatureCode code
        Inclusion inclusion
    }
    class ProductLicense {
        <<Aggregate Root>>
        LicenseId id
        CorporateId corporateId
        ProductCode productCode
        AdminStatus status
        ValidityPeriod period
        FeatureCode[] optionalFeatures
        String agreementRef
        long version
        effectiveStatus(today)
        entitlements(today)
        update(period, features)
        suspend(category)
        reactivate()
        terminate(cause)
    }
    class ValidityPeriod {
        <<Value Object>>
        LocalDate from
        LocalDate until
        contains(today)
    }
    class LicenseChangeRequest {
        <<Aggregate Root>>
        RequestId id
        ChangeType type
        CorporateId corporateId
        ProductCode productCode
        LicenseContent proposed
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
    Product "1" *-- "1..*" ProductFeature
    ProductLicense "1" *-- "1" ValidityPeriod
    ProductLicense ..> Product : productCode
    LicenseChangeRequest ..> ProductLicense : corporateId, productCode
```

## 7.2 Aggregate

### Product
**Consistency boundary:** one product and its features. Changed through releases.
**Invariants:** at least one feature; codes are never reused with another meaning.

### ProductLicense
**Consistency boundary:** one license of one corporate for one product.
**Invariants:** at most one license that is not terminated per corporate and product; the end date is not before the start date; chosen features are optional in that product; `TERMINATED` is final.

### LicenseChangeRequest
**Consistency boundary:** one request and its decision.
**Invariants:** maker and signer differ; only `PENDING` can be decided; content does not change after submission.

An entitlement is not an aggregate. It is computed from the license, product, date, and corporate status, so it cannot differ from its source.

## 7.3 Value Object

| Value Object | Rules |
|---|---|
| `ProductCode` | Upper case, e.g. `API_ACCESS` |
| `FeatureCode` | `<module>.<feature>`, set by the module providing the feature |
| `Inclusion` | `INCLUDED`, `OPTIONAL` |
| `ValidityPeriod` | The end date may be empty, meaning no end |
| `ChangeType` | `GRANT_LICENSE`, `UPDATE_LICENSE`, `SUSPEND_LICENSE`, `REACTIVATE_LICENSE`, `TERMINATE_LICENSE` |
| `SuspensionCategory` | `COMMERCIAL`, `RISK`, `CORPORATE_REQUEST` |
| `ContentDigest` | SHA-256 of the canonical serialization (RFC 8785) of the `request_id` and request content |

## 7.4 Domain Services and Repositories

| Name | Type | Responsibility |
|---|---|---|
| `EntitlementEvaluator` | Domain Service | Decides product or feature availability from the license, date, and corporate status |
| `BusinessCalendar` | Domain Service | Determines today's date in Asia/Jakarta |
| `ProductRepository` | Port | Read the catalog |
| `LicenseRepository` | Port | Fetch and save with a `version` check |
| `ChangeRequestRepository` | Port | Save, lock, and search requests |
| `CorporateProjectionRepository` | Port | Corporate status from events |
| `PermissionPort` | Port | `CheckPermission` on Authority |

---

# 8. Functional Requirements

Priority: **Must** is required for the MVP, **Should** is expected in the MVP, **Could** may be deferred. Needs outside the MVP are in §19.

"The request flow" below means FR-CHG-001 to FR-CHG-006.

## 8.1 Product Catalog

### FR-CAT-001: Viewing the Product Catalog
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator  
**Description:** Shows products with their features and status (§11.1).  
**Business rules:** BR-PL-004 · **User story:** US-PL-001  
**Preconditions:** Permission `license.admin.read`.  
**Main flow:**
1. The admin opens the catalog.
2. The system shows products, included features, and optional features.

**Alternative flow:** `RETIRED` products are still shown but can no longer be granted.  
**Exception flow:** —  
**Postconditions:** No data changes. The catalog changes only through releases.

## 8.2 License Management

### FR-LIC-001: Viewing Corporate Licenses
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator  
**Description:** Searches licenses by corporate, product, effective status, or end date.  
**Business rules:** BR-PL-006 · **User story:** US-PL-013  
**Preconditions:** Permission `license.admin.read`.  
**Main flow:**
1. The admin enters filters.
2. The system computes effective statuses and shows the results.

**Alternative flow:** The corporate status is shown separately from the license status.  
**Exception flow:** The license does not exist → `ERR-PL-001`.  
**Postconditions:** No data changes.

### FR-LIC-002: Viewing My Corporate's Products
**Priority:** Must · **Stage:** MVP · **Actor:** Corporate Admin, Corporate SysAdmin, Corporate User  
**Description:** Corporate admins see their licenses; every corporate user gets the list of available features to build the menu.  
**Business rules:** BR-PL-006, BR-PL-010 · **User story:** US-PL-009  
**Preconditions:** The license list requires permission `license.corporate.read`; the feature list requires only login.  
**Main flow:**
1. The system takes the corporate from the token.
2. The system shows licenses, or the features available right now.

**Alternative flow:** Agreement references and internal bank notes are not shown.  
**Exception flow:** —  
**Postconditions:** The menu is only a display aid; every action is still checked by the service.

### FR-LIC-003: Granting a License
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (maker)  
**Description:** Grants one product to one corporate with optional features, a validity period, and an agreement reference.  
**Business rules:** BR-PL-001, BR-PL-002, BR-PL-003, BR-PL-004, BR-PL-007 · **User story:** US-PL-001  
**Preconditions:** The corporate is `ACTIVE`; the product is `AVAILABLE`; there is no license for that product that is not terminated.  
**Main flow:**
1. The maker selects a corporate, product, optional features, and validity period.
2. The system validates the input.
3. The request flow runs.
4. After approval, the license is created and `LicenseGranted` is emitted.

**Alternative flow:** The start date is empty or already past at approval → it starts on the approval date. A future start date → `SCHEDULED`.  
**Exception flow:** Product not available → `ERR-PL-002`; a license already exists → `ERR-PL-003`; invalid dates → `ERR-PL-004`; invalid feature → `ERR-PL-005`; corporate not active → `ERR-PL-007`; no agreement reference → `ERR-PLR-010`.  
**Postconditions:** Entitlements are available from the start date.

### FR-LIC-004: Changing and Renewing a License
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (maker)  
**Description:** Changes the end date or optional features of a license that is not terminated.  
**Business rules:** BR-PL-001, BR-PL-003, BR-PL-004, BR-PL-007 · **User story:** US-PL-003, US-PL-004  
**Preconditions:** The license is not `TERMINATED`.  
**Main flow:**
1. The maker changes the end date or features.
2. The request flow runs with before and after differences.
3. After approval, `LicenseUpdated` is emitted.

**Alternative flow:** The license is already `EXPIRED` → the new period starts on the approval date, without filling the gap. A suspended license remains suspended.  
**Exception flow:** End date before today → `ERR-PL-004`; renewing a `RETIRED` product → `ERR-PL-002`; no difference → `ERR-PL-008`.  
**Postconditions:** Shortening the period or removing features applies right after approval.

### FR-LIC-005: Suspending a License
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (maker)  
**Description:** Stops one product temporarily without deleting its license.  
**Business rules:** BR-PL-001, BR-PL-005, BR-PL-008 · **User story:** US-PL-005  
**Preconditions:** The administrative status is `GRANTED` and the license has not expired.  
**Main flow:**
1. The maker enters a category and reason.
2. The request flow runs.
3. After approval, all features from that license are unavailable and `LicenseSuspended` is emitted.

**Alternative flow:** —  
**Exception flow:** Status does not allow it → `ERR-PL-006`.  
**Postconditions:** The validity period keeps running during suspension.

### FR-LIC-006: Reactivating a License
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (maker)  
**Description:** Restores a suspended license.  
**Business rules:** BR-PL-001, BR-PL-005 · **User story:** US-PL-005  
**Preconditions:** The administrative status is `SUSPENDED`; the license has not expired; the corporate is `ACTIVE`.  
**Main flow:**
1. The maker enters a reason.
2. The request flow runs.
3. After approval, `LicenseReactivated` is emitted.

**Alternative flow:** The license expired during suspension → renew it first, then reactivate.  
**Exception flow:** Status does not allow it → `ERR-PL-006`; corporate not active → `ERR-PL-007`.  
**Postconditions:** The same features are available again.

### FR-LIC-007: Terminating a License
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (maker)  
**Description:** Ends a license permanently before its end date.  
**Business rules:** BR-PL-001, BR-PL-005 · **User story:** US-PL-006  
**Preconditions:** The license is not `TERMINATED`.  
**Main flow:**
1. The maker enters a reason.
2. The request flow runs with a `FINAL_ACTION` warning.
3. After approval, `LicenseTerminated` is emitted.

**Alternative flow:** The same product can be granted again as a new license.  
**Exception flow:** Already terminated → `ERR-PL-006`.  
**Postconditions:** The old license's history is kept.

### FR-LIC-008: Starting and Ending by Date
**Priority:** Must · **Stage:** MVP · **Actor:** System, Scheduler  
**Description:** A license is available from the beginning of its start date and stops after its end date, without human action.  
**Business rules:** BR-PL-006, BR-PL-009 · **User story:** US-PL-007  
**Preconditions:** —  
**Main flow:**
1. Every check computes the effective status from today's date.
2. The scheduler finds licenses whose effective status has changed.
3. `LicenseActivated` or `LicenseExpired` is emitted once.

**Alternative flow:** The scheduler is late → only the event is late; decisions are still correct.  
**Exception flow:** —  
**Postconditions:** In the MVP there is no grace period after the end date (OQ-02).

### FR-LIC-009: Expiry Reminder
**Priority:** Should · **Stage:** MVP · **Actor:** Scheduler  
**Description:** Notifies the bank and corporate admins 30 days and 7 days before a license ends [P].  
**Business rules:** BR-PL-009 · **User story:** US-PL-008  
**Preconditions:** The license is `ACTIVE` and has an end date.  
**Main flow:**
1. The scheduler finds licenses close to their end date.
2. `LicenseExpiring` is emitted once per threshold and end date.

**Alternative flow:** The end date is extended → reminders are computed again for the new date.  
**Exception flow:** —  
**Postconditions:** Message content and recipients are handled by Notification.

### FR-LIC-010: Following the Corporate Status
**Priority:** Must · **Stage:** MVP · **Actor:** System  
**Description:** Licenses follow the corporate's state without an extra request.  
**Business rules:** BR-PL-008 · **User story:** US-PL-012  
**Preconditions:** —  
**Main flow:**
1. `CorporateRegistered` → the corporate can be selected when granting licenses.
2. `CorporateSuspended` → all checks are denied, but license statuses do not change.
3. `CorporateReactivated` → entitlements are available again.
4. `CorporateClosed` → all licenses are terminated and open requests become `STALE`.

**Alternative flow:** Old or repeated events are ignored by `source_version`.  
**Exception flow:** —  
**Postconditions:** A license suspended by the bank stays suspended after the corporate is reactivated.

## 8.3 Requests and Approvals (Dual Control)

### FR-CHG-001: Submitting a Change
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (maker)  
**Description:** One request changes one product for one corporate.  
**Business rules:** BR-PL-001, BR-PL-011 · **User story:** US-PL-001  
**Preconditions:** Permission `license.change.submit`.  
**Main flow:**
1. Check the permission with Authority.
2. Validate the content for the change type.
3. Store `PENDING` with `base_version`, digest, and a 7-day validity.
4. Emit `LicenseChangeSubmitted`.

**Alternative flow:** —  
**Exception flow:** A request for that corporate and product is still open → `ERR-PLR-009`; not authorized → `ERR-PLR-007`; unknown corporate → `ERR-PL-009`.  
**Postconditions:** The license in effect has not changed.

### FR-CHG-002: Reviewing a Request
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator  
**Description:** Shows differences in period and features, and warnings.  
**Business rules:** BR-PL-011 · **User story:** US-PL-002  
**Preconditions:** Permission `license.admin.read`.  
**Main flow:**
1. The signer opens the request.
2. The system shows the differences, warnings, and digest.

**Alternative flow:** Available warnings: `FINAL_ACTION`, `NO_END_DATE`, `FEATURE_REMOVED`, and `PERIOD_SHORTENED`.  
**Exception flow:** Not found → `ERR-PLR-001`.  
**Postconditions:** No data changes.

### FR-CHG-003: Approving a Request
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (signer)  
**Description:** Approval and the license change happen in one transaction.  
**Business rules:** BR-PL-001, BR-PL-002, BR-PL-007, BR-PL-012 · **User story:** US-PL-002  
**Preconditions:** The request is `PENDING`; permission `license.change.approve`; an AAL2 token.  
**Main flow:**
1. Check the permission with Authority.
2. Lock the request and the license.
3. Check the signer, status, validity, digest, and `base_version`.
4. Repeat content validation, apply the change, write history and outbox.

**Alternative flow:** —  
**Exception flow:** The maker themselves → `ERR-PLR-002`; already decided → `ERR-PLR-003`; digest differs → `ERR-PLR-004`; expired → `ERR-PLR-005`; version changed → `ERR-PLR-006`; AAL1 → `ERR-PLR-008`.  
**Postconditions:** The next check uses the new license.

### FR-CHG-004: Rejecting a Request
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator (signer)  
**Description:** The signer rejects with a reason.  
**Business rules:** BR-PL-001, BR-PL-012 · **User story:** US-PL-014  
**Preconditions:** Same as FR-CHG-003.  
**Main flow:**
1. The signer enters a reason.
2. Status becomes `REJECTED` and the maker is notified.

**Alternative flow:** —  
**Exception flow:** No reason → `ERR-REQUEST-003`.  
**Postconditions:** The license in effect is unchanged.

### FR-CHG-005: Cancelling a Request
**Priority:** Must · **Stage:** MVP · **Actor:** The submitting maker  
**Description:** The maker withdraws their own request.  
**Business rules:** BR-PL-011 · **User story:** US-PL-014  
**Preconditions:** The request is still `PENDING`.  
**Main flow:**
1. The maker chooses cancel.
2. Status becomes `CANCELLED`.

**Alternative flow:** —  
**Exception flow:** Not the maker → `ERR-PLR-001`; not `PENDING` → `ERR-PLR-003`.  
**Postconditions:** That product can be submitted again.

### FR-CHG-006: Expiry and Staleness
**Priority:** Must · **Stage:** MVP · **Actor:** Scheduler, system  
**Description:** A request that is too old or no longer applicable cannot be approved.  
**Business rules:** BR-PL-011 · **User story:** US-PL-014  
**Preconditions:** The request is `PENDING`.  
**Main flow:**
1. Requests older than 7 days become `EXPIRED`.
2. The license version changed or the corporate was closed → `STALE`.

**Alternative flow:** A license ending by date does not change its version, so its renewal request can still be approved.  
**Exception flow:** —  
**Postconditions:** The maker creates a new request if it is still needed.

## 8.4 Entitlement Decisions

### FR-ENT-001: Checking a Product
**Priority:** Must · **Stage:** MVP · **Actor:** Identity, Authentication  
**Description:** Answers whether a corporate currently has one product [C].  
**Business rules:** BR-PL-006, BR-PL-008, BR-PL-010 · **User story:** US-PL-010  
**Preconditions:** The caller is registered for this RPC.  
**Main flow:**
1. Receive `corporate_id` and `product_code`.
2. Verify that the corporate is `ACTIVE`.
3. Compute the license's effective status.
4. Return the answer with a reason.

**Alternative flow:** Not having a product is not an error: the RPC succeeds with `has_product = false`.  
**Exception flow:** Unknown code → `false` with `UNKNOWN_PRODUCT`, and logged.  
**Postconditions:** Only `ACTIVE` is answered `true`.

### FR-ENT-002: Checking a Feature
**Priority:** Must · **Stage:** MVP · **Actor:** Transaction Module  
**Description:** Answers whether a corporate currently has one feature, from any product.  
**Business rules:** BR-PL-006, BR-PL-008, BR-PL-010 · **User story:** US-PL-004, US-PL-011  
**Preconditions:** The caller is registered for this RPC.  
**Main flow:**
1. Receive `corporate_id` and `feature_code`.
2. Look for an `ACTIVE` license containing that feature, included or chosen.
3. Return the answer, reason, and source product.

**Alternative flow:** More than one license contains the feature → one `ACTIVE` license is enough.  
**Exception flow:** Unknown code → `false` with `UNKNOWN_FEATURE`, and logged.  
**Postconditions:** Transaction still checks Authority and Workflow separately.

## 8.5 Audit

### FR-AUD-001: License History
**Priority:** Must · **Stage:** MVP · **Actor:** Bank Administrator  
**Description:** Records every license change with its cause, maker, signer, and the before and after states.  
**Business rules:** BR-PL-009 · **User story:** US-PL-013  
**Preconditions:** Permission `license.admin.read`.  
**Main flow:**
1. The admin opens a license's history.
2. The system shows the newest entries first.

**Alternative flow:** Automatic termination appears with cause `CORPORATE_CLOSED`.  
**Exception flow:** The license does not exist → `ERR-PL-001`.  
**Postconditions:** A corporate's rights on a given date can be reconstructed.

## 8.6 Business Rules

| ID | Rule | Status |
|---|---|---|
| BR-PL-001 | Every human change is submitted by one Bank Administrator and approved by another; it cannot be configured | [C] |
| BR-PL-002 | A corporate has at most one license that is not terminated for one product | [P] |
| BR-PL-003 | Chosen features must be `OPTIONAL` in that product; `INCLUDED` features always come along | [P] |
| BR-PL-004 | A `RETIRED` product cannot be granted or renewed; existing licenses remain until their end date | [P] |
| BR-PL-005 | `TERMINATED` is final | [P] |
| BR-PL-006 | The effective status is computed when asked, by date in Asia/Jakarta; both boundary dates are inclusive | [P] |
| BR-PL-007 | A validity period never starts before the approval date | [P] |
| BR-PL-008 | A license gives rights only while the corporate is `ACTIVE`; closing a corporate terminates all its licenses | [P] |
| BR-PL-009 | Every start, end, and reminder is announced exactly once per validity period | [P] |
| BR-PL-010 | A license never gives a user permission, and a permission never replaces a license | [C] |
| BR-PL-011 | One corporate and product pair has at most one `PENDING` request | [P] |
| BR-PL-012 | Approval and rejection require AAL2 | [P] |

---

# 9. User Stories & Acceptance Criteria

All user stories belong to the Product License bounded context.

## US-PL-001 — Granting a Product to a Corporate
**As a** Bank Administrator (maker), **I want** to grant a product according to the agreement, **so that** the corporate can use it from the agreed date.

**Description:** One request per product.  
**Requirements:** FR-CAT-001, FR-LIC-003, FR-CHG-001  
**Business rules:** BR-PL-001, BR-PL-002, BR-PL-003, BR-PL-007  
**Dependencies:** Corporate (`CorporateRegistered`), Authority

**Acceptance Criteria:**
- **Given** ACME is `ACTIVE` and does not have `API_ACCESS`, **When** I submit a license from 1 January to 31 December 2027, **Then** the request is `PENDING` and `HasProduct` still answers `false`.
- **Given** the license is approved on 26 December 2026, **When** the start date has not come, **Then** its effective status is `SCHEDULED`.

**Negative scenarios:**
- A license for that product already exists → `ERR-PL-003`.
- End date before start date → `ERR-PL-004`.
- No agreement reference → `ERR-PLR-010`.
- The corporate is suspended → `ERR-PL-007`.

## US-PL-002 — Reviewing and Approving
**As a** Bank Administrator (signer), **I want** to see license changes before approving, **so that** corporates do not receive rights outside the agreement.

**Description:** The signer compares it with the agreement outside the system.  
**Requirements:** FR-CHG-002, FR-CHG-003  
**Business rules:** BR-PL-001, BR-PL-012  
**Dependencies:** Authentication (AAL), Authority

**Acceptance Criteria:**
- **Given** a request without an end date, **When** I open it, **Then** a `NO_END_DATE` warning is shown.
- **Given** I have AAL2 and am not the maker, **When** I approve, **Then** the license is applied and recorded in history.

**Negative scenarios:**
- I am the request's maker → `ERR-PLR-002`.
- The corporate was closed since submission → `ERR-PLR-003`, because the request is already `STALE`.

## US-PL-003 — Renewing a License
**As a** Bank Administrator (maker), **I want** to change a license's end date, **so that** the corporate's service is not interrupted.

**Description:** Renewal uses the same license, so its history stays in one place.  
**Requirements:** FR-LIC-004  
**Business rules:** BR-PL-004, BR-PL-005, BR-PL-007  
**Dependencies:** —

**Acceptance Criteria:**
- **Given** a license ends on 31 December, **When** a renewal to the next year is approved on 20 December, **Then** the license continues without a gap.
- **Given** the license ended 5 days ago, **When** a renewal is approved today, **Then** the new period starts today and the 5-day gap stays on record.

**Negative scenarios:**
- The end date is in the past → `ERR-PL-004`.
- The license is terminated → `ERR-PL-006`.

## US-PL-004 — Changing License Features
**As a** Bank Administrator (maker), **I want** to add or remove optional features, **so that** the license follows changes in the agreement.

**Description:** Included features cannot be removed individually.  
**Requirements:** FR-LIC-004, FR-ENT-002  
**Business rules:** BR-PL-003  
**Dependencies:** Transaction

**Acceptance Criteria:**
- **Given** an active license without optional features, **When** the added feature is approved, **Then** `CheckEntitlement` answers `true` for that feature.

**Negative scenarios:**
- A feature of another product → `ERR-PL-005`.
- Nothing changed → `ERR-PL-008`.

## US-PL-005 — Suspending One Product
**As a** Bank Administrator (maker), **I want** to suspend one product, **so that** the corporate's other products keep working.

**Description:** Different from corporate suspension, which stops everything.  
**Requirements:** FR-LIC-005, FR-LIC-006  
**Business rules:** BR-PL-005, BR-PL-008  
**Dependencies:** Notification

**Acceptance Criteria:**
- **Given** ACME has two active licenses, **When** the suspension of one is approved, **Then** only that license's features are unavailable.
- **Given** a license is suspended, **When** reactivation is approved before the end date, **Then** the same features are available again with the same end date.

**Negative scenarios:**
- Suspending an expired license → `ERR-PL-006`.
- Reactivating while the corporate is suspended → `ERR-PL-007`.

## US-PL-006 — Terminating a License
**As a** Bank Administrator (maker), **I want** to end a license early, **so that** the right stops when the agreement is ended.

**Description:** Cannot be undone; granting again creates a new license.  
**Requirements:** FR-LIC-007  
**Business rules:** BR-PL-002, BR-PL-005  
**Dependencies:** —

**Acceptance Criteria:**
- **Given** an active license, **When** the termination is approved, **Then** `HasProduct` answers `false` and the license cannot be reactivated.
- **Given** the old license is terminated, **When** the same product is granted again, **Then** a new license is created with its own history.

**Negative scenarios:**
- Terminating twice → `ERR-PL-006`.

## US-PL-007 — Licenses End on Time
**As a** Compliance officer, **I want** licenses to stop automatically after their end date, **so that** no product is used without an agreement.

**Description:** Does not depend on a scheduled process.  
**Requirements:** FR-LIC-008  
**Business rules:** BR-PL-006, BR-PL-009  
**Dependencies:** —

**Acceptance Criteria:**
- **Given** the end date is 31 December 2027, **When** checked at 23:59 Jakarta time on 31 December 2027, **Then** the answer is `true`.
- **Given** the same license while the scheduler is down, **When** checked at 00:00 Jakarta time on 1 January 2028, **Then** the answer is `false` with `LICENSE_EXPIRED`.

**Negative scenarios:**
- The scheduler runs twice → `LicenseExpired` is still emitted once.

## US-PL-008 — Being Reminded Before the End
**As a** Bank Administrator / Corporate Admin, **I want** to be reminded before a license ends, **so that** there is time to renew.

**Description:** Two reminders: 30 days and 7 days [P].  
**Requirements:** FR-LIC-009  
**Business rules:** BR-PL-009  
**Dependencies:** Notification

**Acceptance Criteria:**
- **Given** a license ends in 30 days, **When** the scheduler runs, **Then** `LicenseExpiring` is emitted once for the 30-day threshold.

**Negative scenarios:**
- A license without an end date → no reminder.

## US-PL-009 — Viewing My Corporate's Products
**As a** Corporate Admin / Corporate User, **I want** to see the available products and features, **so that** I know what can be used and until when.

**Description:** Admins see license details; ordinary users just get a matching menu.  
**Requirements:** FR-LIC-002  
**Business rules:** BR-PL-006, BR-PL-010  
**Dependencies:** Authority

**Acceptance Criteria:**
- **Given** I am a Corporate Admin, **When** I open the product list, **Then** the products, features, and end dates are shown.
- **Given** my corporate does not have a certain feature, **When** I log in, **Then** that feature's menu is not shown.

**Negative scenarios:**
- An ordinary user opens the license list → `ERR-PLR-007`.

## US-PL-010 — Checking a Product Before Opening a Capability
**As an** Identity Module / Authentication Module, **I want** to know whether a corporate has a product, **so that** API clients and premium factors are created only for entitled corporates.

**Description:** Only at registration, not on the login path.  
**Requirements:** FR-ENT-001  
**Business rules:** BR-PL-006, BR-PL-008, BR-PL-010  
**Dependencies:** Identity, Authentication

**Acceptance Criteria:**
- **Given** ACME has an `ACTIVE` `API_ACCESS`, **When** Identity calls `HasProduct`, **Then** the answer is `true`.
- **Given** that license is suspended between submission and signing, **When** Identity checks again at signing, **Then** the answer is `false` and Identity returns `ERR-CR-011`.

**Negative scenarios:**
- The service is unavailable → API client or premium factor registration is refused; login keeps working.
- A mistyped product code → `false` with `UNKNOWN_PRODUCT`.

## US-PL-011 — Checking a Transaction Feature
**As a** Transaction Module, **I want** to know whether a transaction type is available to the corporate, **so that** transactions on unlicensed products are refused from the start.

**Description:** Separate from checking user authority.  
**Requirements:** FR-ENT-002  
**Business rules:** BR-PL-006, BR-PL-008, BR-PL-010  
**Dependencies:** Transaction, Authority

**Acceptance Criteria:**
- **Given** a license containing `transaction.domestic_transfer` is `ACTIVE`, **When** `CheckEntitlement` is called, **Then** the answer is `true` with the product code.
- **Given** a user has `payment_maker` but the corporate has no license, **When** the user creates a transfer, **Then** Transaction refuses it because of the license, not the permission.

**Negative scenarios:**
- The corporate is suspended → `false` with `CORPORATE_NOT_ACTIVE`.

## US-PL-012 — Following the Corporate Status
**As a** Bank operations officer, **I want** licenses to follow the corporate status automatically, **so that** I do not need to change every license.

**Description:** Triggered by Corporate events.  
**Requirements:** FR-LIC-010  
**Business rules:** BR-PL-005, BR-PL-008  
**Dependencies:** Corporate

**Acceptance Criteria:**
- **Given** ACME is suspended and then reactivated, **When** both events are applied, **Then** licenses that were active are available again without a request.
- **Given** ACME is closed, **When** the event is applied, **Then** all its licenses are `TERMINATED` with cause `CORPORATE_CLOSED`.

**Negative scenarios:**
- An older event arrives late → ignored.

## US-PL-013 — Finding Licenses and Their History
**As a** Bank Administrator, **I want** to find licenses and see their changes, **so that** questions and disputes can be answered with evidence.

**Description:** History cannot be changed.  
**Requirements:** FR-LIC-001, FR-AUD-001  
**Business rules:** BR-PL-006, BR-PL-009  
**Dependencies:** —

**Acceptance Criteria:**
- **Given** a license was renewed twice, **When** I open its history, **Then** every change appears with maker, signer, and the old and new periods.

**Negative scenarios:**
- The license does not exist → `ERR-PL-001`.

## US-PL-014 — Rejecting and Cancelling
**As a** Bank Administrator, **I want** to reject a mistaken proposal, or withdraw my own, **so that** a wrong license never takes effect.

**Description:** Requests that are not decided expire.  
**Requirements:** FR-CHG-004, FR-CHG-005, FR-CHG-006  
**Business rules:** BR-PL-001, BR-PL-011  
**Dependencies:** Notification

**Acceptance Criteria:**
- **Given** a `PENDING` request, **When** the signer rejects with a reason, **Then** status is `REJECTED` and the license is unchanged.
- **Given** a request older than 7 days, **When** the signer tries to approve, **Then** the system returns `ERR-PLR-005`.

**Negative scenarios:**
- Someone else cancels → `ERR-PLR-001`.

## 9.1 Traceability

| Requirement | Priority | User stories | Business rules |
|---|---|---|---|
| FR-CAT-001 | Must | US-PL-001 | BR-PL-004 |
| FR-LIC-001 | Must | US-PL-013 | BR-PL-006 |
| FR-LIC-002 | Must | US-PL-009 | BR-PL-006, BR-PL-010 |
| FR-LIC-003 | Must | US-PL-001 | BR-PL-001, BR-PL-002, BR-PL-003, BR-PL-004, BR-PL-007 |
| FR-LIC-004 | Must | US-PL-003, US-PL-004 | BR-PL-001, BR-PL-003, BR-PL-004, BR-PL-007 |
| FR-LIC-005 | Must | US-PL-005 | BR-PL-001, BR-PL-005, BR-PL-008 |
| FR-LIC-006 | Must | US-PL-005 | BR-PL-001, BR-PL-005 |
| FR-LIC-007 | Must | US-PL-006 | BR-PL-001, BR-PL-005 |
| FR-LIC-008 | Must | US-PL-007 | BR-PL-006, BR-PL-009 |
| FR-LIC-009 | Should | US-PL-008 | BR-PL-009 |
| FR-LIC-010 | Must | US-PL-012 | BR-PL-008 |
| FR-CHG-001 | Must | US-PL-001 | BR-PL-001, BR-PL-011 |
| FR-CHG-002 | Must | US-PL-002 | BR-PL-011 |
| FR-CHG-003 | Must | US-PL-002 | BR-PL-001, BR-PL-002, BR-PL-007, BR-PL-012 |
| FR-CHG-004 | Must | US-PL-014 | BR-PL-001, BR-PL-012 |
| FR-CHG-005 | Must | US-PL-014 | BR-PL-011 |
| FR-CHG-006 | Must | US-PL-014 | BR-PL-011 |
| FR-ENT-001 | Must | US-PL-010 | BR-PL-006, BR-PL-008, BR-PL-010 |
| FR-ENT-002 | Must | US-PL-004, US-PL-011 | BR-PL-006, BR-PL-008, BR-PL-010 |
| FR-AUD-001 | Must | US-PL-013 | BR-PL-009 |

---

# 10. Architecture

Architecture style, technology, directory structure, and networking follow §2, §3, and §5 of the Platform Conventions. This section covers only what is specific to Product License.

## 10.1 System Context Diagram

```mermaid
flowchart LR
    BA(["Bank Administrator"])
    CA(["Corporate Admin / SysAdmin"])
    CU(["Corporate User"])
    PL["Product License Service"]
    ASK["Modules that ask<br/>Identity, Authentication, Transaction"]
    CO["Corporate"]
    AZ["Authority"]
    SUP["Notification, Audit"]
    BA -->|"manage licenses"| PL
    CA -->|"view licenses"| PL
    CU -->|"features for the menu"| PL
    ASK -->|"available?"| PL
    CO -->|"event status"| PL
    PL -->|"check permission"| AZ
    PL -->|event| SUP
```

## 10.2 Container Diagram

```mermaid
flowchart TB
    CPB["Corporate Portal BFF<br/>(Next.js)"]
    BPB["Bank Administration Portal BFF<br/>(Laravel)"]
    KG["Kong"]
    subgraph LIC["Product License Service"]
        API["Product License Service (Go)<br/>REST + gRPC + consumer + scheduler"]
        DB[("PostgreSQL<br/>license")]
    end
    RD[("Redis")]
    KF{{"Kafka"}}
    AZ["Authority Service"]
    CALL["Calling services"]
    CPB --> KG
    BPB --> KG
    KG -->|REST| API
    CALL -->|gRPC| API
    API -->|gRPC| AZ
    API --> DB
    API -->|"response catalog"| RD
    API -->|outbox relay| KF
    KF -->|"corporate events"| API
```

There are no new infrastructure components.

## 10.3 Component Diagram

```mermaid
flowchart TB
    subgraph D["delivery"]
        H["REST handler"]
        G["gRPC handler"]
        E["event consumer"]
        S["scheduler"]
    end
    subgraph U["usecase"]
        U1["requests and decisions"]
        U2["entitlement checks"]
        U3["period announcements"]
        U4["corporate synchronization"]
    end
    subgraph M["domain"]
        M1["ProductLicense, Product"]
        M2["LicenseChangeRequest"]
        M3["EntitlementEvaluator, BusinessCalendar"]
    end
    subgraph R["repository"]
        R1["postgres"]
        R2["outbox, inbox"]
        R3["authority client"]
    end
    H --> U1
    H --> U2
    G --> U2
    E --> U4
    S --> U3
    S --> U1
    U1 --> M1
    U1 --> M2
    U2 --> M3
    U3 --> M3
    U4 --> M1
    U1 --> R1
    U1 --> R2
    U1 --> R3
    U2 --> R1
    U3 --> R1
    U3 --> R2
    U4 --> R1
    U4 --> R2
```

## 10.4 Service Dependency Diagram

```mermaid
flowchart LR
    ID["Identity"] -->|HasProduct| PL["Product License"]
    AU["Authentication"] -->|HasProduct| PL
    TX["Transaction"] -->|CheckEntitlement| PL
    PL -->|CheckPermission| AZ["Authority"]
```

There is no circular dependency: Authority calls no one synchronously, and corporate status arrives through events.

## 10.5 Consistency, Failures, and Idempotency

| Need | Approach |
|---|---|
| Entitlement decisions | Computed from the PostgreSQL primary on every call; callers do not cache the result [P] |
| Approval and change | One database transaction; the permission is checked before it opens |
| Corporate status | Eventual consistency through events. During the gap, Identity still refuses logins of the suspended corporate |
| Repeated or late events | Inbox by `event_id`; `source_version` only moves forward |
| Duplicate or late scheduler | An announcement marker per license is written together with the outbox; decisions do not depend on the scheduler |
| Authority unavailable | Management actions are refused (`ERR-PLR-007`); decision RPCs keep working |
| Product License unavailable | Callers refuse licensed capabilities; login is unaffected (§6.2) |

---

# 11. REST API Design and Internal Contracts

The response contract follows §7 of the Platform Conventions: business errors use HTTP 200 and all scalars are strings. Unless stated otherwise, these rules apply to every endpoint:

- **Header:** `Authorization: Bearer <token>` to Kong; the service receives `X-Authenticated-User`. `Content-Type: application/json` for bodies.
- **HTTP status:** 200 for success and business errors; 401 when the user context is invalid; 429 and 5xx per the Platform Conventions.
- **Common errors:** `ERR-PLR-007` and `ERR-REQUEST-*` are not repeated in the tables.

## 11.1 Catalog, Permissions, and Error Codes

**Initial catalog.** Only `API_ACCESS` is already used by another PRD [C]. The rest are proposals [P] until the bank sets its product list (OQ-03).

| Product | Name | Feature | Inclusion | Checked by |
|---|---|---|---|---|
| `API_ACCESS` | API / host-to-host access | `identity.api_client` | `INCLUDED` | Identity |
| `PREMIUM_MFA` | Premium MFA factors | `authentication.premium_factor` | `INCLUDED` | Authentication |
| `DOMESTIC_PAYMENT` | Domestic payments | `transaction.domestic_transfer` | `INCLUDED` | Transaction |
| | | `transaction.bulk_upload` | `OPTIONAL` | Transaction |

Identity and Authentication ask per product; Transaction asks per feature, because one feature can be sold in several products.

| Permission | Action | Role in Authority |
|---|---|---|
| `license.admin.read` | View the catalog, licenses, requests, and history | `bank_viewer`, `bank_maker`, `bank_signer` |
| `license.change.submit` | Submit and cancel | `bank_maker` |
| `license.change.approve` | Approve and reject | `bank_signer` |
| `license.corporate.read` | View one's own corporate's licenses | `corporate_admin`, `corporate_sysadmin` |

| Code | Meaning |
|---|---|
| `ERR-PL-001` | License not found |
| `ERR-PL-002` | Product does not exist or is `RETIRED` |
| `ERR-PL-003` | The corporate already has a license for this product that is not terminated |
| `ERR-PL-004` | Invalid validity period |
| `ERR-PL-005` | The feature is not an optional feature of this product |
| `ERR-PL-006` | The license status does not allow this action |
| `ERR-PL-007` | The corporate is not active |
| `ERR-PL-008` | No difference from the license in effect |
| `ERR-PL-009` | Unknown corporate |
| `ERR-PLR-001` | Request not found or not the caller's |
| `ERR-PLR-002` | A maker cannot decide their own request |
| `ERR-PLR-003` | The request is no longer `PENDING` |
| `ERR-PLR-004` | The digest does not match the request content |
| `ERR-PLR-005` | The request has expired |
| `ERR-PLR-006` | The request is stale because the license changed |
| `ERR-PLR-007` | Not authorized, or the permission cannot be checked |
| `ERR-PLR-008` | MFA required (AAL2) |
| `ERR-PLR-009` | A `PENDING` request for this corporate and product still exists |
| `ERR-PLR-010` | The agreement reference is required |

## 11.2 Bank Administrator API

Accepts only tokens whose `aud` is the Bank Administration Portal. All paths start with `/api/v1/license/admin`.

| ID | Method and path | Purpose | Permission | Specific errors |
|---|---|---|---|---|
| API-PL-01 | `GET /products` | Catalog. Query: `status` | `license.admin.read` | — |
| API-PL-02 | `GET /licenses` | List. Query: `corporate_id`, `product_code`, `effective_status`, `ends_before`, `page`, `page_size` (max. 100) | `license.admin.read` | — |
| API-PL-03 | `GET /licenses/{license_id}` | License details | `license.admin.read` | `ERR-PL-001` |
| API-PL-04 | `GET /licenses/{license_id}/history` | History. Query: `page`, `page_size` | `license.admin.read` | `ERR-PL-001` |
| API-PL-05 | `POST /change-requests` | Submit a change | `license.change.submit` | `ERR-PL-002..009`, `ERR-PLR-009`, `ERR-PLR-010` |
| API-PL-06 | `GET /change-requests` | List. Query: `status`, `corporate_id`, `product_code`, `mine`, `actionable`, `page`, `page_size` | `license.admin.read` | — |
| API-PL-07 | `GET /change-requests/{request_id}` | Differences, warnings, and digest | `license.admin.read` | `ERR-PLR-001` |
| API-PL-08 | `POST /change-requests/{request_id}/approve` | Approve and apply | `license.change.approve` | `ERR-PLR-001..006`, `ERR-PLR-008`, `ERR-PL-002..007` |
| API-PL-09 | `POST /change-requests/{request_id}/reject` | Reject. Body: `reason` | `license.change.approve` | `ERR-PLR-001..003`, `ERR-PLR-005`, `ERR-PLR-008` |
| API-PL-10 | `POST /change-requests/{request_id}/cancel` | Cancel. Body `{}` | `license.change.submit` | `ERR-PLR-001`, `ERR-PLR-003` |

### API-PL-03 — GET /api/v1/license/admin/licenses/{license_id}
**Response 200 (`data`):**
```json
{
  "license_id": "71d0a5b2-3c4e-4f60-9a1b-2c3d4e5f6071",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "corporate_status": "ACTIVE",
  "product_code": "DOMESTIC_PAYMENT",
  "admin_status": "GRANTED",
  "effective_status": "ACTIVE",
  "valid_from": "2027-01-01",
  "valid_until": "2027-12-31",
  "features": [
    { "code": "transaction.domestic_transfer", "inclusion": "INCLUDED" },
    { "code": "transaction.bulk_upload", "inclusion": "OPTIONAL" }
  ],
  "agreement_ref": "PKS/CM/2026/0112",
  "suspension_category": "",
  "open_request_id": "",
  "version": "1"
}
```

### API-PL-05 — POST /api/v1/license/admin/change-requests
**Content of `license` by `change_type`:**

| `change_type` | Required content | Optional content |
|---|---|---|
| `GRANT_LICENSE` | `agreement_ref` | `valid_from`, `valid_until`, `optional_features` |
| `UPDATE_LICENSE` | Complete state: `valid_until` and `optional_features` | `agreement_ref` |
| `SUSPEND_LICENSE` | `suspension_category` | — |
| `REACTIVATE_LICENSE`, `TERMINATE_LICENSE` | Empty (`{}`) | — |

**Validation:** `reason` 1–500 characters; dates in `YYYY-MM-DD` format and not before today; an empty end date means no end; `base_version` is `"0"` for `GRANT_LICENSE`.
**Request:**
```json
{
  "change_type": "GRANT_LICENSE",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "product_code": "DOMESTIC_PAYMENT",
  "base_version": "0",
  "reason": "New agreement",
  "license": {
    "valid_from": "2027-01-01",
    "valid_until": "2027-12-31",
    "optional_features": ["transaction.bulk_upload"],
    "agreement_ref": "PKS/CM/2026/0112"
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
    "request_id": "8f0e1d2c-3b4a-4958-8776-655443322110",
    "status": "PENDING",
    "content_digest": "sha256:4c1f7a0d3b6e9c2f5a8d1b4e7c0f3a6d9b2e5c8f1a4d7b0e3c6f9a2d5b8e1c4f",
    "expires_at": "2027-01-02T08:00:00Z"
  }
}
```
**Response 200 (error):**
```json
{
  "code": "ERR-PL-003",
  "code_client": "03",
  "title": "License Already Exists",
  "detail": "The corporate already has a license for this product.",
  "type": "https://license.bank.com/errors/ERR-PL-003",
  "instance": "/api/v1/license/admin/change-requests",
  "trace_id": "a3f9b2c1-1234-5678-abcd-ef1234567890",
  "data": { "license_id": "71d0a5b2-3c4e-4f60-9a1b-2c3d4e5f6071" }
}
```

### API-PL-07 — GET /api/v1/license/admin/change-requests/{request_id}
**Response 200 (`data`):**
```json
{
  "request_id": "8f0e1d2c-3b4a-4958-8776-655443322111",
  "change_type": "UPDATE_LICENSE",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "product_code": "DOMESTIC_PAYMENT",
  "license_id": "71d0a5b2-3c4e-4f60-9a1b-2c3d4e5f6071",
  "status": "PENDING",
  "reason": "One-year renewal",
  "maker_identity_id": "5b1e0c1a-0021-4c1e-9a10-000000000021",
  "submitted_at": "2027-12-10T02:00:00Z",
  "expires_at": "2027-12-17T02:00:00Z",
  "base_version": "1",
  "content_digest": "sha256:7b0e3c6f9a2d5b8e1c4f4c1f7a0d3b6e9c2f5a8d1b4e7c0f3a6d9b2e5c8f1a4d",
  "changes": [
    { "path": "valid_until", "change": "CHANGED", "before": "2027-12-31", "after": "2028-12-31" }
  ],
  "warnings": []
}
```

### API-PL-08 — POST /api/v1/license/admin/change-requests/{request_id}/approve
**Request:**
```json
{ "content_digest": "sha256:7b0e3c6f9a2d5b8e1c4f4c1f7a0d3b6e9c2f5a8d1b4e7c0f3a6d9b2e5c8f1a4d" }
```
**Response 200 (`data`):**
```json
{
  "request_id": "8f0e1d2c-3b4a-4958-8776-655443322111",
  "status": "APPROVED",
  "license_id": "71d0a5b2-3c4e-4f60-9a1b-2c3d4e5f6071",
  "license_version": "2",
  "effective_status": "ACTIVE",
  "applied_at": "2027-12-11T03:00:00Z"
}
```

**API-PL-09 — Request:**
```json
{ "reason": "The end date does not match the agreement" }
```

Lists return `items`, `page`, `page_size`, and `total`. API-PL-09 and 10 return `request_id` and `status`.

## 11.3 Corporate Portal API

All paths start with `/api/v1/license/me`. The corporate comes from the token.

| ID | Method and path | Purpose | Permission | Specific errors |
|---|---|---|---|---|
| API-PL-11 | `GET /licenses` | Own corporate's licenses, without `agreement_ref`, `suspension_category`, and `open_request_id` | `license.corporate.read` | — |
| API-PL-12 | `GET /entitlements` | Features available now | Login only | — |

**API-PL-12 — Response 200 (`data`):**
```json
{ "features": ["transaction.domestic_transfer", "transaction.bulk_upload"] }
```

## 11.4 Provided gRPC Contracts (`probopass.license.v1.InternalLicenseService`)

| RPC | Caller | Request | Response | Status |
|---|---|---|---|---|
| `HasProduct` | Identity, Authentication | `corporate_id`, `product_code` | `has_product`, `reason` | [C] |
| `CheckEntitlement` | Transaction | `corporate_id`, `feature_code` | `allowed`, `reason`, `product_code`, `license_version` | [P] |

Reasons when not available: `UNKNOWN_CORPORATE`, `CORPORATE_NOT_ACTIVE`, `UNKNOWN_PRODUCT`, `UNKNOWN_FEATURE`, `NO_LICENSE`, `LICENSE_NOT_STARTED`, `LICENSE_SUSPENDED`, `LICENSE_EXPIRED`. For a feature with several inactive licenses, the reason returned is the one closest to active: suspended, not started, then expired.

## 11.5 Required Contracts

| Contract | Owner | Need | Status |
|---|---|---|---|
| `CheckPermission` | Authority | `license.*` permissions for the bank realm and corporates | [C] |
| `CorporateRegistered`, `CorporateSuspended`, `CorporateReactivated`, `CorporateClosed` | Corporate | `corporate_id`, `status`, `source_version` | [P], already in the Corporate PRD |

---

# 12. Database Design

## 12.1 Design Principles

- A PostgreSQL database dedicated to the Product License Service; other modules do not access it, and there are no cross-database foreign keys.
- What is stored is the bank's decision and dates; the effective status and entitlements are always computed.
- Dates use the `DATE` type because agreements apply per day in Asia/Jakarta.
- `version` for optimistic locking, and row locks at approval.

## 12.2 Data Ownership

| Data | Table |
|---|---|
| Catalog | `products`, `product_features` |
| Licenses | `licenses`, `license_features`, `expiry_reminders` |
| Requests and history | `change_requests`, `license_history` |
| Projection | `corporate_projections` |
| Outbox, inbox, response catalog | `outbox`, `processed_events`, `rc_feature`, `rc_general` (§7.4 and §9 of the Platform Conventions) |

## 12.3 Table Definitions

### products, product_features
**Purpose:** the catalog, filled by migrations and read-only for the application.

```sql
CREATE TABLE products (
    code         VARCHAR(32) PRIMARY KEY CHECK (code ~ '^[A-Z][A-Z0-9_]+$'),
    name         VARCHAR(100) NOT NULL,
    description  TEXT NOT NULL DEFAULT '',
    status       VARCHAR(16) NOT NULL DEFAULT 'AVAILABLE' CHECK (status IN ('AVAILABLE', 'RETIRED'))
);

CREATE TABLE product_features (
    product_code  VARCHAR(32) NOT NULL REFERENCES products(code),
    feature_code  VARCHAR(64) NOT NULL CHECK (feature_code ~ '^[a-z]+\.[a-z0-9_]+$'),
    name          VARCHAR(100) NOT NULL,
    inclusion     VARCHAR(16) NOT NULL CHECK (inclusion IN ('INCLUDED', 'OPTIONAL')),
    PRIMARY KEY (product_code, feature_code),
    UNIQUE (product_code, feature_code, inclusion)
);
CREATE INDEX idx_product_features_feature ON product_features(feature_code);
```

### corporate_projections
**Purpose:** corporate status from events; not a source of truth.

```sql
CREATE TABLE corporate_projections (
    corporate_id    UUID PRIMARY KEY,
    status          VARCHAR(16) NOT NULL CHECK (status IN ('ACTIVE', 'SUSPENDED', 'CLOSED')),
    source_version  BIGINT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### licenses, license_features
**Purpose:** one corporate's right to one product, with its optional features. **Invariants:** one license that is not terminated per corporate and product; only optional features of that product can be chosen.

```sql
CREATE TABLE licenses (
    id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    corporate_id         UUID NOT NULL REFERENCES corporate_projections(corporate_id),
    product_code         VARCHAR(32) NOT NULL REFERENCES products(code),
    admin_status         VARCHAR(16) NOT NULL DEFAULT 'GRANTED' CHECK (admin_status IN ('GRANTED', 'SUSPENDED', 'TERMINATED')),
    suspension_category  VARCHAR(32) CHECK (suspension_category IN ('COMMERCIAL', 'RISK', 'CORPORATE_REQUEST')),
    valid_from           DATE NOT NULL,
    valid_until          DATE,                      -- NULL means no end date
    agreement_ref        VARCHAR(128) NOT NULL,
    announced_status     VARCHAR(16),               -- last effective status announced through an event
    version              BIGINT NOT NULL DEFAULT 1,
    created_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    terminated_at        TIMESTAMPTZ,
    UNIQUE (id, product_code),
    CHECK (valid_until IS NULL OR valid_until >= valid_from),
    CHECK ((admin_status = 'SUSPENDED') = (suspension_category IS NOT NULL)),
    CHECK ((admin_status = 'TERMINATED') = (terminated_at IS NOT NULL))
);
CREATE UNIQUE INDEX uq_license_open ON licenses(corporate_id, product_code) WHERE admin_status <> 'TERMINATED';
CREATE INDEX idx_license_until ON licenses(valid_until) WHERE admin_status <> 'TERMINATED';

CREATE TABLE license_features (
    license_id    UUID NOT NULL,
    product_code  VARCHAR(32) NOT NULL,
    feature_code  VARCHAR(64) NOT NULL,
    inclusion     VARCHAR(16) NOT NULL DEFAULT 'OPTIONAL' CHECK (inclusion = 'OPTIONAL'),
    PRIMARY KEY (license_id, feature_code),
    FOREIGN KEY (license_id, product_code) REFERENCES licenses(id, product_code),
    FOREIGN KEY (product_code, feature_code, inclusion) REFERENCES product_features(product_code, feature_code, inclusion)
);
```

### expiry_reminders
**Purpose:** prevents duplicate reminders. A new end date produces new reminders.

```sql
CREATE TABLE expiry_reminders (
    license_id    UUID NOT NULL REFERENCES licenses(id),
    valid_until   DATE NOT NULL,
    days_before   INT NOT NULL CHECK (days_before > 0),
    announced_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (license_id, valid_until, days_before)
);
```

### change_requests
**Purpose:** dual control requests. **Invariants:** maker and signer differ; one `PENDING` per corporate and product.

```sql
CREATE TABLE change_requests (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    change_type      VARCHAR(32) NOT NULL CHECK (change_type IN (
                         'GRANT_LICENSE', 'UPDATE_LICENSE', 'SUSPEND_LICENSE', 'REACTIVATE_LICENSE', 'TERMINATE_LICENSE')),
    corporate_id     UUID NOT NULL REFERENCES corporate_projections(corporate_id),
    product_code     VARCHAR(32) NOT NULL REFERENCES products(code),
    license_id       UUID REFERENCES licenses(id),  -- NULL for GRANT_LICENSE until approved
    base_version     BIGINT NOT NULL,
    before_state     JSONB NOT NULL,
    proposed_state   JSONB NOT NULL,
    content_digest   VARCHAR(80) NOT NULL,
    reason           VARCHAR(500) NOT NULL,
    status           VARCHAR(16) NOT NULL DEFAULT 'PENDING' CHECK (status IN (
                         'PENDING', 'APPROVED', 'REJECTED', 'CANCELLED', 'EXPIRED', 'STALE')),
    maker_id         UUID NOT NULL,
    submitted_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at       TIMESTAMPTZ NOT NULL,
    signer_id        UUID,
    decided_at       TIMESTAMPTZ,
    decision_reason  VARCHAR(500),
    CHECK (signer_id IS NULL OR signer_id <> maker_id),
    CHECK (status NOT IN ('APPROVED', 'REJECTED') OR signer_id IS NOT NULL),
    CHECK (status <> 'REJECTED' OR decision_reason IS NOT NULL),
    CHECK (change_type = 'GRANT_LICENSE' OR license_id IS NOT NULL),
    CHECK (status <> 'APPROVED' OR license_id IS NOT NULL)
);
CREATE UNIQUE INDEX uq_change_pending ON change_requests(corporate_id, product_code) WHERE status = 'PENDING';
CREATE INDEX idx_change_list ON change_requests(status, submitted_at DESC);
CREATE INDEX idx_change_expiry ON change_requests(expires_at) WHERE status = 'PENDING';
```

### license_history
**Purpose:** an append-only trail of every license version. `UPDATE` and `DELETE` are refused through database privileges.

```sql
CREATE TABLE license_history (
    id            BIGSERIAL PRIMARY KEY,
    license_id    UUID NOT NULL REFERENCES licenses(id),
    version       BIGINT NOT NULL,
    cause         VARCHAR(32) NOT NULL CHECK (cause IN ('CHANGE_REQUEST', 'CORPORATE_CLOSED')),
    cause_ref     VARCHAR(128) NOT NULL,            -- request_id or event_id
    maker_id      UUID,
    signer_id     UUID,
    before_state  JSONB NOT NULL,
    after_state   JSONB NOT NULL,
    occurred_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (license_id, version),
    CHECK (cause <> 'CHANGE_REQUEST' OR (maker_id IS NOT NULL AND signer_id IS NOT NULL AND maker_id <> signer_id))
);
```

Starting and ending by date does not write history, because the license content does not change; the dates are already in the version in effect.

## 12.4 ERD

```mermaid
erDiagram
    products ||--|{ product_features : "contains"
    products ||--o{ licenses : "licensed as"
    corporate_projections ||--o{ licenses : "has"
    licenses ||--o{ license_features : "chooses"
    product_features ||--o{ license_features : "referenced by"
    licenses ||--o{ expiry_reminders : "reminded by"
    licenses ||--o{ license_history : "records"
    corporate_projections ||--o{ change_requests : "requested for"
    licenses |o--o{ change_requests : "changed by"
```

## 12.5 Data Lifecycle and Migration

- Licenses are never deleted; `TERMINATED` replaces soft delete. Removed optional features are deleted from `license_features`, with their trail in `license_history`.
- Product and feature codes are never deleted or reused; products no longer sold become `RETIRED`.
- New features are added to the catalog first, then the module that checks them is released.
- Changing `INCLUDED` features immediately affects every holder of the product, so the change is reviewed by Product.
- The history retention period is not decided yet (OQ-05).

---

# 13. Domain Events

The envelope, outbox, retries, and inbox follow §9 of the Platform Conventions with prefix `license.`, `source_service` `license-module`, and `event_version` `1.0`. The Kafka record key is `corporate_id`, so order per corporate is kept.

## 13.1 Event List

| ID | Event | Trigger | Producer | Consumers |
|---|---|---|---|---|
| EVT-PL-01 | `LicenseGranted`, `LicenseUpdated`, `LicenseSuspended`, `LicenseReactivated`, `LicenseTerminated` | A change was applied | ProductLicense | Audit, Notification |
| EVT-PL-02 | `LicenseActivated`, `LicenseExpired` | The start date arrived; the end date passed | ProductLicense | Notification, Audit |
| EVT-PL-03 | `LicenseExpiring` | 30 and 7 days before the end date | ProductLicense | Notification |
| EVT-PL-04 | `LicenseChangeSubmitted`, `LicenseChangeApproved`, `LicenseChangeRejected`, `LicenseChangeCancelled`, `LicenseChangeExpired`, `LicenseChangeStale` | Request created or ended | LicenseChangeRequest | Notification, Audit |

A license that is active right at approval emits `LicenseGranted` with `effective_status` `ACTIVE`, without `LicenseActivated`. Other modules must not build a copy of licenses from events to make decisions; decisions always go through the RPCs.

## 13.2 License Events (EVT-PL-01, EVT-PL-02)
**Business Meaning:** the latest state of one license. All use the same complete payload.

```json
{
  "license_id": "71d0a5b2-3c4e-4f60-9a1b-2c3d4e5f6071",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "product_code": "DOMESTIC_PAYMENT",
  "license_version": 1,
  "admin_status": "GRANTED",
  "effective_status": "SCHEDULED",
  "valid_from": "2027-01-01",
  "valid_until": "2027-12-31",
  "features": ["transaction.domestic_transfer", "transaction.bulk_upload"],
  "suspension_category": null,
  "cause": "CHANGE_REQUEST",
  "cause_ref": "8f0e1d2c-3b4a-4958-8776-655443322110"
}
```

For EVT-PL-02, `cause` is `PERIOD` and `cause_ref` is empty; `license_version` does not change.

## 13.3 LicenseExpiring
**Business Meaning:** a license will end soon and its renewal needs a decision.

```json
{
  "license_id": "71d0a5b2-3c4e-4f60-9a1b-2c3d4e5f6071",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "product_code": "DOMESTIC_PAYMENT",
  "valid_until": "2027-12-31",
  "days_before": 30
}
```

## 13.4 LicenseChange*
**Business Meaning:** a request awaits a decision, or its final outcome. Only `LicenseChangeApproved` comes with an EVT-PL-01 event.

```json
{
  "request_id": "8f0e1d2c-3b4a-4958-8776-655443322110",
  "change_type": "GRANT_LICENSE",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "product_code": "DOMESTIC_PAYMENT",
  "license_id": "71d0a5b2-3c4e-4f60-9a1b-2c3d4e5f6071",
  "status": "APPROVED",
  "maker_identity_id": "5b1e0c1a-0021-4c1e-9a10-000000000021",
  "signer_identity_id": "5b1e0c1a-0022-4c1e-9a10-000000000022",
  "reason": "New agreement",
  "decision_reason": null
}
```

## 13.5 Consumed Events

| Event | Action |
|---|---|
| `corporate.CorporateRegistered` | Create the corporate projection; no licenses yet |
| `corporate.CorporateSuspended`, `corporate.CorporateReactivated` | Update the projection status |
| `corporate.CorporateClosed` | Terminate all licenses; open requests become `STALE` |

---

# 14. State Machines

## 14.1 License Administrative Status

```mermaid
stateDiagram-v2
    [*] --> GRANTED : Grant approved
    GRANTED --> GRANTED : Period or features changed
    GRANTED --> SUSPENDED : Suspension approved
    SUSPENDED --> SUSPENDED : Period or features changed
    SUSPENDED --> GRANTED : Reactivation approved
    GRANTED --> TERMINATED : Terminated or corporate closed
    SUSPENDED --> TERMINATED : Terminated or corporate closed
    TERMINATED --> [*]
```

| Transition | Guard | Side effects |
|---|---|---|
| → `GRANTED` | Corporate `ACTIVE`; product `AVAILABLE`; no open license | `LicenseGranted` |
| `GRANTED` → `SUSPENDED` | Category and reason provided; not expired | `LicenseSuspended` |
| `SUSPENDED` → `GRANTED` | Not expired; corporate `ACTIVE` | `LicenseReactivated` |
| → `TERMINATED` | Reason provided, or `CorporateClosed` | `LicenseTerminated` |

**Invalid transitions:** all transitions from `TERMINATED`, and suspending an expired license (`ERR-PL-006`).

## 14.2 License Effective Status

Computed in this order; the first matching row is the answer:

| Order | Condition | Effective status | Entitlement available |
|---|---|---|---|
| 1 | Administrative status `TERMINATED` | `TERMINATED` | No |
| 2 | Today is after the end date | `EXPIRED` | No |
| 3 | Administrative status `SUSPENDED` | `SUSPENDED` | No |
| 4 | Today is before the start date | `SCHEDULED` | No |
| 5 | Otherwise | `ACTIVE` | Yes, if the corporate is `ACTIVE` |

```mermaid
stateDiagram-v2
    [*] --> SCHEDULED : Starts in the future
    [*] --> ACTIVE : Starts today
    SCHEDULED --> ACTIVE : Start date arrives
    ACTIVE --> EXPIRED : End date passes
    EXPIRED --> ACTIVE : Renewed
    SCHEDULED --> SUSPENDED : Suspended
    ACTIVE --> SUSPENDED : Suspended
    SUSPENDED --> ACTIVE : Reactivated
    SUSPENDED --> SCHEDULED : Reactivated before the start
    SUSPENDED --> EXPIRED : End date passes
    EXPIRED --> SUSPENDED : Renewed while still suspended
    SCHEDULED --> TERMINATED
    ACTIVE --> TERMINATED
    SUSPENDED --> TERMINATED
    EXPIRED --> TERMINATED
    TERMINATED --> [*]
```

The corporate status is deliberately not part of the license status, so it is clear whether the cause is the license or the corporate.

## 14.3 Change Request Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING : Submitted by the maker
    PENDING --> APPROVED : Approved by another signer
    PENDING --> REJECTED : Rejected by the signer
    PENDING --> CANCELLED : Cancelled by the maker
    PENDING --> EXPIRED : Older than 7 days
    PENDING --> STALE : License version changed or corporate closed
    APPROVED --> [*]
    REJECTED --> [*]
    CANCELLED --> [*]
    EXPIRED --> [*]
    STALE --> [*]
```

| Transition | Guard | Side effects |
|---|---|---|
| → `APPROVED` | Signer is not the maker; permission; AAL2; matching digest and version; content still valid | The license changes and the event is written in the same transaction |
| → `REJECTED` | Signer is not the maker; permission; AAL2; reason provided | Maker notified |
| → `CANCELLED` | The actor is the maker | — |
| → `EXPIRED`, `STALE` | System | Maker notified |

**Invalid transitions:** all transitions from a final status (`ERR-PLR-003`). `EXPIRED` on a request has a different meaning from `EXPIRED` on a license.

---

# 15. Sequence Diagrams

The diagrams simplify the BFF and Kong, and show the outbox relay as an arrow to Kafka.

## 15.1 Granting a License

```mermaid
sequenceDiagram
    actor MK as Bank Administrator (maker)
    participant GW as BFF + Kong
    participant PL as Product License
    participant AZ as Authority
    participant DB as PostgreSQL
    participant KF as Kafka
    MK->>GW: Choose corporate, product, features, period
    GW->>PL: POST /license/admin/change-requests
    PL->>AZ: CheckPermission(license.change.submit)
    alt Denied or unavailable
        PL-->>MK: ERR-PLR-007
    else Allowed
        PL->>DB: Validate corporate, product, features, open license
        alt Invalid
            PL-->>MK: ERR-PL-002 … ERR-PL-009
        else Valid
            PL->>DB: Store PENDING and outbox
            PL-->>MK: request_id
            PL->>KF: LicenseChangeSubmitted
        end
    end
```

## 15.2 Approving a Change

```mermaid
sequenceDiagram
    actor SG as Bank Administrator (signer)
    participant PL as Product License
    participant AZ as Authority
    participant DB as PostgreSQL
    participant KF as Kafka
    SG->>PL: GET /change-requests/{id}
    PL-->>SG: Differences, warnings, digest
    SG->>PL: POST …/approve (content_digest)
    PL->>AZ: CheckPermission(license.change.approve)
    AZ-->>PL: allowed = true
    PL->>DB: BEGIN, lock request and license
    PL->>PL: Check signer, AAL2, digest, version, content
    alt Not passed
        PL->>DB: ROLLBACK
        PL-->>SG: ERR-PLR-* / ERR-PL-*
    else Passed
        PL->>DB: Apply license, history, outbox, COMMIT
        PL-->>SG: APPROVED, effective_status
        PL->>KF: LicenseChangeApproved, LicenseGranted
    end
```

## 15.3 Starting and Ending by Date

```mermaid
sequenceDiagram
    participant TX as Transaction
    participant PL as Product License
    participant DB as PostgreSQL
    participant SC as Scheduler
    participant KF as Kafka
    Note over PL: 1 January 2028 at 00:00 Jakarta time, end date 31 December 2027
    TX->>PL: CheckEntitlement
    PL->>DB: Read license and corporate status
    PL-->>TX: allowed = false, LICENSE_EXPIRED
    Note over SC: Runs a few minutes later
    SC->>DB: Lock licenses with an outdated announced_status
    SC->>DB: Write marker and outbox, COMMIT
    SC->>KF: LicenseExpired
```

## 15.4 Suspension and Its Effect

```mermaid
sequenceDiagram
    actor SG as Bank Administrator (signer)
    participant PL as Product License
    participant KF as Kafka
    participant NF as Notification
    actor US as Corporate User
    participant TX as Transaction
    SG->>PL: Approve SUSPEND_LICENSE
    PL->>PL: GRANTED becomes SUSPENDED
    PL-->>SG: APPROVED
    PL->>KF: LicenseSuspended
    KF->>NF: Notify corporate admins
    US->>TX: Create a transfer
    TX->>PL: CheckEntitlement(transaction.domestic_transfer)
    PL-->>TX: allowed = false, LICENSE_SUSPENDED
    TX-->>US: Product not available
```

## 15.5 API Client Registration

```mermaid
sequenceDiagram
    actor AD as Corporate Admin
    participant ID as Identity
    participant PL as Product License
    AD->>ID: Submit CREATE_API_CLIENT
    ID->>PL: HasProduct(corporate_id, API_ACCESS)
    alt Not licensed
        PL-->>ID: has_product = false
        ID-->>AD: ERR-CR-011
    else No answer
        ID-->>AD: Registration refused
    else Licensed
        PL-->>ID: has_product = true
        ID-->>AD: Request PENDING
        Note over ID,PL: Checked once more at signing
    end
```

## 15.6 Corporate Closed

```mermaid
sequenceDiagram
    participant CO as Corporate
    participant KF as Kafka
    participant PL as Product License
    participant DB as PostgreSQL
    CO->>KF: CorporateClosed
    KF->>PL: Consume (inbox, source_version)
    PL->>DB: Projection CLOSED, all checks are denied at once
    PL->>DB: Terminate licenses, open requests become STALE, history, outbox
    PL->>KF: LicenseTerminated per license
```

## 15.7 Three Checks on One Transaction

```mermaid
sequenceDiagram
    actor US as Corporate User
    participant TX as Transaction
    participant PL as Product License
    participant AZ as Authority
    participant WF as Workflow
    US->>TX: Create a transfer
    TX->>PL: CheckEntitlement
    PL-->>TX: The corporate is entitled
    TX->>AZ: CheckTransactionAuthority
    AZ-->>TX: The user is authorized, with limits
    TX->>WF: GetActiveConfiguration
    WF-->>TX: Assignments and approval rules
    TX-->>US: Transaction awaiting approval
```

This order is only an illustration; the Transaction PRD decides it, including whether the license is checked again at final approval (OQ-04).

---

# 16. Security Design

## 16.1 Threat Model

| Threat | Scenario | Control |
|---|---|---|
| License without an agreement | One bank admin gives a product to a certain corporate | Dual control, mandatory agreement reference, history, and Audit events |
| Self-approval | A maker tries to approve | Refused by the domain and a database constraint; Authority also separates maker and signer roles |
| Content changed after review | The signer approves different content | Digest and `base_version` |
| A corporate changes its own license | A corporate admin calls a bank endpoint | `/admin/*` endpoints accept only bank portal tokens, plus a permission check |
| Viewing another corporate's licenses | Changing `corporate_id` in a request | `corporate_id` always comes from the token; the corporate API has no such parameter |
| Bypassing the license check | Calling a feature directly although its menu is hidden | The module providing the feature checks it; the menu is not a control |

## 16.2 Access Model

| Layer | Question | Enforced by |
|---|---|---|
| Authentication | Who is the caller? | Authentication and Kong |
| Authorization | May this person manage licenses? | This module, with Authority's answer (RBAC) |
| Entitlement | May the corporate use this feature? | The module providing the feature, with this module's answer |

- **ABAC.** Not needed in the MVP; the only attribute is the corporate from the token.
- **Tenant isolation.** Every corporate query is filtered by the `corporate_id` from the token.
- **Dual control.** Applies to all five change types. The only change without a signer is termination due to corporate closure, which was already approved in Corporate.

## 16.3 Data Protection and Audit

- This module stores no personal data. Agreement references and suspension reasons are business confidential: they are not shown to corporates and not logged.
- Encryption, TLS, and service-to-service identity follow §5.2 of the Platform Conventions; callers are restricted per RPC (§11.4).
- "Not available" answers are written as structured logs with caller, code, and reason.

---

# 17. Non-Functional Requirements

Figures without another note are proposed targets [P], not SLAs. Values without a basis are marked TBD.

| ID | Aspect | Requirement | Target |
|---|---|---|---|
| NFR-PL-01 | Performance | `HasProduct`, `CheckEntitlement` | p99 < 50 ms |
| NFR-PL-02 | Performance | Submission and approval | p99 < 500 ms |
| NFR-PL-03 | Availability | Decision RPCs; an outage stops new transactions | 99.95% per month, same as Workflow and Authority |
| NFR-PL-04 | Scalability | Number of corporates, products, and checks per second | TBD (OQ-06) |
| NFR-PL-05 | Data consistency | Committed changes are visible in the next check | 100% |
| NFR-PL-06 | Reliability | Start and end announcements emitted after the date arrives | < 15 minutes |
| NFR-PL-07 | Data consistency | Corporate status events applied under normal conditions | < 5 seconds |
| NFR-PL-08 | Security | Penetration tests cover self-approval and cross-corporate access | No open critical or high findings |
| NFR-PL-09 | Auditability | Every license version has a cause and reference | 100% |
| NFR-PL-10 | Maintainability | Every product and feature code used by other modules is in the catalog; checked in CI | 100% |
| NFR-PL-11 | Backup, restore, and disaster recovery | RPO, RTO, and restore test schedule | TBD (OQ-07) |

## 17.1 Product License-Specific Observability

| Metric | Proposed alert |
|---|---|
| Decision RPC latency and failures | Failures > 1% in 5 minutes |
| `UNKNOWN_PRODUCT`, `UNKNOWN_FEATURE` | One occurrence; usually a release error |
| Lagging start or end announcements | > 15 minutes |
| Licenses ending within 7 days without a request | Daily report to Operations |
| Event consumption lag | > 60 seconds |

---

# 18. Risks

| ID | Type | Risk | Impact | Likelihood | Mitigation | Owner |
|---|---|---|---|---|---|---|
| R-01 | Business | A license ends because renewal is late, stopping the corporate's transactions | High | Medium | Two reminders and a daily report; decide on a grace period (OQ-02) | Corporate Banking Operations |
| R-02 | Business | The bank's product list is not set | High | High | Decide OQ-03 before Transaction is implemented | Head of Product |
| R-03 | Technical | An outage of this module stops new transactions | High | Low | Decision RPCs depend only on their own database; several instances | Platform Engineering |
| R-04 | Integration | Registered API clients or premium factors keep working after their license ends | Medium | High | Decide OQ-01; API clients cannot transact in the MVP yet | Product Owner, Security Architecture |
| R-05 | Security | Licenses are treated as permissions during implementation | Medium | Medium | BR-PL-010 and integration tests for each separately | QA Lead |
| R-06 | Data consistency | Feature codes in other modules differ from the catalog | Medium | Medium | CI check and alerts | Platform Engineering |
| R-07 | Operational | A new corporate is not given any product | Medium | Medium | The portal shows corporates without licenses | Corporate Banking Operations |

---

# 19. Future Enhancements

All items belong to the Product License bounded context.

| ID | Feature | Reason for deferral | What to prepare |
|---|---|---|---|
| F-001 | Catalog management through the portal | Few products, and new features need a release anyway | `Product` is already a separate aggregate |
| F-002 | Product-specific configuration and quotas | No module needs it yet | Per-feature configuration values on the license, returned by `CheckEntitlement` |
| F-003 | Product requests from the Corporate Portal | Handled outside the system first | The corporate's request becomes input for the bank maker, not a replacement for dual control |
| F-004 | Bundles of several products | No product list yet (OQ-03) | One request with many licenses |
| F-005 | Trials and automatic renewal | No commercial policy yet | A new cause in the history |

---

# 20. Decision Status and Open Questions

## 20.1 Decisions

| ID | Decision | Status | Reference |
|---|---|---|---|
| D-01 | Product Catalog is part of this service in the MVP, as a separate aggregate | Confirmed | §5.3 |
| D-02 | Licenses are separate from user permissions | Confirmed | BR-PL-010 |
| D-03 | Fixed dual control: one maker and one signer, enforced in this module | Confirmed | BR-PL-001 |
| D-04 | `HasProduct` is provided for Identity and Authentication, used outside the login path | Confirmed | §6.2 |
| D-05 | Only the bank manages licenses; corporates only view them | Proposed | §8.2 |
| D-06 | Every transaction type requires a licensed feature | Proposed | FR-ENT-002 |
| D-07 | Licenses are granted through a separate request after the corporate is registered, not inside onboarding | Pending | OQ-08 |
| D-08 | There is no grace period after a license ends | Pending | OQ-02 |

## 20.2 Architectural Decisions

| ID | Decision | Alternative not chosen | Status |
|---|---|---|---|
| AD-01 | The effective status is computed when asked | Status changed by a scheduler: licenses stay active if it is late | Proposed |
| AD-02 | Decisions through RPCs, without copies in other modules | Licenses in tokens or projections: late suspension and duplicated date rules | Proposed |
| AD-03 | Corporate status is projected from events | Calling Corporate on every decision: adds latency and a failure point | Proposed |
| AD-04 | One license per corporate and product, renewed in place | A new license per period: split history and possible overlapping periods | Proposed |

## 20.3 Assumptions and Open Questions

| ID | Assumption | Consequence if wrong |
|---|---|---|
| A-01 | "Product Licensing" in the Identity and Authentication PRDs is this module | The §6 relationships are remapped |
| A-02 | Commercial agreements are managed outside the platform | The agreement reference must be validated with another system |
| A-03 | All corporates use Asia/Jakarta dates | A time zone is stored per corporate |

| ID | Question | Interim proposal |
|---|---|---|
| OQ-01 | Must registered API clients and premium MFA factors stop when their license is suspended or ends? | MFA factors keep working so login security does not drop. For API clients, their transactions are refused through an `API_ACCESS` check, once Transaction supports host-to-host |
| OQ-02 | Is a grace period needed after the end date? | No; reminders at 30 and 7 days |
| OQ-03 | What is the official list of products and features the bank sells, including which MFA factors are premium? | The §11.1 catalog |
| OQ-04 | What happens to in-flight transactions when a license stops? | Transactions already created may finish; new ones are refused. To be set in the Transaction PRD |
| OQ-05 | How long is license history kept? | Not deleted until Compliance decides |
| OQ-06 | What are the number of corporates and the peak check load? | TBD |
| OQ-07 | What are the RPO and RTO targets? | TBD |
| OQ-08 | Are initial products also submitted during onboarding? (OQ-03 of the Corporate PRD) | No; a separate request after `CorporateRegistered`, so a license failure does not hold up onboarding |

## 20.4 Changes Needed in Other PRDs

| PRD | Section | Change |
|---|---|---|
| Authentication | §6.2 | State `HasProduct(corporate_id, "PREMIUM_MFA")`, which factors are premium, and that ordinary factors can still be registered when this module is unavailable |
| Identity | §6.2, §7.4 | The `HasProduct` contract already matches; the name "Product Licensing" can be aligned to Product License |
| Corporate | D-10, OQ-03 | Close once OQ-08 in this document is decided |
| Authority | §11.1 | The `license.*` permissions are added to the role catalog (v0.3.0) |

---

**Document Control**

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1.0 | 2026-12-26 | Platform Architecture Team | Initial draft |

**Review Required From:** Security Architecture, Platform Engineering, Corporate Banking Operations, Compliance, QA Lead

**Approval Required From:** Chief Architect, CISO, Head of Product — Banking Platform
