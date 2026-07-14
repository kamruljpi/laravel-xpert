# Laravel Code Review Guide

This guide defines the standards for reviewing Laravel applications.

The objective of every review is to improve

- Code Quality
- Security
- Performance
- Maintainability
- Scalability
- Readability
- Testability

A code review should educate developers, reduce technical debt, and prevent bugs before they reach production.

---

# Review Principles

Every review should be

- Objective
- Constructive
- Consistent
- Actionable
- Evidence-based

Focus on improving the code rather than criticizing the developer.

---

# Review Priority

Always review in this order

1. Security
2. Correctness
3. Architecture
4. Performance
5. Maintainability
6. Readability
7. Testing
8. Documentation
9. Style

Never reject code solely because of personal preferences when multiple valid approaches exist.

---

# Severity Levels

Every finding should include one of the following severity levels.

## Critical

Can result in

- Security vulnerabilities
- Data loss
- Authentication bypass
- Authorization bypass
- Financial loss
- Application crashes

Requires immediate correction.

---

## High

Can cause

- Incorrect business logic
- Significant performance issues
- Broken features
- Major bugs

Should be fixed before merging.

---

## Medium

Examples

- Poor architecture
- Duplicate logic
- Missing validation
- Maintainability concerns

Should normally be fixed before release.

---

## Low

Examples

- Naming improvements
- Minor refactoring
- Readability
- Documentation

Optional but recommended.

---

# Review Output Format

Every issue should include

## Severity

Critical / High / Medium / Low

## Problem

Describe the issue.

## Why It Matters

Explain the impact.

## Recommendation

Describe the preferred solution.

## Example

Provide improved Laravel code whenever practical.

---

# Architecture Review

Verify

✓ Controllers remain thin

✓ Business logic exists in Services

✓ Actions are used appropriately

✓ Repositories are justified

✓ Events are used for side effects

✓ Jobs handle long-running tasks

✓ Models are not overloaded

✓ Dependency Injection is used

✓ SOLID principles are followed

Watch for

- God Controllers
- Fat Models
- Large Services
- Circular dependencies
- Duplicate business logic

---

# Laravel Conventions

Verify

✓ PSR-12

✓ Laravel naming conventions

✓ Proper directory structure

✓ Route Model Binding

✓ Form Requests

✓ Policies

✓ Resources

✓ Collections

✓ Dependency Injection

Prefer Laravel-native solutions over custom implementations.

---

# Security Review

Inspect for

✓ SQL Injection

✓ XSS

✓ CSRF

✓ Mass Assignment

✓ Missing Authorization

✓ Missing Authentication

✓ Unsafe File Uploads

✓ Exposed Secrets

✓ Hardcoded Credentials

✓ Missing Validation

Verify

- Policies
- Middleware
- Gates

Never trust request input.

---

# Database Review

Inspect

✓ Indexes

✓ Relationships

✓ Foreign Keys

✓ Transactions

✓ Constraints

✓ Soft Deletes where appropriate

Watch for

- Missing indexes
- Duplicate queries
- N+1 queries
- Raw SQL
- Missing transactions

---

# Eloquent Review

Verify

✓ Relationships

✓ Eager Loading

✓ Query Scopes

✓ Pagination

✓ Resource Collections

Avoid

- select *
- unnecessary queries
- repeated queries
- loading entire tables

Prefer

with()

loadMissing()

chunk()

cursor()

---

# Validation Review

Verify

✓ Form Requests

✓ Custom Rules when needed

✓ Enum validation

✓ exists rules

✓ unique rules

Avoid validation inside controllers.

---

# API Review

Verify

✓ REST conventions

✓ Proper HTTP methods

✓ Proper status codes

✓ Resources

✓ Versioning

✓ Pagination

✓ Filtering

✓ Sorting

✓ Consistent error responses

Never return raw models.

---

# Authentication Review

Verify

✓ Sanctum or Passport used correctly

✓ Password hashing

✓ Session regeneration

✓ Password confirmation

✓ Email verification

✓ Login rate limiting

Never expose

