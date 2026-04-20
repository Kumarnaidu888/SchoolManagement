# Design document

## 1. Purpose and design intent

This API is designed for a school assessment domain where three concerns must coexist cleanly:

1. Academic data management (classes, sections, students, exams, subjects).
2. Secure access control for different user types (admin, teacher, student).
3. Reliable mark entry and ranking computation with safe retry behavior.

The design focuses on predictable request handling, strict authorization boundaries, and resilience around heavier mark-processing workloads.

## 2. Design principles applied

### 2.1 Separation of concerns

Each layer has a single primary purpose:

- Controllers map HTTP to application calls.
- Services apply business and authorization rules.
- EF models and DbContext persist domain state.
- Background workers run asynchronous business processing.

This structure reduces coupling and keeps code review and testing targeted.

### 2.2 Explicit trust boundaries

The design does not trust client intent alone. It validates:

- Resource existence (exam, students, subjects).
- Caller role and scope access (teacher section assignments).
- Input shape and value constraints before persistence.

### 2.3 Reliability over immediate completion for heavy workloads

Mark submission uses asynchronous processing so clients are not blocked by downstream ranking recalculation and retry logic.

### 2.4 Operational transparency

The system is designed to remain diagnosable:

- Correlation IDs for request tracing.
- Structured logs across API and background paths.
- Job status and attempt logs for async work visibility.

## 3. Domain model decisions

### 3.1 Identity model choice

The design separates user identity from student enrollment:

- `AppUsers` stores authentication identities.
- `Students` stores academic enrollment entities.
- Optional link `Students.UserId` enables student self-service without forcing all students to have login accounts.

This avoids overloading one table with mixed responsibilities.

### 3.2 Access control design

Role-based authorization is combined with domain-scoped checks:

- `Admin` has broad management capability.
- `Teacher` access is constrained to assigned sections.
- `Student` access is limited to own profile and linked academic data.

Teacher-scoped rules are enforced in services so policy remains correct even if endpoint composition changes.

### 3.3 Mark storage and ranking design

Marks are written per student-subject-exam tuple, and ranking snapshots are recomputed from marks as part of processing. Snapshot-based ranking reads improve query clarity and support deterministic retrieval for section/class scope.

## 4. Request processing design

### 4.1 Standard synchronous path

Most endpoints follow:

`HTTP -> middleware -> controller -> service -> EF Core -> SQL Server`

This is suitable for bounded latency operations and direct read/write behavior.

### 4.2 Mark submission asynchronous path

The mark submission path is intentionally different:

1. Controller requires `Idempotency-Key` and forwards request to submission service.
2. Service performs deduplication and domain validation.
3. Service creates a `MarkProcessingJob` row and returns `202 Accepted`.
4. Worker polls for eligible jobs and hands execution to the job processor.
5. Processor applies marks and recomputes ranking snapshots transactionally.
6. Status is exposed via job query endpoint for clients.

This design keeps API response time stable and supports failure recovery.

## 5. Resilience and failure-handling design

### 5.1 Idempotent submission

Duplicate requests with the same `Idempotency-Key` map to the same logical job. This protects against duplicate writes from network retries or client-side retry policies.

### 5.2 Retry strategy

On processing failure:

- Attempt count is incremented.
- Error summary is stored.
- Next retry time is scheduled with bounded exponential backoff.
- Job moves to dead-letter status after maximum retries.

This gives controlled retry behavior instead of unbounded loops.

### 5.3 Locking approach

Job rows include lock timing fields (`LockedUntilUtc`) to reduce concurrent claim risk during processing windows. This pattern is adequate for current deployment assumptions and can evolve to stronger distributed coordination if scaling requires it.

## 6. Data consistency design

### 6.1 Transaction boundary in processor

Mark upserts and ranking snapshot updates run inside explicit database transactions in job processing. This keeps related updates aligned and avoids partial completion for critical workflows.

### 6.2 Concurrency considerations

The mark model includes concurrency control (`RowVersion`) for optimistic concurrency behavior when competing updates occur on the same logical mark row.

### 6.3 Eventual consistency boundary

Because marks are processed asynchronously, read models may briefly reflect old data until the background job completes. The design explicitly accepts this trade-off for improved reliability and scalability of write operations.

## 7. Security design

Security is layered:

1. JWT authentication validates caller identity.
2. Role attributes guard endpoint categories.
3. Service-level checks enforce domain rules (for example, teacher-to-section ownership).
4. Sensitive configuration (signing key) is required at startup and not hardcoded in source logic.

This layered model prevents overreliance on route-level attributes alone.

## 8. Observability design

The design includes runtime visibility features by default:

- Request logging includes execution timing.
- Correlation IDs connect logs across middleware and services.
- Background job logs include attempt outcome events.
- Job status endpoint allows clients and operators to track async workflow state.

## 9. Trade-offs and intentional constraints

### 9.1 Chosen trade-offs

- In-process worker simplicity over external queue complexity.
- Eventual consistency in marks/rankings over longer synchronous requests.
- Rich service-level rule checks over thin pass-through services.

### 9.2 Known constraints

- Worker scaling beyond a single host may require stronger distributed job coordination.
- Database schema lifecycle is external to this repository because migrations are not included.

## 10. Extension direction

The current design supports future evolution without major contract breakage:

- Introduce external message broker while preserving submission and status APIs.
- Add additional background workflows using the same job and attempt-log pattern.
- Expand policy depth by introducing resource-based authorization handlers.
- Improve operational control with metrics and health probes for worker backlog.

This design is intentionally pragmatic: simple enough for maintainable delivery, but structured for production-hardening as requirements grow.
