# Targets

## Target Frameworks

| Language | Target Version | Notes |
|----------|---------------|-------|
| .NET | ASP.NET Core on .NET 10 | Upgrade the ASP.NET MVC app from .NET Framework 4.8 |

## Target Compute Services

| Platform | Use When |
|----------|----------|
| Azure App Service (Linux) | Hosting the upgraded app |

## Target Libraries

| Category | Source | Target | Notes |
|----------|--------|--------|-------|
| Database access | Existing data access | EF Core | Use EF Core for database access |
| Application logging | File-based and `System.Diagnostics` trace logging | `ILogger` | Use for application logging |
