## Why

Room Booking has no notion of who is calling the API: anyone can do anything, and the web app's login page still calls a demo service. Booking rooms (per user) and managing rooms (admin only) both need an authenticated user with a role, so authentication comes first.

## What Changes

- Users register with email + password (role `user`); registration can be limited to one email domain.
- Users log in and receive a signed access token valid for 8 hours; the API identifies the caller from it.
- `GET /api/auth/me` returns the caller; a missing, invalid or expired token gets `401`.
- The first admin is created at API start-up from environment variables; starting again never creates a duplicate.
- Web: the login and register pages call the real API; protected pages and any `401` send the user back to the login page; logout clears the session.

## Capabilities

### New Capabilities
- `user-auth`: registering, logging in, identifying the current user, and bootstrapping the first admin.

### Modified Capabilities
None.

## Impact

- **API:** new `users` table (migration) and endpoints under `/api/auth`; new dependencies `@nestjs/jwt` (sign/verify tokens), `class-validator` + `class-transformer` (request validation through Nest's `ValidationPipe`; the API has no validation yet).
- **Config:** `apps/api/.env.example` gains `JWT_SECRET`, `JWT_EXPIRES_IN`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `ALLOWED_EMAIL_DOMAIN` (empty values).
- **Web:** auth containers, auth helpers, `ApiService` 401 handling, `User` model, `src/config/endpoint.ts`, i18n `auth` namespace.

## Out of scope

- Role checks on endpoints (`403`), listing users, changing roles → next change `add-user-roles`.
- Refresh tokens, server-side logout/revocation, httpOnly cookies.
- Forgot/reset password, email verification, SSO, rate limiting of login.

## Unchanged behavior

- `GET /api` (health "Hello World!") stays public.
- The articles demo page keeps its current behaviour apart from now requiring a real login.
