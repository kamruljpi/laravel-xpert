# Laravel Architecture Guide

This guide defines architectural standards and best practices for building scalable Laravel applications.

The architecture should produce applications that are

- Maintainable
- Testable
- Scalable
- Secure
- Modular
- Easy to understand

Favor simplicity over unnecessary abstraction.

---

# Architectural Principles

Follow

- SOLID
- DRY
- KISS
- YAGNI
- Separation of Concerns
- Dependency Inversion
- Convention over Configuration

Every class should have one clear responsibility.

---

# Recommended Project Structure

```
app/

├── Actions/
├── Console/
├── DTOs/
├── Enums/
├── Events/
├── Exceptions/
├── Helpers/
├── Http/
│   ├── Controllers/
│   ├── Middleware/
│   ├── Requests/
│   └── Resources/
├── Jobs/
├── Listeners/
├── Mail/
├── Models/
├── Notifications/
├── Observers/
├── Policies/
├── Providers/
├── Repositories/
├── Rules/
├── Services/
├── Traits/
├── ValueObjects/
```

Keep directories organized by responsibility.

---

# Layered Architecture

Recommended flow

```
HTTP Request

↓

Middleware

↓

Form Request Validation

↓

Authorization

↓

Controller

↓

Service

↓

Repository (when needed)

↓

Model

↓

Database
```

Responses should return through

```
API Resource

or

Blade View
```

Each layer should have a single purpose.

---

# Controllers

Controllers should

- Receive requests
- Authorize
- Validate
- Call Services or Actions
- Return responses

Avoid

- Business logic
- Database queries
- File handling
- External API calls

Controllers should remain thin.

---

# Services

Business logic belongs in Services.

Examples

```
OrderService

InvoiceService

PaymentService
```

Services should

- Solve one business problem
- Be reusable
- Be testable

Avoid HTTP-specific logic inside services.

---

# Actions

Use Actions for a single business operation.

Examples

```
CreateInvoice

ApproveOrder

GenerateReport

UploadAvatar

SyncCustomer
```

Actions should

- Perform one task
- Be reusable
- Be independently testable

Prefer Actions over very large Service classes.

---

# Repositories

Repositories abstract data access when complexity justifies it.

Use repositories when

- Queries become complex
- Queries are reused
- Multiple data sources exist

Avoid repositories for simple CRUD applications.

Do not introduce repositories solely to follow a pattern.

---

# Models

Models should

- Define relationships
- Define scopes
- Define casts
- Define accessors
- Define mutators

Avoid

- Business workflows
- HTTP logic
- External API integrations

Keep models lightweight.

---

# Form Requests

Always validate requests using

Form Requests.

Authorization should also be performed within Form Requests when appropriate.

Avoid validation inside controllers.

---

# API Resources

Always return

API Resources

for JSON responses.

Avoid returning raw Eloquent models.

Keep response structures consistent.

---

# DTOs

Use Data Transfer Objects for structured data between layers.

Examples

```
CreateUserData

CreateInvoiceData

UpdateProfileData
```

Avoid passing large associative arrays.

---

# Value Objects

Represent domain concepts using Value Objects.

Examples

- Money
- Email
- Address
- Currency
- PhoneNumber

Value Objects improve type safety and readability.

---

# Enums

Prefer PHP Enums instead of

- Magic strings
- Magic numbers

Example

```
OrderStatus

PaymentStatus

UserRole
```

---

# Events

Use Events to decouple unrelated concerns.

Examples

- UserRegistered
- OrderCompleted
- PaymentSucceeded

Good use cases

- Notifications
- Analytics
- Logging
- Cache invalidation

Avoid placing business workflows entirely inside events.

---

# Listeners

Listeners should perform one reaction to an event.

Examples

- SendWelcomeEmail
- UpdateStatistics
- NotifyAdministrator

Keep listeners focused.

---

# Observers

Move model lifecycle logic into Observers.

Examples

```
UserObserver

OrderObserver
```

Avoid large

boot()

methods inside models.

---

# Policies

Authorization belongs in Policies.

Every protected resource should have a Policy when appropriate.

Avoid duplicating authorization logic.

---

# Jobs

