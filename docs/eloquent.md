# Laravel Eloquent Best Practices

This guide defines best practices for using Laravel Eloquent ORM.

Eloquent should make your code

- Readable
- Maintainable
- Expressive
- Performant
- Secure

Prefer Eloquent over raw SQL whenever it provides a clear and efficient solution.

Always optimize queries based on measurement rather than assumptions.

---

# General Principles

Prefer

- Eloquent Relationships
- Query Scopes
- Accessors
- Mutators
- Attribute Casting
- Collections

Avoid treating Eloquent models as large service classes.

Models should represent data and domain relationships.

---

# Model Responsibilities

A model should

- Define relationships
- Define scopes
- Define casts
- Define accessors
- Define mutators
- Define reusable query helpers

Avoid placing

- Business workflows
- API integrations
- Email sending
- File uploads
- Complex calculations

inside models.

---

# Model Naming

Use singular model names.

Good

```
User

Order

Invoice

Product
```

Avoid

```
Users

Orders
```

---

# Table Naming

Use plural snake_case.

Examples

```
users

order_items

blog_posts
```

Avoid custom table names unless necessary.

---

# Primary Keys

Prefer

```
id
```

Use

UUID

or

ULID

when distributed identifiers are required.

Avoid custom primary key names without a strong reason.

---

# Mass Assignment

Always define

```
fillable
```

or

```
guarded
```

Never disable mass assignment globally.

Avoid

```php
Model::unguard();
```

---

# Relationships

Always define proper relationships.

Examples

```php
belongsTo()

hasOne()

hasMany()

belongsToMany()

hasManyThrough()

morphTo()

morphMany()
```

Prefer relationships over manually joining related data.

---

# Relationship Naming

Relationship methods should describe the relationship.

Good

```php
orders()

customer()

comments()
```

Avoid

```php
getOrders()

loadComments()
```

Relationships should not start with verbs.

---

# Eager Loading

Always inspect for N+1 queries.

Prefer

```php
with()

load()

loadMissing()
```

Example

```php
User::with('roles')->get();
```

Avoid

```php
foreach ($users as $user) {
    $user->roles;
}
```

---

# Lazy Loading

Disable lazy loading in development when practical.

Detect N+1 issues early.

Use lazy loading only when appropriate.

---

# Query Scopes

Extract reusable query conditions into scopes.

Good

```php
scopeActive()

scopePublished()

scopeVerified()
```

Avoid duplicating query logic.

---

# Global Scopes

Use Global Scopes only when every query requires the constraint.

Examples

- Multi-tenancy
- Soft Deletes
- Visibility

Avoid unnecessary global scopes.

---

# Accessors

Use accessors for computed attributes.

Examples

- Full Name
- Formatted Price
- Display Status

Avoid expensive database queries inside accessors.

---

# Mutators

Use mutators for

- Normalization
- Formatting
- Data preparation

Examples

- Trim input
- Normalize emails
- Format phone numbers

Avoid business logic inside mutators.

---

# Attribute Casting

Use casts for

- boolean
- array
- collection
- datetime
- immutable_datetime
- decimal
- encrypted

Prefer native casts over manual conversions.

---

# Appended Attributes

Append only attributes that are frequently needed.

Avoid appending expensive computed values.

---

# Hidden Attributes

Hide sensitive fields.

Examples

```
password

remember_token

api_token
```

Never expose sensitive attributes.

---

# Query Builder

Prefer

Eloquent

before

Raw SQL

Use Query Builder when

- Aggregate queries
- Complex joins
- Performance-critical reports

justify it.

---

# Select Only Required Columns

Prefer

```php
User::select('id', 'name')->get();
```

Avoid

```php
User::all();
```

when unnecessary.

---

# Pagination

Prefer

```php
paginate()

simplePaginate()

cursorPaginate()
```

Avoid loading large datasets into memory.

---

# Large Datasets

Use

```php
chunk()

chunkById()

cursor()

lazy()
```

Avoid

```php
Model::all()
```

on large tables.

---

# Aggregates

Prefer

```php
count()

exists()

sum()

avg()

max()

min()
```

instead of retrieving full collections.

Good

```php
User::count();
```

Avoid

```php
User::all()->count();
```

---

# Existence Checks

Prefer

```php
exists()
```

instead of

```php
count() > 0
```

Example

```php
User::whereEmail($email)->exists();
```

---

# Relationship Counts

Prefer

```php
withCount()
```

instead of loading relationships solely for counting.

Example

```php
User::withCount('orders');
```

---

# Transactions

Wrap multi-step database operations in transactions.

Examples

- Payments
- Orders
- Billing
- Inventory

Avoid partial updates.

---

# Model Events

Use model events for

- Auditing
- Logging
- Cache invalidation

Avoid complex business workflows inside model events.

---

# Observers

Prefer Observers over bloated model boot methods.

Examples

- UserObserver
- OrderObserver
- ProductObserver

Keep observers focused.

---

# Soft Deletes

Use Soft Deletes only when recovery is required.

Remember

Soft deleted records still exist in the database.

Avoid unnecessary Soft Deletes.

---

# Multi-Tenant Applications

Every query should respect tenant boundaries.

Prefer

Global Scopes

or

Repository filtering

Never expose another tenant's data.

---

# Caching

Cache expensive Eloquent queries.

Prefer

```php
Cache::remember()
```

Do not cache rapidly changing data without an invalidation strategy.

---

# Performance

Inspect

- N+1 queries
- Duplicate queries
- Missing indexes
- Missing eager loading
- Unnecessary relationships

Measure performance before optimizing.

---

# Security

Never trust user input.

Always

- Validate
- Authorize
- Use parameterized queries

Avoid concatenating SQL strings.

---

# Testing

Test

- Relationships
- Scopes
- Accessors
- Mutators
- Casts
- Soft Deletes
- Observers
- Events

Factories should generate realistic data.

---

# Common Mistakes

Avoid

- Fat Models
- N+1 Queries
- Model::all() on large tables
- Missing eager loading
- Business logic inside models
- Expensive accessors
- Missing transactions
- Raw SQL without bindings
- Missing fillable configuration
- Returning entire models in APIs

---

# Code Review Checklist

Verify

✓ Relationships correctly defined

✓ Eager loading used

✓ No N+1 queries

✓ Query scopes extracted

✓ Fillable configured

✓ Sensitive fields hidden

✓ Proper attribute casts

✓ Transactions used where required

✓ Accessors lightweight

✓ Mutators focused

✓ Observers preferred over boot clutter

✓ Pagination used

✓ Efficient aggregate queries

✓ No unnecessary Model::all()

---

# Recommended Laravel Features

Prefer

- Relationships
- Query Scopes
- Local Scopes
- Global Scopes
- Attribute Casting
- Accessors
- Mutators
- Observers
- Model Events
- withCount()
- withExists()
- withSum()
- chunk()
- cursor()
- lazy()
- paginate()

Use Eloquent's expressive API before writing custom SQL.

---

# Response Guidelines

When generating Eloquent code

Always

1. Prefer expressive Eloquent relationships.
2. Prevent N+1 queries through eager loading.
3. Select only the required columns.
4. Use query scopes for reusable filters.
5. Recommend transactions for multi-step operations.
6. Explain performance implications.
7. Follow Laravel naming conventions.
8. Produce secure, maintainable, production-ready code.
9. Use Laravel-native features before third-party packages.
10. Balance readability with performance.