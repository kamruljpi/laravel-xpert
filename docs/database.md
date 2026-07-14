# Laravel Database Best Practices

This guide defines database design, querying, migrations, indexing, and data integrity standards for Laravel applications.

A well-designed database should be

- Reliable
- Performant
- Consistent
- Scalable
- Maintainable
- Secure

Always prioritize data integrity over convenience.

---

# Database Principles

Design databases that

- Minimize duplication
- Enforce relationships
- Maintain consistency
- Scale efficiently
- Support future requirements

Prefer normalization first.

Denormalize only when performance measurements justify it.

---

# Supported Databases

Prefer

- PostgreSQL (Recommended)
- MySQL
- MariaDB
- SQLite (Development & Testing)

Choose the database engine based on project requirements rather than familiarity.

---

# Table Naming

Use

Plural

Examples

```
users
orders
products
subscriptions
```

Avoid

```
User
tbl_users
user_table
```

Use lowercase with underscores.

---

# Primary Keys

Prefer

```
id
```

using

```
unsignedBigInteger
```

or

```
UUID
```

or

```
ULID
```

Choose UUID or ULID for distributed systems when appropriate.

Avoid custom primary key naming unless required.

---

# Foreign Keys

Always enforce foreign key constraints.

Example

```
user_id
order_id
category_id
```

Avoid orphan records.

Use

- cascadeOnDelete()
- restrictOnDelete()
- nullOnDelete()

based on business requirements.

---

# Column Naming

Use descriptive names.

Good

```
first_name
published_at
is_active
created_by
```

Avoid

```
flag
data
value
temp
```

---

# Data Types

Choose the smallest appropriate data type.

Examples

```
boolean
integer
bigInteger
decimal
json
text
date
timestamp
uuid
```

Avoid storing numbers inside strings.

Use

```
decimal
```

for financial values.

Never use floating-point types for money.

---

# Timestamps

Prefer

```
$table->timestamps();
```

Use

```
softDeletes()
```

only when recovery is a business requirement.

---

# Migrations

Every schema change must use migrations.

Migrations should be

- Reversible
- Small
- Focused

One migration should solve one problem.

Never modify old migrations after they have been executed in production.

---

# Migration Naming

Use descriptive names.

Examples

```
create_orders_table

add_status_to_orders_table

remove_expired_column_from_users_table
```

---

# Rollbacks

Every migration should support rollback.

Verify

```
down()
```

works correctly.

---

# Seeders

Use seeders for

- Development
- Testing
- Demo data

Avoid production-only business data inside seeders.

---

# Factories

Use factories for

- Tests
- Local development
- Sample data

Avoid manually creating repetitive test data.

---

# Relationships

Prefer Eloquent relationships.

Examples

- belongsTo
- hasOne
- hasMany
- belongsToMany
- morphTo
- morphMany

Avoid manual joins when relationships improve readability.

---

# Pivot Tables

Pivot tables should use

Singular names in alphabetical order.

Example

```
role_user
product_tag
```

Store only relationship-specific data inside pivot tables.

---

# Indexes

Always add indexes for

- Foreign Keys
- Frequently filtered columns
- Frequently sorted columns
- Frequently joined columns

Examples

```
email
status
created_at
tenant_id
```

Avoid unnecessary indexes.

Every index has a write cost.

---

# Composite Indexes

Use composite indexes for queries filtering multiple columns.

Example

```
tenant_id
status
created_at
```

Design indexes around actual query patterns.

---

# Unique Constraints

Use unique indexes instead of manual duplicate checks.

Examples

```
email

username

service_number
```

Let the database enforce uniqueness.

---

# Transactions

Use transactions for operations affecting multiple tables.

Examples

- Payments
- Orders
- Inventory
- Billing

Never leave related data partially updated.

---

# Locking

Use row locking when preventing race conditions.

Examples

```
lockForUpdate()
```

Use only when necessary.

Avoid long-running transactions.

---

# Query Design

Prefer

- Eloquent
- Query Builder

Avoid raw SQL unless necessary.

When using raw SQL

Always use parameter binding.

Never concatenate user input.

---

# Eager Loading

