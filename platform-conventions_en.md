# Backend Platform Conventions
## Cash Management Platform (Corporate Banking)

**Document Version:** 0.1.0
**Classification:** Internal — Confidential
**Status:** Draft for Review
**Date:** 2026-12-23
**Related Documents:** `authentication-module-prd_en.md` (Authentication Module PRD), `identity-module-prd_en.md` (Identity Module PRD)

---

# Table of Contents

1. Purpose and Scope
2. Service Architecture
3. Technology Stack
4. API Transport
5. Network and Caller Authorization
6. User Context from the API Gateway (`X-Authenticated-User`)
7. REST Response Contract
8. gRPC and Stream Error Handling
9. Domain Events: Outbox and Inbox

---

# 1. Purpose and Scope

This document holds the rules that apply to **every backend service** on the platform, including Authentication, Identity, Notification, Corporate, and Fraud/Risk. Each module's PRD contains only what is specific to that module (endpoint contracts, RPCs, events, data) and refers to this document for the rest.

- A module PRD may add stricter rules, but may not relax the rules in this document.
- A rule used by only one module stays in that module's PRD.
- The shared implementation lives in `kingler` (platform library), `temtem` (service template), and `probopass` (gRPC contracts).

# 2. Service Architecture

## 2.1 Architecture Style

Hexagonal Architecture (Ports and Adapters) + Clean Architecture. Each module is an independently deployable microservice. Code is grouped by responsibility, not by feature: `domain`, `usecase`, `repository` (ports and outbound adapters), and `delivery` (the inbound side: REST, gRPC, and event consumers, including input validation).

## 2.2 Directory Structure

```
<service>/
├── cmd/server/                # entrypoint (serve, migrate)
├── container/                 # composition root: manual wiring
└── internal/
    ├── domain/                # entities, invariants, domain errors (pure)
    ├── usecase/               # use cases — shared by all inbound adapters
    ├── repository/            # ports + outbound adapters (database, cache, Vault, other service clients, response code catalog)
    └── delivery/
        ├── http/              # chi router, HTTP middleware, REST handlers (handwritten)
        ├── grpc/              # internal gRPC services + streaming services
        ├── event/             # Kafka consumers, idempotent through the kingler inbox
        ├── dto/               # input structures + validation rules
        ├── validator/         # input validation → business-coded errors
        └── mapper/            # REST DTO ↔ use case, Protobuf ↔ use case, event payload ↔ use case
```

## 2.3 Delivery Rules

1. **Thin delivery** — `delivery/http`, `delivery/grpc`, and `delivery/event` only map requests or events to use case input (through `delivery/validator` and `mapper`) and the result back to the response. No business logic in delivery.
2. **The validator checks input shape only** — required fields, length, format, and enums. Business rules live in `domain`.

## 2.4 Statelessness

All service containers are stateless, so more than one instance can run. State is externalized to PostgreSQL, Redis, or Vault. Per-module details are in that module's PRD.

# 3. Technology Stack

| Layer | Technology | Rationale |
|---|---|---|
| Runtime | Go 1.26+ | Performance, low memory footprint, single static binary deployment |
| Framework | `go-chi/chi` v5; `grpc-go` | REST is handwritten with the chi router, with no code generator; gRPC only for service-to-service internal RPCs and streaming (§4.4) |
| API Protocol (primary) | REST/JSON over HTTPS | All unary (request–response) interactions; easiest to consume for BFFs, mobile apps, and the API gateway |
| API Protocol (secondary) | gRPC (`grpc-go`) + Protocol Buffers v3 | Unary between backend services (not BFFs) and streaming needs (server, client, bidirectional); see §4 |
| Contract Tooling | Buf (`buf lint`, `buf breaking`) | Linting and breaking-change detection for the `.proto` contracts |
| Contract Repository | `probopass` (`github.com/kurnhyalcantara/probopass`) | Centralized contracts: `.proto` for gRPC with the generated Go stubs |
| Platform Library | `kingler` (`github.com/kurnhyalcantara/kingler`) | Shared platform initialization (logger, telemetry, gRPC server, HTTP router and middleware, PostgreSQL, Redis, Kafka, outbox/inbox), the `apperror` error model, and the `errcatalog` response code catalog |
| Database | PostgreSQL 16 | ACID compliance, strong encryption extensions |
| Cache | Redis 7 | Low-latency caching and counters |
| Message Broker | Apache Kafka | Durable, ordered domain event delivery |
| Secret Management | HashiCorp Vault | HSM integration, secret rotation, dynamic credentials |
| API Gateway | Kong Gateway (OSS, DB-less mode with declarative configuration) | Token validation, rate limiting, routing, and `X-Authenticated-User` (§6) |
| Frontends and BFFs | Next.js (Corporate Portal), Laravel (Bank Administration Portal) | The browser talks only to its portal BFF; every BFF call to the backend goes through Kong (§5.3) |
| Container | Docker + Docker Compose | Runs every service and supporting component on one machine (§5.1) |
| Observability | OpenTelemetry + Grafana Stack | Distributed tracing, metrics, log aggregation |

