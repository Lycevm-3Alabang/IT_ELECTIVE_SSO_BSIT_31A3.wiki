# Integration Guide: ASP.NET Core MVC Client

This guide shows how to connect an **ASP.NET Core MVC** web app to the SSO gateway, with complete code.

The idea:

1. Your app sends the user to the gateway to sign in.
2. The gateway sends the user back to your **callback** with a signed JWT in `?token=`.
3. Your app **verifies** the JWT, then creates its **own cookie session** (`CookieAuthenticationDefaults.AuthenticationScheme`) from the token's claims.
4. From then on your app uses normal ASP.NET Core cookie authentication (`[Authorize]`, roles, policies). The token is not needed again until the session ends.

Related pages: [overview](./README.md) · [architecture](./architecture.md) · [JWT claims](./jwt-claims.md) · [error codes](./error-codes.md)

> The code below follows the gateway's behaviour as implemented in this repository. It has not been compiled or run as a separate project, so build it once and fix any small typos or version differences in your setup.

---

## 1. Flow diagram

### 1.1 Sign-in

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant M as MVC client
    participant G as SSO gateway

    B->>M: GET /Dashboard (not signed in)
    M-->>B: 302 to /Account/SsoLogin?ReturnUrl=/Dashboard
    B->>M: GET /Account/SsoLogin
    M->>M: Create random "state", store state + local returnUrl in short-lived cookies
    M-->>B: 302 to gateway /Auth/Login?returnUrl=<callback>?state=<state>
    B->>G: GET /Auth/Login?returnUrl=...
    G->>G: Is the callback address registered and enabled?
    G-->>B: Login form: "Sign in to MVC Client"
    B->>G: POST email + password
    G->>G: Validate, rate limit, check password, load this app's groups, sign JWT
    G-->>B: 302 to <callback>?state=<state>&token=<JWT>
    B->>M: GET /Account/Callback?state=...&token=...
    M->>M: 1. state matches cookie?
    M->>M: 2. Verify signature, issuer, audience, expiry
    M->>M: 3. tenant_app equals this app's name?
    M->>M: 4. Build ClaimsPrincipal from claims
    M-->>B: Set auth cookie, 302 to /Dashboard (token no longer in the URL)
    B->>M: GET /Dashboard (cookie)
    M-->>B: Dashboard page showing claims
```

### 1.2 Decisions inside the callback

```mermaid
flowchart TD
    A["GET /Account/Callback"] --> B{token present?}
    B -- No --> E1["400 'No sign-in token'"]
    B -- Yes --> C{state matches cookie?}
    C -- No --> E2["400 'Sign-in could not be confirmed'"]
    C -- Yes --> D{Signature, issuer, audience valid?}
    D -- No --> E3["401 'Token rejected'"]
    D -- Yes --> F{Expired?}
    F -- Yes --> E4["401 'Sign-in expired' + Login button"]
    F -- No --> G{tenant_app is this app?}
    G -- No --> E5["403 'Wrong app'"]
    G -- Yes --> H["SignInAsync (cookie), expires with the token"]
    H --> I["Redirect to local returnUrl or /Dashboard"]
```

### 1.3 Logout

```mermaid
sequenceDiagram
    participant B as Browser
    participant M as MVC client
    B->>M: POST /Account/Logout (anti-forgery token)
    M->>M: SignOutAsync (delete auth cookie)
    M-->>B: 302 to /
    Note over B,M: The gateway keeps no session for client sign-ins,<br/>so there is nothing to sign out of there.<br/>Signing in again asks for the password again.
```

---

## 2. Before you start

### 2.1 Register the app in the gateway

1. Sign in to the gateway as admin (see the main README).
2. **Admin > Apps > Create**.
3. **Name:** `MVC Client` (you will put this same name in `appsettings.json`).
4. **Return URL:** `https://localhost:7300/Account/Callback` (the exact callback address of your app).
5. Optional: **Admin > Groups** to create groups such as `Editors` (level 2) for this app, then assign users to them.

