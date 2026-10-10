# Node.js / Express client guide

How to protect an Express app with the SSO gateway. The code below is meant to be copied as is: a small project with a login redirect, a callback that verifies the gateway's JWT, cookie-based sign-in for server-rendered pages, level and group checks, and a bearer-token API endpoint. It also includes unit tests that need no running gateway.

It works as a standalone web app, and the API part doubles as the backend for the [React client guide](./integration-react.md). For the exact claim contents see [JWT-CLAIMS.md](../JWT-CLAIMS.md).

Requirements: Node.js 20.6 or newer (for `--env-file`), Express 4 or 5.

## How it fits together

1. The user opens a protected page. Your app redirects the browser to `https://<gateway>/Auth/Login?returnUrl=<your callback URL>`.
2. The user signs in on the gateway's page. Your app never sees the password.
3. The gateway redirects the browser to `<your callback URL>?token=<jwt>`.
4. Your `/callback` route verifies the token, stores it in an `HttpOnly` cookie, and redirects to the page the user wanted. The token is gone from the address bar.
5. On every later request a middleware verifies the cookie and puts the user's claims on `req.user`.

Your Node server never contacts the gateway. Only the browser does, so there are no outbound calls to configure and no development certificate to trust from Node. The server's whole job is to check tokens against a shared secret.

The gateway keeps no session for client apps. There is no gateway logout, no token refresh and no userinfo endpoint. Signing out means clearing your cookie, and an expired token (9 hours by default) means the user signs in again.

## Register your app

An admin registers the app under **Admin > Apps** (`/Admin/TenantApps`):

- **Name:** `Node Client`. It becomes the `tenant_app` claim, and group names are stored as `[Name]-[Group]`.
- **Return URL:** `http://localhost:3000/callback`.

The gateway redirects only to an enabled, registered app. Scheme, host and port must match the registered URL, the path must match exactly (a trailing slash is ignored), and a fragment or an existing `token` query parameter is refused.

Then add a group to the app under **Admin > Groups** (say `Editors`, level 2) and put a test user in it. Levels run from 0 to 100, and **0 is the highest power**.

## Project setup

```bash
mkdir sso-node-client && cd sso-node-client
npm init -y
npm install express cookie-parser jsonwebtoken
mkdir src test
```

Replace the generated `package.json` with:

```json
{
  "name": "sso-node-client",
  "private": true,
  "type": "module",
  "engines": { "node": ">=20.6" },
  "scripts": {
    "start": "node --env-file=.env src/server.js",
    "dev": "node --env-file=.env --watch src/server.js",
    "test": "node --test"
  },
  "dependencies": {
    "cookie-parser": "^1.4.7",
    "express": "^5.1.0",
    "jsonwebtoken": "^9.0.2"
  }
}
```

Create `.env` (and add `.env` and `node_modules` to `.gitignore`):

```bash
PORT=3000
GATEWAY_URL=https://localhost:7096
SSO_APP_NAME="Node Client"
SSO_CALLBACK_URL=http://localhost:3000/callback
JWT_ISSUER=SSOGateway
JWT_AUDIENCE=SSOClientApps
JWT_SECRET=Your_Super_Secret_Key_Here_Make_It_Long
```

`JWT_ISSUER`, `JWT_AUDIENCE` and `JWT_SECRET` must equal the gateway's `JwtSettings` (`Gateway/appsettings.json`) character for character. `SSO_APP_NAME` must equal the name you registered. `SSO_CALLBACK_URL` must equal the registered return URL.

Quote any value that contains spaces or a `#`, because `--env-file` treats an unquoted `#` as the start of a comment.

The file layout:

```
sso-node-client/
├── .env
├── package.json
├── src/
│   ├── config.js
│   ├── sso.js
│   ├── html.js
│   ├── middleware.js
│   └── server.js
└── test/
    └── sso.test.js
```

### `src/config.js`

```js
function required(name) {
  const value = process.env[name];
  if (!value) throw new Error(`Missing environment variable ${name}`);
  return value;
}

const secret = required('JWT_SECRET');
// The gateway refuses to start with a shorter key, so a shorter one here is a copy mistake.
if (Buffer.byteLength(secret, 'utf8') < 32) {
  throw new Error('JWT_SECRET must be at least 32 bytes and identical to the gateway key.');
}

export const config = {
  port: Number(process.env.PORT ?? 3000),
  gatewayUrl: (process.env.GATEWAY_URL ?? 'https://localhost:7096').replace(/\/$/, ''),
  appName: required('SSO_APP_NAME'),
  callbackUrl: required('SSO_CALLBACK_URL'),
  jwt: {
    issuer: process.env.JWT_ISSUER ?? 'SSOGateway',
    audience: process.env.JWT_AUDIENCE ?? 'SSOClientApps',
    secret,
  },
  cookieSecure: process.env.NODE_ENV === 'production',
};
```

