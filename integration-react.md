# React client guide

How to put a React single-page app behind the SSO gateway. It covers sending users to the gateway, receiving the token on a callback route, reading groups and levels, and calling your own API with the token.

The examples use TypeScript, Vite and React Router 6 or newer. Nothing in the gateway depends on those choices, so adapt them freely.

For the exact claim contents see [JWT-CLAIMS.md](../JWT-CLAIMS.md).

## How sign-in works

1. The user clicks "Sign in" in your app. The app sends the browser to `https://<gateway>/Auth/Login?returnUrl=<your callback URL>`.
2. The user enters their email and password on the gateway's page. Your app never sees the password.
3. On success the gateway redirects the browser to `<your callback URL>?token=<jwt>`.
4. Your callback route reads the token, checks it, stores it, and removes it from the address bar.
5. Your app sends the token as `Authorization: Bearer <jwt>` to its own backend, which verifies it.

The gateway keeps no session for client apps. It checks the password, builds a JWT and hands it over. That has three consequences worth knowing up front:

- There is no gateway logout for your app. Signing out means deleting the token on your side.
- There is no token refresh. When the token expires (9 hours by default) the user signs in again.
- There is no "who am I" endpoint on the gateway. Everything your app needs is inside the token.

## Register your app first

An admin registers the app under **Admin > Apps** (`/Admin/TenantApps`). Two fields matter:

- **Name.** This becomes the `tenant_app` claim, and group names are stored as `[Name]-[Group]`. Pick it once. Renaming the app later changes the claim your code compares against.
- **Return URL.** The callback address of your React app, for example `http://localhost:5173/callback`.

The gateway only redirects to a registered, enabled app, and it compares the `returnUrl` it receives against the registered one like this:

- Scheme, host and port must match. Host and scheme are case-insensitive.
- The path must match exactly (case-sensitive). A trailing slash is ignored.
- A fragment (`#...`) or `user:pass@` part is refused.
- A `token` query parameter in the return URL is refused.

The fragment rule has a practical effect: **use `BrowserRouter`, not `HashRouter`.** A hash-based callback such as `https://app.example/#/callback` can never be registered.

Then create groups for the app under **Admin > Groups** and put users in them. Each group has a power level from 0 to 100, where **0 is the highest power**. Only the groups the user holds in your app go into your token.

## Where the token gets verified

The gateway signs tokens with HS256, a shared secret. Anyone who holds `JwtSettings:SecretKey` can verify a token, and anyone who holds it can also mint one.

So the secret can't go into a React bundle. Everything in a browser bundle is readable by the user, and a user with the key could forge a token for any email and any group.

That splits the work in two:

- **Your backend** verifies the signature, issuer, audience and expiry, and checks that `tenant_app` is your app's name. This is the only place authorization decisions are final. `MockClient/TokenRules.cs` and `MockClient/Program.cs` are a working .NET example.
- **Your React app** decodes the payload to show the email, hide buttons and pick routes. It treats those decisions as cosmetic. A user can edit anything in their own browser, so every real permission check happens on the backend.

Every app registered with the gateway shares the same issuer, audience and key. A token issued for app A therefore passes signature checks in app B. The `tenant_app` check is what stops that, so don't skip it on the backend.

## Setup

Create the project and install the router:

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app
npm install react-router-dom
```

Add an `.env` file:

```bash
VITE_GATEWAY_URL=https://localhost:7096
VITE_SSO_APP_NAME=React Client
# Optional. Defaults to <origin>/callback.
# VITE_SSO_CALLBACK_URL=http://localhost:5173/callback
```

`VITE_SSO_APP_NAME` must equal the name you registered. Add this to `index.html` so the browser doesn't send the callback URL (which carries the token for a moment) as a `Referer` header:

```html
<meta name="referrer" content="no-referrer" />
```

### 1. Config

`src/sso/config.ts`

```ts
export const GATEWAY_URL: string = import.meta.env.VITE_GATEWAY_URL ?? "https://localhost:7096";
export const APP_NAME: string = import.meta.env.VITE_SSO_APP_NAME ?? "React Client";
export const CALLBACK_URL: string =
  import.meta.env.VITE_SSO_CALLBACK_URL ?? `${window.location.origin}/callback`;

