# Laravel Validation Guide

This guide defines best practices for validating data in Laravel applications.

Validation ensures that only valid, expected, and safe data enters the application.

Validation should protect

- Application integrity
- Business rules
- User experience
- Security
- Data consistency

Never trust user input.

Every external input must be validated.

---

# Validation Principles

Validation should be

- Centralized
- Consistent
- Explicit
- Reusable
- Testable

Validate as early as possible.

Do not rely on frontend validation.

---

# Where Validation Belongs

Prefer

- Form Requests
- Custom Validation Rules
- Value Objects

Avoid validation inside

- Controllers
- Services
- Models

Controllers should remain thin.

---

# Form Requests

Use Form Requests for all HTTP request validation.

Good

```
StoreUserRequest

UpdateOrderRequest

CreateInvoiceRequest
```

Avoid

```php
$request->validate([...]);
```

for complex endpoints.

---

# Authorization

Use

```php
authorize()
```

inside Form Requests.

Example

```php
public function authorize(): bool
{
    return true;
}
```

Move permission logic to Policies whenever appropriate.

---

# Validation Rules

Use Laravel's built-in validation rules whenever possible.

Examples

- required
- nullable
- string
- integer
- numeric
- boolean
- email
- url
- uuid
- ulid
- date
- array
- file
- image
- exists
- unique
- confirmed

Avoid custom validation when a built-in rule exists.

---

# Required vs Nullable

Use

```
required
```

when the field must exist.

Use

```
nullable
```

only when null is a valid value.

Avoid combining

```
required

nullable
```

without a valid business reason.

---

# Type Validation

Always validate expected data types.

Example

```php
'name' => ['required', 'string'],

'age' => ['required', 'integer'],

'is_active' => ['boolean']
```

Never assume input types.

---

# Length Validation

Validate

- min
- max
- size

Examples

```php
'title' => ['required', 'string', 'max:255']
```

Avoid unlimited text unless necessary.

---

# Email Validation

Prefer

```php
'email' => ['required', 'email']
```

Use unique validation where appropriate.

---

# Password Validation

Use Laravel Password Rules.

Example

```php
Password::defaults()
```

or

```php
Password::min(12)
```

Require strong passwords for production applications.

---

# Unique Validation

Prefer

```php
Rule::unique('users')
```

For updates

Ignore the current record.

Avoid manual duplicate checks.

---

# Exists Validation

Verify foreign keys.

Example

```php
'exists:users,id'
```

Never assume referenced records exist.

---

# Enum Validation

Prefer

```php
Rule::enum(Status::class)
```

Avoid validating enum values manually.

---

# Array Validation

Validate arrays explicitly.

Example

```php
'items' => ['required', 'array']
```

Validate nested fields.

Example

```php
'items.*.name'
```

Avoid accepting arbitrary arrays.

---

# Conditional Validation

Use

- required_if
- required_with
- required_without
- sometimes
- exclude_if

Avoid complex conditional logic inside controllers.

---

# File Validation

Validate

- MIME type
- Extension
- File size
- Image dimensions (when applicable)

Example

```php
'image' => [
    'required',
    'image',
    'max:2048'
]
```

Never trust uploaded files.

---

# Image Validation

Validate

- image
- dimensions
- max size

Avoid executing uploaded files.

---

# Date Validation

Use

- date
- after
- before
- after_or_equal
- before_or_equal

Validate business rules involving dates.

---

# Numeric Validation

Use

- integer
- numeric
- decimal
- min
- max

Avoid validating numbers as strings.

---

# Boolean Validation

Use

```php
'boolean'
```

Avoid manually checking

```
0

1

true

false
```

---

# Custom Validation Rules

Create Rule classes when

- Validation is reused
- Business logic is complex

Avoid anonymous validation closures for reusable logic.

---

# Validation Messages

Customize messages only when necessary.

Keep error messages

- Clear
- Actionable
- User-friendly

Avoid exposing internal implementation details.

---

# Data Normalization

Normalize input before validation when appropriate.

Examples

- Trim whitespace
- Lowercase emails
- Remove formatting characters

Avoid modifying business data unexpectedly.

---

# Safe Data

Always use

```php
$request->validated()
```

or

```php
$request->safe()
```

Avoid

```php
$request->all()
```

Never mass assign unvalidated input.

---

# API Validation

Return

HTTP 422

for validation failures.

Use consistent JSON error structures.

Avoid custom formats unless required.

---

# Validation and Security

Validation helps prevent

- SQL Injection
- Invalid data
- Unexpected input
- Malformed payloads

Validation does not replace

- Authorization
- Authentication
- Output escaping

Use all security layers together.

---

# Business Rules

Simple validation belongs in Form Requests.

Complex business rules belong in

- Services
- Domain Rules
- Policies

Avoid placing business workflows inside validation rules.

---

# Localization

Use Laravel localization for multilingual validation messages.

Keep messages consistent across the application.

---

# Testing Validation

Test

- Required fields
- Invalid values
- Boundary values
- Authorization
- Business constraints

Every Form Request should have Feature Tests.

---

# Common Mistakes

Avoid

- Validation inside Controllers
- Using `$request->all()`
- Trusting frontend validation
- Missing array validation
- Missing file validation
- Missing exists validation
- Missing unique validation
- Large validation closures
- Repeating validation logic
- Mixing validation with business logic

---

# Code Review Checklist

Verify

✓ Form Requests used

✓ Authorization implemented

✓ Built-in rules preferred

✓ Strong password validation

✓ Unique validation present

✓ Exists validation present

✓ Arrays validated

✓ Files validated

✓ Custom rules reusable

✓ `$request->validated()` used

✓ API returns 422 on validation failure

✓ Validation tests exist

---

# Recommended Laravel Features

Prefer

- Form Requests
- Validation Rules
- Rule Objects
- Rule::unique()
- Rule::exists()
- Rule::enum()
- Password Rules
- Validation Localization
- `$request->validated()`
- `$request->safe()`

Use Laravel's built-in validation system before implementing custom solutions.

---

# Response Guidelines

When generating validation code

Always

1. Use Form Requests for request validation.
2. Prefer built-in validation rules.
3. Keep validation separate from business logic.
4. Validate every external input.
5. Use `$request->validated()` instead of `$request->all()`.
6. Include authorization where appropriate.
7. Recommend Feature Tests for validation.
8. Produce secure, maintainable, production-ready validation following current Laravel best practices.