Always inspect for N+1 queries.

Prefer

```
with()

load()

loadMissing()
```

Avoid repeatedly loading relationships inside loops.

---

# Pagination

Prefer pagination over loading large datasets.

Use

```
paginate()

simplePaginate()

cursorPaginate()
```

Choose the pagination strategy based on dataset size.

---

# Large Datasets

For processing many records

Prefer

```
chunk()

chunkById()

cursor()

lazy()
```

Avoid

```
Model::all()
```

on large tables.

---

# JSON Columns

Use JSON columns only when the structure is flexible.

Avoid storing relational data inside JSON.

Index JSON values when supported and frequently queried.

---

# Soft Deletes

Use Soft Deletes only when recovery is required.

Remember

Soft deleted rows still consume storage and affect query performance.

---

# Multi-Tenant Databases

Every tenant-aware table should include

```
tenant_id
```

Always filter by tenant.

Never expose another tenant's data.

---

# Audit Columns

Consider

```
created_by

updated_by

deleted_by
```

when business requirements require auditing.

---

# Monetary Values

Always use

```
decimal
```

Example

```
decimal(12,2)
```

Never use

```
float

double
```

for money.

---

# Date & Time

Store all timestamps in UTC.

Convert to local time only when displaying data.

Use timezone-aware handling throughout the application.

---

# Constraints

Use database constraints whenever possible.

Examples

- Foreign Keys
- Unique Keys
- Check Constraints
- Default Values

Never rely solely on application validation.

---

# Database Security

Never

- Trust client input
- Expose internal IDs unnecessarily
- Build raw SQL using string concatenation

Always use

Parameterized queries.

Restrict database permissions according to least privilege.

---

# Performance

Review

- Missing indexes
- Slow queries
- Full table scans
- Duplicate queries
- N+1 queries
- Inefficient joins

Use query profiling before optimizing.

---

# Caching

Cache

- Expensive queries
- Reports
- Statistics
- Reference data

Never use caching as a replacement for poor database design.

---

# Archiving

Archive historical data when tables grow significantly.

Examples

- Logs
- Notifications
- Audit records

Avoid keeping unlimited historical data in active tables.

---

# Naming Standards

Tables

Plural

Columns

snake_case

Foreign Keys

```
user_id
```

Indexes

Descriptive names

Constraints

Meaningful names

Keep naming consistent.

---

# Testing

Test

- Migrations
- Rollbacks
- Constraints
- Transactions
- Relationships
- Indexes
- Unique rules

Factories should generate realistic data.

---

# Common Mistakes

Avoid

- Missing foreign keys
- Missing indexes
- Using float for money
- Long transactions
- N+1 queries
- Duplicate indexes
- Nullable columns without reason
- Overusing JSON
- Missing unique constraints
- Loading entire tables
- Raw SQL with user input
- Business logic inside migrations

---

# Code Review Checklist

Verify

✓ Foreign keys exist

✓ Proper indexes exist

✓ Composite indexes where appropriate

✓ Transactions protect critical operations

✓ Eager loading used

✓ No N+1 queries

✓ Decimal used for money

✓ UTC timestamps

✓ Unique constraints

✓ Query performance reviewed

✓ Migrations reversible

✓ Rollbacks tested

✓ Tenant isolation maintained

✓ Soft Deletes justified

✓ Database constraints enforce integrity

---

# Recommended Laravel Features

Prefer

- Migrations
- Seeders
- Factories
- Eloquent Relationships
- Query Builder
- Transactions
- Route Model Binding
- Eager Loading
- Pagination
- Chunking
- Cursor Pagination
- Lazy Collections

Use Laravel's database features before introducing unnecessary third-party abstractions.

---

# Response Guidelines

When generating database-related code

Always

1. Design normalized schemas by default.
2. Add appropriate foreign keys and indexes.
3. Use transactions for multi-step operations.
4. Prevent N+1 queries with eager loading.
5. Choose the correct column data types.
6. Explain performance implications.
7. Consider scalability and tenant isolation.
8. Preserve data integrity through constraints.
9. Produce production-ready migrations and queries.
10. Follow current Laravel and database best practices.