The gateway approves a return URL when the **scheme, host, port and path** match the registered one. A query string such as `?state=...` is allowed and is preserved. The gateway appends `token` to it.

### 2.2 Create the project

```bash
dotnet new mvc -n MvcClient
cd MvcClient
dotnet add package Microsoft.IdentityModel.JsonWebTokens
```

Set the HTTPS address in `Properties/launchSettings.json` (the `https` profile):

```json
"applicationUrl": "https://localhost:7300;http://localhost:5300"
```

### 2.3 Files you will add

```
MvcClient/
├── Program.cs
├── appsettings.json
├── Sso/
│   ├── SsoSettings.cs           settings classes
│   ├── SsoTokenValidator.cs     verifies the gateway JWT
│   └── SsoClaims.cs             builds and reads the claims
├── Controllers/
│   ├── AccountController.cs     SsoLogin, Callback, Logout, AccessDenied
│   ├── DashboardController.cs   reads claims
│   └── HomeController.cs        (from the template)
├── Models/
│   ├── DashboardViewModel.cs
│   └── SignInErrorViewModel.cs
└── Views/
    ├── Account/SignInError.cshtml
    ├── Account/AccessDenied.cshtml
    ├── Dashboard/Index.cshtml
    └── Shared/_Layout.cshtml    (add the login/logout links)
```

---

## 3. `appsettings.json`

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",

  "Sso": {
    "GatewayBaseUrl": "https://localhost:7096",
    "AppName": "MVC Client",
    "CallbackUrl": "https://localhost:7300/Account/Callback"
  },

  "JwtSettings": {
    "Issuer": "SSOGateway",
    "Audience": "SSOClientApps",
    "SecretKey": "Your_Super_Secret_Key_Here_Make_It_Long"
  }
}
```

| Setting | Must match |
| --- | --- |
| `Sso:GatewayBaseUrl` | Where the gateway runs (no trailing slash needed) |
| `Sso:AppName` | The **Name** registered in **Admin > Apps**, exactly (case and spaces). Compared with the `tenant_app` claim |
| `Sso:CallbackUrl` | The **Return URL** registered in Admin > Apps (the `state` query is added at runtime). Setting it explicitly avoids scheme/host/path mismatches |
| `JwtSettings:Issuer` / `Audience` / `SecretKey` | The gateway's `JwtSettings` values, identical. The key must be at least 32 bytes |

> The default `SecretKey` above is the gateway's development value. For anything real, use a long random key and store it with `dotnet user-secrets` or an environment variable, never in source control:
> `dotnet user-secrets set "JwtSettings:SecretKey" "<your key>"`

---

## 4. `Sso/SsoSettings.cs`

```csharp
namespace MvcClient.Sso;

public sealed class SsoSettings
{
    public string GatewayBaseUrl { get; set; } = string.Empty;

    /// <summary>The name this app is registered under in the gateway (Admin > Apps).</summary>
    public string AppName { get; set; } = string.Empty;

    /// <summary>The registered return URL. The gateway sends the user here.</summary>
    public string CallbackUrl { get; set; } = string.Empty;
}

public sealed class JwtSettings
{
    public string Issuer { get; set; } = string.Empty;
    public string Audience { get; set; } = string.Empty;
    public string SecretKey { get; set; } = string.Empty;
}
```

---

## 5. `Sso/SsoTokenValidator.cs`

Checks the signature, issuer, audience and expiry, and that `tenant_app` is this app.

```csharp
using System.Security.Claims;
using System.Text;
using Microsoft.Extensions.Options;
using Microsoft.IdentityModel.JsonWebTokens;
using Microsoft.IdentityModel.Tokens;

namespace MvcClient.Sso;

public enum SsoTokenStatus { Valid, Invalid, Expired, WrongApp }

public sealed record SsoTokenResult(
    SsoTokenStatus Status,
    ClaimsIdentity? Identity = null,
    DateTimeOffset? ExpiresAt = null);

public interface ISsoTokenValidator
{
    Task<SsoTokenResult> ValidateAsync(string token);
}

public sealed class SsoTokenValidator : ISsoTokenValidator
{
    private const int MinimumKeyBytes = 32;

