# Laravel Queues & Background Jobs

This guide defines best practices for using Laravel Queues and Jobs.

Queues allow expensive or time-consuming work to execute asynchronously, improving application responsiveness and scalability.

A queued job should be

- Fast
- Reliable
- Idempotent
- Observable
- Retryable

Always prefer background processing for long-running tasks.

---

# Queue Principles

Queue work that

- Does not need an immediate response
- Can safely execute later
- May take significant time
- Depends on external services

Keep HTTP requests fast by moving expensive work into queues.

---

# When to Use Queues

Queue operations such as

- Sending emails
- Sending notifications
- SMS delivery
- Push notifications
- Report generation
- PDF generation
- Image processing
- Video processing
- File uploads
- Imports
- Exports
- AI requests
- External API calls
- Webhook processing
- Search indexing
- Data synchronization

Avoid performing these tasks during the request lifecycle.

---

# Queue Drivers

Development

- database

Production

Preferred

- Redis

Cloud Platforms

- Amazon SQS
- Azure Queue
- Google Cloud Tasks (where applicable)

Avoid using the

sync

driver in production.

---

# Job Responsibilities

A job should

- Have one responsibility
- Be easy to retry
- Be independent
- Be testable

Avoid large jobs that perform multiple unrelated tasks.

---

# Keep Jobs Small

Prefer

```
GenerateInvoicePdf
```

instead of

```
ProcessEverything
```

Split complex workflows into multiple jobs.

---

# Idempotency

Every job should be safe to execute multiple times.

Examples

Good

- Send invoice once
- Skip duplicate processing
- Ignore already completed records

Avoid duplicate side effects.

---

# Job Retries

Configure retries appropriately.

Example

```php
public int $tries = 3;
```

Choose retry counts based on business requirements.

Do not retry indefinitely.

---

# Retry Delay

Use exponential backoff when communicating with external systems.

Example

```php
public function backoff(): array
{
    return [60, 300, 900];
}
```

Avoid retry storms.

---

# Timeouts

Every long-running job should define a timeout.

Example

```php
public int $timeout = 300;
```

Avoid unlimited execution.

---

# Queue Names

Separate workloads.

Examples

- default
- emails
- notifications
- reports
- imports
- exports
- ai
- webhooks

This improves scalability and prioritization.

---

# Prioritized Queues

Run workers with priorities.

Example

```
high

default

low
```

Critical jobs should not wait behind long-running reports.

---

# Failed Jobs

Always monitor

```
failed_jobs
```

Review

- Exception
- Payload
- Retry count

Investigate recurring failures.

---

# Failed Job Recovery

Use

```bash
php artisan queue:retry

php artisan queue:forget

php artisan queue:flush
```

Retry only after identifying the root cause.

---

# Queue Workers

Production workers should run continuously.

Example

```bash
php artisan queue:work
```

Avoid

```
queue:listen
```

in production because it is less efficient.

Restart workers after deployments.

---

# Horizon

Prefer Horizon when using Redis.

Monitor

- Throughput
- Failed jobs
- Memory usage
- Queue latency
- Worker status

Restart Horizon after deployment.

---

# Batch Jobs

Use Job Batches for

- Imports
- Exports
- Bulk processing
- Reports

Monitor batch progress.

Handle partial failures gracefully.

---

# Chained Jobs

Use Job Chains when execution order matters.

Example

Generate Report

↓

Store Report

↓

Email Report

Each job should perform one responsibility.

---

# Transactions

Avoid dispatching jobs before a database transaction commits.

Prefer dispatching after successful commits.

Prevent jobs from processing incomplete data.

---

# Database Models

Avoid serializing unnecessary data.

Prefer

```php
User::find($id)
```

inside the job when appropriate.

Pass identifiers rather than large object graphs.

---

# External APIs

Configure

- Timeouts
- Retries
- Circuit breakers
- Logging

Never allow external services to block the queue indefinitely.

---

# Rate Limiting

Throttle jobs that call

- AI providers
- Payment gateways
- SMS providers
- Email providers

Respect provider rate limits.

---

# Queue Monitoring

Monitor

- Queue length
- Processing time
- Failed jobs
- Retry counts
- Worker memory
- Throughput

Unexpected growth usually indicates a bottleneck.

---

# Memory Management

Workers should periodically restart.

Example

```bash
php artisan queue:restart
```

Limit

- memory
- execution time
- processed jobs

Prevent memory leaks.

---

# Long Running Jobs

Split large work into smaller jobs.

Example

Instead of

Import 1,000,000 records

Use

100 jobs of

10,000 records.

Smaller jobs are easier to retry and monitor.

---

# Notifications

Queue

- Emails
- SMS
- Push notifications

Do not block user requests.

---

# Mail

Always queue email in production unless immediate delivery is required.

---

# Events

Queue listeners when

- Processing is expensive
- User response should not wait

Avoid slow synchronous listeners.

---

# File Processing

Queue

- Image optimization
- PDF generation
- Video encoding
- CSV imports
- Excel exports

Avoid synchronous processing.

---

# Logging

Log

- Failures
- Retries
- External API failures

Include useful context.

Never log

- Passwords
- Tokens
- Secrets

---

# Security

Validate all input before dispatching jobs.

Never trust serialized data.

Ensure queued jobs perform authorization checks when required.

Protect queue infrastructure from unauthorized access.

---

# Testing

Test

- Successful execution
- Failures
- Retries
- Timeouts
- Batch processing
- Chained jobs

Use

```php
Queue::fake()

Bus::fake()
```

for feature testing.

---

# Deployment

After every deployment

Restart queue workers.

If using Horizon

Restart Horizon.

Verify workers reconnect successfully.

---

# Common Mistakes

Avoid

- sync driver in production
- Giant jobs
- Infinite retries
- Missing timeouts
- Missing failed job monitoring
- Blocking HTTP requests
- Dispatching inside uncommitted transactions
- Passing large model collections
- Ignoring idempotency
- Missing retry strategies

---

# Code Review Checklist

Verify

✓ Expensive tasks queued

✓ Redis used in production

✓ Jobs have one responsibility

✓ Jobs are idempotent

✓ Retry strategy defined

✓ Timeout configured

✓ Failed jobs monitored

✓ Queue workers restarted after deployment

✓ Horizon configured

✓ Batch processing used where appropriate

✓ Chained jobs used when required

✓ Queue tests exist

✓ Sensitive data not logged

---

# Recommended Laravel Features

Prefer

- Jobs
- Queues
- Bus Batches
- Job Chains
- Queue Middleware
- Horizon
- Queue Events
- Queue::fake()
- Bus::fake()

Use Laravel's native queue system before introducing external job processing frameworks.

---

# Response Guidelines

When generating queue-related solutions

Always

1. Move expensive work into background jobs.
2. Keep each job focused on one responsibility.
3. Design jobs to be idempotent.
4. Configure retries and timeouts appropriately.
5. Recommend Redis and Horizon for production.
6. Explain failure handling and monitoring.
7. Consider scalability and queue prioritization.
8. Produce secure, production-ready queue implementations.
9. Recommend tests for queued workflows.
10. Follow current Laravel and distributed systems best practices.