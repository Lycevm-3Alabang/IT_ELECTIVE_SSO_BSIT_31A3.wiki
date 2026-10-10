# Integration Guide: PHP Client

This guide shows how to connect a **PHP** web app to the SSO gateway, with complete code. It uses plain PHP 8.1+ with native sessions and one library, `firebase/php-jwt`, so the same steps carry over to Laravel, Symfony, Slim or any other framework.

The idea:

1. Your app sends the user to the gateway to sign in.
2. The gateway sends the user back to your **callback** with a signed JWT in `?token=`.
3. Your app **verifies** the JWT and stores the user's claims in a normal **PHP session**.
4. From then on your pages read the session. The token isn't needed again until the session ends.

Your PHP code never makes an HTTP request to the gateway. Everything happens through browser redirects, and the token is checked locally with the shared secret. That means there are no TLS or certificate issues between the two servers.

Related pages: [overview](./README.md) · [architecture](./architecture.md) · [JWT claims](./jwt-claims.md) · [error codes](./error-codes.md) · [ASP.NET MVC guide](./integration-aspnet-mvc.md)

> The code follows the gateway's behaviour as implemented in this repository. It has not been run as a separate project, so test it once and adjust for your PHP and library versions.

---

## 1. Flow diagram

### 1.1 Sign-in

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant P as PHP client
    participant G as SSO gateway

    B->>P: GET /dashboard.php (no session)
    P-->>B: 302 to /login.php?return=/dashboard.php
    B->>P: GET /login.php
    P->>P: Create random "state", keep state + local return path in the session
    P-->>B: 302 to gateway /Auth/Login?returnUrl=<callback>?state=<state>
    B->>G: GET /Auth/Login?returnUrl=...
    G->>G: Is the callback address registered and enabled?
    G-->>B: Login form: "Sign in to PHP Client"
    B->>G: POST email + password
    G->>G: Validate, rate limit, check password, load this app's groups, sign JWT
    G-->>B: 302 to <callback>?state=<state>&token=<JWT>
    B->>P: GET /callback.php?state=...&token=...
    P->>P: 1. state matches the session?
    P->>P: 2. Verify signature, issuer, audience, expiry
    P->>P: 3. tenant_app equals this app's name?
    P->>P: 4. New session id, store claims, set session end = token exp
    P-->>B: 302 to /dashboard.php (token no longer in the URL)
    B->>P: GET /dashboard.php (session cookie)
    P-->>B: Page showing the claims
```

### 1.2 Decisions inside the callback

```mermaid
flowchart TD
    A["GET /callback.php"] --> B{token present?}
    B -- No --> E1["400 'No sign-in token'"]
    B -- Yes --> C{state matches session?}
    C -- No --> E2["400 'Sign-in could not be confirmed'"]
    C -- Yes --> D{Signature, issuer, audience valid?}
    D -- No --> E3["401 'Token rejected'"]
    D -- Yes --> F{Expired?}
    F -- Yes --> E4["401 'Sign-in expired' + Login button"]
    F -- No --> G{tenant_app is this app?}
    G -- No --> E5["403 'Wrong app'"]
    G -- Yes --> H["Regenerate session id, store claims"]
    H --> I["302 to the local return path or /dashboard.php"]
```

### 1.3 Logout

```mermaid
sequenceDiagram
    participant B as Browser
    participant P as PHP client
    B->>P: POST /logout.php (CSRF token)
    P->>P: Clear and destroy the session, expire the cookie
    P-->>B: 302 to /
    Note over B,P: The gateway keeps no session for client sign-ins,<br/>so there is nothing to sign out of there.<br/>Signing in again asks for the password again.
```

---

## 2. Before you start

### 2.1 Register the app in the gateway

1. Sign in to the gateway as admin (see the main README).
2. **Admin > Apps > Create**.
3. **Name:** `PHP Client` (the same name goes in the PHP config).
4. **Return URL:** `http://localhost:8000/callback.php` (the exact callback address of your app).
5. Optional: **Admin > Groups** to create groups for this app (for example `Editors`, level 2), then assign users to them.

The gateway approves a return URL when the **scheme, host, port and path** match the registered one. Path matching is case-sensitive, so `/callback.php` and `/Callback.php` are different. A query string such as `?state=...` is allowed and is preserved; the gateway adds `token` to it.

> `http://` is fine for local testing. In production use `https://`: the token travels in the URL.

