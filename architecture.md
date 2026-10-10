# Architecture

This page shows how the SSO system is built and how data moves through it. For a plain-language introduction, see the [overview](./README.md). For setup and a hands-on walkthrough, see the [main README](../README.md).

---

## 1. System diagram

```mermaid
flowchart TB
    subgraph Clients["Browsers"]
        USER["User"]
        ADMIN["Admin"]
    end

    subgraph Tenant["Tenant apps"]
        MOCK["MockClient<br/>:7200"]
        DEMO["Sample App<br/>/DemoApp, hosted by gateway"]
        OTHER["Other registered apps"]
    end

    subgraph Gateway["Gateway (ASP.NET Core MVC, :7096)"]
        direction TB
        subgraph Controllers
            AUTH["AuthController<br/>/Auth/Login"]
            ACC["AccountController<br/>/Account/Login"]
            TAC["TenantAppsController<br/>/Admin/TenantApps"]
            USR["UsersController<br/>/Admin/Users"]
            GRP["GroupsController<br/>UserGroupsController"]
            AUDC["AuditController<br/>/Admin/AuditLogs"]
            DASH["DashboardController<br/>/Admin"]
        end
        subgraph Services
            REG["ExternalAppRegistry<br/>approves return URLs"]
            JWT["JwtTokenService<br/>signs tokens (HS256)"]
            RL["LoginRateLimiter<br/>in memory"]
            AUDS["AuditService"]
            SIM["ActiveUserSignInManager<br/>blocks inactive users"]
        end
        IDN["ASP.NET Core Identity<br/>users, roles, password hashing"]
        CORS["CORS policy<br/>origins of enabled apps"]
    end

    DB[("SQLite<br/>Data/ssodatabase.db")]

    USER --> MOCK
    USER --> DEMO
    USER --> OTHER
    MOCK -- "redirect with returnUrl" --> AUTH
    DEMO -- "redirect with returnUrl" --> AUTH
    OTHER -- "redirect with returnUrl" --> AUTH
    AUTH -- "302 with ?token=" --> MOCK

    ADMIN --> ACC
    ACC --> DASH
    ADMIN --> TAC
    ADMIN --> USR
    ADMIN --> GRP
    ADMIN --> AUDC

    AUTH --> REG
    AUTH --> RL
    AUTH --> SIM
    AUTH --> JWT
    AUTH --> AUDS
    TAC --> AUDS
    USR --> IDN
    GRP --> AUDS
    ACC --> IDN
    SIM --> IDN

    REG --> DB
    IDN --> DB
    AUDS --> DB
    TAC --> DB
    GRP --> DB
    CORS --> REG
```

### Layers

| Layer | Project | Responsibility |
| --- | --- | --- |
| Presentation | `Gateway/Views`, `Gateway/Areas/Admin/Views`, `wwwroot` | Razor pages, CSS, small JavaScript files for modals and AJAX |
| Controllers | `Gateway/Controllers`, `Gateway/Areas/Admin/Controllers` | Handle requests, validate input, call services |
| Services | `Gateway/Services` | App registry, token creation, rate limiting, auditing, sign-in rules |
| Data access | `Data` | `SsoDbContext` (EF Core + Identity), seeding |
| Domain | `Models` | Entities and shared rules such as `GroupRules` |
| Storage | SQLite file | All persistent data |

The `MockClient` is a separate application. It shares no code with the gateway; it only shares configuration values (`Issuer`, `Audience`, `SecretKey`).

---

## 2. Components and what they depend on

| Component | Depends on | Notes |
| --- | --- | --- |
| `AuthController` | `SignInManager`, `UserManager`, `SsoDbContext`, `IExternalAppRegistry`, `IJwtTokenService`, `ILoginRateLimiter`, `IAuditService` | Client sign-in. Creates **no** cookie session |
| `AccountController` | `SignInManager`, `UserManager`, `IAuditService` | Admin sign-in with a cookie |
| `DbExternalAppRegistry` | `SsoDbContext` (via a new scope on every read) | Singleton. Always reflects the current `TenantApps` table, so changes apply immediately |
| `JwtTokenService` | `JwtSettings`, `TimeProvider` | Singleton. Fails at startup if the key is under 32 bytes |
| `LoginRateLimiter` | `LoginRateLimitSettings`, `TimeProvider` | Singleton. Sliding window, in memory |
| `AuditService` | `SsoDbContext` | Scoped. Writes `AuditLogs` rows |
| `ActiveUserSignInManager` | Identity | Returns "not allowed" for inactive users |
| CORS policy | `IExternalAppRegistry` | Allows only origins of enabled apps |

### Startup sequence (`Program.cs`)

1. Register services: MVC, Identity (unique email required), EF Core with SQLite, the services above, and the CORS policy.
2. Build the app and **check the JWT key length**. Fail immediately if it is under 32 bytes.
3. Create the database if it doesn't exist (`EnsureCreated`).
4. Seed the admin account and role (`SeedAdminAsync`), then the sample app (`SeedSampleAppAsync`). Both do nothing if the data already exists.
5. Build the pipeline: HTTPS redirect, routing, CORS, authentication, authorization, static assets.
6. Map routes: `{area}/{controller}/{action}` for the admin area, and `{controller=Home}/{action=Index}/{id?}` for the rest.