/** Where to send the browser to sign in. CALLBACK_URL must be registered in Admin > Apps. */
export function loginUrl(): string {
  const base = GATEWAY_URL.replace(/\/$/, "");
  return `${base}/Auth/Login?returnUrl=${encodeURIComponent(CALLBACK_URL)}`;
}
```

### 2. Token helpers

`src/sso/token.ts`

```ts
export interface SsoClaims {
  sub: string;          // the user's id in the gateway; use it as the key for the user
  email: string;
  tenant_app: string;   // the app the token was issued for
  groups: string[];     // "[AppName]-[GroupName]", this app only
  levels: number[];     // levels[i] belongs to groups[i]; 0 is the highest power
  iss: string;
  aud: string;
  iat: number;          // Unix seconds
  exp: number;          // Unix seconds
}

/**
 * Reads the payload of a JWT. This does NOT verify the signature (the browser can't, see
 * "Where the token gets verified"). Use the result for display and navigation only.
 */
export function decodeClaims(token: string): SsoClaims | null {
  try {
    const part = token.split(".")[1];
    if (!part) return null;
    const base64 = part.replace(/-/g, "+").replace(/_/g, "/");
    const padded = base64.padEnd(Math.ceil(base64.length / 4) * 4, "=");
    const bytes = Uint8Array.from(atob(padded), (c) => c.charCodeAt(0));
    const raw = JSON.parse(new TextDecoder().decode(bytes));

    const asArray = (v: unknown): unknown[] => (Array.isArray(v) ? v : v == null ? [] : [v]);
    return {
      ...raw,
      groups: asArray(raw.groups).map(String),
      levels: asArray(raw.levels).map(Number),
    } as SsoClaims;
  } catch {
    return null;
  }
}

export function isExpired(claims: SsoClaims, skewSeconds = 30): boolean {
  return claims.exp * 1000 <= Date.now() + skewSeconds * 1000;
}

/** True when the user holds any group with a level at or below maxLevel (lower number = more power). */
export function hasLevel(claims: SsoClaims, maxLevel: number): boolean {
  return claims.levels.some((level) => level <= maxLevel);
}

/** The level of one group by its short name ("Editors"), or null if the user isn't in it. */
export function levelOfGroup(claims: SsoClaims, shortName: string): number | null {
  const full = `${claims.tenant_app}-${shortName}`;
  const i = claims.groups.indexOf(full);
  return i === -1 ? null : (claims.levels[i] ?? null);
}

/** "Mock Client-Editors" -> "Editors", for display. */
export function shortGroupName(claims: SsoClaims, group: string): string {
  const prefix = `${claims.tenant_app}-`;
  return group.startsWith(prefix) ? group.slice(prefix.length) : group;
}
```

`groups` and `levels` are parallel arrays of the same length. A user with no groups in your app gets two empty arrays, which is a valid sign-in. Decide what such a user should see.

### 3. Auth context

`src/sso/AuthContext.tsx`

```tsx
import {
  createContext, useCallback, useContext, useEffect, useMemo, useState, type ReactNode,
} from "react";
import { APP_NAME, loginUrl } from "./config";
import { decodeClaims, isExpired, type SsoClaims } from "./token";

const TOKEN_KEY = "sso.token";
const NEXT_KEY = "sso.next";

export type AcceptResult = "ok" | "malformed" | "expired" | "wrong_app";

interface AuthState {
  token: string | null;
  claims: SsoClaims | null;
  signIn: (next?: string) => void;
  signOut: () => void;
  acceptToken: (token: string) => AcceptResult;
  takeNext: () => string;
}

const AuthContext = createContext<AuthState | null>(null);

function check(token: string): { claims: SsoClaims } | { error: Exclude<AcceptResult, "ok"> } {
  const claims = decodeClaims(token);
  if (!claims) return { error: "malformed" };
  if (isExpired(claims)) return { error: "expired" };
  if (claims.tenant_app !== APP_NAME) return { error: "wrong_app" };
  return { claims };
}

function loadStoredToken(): string | null {
  const stored = sessionStorage.getItem(TOKEN_KEY);
  if (!stored) return null;
  if ("error" in check(stored)) {
    sessionStorage.removeItem(TOKEN_KEY);
    return null;
  }
  return stored;
}

