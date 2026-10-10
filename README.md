# SSO System Overview

This page gives the big picture of the IT Elective SSO system: what it is for, what it is made of, and how the pieces fit together. For setup and a step-by-step tutorial, see the [main README](../README.md). For the token contents, see [JWT-CLAIMS.md](../JWT-CLAIMS.md).

---

## 1. What the system does

The system is a **single sign-on (SSO) gateway**. Instead of every application keeping its own user accounts and passwords, applications hand the sign-in step to one central gateway.

- Users have **one account** and one password, kept at the gateway.
- A **client app** (a "tenant app") sends the user to the gateway to sign in.
- The gateway checks the credentials and sends the user back to the app with a **signed token** that says who they are and what groups they belong to.
- **Admins** manage users, apps and groups, and review an audit trail, from a web console at `/Admin`.

---

## 2. The main parts

| Part | Folder | Role |
| --- | --- | --- |
| **Gateway** | `Gateway/` | The ASP.NET Core website: client login, admin console, token issuing |
| **Data** | `Data/` | EF Core database context (`SsoDbContext`), seed data, SQLite file |
| **Models** | `Models/` | Shared entities and rules (users, apps, groups, audit logs) |
| **Mock Client** | `MockClient/` | A small example client app that signs in through the gateway |
| **Tests** | `Tests/` | Unit tests and a full end-to-end sign-in test |

Technology: .NET 10, ASP.NET Core MVC with Razor views, ASP.NET Core Identity, Entity Framework Core, SQLite, JWT (HS256).

---

## 3. Architecture

```mermaid
flowchart LR
    subgraph Browser
        U[User]
        AD[Admin]
    end

    subgraph Gateway["SSO Gateway"]
        AUTH["/Auth/Login<br/>client sign-in"]
        ACC["/Account/Login<br/>admin sign-in"]
        CON["/Admin console<br/>users, apps, groups, audit"]
        REG[App registry]
        JWT[Token service]
        RL[Rate limiter]
        AUD[Audit service]
    end

    DB[(SQLite database)]
    APP["Tenant app<br/>e.g. MockClient"]

    U -->|1. Login with SSO| APP
    APP -->|2. redirect with returnUrl| AUTH
    AUTH --> REG
    AUTH --> RL
    AUTH --> JWT
    AUTH --> AUD
    AUTH -->|3. redirect with ?token=| APP
    AD --> ACC --> CON
    CON --> DB
    REG --> DB
    AUD --> DB
```

The gateway has **two separate entry points**:

| | Client sign-in | Admin sign-in |
| --- | --- | --- |
| Address | `/Auth/Login?returnUrl=...` | `/Account/Login` |
| For | Users of tenant apps | Administrators |
| Result | A JWT sent to the app. **No** session is kept at the gateway | A cookie session at the gateway |

---

## 4. Core concepts

**User.** A person with an account (email + password). A user can be active or inactive; inactive users cannot sign in. Admins hold the `Admin` role.

**Tenant app.** An external application registered with the gateway under **Admin > Apps**. Each has a unique name, a **return URL** (its callback address), and an enabled/disabled switch. Only enabled apps can receive tokens, and only at their registered return URL.

**Group.** A role that exists inside **one** app, stored as `[AppName]-[GroupName]` (for example `Mock Client-Editors`).

**Power level.** A number from 0 to 100 attached to a group. **0 is the highest power.** The gateway only carries the number; each app decides what it means.

**Membership.** Links a user to a group. A user can be in many groups across many apps.

**Token.** A signed JWT the gateway issues after a successful sign-in. It holds the user's id and email, the app it was issued for, and the user's groups and levels **in that app only**.

**Audit log.** A record of logins (successful and failed), blocked redirects and admin actions.

### Data relationships

```
ApplicationUser ──< UserGroup >── Group >── TenantApp
                                              │
AuditLog ─── (optional links to user and app) ┘
```

Deleting an app deletes its groups and their memberships. Audit entries are kept.

---

## 5. How a sign-in works (summary)

1. The user clicks **Login with SSO** in a tenant app.
2. The app redirects to `/Auth/Login?returnUrl=<its callback>` on the gateway.
3. The gateway checks that `returnUrl` matches an **enabled, registered app**. If not, it shows an error and stops.
4. The user enters email and password. The gateway re-checks the `returnUrl`, validates the input, applies the rate limit and verifies the password.
5. The gateway looks up the user's groups **for that app**, builds and signs a JWT, and redirects to `<callback>?token=<jwt>`.
6. The app verifies the token (signature, issuer, audience, expiry, and that `tenant_app` is its own name) and signs the user in locally.
7. When the token expires, the app sends the user through the gateway again. There are no refresh tokens.

