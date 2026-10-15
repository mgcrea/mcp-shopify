# OAuth Login Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add `SHOPIFY_AUTH_MODE=authorization_code`, in which `shopify_auth_login` signs in to the store in a browser (Shopify's OAuth authorization code grant, expiring offline tokens) and the store tools appear without a restart, while the default client-credentials mode stays exactly as it is.

**Architecture:** Pure protocol helpers (`client/oauth.ts`) build the authorize URL, verify the callback HMAC and exchange/refresh tokens. A versioned 0600 token file (`client/tokens.ts`) keeps one refresh token per shop. A second `TokenProvider` (`createAuthorizationCodeTokenProvider` in `client/auth.ts`) mints 1-hour access tokens from it, so `ShopifyGraphQLClient` is untouched. A loopback login (`client/login.ts`, ported from mcp-reddit) catches the callback on `127.0.0.1`. `tools/auth.ts` exposes login/logout, and `registerTools` registers the store tools at startup when a login is stored, or from the login tool once one succeeds — the SDK then sends `notifications/tools/list_changed`.

**Tech Stack:** TypeScript (ESM, `#/*` → `src/*.ts` imports), `@modelcontextprotocol/server` 2.3.1, zod 4, vitest 5, oxlint/oxfmt, pnpm. Node builtins only for the new code (`node:crypto`, `node:http`, `node:fs`, `node:os`, `node:path`, `node:child_process`).

**Spec:** `docs/superpowers/specs/2026-10-15-oauth-login-design.md`

## Global Constraints

- With `SHOPIFY_AUTH_MODE` unset, behaviour is identical to 0.7.x: same 14 tools, client credentials grant, no file read or written.
- `SHOPIFY_AUTH_MODE` values are exactly `client_credentials` (default) and `authorization_code`; case-insensitive, trimmed; anything else falls back to `client_credentials` with a `configWarnings` entry.
- Defaults: `SHOPIFY_TOKEN_PATH` = `$XDG_CONFIG_HOME/mcp-shopify/tokens.json` (`XDG_CONFIG_HOME` defaults to `~/.config`); `SHOPIFY_REDIRECT_URI` = `http://127.0.0.1:8726/callback`; derived scopes `read_products,read_inventory,read_locations`, plus `write_products,write_inventory` when writes are on.
- `loadConfig` never throws for configuration problems (existing contract).
- No new dependencies. `package.json` `dependencies` stay `@modelcontextprotocol/server` and `zod`.
- The loopback listener binds `127.0.0.1` (or `localhost` when the redirect URI says so) — never every interface.
- The token file is created 0600 in a 0700 directory and replaced atomically (temp file + rename).
- No access token, refresh token or client secret ever appears in a tool result or log line.
- `shopify_auth_login` is not gated by `SHOPIFY_ALLOW_WRITES`; its annotations are `readOnlyHint: false, destructiveHint: false, idempotentHint: true`. `shopify_auth_logout`: `readOnlyHint: false, destructiveHint: true, idempotentHint: true`.
- Before every commit: `pnpm format && pnpm lint && pnpm typecheck && pnpm test` all pass.

## Review Focus

1. **A `write_*` grant without its `read_*`** — Shopify's docs say `write_products` implies `read_products`, and the granted `scope` string may list only the write scope. Expected: `missingScopes` does not report `read_products` as missing. Pinned in Task 2 (`missingScopes`).
2. **Signing in a second time in the same process** (`shopify_auth_login` again, e.g. to change scopes) — `McpServer.registerTool` throws on a duplicate name. Expected: the second login succeeds, replaces the token, and the tool list is unchanged. Pinned in Task 6.
3. **A callback with a base64 `host` parameter** (`host=YWRt...==`) — the HMAC message must be built the way Shopify's library builds it (URL-encoded, `+` → `%20`), or real callbacks fail while the docs' example passes. Pinned in Task 2.
4. **The browser asks for `/favicon.ico` before or after the callback** — expected: answered 404 without ending or failing the login. Pinned in Task 5.
5. **A token file someone edited, or one from a future version** (wrong `version`, an entry without `refreshToken`, not JSON) — expected: treated as "no login", never a crash at startup or in `shopify_auth_status`. Pinned in Task 3.

---

## File Structure

```
src/config.ts              modify — authMode, tokenPath, redirectUri, scopes; resolveTokenPath, redirectUriProblem, defaultScopes; setupInstructions(config, signedIn)
src/client/oauth.ts        create — newState, statesMatch, isShopDomain, buildAuthorizeUrl, callbackHmacMessage, verifyCallbackHmac, missingScopes, exchangeCode, refreshAccessToken
src/client/tokens.ts       create — StoredShopToken, TokenStore, fileTokenStore, memoryTokenStore
src/client/auth.ts         modify — AuthorizationCodeTokenProvider, createAuthorizationCodeTokenProvider
src/client/login.ts        create — checkCallback, runLoopbackLogin
src/tools/auth.ts          create — AuthTools, registerAuthTools (shopify_auth_login, shopify_auth_logout)
src/tools/index.ts         modify — registerStoreTools split out; registerTools(server, client, config, auth?)
src/tools/status.ts        modify — authMode, signedIn, tokenPath, redirectUri, requestedScopes, refreshTokenExpiresAt, expiry warning
src/server.ts              modify — choose the token provider by mode; tokenStore/open options
src/cli.ts                 modify — auth mode in the startup line; "no login stored" hint
src/index.ts               modify — export the new public pieces
test/harness.ts            modify — testConfig gains the new fields; connectAuth, storedToken
test/oauth-helpers.ts      create — freePort, signCallback, browser, tokenResponse
test/config.test.ts        modify — auth mode, token path, redirect URI, scopes, setup text
test/oauth.test.ts         create
test/tokens.test.ts        create
test/auth.test.ts          modify — the new provider
test/login.test.ts         create
test/auth-tools.test.ts    create — registration per mode, login/logout through MCP, list_changed, createServer wiring
test/status.test.ts        modify — status fields per mode
.github/workflows/ci.yml   modify — second smoke test in authorization_code mode
README.md, .env.example    modify — docs
```

---

### Task 0: Confirm the redirect URL is accepted (the user does this)

This is the spec's "First step". It needs a real Dev Dashboard app, so the user does it; an agent executing this plan stops here until the user reports the result.

- [ ] **Step 1: Ask the user to register `http://127.0.0.1:8726/callback`** as a redirect URL on their Dev Dashboard app, and to note how the app is made installable on a store outside their organization (the wording goes into the README in Task 8).
- [ ] **Step 2: Act on the answer.**
  - Accepted → continue with Task 1 unchanged.
  - Refused, but `http://localhost:8726/callback` accepted → continue, and in Task 1 set `DEFAULT_REDIRECT_URI = "http://localhost:8726/callback"`; every test below that hard-codes `127.0.0.1:8726` in an expected default changes with it.
  - Both refused → stop. The spec needs revisiting; do not start Task 1.

---

### Task 1: Configuration

**Files:**

- Modify: `src/config.ts`
- Modify: `test/harness.ts:16-27` (`testConfig`)
- Test: `test/config.test.ts`

**Interfaces:**

- Consumes: nothing new.
- Produces:
  - `AUTH_MODES = ["client_credentials", "authorization_code"] as const`, `type AuthMode`
  - `DEFAULT_REDIRECT_URI = "http://127.0.0.1:8726/callback"`
  - `Config` gains `authMode: AuthMode`, `tokenPath: string`, `redirectUri: string`, `scopes: string[]`
  - `resolveTokenPath(env: NodeJS.ProcessEnv): string`
  - `redirectUriProblem(uri: string): string | undefined`
  - `defaultScopes(writes: WriteLevel): string[]`
  - `setupInstructions(config: Config, signedIn?: boolean): string[]` (second argument defaults to `false`)

- [ ] **Step 1: Write the failing tests**

Append to `test/config.test.ts` (add `homedir` / `join` imports at the top and extend the `#/config` import):

```ts
import { homedir } from "node:os";
import { join } from "node:path";

import {
  defaultScopes,
  isConfigured,
  loadConfig,
  normalizeStoreDomain,
  redirectUriProblem,
  setupInstructions,
} from "#/config";
```

```ts
describe("auth mode", () => {
  const base = {
    SHOPIFY_STORE_DOMAIN: "my-store",
    SHOPIFY_CLIENT_ID: "id",
    SHOPIFY_CLIENT_SECRET: "shpss_x",
  };
  const load = (extra: Record<string, string>) =>
    loadConfig({ ...base, ...extra } as NodeJS.ProcessEnv);

  it("defaults to client credentials, with no warning", () => {
    const cfg = load({});
    expect(cfg.authMode).toBe("client_credentials");
    expect(cfg.configWarnings).toEqual([]);
  });

  it.each(["authorization_code", " Authorization_Code "])("reads SHOPIFY_AUTH_MODE=%j", (raw) => {
    expect(load({ SHOPIFY_AUTH_MODE: raw }).authMode).toBe("authorization_code");
  });

  it("falls back to client credentials on an unknown mode, and says so", () => {
    const cfg = load({ SHOPIFY_AUTH_MODE: "oauth" });
    expect(cfg.authMode).toBe("client_credentials");
    expect(cfg.configWarnings).toEqual([
      expect.stringContaining('SHOPIFY_AUTH_MODE="oauth" is not one of'),
    ]);
  });

  it("resolves the token path: explicit, then XDG, then ~/.config", () => {
    expect(load({ SHOPIFY_TOKEN_PATH: "~/shopify/tokens.json" }).tokenPath).toBe(
      join(homedir(), "shopify/tokens.json"),
    );
    expect(load({ XDG_CONFIG_HOME: "/xdg" }).tokenPath).toBe("/xdg/mcp-shopify/tokens.json");
    expect(load({}).tokenPath).toBe(join(homedir(), ".config", "mcp-shopify", "tokens.json"));
  });

  it("defaults the redirect URI to the loopback callback", () => {
    expect(load({}).redirectUri).toBe("http://127.0.0.1:8726/callback");
    expect(load({ SHOPIFY_REDIRECT_URI: " http://localhost:9000/cb " }).redirectUri).toBe(
      "http://localhost:9000/cb",
    );
  });

  it.each([
    ["https://example.com/callback", "http://"],
    ["http://example.com:8726/callback", "127.0.0.1 or localhost"],
    ["http://127.0.0.1/callback", "explicit port"],
    ["not a url", "is not a URL"],
  ])("warns about SHOPIFY_REDIRECT_URI=%j in authorization_code mode", (uri, text) => {
    const cfg = load({ SHOPIFY_AUTH_MODE: "authorization_code", SHOPIFY_REDIRECT_URI: uri });
    expect(cfg.configWarnings).toEqual([expect.stringContaining(text)]);
  });

  it("does not check the redirect URI in client credentials mode", () => {
    expect(load({ SHOPIFY_REDIRECT_URI: "nonsense" }).configWarnings).toEqual([]);
  });

  it("derives the scopes from the write level", () => {
    expect(load({}).scopes).toEqual(["read_products", "read_inventory", "read_locations"]);
    expect(load({ SHOPIFY_ALLOW_WRITES: "1" }).scopes).toEqual([
      "read_products",
      "read_inventory",
      "read_locations",
      "write_products",
      "write_inventory",
    ]);
  });

  it("takes SHOPIFY_SCOPES as an override in authorization_code mode", () => {
    const cfg = load({
      SHOPIFY_AUTH_MODE: "authorization_code",
      SHOPIFY_SCOPES: " read_orders , read_products,",
    });
    expect(cfg.scopes).toEqual(["read_orders", "read_products"]);
    expect(cfg.configWarnings).toEqual([]);
  });

  it("warns that SHOPIFY_SCOPES does nothing with client credentials", () => {
    expect(load({ SHOPIFY_SCOPES: "read_orders" }).configWarnings).toEqual([
      expect.stringContaining(
        "SHOPIFY_SCOPES is only read when SHOPIFY_AUTH_MODE=authorization_code",
      ),
    ]);
  });
});

describe("redirectUriProblem", () => {
  it("accepts a loopback URL with a port", () => {
    expect(redirectUriProblem("http://127.0.0.1:8726/callback")).toBeUndefined();
    expect(redirectUriProblem("http://localhost:8726/callback")).toBeUndefined();
  });
});

describe("defaultScopes", () => {
  it("asks for read scopes only while writes are off", () => {
    expect(defaultScopes("off")).toEqual(["read_products", "read_inventory", "read_locations"]);
  });
});

describe("setupInstructions", () => {
  const configured = {
    SHOPIFY_STORE_DOMAIN: "my-store",
    SHOPIFY_CLIENT_ID: "id",
    SHOPIFY_CLIENT_SECRET: "shpss_x",
  };

  it("points at the Dev Dashboard, not the legacy Develop apps screen", () => {
    const steps = setupInstructions(loadConfig({} as NodeJS.ProcessEnv)).join(" ");
    expect(steps).toContain("Dev Dashboard");
    expect(steps).not.toContain("Develop apps");
  });

  it("tells an authorization_code install to register the redirect URL and sign in", () => {
    const cfg = loadConfig({
      ...configured,
      SHOPIFY_AUTH_MODE: "authorization_code",
    } as NodeJS.ProcessEnv);
    const steps = setupInstructions(cfg).join(" ");
    expect(steps).toContain("http://127.0.0.1:8726/callback");
    expect(steps).toContain("shopify_auth_login");
    expect(setupInstructions(cfg, true)).toEqual([]);
  });
});
```

- [ ] **Step 2: Run the tests to verify they fail**

Run: `pnpm vitest run test/config.test.ts`
Expected: FAIL — `defaultScopes` / `redirectUriProblem` are not exported, and `authMode` is undefined.

- [ ] **Step 3: Implement**

In `src/config.ts`, add at the top:

```ts
import { homedir } from "node:os";
import { join } from "node:path";
```

After `WriteLevel`, add:

```ts
export const AUTH_MODES = ["client_credentials", "authorization_code"] as const;
export type AuthMode = (typeof AUTH_MODES)[number];

/**
 * The loopback callback for authorization_code mode. Shopify only redirects to
 * a URL registered on the app, character for character, so the port is fixed.
 * 8724 and 8725 are mcp-reddit's; this keeps the two from fighting over one.
 */
export const DEFAULT_REDIRECT_URI = "http://127.0.0.1:8726/callback";

// The scopes the curated tools need — the same ones tools/status.ts checks
// writes against. Raw mutations need whatever they touch: set SHOPIFY_SCOPES.
const READ_SCOPES = ["read_products", "read_inventory", "read_locations"];
const WRITE_SCOPES = ["write_products", "write_inventory"];
```

