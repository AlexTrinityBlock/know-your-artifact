# API Design Guide

> Read this guide before designing new endpoints or services, choosing an API protocol, modifying request/response contracts, introducing versioning or pagination, or configuring rate limits and error semantics. Do **not** implement routes, generate schemas/clients, or break existing contracts until the human understands the trade-offs and passes the verification examination.

## 1. Core Principles

1. **An API is a long-lived contract, not a serialization of your database schema.** Internal tables change freely; public contracts break callers.
2. **Design for unreliable networks and evolving clients.** Clients will retry requests, time out, receive partial errors, and lag behind server deployments.
3. **Match the protocol to the actual consumer and access pattern.** Do not pick a trendy style when plain HTTP/JSON solves the problem more simply.

## 2. Required Coverage Checklist

Walk through every area that applies to the task and make the human explicitly confirm the trade-offs:

### Protocol & Style Choice
Compare viable candidates (including whether an API boundary is even needed yet):
- **REST (HTTP/JSON)**: Broad compatibility, native HTTP caching/status codes, simple debugging, easy third-party integration; watch for over-/under-fetching and ad-hoc conventions.
- **GraphQL**: Flexible client-driven queries across connected graphs; adds schema/resolver complexity, N+1 risk, harder HTTP caching, and query-depth/cost limiting burden.
- **gRPC (Protobuf)**: Strong binary typing, streaming, low latency for internal service-to-service traffic; poorer direct browser support and stricter schema tooling.
- **tRPC / End-to-End Typed RPC**: Fast iteration for single-repo TypeScript full-stack apps; creates tight language/repo coupling and is unsuitable for arbitrary public third-party consumers.
- **WebSockets / SSE (Server-Sent Events)**: Use only for genuine server-push needs. Prefer **SSE** for unidirectional live updates (simpler HTTP/reconnect semantics) and **WebSockets** only for bidirectional low-latency messaging; plan connection limits, heartbeats, and horizontal fan-out.

### Resource & Contract Design
- **Resource Modeling & Semantics**: Use clear, consistent nouns and HTTP methods (safe vs. idempotent vs. non-idempotent). Never expose raw internal IDs, secrets, stack traces, or database column names unintentionally.
- **Input/Output Schemas**: Define explicit request validation, strict types, explicit enum values, consistent timestamps (ISO 8601 UTC), and clear null vs. omitted vs. empty-array semantics.
- **Separation of Concerns**: Keep API DTOs decoupled from persistence models so schema refactors do not silently leak or break clients.

### Versioning, Backward Compatibility & Deprecation
- **Backward-Compatible Evolution**: Treat additive, optional fields as non-breaking. Treat removing/renaming fields, tightening validation, changing field types/semantics, or altering status codes as **breaking changes**.
- **Versioning Strategy**: Decide explicitly among URL versioning (`/v1/...`), header/media-type versioning, or continuous evolution (expand-and-contract with additive changes). Avoid premature versioning complexity when you control all clients and can evolve additively.
- **Deprecation Policy**: Define how breaking changes are communicated (`Deprecation` / `Sunset` headers, changelogs, consumer notifications), minimum support window, usage telemetry to detect remaining old callers, and removal criteria.

### Pagination, Filtering & Sorting
- **Pagination Strategy**: Choose between:
  - *Cursor / Keyset pagination* (preferred for large, mutating datasets—stable ordering, fast O(1) seek, no skipped/duplicated rows).
  - *Offset/limit pagination* (acceptable only for small, bounded datasets needing random page jumps—degrades at high offsets and drifts under concurrent writes).
- **Filtering & Sorting**: Allow-list filterable/sortable fields (never map raw query params straight to SQL), define default sort order with a deterministic tie-breaker (e.g., unique ID), and document combined filter semantics.

