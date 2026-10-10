# Error Codes, Messages and Integration Guide

Every error message and error response in the SSO system, where it comes from, and how a client app should handle it. The last section is an integration guide for app developers.

Related pages: [overview](./README.md) · [architecture](./architecture.md) · [JWT claims](./jwt-claims.md)

---

## 1. How errors are delivered

The system doesn't use one global error format. Errors reach the user in four ways:

| Kind | Where | Format |
| --- | --- | --- |
| **Form message** | Gateway forms (login, admin forms) | Text in a red box or under a field, page returns HTTP 200 (or the status noted below) |
| **Error page** | Gateway, for blocked redirects and access problems | A full HTML page |
| **JSON** | Mock Client API, and admin AJAX endpoints | `{ "error": ..., "message": ... }` or `{ "success": false, "message": ... }` |
| **Bare status** | Missing records, failed anti-forgery checks | HTTP status with no custom body |

### HTTP status summary

| Status | Used for |
| --- | --- |
| `302` | Successful sign-in redirect (with `?token=`), redirect to login, redirect to Access Denied |
| `400` | Unapproved return URL (HTML page); missing token at `/callback`; missing group selection; failed anti-forgery check |
| `401` | Missing, invalid or expired token (Mock Client) |
| `403` | Token issued for a different app (Mock Client) |
| `404` | Unknown user, app, group or membership |
| `409` | User already in a group |
| `429` | Too many failed sign-in attempts |
| `500` | Server error (admin status toggle failure; unhandled errors) |

---

## 2. Client sign-in: `/Auth/Login`

This is the page tenant apps send users to.

### 2.1 Return URL errors

| Situation | Response | Message shown | Audit entry |
| --- | --- | --- | --- |
| `returnUrl` missing, not an absolute http(s) URL, has `user:pass@`, has `#fragment`, or already contains `token=` | **400** page | **We can't send you back to that app.** The address you came from isn't registered with this sign-in service, or the app has been turned off. Return to the app and start the sign-in again. If it keeps happening, ask an administrator to check the app's registration. | None on GET |
| `returnUrl` doesn't match an **enabled** app's scheme, host, port and path | **400** page (same text) | Same as above | None on GET |
| Same checks fail again on **POST** (for example, the hidden field was edited) | **400** page (same text) | Same as above | `LoginBlocked`: "Login for {email} blocked: returnUrl not approved ({url})." |

Common causes: `http` vs `https`, wrong port, wrong path, a trailing difference in the path's letter case, or the app is disabled in **Admin > Apps**.

> A separate view, `UnapprovedApp` ("Unapproved External App"), exists in the project but the running login flow uses the 400 page above.

### 2.2 Form validation errors

Shown above the form. The form has `novalidate`, so all checks are done on the server.

| Field | Rule | Message |
| --- | --- | --- |
| Email | Required | `Enter your email address.` |
| Email | Valid email format | `Enter a valid email address.` |
| Password | Required | `Enter your password.` |

The email is trimmed before use. The password field is always cleared when the form is shown again.

### 2.3 Credential and account errors

| Situation | HTTP | Message shown | Audit `Reason` |
| --- | --- | --- | --- |
| Email not found | 200 | `Invalid email or password.` | Invalid email or password |
| Wrong password | 200 | `Invalid email or password.` | Invalid email or password |
| Account inactive, password **correct** | 200 | `Account Suspended` | Account inactive |
| Account inactive, password **wrong** | 200 | `Invalid email or password.` | Invalid email or password |
| Account locked out | 200 | `This account is temporarily locked. Try again later.` | Locked out |
| Sign-in not allowed | 200 | `This account isn't allowed to sign in. Contact an administrator.` | Not allowed |
| Rate limit reached | **429** + `Retry-After` header (seconds) | `Too many failed sign-in attempts. Try again in N minute(s).` | Rate limited |

Design notes:

- Unknown email and wrong password give **identical** messages so attackers can't learn which emails exist.
- `Account Suspended` is only shown to someone who knows the correct password.
- The client sign-in path doesn't lock accounts on failure (`lockoutOnFailure` is off). The rate limiter does the throttling instead, so the "locked out" message only appears if an account was locked by other means.
- Every failure counts toward the rate limit. Default: 5 failures per email + IP, or 20 per IP, within 15 minutes.

---

## 3. Admin sign-in: `/Account/Login`

| Situation | Message shown | Audit `Reason` |
| --- | --- | --- |
| Account inactive | `Account Suspended` | Account inactive |
| Wrong email or password | `Invalid email or password` | Invalid email or password |
| Locked out | `Locked out` | Locked out |
| Not allowed | `Not allowed` | Not allowed |
| Empty email or password | Blocked by the browser (`required` fields) | none |

There is no rate limiter on this path. Admin sign-in uses Identity's `PasswordSignInAsync` with lockout disabled.

---

## 4. Access control (all gateway pages)

| Situation | What happens |
| --- | --- |
| Not signed in, opening an admin page | **302** to `/Account/Login?ReturnUrl=...` |
| Signed in without the `Admin` role | **302** to `/Account/AccessDenied`. Page text: **Access denied.** This account doesn't have permission to open that page. Sign in with an administrator account to continue. |
| Form posted without a valid anti-forgery token | **400** with no custom body |
| AJAX call without the anti-forgery header | **400** with no custom body |
| Unknown user, app, group or membership id | **404** with no custom body |
| Unhandled server error (outside Development) | Redirect to `/Home/Error`, which shows a request id |

---

## 5. Admin console messages

### 5.1 Users (`/Admin/Users`)

**Create user**