Add to `ConfigSchema`, after `maxRetries`:

```ts
  // How the Admin API token is obtained — see the README's "Sign in with OAuth".
  authMode: z.enum(AUTH_MODES).default("client_credentials"),
  // The next three only matter in authorization_code mode, but are always
  // resolved so shopify_auth_status can show where a login would go.
  tokenPath: z.string().min(1),
  redirectUri: z.string().min(1).default(DEFAULT_REDIRECT_URI),
  scopes: z.array(z.string().min(1)).default([]),
```

After `parseBool`, add:

```ts
const trimmed = (value: string | undefined): string | undefined => {
  const t = value?.trim();
  return t ? t : undefined;
};

const expandHome = (path: string): string =>
  path === "~" || path.startsWith("~/") ? join(homedir(), path.slice(1)) : path;

/** Unset is `undefined`, so the schema default applies; a typo warns and does the same. */
const parseAuthMode = (value: string | undefined, warnings: string[]): AuthMode | undefined => {
  const word = value?.trim().toLowerCase() ?? "";
  if (word === "") return undefined;
  if ((AUTH_MODES as readonly string[]).includes(word)) return word as AuthMode;
  warnings.push(
    `SHOPIFY_AUTH_MODE="${value}" is not one of ${AUTH_MODES.join(", ")}; using client_credentials.`,
  );
  return undefined;
};

/** Where refresh tokens live. XDG-respecting, overridable for tests. */
export const resolveTokenPath = (env: NodeJS.ProcessEnv): string => {
  const explicit = trimmed(env.SHOPIFY_TOKEN_PATH);
  if (explicit) return expandHome(explicit);
  const base = trimmed(env.XDG_CONFIG_HOME) ?? join(homedir(), ".config");
  return join(base, "mcp-shopify", "tokens.json");
};

/**
 * Why `uri` can't be the login callback, or `undefined` if it can. The server
 * listens on it itself, so it must be plain http on a loopback host with an
 * explicit port.
 */
export const redirectUriProblem = (uri: string): string | undefined => {
  let url: URL;
  try {
    url = new URL(uri);
  } catch {
    return `SHOPIFY_REDIRECT_URI="${uri}" is not a URL.`;
  }
  if (url.protocol !== "http:") {
    return `SHOPIFY_REDIRECT_URI must start with http:// — this server listens for the callback itself, without TLS.`;
  }
  if (url.hostname !== "127.0.0.1" && url.hostname !== "localhost") {
    return `SHOPIFY_REDIRECT_URI must point at 127.0.0.1 or localhost, because this server listens for the callback (got ${url.hostname}).`;
  }
  if (url.port === "") {
    return `SHOPIFY_REDIRECT_URI needs an explicit port, e.g. ${DEFAULT_REDIRECT_URI}.`;
  }
  return undefined;
};

/** The scopes a login asks for when SHOPIFY_SCOPES is unset. */
export const defaultScopes = (writes: WriteLevel): string[] =>
  writes === "off" ? [...READ_SCOPES] : [...READ_SCOPES, ...WRITE_SCOPES];

const splitScopes = (value: string | undefined): string[] =>
  (value ?? "")
    .split(",")
    .map((scope) => scope.trim())
    .filter(Boolean);
```

Replace the body of `loadConfig` from `const parsed = ConfigSchema.parse({` to the end with:

```ts
  const parsed = ConfigSchema.parse({
    storeDomain: rawDomain ? normalizeStoreDomain(rawDomain) : undefined,
    clientId: env.SHOPIFY_CLIENT_ID,
    clientSecret: env.SHOPIFY_CLIENT_SECRET,
    apiVersion: env.SHOPIFY_API_VERSION,
    maxRetries: parseIntOpt(env.SHOPIFY_MAX_RETRIES),
    allowWrites: bool("SHOPIFY_ALLOW_WRITES"),
    allowRawMutations: bool("SHOPIFY_ALLOW_RAW_MUTATIONS"),
    authMode: parseAuthMode(env.SHOPIFY_AUTH_MODE, configWarnings),
    tokenPath: resolveTokenPath(env),
    redirectUri: trimmed(env.SHOPIFY_REDIRECT_URI),
  });
  const writes = resolveWrites(parsed, configWarnings);
  const scopeOverride = splitScopes(env.SHOPIFY_SCOPES);
  if (parsed.authMode === "authorization_code") {
    const problem = redirectUriProblem(parsed.redirectUri);
    if (problem) configWarnings.push(problem);
  } else if (scopeOverride.length > 0) {
    configWarnings.push(
      "SHOPIFY_SCOPES is only read when SHOPIFY_AUTH_MODE=authorization_code. With client " +
        "credentials the token carries the scopes configured on the app in the Dev Dashboard.",
    );
  }
  return {
    ...parsed,
    writes,
    scopes: scopeOverride.length > 0 ? scopeOverride : defaultScopes(writes),
    configWarnings,
  };
};
```

Replace `setupInstructions` with:

```ts
/**
 * Returned by shopify_auth_status and printed to stderr at startup.
 * `signedIn` only matters in authorization_code mode.
 */
export const setupInstructions = (config: Config, signedIn = false): string[] => {
  const missing: string[] = [];
  if (!config.storeDomain) missing.push("SHOPIFY_STORE_DOMAIN (e.g. my-store.myshopify.com)");
  if (!config.clientId) missing.push("SHOPIFY_CLIENT_ID");
  if (!config.clientSecret) missing.push("SHOPIFY_CLIENT_SECRET");
  if (missing.length > 0) {
    return [
      `Set ${missing.join(", ")}.`,
      "Create an app in the Shopify Dev Dashboard (https://dev.shopify.com), give it Admin " +
        "API access scopes, install it on the store, and copy its Client ID and Client secret.",
      "Then restart the server.",
    ];
  }
  if (config.authMode === "authorization_code" && !signedIn) {
    return [
      `Add ${config.redirectUri} as a redirect URL on the app in the Dev Dashboard.`,
      "Then run shopify_auth_login to sign in to the store in a browser.",
    ];
  }
  return [];
};
```

In `test/harness.ts`, add the new fields to `testConfig` (before `...overrides`):

```ts
  authMode: "client_credentials",
  tokenPath: "/nonexistent/mcp-shopify/tokens.json",
  redirectUri: "http://127.0.0.1:8726/callback",
  scopes: ["read_products", "read_inventory", "read_locations"],
```

- [ ] **Step 4: Run the tests to verify they pass**

Run: `pnpm vitest run test/config.test.ts && pnpm typecheck && pnpm test`
Expected: PASS, and the existing suites still pass (the 14-tool count is unchanged).

- [ ] **Step 5: Commit**

```bash
pnpm format && pnpm lint
git add src/config.ts test/config.test.ts test/harness.ts
git commit -m "feat: read SHOPIFY_AUTH_MODE and the OAuth login settings"
```

---

### Task 2: OAuth protocol helpers

**Files:**

- Create: `src/client/oauth.ts`
- Test: `test/oauth.test.ts`

**Interfaces:**

- Consumes: `ShopifyApiError` from `#/client/errors` (`new ShopifyApiError(message, { status, errors? })`).
- Produces:
  - `REFRESH_TOKEN_LIFETIME_S = 7_776_000`
  - `newState(): string`
  - `statesMatch(a: string, b: string): boolean`
  - `isShopDomain(host: string): boolean`
  - `buildAuthorizeUrl(opts: { storeDomain: string; clientId: string; scopes: string[]; redirectUri: string; state: string }): string`
  - `callbackHmacMessage(query: URLSearchParams): string`
  - `verifyCallbackHmac(query: URLSearchParams, clientSecret: string): boolean`
  - `missingScopes(requested: string[], granted: string[]): string[]`
  - `type TokenGrant = { accessToken: string; expiresIn: number; scope: string[]; refreshToken?: string; refreshTokenExpiresIn?: number }`
  - `type GrantOptions = { storeDomain: string; clientId: string; clientSecret: string; fetch?: typeof fetch }`
  - `exchangeCode(opts: GrantOptions & { code: string }): Promise<TokenGrant & { refreshToken: string }>`
  - `refreshAccessToken(opts: GrantOptions & { refreshToken: string }): Promise<TokenGrant>`

- [ ] **Step 1: Write the failing tests**

Create `test/oauth.test.ts`:

```ts
import { describe, expect, it, vi } from "vitest";

import { ShopifyApiError } from "#/client/errors";
import {
  buildAuthorizeUrl,
  callbackHmacMessage,
  exchangeCode,
  isShopDomain,
  missingScopes,
  newState,
  refreshAccessToken,
  verifyCallbackHmac,
} from "#/client/oauth";

const jsonResponse = (body: unknown, init?: ResponseInit): Response =>
  new Response(JSON.stringify(body), {
    status: 200,
    headers: { "content-type": "application/json" },
    ...init,
  });

const GRANT = {
  access_token: "shpca_access",
  scope: "read_products,write_products",
  expires_in: 3600,
  refresh_token: "shprt_refresh",
  refresh_token_expires_in: 7_776_000,
};

const OPTS = { storeDomain: "test.myshopify.com", clientId: "id", clientSecret: "secret" };

describe("buildAuthorizeUrl", () => {
  it("points at the store's authorize endpoint with comma-separated scopes", () => {
    const url = new URL(
      buildAuthorizeUrl({
        storeDomain: "test.myshopify.com",
        clientId: "id",
        scopes: ["read_products", "write_products"],
        redirectUri: "http://127.0.0.1:8726/callback",
        state: "nonce",
      }),
    );
    expect(url.origin).toBe("https://test.myshopify.com");
    expect(url.pathname).toBe("/admin/oauth/authorize");
    expect(Object.fromEntries(url.searchParams)).toEqual({
      client_id: "id",
      scope: "read_products,write_products",
      redirect_uri: "http://127.0.0.1:8726/callback",
      state: "nonce",
    });
  });
});

describe("callback HMAC", () => {
  // The example in Shopify's authorization code grant docs, signed with "hush".
  const DOC_QUERY =
    "code=0907a61c0c8d55e99db179b68161bc00" +
    "&hmac=700e2dadb827fcc8609e9d5ce208b2e9cdaab9df07390d2cbca10d7c328fc4bf" +
    "&shop=some-shop.myshopify.com&state=0.6784241404160823&timestamp=1337178173";

  it("verifies Shopify's documented example", () => {
    expect(verifyCallbackHmac(new URLSearchParams(DOC_QUERY), "hush")).toBe(true);
  });

  it("does not depend on the order the parameters arrive in", () => {
    const reordered = new URLSearchParams(DOC_QUERY);
    const shuffled = new URLSearchParams([...reordered.entries()].reverse());
    expect(verifyCallbackHmac(shuffled, "hush")).toBe(true);
  });

  it("rejects a tampered parameter, a wrong secret and a missing or malformed hmac", () => {
    const tampered = new URLSearchParams(DOC_QUERY);
    tampered.set("timestamp", "1337178174");
    expect(verifyCallbackHmac(tampered, "hush")).toBe(false);
    expect(verifyCallbackHmac(new URLSearchParams(DOC_QUERY), "other")).toBe(false);
    const missing = new URLSearchParams(DOC_QUERY);
    missing.delete("hmac");
    expect(verifyCallbackHmac(missing, "hush")).toBe(false);
    const malformed = new URLSearchParams(DOC_QUERY);
    malformed.set("hmac", "zz");
    expect(verifyCallbackHmac(malformed, "hush")).toBe(false);
  });

  // Review Focus 3: Shopify's library URL-encodes values and writes spaces as
  // %20. A real callback carries a base64 `host` with `=` padding, which the
  // docs' example never exercises.
  it("builds the message the way Shopify's library does", () => {
    const query = new URLSearchParams({
      state: "a b",
      shop: "a.myshopify.com",
      hmac: "ignored",
      host: "YWRtaW4=",
    });
    expect(callbackHmacMessage(query)).toBe("host=YWRtaW4%3D&shop=a.myshopify.com&state=a%20b");
  });
});

describe("isShopDomain", () => {
  it("accepts a myshopify.com store", () => {
    expect(isShopDomain("some-shop.myshopify.com")).toBe(true);
  });

  it.each([
    "evil.com",
    "x.myshopify.com.evil.com",
    "evil.com?.myshopify.com",
    "X.MYSHOPIFY.COM",
    "-x.myshopify.com",
    "a.b.myshopify.com",
    "",
  ])("rejects %j", (host) => {
    expect(isShopDomain(host)).toBe(false);
  });
});

describe("missingScopes", () => {
  // Review Focus 1: a write scope implies its read scope.
  it("counts a write grant as covering its read scope", () => {
    expect(
      missingScopes(
        ["read_products", "read_inventory", "write_products"],
        ["write_products", "read_inventory"],
      ),
    ).toEqual([]);
  });

  it("lists what was asked for and not granted", () => {
    expect(
      missingScopes(["read_products", "read_inventory", "write_products"], ["read_products"]),
    ).toEqual(["read_inventory", "write_products"]);
  });
});

describe("newState", () => {
  it("is 32 base64url characters and different every time", () => {
    const a = newState();
    expect(a).toMatch(/^[A-Za-z0-9_-]{32}$/);
    expect(newState()).not.toBe(a);
  });
});

describe("exchangeCode", () => {
  it("asks for an expiring offline token and parses the grant", async () => {
    const fetchImpl = vi.fn(async () => jsonResponse(GRANT));
    const grant = await exchangeCode({
      ...OPTS,
      code: "auth-code",
      fetch: fetchImpl as unknown as typeof fetch,
    });
    expect(grant).toEqual({
      accessToken: "shpca_access",
      expiresIn: 3600,
      scope: ["read_products", "write_products"],
      refreshToken: "shprt_refresh",
      refreshTokenExpiresIn: 7_776_000,
    });
    const [url, init] = fetchImpl.mock.calls[0] as unknown as [string, RequestInit];
    expect(url).toBe("https://test.myshopify.com/admin/oauth/access_token");
    expect(init.method).toBe("POST");
    expect(Object.fromEntries(new URLSearchParams(init.body as string))).toEqual({
      client_id: "id",
      client_secret: "secret",
      code: "auth-code",
      expiring: "1",
    });
  });

  it("refuses a grant without a refresh token", async () => {
    const { refresh_token: _drop, ...noRefresh } = GRANT;
    const fetchImpl = vi.fn(async () => jsonResponse(noRefresh));
    await expect(
      exchangeCode({ ...OPTS, code: "c", fetch: fetchImpl as unknown as typeof fetch }),
    ).rejects.toThrow(/no refresh token/);
  });

  it("turns an HTTP error into a ShopifyApiError with the status", async () => {
    const fetchImpl = vi.fn(async () =>
      jsonResponse({ error: "invalid_request" }, { status: 400 }),
    );
    const err = await exchangeCode({
      ...OPTS,
      code: "c",
      fetch: fetchImpl as unknown as typeof fetch,
    }).catch((e: unknown) => e);
    expect(err).toBeInstanceOf(ShopifyApiError);
    expect((err as ShopifyApiError).status).toBe(400);
  });
});

describe("refreshAccessToken", () => {
  it("sends the refresh token and tolerates a response that keeps it", async () => {
    const { refresh_token: _a, refresh_token_expires_in: _b, ...accessOnly } = GRANT;
    const fetchImpl = vi.fn(async () => jsonResponse(accessOnly));
    const grant = await refreshAccessToken({
      ...OPTS,
      refreshToken: "shprt_old",
      fetch: fetchImpl as unknown as typeof fetch,
    });
    expect(grant.refreshToken).toBeUndefined();
    expect(grant.accessToken).toBe("shpca_access");
    const [, init] = fetchImpl.mock.calls[0] as unknown as [string, RequestInit];
    expect(Object.fromEntries(new URLSearchParams(init.body as string))).toEqual({
      client_id: "id",
      client_secret: "secret",
      grant_type: "refresh_token",
      refresh_token: "shprt_old",
    });
  });
});
```

- [ ] **Step 2: Run the tests to verify they fail**

Run: `pnpm vitest run test/oauth.test.ts`
Expected: FAIL — `Cannot find module '#/client/oauth'`.

- [ ] **Step 3: Implement**

Create `src/client/oauth.ts`:

```ts
import { createHmac, randomBytes, timingSafeEqual } from "node:crypto";

import { ShopifyApiError } from "#/client/errors";

/** Shopify's documented refresh-token lifetime, used when a grant doesn't say. */
export const REFRESH_TOKEN_LIFETIME_S = 90 * 24 * 60 * 60;

/** 24 random bytes: 32 base64url characters, unguessable and URL-safe. */
export const newState = (): string => randomBytes(24).toString("base64url");

/** Constant-time compare, so a secret can't be probed byte by byte. */
export const statesMatch = (a: string, b: string): boolean => {
  const left = Buffer.from(a);
  const right = Buffer.from(b);
  return left.length === right.length && timingSafeEqual(left, right);
};

/** Anchored, so a lookalike host can't receive an authorization code. */
export const isShopDomain = (host: string): boolean =>
  /^[a-z0-9][a-z0-9-]*\.myshopify\.com$/.test(host);

export const buildAuthorizeUrl = (opts: {
  storeDomain: string;
  clientId: string;
  scopes: string[];
  redirectUri: string;
  state: string;
}): string => {
  const params = new URLSearchParams({
    client_id: opts.clientId,
    // Shopify separates scopes with commas, unlike most OAuth servers.
    scope: opts.scopes.join(","),
    redirect_uri: opts.redirectUri,
    state: opts.state,
  });
  return `https://${opts.storeDomain}/admin/oauth/authorize?${params.toString()}`;
};