---

## 6. Admin console

Available at `/Admin` to users in the `Admin` role.

| Area | Address | Purpose |
| --- | --- | --- |
| Dashboard | `/Admin` | Totals for users, active users, apps and groups |
| Users | `/Admin/Users` | Create, list, activate/deactivate, soft-delete, reset password |
| Apps | `/Admin/TenantApps` | Register, edit, enable/disable, delete tenant apps |
| Groups | `/Admin/Groups` | Create and edit groups and power levels; assign users |
| Audit logs | `/Admin/AuditLogs` | Browse the audit trail with date filters |

Destructive actions (delete app, delete user, reset password) ask for confirmation first.

---

## 7. Security design

| Concern | How it is handled |
| --- | --- |
| **Open redirects** | A `returnUrl` is only accepted if it matches an enabled app's scheme, host, port and path. It must have no embedded credentials, no `#fragment` and no `token=` parameter. It is checked on the GET **and** again on the POST |
| **Forged tokens** | Tokens are signed with HS256 using a secret of at least 32 bytes. Apps verify signature, issuer, audience and expiry |
| **Token used in the wrong app** | The `tenant_app` claim names the intended app. Each app accepts only its own name |
| **Account discovery** | Wrong email and wrong password give the same message. "Account Suspended" is only shown if the password was correct |
| **Password guessing** | A sliding-window rate limiter (5 failures per email + IP, 20 per IP, per 15 minutes) |
| **Weak passwords** | ASP.NET Core Identity's default policy: 6+ characters with uppercase, lowercase, digit and symbol |
| **Token leakage** | Redirect and callback responses send `Cache-Control: no-store` and `Referrer-Policy: no-referrer` |
| **Cross-site form attacks** | Anti-forgery tokens on all form posts |
| **Cross-origin calls** | CORS allows only origins of enabled apps, `GET`/`POST` only, no credentials |
| **Inactive users** | Blocked at sign-in by a custom sign-in manager |
| **Traceability** | Logins, blocked redirects and admin changes go to the audit log. Passwords and tokens are never logged |

Known limits: the rate limiter is in memory (resets on restart, not shared between servers), and tokens cannot be revoked before they expire.

---

## 8. Configuration at a glance

Set in `Gateway/appsettings.json`:

| Setting | Purpose |
| --- | --- |
| `ConnectionStrings:DefaultConnection` | Where the SQLite database file lives |
| `AdminSeed` | Email and password of the first admin, created on first run |
| `SampleApp:ReturnUrl` | Callback for the seeded "Sample App" |
| `JwtSettings` | `Issuer`, `Audience`, `SecretKey`, `ExpiryHours` |
| `LoginRateLimit` | Attempts and window for the rate limiter |

A tenant app must use the **same** `Issuer`, `Audience` and `SecretKey` as the gateway to verify tokens.

---

## 9. Where to look in the code

| If you want to understand... | Look at |
| --- | --- |
| The client sign-in flow | `Gateway/Controllers/AuthController.cs` |
| Which return URLs are allowed | `Gateway/Services/ExternalAppRegistry.cs` |
| Token creation | `Gateway/Services/JwtTokenService.cs` |
| Failed-login throttling | `Gateway/Services/LoginRateLimiter.cs` |
| Admin sign-in | `Gateway/Controllers/AccountController.cs` |
| App registration | `Gateway/Controllers/TenantAppsController.cs` |
| Groups and memberships | `Gateway/Areas/Admin/Controllers/GroupsController.cs`, `UserGroupsController.cs` |
| Group naming and level rules | `Models/GroupRules.cs` |
| Audit logging | `Gateway/Services/AuditService.cs` |
| First-run admin and sample app | `Data/SeedData.cs` |
| How a client verifies tokens | `MockClient/TokenRules.cs`, `MockClient/CallbackHandler.cs` |
| The whole flow under test | `Tests/Integration.Tests/FullSsoFlowTests.cs` |

---

## 10. Glossary

| Term | Meaning |
| --- | --- |
| SSO | Single sign-on: sign in once at a central place, use many apps |
| Gateway | This system: the central sign-in service |
| Tenant app / client app | An application that uses the gateway to sign users in |
| Return URL | The registered callback address the gateway sends users back to |
| JWT | JSON Web Token: a signed token carrying claims about the user |
| Claim | One fact inside a token (for example `email` or `groups`) |
| Power level | Number on a group; 0 is the most powerful |
| Soft delete | Deactivating an account instead of removing its record |