| Field | Rule | Message |
| --- | --- | --- |
| Email | Required | `Email is required.` |
| Email | Valid format | `Enter a valid email address.` |
| Email | Not already used | `A user with this email already exists.` |
| Password | Required | `Password is required.` |
| Password | 6 to 100 characters | `The password must be at least 6 characters long.` |
| Confirm password | Must equal password | `The password and confirmation password do not match.` |
| Password | Identity policy | See [section 6](#6-password-policy-messages) |

**Other user actions**

| Action | Failure | Message |
| --- | --- | --- |
| Toggle active | Unknown id | 404 |
| Toggle active | Update failed (AJAX) | **500** `{ "success": false, "message": "<reasons>" }` |
| Toggle active | Update failed (form) | `Failed to change the status of {email}: {reasons}` |
| Delete (deactivate) | Unknown id | 404 |
| Delete (deactivate) | Update failed | `Failed to deactivate {email}: {reasons}` |
| Reset password | Blank, shorter than 6, or the two passwords differ | `Password reset failed. Use a matching password with at least 6 characters.` |
| Reset password | Identity rejects it | `Password reset failed: {reasons}` |
| Details | Unknown id | 404 |

### 5.2 Tenant apps (`/Admin/TenantApps`)

| Field | Rule | Message |
| --- | --- | --- |
| Name | Required | `App name is required.` |
| Name | Max 100 characters | `App name must be 100 characters or fewer.` |
| Name | Unique (case-insensitive) | `An application with this name already exists.` |
| Return URL | Required | `Return URL is required.` |
| Return URL | Max 500 characters | `Return URL must be 500 characters or fewer.` |
| Return URL | Absolute http/https, no credentials, no `#fragment`, no `token` parameter | `Enter a full http:// or https:// address, without a login, a # fragment or a 'token' parameter.` |
| Return URL | Basic URL check on the model | `Please enter a valid URL.` |
| Return URL | Unique (case-insensitive) | `Another application already uses this return URL.` |
| Save | Two admins save the same name at once (unique index) | `An application with this name already exists.` |
| Edit, toggle, delete | Unknown id | 404 |

### 5.3 Groups (`/Admin/Groups`)

| Field | Rule | Message |
| --- | --- | --- |
| App | Required (Create only) | `Select the app this group belongs to.` |
| Group name | Required | `Group name is required.` |
| Group name | At most 100 characters | `Group name can be at most 100 characters.` |
| Full name | `[AppName]-[GroupName]` must be at most 100 characters | `'{fullName}' is {n} characters. The app prefix counts too, so the full name can be at most 100.` |
| Group name | Unique within the app (case-insensitive) | `A group named '{fullName}' already exists for {appName}.` |
| Power level | Required (an empty field is **not** treated as 0, because 0 is the highest power) | `Power level is required.` |
| Power level | Whole number 0 to 100 | `Power level must be a whole number from 0 (highest power) to 100 (lowest power).` |
| Edit, delete | Unknown id | 404 |

A group cannot be moved to another app. The posted app id is ignored on Edit.

### 5.4 Group membership (`/Admin/Users/{userId}/Groups`)

AJAX callers (header `X-Requested-With: XMLHttpRequest`) get JSON. Plain form posts are redirected back to the user's details page with the message shown there.

| Action | Status | Body / message |
| --- | --- | --- |
| Assign, `groupId` missing or ≤ 0 | **400** | `{ "success": false, "message": "Select a group to assign." }` |
| Assign, group deleted meanwhile | **404** | `{ "success": false, "message": "That group no longer exists." }` |
| Assign, already a member | **409** | `{ "success": false, "message": "{email} is already in group '{group}'." }` |
| Assign, success | 200 | `{ "success": true, "message": "{email} was added to '{group}'.", "group": { ... } }` |
| Unassign, not a member / unknown user or group | **404** | no body |
| Unassign, success | 200 | `{ "success": true, "message": "{email} was removed from '{group}'.", "groupId": n }` |
| List, unknown user | **404** | no body |

---

## 6. Password policy messages

These come from ASP.NET Core Identity's default policy and appear on the create-user and reset-password forms. The wording is the library's own, so it can differ slightly between versions.

| Rule | Typical message |
| --- | --- |
| At least 6 characters | Passwords must be at least 6 characters. |
| One non-alphanumeric character | Passwords must have at least one non alphanumeric character. |
| One digit | Passwords must have at least one digit ('0'-'9'). |
| One lowercase letter | Passwords must have at least one lowercase ('a'-'z'). |
| One uppercase letter | Passwords must have at least one uppercase ('A'-'Z'). |
| Email already used | Email '{email}' is already taken. |

---

## 7. Token errors in a tenant app

These are the responses the **Mock Client** gives. The Sample App built into the gateway (`/DemoApp`) is simpler: any invalid token shows **"The sign-in token could not be verified. Please try signing in again."** and the **Sign in with SSO** button.

### 7.1 Browser callback: `GET /callback?token=...`

| Situation | Status | Page title | Page text |
| --- | --- | --- | --- |
| No `token` parameter | **400** | No sign-in token | The gateway did not send a token. Start again from the home page. |
| Token expired | **401** | Your sign-in has expired | The token is past its expiry time. Sign in again to get a new one. (Includes a **Login with SSO** button.) |
| Bad signature, wrong issuer or audience, malformed | **401** | Sign-in token rejected | The token could not be verified. Sign in again. |
| `tenant_app` is not this app | **403** | Wrong app | This token was issued for a different app. |
| Valid | 200 | Signed in | Shows email, groups and levels |

### 7.2 API: `GET /api/userinfo` with `Authorization: Bearer <token>`

Error body shape for 401 responses:

```json
{
  "error": "token_expired",
  "message": "The token has expired. Sign in again through the SSO gateway.",
  "loginUrl": "https://localhost:7096/Auth/Login?returnUrl=https%3A%2F%2Flocalhost%3A7200%2Fcallback"
}
```

| Status | `error` | `message` | `WWW-Authenticate` header |
| --- | --- | --- | --- |
| 401 | `missing_token` | Send the gateway token as 'Authorization: Bearer <token>'. | `Bearer` |
| 401 | `token_expired` | The token has expired. Sign in again through the SSO gateway. | `Bearer error="invalid_token", error_description="..."` |
| 401 | `invalid_token` | The token could not be verified. Sign in again through the SSO gateway. | `Bearer error="invalid_token", error_description="..."` |
| 403 | `wrong_app` | This token was issued for a different app. | (none) |

Only the three 401 bodies include `loginUrl`. The 403 body has just `error` and `message`.

---

## 8. Audit log vocabulary

Failed and blocked events are recorded in **Admin > Audit logs**. The `Action` and `Reason` values are:

| Action | Meaning | `Reason` (when set) |
| --- | --- | --- |
| `LoginSuccess` | Successful sign-in (client or admin) | none |
| `LoginFailed` | Failed sign-in | `Invalid email or password`, `Account inactive`, `Locked out`, `Not allowed`, `Rate limited` |
| `LoginBlocked` | Client sign-in refused because the return URL wasn't approved | none (details hold the URL, truncated to 200 characters) |
| `CreateUser`, `ToggleActive`, `DeactivateUser`, `ResetPassword` | Admin user actions | none |
| `TenantAppCreated`, `TenantAppUpdated`, `TenantAppEnabled`, `TenantAppDisabled`, `TenantAppDeleted` | Admin app actions | none |
| `CreateGroup`, `UpdateGroup`, `DeleteGroup`, `AssignGroup`, `UnassignGroup` | Admin group actions | none |
| `Logout` | Admin signed out | none |

Passwords and tokens are never stored in the log.

---

# Integration guide

For developers connecting an app to the gateway.

## 9. Setup checklist

1. An admin registers the app under **Admin > Apps** with a unique **Name** and the exact **Return URL** (scheme, host, port and path of your callback).
2. Your app uses the **same** `Issuer`, `Audience` and `SecretKey` as the gateway.
3. Your app knows its own registered **Name**, to compare with the `tenant_app` claim.
4. The admin creates groups for your app and assigns users (optional, but without groups the token has empty `groups` and `levels`).
5. Your app sends the user to:

```
https://<gateway>/Auth/Login?returnUrl=<url-encoded callback>
```

Always URL-encode the return URL. Don't put a `token` parameter in it.

## 10. Handling each stage

### Stage 1: sending the user to the gateway

You can't detect gateway-side errors from your app at this stage. The user sees them on the gateway:

| User sees | What it means for you |
| --- | --- |
| "We can't send you back to that app" | Your return URL doesn't match the registration. Compare character by character with **Admin > Apps**, and make sure the app is enabled. Check the **Audit logs** for `LoginBlocked` (POST) entries |
| Invalid email or password | Normal user error. Nothing to do |
| Account Suspended | An admin deactivated the user |
| Too many failed sign-in attempts | The user must wait. Don't automatically retry |

### Stage 2: receiving the callback

Your callback must handle all of these outcomes, not just success:

```csharp
app.MapGet("/callback", async (HttpContext http, string? token, IConfiguration config) =>
{
    // Keep the token out of caches and Referer headers
    http.Response.Headers.CacheControl = "no-store";
    http.Response.Headers["Referrer-Policy"] = "no-referrer";

    if (string.IsNullOrWhiteSpace(token))
        return Results.BadRequest("No sign-in token. Start again.");          // 400

    var result = await new JsonWebTokenHandler()
        .ValidateTokenAsync(token, TokenRules.Create(config));

    if (!result.IsValid)
    {
        return IsExpired(result.Exception)
            ? Results.Redirect(GatewayLoginUrl())                              // ask for a new token
            : Results.Unauthorized();                                          // 401, don't retry silently
    }

    var principal = new ClaimsPrincipal(result.ClaimsIdentity);
    if (principal.FindFirst("tenant_app")?.Value != "My App")
        return Results.StatusCode(StatusCodes.Status403Forbidden);             // wrong app

    // Start your own session here (cookie, etc.), then redirect to a page
    // that does NOT contain the token in its URL.
    return Results.Redirect("/home");
});
```

Recommended behaviour:

| Outcome | What your app should do |
| --- | --- |
| No token | Show a friendly page and a **Login with SSO** button |
| Expired | Send the user straight back to `/Auth/Login?returnUrl=...` (they may need to type nothing if they're quick, but the gateway keeps no session, so expect the form) |
| Invalid signature / issuer / audience | Show "sign-in failed". Don't loop automatically. Check that the shared settings match. Log it |
| Wrong `tenant_app` | Treat as an attack or misconfiguration. Reject and log |
| Valid | Create your own session, then **redirect to a URL without the token** so it isn't left in history or logs |

### Stage 3: calling your own API with the token

Send it as a bearer token and handle the codes in [section 7.2](#72-api-get-apiuserinfo-with-authorization-bearer-token):

```js
async function callApi(path, token) {
  const res = await fetch(path, { headers: { Authorization: `Bearer ${token}` } });

  if (res.ok) return res.json();

  const body = await res.json().catch(() => ({}));

  switch (body.error) {
    case "token_expired":
    case "missing_token":
    case "invalid_token":
      window.location = body.loginUrl;       // start sign-in again
      return;
    case "wrong_app":
      throw new Error("This token belongs to another app.");
    default:
      throw new Error(`Request failed (${res.status})`);
  }
}
```

If your API runs on a different origin from the page calling it, that origin must belong to an **enabled** registered app, or the browser will block the request (CORS). Only `GET` and `POST` with the `Authorization` and `Content-Type` headers are allowed, and credentials (cookies) are not.

### Authorization using levels

Read `groups` and `levels` together (same index) and decide what each level allows. Remember **0 is the highest power**:

```csharp
var levels = user.FindAll("levels").Select(c => int.Parse(c.Value)).ToList();
bool isManager = levels.Any(l => l <= 1);     // example rule
```

An empty `groups` array is not an error. It means the user is known to the gateway but holds no group in your app. Decide whether that means "no access" or "basic access".

## 11. Troubleshooting by symptom

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| User gets the 400 "can't send you back" page | Return URL differs from the registered one, or the app is disabled | Match scheme, host, port and path exactly. Enable the app |
| `invalid_token` on every request | `Issuer`, `Audience` or `SecretKey` differ between gateway and client | Make them identical. The key must be at least 32 bytes |
| `token_expired` right after signing in | Clock difference between servers, or a very short `ExpiryHours` | Sync clocks. The Mock Client allows 30 s of skew |
| `wrong_app` / 403 | `tenant_app` differs from the name your app compares against | Use the exact name from **Admin > Apps**. A renamed app keeps the old name in old tokens |
| Token works but `groups` is empty | User has no group in this app (groups from other apps are never included) | Assign the user to a group of this app |
| Browser blocks API calls | Origin not registered or app disabled (CORS) | Register the origin's app and enable it |
| Can't sign in with the right password | Account inactive, or rate limit hit | Check the user's status and wait out the rate limit window |
| 429 on sign-in | Too many failures from the same email + IP, or from the IP | Wait for the time in `Retry-After`. Restarting the gateway also clears the counters |
| Users hit the callback with a token in the address bar after refresh | Your callback leaves the token in the URL | Redirect to a clean URL after creating your session |

## 12. What integrators should not do

- Don't trust a token without verifying the signature, issuer, audience, expiry **and** `tenant_app`.
- Don't decode the token in the browser and treat it as proof of identity.
- Don't build the return URL from user input. Hard-code or configure it.
- Don't log full tokens or show them to users.
- Don't retry failed sign-ins automatically; each failure counts toward the rate limit.
- Don't expect the gateway to revoke or refresh tokens. When `exp` passes, send the user through sign-in again.
