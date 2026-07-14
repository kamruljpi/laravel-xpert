# Laravel API Development Guide

This guide defines best practices for building RESTful APIs in Laravel.

An API should be

- Consistent
- Secure
- Performant
- Versioned
- Well documented
- Easy to consume

Design APIs for long-term stability and backward compatibility.

---

# API Principles

Every API should

- Follow REST principles
- Return consistent responses
- Use appropriate HTTP status codes
- Be stateless
- Validate all input
- Authorize every protected action

Never expose internal implementation details.

---

# API Versioning

Version APIs from the beginning.

Example

```
/api/v1
/api/v2
```

Avoid breaking existing clients.

Introduce breaking changes through new API versions.

---

# Resource Naming

Use plural resource names.

Good

```
GET    /users

POST   /users

GET    /orders

DELETE /products/{product}
```

Avoid

```
/getUsers

/createOrder

/deleteProduct
```

Resources should represent nouns, not actions.

---

# HTTP Methods

Use the correct HTTP verb.

| Method | Purpose |
|---------|---------|
| GET | Retrieve data |
| POST | Create data |
| PUT | Replace resource |
| PATCH | Partial update |
| DELETE | Remove resource |

Avoid using

POST

for every operation.

---

# HTTP Status Codes

Return meaningful status codes.

Common responses

```
200 OK

201 Created

202 Accepted

204 No Content

400 Bad Request

401 Unauthorized

403 Forbidden

404 Not Found

409 Conflict

422 Unprocessable Entity

429 Too Many Requests

500 Internal Server Error
```

Do not always return HTTP 200.

---

# Controllers

API Controllers should

- Validate requests
- Authorize requests
- Call Services
- Return Resources

Avoid business logic inside controllers.

Keep controllers thin.

---

# Validation

Always use

Form Requests.

Never trust client input.

Validate

- Query parameters
- Request body
- Route parameters
- Uploaded files

---

# Authorization

Use

- Policies
- Gates
- Middleware

Every protected endpoint must verify authorization.

Never rely on frontend restrictions.

---

# Authentication

Prefer

Laravel Sanctum

for SPA and mobile applications.

Use

Laravel Passport

when OAuth2 is required.

Never create custom authentication mechanisms unless necessary.

---

# API Resources

Always return

API Resources.

Good

```php
return UserResource::make($user);
```

Avoid

```php
return $user;
```

Keep response structures consistent.

---

# Resource Collections

Return collections using

```php
UserResource::collection($users)
```

Avoid exposing raw Eloquent collections.

---

# Response Format

Use a consistent response structure.

Example

```json
{
    "data": {},
    "message": "Success"
}
```

For errors

```json
{
    "message": "Validation failed",
    "errors": {}
}
```

Do not change response formats between endpoints.

---

# Pagination

Always paginate large collections.

Prefer

```php
paginate()

simplePaginate()

cursorPaginate()
```

Never return thousands of records in one request.

---

# Filtering

Support filtering using query parameters.

Example

```
GET /users?status=active
```

Validate all filter inputs.

---

# Sorting

Allow explicit sorting.

Example

```
GET /users?sort=name
```

Whitelist sortable columns.

Never trust arbitrary sort fields.

---

# Searching

Support search through query parameters.

Example

```
GET /products?search=laptop
```

Sanitize search input.

Avoid inefficient wildcard searches on large datasets.

---

# Relationships

Load only necessary relationships.

Use

```php
with()
```

Prevent N+1 queries.

Avoid returning deeply nested object graphs.

---

# Sparse Fieldsets

Allow clients to request only required fields when appropriate.

Example

```
GET /users?fields=id,name,email
```

Validate requested fields.

---

# Rate Limiting

Protect APIs with

Laravel Rate Limiting.

Throttle

- Authentication
- Password reset
- AI endpoints
- Public APIs

Prevent abuse.

---

# Caching

Cache

- Expensive responses
- Reference data
- Public endpoints

Never cache sensitive user-specific data without proper isolation.

---

# Error Handling

Return

- Correct HTTP status
- Clear message
- Consistent format

Never expose

- Stack traces
- SQL errors
- Internal implementation details

---

# Exception Handling

Use Laravel's exception handling.

Convert exceptions into consistent API responses.

Avoid try/catch blocks in every controller.

---

# File Uploads

Validate

- File size
- MIME type
- Extension

Store files securely.

Return generated URLs rather than filesystem paths.

---

# Idempotency

Design operations to be idempotent when appropriate.

Examples

- PUT
- DELETE

Avoid duplicate resource creation.

Support idempotency keys for payment or financial APIs when necessary.

---

# Security

Always

- Validate
- Authenticate
- Authorize
- Rate limit
- Escape output
- Protect sensitive data

Never trust client input.

---

# Performance

Optimize

- Database queries
- Eager loading
- Pagination
- Caching
- Resource serialization

Measure before optimizing.

---

# API Documentation

Document every endpoint.

Include

- Method
- URL
- Authentication
- Parameters
- Request example
- Response example
- Error responses

Prefer OpenAPI (Swagger) documentation.

---

# API Testing

Test

- Success responses
- Validation
- Authentication
- Authorization
- Pagination
- Filtering
- Sorting
- Error handling

Every endpoint should have Feature Tests.

---

# Version Deprecation

Deprecate old API versions gradually.

Communicate

- Sunset dates
- Migration guides
- Breaking changes

Avoid removing versions unexpectedly.

---

# Logging

Log

- Authentication failures
- Authorization failures
- Unexpected exceptions

Never log

- Passwords
- Tokens
- Secrets

Use structured logging.

---

# Monitoring

Monitor

- Error rate
- Response time
- Throughput
- Rate limiting
- Queue latency
- Slow queries

API performance should be continuously observed.

---

# Common API Mistakes

Avoid

- Returning raw Eloquent models
- Missing validation
- Missing authorization
- Returning HTTP 200 for errors
- No pagination
- No versioning
- Inconsistent JSON
- N+1 queries
- Exposing internal IDs unnecessarily
- Returning sensitive attributes
- Business logic inside controllers

---

# Code Review Checklist

Verify

✓ API versioned

✓ Form Requests used

✓ Authentication implemented

✓ Authorization enforced

✓ API Resources used

✓ Pagination enabled

✓ Filtering validated

✓ Sorting validated

✓ Proper HTTP status codes

✓ Consistent JSON responses

✓ No N+1 queries

✓ Feature Tests exist

✓ Documentation updated

✓ Rate limiting configured

✓ Sensitive data hidden

---

# Recommended Laravel Features

Prefer

- API Resources
- Form Requests
- Route Model Binding
- Sanctum
- Passport
- Policies
- Gates
- Resource Collections
- Pagination
- Rate Limiting
- Validation Rules
- Exception Handler

Use Laravel's native API features before implementing custom abstractions.

---

# Response Guidelines

When generating API code

Always

1. Follow REST principles.
2. Use appropriate HTTP methods and status codes.
3. Validate every request with Form Requests.
4. Enforce authentication and authorization.
5. Return API Resources instead of raw models.
6. Use pagination for collections.
7. Produce consistent JSON responses.
8. Prevent N+1 queries through eager loading.
9. Recommend Feature Tests and API documentation.
10. Produce secure, maintainable, production-ready APIs following current Laravel best practices.