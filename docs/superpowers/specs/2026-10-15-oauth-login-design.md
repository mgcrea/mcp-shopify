# OAuth login (authorization code grant) — design

**Status:** approved in conversation 2026-10-15, pending spec review
**Target release:** 0.8.0 (minor — the default behaviour is unchanged)

## Goal

Let the server sign in to a store with Shopify's authorization code grant, from inside the
conversation, the way mcp-reddit's `reddit_auth_login` does. Today the only auth is the
client credentials grant, which Shopify restricts to apps installed on stores in the app's
own organization — a client's store is out of reach.

Success means:

- An install that sets nothing new behaves exactly like 0.7.x: same tools, same auth, no
  file written anywhere.
- With `SHOPIFY_AUTH_MODE=authorization_code`, "log me into the store" opens the browser,
  and once the merchant approves, the store tools appear without restarting the server.
- After that, the login keeps working unattended for as long as the refresh token is used at
  least once every 90 days.
- The README's supply-chain claims stay true: still stdio only, still two direct
  dependencies, nothing new reachable at runtime beyond Node builtins.

Non-goals for this release:

- **Online (per-user) tokens** (`grant_options[]=per-user`). They carry no refresh token and
  end with the staff member's session, so the agent would need a fresh browser login every
  day. Worth revisiting if attributing changes to a staff member becomes a requirement.
