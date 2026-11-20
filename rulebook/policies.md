# Policies

Enforceable standards and hard boundaries for .NET and Java modernization. Every policy here is validatable against generated artifacts.

---

## Naming & Metadata Standards

**Pattern:** Name resources `{env}-{app}-{service}-{resourcetype}`
Example: `dev-contoso-web-app`

| Segment | Values |
|---|---|
| `{env}` | `dev`, `stg`, `prod` |
| `{app}` | Workload identifier |
| `{service}` | Component name (`api`, `web`) |
| `{resourcetype}` | CAF abbreviation (`rg`, `app`, `kv`) |

**Required tags** on every resource: `environment`, `owner`, `cost-center`, `workload`, `migration-wave`.

---

## Security Requirements

**Identity:** Use Managed Identity and `DefaultAzureCredential` for Azure access. Use a system-assigned managed identity and Azure RBAC. Managed Identity required for all service-to-service auth. Credentials, passwords, and connection secrets must not be committed to source control. Connection strings with embedded keys (`AccountKey=`, `SharedAccessKey=`) are prohibited. Service principal secrets permitted only for CI/CD with 90-day rotation.

**Secrets:** Store secrets in Azure Key Vault. No secrets in source, config files, or env vars. Key Vault access via RBAC (Secrets User / Crypto User); Key Vault access policies and shared keys must not be used.

**Network:** Use HTTPS and TLS 1.2 or higher. Disable FTP. Keep Blob containers private. A public SQL endpoint password and a Service Bus SharedAccessKey must not be used. Private endpoints for all data services. NSGs on every subnet. No public IPs on workloads — route through App Gateway, Front Door, or APIM. TLS 1.0/1.1 prohibited.

**Encryption:** At rest — platform-managed keys default; CMK via Key Vault for confidential/regulated data. In transit — TLS 1.2+ mandatory.

---

## Compliance Requirements

**Baseline:** WAF and CIS Azure Foundations Benchmark.

**Data classification:**

| Level | Applies | Controls |
|---|---|---|
| General | Default | Standard encryption |
| Confidential | PII, financial, health | CMK, audit logging, restricted access |

**Data residency:** Approved regions only (see Guardrails). No cross-region replication without override.

**Audit logging:** Send diagnostic logs to Log Analytics. Diagnostic settings on all data-plane operations. Central Log Analytics workspace. 90-day online retention, 1-year archive.

---

## Guardrails (Hard Boundaries)

### Prohibited Technologies

| Technology | Reason |
|---|---|
| .NET Framework, including 4.8, and .NET below 10 | Target runtime is .NET 10 |
| ASP.NET MVC 5 and System.Web, including HttpPostedFileBase and Server.MapPath | — |
| SQL Server LocalDB | — |
| MSMQ and System.Messaging | — |
| FTP / FTPS | Insecure; use managed storage |
| Basic authentication | Credential exposure |
| Legacy Azure SDKs in the Microsoft.Azure.* (Track 1) family | Deprecated |
| Containers, Container Apps, AKS, and App Service on Windows | — |
| App Service Free, Shared, and Basic plans | — |
| Azure SQL Basic and DTU tiers for new databases | — |
| Service Bus Basic | — |
| App Configuration Free for shared environments | — |
| Log Analytics Free, Standalone, and PerNode SKUs | — |
| Self-signed certs (prod) | Trust chain violation |
| Java < 11 | EOL |
| log4j 1.x | EOL, multiple known vulnerabilities |

### Prohibited Patterns

| Pattern | Reason |
|---|---|
| Hardcoded secrets/credentials | Security violation |
| Connection strings with passwords, AccountKey, or SharedAccessKey | Use Managed Identity |
| Portal-only resources | Provision all infrastructure with Bicep |
| Logging secrets or personal data | Do not log secrets or personal data |
| `SELECT *` | Performance/coupling risk |

### Required Elements

Every generated service code must include:
- `/health` and `/ready` endpoints
- Logs, metrics, and traces emitted with OpenTelemetry and Azure Monitor
- Graceful shutdown (SIGTERM / cancellation token)
- Retry with exponential backoff + jitter for external calls

#### Cloud Resources

- All infrastructure provisioned with Bicep
- Staging deployment slot for zero-downtime production cutover
- Diagnostic logs sent to Log Analytics

#### Approved Azure SKUs

Apply these tiers to every application. Do not select a SKU below the minimum.

| Service | Approved SKU |
|---|---|
| App Service plan | Standard (S1) or Premium v3 (P0v3 or larger) |
| Azure SQL Database | General Purpose; Serverless General Purpose allowed outside production |
| Service Bus | Standard or Premium |
| Storage account | StorageV2; Standard_LRS outside production; Standard_ZRS or Standard_GRS in production; Premium_LRS only when low latency is required |
| Key Vault | Standard; Premium only when HSM keys are required |
| App Configuration | Standard |
| Log Analytics | PerGB2018 |

### Approved Regions

`eastus`, `eastus2`, `westus2` — deploy only in these regions.

---

## Validation & Quality Gates

**Build and test:** Build the application and run its tests after code changes.

**Required scanners:** Container image scanning (Trivy or equivalent), dependency vulnerability scanning (Dependabot or equivalent). Scan dependencies.

**Pipeline gates:** Build, unit tests, code analysis, dependency scan, container scan, staging deployment, smoke tests, production deployment with approval gate. Minimum 80% code coverage.

**Confidence thresholds:** No High or Critical findings in dependency scan before production.

---

## Coding Style Guidelines

General principles:

- `.editorconfig` required; generate from framework conventions if missing
- Descriptive names, no abbreviations unless domain-standard
- Prefer async/non-blocking patterns; 120-char soft line limit
- 4-space indent, LF line endings

### .NET
- Sync-over-async (`Task.Result`, `.GetAwaiter().GetResult()`) — deadlock risk
- `new HttpClient()` — socket exhaustion; use `IHttpClientFactory`
- `Thread.Sleep` in async paths — blocks threadpool; use `Task.Delay`
- Catch-all `catch(Exception)` without rethrow — swallows errors

### Java
- Blocking I/O in reactive pipelines — use `CompletableFuture` or reactive alternatives
- Catch-all `catch(Exception)` without rethrow — swallows errors
