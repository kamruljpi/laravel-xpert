# Laravel Security Audit Examples

This document provides a practical checklist and examples for auditing the security of Laravel applications.

The goal of every audit is to identify vulnerabilities, explain their risks, and recommend secure Laravel-native solutions.

Unless otherwise specified, assume

- Laravel 12+
- PHP 8.4+
- OWASP Top 10
- Production Environment

---

# Security Audit Workflow

Follow this order

1. Authentication
2. Authorization
3. Input Validation
4. Database Security
5. File Uploads
6. API Security
7. Session Security
8. Error Handling
9. Sensitive Data Exposure
10. Dependency Security
11. Infrastructure
12. Performance-related Security

Never stop after finding the first issue.

---

# Audit Report Format

For every issue include

- Severity
- Description
- Risk
- Recommendation
- Example Fix

Example

```
Severity:
High

Issue:
SQL Injection

Risk:
User input is directly concatenated into SQL.

Recommendation:
Use Eloquent or parameter binding.

Status:
Must Fix
```

---

# Example 1 — SQL Injection

❌ Bad

```php
$email = $request->email;

$user = DB::select("
    SELECT *
    FROM users
    WHERE email = '$email'
");
```

Risk

- SQL Injection
- Data leakage
- Authentication bypass

✅ Good

```php
$user = User::where(
    'email',
    $request->email
)->first();
```

or

```php
DB::select(
    'SELECT * FROM users WHERE email = ?',
    [$request->email]
);
```

Severity

```
Critical
```

---

# Example 2 — Missing Validation

❌ Bad

```php
User::create(
    $request->all()
);
```

Risk

- Invalid data
- Mass Assignment
- Unexpected fields

✅ Good

```php
$user = User::create(
    $request->validated()
);
```

Use

```
Form Requests
```

Severity

```
High
```

---

# Example 3 — Missing Authorization

❌ Bad

```php
public function update(Post $post)
{
    $post->update(...);
}
```

Risk

Any authenticated user can modify another user's resource.

✅ Good

```php
$this->authorize(
    'update',
    $post
);
```

or

Policy

```php
public function update(
    User $user,
    Post $post
): bool {
    return $user->id === $post->user_id;
}
```

Severity

```
Critical
```

---

# Example 4 — XSS

❌ Bad

```blade
{!! $post->content !!}
```

Risk

Stored Cross-Site Scripting

✅ Good

```blade
{{ $post->content }}
```

If HTML is required

Sanitize it before rendering.

Severity

```
High
```

---

# Example 5 — File Upload

❌ Bad

```php
$request->file('avatar')
    ->store('/');
```

Risk

- Executable uploads
- Malware
- Large file attacks

✅ Good

```php
$request->validate([

    'avatar' => [

        'required',

        'image',

        'max:2048',

        'mimes:jpg,png,webp',

    ],

]);
```

Store outside the public directory when possible.

Severity

```
High
```

---

# Example 6 — APP_DEBUG Enabled

❌

```
APP_DEBUG=true
```

Risk

- Stack traces
- SQL queries
- Server paths
- Secrets

✅

```
APP_DEBUG=false
```

Severity

```
Critical
```

---

# Example 7 — Hardcoded Secret

❌

```php
$key = 'my-secret-key';
```

✅

```php
config('services.payment.key');
```

```
.env
```

```
PAYMENT_KEY=...
```

Severity

```
Critical
```

---

# Example 8 — Missing Rate Limiting

❌

```
POST /login
```

No throttling.

Risk

Brute Force attacks.

✅

Laravel Rate Limiter

```php
->middleware('throttle:login')
```

Severity

```
High
```

---

# Example 9 — Mass Assignment

❌

```php
User::create(
    $request->all()
);
```

Risk

Unexpected attributes.

✅

```php
User::create(
    $request->validated()
);
```

Model

```php
protected $fillable = [

    'name',

    'email',

];
```

Severity

```
High
```

---

# Example 10 — Missing Password Hashing

❌

```php
$password = $request->password;
```

✅

```php
Hash::make(
    $request->password
);
```