Queue expensive work.

Examples

- Emails
- Reports
- Imports
- Exports
- AI processing
- Image optimization

Keep jobs small and idempotent.

---

# Notifications

Use Laravel Notifications for

- Email
- SMS
- Database
- Slack
- Push notifications

Avoid sending notifications directly from controllers.

---

# Middleware

Middleware should handle cross-cutting concerns.

Examples

- Authentication
- Authorization
- Localization
- Rate Limiting
- Logging

Avoid business logic in middleware.

---

# Dependency Injection

Always prefer constructor injection.

Good

```php
public function __construct(
    private OrderService $orders
) {}
```

Avoid

```php
new OrderService();
```

inside controllers or services.

---

# Interfaces

Program against interfaces when multiple implementations are expected.

Examples

```
PaymentGateway

StorageProvider

NotificationChannel
```

Avoid unnecessary interfaces for classes that will never vary.

---

# Configuration

Configuration belongs in

```
config/
```

Never access

```
env()
```

outside configuration files.

Avoid hardcoded values.

---

# Database Access

Prefer

- Eloquent
- Query Builder

Avoid raw SQL unless profiling demonstrates a need.

Always use parameter binding.

---

# Transactions

Use transactions for operations spanning multiple database changes.

Examples

- Checkout
- Payments
- Inventory
- Billing

Prevent partial updates.

---

# Caching

Cache

- Expensive queries
- Configuration
- Reports
- Reference data

Do not use caching to compensate for poor database design.

---

# Error Handling

Throw meaningful exceptions.

Create custom exceptions for business rules.

Avoid

```php
return false;
```

for exceptional situations.

---

# Logging

Log

- Errors
- Security events
- Important business events

Never log

- Passwords
- Tokens
- Secrets

Use structured logging with context.

---

# Testing

Architect code for testability.

Each layer should be independently testable.

Prefer

- Unit Tests
- Feature Tests

Avoid tightly coupled classes that are difficult to test.

---

# Security

Every layer should consider

- Validation
- Authentication
- Authorization
- Input sanitization

Never trust user input.

Security is a responsibility across the entire architecture.

---

# Performance

Design for performance.

Prevent

- N+1 queries
- Duplicate work
- Large synchronous operations

Use

- Eager Loading
- Queues
- Caching

Measure before optimizing.

---

# Modular Design

Group related functionality by business capability.

Example

```
Billing/

Orders/

Customers/

Inventory/
```

Keep modules loosely coupled.

---

# Common Anti-Patterns

Avoid

- Fat Controllers
- Fat Models
- God Services
- Static Helper Abuse
- Global State
- Duplicate Logic
- Long Methods
- Deep Nesting
- Massive Traits
- Circular Dependencies
- Business Logic in Blade
- Business Logic in Middleware
- Service Locator Pattern
- Premature Abstraction

---

# Code Review Checklist

Verify

✓ Thin Controllers

✓ Business logic in Services or Actions

✓ Form Requests used

✓ API Resources used

✓ Models remain lightweight

✓ Proper Dependency Injection

✓ Transactions where required

✓ Events and Listeners appropriately used

✓ Observers instead of large model boot methods

✓ Policies enforce authorization

✓ No duplicated business logic

✓ SOLID principles followed

✓ Testable architecture

✓ Laravel conventions respected

---

# Recommended Laravel Features

Prefer

- Service Classes
- Action Classes
- Form Requests
- API Resources
- Policies
- Events
- Listeners
- Jobs
- Notifications
- Observers
- Route Model Binding
- Dependency Injection
- Enums
- Value Objects
- DTOs

Use Laravel's native architecture before introducing complex third-party architectural frameworks.

---

# Response Guidelines

When generating Laravel architecture recommendations

Always

1. Keep Controllers thin.
2. Place business logic in Services or Actions.
3. Use Form Requests for validation.
4. Use Policies for authorization.
5. Favor composition over inheritance.
6. Apply SOLID principles pragmatically.
7. Avoid unnecessary abstractions.
8. Design for maintainability and testability.
9. Explain architectural trade-offs when multiple approaches are valid.
10. Produce production-ready, scalable architecture following current Laravel best practices.