### Error Semantics, Reliability & Safety
- **Structured Error Semantics**: Use standard status codes accurately (`400`/`422` validation, `401` unauthenticated, `403` forbidden, `404` not found, `409` conflict, `429` rate-limited, `5xx` server failures) with a consistent error envelope containing a stable machine-readable error code, human-readable message, request/trace ID, and field-level details where applicable. Explicitly signal **retryability** (`Retry-After`, transient vs. permanent errors).
- **Idempotency Keys**: Require client-supplied idempotency keys on non-idempotent mutating endpoints (payments, order creation, external side effects). Specify key scope (per caller + endpoint), TTL, payload-mismatch handling, and cached response replay behavior.
- **Timeouts, Retries & Backoff**: Set explicit server and client timeouts on every hop. Use exponential backoff with jitter *only* for retryable, safe/idempotent operations—never blindly retry non-idempotent writes or `4xx` client errors.
- **Rate Limiting & Payload Bounds**: Protect endpoints with explicit per-caller/IP/tenant rate limits (`429` + `Retry-After`), max request body sizes, max query complexity/depth (for GraphQL), max page sizes (`limit` cap), and upload limits to prevent memory exhaustion and abuse.

### Contract Testing & Documentation
- **Machine-Readable Contracts**: Maintain an authoritative spec (e.g., OpenAPI for REST, `.proto` for gRPC, SDL for GraphQL) kept in sync with implementation—prefer generating validation/types/docs from a single source of truth.
- **Contract Testing**: Verify both schema conformance and backward compatibility in CI (diffing against the previous spec to catch accidental breaking changes before merge) alongside consumer/provider tests for critical integrations.

## 3. Strict Questioning, Teaching & Gatekeeping Workflow

Follow this loop strictly **before implementing routes, modifying contracts, or publishing specs**:

1. **Present the API contract brief**, explicitly covering:
   - Chosen protocol/style and rejected alternatives
   - Endpoint/message contracts, field semantics, and compatibility classification (additive vs. breaking)
   - Pagination, filtering, sorting, and bounded limits
   - Error model (codes, retryability), idempotency keys, timeouts/backoff, and rate limits
   - Spec source of truth, versioning/deprecation plan, and contract-testing approach
2. **Conduct a moderately in-depth examination** in the language the human understands. Test real comprehension—never yes/no confirmation:
   - *Why* does this protocol fit the actual consumers better than the runner-up (e.g., REST vs. GraphQL vs. gRPC vs. tRPC)?
   - Name two changes you might make next month—one backward-compatible and one breaking—and explain how existing clients behave during rollout.
   - If a client hits a network timeout right after sending a `POST` request and retries it, what happens under your design?
   - What happens if a caller requests `limit=1000000`, sends a 50 MB payload, or floods an expensive filter endpoint?
   - Which errors should a client retry (and how), and which must fail immediately?
3. **Evaluate the human's answers honestly**:
   - **Pass**: The human accurately explains the contract trade-offs, failure modes, compatibility rules, and safety bounds in their own words. Proceed only with the approved contract.
   - **Gap / Confusion**: Stop immediately. Do **not** proceed out of politeness.
     1. Assess the human's current familiarity level (beginner / intermediate / experienced in adjacent areas).
     2. Teach the missing concept clearly in their own language, without condescension.
     3. Whenever a visual or multi-page walkthrough will help, follow [`../../explanation-to-human/guide.md`](../../explanation-to-human/guide.md) to create lightweight explanations in `<project-root>/explanation-to-human/`.
     4. Re-examine the human on the previously missed concept with a fresh question.
     5. Repeat until understanding is genuinely verified.

## 4. Recording Decisions

Once the human passes the examination, briefly confirm the approved API contract and operational bounds before writing route handlers or schemas. Record finalized choices (protocol rationale, versioning/deprecation policy, error code catalog, idempotency rules, rate limits, and spec location) in the API spec itself or an ADR / `explanation-to-human/` summary so future maintainers and consumers share one clear contract.
