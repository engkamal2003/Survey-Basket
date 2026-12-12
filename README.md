# Survey Basket API

REST API for creating, publishing and managing polls, built to practice production-style ASP.NET Core patterns.

**Stack:** ASP.NET Core 7 Web API · EF Core 7 · SQL Server · ASP.NET Core Identity · JWT + refresh tokens · FluentValidation · Mapster · Swagger

## Highlights
- **Result pattern** (`Result` / `Error`) instead of exceptions for expected failures, with domain error definitions (`PollErrors`, `UserErrors`)
- **Validation:** FluentValidation auto-validation for every request contract
- **Mapping:** Mapster with assembly-scanned mapping configurations
- **Auth:** ASP.NET Core Identity, JWT access tokens, refresh tokens with rotation and revocation
- **Persistence:** EF Core entity configurations, auditable entities (created / updated by and on)
- **Clean setup:** service registration grouped in `DependencyInjection.cs`, global usings, `CancellationToken` on every action

## Endpoints
| Method | Endpoint | Description |
|---|---|---|
| POST | `/Auth` | Sign in, returns access + refresh token |
| POST | `/Auth/refresh` | Get a new token pair |
| POST | `/Auth/revoke-refresh-token` | Revoke a refresh token |
| GET | `/api/Polls` | List polls |
| GET | `/api/Polls/{id}` | Get a poll |
| POST | `/api/Polls` | Create a poll |
| PUT | `/api/Polls/{id}` | Update a poll |
| DELETE | `/api/Polls/{id}` | Delete a poll |
| PUT | `/api/Polls/{id}/togglePublish` | Publish / unpublish |

## Project structure
```
SurveyBasket.Api/
  Abstractions/      Result, Error
  Authentication/    JwtProvider, JwtOptions
  Contracts/         Requests, responses, validators
  Controllers/       Auth, Polls
  Entities/          Poll, ApplicationUser, RefreshToken, AuditableEntity
  Errors/            Domain errors
  Mapping/           Mapster configuration
  Persistence/       DbContext, entity configurations
  Services/          AuthService, PollService
```

## Run locally
```bash
cd SurveyBasket.Api
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your SQL Server connection string>"
dotnet user-secrets set "Jwt:Key" "<a random string of 32+ characters>"
dotnet ef database update
dotnet run   # Swagger UI at /swagger
```

## Roadmap
Questions and answers per poll, voting, results analytics, background jobs (Hangfire), rate limiting, health checks, unit tests.

## Author
**Kamal Abu Al-Reesh** · [Portfolio](https://kamal-software.kamalabualreesh221.workers.dev/en/)