    private readonly SsoSettings _sso;
    private readonly TokenValidationParameters _parameters;
    private readonly JsonWebTokenHandler _handler = new();

    public SsoTokenValidator(IOptions<SsoSettings> sso, IOptions<JwtSettings> jwt)
    {
        _sso = sso.Value;
        var settings = jwt.Value;

        var keyBytes = Encoding.UTF8.GetBytes(settings.SecretKey ?? string.Empty);
        if (keyBytes.Length < MinimumKeyBytes)
        {
            // Fail at startup rather than on the first sign-in.
            throw new InvalidOperationException(
                "JwtSettings:SecretKey must be at least 32 bytes and identical to the gateway's key.");
        }

        _parameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = settings.Issuer,
            ValidateAudience = true,
            ValidAudience = settings.Audience,
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(keyBytes),
            ValidAlgorithms = new[] { SecurityAlgorithms.HmacSha256 }, // the gateway signs with HS256 only
            ValidateLifetime = true,
            ClockSkew = TimeSpan.FromSeconds(30)
        };
    }

    public async Task<SsoTokenResult> ValidateAsync(string token)
    {
        var result = await _handler.ValidateTokenAsync(token, _parameters);

        if (!result.IsValid)
        {
            return new SsoTokenResult(IsExpired(result.Exception) ? SsoTokenStatus.Expired : SsoTokenStatus.Invalid);
        }

        // Every app shares issuer, audience and key, so this claim is what ties a token to THIS app.
        var tenantApp = result.ClaimsIdentity.FindFirst(SsoClaims.TenantApp)?.Value;
        if (!string.Equals(tenantApp, _sso.AppName, StringComparison.Ordinal))
        {
            return new SsoTokenResult(SsoTokenStatus.WrongApp);
        }

        DateTimeOffset? expiresAt = result.SecurityToken is JsonWebToken jwt
            ? new DateTimeOffset(DateTime.SpecifyKind(jwt.ValidTo, DateTimeKind.Utc))
            : null;

        return new SsoTokenResult(SsoTokenStatus.Valid, result.ClaimsIdentity, expiresAt);
    }

    private static bool IsExpired(Exception? failure) => failure switch
    {
        SecurityTokenExpiredException => true,
        AggregateException aggregate => aggregate.InnerExceptions.Any(IsExpired),
        _ => false
    };
}
```

---

## 6. `Sso/SsoClaims.cs`

Copies the gateway's claims into the cookie identity, and reads them back.

```csharp
using System.Globalization;
using System.Security.Claims;
using Microsoft.AspNetCore.Authentication.Cookies;

namespace MvcClient.Sso;

public sealed record GroupMembership(string Group, int Level);

public static class SsoClaims
{
    // Claim names exactly as the gateway writes them in the token.
    public const string TenantApp = "tenant_app";
    public const string Groups = "groups";
    public const string Levels = "levels";

    /// <summary>
    /// Builds the identity stored in this app's cookie from a verified gateway token.
    /// Groups are added twice: as "groups" (paired with "levels") and as roles,
    /// so [Authorize(Roles = "...")] works too.
    /// </summary>
    public static ClaimsIdentity CreateIdentity(ClaimsIdentity fromToken)
    {
        var email = fromToken.FindFirst("email")?.Value ?? string.Empty;

        var identity = new ClaimsIdentity(
            CookieAuthenticationDefaults.AuthenticationScheme,
            nameType: ClaimTypes.Name,
            roleType: ClaimTypes.Role);

        identity.AddClaim(new Claim(ClaimTypes.NameIdentifier, fromToken.FindFirst("sub")?.Value ?? string.Empty));
        identity.AddClaim(new Claim(ClaimTypes.Name, email));
        identity.AddClaim(new Claim(ClaimTypes.Email, email));
        identity.AddClaim(new Claim(TenantApp, fromToken.FindFirst(TenantApp)?.Value ?? string.Empty));

        // Keep the original order: levels[i] belongs to groups[i].
        foreach (var group in fromToken.FindAll(Groups))
        {
            identity.AddClaim(new Claim(Groups, group.Value));
            identity.AddClaim(new Claim(ClaimTypes.Role, group.Value));
        }

        foreach (var level in fromToken.FindAll(Levels))
        {
            identity.AddClaim(new Claim(Levels, level.Value, ClaimValueTypes.Integer32));
        }

        return identity;
    }