# 4. API Transport

Transport is chosen by the communication pattern required, not by technology preference.

## 4.1 Transport Selection Rules

| Communication Pattern | Transport | Notes |
|---|---|---|
| Unary — called by a BFF, the mobile app, or through the API Gateway | **REST/JSON** | Default for every capability. BFFs reach only the REST port and **must not** use unary gRPC. |
| Unary — communication between backend services (service-to-service) | **gRPC** | Only for callers that are other backend services on the internal network, not BFFs. Service-to-service REST is **not allowed** (§5.2). |
| Server streaming (one request → many responses) | gRPC | The server pushes a series of messages to the client over a single stream. |
| Client streaming (many requests → one response) | gRPC | The client sends a series of messages; the server replies with one summary. |
| Bidirectional streaming (many ↔ many) | gRPC | Both sides send messages independently over a single stream. |

**Decision rules:**
1. A need consumed by a BFF, the mobile app, or traffic from the API Gateway that can be met with one request and one response **must** be exposed as REST.
2. A unary need consumed **only** by other backend services **must** be exposed as unary gRPC. If the same capability is also needed by a BFF, it is still exposed via REST for the BFF; both are served by the same use case and defined in both contracts.
3. gRPC streaming is used when a need inherently requires one of the three streaming patterns above, regardless of the consumer (as long as it is on the internal network). Short-interval REST polling that loads the system is a signal that the need should move to server streaming.

## 4.2 Contracts and Versions

1. **REST** — the contract is the endpoint specification in §11 of the module PRD. There is no code generator and no separate contract file: handlers, request/response DTOs, and route registration are handwritten in the service. REST is versioned in the path (`/api/v1/<module>/...`); incompatible changes ship under `/api/v2`. There is no automated breaking-change detection: changes to §11 are reviewed as document changes. Handler conformance to §11 (paths, methods, request/response fields, HTTP status, and response codes) is enforced by handler tests in the service's CI.
2. **gRPC** — the contract is `.proto` in `probopass`, under the package `probopass.<module>.v1`; incompatible changes ship in a new versioned package. CI runs `buf lint` and `buf breaking`. Go stubs are published through the `probopass` module, so services do not regenerate them. gRPC contracts are not kept in the service repository.
3. **No shared REST code** — `probopass` publishes no Go code for REST, neither server types nor a client, because service-to-service REST is not allowed.
4. **No public RPCs on gRPC** — capabilities for BFFs are not defined in `.proto`, and there are no `google.api.http` annotations.
5. **Separate unary and streaming services** — service-to-service unary RPCs live in their own Protobuf `service` (e.g. `Internal<Module>Service`), separate from the streaming `service`, so per-caller-group authorization is easy to enforce.

## 4.3 Ports and Servers

1. **Separate ports** — the REST port and the gRPC port are separate, so edge consumers and backend services use different doors (§5.2).
2. **Optional gRPC server** — REST does not depend on the gRPC server; the gRPC server runs only when an internal or streaming RPC has shipped.
3. **Consumers separated per port, both ways** — the REST port serves only Kong; the gRPC port serves only the backend services listed per RPC (§5.2).

## 4.4 Decision Background: REST with chi, not grpc-gateway

Decided 2026-12-15, and updated 2026-12-22 (REST without a code generator and without OpenAPI).

**Context.** The initial design derived REST from `.proto` through grpc-gateway: every REST endpoint was a gRPC RPC annotated with `google.api.http`, and the gateway forwarded requests to the service's own gRPC server over a loopback connection. When the success envelope and the `rc_*` catalog were implemented, the costs became visible:

