# Modern PHP Standards

This guide defines modern PHP coding standards and best practices for Laravel and general PHP applications.

Target modern PHP (8.2+) whenever the project allows, while remaining compatible with the project's supported PHP version.

The goal is to produce code that is

- Readable
- Predictable
- Type-safe
- Maintainable
- Testable
- Secure
- Performant

Favor modern language features over legacy patterns.

---

# General Principles

Follow

- PSR-1
- PSR-12
- PSR-4
- SOLID
- DRY
- KISS
- YAGNI

Write code for humans first.

Prefer explicit code over implicit behavior.

---

# Strict Types

Enable strict typing for new PHP files whenever practical.

```php
declare(strict_types=1);
```

Benefits

- Fewer runtime bugs
- Better static analysis
- Safer refactoring

Be consistent throughout the project.

---

# Type Declarations

Always use

- Parameter types
- Return types
- Property types

Good

```php
public function find(int $id): User
```

Avoid

```php
public function find($id)
```

Use nullable types only when null is a valid business value.

---

# Constructor Property Promotion

Prefer constructor property promotion.

Good

```php
public function __construct(
    private UserRepository $users,
    private MailService $mail
) {}
```

Avoid unnecessary property declarations.

---

# Readonly Properties

Use readonly properties for immutable dependencies.

Example

```php
public function __construct(
    private readonly UserRepository $repository
) {}
```

Prefer immutability where possible.

---

# Readonly Classes

Use readonly classes for immutable value objects.

Example

```php
readonly class Money
{
    public function __construct(
        public int $amount,
        public string $currency
    ) {}
}
```

Do not use readonly when object state must change.

---

# Enums

Prefer Enums instead of

- Magic strings
- Magic numbers
- Constant collections

Good

```php
enum OrderStatus: string
{
    case Pending = 'pending';
    case Paid = 'paid';
    case Cancelled = 'cancelled';
}
```

Avoid

```php
$status = 'pending';
```

---

# Match Expressions

Prefer match over long switch statements.

Good

```php
return match ($status) {
    OrderStatus::Pending => 'Pending',
    OrderStatus::Paid => 'Paid',
    default => 'Unknown',
};
```

Avoid complex nested switch statements.

---

# Named Arguments

Use named arguments when they improve readability.

Example

```php
setcookie(
    name: 'token',
    value: $token,
    secure: true,
    httponly: true
);
```

Avoid named arguments when they add unnecessary verbosity.

---

# Union Types

Use union types when multiple types are valid.

Example

```php
public function find(int|string $id): User
```

Avoid mixed whenever possible.

---

# Intersection Types

Use intersection types only when genuinely required.

Favor simplicity.

---

# Nullsafe Operator

Prefer

```php
$user?->profile?->address
```

instead of deeply nested null checks.

---

# Null Coalescing

Prefer

```php
$name = $user->name ?? 'Guest';
```

instead of verbose conditionals.

---

# Short Closures

Prefer arrow functions for simple callbacks.

Good

```php
fn ($user) => $user->email
```

Avoid using arrow functions for complex logic.

---

# Value Objects

Prefer Value Objects for domain concepts.

Examples

- Money
- Email
- PhoneNumber
- Address
- Currency

Avoid passing loosely related primitive values everywhere.

---

# Data Transfer Objects (DTOs)

Use DTOs for transferring structured data between layers.

Avoid passing large associative arrays.

Example

```
CreateUserData
```

instead of

```
array
```

---

# Exceptions

Use Exceptions for exceptional situations.

Create custom exceptions for business rules.

Examples

- PaymentFailedException
- UserNotFoundException
- InvalidCouponException

Avoid

```php
return false;
```

for failures.

---

# Error Handling

Catch only exceptions you can handle.

Avoid

```php
catch (Exception $e) {}
```

Never swallow exceptions silently.

Always log unexpected failures.

---

# Attributes

Prefer PHP Attributes over annotations when supported.

Example

```php
#[Deprecated]
```

Use framework-native attributes where appropriate.

---

# Traits

Traits should contain reusable behavior.

Avoid

- Large Traits
- Business logic shared across unrelated classes

Do not use Traits to avoid proper abstraction.

---

# Interfaces

Program against interfaces.

Example

```php
PaymentGateway
```

instead of depending directly on

```php
StripeGateway
```

Use interfaces when multiple implementations are expected.

---

# Dependency Injection

Always prefer constructor injection.

Avoid

