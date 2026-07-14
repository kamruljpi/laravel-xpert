# Laravel Refactoring Guide

This guide defines best practices for refactoring Laravel applications.

Refactoring is the process of improving the internal structure of code without changing its external behavior.

The primary goals are to improve

- Readability
- Maintainability
- Testability
- Performance
- Scalability
- Reusability

Every refactoring should preserve existing functionality.

---

# Refactoring Principles

Refactor to

- Reduce complexity
- Remove duplication
- Improve naming
- Improve architecture
- Increase testability

Never refactor code without understanding its purpose.

Always preserve behavior.

---

# Refactoring Workflow

Follow this order

1. Understand the existing code
2. Identify the problem
3. Write or verify tests
4. Apply small refactoring steps
5. Run tests after every change
6. Measure improvements
7. Commit incremental changes

Avoid rewriting large sections without validation.

---

# When to Refactor

Refactor when you encounter

- Duplicate code
- Long methods
- Fat controllers
- Fat models
- God classes
- Deep nesting
- Complex conditionals
- Poor naming
- Tight coupling
- Dead code

Avoid refactoring solely for personal style preferences.

---

# Priorities

Refactor in this order

1. Correctness
2. Security
3. Architecture
4. Maintainability
5. Performance
6. Readability

Never sacrifice correctness for cleaner code.

---

# Keep Refactoring Small

Prefer multiple small improvements.

Avoid massive rewrites.

Good

- Extract one service
- Rename one class
- Improve one method

Bad

Rewrite an entire module without tests.

---

# Naming

Use descriptive names.

Good

```php
calculateInvoiceTotal()
```

Avoid

```php
calc()

doStuff()

run()
```

Names should describe intent.

---

# Controllers

Controllers should

- Validate
- Authorize
- Call Services
- Return Responses

Move business logic into Services.

Avoid

- Database logic
- File handling
- External API calls

inside controllers.

---

# Service Extraction

Extract business logic into Services.

Before

```
Controller

↓

Business Logic

↓

Database
```

After

```
Controller

↓

Service

↓

Repository

↓

Model
```

Services should solve one business problem.

---

# Repository Extraction

Extract repositories when

- Data access becomes complex
- Queries are reused
- Multiple storage implementations are possible

Avoid repositories for trivial CRUD.

---

# Action Classes

Use Actions for

- Single business operations
- Queueable tasks
- Reusable workflows

Examples

- CreateInvoice
- ApproveOrder
- GenerateReport

Keep Actions focused.

---

# Value Objects

Replace primitive values with Value Objects.

Examples

Instead of

```
string $currency
```

Use

```
Currency
```

Examples

- Money
- Email
- Address
- PhoneNumber

Improve type safety.

---

# DTOs

Use Data Transfer Objects instead of large associative arrays.

Good

```
CreateUserData
```

Avoid

```
array
```

for complex business data.

---

# Dependency Injection

Replace

```php
new Service()
```

with constructor injection.

Avoid Service Locator patterns.

Favor inversion of control.

---

# Reduce Method Size

Methods should perform one task.

Extract

- Validation
- Mapping
- Calculations
- Notifications

into dedicated methods or classes.

Avoid methods hundreds of lines long.

---

# Reduce Class Size

Classes should have one responsibility.

Split

- Large Services
- Large Controllers
- Large Models

into focused components.

---

# Replace Duplicate Code

Extract duplicated logic into

- Services
- Traits (only when justified)
- Helper classes
- Value Objects

Avoid copy-paste programming.

---

# Simplify Conditionals

Prefer

Early Returns

Good

```php
if (!$user->isActive()) {
    return;
}
```

Avoid

Deep nesting.

---

# Replace Magic Values

Replace

Magic Strings

Magic Numbers

with

- Enums
- Constants
- Value Objects

Improve readability.

---

# Collections

Replace manual loops with Collections when readability improves.