/**
 * The string Shopify signs: every parameter but `hmac` (and the legacy
 * `signature`), sorted by key, URL-encoded with spaces as %20 — the same as
 * `stringifyQueryForAdmin` in @shopify/shopify-api. Building it any other way
 * passes the docs' example and fails on a real callback's base64 `host`.
 */
export const callbackHmacMessage = (query: URLSearchParams): string => {
  const entries = [...query.entries()]
    .filter(([key]) => key !== "hmac" && key !== "signature")
    .sort(([a], [b]) => a.localeCompare(b));
  return new URLSearchParams(entries).toString().replace(/\+/g, "%20");
};

export const verifyCallbackHmac = (query: URLSearchParams, clientSecret: string): boolean => {
  const given = query.get("hmac");
  if (!given || !/^[0-9a-f]{64}$/i.test(given)) return false;
  const expected = createHmac("sha256", clientSecret)
    .update(callbackHmacMessage(query))
    .digest("hex");
  return statesMatch(given.toLowerCase(), expected);
};

/** Requested scopes the grant lacks. A `write_*` scope implies its `read_*`. */
export const missingScopes = (requested: string[], granted: string[]): string[] =>
  requested.filter(
    (scope) =>
      !granted.includes(scope) &&
      !(scope.startsWith("read_") && granted.includes(`write_${scope.slice("read_".length)}`)),
  );

export type TokenGrant = {
  accessToken: string;
  expiresIn: number;
  scope: string[];
  refreshToken?: string;
  refreshTokenExpiresIn?: number;
};

export type GrantOptions = {
  storeDomain: string;
  clientId: string;
  clientSecret: string;
  fetch?: typeof fetch;
};

const postToken = async (
  opts: GrantOptions,
  fields: Record<string, string>,
): Promise<TokenGrant> => {
  const fetchImpl = opts.fetch ?? fetch;
  const res = await fetchImpl(`https://${opts.storeDomain}/admin/oauth/access_token`, {
    method: "POST",
    headers: {
      "Content-Type": "application/x-www-form-urlencoded",
      Accept: "application/json",
    },
    body: new URLSearchParams({
      client_id: opts.clientId,
      client_secret: opts.clientSecret,
      ...fields,
    }).toString(),
  });

  const text = await res.text();
  let parsed: unknown;
  try {
    parsed = text ? JSON.parse(text) : undefined;
  } catch {
    parsed = text;
  }
  if (!res.ok) {
    throw new ShopifyApiError(`Shopify OAuth HTTP ${res.status} ${res.statusText}`.trim(), {
      status: res.status,
      errors: parsed ?? text,
    });
  }

  const obj = (parsed ?? {}) as Record<string, unknown>;
  if (typeof obj.access_token !== "string" || typeof obj.expires_in !== "number") {
    throw new ShopifyApiError("Shopify OAuth response missing access_token / expires_in", {
      status: res.status,
      errors: parsed,
    });
  }
  return {
    accessToken: obj.access_token,
    expiresIn: obj.expires_in,
    scope:
      typeof obj.scope === "string"
        ? obj.scope
            .split(",")
            .map((s) => s.trim())
            .filter(Boolean)
        : [],
    ...(typeof obj.refresh_token === "string" && { refreshToken: obj.refresh_token }),
    ...(typeof obj.refresh_token_expires_in === "number" && {
      refreshTokenExpiresIn: obj.refresh_token_expires_in,
    }),
  };
};

/** Trade the callback's code for an expiring offline token (`expiring=1`). */
export const exchangeCode = async (
  opts: GrantOptions & { code: string },
): Promise<TokenGrant & { refreshToken: string }> => {
  const grant = await postToken(opts, { code: opts.code, expiring: "1" });
  if (!grant.refreshToken) {
    throw new ShopifyApiError(
      "Shopify returned no refresh token. The exchange asks for an expiring offline token " +
        "(expiring=1); check that the app supports them in the Dev Dashboard.",
      { status: 200 },
    );
  }
  return { ...grant, refreshToken: grant.refreshToken };
};

/** Mint a new access token. The response may carry a replacement refresh token. */
export const refreshAccessToken = (
  opts: GrantOptions & { refreshToken: string },
): Promise<TokenGrant> =>
  postToken(opts, { grant_type: "refresh_token", refresh_token: opts.refreshToken });
```

- [ ] **Step 4: Run the tests to verify they pass**

Run: `pnpm vitest run test/oauth.test.ts`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
pnpm format && pnpm lint && pnpm typecheck && pnpm test
git add src/client/oauth.ts test/oauth.test.ts
git commit -m "feat: add the OAuth authorization code helpers"
```

---

### Task 3: Token file

**Files:**

- Create: `src/client/tokens.ts`
- Test: `test/tokens.test.ts`

**Interfaces:**

- Consumes: nothing.
- Produces:
  - `TOKEN_FILE_VERSION = 1`
  - `type StoredShopToken = { refreshToken: string; refreshExpiresAt: number; scopes: string[]; obtainedAt: number }` (both times epoch seconds)
  - `type TokenStore = { read(shop: string): StoredShopToken | undefined; write(shop: string, token: StoredShopToken): void; clear(shop: string): void }`
  - `fileTokenStore(path: string): TokenStore`
  - `memoryTokenStore(initial?: Record<string, StoredShopToken>): TokenStore`

- [ ] **Step 1: Write the failing tests**

Create `test/tokens.test.ts`:

```ts
import { chmodSync, mkdtempSync, readdirSync, statSync, writeFileSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";

import { beforeEach, describe, expect, it } from "vitest";

import { fileTokenStore, memoryTokenStore, type StoredShopToken } from "#/client/tokens";

const TOKEN: StoredShopToken = {
  refreshToken: "shprt_a",
  refreshExpiresAt: 2_000_000_000,
  scopes: ["read_products"],
  obtainedAt: 1_700_000_000,
};

describe("fileTokenStore", () => {
  let dir: string;
  let path: string;

  beforeEach(() => {
    dir = join(mkdtempSync(join(tmpdir(), "mcp-shopify-")), "nested");
    path = join(dir, "tokens.json");
  });

  it("reads nothing before the first write", () => {
    expect(fileTokenStore(path).read("a.myshopify.com")).toBeUndefined();
  });

  it("round-trips a token, 0600 in a 0700 directory, with no temp file left behind", () => {
    const store = fileTokenStore(path);
    store.write("a.myshopify.com", TOKEN);
    expect(fileTokenStore(path).read("a.myshopify.com")).toEqual(TOKEN);
    expect(statSync(path).mode & 0o777).toBe(0o600);
    expect(statSync(dir).mode & 0o777).toBe(0o700);
    expect(readdirSync(dir)).toEqual(["tokens.json"]);
  });

  it("tightens a file that already existed with looser permissions", () => {
    const store = fileTokenStore(path);
    store.write("a.myshopify.com", TOKEN);
    chmodSync(path, 0o644);
    store.write("a.myshopify.com", { ...TOKEN, refreshToken: "shprt_b" });
    expect(statSync(path).mode & 0o777).toBe(0o600);
  });

  it("keeps other shops' entries on write and clear", () => {
    const store = fileTokenStore(path);
    store.write("a.myshopify.com", TOKEN);
    store.write("b.myshopify.com", { ...TOKEN, refreshToken: "shprt_b" });
    store.clear("a.myshopify.com");
    expect(store.read("a.myshopify.com")).toBeUndefined();
    expect(store.read("b.myshopify.com")?.refreshToken).toBe("shprt_b");
  });

  // Review Focus 5: a file this version can't use is "no login", never a crash.
  it.each([
    ["not JSON", "{oops"],
    ["another version", JSON.stringify({ version: 2, shops: { "a.myshopify.com": TOKEN } })],
    [
      "an entry without a refresh token",
      JSON.stringify({ version: 1, shops: { "a.myshopify.com": { scopes: [] } } }),
    ],
    ["shops that aren't an object", JSON.stringify({ version: 1, shops: "x" })],
  ])("treats a file with %s as empty, and can still write", (_label, contents) => {
    const store = fileTokenStore(path);
    store.write("other.myshopify.com", TOKEN); // creates the directory
    writeFileSync(path, contents);
    expect(store.read("a.myshopify.com")).toBeUndefined();
    store.write("a.myshopify.com", TOKEN);
    expect(store.read("a.myshopify.com")).toEqual(TOKEN);
  });
});

describe("memoryTokenStore", () => {
  it("reads, writes and clears without touching the filesystem", () => {
    const store = memoryTokenStore({ "a.myshopify.com": TOKEN });
    expect(store.read("a.myshopify.com")).toEqual(TOKEN);
    store.clear("a.myshopify.com");
    expect(store.read("a.myshopify.com")).toBeUndefined();
    store.write("b.myshopify.com", TOKEN);
    expect(store.read("b.myshopify.com")).toEqual(TOKEN);
  });
});
```

- [ ] **Step 2: Run the tests to verify they fail**

Run: `pnpm vitest run test/tokens.test.ts`
Expected: FAIL — `Cannot find module '#/client/tokens'`.

- [ ] **Step 3: Implement**

Create `src/client/tokens.ts`:

```ts
import { chmodSync, mkdirSync, readFileSync, renameSync, writeFileSync } from "node:fs";
import { dirname } from "node:path";

/** Bumped if the on-disk shape ever changes, so an old file is ignored rather than misread. */
export const TOKEN_FILE_VERSION = 1;

export type StoredShopToken = {
  refreshToken: string;
  /** Epoch seconds. */
  refreshExpiresAt: number;
  scopes: string[];
  /** Epoch seconds when the store was signed in to. Informational. */
  obtainedAt: number;
};

type TokenFile = { version: number; shops: Record<string, StoredShopToken> };

export type TokenStore = {
  read(shop: string): StoredShopToken | undefined;
  write(shop: string, token: StoredShopToken): void;
  clear(shop: string): void;
};

const emptyFile = (): TokenFile => ({ version: TOKEN_FILE_VERSION, shops: {} });

/** Anything this version can't use reads as empty: a bad file means "no login". */
const load = (path: string): TokenFile => {
  try {
    const parsed = JSON.parse(readFileSync(path, "utf8")) as Partial<TokenFile>;
    if (
      parsed.version !== TOKEN_FILE_VERSION ||
      typeof parsed.shops !== "object" ||
      parsed.shops === null ||
      Array.isArray(parsed.shops)
    ) {
      return emptyFile();
    }
    return { version: TOKEN_FILE_VERSION, shops: parsed.shops };
  } catch {
    return emptyFile();
  }
};

/**
 * A refresh token can mint Admin API tokens, so the file is 0600 in a 0700
 * directory. `writeFileSync`'s mode only applies when the file is created, so
 * chmod runs unconditionally. Writing a temp file and renaming it over the old
 * one means a crash mid-write never leaves a truncated file.
 */
const save = (path: string, file: TokenFile): void => {
  mkdirSync(dirname(path), { recursive: true, mode: 0o700 });
  const tmp = `${path}.${process.pid}.tmp`;
  writeFileSync(tmp, `${JSON.stringify(file, null, 2)}\n`, { mode: 0o600 });
  chmodSync(tmp, 0o600);
  renameSync(tmp, path);
};

/** One file, one entry per shop, so several servers can share it. */
export const fileTokenStore = (path: string): TokenStore => ({
  read: (shop) => {
    const { shops } = load(path);
    const entry = Object.hasOwn(shops, shop) ? shops[shop] : undefined;
    return entry && typeof entry.refreshToken === "string" && entry.refreshToken
      ? entry
      : undefined;
  },
  write: (shop, token) => {
    const file = load(path);
    file.shops[shop] = token;
    save(path, file);
  },
  clear: (shop) => {
    const file = load(path);
    if (!Object.hasOwn(file.shops, shop)) return;
    const { [shop]: _removed, ...rest } = file.shops;
    save(path, { ...file, shops: rest });
  },
});

/** For tests: keeps the tokens in memory, touching no filesystem. */
export const memoryTokenStore = (initial: Record<string, StoredShopToken> = {}): TokenStore => {
  const shops = new Map(Object.entries(initial));
  return {
    read: (shop) => shops.get(shop),
    write: (shop, token) => {
      shops.set(shop, token);
    },
    clear: (shop) => {
      shops.delete(shop);
    },
  };
};
```