    /// <summary>Pairs groups[i] with levels[i].</summary>
    public static IReadOnlyList<GroupMembership> GetMemberships(ClaimsPrincipal user)
    {
        var groups = user.FindAll(Groups).Select(c => c.Value).ToList();
        var levels = user.FindAll(Levels)
            .Select(c => int.Parse(c.Value, CultureInfo.InvariantCulture))
            .ToList();

        return groups.Zip(levels, (group, level) => new GroupMembership(group, level)).ToList();
    }

    /// <summary>
    /// The strongest power the user holds in this app. 0 is the highest power, so lower is stronger.
    /// Returns null when the user has no groups.
    /// </summary>
    public static int? GetBestLevel(ClaimsPrincipal user)
    {
        var memberships = GetMemberships(user);
        return memberships.Count == 0 ? null : memberships.Min(m => m.Level);
    }
}
```

---

## 7. `Program.cs`

Cookie authentication is the app's session. The gateway token is only used once, in the callback.

```csharp
using Microsoft.AspNetCore.Authentication.Cookies;
using MvcClient.Sso;

var builder = WebApplication.CreateBuilder(args);

// Settings from appsettings.json (and user-secrets / environment variables).
builder.Services.Configure<SsoSettings>(builder.Configuration.GetSection("Sso"));
builder.Services.Configure<JwtSettings>(builder.Configuration.GetSection("JwtSettings"));
builder.Services.AddSingleton<ISsoTokenValidator, SsoTokenValidator>();

builder.Services.AddControllersWithViews();

// The app's own session: a cookie created in AccountController.Callback after the gateway token is verified.
builder.Services
    .AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(CookieAuthenticationDefaults.AuthenticationScheme, options =>
    {
        options.Cookie.Name = "MvcClient.Auth";
        options.Cookie.HttpOnly = true;
        options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
        options.Cookie.SameSite = SameSiteMode.Lax;

        // Where [Authorize] sends people who aren't signed in: straight to the gateway flow.
        options.LoginPath = "/Account/SsoLogin";
        options.AccessDeniedPath = "/Account/AccessDenied";

        // The gateway has no refresh tokens, so the session must end when the token would have.
        // The exact expiry is set per sign-in in the callback (AuthenticationProperties.ExpiresUtc).
        // This is only the fallback and matches the gateway's default of 9 hours.
        options.ExpireTimeSpan = TimeSpan.FromHours(9);
        options.SlidingExpiration = false;
    });

builder.Services.AddAuthorizationBuilder()
    // Example policy built on the power level in the token: 0 is the highest power.
    .AddPolicy("Level1OrHigher", policy => policy
        .RequireAuthenticatedUser()
        .RequireAssertion(context =>
            SsoClaims.GetBestLevel(context.User) is int best && best <= 1));

var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Home/Error");
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();

app.UseRouting();

app.UseAuthentication();   // must come before UseAuthorization
app.UseAuthorization();

app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");

app.Run();
```

---

## 8. `Models`

`Models/SignInErrorViewModel.cs`

```csharp
namespace MvcClient.Models;

public sealed record SignInErrorViewModel(string Title, string Message, bool ShowLoginButton);
```

`Models/DashboardViewModel.cs`

```csharp
using MvcClient.Sso;

namespace MvcClient.Models;