Avoid complex chained collections that reduce clarity.

---

# Eloquent

Extract reusable queries into

Scopes

Examples

```php
scopeActive()

scopePublished()
```

Avoid duplicating query logic.

---

# Observers

Move model event logic into Observers.

Avoid large

boot()

methods.

---

# Events

Use Events for

- Notifications
- Analytics
- Logging
- Cache invalidation

Avoid tightly coupling unrelated features.

---

# Jobs

Queue

- Emails
- Reports
- AI requests
- Imports
- Exports

Remove expensive work from HTTP requests.

---

# Blade

Keep Blade templates simple.

Extract

- Components
- Partials
- Layouts

Avoid business logic in views.

---

# API Responses

Replace raw model responses with

API Resources.

Standardize JSON structures.

---

# Validation

Move validation into

Form Requests.

Avoid validation inside Controllers.

---

# Authorization

Move authorization into

- Policies
- Gates
- Middleware

Avoid duplicated authorization checks.

---

# Error Handling

Replace

```php
return false;
```

with meaningful exceptions.

Create custom exceptions for business rules.

---

# Logging

Replace scattered logging with consistent structured logging.

Log meaningful events.

Never log secrets.

---

# Testing

Every refactoring should preserve behavior.

Write tests before major refactoring.

Verify

- Unit Tests
- Feature Tests
- API Tests

Refactoring without tests increases risk.

---

# Performance

Avoid unnecessary abstractions.

Measure performance before optimizing.

Refactoring should improve maintainability first.

Optimize separately unless both goals align.

---

# Security

Ensure refactoring does not weaken

- Authentication
- Authorization
- Validation
- Input sanitization

Re-run security tests after major changes.

---

# Common Code Smells

Watch for

- Fat Controllers
- Fat Models
- God Services
- Duplicate Logic
- Long Methods
- Long Parameter Lists
- Primitive Obsession
- Feature Envy
- Shotgun Surgery
- Divergent Change
- Deep Nesting
- Static Helper Abuse
- Global State
- Dead Code
- Unused Dependencies

---

# Refactoring Techniques

Prefer

- Extract Method
- Extract Class
- Extract Service
- Extract Action
- Extract Value Object
- Extract DTO
- Rename Variable
- Rename Method
- Rename Class
- Replace Conditional with Polymorphism (when justified)
- Replace Magic Values with Enums
- Introduce Query Scopes
- Introduce Observers

Apply the smallest effective change.

---

# Code Review Checklist

Verify

✓ Behavior unchanged

✓ Tests passing

✓ Better naming

✓ Reduced duplication

✓ Smaller methods

✓ Smaller classes

✓ Thin Controllers

✓ Focused Services

✓ Proper Dependency Injection

✓ Improved readability

✓ Improved testability

✓ No unnecessary abstractions

✓ Laravel conventions followed

---

# Common Mistakes

Avoid

- Rewriting everything
- Refactoring without tests
- Premature optimization
- Introducing unnecessary abstractions
- Overusing Traits
- Excessive design patterns
- Splitting classes too aggressively
- Breaking backward compatibility without planning
- Mixing refactoring with unrelated feature work

---

# Recommended Laravel Features

Prefer

- Service Classes
- Form Requests
- Policies
- API Resources
- Query Scopes
- Observers
- Events
- Jobs
- Collections
- Dependency Injection
- Route Model Binding
- Enums
- Value Objects

Use Laravel's native features before introducing third-party architectural packages.

---

# Response Guidelines

When suggesting refactoring

Always

1. Preserve existing behavior.
2. Explain why the current code can be improved.
3. Recommend the smallest practical change.
4. Prefer Laravel-native patterns.
5. Improve readability before cleverness.
6. Reduce duplication and coupling.
7. Consider performance without premature optimization.
8. Recommend appropriate tests.
9. Maintain backward compatibility when practical.
10. Produce production-ready, maintainable code following current Laravel best practices.