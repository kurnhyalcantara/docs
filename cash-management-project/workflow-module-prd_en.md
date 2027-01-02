# Product Requirements Document
## Workflow Module — Cash Management Platform (Corporate Banking)

**Document Version:** 0.3.0
**Classification:** Internal — Confidential
**Status:** Draft for Review
**Date:** 2027-01-02
**Related Documents:** `platform-conventions_en.md` (Backend Platform Conventions), `authentication-module-prd_en.md` (Authentication Module PRD), `identity-module-prd_en.md` (Identity Module PRD), `bank-administration-portal-prd_en.md` (Bank Administration Portal PRD)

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

The Workflow Module is the single source of truth for **each corporate's transaction approval policy**: who may act as Maker, Checker, and Signer, how many approvals are required, and for which amount range. It manages that policy as versioned configuration, ensures every change is approved by a second person, and provides it to the Transaction Module.

The Workflow Module answers "which approvals are **required**". The Transaction Module answers "which approvals have **been given**" for one transaction. This separation is the most important boundary in this document.

## Strategic Intent

Approval configuration is the control that protects corporate funds. One person who can loosen it alone can bypass every transaction control. The module is therefore designed with:

- **Fixed administrative dual control** — every change that takes effect is submitted by one person and approved by exactly one other person. The rule is the same for corporate admins and bank admins, and cannot be configured
- **Immutable versions** — every change produces a new version; in-flight transactions keep the version they are bound to
- **Configuration without code changes** — corporates manage their own matrix within limits set by the bank
- **Configuration that can always be carried out** — an unreachable quorum is rejected before it takes effect
- **Auditability** — every version can be traced to its submitter, approver, reason, and approved content

## Scope Boundary

This module does **not** create, approve, or execute transactions, does not store transaction approval status, does not register identities, and does not own permissions. Its job ends at providing valid and stable configuration.

## Key Outcomes

| Outcome | Measure |
|---|---|
| No configuration takes effect without dual control | 100% of `ACTIVE` versions have a distinct submitter and approver |
| Configuration changes do not affect in-flight transactions | 0 content changes on versions that have been submitted |
| Active configuration can always be carried out | 0 active versions with an unreachable quorum at activation time |
| Corporates manage their own approvals | Matrix and assignment changes need no application release |

## How to Read Requirement Status

| Label | Meaning |
|---|---|
| **[C]** Confirmed | An established requirement |
| **[A]** Assumption | A temporary assumption that lets the analysis proceed |
| **[P]** Proposed | A design proposal that may still change during review |
| **[OQ]** Open Question | A business decision not yet made; detailed in §20 |
| **[F]** Future | Not available in Phase 1 |

---

# 2. Business Capability Analysis

## 2.1 Why Workflow Configuration Is Needed

Each corporate has its own authorization policy. One corporate is satisfied with a single Signer for payroll, while another requires two directors for transfers above a certain amount. The bank cannot write every variation into application code.

Workflow exists to solve one business problem: **turning each corporate's authorization policy into configuration that is controlled, executable, and provable**.

Without Workflow:
- every approval variation requires a code change and a release;
- all transaction types and amounts are treated alike, so controls are either too loose or too heavy;
- separation of duties depends on user discipline, not on the system;
- one admin can lower approval requirements unnoticed;
- auditors cannot determine which rules applied when a transaction was created.

## 2.2 Business Capabilities Provided

| Capability | Description | Realization in the domain model |
|---|---|---|
| Workflow Definition | Workflow structure and limits per transaction type, managed by the bank | `WorkflowDefinition` aggregate |
| Workflow Configuration | One corporate's approval policy | `WorkflowConfiguration` aggregate |
| Approval Matrix | Rules per amount range with stages and quorums | Entities inside a configuration version |
| Role Assignment | Assignment of users as Maker, Checker, Signer | Entity inside a configuration version |
| Approval Policy | Role combination rules | Value object inside a version, not an aggregate |
| Workflow Versioning | Versions, active version, and comparison | `ConfigurationVersion` entity |
| Configuration Approval | Submission of and decision on changes | `AdministrativeApproval` aggregate |
| Workflow Snapshot | A stable copy of version content for transactions | Read representation of one version |
| Configuration History | Trail of changes and decisions | Append-only records |

## 2.3 Problems Solved

| Problem | Impact | Workflow Solution |
|---|---|---|
| Approval policies differ per corporate | Expensive and slow code customization | Configuration per corporate, transaction type, and currency |
| Transaction risk varies with amount | Controls are not proportionate to risk | Rules per amount range |
| A transaction creator approves their own transaction | Internal fraud | A Maker may not be a Checker, nor a Signer on the same transaction |
| An admin loosens controls alone | Every transaction control can be bypassed | Administrative dual control |
| The quorum cannot be reached | Transactions get stuck | Quorum reachability validation before submission and approval |
| Rules change mid-transaction | Disputes and inconsistent audit results | Transactions are bound to an immutable version |
| An assigned user is deactivated | Transactions lose an approver | At-risk quorum detection and admin notification |

## 2.4 Capabilities Outside Workflow

| Capability | Owner | Reason |
|---|---|---|
| User identity and status | Identity Module | User existence changes because of employment events, not approval policy |
| Permissions and administrative roles | Authority Module | The right to perform actions applies across modules |
| Account data | Account Module | Accounts have their own lifecycle |
| Credentials, MFA, sessions, tokens | Authentication Module | Proof of identity |
| Transaction creation, approval status, and execution | Transaction Module | The status of one transaction is a transaction process; Workflow only sets the requirements |
| Email, SMS, and notification delivery | Notification Module | Workflow only emits events |
| Long-term audit storage | Audit Module | Workflow keeps its configuration history and emits events |

---

# 3. Domain Discovery

Domain Discovery uses the Event Storming methodology and follows the configuration journey, from the bank setting a definition to a transaction using the configuration.

## 3.1 Identified Actors

| Actor | Type | Responsibilities and Interaction Pattern |
|---|---|---|
| Corporate Admin | Human | Corporate Portal (through the BFF). Prepares configuration, matrix, and assignments; submits changes; views history. Acts as administrative maker |
| Corporate SysAdmin | Human | Corporate Portal (through the BFF). Reviews, approves, or rejects submissions. Acts as administrative signer |
| Bank Administrator | Human | Bank Administration Portal (through the BFF). Manages Workflow Definitions under maker-signer between Bank Administrators |
| Transaction Module | System | Retrieves configuration over gRPC; subscribes to activation events |
| Authority Module | System | Answers permission checks |
| Identity Module | System | Validates user references; emits identity status changes |
| Account Module | System | No interaction in Phase 1; needed if per-account rules are adopted (F-001) |
| Notification Module, Audit Module | System | Event subscribers |
| Workflow Scheduler | Internal system | Marks expired submissions |

**Corporate SysAdmin [C].** SysAdmin is a role in Authority with the `workflow.config.approve` permission, not a new principal type. In Identity, Corporate Admin and Corporate SysAdmin are both of type `CORPORATE_ADMIN`.

**Other SysAdmin capabilities.** In this module, SysAdmin can only view configuration and its history and decide on submissions. Capabilities in other modules are defined by those modules' PRDs.

## 3.2 Key Domain Events Discovered (Raw)

1. Definition submitted, approved, rejected
2. Definition activated / deactivated
3. Configuration created
4. Draft version created (new or copied)
5. Approval matrix changed
6. Assignments changed
7. Role combination policy changed
8. Draft discarded
9. Submission created (activation or deactivation)
10. Submission approved
11. Submission rejected
12. Submission cancelled
13. Submission expired
14. Submission became stale
15. Version activated
16. Previous version superseded
17. Configuration deactivated
18. Active configuration's quorum at risk / recovered

§13 determines which events are published and which stay internal.

## 3.3 Identified Commands

| Command | Actor |
|---|---|
| `SubmitDefinitionChange` | Bank Administrator (maker) |
| `CreateWorkflowConfiguration` | Corporate Admin |
| `CreateDraftVersion` | Corporate Admin |
| `ConfigureApprovalMatrix` | Corporate Admin |
| `AssignTransactionalRoles` | Corporate Admin |
| `ValidateVersion` | Corporate Admin |
| `DiscardDraft` | Corporate Admin |
| `SubmitVersion` | Corporate Admin |
| `SubmitDeactivation` | Corporate Admin |
| `ApproveChange` / `RejectChange` | Corporate SysAdmin (configuration); another Bank Administrator (definition) |
| `CancelChange` | The administrative maker who submitted it |
| `ExpireChanges` | Scheduler |
| `UpdateAssigneeStatus` | System, from Identity events |

There is no `ActivateWorkflowConfiguration` command: activation is a direct consequence of approval (§8.5), so it cannot be run separately.

## 3.4 Business Processes

| Process | Start | Steps | End |
|---|---|---|---|
| Configuration management | The corporate needs a new policy | Create a configuration or draft version, set the matrix, set assignments, validate | Draft passes validation |
| Change submission | Draft is ready | Corporate Admin submits with a reason; content is frozen; digest is computed | Submission is `PENDING` |
| Change approval | Submission is `PENDING` | SysAdmin reviews the content and differences, then approves or rejects | Submission is decided |
| Configuration activation | Submission is approved | In the same database transaction: the version becomes `ACTIVE`, the previous version `SUPERSEDED` | Activation event is emitted |
| Configuration consumption | A transaction is created | The Transaction Module retrieves the active version, binds the transaction to it, and selects the amount rule | The transaction carries a `version_id` |

---

# 4. Ubiquitous Language

| Term | Definition |
|---|---|
| **Workflow** | The sequence of approvals required before a transaction may be executed |
| **Workflow Definition** | The bank-owned framework for one transaction type: available stages, quorum limits, maximum number of rules, and currencies |
| **Workflow Configuration** | One corporate's approval policy for one transaction type and one currency, within the limits of the Definition |
| **Workflow Version / Configuration Version** | One complete, sequentially numbered revision of a Workflow Configuration. Both terms mean the same; this document uses "version" |
| **Workflow Step** | Synonym of approval stage. This document uses "stage" (Approval Stage) |
| **Approval Matrix** | The set of all Approval Rules in one version |
| **Approval Rule** | One matrix row: an amount range with its applicable stages and quorums |
| **Approval Stage** | One stage in a rule, for one role (`CHECKER` or `SIGNER`) |
| **Approval Policy** | Provisions that apply to the whole version. Phase 1: whether one person may act as Checker and Signer on the same transaction |
| **Approval Sequence** | The order of stages: Checker, then Signer |
| **Sequential Approval** | The next stage opens only after the previous stage's quorum is met |
| **Parallel Approval** | Several people in one stage may approve in any order. Applies within a stage, not between stages |
| **Approval Quorum** | The number of approvals from different people that completes one stage |
| **Minimum Approval** | The lower bound of the quorum per stage, set by the Definition |
| **Maker** | Transactional role: creates and submits transactions |
| **Checker / Verifier** | Transactional role: reviews transactions |
| **Signer / Approver** | Transactional role: gives final approval |
| **Role Assignment** | The assignment of a user to one transactional role, for all rules or a specific rule |
| **Administrative Dual Control** | The fixed control over configuration and definition changes: one administrative maker, one different administrative signer, one approval |
| **Configuration Approval** | The application of Administrative Dual Control to a Workflow Configuration |
| **Active Configuration** | A configuration that has an `ACTIVE` version |
| **Workflow Snapshot** | The complete content of one submitted version, provided to consumers together with its digest |
| **Transaction Reference** | The `version_id`, `content_digest`, and `rule_code` that the Transaction Module stores on its transaction |

## 4.1 Easily Confused Terms

| Pair | Difference |
|---|---|
| Definition vs. Configuration | A Definition is the **limits** the bank sets for all corporates. A Configuration is one corporate's **choice** within those limits |
| Administrative Approval vs. Transaction Approval | The former approves a change to the **rules**, is owned by Workflow, and always takes one signer. The latter approves a **transaction**, is owned by the Transaction Module, and follows the matrix |
| Administrative Role vs. Transactional Role | Corporate Admin and SysAdmin manage rules and do not transact. Maker, Checker, and Signer transact and do not manage rules |
| Version vs. Snapshot | A Version is an entity whose status can change (e.g., `ACTIVE` to `SUPERSEDED`). A Snapshot is the version's content, which never changes once submitted |
| Sequence vs. Quorum | Sequence determines **which stage comes first**. Quorum determines **how many people** per stage |

To avoid confusion, "Maker" and "Signer" without a qualifier always mean the transactional roles. For dual control, this document writes "administrative maker" and "administrative signer".

---

# 5. Bounded Context

## 5.1 Workflow Bounded Context: Definition

The **Workflow Bounded Context** is responsible for:

1. Managing Workflow Definitions per transaction type
2. Managing Workflow Configurations per corporate, including matrix, policy, and assignments
3. Ensuring the version in force is valid and executable
4. Enforcing administrative dual control
5. Keeping versions immutable and traceable
6. Providing the configuration contract to the Transaction Module

## 5.2 Inside the Workflow Bounded Context

| Concern | Reason |
|---|---|
| Workflow Definition | Sets the limits used to validate configuration |
| Approval matrix, stages, quorums, policy | The core of approval policy |
| Transactional role assignment | Needed to prove that a quorum is reachable; must be consistent with the matrix |
| Versions and snapshots | Only the owner of the content can guarantee it does not change |
| Submission and approval of changes | Must be atomic with version activation |
| Configuration history | Part of the configuration lifecycle |

## 5.3 Outside the Workflow Bounded Context

| Concern | Owner | Relationship with Workflow |
|---|---|---|
| User identity | Identity Module | Workflow stores the `identity_id` and validates it |
| User permissions | Authority Module | Basis for administrative authorization checks; transaction permissions are checked by the Transaction Module |
| Account data | Account Module | Referenced only if per-account rules are adopted (F-001) |
| Transaction approval status and execution | Transaction Module | Uses the configuration to run approvals |
| Authentication | Authentication Module | Provides the caller context forwarded by the gateway |

## 5.4 Boundary Justification

**Business ownership.** Approval policy is owned by corporate admins and its limits by the bank. Transactions are owned by operational users. The owners differ, and so do their interests.

**Data ownership.** No other module needs write access to matrices, versions, or assignments. Consumers only need to read snapshots.

**Lifecycle ownership.** Configuration changes a few times a year; transactions change status within minutes. Combining them couples the two lifecycles without benefit.

**Business invariants.** Quorum reachability depends on the matrix, assignments, and policy at once. All three must sit within one consistency boundary.

**Independent change and deployment.** New rules can be added without releasing the Transaction Module as long as the snapshot contract stays compatible.

**Integration contract.** The surface is narrow: two read RPCs and two events. This is a sign of a healthy boundary.

**Administrative dual control lives in Workflow [C].** Approval and activation must happen in one database transaction. If split into another service, a submission could be marked approved while its version is not yet active.

**Difference from the Identity PRD.** The Identity PRD (§2.4, §5.3, §5.4) originally named transaction approval and limits as belonging to the Workflow Context. This document narrows that: Workflow owns the approval **policy**, the Transaction Module owns its **execution** [C]. Corporate limits belong to Corporate and per-user limits to Authority; Identity PRD v0.2.0 has been aligned.

---

# 6. Context Map

## 6.1 Relationship Overview

