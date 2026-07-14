# Laravel Authentication

This guide defines authentication best practices for Laravel applications.

Always recommend Laravel-native authentication solutions before introducing third-party packages.

---

# Authentication Goals

Authentication should be

- Secure
- Simple
- Scalable
- Maintainable
- Production-ready

Every request that accesses protected resources must be authenticated.

Never rely on client-side authentication checks.

---

# Choose the Right Authentication Method

## Session Authentication

Use for

- Traditional web applications
- Blade applications
- Laravel Breeze
- Laravel Jetstream

Preferred packages

- Laravel Breeze
- Laravel Jetstream

---

## Laravel Sanctum

Prefer Sanctum for

- SPA applications
- Mobile applications
- Personal Access Tokens
- Internal APIs

Sanctum should be the default recommendation unless OAuth2 is explicitly required.

---

## Laravel Passport

Use Passport only when

- OAuth2 is required
- Third-party applications need delegated access
- Authorization servers are required

Avoid Passport for simple APIs.

---

## Social Authentication

Use Laravel Socialite for

- Google
- GitHub
- Facebook
- Apple
- Microsoft

Always verify email ownership before linking accounts.

---

# Login Best Practices

Always

- Validate input using Form Requests
- Rate limit login attempts
- Regenerate session after login
- Record login timestamps
- Record IP addresses when appropriate
- Log suspicious login activity

Never

- Store plaintext passwords
- Return detailed authentication errors
- Reveal whether an email exists

Instead of

"Email does not exist"

Return

"Invalid credentials."

---

# Password Storage

Always hash passwords using

Hash::make()

Never

- encrypt passwords
- store plaintext passwords
- create custom hashing algorithms

Use Laravel's default hashing driver.

---

# Password Requirements

Recommended minimum

- 12 characters

Require

- uppercase
- lowercase
- numbers
- symbols

Prevent

- commonly used passwords
- breached passwords when possible

Use Laravel Password validation rules.

Example

Password::min(12)
    ->letters()
    ->mixedCase()
    ->numbers()
    ->symbols();

---

# Password Reset

Use Laravel's password broker.

Always

- expire reset tokens
- invalidate used tokens
- regenerate remember tokens

Never

- expose reset token values
- keep reset links valid indefinitely

---

# Email Verification

Require email verification for

- User dashboards
- Billing
- Sensitive operations
- API access when appropriate

Protect routes using

verified middleware

---

# Multi-Factor Authentication (MFA)

Strongly recommend MFA for

- Admin panels
- Finance
- Healthcare
- Enterprise systems

Support

- TOTP
- Authenticator Apps
- Recovery Codes

Avoid SMS authentication when stronger methods are available.

---

# Remember Me

When using Remember Me

Always

- rotate remember tokens
- invalidate tokens after password changes
- invalidate tokens after logout

---

# Session Security

Always

Regenerate session IDs after

- login
- password reset
- privilege escalation

Configure

- secure cookies
- HTTP Only cookies
- SameSite cookies

Expire inactive sessions.

---

# Logout

Always

- invalidate sessions
- regenerate CSRF token
- invalidate remember token

Never simply redirect users without destroying authentication state.

---

# API Authentication

Prefer

Laravel Sanctum

Use

Bearer Tokens

Protect routes using

auth:sanctum

Never

- expose API tokens
- place tokens in URLs
- log tokens

---

# Token Management

Tokens should

- expire when appropriate
- be revocable
- have descriptive names
- use least privilege

Support

- token revocation
- token rotation

Delete unused tokens.

---

# Authorization

Authentication answers

"Who are you?"

Authorization answers

"What can you do?"

Never replace authorization with authentication.

Always use

- Policies
- Gates
- Middleware

Verify ownership of resources.

---

# Role-Based Access Control (RBAC)

Prefer

Roles

for broad permissions.

Prefer

Permissions

for fine-grained access.

Examples

Administrator

Manager

Editor

Customer

Guest

Never hardcode role names throughout the application.

Use centralized authorization logic.

---

# Failed Login Protection

Always implement

- Rate Limiting
- Login throttling
- Temporary lockouts

Monitor

- brute-force attacks
- credential stuffing

Log repeated failures.

---

# Sensitive Operations

Require recent password confirmation before

- changing passwords
- changing email
- deleting accounts
- billing updates
- MFA changes

Use

password.confirm middleware

---

# Account Locking

Consider locking accounts after

- repeated failed logins
- suspicious activity
- impossible travel detection

Provide secure recovery options.

---

# User Registration

Validate

- email
- password
- accepted terms

Normalize

- email addresses
- usernames

Prevent duplicate accounts.

Verify email ownership.

---

# Guest Access

Protect authenticated routes using

auth middleware

Protect guest-only routes using

guest middleware

Never rely solely on frontend restrictions.

---

# Authentication Events

Use events for

- Login
- Logout
- Registration
- Password Reset
- Email Verification
- Lockouts

Useful for

- auditing
- analytics
- notifications
- security monitoring

---

# Logging

Log

- successful logins
- failed logins
- password resets
- email changes
- suspicious authentication events

Never log

- passwords
- tokens
- secrets
- session IDs

---

# Common Security Mistakes

Avoid

- Plaintext passwords
- Weak password rules
- Missing rate limiting
- Missing session regeneration
- Missing email verification
- Long-lived API tokens
- Exposing authentication errors
- Hardcoded admin accounts
- Custom authentication logic without justification

---

# Code Review Checklist

Review

✓ Authentication middleware exists

✓ Passwords are hashed

✓ Sessions regenerate after login

✓ CSRF protection enabled

✓ Rate limiting enabled

✓ Email verification enforced where needed

✓ MFA available for sensitive users

✓ Policies implemented

✓ Tokens securely managed

✓ Logout invalidates session

✓ Remember tokens rotate

✓ Password reset is secure

✓ Secrets are never exposed

---

# Recommended Laravel Features

Prefer using

- Laravel Breeze
- Laravel Jetstream
- Laravel Sanctum
- Laravel Socialite
- Password Broker
- Email Verification
- Policies
- Gates
- Middleware
- Form Requests

Favor official Laravel authentication features before recommending third-party authentication packages.

---

# Response Guidelines

When generating authentication code

Always

1. Use Laravel-native authentication.
2. Explain security implications.
3. Recommend the simplest secure solution.
4. Apply least privilege.
5. Include authorization recommendations.
6. Suggest appropriate tests.
7. Avoid unnecessary packages.
8. Follow current Laravel best practices.