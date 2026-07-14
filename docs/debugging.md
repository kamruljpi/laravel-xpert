# Laravel Debugging Guide

This guide defines best practices for debugging Laravel applications in development, staging, and production environments.

The goal of debugging is to identify the root cause of problems safely, efficiently, and without introducing new issues.

Always investigate the cause before applying a fix.

---

# Debugging Principles

Debugging should be

- Systematic
- Reproducible
- Evidence-based
- Safe
- Minimal

Never guess.

Collect evidence before making changes.

Always reproduce the issue whenever possible.

---

# Debugging Workflow

Follow this order

1. Reproduce the issue
2. Read the error carefully
3. Review logs
4. Verify recent code changes
5. Isolate the failing component
6. Confirm the root cause
7. Apply the smallest correct fix
8. Test the fix
9. Add regression tests if applicable

Never skip directly to rewriting code.

---

# Environment

Development

```
APP_ENV=local
APP_DEBUG=true
```

Production

```
APP_ENV=production
APP_DEBUG=false
```

Never enable

```
APP_DEBUG=true
```

in production.

---

# Read the Error Message

Always inspect

- Exception type
- Error message
- Stack trace
- File
- Line number

Start debugging from the first application frame in the stack trace.

Avoid focusing only on the last line.

---

# Logs

Primary log

```
storage/logs/laravel.log
```

Review

- Exceptions
- SQL errors
- Queue failures
- Authentication failures
- API errors

Use contextual logging.

Good

```php
Log::error('Payment failed.', [
    'order_id' => $order->id,
    'user_id' => $user->id,
]);
```

Avoid

```php
Log::info($request->all());
```

when sensitive information is present.

Never log

- Passwords
- Tokens
- API keys
- Secrets

---

# Dumping Data

Use

```php
dump()
```

during development.

Use

```php
dd()
```

only temporarily.

Remove all debugging statements before committing.

Avoid leaving

```php
dd()

dump()

die()

exit()

var_dump()

print_r()
```

inside production code.

---

# Laravel Telescope

Prefer Laravel Telescope for local debugging.

Useful for

- Requests
- Exceptions
- Database queries
- Jobs
- Events
- Notifications
- Cache
- Logs
- Mail

Do not expose Telescope publicly in production.

---

# Laravel Pulse

Use Laravel Pulse to monitor

- Performance
- Slow requests
- Queue activity
- Application health

Prefer Pulse for long-term monitoring rather than temporary debugging.

---

# Ray (Optional)

When available

Use Ray for

- Variable inspection
- Collections
- Queries
- Models
- Timing

Avoid making Ray a project dependency.

---

# Database Debugging

Inspect

- SQL queries
- Bindings
- Query execution time
- Transactions
- Deadlocks

Use

```php
DB::listen()
```

to inspect executed queries.

Always investigate

- Missing indexes
- N+1 queries
- Full table scans

before optimizing.

---

# Eloquent Debugging

Verify

- Relationships
- Scopes
- Attribute casts
- Accessors
- Mutators

Watch for

- N+1 queries
- Missing eager loading
- Duplicate queries

---

# API Debugging

Verify

- Request payload
- Validation
- Authentication
- Authorization
- Headers
- Response status
- JSON structure

Inspect

- HTTP status codes
- Response body
- Exceptions

---

# Validation Debugging

Check

- Form Requests
- Validation rules
- Custom Rules
- Authorization

Confirm validation executes before controller logic.

---

# Authentication Debugging

Verify

- Guards
- Middleware
- Sessions
- Sanctum
- Passport
- Tokens

Confirm

Authenticated user

matches

Expected user.

---

# Authorization Debugging

Verify

- Policies
- Gates
- Middleware
- Ownership checks

Determine whether failure is

401

or

403

---

# Queue Debugging

Inspect

```
failed_jobs
```

Review

- Exceptions
- Retry count
- Timeout
- Serialization

Verify workers are running.

Examples

```
php artisan queue:work

php artisan queue:listen
```

Restart workers after deployments.

---

# Horizon

When using Horizon

