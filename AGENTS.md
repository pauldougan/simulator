# AGENTS.md — GOV.UK One Login Simulator

This file helps AI agents and automated tools understand how to work with this codebase.

---

## What This Project Does

This is a Node.js/TypeScript Express application that simulates the GOV.UK One Login OpenID Connect provider. It allows relying parties (RPs) to test their OIDC/OAuth2 integration without connecting to the real service.

It implements:
- `/authorize` — Authorization endpoint (GET, query params or signed request object)
- `/token` — Token endpoint (returns `access_token` + `id_token`)
- `/userinfo` — UserInfo endpoint
- `/logout` — RP-initiated logout
- `/.well-known/openid-configuration` — Discovery document
- `/.well-known/jwks.json` — Public signing keys
- `/.well-known/did.json` — DID document for core identity
- `/config` (GET/POST) — Runtime configuration endpoint
- `/trustmark` — Trust mark endpoint
- `/form-submit` — Interactive mode form handler

---

## Tech Stack

| Concern | Tool |
|---|---|
| Language | TypeScript (strict mode) |
| Runtime | Node.js (version pinned in `Dockerfile`) |
| Framework | Express 4 |
| JWT / JOSE | `jose` library |
| Password hashing | `argon2` (Argon2id) |
| Logging | `pino` |
| Validation | `express-validator` |
| Tests | Jest + Supertest (unit/integration), Cucumber + Selenium (acceptance) |
| Linting | ESLint + Prettier |
| Containerisation | Docker (multi-stage build) |

---

## Project Layout

```
src/
  app.ts                  # Express app factory — all routes registered here
  server.ts               # Entry point (starts HTTP server)
  config.ts               # Singleton Config class — all runtime state lives here
  constants.ts            # Private signing keys, valid values, expiry constants
  logger.ts               # Pino logger instance

  components/
    authorise/            # /authorize handler
    token/                # /token handler + helpers (sign, create tokens)
      client-authentication/  # private_key_jwt and client_secret_post validators
      helper/             # createAccessToken, createIdToken, signToken, key helpers
    user-info/            # /userinfo handler
    config/               # GET+POST /config handlers
    openid-configuration/ # /.well-known/openid-configuration
    jwks/                 # /.well-known/jwks.json
    did/                  # /.well-known/did.json
    logout/               # /logout handler
    trustmark/            # /trustmark handler
    form-submit/          # /form-submit (interactive mode)
    utils/                # fake-signature, make-header-invalid helpers

  errors/                 # Typed error classes
  middleware/             # dedupeQueryParams middleware
  parse/                  # parseAuthRequest, parseTokenRequest
  types/                  # TypeScript interfaces + express-validator schemas
  validators/             # Business logic validators (VTR, scopes, claims, etc.)
  utils/utils.ts          # Shared utility functions

tests/
  integration/            # Supertest integration tests (one file per endpoint)
  acceptance/             # Cucumber/Selenium end-to-end tests
    micro-rp/             # Minimal RP used during acceptance tests
```

---

## Build & Run

```bash
# Install dependencies
npm ci

# Build TypeScript
npm run build

# Start server (port 3000)
npm run start

# Or run via Docker
docker compose up --build
```

The server reads configuration from environment variables on startup (see `src/config.ts` constructor). All defaults are defined there.

---

## Key Commands

```bash
npm run test              # Unit + integration tests (Jest)
npm run test:coverage     # Tests with coverage report
npm run check:lint        # ESLint
npm run check:pretty      # Prettier check
npm run fix               # Auto-fix lint + formatting
npm run acceptance-test   # Cucumber acceptance tests (requires Docker)
```

Pre-commit hooks run `check:lint` and `check:pretty` via Husky.

---

## Configuration System

All runtime config is held in the `Config` singleton (`src/config.ts`). It is initialised from environment variables and can be updated at runtime via `POST /config`.

### Important environment variables

| Variable | Purpose | Default |
|---|---|---|
| `CLIENT_ID` | OIDC client ID the simulator expects | `HGIOgho9HIRhgoepdIOPFdIUWgewi0jw` |
| `PUBLIC_KEY` | PEM public key for validating `client_assertion` | (RSA key in defaults) |
| `PUBLIC_KEY_SOURCE` | `STATIC` or `JWKS` | `STATIC` |
| `JWKS_URL` | URL of RP's JWKS endpoint (when `PUBLIC_KEY_SOURCE=JWKS`) | unset |
| `REDIRECT_URLS` | Comma-separated allowed redirect URIs | `http://localhost:8080/oidc/...` |
| `SCOPES` | Comma-separated supported scopes | `openid,email,phone` |
| `CLAIMS` | Comma-separated supported identity claims | coreIdentityJWT, address, returnCode |
| `CLIENT_LOCS` | Comma-separated levels of confidence | `P0,P2` |
| `SIMULATOR_URL` | Base URL the simulator is hosted at | `http://localhost:3000` |
| `INTERACTIVE_MODE` | Show config form after `/authorize` | `false` |
| `PKCE_ENABLED` | Require PKCE on authorize/token | `false` |
| `TOKEN_AUTH_METHOD` | `private_key_jwt` or `client_secret_post` | `private_key_jwt` |
| `CLIENT_SECRET_HASH` | Argon2id hash of client secret | unset |
| `ID_TOKEN_SIGNING_ALGORITHM` | `ES256` or `RS256` | `ES256` |
| `IDENTITY_VERIFICATION_SUPPORTED` | Enable identity claims | `true` |
| `PUBLISH_NEW_ID_TOKEN_SIGNING_KEYS` | Publish secondary signing keys on JWKS | `false` |
| `USE_NEW_ID_TOKEN_SIGNING_KEYS` | Sign tokens with secondary keys | `false` |
| `ID_TOKEN_ERRORS` | Comma-separated error scenarios | unset |
| `CORE_IDENTITY_ERRORS` | Comma-separated error scenarios | unset |
| `AUTHORISE_ERRORS` | Comma-separated error scenarios | unset |
| `SUB` | Subject identifier returned | `urn:fdc:gov.uk:2022:...` |
| `EMAIL` | Email returned in userinfo | `test@example.com` |