public sealed class DashboardViewModel
{
    public string UserId { get; init; } = string.Empty;
    public string Email { get; init; } = string.Empty;
    public string AppName { get; init; } = string.Empty;
    public IReadOnlyList<GroupMembership> Memberships { get; init; } = Array.Empty<GroupMembership>();
    public int? BestLevel { get; init; }
    public DateTimeOffset? SessionExpiresAt { get; init; }
}
```

---

## 9. `Controllers/AccountController.cs`

Contains `SsoLogin`, `Callback` and `Logout` (plus `AccessDenied`).

The `state` value protects against **login CSRF**: someone tricking your browser into finishing a sign-in that **they** started. The gateway preserves the query string of the callback address, so a random `state` sent out with the request comes back unchanged next to the token.

```csharp
using System.Security.Claims;
using System.Security.Cryptography;
using System.Text;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.WebUtilities;
using Microsoft.Extensions.Options;
using MvcClient.Models;
using MvcClient.Sso;

namespace MvcClient.Controllers;

public class AccountController : Controller
{
    private const string StateCookie = "mvcclient.sso_state";
    private const string ReturnCookie = "mvcclient.sso_return";
    private static readonly TimeSpan TempCookieLifetime = TimeSpan.FromMinutes(10);

    private readonly SsoSettings _sso;
    private readonly ISsoTokenValidator _validator;
    private readonly ILogger<AccountController> _logger;

    public AccountController(
        IOptions<SsoSettings> sso,
        ISsoTokenValidator validator,
        ILogger<AccountController> logger)
    {
        _sso = sso.Value;
        _validator = validator;
        _logger = logger;
    }

    // ------------------------------------------------------------------
    // 1. Start sign-in: send the browser to the gateway.
    //    [Authorize] redirects here (CookieAuth LoginPath) with ?ReturnUrl=<page the user wanted>.
    // ------------------------------------------------------------------
    [HttpGet]
    [AllowAnonymous]
    public IActionResult SsoLogin(string? returnUrl = null)
    {
        // Random value that must come back unchanged with the token.
        var state = WebEncoders.Base64UrlEncode(RandomNumberGenerator.GetBytes(32));

        AppendTempCookie(StateCookie, state);

        // Remember where the user was going. Only local addresses are accepted again in Callback.
        if (Url.IsLocalUrl(returnUrl))
        {
            AppendTempCookie(ReturnCookie, returnUrl!);
        }

        // The registered callback address, plus our state. The gateway keeps the query string
        // and adds "token" to it. It only approves addresses that match a registered, enabled app.
        var callback = QueryHelpers.AddQueryString(_sso.CallbackUrl, "state", state);

        var gatewayLogin =
            $"{_sso.GatewayBaseUrl.TrimEnd('/')}/Auth/Login?returnUrl={Uri.EscapeDataString(callback)}";

        return Redirect(gatewayLogin);
    }

    // ------------------------------------------------------------------
    // 2. The gateway sends the user back here: GET /Account/Callback?state=...&token=...
    // ------------------------------------------------------------------
    [HttpGet]
    [AllowAnonymous]
    public async Task<IActionResult> Callback(string? token, string? state)
    {
        // The token is in the URL: keep this response out of caches and Referer headers.
        Response.Headers.CacheControl = "no-store";
        Response.Headers["Referrer-Policy"] = "no-referrer";

        // Read, then always clear, the temporary cookies. A state value works once.
        var expectedState = Request.Cookies[StateCookie];
        var wantedUrl = Request.Cookies[ReturnCookie];
        Response.Cookies.Delete(StateCookie);
        Response.Cookies.Delete(ReturnCookie);

        if (string.IsNullOrWhiteSpace(token))
        {
            return ErrorPage(StatusCodes.Status400BadRequest, "No sign-in token",
                "The gateway did not send a token. Start again.", showLoginButton: true);
        }

        if (!StateMatches(expectedState, state))
        {
            _logger.LogWarning("SSO callback rejected: state missing or different.");
            return ErrorPage(StatusCodes.Status400BadRequest, "Sign-in could not be confirmed",
                "This sign-in was not started from this browser, or it took too long. Start again.",
                showLoginButton: true);
        }

        var result = await _validator.ValidateAsync(token);

        switch (result.Status)
        {
            case SsoTokenStatus.Expired:
                return ErrorPage(StatusCodes.Status401Unauthorized, "Your sign-in has expired",
                    "The token is past its expiry time. Sign in again to get a new one.", showLoginButton: true);

            case SsoTokenStatus.WrongApp:
                _logger.LogWarning("SSO callback rejected: token was issued for a different app.");
                return ErrorPage(StatusCodes.Status403Forbidden, "Wrong app",
                    "This token was issued for a different app.", showLoginButton: false);

            case SsoTokenStatus.Invalid:
                _logger.LogWarning("SSO callback rejected: token could not be verified.");
                return ErrorPage(StatusCodes.Status401Unauthorized, "Sign-in token rejected",
                    "The token could not be verified. Sign in again.", showLoginButton: true);
        }

        // Valid. Turn the gateway claims into this app's cookie session.
        var principal = new ClaimsPrincipal(SsoClaims.CreateIdentity(result.Identity!));

        await HttpContext.SignInAsync(
            CookieAuthenticationDefaults.AuthenticationScheme,
            principal,
            new AuthenticationProperties
            {
                IsPersistent = false,            // session cookie: gone when the browser closes
                ExpiresUtc = result.ExpiresAt,   // never outlive the gateway token
                AllowRefresh = false
            });

        // Redirect so the token disappears from the address bar and browser history.
        var destination = Url.IsLocalUrl(wantedUrl) ? wantedUrl! : Url.Action("Index", "Dashboard")!;
        return LocalRedirect(destination);
    }