- The success envelope had to be injected through a hook (`WithForwardResponseRewriter`), with special cases for streaming routes.
- HTTP status was derived from gRPC codes, so HTTP 200 for business errors, 429, and 204 had to be forced through configuration.
- gRPC metadata leaked into HTTP as `Grpc-Metadata-*` headers unless filtered.
- The loopback added a hop and double serialization per request, and the gRPC server could not be turned off.
- Every public RPC was also available on the gRPC port, although no backend service needed it there.
- Typical BFF needs (cookies, security headers, per-endpoint rate limits) had to be handled outside the grpc-gateway model.

**Options considered:**

| Option | Pros | Cons |
|---|---|---|
| A. Keep grpc-gateway | One `.proto` contract for REST and gRPC | All the costs above remain; fits only when most capabilities are needed on both REST and gRPC, which is not the case on this platform (§4.1) |
| **B. REST with chi (chosen)** | Full HTTP control (status, headers, cookies, envelope, RFC 7807) without hooks; no loopback; the gRPC port holds only internal and streaming RPCs | Two contracts; middleware needs HTTP and gRPC counterparts; extra REST DTO mappers |
| C. Connect-RPC + Vanguard | No loopback; still one proto contract | REST still follows the gRPC model; Vanguard is still v0.x; `kingler` would have to migrate off `grpc-go` |

**Accepted consequences:**
- **Two contracts.** REST is specified in §11 of the module PRD, gRPC in `.proto` in `probopass`. REST has no automatic lint or breaking-change detection like `buf lint`/`buf breaking`; changes are reviewed as document changes and guarded by handler tests (§4.2).
- **Duplicated middleware.** Request ID, logging, recovery, and error mapping need HTTP and gRPC versions. The logic (`apperror`, `errcatalog`) is shared; only the adapters are duplicated.
- **Capabilities needed on both transports** are defined in both contracts, with one use case and two adapters (§4.1 rule 2).

# 5. Network and Caller Authorization

## 5.1 Network Model (Docker Compose)

- Every service, database, and supporting component runs as a container in Docker Compose, on a single internal network (`backend`).
- Only Kong and the two frontends (Next.js and Laravel) publish ports to the host. Backend services, PostgreSQL, Redis, Kafka, and Vault only open ports on the internal network (`expose`, not `ports`).
- Containers on the internal network trust each other: there is no encryption and no identity verification between containers. This is accepted because all containers are run by a single owner and there is no real customer data. As a consequence, any container on the internal network can technically call any service's REST or gRPC port.

```yaml
# docker-compose.yml (excerpt)
networks:
  backend: {}

services:
  kong:
    image: kong:3
    ports: ["8000:8000"]            # the only API entry point from the host
    networks: [backend]
  corporate-portal:                 # Next.js (Corporate Portal BFF)
    ports: ["3000:3000"]
    networks: [backend]
  identity-svc:
    expose: ["8080", "9090"]        # REST and gRPC, internal network only
    networks: [backend]
```

## 5.2 Caller Rules

The rules below are design rules. On Docker Compose they are kept through contracts and code review, not by the network.

- **The REST port** is only for Kong. BFFs and the mobile app call services through Kong, never directly.
- **Service-to-service REST is not allowed.** No service-to-service REST client is provided; backend-service needs are directed to the internal gRPC `service`.
- **The gRPC port** is only for the backend services listed per RPC in the module PRD. BFFs do not use gRPC.

## 5.3 BFF Client Credentials

A BFF is an OAuth confidential client: it runs on a server, so it can hold a secret safely. Every BFF call goes through Kong, including login and token refresh in Authentication.

