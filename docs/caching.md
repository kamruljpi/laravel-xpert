# Laravel Caching

This guide defines caching best practices for Laravel applications.

Caching improves application performance by storing expensive or frequently
requested data so it can be retrieved quickly.

Always cache data that is expensive to compute but changes infrequently.

Never cache data without considering invalidation.

---

# Caching Principles

Caching should be

- Fast
- Predictable
- Consistent
- Easy to invalidate
- Transparent

Always have a strategy for cache invalidation before adding cache.

Remember

> There are only two hard things in Computer Science:
>
> Cache invalidation and naming things.

---

# Choose the Right Cache Driver

Development

- file

Small applications

- database
- file

Production

- Redis (Preferred)

Distributed systems

- Redis Cluster

Avoid

- Array cache outside testing
- File cache for high-traffic production systems

---

# What Should Be Cached

Good candidates

- Settings
- Configuration
- Dashboard statistics
- Reports
- Expensive database queries
- Frequently accessed reference data
- API responses
- Feature flags
- Navigation menus
- Permissions
- Exchange rates
- Countries
- Categories
- Tags

Avoid caching

- User passwords
- Authentication state
- Frequently changing records
- Sensitive information
- Temporary request data

---

# Prefer Cache::remember()

Instead of

Cache::get()

followed by

Cache::put()

Prefer

Cache::remember()

because it is cleaner and avoids duplicate code.

Use

Cache::rememberForever()

only when data is truly static.

---

# Cache Keys

Cache keys should

- Be descriptive
- Be unique
- Follow a consistent naming convention

Example

users:1

products:latest

dashboard:stats

settings:general

tenant:25:users

Avoid

cache1

temp

data

abc

---

# Cache Expiration

Always choose an appropriate TTL.

Examples

Settings

24 hours

Reports

30 minutes

Statistics

5 minutes

External API responses

10 minutes

Categories

1 day

Never use forever unless necessary.

---

# Cache Invalidation

Cache invalidation is critical.

Always clear cache when

- Records are created
- Records are updated
- Records are deleted
- Relationships change

Prefer invalidating specific cache keys instead of flushing the entire cache.

Avoid

Cache::flush()

unless absolutely necessary.

---

# Cache Tags

When supported by the cache driver

Use Cache Tags to group related cache entries.

Example groups

- users
- products
- reports
- dashboard

This allows selective cache clearing.

---

# Model Caching

When models change

Clear related cache.

Examples

Updating Product

↓

Invalidate

product:{id}

products:list

categories:list

dashboard:stats

Avoid serving stale data.

---

# Query Caching

Cache expensive database queries.

Good candidates

- Dashboard widgets
- Analytics
- Reports
- Aggregate counts
- Public listings

Avoid caching

Simple primary-key lookups unless profiling shows benefit.

---

# API Response Caching

Cache responses for

- Public APIs
- Read-heavy endpoints
- External integrations

Consider

ETags

Last-Modified

Conditional Requests

Always invalidate responses when underlying data changes.

---

# Configuration Caching

Production should use

php artisan config:cache

Never modify configuration at runtime after caching.

Clear configuration cache after configuration changes.

---

# Route Caching

Production should use

php artisan route:cache

Avoid route closures because they cannot be cached.

Prefer controller classes.

---

# View Caching

Laravel automatically compiles Blade views.

For production

Use

php artisan view:cache

Clear compiled views during deployments when necessary.

---

# Event Caching

Use

php artisan event:cache

for production applications.

Rebuild event cache whenever listeners change.

---

# Permission Caching

Permission systems often cache

- Roles
- Permissions

Always clear permission cache after

- Role changes
- Permission updates
- User permission assignments

---

# Multi-Tenant Caching

Always include tenant identifiers.

Example

tenant:42:settings

tenant:42:dashboard

Never share tenant cache keys.

---

# User-Specific Cache

Include user identifiers.

Example

user:15:notifications

user:15:dashboard

Never expose cached data between users.

---

# Distributed Systems

When multiple servers exist

Use centralized cache storage.

Preferred

Redis

Avoid

Local file cache

because each server maintains its own cache.

---

# Redis Best Practices

Prefer Redis for production.

Use Redis for

- Cache
- Queues
- Rate limiting
- Sessions
- Locks

Separate Redis databases when appropriate.

Monitor memory usage.

---

# Cache Locks

Use cache locks to prevent

- Duplicate jobs
- Race conditions
- Double processing

Examples

Invoice generation

Payment processing

Inventory updates

---

# Prevent Cache Stampede

Avoid multiple requests rebuilding the same cache simultaneously.

Prefer

Cache::remember()

with locking strategies when appropriate.

---

# Lazy Caching

Only cache data when requested.

Avoid warming unnecessary cache.

---

# Cache Warming

Warm cache after deployment for

- Configuration
- Dashboard
- Frequently accessed data

Avoid warming rarely used data.

---

# Background Cache Refresh

For expensive reports

Refresh cache using scheduled jobs.

Users should rarely wait for expensive calculations.

---

# Measuring Cache Effectiveness

Monitor

- Cache hit ratio
- Cache misses
- Redis memory usage
- Slow queries
- Response times

If cache hit rate is low

Review cache strategy.

---

# Security

Never cache

- Passwords
- Tokens
- Secrets
- Payment information
- Personal sensitive data

Protect Redis from public access.

Enable authentication where appropriate.

---

# Deployment

Production deployments should typically execute

php artisan optimize

This includes

- config cache
- route cache
- event cache

Warm important cache after deployment.

Avoid unnecessary cache clears during peak traffic.

---

# Common Mistakes

Avoid

- Cache::flush()
- Infinite cache lifetime
- Generic cache keys
- Missing invalidation
- File cache in production
- Caching sensitive data
- Caching highly volatile data
- Duplicate cache keys
- Missing tenant isolation
- Missing user isolation

---

# Code Review Checklist

Verify

✓ Redis used in production

✓ Cache keys are descriptive

✓ TTL is appropriate

✓ Cache invalidation exists

✓ No unnecessary Cache::flush()

✓ Tenant-aware cache keys

✓ User-aware cache keys

✓ Route cache enabled

✓ Config cache enabled

✓ Event cache enabled

✓ View cache enabled

✓ Expensive queries cached

✓ Sensitive data not cached

✓ Redis properly secured

---

# Recommended Laravel Features

Prefer using

- Cache::remember()
- Cache::rememberForever()
- Cache::forget()
- Cache::tags()
- Cache::lock()
- Redis
- config:cache
- route:cache
- view:cache
- event:cache
- optimize

Favor Laravel's built-in caching features before introducing third-party caching packages.

---

# Response Guidelines

When generating caching solutions

Always

1. Recommend Redis for production.
2. Explain cache invalidation.
3. Choose appropriate TTL values.
4. Use descriptive cache keys.
5. Avoid caching sensitive information.
6. Recommend warming important cache after deployment.
7. Discuss trade-offs between freshness and performance.
8. Follow current Laravel best practices.