```mermaid
flowchart TB
    BFF["Corporate Portal BFF<br/>Bank Administration Portal BFF"]
    GW["API Gateway (Kong)<br/>context from Authentication Module"]
    WF["Workflow Module<br/>(main bounded context)"]
    AZ["Authority Module<br/>(upstream)"]
    ID["Identity Module<br/>(upstream)"]
    TX["Transaction Module<br/>(downstream)"]
    NF["Notification Module<br/>(downstream)"]
    AU["Audit Module<br/>(downstream)"]
    AC["Account Module<br/>(later phase)"]

    BFF -->|REST| GW
    GW -->|REST + X-Authenticated-User| WF
    WF -->|gRPC: check permission| AZ
    WF -->|gRPC: validate users| ID
    ID -->|identity status events| WF
    TX -->|gRPC: get configuration| WF
    WF -->|activation events| TX
    WF -->|submission and decision events| NF
    WF -->|all integration events| AU
    WF -.->|account validation, F-001| AC
```

## 6.2 Context Relationships in Detail

### Workflow → Transaction
**Relationship:** Customer/Supplier with Workflow as Upstream, exposed as an Open Host Service. The Published Language is the Workflow Snapshot (§11.6).
**Synchronous:** `GetActiveConfiguration` and `GetConfigurationVersion` over gRPC.
**Asynchronous:** `WorkflowConfigurationActivated` and `WorkflowConfigurationDeactivated` for cache invalidation.
**Consistency:** strong when a transaction is created (read from Workflow); afterwards version content does not change, so no synchronization is needed.
**When Workflow is unavailable:** new transactions cannot be created (fail closed). Transactions already bound continue using the snapshot stored by the Transaction Module.

### Authority → Workflow
**Relationship:** Authority is Upstream; Workflow uses an Anti-Corruption Layer (`AuthorityPort`).
**Synchronous:** `CheckPermission(identity_id, action, corporate_id, attributes)`, the same contract Identity uses (Identity PRD §6.2). Bulk checks use `CheckPermissions` (Authority PRD §11.4).
**Consistency:** results are not cached, so revoked rights take effect immediately.
**When Authority is unavailable:** actions are rejected (fail secure) with a retryable error. RPCs for the Transaction Module are unaffected.

### Identity → Workflow
**Relationship:** Identity is Upstream; Workflow uses an Anti-Corruption Layer (`IdentityPort`).
**Synchronous:** `ValidateIdentities` validates a set of `identity_id` values when a draft is validated, submitted, and approved.
**Asynchronous:** `identity.IdentitySuspended`, `identity.IdentityReactivated`, and `identity.IdentityDeactivated` update the status of assigned users.
**When Identity is unavailable:** submission and approval are rejected with a retryable error; draft editing continues to work.

### Authentication → Workflow
**Relationship:** indirect. Kong forwards `X-Authenticated-User` (Platform Conventions §6). Workflow does not call Authentication and does not verify JWTs.

### Workflow → Notification
**Relationship:** Workflow is Upstream through events. Notification informs prospective administrative signers, administrative makers, and admins when a quorum is at risk. A failed notification does not cancel the change.

### Workflow → Audit
**Relationship:** Workflow is Upstream. All integration events are sent to Kafka through the outbox.

### Portal BFF → Workflow
**Relationship:** the BFF calls REST through Kong. The BFF combines `identity_id` values from Workflow with user names from the Identity REST API; Workflow neither stores nor returns names.

## 6.3 Contracts Workflow Needs

| Need | Contract owner | Input | Minimum output | Status |
|---|---|---|---|---|
| Permission check | Authority | user, action, corporate, attributes | allow / deny | [P] Follows the contract referenced by the Identity PRD |
| Bulk permission check | Authority | list of users, action, corporate, attributes | allow / deny per user | [P] `CheckPermissions`, Authority PRD §11.4; for warnings only |
| Bulk user validation | Identity | list of `identity_id` | `principal_type`, `corporate_id`, effective status per user | [P] `ValidateIdentities`, Identity PRD §11.5 |
| Identity status events | Identity | — | `identity_id`, status | [C] Already in the Identity PRD |
| Account validation | Account | list of `account_id`, corporate | valid / invalid per account | [F] F-001 |

---

# 7. Domain Model

## 7.1 Aggregates

Candidate evaluation:

| Candidate | Decision | Reason |
|---|---|---|
| `WorkflowDefinition` | Aggregate | Its owner, lifecycle, and consistency boundary differ from configuration |
| `WorkflowConfiguration` | Aggregate | Maintains one active version and one open version per configuration |
| `ApprovalPolicy` | Value object | Has no identity and is meaningful only inside one version |
| `ConfigurationApproval` | `AdministrativeApproval` aggregate | Its lifecycle differs from the version's. Named generically because it also serves definition changes |

### Aggregate 1: `WorkflowDefinition`
**Purpose:** sets the workflow structure and limits for one transaction type.
**Responsibilities:** stores definition versions and supplies the limits for configuration validation.
**Entities:** `DefinitionVersion`, `DefinitionStage`.
**Value objects:** `TransactionType`, `QuorumRange`, `Currency`.
**Invariants:**
- one definition per transaction type;
- at most one `ACTIVE` version;
- Phase 1 stages are always `CHECKER` (sequence 1) and `SIGNER` (sequence 2);
- `1 ≤ min_quorum ≤ max_quorum` on every stage;
- version content does not change after submission.

**Lifecycle:** §14.3. **Repository:** `WorkflowDefinitionRepository`.

### Aggregate 2: `WorkflowConfiguration`
**Purpose:** stores one corporate's approval policy for one transaction type and currency.
**Responsibilities:** keeps versions, matrix, and assignments consistent.
**Entities:** `ConfigurationVersion`, `ApprovalRule`, `ApprovalStage`, `WorkflowAssignment`.
**Value objects:** `CorporateId`, `AmountRange`, `ApprovalQuorum`, `ApprovalPolicy`, `ContentDigest`, `VersionNumber`.
**Invariants:**
- unique per (`corporate_id`, transaction type, currency);
- at most one `ACTIVE` version;
- at most one open version (`DRAFT` or `PENDING_APPROVAL`);
- only a `DRAFT` version's content can be changed;
- a version can be submitted only if it passes all validation rules (§8.4, FR-MTX-006).

**Lifecycle:** §14.1. **Repository:** `WorkflowConfigurationRepository`.

### Aggregate 3: `AdministrativeApproval`
**Purpose:** enforces administrative dual control.
**Responsibilities:** records the submission, submitter, decision, and approver.
**Entities:** none.
**Value objects:** `ApprovalSubject` (type, ID, version), `ContentDigest`, `DecisionReason`.
**Invariants:**
- only a `PENDING` submission can be decided;
- the approver or rejecter differs from the submitter;
- exactly one decision by one person;
- a rejection always carries a reason;
- one subject has only one `PENDING` submission.

**Lifecycle:** §14.2. **Repository:** `AdministrativeApprovalRepository`.

An approval changes the `AdministrativeApproval` and its subject aggregate in one database transaction. This is a deliberate exception to the "one aggregate per transaction" guideline: if it were eventual, there would be a gap in which the submission is approved but the old rules still apply.

## 7.2 Entities (inside Aggregates)

| Entity | Owner | Key Attributes |
|---|---|---|
| `DefinitionVersion` | WorkflowDefinition | version_no, status, max_rules, supported_currencies |
| `DefinitionStage` | WorkflowDefinition | sequence, role, min_quorum, max_quorum |
| `ConfigurationVersion` | WorkflowConfiguration | version_no, status, definition_version_id, source_version_id, policy, revision, content_digest |
| `ApprovalRule` | WorkflowConfiguration | rule_code, amount_range |
| `ApprovalStage` | WorkflowConfiguration | sequence, role, quorum |
| `WorkflowAssignment` | WorkflowConfiguration | identity_id, role, scope (all rules or one rule) |

`WorkflowStep` is not used because it equals `ApprovalStage`. `ConfigurationApprovalHistory` is not an entity: decisions are already stored in `AdministrativeApproval`, while the change trail is an append-only record.

## 7.3 Value Objects

| Value Object | Notes |
|---|---|
| `CorporateId`, `IdentityId` | Opaque references to other contexts |
| `TransactionType` | Transaction type code. `FeatureCode` is not used, so that only one key determines the workflow |
| `AmountRange` | Exclusive lower bound and inclusive upper bound; the upper bound may be empty (unbounded) |
| `ApprovalQuorum` | Integer ≥ 1 |
| `QuorumRange` | Minimum and maximum quorum from the definition |
| `ApprovalPolicy` | `allow_checker_as_signer` |
| `TransactionalRole` | `MAKER` / `CHECKER` / `SIGNER` |
| `VersionNumber` | Increasing number per configuration; gaps are allowed |
| `ContentDigest` | SHA-256 over the canonical version content (§16.5) |

`ApprovalThreshold` is replaced by `AmountRange`. `ApprovalSequence` is sufficiently represented by the `sequence` attribute. `TransactionLimit` is not adopted: the upper bound of the last rule caps the corporate's amounts, while per-user limits belong to Authority.

## 7.4 Domain Services

| Service | Responsibility |
|---|---|
| `VersionValidationService` | Checks a version against the definition and the §8.4 rules, including quorum reachability |
| `AdministrativeApprovalService` | Applies a decision to its subject atomically, including re-checks |
| `VersionComparisonService` | Computes the differences between two versions |
| `QuorumHealthService` | Recomputes quorum reachability of the active version based on users who are still active |

## 7.5 Repositories (Ports)

| Port | Operations |
|---|---|
| `WorkflowDefinitionRepository` | Find by transaction type, Find version, List, Save |
| `WorkflowConfigurationRepository` | Find by ID (with row lock), Find active by corporate + transaction type + currency, Find version, List by corporate, Save |
| `AdministrativeApprovalRepository` | Find by ID (with row lock), Find pending by subject, List, List expired, Save |
| `ConfigurationHistoryRepository` | Append, List by configuration, List version editors |
| `AssigneeStatusRepository` | Upsert, Find by identity IDs, Find active configurations that use an identity |

| Port to other contexts | Operations |
|---|---|
| `AuthorityPort` | `CheckPermission`, `CheckPermissions` (bulk) |
| `IdentityPort` | `ValidateIdentities` |
| `EventPublisherPort` | Write integration events to the outbox |

## 7.6 Domain Events

Aggregates raise events when their state changes. Events other modules need become integration events; the rest are only written to history. The full list is in §13.

---

# 8. Functional Requirements

## 8.1 Workflow Definition Management

**FR-DEF-001: Platform-Level Definition [P]**
Definitions apply to all corporates and are managed by Bank Administrators. Variation per corporate is expressed only through Workflow Configuration. There are no definitions specific to one corporate.

**FR-DEF-002: Definition Content [P]**
Each definition contains the transaction type, name, description, stages (role, sequence, minimum and maximum quorum), maximum number of rules, and supported currencies.

**FR-DEF-003: Boundary Between Definition and Configuration**

| Set in the Definition | Set in the Configuration |
|---|---|
| Available transaction types and currencies | Transaction type and currency in use |
| Stages and their order | Cannot be changed |
| Minimum and maximum quorum per stage | Actual quorum within those limits |
| Maximum number of rules | Amount ranges |
| — | User assignments and role combination policy |

**FR-DEF-004: Definition Changes [C]**
Creating, changing, and deactivating a definition is submitted by one Bank Administrator and approved by another (§8.5). A proposal is submitted whole; definitions have no saved drafts.

**FR-DEF-005: Impact of Definition Changes [P]**
- Configuration versions already `ACTIVE` remain in force when the definition changes.
- Later drafts and submissions are validated against the latest definition.
- Active configurations that no longer meet the latest definition are flagged `needs_review` when read by an admin.
- Deactivating a definition prevents new configurations and activation submissions, but does not stop active configurations.

## 8.2 Workflow Configuration Management

**FR-CFG-001: Creating a Configuration [C]**
The Corporate Admin selects a transaction type and currency from an active definition. The system creates the configuration with its first `DRAFT` version. If the same combination already exists → `ERR-WFL-002`.

**FR-CFG-002: Changing a Configuration [C]**
Changes are always made on a new draft version. The active version is never edited. A new draft copies the active version by default, or another chosen version.

**FR-CFG-003: Editing a Draft [P]**
Every edit carries the last `revision` read. If it differs from the stored value → `ERR-WFL-005`, and nothing is overwritten.

**FR-CFG-004: Validating a Draft [C]**
A draft can be validated at any time without submitting it. The result contains `violations` (block submission) and `warnings` (do not block).

**FR-CFG-005: Discarding a Draft [P]**
The Corporate Admin can discard a draft. The version status becomes `WITHDRAWN`; its data is not deleted.

**FR-CFG-006: Deactivating a Configuration [C]**
Deactivation goes through dual control. Once approved, the active version becomes `INACTIVE` and new transactions for that combination cannot be created. Transactions already bound continue.

**FR-CFG-007: Viewing Configuration [C]**
Corporate Admin and SysAdmin can view the list, details, versions, and history of their own corporate's configurations.

## 8.3 Transactional Role Assignment

**FR-ROLE-001: Assignment [C]**
The Corporate Admin assigns users as Maker, Checker, or Signer on a draft. Workflow stores only the `identity_id`, role, and scope.

**FR-ROLE-002: Scope [P]**
Checkers and Signers can be assigned to all rules or specific rules, for example directors only for large amounts. Makers always apply to all rules.

**FR-ROLE-003: Role Combinations**

| Combination | Within one version | On the same transaction | Status |
|---|---|---|---|
| Maker + Checker | Prohibited | Prohibited | [C] |
| Checker + Signer | Allowed | Per the `allow_checker_as_signer` policy | [C] / policy [P] |
| Maker + Signer | Allowed | Prohibited | [C] |

Version-level prohibitions are enforced by Workflow. Transaction-level prohibitions are stated in the snapshot and enforced by the Transaction Module, because only the Transaction Module knows who created the transaction.

**FR-ROLE-004: Eligible Users [P]**
Users must be of type `CORPORATE_USER`, belong to the same corporate, and be effectively active. A `CORPORATE_ADMIN` cannot be assigned, in line with BR-IDN-006 of the Identity PRD. API clients as Makers remain OQ-06.

**FR-ROLE-005: Assignment and Permission [P]**
An assignment is not a permission. To act, a user needs both: the permission in Authority and an assignment in the version the transaction is bound to. The Transaction Module checks both when the action is performed. If an assigned user does not yet have the permission, draft validation returns the `PERMISSION_MISSING` warning.

**FR-ROLE-006: User Status Changes [P]**
When a user is suspended or deactivated, the active version is not changed. Workflow recomputes the quorum. If any rule can no longer be met, the configuration is flagged `AT_RISK` and admins are notified. The fix still goes through a new version and dual control.

## 8.4 Approval Matrix Management

**FR-MTX-001: Amount-Based Rules [C]**
A matrix consists of one or more rules. A rule applies when `min_amount < amount ≤ max_amount`. An empty `max_amount` means no upper bound.

**FR-MTX-002: Sequential Stages [C]**
Every rule has a Checker stage followed by a Signer stage. The Signer stage opens only after the Checker quorum is met. Whether the Checker stage may be omitted remains OQ-01.

**FR-MTX-003: Quorum per Stage [C]**
Every stage has a quorum. Approvals are counted from different people and may be given in any order within the stage.

**FR-MTX-004: Completion Condition [P]**
Transaction approval is complete when the quorum of the last stage of the applicable rule is met.