---

## 3. Data model

```mermaid
erDiagram
    ApplicationUser ||--o{ UserGroup : "belongs to"
    Group ||--o{ UserGroup : "has members"
    TenantApp ||--o{ Group : "owns"
    ApplicationUser |o--o{ AuditLog : "performed / subject"
    TenantApp |o--o{ AuditLog : "related to"

    ApplicationUser {
        string Id PK
        string Email
        bool IsActive
        datetime CreatedAt
        datetime LastLoginAt
    }
    TenantApp {
        int Id PK
        string Name "unique, max 100"
        string ReturnUrl "max 500"
        bool IsEnabled
        datetime CreatedAt
    }
    Group {
        int Id PK
        int TenantAppId FK
        string Name "AppName-GroupName"
        int PowerLevel "0 to 100, 0 is highest"
    }
    UserGroup {
        string UserId PK
        int GroupId PK
    }
    AuditLog {
        int Id PK
        string Action
        string Details
        string Email
        string Reason
        string IpAddress
        datetime Timestamp
    }
```

Delete behaviour:

| When this is deleted | This happens |
| --- | --- |
| A tenant app | Its groups are deleted, and so are their memberships |
| A group | Its memberships are deleted |
| A user | Memberships are deleted; audit rows keep their text but lose the user link |
| (User "delete" in the console) | Soft delete only: the account is set inactive |

Identity adds its own tables (roles, claims, logins, tokens) to the same database.

---

## 4. Flow: client sign-in (happy path)

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant A as Tenant app
    participant G as AuthController
    participant R as App registry
    participant L as Rate limiter
    participant I as Identity
    participant D as Database
    participant J as Token service

    B->>A: Click "Login with SSO"
    A-->>B: 302 to gateway /Auth/Login?returnUrl=callback
    B->>G: GET /Auth/Login?returnUrl=callback
    G->>R: TryResolve(returnUrl)
    R->>D: Read TenantApps
    R-->>G: Approved target (app name + URL)
    G-->>B: Login form, "Sign in to App name"

    B->>G: POST email, password, returnUrl, anti-forgery token
    G->>R: TryResolve(returnUrl) again
    R-->>G: Approved
    G->>G: Validate model (email format, required fields)
    G->>L: Check(ip, email)
    L-->>G: Not blocked
    G->>I: Find user by email
    I-->>G: User (active)
    G->>I: Check password (no lockout, no cookie)
    I-->>G: Succeeded
    G->>D: Read this user's groups for this app
    G->>D: Update LastLoginAt, write LoginSuccess audit row
    G->>J: CreateToken(user, app, groups, levels)
    J-->>G: Signed JWT
    G-->>B: 302 to callback?token=JWT (no-store, no-referrer)
    B->>A: GET /callback?token=JWT
    A->>A: Verify signature, issuer, audience, expiry, tenant_app
    A-->>B: Signed-in page
```

### Decision points inside `AuthController`

```mermaid
flowchart TD
    S([POST /Auth/Login]) --> RU{returnUrl approved?}
    RU -- No --> BLK["Audit LoginBlocked<br/>400 'can't send you back'"]
    RU -- Yes --> MV{Model valid?<br/>email format, fields present}
    MV -- No --> FORM1[Redisplay form with errors]
    MV -- Yes --> RLC{Rate limited?}
    RLC -- Yes --> R429["Audit 'Rate limited'<br/>429 + Retry-After"]
    RLC -- No --> FU{User exists?}
    FU -- No --> F1["Record failure<br/>'Invalid email or password.'"]
    FU -- Yes --> ACT{User active?}
    ACT -- No --> PW0{Password correct?}
    PW0 -- Yes --> F2["Record failure<br/>'Account Suspended'"]
    PW0 -- No --> F1
    ACT -- Yes --> PW{Password correct?}
    PW -- No --> F1
    PW -- Yes --> OK["Load groups for this app<br/>Update LastLoginAt<br/>Audit LoginSuccess<br/>Create JWT"]
    OK --> RED(["302 to callback?token=JWT"])
