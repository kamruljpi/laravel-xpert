# Laravel Performance Optimization Guide

This guide defines best practices for optimizing Laravel applications.

Performance optimization should improve

- Response Time
- Throughput
- Scalability
- Resource Utilization
- User Experience

Always measure performance before optimizing.

Never optimize based on assumptions.

---

# Performance Principles

Performance optimization should

- Solve measurable bottlenecks
- Improve scalability
- Maintain readability
- Preserve correctness
- Avoid premature optimization

Optimize the biggest bottleneck first.

---

# Performance Workflow

Always follow this order

1. Measure
2. Identify bottleneck
3. Optimize
4. Measure again
5. Verify correctness

Never optimize code that has not been profiled.

---

# Common Bottlenecks

Most Laravel applications are limited by

- Database queries
- Network requests
- External APIs
- File system operations
- Large collections
- Missing cache
- Queue processing
- N+1 queries

Optimize these before micro-optimizations.

---

# Database Performance

Database performance has the greatest impact on most applications.

Review

- Slow queries
- Missing indexes
- Duplicate queries
- Full table scans
- Unnecessary joins

Always inspect query execution plans when necessary.

---

# Prevent N+1 Queries

Always inspect relationships.

Prefer

```php
with()

load()

loadMissing()
```

Example

```php
User::with('orders')->get();
```

Avoid

```php
foreach ($users as $user) {
    $user->orders;
}
```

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

when only a few columns are needed.

---

# Efficient Aggregates

Prefer

```php
count()

exists()

sum()

avg()

max()

min()
```

Avoid loading full collections only to calculate aggregates.

Bad

```php
User::all()->count();
```

Good

```php
User::count();
```

---

# Relationship Counts

Prefer

```php
withCount()

withExists()

withSum()

withAvg()
```

instead of loading related models unnecessarily.

---

# Pagination

Never load large datasets into memory.

Prefer

```php
paginate()

simplePaginate()

cursorPaginate()
```

Use cursor pagination for very large datasets.

---

# Large Dataset Processing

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

for large tables.

---

# Query Optimization

Prefer

- Eloquent
- Query Builder

Avoid raw SQL unless profiling demonstrates a benefit.

Always use parameter binding.

---

# Indexing

Create indexes for

- Foreign Keys
- WHERE clauses
- ORDER BY columns
- JOIN columns

Review unused indexes periodically.

Avoid excessive indexing.

---

# Transactions

Keep transactions

- Short
- Focused

Avoid long-running transactions.

Reduce lock contention.

---

# Caching

Cache

- Expensive queries
- Dashboard data
- Reports
- Settings
- Configuration
- Frequently requested data

Prefer

```php
Cache::remember()
```

Never cache without an invalidation strategy.

---

# Redis

Prefer Redis for

- Cache
- Queues
- Sessions
- Rate Limiting
- Locks

Avoid file cache in production.

---

# Queue Processing

Queue expensive operations

Examples

- Emails
- Notifications
- Imports
- Exports
- AI requests
- PDF generation
- Video processing

Avoid long-running HTTP requests.

---

# Background Jobs

Jobs should

- Be idempotent
- Retry safely
- Have reasonable timeouts

Keep jobs focused.

---

# Lazy Loading

Use lazy loading only when appropriate.

Prefer eager loading for known relationships.

Disable lazy loading during development to detect N+1 issues.

---

# Collections

Prefer Collection pipelines when they improve readability.

Avoid chaining many expensive collection operations on large datasets.

Filter data in SQL before loading into PHP.

---

# API Performance

Optimize

- Payload size
- Database queries
- Serialization
- Resource responses

Use API Resources.

Avoid returning unnecessary fields.

---

# JSON Resources

Return only required attributes.

Avoid serializing large object graphs.

---

# Route Optimization

Production should use

```bash
php artisan route:cache
```

Avoid route closures.

Prefer controller classes.

---

# Configuration Optimization

Production should use

```bash
php artisan config:cache
```

