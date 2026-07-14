# Repository Pattern Examples

This document demonstrates when and how to implement the Repository Pattern in Laravel.

> **Important**
>
> The Repository Pattern is **not required for every Laravel application**.
>
> Use it only when it improves maintainability, testability, or supports multiple data sources.
>
> Do **not** create repositories for simple CRUD applications.

---

# Recommended Architecture

```
Controller

↓

Form Request

↓

Service

↓

Repository

↓

Eloquent Model

↓

Database
```

Business logic belongs in **Services**.

Database access belongs in **Repositories**.

---

# Directory Structure

```
app/

├── Repositories/
│   ├── Contracts/
│   │   └── UserRepository.php
│   │
│   ├── Eloquent/
│   │   └── EloquentUserRepository.php
│   │
│   └── BaseRepository.php
│
├── Services/
│   └── UserService.php
│
├── Models/
│   └── User.php
```

---

# Repository Interface

```php
namespace App\Repositories\Contracts;

use App\Models\User;
use Illuminate\Contracts\Pagination\LengthAwarePaginator;
use Illuminate\Support\Collection;

interface UserRepository
{
    public function find(int $id): ?User;

    public function all(): Collection;

    public function paginate(int $perPage = 15): LengthAwarePaginator;

    public function create(array $data): User;

    public function update(User $user, array $data): User;

    public function delete(User $user): bool;
}
```

---

# Eloquent Repository

```php
namespace App\Repositories\Eloquent;

use App\Models\User;
use App\Repositories\Contracts\UserRepository;
use Illuminate\Contracts\Pagination\LengthAwarePaginator;
use Illuminate\Support\Collection;

class EloquentUserRepository implements UserRepository
{
    public function find(int $id): ?User
    {
        return User::find($id);
    }

    public function all(): Collection
    {
        return User::all();
    }

    public function paginate(int $perPage = 15): LengthAwarePaginator
    {
        return User::paginate($perPage);
    }

    public function create(array $data): User
    {
        return User::create($data);
    }

    public function update(User $user, array $data): User
    {
        $user->update($data);

        return $user->refresh();
    }

    public function delete(User $user): bool
    {
        return $user->delete();
    }
}
```

---

# Register Interface Binding

```php
namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use App\Repositories\Contracts\UserRepository;
use App\Repositories\Eloquent\EloquentUserRepository;

class AppServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->bind(
            UserRepository::class,
            EloquentUserRepository::class
        );
    }
}
```

---

# Service Class

```php
namespace App\Services;

use App\Models\User;
use App\Repositories\Contracts\UserRepository;

class UserService
{
    public function __construct(
        private readonly UserRepository $users
    ) {
    }

    public function register(array $data): User
    {
        return $this->users->create($data);
    }
}
```

---

# Controller

```php
namespace App\Http\Controllers;

use App\Http\Requests\StoreUserRequest;
use App\Http\Resources\UserResource;
use App\Services\UserService;

class UserController extends Controller
{
    public function __construct(
        private readonly UserService $service
    ) {
    }

    public function store(StoreUserRequest $request): UserResource
    {
        $user = $this->service->register(
            $request->validated()
        );

        return UserResource::make($user);
    }
}
```

---

# Complex Query Example

Good repository example

```php
public function activeCustomers()
{
    return User::query()

        ->where('status', 'active')

        ->whereHas('subscriptions')

        ->with([
            'subscriptions',
            'roles',
        ])

        ->latest()

        ->get();
}
```

Avoid duplicating complex queries across controllers.

---

# Search Example

```php
public function search(string $term)
{
    return User::query()

        ->where('name', 'like', "%{$term}%")

        ->orWhere('email', 'like', "%{$term}%")

        ->paginate();
}
```

---

# Filtering Example

```php
public function filter(array $filters)
{
    return User::query()

        ->when(
            $filters['role'] ?? null,
            fn ($query, $role) => $query->whereRole($role)
        )

        ->when(
            $filters['status'] ?? null,
            fn ($query, $status) => $query->whereStatus($status)
        )

        ->paginate();
}
```

---

# Repository + Transaction

Repository

```php
public function create(array $data): User
{
    return User::create($data);
}
```

Service

```php
DB::transaction(function () use ($data) {

    $user = $this->users->create($data);

    // Additional business logic...

});
```

Transactions belong in the **Service layer**, not the Repository.

---

# Repository + Caching

```php
public function find(int $id): ?User
{
    return Cache::remember(

        "user:{$id}",

        now()->addMinutes(10),

        fn () => User::find($id)

    );
}
```

Use caching only for frequently accessed data.

---

# Repository + Eager Loading

```php
public function findWithRelations(int $id): ?User
{
    return User::query()

        ->with([
            'roles',
            'permissions',
            'profile',
        ])

        ->find($id);
}
```

Avoid N+1 queries.

---

# Repository Testing

```php
it('creates a user', function () {

    $repository = app(UserRepository::class);

    $user = $repository->create([

        'name' => 'John',

        'email' => 'john@example.com',

        'password' => bcrypt('secret'),

    ]);

    expect($user)

        ->toBeInstanceOf(User::class);
});
```

---

# When NOT to Use Repositories

Avoid repositories when

- Simple CRUD
- Small applications
- Thin Eloquent queries
- No abstraction benefit
- Only one data source

Example

```php
User::create($request->validated());
```

This is perfectly acceptable.

---

# Good Candidates

Use repositories when

- Complex reporting
- Search systems
- Multiple query strategies
- External data sources
- Legacy database integration
- Multi-tenant filtering
- Shared query logic
- Cached data access

---

# Common Mistakes

Avoid

❌ Generic `BaseRepository` with dozens of unused methods

❌ One repository per model regardless of complexity

❌ Business logic inside repositories

❌ Transactions inside repositories

❌ Validation inside repositories

❌ Authorization inside repositories

❌ Returning arrays instead of domain models

❌ Repositories calling other repositories

---

# Best Practices

Always

- Keep repositories focused on persistence
- Keep services responsible for business logic
- Use dependency injection
- Return models or DTOs
- Eager load relationships when needed
- Keep repository methods intention-revealing
- Write tests for complex repository queries

---

# Recommended Prompt

When generating Repository Pattern code

- Create interfaces only when abstraction is beneficial.
- Keep repositories responsible only for data access.
- Put business logic in Services.
- Use constructor dependency injection.
- Use transactions in Services, not repositories.
- Prevent N+1 queries with eager loading.
- Produce Laravel 12+, PHP 8.4+, PSR-12 compliant, production-ready code.