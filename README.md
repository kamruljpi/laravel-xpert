# Laravel Xpert

> A comprehensive Laravel expert skill for Antigravity that helps developers build secure, scalable, maintainable, and production-ready Laravel applications.

Laravel Xpert provides expert guidance for modern Laravel development by combining architecture best practices, security auditing, API design, performance optimization, testing, debugging, deployment, code reviews, and PHP best practices into a single reusable skill.

Instead of providing generic code suggestions, Laravel Xpert follows official Laravel conventions, modern PHP standards, and production-ready software engineering practices.

---

# Features

Laravel Xpert can assist with

- Laravel Application Architecture
- Service Pattern
- Repository Pattern
- Action Pattern
- Domain-Driven Design concepts
- REST API Development
- Authentication
- Authorization
- Validation
- Eloquent ORM
- Database Design
- Query Optimization
- Performance Tuning
- Queue & Job Architecture
- Redis & Horizon
- Caching Strategies
- Security Audits (OWASP)
- Filament Best Practices
- Code Reviews
- Refactoring
- Deployment
- Debugging
- PHPUnit
- Pest Testing
- PHP Best Practices
- Production Readiness Reviews

---

# Documentation

The skill is organized into focused documentation files.

```
docs/

├── api.md
├── architecture.md
├── authentication.md
├── authorization.md
├── caching.md
├── code-review.md
├── coding-standards.md
├── database.md
├── debugging.md
├── deployment.md
├── eloquent.md
├── performance.md
├── php.md
├── queues.md
├── refactoring.md
├── security.md
├── testing.md
└── validation.md
```

Example implementations are available in

```
examples/

├── api-resource.md
├── pest-test.md
├── repository-pattern.md
├── security-audit.md
├── service-pattern.md
```

Each document focuses on a single topic and is automatically referenced by the main `skill.md` when applicable.

---

# Supported Topics

## Architecture

- Services
- Repositories
- Actions
- Events
- Observers
- DTOs
- Value Objects
- SOLID Principles

## Security

- OWASP Top 10
- Authentication
- Authorization
- SQL Injection
- XSS
- CSRF
- Secure File Uploads
- Rate Limiting
- Security Audits

## APIs

- REST
- API Resources
- Versioning
- Pagination
- Validation
- Authentication
- Error Handling

## Performance

- Eager Loading
- Lazy Loading Prevention
- Query Optimization
- Database Indexes
- Redis
- Queues
- Horizon
- Caching

## Testing

- Pest
- PHPUnit
- Feature Tests
- Unit Tests
- API Testing
- Queue Testing
- Event Testing
- Mail Testing
- Notification Testing

## Code Quality

- Code Reviews
- Refactoring
- Laravel Best Practices
- PSR-12
- Modern PHP
- Maintainability

---

# Installation

Clone the repository into your Antigravity skills directory.

```bash
git clone https://github.com/<username>/laravel-xpert.git
```

Directory structure

```
laravel-xpert/

├── README.md
├── skill.md
├── docs/
└── examples/
```

Restart Antigravity (or reload skills if supported by your environment) after installing the skill.

---

# Usage

Once installed, Laravel Xpert will automatically activate whenever a Laravel- or PHP-related request matches its capabilities.

You can also invoke it explicitly, depending on your Antigravity configuration.

---

# Example Prompts

## Code Review

```
Review this Laravel controller.
```

---

## Eloquent Optimization

```
Optimize this Eloquent query.
```

---

## Filament

```
Generate a Filament Resource.
```

---

## Security

```
Audit this application for security issues.
```

---

## Architecture

```
Design this feature using Services and Repositories.
```

---

## Testing

```
Write Pest tests for this service.
```

---

## Performance

```
Find all N+1 query problems in this code.
```

---

## API Development

```
Generate a REST API using Laravel best practices.
```

---

## Authentication

```
Implement Laravel Sanctum authentication.
```

---

## Authorization

```
Create Policies for this module.
```

---

## Deployment

```
Review my deployment strategy for production.
```

---

## Refactoring

```
Refactor this controller into a Service and Action.
```

---

# Design Philosophy

Laravel Xpert follows these principles.

- Laravel conventions first
- Production-ready code
- Security by default
- Simplicity over unnecessary abstraction
- Thin Controllers
- Testable architecture
- SOLID principles
- Dependency Injection
- Maintainable code
- Modern PHP

Whenever multiple solutions exist, the skill prefers the approach recommended by the Laravel framework.

---

# Supported Laravel Versions

Laravel Xpert is designed for

| Laravel | Status |
|----------|--------|
| Laravel 12 | ✅ Fully Supported |
| Laravel 11 | ✅ Supported |
| Laravel 10 | ✅ Mostly Supported |

PHP

| PHP Version | Status |
|-------------|--------|
| PHP 8.4 | ✅ Recommended |
| PHP 8.3 | ✅ Supported |
| PHP 8.2 | ✅ Supported |

---

# Contributing

Contributions are welcome.

You can contribute by

- Improving documentation
- Adding new examples
- Updating Laravel best practices
- Improving prompts
- Fixing bugs
- Supporting new Laravel releases
- Expanding testing examples
- Adding Filament examples
- Improving security guidance

When contributing

- Follow PSR-12 coding standards.
- Follow official Laravel conventions.
- Keep documentation concise and practical.
- Include examples where appropriate.
- Ensure recommendations are production-ready.

Please open an Issue or Pull Request before making significant changes.

---

# Roadmap

Planned improvements include

- Filament examples
- Livewire examples
- Inertia examples
- Laravel Octane guide
- Horizon guide
- Reverb guide
- Multi-tenancy guide
- AI Integration examples
- Docker deployment examples
- Kubernetes deployment examples
- OpenAPI examples

---

# License

This project is licensed under the **MIT License**.

See the `LICENSE` file for details.

---

# Acknowledgements

Laravel Xpert is inspired by

- The Laravel Framework
- Official Laravel Documentation
- Modern PHP best practices
- OWASP Application Security Guidelines
- PSR Standards
- The Laravel open-source community

---

# Disclaimer

This skill provides recommendations based on Laravel best practices and modern software engineering principles.

Always review generated code before deploying to production, and validate recommendations against your project's requirements and architecture.