Severity

```
Critical
```

---

# Example 11 — Insecure API

❌

```
GET /api/profile
```

No authentication.

✅

```
auth:sanctum
```

or

Passport.

Severity

```
Critical
```

---

# Example 12 — Missing Ownership Check

❌

```php
Order::findOrFail($id);
```

✅

```php
Order::whereUserId(
    auth()->id()
)->findOrFail($id);
```

or

Policies.

Severity

```
Critical
```

---

# Example 13 — Sensitive Data Exposure

❌

```php
return User::all();
```

Risk

Returns

- password
- remember_token

✅

Use

```
UserResource
```

Severity

```
High
```

---

# Example 14 — Missing HTTPS

❌

```
http://example.com
```

Risk

Credentials transmitted in plaintext.

✅

```
https://example.com
```

Enable HSTS.

Severity

```
Critical
```

---

# Example 15 — Logging Secrets

❌

```php
Log::info($request->all());
```

Risk

Passwords

Tokens

Secrets

PII

stored in logs.

✅

```php
Log::info('User updated profile', [

    'user_id' => $user->id,

]);
```

Severity

```
High
```

---

# Example 16 — N+1 Security Risk

```php
foreach ($users as $user) {

    echo $user->roles;

}
```

Risk

Performance degradation can become a denial-of-service vector.

✅

```php
User::with('roles');
```

Severity

```
Medium
```

---

# Example 17 — Missing CSRF Protection

❌

```blade
<form>

</form>
```

✅

```blade
<form>

    @csrf

</form>
```

Severity

```
High
```

---

# Example 18 — Weak Password Rules

❌

```php
'password' => 'required'
```

✅

```php
Password::defaults()
```

Severity

```
Medium
```

---

# Example 19 — Public Storage Exposure

❌

```
storage/app/public/private-files
```

Sensitive documents stored in a publicly accessible disk.

✅

Use

```
storage/app/private
```

Serve files through authenticated controllers or signed URLs.

Severity

```
High
```

---

# Example 20 — Missing Security Headers

Missing

- Content-Security-Policy
- X-Frame-Options
- X-Content-Type-Options
- Referrer-Policy

Risk

Clickjacking

MIME sniffing

XSS

Recommendation

Configure headers at the web server or middleware level.

Severity

```
Medium
```

---

# OWASP Checklist

Review

✓ Broken Access Control

✓ Cryptographic Failures

✓ Injection

✓ Insecure Design

✓ Security Misconfiguration

✓ Vulnerable Components

✓ Authentication Failures

✓ Software Integrity

✓ Logging & Monitoring

✓ SSRF

---

# Laravel Security Checklist

Verify

✓ Form Requests

✓ Policies

✓ Gates

✓ Sanctum

✓ CSRF

✓ Password Hashing

✓ Rate Limiting

✓ HTTPS

✓ APP_DEBUG=false

✓ Secure Cookies

✓ HttpOnly Cookies

✓ SameSite Cookies

✓ API Resources

✓ Validation

✓ Authorization

✓ Logging

✓ Queue Security

✓ File Upload Validation

✓ Dependency Updates

---

# Severity Guide

```
Critical

Immediate exploitation possible.
Must fix before deployment.
```

```
High

Likely exploitable.
Fix immediately.
```

```
Medium

Security weakness.
Fix in upcoming release.
```

```
Low

Best practice improvement.
Schedule for future work.
```

```
Informational

No immediate risk.
Recommendation only.
```

---

# Final Audit Report Example

```
Overall Rating

8.8 / 10

Critical Issues

2

High

5

Medium

4

Low

3

Recommendation

Application is not production-ready until all
Critical and High issues are resolved.
```

---

# Recommended Prompt

When performing a Laravel Security Audit

- Follow the OWASP Top 10.
- Review authentication, authorization, validation, database access, file uploads, API security, logging, and deployment.
- Assign a severity level to every finding.
- Explain the security risk.
- Recommend Laravel-native fixes.
- Provide secure code examples.
- Produce a structured audit report suitable for production applications.