### 2.2 Requirements

- PHP 8.1 or newer (uses enums and `readonly` properties)
- [Composer](https://getcomposer.org/)
- Extensions: `json` (enabled by default)

### 2.3 Project layout

```
php-client/
├── composer.json
├── config.php
├── src/
│   ├── helpers.php          config(), e(), page_start(), render_error()
│   ├── TokenVerifier.php    verifies the gateway JWT
│   └── Auth.php             session handling, login start, claims, access checks
└── public/                  web root
    ├── index.php            home page
    ├── login.php            starts sign-in
    ├── callback.php         receives the token
    ├── logout.php           ends the local session
    ├── dashboard.php        reads the claims
    └── manage.php           needs level 0 or 1
```

Only `public/` is served by the web server. The config file and the library code stay outside the web root.

---

## 3. Setup

### 3.1 `composer.json`

```json
{
  "name": "example/php-sso-client",
  "require": {
    "php": ">=8.1",
    "firebase/php-jwt": "^6.10"
  },
  "autoload": {
    "psr-4": { "App\\": "src/" },
    "files": [ "src/helpers.php" ]
  }
}
```

```bash
composer install
```

### 3.2 `config.php`

```php
<?php
declare(strict_types=1);

// Values must match the gateway. Prefer environment variables for the secret.
return [
    // Where the gateway runs (the browser is sent here, PHP never calls it).
    'gateway_base_url' => getenv('SSO_GATEWAY_URL') ?: 'https://localhost:7096',

    // The Name registered in Admin > Apps, exactly (case and spaces).
    // It is compared with the token's "tenant_app" claim.
    'app_name' => 'PHP Client',

    // The Return URL registered in Admin > Apps. "state" is added at runtime.
    'callback_url' => getenv('SSO_CALLBACK_URL') ?: 'http://localhost:8000/callback.php',

    // Same values as the gateway's JwtSettings.
    'jwt' => [
        'issuer'     => 'SSOGateway',
        'audience'   => 'SSOClientApps',
        'secret_key' => getenv('SSO_JWT_SECRET') ?: 'Your_Super_Secret_Key_Here_Make_It_Long',
    ],

    // Allowed clock difference between the gateway and this server.
    'leeway_seconds' => 30,

    // How long PHP keeps session files (should be at least the token lifetime: 9 h by default).
    'session_lifetime_seconds' => 32400,
];
```

| Setting | Must match |
| --- | --- |
| `gateway_base_url` | The address the gateway runs on |
| `app_name` | The **Name** registered in **Admin > Apps** |
| `callback_url` | The **Return URL** registered in **Admin > Apps** |
| `jwt.issuer`, `audience`, `secret_key` | The gateway's `JwtSettings`, identical. The key must be at least 32 bytes |

> The default key above is the gateway's development value. For anything real, use a long random key from the environment or a secret store, never from source control.

---

## 4. `src/helpers.php`

```php
<?php
declare(strict_types=1);

/** Loads config.php once. */
function config(): array
{
    static $config = null;
    return $config ??= require __DIR__ . '/../config.php';
}

/** Escapes text for HTML output. Use it for every value that comes from a token or a request. */
function e(?string $value): string
{
    return htmlspecialchars($value ?? '', ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}

function page_start(string $title): void
{
    echo '<!DOCTYPE html><html lang="en"><head><meta charset="utf-8">'
       . '<meta name="viewport" content="width=device-width, initial-scale=1">'
       . '<title>' . e($title) . '</title>'
       . '<style>body{font-family:system-ui,sans-serif;max-width:640px;margin:40px auto;padding:0 16px}'
       . '.box{padding:16px;border-radius:8px}.err{background:#fdecec;color:#a00000}'
       . '.warn{background:#fff6dd;color:#7a5a00}.btn{display:inline-block;padding:8px 16px;'
       . 'background:#1d4ed8;color:#fff;text-decoration:none;border:0;border-radius:6px;cursor:pointer}'
       . 'table{border-collapse:collapse}td,th{border:1px solid #ccc;padding:4px 10px;text-align:left}'
       . 'nav{display:flex;gap:12px;align-items:center;margin-bottom:24px}</style></head><body>';
}

function page_end(): void
{
    echo '</body></html>';
}

/** Shows an error page with a status code and stops. */
function render_error(int $status, string $title, string $message, bool $showLogin = false): never
{
    http_response_code($status);
    page_start($title);
    echo '<div class="box err"><h1>' . e($title) . '</h1><p>' . e($message) . '</p></div>';
    if ($showLogin) {
        echo '<p><a class="btn" href="/login.php">Login with SSO</a></p>';
    }
    page_end();
    exit;
}
```

---

## 5. `src/TokenVerifier.php`

`firebase/php-jwt` checks the signature and the `exp` / `nbf` / `iat` times. It does **not** check issuer, audience or `tenant_app`, so this class does it.

```php
<?php
declare(strict_types=1);

namespace App;

use Firebase\JWT\ExpiredException;
use Firebase\JWT\JWT;
use Firebase\JWT\Key;
use RuntimeException;
use Throwable;

enum TokenStatus
{
    case Valid;
    case Invalid;
    case Expired;
    case WrongApp;
}

final class TokenResult
{
    /**
     * @param array{sub:string,email:string,tenant_app:string,groups:list<string>,levels:list<int>,exp:int}|null $claims
     */
    public function __construct(
        public readonly TokenStatus $status,
        public readonly ?array $claims = null,
    ) {
    }
}

final class TokenVerifier
{
    private const MIN_KEY_BYTES = 32;

    public function __construct(private readonly array $config)
    {
        if (strlen($config['jwt']['secret_key']) < self::MIN_KEY_BYTES) {
            // Fail loudly rather than accept tokens with a weak key.
            throw new RuntimeException('JWT secret key must be at least 32 bytes and identical to the gateway key.');
        }
    }

    public function verify(string $token): TokenResult
    {
        JWT::$leeway = (int) $this->config['leeway_seconds'];

        try {
            // Only HS256 is accepted: the algorithm comes from our Key object, never from the token header.
            $claims = JWT::decode($token, new Key($this->config['jwt']['secret_key'], 'HS256'));
        } catch (ExpiredException) {
            return new TokenResult(TokenStatus::Expired);
        } catch (Throwable) {
            // Bad signature, malformed token, not yet valid, and so on.
            return new TokenResult(TokenStatus::Invalid);
        }

        // Issuer and audience.
        if (($claims->iss ?? null) !== $this->config['jwt']['issuer']
            || !in_array($this->config['jwt']['audience'], (array) ($claims->aud ?? []), true)) {
            return new TokenResult(TokenStatus::Invalid);
        }

        // Every app shares issuer, audience and key, so this claim is what ties a token to THIS app.
        if (($claims->tenant_app ?? null) !== $this->config['app_name']) {
            return new TokenResult(TokenStatus::WrongApp);
        }

        // Shape checks. "groups" and "levels" are parallel arrays: levels[i] belongs to groups[i].
        $groups = $claims->groups ?? [];
        $levels = $claims->levels ?? [];

        if (!is_string($claims->sub ?? null)
            || !is_string($claims->email ?? null)
            || !is_int($claims->exp ?? null)
            || !is_array($groups)
            || !is_array($levels)
            || count($groups) !== count($levels)) {
            return new TokenResult(TokenStatus::Invalid);
        }

        return new TokenResult(TokenStatus::Valid, [
            'sub'        => $claims->sub,
            'email'      => $claims->email,
            'tenant_app' => $claims->tenant_app,
            'groups'     => array_values(array_map('strval', $groups)),
            'levels'     => array_values(array_map('intval', $levels)),
            'exp'        => $claims->exp,
        ]);
    }
}
```

---

## 6. `src/Auth.php`

Session handling, starting a sign-in, reading the claims and access checks.

```php
<?php
declare(strict_types=1);

namespace App;

final class Auth
{
    /** Starts the PHP session with safe cookie settings. Call first on every page. */
    public static function start(): void
    {
        if (session_status() === PHP_SESSION_ACTIVE) {
            return;
        }

        $config = config();
        $secure = str_starts_with($config['callback_url'], 'https://');

        // PHP deletes idle session files after this long. It must not be shorter than the token lifetime.
        ini_set('session.gc_maxlifetime', (string) $config['session_lifetime_seconds']);
        ini_set('session.use_strict_mode', '1');

        session_name('phpclient_session');
        session_set_cookie_params([
            'lifetime' => 0,          // browser-session cookie
            'path'     => '/',
            'secure'   => $secure,
            'httponly' => true,
            'samesite' => 'Lax',      // the return trip from the gateway is a top-level GET, which Lax allows
        ]);

        session_start();
    }

    // ------------------------------------------------------------------ start sign-in

    /** Sends the browser to the gateway. $returnPath is where the user was going (local path only). */
    public static function beginLogin(?string $returnPath): never
    {
        $config = config();

        // Random value that must come back unchanged with the token (protects against login CSRF).
        $state = bin2hex(random_bytes(32));
        $_SESSION['sso_state'] = $state;

        if ($returnPath !== null && self::isLocalPath($returnPath)) {
            $_SESSION['sso_return'] = $returnPath;
        } else {
            unset($_SESSION['sso_return']);
        }

        // Registered callback + our state. The gateway keeps the query string and adds "token" to it.
        $separator = str_contains($config['callback_url'], '?') ? '&' : '?';
        $callback  = $config['callback_url'] . $separator . http_build_query(['state' => $state]);

        $url = rtrim($config['gateway_base_url'], '/')
             . '/Auth/Login?returnUrl=' . rawurlencode($callback);

        header('Location: ' . $url, true, 302);
        exit;
    }

    /** Only same-site paths such as "/dashboard.php?x=1". Blocks "//evil.example" and "\\evil.example". */
    public static function isLocalPath(string $path): bool
    {
        return $path !== ''
            && $path[0] === '/'
            && !str_starts_with($path, '//')
            && !str_contains($path, '\\')
            && !preg_match('/[\r\n]/', $path);
    }

    // ------------------------------------------------------------------ session

    /** Creates the local session from verified claims. */
    public static function signIn(array $claims): void
    {
        // New session id after a privilege change prevents session fixation.
        session_regenerate_id(true);

        $_SESSION['user'] = [
            'sub'        => $claims['sub'],
            'email'      => $claims['email'],
            'tenant_app' => $claims['tenant_app'],
            'groups'     => $claims['groups'],
            'levels'     => $claims['levels'],
        ];

        // The gateway has no refresh tokens, so the session must end when the token would have.
        $_SESSION['expires_at'] = $claims['exp'];

        // One CSRF token per session, used by the logout form.
        $_SESSION['csrf'] = bin2hex(random_bytes(32));
    }

    /** The signed-in user's claims, or null. An expired session counts as signed out. */
    public static function user(): ?array
    {
        if (!isset($_SESSION['user'], $_SESSION['expires_at'])) {
            return null;
        }

        if (time() >= (int) $_SESSION['expires_at']) {
            self::clear();
            return null;
        }

        return $_SESSION['user'];
    }

    public static function expiresAt(): ?int
    {
        return isset($_SESSION['expires_at']) ? (int) $_SESSION['expires_at'] : null;
    }

    public static function csrfToken(): string
    {
        return (string) ($_SESSION['csrf'] ?? '');
    }

    public static function logout(): void
    {
        self::clear();
    }

    private static function clear(): void
    {
        $_SESSION = [];

        if (ini_get('session.use_cookies')) {
            $p = session_get_cookie_params();
            setcookie(session_name(), '', [
                'expires'  => time() - 42000,
                'path'     => $p['path'],
                'domain'   => $p['domain'],
                'secure'   => $p['secure'],
                'httponly' => $p['httponly'],
                'samesite' => $p['samesite'] ?: 'Lax',
            ]);
        }

        if (session_status() === PHP_SESSION_ACTIVE) {
            session_destroy();
        }
    }

    // ------------------------------------------------------------------ access checks

    /** Redirects to the sign-in flow when nobody is signed in. Returns the user otherwise. */
    public static function requireLogin(): array
    {
        $user = self::user();
        if ($user !== null) {
            return $user;
        }

        // Make sure a session exists to hold state, then go to /login.php, remembering the wanted page.
        $wanted = $_SERVER['REQUEST_URI'] ?? '/dashboard.php';
        header('Location: /login.php?return=' . rawurlencode($wanted), true, 302);
        exit;
    }

    /** Pairs groups[i] with levels[i]. */
    public static function memberships(array $user): array
    {
        return array_map(
            static fn(string $group, int $level): array => ['group' => $group, 'level' => $level],
            $user['groups'],
            $user['levels'],
        );
    }

    /** The strongest power held in this app. 0 is the HIGHEST power, so lower is stronger. Null if no groups. */
    public static function bestLevel(array $user): ?int
    {
        return $user['levels'] === [] ? null : min($user['levels']);
    }

    /** True when the user is in the named group. Names are stored as "[AppName]-[GroupName]". */
    public static function inGroup(array $user, string $group): bool
    {
        return in_array($group, $user['groups'], true);
    }

    /** Requires a signed-in user whose strongest level is at most $maxLevel (0 = highest power). */
    public static function requireLevel(int $maxLevel): array
    {
        $user = self::requireLogin();
        $best = self::bestLevel($user);

        if ($best === null || $best > $maxLevel) {
            render_error(
                403,
                'Access denied',
                'You are signed in, but your groups don\'t allow you to open this page.'
            );
        }

        return $user;
    }
}
```

---

## 7. Pages (`public/`)

### `public/login.php`: start sign-in

```php
<?php
declare(strict_types=1);

require __DIR__ . '/../vendor/autoload.php';

use App\Auth;

Auth::start();

$return = isset($_GET['return']) && is_string($_GET['return']) ? $_GET['return'] : null;

Auth::beginLogin($return);   // redirects to the gateway and exits
```

### `public/callback.php`: the gateway sends the user back here

```php
<?php
declare(strict_types=1);

require __DIR__ . '/../vendor/autoload.php';

use App\Auth;
use App\TokenStatus;
use App\TokenVerifier;

// The token is in the URL: keep this response out of caches and Referer headers.
header('Cache-Control: no-store');
header('Referrer-Policy: no-referrer');

Auth::start();

$token = $_GET['token'] ?? null;
$state = $_GET['state'] ?? null;

// Read, then always clear. A state value works once.
$expectedState = $_SESSION['sso_state'] ?? null;
$wantedPath    = $_SESSION['sso_return'] ?? null;
unset($_SESSION['sso_state'], $_SESSION['sso_return']);

if (!is_string($token) || $token === '') {
    render_error(400, 'No sign-in token', 'The gateway did not send a token. Start again.', true);
}

if (!is_string($expectedState) || !is_string($state) || !hash_equals($expectedState, $state)) {
    error_log('SSO callback rejected: state missing or different.');
    render_error(
        400,
        'Sign-in could not be confirmed',
        'This sign-in was not started from this browser, or it took too long. Start again.',
        true
    );
}

$result = (new TokenVerifier(config()))->verify($token);

switch ($result->status) {
    case TokenStatus::Expired:
        render_error(401, 'Your sign-in has expired', 'The token is past its expiry time. Sign in again to get a new one.', true);

    case TokenStatus::WrongApp:
        error_log('SSO callback rejected: token was issued for a different app.');
        render_error(403, 'Wrong app', 'This token was issued for a different app.');

    case TokenStatus::Invalid:
        error_log('SSO callback rejected: token could not be verified.');
        render_error(401, 'Sign-in token rejected', 'The token could not be verified. Sign in again.', true);

    case TokenStatus::Valid:
        break;
}

// Valid: create the local session.
Auth::signIn($result->claims);

// Redirect so the token disappears from the address bar and browser history.
$destination = is_string($wantedPath) && Auth::isLocalPath($wantedPath) ? $wantedPath : '/dashboard.php';
header('Location: ' . $destination, true, 302);
exit;
```

### `public/logout.php`: end the local session (POST only)

```php
<?php
declare(strict_types=1);

require __DIR__ . '/../vendor/autoload.php';

use App\Auth;

Auth::start();

if ($_SERVER['REQUEST_METHOD'] !== 'POST') {
    header('Location: /', true, 302);
    exit;
}

$sent = $_POST['csrf'] ?? '';
if (!is_string($sent) || Auth::csrfToken() === '' || !hash_equals(Auth::csrfToken(), $sent)) {
    render_error(400, 'Request rejected', 'The logout request could not be verified. Go back and try again.');
}

// Ends THIS app's session only. The gateway keeps no session for client sign-ins, so there is
// nothing to sign out of there: signing in again will ask for the password again.
Auth::logout();

header('Location: /', true, 302);
exit;
```

### `public/index.php`: home page

```php
<?php
declare(strict_types=1);

require __DIR__ . '/../vendor/autoload.php';

use App\Auth;

Auth::start();
$user = Auth::user();

page_start('PHP Client');
?>
<nav>
    <strong>PHP Client</strong>
    <?php if ($user): ?>
        <a href="/dashboard.php">Dashboard</a>
        <span><?= e($user['email']) ?></span>
        <form method="post" action="/logout.php" style="display:inline">
            <input type="hidden" name="csrf" value="<?= e(Auth::csrfToken()) ?>">
            <button class="btn" type="submit">Log out</button>
        </form>
    <?php else: ?>
        <a class="btn" href="/login.php">Login with SSO</a>
    <?php endif; ?>
</nav>

<h1>Welcome</h1>
<?php if ($user): ?>
    <p>You are signed in as <strong><?= e($user['email']) ?></strong>.</p>
<?php else: ?>
    <p>This is a client app registered with the SSO gateway.</p>
<?php endif; ?>
<?php page_end();
```

### `public/dashboard.php`: reading the claims

```php
<?php
declare(strict_types=1);

require __DIR__ . '/../vendor/autoload.php';

use App\Auth;

Auth::start();
$user = Auth::requireLogin();            // redirects to /login.php when not signed in

$memberships = Auth::memberships($user); // groups[i] paired with levels[i]
$best        = Auth::bestLevel($user);
$expiresAt   = Auth::expiresAt();

page_start('Dashboard');
?>
<nav>
    <a href="/">Home</a>
    <a href="/manage.php">Manage (level 0 or 1)</a>
    <form method="post" action="/logout.php" style="display:inline">
        <input type="hidden" name="csrf" value="<?= e(Auth::csrfToken()) ?>">
        <button class="btn" type="submit">Log out</button>
    </form>
</nav>

<h1>Dashboard</h1>

<table>
    <tr><th>Email</th><td><?= e($user['email']) ?></td></tr>
    <tr><th>User id (sub)</th><td><code><?= e($user['sub']) ?></code></td></tr>
    <tr><th>App (tenant_app)</th><td><?= e($user['tenant_app']) ?></td></tr>
    <tr><th>Strongest level</th><td><?= $best === null ? 'none (no groups in this app)' : (int) $best ?></td></tr>
    <tr><th>Session ends</th><td><?= $expiresAt ? e(date('Y-m-d H:i:s', $expiresAt)) : 'unknown' ?></td></tr>
</table>

<h2>Groups</h2>
<?php if ($memberships === []): ?>
    <p>You are not in any group of this app.</p>
<?php else: ?>
    <table>
        <tr><th>Group</th><th>Level</th></tr>
        <?php foreach ($memberships as $m): ?>
            <tr><td><?= e($m['group']) ?></td><td><?= (int) $m['level'] ?></td></tr>
        <?php endforeach; ?>
    </table>
    <p>Level 0 is the highest power. Higher numbers mean less.</p>
<?php endif; ?>

<?php if (Auth::inGroup($user, 'PHP Client-Editors')): ?>
    <p><strong>You are an Editor.</strong> Editing tools would appear here.</p>
<?php endif; ?>
<?php page_end();
```

### `public/manage.php`: restricted by power level

```php
<?php
declare(strict_types=1);

require __DIR__ . '/../vendor/autoload.php';

use App\Auth;

Auth::start();
$user = Auth::requireLevel(1);   // needs a group with level 0 or 1 (0 = highest power)

page_start('Manage');
?>
<p><a href="/dashboard.php">&larr; Dashboard</a></p>
<h1>Manage</h1>
<p>You hold a level 0 or 1 group, so you can see this page.</p>
<?php page_end();
```

An empty `groups` array is not an error: the user is known to the gateway but is in no group of your app. `Auth::bestLevel()` returns `null` in that case and `requireLevel()` denies access. Decide whether "no group" should mean "no access" or "basic access" for your app.

---

## 8. Run it

1. Start the gateway: `cd Gateway && dotnet run --launch-profile https` (https://localhost:7096).
2. Register **PHP Client** with return URL `http://localhost:8000/callback.php` (section 2.1). Create a group for it, create a user, and add them to the group.
3. In the PHP project:

```bash
composer install
php -S localhost:8000 -t public
```

4. Open `http://localhost:8000/dashboard.php`. You are sent to the gateway, which shows **Sign in to PHP Client**.
5. Sign in. You land on the dashboard showing your email, your groups and their levels.
6. Try `/manage.php` (needs level 0 or 1) and **Log out**.

Things to try on purpose:

| Try this | Expected result |
| --- | --- |
| Change `callback_url` to an address that isn't registered | The gateway shows "We can't send you back to that app" |
| Change `app_name` to something else | Callback shows **Wrong app** (403) |
| Change `secret_key` in PHP only | Callback shows **Sign-in token rejected** (401) |
| Open `/callback.php?token=abc` directly | **Sign-in could not be confirmed** (no matching state) |
| Disable the app in **Admin > Apps** and sign in again | The gateway refuses the redirect |
| Set `JwtSettings:ExpiryHours` very low in the gateway | Callback shows **Your sign-in has expired**; an existing session ends at the token's expiry |

---

## 9. Using a framework

The pieces map directly:

| This guide | Laravel | Symfony | Slim / others |
| --- | --- | --- | --- |
| `login.php` | Route + controller that creates `state` and redirects | Controller | Route handler |
| `callback.php` | Route that verifies the token, then `Auth::login()` / session | Controller + token storage | Route handler |
| `TokenVerifier` | A service in the container (inject config) | Service | Service |
| `Auth::requireLogin()` | `auth` middleware | Firewall / voter | Middleware |
| `Auth::requireLevel()` | Gate or policy using `levels` | Voter | Middleware |
| `$_SESSION` | The framework session | The framework session | PSR-7 session middleware |

Keep the same rules: verify signature, issuer, audience, expiry and `tenant_app`; check `state`; end the session at the token's `exp`; redirect after the callback.

---

## 10. Notes and security checklist

- **Verify everything.** Signature, issuer, audience, expiry **and** `tenant_app`. The library handles the signature and times only. All apps share the key, so `tenant_app` is what stops a token for another app being accepted here.
- **Pin the algorithm.** `new Key($secret, 'HS256')` means the token header can't choose a weaker algorithm.
- **Check `state`.** It stops someone tricking a browser into finishing a sign-in that they started. The gateway preserves the callback's query string, so `state` returns next to the token.
- **Use the session, not the token.** The token is never stored; only the claims are.
- **The session ends with the token.** There are no refresh tokens. `expires_at` is checked on every request, and `session.gc_maxlifetime` is raised so PHP doesn't delete the session file sooner (the default is about 24 minutes of inactivity).
- **Regenerate the session id** on sign-in (`session_regenerate_id(true)`), as `Auth::signIn()` does.
- **Escape output.** Run every value from a token or request through `e()`. Group names and emails are data, not trusted HTML.
- **Keep tokens out of logs.** The callback URL contains the token, so a default web server access log will record it. Turn off query-string logging for `/callback.php`, or shorten the token lifetime in the gateway. Don't log tokens in your own code either.
- **HTTPS in production.** The token is in the URL and the session cookie should be `Secure`. The cookie's `Secure` flag in this guide follows the scheme of `callback_url`.
- **Group changes are not live.** Groups and levels are read at sign-in. If an admin changes a user's groups, your app sees it at the next sign-in.
- **Logout is local.** There's no gateway logout for client sign-ins. "Sign out everywhere" is not supported by this gateway.
- **Put only `public/` on the web server.** `config.php`, `src/` and `vendor/` must not be reachable by URL.
- **Don't build the callback from user input.** It is read from configuration.
- **Errors from the gateway** (return URL, credentials, rate limit) appear on the gateway's own pages. See [error codes](./error-codes.md).

### Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Gateway shows "We can't send you back to that app" | `callback_url` differs from the registered Return URL in scheme, host, port or path (path is case-sensitive), or the app is disabled |
| "Sign-in could not be confirmed" every time | The session cookie isn't sent back. Check the hostname is the same on both requests (`localhost` vs `127.0.0.1`), and that cookies aren't blocked. If `callback_url` is `https://`, the site must really be served over HTTPS (the cookie is `Secure`) |
| "Sign-in token rejected" | `issuer`, `audience` or `secret_key` differ from the gateway's |
| "Wrong app" | `app_name` doesn't equal the registered app name exactly |
| Signed out after about 24 minutes | PHP's session garbage collection removed the file. Make sure `session.gc_maxlifetime` is at least the token lifetime (see `config.php`) and that the session save path isn't cleaned more aggressively by the server |
| Groups are empty | The user isn't in any group of this app. Groups from other apps are never included |
| `Class "Firebase\JWT\JWT" not found` | Run `composer install` and make sure `vendor/autoload.php` is required |
| Valid-looking token rejected as invalid shortly after issue | Server clocks differ by more than `leeway_seconds`. Sync the clocks |