- [ ] **Step 4: Run the tests to verify they pass**

Run: `pnpm vitest run test/tokens.test.ts`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
pnpm format && pnpm lint && pnpm typecheck && pnpm test
git add src/client/tokens.ts test/tokens.test.ts
git commit -m "feat: keep OAuth refresh tokens in a 0600 file"
```

---

### Task 4: Authorization code token provider

**Files:**

- Modify: `src/client/auth.ts` (append; leave the client credentials code alone)
- Test: `test/auth.test.ts` (append)

**Interfaces:**

- Consumes: `refreshAccessToken` (Task 2), `TokenStore` (Task 3), `ShopifyApiError`, the existing `TokenProvider` and `Logger` types in `src/client/auth.ts`.
- Produces:
  - `type AuthorizationCodeTokenProvider = TokenProvider & { hasToken(): boolean; seed(accessToken: string, expiresIn: number): void; forget(): void }`
  - `type AuthorizationCodeTokenProviderOptions = { storeDomain: string; clientId: string; clientSecret: string; store: TokenStore; fetch?: typeof fetch; logger?: Logger; refreshSkewSeconds?: number; now?: () => number }`
  - `createAuthorizationCodeTokenProvider(opts): AuthorizationCodeTokenProvider`
  - Error messages later tasks match on: no login → contains `Run shopify_auth_login`; rejected refresh → `The Shopify login for <shop> is no longer valid. Run shopify_auth_login.`

- [ ] **Step 1: Write the failing tests**

Append to `test/auth.test.ts` (extend the imports):

```ts
import {
  createAuthorizationCodeTokenProvider,
  createClientCredentialsTokenProvider,
  requestAccessToken,
} from "#/client/auth";
import { memoryTokenStore, type StoredShopToken, type TokenStore } from "#/client/tokens";
```

```ts
describe("createAuthorizationCodeTokenProvider", () => {
  const SHOP = "test.myshopify.com";
  const STORED: StoredShopToken = {
    refreshToken: "shprt_old",
    refreshExpiresAt: 2_000_000_000,
    scopes: ["read_products"],
    obtainedAt: 1_700_000_000,
  };
  const seeded = (): TokenStore => memoryTokenStore({ [SHOP]: STORED });
  const grant = (overrides: Record<string, unknown> = {}): Response =>
    jsonResponse({
      access_token: "shpca_new",
      expires_in: 3600,
      scope: "read_products",
      refresh_token: "shprt_new",
      refresh_token_expires_in: 7_776_000,
      ...overrides,
    });
  const make = (store: TokenStore, fetchImpl: ReturnType<typeof vi.fn>, now = () => 1_000_000) =>
    createAuthorizationCodeTokenProvider({
      storeDomain: SHOP,
      clientId: "id",
      clientSecret: "secret",
      store,
      fetch: fetchImpl as unknown as typeof fetch,
      now,
    });

  it("refreshes with the stored refresh token and saves the replacement", async () => {
    const store = seeded();
    const fetchImpl = vi.fn(async () => grant());
    expect(await make(store, fetchImpl).getToken()).toBe("shpca_new");
    const [url, init] = fetchImpl.mock.calls[0] as unknown as [string, RequestInit];
    expect(url).toBe(`https://${SHOP}/admin/oauth/access_token`);
    const body = new URLSearchParams(init.body as string);
    expect(body.get("grant_type")).toBe("refresh_token");
    expect(body.get("refresh_token")).toBe("shprt_old");
    expect(store.read(SHOP)).toEqual({
      refreshToken: "shprt_new",
      refreshExpiresAt: 1000 + 7_776_000,
      scopes: ["read_products"],
      obtainedAt: 1_700_000_000,
    });
  });

  it("keeps the stored refresh token when the response doesn't replace it", async () => {
    const store = seeded();
    const fetchImpl = vi.fn(async () =>
      grant({ refresh_token: undefined, refresh_token_expires_in: undefined }),
    );
    await make(store, fetchImpl).getToken();
    expect(store.read(SHOP)).toEqual(STORED);
  });

  it("reuses the access token until it is inside the skew", async () => {
    let t = 0;
    const fetchImpl = vi.fn(async () => grant());
    const provider = make(seeded(), fetchImpl, () => t);
    await provider.getToken();
    t = (3600 - 121) * 1000;
    await provider.getToken();
    expect(fetchImpl).toHaveBeenCalledTimes(1);
    t = (3600 - 119) * 1000;
    await provider.getToken();
    expect(fetchImpl).toHaveBeenCalledTimes(2);
  });

  it("refreshes again after invalidate()", async () => {
    const fetchImpl = vi.fn(async () => grant());
    const provider = make(seeded(), fetchImpl);
    await provider.getToken();
    provider.invalidate();
    await provider.getToken();
    expect(fetchImpl).toHaveBeenCalledTimes(2);
  });

  it("shares one refresh between concurrent callers", async () => {
    const fetchImpl = vi.fn(async () => grant());
    const provider = make(seeded(), fetchImpl);
    await Promise.all([provider.getToken(), provider.getToken(), provider.getToken()]);
    expect(fetchImpl).toHaveBeenCalledTimes(1);
  });

  it("uses a seeded token without refreshing", async () => {
    const fetchImpl = vi.fn(async () => grant());
    const provider = make(seeded(), fetchImpl);
    provider.seed("shpca_seed", 3600);
    expect(await provider.getToken()).toBe("shpca_seed");
    expect(fetchImpl).not.toHaveBeenCalled();
  });

  it("fails the refresh when the replacement can't be saved", async () => {
    const store: TokenStore = {
      ...seeded(),
      write: () => {
        throw new Error("disk full");
      },
    };
    const fetchImpl = vi.fn(async () => grant());
    const provider = make(store, fetchImpl);
    await expect(provider.getToken()).rejects.toThrow("disk full");
    // Nothing was cached, so the next call tries again rather than using a
    // token whose refresh token only ever existed in memory.
    await expect(provider.getToken()).rejects.toThrow("disk full");
    expect(fetchImpl).toHaveBeenCalledTimes(2);
  });

  it.each([400, 401])("forgets a login Shopify rejects with %i", async (status) => {
    const store = seeded();
    const fetchImpl = vi.fn(async () => jsonResponse({ error: "invalid_grant" }, { status }));
    await expect(make(store, fetchImpl).getToken()).rejects.toThrow(
      `The Shopify login for ${SHOP} is no longer valid. Run shopify_auth_login.`,
    );
    expect(store.read(SHOP)).toBeUndefined();
  });

  it("keeps the login through a server error", async () => {
    const store = seeded();
    const fetchImpl = vi.fn(async () => jsonResponse({}, { status: 503 }));
    await expect(make(store, fetchImpl).getToken()).rejects.toBeInstanceOf(ShopifyApiError);
    expect(store.read(SHOP)).toEqual(STORED);
  });

  it("asks for a login when none is stored, without calling Shopify", async () => {
    const fetchImpl = vi.fn(async () => grant());
    const provider = make(memoryTokenStore(), fetchImpl);
    expect(provider.hasToken()).toBe(false);
    await expect(provider.getToken()).rejects.toThrow(/Run shopify_auth_login/);
    expect(fetchImpl).not.toHaveBeenCalled();
  });

  it("forget() drops the stored and the cached token", async () => {
    const store = seeded();
    const provider = make(
      store,
      vi.fn(async () => grant()),
    );
    provider.seed("shpca_seed", 3600);
    expect(provider.hasToken()).toBe(true);
    provider.forget();
    expect(provider.hasToken()).toBe(false);
    expect(store.read(SHOP)).toBeUndefined();
    await expect(provider.getToken()).rejects.toThrow(/Run shopify_auth_login/);
  });
});
```

- [ ] **Step 2: Run the tests to verify they fail**

Run: `pnpm vitest run test/auth.test.ts`
Expected: FAIL — `createAuthorizationCodeTokenProvider` is not exported.

- [ ] **Step 3: Implement**

In `src/client/auth.ts`, add imports:

```ts
import { refreshAccessToken } from "#/client/oauth";
import type { TokenStore } from "#/client/tokens";
```

Append before `staticTokenProvider`:

```ts
export type AuthorizationCodeTokenProvider = TokenProvider & {
  /** True when a refresh token is stored for the shop. */
  hasToken(): boolean;
  /** Use the access token a login just received, so the first call doesn't refresh. */
  seed(accessToken: string, expiresIn: number): void;
  /** Sign out: drop the stored refresh token and the cached access token. */
  forget(): void;
};

export type AuthorizationCodeTokenProviderOptions = {
  storeDomain: string;
  clientId: string;
  clientSecret: string;
  store: TokenStore;
  fetch?: typeof fetch;
  logger?: Logger;
  /** Refresh this many seconds before `expires_in` lapses. Default 120s. */
  refreshSkewSeconds?: number;
  /** Override `Date.now()` for tests. */
  now?: () => number;
};

const loginRequired = (shop: string): Error =>
  new Error(`No Shopify login is stored for ${shop}. Run shopify_auth_login.`);

/**
 * Access tokens from a stored refresh token (authorization_code mode). Only
 * the 1-hour access token lives in memory; the refresh token lives in the
 * store, and a replacement is saved before the new access token is used —
 * carrying on with a rotated token that only exists in memory would lose the
 * login at the next restart.
 */
export const createAuthorizationCodeTokenProvider = (
  opts: AuthorizationCodeTokenProviderOptions,
): AuthorizationCodeTokenProvider => {
  const skewMs = (opts.refreshSkewSeconds ?? 120) * 1000;
  const now = opts.now ?? Date.now;
  const shop = opts.storeDomain;

  let cached: { token: string; expiresAt: number } | undefined;
  let inflight: Promise<string> | undefined;

  const refresh = async (): Promise<string> => {
    const stored = opts.store.read(shop);
    if (!stored) throw loginRequired(shop);
    opts.logger?.debug?.(`[shopify] refreshing access token via refresh_token`);
    const grant = await refreshAccessToken({
      storeDomain: shop,
      clientId: opts.clientId,
      clientSecret: opts.clientSecret,
      refreshToken: stored.refreshToken,
      ...(opts.fetch ? { fetch: opts.fetch } : {}),
    }).catch((err: unknown) => {
      // Expired, revoked, or the app was uninstalled: the token is dead, so
      // stop offering it. Network and 5xx failures leave it alone.
      if (err instanceof ShopifyApiError && (err.status === 400 || err.status === 401)) {
        opts.store.clear(shop);
        throw new Error(
          `The Shopify login for ${shop} is no longer valid. Run shopify_auth_login.`,
        );
      }
      throw err;
    });
    const nowSeconds = Math.floor(now() / 1000);
    opts.store.write(shop, {
      refreshToken: grant.refreshToken ?? stored.refreshToken,
      refreshExpiresAt:
        grant.refreshTokenExpiresIn !== undefined
          ? nowSeconds + grant.refreshTokenExpiresIn
          : stored.refreshExpiresAt,
      scopes: grant.scope.length > 0 ? grant.scope : stored.scopes,
      obtainedAt: stored.obtainedAt,
    });
    cached = { token: grant.accessToken, expiresAt: now() + grant.expiresIn * 1000 };
    opts.logger?.debug?.(`[shopify] token refreshed; expires_in=${grant.expiresIn}s`);
    return cached.token;
  };

  return {
    async getToken(): Promise<string> {
      if (cached && now() < cached.expiresAt - skewMs) return cached.token;
      if (!inflight) {
        inflight = refresh().finally(() => {
          inflight = undefined;
        });
      }
      return inflight;
    },
    invalidate(): void {
      cached = undefined;
    },
    hasToken: () => opts.store.read(shop) !== undefined,
    seed(accessToken, expiresIn): void {
      cached = { token: accessToken, expiresAt: now() + expiresIn * 1000 };
    },
    forget(): void {
      cached = undefined;
      opts.store.clear(shop);
    },
  };
};
```

(`ShopifyApiError` is already imported at the top of `src/client/auth.ts`.)

- [ ] **Step 4: Run the tests to verify they pass**

Run: `pnpm vitest run test/auth.test.ts`
Expected: PASS, including the existing client credentials tests.

- [ ] **Step 5: Commit**

```bash
pnpm format && pnpm lint && pnpm typecheck && pnpm test
git add src/client/auth.ts test/auth.test.ts
git commit -m "feat: mint access tokens from a stored OAuth refresh token"
```

---

### Task 5: Loopback login

**Files:**

- Create: `src/client/login.ts`
- Create: `test/oauth-helpers.ts`
- Test: `test/login.test.ts`

**Interfaces:**

- Consumes: Task 1 (`Config`, `isConfigured`, `redirectUriProblem`, `setupInstructions`), Task 2 (`buildAuthorizeUrl`, `exchangeCode`, `isShopDomain`, `missingScopes`, `newState`, `statesMatch`, `verifyCallbackHmac`, `callbackHmacMessage`, `REFRESH_TOKEN_LIFETIME_S`), Task 3 (`TokenStore`, `memoryTokenStore`).
- Produces:
  - `checkCallback(query: URLSearchParams, expected: { state: string; shop: string; clientSecret: string }): { code: string } | { error: string }`
  - `type LoginOptions = { config: Config; store: TokenStore; fetch?: typeof fetch; open?: (url: string) => void; timeoutMs?: number; now?: () => number }`
  - `type LoginResult = { shop: string; scopes: string[]; missingScopes: string[]; accessToken: string; expiresIn: number }`
  - `runLoopbackLogin(opts: LoginOptions): Promise<LoginResult>`
  - Test helpers in `test/oauth-helpers.ts`: `freePort(): Promise<number>`, `signCallback(params: Record<string, string>, secret: string): URLSearchParams`, `browser(opts?): { open(url: string): void; page: Promise<{ status: number; body: string }> }`, `tokenResponse(overrides?: Record<string, unknown>): Response`

**Deviation from the spec, on purpose:** the spec says the timeout message carries the authorize URL "so a user whose browser didn't open can still finish by retrying". That doesn't work: each login has its own `state`, so a URL from a run that timed out can never complete a later one. The timeout message tells the user to run `shopify_auth_login` again instead, and leaves the URL out.

- [ ] **Step 1: Write the test helpers**

Create `test/oauth-helpers.ts`:

```ts
import { createHmac } from "node:crypto";
import { createServer } from "node:net";