Do not call

```php
env()
```

outside configuration files.

---

# Event Optimization

Production should use

```bash
php artisan event:cache
```

Avoid unnecessary event listeners.

---

# Composer Optimization

Production deployments should use

```bash
composer install --no-dev --prefer-dist --optimize-autoloader
```

Enable optimized autoloading.

---

# OPcache

Enable PHP OPcache in production.

Recommended

- Memory allocation appropriate for project size
- Timestamp validation configured for deployment strategy

OPcache significantly improves PHP execution speed.

---

# PHP Version

Use the latest supported PHP version.

Newer PHP releases often provide measurable performance improvements.

---

# Blade Optimization

Keep Blade templates simple.

Avoid

- Complex loops
- Database queries
- Business logic

Use Components when appropriate.

---

# File Storage

Avoid repeated filesystem access.

Generate URLs once when possible.

Cache metadata for frequently accessed files.

---

# External APIs

Reduce API latency by

- Caching responses
- Using queues
- Applying timeouts
- Implementing retries
- Using circuit breakers when appropriate

Never block user requests unnecessarily.

---

# Image Optimization

Optimize

- Image size
- Compression
- Formats

Prefer

- WebP
- AVIF (when supported)

Serve responsive images.

---

# Logging

Avoid excessive logging in high-frequency code paths.

Log only meaningful events.

Never log inside tight loops unless diagnosing an issue.

---

# Memory Optimization

Avoid

- Loading entire tables
- Large arrays
- Duplicate collections

Prefer

```php
cursor()

lazy()

chunk()
```

Monitor memory usage during imports and exports.

---

# Frontend Assets

Minify

- CSS
- JavaScript

Enable compression.

Use CDN when appropriate.

Version assets to support browser caching.

---

# HTTP Performance

Enable

- Gzip or Brotli compression
- Browser caching
- Keep-Alive
- HTTP/2 or HTTP/3

Use HTTPS exclusively.

---

# Monitoring

Continuously monitor

- Response time
- Slow queries
- Queue latency
- Memory usage
- CPU usage
- Cache hit ratio
- Error rate

Performance optimization is an ongoing process.

---

# Useful Laravel Tools

Prefer

- Laravel Telescope
- Laravel Pulse
- Laravel Horizon
- Laravel Debugbar (development only)
- DB::listen()

Use profiling tools before making optimizations.

---

# Common Performance Mistakes

Avoid

- N+1 queries
- Missing indexes
- Model::all() on large tables
- Cache::flush()
- Repeated database queries
- Repeated API requests
- Blocking HTTP requests
- Missing eager loading
- Returning unnecessary API data
- Performing work inside Blade templates
- Business logic inside accessors
- Long-running synchronous tasks

---

# Code Review Checklist

Verify

✓ No N+1 queries

✓ Proper eager loading

✓ Only required columns selected

✓ Efficient aggregate queries

✓ Appropriate indexes exist

✓ Pagination used

✓ Chunking for large datasets

✓ Redis used in production

✓ Expensive tasks queued

✓ Cache invalidation exists

✓ Route cache enabled

✓ Config cache enabled

✓ OPcache enabled

✓ External API calls optimized

✓ No unnecessary filesystem access

---

# Performance Scorecard

Evaluate

Database

★★★★★

Caching

★★★★★

Queues

★★★★★

Memory Usage

★★★★★

API Efficiency

★★★★★

Response Time

★★★★★

Scalability

★★★★★

Maintainability

★★★★★

---

# Response Guidelines

When generating performance recommendations

Always

1. Measure before optimizing.
2. Identify the actual bottleneck.
3. Explain why the optimization helps.
4. Prefer Laravel-native performance features.
5. Recommend Redis for production workloads.
6. Avoid premature optimization.
7. Balance readability with performance.
8. Produce scalable, production-ready solutions.
9. Mention trade-offs when an optimization increases complexity.
10. Follow current Laravel and PHP performance best practices.