**FR-MTX-005: Rejection Condition [P]**
One rejection from a Checker or Signer in the currently open stage rejects the transaction. The snapshot states this as `rejection_policy: ANY_REJECT`. Other policies remain OQ-02.

**FR-MTX-006: Validation Rules [P]**

| Code | Violation |
|---|---|
| `RULE_GAP` | The first rule does not start at 0, or there is a gap between rules |
| `RULE_OVERLAP` | Amount ranges overlap, or an unbounded rule is not the last one |
| `RULE_COUNT_EXCEEDED` | The number of rules exceeds `max_rules` |
| `STAGE_MISMATCH` | Stages do not match the definition |
| `QUORUM_OUT_OF_RANGE` | The quorum is outside the definition's limits |
| `MAKER_MISSING` | There is no Maker |
| `MAKER_IS_CHECKER` | The same user is Maker and Checker |
| `ASSIGNEE_INVALID` | A user does not meet FR-ROLE-004 |
| `QUORUM_UNREACHABLE` | The quorum cannot be reached for at least one Maker |

| Code | Warning |
|---|---|
| `UPPER_LIMIT_SET` | The last rule has an upper bound; larger amounts cannot be processed |
| `NO_SPARE_APPROVER` | The number of users exactly equals the quorum; one absence stalls transactions |
| `PERMISSION_MISSING` | A user does not yet have the transaction permission in Authority |

**FR-MTX-007: Quorum Reachability [P]**
For each rule, let `C` be the set of Checkers, `S` the set of Signers, and `qc` and `qs` their respective quorums. For **every** Maker `m`, all of the following must hold:

1. `|C| ≥ qc`
2. `|S \ {m}| ≥ qs`
3. if `allow_checker_as_signer` is false: `|C ∪ (S \ {m})| ≥ qc + qs`

Example: a Signer quorum of 2 with Signers {A, B} fails if A is also a Maker, because transactions created by A leave only B.

**FR-MTX-008: Mandatory Needs and Enhancements**

| Phase 1 | Later phases |
|---|---|
| Sequential Checker → Signer stages | Multiple Signer levels (F-002) |
| Quorum and any-order approval within a stage | Stages that run concurrently (F-003) |
| Rules per transaction type and amount | Rules per account (F-001) and other conditions (F-004) |

## 8.5 Configuration Approval (Administrative Dual Control)

**FR-APV-001: Form of Dual Control [C]**
One administrative maker, one different administrative signer, one approval. There is no matrix, quorum, or setting. The form is the same for both scopes:

| Scope | Subject | Administrative maker | Administrative signer |
|---|---|---|---|
| Corporate | Version activation, configuration deactivation | Corporate Admin | Corporate SysAdmin |
| Bank | Definition creation, change, deactivation | Bank Administrator | Another Bank Administrator |

**FR-APV-002: Submission [C]**
1. Check the submitter's permission with Authority.
2. For activation, validate the version (FR-MTX-006) and user references with Identity.
3. Reject if the subject still has a `PENDING` submission (`ERR-WFA-010`).
4. Compute the `content_digest`. For activation, freeze the version content and move it to `PENDING_APPROVAL`; for deactivation, the active version does not change.
5. Store a `PENDING` submission with the reason, the version active at that time (`base_version_id`), and the deadline.

**FR-APV-003: Review [C]**
The administrative signer sees the complete submitted content, the differences from the active version, the reason, the submitter, validation warnings, and the digest.

**FR-APV-004: Approval [C]**
1. The signer's token must be AAL2 or higher (`ERR-WFA-009`) [P].
2. Check the permission with Authority without caching, then re-validate users with Identity.
3. In one database transaction: lock the subject and submission, then ensure the status is `PENDING`, it has not expired, the signer is eligible (FR-APV-005), and the digest matches.
4. Re-validate the content against the latest definition and ensure the active version still equals `base_version_id`. If not → submission `STALE`, version `WITHDRAWN`, `ERR-WFA-006`.
5. If any user is no longer eligible → `ERR-WFL-007`; the submission stays `PENDING` so it can be approved once the user is active again, rejected, or cancelled.
6. Apply the change (FR-VER-002 or FR-CFG-006), write history and outbox, then commit.

Deactivation skips the user and definition checks in steps 2, 4, and 5, so that a configuration that no longer qualifies can still be stopped. The `base_version_id` check still applies.

**FR-APV-005: No Self-Approval [C]**
A submitter cannot approve or reject their own submission. Anyone who has edited the version also cannot approve it, so that an editor cannot borrow a colleague's name as submitter [P].

**FR-APV-006: Rejection [C]**
A rejection must carry a reason. A version submitted for activation becomes `REJECTED`; rejecting a deactivation leaves the version active. The Corporate Admin can create a new draft that copies that version.

**FR-APV-007: Cancellation and Expiry [P]**
The submitter can cancel their submission while it is `PENDING`. A submission older than 7 days becomes `EXPIRED`. In both cases a version submitted for activation becomes `WITHDRAWN`; the active version does not change.

**FR-APV-008: Idempotency [P]**
A repeated approval by the same signer with the same digest on a submission that is already `APPROVED` returns the original result with no new effect. Any other request on a decided submission → `ERR-WFA-003`.

## 8.6 Workflow Versioning

**FR-VER-001: Version Creation [C]**
A version number is assigned when the draft is created and keeps increasing. Gaps can occur because drafts can be discarded or rejected.

**FR-VER-002: Activation [C]**
Approval activates the version immediately. In the same transaction the previously active version becomes `SUPERSEDED`. There is no moment when two versions are active, or when a configuration being updated has no active version.

**FR-VER-003: Immutability [C]**
The content of a version that has been submitted cannot be changed or deleted. Only its status can change.

**FR-VER-004: Returning to an Old Version [P]**
Rollback is done by copying the old version into a new draft and submitting it. The old version is not reactivated, so users who are no longer eligible and definition changes are still caught, and the approval trail stays complete.

**FR-VER-005: Comparison [C]**
The system shows the rules, quorums, assignments, and policy that were added, removed, or changed between two versions of the same configuration.

**FR-VER-006: Concurrent Changes [P]**

| Situation | Behavior |
|---|---|
| Two admins edit the same draft | The second save is rejected through `revision` (`ERR-WFL-005`) |
| An admin creates a draft while an open version exists | `ERR-WFL-006` with the open `version_id` |
| An admin wants to change a version under submission | Cancel the submission, then create a draft from that version |
| Approval and cancellation at the same time | Row lock; the first wins, the second gets `ERR-WFA-003` |
| Deactivation is submitted while a draft exists | Allowed; the draft can be submitted once the deactivation is decided |

## 8.7 Transaction Module Integration

**FR-INT-001: Determining the Workflow [C]**
The workflow is determined by `corporate_id`, transaction type, and currency. Currency as a key is a proposal [P] that avoids exchange-rate conversion (OQ-03).

**FR-INT-002: Retrieving the Active Configuration [C]**
`GetActiveConfiguration` returns the complete snapshot of the active version. If there is none → `ERR-WFL-008`, and the transaction must not be created. There is no default policy.

**FR-INT-003: Version Binding [C]**
A transaction is bound to the version active when it is created and stores the `version_id`, `content_digest`, and `rule_code`. The version binding never moves. If the amount is changed before submission, `rule_code` is re-selected from the same version.

**FR-INT-004: Retrieving a Specific Version [C]**
`GetConfigurationVersion` returns the snapshot of a version that has been active, whatever its current status. Versions that were never active are not served (`ERR-WFL-001`).

**FR-INT-005: Rule Selection [P]**
The Transaction Module selects the only rule that satisfies FR-MTX-001. If the amount exceeds every rule, the transaction is rejected.

**FR-INT-006: Consumption Pattern [P]**

| Option | Consistency | Assessment |
|---|---|---|
| gRPC for every need | Strong | Simple, but adds a dependency to every approval action |
| Full projection through events | Eventual | Resilient, but a transaction may use rules that were just replaced |
| Internal REST | — | Not allowed by Platform Conventions §4.1 |
| **gRPC + per-version cache + events** | Strong at creation | **Chosen** |

In detail:
- consumers may keep version content indefinitely because it does not change;
- the active version pointer is read directly; if cached, its TTL is at most 60 seconds and it is cleared when an activation or deactivation event arrives (OQ-04);
- if Workflow is unreachable and the cache has expired, new transactions are rejected.

## 8.8 History and Audit

**FR-AUD-001: Configuration History [C]**
Every creation, edit, submission, decision, and status change is recorded with its actor, time, version, and change summary. Records cannot be changed or deleted.

**FR-AUD-002: Delivery to Audit [P]**
Submissions, decisions, activations, and deactivations are published as events. Draft edits are kept only in Workflow history because they have no effect yet.

**FR-AUD-003: Retention [OQ]**
Versions that have been active, submissions, and history are kept at least as long as the transactions that refer to them. The duration remains OQ-07; until it is decided, nothing is deleted.

## 8.9 Business Rules

| ID | Rule | Status |
|---|---|---|
| BR-WFL-001 | Configuration and definitions change only through one administrative maker and one different administrative signer | [C] |
| BR-WFL-002 | Administrative dual control cannot be configured, disabled, or bypassed | [C] |
| BR-WFL-003 | The Corporate Admin submits; the Corporate SysAdmin approves or rejects | [C] |
| BR-WFL-004 | An editor of a version cannot approve that version | [P] |
| BR-WFL-005 | A rejection must have a reason | [C] |
| BR-WFL-006 | A user cannot be Maker and Checker in the same version | [C] |
| BR-WFL-007 | The Maker of a transaction cannot be a Signer on that transaction | [C] |
| BR-WFL-008 | A Checker may be a Signer; on the same transaction this follows the version's policy | [C] |
| BR-WFL-009 | The transaction approval order is Maker, Checker, Signer | [C] |
| BR-WFL-010 | Version content cannot change after submission | [C] |
| BR-WFL-011 | A configuration has at most one active version and one open version | [P] |
| BR-WFL-012 | Approval and activation happen in one database transaction | [C] |
| BR-WFL-013 | Configuration changes do not affect transactions already bound | [C] |
| BR-WFL-014 | A version with an unreachable quorum may not be submitted or activated | [P] |
| BR-WFL-015 | Without an active configuration, a transaction cannot be created | [P] |
| BR-WFL-016 | Transactional roles can be given only to active `CORPORATE_USER`s in the same corporate | [P] |
| BR-WFL-017 | The caller's corporate is determined from the token context, never from the request body | [C] |
| BR-WFL-018 | Administrative permissions are checked with Authority without caching and denied when Authority is unavailable | [C] |

---

# 9. User Stories & Acceptance Criteria

## US-WFL-001 — Creating a Workflow Configuration
**As a** Corporate Admin, **I want** to create a configuration for one transaction type, **so that** the corporate can set its approval policy.

**Actor:** Corporate Admin
**Description:** Starts a new configuration from a definition provided by the bank.
**Preconditions:** the definition is active; the admin has the `workflow.config.manage` permission.
**Main Flow:**
1. The admin selects a transaction type and currency.
2. The system creates the configuration and version 1 in `DRAFT`.

**Alternative Flow:** the combination already exists → `ERR-WFL-002`; the definition is not active → `ERR-WFL-003`.
**Business Rules:** BR-WFL-011, BR-WFL-017.
**Acceptance Criteria:**
- **Given** no configuration exists for IDR domestic transfers, **When** the admin creates one, **Then** version 1 is `DRAFT` and not yet available to the Transaction Module.
- **Given** the same configuration already exists, **When** the admin creates it again, **Then** the system returns `ERR-WFL-002` and no new data is stored.

## US-WFL-002 — Changing a Workflow Configuration
**As a** Corporate Admin, **I want** to change a configuration through a new draft version, **so that** the policy in force is not disturbed while the change is prepared.

**Actor:** Corporate Admin
**Description:** Prepares a new version based on an existing one.
**Preconditions:** the configuration exists; there is no open version.
**Main Flow:**
1. The admin creates a draft from the active version.
2. The admin changes the draft content.
3. The system saves the change and increments `revision`.

**Alternative Flow:** an open version already exists → `ERR-WFL-006`; `revision` is outdated → `ERR-WFL-005`.
**Business Rules:** BR-WFL-010, BR-WFL-011.
**Acceptance Criteria:**
- **Given** version 3 is active, **When** the admin creates a draft, **Then** version 4 contains a copy of version 3 and version 3 stays active.
- **Given** two admins have read `revision` 5, **When** both save, **Then** only the first succeeds and the second receives `ERR-WFL-005`.

## US-WFL-003 — Setting the Approval Matrix
**As a** Corporate Admin, **I want** to set quorums per amount range, **so that** high-risk transactions get tighter control.

**Actor:** Corporate Admin
**Description:** Builds amount rules with Checker and Signer quorums.
**Preconditions:** the version is `DRAFT`.
**Main Flow:**
1. The admin sets the rules, stages, and quorums.
2. The system saves the matrix.
3. The admin runs validation.

**Alternative Flow:** there is a gap or overlap → validation returns `RULE_GAP` or `RULE_OVERLAP`; a removed rule is still used by an assignment → `ERR-WFL-009`.
**Business Rules:** BR-WFL-009, BR-WFL-014.
**Acceptance Criteria:**
- **Given** a rule for 0–100 million and a rule above 100 million, **When** the amount is exactly 100 million, **Then** the first rule applies.
- **Given** rules for 0–100 million and 200 million and up, **When** validated, **Then** the result contains `RULE_GAP`.
- **Given** a quorum above the definition's maximum, **When** validated, **Then** the result contains `QUORUM_OUT_OF_RANGE`.

## US-WFL-004 — Assigning Transactional Roles
**As a** Corporate Admin, **I want** to assign Makers, Checkers, and Signers, **so that** only designated people count toward approval.

**Actor:** Corporate Admin
**Description:** Sets users per role and their scope.
**Preconditions:** the version is `DRAFT`; the users are registered in Identity.
**Main Flow:**
1. The admin selects users, roles, and scopes.
2. The system saves the assignments.
3. Validation checks users, role combinations, and quorums.

**Alternative Flow:** a user belongs to another corporate or is not active → `ASSIGNEE_INVALID`; Identity is unavailable during validation → `ERR-WFA-011`.
**Business Rules:** BR-WFL-006, BR-WFL-007, BR-WFL-008, BR-WFL-016.
**Acceptance Criteria:**
- **Given** user A is a Maker, **When** A is also assigned as Checker, **Then** validation contains `MAKER_IS_CHECKER`.
- **Given** a Signer quorum of 2 and only A and B as Signers, **When** A is also a Maker, **Then** validation contains `QUORUM_UNREACHABLE`.
- **Given** user B is Checker and Signer, **When** the policy allows it and quorums are met, **Then** validation passes.

## US-WFL-005 — Submitting a Configuration
**As a** Corporate Admin, **I want** to submit a draft for approval, **so that** the new policy can take effect in a controlled way.

**Actor:** Corporate Admin
**Description:** Freezes the draft and requests a SysAdmin decision.
**Preconditions:** the version is `DRAFT`; the `workflow.config.submit` permission.
**Main Flow:**
1. The admin enters a reason and submits.
2. The system validates, freezes the content, and creates a `PENDING` submission.
3. The SysAdmin is notified.

