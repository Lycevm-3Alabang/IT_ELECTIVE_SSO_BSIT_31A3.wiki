# JWT Claims

This page describes the token the SSO gateway issues after a successful sign-in: its structure, every claim, an example payload, and how a client app should read and verify it.

Related pages: [overview](./README.md) · [architecture](./architecture.md) · [short claims summary](../JWT-CLAIMS.md)

---

## 1. Delivery

After a successful sign-in at `/Auth/Login`, the gateway redirects the browser to the app's registered return URL with the token in the query string:

```
https://your-app.example/callback?token=<jwt>
```

The token is issued **per sign-in, for one user and one app**. It is created in `JwtTokenService.CreateToken` and sent by `AuthController`.

---

## 2. Structure

A JWT is three Base64URL-encoded parts separated by dots:

```
<header>.<payload>.<signature>
```

### Header

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

`HS256` means HMAC with SHA-256, using the shared secret in `JwtSettings:SecretKey` (at least 32 bytes).

### Payload

The claims, described below.

### Signature

A hash of `header.payload` made with the secret key. If the payload or header is changed in any way, the signature no longer matches and verification fails.

> The payload is **encoded, not encrypted**. Anyone who has the token can read it. They cannot change it without the key. Never put secrets in claims.

---

## 3. Claims

| Claim | JSON type | Source | Meaning |
| --- | --- | --- | --- |
| `sub` | string | `ApplicationUser.Id` | The user's id in the gateway. Stable, so use it as the key for the user in your app |
| `email` | string | `ApplicationUser.Email` | The user's email address |
| `tenant_app` | string | Registered app name | The app this token was issued for, exactly as registered under **Admin > Apps** |
| `groups` | array of strings | User's groups in this app | Stored as `[AppName]-[GroupName]`, sorted by name. `[]` if the user has none |
| `levels` | array of integers | `Group.PowerLevel` | Power level of each group, **in the same order as `groups`** |
| `iss` | string | `JwtSettings:Issuer` | Issuer. Default `SSOGateway` |
| `aud` | string | `JwtSettings:Audience` | Audience. Default `SSOClientApps` |
| `iat` | number | Time of issue | Issued at, Unix seconds (UTC) |
| `exp` | number | `iat` + `ExpiryHours` | Expires at, Unix seconds (UTC). Default lifetime 9 hours |

