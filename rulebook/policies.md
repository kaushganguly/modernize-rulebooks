# Policies

## Security Requirements

### Secrets Management

- Move connection strings and secrets out of `Web.config` and source files. Use environment variables or Azure App Configuration.
- Do not commit SQL passwords, storage keys, or other secrets in source or `appsettings.json`.

## Guardrails (Hard Boundaries)

### Prohibited Technologies

| Technology | Reason | Approved Alternative |
|-----------|--------|---------------------|
| `TargetFrameworkVersion` left at v4.8 | Prohibited | ASP.NET Core on .NET 10 |
| New `System.Web` dependencies | Prohibited | |
| New file-based or `System.Diagnostics` trace logging | Prohibited | `ILogger` |

### Prohibited Patterns

| Pattern | Reason | Approved Alternative |
|---------|--------|---------------------|
| Raw SQL built by string concatenation | Prohibited | |
| Microservice split of the app | Prohibited | Keep as one web app |

### Required Elements

#### Application

- Add an unauthenticated health endpoint at `/health`.
- Use `ILogger` for application logging.
- Use EF Core for database access.
