# PeopleHub — Phase P0 to P2 starter

Multi-tenant HRMS built as a modular monolith: ASP.NET Core 8, EF Core 8, PostgreSQL 16 with row-level security, React + TypeScript.
This repository implements the first three phases of the *PeopleHub — HRMS Build & Implementation Plan*:

| Plan phase | What is here |
| --- | --- |
| **P0** Platform skeleton | Tenant registry, tenant resolution (subdomain or `X-Tenant` header), PostgreSQL RLS on every tenant table (forced, fail-closed), composite tenant foreign keys, audit log, SQL migrator, CI |
| **P1** Core HRMS (first slice) | Locations, departments, designations, pay groups, employee master with the A5 output-contract fields and India statutory checks, role assignments with scopes, org directory, employee record with role-based field masking (doc section d), HR "exit employee" |
| **P2** Local login | Email **or** employee ID + password, Argon2id, lockout (5 tries / 15 min), rate limits, generic error message, timing equalisation, JWT (RS256, 15 min) + rotating refresh cookie with reuse detection, forced first-login password change, password policy + history, forgot password by SMS/email OTP, admin controls (provision, reset, force reset, enable/disable, unlock, revoke sessions, bulk one-time passwords), login audit |

Not yet built (next phases in the plan): onboarding (P3), import + readiness gate (P4), attendance/leave (P5), payroll (P6), tax declaration (P7), SSO (P8), helpdesk (P9); also admin TOTP, captcha and the breached-password API check.

## What has and has not been verified

- **Database (verified):** migrations, seed and 14 acceptance tests run green on PostgreSQL 16 (`scripts/db-test.sh`): tenant isolation (DA-03), manager cycles (DA-02), output contract (ON-02), statutory formats, exit revokes access (AU-08), append-only login audit (F4), audit log excludes secrets.
- **Web app (verified):** `npm run build` (TypeScript strict) and `npm run lint` pass.
- **.NET code (NOT yet compiled):** it was written in an environment without the .NET SDK or NuGet access. It has been reviewed against the .NET 8 / EF Core 8 APIs, and its raw SQL was run against the real schema, but expect to fix small compile errors on the first `dotnet build`. The CI workflow (`.github/workflows/ci.yml`) builds and tests it on every push.

## Run it locally

Prerequisites: Docker, .NET 8 SDK, Node 22.

```bash
docker compose up -d --build        # PostgreSQL 16 + API on :5080 (API applies migrations on start)
./scripts/dev-seed.sh                # two demo companies: acme, globex
cd web && npm install && npm run dev # http://localhost:5173
```

Or run the API from your IDE: start only the database (`docker compose up -d db`), then run `src/PeopleHub.Api` (uses `appsettings.Development.json`). Swagger is at http://localhost:5080/swagger (send header `X-Tenant: acme`).

### Demo accounts — company code `acme`, password `PeopleHub#Dev2026`

| Sign in as | Shows |
| --- | --- |
| `priya.nair@acme.in` | HR Admin + IT Admin (break-glass): sees personal data, PAN/bank masked; can exit employees and reset passwords |
| `kavya.iyer@acme.in` | Payroll Admin for the *Salaried* pay group: sees full PAN/bank for that pay group only |
| `rahul.verma@acme.in` | Manager of Anita and Suresh: sees employment details of reports, no personal data |
| `anita.rao@acme.in` | Employee: own record in full (bank masked), directory for others |
| `ACM104` | Blue-collar worker with no email: signs in with employee ID, must set a new password first |

Company `globex` has `meera.shah@globex.in`, whose employee code is also `ACM001`: codes are unique per company, not globally.

## Layout

```
db/
  bootstrap.sql            roles: peoplehub_owner (migrations) and peoplehub_app (runtime, RLS applies)
  migrations/              0001 platform · 0002 core HR · 0003 auth · 0004 RLS  (embedded in the API)
  seed/dev_seed.sql        demo data, dev only
  tests/                   database acceptance tests (run as peoplehub_app)
src/
  PeopleHub.Api/           host: pipeline, error mapping, migrator on startup
  PeopleHub.SharedKernel/  tenancy, RLS connection interceptor, SQL migrator
  Modules/CoreHr/          employee master, org, permissions  (+ .Contracts used by other modules)
  Modules/Auth/            local login, tokens, admin controls
tests/PeopleHub.Tests/     unit tests: Argon2 hashing (incl. cross-library hash), policy, masking
web/                       React + TypeScript (Vite)
```

## How tenant isolation works

1. `TenantResolutionMiddleware` maps `acme.peoplehub.in` (or `X-Tenant: acme`) to a tenant before authentication.
2. `TenantClaimGuardMiddleware` rejects a token whose `tid` claim is for a different tenant, and records the signed-in employee as the audit actor.
3. `TenantConnectionInterceptor` runs `set_config('app.tenant_id', …)` and `set_config('app.actor_id', …)` every time EF Core opens a connection. Npgsql resets pooled connections, so nothing leaks between requests.
4. Every tenant table has a forced RLS policy `tenant_id = platform.current_tenant_id()`. With no tenant set, queries return nothing. The API connects as `peoplehub_app`, which neither owns the tables nor bypasses RLS.
5. EF Core global query filters are a second layer, and composite foreign keys `(tenant_id, id)` stop cross-tenant references even if application code is wrong.

The migrator refuses to start the API if any tenant table is missing forced RLS (`platform.tables_missing_rls`).

## Deviations from the plan, and why

- **SQL migrations instead of EF Core code-first migrations.** RLS policies, triggers and grants can't be expressed in the EF model, and the security of the system depends on them. EF Core is still used for all queries.
- **Custom credential store instead of ASP.NET Core Identity's `UserManager`.** Identity puts a global unique index on the user name, but PeopleHub needs identifiers unique *per company* (two companies can both have `EMP001`), plus Argon2id and a lockout/audit flow written exactly to spec F. The JWT bearer, authorization policies and rate limiter are standard ASP.NET Core.
- **Exit → access revoked is enforced by a database trigger,** so it happens in the same transaction as the status change regardless of which code path made it.

## Production notes (Azure)

- Azure Database for PostgreSQL Flexible Server: allow-list the `citext` extension; run `db/bootstrap.sql` as the admin; store both connection strings and `Auth:SigningKeyPem` in Key Vault.
- Run migrations from the deployment pipeline (or one instance) with the owner connection; set `Database:MigrateOnStartup=false` on the scaled-out app.
- Configure forwarded headers for Front Door so rate limiting and the login audit see real client IPs.
- Replace `LoggingSecurityMessenger` with Azure Communication Services or a DLT-registered SMS gateway; it currently **logs OTP codes** (dev only).
