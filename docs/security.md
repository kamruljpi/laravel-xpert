# Laravel Security Guide

This guide defines security best practices for Laravel applications.

Security should be considered during every stage of development.

The objectives are to

- Protect user data
- Prevent unauthorized access
- Minimize attack surface
- Follow secure-by-default principles
- Comply with OWASP recommendations

Never trust user input.

Always validate, authorize, and sanitize data appropriately.

---

# Security Principles

Follow

- OWASP Top 10
- Principle of Least Privilege
- Defense in Depth
- Secure by Default
- Fail Securely

Every request should be considered untrusted until verified.

---

# Input Validation

Always validate every request.

Use

- Form Requests
- Custom Validation Rules
- Value Objects

Never trust

- Request data
- Query parameters
- Headers
- Cookies
- Uploaded files
- API payloads

Validation should occur before business logic.

---

# Output Escaping

Escape all user-generated content.

Blade

Good

```blade
{{ $user->name }}
```

Avoid

```blade
{!! $content !!}
```

unless rendering trusted and sanitized HTML.

Prevent Cross-Site Scripting (XSS).

---

# Authentication

Use Laravel's authentication system.

Examples

- Session Authentication
- Sanctum
- Passport

Never

- Store plaintext passwords
- Implement custom password hashing
- Create your own authentication mechanism without necessity

Always hash passwords using Laravel's Hash facade.

---

# Authorization

Every protected action must be authorized.

Prefer

- Policies
- Gates
- Middleware

Never rely solely on frontend restrictions.

Verify ownership before allowing access to resources.

---

# Password Security

Always

- Hash passwords
- Require strong passwords
- Support password reset
- Invalidate compromised credentials

Never

- Log passwords
- Store plaintext passwords
- Email passwords

---

# SQL Injection

Always use

- Eloquent
- Query Builder
- Parameter Binding

Good

```php
User::where('email', $email)->first();
```

Avoid

```php
DB::select("SELECT * FROM users WHERE email = '$email'");
```

Never concatenate SQL using user input.

---

# Cross-Site Scripting (XSS)

Prevent XSS by

- Escaping output
- Validating input
- Sanitizing rich HTML when required

Avoid rendering untrusted HTML.

Never disable Blade escaping globally.

---

# Cross-Site Request Forgery (CSRF)

Use Laravel's CSRF protection.

Include

```blade
@csrf
```

for all forms.

Verify CSRF middleware remains enabled.

---

# File Upload Security

Validate

- MIME type
- File size
- File extension

Store uploads outside the public directory whenever possible.

Generate random filenames.

Never trust the original filename.

Do not execute uploaded files.

---

# Mass Assignment

Protect models with

```
fillable
```

or

```
guarded
```

Avoid

```php
Model::unguard();
```

Never blindly pass request data into models.

---

# Sensitive Data

Never expose

- Passwords
- API Keys
- Tokens
- Secrets
- Internal identifiers

Hide sensitive model attributes.

Use encrypted storage where appropriate.

---

# Environment Variables

Store secrets in

```
.env
```

Never commit

- .env
- Private keys
- Certificates
- API credentials

Rotate secrets periodically.

---

# Session Security

Enable

- Secure cookies
- HttpOnly cookies
- SameSite protection

Regenerate session IDs after login.

Invalidate sessions on logout.

---

# API Security

Protect APIs using

- Sanctum
- Passport
- OAuth2 (when required)

Validate every request.

Apply

- Authentication
- Authorization
- Rate Limiting

Never expose internal implementation details.

---

# Rate Limiting

Throttle

- Login
- Password reset
- API endpoints
- OTP verification
- AI endpoints

Prevent brute-force attacks.

---

# CORS

Configure CORS carefully.

Allow only trusted origins.

Avoid

```
*
```

for sensitive APIs.

---

# Logging

Log

- Authentication failures
- Authorization failures
- Suspicious activity
- Critical exceptions

Never log

- Passwords
- Tokens
- Secrets
- Personal sensitive information

Use contextual logging.

---

# Error Handling

Production

```
APP_DEBUG=false
```

Never expose stack traces to users.

Return generic error messages.

Log detailed exceptions internally.

---

# HTTPS