    // ------------------------------------------------------------------
    // 3. Sign out of THIS app. POST only, with an anti-forgery token.
    //    The gateway keeps no session for client sign-ins, so there is nothing to sign out there:
    //    signing in again will ask for the password again.
    // ------------------------------------------------------------------
    [HttpPost]
    [ValidateAntiForgeryToken]
    [Authorize]
    public async Task<IActionResult> Logout()
    {
        await HttpContext.SignOutAsync(CookieAuthenticationDefaults.AuthenticationScheme);
        return RedirectToAction("Index", "Home");
    }

    [HttpGet]
    [AllowAnonymous]
    public IActionResult AccessDenied() => View();

    // ------------------------------------------------------------------ helpers

    private void AppendTempCookie(string name, string value) =>
        Response.Cookies.Append(name, value, new CookieOptions
        {
            HttpOnly = true,
            Secure = true,
            SameSite = SameSiteMode.Lax,   // the return trip from the gateway is a top-level GET, which Lax allows
            MaxAge = TempCookieLifetime,
            IsEssential = true
        });

    private static bool StateMatches(string? expected, string? actual)
    {
        if (string.IsNullOrEmpty(expected) || string.IsNullOrEmpty(actual))
        {
            return false;
        }

        // Constant-time comparison.
        return CryptographicOperations.FixedTimeEquals(
            Encoding.UTF8.GetBytes(expected),
            Encoding.UTF8.GetBytes(actual));
    }

    private ViewResult ErrorPage(int statusCode, string title, string message, bool showLoginButton)
    {
        Response.StatusCode = statusCode;
        return View("SignInError", new SignInErrorViewModel(title, message, showLoginButton));
    }
}
```

---

## 10. `Controllers/DashboardController.cs` (reading claims)

```csharp
using System.Security.Claims;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using MvcClient.Models;
using MvcClient.Sso;

namespace MvcClient.Controllers;

// Anyone not signed in is redirected to /Account/SsoLogin (and on to the gateway).
[Authorize]
public class DashboardController : Controller
{
    // Shows everything the gateway put in the token, as it now sits in the cookie.
    public async Task<IActionResult> Index()
    {
        var auth = await HttpContext.AuthenticateAsync(CookieAuthenticationDefaults.AuthenticationScheme);

        var model = new DashboardViewModel
        {
            UserId = User.FindFirstValue(ClaimTypes.NameIdentifier) ?? string.Empty,   // token "sub"
            Email = User.FindFirstValue(ClaimTypes.Email) ?? string.Empty,             // token "email"
            AppName = User.FindFirstValue(SsoClaims.TenantApp) ?? string.Empty,        // token "tenant_app"
            Memberships = SsoClaims.GetMemberships(User),                              // "groups" + "levels", paired
            BestLevel = SsoClaims.GetBestLevel(User),
            SessionExpiresAt = auth.Properties?.ExpiresUtc
        };

        return View(model);
    }

