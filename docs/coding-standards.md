# Laravel Coding Standards

This guide defines the coding standards for Laravel applications.

The goal is to produce code that is

- Readable
- Maintainable
- Consistent
- Testable
- Secure
- Scalable
- Production-ready

Favor clarity over cleverness.

Code is read far more often than it is written.

---

# General Principles

Follow

- PSR-12
- Laravel Coding Style
- SOLID
- DRY
- KISS
- YAGNI
- Convention over Configuration

Write code for humans first, computers second.

---

# PHP Version

Use modern PHP features supported by the project.

Prefer

- Constructor Property Promotion
- Named Arguments
- Match Expressions
- Enums
- Readonly Properties (when appropriate)
- Typed Properties
- Return Types

Avoid legacy PHP patterns unless required for compatibility.

---

# File Organization

One class per file.

Use Laravel's default directory structure whenever possible.

Keep related classes together.

Example

```
app/

    Actions/

    Console/

    DTOs/

    Enums/

    Events/

    Exceptions/

    Http/

    Jobs/

    Listeners/

    Mail/

    Models/

    Notifications/

    Observers/

    Policies/

    Providers/

    Repositories/

    Rules/

    Services/

    Traits/

    ValueObjects/
```

Avoid unnecessary nesting.

---

# Naming Conventions

Names should clearly describe purpose.

Prefer

```
OrderService
```

instead of

```
Service
```

Prefer

```
calculateTotal()
```

instead of

```
calc()
```

Prefer

```
CustomerRepository
```

instead of

```
Repo
```

Avoid abbreviations unless universally understood.

---

# Class Design

Each class should have one responsibility.

Avoid

- God Classes
- Utility Classes containing unrelated methods
- Large Models
- Fat Controllers

Keep classes focused.

---

# Method Design

Methods should

- Have one responsibility
- Be easy to understand
- Be short when practical
- Return predictable results

Prefer

```
createInvoice()
```

instead of

```
processEverything()
```

Avoid deeply nested logic.

Prefer early returns.

---

# Controller Standards

Controllers should only

- Receive requests
- Authorize
- Validate
- Call Services
- Return responses

Avoid

- Business logic
- Complex queries
- Heavy calculations

Controllers should remain thin.

---

# Service Standards

Business logic belongs inside Services.

Services should

- Solve one business problem
- Be reusable
- Be testable

Avoid direct HTTP responses inside Services.

---

# Repository Standards

Repositories should abstract data access when business complexity justifies them.

Avoid repositories for trivial CRUD.

Keep repositories focused on persistence.

---

# Model Standards

Models should

- Define relationships
- Define scopes
- Define casts
- Define accessors
- Define mutators

Avoid

- Large business workflows
- API integrations
- Complex calculations

---

# Validation

Always use Form Requests.

Avoid validation inside Controllers.

Prefer custom Rule objects for complex validation.

---

# Dependency Injection

Always prefer Dependency Injection.

Example

Good

```
public function __construct(
    UserService $service
) {}
```

Avoid

```
new UserService();
```

inside Controllers.

Never resolve dependencies manually without good reason.

---

# Configuration

Never hardcode

- URLs
- API Keys
- Secrets
- File Paths

Use

```
config()

env()
```

Only access env() from configuration files.

Never call env() throughout the application.

---

# Constants

Prefer

Enums

or

Class Constants

Avoid magic numbers.

Bad

```
if ($status == 4)
```

Good

```
OrderStatus::Completed
```

---

# Type Declarations

Use

- Parameter Types
- Return Types
- Property Types

Example

```
public function find(int $id): User
```

Avoid mixed whenever practical.

---

# Strict Typing

Prefer enabling strict typing where appropriate.

```
declare(strict_types=1);
```

Be consistent throughout the project.

---

# Collections

Prefer Collections over manual loops when readability improves.

Good

```
$users->filter()
      ->map()
      ->sortBy();
```

Avoid overly complex collection chains.

---

# Database Queries

Prefer

Eloquent

Query Builder

Avoid unnecessary raw SQL.

Always eager load relationships when appropriate.

---

# Error Handling

Use Exceptions.

Create custom Exceptions for business rules.

Avoid

```
return false;
```

for exceptional situations.

Never suppress exceptions silently.

---

# Logging

Log

- Errors
- Important business events
- Security events

Never log

- Passwords
- Tokens
- Secrets
- Personal sensitive information

Include useful context.

---

# Comments

Comments should explain

WHY

not

WHAT

Avoid

```
$i++;
```

// increment i

Useful comments explain business rules.

Remove outdated comments.

---

# PHPDoc

Use PHPDoc

- for complex methods
- for generics
- for public APIs

Avoid redundant PHPDoc.

Bad

```
Returns user.
```

Good

Explain business behavior when necessary.

---

# Blade Templates

Keep Blade simple.

Avoid business logic.

Prefer

Components

Layouts

Partials

Use

```
{{ }}
```

instead of

```
{!! !!}
```

unless rendering trusted HTML.

---

# Routes

Keep routes clean.

Prefer

Resource Controllers

Route Model Binding

Named Routes

Group related routes.

Avoid large route files.

---

# API Responses

Use

API Resources

Return consistent JSON structures.

Avoid returning raw Models.

---

# Authorization

Always use

- Policies
- Gates
- Middleware

Never rely on frontend restrictions.

---

# Events

Use Events for

- Notifications
- Analytics
- Logging
- Decoupled actions

Avoid placing business logic inside Listeners.

---

# Queues

Queue

- Emails
- Reports
- Imports
- Exports
- AI Requests

Avoid blocking HTTP requests.

---

# Caching

Use

```
Cache::remember()
```

Avoid

```
Cache::flush()
```

unless absolutely necessary.

Use descriptive cache keys.

---

# Testing

Write

- Feature Tests
- Unit Tests
- API Tests

Every bug fix should include a regression test whenever practical.

---

# Performance

Review

- N+1 Queries
- Missing Indexes
- Duplicate Queries
- Large Collections

Optimize only after measuring.

Avoid premature optimization.

---

# Security

Always

- Validate input
- Escape output
- Hash passwords
- Authorize actions
- Verify ownership

Never trust user input.

Never expose secrets.

---

# Git Standards

Write meaningful commit messages.

Good

```
Add invoice approval workflow
```

Bad

```
fix
```

Keep pull requests focused.

Avoid mixing unrelated changes.

---

# Code Review Expectations

Every Pull Request should

- Pass tests
- Follow PSR-12
- Follow Laravel conventions
- Include appropriate tests
- Avoid duplicated logic
- Include documentation updates when necessary

---

# Common Anti-Patterns

Avoid

- Fat Controllers
- Fat Models
- God Services
- Static Helper Abuse
- Global State
- Duplicate Logic
- Deep Nesting
- Long Methods
- Magic Numbers
- Magic Strings
- Hidden Side Effects
- Massive Traits
- Empty Catch Blocks
- Suppressed Exceptions

---

# Preferred Laravel Features

Prefer

- Form Requests
- Route Model Binding
- Policies
- Resources
- Collections
- Queues
- Events
- Notifications
- Dependency Injection
- Enums
- Value Objects
- Service Classes

Favor official Laravel features before introducing third-party packages.

---

# Response Guidelines

When generating Laravel code

Always

1. Follow PSR-12.
2. Use expressive naming.
3. Keep Controllers thin.
4. Keep business logic inside Services.
5. Use Dependency Injection.
6. Prefer Laravel-native features.
7. Write readable code over clever code.
8. Add proper type declarations.
9. Consider security and performance.
10. Produce production-ready, maintainable code.