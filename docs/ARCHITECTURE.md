# Architecture document

## 1. Overview

School Application is designed as a layered ASP.NET Core API with SQL Server persistence. The architecture separates HTTP concerns, business logic, persistence, and background processing so each part can evolve independently while keeping responsibility boundaries clear.

The system has two request-processing styles:

- Synchronous request path for standard CRUD and query operations.
- Asynchronous job-based path for mark submission and ranking recomputation.

## 2. Architectural goals

The architecture is shaped by these goals:

1. Keep the API straightforward for common operations.
2. Enforce role-based and section-based access consistently.
3. Make mark processing resilient to retries and transient failures.
4. Preserve data integrity while updating marks and rankings.
5. Keep operational observability through logs and correlation IDs.

## 3. Runtime components

### 3.1 API host

The API host is the entry point configured in `Program.cs`. It wires up dependency injection, authentication, authorization, middleware, controller endpoints, and hosted services.

### 3.2 Middleware pipeline

The request pipeline handles cross-cutting behavior before and after controller execution:

- Correlation ID assignment for traceability.
- Global exception handling and consistent error responses.
- Structured request logging with execution timing.
- Authentication and authorization checks for protected routes.

### 3.3 Controllers layer

Controllers are thin HTTP adapters. They:

- Define routes, request/response contracts, and role attributes.
- Read authenticated user context.
- Delegate business operations to services.
- Return HTTP-centric responses (including `202 Accepted` for async marks).

### 3.4 Services layer

Services implement business rules and orchestration logic. Responsibilities include:

- Domain validation and authorization checks beyond role attributes.
- Relationship-aware checks (for example, teacher section ownership).
- Data consistency rules at the application boundary.
- Coordination of EF operations and downstream processing decisions.

### 3.5 Persistence layer

Persistence is implemented through EF Core DbContext and entity models. SQL Server is the backing store. The model includes:

- Academic structure and enrollment entities.
- Authentication and authorization entities.
- Marks and ranking entities.
- Asynchronous processing entities (`MarkProcessingJob`, `JobAttemptLog`).

### 3.6 Background processing layer

`MarkProcessingWorker` is a hosted service that repeatedly polls for pending jobs. The worker resolves scoped dependencies and calls `IMarkJobProcessor` to process one eligible job at a time.

Processing behavior includes:

- Job claiming via status and lock window fields.
- Attempt logging and retry counters.
- Transactional mark upsert and ranking snapshot recompute.
- Exponential backoff on retryable failures.
- Dead-letter state when retry budget is exhausted.

## 4. Data flow patterns

### 4.1 Synchronous path

The standard path is:

`HTTP request -> middleware -> controller -> service -> EF Core -> SQL Server -> response`

This is used for most reads and writes where work is bounded and can return immediately.

### 4.2 Mark submission path

The marks path intentionally decouples request completion from heavy write processing:

1. Request reaches marks submission endpoint.
2. Service validates input and authorization.
3. Service deduplicates using `Idempotency-Key`.
4. Service stores payload in a job row and returns `202 Accepted`.
5. Worker later processes the job in the background.
6. Client queries `/api/jobs/{jobId}` for progress or terminal outcome.

This pattern reduces client-facing latency and improves fault tolerance.

## 5. Security architecture

### 5.1 Identity and role model

- Authentication uses JWT bearer tokens.
- Refresh tokens support session continuation and rotation.
- Role checks are enforced in endpoint attributes and service-level logic.

### 5.2 Domain access constraints

Role checks alone are not enough for marks. The service layer enforces scope-based rules, including teacher-to-section assignment constraints before enqueueing or exposing data.

### 5.3 Identity vs enrollment separation

The system separates account identity (`AppUsers`) from academic identity (`Students`). This allows:

- Student records to exist before account onboarding.
- Controlled linking of user accounts to enrollment records.
- Cleaner domain modeling for both admin and student self-service use cases.

## 6. Consistency and reliability model

### 6.1 Idempotency

Mark submission requires a caller-provided `Idempotency-Key`. Duplicate requests with the same key map to the same job record, preventing accidental duplicate mark application under retries.

### 6.2 Retry and dead-letter handling

Background processing uses bounded retries with increasing delay. Repeated failures lead to a dead-letter status rather than infinite retries. Attempt logs provide an audit trail for diagnosis.

### 6.3 Transaction boundaries

Mark updates and ranking recomputation are performed within controlled transaction boundaries in the processor so related state changes remain consistent.

## 7. Observability and diagnostics

Operational visibility is built into the architecture:

- Correlation IDs link logs across middleware and service execution.
- Structured logs capture request and processing events.
- Job status and attempt logs provide asynchronous workflow introspection.

## 8. Deployment and scaling considerations

Current architecture runs the worker in-process with the API host. This is suitable for single-instance or modest deployments. For larger horizontal scale, external queue infrastructure and stronger distributed job-claiming patterns can be introduced while preserving current service contracts.

## 9. Architectural boundaries and extension points

The existing boundaries support incremental evolution:

- Controllers can add endpoints without changing persistence internals.
- Services can absorb richer business rules while preserving API contracts.
- Processing logic can migrate to queue consumers with minimal caller changes.
- Additional background workflows can reuse the job/worker processing approach.

This architecture balances clarity for assignment-scale development with a practical path toward production hardening.