- **HTTP transport and Claude Code's Authenticate button.** It would make the SDK's
  `express` stack reachable and needs this server to become its own authorization server
  (see mcp-reddit's `http.ts` for why a proxy does not work). The stdio login covers the use
  case.
- **Several stores in one process.** The token file is keyed by shop so several servers can
  share it, but one process still serves the one `SHOPIFY_STORE_DOMAIN`.
- **Revoking access from the server.** Shopify revokes an app's access when it is
  uninstalled; logout only forgets the local token and says so.

## Shopify's flow (verified 2026-10-15)

From [the authorization code grant docs](https://shopify.dev/docs/apps/build/authentication-authorization/access-tokens/authorization-code-grant):

1. Redirect to `https://{shop}/admin/oauth/authorize` with `client_id`, `scope`
   (comma-separated), `redirect_uri` and `state`. `redirect_uri` must exactly match one of the
   app's configured redirect URLs (Dev Dashboard or `[auth]` in `shopify.app.toml`).
2. Shopify redirects back with `code`, `hmac`, `shop`, `state`, `timestamp` (and possibly
   `host`). The app must check `state` against its nonce, verify `hmac` — HMAC-SHA256 with
   the client secret over the remaining query parameters sorted alphabetically and joined as
   `key=value` with `&`, compared in constant time — and check that `shop` is a
   `*.myshopify.com` host.
3. `POST https://{shop}/admin/oauth/access_token` (form-encoded) with `client_id`,
   `client_secret`, `code` and `expiring=1`. The response carries `access_token`, `scope`,
   `expires_in` (3600 in the docs' example), `refresh_token` and `refresh_token_expires_in`
   (7 776 000, 90 days).
4. Refresh: the same endpoint with `client_id`, `client_secret`,
   `grant_type=refresh_token` and `refresh_token`. The response may carry a new refresh
   token, which replaces the old one.

There is no PKCE or public-client variant: the client secret is required for steps 2–4.

## Configuration

One new switch, plus three settings that only matter in the new mode.

| Variable               | Default                                    | Meaning                                                                   |
| ---------------------- | ------------------------------------------ | ------------------------------------------------------------------------- |
| `SHOPIFY_AUTH_MODE`    | `client_credentials`                       | `client_credentials` or `authorization_code`.                             |
| `SHOPIFY_TOKEN_PATH`   | `$XDG_CONFIG_HOME/mcp-shopify/tokens.json` | Where refresh tokens are kept. `XDG_CONFIG_HOME` defaults to `~/.config`. |
| `SHOPIFY_REDIRECT_URI` | `http://127.0.0.1:8726/callback`           | Must match a redirect URL on the app, byte for byte.                      |
| `SHOPIFY_SCOPES`       | derived (below)                            | Comma-separated scopes to request. Overrides the derived set.             |

- `SHOPIFY_AUTH_MODE` is case-insensitive and trimmed; empty or unset is
  `client_credentials`. Any other value falls back to `client_credentials` with a message in
  `configWarnings`, like `parseBool` does for the write switches.
- `SHOPIFY_STORE_DOMAIN`, `SHOPIFY_CLIENT_ID` and `SHOPIFY_CLIENT_SECRET` stay required in
  both modes; `isConfigured` is unchanged.
- `SHOPIFY_REDIRECT_URI` must parse as a URL with host `127.0.0.1` or `localhost` and an
  explicit port, because the server listens on it. Anything else is a config warning and the
  login tool reports it instead of binding.
- Port 8726 is chosen so it doesn't collide with mcp-reddit's 8724 (stdio) and 8725 (HTTP).
- Derived scopes: `read_products,read_inventory,read_locations`, plus
  `write_products,write_inventory` when `SHOPIFY_ALLOW_WRITES=1`. These are the scopes the
  curated tools need — the same list `WRITE_SCOPES` in `tools/status.ts` checks. Raw
  mutations need whatever they touch, so anyone using them sets `SHOPIFY_SCOPES`.
- `loadConfig` stays non-throwing.

## Units

### `src/client/oauth.ts` — pure protocol functions

- `buildAuthorizeUrl({ storeDomain, clientId, scopes, redirectUri, state })`.
- `verifyCallbackHmac(params, clientSecret)` — strips `hmac`, sorts, joins, HMAC-SHA256,
  constant-time compare. Returns false on any malformed input rather than throwing.
- `statesMatch(a, b)` — constant-time, as in mcp-reddit.
- `isShopDomain(host)` — anchored `^[a-z0-9][a-z0-9-]*\.myshopify\.com$`.
- `exchangeCode(opts)` and `refreshAccessToken(opts)` — form-encoded POSTs with injected
  `fetch`, returning `{ accessToken, expiresIn, refreshToken, refreshTokenExpiresIn, scope }`.
  Non-2xx becomes a `ShopifyApiError`; a response with no `refresh_token` is an error that
  says the request was missing `expiring=1` or the app doesn't issue expiring tokens.

### `src/client/tokens.ts` — the token file

```ts
type StoredShopToken = {
  refreshToken: string;
  refreshExpiresAt: number; // epoch seconds
  scopes: string[];
  obtainedAt: number; // epoch seconds
};
type TokenFile = { version: 1; shops: Record<string, StoredShopToken> };
type TokenStore = {
  read(shop: string): StoredShopToken | undefined;
  write(shop: string, token: StoredShopToken): void;
  clear(shop: string): void;
};
```

- `fileTokenStore(path)`: directory created 0700, file written 0600 with an unconditional
  `chmod` afterwards (mode only applies on create). Writes go to a temp file in the same
  directory and are renamed over, so a crash mid-write never leaves a truncated file.
  Read-modify-write keeps other shops' entries. A file with another `version`, or that
  doesn't parse, reads as empty.
- `memoryTokenStore()` for tests.

### `src/client/login.ts` — the loopback login

`runLoopbackLogin({ config, store, scopes, fetch?, open?, timeoutMs? })`, ported from
mcp-reddit's `runLoopbackLogin`:

- Generates a 24-byte `state`, builds the authorize URL, binds the redirect URI's port on
  `127.0.0.1` only (never every interface), then calls `open(url)`.
- On the callback path: Shopify `error` → fail with Shopify's text. Otherwise check, in
  order, `state`, `hmac`, and that `shop` equals the configured store domain (which also
  satisfies the `*.myshopify.com` check). Any failure → error page, no token request.
- Exchanges the code, writes the refresh token to the store, and returns
  `{ scopes, missingScopes }` — the requested scopes Shopify didn't grant. A narrower grant
  is saved, not rejected: merchants may trim scopes, and the status tool already explains
  which tools will fail without them.
- Times out after 180 s with the authorize URL in the message, so a user whose browser
  didn't open can still finish by retrying. The timer is `unref`'d and the listener closed
  on every exit path.
- A port already in use fails with a message naming the URI and explaining that it is fixed
  because Shopify matches it exactly.
- The access token from the exchange is handed to the token provider (below) rather than
  thrown away, so the first API call doesn't refresh immediately.

### `src/client/auth.ts` — a second `TokenProvider`

`createAuthorizationCodeTokenProvider({ storeDomain, clientId, clientSecret, store, fetch?,
logger?, refreshSkewSeconds?, now? })` implements the existing `TokenProvider` interface,
plus `hasToken()` and `seed(accessToken, expiresIn)`:

- The access token lives only in memory. `getToken()` returns it while it has more than the
  skew (120 s) left, and otherwise refreshes. Refreshes are single-flight, like the client
  credentials provider.
- A refresh writes the returned refresh token to the store **before** resolving with the new
  access token. If the write fails, the refresh fails: carrying on with a rotated token that
  only exists in memory would lose the login on the next restart.
- A refresh rejected with 400/401 (expired, revoked, or app uninstalled) clears the shop's
  entry and throws "The Shopify login for {shop} is no longer valid. Run
  shopify_auth_login." Other failures (network, 5xx) leave the stored token alone.
- `invalidate()` drops the in-memory access token, so a mid-session 401 from the Admin API
  triggers one refresh, as today.
- With no stored token, `getToken()` throws the same "run shopify_auth_login" error. In
  practice no API tool is registered in that state, so this is a backstop.

`ShopifyGraphQLClient` does not change.

### `src/tools/auth.ts` — login and logout

Registered only in `authorization_code` mode, and only when `isConfigured(config)`.

- **`shopify_auth_login`** (no input). Opens the browser (`open` / `xdg-open` / `start`,
  best effort, as in mcp-reddit) and waits for the callback. On success it registers the
  store tools if they aren't already, and returns `{ signedIn, shop, scopes, missingScopes,
  note }`, where `note` says the tools are now available and to restart the server if the
  client doesn't pick them up. Annotations: `readOnlyHint: false, destructiveHint: false,
  idempotentHint: true`. Not gated by `SHOPIFY_ALLOW_WRITES` — logging in changes nothing on
  the store.
- **`shopify_auth_logout`** (no input). Clears the shop's entry and the in-memory token.
  Returns `{ signedOut, note }`, with the note saying that this only forgets the local token
  and that uninstalling the app in the Shopify admin is what revokes access. The store tools
  stay registered for the rest of the process and fail with the "run shopify_auth_login"
  error; unregistering them is more machinery than this needs. Annotations:
  `destructiveHint: true, idempotentHint: true`.

## Wiring

- `createServer` builds the token provider for the configured mode. `CreatedServer` gains
  nothing public beyond what tests need.
- `registerTools` splits into "status + auth tools" (always, as far as the mode allows) and
  `registerStoreTools` (the existing product … raw-mutation block, unchanged in content).
- `client_credentials` mode: identical to today — `registerStoreTools` runs when configured.
- `authorization_code` mode: `registerStoreTools` runs at startup only if the store holds a
  token for the shop; otherwise it runs once, from `shopify_auth_login`, after a successful
  login. `McpServer` sends `notifications/tools/list_changed` when a tool is registered on a
  connected server (SDK 2.3.1, `sendToolListChanged`), so clients that honour it see the new
  tools immediately. The implementation plan must check that the `tools.listChanged`
  capability is advertised at connect time.
- `cli.ts` logs the mode and, in the new mode, whether a login is stored.

## `shopify_auth_status`

Adds, alongside the existing fields:

- `authMode`: `client_credentials` or `authorization_code`.
- In `authorization_code` mode: `signedIn`, `tokenPath`, `redirectUri`, `requestedScopes`,
  `refreshTokenExpiresAt` (ISO), and a warning when it is less than 14 days away.
- `setup` gains mode-specific next steps: in the new mode with no login, "Run
  shopify_auth_login"; when configured, the redirect URL to register on the app.

`setupInstructions` currently tells the user to create a custom app under "Settings → Apps
and sales channels → Develop apps", which is the legacy flow. Both modes now point at the Dev
Dashboard; that wording is fixed as part of this change.

## Errors

| Situation                                 | What the user sees                                                                  |
| ----------------------------------------- | ----------------------------------------------------------------------------------- |
| Redirect port in use                      | Names the URI; explains it is fixed because Shopify matches it exactly.             |
| Merchant declines / Shopify sends `error` | Shopify's text, no token request.                                                   |
| `state` mismatch                          | "The callback did not come from the login this server started." No token request.   |
| `hmac` invalid                            | "The callback's signature didn't verify — check SHOPIFY_CLIENT_SECRET." No request. |
| `shop` is not the configured store        | Names both domains. No token request.                                               |
| Exchange returns no `refresh_token`       | Explains `expiring=1` / expiring tokens.                                            |
| Fewer scopes granted than requested       | Login saved; `missingScopes` listed; status warnings say which tools will fail.     |
| Refresh rejected (expired / uninstalled)  | Entry cleared; "run shopify_auth_login".                                            |
| Callback never arrives                    | Timeout after 180 s, with the authorize URL to open by hand.                        |

## Testing

- `oauth.test.ts`: authorize URL shape; HMAC verification against a fixed vector (computed
  in the test from a known secret, plus the example in Shopify's docs if it gives one),
  tampered parameter, missing `hmac`, reordered parameters; `isShopDomain` against lookalike
  hosts (`evil.com?.myshopify.com`, `x.myshopify.com.evil.com`, uppercase); exchange and
  refresh with a fake `fetch`, including a response without `refresh_token`.
- `tokens.test.ts`: round trip; other shops' entries preserved; file and directory modes;
  a wrong `version` or garbage reads as empty; the atomic rename leaves no temp file.
- `login.test.ts`: a real listener on an ephemeral port (`SHOPIFY_REDIRECT_URI` with port
  chosen by the test), with an injected `open` that requests the callback URL itself —
  happy path, wrong `state`, bad `hmac`, wrong `shop`, `error=access_denied`, timeout, port
  in use, narrower scope grant.
- `auth.test.ts` (extended): the new provider with a fake clock — cached token reused,
  refresh inside the skew, `invalidate()` then refresh, rotated refresh token persisted
  before use, write failure fails the refresh, 401 on refresh clears the entry,
  single-flight under concurrent calls, `seed()` avoids an immediate refresh.
- `config.test.ts`: mode parsing and warnings, token path resolution (explicit, XDG,
  default), redirect URI validation, derived scopes with and without writes, `SHOPIFY_SCOPES`
  override.
- `tools.test.ts` / `status.test.ts`: tool lists per mode — client credentials unchanged;
  new mode before login (status, login, logout only) and after (everything, once); a
  `tools/list_changed` notification is sent after login; status fields per mode.

## Docs

- README: an "Authorization code login" section — when to use it (stores outside your
  organization), setting up the Dev Dashboard app (distribution, redirect URL, scopes,
  install link), the env vars, and the 90-day refresh-token lifetime.
- README Security section: "No long-lived token is stored anywhere" becomes true for the
  default mode only; the new mode stores a refresh token at `SHOPIFY_TOKEN_PATH` (0600),
  which can mint 1-hour tokens for up to 90 days and is revoked by uninstalling the app.
  The supply-chain paragraph stays as is: the only new imports are `node:http`,
  `node:crypto`, `node:fs`, `node:os` and `node:path`, which the paragraph's `grep` over the
  bundle will show.
- The repo has no CHANGELOG; the release commit for 0.8.0 describes the new mode. No
  "Breaking in" banner, since nothing breaks.

## First step: check the redirect URL

The docs don't say whether the Dev Dashboard accepts a plain-`http` loopback redirect URL.
Before any code is written, register `http://127.0.0.1:8726/callback` on a real app. If it is
refused, try `http://localhost:8726/callback` and change the default. If both are refused,
stop: the loopback design doesn't work and this spec needs revisiting.