    // By group name (the role claim). The name is stored as "[AppName]-[GroupName]".
    [Authorize(Roles = "MVC Client-Editors")]
    public IActionResult Edit() => Content("You are in the Editors group.");

    // By power level: needs level 1 or lower (0 = highest power). Policy defined in Program.cs.
    [Authorize(Policy = "Level1OrHigher")]
    public IActionResult Manage() => Content("You hold a level 0 or 1 group.");

    // Checking in code instead of with attributes.
    public IActionResult CanPublish()
    {
        var best = SsoClaims.GetBestLevel(User);
        var allowed = best is not null && best <= 2;
        return allowed ? Content("Publishing allowed.") : Forbid();   // Forbid -> AccessDeniedPath
    }
}
```

An empty `groups` array is not an error: the user is known to the gateway but is in no group of your app. Decide whether that means "no access" or "basic access". Here `GetBestLevel` returns `null` and the policy fails.

### `Views/Dashboard/Index.cshtml`

```cshtml
@model MvcClient.Models.DashboardViewModel
@{
    ViewData["Title"] = "Dashboard";
}

<h1>Dashboard</h1>

<dl class="row">
    <dt class="col-sm-3">Email</dt>
    <dd class="col-sm-9">@Model.Email</dd>

    <dt class="col-sm-3">User id (sub)</dt>
    <dd class="col-sm-9"><code>@Model.UserId</code></dd>

    <dt class="col-sm-3">App (tenant_app)</dt>
    <dd class="col-sm-9">@Model.AppName</dd>

    <dt class="col-sm-3">Strongest level</dt>
    <dd class="col-sm-9">@(Model.BestLevel?.ToString() ?? "none (no groups in this app)")</dd>

    <dt class="col-sm-3">Session ends</dt>
    <dd class="col-sm-9">@(Model.SessionExpiresAt?.ToLocalTime().ToString("g") ?? "when the browser closes")</dd>
</dl>

<h2 class="h5">Groups</h2>
@if (Model.Memberships.Count == 0)
{
    <p>You are not in any group of this app.</p>
}
else
{
    <table class="table table-sm w-auto">
        <thead><tr><th>Group</th><th>Level</th></tr></thead>
        <tbody>
        @foreach (var m in Model.Memberships)
        {
            <tr><td>@m.Group</td><td>@m.Level</td></tr>
        }
        </tbody>
    </table>
    <p class="text-muted">Level 0 is the highest power. Higher numbers mean less.</p>
}
```

---

## 11. Remaining views

`Views/Account/SignInError.cshtml`

```cshtml
@model MvcClient.Models.SignInErrorViewModel
@{
    ViewData["Title"] = Model.Title;
}

<div class="alert alert-danger" role="alert">
    <h1 class="h4 alert-heading">@Model.Title</h1>
    <p class="mb-0">@Model.Message</p>
</div>

@if (Model.ShowLoginButton)
{
    <a class="btn btn-primary" asp-controller="Account" asp-action="SsoLogin">Login with SSO</a>
}
```

`Views/Account/AccessDenied.cshtml`

```cshtml
@{
    ViewData["Title"] = "Access denied";
}

<div class="alert alert-warning" role="alert">
    <h1 class="h4 alert-heading">Access denied</h1>
    <p class="mb-0">You are signed in, but your groups don't allow you to open that page.</p>
