## 1. Users table and password hashing

- [ ] 1.1 Add dependencies `@nestjs/jwt`, `class-validator`, `class-transformer` to `apps/api`; verify `pnpm install` and `pnpm --filter api build` succeed
- [ ] 1.2 Test (unit, AUTH-01): `password.spec.ts` — hash differs from the plain text, verify accepts the right password and rejects a wrong one, two hashes of the same password differ; verify the tests fail before 1.4
- [ ] 1.3 Test (unit, AUTH-01): `users.service.spec.ts` — email stored trimmed and lower-cased, duplicate email (any case) → `ConflictException`; verify the tests fail before 1.4
- [ ] 1.4 Implement `password.ts`, `User` entity, `UsersService`, `UsersModule`; generate the `CreateUsers` migration; verify 1.2–1.3 pass and `migration:run` / `migration:revert` / `migration:run` succeed

## 2. Register and log in (API)

- [ ] 2.1 Test (e2e, AUTH-01): `auth.e2e-spec.ts` — one test each for successful registration, email already registered, invalid input, email outside the allowed domain; verify they fail with 404 before 2.4
- [ ] 2.2 Test (e2e, AUTH-02): correct credentials (incl. 8-hour expiry), wrong password and unknown email return identical `401`; verify they fail before 2.4
- [ ] 2.3 Test (unit, AUTH-01/02): `auth.service.spec.ts` — domain check with and without `ALLOWED_EMAIL_DOMAIN`, login error identical for both causes; verify they fail before 2.4
- [ ] 2.4 Implement DTOs, global `ValidationPipe`, `AuthService`, `AuthController` (`register`, `login`), `AuthModule` (JWT config, fails without `JWT_SECRET`), `.env.example` keys; verify 2.1–2.3 pass

## 3. Current user (API)

- [ ] 3.1 Test (e2e, AUTH-03): valid token → `/api/auth/me` 200; missing, tampered and expired token → 401; `GET /api` stays 200 without a token; verify they fail before 3.3
- [ ] 3.2 Test (unit, AUTH-03): `jwt-auth.guard.spec.ts` — malformed header, unknown user id → `UnauthorizedException`; verify they fail before 3.3
- [ ] 3.3 Implement `JwtAuthGuard`, `@CurrentUser()`, `GET /api/auth/me`; verify 3.1–3.2 pass

## 4. First admin (API)

- [ ] 4.1 Test (e2e + unit, AUTH-04): first start creates the admin (login returns role `admin`), second start keeps exactly one, empty `ADMIN_EMAIL` creates nothing, existing user is left unchanged; verify they fail before 4.2
- [ ] 4.2 Implement `AdminSeeder` and register it in `AuthModule`; verify 4.1 passes

## 5. Web session

- [ ] 5.1 Test (Vitest, AUTH-05): `jwt.helper.test.ts` (expired / garbage / missing token invalid and removed), `PrivateRoute.test.tsx` (expired session → `/auth/login`); verify they fail before 5.4
- [ ] 5.2 Test (Vitest, AUTH-05): `api.service.test.ts` — 401 with a token removes it and redirects, 401 without a token only rejects; `auth.context.test.tsx` — logout removes the token; verify they fail before 5.4
- [ ] 5.3 Test (Vitest, AUTH-05): `Login.test.tsx` (success → `/`, 401 → error and no token), `Register.test.tsx` (success → login with message, mismatched confirmation blocks the API call); verify they fail before 5.4
- [ ] 5.4 Implement `endpoint.ts`, `User` model, `AuthService`, `jwt.helper`, `auth.helper`, `ApiService`, `PrivateRoute`, `AuthContext`, `Login`, `Register`, i18n `en`/`ja`; verify 5.1–5.3 pass

## 6. Finish

- [ ] 6.1 Run `pnpm lint && pnpm typecheck && pnpm test:cov && node scripts/check-coverage.mjs && pnpm --filter api test:e2e && pnpm build`; all green
- [ ] 6.2 Manual check in the worktree (API :3102, web :5175): register, log in, open Articles, log out, reload a protected page after logout