### `src/sso.js`

Everything that touches the token lives here: verification, claim shaping, the login URL and the permission helpers.

```js
import jwt from 'jsonwebtoken';
import { config } from './config.js';

/** Where to send the browser to sign in. SSO_CALLBACK_URL must be registered in Admin > Apps. */
export function loginUrl() {
  return `${config.gatewayUrl}/Auth/Login?returnUrl=${encodeURIComponent(config.callbackUrl)}`;
}

const asArray = (value) => (Array.isArray(value) ? value : value == null ? [] : [value]);

function toClaims(payload) {
  return {
    sub: String(payload.sub ?? ''),
    email: String(payload.email ?? ''),
    tenant_app: String(payload.tenant_app ?? ''),
    groups: asArray(payload.groups).map(String),   // "[AppName]-[GroupName]", this app only
    levels: asArray(payload.levels).map(Number),   // levels[i] belongs to groups[i]; 0 is the highest power
    exp: Number(payload.exp),                      // Unix seconds
  };
}

/**
 * Checks a gateway token: signature (HS256 only), issuer, audience, expiry, and that it was
 * issued for THIS app. Every app shares the gateway's key, issuer and audience, so the
 * tenant_app check is what stops a token for another app from being accepted here.
 *
 * Returns { ok: true, claims } or { ok: false, error } where error is
 * 'token_expired', 'invalid_token' or 'wrong_app'.
 */
export function verifyGatewayToken(token) {
  let payload;
  try {
    payload = jwt.verify(token, config.jwt.secret, {
      algorithms: ['HS256'],
      issuer: config.jwt.issuer,
      audience: config.jwt.audience,
      clockTolerance: 30, // seconds
    });
  } catch (err) {
    return { ok: false, error: err instanceof jwt.TokenExpiredError ? 'token_expired' : 'invalid_token' };
  }

  if (typeof payload === 'string') return { ok: false, error: 'invalid_token' };

  const claims = toClaims(payload);
  if (claims.tenant_app !== config.appName) return { ok: false, error: 'wrong_app' };
  return { ok: true, claims };
}

/** True when the user holds any group at or below maxLevel (a lower number means more power). */
export function hasLevel(claims, maxLevel) {
  return claims.levels.some((level) => level <= maxLevel);
}

/** The user's level in one group by short name ("Editors"), or null when they aren't in it. */
export function levelOfGroup(claims, shortName) {
  const i = claims.groups.indexOf(`${claims.tenant_app}-${shortName}`);
  return i === -1 ? null : (claims.levels[i] ?? null);
}

/** "Node Client-Editors" -> "Editors", for display. */
export function shortGroupName(claims, group) {
  const prefix = `${claims.tenant_app}-`;
  return group.startsWith(prefix) ? group.slice(prefix.length) : group;
}

/** The shape returned by GET /api/userinfo. Same as the mock client, so the React guide works against it. */
export function userInfo(claims) {
  return {
    sub: claims.sub,
    email: claims.email,
    tenantApp: claims.tenant_app,
    groups: claims.groups,
    levels: claims.levels,
    groupLevels: claims.groups.flatMap((group, i) =>
      i < claims.levels.length ? [{ group, level: claims.levels[i] }] : []),
    expiresAt: new Date(claims.exp * 1000).toISOString(),
  };
}

/** Only paths inside this app are allowed as a post-login destination, never another site. */
export function safeNext(value) {
  return typeof value === 'string' && /^\/(?![/\\])/.test(value) ? value : '/';
}
```

### `src/html.js`

A tiny page helper so the example needs no template engine. Always pass user-controlled values (the email, group names) through `esc`.

```js
const entities = { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' };

export const esc = (value) => String(value ?? '').replace(/[&<>"']/g, (c) => entities[c]);

export function page(title, body) {
  return `<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>${esc(title)}</title>
</head>
<body style="font-family: system-ui, sans-serif; max-width: 560px; margin: 3rem auto; padding: 0 1rem">
${body}
</body>
</html>`;
}

export function problem(title, message) {
  return page(title, `<h1>${esc(title)}</h1>