- **Kong consumers.** Each BFF is registered as a Kong consumer (e.g. `corporate-portal-bff`, `bank-admin-bff`) with a `basic-auth` plugin credential. The secret is supplied through an environment variable when Kong's declarative configuration is loaded, and is not written in a committed file.
- **Routes that use client credentials.** The BFF sends `client_id` and `client_secret` in the `Authorization: Basic` header only to routes that enable the `basic-auth` plugin (set by the module PRD). The plugin uses `hide_credentials: true`, so the header is not forwarded to the service. These are routes where no token exists yet (e.g. login, MFA verification, refresh). Calls that carry an Access Token only send `Authorization: Bearer`, with no Basic credentials; the BFF is recognized from the web portal `aud` claim of the token, because only the BFF server holds that token.
- **One route for one BFF.** When a route may only be called by a specific BFF, the `acl` plugin restricts it to that consumer. Missing or wrong credentials are rejected by Kong (HTTP 401), and consumers outside the `acl` are rejected by Kong (HTTP 403), with Kong's default body. Only a misconfigured BFF sees these rejections, never an end user.
- **Routes shared with other clients.** When the same route is also called by a client without credentials (e.g. the mobile app), `basic-auth` is configured with an `anonymous` consumer, so requests without credentials are still forwarded as anonymous.
- **Client identity forwarded by Kong.** After verifying the credentials, Kong forwards `X-Consumer-Username` (and `X-Anonymous-Consumer: true` for anonymous requests). Services read this header only on routes that use `basic-auth`, because on those routes Kong always overwrites any value sent by the client. This identity determines the realm, the `aud` claim, and the session policy (Authentication PRD FR-LOGIN-001a). Values in the request body are never used for this.

# 6. User Context from the API Gateway (`X-Authenticated-User`)

The API Gateway (Kong) validates the Access Token on every request (JWT verification and the `jti` revocation list, or introspection; see Authentication PRD FR-TOKEN-002, FR-TOKEN-005, FR-TOKEN-006), then forwards its claims to the services behind it in a single `X-Authenticated-User` header containing JSON. This header is the source of user identity for domain services: services do not verify JWTs themselves (Authentication PRD §16.3) and do not call Authentication to fetch session context.

```
X-Authenticated-User: {"identity_id":"identity_01H9XZ...","corporate_id":"corp_abc123...","session_id":"sess_01H9XZ7K2...","device_id":"dev_xyz789...","aud":["corporate-portal"],"aal":"AAL2","amr":["pwd","otp","mfa"],"scope":"read:payments write:payments"}
```

| Field | Source claim | Notes |
|---|---|---|
| `identity_id` | `sub` | Required. The authenticated principal (user or API client) |
| `corporate_id` | `corporate_id` | Empty for the bank realm |
| `session_id` | `session_id` | Empty for client credentials tokens (Authentication PRD FR-TOKEN-008) |
| `device_id` | `device_id` | Empty when the token is not bound to a device |
| `aud` | `aud` | String array; the token audience, used to restrict endpoints per portal |
| `aal` | `aal` | `AAL1`/`AAL2`/`AAL3` |
| `amr` | `amr` | String array, RFC 8176 values (Authentication PRD FR-TOKEN-001) |
| `scope` | `scope` | Space-separated |

All values are strings (except `aud` and `amr`, string arrays), following the §7 contract convention. Empty fields are set to `""`, not omitted.

Rules:
1. **Client-supplied header is dropped.** Kong removes any `X-Authenticated-User` sent by the client before adding its own. A request to an endpoint that requires a token, but whose token is invalid, is rejected at Kong and not forwarded. The header is built by a custom Kong step (`pre-function` or a small Lua plugin), because Kong OSS's bundled plugins do not produce this JSON. The same step also sets `X-Client-IP`: trusted from the BFF when the token's `aud` is a web portal, otherwise filled with the connection IP (Authentication PRD §16.9).
2. **Trusted because Kong is the only entry point.** The header is not signed. From outside, the only way to a service's REST port is through Kong, because services do not publish ports to the host (§5.1). Inside the internal network, the header is trusted as is; another container could technically send a forged header, and this risk is accepted (§5.1). In `kingler`, the header is read by the `httpapi.AuthenticatedUser` middleware.
3. **Invalid headers are rejected.** A header that is missing, repeated, not valid JSON, or has an empty `identity_id` causes the request to be rejected as unauthenticated (HTTP 401). Services do not fall back to reading `Authorization`.
4. **Propagation between services.** When service A calls service B over gRPC on behalf of a user request, A forwards the same JSON unchanged as the gRPC metadata `x-authenticated-user`. B trusts it because the internal network is trusted (§5.1). A service must not create or modify user context itself.
5. **Asynchronous processing.** Kafka consumers and scheduled jobs do not have this header. Any user context they need is carried in the event payload.
6. **Freshness.** The header reflects the token validated on that request. A revoked token stops being forwarded as soon as its `jti` is on the revocation list; domain services keep no session context cache.

