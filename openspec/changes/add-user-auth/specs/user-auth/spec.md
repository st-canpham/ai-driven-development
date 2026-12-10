## Purpose

Lets people create an account, log in with email and password, and be identified by the API on every request, so that bookings belong to a user and admin-only features can be protected.

## ADDED Requirements

### Requirement: AUTH-01 Register with email and password
WHEN a visitor submits an email and a password to register, THE SYSTEM SHALL create a user with role `user` if the email is valid, not yet registered (compared case-insensitively after trimming) and in the allowed domain when one is configured, and the password is 8 to 128 characters long; otherwise it SHALL reject the request and store nothing.

#### Scenario: Successful registration
- **GIVEN** no user with email `an@example.com` exists
- **WHEN** a visitor sends `POST /api/auth/register` with `{ "email": " An@Example.com ", "password": "s3cret-pass" }`
- **THEN** the response is `201` with `{ id, email: "an@example.com", role: "user", createdAt }`
- **AND** the response contains no password or password hash
- **AND** the stored password is not equal to `s3cret-pass`

#### Scenario: Email already registered
- **GIVEN** a user with email `an@example.com` exists
- **WHEN** a visitor registers with email `AN@example.com`
- **THEN** the response is `409`
- **AND** the number of users is unchanged

#### Scenario: Invalid input
- **GIVEN** no user with email `bad` exists
- **WHEN** a visitor registers with email `bad` or with a 7-character password
- **THEN** the response is `400` naming the invalid field
- **AND** no user is stored

#### Scenario: Email outside the allowed domain
- **GIVEN** the allowed email domain is configured as `example.com`
- **WHEN** a visitor registers with email `an@other.com`
- **THEN** the response is `400`
- **AND** no user is stored

### Requirement: AUTH-02 Log in
WHEN a user submits a registered email and its password, THE SYSTEM SHALL return an access token that expires 8 hours after issue (configurable) together with the user's id, email and role; IF the email is unknown or the password is wrong, THE SYSTEM SHALL respond `401` with the same body in both cases.

#### Scenario: Correct credentials
- **GIVEN** a user `an@example.com` with password `s3cret-pass` and role `user`
- **WHEN** the client sends `POST /api/auth/login` with `{ "email": "AN@example.com", "password": "s3cret-pass" }`
- **THEN** the response is `200` with `{ accessToken, user: { id, email: "an@example.com", role: "user" } }`
- **AND** the token's expiry is 8 hours after its issue time

#### Scenario: Wrong password and unknown email look the same
- **GIVEN** a user `an@example.com` with password `s3cret-pass`
- **WHEN** the client logs in once with `an@example.com` / `wrong-pass` and once with `nobody@example.com` / `s3cret-pass`
- **THEN** both responses are `401` with identical bodies
- **AND** neither response contains an access token

### Requirement: AUTH-03 Identify the current user
WHEN a request to a protected endpoint carries `Authorization: Bearer <token>` with a valid, unexpired token signed by the API, THE SYSTEM SHALL treat the token's user as the caller; IF the header is missing, malformed, wrongly signed or expired, or the user no longer exists, THE SYSTEM SHALL respond `401`.

#### Scenario: Valid token
- **GIVEN** a user `an@example.com` who has logged in and holds token T
- **WHEN** the client sends `GET /api/auth/me` with `Authorization: Bearer T`
- **THEN** the response is `200` with `{ id, email: "an@example.com", role: "user", createdAt }`

#### Scenario: Missing, tampered or expired token
- **GIVEN** a user `an@example.com` exists
- **WHEN** the client sends `GET /api/auth/me` with no `Authorization` header, with a token whose signature was altered, or with a token that expired 1 second ago
- **THEN** each response is `401`

#### Scenario: Health endpoint stays public
- **GIVEN** the API is running
- **WHEN** the client sends `GET /api` without a token
- **THEN** the response is `200`

### Requirement: AUTH-04 Bootstrap the first admin
WHEN the API starts with both `ADMIN_EMAIL` and `ADMIN_PASSWORD` configured and no user with that email exists, THE SYSTEM SHALL create that user with role `admin`; IF a user with that email already exists or either value is empty, THE SYSTEM SHALL create nothing and change no existing user.

#### Scenario: First start creates the admin
- **GIVEN** `ADMIN_EMAIL=admin@example.com`, `ADMIN_PASSWORD=admin-pass-1` and no user with that email
- **WHEN** the API starts
- **THEN** logging in as `admin@example.com` / `admin-pass-1` returns role `admin`

#### Scenario: Second start creates no duplicate
- **GIVEN** the admin `admin@example.com` was created on a previous start
- **WHEN** the API starts again with the same values
- **THEN** exactly one user with email `admin@example.com` exists

#### Scenario: Not configured
- **GIVEN** `ADMIN_EMAIL` is empty
- **WHEN** the API starts
- **THEN** no user is created

### Requirement: AUTH-05 Web session
WHEN a person uses the web app, THE SYSTEM SHALL let them register and log in against the API, keep the session until the token expires or they log out, and send them to the login page whenever they open a protected page without a valid session or the API answers `401` to a request that carried a token.

#### Scenario: Log in and reach a protected page
- **GIVEN** a registered user `an@example.com` / `s3cret-pass`
- **WHEN** they submit the login form with those credentials
- **THEN** they land on `/` and the header shows the logout action
- **AND** opening a protected page shows that page instead of the login page

#### Scenario: Wrong credentials on the login form
- **GIVEN** the API answers `401` to the login request
- **WHEN** the person submits the login form
- **THEN** an error message is shown on the login page
- **AND** no token is stored

#### Scenario: Register then log in
- **GIVEN** the register page is open
- **WHEN** the person submits a valid email, a password and a matching confirmation
- **THEN** they are sent to the login page with a success message
- **AND** a password confirmation that does not match is rejected in the form without calling the API

#### Scenario: Expired session
- **GIVEN** a stored token that has expired
- **WHEN** the person opens a protected page
- **THEN** they are sent to `/auth/login`
- **AND** the stored token is removed

#### Scenario: API rejects the token
- **GIVEN** a stored token that the API answers with `401`
- **WHEN** any API request made with that token fails
- **THEN** the stored token is removed and the person is sent to `/auth/login`

#### Scenario: Logout
- **GIVEN** a logged-in person
- **WHEN** they click logout
- **THEN** the stored token is removed and protected pages redirect to `/auth/login`