**Alternative Flow:** validation fails → `ERR-WFL-007` with the list of violations; another submission exists → `ERR-WFA-010`; Authority is unavailable → `ERR-WFA-008`.
**Business Rules:** BR-WFL-001, BR-WFL-003, BR-WFL-010, BR-WFL-014.
**Acceptance Criteria:**
- **Given** a valid draft, **When** submitted, **Then** the version becomes `PENDING_APPROVAL` and the previous active version stays in force.
- **Given** a `PENDING_APPROVAL` version, **When** an admin edits it, **Then** the system returns `ERR-WFL-004`.

## US-WFL-006 — Reviewing a Submission
**As a** Corporate SysAdmin, **I want** to see the changes from the active version, **so that** I know the impact before deciding.

**Actor:** Corporate SysAdmin
**Description:** Reviews the content and differences of a submission.
**Preconditions:** the submission is in the same corporate; the `workflow.config.approve` permission.
**Main Flow:**
1. The SysAdmin opens the list of submissions.
2. The SysAdmin opens the detail and sees the content, differences, reason, warnings, and submitter.

**Alternative Flow:** the submission belongs to another corporate → `ERR-WFA-001`.
**Business Rules:** BR-WFL-017, BR-WFL-018.
**Acceptance Criteria:**
- **Given** the Signer quorum changes from 2 to 1, **When** the detail is opened, **Then** the before and after values are visible.
- **Given** a submission of the first version, **When** the detail is opened, **Then** all content is shown as added.

## US-WFL-007 — Approving a Configuration
**As a** Corporate SysAdmin, **I want** to approve a correct submission, **so that** the new policy takes effect immediately.

**Actor:** Corporate SysAdmin
**Description:** Gives the single approval that also activates the version.
**Preconditions:** the submission is `PENDING`; an AAL2 token; not the submitter or an editor.
**Main Flow:**
1. The SysAdmin approves with the digest from the detail they viewed.
2. The system re-checks permission, users, and content.
3. The version becomes `ACTIVE` and the previous version `SUPERSEDED`.

**Alternative Flow:** own submission → `ERR-WFA-002`; digest differs → `ERR-WFA-004`; expired → `ERR-WFA-005`; stale → `ERR-WFA-006`; a user is no longer eligible → `ERR-WFL-007`.
**Business Rules:** BR-WFL-001 through BR-WFL-004, BR-WFL-012, BR-WFL-018.
**Acceptance Criteria:**
- **Given** a valid submission of version 4, **When** the SysAdmin approves, **Then** version 4 is active and version 3 is `SUPERSEDED` at the same moment.
- **Given** the submitter also has the SysAdmin permission, **When** they approve their own submission, **Then** the system returns `ERR-WFA-002`.
- **Given** the SysAdmin's permission was just revoked, **When** they approve with an old token, **Then** the system returns `ERR-WFA-007`.
- **Given** the approval has succeeded, **When** the same request is resent, **Then** the original result is returned with no new event.

## US-WFL-008 — Rejecting a Configuration
**As a** Corporate SysAdmin, **I want** to reject with a reason, **so that** the Corporate Admin knows what to fix.

**Actor:** Corporate SysAdmin
**Description:** Rejects a submission without changing the policy in force.
**Preconditions:** the submission is `PENDING`; not the submitter.
**Main Flow:**
1. The SysAdmin enters a reason and rejects.
2. The submission and version become `REJECTED`.
3. The submitter is notified.

**Alternative Flow:** the reason is empty → `ERR-REQUEST-003`; already decided → `ERR-WFA-003`.
**Business Rules:** BR-WFL-003, BR-WFL-005.
**Acceptance Criteria:**
- **Given** a `PENDING` submission, **When** it is rejected with a reason, **Then** the active version does not change and the submitter can see the reason.
- **Given** a rejected version, **When** the admin creates a draft from it, **Then** its content is copied into the new version.

## US-WFL-009 — Viewing Configuration History
**As a** Corporate Admin, **I want** to see versions and the decision trail, **so that** policy changes can be accounted for.

**Actor:** Corporate Admin, Corporate SysAdmin
**Description:** Traces who changed what, when, and who approved it.
**Preconditions:** the `workflow.config.read` permission.
**Main Flow:**
1. The user opens the configuration history.
2. The user compares two versions.

**Alternative Flow:** another corporate's configuration → `ERR-WFL-001`.
**Business Rules:** BR-WFL-010, BR-WFL-017.
**Acceptance Criteria:**
- **Given** version 4 replaced version 3, **When** the history is opened, **Then** the submitter, approver, reason, and activation time are visible.
- **Given** two versions are selected, **When** compared, **Then** only the parts that differ are shown.

## US-WFL-010 — Getting the Active Configuration
**As a** Transaction Module, **I want** to retrieve the active configuration, **so that** new transactions use the policy in force.

**Actor:** Transaction Module
**Description:** Reads the snapshot for one corporate, transaction type, and currency.
**Preconditions:** the caller is an allowed internal service.
**Main Flow:**
1. The Transaction Module calls `GetActiveConfiguration`.
2. Workflow returns the active version's snapshot.

**Alternative Flow:** there is no active version → `ERR-WFL-008`; Workflow is unavailable → new transactions are rejected.
**Business Rules:** BR-WFL-015.
**Acceptance Criteria:**
- **Given** version 4 is active, **When** the RPC is called, **Then** the response contains the `version_id`, digest, rules, stages, assignments, and policy.
- **Given** the configuration is deactivated, **When** the RPC is called, **Then** the response is `ERR-WFL-008`.

## US-WFL-011 — Using a Stable Version
**As a** Transaction Module, **I want** to keep using the version a transaction is bound to, **so that** the rules do not change mid-process.

**Actor:** Transaction Module
**Description:** Reads an old version again after a new version is active.
**Preconditions:** the transaction stores a `version_id`.
**Main Flow:**
1. The Transaction Module calls `GetConfigurationVersion` with the `version_id`.
2. Workflow returns the same snapshot as when the transaction was created.

**Alternative Flow:** the `version_id` is unknown or was never active → `ERR-WFL-001`.
**Business Rules:** BR-WFL-010, BR-WFL-013.
**Acceptance Criteria:**
- **Given** a transaction bound to version 3, **When** version 4 is activated, **Then** the transaction still uses version 3's quorum.
- **Given** version 3 is `SUPERSEDED`, **When** it is retrieved again, **Then** the `content_digest` equals the one stored on the transaction.

## US-WFL-012 — Deactivating a Configuration
**As a** Corporate Admin, **I want** to deactivate an unused configuration, **so that** that transaction type can no longer be created.

**Actor:** Corporate Admin, Corporate SysAdmin
**Description:** Stops the configuration from being used for new transactions.
**Preconditions:** there is an active version; there is no `PENDING` submission.
**Main Flow:**
1. The admin submits a deactivation with a reason.
2. The SysAdmin approves.
3. The active version becomes `INACTIVE`.

**Alternative Flow:** rejected → the version stays active; there is no active version → `ERR-WFL-008`.
**Business Rules:** BR-WFL-001, BR-WFL-013, BR-WFL-015.
**Acceptance Criteria:**
- **Given** the deactivation is still `PENDING`, **When** a transaction is created, **Then** the configuration still applies.
- **Given** the deactivation is approved, **When** an older transaction is processed, **Then** that transaction can still be completed.

## US-WFL-013 — Cancelling a Submission
**As a** Corporate Admin, **I want** to cancel my submission, **so that** mistakes can be fixed before it is decided.

**Actor:** Corporate Admin
**Description:** Withdraws an undecided submission.
**Preconditions:** a `PENDING` submission owned by the caller.
**Main Flow:**
1. The admin cancels the submission.
2. The submission becomes `CANCELLED` and the version `WITHDRAWN`.

**Alternative Flow:** not the submitter → `ERR-WFA-007`; already decided → `ERR-WFA-003`.
**Business Rules:** BR-WFL-010, BR-WFL-011.
**Acceptance Criteria:**
- **Given** a cancelled submission, **When** the admin creates a draft from that version, **Then** the new draft contains its copy.
- **Given** a submission older than 7 days, **When** the scheduler runs, **Then** its status is `EXPIRED` and the configuration can be changed again.

## US-WFL-014 — Managing Workflow Definitions
**As a** Bank Administrator, **I want** to set workflow limits per transaction type, **so that** all corporates meet the bank's minimum controls.

**Actor:** Bank Administrator (administrative maker and signer)
**Description:** Creates, changes, or deactivates a definition.
**Preconditions:** a Bank Administration Portal token; the `workflow.definition.submit` or `workflow.definition.approve` permission.
**Main Flow:**
1. A Bank Administrator submits the complete definition content.
2. Another Bank Administrator reviews and approves it.
3. The definition version becomes `ACTIVE`.

**Alternative Flow:** the submitter approves their own → `ERR-WFA-002`; the quorum limits are invalid → `ERR-WFL-007`.
**Business Rules:** BR-WFL-001, BR-WFL-002.
**Acceptance Criteria:**
- **Given** the minimum Signer quorum is raised to 2, **When** approved, **Then** new configuration submissions with a quorum of 1 are rejected.
- **Given** an active configuration uses a quorum of 1, **When** the definition changes, **Then** the configuration stays in force and is flagged `needs_review`.

## US-WFL-015 — Knowing When a Quorum Is at Risk
**As a** Corporate Admin, **I want** to be notified when a quorum can no longer be reached, **so that** transactions do not stall unnoticed.

**Actor:** System, Corporate Admin
**Description:** Detects the impact of user status changes on the active version.
**Preconditions:** the user is assigned in an active version.
**Main Flow:**
1. Identity emits a user deactivation.
2. Workflow recomputes the quorum.
3. If it is not reachable, the configuration is flagged `AT_RISK` and admins are notified.

**Alternative Flow:** the quorum is still reachable → no notification; the user is reactivated → the status returns to `HEALTHY`.
**Business Rules:** BR-WFL-010, BR-WFL-014.
**Acceptance Criteria:**
- **Given** a Signer quorum of 2 with two Signers, **When** one is deactivated, **Then** the admin receives a notification and the active version does not change.
- **Given** the same event is received twice, **When** processed, **Then** only one notification is emitted.

---

# 10. Architecture

Architecture style, technology, directory structure, deployment, and observability follow Platform Conventions §2, §3, and §5. This section covers only needs specific to Workflow.

## 10.1 Specific Needs

| Need | Proposal [P] | Reason and trade-off |
|---|---|---|
| Submission expiry | Internal job with leader election through a PostgreSQL advisory lock, as in Identity (Identity PRD §10.2) | Only one instance works. The deadline is still checked at approval, so a late job opens no gap |
| Version immutability | Enforced in the domain and by a database trigger | A trigger adds logic to the database, but protects against code errors and manual scripts |
| Canonical serialization | JSON Canonicalization Scheme (RFC 8785) | The digest must be the same for the same content, regardless of field order |
| Calls to other modules | Made before the database transaction opens | Locks are not held while waiting on the network. There is a short gap between the check and the commit; accepted because the Transaction Module re-checks users at action time |

## 10.2 Statelessness

All state is in PostgreSQL. Redis is used only for the response code catalog (Platform Conventions §7.4). Snapshots are not cached in Workflow in Phase 1; this is revisited once load test results exist.

## 10.3 Transport

| Need | Transport | Caller |
|---|---|---|
| Configuration management and decisions | REST (§11.2–§11.4) | Corporate Portal BFF through Kong |
| Definition management | REST (§11.5) | Bank Administration Portal BFF through Kong |
| `GetActiveConfiguration`, `GetConfigurationVersion` | gRPC `InternalWorkflowService` (§11.6) | Transaction Module |
| Permission checks, user validation | Outbound gRPC | Workflow as client |

---

# 11. REST API Design and Internal Contracts

The response contract follows Platform Conventions §7: business errors use HTTP 200 and all scalars are strings. The REST prefix is `/api/v1/workflow`, following the `/api/v1/<module>` pattern (Platform Conventions §4.2). The corporate and caller are taken from `X-Authenticated-User`.

## 11.1 Permissions and Error Codes

| Permission | Granted to |
|---|---|
| `workflow.config.read` | Corporate Admin, Corporate SysAdmin |
| `workflow.config.manage` | Corporate Admin |
| `workflow.config.submit` | Corporate Admin |
| `workflow.config.approve` | Corporate SysAdmin |
| `workflow.definition.read` | Corporate Admin, Corporate SysAdmin, Bank Administrator |
| `workflow.definition.submit` | Bank Administrator |
| `workflow.definition.approve` | Bank Administrator |