```

"Record failure" means: add a failure to the rate limiter, write a `LoginFailed` audit row with the reason, and redisplay the form with the message.

---

## 5. Flow: return URL approval

`ExternalAppRegistry.TryResolve` runs these checks in order. The first failure rejects the URL.

```mermaid
flowchart TD
    A[returnUrl] --> B{Absolute http or https URL?}
    B -- No --> X[Rejected]
    B -- Yes --> C{No user:pass@ and no #fragment?}
    C -- No --> X
    C -- Yes --> D{No token= in query?}
    D -- No --> X
    D -- Yes --> E{Matches an ENABLED app<br/>same scheme + host + port<br/>and same path?}
    E -- No --> X
    E -- Yes --> OK["Approved<br/>redirect URL rebuilt from the parsed address"]
```

Because the redirect address is **rebuilt** from the parsed URL, the address the gateway redirects to is exactly the address it validated.

---

## 6. Flow: token verification in a tenant app

```mermaid
flowchart TD
    T[Token arrives at /callback or Authorization header] --> P{Token present?}
    P -- No --> E1["400 / 401 missing_token"]
    P -- Yes --> V{Signature, issuer, audience valid?}
    V -- No --> E2["401 invalid_token"]
    V -- Yes --> X{Not expired?<br/>30 s clock skew}
    X -- No --> E3["401 token_expired<br/>+ link back to gateway login"]
    X -- Yes --> N{tenant_app equals this app's name?}
    N -- No --> E4["403 wrong_app"]
    N -- Yes --> OK["Accept: read sub, email, groups, levels"]
```

Token contents are described in [JWT-CLAIMS.md](../JWT-CLAIMS.md).

---

## 7. Flow: admin sign-in and console access

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant C as AccountController
    participant I as Identity
    participant D as Database
    participant P as Admin controller

    B->>C: POST /Account/Login (email, password, rememberMe)
    C->>I: Find user by email
    alt user inactive
        C->>D: Audit LoginFailed (Account inactive)
        C-->>B: "Account Suspended"
    else
        C->>I: PasswordSignInAsync
        alt success
            C->>D: Update LastLoginAt, audit LoginSuccess
            C-->>B: Set auth cookie, redirect to /Admin (or local returnUrl)
        else failure
            C->>D: Audit LoginFailed (reason)
            C-->>B: Error message
        end
    end
    B->>P: GET /Admin/... (cookie)
    alt has Admin role
        P-->>B: Page
    else signed in without Admin role
        P-->>B: Access Denied
    else not signed in
        P-->>B: Redirect to /Account/Login
    end
```

The admin cookie and the client JWT are unrelated. Signing in at `/Auth/Login` never creates a gateway session.

---

## 8. Flow: registering an app and using it

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    participant G as Gateway admin
    participant D as Database
    participant App as New tenant app
    actor User

    Admin->>G: Admin > Apps > Create (name, return URL)
    G->>G: Validate name and URL, check duplicates
    G->>D: Insert TenantApp (enabled)
    G->>D: Audit TenantAppCreated
    Admin->>G: Admin > Groups > Create (app, name, level)
    G->>D: Insert Group "AppName-GroupName"
    Admin->>G: User details > add to group
    G->>D: Insert UserGroup
    G->>D: Audit AssignGroup
    User->>App: Login with SSO
    App-->>User: Redirect to gateway
    Note over G,D: Registry reads TenantApps on every request,<br/>so the new app works immediately
    User->>G: Sign in
    G-->>User: Redirect to app with token (groups and levels included)
```

Disabling or deleting the app has the same immediate effect in the other direction: the next sign-in attempt for that app is rejected at the first checkpoint, and its origin loses CORS access.

---

## 9. Request pipeline

Order of middleware in the gateway:

```
HTTPS redirect → Routing → CORS → Authentication → Authorization → Static assets / Controllers
```

(Outside Development, an exception handler and HSTS are added first.)

Routes:

| Pattern | Used for |
| --- | --- |
| `Auth/Login` (attribute route) | Client sign-in |
| `Account/...` (attribute route) | Admin sign-in, logout, access denied |
| `Admin/Users`, `Admin/AuditLogs`, `Admin/Users/{userId}/Groups` (attribute routes) | Users, audit logs, group membership |
| `{area}/{controller}/{action}/{id?}` | Admin area: Dashboard, TenantApps, Groups |
| `{controller=Home}/{action=Index}/{id?}` | Home, DemoApp, Apps (redirect) |

---

## 10. Design decisions

| Decision | Reason |
| --- | --- |
| JWT in the redirect URL, no gateway session on client sign-in | Keeps the gateway stateless for client apps and the flow simple to follow |
| One shared issuer, audience and key, plus a `tenant_app` claim | Simple configuration; apps still reject tokens meant for others by checking the claim |
| App registry reads the database on every call | Admin changes apply instantly without a restart |
| Return URL validated twice | The hidden form field can be edited by the user |
| Groups scoped per app and named `[App]-[Group]` | A token never reveals a user's groups in other apps |
| Power level as a number, meaning defined by each app | The gateway stays generic |
| Custom rate limiter, lockout off in the client path | Throttling by email + IP and by IP, without letting an attacker lock a real user out |
| Soft delete for users | Keeps history and audit references intact |
| Audit service called from every controller | One consistent trail of logins and admin changes |

---

## 11. Limitations

- The rate limiter is in memory: it resets on restart and isn't shared across multiple servers.
- Tokens cannot be revoked before they expire, and there are no refresh tokens.
- HS256 uses one shared secret, so every app that verifies tokens holds the key that could also sign them. An asymmetric algorithm (RS256) would avoid that.
- The database is created with `EnsureCreated`, so schema changes need the database file to be recreated.
- `Gateway/Areas/Admin/Controllers/UsersController.cs` holds an in-memory, unfinished copy of user management (marked TODO). The database-backed `Gateway/Controllers/UsersController.cs` is the one that is meant to be used.