<p role="alert">${esc(message)}</p>
<p><a href="/login">Sign in with SSO</a></p>`);
}
```

### `src/middleware.js`

```js
import { config } from './config.js';
import { hasLevel, loginUrl, verifyGatewayToken } from './sso.js';
import { page } from './html.js';

export const TOKEN_COOKIE = 'sso_token';
export const NEXT_COOKIE = 'sso_next';

export const cookieBase = {
  httpOnly: true,
  sameSite: 'lax', // the gateway -> /callback redirect is a top-level GET, which Lax allows
  secure: config.cookieSecure,
  path: '/',
};

/** Web pages: reads the token cookie and sets req.user (the claims) or null. */
export function attachUser(req, res, next) {
  req.user = null;
  const token = req.cookies?.[TOKEN_COOKIE];
  if (token) {
    const result = verifyGatewayToken(token);
    if (result.ok) {
      req.user = result.claims;
    } else {
      res.clearCookie(TOKEN_COOKIE, cookieBase); // expired or tampered: drop it
    }
  }
  next();
}

/** Web pages: send signed-out users to the gateway, then bring them back to this URL. */
export function requireLogin(req, res, next) {
  if (req.user) return next();
  res.redirect(`/login?next=${encodeURIComponent(req.originalUrl)}`);
}

/** Web pages: signed in AND holding a group at or below maxLevel (0 is the highest power). */
export function requireLevel(maxLevel) {
  return (req, res, next) => {
    if (!req.user) return res.redirect(`/login?next=${encodeURIComponent(req.originalUrl)}`);
    if (!hasLevel(req.user, maxLevel)) {
      return res.status(403).send(page('No access', '<h1>No access</h1><p>Your groups don\'t allow this page.</p>'));
    }
    next();
  };
}

/** API: reads "Authorization: Bearer <token>" and answers with JSON errors. */
export function requireBearer(req, res, next) {
  const match = /^Bearer\s+(\S+)$/i.exec(req.get('Authorization') ?? '');

  if (!match) {
    return apiError(res, 'missing_token', "Send the gateway token as 'Authorization: Bearer <token>'.");
  }

  const result = verifyGatewayToken(match[1]);
  if (result.ok) {
    req.user = result.claims;
    return next();
  }

  if (result.error === 'wrong_app') {
    return res.status(403).json({ error: 'wrong_app', message: 'This token was issued for a different app.' });
  }

  return apiError(
    res,
    result.error,
    result.error === 'token_expired'
      ? 'The token has expired. Sign in again through the SSO gateway.'
      : 'The token could not be verified. Sign in again through the SSO gateway.',
  );
}

function apiError(res, error, message) {
  res.status(401);
  res.set('WWW-Authenticate',
    error === 'missing_token' ? 'Bearer' : `Bearer error="invalid_token", error_description="${message}"`);
  res.json({ error, message, loginUrl: loginUrl() });
}
```

### `src/server.js`

```js
import express from 'express';
import cookieParser from 'cookie-parser';
import { config } from './config.js';
import { esc, page, problem } from './html.js';
import {
  attachUser, requireBearer, requireLevel, cookieBase, NEXT_COOKIE, TOKEN_COOKIE,
} from './middleware.js';
import { loginUrl, safeNext, shortGroupName, userInfo, verifyGatewayToken } from './sso.js';

const app = express();
app.disable('x-powered-by');
app.use(cookieParser());

// ---- API: bearer token, JSON answers. Registered before attachUser, which only serves web pages.
app.get('/api/userinfo', requireBearer, (req, res) => res.json(userInfo(req.user)));

// ---- Web pages: cookie sign-in
app.use(attachUser);

app.get('/', (req, res) => {
  const user = req.user;
  if (!user) {
    return res.send(page('Node Client', '<h1>Node Client</h1><p><a href="/login">Sign in with SSO</a></p>'));
  }

  const groups = user.groups.length
    ? user.groups.map((g, i) => `<li>${esc(shortGroupName(user, g))} (level ${esc(user.levels[i])})</li>`).join('')
    : '<li>No groups in this app</li>';

  res.send(page('Signed in', `<h1>Hello, ${esc(user.email)}</h1>