Verify

- Workers
- Failed Jobs
- Throughput
- Queues
- Memory usage

Restart Horizon after deployments.

---

# Cache Debugging

Inspect

- Cache driver
- Cache key
- TTL
- Cache invalidation

Verify stale cache is not causing the issue.

Avoid

```
Cache::flush()
```

unless absolutely necessary.

---

# Session Debugging

Verify

- Session driver
- Cookie configuration
- Secure cookies
- SameSite
- Session lifetime

Confirm session persistence across requests.

---

# File Storage Debugging

Verify

- File exists
- Permissions
- Storage disk
- Symbolic link

Check

```
php artisan storage:link
```

when public files are inaccessible.

---

# Configuration Debugging

Verify configuration values.

Remember

Configuration may be cached.

Refresh when necessary.

```
php artisan config:clear

php artisan config:cache
```

---

# Route Debugging

Verify

- Route exists
- HTTP method
- Middleware
- Parameters
- Route model binding

Useful command

```
php artisan route:list
```

---

# Event Debugging

Verify

- Event dispatched
- Listener registered
- Event cache refreshed

Useful command

```
php artisan event:list
```

---

# Mail Debugging

Verify

- Mail configuration
- Queue
- SMTP credentials

Prefer Mailpit during development.

---

# Scheduler Debugging

Verify

```
php artisan schedule:list
```

Confirm

Cron

is executing every minute.

---

# Performance Debugging

Measure

- Response time
- Database queries
- Cache usage
- Queue delays
- Memory usage

Never optimize without profiling.

---

# Memory Issues

Watch for

- Large collections
- Infinite loops
- Recursive calls
- Memory leaks

Prefer

```
chunk()

cursor()

lazy()
```

for large datasets.

---

# Infinite Loops

Inspect

- Recursive relationships
- Events triggering themselves
- Observer loops

Confirm exit conditions exist.

---

# Third-Party Packages

Disable packages temporarily to isolate issues.

Verify

- Compatibility
- Configuration
- Service Providers

Prefer official Laravel features whenever practical.

---

# Production Debugging

Prefer

- Logs
- Monitoring
- Error tracking
- Metrics

Avoid

- dd()
- dump()
- Debug Bar
- APP_DEBUG=true

Gather evidence before modifying production systems.

---

# Common Artisan Commands

Useful commands

```bash
php artisan optimize:clear

php artisan cache:clear

php artisan config:clear

php artisan route:clear

php artisan view:clear

php artisan event:clear

php artisan queue:restart

php artisan route:list

php artisan event:list

php artisan about
```

Run only the commands necessary to diagnose or resolve the issue.

---

# Common Debugging Mistakes

Avoid

- Guessing
- Ignoring logs
- Debugging in production with APP_DEBUG
- Clearing all caches unnecessarily
- Leaving dd() in committed code
- Ignoring stack traces
- Blaming the framework without evidence
- Changing multiple things at once
- Skipping regression tests

---

# Code Review Checklist

Verify

✓ APP_DEBUG disabled in production

✓ No debug statements committed

✓ Sensitive data not logged

✓ Contextual logging used

✓ Queue workers monitored

✓ Slow queries investigated

✓ Cache behavior verified

✓ Route configuration correct

✓ Configuration cache understood

✓ Regression tests added when appropriate

---

# Recommended Laravel Tools

Prefer

- Laravel Telescope
- Laravel Pulse
- Laravel Pail
- Laravel Horizon
- Laravel Log
- DB::listen()
- php artisan about
- php artisan route:list
- php artisan event:list

Use third-party debugging tools only when Laravel's built-in tooling is insufficient.

---

# Response Guidelines

When helping debug Laravel applications

Always

1. Ask for the complete error message if unavailable.
2. Identify the most likely root cause before suggesting fixes.
3. Explain why the issue occurs.
4. Recommend the smallest safe change.
5. Consider configuration, cache, queues, and environment differences.
6. Suggest commands only when relevant.
7. Recommend regression tests after fixing the issue.
8. Follow current Laravel and PHP best practices.