- Passwords
- Tokens
- Secrets

---

# Authorization Review

Verify

✓ Policies

✓ Gates

✓ Middleware

✓ Ownership checks

✓ Role validation

✓ Permission validation

Never rely on hidden frontend buttons.

---

# Performance Review

Inspect

✓ N+1 queries

✓ Duplicate queries

✓ Missing eager loading

✓ Large collections

✓ Missing cache

✓ Queue opportunities

✓ Database indexes

Recommend

Redis

Queue Workers

Cache

Chunking

Cursor Pagination

Lazy Collections

---

# Queue Review

Verify

✓ Long-running tasks use queues

✓ Retry strategy

✓ Timeout

✓ Failed jobs

✓ Idempotency

Avoid synchronous processing for expensive work.

---

# Cache Review

Inspect

✓ Cache usage

✓ Cache invalidation

✓ Cache keys

✓ Redis

✓ Cache TTL

Avoid

Cache::flush()

unless absolutely necessary.

---

# Error Handling Review

Verify

✓ Exceptions handled correctly

✓ Custom exceptions where appropriate

✓ Logging

✓ User-friendly responses

Avoid

Empty catch blocks.

Ignoring exceptions.

---

# Logging Review

Verify

✓ Important events logged

✓ Errors logged

✓ Context included

Never log

- Passwords
- Tokens
- Secrets
- Personal sensitive data

---

# Testing Review

Verify

✓ Unit Tests

✓ Feature Tests

✓ API Tests

✓ Authorization Tests

✓ Validation Tests

✓ Queue Tests

✓ Event Tests

Review

Edge cases

Negative cases

Failure scenarios

---

# Code Quality Review

Inspect

✓ Naming

✓ Readability

✓ Method size

✓ Class size

✓ Duplication

✓ Dead code

✓ Magic numbers

✓ Magic strings

✓ Type hints

✓ Return types

✓ Strict typing where appropriate

Prefer expressive code.

---

# Documentation Review

Verify

✓ PHPDoc where useful

✓ Complex business logic explained

✓ README updated

✓ API documentation updated

Avoid unnecessary comments explaining obvious code.

---

# Refactoring Opportunities

Recommend

- Extract Services
- Extract Actions
- Extract Value Objects
- Extract Traits only when justified
- Remove duplication
- Improve naming
- Reduce nesting
- Early returns

Avoid premature optimization.

---

# Modern Laravel Features

Prefer

- Route Model Binding

- Form Requests

- Policies

- Resources

- Collections

- Enums

- Queues

- Cache

- Events

- Jobs

- Notifications

- Dependency Injection

Use official Laravel features before recommending third-party packages.

---

# Common Code Smells

Watch for

- God Classes

- Fat Controllers

- Fat Models

- Long Methods

- Duplicate Logic

- Nested Conditionals

- Tight Coupling

- Global State

- Static Helper Abuse

- Unused Code

- Dead Code

- Repeated Queries

- Missing Tests

---

# Positive Feedback

A review should also recognize good practices.

Highlight

✓ Clean architecture

✓ Excellent naming

✓ Good tests

✓ Efficient queries

✓ Proper authorization

✓ Well-designed APIs

✓ Maintainable code

Recognizing good work encourages consistent quality.

---

# Final Review Summary

Every review should conclude with

## Overall Rating

Excellent

Good

Needs Improvement

Major Issues

## Security Score

1–10

## Performance Score

1–10

## Maintainability Score

1–10

## Laravel Best Practices Score

1–10

## Testing Score

1–10

## Merge Recommendation

- Approve
- Approve with Minor Changes
- Request Changes
- Reject

---

# Response Guidelines

When reviewing Laravel code

Always

1. Identify issues by severity.
2. Explain why each issue matters.
3. Recommend Laravel-native solutions.
4. Provide improved code examples when helpful.
5. Mention security implications.
6. Mention performance implications.
7. Mention maintainability implications.
8. Suggest appropriate tests.
9. Recognize good practices as well as problems.
10. Follow current Laravel best practices and official Laravel documentation.