| Code | Meaning |
|---|---|
| `ERR-WFL-001` | Configuration or version not found (or outside the caller's corporate) |
| `ERR-WFL-002` | A configuration for this transaction type and currency already exists |
| `ERR-WFL-003` | Definition not found or not active |
| `ERR-WFL-004` | The version is not `DRAFT`, so it cannot be changed or submitted |
| `ERR-WFL-005` | `revision` is outdated; the data was changed by someone else |
| `ERR-WFL-006` | The configuration still has an open version |
| `ERR-WFL-007` | Validation failed; details in `data.violations` |
| `ERR-WFL-008` | There is no active version |
| `ERR-WFL-009` | A removed rule is still referenced by an assignment |
| `ERR-WFA-001` | Submission not found (or outside the caller's scope) |
| `ERR-WFA-002` | A submitter cannot decide their own submission, or an editor cannot approve a version they edited |
| `ERR-WFA-003` | The submission is no longer `PENDING` |
| `ERR-WFA-004` | The digest does not match the submitted content |
| `ERR-WFA-005` | The submission has expired |
| `ERR-WFA-006` | The submission is stale because the definition or active version changed |
| `ERR-WFA-007` | Not authorized for this action |
| `ERR-WFA-008` | Permission check unavailable; try again |
| `ERR-WFA-009` | MFA (AAL2) is required |
| `ERR-WFA-010` | The subject still has a `PENDING` submission |
| `ERR-WFA-011` | User validation unavailable; try again |

Every endpoint can return `ERR-WFA-007`, `ERR-WFA-008`, and `ERR-REQUEST-*`; these are not repeated below.

## 11.2 Definition and Configuration API (Corporate Portal)

| Method and URL | Description | Permission | Specific errors |
|---|---|---|---|
| `GET /api/v1/workflow/definitions` | List active definitions and their limits | `workflow.definition.read` | — |
| `GET /api/v1/workflow/definitions/{transaction_type}` | Active definition detail | `workflow.definition.read` | `ERR-WFL-003` |
| `GET /api/v1/workflow/configurations` | List configurations. Query: `transaction_type`, `currency`, `status`, `page`, `page_size` | `workflow.config.read` | — |
| `POST /api/v1/workflow/configurations` | Create a configuration and its first draft | `workflow.config.manage` | `ERR-WFL-002`, `ERR-WFL-003` |
| `GET /api/v1/workflow/configurations/{configuration_id}` | Detail, active version, open version, `health`, `needs_review` | `workflow.config.read` | `ERR-WFL-001` |
| `POST /api/v1/workflow/configurations/{configuration_id}/deactivate` | Submit a deactivation. Body: `reason` | `workflow.config.submit` | `ERR-WFL-001`, `ERR-WFL-008`, `ERR-WFA-010` |
| `GET /api/v1/workflow/configurations/{configuration_id}/history` | History. Query: `page`, `page_size` | `workflow.config.read` | `ERR-WFL-001` |

Actors: Corporate Admin for all endpoints; Corporate SysAdmin for the `GET` endpoints.

### POST /api/v1/workflow/configurations
**Validation:** `transaction_type` is required; `currency` is required, an ISO 4217 code supported by the definition.
**Request:**
```json
{ "transaction_type": "DOMESTIC_TRANSFER", "currency": "IDR" }
```
**Response 200:**
```json
{
  "code": "00",
  "code_client": "00",
  "title": "Success",
  "detail": "The request was processed successfully.",
  "data": {
    "configuration_id": "7d0f6a52-6f0e-4f0b-9a53-1c2f7f6f1a10",
    "version_id": "a1c9b7de-3b52-4a7e-8f55-0c7f0f6e2b01",
    "version_no": "1",
    "status": "DRAFT",
    "revision": "1"
  }
}
```

## 11.3 Version, Matrix, and Assignment API (Corporate Portal)

All paths below start with `/api/v1/workflow/configurations/{configuration_id}`.

| Method and URL | Description | Permission | Specific errors |
|---|---|---|---|
| `GET /versions` | List versions | `workflow.config.read` | `ERR-WFL-001` |
| `POST /versions` | Create a draft. Body: `source_version_id` (optional, defaults to the active version) | `workflow.config.manage` | `ERR-WFL-001`, `ERR-WFL-003`, `ERR-WFL-006` |
| `GET /versions/{version_id}` | Complete version content | `workflow.config.read` | `ERR-WFL-001` |
| `PUT /versions/{version_id}/approval-matrix` | Replace the draft's entire matrix and policy | `workflow.config.manage` | `ERR-WFL-001`, `ERR-WFL-004`, `ERR-WFL-005`, `ERR-WFL-009` |
| `PUT /versions/{version_id}/assignments` | Replace all of the draft's assignments | `workflow.config.manage` | `ERR-WFL-001`, `ERR-WFL-004`, `ERR-WFL-005` |
| `POST /versions/{version_id}/validate` | Validate without changing data | `workflow.config.manage` | `ERR-WFL-001`, `ERR-WFA-011` |
| `POST /versions/{version_id}/discard` | Discard the draft. Body: `revision` | `workflow.config.manage` | `ERR-WFL-001`, `ERR-WFL-004`, `ERR-WFL-005` |
| `POST /versions/{version_id}/submit` | Submit the draft. Body: `revision`, `reason` | `workflow.config.submit` | `ERR-WFL-001`, `ERR-WFL-003..005`, `ERR-WFL-007`, `ERR-WFA-010`, `ERR-WFA-011` |
| `GET /versions/{version_id}/diff` | Comparison. Query: `against` (`version_id`) | `workflow.config.read` | `ERR-WFL-001` |

The matrix and assignments are replaced whole, not row by row, so that a draft is never half-saved and one `revision` is enough. Incomplete content may still be saved; completeness is checked at validation and submission.

### PUT …/versions/{version_id}/approval-matrix
**Validation:** `rule_code` is unique (max. 16 characters); amounts are decimals with at most 2 decimal places; `max_amount` is greater than `min_amount`, or `""` for unbounded; `quorum` is an integer ≥ 1.
**Request:**
```json
{
  "revision": "1",
  "policy": { "allow_checker_as_signer": "true" },
  "rules": [
    {
      "rule_code": "R1",
      "min_amount": "0.00",
      "max_amount": "100000000.00",
      "stages": [
        { "sequence": "1", "role": "CHECKER", "quorum": "1" },
        { "sequence": "2", "role": "SIGNER", "quorum": "1" }
      ]
    },
    {
      "rule_code": "R2",
      "min_amount": "100000000.00",
      "max_amount": "",
      "stages": [
        { "sequence": "1", "role": "CHECKER", "quorum": "1" },
        { "sequence": "2", "role": "SIGNER", "quorum": "2" }
      ]
    }
  ]
}
```
**Response 200:** `data` contains the `version_id` and the latest `revision`.

### PUT …/versions/{version_id}/assignments
**Validation:** `role` is one of `MAKER`, `CHECKER`, `SIGNER`; an empty `rule_codes` means all rules and is mandatory for `MAKER`; `rule_codes` must exist in the matrix; no user and role pair is repeated.
**Request:**
```json
{
  "revision": "2",
  "assignments": [
    { "identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001", "role": "MAKER", "rule_codes": [] },
    { "identity_id": "5b1e0c1a-0002-4c1e-9a10-000000000002", "role": "CHECKER", "rule_codes": [] },
    { "identity_id": "5b1e0c1a-0003-4c1e-9a10-000000000003", "role": "SIGNER", "rule_codes": [] },
    { "identity_id": "5b1e0c1a-0004-4c1e-9a10-000000000004", "role": "SIGNER", "rule_codes": ["R2"] }
  ]
}
```
**Response 200:** `data` contains the `version_id` and the latest `revision`.

### POST …/versions/{version_id}/submit
**Validation:** `reason` is required, 1–500 characters.
**Request:**
```json
{ "revision": "3", "reason": "Transfers above 100 million require two Signers" }
```
**Response 200:** `data` contains `approval_id`, `status` (`PENDING`), `content_digest`, and `expires_at`.
**Response 200 (validation error):**
```json
{
  "code": "ERR-WFL-007",
  "code_client": "07",
  "title": "Configuration Not Valid",
  "detail": "The workflow configuration does not meet the requirements.",
  "type": "https://workflow.bank.com/errors/ERR-WFL-007",
  "instance": "/api/v1/workflow/configurations/7d0f6a52-6f0e-4f0b-9a53-1c2f7f6f1a10/versions/a1c9b7de-3b52-4a7e-8f55-0c7f0f6e2b01/submit",
  "trace_id": "a3f9b2c1-1234-5678-abcd-ef1234567890",
  "data": {
    "violations": [
      {
        "code": "QUORUM_UNREACHABLE",
        "rule_code": "R2",
        "role": "SIGNER",
        "maker_identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001"
      }
    ]
  }
}
```

## 11.4 Change Submission API (Corporate Portal)

| Method and URL | Description | Actor and permission | Specific errors |
|---|---|---|---|
| `GET /api/v1/workflow/approvals` | List submissions. Query: `status`, `mine`, `actionable`, `page`, `page_size` | Admin, SysAdmin; `workflow.config.read` | — |
| `GET /api/v1/workflow/approvals/{approval_id}` | Content, differences, warnings, and digest | Admin, SysAdmin; `workflow.config.read` | `ERR-WFA-001` |
| `POST /api/v1/workflow/approvals/{approval_id}/approve` | Approve and apply immediately | SysAdmin; `workflow.config.approve` | `ERR-WFA-001..006`, `ERR-WFA-009`, `ERR-WFA-011`, `ERR-WFL-007` |
| `POST /api/v1/workflow/approvals/{approval_id}/reject` | Reject. Body: `reason` (1–500 characters) | SysAdmin; `workflow.config.approve` | `ERR-WFA-001..003`, `ERR-WFA-005`, `ERR-WFA-009` |
| `POST /api/v1/workflow/approvals/{approval_id}/cancel` | Cancel | Submitter; `workflow.config.submit` | `ERR-WFA-001`, `ERR-WFA-003` |

Decisions sit on the submission resource, not on `/configurations/{id}/approve`, because one configuration has many submissions over time and an approval must point to the submission the signer viewed.

### GET /api/v1/workflow/approvals/{approval_id}
**Response 200 (`data`):**
```json
{
  "approval_id": "c4e2a7b0-52d1-4f0c-8a77-3f1d2e9b6a20",
  "subject_type": "CONFIGURATION",
  "action": "ACTIVATE_VERSION",
  "configuration_id": "7d0f6a52-6f0e-4f0b-9a53-1c2f7f6f1a10",
  "version_id": "f0b8c1d2-7a64-4b1f-8d2e-9c3a5e7b1f04",
  "base_version_id": "a1c9b7de-3b52-4a7e-8f55-0c7f0f6e2b01",
  "status": "PENDING",
  "reason": "Transfers above 100 million require two Signers",
  "submitted_by": "5b1e0c1a-0010-4c1e-9a10-000000000010",
  "submitted_at": "2026-12-25T03:00:00Z",
  "expires_at": "2027-01-01T03:00:00Z",
  "content_digest": "sha256:4f8a1c0e7b2d9f6a3c5e8b1d4a7f0c2e5b8d1a4f7c0e3b6d9a2f5c8e1b4d7a0f",
  "changes": [
    {
      "path": "rules.R2.stages.SIGNER.quorum",
      "change": "MODIFIED",
      "before": "1",
      "after": "2"
    }
  ],
  "warnings": [ { "code": "NO_SPARE_APPROVER", "rule_code": "R2", "role": "SIGNER" } ]
}
```

### POST /api/v1/workflow/approvals/{approval_id}/approve
**Request:**
```json
{ "content_digest": "sha256:4f8a1c0e7b2d9f6a3c5e8b1d4a7f0c2e5b8d1a4f7c0e3b6d9a2f5c8e1b4d7a0f" }
```
**Response 200 (`data`):**
```json
{
  "approval_id": "c4e2a7b0-52d1-4f0c-8a77-3f1d2e9b6a20",
  "status": "APPROVED",
  "configuration_id": "7d0f6a52-6f0e-4f0b-9a53-1c2f7f6f1a10",
  "version_id": "f0b8c1d2-7a64-4b1f-8d2e-9c3a5e7b1f04",
  "version_status": "ACTIVE",
  "activated_at": "2026-12-25T04:10:00Z"
}
```

## 11.5 Bank Administrator API

Accepts only tokens whose `aud` is the Bank Administration Portal.

| Method and URL | Description | Permission | Specific errors |
|---|---|---|---|
| `GET /api/v1/workflow/admin/definitions` | List definitions, including inactive ones | `workflow.definition.read` | — |
| `GET /api/v1/workflow/admin/definitions/{definition_id}/versions` | Definition versions | `workflow.definition.read` | `ERR-WFL-003` |
| `POST /api/v1/workflow/admin/definition-changes` | Submit a creation, change, or deactivation | `workflow.definition.submit` | `ERR-WFL-003`, `ERR-WFL-007`, `ERR-WFA-010` |
| `GET /api/v1/workflow/admin/approvals` and `/{approval_id}` | List and detail of definition submissions. List query: `status`, `mine`, `actionable`, `page`, `page_size` (max. 100) | `workflow.definition.read` | `ERR-WFA-001` |
| `POST /api/v1/workflow/admin/approvals/{approval_id}/approve` | Approve; same body as §11.4 | `workflow.definition.approve` | `ERR-WFA-001..006`, `ERR-WFA-009` |
| `POST /api/v1/workflow/admin/approvals/{approval_id}/reject` | Reject with a reason | `workflow.definition.approve` | `ERR-WFA-001..003`, `ERR-WFA-005`, `ERR-WFA-009` |
| `POST /api/v1/workflow/admin/approvals/{approval_id}/cancel` | Cancel by the submitter | `workflow.definition.submit` | `ERR-WFA-001`, `ERR-WFA-003` |

### POST /api/v1/workflow/admin/definition-changes
**Validation:** `action` is one of `CREATE`, `UPDATE`, `DEACTIVATE`; `definition` is required for `CREATE` and `UPDATE`; `transaction_type` cannot be changed.
**Request:**
```json
{
  "action": "CREATE",
  "reason": "Domestic transfer launch",
  "definition": {
    "transaction_type": "DOMESTIC_TRANSFER",
    "name": "Domestic Transfer",
    "description": "Approval of domestic interbank transfers",
    "max_rules": "10",
    "supported_currencies": ["IDR"],
    "stages": [
      { "sequence": "1", "role": "CHECKER", "min_quorum": "1", "max_quorum": "5" },
      { "sequence": "2", "role": "SIGNER", "min_quorum": "1", "max_quorum": "5" }
    ]
  }
}
```
**Response 200:** `data` contains `approval_id`, `status` (`PENDING`), `content_digest`, and `expires_at`.

### GET /api/v1/workflow/admin/approvals
Contains only definition submissions (`subject_type` `DEFINITION`). Corporate configuration submissions never appear here.

| Query | Meaning |
|---|---|
| `status` | One of the submission statuses |
| `mine` | `"true"`: submitted by the caller |
| `actionable` | `"true"`: `PENDING`, not expired, not submitted by the caller, and the caller holds `workflow.definition.approve` |

- Without the `workflow.definition.approve` permission, `actionable=true` returns an empty list, not an error.
- Order: nearest `expires_at` when `actionable=true`; otherwise newest `submitted_at`.

**Response 200 (`data`):**
```json
{
  "items": [
    {
      "approval_id": "d5f3b8c1-63e2-4a1d-9b88-4a2e3f0c7b31",
      "action": "ACTIVATE_VERSION",
      "definition_id": "8e1a7b63-7a1f-4c1c-8b64-2d3a8a7a2b21",
      "transaction_type": "DOMESTIC_TRANSFER",
      "status": "PENDING",
      "reason": "Raising the rule limit",
      "submitted_by": "5b1e0c1a-0021-4c1e-9a10-000000000021",
      "submitted_at": "2027-01-02T03:00:00Z",
      "expires_at": "2027-01-09T03:00:00Z"
    }
  ],
  "page": "1",
  "page_size": "20",
  "total": "1"
}
```

### GET /api/v1/workflow/admin/approvals/{approval_id}
Contains the differences from the active version. `base_version_id` is empty for a new definition.

**Response 200 (`data`):**
```json
{
  "approval_id": "d5f3b8c1-63e2-4a1d-9b88-4a2e3f0c7b31",
  "subject_type": "DEFINITION",
  "action": "ACTIVATE_VERSION",
  "definition_id": "8e1a7b63-7a1f-4c1c-8b64-2d3a8a7a2b21",
  "version_id": "a7c9d2e3-8b75-4c20-9e3f-0d4b6f8c2a15",
  "base_version_id": "b2d0c8ef-4c63-4b8f-9a66-1d8a1a7f3c12",
  "transaction_type": "DOMESTIC_TRANSFER",
  "status": "PENDING",
  "reason": "Raising the rule limit",
  "submitted_by": "5b1e0c1a-0021-4c1e-9a10-000000000021",
  "submitted_at": "2027-01-02T03:00:00Z",
  "expires_at": "2027-01-09T03:00:00Z",
  "content_digest": "sha256:7c1d4e9a2b5f8036c9e2d5a8b1f4e7c0a3d6b9e2f5c8a1d4b7e0c3f6a9d2b5e8",
  "changes": [
    { "path": "max_rules", "change": "MODIFIED", "before": "10", "after": "20" }
  ],
  "warnings": []
}
```

## 11.6 Internal gRPC Contract (`probopass.workflow.v1.InternalWorkflowService`)

Separate from the Corporate Portal REST API and only for the Transaction Module.

| RPC | Request | Response | Errors |
|---|---|---|---|
| `GetActiveConfiguration` | `corporate_id`, `transaction_type`, `currency` | `WorkflowSnapshot` | `ERR-WFL-008` |
| `GetConfigurationVersion` | `version_id`, `corporate_id` | `WorkflowSnapshot` | `ERR-WFL-001` |

The `corporate_id` in the second RPC must match the version's owner. If it does not, the result is the same as version not found.

**`WorkflowSnapshot` content (shown as JSON):**
```json
{
  "configuration_id": "7d0f6a52-6f0e-4f0b-9a53-1c2f7f6f1a10",
  "version_id": "f0b8c1d2-7a64-4b1f-8d2e-9c3a5e7b1f04",
  "version_no": 2,
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "transaction_type": "DOMESTIC_TRANSFER",
  "currency": "IDR",
  "activated_at": "2026-12-25T04:10:00Z",
  "content_digest": "sha256:4f8a1c0e7b2d9f6a3c5e8b1d4a7f0c2e5b8d1a4f7c0e3b6d9a2f5c8e1b4d7a0f",
  "policy": {
    "allow_checker_as_signer": true,
    "allow_maker_as_signer": false,
    "rejection_policy": "ANY_REJECT"
  },
  "maker_identity_ids": ["5b1e0c1a-0001-4c1e-9a10-000000000001"],
  "rules": [
    {
      "rule_code": "R1",
      "min_amount": "0.00",
      "max_amount": "100000000.00",
      "stages": [
        {
          "sequence": 1,
          "role": "CHECKER",
          "quorum": 1,
          "identity_ids": ["5b1e0c1a-0002-4c1e-9a10-000000000002"]
        },
        {
          "sequence": 2,
          "role": "SIGNER",
          "quorum": 1,
          "identity_ids": ["5b1e0c1a-0003-4c1e-9a10-000000000003"]
        }
      ]
    },
    {
      "rule_code": "R2",
      "min_amount": "100000000.00",
      "max_amount": "",
      "stages": [
        {
          "sequence": 1,
          "role": "CHECKER",
          "quorum": 1,
          "identity_ids": ["5b1e0c1a-0002-4c1e-9a10-000000000002"]
        },
        {
          "sequence": 2,
          "role": "SIGNER",
          "quorum": 2,
          "identity_ids": [
            "5b1e0c1a-0003-4c1e-9a10-000000000003",
            "5b1e0c1a-0004-4c1e-9a10-000000000004"
          ]
        }
      ]
    }
  ]
}
```

`allow_maker_as_signer` is always `false` in Phase 1. It is still sent so that BR-WFL-007 is written in the contract, not only in this document. The snapshot does not contain the version status because the status can change.

---

# 12. Database Design

## 12.1 Design Principles

- A PostgreSQL database dedicated to the Workflow Service; other modules do not access it.
- 3NF, UUID primary keys, foreign keys only between Workflow tables.
- No hard delete on versions, submissions, and history.
- `revision` for optimistic locking of drafts; row locks on the configuration and submission at decision time.
- Invariants that can be expressed as constraints are enforced in the database as a second layer.

## 12.2 Data Ownership

| Candidate | Decision |
|---|---|
| Workflow Definition | `workflow_definitions`, `workflow_definition_versions`, `workflow_definition_stages` |
| Workflow Configuration and Version | `workflow_configurations`, `workflow_configuration_versions` |
| Approval Matrix, Workflow Step | `approval_rules`, `approval_stages` |
| Approval Policy | A column in `workflow_configuration_versions`; no table needed yet |
| Workflow Assignment | `workflow_assignments` |
| Configuration Approval | `administrative_approvals` |
| Configuration History | `configuration_history` |
| Status of assigned users | `assignee_statuses`, a minimal projection from Identity |
| Outbox, Inbox, response catalog | `outbox`, `processed_events`, `rc_feature`, `rc_general` per Platform Conventions §7.4 and §9 |

## 12.3 Table Definitions

### workflow_definitions, workflow_definition_versions, workflow_definition_stages
**Purpose:** workflow limits per transaction type and their versions.
**Supported invariants:** one definition per transaction type; one active version; one open submission.

```sql
CREATE TABLE workflow_definitions (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    transaction_type  VARCHAR(64) NOT NULL UNIQUE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE workflow_definition_versions (
    id                    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    definition_id         UUID NOT NULL REFERENCES workflow_definitions(id),
    version_no            INT NOT NULL,
    status                VARCHAR(20) NOT NULL,   -- PENDING_APPROVAL / ACTIVE / SUPERSEDED / INACTIVE / REJECTED / WITHDRAWN
    name                  VARCHAR(128) NOT NULL,
    description           TEXT NOT NULL DEFAULT '',
    max_rules             INT NOT NULL CHECK (max_rules >= 1),
    supported_currencies  CHAR(3)[] NOT NULL CHECK (cardinality(supported_currencies) >= 1),
    content_digest        VARCHAR(80) NOT NULL,
    created_by            UUID NOT NULL,
    created_at            TIMESTAMPTZ NOT NULL DEFAULT now(),
    activated_at          TIMESTAMPTZ,
    UNIQUE (definition_id, version_no)
);
CREATE UNIQUE INDEX uq_definition_active ON workflow_definition_versions(definition_id) WHERE status = 'ACTIVE';
CREATE UNIQUE INDEX uq_definition_open ON workflow_definition_versions(definition_id) WHERE status = 'PENDING_APPROVAL';

CREATE TABLE workflow_definition_stages (
    definition_version_id  UUID NOT NULL REFERENCES workflow_definition_versions(id),
    sequence               INT NOT NULL CHECK (sequence >= 1),
    role                   VARCHAR(16) NOT NULL CHECK (role IN ('CHECKER', 'SIGNER')),
    min_quorum             INT NOT NULL CHECK (min_quorum >= 1),
    max_quorum             INT NOT NULL,
    PRIMARY KEY (definition_version_id, sequence),
    UNIQUE (definition_version_id, role),
    CHECK (max_quorum >= min_quorum)
);
```

### workflow_configurations
**Purpose:** the identity of one corporate's configuration. This row is locked when a version is submitted, approved, or deactivated.
**Supported invariant:** unique per corporate, transaction type, and currency.

```sql
CREATE TABLE workflow_configurations (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    corporate_id     UUID NOT NULL,                              -- reference to the corporate context, not a foreign key
    definition_id    UUID NOT NULL REFERENCES workflow_definitions(id),
    currency         CHAR(3) NOT NULL,
    last_version_no  INT NOT NULL DEFAULT 0,
    health           VARCHAR(16) NOT NULL DEFAULT 'HEALTHY',     -- HEALTHY / AT_RISK
    created_by       UUID NOT NULL,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (corporate_id, definition_id, currency)
);
```

### workflow_configuration_versions
**Purpose:** one complete revision with its status and policy.
**Supported invariants:** one active version, one open version, digest required after submission.

```sql
CREATE TABLE workflow_configuration_versions (
    id                       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    configuration_id         UUID NOT NULL REFERENCES workflow_configurations(id),
    version_no               INT NOT NULL,
    status                   VARCHAR(20) NOT NULL DEFAULT 'DRAFT',
                             -- DRAFT / PENDING_APPROVAL / ACTIVE / SUPERSEDED / INACTIVE / REJECTED / WITHDRAWN
    definition_version_id    UUID NOT NULL REFERENCES workflow_definition_versions(id),
    source_version_id        UUID REFERENCES workflow_configuration_versions(id),
    allow_checker_as_signer  BOOLEAN NOT NULL DEFAULT TRUE,
    revision                 INT NOT NULL DEFAULT 1,
    content_digest           VARCHAR(80),
    created_by               UUID NOT NULL,
    created_at               TIMESTAMPTZ NOT NULL DEFAULT now(),
    submitted_at             TIMESTAMPTZ,
    activated_at             TIMESTAMPTZ,
    closed_at                TIMESTAMPTZ,
    UNIQUE (configuration_id, version_no),
    CHECK (status IN ('DRAFT', 'WITHDRAWN') OR content_digest IS NOT NULL),
    CHECK (status NOT IN ('ACTIVE', 'SUPERSEDED', 'INACTIVE') OR activated_at IS NOT NULL)
);
CREATE UNIQUE INDEX uq_version_active ON workflow_configuration_versions(configuration_id) WHERE status = 'ACTIVE';
CREATE UNIQUE INDEX uq_version_open ON workflow_configuration_versions(configuration_id)
    WHERE status IN ('DRAFT', 'PENDING_APPROVAL');
```

### approval_rules, approval_stages
**Purpose:** the approval matrix.
**Supported invariants:** unique rule code per version, valid range, one stage per role. Gaps and overlaps are checked in the domain because drafts may be incomplete.

```sql
CREATE TABLE approval_rules (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    version_id  UUID NOT NULL REFERENCES workflow_configuration_versions(id),
    rule_code   VARCHAR(16) NOT NULL,
    min_amount  NUMERIC(20,2) NOT NULL CHECK (min_amount >= 0),   -- exclusive
    max_amount  NUMERIC(20,2),                                    -- inclusive; NULL = unbounded
    UNIQUE (version_id, rule_code),
    UNIQUE (version_id, id),
    CHECK (max_amount IS NULL OR max_amount > min_amount)
);

CREATE TABLE approval_stages (
    rule_id   UUID NOT NULL REFERENCES approval_rules(id),
    sequence  INT NOT NULL CHECK (sequence >= 1),
    role      VARCHAR(16) NOT NULL CHECK (role IN ('CHECKER', 'SIGNER')),
    quorum    INT NOT NULL CHECK (quorum >= 1),
    PRIMARY KEY (rule_id, sequence),
    UNIQUE (rule_id, role)
);
```

### workflow_assignments
**Purpose:** user assignments. An empty `rule_id` means all rules.
**Supported invariants:** no duplicate assignments; Makers always cover all rules; a rule comes from the same version.

```sql
CREATE TABLE workflow_assignments (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    version_id   UUID NOT NULL REFERENCES workflow_configuration_versions(id),
    identity_id  UUID NOT NULL,                                   -- reference to Identity, not a foreign key
    role         VARCHAR(16) NOT NULL CHECK (role IN ('MAKER', 'CHECKER', 'SIGNER')),
    rule_id      UUID,
    FOREIGN KEY (version_id, rule_id) REFERENCES approval_rules(version_id, id),
    UNIQUE NULLS NOT DISTINCT (version_id, identity_id, role, rule_id),
    CHECK (role <> 'MAKER' OR rule_id IS NULL)
);
CREATE INDEX idx_assignments_identity ON workflow_assignments(identity_id);
```

### administrative_approvals
**Purpose:** administrative dual control submissions and decisions for corporates and the bank.
**Supported invariants:** the submitter differs from the decider; one `PENDING` submission per subject; a rejection has a reason.

```sql
CREATE TABLE administrative_approvals (
    id                        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_type              VARCHAR(16) NOT NULL,      -- CONFIGURATION / DEFINITION
    action                    VARCHAR(24) NOT NULL,      -- ACTIVATE_VERSION / DEACTIVATE
    corporate_id              UUID,                      -- NULL for DEFINITION
    configuration_id          UUID REFERENCES workflow_configurations(id),
    configuration_version_id  UUID REFERENCES workflow_configuration_versions(id),
    definition_id             UUID REFERENCES workflow_definitions(id),
    definition_version_id     UUID REFERENCES workflow_definition_versions(id),
    base_version_id           UUID,                      -- active version at submission; NULL if none
    content_digest            VARCHAR(80) NOT NULL,
    reason                    VARCHAR(500) NOT NULL,
    status                    VARCHAR(16) NOT NULL DEFAULT 'PENDING',
                              -- PENDING / APPROVED / REJECTED / CANCELLED / EXPIRED / STALE
    submitted_by              UUID NOT NULL,
    submitted_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at                TIMESTAMPTZ NOT NULL,
    decided_by                UUID,
    decided_at                TIMESTAMPTZ,
    decision_reason           VARCHAR(500),
    CHECK (
        (subject_type = 'CONFIGURATION' AND corporate_id IS NOT NULL
            AND configuration_id IS NOT NULL AND configuration_version_id IS NOT NULL
            AND definition_id IS NULL AND definition_version_id IS NULL)
        OR
        (subject_type = 'DEFINITION' AND corporate_id IS NULL
            AND definition_id IS NOT NULL AND definition_version_id IS NOT NULL
            AND configuration_id IS NULL AND configuration_version_id IS NULL)
    ),
    CHECK (status NOT IN ('APPROVED', 'REJECTED')
           OR (decided_by IS NOT NULL AND decided_by <> submitted_by)),
    CHECK (status <> 'REJECTED' OR decision_reason IS NOT NULL)
);
CREATE UNIQUE INDEX uq_approval_pending_configuration ON administrative_approvals(configuration_id)
    WHERE status = 'PENDING' AND configuration_id IS NOT NULL;
CREATE UNIQUE INDEX uq_approval_pending_definition ON administrative_approvals(definition_id)
    WHERE status = 'PENDING' AND definition_id IS NOT NULL;
CREATE INDEX idx_approval_corporate ON administrative_approvals(corporate_id, status, submitted_at DESC);
CREATE INDEX idx_approval_expiry ON administrative_approvals(expires_at) WHERE status = 'PENDING';
```

### configuration_history
**Purpose:** an append-only trail, also the source of the editor list for BR-WFL-004.
**Supported invariant:** `UPDATE` and `DELETE` are denied through database privileges.

```sql
CREATE TABLE configuration_history (
    id                BIGSERIAL PRIMARY KEY,
    configuration_id  UUID NOT NULL REFERENCES workflow_configurations(id),
    version_id        UUID REFERENCES workflow_configuration_versions(id),
    approval_id       UUID REFERENCES administrative_approvals(id),
    action            VARCHAR(32) NOT NULL,
    actor_id          UUID,                              -- NULL for the system
    summary           JSONB NOT NULL DEFAULT '{}',
    occurred_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_history_configuration ON configuration_history(configuration_id, id DESC);
CREATE INDEX idx_history_version ON configuration_history(version_id);
```

Definition history needs no table of its own: definitions have no drafts, so their versions and submissions already contain the full trail.

### assignee_statuses
**Purpose:** the last status of users who have been assigned, used to compute the active version's quorum. Not a copy of identity data.

```sql
CREATE TABLE assignee_statuses (
    identity_id  UUID PRIMARY KEY,
    eligible     BOOLEAN NOT NULL,
    source_at    TIMESTAMPTZ NOT NULL,                   -- occurred_at of the last event, or validation time
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## 12.4 Entity-Relationship Summary

```mermaid
erDiagram
    workflow_definitions ||--o{ workflow_definition_versions : has
    workflow_definition_versions ||--|{ workflow_definition_stages : has
    workflow_definitions ||--o{ workflow_configurations : limits
    workflow_configurations ||--|{ workflow_configuration_versions : has
    workflow_configuration_versions ||--o{ approval_rules : has
    approval_rules ||--o{ approval_stages : has
    workflow_configuration_versions ||--o{ workflow_assignments : has
    approval_rules |o--o{ workflow_assignments : scopes
    workflow_configurations ||--o{ administrative_approvals : submitted
    workflow_definitions ||--o{ administrative_approvals : submitted
    workflow_configurations ||--o{ configuration_history : records
```

## 12.5 Cross-Service References

| Reference | Owner | How it is validated |
|---|---|---|
| `corporate_id` | Corporate context | Taken from the token context already validated by the gateway; never from user input |
| `identity_id` | Identity Module | `ValidateIdentities` at validation, submission, and approval; later status from events |
| `account_id` | Account Module | Not stored in Phase 1; if F-001 is adopted, validated over gRPC at submission and approval |
| `transaction_type` | Codes agreed with the Transaction Module | Must match a definition; the official source of the code list remains OQ-08. `feature_code` is not used |

None of these references becomes a cross-database foreign key.

## 12.6 Versioning and Snapshots

- Versions that have been submitted are kept indefinitely until a retention policy is decided (OQ-07).
- A trigger rejects content changes (`approval_rules`, `approval_stages`, `workflow_assignments`, and version content columns) when the version is not `DRAFT`.
- Snapshots are built from relational tables when read. There is no second JSON copy that could diverge; `content_digest` proves the result equals what was approved.
- Every version is linked to the submission that activated it through `administrative_approvals.configuration_version_id`.
- The Transaction Module stores the `version_id`, `content_digest`, and `rule_code`, not the version number, because version numbers are unique only within one configuration.

---

# 13. Domain Events

The envelope follows Platform Conventions §9.5 with the `workflow.` prefix, `source_service` `workflow-module`, and `event_version` `1.0`. Events are written to the outbox in the same transaction as the state change (Platform Conventions §9.1); without that, a version could become active without the Transaction Module knowing. The Kafka record key is the `configuration_id` or `definition_id`, so events of one configuration are always ordered.

**Idempotency:** delivery is at-least-once. Consumers filter by `event_id` through the inbox (Platform Conventions §9.4).

## 13.1 Integration Events and Internal Events

| Event | Type | Consumers |
|---|---|---|
| `WorkflowChangeSubmitted` | Integration | Notification, Audit |
| `WorkflowChangeApproved`, `WorkflowChangeRejected`, `WorkflowChangeCancelled`, `WorkflowChangeExpired`, `WorkflowChangeStale` | Integration | Notification, Audit |
| `WorkflowConfigurationActivated` | Integration | Transaction, Audit |
| `WorkflowConfigurationDeactivated` | Integration | Transaction, Audit |
| `WorkflowDefinitionActivated`, `WorkflowDefinitionDeactivated` | Integration | Audit |
| `WorkflowConfigurationHealthChanged` | Integration | Notification, Audit |
| `WorkflowConfigurationCreated`, `DraftVersionCreated`, `ApprovalMatrixChanged`, `WorkflowAssignmentChanged`, `DraftDiscarded` | Internal | Workflow history |

Draft edits are not published because they do not affect anyone yet. The initially proposed `WorkflowConfigurationSubmitted`, `…Approved`, and `…Rejected` are merged into the `WorkflowChange*` family so that configurations and definitions share one contract.

## 13.2 WorkflowChangeSubmitted
**Business Meaning:** a change was submitted and awaits a decision; it is not in force.
**Trigger:** `SubmitVersion`, `SubmitDeactivation`, `SubmitDefinitionChange`
**Producer:** AdministrativeApproval

```json
{
  "approval_id": "c4e2a7b0-52d1-4f0c-8a77-3f1d2e9b6a20",
  "subject_type": "CONFIGURATION",
  "action": "ACTIVATE_VERSION",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "subject_id": "7d0f6a52-6f0e-4f0b-9a53-1c2f7f6f1a10",
  "subject_version_id": "f0b8c1d2-7a64-4b1f-8d2e-9c3a5e7b1f04",
  "transaction_type": "DOMESTIC_TRANSFER",
  "content_digest": "sha256:4f8a1c0e7b2d9f6a3c5e8b1d4a7f0c2e5b8d1a4f7c0e3b6d9a2f5c8e1b4d7a0f",
  "submitted_by": "5b1e0c1a-0010-4c1e-9a10-000000000010",
  "reason": "Transfers above 100 million require two Signers",
  "expires_at": "2027-01-01T03:00:00Z"
}
```

## 13.3 WorkflowChangeApproved / Rejected / Cancelled / Expired / Stale
**Business Meaning:** the final outcome of a submission. Only `Approved` comes with a change to the subject.
**Trigger:** an administrative signer's decision, cancellation, the scheduler, or the re-check at approval
**Producer:** AdministrativeApproval

```json
{
  "approval_id": "c4e2a7b0-52d1-4f0c-8a77-3f1d2e9b6a20",
  "subject_type": "CONFIGURATION",
  "action": "ACTIVATE_VERSION",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "subject_id": "7d0f6a52-6f0e-4f0b-9a53-1c2f7f6f1a10",
  "subject_version_id": "f0b8c1d2-7a64-4b1f-8d2e-9c3a5e7b1f04",
  "submitted_by": "5b1e0c1a-0010-4c1e-9a10-000000000010",
  "decided_by": "5b1e0c1a-0020-4c1e-9a10-000000000020",
  "decision_reason": ""
}
```

`decided_by` is empty for `Expired` and `Stale`.

## 13.4 WorkflowConfigurationActivated
**Business Meaning:** a new version applies to transactions created afterwards.
**Trigger:** approval of an activation
**Producer:** WorkflowConfiguration

```json
{
  "configuration_id": "7d0f6a52-6f0e-4f0b-9a53-1c2f7f6f1a10",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "transaction_type": "DOMESTIC_TRANSFER",
  "currency": "IDR",
  "version_id": "f0b8c1d2-7a64-4b1f-8d2e-9c3a5e7b1f04",
  "version_no": 2,
  "previous_version_id": "a1c9b7de-3b52-4a7e-8f55-0c7f0f6e2b01",
  "content_digest": "sha256:4f8a1c0e7b2d9f6a3c5e8b1d4a7f0c2e5b8d1a4f7c0e3b6d9a2f5c8e1b4d7a0f",
  "activated_at": "2026-12-25T04:10:00Z"
}
```

The event does not contain the matrix. Consumers retrieve it through `GetConfigurationVersion`, so there is only one form of the snapshot contract.

## 13.5 WorkflowConfigurationDeactivated
**Business Meaning:** no new transactions may be created for this combination.
**Trigger:** approval of a deactivation
**Producer:** WorkflowConfiguration
**Payload:** `configuration_id`, `corporate_id`, `transaction_type`, `currency`, `version_id`, `deactivated_at`.

## 13.6 WorkflowDefinitionActivated / WorkflowDefinitionDeactivated
**Business Meaning:** the workflow limits for one transaction type changed or were withdrawn.
**Trigger:** approval of a definition change
**Producer:** WorkflowDefinition
**Payload:** `definition_id`, `definition_version_id`, `transaction_type`, `version_no`, `occurred_at`.

## 13.7 WorkflowConfigurationHealthChanged
**Business Meaning:** the active version's quorum can no longer be reached, or has recovered.
**Trigger:** a status change of an assigned user, or activation of a new version
**Producer:** WorkflowConfiguration
**Payload:** `configuration_id`, `corporate_id`, `version_id`, `health` (`AT_RISK`/`HEALTHY`), `affected_rule_codes`. Emitted only when the `health` value changes.

## 13.8 Events Consumed by Workflow

| Event | Producer | Workflow Action |
|---|---|---|
| `identity.IdentitySuspended` | Identity | Mark the user ineligible; recompute the quorum |
| `identity.IdentityDeactivated` | Identity | Same as above |
| `identity.IdentityReactivated` | Identity | Mark the user eligible; recompute the quorum |

Events whose `occurred_at` is older than `source_at` are ignored. Corporate closure needs no special handling: Identity deactivates all of its identities, so no user can transact [A].

---

# 14. State Machines

## 14.1 Configuration Version Lifecycle

```mermaid
stateDiagram-v2
    [*] --> DRAFT : Admin creates a draft
    DRAFT --> DRAFT : Admin edits
    DRAFT --> WITHDRAWN : Admin discards the draft
    DRAFT --> PENDING_APPROVAL : Admin submits and validation passes
    PENDING_APPROVAL --> ACTIVE : SysAdmin approves
    PENDING_APPROVAL --> REJECTED : SysAdmin rejects
    PENDING_APPROVAL --> WITHDRAWN : Cancelled, expired, or stale
    ACTIVE --> SUPERSEDED : New version approved
    ACTIVE --> INACTIVE : Deactivation approved
    REJECTED --> [*]
    WITHDRAWN --> [*]
    SUPERSEDED --> [*]
    INACTIVE --> [*]
```

| Transition | Performed by | Condition |
|---|---|---|
| → `DRAFT` | Corporate Admin | No open version; the definition is active |
| `DRAFT` → `PENDING_APPROVAL` | Corporate Admin | Validation passes; no other submission |
| `DRAFT` → `WITHDRAWN` | Corporate Admin | — |
| `PENDING_APPROVAL` → `ACTIVE` | Corporate SysAdmin | FR-APV-004 is satisfied |
| `PENDING_APPROVAL` → `REJECTED` | Corporate SysAdmin | A reason is given |
| `PENDING_APPROVAL` → `WITHDRAWN` | Submitter or system | Cancelled, expired, or stale |
| `ACTIVE` → `SUPERSEDED` | System | In the new version's activation transaction |
| `ACTIVE` → `INACTIVE` | Corporate SysAdmin | Deactivation approved |

**`APPROVED` is not a version status.** Approval activates the version immediately, so that status would never be visible. `APPROVED` remains in the submission lifecycle. If scheduled activation is adopted (F-005), the status can be added.

**Final statuses cannot be reopened.** Continuing from any version always produces a new draft.

## 14.2 Submission Lifecycle (AdministrativeApproval)

```mermaid
stateDiagram-v2
    [*] --> PENDING : Administrative maker submits
    PENDING --> APPROVED : Administrative signer approves
    PENDING --> REJECTED : Administrative signer rejects with a reason
    PENDING --> CANCELLED : Submitter cancels
    PENDING --> EXPIRED : Older than 7 days
    PENDING --> STALE : Definition or active version changed
    APPROVED --> [*]
    REJECTED --> [*]
    CANCELLED --> [*]
    EXPIRED --> [*]
    STALE --> [*]
```

This lifecycle is separate from the version's because deactivation also needs a submission without creating a new version. A deactivation submission that is rejected, cancelled, or expired does not change the active version.

## 14.3 Definition Version Lifecycle

The same as §14.1 without `DRAFT`: a proposal starts directly at `PENDING_APPROVAL`. Its administrative maker and signer are two different Bank Administrators.

The Workflow Module has no transaction state machine.

---

# 15. Sequence Diagrams

Kong and the BFF are omitted from some diagrams for brevity; all portal calls still go through them.

## 15.1 Creating a Configuration

```mermaid
sequenceDiagram
    actor CA as Corporate Admin
    participant BFF as Corporate Portal BFF
    participant GW as Kong
    participant WF as Workflow Service
    participant AZ as Authority Module
    participant DB as Workflow DB

    CA->>BFF: Select transaction type and currency
    BFF->>GW: POST /workflow/configurations
    GW->>WF: Forward with X-Authenticated-User
    WF->>AZ: CheckPermission(workflow.config.manage)
    AZ-->>WF: ALLOW
    WF->>DB: Read active definition
    alt definition not active
        WF-->>BFF: ERR-WFL-003
    else combination already exists
        WF-->>BFF: ERR-WFL-002
    else valid
        WF->>DB: Store configuration, version 1 DRAFT, and history
        WF-->>BFF: configuration_id, version_id, revision
    end
    BFF-->>CA: Show result
```

## 15.2 Changing the Approval Matrix

```mermaid
sequenceDiagram
    actor CA as Corporate Admin
    participant WF as Workflow Service
    participant AZ as Authority Module
    participant ID as Identity Module
    participant DB as Workflow DB

    CA->>WF: POST /versions (copy active version)
    WF->>AZ: CheckPermission(workflow.config.manage)
    AZ-->>WF: ALLOW
    WF->>DB: Store draft version 2
    WF-->>CA: version_id, revision 1
    CA->>WF: PUT /approval-matrix (revision 1)
    WF->>AZ: CheckPermission(workflow.config.manage)
    AZ-->>WF: ALLOW
    WF->>DB: Replace matrix if revision is still 1
    alt revision differs
        WF-->>CA: ERR-WFL-005
    else success
        WF-->>CA: revision 2
    end
    CA->>WF: POST /validate
    WF->>AZ: CheckPermission(workflow.config.manage)
    AZ-->>WF: ALLOW
    WF->>ID: ValidateIdentities(list of identity_id)
    ID-->>WF: Type, corporate, and status
    WF->>AZ: CheckPermissions(transaction roles)
    AZ-->>WF: Result per user
    WF-->>CA: violations and warnings
```

## 15.3 Submitting a Configuration

```mermaid
sequenceDiagram
    actor CA as Corporate Admin
    participant WF as Workflow Service
    participant AZ as Authority Module
    participant ID as Identity Module
    participant DB as Workflow DB
    participant KF as Kafka
    participant NF as Notification Module

    CA->>WF: POST /versions/{id}/submit (revision, reason)
    WF->>AZ: CheckPermission(workflow.config.submit)
    AZ-->>WF: ALLOW
    WF->>ID: ValidateIdentities(list of identity_id)
    ID-->>WF: Type, corporate, and status
    WF->>WF: Validate matrix, roles, and quorum
    alt violations found
        WF-->>CA: ERR-WFL-007 with violations
    else valid
        WF->>DB: BEGIN, lock configuration
        WF->>DB: Version PENDING_APPROVAL, store digest
        WF->>DB: Submission PENDING, history, outbox
        WF->>DB: COMMIT
        WF-->>CA: approval_id, content_digest
        DB-->>KF: Relay WorkflowChangeSubmitted
        KF-->>NF: Notify Corporate SysAdmin
    end
```

## 15.4 Approving a Configuration

```mermaid
sequenceDiagram
    actor SA as Corporate SysAdmin
    participant WF as Workflow Service
    participant AZ as Authority Module
    participant ID as Identity Module
    participant DB as Workflow DB

    SA->>WF: GET /approvals/{id}
    WF->>AZ: CheckPermission(workflow.config.read)
    AZ-->>WF: ALLOW
    WF-->>SA: Content, differences, warnings, digest
    SA->>WF: POST /approvals/{id}/approve (digest, AAL2)
    WF->>AZ: CheckPermission(workflow.config.approve) without cache
    AZ-->>WF: ALLOW
    WF->>ID: ValidateIdentities(list of identity_id)
    ID-->>WF: Type, corporate, and status
    WF->>DB: BEGIN, lock configuration and submission
    alt submitter or editor
        WF->>DB: ROLLBACK
        WF-->>SA: ERR-WFA-002
    else digest differs
        WF->>DB: ROLLBACK
        WF-->>SA: ERR-WFA-004
    else definition or active version changed
        WF->>DB: Submission STALE, version WITHDRAWN, COMMIT
        WF-->>SA: ERR-WFA-006
    else eligible
        WF->>DB: Apply activation (15.6)
        WF-->>SA: APPROVED, version ACTIVE
    end
```

## 15.5 Rejecting a Configuration

```mermaid
sequenceDiagram
    actor SA as Corporate SysAdmin
    participant WF as Workflow Service
    participant AZ as Authority Module
    participant DB as Workflow DB
    participant KF as Kafka
    participant NF as Notification Module

    SA->>WF: POST /approvals/{id}/reject (reason, AAL2)
    WF->>AZ: CheckPermission(workflow.config.approve) without cache
    AZ-->>WF: ALLOW
    WF->>DB: BEGIN, lock configuration and submission
    alt own submission
        WF->>DB: ROLLBACK
        WF-->>SA: ERR-WFA-002
    else eligible
        WF->>DB: Submission REJECTED, version REJECTED
        WF->>DB: History, outbox, COMMIT
        WF-->>SA: REJECTED
        DB-->>KF: Relay WorkflowChangeRejected
        KF-->>NF: Notify submitter with the reason
    end
```

## 15.6 Configuration Activation

```mermaid
sequenceDiagram
    participant UC as Approval Use Case
    participant DB as Workflow DB
    participant RL as Outbox Relay
    participant KF as Kafka
    participant TX as Transaction Module

    Note over UC,DB: One database transaction
    UC->>DB: Previous version ACTIVE to SUPERSEDED
    UC->>DB: New version PENDING_APPROVAL to ACTIVE
    UC->>DB: Submission to APPROVED
    UC->>DB: Write history
    UC->>DB: Outbox WorkflowChangeApproved and WorkflowConfigurationActivated
    UC->>DB: COMMIT
    RL->>DB: Read unsent outbox rows
    RL->>KF: Publish events
    KF-->>TX: WorkflowConfigurationActivated
    TX->>TX: Clear cached active version pointer
```

## 15.7 Transaction Module Retrieves the Configuration

```mermaid
sequenceDiagram
    actor MK as Maker
    participant TX as Transaction Module
    participant WF as Workflow Service
    participant DB as Workflow DB

    MK->>TX: Create transaction
    TX->>WF: GetActiveConfiguration(corporate, type, currency)
    WF->>DB: Read ACTIVE version
    alt no active version
        WF-->>TX: ERR-WFL-008
        TX-->>MK: Transaction cannot be created
    else found
        WF-->>TX: WorkflowSnapshot
        TX->>TX: Ensure the caller is listed as Maker
        TX->>TX: Select rule by amount
        TX->>TX: Store version_id, content_digest, rule_code
        TX-->>MK: Transaction created
    end
```

## 15.8 New Version and In-Flight Transactions

```mermaid
sequenceDiagram
    participant T1 as Old Transaction
    participant TX as Transaction Module
    participant WF as Workflow Service
    actor SA as Corporate SysAdmin
    participant T2 as New Transaction

    T1->>TX: Created while version 3 is active
    TX->>WF: GetActiveConfiguration
    WF-->>TX: Snapshot of version 3
    Note over T1,TX: Bound to version 3
    SA->>WF: Approve version 4
    WF->>WF: Version 4 ACTIVE, version 3 SUPERSEDED
    WF-->>TX: Event WorkflowConfigurationActivated
    T1->>TX: Signer approval
    TX->>WF: GetConfigurationVersion(version 3) if not cached
    WF-->>TX: Snapshot of version 3 with the same digest
    TX-->>T1: Evaluated with version 3 rules
    T2->>TX: Created after activation
    TX->>WF: GetActiveConfiguration
    WF-->>TX: Snapshot of version 4
    TX-->>T2: Bound to version 4
```

## 15.9 Definition Change by the Bank

```mermaid
sequenceDiagram
    actor BM as Bank Administrator (maker)
    actor BS as Bank Administrator (signer)
    participant WF as Workflow Service
    participant AZ as Authority Module
    participant DB as Workflow DB

    BM->>WF: POST /admin/definition-changes
    WF->>AZ: CheckPermission(workflow.definition.submit)
    AZ-->>WF: ALLOW
    WF->>DB: Definition version PENDING_APPROVAL and submission
    WF-->>BM: approval_id
    BS->>WF: POST /admin/approvals/{id}/approve (digest, AAL2)
    WF->>AZ: CheckPermission(workflow.definition.approve) without cache
    AZ-->>WF: ALLOW
    WF->>DB: Ensure signer differs from maker
    WF->>DB: Definition version ACTIVE, previous SUPERSEDED, outbox
    WF-->>BS: APPROVED
```

---

# 16. Security Design

## 16.1 Threat Model

| Threat | Example | Primary Control |
|---|---|---|
| An admin loosens controls alone | Lowers the quorum to 1 and approves it | BR-WFL-001; also guarded by the `decided_by <> submitted_by` constraint |
| An editor uses a colleague as submitter | A drafts, B submits, A approves | BR-WFL-004 |
| Content changes after the signer views it | The draft is replaced before approval | Content is frozen at submission; the digest must match |
| Revoked rights are still used | A dismissed SysAdmin uses an old token | Authority check without cache |
| Cross-corporate access | Guessing another corporate's `configuration_id` | Every query is limited by `corporate_id` from the token |
| A SysAdmin account is taken over | An attacker holds the password | AAL2 on decisions; submission still needs another person |
| An old version is changed directly in the database | Manual script | Immutability trigger and the `content_digest` stored on transactions |
| Admin and SysAdmin collude | Both agree to weaken the rules | Definition minimums; notification and audit (R-01) |

## 16.2 Corporate Isolation

- `corporate_id` is taken from `X-Authenticated-User`. Values in the portal's body or query are ignored.
- Another corporate's data is treated as not found, so its existence is not revealed.
- Assigned users are validated to belong to the same corporate.
- Internal RPCs require a `corporate_id` and check that it matches.

## 16.3 Authentication and Authorization

| Responsibility | Owner |
|---|---|
| Proving identity, MFA, and tokens | Authentication Module |
| Forwarding the caller context | Kong (Platform Conventions §6) |
| Deciding who holds a permission | Authority Module |
| Enforcing permissions, dual control, and invariants | Workflow Service |

Workflow creates no authentication mechanism and stores no permissions. `roles` in the token are not the basis for decisions because they can lag behind Authority. `/admin/*` endpoints accept only Bank Administration Portal tokens, while corporate endpoints accept only tokens that carry a `corporate_id`.

## 16.4 Separation of Duties

- **Administrative:** submitters and editors cannot approve. One person cannot hold both the Corporate Admin and SysAdmin permissions (BR-AZ-017 of the Authority PRD); the check here still runs as a second layer.
- **Transactional:** a Maker is not a Checker; a Maker is not a Signer on the same transaction.
- **Between the two:** a `CORPORATE_ADMIN` cannot be given a transactional role, so whoever sets the rules never transacts under them.

A corporate needs at least one Corporate Admin and one Corporate SysAdmin who are different people. Otherwise no change can be approved; how to handle this remains OQ-09.

## 16.5 Version Integrity

- `content_digest` is SHA-256 over canonical JSON (RFC 8785) containing the configuration ID, version ID, definition version ID, policy, rules, stages, and sorted assignments. For deactivation, the digest is computed over the action, configuration ID, and active version ID.
- The administrative signer sends the digest they viewed; a mismatch fails the approval.
- The Transaction Module can compare its stored digest with a snapshot it retrieves again.
- A digest detects changes but is not a digital signature: someone who controls the database could replace both content and digest. The copies of the digest on transactions and in Audit make such a change detectable.

## 16.6 Idempotency and Concurrency

Decisions use row locks and a conditional status change from `PENDING`, so two decisions cannot both succeed. Resends are handled by FR-APV-008. Draft edits use `revision`.

## 16.7 Input Validation and Auditability

Input shape is validated in delivery; business rules in the domain (Platform Conventions §2.3). Validation in the portal is only for convenience. Every attempt rejected because of permission, self-approval, or digest is recorded in the security log with its actor and subject. Workflow stores only `identity_id`, with no user names or contacts.

---

# 17. Non-Functional Requirements

All figures in this section are **proposed targets [P]**, not SLAs. Final figures need transaction volumes and corporate counts that are not yet available (OQ-10). Operational aspects follow the Platform Conventions.

| Aspect | Need | Proposed target |
|---|---|---|
| Availability | RPCs for the Transaction Module are on the transaction creation path | 99.95% per month |
| Performance | `GetActiveConfiguration` and `GetConfigurationVersion` | p99 < 50 ms |
| Performance | REST reads | p99 < 300 ms |
| Performance | Submission and approval, including Authority and Identity calls | p99 < 1 second |
| Scalability | Stateless service; the main load is snapshot reads | Grows by adding instances |
| Reliability | A Kafka failure does not cancel activation; events follow through the outbox | Events delivered < 5 seconds under normal conditions |
| Consistency | Activation is immediately visible to direct readers | At most 60 seconds for consumers that use a cache |
| Security | Penetration tests cover self-approval, cross-corporate access, and version changes | No open critical or high findings |
| Auditability | Every active version can be traced to its submitter and approver | 100% |
| Data integrity | The snapshot digest equals the approved digest | 100%; checked periodically |
| Maintainability | The gRPC contract is backward compatible within `v1` | `buf breaking` passes |
| Deployability | Can be released without releasing other modules | Database migrations are compatible with the previous version |

## 17.1 Workflow-Specific Observability

| Metric | Proposed alert |
|---|---|
| Age of the oldest `PENDING` submission | — (dashboard) |
| Number of `AT_RISK` configurations | — (dashboard and admin notification) |
| Self-approval attempts | Unusual increase |
| `ERR-WFL-008` on the active RPC | Sudden increase after an activation or deactivation |
| Digest mismatch in the integrity check | A single occurrence |
| Age of the oldest outbox row | > 60 seconds |

---

# 18. Risks

## R-01: Collusion or Negligence of the Administrative Signer
**Risk:** the SysAdmin approves a configuration that weakens controls.
**Likelihood:** Medium | **Impact:** High
**Mitigation:** definition minimums, display of differences and warnings, and events to Audit. Dual control does not stop two people who collude; this residual risk is accepted.

## R-02: Approval Matrix Misconfiguration
**Risk:** a wrong quorum or range makes transactions stall or too loose.
**Likelihood:** Medium | **Impact:** High
**Mitigation:** validation of gaps, overlaps, and quorum reachability; the `NO_SPARE_APPROVER` and `UPPER_LIMIT_SET` warnings; simulation in a later phase (F-007).

## R-03: In-Flight Transactions Lose Their Approvers
**Risk:** a user in an old version is deactivated. The version cannot be changed, so bound transactions cannot reach their quorum.
**Likelihood:** Medium | **Impact:** Medium
**Mitigation:** the `AT_RISK` notification for active versions. Transactions bound to a `SUPERSEDED` version are not monitored by Workflow; the Transaction Module needs to offer cancellation and re-creation. How to handle this remains OQ-11.

## R-04: Conflicting Configuration Changes
**Risk:** two admins overwrite each other's changes.
**Likelihood:** Medium | **Impact:** Low
**Mitigation:** one open version, `revision`, and one `PENDING` submission per configuration.

## R-05: Approval by an Unauthorized Party
**Risk:** a wrong permission in Authority lets the wrong person approve.
**Likelihood:** Low | **Impact:** High
**Mitigation:** direct checks without cache, a self-approval ban that does not depend on permissions, and AAL2.

## R-06: Version Inconsistency in Consumers
**Risk:** the Transaction Module uses an outdated active version pointer.
**Likelihood:** Low | **Impact:** Medium
**Mitigation:** direct reads at transaction creation; a maximum cache TTL; the version used is always recorded on the transaction.

## R-07: Workflow Is Unavailable
**Risk:** new transactions cannot be created.
**Likelihood:** Low | **Impact:** High
**Mitigation:** multiple instances; bound transactions continue; fail closed is chosen because a transaction without a policy is more dangerous than a delay.

## R-08: Late or Repeated Events
**Risk:** a Kafka disruption delays cache invalidation or notifications.
**Likelihood:** Medium | **Impact:** Low
**Mitigation:** outbox, inbox, cache TTL, and an outbox age alert.

## R-09: Synchronous Dependency on Authority and Identity
**Risk:** a disruption of either one stops submission and approval.
**Likelihood:** Medium | **Impact:** Low
**Mitigation:** retryable errors; the transaction path does not depend on either of them through Workflow.

## R-10: Identity Contract Not Yet Built
**Risk:** `ValidateIdentities` is now in the Identity PRD but has not been built, which can delay the Workflow implementation.
**Likelihood:** Medium | **Impact:** Medium
**Mitigation:** build that RPC in Identity before Workflow needs it.

---

# 19. Future Enhancements

Phase 1 already covers amount-based approval, sequential Checker and Signer stages, and any-order approval within one stage.

| ID | Feature | Notes |
|---|---|---|
| F-001 | Per-account rules | Different policies per source account; needs an Account Module contract |
| F-002 | Multiple Signer levels | For example manager, then director; the `sequence` schema is ready |
| F-003 | Parallel stages | Several stages run concurrently |
| F-004 | Conditional workflow and dynamic routing | Conditions other than amount, for example a new beneficiary |
| F-005 | Scheduled activation | A version is approved now and takes effect on a given date |
| F-006 | Temporary delegation | A substitute during leave, with a validity period and dual control |
| F-007 | Simulation | See the rules and approvers that apply to a sample amount before submitting |
| F-008 | Time-based policy | Approval deadlines or rules outside business hours |
| F-009 | User groups | Assignment per group instead of per person |
| F-010 | Decisions through Mobile Approval | SysAdmin approves from the mobile app |

---

# 20. Decision Status and Open Questions

## 20.1 Decisions Made

| Decision | Reference |
|---|---|
| Corporate SysAdmin is a role in Authority, not a principal type | §3.1 |
| Workflow owns the policy; the Transaction Module runs transaction approvals | §5.4 |
| A Maker may not be a Signer on the same transaction | BR-WFL-007 |
| Phase 1 matrix: sequential stages, quorum per stage, rules per transaction type and amount | §8.4 |
| A version becomes active immediately on approval | FR-VER-002 |
| Administrative dual control is fixed: one maker and one signer, for corporates and the bank | BR-WFL-001, BR-WFL-002 |

## 20.2 Assumptions

| ID | Assumption | Consequence if wrong |
|---|---|---|
| A-01 | Confirmed: "Authorization" in the earlier Identity PRD is the Authority Module; Identity PRD v0.2.0 uses the name Authority | — |
| A-02 | Identity emits `IdentityDeactivated` for every identity when a corporate is closed | Workflow must subscribe to corporate events |
| A-03 | Bank Administrators manage definitions through the Bank Administration Portal | The §11.5 endpoints must be adjusted |

## 20.3 Open Questions

| ID | Question | Interim proposal |
|---|---|---|
| OQ-01 | May a corporate omit the Checker stage? | No; the minimum Checker quorum is 1 |
| OQ-02 | Does one rejection immediately reject the transaction? | Yes (`ANY_REJECT`) |
| OQ-03 | Is configuration set per currency, or are amounts converted to IDR? | Per currency |
| OQ-04 | How long may consumers use a cached active version pointer? | At most 60 seconds |
| OQ-05 | Who owns per-user transaction limits? | **Closed:** Authority for per-user limits, Corporate for corporate limits |
| OQ-06 | May an API client (host-to-host) be a Maker? | Not in Phase 1 |
| OQ-07 | How long are versions, submissions, and history kept? | Not deleted until decided |
| OQ-08 | Who owns the official list of transaction type codes? | The Transaction Module |
| OQ-09 | If a corporate has no active SysAdmin, may the bank change its configuration? | Not in Phase 1; the SysAdmin is restored through Identity and Authority |
| OQ-10 | What are the numbers of corporates, configurations, and peak transactions? | Not available yet; §17 targets are proposals |
| OQ-11 | How are transactions that lose their approvers resolved? | Cancelled and re-created in the Transaction Module |

---

**Document Control**

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1.0 | 2026-12-25 | Platform Architecture Team | Initial draft |
| 0.2.0 | 2026-12-26 | Platform Architecture Team | Closed OQ-05; referenced `CheckPermissions` and `ValidateIdentities`; aligned §16.4 with role separation in Authority |
| 0.3.0 | 2027-01-02 | Platform Architecture Team | Wrote down the queries, order, and response content of `GET /admin/approvals` for definition submissions |

**Review Required From:** Security Architecture, Platform Engineering, Corporate Banking Operations, Compliance, QA Lead

**Approval Required From:** Chief Architect, CISO, Head of Product — Banking Platform