### Runtime config via API

```bash
curl -X POST http://localhost:3000/config \
  -H 'Content-Type: application/json' \
  -d '{
    "clientConfiguration": { "clientId": "my-client", "redirectUrls": ["https://..."] },
    "responseConfiguration": { "sub": "urn:...", "email": "user@example.com" },
    "errorConfiguration": { "idTokenErrors": ["INVALID_ISS"] }
  }'
```

Calling `POST /config` without `errorConfiguration` clears all configured errors.

---

## Error Simulation

The simulator can return deliberately broken responses for testing RP resilience.

**Authorise errors** (returned at `/authorize`):
- `ACCESS_DENIED`
- `TEMPORARILY_UNAVAILABLE`

**ID token errors** (malformed fields in the issued ID token):
- `INVALID_ISS`, `INVALID_AUD`, `INVALID_ALG_HEADER`, `INVALID_SIGNATURE`
- `TOKEN_EXPIRED`, `TOKEN_NOT_VALID_YET`, `NONCE_NOT_MATCHING`, `INCORRECT_VOT`

**Core identity errors** (malformed fields in the core identity JWT):
- `INVALID_ALG_HEADER`, `INVALID_SIGNATURE`, `INVALID_ISS`, `INVALID_AUD`
- `INCORRECT_SUB`, `TOKEN_EXPIRED`

---

## Auth Flow Summary

```
1. RP → GET /authorize?client_id=...&scope=...&redirect_uri=...&nonce=...&vtr=...
         (or with a signed request object JWT)

2. Simulator validates params, generates auth code
   → 302 redirect to redirect_uri?code=AUTH_CODE&state=STATE

3. RP → POST /token
         grant_type=authorization_code
         code=AUTH_CODE
         redirect_uri=...
         client_assertion=<signed JWT>  (private_key_jwt)
         client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer

4. Simulator validates client assertion, returns:
   { access_token, id_token, token_type: "Bearer", expires_in: 180 }

5. RP → GET /userinfo
         Authorization: Bearer ACCESS_TOKEN

6. Simulator returns user info JSON (+ core identity JWT if requested)
```

---

## Token Signing Keys

The simulator's signing keys are **not secrets** — they are hardcoded in `src/constants.ts` for test use. There are four pairs:

| Constant prefix | Algorithm | Purpose |
|---|---|---|
| `EC_PRIVATE_TOKEN_SIGNING_KEY` | ES256 | Primary ID token signing |
| `RSA_PRIVATE_TOKEN_SIGNING_KEY` | RS256 | Primary ID token signing |
| `EC_PRIVATE_SECONDARY_TOKEN_SIGNING_KEY` | ES256 | Key rotation testing |
| `RSA_PRIVATE_SECONDARY_TOKEN_SIGNING_KEY` | RS256 | Key rotation testing |
| `EC_PRIVATE_IDENTITY_SIGNING_KEY` | ES256 | Core identity JWT signing |

Public counterparts are published on `/.well-known/jwks.json`.

---

## Writing Tests

### Integration tests (preferred for new endpoint behaviour)
- Lives in `tests/integration/`
- Uses `supertest` against the Express app returned by `createApp()`
- Resets config between tests with `Config.resetInstance()`
- Mock internal methods with `jest.spyOn(Config.getInstance(), 'methodName')`

```typescript
import { createApp } from '../../src/app';
import request from 'supertest';
import { Config } from '../../src/config';

afterEach(() => Config.resetInstance());

it('returns 200', async () => {
  const app = createApp();
  const response = await request(app).get('/');
  expect(response.status).toBe(200);
});
```

### Unit tests
- Co-located in `src/**/tests/` directories
- Test individual validators, parsers and helpers in isolation

### Acceptance tests
- Require Docker (simulator + micro-RP + Selenium)
- Run with `./run-acceptance-tests.sh` or `npm run acceptance-test`
- Written in Gherkin (`.feature` files in `tests/acceptance/features/`)

---

## TypeScript Conventions

- **Strict mode** is on — no implicit `any`, no unhandled nulls
- Error classes extend `Error` and are in `src/errors/`
- Use `nameof<T>('field')` (in `src/types/util/nameof.ts`) instead of raw strings when referencing interface properties in validators
- `express-validator` chains are generated by functions like `generateClientConfigurationPropertyValidators()` and composed in `app.ts`
- The `Config` class is a singleton — use `Config.getInstance()` everywhere; use `Config.resetInstance()` in tests

---

## Common Pitfalls

- **Do not start the server in tests** — use `createApp()` with `supertest`, not `server.ts`
- **Config is a singleton** — always call `Config.resetInstance()` in `afterEach` when modifying env vars or config state in tests
- **Private keys in `constants.ts` are intentionally public** — do not treat them as secrets
- **`POST /config` without `errorConfiguration` clears errors** — this is intentional behaviour
- **`client_secret_post` is mutually exclusive with identity verification** — the Config constructor will throw if both are enabled
- **JWKS caching** — the Config class caches JWKS keys by URL; call `config.clearJwksCache()` in tests that mock `fetch`
- **Duplicate query params** — the `dedupeQueryParams` middleware takes the last value of any repeated param, matching API Gateway behaviour
