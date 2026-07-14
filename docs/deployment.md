# Laravel Deployment Guide

This guide defines best practices for deploying Laravel applications to staging and production environments.

A deployment should be

- Reliable
- Repeatable
- Secure
- Observable
- Recoverable
- Zero or minimal downtime

Every deployment should be automated whenever possible.

---

# Deployment Principles

Every deployment should

- Be reproducible
- Be version controlled
- Be reversible
- Minimize downtime
- Preserve user data

Never deploy directly from a local machine to production without a controlled deployment process.

---

# Deployment Workflow

Recommended deployment order

1. Build application
2. Install dependencies
3. Optimize application
4. Run database migrations
5. Restart services
6. Warm caches
7. Verify application health
8. Monitor logs
9. Roll back if necessary

---

# Environment Configuration

Development

```
APP_ENV=local
APP_DEBUG=true
```

Staging

```
APP_ENV=staging
APP_DEBUG=false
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

# Environment Variables

Store secrets in

```
.env
```

Never commit

- .env
- API keys
- Passwords
- Tokens
- Certificates

Rotate secrets periodically.

---

# Server Requirements

Verify

- PHP version
- Composer version
- Database version
- Redis
- Queue workers
- Scheduler
- Storage permissions
- SSL certificate

Ensure all required PHP extensions are installed.

---

# Build Process

Install dependencies

```bash
composer install --no-dev --prefer-dist --optimize-autoloader
```

If frontend assets exist

```bash
npm ci

npm run build
```

Avoid running development builds in production.

---

# Laravel Optimization

Run

```bash
php artisan optimize
```

This builds

- Config cache
- Route cache
- Event cache
- Compiled services

Warm application caches before accepting production traffic.

---

# Database Migrations

Always use

```bash
php artisan migrate --force
```

Never run interactive migrations during automated deployments.

Migration rules

- Keep migrations small
- Make migrations reversible
- Test migrations before production
- Avoid destructive schema changes during peak traffic

---

# Seeders

Only run production seeders when explicitly required.

Avoid inserting demo or test data into production.

---

# Queue Workers

Restart workers after every deployment.

Example

```bash
php artisan queue:restart
```

Verify all workers reconnect successfully.

---

# Horizon

If using Horizon

Restart Horizon after deployment.

```bash
php artisan horizon:terminate
```

Confirm workers return to a healthy state.

---

# Scheduler

Verify Cron executes

```bash
php artisan schedule:run
```

every minute.

Useful command

```bash
php artisan schedule:list
```

---

# Cache Management

After deployment

Warm caches.

Avoid clearing caches unnecessarily.

Prefer

```bash
php artisan optimize
```

instead of repeatedly running

- cache:clear
- config:clear
- route:clear

Use cache clearing only when diagnosing issues.

---

# Storage

Verify

- storage writable
- bootstrap/cache writable
- symbolic links exist

Create storage link when necessary

```bash
php artisan storage:link
```

---

# File Permissions

Verify correct ownership.

Typical writable directories

- storage/
- bootstrap/cache/

Avoid

```
chmod -R 777
```

Use least privilege.

---

# Maintenance Mode

For deployments requiring downtime

Enable

```bash
php artisan down
```

Disable

```bash
php artisan up
```

Prefer zero-downtime deployment strategies whenever possible.

---

# Zero-Downtime Deployments

Recommended approaches

- Atomic releases
- Symlink switching
- Blue-Green deployments
- Rolling deployments

Avoid replacing files while requests are being served.

---

# Health Checks

Verify after deployment

- Homepage
- Authentication
- API endpoints
- Database connectivity
- Redis connectivity
- Queue processing
- Scheduler
- Storage
- Mail
- Background jobs

Expose a lightweight health endpoint when appropriate.

---

# Monitoring

Monitor

- Application logs
- Queue failures
- Slow requests
- Memory usage
- CPU usage
- Disk usage
- Database performance
- Redis health

Investigate anomalies immediately after deployment.

---

# Logging

Review

```
storage/logs/laravel.log
```

Look for

- Exceptions
- Migration failures
- Queue failures
- Cache issues

Never ignore new production errors after deployment.

---

# Database Backups

Create backups before

- Large migrations
- Schema changes
- Major releases

Regularly verify backup restoration procedures.

A backup is only useful if it can be restored.

---

# Rollback Strategy

Every deployment should have a rollback plan.

Rollback may include

- Previous application release
- Database restoration
- Feature flag disablement

Avoid irreversible schema changes without planning.

---

# Security

Verify

- HTTPS enabled
- Secure cookies
- APP_DEBUG disabled
- Secrets protected
- File permissions correct
- Firewall configured

Remove unused software from production servers.

---

# Performance

Production should use

- Redis
- Queue workers
- Config cache
- Route cache
- Event cache
- OPcache
- Optimized Composer autoloader

Review slow queries after deployment.

---

# Containers

When using Docker

Prefer

- Multi-stage builds
- Immutable images
- Non-root containers

Do not store persistent data inside containers.

---

# CI/CD

Automate deployments using CI/CD.

Typical pipeline

- Static analysis
- Code style
- Tests
- Build
- Deploy
- Smoke tests

Never deploy code that has not passed automated testing.

---

# Post-Deployment Checklist

Verify

✓ Application loads

✓ Authentication works

✓ Authorization works

✓ Database migrations completed

✓ Queue workers running

✓ Horizon healthy

✓ Scheduler active

✓ Storage accessible

✓ Cache functioning

✓ Emails sending

✓ API endpoints responding

✓ Logs clean

✓ Monitoring active

---

# Common Deployment Mistakes

Avoid

- APP_DEBUG enabled
- Missing .env values
- Forgotten queue restart
- Forgotten Horizon restart
- Missing storage permissions
- Running npm install in production
- Skipping database backups
- Deploying without tests
- Clearing all caches unnecessarily
- Running migrations manually without --force

---

# Code Review Checklist

Verify

✓ Deployment process documented

✓ Environment variables externalized

✓ Composer optimized

✓ Migrations reversible

✓ Queue restart included

✓ Horizon restart included

✓ Health checks available

✓ Rollback plan exists

✓ Monitoring enabled

✓ Security verified

✓ Performance optimizations enabled

✓ No secrets committed

---

# Recommended Laravel Commands

```bash
composer install --no-dev --prefer-dist --optimize-autoloader

php artisan optimize

php artisan migrate --force

php artisan queue:restart

php artisan horizon:terminate

php artisan storage:link

php artisan schedule:list

php artisan about
```

Run only the commands appropriate for the deployment environment.

---

# Response Guidelines

When generating deployment guidance

Always

1. Prioritize safety and repeatability.
2. Recommend automated deployments over manual steps.
3. Minimize downtime whenever practical.
4. Explain the purpose of each deployment step.
5. Include rollback considerations.
6. Verify queues, caches, and scheduled tasks.
7. Recommend monitoring after deployment.
8. Follow current Laravel, PHP, and infrastructure best practices.