# 7. REST Response Contract

## 7.1 General Rules

- JSON, HTTPS mandatory, versioned in the path (§4.2).
- Responses are rendered by the `kingler` HTTP renderer.
- **HTTP status:** 200 for every success response and every business error (invalid credentials, not found, invalid request body, etc.). There are no 204 No Content responses. These keep their real HTTP status: the rate-limit family (429), system errors (5xx), and other exceptions set by the module PRD.
- Every response body, success or error, always carries `code`, `code_client`, `title`, and `detail` at the top level.
- **All scalar fields in requests and responses are strings**: numbers and booleans are written as strings (e.g. `"expires_in": "900"`); arrays and objects stay as they are, with string elements.
- An error without a business code (unexpected failure) is returned with `code` `ERR-SYSTEM-001` and its real HTTP status.

## 7.2 Error Response

Errors follow RFC 7807, without the `status` field. Example business error (HTTP 200):

```json
{
  "type": "https://auth.bank.com/errors/ERR-LOGIN-001",
  "title": "Invalid Credentials",
  "detail": "The provided credentials are incorrect.",
  "instance": "/api/v1/auth/login",
  "code": "ERR-LOGIN-001",
  "code_client": "02",
  "trace_id": "a3f9b2c1-1234-5678-abcd-ef1234567890"
}
```

`type` is the base URL followed by `code` (`about:blank` when no base URL is configured); `title` and `detail` come from the response code catalog (§7.4); `instance` is the request path; `trace_id` comes from the active OpenTelemetry trace or the `X-Request-Id` header and is omitted when neither exists. Extra error data is rendered inside a `data` object; `data` is omitted when the error carries no extra data.

## 7.3 Success Response

```json
{
  "code": "00",
  "code_client": "00",
  "title": "Success",
  "detail": "The request was processed successfully.",
  "data": {}
}
```

`code` and `code_client` are always `"00"`. `title` and `detail` are resolved from the catalog with `rc` `00`: the `rc_feature` row for that feature when present, otherwise the general `00` row in `rc_general`. `data` holds the endpoint payload; an endpoint without a payload sends `data` as an empty object `{}`. `type`, `instance`, and `trace_id` are not included in success responses.

## 7.4 Response Code Catalog

`title` and `detail` are not written in code: both are resolved from the service's own database tables through `kingler/pkg/errcatalog`, which takes an already connected `database/sql` connection. Table names are the same across all services and features:

| Order | Table | Key | Columns |
|---|---|---|---|
| 1 | `rc_feature` | `rc` and `type` (the feature, e.g. `"POST /api/v1/auth/login"`) | `rc`, `type`, `title`, `description` |
| 2 | `rc_general` | `rc` | `rc`, `title`, `description` |
| 3 | – | – | Built-in message naming the code, so a response is always formed |

- `rc` is a business code (e.g. `ERR-LOGIN-001`) or the success code `00`. Resolution tries `rc_feature` first and falls back to `rc_general`.
- Results (including "not found") are cached in memory for 10 minutes (configurable). Query failures are logged, treated as "not found" for that step, and not cached.
- A code that is masked to the client is still logged with its original code.

## 7.5 Common Codes

These codes apply to every service and must exist in `rc_general`:

| Code | Meaning |
|---|---|
| `00` | Success |
| `ERR-SYSTEM-001` | System or unexpected failure |
| `ERR-REQUEST-*` | Request validation errors (required fields, format, length); code numbers are set in the shared catalog |

Module-specific codes use the module's prefix (e.g. `ERR-LOGIN-*`, `ERR-IDN-*`) and are listed in the module PRD.

# 8. gRPC and Stream Error Handling