export function AuthProvider({ children }: { children: ReactNode }) {
  const [token, setToken] = useState<string | null>(loadStoredToken);
  const claims = useMemo(() => (token ? decodeClaims(token) : null), [token]);

  const signOut = useCallback(() => {
    sessionStorage.removeItem(TOKEN_KEY);
    setToken(null);
  }, []);

  // Remember where the user was going, then leave for the gateway.
  const signIn = useCallback((next = "/") => {
    sessionStorage.setItem(NEXT_KEY, next);
    window.location.assign(loginUrl());
  }, []);

  const acceptToken = useCallback((incoming: string): AcceptResult => {
    const result = check(incoming);
    if ("error" in result) return result.error;
    sessionStorage.setItem(TOKEN_KEY, incoming);
    setToken(incoming);
    return "ok";
  }, []);

  // Only ever return a path inside this app, never an address on another site.
  const takeNext = useCallback(() => {
    const next = sessionStorage.getItem(NEXT_KEY) ?? "/";
    sessionStorage.removeItem(NEXT_KEY);
    return next.startsWith("/") && !next.startsWith("//") ? next : "/";
  }, []);

  // Drop the session when the token runs out.
  useEffect(() => {
    if (!claims) return;
    const ms = claims.exp * 1000 - Date.now();
    const id = window.setTimeout(signOut, Math.max(ms, 0));
    return () => window.clearTimeout(id);
  }, [claims, signOut]);

  const value = useMemo(
    () => ({ token, claims, signIn, signOut, acceptToken, takeNext }),
    [token, claims, signIn, signOut, acceptToken, takeNext],
  );

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

export function useAuth(): AuthState {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error("useAuth must be used inside <AuthProvider>");
  return ctx;
}
```

The token goes in `sessionStorage` because the gateway has no session. If you kept it in memory only, every page refresh would send the user back through the gateway's password form. `sessionStorage` survives a refresh and disappears when the tab closes. The cost is that any script running on your page (an XSS bug, a compromised dependency) can read it, so keep dependencies lean and avoid `dangerouslySetInnerHTML`.

### 4. The callback route

`src/sso/Callback.tsx`

```tsx
import { useEffect, useRef, useState } from "react";
import { useNavigate, useSearchParams } from "react-router-dom";
import { useAuth, type AcceptResult } from "./AuthContext";

const MESSAGES: Record<Exclude<AcceptResult, "ok"> | "missing", string> = {
  missing: "The gateway didn't send a token.",
  malformed: "The token couldn't be read.",
  expired: "Your sign-in has expired.",
  wrong_app: "This token was issued for a different app.",
};

export function Callback() {
  const [params] = useSearchParams();
  const navigate = useNavigate();
  const { acceptToken, takeNext, signIn } = useAuth();
  const [error, setError] = useState<string | null>(null);
  const handled = useRef(false);

  useEffect(() => {
    // React StrictMode runs effects twice in development. The ref keeps the second run from
    // seeing an address bar we have already cleaned up.
    if (handled.current) return;
    handled.current = true;

    const token = params.get("token");
    if (!token) return setError(MESSAGES.missing);

    const result = acceptToken(token);
    if (result !== "ok") return setError(MESSAGES[result]);

    // replace: true swaps the /callback?token=... history entry for the destination,
    // so the token isn't left in the address bar or the back button.
    navigate(takeNext(), { replace: true });
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, []);

  if (!error) return <p>Signing you in…</p>;

  return (
    <main>
      <h1>Couldn't sign you in</h1>
      <p role="alert">{error}</p>
      <button onClick={() => signIn("/")}>Sign in again</button>
    </main>
  );
}
```

On failure this page stays put and shows the problem. It doesn't redirect, so a bad token can't loop between your app and the gateway.

### 5. Protected routes and levels

`src/sso/RequireAuth.tsx`

```tsx
import { useEffect, type ReactNode } from "react";
import { useLocation } from "react-router-dom";
import { useAuth } from "./AuthContext";
import { hasLevel } from "./token";

interface Props {
  /** Require a group with a level at or below this number (0 is the highest power). */
  maxLevel?: number;
  children: ReactNode;
}

export function RequireAuth({ maxLevel, children }: Props) {
  const { claims, signIn } = useAuth();
  const location = useLocation();

  useEffect(() => {
    if (!claims) signIn(location.pathname + location.search);
  }, [claims, signIn, location.pathname, location.search]);

  if (!claims) return <p>Taking you to sign-in…</p>;

  if (maxLevel !== undefined && !hasLevel(claims, maxLevel)) {
    return <p role="alert">You don't have access to this page.</p>;
  }

  return <>{children}</>;
}
```

Levels work like ranks, so "level 2 or better" means `level <= 2`. A user in `Editors` (level 2) and `Viewers` (level 5) passes `maxLevel={2}` and `maxLevel={5}` but not `maxLevel={1}`.

Keep your landing page public. A public home page with a "Sign in" button gives signed-out users, and users whose callback failed, somewhere to land that doesn't bounce them straight back to the gateway.

### 6. Calling your API

`src/sso/useAuthFetch.ts`

```ts
import { useCallback } from "react";
import { useAuth } from "./AuthContext";

/**
 * fetch() with the bearer token attached. A 401 from your backend (missing, expired or invalid
 * token) clears the session and starts a new sign-in. A 403 means the token was issued for a
 * different app and is surfaced as an error.
 */
export function useAuthFetch() {
  const { token, signIn, signOut } = useAuth();

  return useCallback(
    async <T,>(path: string, init: RequestInit = {}): Promise<T> => {
      const headers = new Headers(init.headers);
      if (token) headers.set("Authorization", `Bearer ${token}`);

      const res = await fetch(path, { ...init, headers });

      if (res.status === 401) {
        signOut();
        signIn(window.location.pathname);
        throw new Error("Your sign-in has expired.");
      }
      if (!res.ok) throw new Error(`Request failed (${res.status}).`);
      return (await res.json()) as T;
    },
    [token, signIn, signOut],
  );
}
```

The mock client's `GET /api/userinfo` is a handy first call. It answers in camelCase:

```ts
interface UserInfo {
  sub: string;
  email: string;
  tenantApp: string;
  groups: string[];
  levels: number[];
  groupLevels: { group: string; level: number }[];
  expiresAt: string; // ISO 8601
}
```

Its error bodies look like `{ "error": "token_expired", "message": "...", "loginUrl": "..." }`. The `error` values are `missing_token`, `token_expired`, `invalid_token` (all 401) and `wrong_app` (403). If your own backend follows the same shape you can branch on `error`. The helper above treats every 401 as "sign in again", which is right for all three.

### 7. Wire it together

`src/main.tsx`

```tsx
import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter, Link, Route, Routes, useNavigate } from "react-router-dom";
import { AuthProvider, useAuth } from "./sso/AuthContext";
import { Callback } from "./sso/Callback";
import { RequireAuth } from "./sso/RequireAuth";
import { shortGroupName } from "./sso/token";

function Home() {
  const { claims, signIn, signOut } = useAuth();
  const navigate = useNavigate();

  if (!claims) {
    return (
      <main>
        <h1>My app</h1>
        <button onClick={() => signIn("/")}>Sign in with SSO</button>
      </main>
    );
  }

  return (
    <main>
      <h1>Hello, {claims.email}</h1>
      <ul>
        {claims.groups.length === 0 && <li>No groups in this app</li>}
        {claims.groups.map((g, i) => (
          <li key={g}>
            {shortGroupName(claims, g)} (level {claims.levels[i]})
          </li>
        ))}
      </ul>
      <p><Link to="/reports">Reports</Link></p>
      <button onClick={() => { signOut(); navigate("/"); }}>Sign out</button>
    </main>
  );
}

ReactDOM.createRoot(document.getElementById("root")!).render(
  <React.StrictMode>
    <BrowserRouter>
      <AuthProvider>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/callback" element={<Callback />} />
          <Route
            path="/reports"
            element={
              <RequireAuth maxLevel={2}>
                <h1>Reports</h1>
              </RequireAuth>
            }
          />
        </Routes>
      </AuthProvider>
    </BrowserRouter>
  </React.StrictMode>,
);
```

Your static host has to serve `index.html` for `/callback`, or the redirect from the gateway will 404. Vite's dev server does this already. On Netlify, Vercel, nginx and similar hosts you need a rewrite rule that sends unknown paths to `index.html`.

## Try it locally with the mock client

The mock client doubles as a backend for the React app. Run the gateway and the mock client the way the README describes, then:

1. In `MockClient/appsettings.json`, set `MockClient:AppName` to `React Client`. The mock client only accepts tokens whose `tenant_app` equals that value.
2. In the gateway, sign in as the admin and open **Admin > Apps**. Register an app named `React Client` with return URL `http://localhost:5173/callback`.
3. Under **Admin > Groups**, add a group to that app (say `Editors`, level 2) and put a test user in it.
4. Proxy API calls through Vite. The mock client has no CORS policy, so a browser call from `localhost:5173` straight to `localhost:7200` would be blocked. A proxy makes the call same-origin. In `vite.config.ts`:

   ```ts
   import { defineConfig } from "vite";
   import react from "@vitejs/plugin-react";

   export default defineConfig({
     plugins: [react()],
     server: {
       port: 5173,
       proxy: {
         "/api": { target: "https://localhost:7200", secure: false }, // secure: false accepts the dev certificate
       },
     },
   });
   ```

5. Run `npm run dev`, open `http://localhost:5173`, press **Sign in with SSO**, and sign in as the test user. You should land back on the home page with the email and `Editors (level 2)` showing, and `useAuthFetch()("/api/userinfo")` should return the same data.

The gateway runs on HTTPS (`https://localhost:7096`) and redirects plain HTTP, but it will happily redirect the browser back to an `http://localhost:5173` callback, since that is only the registered return address.

## Expiry and sign-out

- Tokens last `JwtSettings:ExpiryHours` (9 by default). `AuthProvider` clears the session when `exp` passes, and `RequireAuth` then starts a new sign-in. Public pages just show the signed-out state.
- Signing out deletes the token from `sessionStorage`. The gateway has nothing to log out of. A user who signs out and clicks "Sign in" again gets the password form again, because there is no gateway session to reuse.
- A token that was already issued stays valid until it expires, even if an admin disables the user or removes them from a group afterwards. The gateway checks account status and groups only at sign-in. Backends that need faster revocation have to add their own check.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Gateway shows "We can't send you back to that app" (HTTP 400) | `returnUrl` doesn't match an enabled app. Check scheme, host, port and path against what's registered. A fragment or an existing `token` parameter in the URL is also rejected. Rejected attempts show up in the gateway's audit log. |
| Same page after you registered the app | The app is disabled, or the path differs (`/callback` vs `/auth/callback`). |
| Gateway form says "Too many failed sign-in attempts" | Rate limit: 5 failures per email and IP pair in 15 minutes, 20 per IP. Wait out the window. |
| Callback says "different app" | `VITE_SSO_APP_NAME` doesn't match the registered name, or the user came through another app's return URL. |
| Callback says the token has expired | The user sat on the gateway's page past the lifetime, or the clock on the machine is far off. |
| Callback runs but the user is signed out right away | Two copies of `AuthProvider`, or `sessionStorage` blocked by the browser. |
| Browser blocks calls to your API | CORS. The gateway's CORS policy only covers its own endpoints, and it has no JSON API your app can call. Add CORS to your backend for your React origin, or use a dev proxy. |
| Backend returns 401 `invalid_token` | The backend's `Issuer`, `Audience` or `SecretKey` differs from the gateway's `JwtSettings`. |
| Backend returns 403 `wrong_app` | The backend's expected app name differs from the token's `tenant_app`. |
| Infinite redirect between app and gateway | A protected route is the landing page for failed callbacks. Keep `/` and `/callback` public. |

## Before production

- Change `JwtSettings:SecretKey` on the gateway to a long random value, and give the same value only to the gateway and your backends. The key in the repository's `appsettings.json` is a placeholder. The gateway refuses to start with a key shorter than 32 bytes.
- Register the production callback (`https://app.example.com/callback`) in Admin > Apps. Use HTTPS, and keep the registered URL identical to `CALLBACK_URL`.
- Set `VITE_GATEWAY_URL` to the real gateway address.
- Verify tokens on the backend with the algorithm pinned to HS256, and check issuer, audience, expiry and `tenant_app`. Use the `sub` claim, not the email, as the key for a user's records.
- Don't log tokens or put them in analytics events. The gateway sends `Cache-Control: no-store` and `Referrer-Policy: no-referrer` on the redirect, and your callback should be just as careful.