import { callbackHmacMessage } from "#/client/oauth";

/** A port that was free a moment ago, for a redirect URI the test controls. */
export const freePort = (): Promise<number> =>
  new Promise((resolve, reject) => {
    const server = createServer();
    server.once("error", reject);
    server.listen(0, "127.0.0.1", () => {
      const { port } = server.address() as { port: number };
      server.close(() => resolve(port));
    });
  });

/** Sign callback parameters the way Shopify does. */
export const signCallback = (params: Record<string, string>, secret: string): URLSearchParams => {
  const query = new URLSearchParams(params);
  query.set("hmac", createHmac("sha256", secret).update(callbackHmacMessage(query)).digest("hex"));
  return query;
};

export type BrowserOptions = {
  secret?: string;
  /** Overrides the callback's parameters before signing; `undefined` removes one. */
  params?: Record<string, string | undefined>;
  /** Overrides parameters after signing, to break the signature. */
  tamper?: Record<string, string>;
};

/**
 * Plays the browser and Shopify: given the authorize URL, sends Shopify's
 * callback to its redirect_uri, and keeps the page the server answered with.
 */
export const browser = (opts: BrowserOptions = {}) => {
  let settle!: (page: { status: number; body: string }) => void;
  const page = new Promise<{ status: number; body: string }>((resolve) => {
    settle = resolve;
  });
  const open = (authorizeUrl: string): void => {
    const url = new URL(authorizeUrl);
    const merged: Record<string, string | undefined> = {
      code: "auth-code",
      shop: url.hostname,
      state: url.searchParams.get("state") ?? "",
      timestamp: "1700000000",
      ...opts.params,
    };
    const params = Object.fromEntries(
      Object.entries(merged).filter((entry): entry is [string, string] => entry[1] !== undefined),
    );
    const query = signCallback(params, opts.secret ?? "secret");
    for (const [key, value] of Object.entries(opts.tamper ?? {})) query.set(key, value);
    void fetch(`${url.searchParams.get("redirect_uri")}?${query.toString()}`).then(async (res) =>
      settle({ status: res.status, body: await res.text() }),
    );
  };
  return { open, page };
};

/** Shopify's token endpoint answering with an expiring offline token. */
export const tokenResponse = (overrides: Record<string, unknown> = {}): Response =>
  new Response(
    JSON.stringify({
      access_token: "shpca_access",
      scope: "read_products,read_inventory,read_locations",
      expires_in: 3600,
      refresh_token: "shprt_refresh",
      refresh_token_expires_in: 7_776_000,
      ...overrides,
    }),
    { status: 200, headers: { "content-type": "application/json" } },
  );
```

- [ ] **Step 2: Write the failing tests**

Create `test/login.test.ts`:

```ts
import { createServer } from "node:net";

import { describe, expect, it, vi } from "vitest";

import { checkCallback, runLoopbackLogin } from "#/client/login";
import { memoryTokenStore } from "#/client/tokens";
import { loadConfig, type Config } from "#/config";

import { testConfig } from "./harness.js";
import { browser, freePort, signCallback, tokenResponse } from "./oauth-helpers.js";

const SHOP = "test.myshopify.com";

const authConfig = async (overrides: Partial<Config> = {}): Promise<Config> =>
  testConfig({
    authMode: "authorization_code",
    redirectUri: `http://127.0.0.1:${await freePort()}/callback`,
    ...overrides,
  });

const tokenFetch = (response: () => Response = () => tokenResponse()) =>
  vi.fn(async () => response());

describe("checkCallback", () => {
  const expected = { state: "nonce", shop: SHOP, clientSecret: "secret" };
  const good = { code: "auth-code", shop: SHOP, state: "nonce", timestamp: "1700000000" };

  it("returns the code from a genuine callback", () => {
    expect(checkCallback(signCallback(good, "secret"), expected)).toEqual({ code: "auth-code" });
  });

  it("passes Shopify's refusal through", () => {
    const query = new URLSearchParams({ error: "access_denied" });
    expect(checkCallback(query, expected)).toEqual({
      error: expect.stringContaining("access_denied"),
    });
  });

  it.each([
    ["a forged state", signCallback({ ...good, state: "forged" }, "secret"), "state mismatch"],
    ["a bad signature", signCallback(good, "not-the-secret"), "SHOPIFY_CLIENT_SECRET"],
    [
      "another store",
      signCallback({ ...good, shop: "other.myshopify.com" }, "secret"),
      "other.myshopify.com",
    ],
    ["a lookalike host", signCallback({ ...good, shop: `${SHOP}.evil.com` }, "secret"), "evil.com"],
    [
      "no code",
      signCallback({ shop: SHOP, state: "nonce", timestamp: "1700000000" }, "secret"),
      "no authorization code",
    ],
  ])("refuses %s", (_label, query, text) => {
    expect(checkCallback(query, expected)).toEqual({ error: expect.stringContaining(text) });
  });
});

