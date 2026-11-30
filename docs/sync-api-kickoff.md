# Daily Groove Sync API — Kickoff Brief

## Context
Daily Groove is a .NET 10 local-first fitness tracker (Blazor WASM + MAUI Blazor Hybrid, IndexedDB local storage via JS interop). It needs a backend sync API to Azure SQL.

This work doubles as a public security portfolio, in two GitHub repos:

1. **dailygroove-sync-baseline** — a working but deliberately insecure sync API.
2. **dailygroove-sync-secured** — starts as a copy of repo 1 and is secured stage by stage. Each stage has a risk write-up, an attack, the fix, and proof the attack now fails.

Every exploit is written as an xUnit integration test (`WebApplicationFactory`). In repo 1 the test proves the attack succeeds; in repo 2 the same test is inverted into a permanent regression test that proves it fails.

## Repo 1: baseline sync API

### Stack
- ASP.NET Core minimal API, .NET 10
- EF Core, SQL Server provider (LocalDB or SQL container locally; Azure SQL later)
- `DailyGroove.Sync.Contracts` project for shared DTOs, System.Text.Json source generation (trim-safe for WASM)
- Tests: xUnit v3, NSubstitute, NFluent, `Microsoft.AspNetCore.Mvc.Testing`

### Sync model
- Client-generated GUID IDs on all synced entities (prerequisite: replace any local auto-increment IDs in Daily Groove)
- `POST /sync/push` — batch of created/updated/deleted records
- `GET /sync/pull?since={cursor}` — changes since cursor
- Server-assigned version (`rowversion`) as the pull cursor
- Soft deletes (tombstones) so deletions sync
- Last-write-wins conflict resolution to start

### Deliberate vulnerabilities (realistic, not contrived)
- No authentication; user ID taken from the request body or query
- No ownership checks (any user can read or overwrite another user's data)
- Client can set server-owned fields (owner, version, timestamps) — entities bound directly from requests
- No input validation or request size limits
- No rate limiting
- SQL password in `appsettings.json`
- CORS allows any origin
- Verbose error responses (exception details)

README must state clearly that the repo is deliberately vulnerable and must never be deployed with real data.

### Attack tests to write in repo 1
- Read another user's records by changing the user ID
- Overwrite or delete another user's records
- Push a record setting server-owned fields
- Oversized or malformed payload accepted
- Unlimited request rate accepted
- Cross-origin request from an arbitrary origin succeeds
- Error response leaks internal details

## Repo 2: securing stages

| Stage | Study first | Implement |
|---|---|---|
| 1. Threat model | STRIDE, OWASP API Security Top 10 | Threat model doc for the baseline |
| 2. Authentication | PortSwigger: Authentication, OAuth, JWT | Entra External ID, MSAL with PKCE, JWT validation |
| 3. Object authorization | PortSwigger: Access control | Owner checks on every read/write (OWASP API1) |
| 4. Mass assignment and validation | PortSwigger: API testing | DTOs separate from entities, validation, size limits (OWASP API3) |
| 5. Abuse limits | OWASP API4 | Rate limiting middleware and quotas |
| 6. Secrets | SC-500 identity and secrets modules | Managed identity to Azure SQL, Key Vault |
| 7. Configuration | PortSwigger: CORS | Strict CORS, security headers, safe error handling |
| 8. Infrastructure | SC-500 network and platform modules | Terraform, SQL private endpoint, Defender for Cloud |
| 9. Pipeline | OWASP DevSecOps guidance | GitHub Actions: CodeQL, secret scanning, Dependabot, IaC scanning |
| 10. Monitoring | Basic KQL | App Insights logging that detects the earlier attacks |

Each stage: one branch/PR, a short risk doc in `docs/`, the inverted attack test, the fix.

## Open decisions
- Where `DailyGroove.Sync.Contracts` lives long term (public repo + NuGet package, or copied into the private Daily Groove solution)
- Which Daily Groove entities sync in the first pass

## First steps
1. Create the GitHub repo and solution: API, Contracts, Tests projects.
2. Define the synced entity DTOs and the push/pull contracts.
3. Implement EF Core model and migrations for Azure SQL.
4. Implement push and pull endpoints (insecure by design).
5. Write the happy-path sync tests, then the attack tests.