- **Error code parity** — use cases return business-coded errors (`code`, `code_client`, and extra data). The `AppError` interceptor maps them to standard gRPC status codes (`INVALID_ARGUMENT`, `UNAUTHENTICATED`, `PERMISSION_DENIED`, `RESOURCE_EXHAUSTED`, `INTERNAL`, etc.) and carries `code`, `code_client`, and extra data in `google.rpc.ErrorInfo` (`reason` and `metadata`). Human-readable text (`title`, `detail`) is not sent over gRPC: at the REST edge both are resolved from the response code catalog (§7.4).
- **Success without a code** — gRPC messages carry only the payload; `err == nil` means success.
- **Caller side** — outbound gRPC connections use the `ClientAppError` interceptor (`kingler`), so upstream errors arrive as the same `apperror`: business errors keep their `code`, `code_client`, and extra data, while transport failures and upstream system errors become `ERR-SYSTEM-001`. The calling adapter decides explicitly whether to pass the upstream code to its own client or map it to its own code; catalog lookup always uses the calling service's own feature.
- **Stream management** — every stream must have a maximum lifetime (max connection age), keepalive, and a limit on concurrent streams per caller, so long-lived streams neither block container restarts nor exhaust resources.
- **Observability** — OpenTelemetry gRPC interceptors and HTTP middleware are installed for every RPC and endpoint; gRPC callers get trace context through standard OpenTelemetry propagation. Per-stream metrics (duration, message count, close reason) are recorded separately from REST metrics.

# 9. Domain Events: Outbox and Inbox

## 9.1 Outbox

1. Domain events are written to the `outbox` table in the same database transaction as the aggregate state change.
2. A background relay reads the outbox and publishes to Kafka.
3. Once Kafka acknowledges the whole batch, `sent_at` is set on those rows.

This guarantees at-least-once delivery without distributed transactions. It is implemented with `kingler/pkg/platform/outbox`.

```sql
CREATE TABLE outbox (
    id         BIGSERIAL   PRIMARY KEY,
    event_id   UUID        NOT NULL UNIQUE,
    topic      TEXT        NOT NULL,
    key        TEXT        NOT NULL DEFAULT '',  -- Kafka record key (§9.3)
    payload    BYTEA       NOT NULL,             -- event envelope (JSON), §9.5
    headers    JSONB       NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    sent_at    TIMESTAMPTZ
);
CREATE INDEX outbox_unsent_idx ON outbox (id) WHERE sent_at IS NULL;
CREATE INDEX outbox_sent_at_idx ON outbox (sent_at) WHERE sent_at IS NOT NULL;
```

## 9.2 Relay

- Only one relay is active per database (leader election through a PostgreSQL advisory lock); other instances stand by.
- Events are published in batches, ordered by `id`.
- If publishing fails, the whole batch stays unsent and is retried with backoff. There is no dead letter, so an event that keeps failing blocks the events after it. An alert is mandatory on the `outbox.oldest_unsent_age` metric; failures are also logged and counted in `outbox.publish_errors`.
- Sent rows are deleted after 72 hours. The outbox table is not an audit archive; audit retention lives in the Kafka topic.

## 9.3 Kafka Record Key

Kafka guarantees ordering only within a partition, and the partition is chosen from the hash of the record key. The `key` column is set by the use case when it writes the event, to the ID of the entity whose events must stay in order (e.g. `identity_id`). Events with the same key always land in the same partition and are processed in order; events with different keys are still processed in parallel.

- The key used by each event is set in the module PRD.
- When an event is not tied to an entity whose ordering matters, `key` is left empty (`''`) and the event is spread across partitions with no ordering guarantee.
- A topic's partition count is not changed once the topic is in use, because changing it moves keys to other partitions and breaks ordering during the transition.

## 9.4 Inbox (Idempotent Consumers)

Because the same event may be delivered more than once, every consumer must be idempotent. Consumers use `kingler/pkg/platform/inbox`: the `processed_events` table records each processed `event_id`, and an event with an `event_id` already seen is ignored.

## 9.5 Event Envelope

All events are published to Kafka with the envelope below. The envelope is stored whole as `payload` in the `outbox` table; `event_id` is a UUID and equals the `event_id` column and the Kafka `event_id` header that consumers use for de-duplication:

```json
{
  "event_id": "3f2b8c1e-9a4d-4e6b-b7c2-5d1f0a9e8c34",
  "event_type": "auth.LoginSucceeded",
  "event_version": "1.0",
  "occurred_at": "2026-06-30T09:00:00.000Z",
  "aggregate_type": "AuthenticationSession",
  "aggregate_id": "sess_01H9XZ...",
  "correlation_id": "corr_abc123...",
  "source_service": "authentication-module",
  "payload": { ... }
}
```

`event_type` is prefixed with the module name (e.g. `auth.`, `identity.`). Each event's payload is set in the module PRD.