describe("runLoopbackLogin", () => {
  it("signs in, saves the refresh token and reports the grant", async () => {
    const port = await freePort();
    // A bare, mixed-case handle: the callback's shop must match the normalised domain.
    const config = loadConfig({
      SHOPIFY_STORE_DOMAIN: "Test",
      SHOPIFY_CLIENT_ID: "id",
      SHOPIFY_CLIENT_SECRET: "secret",
      SHOPIFY_AUTH_MODE: "authorization_code",
      SHOPIFY_REDIRECT_URI: `http://127.0.0.1:${port}/callback`,
    } as NodeJS.ProcessEnv);
    const store = memoryTokenStore();
    const fetchImpl = tokenFetch();
    const b = browser();

    const result = await runLoopbackLogin({
      config,
      store,
      fetch: fetchImpl as unknown as typeof fetch,
      open: b.open,
      now: () => 1_000_000,
    });

    expect(result).toEqual({
      shop: SHOP,
      scopes: ["read_products", "read_inventory", "read_locations"],
      missingScopes: [],
      accessToken: "shpca_access",
      expiresIn: 3600,
    });
    expect(store.read(SHOP)).toEqual({
      refreshToken: "shprt_refresh",
      refreshExpiresAt: 1000 + 7_776_000,
      scopes: ["read_products", "read_inventory", "read_locations"],
      obtainedAt: 1000,
    });
    const [, init] = fetchImpl.mock.calls[0] as unknown as [string, RequestInit];
    const body = new URLSearchParams(init.body as string);
    expect(body.get("code")).toBe("auth-code");
    expect(body.get("expiring")).toBe("1");
    expect((await b.page).status).toBe(200);
  });

  it("requests the configured scopes on the authorize URL", async () => {
    const config = await authConfig({ scopes: ["read_products", "write_products"] });
    let authorizeUrl = "";
    const b = browser();
    await runLoopbackLogin({
      config,
      store: memoryTokenStore(),
      fetch: tokenFetch() as unknown as typeof fetch,
      open: (url) => {
        authorizeUrl = url;
        b.open(url);
      },
    });
    const url = new URL(authorizeUrl);
    expect(url.origin).toBe(`https://${SHOP}`);
    expect(url.searchParams.get("scope")).toBe("read_products,write_products");
    expect(url.searchParams.get("redirect_uri")).toBe(config.redirectUri);
  });

  it("saves a narrower grant and says what's missing", async () => {
    const store = memoryTokenStore();
    const result = await runLoopbackLogin({
      config: await authConfig(),
      store,
      fetch: tokenFetch(() => tokenResponse({ scope: "read_products" })) as unknown as typeof fetch,
      open: browser().open,
    });
    expect(result.missingScopes).toEqual(["read_inventory", "read_locations"]);
    expect(store.read(SHOP)?.scopes).toEqual(["read_products"]);
  });

  it("refuses a forged callback without asking Shopify for a token", async () => {
    const store = memoryTokenStore();
    const fetchImpl = tokenFetch();
    const b = browser({ params: { state: "forged" } });
    await expect(
      runLoopbackLogin({
        config: await authConfig(),
        store,
        fetch: fetchImpl as unknown as typeof fetch,
        open: b.open,
      }),
    ).rejects.toThrow(/state mismatch/);
    expect(fetchImpl).not.toHaveBeenCalled();
    expect(store.read(SHOP)).toBeUndefined();
    expect((await b.page).status).toBe(400);
  });

  it("escapes Shopify's error text on the page it shows", async () => {
    const b = browser({ params: { error: "<b>no</b>", code: undefined } });
    await expect(
      runLoopbackLogin({ config: await authConfig(), store: memoryTokenStore(), open: b.open }),
    ).rejects.toThrow(/<b>no<\/b>/);
    const { body } = await b.page;
    expect(body).not.toContain("<b>no</b>");
    expect(body).toContain("&#60;b&#62;no&#60;/b&#62;");
  });

  // Review Focus 4.
  it("answers other paths with 404 and keeps waiting for the callback", async () => {
    const config = await authConfig();
    const b = browser();
    const result = await runLoopbackLogin({
      config,
      store: memoryTokenStore(),
      fetch: tokenFetch() as unknown as typeof fetch,
      open: (url) => {
        void fetch(new URL("/favicon.ico", config.redirectUri)).then((res) => {
          expect(res.status).toBe(404);
          b.open(url);
        });
      },
    });
    expect(result.shop).toBe(SHOP);
  });

  it("gives up after the timeout and says to run the login again", async () => {
    await expect(
      runLoopbackLogin({
        config: await authConfig(),
        store: memoryTokenStore(),
        open: () => {},
        timeoutMs: 50,
      }),
    ).rejects.toThrow(/Timed out .* Run shopify_auth_login again/);
  });

  it("explains a port that is already taken, without opening the browser", async () => {
    const config = await authConfig();
    const blocker = createServer();
    await new Promise<void>((resolve) =>
      blocker.listen(Number(new URL(config.redirectUri).port), "127.0.0.1", resolve),
    );
    const open = vi.fn();
    try {
      await expect(runLoopbackLogin({ config, store: memoryTokenStore(), open })).rejects.toThrow(
        /Could not listen on .*registered on the app/,
      );
      expect(open).not.toHaveBeenCalled();
    } finally {
      await new Promise((resolve) => blocker.close(resolve));
    }
  });

  it("refuses to start without credentials or with an unusable redirect URI", async () => {
    await expect(
      runLoopbackLogin({
        config: await authConfig({ clientSecret: undefined }),
        store: memoryTokenStore(),
      }),
    ).rejects.toThrow(/SHOPIFY_CLIENT_SECRET/);
    await expect(
      runLoopbackLogin({
        config: await authConfig({ redirectUri: "https://example.com/callback" }),
        store: memoryTokenStore(),
      }),
    ).rejects.toThrow(/http:\/\//);
  });
});
```

- [ ] **Step 3: Run the tests to verify they fail**

Run: `pnpm vitest run test/login.test.ts`
Expected: FAIL — `Cannot find module '#/client/login'`.

- [ ] **Step 4: Implement**

Create `src/client/login.ts`:

```ts
import { createServer as createHttpServer } from "node:http";

import {
  buildAuthorizeUrl,
  exchangeCode,
  isShopDomain,
  missingScopes,
  newState,
  REFRESH_TOKEN_LIFETIME_S,
  statesMatch,
  verifyCallbackHmac,
} from "#/client/oauth";
import type { TokenStore } from "#/client/tokens";
import { isConfigured, redirectUriProblem, setupInstructions, type Config } from "#/config";

/** An abandoned login must not leave the callback port bound forever. */
const CALLBACK_TIMEOUT_MS = 180_000;

const escapeHtml = (text: string): string =>
  text.replace(/[&<>"']/g, (c) => `&#${c.charCodeAt(0)};`);

const page = (title: string, body: string): string =>
  `<!doctype html><meta charset="utf-8"><title>${title}</title>` +
  `<body style="font:16px system-ui;margin:4rem auto;max-width:32rem"><h1>${title}</h1><p>${body}</p></body>`;

/**
 * Decide whether one request to the callback path is Shopify's genuine answer
 * to the login this server started. Order matters: a refusal carries no code
 * to check; the state proves the request belongs to this login; the HMAC
 * proves Shopify sent it; the shop proves it's the store we meant.
 */
export const checkCallback = (
  query: URLSearchParams,
  expected: { state: string; shop: string; clientSecret: string },
): { code: string } | { error: string } => {
  const refused = query.get("error");
  if (refused) {
    return { error: `Shopify refused the login: ${query.get("error_description") ?? refused}` };
  }
  if (!statesMatch(query.get("state") ?? "", expected.state)) {
    return {
      error: "OAuth state mismatch — the callback did not come from the login this server started.",
    };
  }
  if (!verifyCallbackHmac(query, expected.clientSecret)) {
    return { error: "The callback's signature didn't verify — check SHOPIFY_CLIENT_SECRET." };
  }
  const shop = query.get("shop") ?? "";
  if (!isShopDomain(shop) || shop !== expected.shop) {
    return {
      error: `The callback is for ${shop || "no store"}, but SHOPIFY_STORE_DOMAIN is ${expected.shop}.`,
    };
  }
  const code = query.get("code");
  if (!code) return { error: "Shopify's callback carried no authorization code." };
  return { code };
};

export type LoginOptions = {
  config: Config;
  store: TokenStore;
  fetch?: typeof fetch;
  /** Called with the authorize URL once the listener is up. */
  open?: (url: string) => void;
  timeoutMs?: number;
  /** Override `Date.now()` for tests. */
  now?: () => number;
};

export type LoginResult = {
  shop: string;
  scopes: string[];
  missingScopes: string[];
  accessToken: string;
  expiresIn: number;
};

/**
 * Run the loopback half of the authorization code grant: listen on the
 * redirect URI, hand the user the consent page, wait for Shopify's callback,
 * exchange the code and save the refresh token.
 *
 * The listener binds the loopback host explicitly. Without a host Node binds
 * every interface, which would put an authorization code — briefly, but
 * really — on the LAN.
 */
export const runLoopbackLogin = async (opts: LoginOptions): Promise<LoginResult> => {
  const { config, store } = opts;
  if (!isConfigured(config)) throw new Error(setupInstructions(config).join(" "));
  const problem = redirectUriProblem(config.redirectUri);
  if (problem) throw new Error(problem);

  const shop = config.storeDomain as string;
  const clientId = config.clientId as string;
  const clientSecret = config.clientSecret as string;
  const redirect = new URL(config.redirectUri);
  const state = newState();
  const url = buildAuthorizeUrl({
    storeDomain: shop,
    clientId,
    scopes: config.scopes,
    redirectUri: config.redirectUri,
    state,
  });
  const timeoutMs = opts.timeoutMs ?? CALLBACK_TIMEOUT_MS;

  const code = await new Promise<string>((resolve, reject) => {
    const server = createHttpServer((req, res) => {
      const incoming = new URL(req.url ?? "/", config.redirectUri);
      if (incoming.pathname !== redirect.pathname) {
        res.writeHead(404, { Connection: "close" }).end();
        return;
      }
      const outcome = checkCallback(incoming.searchParams, { state, shop, clientSecret });
      const html =
        "code" in outcome
          ? page(
              "Approved",
              "Shopify approved the app. You can close this tab; the result appears in your editor.",
            )
          : page("Sign-in failed", escapeHtml(outcome.error));
      res
        .writeHead("code" in outcome ? 200 : 400, {
          "Content-Type": "text/html; charset=utf-8",
          Connection: "close",
        })
        .end(html);
      clearTimeout(timer);
      server.close();
      if ("code" in outcome) resolve(outcome.code);
      else reject(new Error(outcome.error));
    });

    const timer = setTimeout(() => {
      server.close();
      reject(
        new Error(
          `Timed out after ${timeoutMs / 1000}s waiting for Shopify's callback. ` +
            "Run shopify_auth_login again and approve the app in the browser window it opens.",
        ),
      );
    }, timeoutMs);
    // Do not hold the process open just for the callback listener.
    timer.unref?.();

    server.on("error", (err) => {
      clearTimeout(timer);
      reject(
        new Error(
          `Could not listen on ${config.redirectUri}: ${err.message}. The port is fixed because ` +
            "Shopify only redirects to a URL registered on the app, character for character.",
        ),
      );
    });
    const host = redirect.hostname === "localhost" ? "localhost" : "127.0.0.1";
    server.listen(Number(redirect.port), host, () => opts.open?.(url));
  });

  const grant = await exchangeCode({
    storeDomain: shop,
    clientId,
    clientSecret,
    code,
    ...(opts.fetch ? { fetch: opts.fetch } : {}),
  });
  const nowSeconds = Math.floor((opts.now ?? Date.now)() / 1000);
  store.write(shop, {
    refreshToken: grant.refreshToken,
    refreshExpiresAt: nowSeconds + (grant.refreshTokenExpiresIn ?? REFRESH_TOKEN_LIFETIME_S),
    scopes: grant.scope,
    obtainedAt: nowSeconds,
  });
  return {
    shop,
    scopes: grant.scope,
    missingScopes: missingScopes(config.scopes, grant.scope),
    accessToken: grant.accessToken,
    expiresIn: grant.expiresIn,
  };
};
```

- [ ] **Step 5: Run the tests to verify they pass**

Run: `pnpm vitest run test/login.test.ts`
Expected: PASS. If the "port already taken" test hangs instead of failing fast, the `error` handler isn't attached before `listen` — check the order.

- [ ] **Step 6: Commit**

```bash
pnpm format && pnpm lint && pnpm typecheck && pnpm test
git add src/client/login.ts test/oauth-helpers.ts test/login.test.ts
git commit -m "feat: sign in to a store through a loopback OAuth callback"
```

---

### Task 6: Login tools and registration by mode

**Files:**

- Create: `src/tools/auth.ts`
- Modify: `src/tools/index.ts` (whole file shown below)
- Modify: `src/tools/status.ts` (signature only — `registerStatusTool(server, config, client, auth?)`; Task 7 uses the new argument)
- Modify: `src/server.ts`
- Modify: `test/harness.ts` (add `connectAuth`, `storedToken`)
- Test: `test/auth-tools.test.ts`

**Interfaces:**

- Consumes: Task 4 (`AuthorizationCodeTokenProvider`, `createAuthorizationCodeTokenProvider`), Task 5 (`runLoopbackLogin`, `browser`, `freePort`, `tokenResponse`), Task 3 (`TokenStore`, `fileTokenStore`, `memoryTokenStore`, `StoredShopToken`).
- Produces:
  - `type AuthTools = { provider: AuthorizationCodeTokenProvider; store: TokenStore; fetch?: typeof fetch; open?: (url: string) => void; loginTimeoutMs?: number }` (in `src/tools/auth.ts`)
  - `registerAuthTools(server: McpServer, config: Config, auth: AuthTools, onSignedIn: () => void): void`
  - `registerStoreTools(server: McpServer, client: ShopifyGraphQLClient, config: Config): void`
  - `registerTools(server, client, config, auth?: AuthTools): void`
  - `registerStatusTool(server, config, client, auth?: AuthTools): void`
  - `CreateServerOptions` gains `tokenStore?: TokenStore` and `open?: (url: string) => void`
  - Harness: `connectAuth(opts: { fetchImpl: FetchMock; store?: TokenStore; open?: (url: string) => void; overrides?: Partial<Config> }): Promise<{ mcp: Client; store: TokenStore; provider: AuthorizationCodeTokenProvider }>`, `storedToken(overrides?: Partial<StoredShopToken>): StoredShopToken`

- [ ] **Step 1: Extend the harness**

In `test/harness.ts`, add imports:

```ts
import {
  createAuthorizationCodeTokenProvider,
  staticTokenProvider,
  type AuthorizationCodeTokenProvider,
} from "#/client/auth";
import { memoryTokenStore, type StoredShopToken, type TokenStore } from "#/client/tokens";
```

(replace the existing `import { staticTokenProvider } from "#/client/auth";`), and append:

```ts
/** A refresh token that is valid for another 90 days. */
export const storedToken = (overrides: Partial<StoredShopToken> = {}): StoredShopToken => {
  const now = Math.floor(Date.now() / 1000);
  return {
    refreshToken: "shprt_stored",
    refreshExpiresAt: now + 90 * 24 * 60 * 60,
    scopes: ["read_products", "read_inventory", "read_locations"],
    obtainedAt: now,
    ...overrides,
  };
};

export type AuthHarness = {
  mcp: Client;
  store: TokenStore;
  provider: AuthorizationCodeTokenProvider;
};

/**
 * Like `connect`, in authorization_code mode: the GraphQL client gets its
 * tokens from the real provider over `store`, and `fetchImpl` answers both
 * Shopify's token endpoint and the Admin API.
 */
export const connectAuth = async (opts: {
  fetchImpl: FetchMock;
  store?: TokenStore;
  open?: (url: string) => void;
  overrides?: Partial<Config>;
}): Promise<AuthHarness> => {
  const fetchImpl = opts.fetchImpl as unknown as typeof fetch;
  const store = opts.store ?? memoryTokenStore();
  const config = testConfig({ authMode: "authorization_code", ...opts.overrides });
  const provider = createAuthorizationCodeTokenProvider({
    storeDomain: "test.myshopify.com",
    clientId: "id",
    clientSecret: "secret",
    store,
    fetch: fetchImpl,
  });
  const server = new McpServer({ name: "test", version: "0.0.0" });
  const client = new ShopifyGraphQLClient({
    storeDomain: "test.myshopify.com",
    tokenProvider: provider,
    apiVersion: "2026-04",
    fetch: fetchImpl,
  });
  registerTools(server, client, config, {
    provider,
    store,
    fetch: fetchImpl,
    ...(opts.open ? { open: opts.open } : {}),
    loginTimeoutMs: 5_000,
  });

  const [clientTransport, serverTransport] = InMemoryTransport.createLinkedPair();
  const mcp = new Client({ name: "test", version: "0.0.0" });
  await Promise.all([server.connect(serverTransport), mcp.connect(clientTransport)]);
  return { mcp, store, provider };
};
```

- [ ] **Step 2: Write the failing tests**

Create `test/auth-tools.test.ts`:

```ts
import { Client } from "@modelcontextprotocol/client";
import { InMemoryTransport } from "@modelcontextprotocol/server";
import { describe, expect, it, vi } from "vitest";

import { memoryTokenStore } from "#/client/tokens";
import { createServer } from "#/server";

import {
  connect,
  connectAuth,
  graphqlResponse,
  payload,
  storedToken,
  testConfig,
} from "./harness.js";
import { browser, freePort, tokenResponse } from "./oauth-helpers.js";

const SHOP = "test.myshopify.com";
const AUTH_TOOLS = ["shopify_auth_login", "shopify_auth_logout", "shopify_auth_status"];

/** Answers Shopify's token endpoint and the Admin API. */
const shopify = () =>
  vi.fn(async (input: string | URL | Request) =>
    String(input).endsWith("/admin/oauth/access_token")
      ? tokenResponse()
      : graphqlResponse({ data: { shop: { name: "Test" } } }),
  );

const names = async (mcp: Client): Promise<string[]> =>
  (await mcp.listTools()).tools.map((tool) => tool.name).sort();

describe("registration by auth mode", () => {
  it("lists no login tools with client credentials", async () => {
    const mcp = await connect(vi.fn());
    const listed = await names(mcp);
    expect(listed).not.toContain("shopify_auth_login");
    expect(listed).toHaveLength(14);
  });

  it("lists only status, login and logout before a login is stored", async () => {
    const { mcp } = await connectAuth({ fetchImpl: shopify() });
    expect(await names(mcp)).toEqual(AUTH_TOOLS);
  });

  it("lists the store tools at startup when a login is stored", async () => {
    const { mcp } = await connectAuth({
      fetchImpl: shopify(),
      store: memoryTokenStore({ [SHOP]: storedToken() }),
    });
    const listed = await names(mcp);
    expect(listed).toHaveLength(16);
    expect(listed).toEqual(expect.arrayContaining([...AUTH_TOOLS, "shopify_get_shop"]));
  });

  it("annotates login and logout as the spec says", async () => {
    const { mcp } = await connectAuth({ fetchImpl: shopify() });
    const tools = (await mcp.listTools()).tools;
    expect(tools.find((t) => t.name === "shopify_auth_login")?.annotations).toMatchObject({
      readOnlyHint: false,
      destructiveHint: false,
      idempotentHint: true,
    });
    expect(tools.find((t) => t.name === "shopify_auth_logout")?.annotations).toMatchObject({
      readOnlyHint: false,
      destructiveHint: true,
      idempotentHint: true,
    });
  });
});

describe("shopify_auth_login", () => {
  const signIn = async () => {
    const redirectUri = `http://127.0.0.1:${await freePort()}/callback`;
    const fetchImpl = shopify();
    const harness = await connectAuth({
      fetchImpl,
      open: (url) => browser().open(url),
      overrides: { redirectUri },
    });
    let changed = 0;
    harness.mcp.setNotificationHandler("notifications/tools/list_changed", () => {
      changed += 1;
    });
    const login = () => harness.mcp.callTool({ name: "shopify_auth_login", arguments: {} });
    return { ...harness, fetchImpl, login, changed: () => changed };
  };

  it("signs in, registers the store tools and tells the client", async () => {
    const { mcp, store, login, changed, fetchImpl } = await signIn();
    const result = await login();
    expect(result.isError).toBeFalsy();
    const body = payload<Record<string, unknown>>(result);
    expect(body).toMatchObject({ signedIn: true, shop: SHOP, missingScopes: [] });
    expect(JSON.stringify(body)).not.toContain("shpca_access");
    expect(JSON.stringify(body)).not.toContain("shprt_refresh");
    expect(store.read(SHOP)?.refreshToken).toBe("shprt_refresh");
    expect(await names(mcp)).toHaveLength(16);
    await vi.waitFor(() => expect(changed()).toBeGreaterThan(0));

    // The login's own access token is used: the next API call doesn't refresh.
    const calls = fetchImpl.mock.calls.length;
    expect((await mcp.callTool({ name: "shopify_get_shop", arguments: {} })).isError).toBeFalsy();
    const tokenCalls = fetchImpl.mock.calls
      .slice(calls)
      .filter(([input]) => String(input).endsWith("/admin/oauth/access_token"));
    expect(tokenCalls).toHaveLength(0);
  });

  // Review Focus 2: registerTool throws on a duplicate name.
  it("can sign in again in the same process", async () => {
    const { mcp, login } = await signIn();
    expect((await login()).isError).toBeFalsy();
    const second = await login();
    expect(second.isError).toBeFalsy();
    expect(await names(mcp)).toHaveLength(16);
  });

  it("reports a failed login as a tool error", async () => {
    const redirectUri = `http://127.0.0.1:${await freePort()}/callback`;
    const { mcp } = await connectAuth({
      fetchImpl: shopify(),
      open: (url) => browser({ params: { state: "forged" } }).open(url),
      overrides: { redirectUri },
    });
    const result = await mcp.callTool({ name: "shopify_auth_login", arguments: {} });
    expect(result.isError).toBe(true);
    expect(payload<{ error: string }>(result).error).toContain("state mismatch");
    expect(await names(mcp)).toEqual(AUTH_TOOLS);
  });
});

describe("shopify_auth_logout", () => {
  it("forgets the login, and the store tools then ask for a new one", async () => {
    const { mcp, store } = await connectAuth({
      fetchImpl: shopify(),
      store: memoryTokenStore({ [SHOP]: storedToken() }),
    });
    const result = await mcp.callTool({ name: "shopify_auth_logout", arguments: {} });
    expect(payload(result)).toMatchObject({ signedOut: true });
    expect(store.read(SHOP)).toBeUndefined();

    const call = await mcp.callTool({ name: "shopify_get_shop", arguments: {} });
    expect(call.isError).toBe(true);
    expect(payload<{ error: string }>(call).error).toContain("Run shopify_auth_login");
  });

  it("says so when there was nothing to forget", async () => {
    const { mcp } = await connectAuth({ fetchImpl: shopify() });
    const result = await mcp.callTool({ name: "shopify_auth_logout", arguments: {} });
    expect(payload(result)).toMatchObject({ signedOut: false });
  });
});

describe("createServer", () => {
  it("wires authorization_code mode to the token store it is given", async () => {
    const { server } = createServer({
      config: testConfig({ authMode: "authorization_code" }),
      tokenStore: memoryTokenStore(),
      fetch: shopify() as unknown as typeof fetch,
    });
    const [clientTransport, serverTransport] = InMemoryTransport.createLinkedPair();
    const mcp = new Client({ name: "test", version: "0.0.0" });
    await Promise.all([server.connect(serverTransport), mcp.connect(clientTransport)]);
    expect(await names(mcp)).toEqual(AUTH_TOOLS);
  });
});
```

- [ ] **Step 3: Run the tests to verify they fail**

Run: `pnpm vitest run test/auth-tools.test.ts`
Expected: FAIL — `registerTools` takes no fourth argument (typecheck) and no `shopify_auth_login` is listed.

- [ ] **Step 4: Implement the tools**

Create `src/tools/auth.ts`:

```ts
import { execFile } from "node:child_process";

import type { McpServer } from "@modelcontextprotocol/server";
import { z } from "zod";

import type { AuthorizationCodeTokenProvider } from "#/client/auth";
import { runLoopbackLogin } from "#/client/login";
import type { TokenStore } from "#/client/tokens";
import type { Config } from "#/config";
import { wrap } from "#/tools/util";

/** What the login tools need besides the config: built by createServer, faked by tests. */
export type AuthTools = {
  provider: AuthorizationCodeTokenProvider;
  store: TokenStore;
  fetch?: typeof fetch;
  /** Opens the consent page. Defaults to the system browser. */
  open?: (url: string) => void;
  loginTimeoutMs?: number;
};

/** Best effort: a browser that never opens shows up as the login's timeout. */
const openBrowser = (url: string): void => {
  const [cmd, args]: [string, string[]] =
    process.platform === "darwin"
      ? ["open", [url]]
      : process.platform === "win32"
        ? ["explorer.exe", [url]]
        : ["xdg-open", [url]];
  execFile(cmd, args, () => {
    /* nothing to report: the login waits for the callback either way */
  });
};

/**
 * Login and logout for authorization_code mode, as tools so the user never
 * leaves the conversation. `onSignedIn` registers the store tools; it is safe
 * to call more than once.
 */
export const registerAuthTools = (
  server: McpServer,
  config: Config,
  auth: AuthTools,
  onSignedIn: () => void,
): void => {
  server.registerTool(
    "shopify_auth_login",
    {
      title: "Shopify: Auth Login",
      description:
        "Sign in to the store in a browser with Shopify's OAuth authorization code grant. " +
        "Opens the store's consent page, waits up to three minutes for the approval on a " +
        "loopback port, and stores a refresh token, so this is a one-time step. Once it " +
        "succeeds the store tools are registered. Run it again to sign in afresh, for " +
        "example after changing the requested scopes.",
      inputSchema: z.object({}),
      // Not read-only (it writes the token file), but not gated by
      // SHOPIFY_ALLOW_WRITES: signing in changes nothing on the store.
      annotations: { readOnlyHint: false, destructiveHint: false, idempotentHint: true },
    },
    async () =>
      wrap(async () => {
        const result = await runLoopbackLogin({
          config,
          store: auth.store,
          open: auth.open ?? openBrowser,
          ...(auth.fetch ? { fetch: auth.fetch } : {}),
          ...(auth.loginTimeoutMs ? { timeoutMs: auth.loginTimeoutMs } : {}),
        });
        auth.provider.seed(result.accessToken, result.expiresIn);
        onSignedIn();
        return {
          signedIn: true,
          shop: result.shop,
          scopes: result.scopes,
          missingScopes: result.missingScopes,
          note:
            "The store tools are registered now. If your client doesn't list them, restart " +
            "the MCP server — the login is saved.",
        };
      }),
  );

  server.registerTool(
    "shopify_auth_logout",
    {
      title: "Shopify: Auth Logout",
      description:
        "Forget the stored Shopify login for this store. The store tools stay listed but " +
        "fail until shopify_auth_login runs again. This only deletes the local refresh " +
        "token: to revoke the app's access, uninstall it from the store's admin.",
      inputSchema: z.object({}),
      annotations: { readOnlyHint: false, destructiveHint: true, idempotentHint: true },
    },
    async () =>
      wrap(async () => {
        const had = auth.provider.hasToken();
        auth.provider.forget();
        return {
          signedOut: had,
          note: had
            ? "Refresh token deleted. Uninstall the app from the store's admin to revoke access."
            : "No login was stored.",
        };
      }),
  );
};
```

- [ ] **Step 5: Split registration by mode**

Replace `src/tools/index.ts` with:

```ts
import type { McpServer } from "@modelcontextprotocol/server";

import type { ShopifyGraphQLClient } from "#/client/graphql";
import { isConfigured, type Config } from "#/config";
import { registerAuthTools, type AuthTools } from "#/tools/auth";
import { registerCollectionTools } from "#/tools/collections";
import { registerGraphqlTool } from "#/tools/graphql";
import { registerGraphqlMutationTool } from "#/tools/graphql-mutation";
import { registerInventoryTools } from "#/tools/inventory";
import { registerMetafieldTools } from "#/tools/metafields";
import { registerProductTools } from "#/tools/products";
import { registerShopTools } from "#/tools/shop";
import { registerStatusTool } from "#/tools/status";
import { registerVariantTools } from "#/tools/variants";
import { registerInventoryWriteTools } from "#/tools/write-inventory";
import { registerMetafieldWriteTools } from "#/tools/write-metafields";
import { registerProductWriteTools } from "#/tools/write-products";

/**
 * The tools that call the Admin API — everything but status and auth.
 *
 * Write tools are registered only when SHOPIFY_ALLOW_WRITES enables them: at
 * "off" a client can't see, and so can't call, any of them.
 */
export const registerStoreTools = (
  server: McpServer,
  client: ShopifyGraphQLClient,
  config: Config,
): void => {
  const { apiVersion } = config;
  registerProductTools(server, client);
  registerVariantTools(server, client);
  registerMetafieldTools(server, client);
  registerCollectionTools(server, client);
  registerInventoryTools(server, client);
  registerShopTools(server, client);
  registerGraphqlTool(server, client, apiVersion);

  if (config.writes === "off") return;
  registerMetafieldWriteTools(server, client);
  registerProductWriteTools(server, client);
  registerInventoryWriteTools(server, client);
  // Raw mutations reach anything the scopes allow, so they need the higher level.
  if (config.writes === "all") registerGraphqlMutationTool(server, client, apiVersion);
};

/**
 * Register the Shopify tools.
 *
 * shopify_auth_status comes first and unconditionally, so an unconfigured
 * server is still a useful one — it can say what to set — rather than a
 * connection that closes with its own error message swallowed.
 *
 * In authorization_code mode the store tools wait for a login: registered now
 * if one is stored, otherwise by shopify_auth_login once it succeeds. The SDK
 * sends notifications/tools/list_changed when a tool is added to a connected
 * server, so the client sees them without a restart.
 */
export const registerTools = (
  server: McpServer,
  client: ShopifyGraphQLClient,
  config: Config,
  auth?: AuthTools,
): void => {
  registerStatusTool(server, config, client, auth);
  if (!isConfigured(config)) return;
  if (config.authMode === "client_credentials") {
    registerStoreTools(server, client, config);
    return;
  }
  if (!auth) {
    throw new Error("authorization_code mode needs the login context; createServer provides it.");
  }
  let registered = false;
  const ensureStoreTools = (): void => {
    // registerTool throws on a duplicate name, and signing in twice is allowed.
    if (registered) return;
    registered = true;
    registerStoreTools(server, client, config);
  };
  registerAuthTools(server, config, auth, ensureStoreTools);
  if (auth.provider.hasToken()) ensureStoreTools();
};
```

In `src/tools/status.ts`, change only the signature (Task 7 fills it in):

```ts
import type { AuthTools } from "#/tools/auth";
```

```ts
export const registerStatusTool = (
  server: McpServer,
  config: Config,
  client: ShopifyGraphQLClient,
  _auth?: AuthTools,
): void => {
```

- [ ] **Step 6: Wire `createServer`**

Replace `src/server.ts` from the imports through `createServer` with:

```ts
import { McpServer } from "@modelcontextprotocol/server";

import { BUILD_INFO } from "#/build-info";
import {
  createAuthorizationCodeTokenProvider,
  createClientCredentialsTokenProvider,
  type TokenProvider,
} from "#/client/auth";
import { ShopifyGraphQLClient, type Logger } from "#/client/graphql";
import { fileTokenStore, type TokenStore } from "#/client/tokens";
import type { Config } from "#/config";
import type { AuthTools } from "#/tools/auth";
import { registerTools } from "#/tools/index";

export const SERVER_NAME = BUILD_INFO.name;
export const SERVER_VERSION = BUILD_INFO.version;
export const USER_AGENT = `mcp-shopify-js/${BUILD_INFO.version}`;

export type CreateServerOptions = {
  config: Config;
  fetch?: typeof fetch;
  logger?: Logger;
  /** authorization_code mode: where refresh tokens live. Defaults to the file at `config.tokenPath`. */
  tokenStore?: TokenStore;
  /** authorization_code mode: how the consent page is opened. Defaults to the system browser. */
  open?: (url: string) => void;
};

export type CreatedServer = {
  server: McpServer;
  client: ShopifyGraphQLClient;
};

export const createServer = (opts: CreateServerOptions): CreatedServer => {
  const { config } = opts;
  const server = new McpServer({ name: SERVER_NAME, version: SERVER_VERSION });
  // Placeholders when unconfigured: the client is built either way so
  // `createServer` stays total, but no API-calling tool is registered, so it is
  // never actually asked for a token.
  const credentials = {
    storeDomain: config.storeDomain ?? "",
    clientId: config.clientId ?? "",
    clientSecret: config.clientSecret ?? "",
    ...(opts.fetch ? { fetch: opts.fetch } : {}),
    ...(opts.logger ? { logger: opts.logger } : {}),
  };

  let tokenProvider: TokenProvider;
  let auth: AuthTools | undefined;
  if (config.authMode === "authorization_code") {
    const store = opts.tokenStore ?? fileTokenStore(config.tokenPath);
    const provider = createAuthorizationCodeTokenProvider({ ...credentials, store });
    tokenProvider = provider;
    auth = {
      provider,
      store,
      ...(opts.fetch ? { fetch: opts.fetch } : {}),
      ...(opts.open ? { open: opts.open } : {}),
    };
  } else {
    tokenProvider = createClientCredentialsTokenProvider(credentials);
  }

  const client = new ShopifyGraphQLClient({
    storeDomain: config.storeDomain ?? "",
    tokenProvider,
    apiVersion: config.apiVersion,
    maxRetries: config.maxRetries,
    userAgent: USER_AGENT,
    ...(opts.fetch ? { fetch: opts.fetch } : {}),
    ...(opts.logger ? { logger: opts.logger } : {}),
  });
  registerTools(server, client, config, auth);
  return { server, client };
};
```

- [ ] **Step 7: Run the tests to verify they pass**

Run: `pnpm vitest run test/auth-tools.test.ts && pnpm typecheck && pnpm test`
Expected: PASS, and `test/tools.test.ts` still counts 14 tools in client credentials mode. If the `list_changed` assertion times out, check that `McpServer` advertised `tools.listChanged` (it does in 2.3.1 once any tool is registered before `connect`; `shopify_auth_status` always is).

- [ ] **Step 8: Commit**

```bash
pnpm format && pnpm lint
git add src/tools/auth.ts src/tools/index.ts src/tools/status.ts src/server.ts test/harness.ts test/auth-tools.test.ts
git commit -m "feat: add shopify_auth_login and shopify_auth_logout"
```

---

### Task 7: Status in authorization_code mode

**Files:**

- Modify: `src/tools/status.ts`
- Test: `test/status.test.ts` (append)

**Interfaces:**

- Consumes: `AuthTools` (Task 6), `setupInstructions(config, signedIn)` (Task 1), `connectAuth` / `storedToken` (Task 6 harness).
- Produces: `shopify_auth_status` output gains `authMode` always, and in authorization_code mode `signedIn`, `tokenPath`, `redirectUri`, `requestedScopes`, `refreshTokenExpiresAt` (ISO string or `null`); `loginWarnings(stored: StoredShopToken | undefined, nowMs?: number): string[]` exported for tests.

- [ ] **Step 1: Write the failing tests**

Append to `test/status.test.ts`. Merge the imports into the existing ones (one import per module, or oxlint complains): add `loginWarnings` to the `#/tools/status` import, `connectAuth` and `storedToken` to the `./harness.js` import, and a new

```ts
import { memoryTokenStore } from "#/client/tokens";
```

```ts
describe("shopify_auth_status in authorization_code mode", () => {
  type AuthStatus = Status & {
    authMode: string;
    signedIn: boolean;
    tokenPath: string;
    redirectUri: string;
    requestedScopes: string[];
    refreshTokenExpiresAt: string | null;
    setup: string[];
  };

  it("reports the mode and the client credentials install without login fields", async () => {
    const result = await status(scopesResponse(["read_products"]));
    expect(result).toMatchObject({ authMode: "client_credentials" });
    expect(result).not.toHaveProperty("signedIn");
  });

  it("says how to sign in, without calling the API, before a login is stored", async () => {
    const fetchImpl = vi.fn();
    const { mcp } = await connectAuth({ fetchImpl });
    const result = payload<AuthStatus>(
      await mcp.callTool({ name: "shopify_auth_status", arguments: {} }),
    );
    expect(result).toMatchObject({
      authMode: "authorization_code",
      signedIn: false,
      tokenPath: "/nonexistent/mcp-shopify/tokens.json",
      redirectUri: "http://127.0.0.1:8726/callback",
      requestedScopes: ["read_products", "read_inventory", "read_locations"],
      refreshTokenExpiresAt: null,
      scopes: null,
    });
    expect(result.setup.join(" ")).toContain("shopify_auth_login");
    expect(fetchImpl).not.toHaveBeenCalled();
  });

  it("reports a stored login and its expiry", async () => {
    const expiresAt = Math.floor(Date.now() / 1000) + 60 * 24 * 60 * 60;
    const fetchImpl = vi.fn(async (input: string | URL | Request) =>
      String(input).endsWith("/admin/oauth/access_token")
        ? graphqlResponse({ access_token: "shpca_x", expires_in: 3600 })
        : graphqlResponse({
            data: { currentAppInstallation: { accessScopes: [{ handle: "read_products" }] } },
          }),
    );
    const { mcp } = await connectAuth({
      fetchImpl,
      store: memoryTokenStore({
        "test.myshopify.com": storedToken({ refreshExpiresAt: expiresAt }),
      }),
    });
    const result = payload<AuthStatus>(
      await mcp.callTool({ name: "shopify_auth_status", arguments: {} }),
    );
    expect(result.signedIn).toBe(true);
    expect(result.refreshTokenExpiresAt).toBe(new Date(expiresAt * 1000).toISOString());
    expect(result.scopes).toEqual(["read_products"]);
    expect(result.setup).toEqual([]);
    expect(result.warnings).toEqual([]);
  });
});

describe("loginWarnings", () => {
  const now = Date.UTC(2026, 9, 15);
  const at = (days: number) => storedToken({ refreshExpiresAt: now / 1000 + days * 86_400 });

  it("warns two weeks before the login runs out", () => {
    expect(loginWarnings(at(10), now)).toEqual([
      expect.stringContaining("run shopify_auth_login before then"),
    ]);
  });

  it("stays quiet with time to spare, or with no login", () => {
    expect(loginWarnings(at(30), now)).toEqual([]);
    expect(loginWarnings(undefined, now)).toEqual([]);
  });
});
```

- [ ] **Step 2: Run the tests to verify they fail**

Run: `pnpm vitest run test/status.test.ts`
Expected: FAIL — `loginWarnings` is not exported and `authMode` is missing.

- [ ] **Step 3: Implement**

In `src/tools/status.ts`, add the import:

```ts
import type { StoredShopToken } from "#/client/tokens";
```

Add after `writeWarnings`:

```ts
const EXPIRY_WARNING_MS = 14 * 24 * 60 * 60 * 1000;

/** A login that is about to run out, said while there is still time to renew it. */
export const loginWarnings = (
  stored: StoredShopToken | undefined,
  nowMs: number = Date.now(),
): string[] => {
  if (!stored) return [];
  const expiresMs = stored.refreshExpiresAt * 1000;
  if (expiresMs - nowMs > EXPIRY_WARNING_MS) return [];
  return [
    `The stored Shopify login expires on ${new Date(expiresMs).toISOString()}; ` +
      "run shopify_auth_login before then to renew it.",
  ];
};
```

Rename the signature's `_auth` back to `auth`, extend the description's first sentence to mention sign-in state (`"Report whether this server has working Shopify credentials or a stored login, …"`), and replace the handler body with:

```ts
    async () =>
      wrap(async () => {
        const configured = isConfigured(config);
        const authCode = config.authMode === "authorization_code";
        const stored =
          authCode && config.storeDomain ? auth?.store.read(config.storeDomain) : undefined;
        const signedIn = stored !== undefined;
        // Best-effort and only when there is a token to use: this tool must
        // answer even when the API can't, and before anyone has signed in.
        const access =
          configured && (!authCode || signedIn) ? await fetchScopes(client) : { scopes: null };
        return {
          configured,
          authMode: config.authMode,
          ...(authCode && {
            signedIn,
            tokenPath: config.tokenPath,
            redirectUri: config.redirectUri,
            requestedScopes: config.scopes,
            refreshTokenExpiresAt: stored
              ? new Date(stored.refreshExpiresAt * 1000).toISOString()
              : null,
          }),
          store: config.storeDomain ?? null,
          apiVersion: config.apiVersion,
          writes: config.writes,
          ...access,
          warnings: [...writeWarnings(config, access.scopes), ...loginWarnings(stored)],
          setup: setupInstructions(config, signedIn),
        };
      }),
```

- [ ] **Step 4: Run the tests to verify they pass**

Run: `pnpm vitest run test/status.test.ts && pnpm test`
Expected: PASS, including the existing status tests.

- [ ] **Step 5: Commit**

```bash
pnpm format && pnpm lint && pnpm typecheck && pnpm test
git add src/tools/status.ts test/status.test.ts
git commit -m "feat: report the OAuth login in shopify_auth_status"
```

---

### Task 8: CLI, exports, CI and docs

**Files:**

- Modify: `src/cli.ts`
- Modify: `src/index.ts`
- Modify: `.github/workflows/ci.yml`
- Modify: `README.md`
- Modify: `.env.example`

**Interfaces:**

- Consumes: everything above.
- Produces: the public package exports listed in Step 2; documentation.

- [ ] **Step 1: CLI startup lines**

In `src/cli.ts`, add `import { fileTokenStore } from "#/client/tokens";`, change the "connected" line to include the mode, and add the login hint after the `!isConfigured` block:

```ts
stderrLogger.warn(
  `shopify-mcp connected (store=${config.storeDomain}, api=${config.apiVersion}, auth=${config.authMode}, writes=${config.writes})`,
);
```

```ts
if (
  isConfigured(config) &&
  config.authMode === "authorization_code" &&
  !fileTokenStore(config.tokenPath).read(config.storeDomain ?? "")
) {
  stderrLogger.warn("  no Shopify login stored — only the status and login tools are listed:");
  for (const line of setupInstructions(config)) stderrLogger.warn(`  ${line}`);
}
```

- [ ] **Step 2: Package exports**

In `src/index.ts`, extend the `#/client/auth` export block with `createAuthorizationCodeTokenProvider`, `type AuthorizationCodeTokenProvider` and `type AuthorizationCodeTokenProviderOptions`, and add:

```ts
export { runLoopbackLogin, type LoginOptions, type LoginResult } from "#/client/login";
export {
  fileTokenStore,
  memoryTokenStore,
  type StoredShopToken,
  type TokenStore,
} from "#/client/tokens";
```

- [ ] **Step 3: Second CI smoke test**

In `.github/workflows/ci.yml`, after the "MCP smoke test 🧪" step, add:

```yaml
# The same check in authorization_code mode with no login stored: the
# server must start, list the login tool and hold the store tools back,
# with a token path it can't even read.
- name: MCP smoke test, OAuth mode 🧪
  run: |
    printf '%s\n' \
      '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"ci","version":"0"}}}' \
      '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
      '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' \
    | env SHOPIFY_AUTH_MODE=authorization_code SHOPIFY_STORE_DOMAIN=ci-store \
        SHOPIFY_CLIENT_ID=ci SHOPIFY_CLIENT_SECRET=ci HOME=/nonexistent XDG_CONFIG_HOME= \
        node dist/cli.js 2>/dev/null > /tmp/tools-oauth.json
    grep -q 'shopify_auth_login' /tmp/tools-oauth.json \
      || { echo "server did not list shopify_auth_login in authorization_code mode"; exit 1; }
    if grep -q 'shopify_list_products' /tmp/tools-oauth.json; then
      echo "store tools were listed before any login"; exit 1
    fi
```

Run both smoke tests locally to prove them: `pnpm build`, then paste each step's `run:` block into a shell (they write to `/tmp`, which is fine for a throwaway check). Expected: no output and exit status 0 from both.

- [ ] **Step 4: README**

Make these edits to `README.md`:

1. **Features** — add a bullet after the client credentials one:

   ```markdown
   - Optional **OAuth sign-in** (`SHOPIFY_AUTH_MODE=authorization_code`) for stores outside your
     organization: `shopify_auth_login` opens the consent page in a browser and the store tools
     appear once you approve. See [Sign in with OAuth](#sign-in-with-oauth).
   ```

2. **Your credentials** — keep both paragraphs, and add after them:

   ```markdown
   **Except in authorization-code mode.** With `SHOPIFY_AUTH_MODE=authorization_code` the server
   keeps a refresh token at `SHOPIFY_TOKEN_PATH`, created `0600` in a `0700` directory. With your
   client secret it mints 1-hour Admin API tokens until it runs out (90 days, as Shopify issues
   them), so anyone who has both the file and the secret can too. Uninstalling the app from the
   store revokes it; `shopify_auth_logout` only deletes the local copy.
   ```

3. **Configure** table — add four rows after `SHOPIFY_ALLOW_RAW_MUTATIONS`:

   ```markdown
   | `SHOPIFY_AUTH_MODE` | no | `authorization_code` to sign in with OAuth instead. See [Sign in with OAuth](#sign-in-with-oauth). |
   | `SHOPIFY_TOKEN_PATH` | no | OAuth mode: where refresh tokens are kept. Defaults to `$XDG_CONFIG_HOME/mcp-shopify/tokens.json`. |
   | `SHOPIFY_REDIRECT_URI` | no | OAuth mode: the login callback. Defaults to `http://127.0.0.1:8726/callback`. |
   | `SHOPIFY_SCOPES` | no | OAuth mode: comma-separated scopes to request. Defaults to what the enabled tools need. |
   ```

   (Let `pnpm format` re-align the table.)

4. **New section** after `## Writes`, before `## Development`:

   ```markdown
   ## Sign in with OAuth

   The default client credentials grant only works for stores in the same Shopify organization
   as the app. To reach any other store — a client's, say — set
   `SHOPIFY_AUTH_MODE=authorization_code` and sign in from the conversation.

   1. On the app in the [Dev Dashboard](https://dev.shopify.com), add
      `http://127.0.0.1:8726/callback` as a redirect URL. It must match `SHOPIFY_REDIRECT_URI`
      exactly, so change both together.
   2. <How to make the app installable on a store outside the organization — the wording the
      user reported in Task 0, Step 1.>
   3. Set `SHOPIFY_AUTH_MODE=authorization_code` next to the usual three variables and start
      the server. Until you sign in it lists only `shopify_auth_status`, `shopify_auth_login`
      and `shopify_auth_logout`.
   4. Ask the agent to sign in. `shopify_auth_login` opens the store's consent page and waits
      up to three minutes; once you approve, the store tools appear. If your client doesn't
      refresh its tool list by itself, restart the server — the login is saved.

   The login asks for `SHOPIFY_SCOPES`, by default `read_products,read_inventory,read_locations`,
   plus `write_products,write_inventory` with `SHOPIFY_ALLOW_WRITES=1`. If the store grants fewer,
   the login is kept and `missingScopes` says which are absent.

   Shopify issues the refresh token for 90 days. `shopify_auth_status` shows when the stored one
   runs out and warns two weeks ahead; run `shopify_auth_login` again to renew it.

   The callback goes to `127.0.0.1` on the machine running the server, so the browser has to be
   on that machine too. That rules out the Docker image (Option B): use npx or a checkout.
   ```

   Replace step 2's placeholder with the user's answer from Task 0 before committing. If they
   didn't give one, ask; do not invent Dev Dashboard menu names.

5. **Tools** — after the tools table, add:

   ```markdown
   In authorization-code mode two more are listed: `shopify_auth_login` and
   `shopify_auth_logout`. See [Sign in with OAuth](#sign-in-with-oauth).
   ```

- [ ] **Step 5: `.env.example`**

Add before the `SHOPIFY_DEBUG` block:

```bash
# OAuth sign-in (optional). Leave unset for the client_credentials grant above,
# which only reaches stores in the app's own organization. With
# authorization_code, run shopify_auth_login to sign in in a browser; the
# refresh token is kept at SHOPIFY_TOKEN_PATH (0600).
#   SHOPIFY_REDIRECT_URI must be registered on the app, character for character.
#   SHOPIFY_SCOPES defaults to what the enabled tools need.
SHOPIFY_AUTH_MODE=
SHOPIFY_TOKEN_PATH=
SHOPIFY_REDIRECT_URI=
SHOPIFY_SCOPES=
```

Then check that empty values keep today's defaults: `SHOPIFY_AUTH_MODE=` empty is client credentials (Task 1's `parseAuthMode`), and empty `SHOPIFY_TOKEN_PATH` / `SHOPIFY_REDIRECT_URI` / `SHOPIFY_SCOPES` go through `trimmed` / `splitScopes` and fall back. Add this test to `test/config.test.ts` under `describe("auth mode")`:

```ts
it("treats the empty values in .env.example as unset", () => {
  const cfg = load({
    SHOPIFY_AUTH_MODE: "",
    SHOPIFY_TOKEN_PATH: "",
    SHOPIFY_REDIRECT_URI: "",
    SHOPIFY_SCOPES: "",
  });
  expect(cfg.authMode).toBe("client_credentials");
  expect(cfg.tokenPath).toBe(join(homedir(), ".config", "mcp-shopify", "tokens.json"));
  expect(cfg.redirectUri).toBe("http://127.0.0.1:8726/callback");
  expect(cfg.scopes).toEqual(["read_products", "read_inventory", "read_locations"]);
  expect(cfg.configWarnings).toEqual([]);
});
```

- [ ] **Step 6: Verify everything**

Run: `pnpm format && pnpm lint && pnpm typecheck && pnpm test && pnpm build`
Expected: all pass.

Then check the supply-chain claim the README makes still holds:

Run: `grep -hoE '^import[^;]*from "[^"]+"' dist/*.js | sort -u`
Expected: only `@modelcontextprotocol/server` entrypoints, `zod`, and `node:` builtins (now including `node:http`, `node:crypto`, `node:fs`, `node:os`, `node:path`, `node:child_process`).

- [ ] **Step 7: Commit**

```bash
git add src/cli.ts src/index.ts .github/workflows/ci.yml README.md .env.example test/config.test.ts
git commit -m "docs: document OAuth sign-in and smoke-test it in CI"
```