Use HTTPS everywhere.

Enable

- HSTS
- Secure Cookies

Never transmit credentials over HTTP.

---

# Encryption

Use Laravel's encryption services.

Examples

```php
Crypt::encryptString()

Crypt::decryptString()
```

Never implement custom encryption.

---

# Hashing

Use

```php
Hash::make()
```

Verify with

```php
Hash::check()
```

Never compare password hashes manually.

---

# Random Values

Use

```php
Str::random()

random_bytes()

random_int()
```

Never use predictable random generators for security-sensitive operations.

---

# Email Verification

Require email verification when appropriate.

Restrict sensitive features until verification completes.

---

# Two-Factor Authentication

Support MFA for

- Administrators
- Financial systems
- Sensitive applications

Prefer TOTP or passkeys over SMS when possible.

---

# Authorization Checks

Never trust route parameters.

Verify

- Ownership
- Permissions
- Roles
- Policies

Every update or delete action should verify authorization.

---

# Database Security

Use

- Foreign Keys
- Parameter Binding
- Least Privilege database users

Avoid raw SQL unless necessary.

Review permissions regularly.

---

# Queue Security

Never queue sensitive secrets unnecessarily.

Protect queue infrastructure.

Validate data before dispatching jobs.

---

# Cache Security

Avoid caching

- Passwords
- Tokens
- Sensitive personal data

Define cache expiration appropriately.

---

# Dependency Security

Keep dependencies updated.

Review

- Composer packages
- NPM packages

Remove unused packages.

Monitor known vulnerabilities.

---

# Security Headers

Consider

- Content-Security-Policy
- X-Frame-Options
- X-Content-Type-Options
- Referrer-Policy
- Permissions-Policy

Use appropriate browser security headers.

---

# Third-Party Integrations

Verify

- SSL certificates
- API authentication
- Request signing
- Timeouts
- Retry strategies

Do not blindly trust external services.

---

# Security Testing

Perform

- Unit Tests
- Feature Tests
- Authorization Tests
- Authentication Tests
- Penetration Testing
- Dependency Scanning

Security should be continuously verified.

---

# Common Vulnerabilities

Watch for

- SQL Injection
- XSS
- CSRF
- IDOR (Insecure Direct Object References)
- Broken Authentication
- Broken Authorization
- Sensitive Data Exposure
- File Upload Vulnerabilities
- Server-Side Request Forgery (SSRF)
- Command Injection
- Insecure Deserialization
- Open Redirects
- Clickjacking

Follow OWASP recommendations to mitigate these risks.

---

# Common Security Mistakes

Avoid

- APP_DEBUG=true in production
- Logging sensitive data
- Missing authorization checks
- Trusting client input
- Raw SQL with concatenated input
- Unvalidated file uploads
- Hardcoded secrets
- Missing rate limiting
- Using `env()` outside configuration files
- Returning detailed exception messages to users

---

# Security Review Checklist

Verify

✓ Input validation implemented

✓ Authorization enforced

✓ Authentication secure

✓ Passwords hashed

✓ Sensitive data hidden

✓ HTTPS enabled

✓ CSRF protection enabled

✓ Rate limiting configured

✓ File uploads validated

✓ SQL Injection prevented

✓ XSS prevented

✓ APP_DEBUG disabled in production

✓ Dependencies updated

✓ Logs contain no secrets

✓ Security headers configured

---

# Recommended Laravel Features

Prefer

- Form Requests
- Policies
- Gates
- Middleware
- Sanctum
- Passport
- CSRF Protection
- Validation Rules
- Hash
- Crypt
- Signed URLs
- Rate Limiting
- Email Verification
- Notifications

Use Laravel's built-in security features before implementing custom solutions.

---

# Response Guidelines

When performing a Laravel security review

Always

1. Identify security risks before suggesting changes.
2. Explain why each issue is a vulnerability.
3. Reference OWASP principles when applicable.
4. Recommend Laravel-native security features.
5. Prefer secure defaults over convenience.
6. Consider authentication, authorization, validation, and data protection together.
7. Avoid recommendations that weaken security for performance or simplicity.
8. Produce production-ready, secure code that follows current Laravel and OWASP best practices.