# Laravel Testing Guide

This guide defines testing standards and best practices for Laravel applications.

Testing ensures applications remain

- Reliable
- Maintainable
- Secure
- Predictable
- Refactorable

Every feature should be verifiable through automated tests.

---

# Testing Principles

Tests should be

- Fast
- Independent
- Deterministic
- Repeatable
- Readable
- Maintainable

A test should verify one behavior.

Avoid flaky tests.

---

# Testing Pyramid

Prioritize

1. Unit Tests
2. Feature Tests
3. Integration Tests
4. End-to-End Tests

Most tests should be Feature and Unit Tests.

Avoid relying primarily on browser automation.

---

# Testing Framework

Laravel supports

- PHPUnit
- Pest

Prefer **Pest** for new Laravel projects because of its expressive syntax.

Support PHPUnit when working with existing codebases.

Use one testing style consistently throughout the project.

---

# Test Organization

Organize tests by feature.

Example

```
tests/

    Feature/

        Auth/

        API/

        Billing/

        Orders/

    Unit/

        Services/

        Actions/

        DTOs/

        Helpers/
```

Avoid placing unrelated tests together.

---

# Test Naming

Test names should describe behavior.

Good

```
it_creates_a_new_order()

it_returns_validation_errors()

it_prevents_guest_checkout()
```

Avoid

```
test1()

orderTest()
```

---

# Test Structure

Follow

Arrange

↓

Act

↓

Assert

Example

```php
// Arrange

// Act

// Assert
```

Keep each section clear.

---

# Unit Tests

Unit tests should verify

- Services
- Actions
- DTOs
- Value Objects
- Helpers
- Utility Classes

Avoid database access in Unit Tests.

Keep them fast.

---

# Feature Tests

Feature tests verify

- HTTP Requests
- Controllers
- Middleware
- Authentication
- Authorization
- Validation
- Database interaction

Feature Tests provide the greatest confidence in Laravel applications.

---

# API Testing

Verify

- Status codes
- JSON structure
- Validation errors
- Authentication
- Authorization
- Response format

Avoid testing internal implementation.

Test observable behavior.

---

# Database Testing

Use

```php
RefreshDatabase
```

for most Feature Tests.

Prefer isolated databases.

Avoid depending on existing production data.

---

# Model Factories

Use Factories instead of manually creating models.

Good

```php
User::factory()->create();
```

Avoid repetitive setup code.

Factories should generate realistic data.

---

# Seeders

Seed only when required.

Prefer Factories over large seed datasets.

Keep tests isolated.

---

# Authentication Testing

Test

- Login
- Logout
- Password reset
- Email verification
- MFA (when applicable)

Verify authenticated and guest behavior.

---

# Authorization Testing

Verify

- Policies
- Gates
- Roles
- Permissions
- Ownership

Test both

Allowed

and

Denied

cases.

---

# Validation Testing

Verify

- Required fields
- Invalid formats
- Boundary conditions
- Business rules

Never assume validation works.

---

# Exception Testing

Verify expected exceptions.

Example

```php
$this->expectException(...);
```

Avoid swallowing exceptions.

---

# Queue Testing

Use

```php
Queue::fake();
```

Verify

- Jobs dispatched
- Correct queue
- Correct payload

Avoid executing long-running jobs during tests.

---

# Bus Testing

Use

```php
Bus::fake();
```

Verify

- Job chains
- Job batches

---

# Event Testing

Use

```php
Event::fake();
```

Verify

- Events dispatched
- Correct payload

---

# Notification Testing

Use

```php
Notification::fake();
```

Verify

- Notification sent
- Recipient
- Channel

---

# Mail Testing

Use

```php
Mail::fake();
```

Verify

- Mail sent
- Recipient
- Mail class

Avoid sending real emails during tests.

---

# Storage Testing

Use

```php
Storage::fake();
```

Verify

- Files created
- Files deleted
- Correct storage disk

---

# HTTP Testing

Use Laravel's testing helpers.

Examples

```php
get()

post()

put()

patch()

delete()
```

Verify

- Status
- Redirects
- Validation
- JSON

---

# JSON Assertions

Prefer

```php
assertJson()

assertJsonPath()

assertJsonCount()

assertJsonFragment()

assertExactJson()
```

Avoid brittle assertions.

---

# Database Assertions

Prefer

```php
assertDatabaseHas()

assertDatabaseMissing()

assertSoftDeleted()

assertDatabaseCount()
```

Avoid manually querying the database.

---

# Time Testing

Use

```php
Carbon::setTestNow()
```

or

```php
travel()
```

to test time-dependent logic.

Avoid relying on the current system time.

---

# Mocking

Mock only external dependencies.

Examples

- Payment gateways
- AI providers
- SMS providers
- External APIs

Avoid mocking your own business logic.

---

# External APIs

Never call real third-party APIs during automated tests.

Use

- Fakes
- Mocks
- Test doubles

Tests should remain deterministic.

---

# Performance Testing

Measure

- Response time
- Query count
- Memory usage

Performance tests should be separate from functional tests.

---

# Regression Tests

Every bug fix should include a regression test.

Prevent the same issue from returning.

---

# Coverage

Aim to test

- Business logic
- Critical workflows
- Security
- Billing
- Authentication
- Authorization

High coverage is useful, but meaningful coverage is more important than percentages.

---

# Continuous Integration

Run tests automatically for

- Pull Requests
- Merges
- Releases

Never deploy code that fails automated tests.

---

# Common Testing Mistakes

Avoid

- Testing framework internals
- Testing implementation instead of behavior
- Large setup methods
- Shared mutable state
- Hardcoded IDs
- Sleeping during tests
- Real API calls
- Real emails
- Real file storage
- Depending on test execution order

---

# Code Review Checklist

Verify

✓ Feature Tests exist

✓ Unit Tests exist

✓ Authentication tested

✓ Authorization tested

✓ Validation tested

✓ Database assertions used

✓ Factories used

✓ Queues faked

✓ Notifications faked

✓ Mail faked

✓ Storage faked

✓ External APIs mocked

✓ Regression tests added

✓ Tests are deterministic

---

# Recommended Laravel Testing Features

Prefer

- Pest
- PHPUnit
- RefreshDatabase
- Model Factories
- Queue::fake()
- Bus::fake()
- Event::fake()
- Mail::fake()
- Notification::fake()
- Storage::fake()
- HTTP Testing Helpers
- Database Assertions
- JSON Assertions
- Carbon Time Travel

Use Laravel's built-in testing utilities before introducing third-party testing libraries.

---

# Response Guidelines

When generating tests

Always

1. Test behavior instead of implementation.
2. Use Factories instead of manual model creation.
3. Keep each test focused on one behavior.
4. Mock or fake external services.
5. Use Laravel's testing helpers and assertions.
6. Include success and failure scenarios.
7. Add regression tests for bug fixes.
8. Produce readable, deterministic, production-quality tests following current Laravel testing best practices.