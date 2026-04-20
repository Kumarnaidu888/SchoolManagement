# School Application (School Assessment API)

School Application is an ASP.NET Core Web API for school assessment workflows. It manages academic structure, authentication, teacher-to-section authorization, mark submission, and ranking generation. Data access uses Entity Framework Core with SQL Server.

## Project scope

The API is built around three business areas:

- Academic setup: classes, sections, students, exams, and subjects.
- Access control: login, refresh tokens, and role-based authorization.
- Assessment flow: marks entry, asynchronous mark processing, and ranking snapshots.

## Documentation set

The project keeps only the following documents:

- `README.md` (this file)
- `docs/ARCHITECTURE.md`
- `docs/DESIGN.md`

## Technology stack

- .NET 8 (`net8.0`)
- ASP.NET Core Web API
- Entity Framework Core
- SQL Server / LocalDB
- Serilog for structured logging
- FluentValidation for request validation
- JWT bearer authentication

## Prerequisites

- .NET 8 SDK installed
- SQL Server instance available (LocalDB works for local development)
- Database schema matching the EF model in `SchoolAssessmentContext` (migrations are not included in this repository)

## Configuration

Configure values in `SchoolApplication/appsettings.json` or environment variables.

| Key | Required | Description |
| --- | --- | --- |
| `ConnectionStrings:SchoolAssessment` | Yes | SQL Server connection string |
| `Jwt:SigningKey` | Yes | Symmetric signing key; minimum 32 characters |
| `Jwt:Issuer` | Yes | JWT issuer validation value |
| `Jwt:Audience` | Yes | JWT audience validation value |
| `Jwt:AccessTokenMinutes` | Yes | Access token lifetime |
| `Jwt:RefreshTokenDays` | Yes | Refresh token lifetime |

## Run locally

From repository root:

```bash
cd SchoolApplication
dotnet run
```

Useful checks after startup:

- Health endpoint: `GET /api/health`
- OpenAPI endpoint in Development: `/swagger`

## Security and roles

Protected endpoints require `Authorization: Bearer <access_token>`.

Supported role names:

- `Admin`: full management access
- `Teacher`: assigned-section operations, including marks workflow
- `Student`: self-service endpoints when linked to a student record

Important data model distinction:

- `AppUsers` represents login identities.
- `Students` represents enrollment records.
- `Students.UserId` is optional and links a student to a login account for self-service access.

## Primary API areas

| Area | Route prefix | Purpose |
| --- | --- | --- |
| Health | `/api/health` | Liveness check |
| Auth | `/api/auth` | Login, refresh, logout |
| Me | `/api/me` | Current user profile and student self-service |
| Classes and sections | `/api/classes`, `/api/sections` | Academic structure |
| Students | `/api/students` | Enrollment CRUD and user linking |
| Users and teachers | `/api/users`, `/api/teachers` | Identity and section assignment |
| Exams and subjects | `/api/exams`, `/api/subjects` | Reference data |
| Marks | `/api/marks` | Submit marks and read section marks |
| Jobs | `/api/jobs/{jobId}` | Async mark job status |
| Rankings | `/api/rankings` | Section/class ranking reads |

## Marks submission model

Marks use asynchronous processing by design:

1. Client calls `POST /api/marks/submissions` with `Idempotency-Key`.
2. API validates and creates a `MarkProcessingJob` in `Pending` state.
3. API responds `202 Accepted` with a job identifier.
4. Background worker (`MarkProcessingWorker`) claims pending jobs and applies marks.
5. Worker recomputes affected ranking snapshots in the same processing flow.
6. Client polls `GET /api/jobs/{jobId}` to observe status (`Pending`, `Processing`, `Completed`, or `DeadLetter`).

This model keeps request latency stable, supports safe retries, and provides operational auditability through attempt logs.

## Project structure

- `SchoolApplication/Controllers`: API endpoints and authorization attributes
- `SchoolApplication/Services`: application logic and orchestration
- `SchoolApplication/Services/Processing`: mark job processing logic
- `SchoolApplication/Workers`: hosted background workers
- `SchoolApplication/Models`: EF entities and DbContext
- `SchoolApplication/Middleware`: cross-cutting request pipeline components

## Operational behavior

- Global exception handling returns problem details responses.
- Correlation IDs are attached for request tracing.
- Serilog captures structured request and application logs.

## Notes

This repository intentionally focuses on backend API behavior and persistent domain workflow. Frontend/UI assets are outside its scope.