</div>
```

Login/logout links in `Views/Shared/_Layout.cshtml` (inside the navbar):

```cshtml
@if (User.Identity?.IsAuthenticated == true)
{
    <span class="navbar-text me-3">@User.Identity.Name</span>
    <a class="nav-link" asp-controller="Dashboard" asp-action="Index">Dashboard</a>
    <form asp-controller="Account" asp-action="Logout" method="post" class="d-inline">
        <button type="submit" class="btn btn-outline-secondary btn-sm">Log out</button>
    </form>
}
else
{
    <a class="btn btn-primary btn-sm" asp-controller="Account" asp-action="SsoLogin">Login with SSO</a>
}
```

The form tag helper adds the anti-forgery token that `[ValidateAntiForgeryToken]` on `Logout` expects.

---

## 12. Try it

1. Start the gateway: `cd Gateway && dotnet run --launch-profile https` (https://localhost:7096).
2. Register **MVC Client** with return URL `https://localhost:7300/Account/Callback` (section 2.1). Create a group `Editors` (level 2) for it, create a user, and add them to the group.
3. Start the client: `cd MvcClient && dotnet run --launch-profile https`.
4. Open `https://localhost:7300/Dashboard`. You are sent to the gateway, which shows **Sign in to MVC Client**.
5. Sign in. You land on the dashboard showing your email, `MVC Client-Editors` and level `2`.
6. Try `/Dashboard/Edit` (allowed for Editors), `/Dashboard/Manage` (needs level 0 or 1, so denied for level 2) and **Log out**.

Things to try on purpose:

| Try this | Expected result |
| --- | --- |
| Change `Sso:CallbackUrl` to an address that isn't registered | The gateway shows "We can't send you back to that app" |
| Change `Sso:AppName` to something else | Callback shows **Wrong app** (403) |
| Change `JwtSettings:SecretKey` in the client only | Callback shows **Sign-in token rejected** (401) |
| Open `/Account/Callback?token=abc` directly | **Sign-in could not be confirmed** (no matching state) |
| Disable the app in **Admin > Apps** and sign in again | Gateway refuses the redirect |
| Set `JwtSettings:ExpiryHours` to a tiny value in the gateway | Callback shows **Your sign-in has expired**, and your session cookie ends at the token's expiry |

---

## 13. Notes and security checklist

- **Verify everything.** Signature, issuer, audience, expiry **and** `tenant_app`. All apps share the key, so `tenant_app` is what stops a token for another app being accepted here.
- **Use the cookie, not the token, afterwards.** The token is never stored. Only the claims you copy go into the (encrypted, signed) auth cookie.
- **The session ends with the token.** There are no refresh tokens. `ExpiresUtc` is set from the token, `SlidingExpiration` is off, and expired users go through the gateway again.
- **Group changes are not live.** Groups and levels are read at sign-in. If an admin changes a user's groups, your app sees it at the next sign-in.
- **A token is small but not tiny.** It, and later the cookie, grows with the number of groups. Keep group names short.
- **HTTPS only.** The token is in the URL, and the cookies are marked `Secure`.
- **Redirect after the callback.** Always redirect so the token isn't left in the address bar or history. The response also sends `Cache-Control: no-store` and `Referrer-Policy: no-referrer`.
- **Logout is local.** There's no gateway logout for client sign-ins. If you need "sign out everywhere", that is not supported by this gateway.
- **Keep the key out of source control** (`dotnet user-secrets`, environment variables or a secret store).
- **Don't build the callback from user input.** It is read from configuration (`Sso:CallbackUrl`).
- **Errors from the gateway** (return URL, credentials, rate limit) are shown on the gateway's own pages. See [error codes](./error-codes.md).

### Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Gateway shows "We can't send you back to that app" | `Sso:CallbackUrl` differs from the registered Return URL in scheme, host, port or path, or the app is disabled |
| Redirect loop between `/Account/SsoLogin` and the callback | The auth cookie isn't being kept: you're on `http` while `SecurePolicy` is `Always`, or the browser blocks the cookie. Use the `https` profile |
| "Sign-in could not be confirmed" every time | The `mvcclient.sso_state` cookie wasn't sent back. Check the hostname is the same (`localhost` vs `127.0.0.1`) and that you use HTTPS |
| "Sign-in token rejected" | `Issuer`, `Audience` or `SecretKey` differ from the gateway's |
| "Wrong app" | `Sso:AppName` doesn't equal the registered app name exactly |
| Groups are empty | The user isn't in any group of this app. Groups from other apps are never included |
| `[Authorize(Roles = ...)]` never passes | The role is the stored group name `[AppName]-[GroupName]`, for example `MVC Client-Editors` |
