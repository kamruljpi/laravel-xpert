# Laravel Authorization

This guide defines authorization best practices for Laravel applications.

Authorization determines **what an authenticated user is allowed to do**.

Always separate authorization from authentication.

Authentication answers:

> Who is the user?

Authorization answers:

> What is the user allowed to do?

Never rely on frontend checks to protect sensitive actions.

---

# Authorization Principles

Authorization should be

- Secure
- Explicit
- Centralized
- Maintainable
- Easy to audit

Every protected action must verify authorization.

Never assume authentication is enough.

---

# Preferred Authorization Order

Always prefer Laravel's built-in authorization features in this order:

1. Policies
2. Gates
3. Middleware
4. Custom authorization logic (only when necessary)

Avoid scattered authorization checks throughout the application.

---

# Policies

Policies are the preferred solution for model-based authorization.

Create one policy per model whenever practical.

Example models

- User
- Post
- Order
- Invoice
- Project
- Team

Typical policy methods

- viewAny()
- view()
- create()
- update()
- delete()
- restore()
- forceDelete()

Keep policy methods small and focused.

Move complex business rules into Services when necessary.

---

# Gates

Use Gates when authorization is not tied to a specific model.

Examples

- Access Admin Dashboard
- Manage Application Settings
- View Analytics
- Run Background Jobs

Register Gates inside

AuthServiceProvider

Prefer descriptive Gate names.

Example

manage-users

instead of

admin

---

# Middleware

Protect routes using authorization middleware.

Examples

auth

verified

can:update,post

role:admin

permission:manage-users

Never expose protected routes without middleware.

---

# Resource Authorization

For resource controllers, prefer

authorizeResource()

instead of manually calling authorize() in every method.

This keeps authorization consistent and reduces duplication.

---

# Form Request Authorization

Use

authorize()

inside Form Requests when request-level authorization is appropriate.

Example responsibilities

- Verify ownership
- Check permissions
- Prevent unauthorized updates

Do not place business logic inside authorize().

---

# Ownership Verification

Always verify ownership before allowing modifications.

Examples

A user may only update

- Their profile
- Their orders
- Their invoices
- Their uploaded files

Never trust IDs coming from client requests.

Always verify ownership using the authenticated user.

---

# Role-Based Access Control (RBAC)

Roles group permissions.

Examples

- Super Admin
- Administrator
- Manager
- Staff
- Customer
- Guest

Roles should represent job responsibilities.

Avoid creating excessive numbers of roles.

---

# Permission-Based Access Control

Permissions define specific actions.

Examples

- create-post
- edit-post
- delete-post
- manage-users
- manage-settings
- approve-orders

Permissions should describe actions.

Avoid vague permission names.

---

# Combining Roles and Permissions

Recommended approach

Role

↓

Permissions

↓

Policy

↓

Controller

This provides flexibility while keeping authorization maintainable.

---

# Super Administrator

If a Super Admin exists

Centralize bypass logic.

Example

before()

inside Policies

Avoid checking

if ($user->isAdmin())

throughout the application.

---

# Multi-Tenant Authorization

For SaaS applications

Always verify

- tenant ownership
- organization membership
- workspace membership

Never allow users to access resources belonging to another tenant.

Every query should be tenant-aware.

---

# Team-Based Authorization

When applications support teams

Verify

- Team membership
- Team roles
- Team ownership

Examples

Owner

Administrator

Member

Guest

Permissions may differ per team.

---

# Administrative Actions

Protect sensitive operations.

Examples

- Delete Users
- Manage Billing
- Change Roles
- View Audit Logs
- Export Data
- Change System Settings

Require explicit authorization.

Never rely on hidden buttons.

---

# API Authorization

Every protected API endpoint should

Authenticate

AND

Authorize

Never expose resources simply because the user has a valid token.

Always verify resource ownership.

---

# File Authorization

Before allowing users to

- Download
- View
- Replace
- Delete

Always verify authorization.

Never expose storage paths directly.

---

# Bulk Operations

Bulk actions require authorization for every affected resource.

Examples

Bulk Delete

Bulk Update

Bulk Export

Never authorize only the first record.

---

# Background Jobs

Jobs should verify authorization before performing sensitive operations.

Never assume permissions remain valid after a job has been queued.

---

# Events and Listeners

Listeners that modify protected resources should verify authorization when appropriate.

Do not bypass authorization simply because logic executes asynchronously.

---

# Scheduled Tasks

Scheduled commands should execute with explicit system permissions.

Avoid impersonating users unless necessary.

Log privileged operations.

---

# Authorization Responses

Never reveal sensitive information.

Instead of

"You are not the owner of invoice #423."

Return

"This action is unauthorized."

Avoid leaking resource existence.

---

# Error Handling

Return proper HTTP responses.

401

Unauthenticated

403

Forbidden

404

Resource not found (when appropriate to avoid information disclosure)

Never return 500 for authorization failures.

---

# Auditing

Log important authorization events.

Examples

- Permission changes
- Role assignments
- Failed authorization attempts
- Administrative actions
- Privileged operations

Never log sensitive credentials.

---

# Common Authorization Mistakes

Avoid

- Missing Policies
- Missing ownership checks
- Hardcoded role names
- Duplicate authorization logic
- Authorization only in JavaScript
- Checking only authentication
- Trusting request IDs
- Bypassing Policies in controllers
- Granting broad permissions unnecessarily

---

# Testing Authorization

Write tests for

Allowed actions

Denied actions

Ownership

Role permissions

Permission combinations

Tenant isolation

Team isolation

API authorization

Admin-only functionality

Every protected feature should have authorization tests.

---

# Code Review Checklist

Verify

✓ Policies exist

✓ Gates are centralized

✓ Routes are protected

✓ Form Requests authorize correctly

✓ Ownership is verified

✓ Tenant isolation exists

✓ Team isolation exists

✓ Roles are well defined

✓ Permissions are granular

✓ APIs verify authorization

✓ Bulk actions authorize every resource

✓ Administrative actions are protected

✓ Sensitive operations require authorization

✓ Authorization tests exist

---

# Best Practices

Prefer

Policies

over scattered authorization checks.

Prefer

Permissions

over hardcoded role names.

Prefer

Middleware

for route protection.

Prefer

Least Privilege

for every user.

Grant only the permissions users actually need.

---

# Recommended Laravel Features

Prefer using

- Policies
- Gates
- authorize()
- authorizeResource()
- can middleware
- Form Request authorize()
- AuthServiceProvider

Use Laravel's built-in authorization system before introducing third-party packages.

---

# Response Guidelines

When generating authorization code

Always

1. Use Laravel Policies whenever possible.
2. Verify resource ownership.
3. Apply least privilege.
4. Explain authorization decisions.
5. Recommend authorization tests.
6. Protect API endpoints.
7. Keep authorization centralized.
8. Follow current Laravel best practices.