The gateway does not add other claims. In particular there is **no** `jti`, **no** `nbf`, **no** role claim (an admin's `Admin` role is not in the token), and nothing about groups in other apps.

### 3.1 `groups` and `levels` belong together

The two arrays are parallel: `levels[i]` is the power level of `groups[i]`.

```json
"groups": ["Mock Client-Editors", "Mock Client-Viewers"],
"levels": [2, 5]
```

| Index | Group | Level |
| --- | --- | --- |
| 0 | `Mock Client-Editors` | 2 |
| 1 | `Mock Client-Viewers` | 5 |

**Power level:** an integer from 0 to 100. **0 is the highest power**; larger numbers mean less. The gateway only carries the number. Your app decides what each level allows. For example, "level 2 or lower may edit".

A user with no groups in the app gets:

```json
"groups": [],
"levels": []
```

### 3.2 Only groups for this app

The gateway includes only the groups the user holds in the app named in `tenant_app`. A user who is `Editors` in App A and `Admins` in App B gets a token for App A that lists only the App A group.

### 3.3 `tenant_app` is the name at the time of sign-in

If an admin later renames the app, tokens that were already issued still carry the old name until they expire. Group names inside `groups` use the name-at-issue as well.

---

## 4. Example payload

A user in two groups of the app "Mock Client":

```json
{
  "sub": "5b0f6c1e-0d4c-4a1b-9d66-2a3f1c7e9a10",
  "email": "flow.user@example.test",
  "tenant_app": "Mock Client",
  "groups": ["Mock Client-Editors", "Mock Client-Viewers"],
  "levels": [2, 5],
  "iss": "SSOGateway",
  "aud": "SSOClientApps",
  "iat": 1790000000,
  "exp": 1790032400
}
```

How to read it:

- The user `flow.user@example.test` signed in to the app **Mock Client**.
- They are an **Editor (level 2)** and a **Viewer (level 5)** there.
- The token was issued at Unix time `1790000000` and expires at `1790032400`, which is 32,400 seconds (9 hours) later.

A user with no groups:

```json
{
  "sub": "0c2d8a74-61b3-4a2e-8f0b-77d1c3e4a912",
  "email": "new.user@example.test",
  "tenant_app": "Mock Client",
  "groups": [],
  "levels": [],
  "iss": "SSOGateway",
  "aud": "SSOClientApps",
  "iat": 1790000000,
  "exp": 1790032400
}
```

(The values above are illustrative. Real tokens contain real ids and current timestamps.)

---

## 5. Verifying the token

A client app must verify **all** of the following before trusting the token:

| Check | Expected value | Why |
| --- | --- | --- |
| Signature | Valid for the shared `SecretKey`, algorithm `HS256` only | Proves the gateway issued it and it wasn't altered |
| `iss` | Same as the gateway's `JwtSettings:Issuer` | Right issuer |
| `aud` | Same as the gateway's `JwtSettings:Audience` | Right audience |
| `exp` | In the future (small clock skew allowed) | Not expired |
| `tenant_app` | **Your own app's name** | See below |

Every app shares the same issuer, audience and key, so a token issued for App A **also verifies cryptographically in App B**. The `tenant_app` check is what makes an app accept only tokens issued for itself. Don't skip it.

The Mock Client's rules are in `MockClient/TokenRules.cs` (30 seconds of clock skew, `HS256` only) and its `tenant_app` check is in `MockClient/CallbackHandler.cs` and the `MockClientApp` authorization policy.

### Expiry

When `exp` has passed, validation fails with an "expired" error. The right response is to send the user back to `/Auth/Login?returnUrl=<your callback>` for a new token. The gateway does **not** refresh tokens and cannot revoke a token before it expires.

---

## 6. Reading the claims in code

### .NET (JWT bearer or manual validation)

`groups` and `levels` are JSON arrays, so a validated principal has **one claim per array entry**. Turn off claim-name mapping to keep the original names:

```csharp
// In AddJwtBearer options
options.MapInboundClaims = false;

// Reading
var sub    = user.FindFirst("sub")?.Value;
var email  = user.FindFirst("email")?.Value;
var app    = user.FindFirst("tenant_app")?.Value;
var groups = user.FindAll("groups").Select(c => c.Value).ToList();
var levels = user.FindAll("levels").Select(c => int.Parse(c.Value)).ToList();

// Pair them
var memberships = groups.Zip(levels, (g, l) => new { Group = g, Level = l });

// Example rule: the strongest (lowest) level the user holds
var best = levels.Count > 0 ? levels.Min() : int.MaxValue;
bool canEdit = best <= 2;
```

### JavaScript (decode only, no verification)

```js
function decodePayload(token) {
  const part = token.split(".")[1].replace(/-/g, "+").replace(/_/g, "/");
  return JSON.parse(atob(part));
}

const claims = decodePayload(token);
claims.groups.forEach((g, i) => console.log(g, "level", claims.levels[i]));
```

> Decoding in the browser only **reads** the token. It does not prove it is genuine. Real checks must happen on a server that holds the key.

### Inspecting a token from the command line

```bash
echo "<jwt>" | cut -d. -f2 | tr '_-' '/+' | base64 -d 2>/dev/null | jq
```

(If `base64` complains about padding, add `=` characters to the end of the second part.) Only inspect tokens from your own test accounts, and treat real tokens like passwords until they expire.

---

## 7. What the Mock Client returns

`GET /api/userinfo` with `Authorization: Bearer <token>` returns the claims in a friendlier shape:

```json
{
  "sub": "5b0f6c1e-0d4c-4a1b-9d66-2a3f1c7e9a10",
  "email": "flow.user@example.test",
  "tenantApp": "Mock Client",
  "groups": ["Mock Client-Editors", "Mock Client-Viewers"],
  "levels": [2, 5],
  "groupLevels": [
    { "group": "Mock Client-Editors", "level": 2 },
    { "group": "Mock Client-Viewers", "level": 5 }
  ],
  "expiresAt": "2026-10-10T20:00:00+00:00"
}
```

Failure responses:

| Status | `error` | When |
| --- | --- | --- |
| 401 | `missing_token` | No `Authorization: Bearer` header |
| 401 | `token_expired` | `exp` has passed. The body includes `loginUrl` |
| 401 | `invalid_token` | Bad signature, wrong issuer or audience, malformed token |
| 403 | `wrong_app` | `tenant_app` is not this app's name |

---

## 8. Configuration that affects the token

| Setting (gateway `appsettings.json`) | Effect on the token |
| --- | --- |
| `JwtSettings:Issuer` | Value of `iss` |
| `JwtSettings:Audience` | Value of `aud` |
| `JwtSettings:SecretKey` | Signing key. Must be at least 32 bytes or the gateway won't start |
| `JwtSettings:ExpiryHours` | Distance between `iat` and `exp` (default 9) |

Clients must use identical `Issuer`, `Audience` and `SecretKey` values. If you change any of them in the gateway, change them in every client too, and expect tokens issued before the change to fail verification.

---

## 9. Handling notes

- The token is in the URL, so the gateway sends `Cache-Control: no-store` and `Referrer-Policy: no-referrer` on the redirect, and client callbacks should do the same.
- URLs have length limits. A token grows with the number of groups, so keep group names short and the number of groups per app small.
- Never log full tokens. The gateway's audit log never stores them.
- Treat the `sub` claim as the permanent identifier. Emails can be changed; the id is stable.
