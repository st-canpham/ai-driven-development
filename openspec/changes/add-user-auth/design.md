## Context

The API has only the health route (`GET /api`), no entities, no migrations and no request validation. The web boilerplate already has JWT plumbing: the token lives in `localStorage['token']`, `ApiService` adds `Authorization: Bearer`, `PrivateRoute` guards `isProtected` routes. It has three gaps: `Login` calls a demo API with `username`; `handleRefreshToken` returns `null`, so a `401` replays `axiosInstance(null)`; `PrivateRoute` only checks that a token exists, not that it is valid or unexpired. CI builds `apps/api/.env` from `.env.example`, so new keys arrive there empty.

## Goals / Non-Goals

**Goals:**
- One `users` table and one auth module that `add-user-roles` and the booking changes can build on (`JwtAuthGuard`, `req.user`).
- Fix the web 401 handling and token checks instead of working around them.

**Non-Goals:**
- `RolesGuard` / `@Roles()` (next change); no global guard, so routes stay public unless they opt in.
- Refresh tokens and token revocation.

## Files to change

| File | Change |
|---|---|
| `apps/api/package.json`, `pnpm-lock.yaml` | add `@nestjs/jwt`, `class-validator`, `class-transformer` |
| `apps/api/.env.example` | add `JWT_SECRET=`, `JWT_EXPIRES_IN=8h`, `ADMIN_EMAIL=`, `ADMIN_PASSWORD=`, `ALLOWED_EMAIL_DOMAIN=` |
| `apps/api/src/main.ts` | global `ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true })` |
| `apps/api/src/app.module.ts` | import `UsersModule`, `AuthModule` |
| `apps/api/src/users/user.entity.ts` | new `User` entity (`users` table) |
| `apps/api/src/users/users.service.ts` (+ `.spec.ts`) | `findById`, `findByEmail`, `create`; normalizes email (trim + lower case); maps `409` on duplicate |
| `apps/api/src/users/users.module.ts` | exports `UsersService` |
| `apps/api/src/auth/password.ts` (+ `.spec.ts`) | `hashPassword` / `verifyPassword` with `crypto.scrypt`, random 16-byte salt, `timingSafeEqual`; format `scrypt$<salt>$<hash>` |
| `apps/api/src/auth/auth.service.ts` (+ `.spec.ts`) | `register` (domain check), `login` (same `401` for unknown email / wrong password), `toPublicUser` |
| `apps/api/src/auth/auth.controller.ts` | `POST register`, `POST login`, `GET me` under `/api/auth` |
| `apps/api/src/auth/dto/register.dto.ts`, `login.dto.ts` | `IsEmail`, `IsString`, `Length(8, 128)` |
| `apps/api/src/auth/jwt-auth.guard.ts` (+ `.spec.ts`) | verify Bearer token, load user, set `req.user`; `401` otherwise |
| `apps/api/src/auth/current-user.decorator.ts` | `@CurrentUser()` reads `req.user` |
| `apps/api/src/auth/admin-seeder.ts` (+ `.spec.ts`) | `OnApplicationBootstrap`: create admin from env when absent |
| `apps/api/src/auth/auth.module.ts` | `JwtModule.registerAsync` (secret + expiry from config; throws at start-up if `JWT_SECRET` is empty) |
| `apps/api/src/database/migrations/<ts>-CreateUsers.ts` | generated migration |
| `apps/api/test/auth.e2e-spec.ts`, `test/helpers/auth-app.ts` | e2e for AUTH-01..04; helper sets test env (`JWT_SECRET`, admin vars) before creating the app and clears `users` between tests |
| `apps/web/src/config/endpoint.ts` | `auth.register`, `auth.me` |
| `apps/web/src/app/shared/models/user.ts` | `User = { id, email, role: 'user' \| 'admin', createdAt }`, `LoginResponse = { accessToken, user }` |
| `apps/web/src/app/core/services/auth.service.ts` (+ test) | `signIn(email, password)`, `register(email, password)` |
| `apps/web/src/app/core/helpers/jwt.helper.ts` (+ test) | valid = decodes and `exp * 1000 > Date.now()`; never throws on a missing or garbage token |
| `apps/web/src/app/core/helpers/auth.helper.ts` | `handleRefreshToken` → remove token, `window.location.assign('/auth/login')`, reject |
| `apps/web/src/app/core/services/api.service.ts` (+ test) | on `401` only when the request carried a token, call the handler above; otherwise reject with the error |
| `apps/web/src/app/core/modules/custom-router-dom/PrivateRoute.tsx` (+ test) | use `JwtHelper.isAuthenticated()` (removes expired token) |
| `apps/web/src/app/shared/contexts/auth.context.tsx` (+ test) | initial user from the token payload; `clearUserSession` also removes the token |
| `apps/web/src/app/core/auth/containers/Login.tsx` (+ test) | email field, real API, store token, go to `/`; success message after register |
| `apps/web/src/app/core/auth/containers/Register.tsx` (+ test) | form: email, password, confirmation (zod), calls API, go to `/auth/login?registered=1` |
| `apps/web/src/assets/i18n/{en,ja}/auth.json` | register form and error texts |

## Interfaces

### API contract