<ul>${groups}</ul>
<p><a href="/reports">Reports</a> (needs level 2 or better)</p>
<form method="post" action="/logout"><button type="submit">Sign out</button></form>`));
});

// Remember where the user was going, then leave for the gateway.
app.get('/login', (req, res) => {
  res.cookie(NEXT_COOKIE, safeNext(req.query.next), { ...cookieBase, maxAge: 10 * 60 * 1000 });
  res.redirect(loginUrl());
});

// The gateway sends the browser here with ?token=...
app.get('/callback', (req, res) => {
  // The token sits in the URL, so keep this response out of caches and Referer headers.
  res.set({ 'Cache-Control': 'no-store', 'Referrer-Policy': 'no-referrer' });

  const token = typeof req.query.token === 'string' ? req.query.token : '';
  if (!token) {
    return res.status(400).send(problem('No sign-in token', 'The gateway did not send a token. Start again from the home page.'));
  }

  const result = verifyGatewayToken(token);
  if (!result.ok) {
    const failures = {
      token_expired: [401, 'Your sign-in has expired', 'The token is past its expiry time. Sign in again to get a new one.'],
      wrong_app: [403, 'Wrong app', 'This token was issued for a different app.'],
      invalid_token: [401, 'Sign-in token rejected', 'The token could not be verified. Sign in again.'],
    };
    const [status, title, message] = failures[result.error];
    return res.status(status).send(problem(title, message));
  }

  // The cookie lives exactly as long as the token does.
  res.cookie(TOKEN_COOKIE, token, { ...cookieBase, maxAge: Math.max(result.claims.exp * 1000 - Date.now(), 0) });

  const next = safeNext(req.cookies?.[NEXT_COOKIE]);
  res.clearCookie(NEXT_COOKIE, cookieBase);
  res.redirect(303, next); // 303 sends the browser to GET the destination, which drops the token from the URL
});

// A protected page: signed in and holding a group at level 2 or better.
app.get('/reports', requireLevel(2), (req, res) => {
  res.send(page('Reports', `<h1>Reports</h1><p>Welcome, ${esc(req.user.email)}.</p><p><a href="/">Home</a></p>`));
});

// The gateway has no session to end. Signing out just removes this app's cookie.
app.post('/logout', (_req, res) => {
  res.clearCookie(TOKEN_COOKIE, cookieBase);
  res.redirect(303, '/');
});

app.listen(config.port, () => {
  console.log(`Node Client listening on http://localhost:${config.port}`);
});
```

## Run it

1. Start the gateway: `cd Gateway && dotnet run --launch-profile https` (it listens on `https://localhost:7096`).
2. Register the app and a group as described in [Register your app](#register-your-app).
3. In the Node project: `npm run dev`.
4. Open `http://localhost:3000`, press **Sign in with SSO**, and sign in as the test user.

You should land back on the home page showing the email and `Editors (level 2)`. `/reports` opens for a user at level 2 or better and answers 403 for anyone else.

## Using it as an API (bearer tokens)

`GET /api/userinfo` takes the gateway token in an `Authorization` header and answers with the user's claims in JSON:

```bash
curl -i -H "Authorization: Bearer $TOKEN" http://localhost:3000/api/userinfo
```

To get a token for a quick test, sign in through the browser and copy the `sso_token` cookie value from the developer tools (Application > Cookies).

```json
{
  "sub": "5b0f6c1e-0d4c-4a1b-9d66-2a3f1c7e9a10",
  "email": "flow.user@example.test",
  "tenantApp": "Node Client",
  "groups": ["Node Client-Editors"],
  "levels": [2],
  "groupLevels": [{ "group": "Node Client-Editors", "level": 2 }],
  "expiresAt": "2026-10-10T20:00:00.000Z"
}
```

Failures use the same codes as the mock client:

| Status | `error` | Meaning |
| --- | --- | --- |
| 401 | `missing_token` | No `Authorization: Bearer` header. |
| 401 | `token_expired` | Signature is valid but `exp` has passed. Send the user to `loginUrl` in the body. |
| 401 | `invalid_token` | Bad signature, wrong algorithm, issuer or audience, or a garbled token. |
| 403 | `wrong_app` | The token is genuine but was issued for a different app. |

To protect your own API routes, reuse the middleware and read `req.user`:

```js
import { hasLevel } from './sso.js';

app.post('/api/reports', requireBearer, (req, res) => {
  if (!hasLevel(req.user, 2)) return res.status(403).json({ error: 'forbidden', message: 'Level 2 or better required.' });
  res.status(201).json({ createdBy: req.user.sub });
});
```

### As the backend for a React app

This server can be the backend that the [React client guide](./integration-react.md) calls. Change three things in `.env`:

```bash
SSO_APP_NAME="React Client"
SSO_CALLBACK_URL=http://localhost:5173/callback
```

Register `React Client` with return URL `http://localhost:5173/callback` in the gateway. The React app handles the callback itself, so this server's `/login` and `/callback` routes go unused, and `SSO_CALLBACK_URL` only feeds the `loginUrl` in 401 responses.

In the React project's `vite.config.ts`, proxy `/api` to this server. The proxy makes calls same-origin, so no CORS setup is needed:

```ts
server: { port: 5173, proxy: { '/api': 'http://localhost:3000' } }
```

If you would rather call the API from another origin, add CORS for that origin only (`npm install cors`) before the `/api/userinfo` route:

```js
import cors from 'cors';

app.use('/api', cors({
  origin: process.env.CORS_ORIGIN,            // e.g. https://app.example.com
  methods: ['GET', 'POST'],
  allowedHeaders: ['Authorization', 'Content-Type'],
}));
```

## Tests

These run without the gateway. They sign tokens locally with the shared secret, so they also show exactly what the verifier accepts and rejects.

`test/sso.test.js`

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import jwt from 'jsonwebtoken';

const SECRET = 'a-test-secret-that-is-at-least-32-bytes-long';

// config.js reads the environment when it is first imported, so set it before importing sso.js.
process.env.SSO_APP_NAME = 'Node Client';
process.env.SSO_CALLBACK_URL = 'http://localhost:3000/callback';
process.env.JWT_SECRET = SECRET;
process.env.JWT_ISSUER = 'SSOGateway';
process.env.JWT_AUDIENCE = 'SSOClientApps';

const { verifyGatewayToken, userInfo, safeNext, hasLevel, levelOfGroup } = await import('../src/sso.js');

const now = () => Math.floor(Date.now() / 1000);

const payload = (overrides = {}) => ({
  sub: 'user-1',
  email: 'flow.user@example.test',
  tenant_app: 'Node Client',
  groups: ['Node Client-Editors', 'Node Client-Viewers'],
  levels: [2, 5],
  iss: 'SSOGateway',
  aud: 'SSOClientApps',
  iat: now(),
  exp: now() + 3600,
  ...overrides,
});

const sign = (overrides, { secret = SECRET, algorithm = 'HS256' } = {}) =>
  jwt.sign(payload(overrides), secret, { algorithm });

test('accepts a token like the gateway issues', () => {
  const result = verifyGatewayToken(sign());
  assert.equal(result.ok, true);
  assert.deepEqual(result.claims.groups, ['Node Client-Editors', 'Node Client-Viewers']);
  assert.deepEqual(result.claims.levels, [2, 5]);
});

test('accepts a user with no groups in this app', () => {
  const result = verifyGatewayToken(sign({ groups: [], levels: [] }));
  assert.equal(result.ok, true);
  assert.deepEqual(result.claims.groups, []);
});

test('reports an expired token as token_expired', () => {
  const result = verifyGatewayToken(sign({ exp: now() - 3600 }));
  assert.deepEqual(result, { ok: false, error: 'token_expired' });
});

test('rejects a token signed with another key', () => {
  const result = verifyGatewayToken(sign({}, { secret: 'x'.repeat(40) }));
  assert.deepEqual(result, { ok: false, error: 'invalid_token' });
});

test('rejects an algorithm other than HS256', () => {
  const result = verifyGatewayToken(sign({}, { algorithm: 'HS512' }));
  assert.deepEqual(result, { ok: false, error: 'invalid_token' });
});

test('rejects an unsigned (alg none) token', () => {
  const b64 = (o) => Buffer.from(JSON.stringify(o)).toString('base64url');
  const unsigned = `${b64({ alg: 'none', typ: 'JWT' })}.${b64(payload())}.`;
  assert.deepEqual(verifyGatewayToken(unsigned), { ok: false, error: 'invalid_token' });
});

test('rejects a wrong issuer and a wrong audience', () => {
  assert.equal(verifyGatewayToken(sign({ iss: 'SomeoneElse' })).error, 'invalid_token');
  assert.equal(verifyGatewayToken(sign({ aud: 'OtherAudience' })).error, 'invalid_token');
});

test('rejects a genuine token issued for another app', () => {
  const result = verifyGatewayToken(sign({ tenant_app: 'Other App' }));
  assert.deepEqual(result, { ok: false, error: 'wrong_app' });
});

test('rejects garbage', () => {
  assert.equal(verifyGatewayToken('not-a-jwt').error, 'invalid_token');
});

test('level helpers treat 0 as the highest power', () => {
  const { claims } = verifyGatewayToken(sign());
  assert.equal(hasLevel(claims, 2), true);   // Editors is level 2
  assert.equal(hasLevel(claims, 1), false);
  assert.equal(levelOfGroup(claims, 'Viewers'), 5);
  assert.equal(levelOfGroup(claims, 'Admins'), null);
});

test('userInfo has the shape the React guide expects', () => {
  const { claims } = verifyGatewayToken(sign());
  const info = userInfo(claims);
  assert.equal(info.tenantApp, 'Node Client');
  assert.deepEqual(info.groupLevels[0], { group: 'Node Client-Editors', level: 2 });
  assert.match(info.expiresAt, /^\d{4}-\d{2}-\d{2}T/);
});

test('safeNext allows only paths inside this app', () => {
  assert.equal(safeNext('/reports?x=1'), '/reports?x=1');
  assert.equal(safeNext('//evil.example'), '/');
  assert.equal(safeNext('/\\evil.example'), '/');
  assert.equal(safeNext('https://evil.example'), '/');
  assert.equal(safeNext(undefined), '/');
});
```

Run them with `npm test`.

## Expiry and sign-out

- The cookie's lifetime equals the token's remaining lifetime. When it runs out the browser drops the cookie, and the next protected request redirects to the gateway.
- `POST /logout` clears the cookie. Because the gateway has no session, the next "Sign in" shows the password form again.
- A token that has been issued stays valid until it expires, even if an admin disables the user or removes them from a group afterwards. The gateway checks status and groups only at sign-in. If you need faster revocation, add your own check (a deny list keyed by `sub`, or a shorter-lived cookie that forces a new sign-in sooner).

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Gateway shows "We can't send you back to that app" (HTTP 400) | `SSO_CALLBACK_URL` doesn't match an enabled app. Compare scheme, host, port and path with Admin > Apps. A fragment or `token` parameter in the URL is also rejected. |
| Callback shows "Sign-in token rejected" | `JWT_SECRET`, `JWT_ISSUER` or `JWT_AUDIENCE` differs from the gateway's `JwtSettings`. Look for trailing spaces, quotes that ended up in the value, or a `#` cutting the secret short in `.env`. |
| Callback shows "Wrong app" | `SSO_APP_NAME` differs from the registered name. Names are compared exactly, including case. |
| Callback shows "Your sign-in has expired" right away | The server clock is far off. The verifier allows 30 seconds of drift. |
| Sign-in succeeds but you're asked to sign in again on the next page | The cookie isn't being kept. In production `secure: true` needs HTTPS. Behind a proxy, make sure the browser sees an `https://` address. |
| `/callback` returns 404 | The registered return URL path differs from the route (`/callback` vs `/auth/callback`). |
| Gateway form says "Too many failed sign-in attempts" | Login rate limit: 5 failures per email and IP in 15 minutes, 20 per IP. Wait for the window to pass. |
| API call from a browser fails with a CORS error | Add the CORS snippet above, or use a dev proxy. The gateway's own CORS policy doesn't apply to your server. |
| Server exits at startup with "JWT_SECRET must be at least 32 bytes" | The key was copied wrong, or `.env` wasn't loaded. Start through `npm start` or `npm run dev` so `--env-file` is applied. |

## Before production

- Change `JwtSettings:SecretKey` on the gateway to a long random value and give it only to the gateway and your servers, through environment variables or a secrets manager. The key in the repository's `appsettings.json` is a placeholder.
- Register your production callback (`https://app.example.com/callback`) in Admin > Apps, and set `SSO_CALLBACK_URL` to the same value. Because the callback is configured explicitly, it stays correct behind a reverse proxy.
- Set `NODE_ENV=production` so the cookie gets the `Secure` flag, and serve the app over HTTPS.
- Keep the algorithm pinned to HS256 and keep the `tenant_app` check. Both are in `verifyGatewayToken`.
- Use the `sub` claim, not the email, as the key for a user's records.
- Don't log tokens, and don't print the `Authorization` header in request logs.
- Add `helmet` or an equivalent for standard security headers.
- If the app runs several instances, the cookie approach needs no shared session store, because each instance verifies the token on its own.
