# Mobile Auth

This document describes the mobile-ready authentication mechanisms introduced by the `mobile-auth-api` change: refresh-token rotation, replay detection, and the CORS origin policy used by the API.

## Refresh token lifecycle

The API issues an access token (JWT) and a refresh token on every successful login.

| Token | Storage | Lifetime | Rotation |
|-------|---------|----------|----------|
| Access token (JWT) | Mobile process memory / web `localStorage` | `Jwt:ExpirationHours` (default 8 h) | Re-issued by `/api/auth/refresh` |
| Refresh token | Mobile Expo SecureStore; API stores a SHA-256 hash in `gt_auth.RefreshTokens` | `Jwt:RefreshTokenExpirationHours` (default 168 h) | One-time use; each rotation consumes the old token and issues a new one |

### Sequence

1. `POST /api/auth/login` returns `{ token, refreshToken, expiresIn }`.
2. The mobile client stores the access token in process memory and the refresh token in Expo SecureStore. The access token is lost when the process ends, while the refresh token persists in protected device storage for session recovery.
3. When the access token expires, the client calls `POST /api/auth/refresh` with the refresh token.
4. The server marks the old refresh token as consumed and returns a new `{ token, refreshToken, expiresIn }` pair tied to the same grant family.
5. `POST /api/auth/logout` revokes every token in the grant family.

## `GrantFamilyId` replay semantics

Every refresh token belongs to a grant family identified by `GrantFamilyId`.

- **Valid use**: the token has not been consumed and `ExpiresAt` is in the future. The server consumes it and issues a new token in the same family.
- **Replay / reuse**: if a consumed token is presented again, the server treats it as a replay attack and revokes **all** tokens that share the same `GrantFamilyId`. The client receives `401 grant_revoked`.
- **Concurrent rotation**: the consume operation is an atomic `ExecuteUpdate` on the unconsumed token. Exactly one concurrent request wins; the others observe a consumed token and trigger grant-family revocation.
- **Expiry**: tokens past `ExpiresAt` are rejected with `401 token_expired`. They remain in the table for audit purposes but are excluded from active queries by the EF Core global query filter.

This behavior follows the OAuth 2.1 draft recommendation for refresh-token rotation with grant-family revocation.

## CORS origin policy

The API does not use wildcard (`*`) origins. Wildcards break credentialed requests (cookies / `Authorization` headers) on modern browsers, so every allowed origin is listed explicitly in configuration.

### Configuration

```jsonc
// appsettings.json — production / committed defaults
"MobileCors": {
  "Origins": [
    "http://localhost:5173"
  ]
}
```

```jsonc
// appsettings.Development.json — local development
"MobileCors": {
  "Origins": [
    "http://localhost:5173",   // Vite web dev server
    "http://localhost:8081",   // React Native (Expo) metro bundler
    "http://localhost:19006"   // Expo web
  ]
}
```

Add production mobile origins to `MobileCors:Origins` via environment variables or the deployed `appsettings.json`. The policy name registered in `Program.cs` is `AllowMobileClients` and it allows:

- Any HTTP method
- Any header
- Credentials (`AllowCredentials`)

### Why explicit origins matter

- Keeps credentialed API calls restricted to known frontends.
- Prevents arbitrary third-party sites from calling authenticated endpoints from the browser.
- Aligns with the modular-monolith boundary: the Auth module owns the CORS policy for auth endpoints, while the host application applies it globally.

## Rate limiting

Auth endpoints (`/api/auth/login`, `/api/auth/register`) use a fixed-window rate limiter named `auth`. The limit is configurable:

```jsonc
"RateLimiting": {
  "Auth": {
    "PermitLimit": 30,
    "WindowSeconds": 60
  }
}
```

When the limit is exceeded the API returns `429 Too Many Requests` with a `Retry-After` header.

## Related files

- `src/api/Modules/Auth/GlobalTracking.Auth/Api/AuthEndpoints.cs`
- `src/api/Modules/Auth/GlobalTracking.Auth/Infrastructure/RefreshTokenService.cs`
- `src/api/Modules/Auth/GlobalTracking.Auth/Domain/RefreshToken.cs`
- `src/api/Modules/Auth/GlobalTracking.Auth/Migrations/20260917235819_AddRefreshTokens.cs`
- `src/api/GlobalTracking.Api/Program.cs`
- `src/mobile/src/services/auth.ts`
- `src/mobile/src/services/api.ts`