```php
new Service();
```

inside business code.

Avoid Service Locator patterns.

---

# Static Methods

Use static methods only for

- Pure utility functions
- Named constructors
- Factory methods

Avoid static business logic.

---

# Magic Methods

Avoid unnecessary use of

- __get()
- __set()
- __call()
- __callStatic()

Use them only when justified.

---

# Arrays

Prefer typed objects over associative arrays for complex data.

Use arrays for

- Lists
- Simple configurations

Avoid deeply nested arrays.

---

# Strings

Avoid magic strings.

Prefer

Enums

Constants

Value Objects

Configuration

---

# Constants

Prefer class constants or enums.

Example

```php
User::DEFAULT_ROLE
```

instead of

```php
'customer'
```

---

# Immutability

Favor immutable objects.

Avoid mutating shared state whenever practical.

---

# Loops

Prefer foreach over manual index loops.

Prefer Collection pipelines when using Laravel and readability improves.

Avoid deeply nested loops.

---

# Functions

Functions should

- Have one responsibility
- Be small
- Be predictable

Avoid functions longer than necessary.

---

# Methods

Methods should

- Be descriptive
- Return one type
- Avoid hidden side effects

Prefer early returns.

---

# Classes

Each class should have one responsibility.

Avoid

- God Classes
- Utility Classes containing unrelated methods

---

# Composition Over Inheritance

Prefer composition whenever practical.

Use inheritance only for genuine "is-a" relationships.

---

# Visibility

Prefer

private

then

protected

Use

public

only when required.

Expose the smallest API possible.

---

# Documentation

Use PHPDoc when

- Generics are needed
- Complex behavior requires explanation
- Public APIs benefit from documentation

Avoid redundant comments.

---

# Performance

Avoid premature optimization.

Measure before optimizing.

Focus on

- Algorithm complexity
- Memory usage
- Database queries
- I/O operations

---

# Security

Never

- Execute untrusted code
- Trust user input
- Expose secrets
- Use insecure random generators

Prefer

```php
random_bytes()
```

or

```php
random_int()
```

for cryptographic randomness.

---

# Date and Time

Prefer immutable dates.

Use

```php
DateTimeImmutable
```

or Laravel's immutable Carbon when appropriate.

Avoid mutable date objects unless required.

---

# File Handling

Always

- Validate paths
- Handle exceptions
- Close resources

Never trust uploaded filenames.

---

# JSON

Always validate JSON decoding.

Use

```php
JSON_THROW_ON_ERROR
```

when appropriate.

Avoid ignoring JSON parsing errors.

---

# Static Analysis

Code should pass

- PHPStan
- Psalm (if used)

Aim for the highest practical analysis level.

Fix issues rather than suppressing them.

---

# Formatting

Follow

- PSR-12
- Consistent indentation
- Consistent spacing
- One class per file
- One responsibility per file

Never mix formatting styles.

---

# Common Anti-Patterns

Avoid

- Mixed types everywhere
- Magic numbers
- Magic strings
- Long methods
- God classes
- Hidden side effects
- Static state
- Global variables
- Silent failures
- Duplicate logic
- Deep nesting
- Primitive obsession

---

# Modern PHP Features to Prefer

Prefer

- Strict Types
- Constructor Property Promotion
- Readonly Properties
- Readonly Classes
- Enums
- Match Expressions
- Attributes
- Named Arguments
- Union Types
- Nullsafe Operator
- Value Objects
- DTOs

Adopt new language features when they improve clarity and maintainability.

---

# Code Review Checklist

Verify

✓ Strict types enabled where appropriate

✓ Type declarations used

✓ Return types declared

✓ Modern PHP features used appropriately

✓ Enums instead of magic values

✓ Readonly where applicable

✓ Dependency Injection used

✓ Custom exceptions created

✓ No silent exception handling

✓ No unnecessary static methods

✓ No global state

✓ Clear naming

✓ Small focused methods

✓ SOLID principles followed

✓ No deprecated language features

---

# Response Guidelines

When generating PHP code

Always

1. Use modern PHP syntax appropriate for the project's version.
2. Prefer explicit typing.
3. Use constructor dependency injection.
4. Favor immutability where practical.
5. Use Enums instead of magic values.
6. Apply SOLID principles.
7. Avoid legacy PHP patterns.
8. Consider performance and memory usage.
9. Produce production-ready, maintainable code.
10. Explain trade-offs when multiple valid approaches exist.