| Method | Path | Body | Success | Errors |
|---|---|---|---|---|
| POST | `/api/auth/register` | `{ email, password }` | `201 { id, email, role, createdAt }` | `400` invalid field, unknown field or domain not allowed; `409` email taken |
| POST | `/api/auth/login` | `{ email, password }` | `200 { accessToken, user: { id, email, role } }` | `400` invalid field; `401 { message: "Invalid email or password" }` |
| GET | `/api/auth/me` | — (`Authorization: Bearer`) | `200 { id, email, role, createdAt }` | `401` missing/invalid/expired token or user gone |

Token payload: `{ sub: id, email, role, iat, exp }`, HS256.

### DB impact

New table `users`: `id` INT PK auto-increment; `email` VARCHAR(254) NOT NULL, unique index `UQ_users_email`; `password_hash` VARCHAR(255) NOT NULL; `role` ENUM('user','admin') NOT NULL DEFAULT 'user'; `created_at` DATETIME(6) NOT NULL DEFAULT now. Reversible: `down` drops the table.

## Diagrams

### Sequence

```mermaid
sequenceDiagram
  actor U as User
  participant W as Web (Login container)
  participant AS as Web AuthService / ApiService
  participant C as AuthController
  participant S as AuthService
  participant US as UsersService
  participant DB as MySQL users

  U->>W: submit email + password
  W->>AS: signIn(email, password)
  AS->>C: POST /api/auth/login
  alt body invalid
    C-->>AS: 400
  else valid body
    C->>S: login(dto)
    S->>US: findByEmail(normalized)
    US->>DB: SELECT
    alt unknown email or wrong password
      S-->>C: UnauthorizedException
      C-->>AS: 401 Invalid email or password
      AS-->>W: reject (no token sent, no redirect)
      W-->>U: error message
    else ok
      S-->>C: { accessToken, user }
      C-->>AS: 200
      AS-->>W: LoginResponse
      W->>W: setToken, setUserSession, navigate('/')
    end
  end
```

```mermaid
sequenceDiagram
  participant W as Web (ApiService)
  participant G as JwtAuthGuard
  participant US as UsersService
  participant C as AuthController

  W->>G: GET /api/auth/me (Bearer T)
  alt no / malformed / bad signature / expired
    G-->>W: 401
    W->>W: removeToken, go to /auth/login
  else valid
    G->>US: findById(sub)
    alt user gone
      G-->>W: 401
    else found
      G->>C: req.user
      C-->>W: 200 user
    end
  end
```

Register follows the login flow: `400` invalid or domain not allowed, `409` email taken, `201` user. The web then goes to `/auth/login?registered=1`.

### Components

```mermaid
flowchart LR
  AppModule --> AuthModule
  AppModule --> UsersModule
  AuthModule --> UsersModule
  AuthModule --> JwtModule
  AuthController --> AuthService
  AuthController -. guarded by .-> JwtAuthGuard
  JwtAuthGuard --> UsersService
  AdminSeeder --> UsersService
  AuthService --> UsersService
  AuthService --> password.ts
  UsersService --> users[(users)]
```

## Decisions

- **`crypto.scrypt` from Node**, not `bcrypt`/`argon2`: no native build, no dependency. bcrypt was rejected because it needs native build steps in the Dev Container and CI.
- **`@nestjs/jwt` + our own guard**, not `@nestjs/passport` + `passport-jwt`: one dependency instead of three, and a single strategy doesn't need Passport.
- **`class-validator` + `ValidationPipe`**: Nest's documented way to validate DTOs; future DTOs (rooms, bookings) reuse it. Zod was rejected on the API because it would need a custom pipe.
- **The guard loads the user on each request**: a deleted user is rejected at once, and `add-user-roles` gets the current role, not the one in the token. Costs one indexed SELECT.
- **Admin seed at start-up** (`OnApplicationBootstrap`), not a CLI command: works in dev, CI and e2e without an extra step. It never updates an existing user, so changing `ADMIN_PASSWORD` later has no effect (documented in `.env.example`).
- **Web 401 redirect with `window.location.assign`**: services must not import the router (`apps/web/CLAUDE.md`); a full reload also resets the in-memory `AuthContext`.

## Risks / Trade-offs

- [Token in `localStorage` can be read by XSS] → React escapes output, no `dangerouslySetInnerHTML`; httpOnly cookies are a later change.
- [No rate limit lets someone guess passwords] → out of scope; noted for a later change.
- [`JWT_SECRET` empty in a fresh `.env`] → the API refuses to start with a clear message; e2e sets a test secret in `test/helpers/auth-app.ts`, so CI needs no change.
- [Unique index and case] → emails are stored lower-cased, so the unique index covers case variants.

## How to verify

- `pnpm --filter api migration:run`, then `pnpm --filter api migration:revert`, then `migration:run` again (up/down/up).
- `pnpm --filter api test` — `password.spec.ts`, `users.service.spec.ts`, `auth.service.spec.ts`, `jwt-auth.guard.spec.ts`, `admin-seeder.spec.ts`.
- `pnpm --filter api test:e2e` — `test/auth.e2e-spec.ts` (one test per AUTH-01..04 scenario).
- `pnpm --filter web test` — `Login.test.tsx`, `Register.test.tsx`, `PrivateRoute.test.tsx`, `api.service.test.ts`, `jwt.helper.test.ts`, `auth.context.test.tsx` (AUTH-05).
- `pnpm lint && pnpm typecheck && pnpm test:cov && node scripts/check-coverage.mjs && pnpm build`.
- Manual: `pnpm dev:api` + `pnpm dev:web` in the worktree (API :3102, web :5175): register, log in, open Articles, log out.
