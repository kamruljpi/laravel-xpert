# Service Pattern Examples

This document demonstrates how to implement the Service Pattern in Laravel for organizing business logic into reusable, testable, and maintainable classes.

> **Principle**
>
> Controllers coordinate requests.
>
> Services contain business logic.
>
> Models represent data.
>
> Repositories (when used) handle data access.
>
> Keep each layer focused on a single responsibility.

---

# Recommended Flow

```
HTTP Request

↓

Form Request

↓

Authorization

↓

Controller

↓

Service

↓

Repository (optional)

↓

Model

↓

Database

↓

API Resource / Blade
```

---

# Directory Structure

```
app/

├── Services/
│   ├── UserService.php
│   ├── OrderService.php
│   ├── PaymentService.php
│   └── InvoiceService.php
│
├── Actions/
├── Repositories/
├── DTOs/
└── Models/
```

---

# Responsibilities

A Service should

- Implement business rules
- Coordinate multiple models
- Dispatch events
- Dispatch jobs
- Use transactions
- Call repositories
- Call external APIs
- Remain framework-independent where practical

A Service should **not**

- Return HTTP responses
- Validate HTTP requests
- Perform authorization
- Render Blade views
- Read directly from the request object

---

# Basic Service

```php
namespace App\Services;

use App\Models\User;

class UserService
{
    public function create(array $data): User
    {
        return User::create($data);
    }
}
```

---

# Injecting a Service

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
        $user = $this->service->create(
            $request->validated()
        );

        return UserResource::make($user);
    }
}
```

---

# Service with Transaction

```php
namespace App\Services;

use App\Models\Order;
use Illuminate\Support\Facades\DB;

class OrderService
{
    public function create(array $data): Order
    {
        return DB::transaction(function () use ($data) {

            $order = Order::create($data);

            $order->items()->createMany(
                $data['items']
            );

            return $order;

        });
    }
}
```

Business operations involving multiple writes should use transactions.

---

# Service Using Repository

```php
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

Repositories should be injected via interfaces.

---

# Service Dispatching Jobs

```php
use App\Jobs\GenerateInvoice;

public function complete(Order $order): void
{
    $order->update([
        'status' => 'completed',
    ]);

    GenerateInvoice::dispatch($order);
}
```

Long-running work should be queued.

---

# Service Dispatching Events

```php
use App\Events\OrderCompleted;

public function complete(Order $order): void
{
    $order->update([
        'status' => 'completed',
    ]);

    event(
        new OrderCompleted($order)
    );
}
```

Use events to decouple unrelated concerns.

---

# Service Sending Notifications

```php
use App\Notifications\OrderCompletedNotification;

public function complete(Order $order): void
{
    $order->user->notify(
        new OrderCompletedNotification($order)
    );
}
```

---

# Service Calling External API

```php
use Illuminate\Support\Facades\Http;

public function verify(string $token): array
{
    return Http::post(
        config('services.recaptcha.verify'),
        [
            'secret' => config('services.recaptcha.secret'),
            'response' => $token,
        ]
    )->json();
}
```

External integrations belong in Services or dedicated clients.

---

# Service with DTO

```php
public function create(CreateUserData $data): User
{
    return User::create([
        'name' => $data->name,
        'email' => $data->email,
    ]);
}
```

Prefer DTOs over large associative arrays for complex operations.

---

# Service with Value Object

```php
public function deposit(
    User $user,
    Money $amount
): void {

    $user->balance += $amount->amount();

    $user->save();
}
```

---

# Service Returning API Resource

❌ Avoid

```php
return UserResource::make($user);
```

Services should return domain objects.

✅ Prefer

```php
return $user;
```

Controllers should create Resources.

---

# Service Returning Response

❌ Avoid

```php
return response()->json(...);
```

HTTP responses belong in Controllers.

---

# Service Accessing Request

❌ Avoid

```php
$request->input('email');
```

Pass only the required data.

```php
public function register(array $data)
```

---

# Service Using Dependency Injection

```php
class PaymentService
{
    public function __construct(
        private readonly PaymentGateway $gateway
    ) {
    }

    public function charge(Order $order): void
    {
        $this->gateway->charge($order);
    }
}
```

Depend on abstractions whenever multiple implementations may exist.

---

# Service Composition

```php
class CheckoutService
{
    public function __construct(
        private readonly PaymentService $payments,
        private readonly InventoryService $inventory,
        private readonly ShippingService $shipping
    ) {
    }

    public function checkout(Order $order): void
    {
        $this->payments->charge($order);

        $this->inventory->reserve($order);

        $this->shipping->createShipment($order);
    }
}
```

Compose small services instead of creating one massive service.

---

# Unit Test Example

```php
it('creates a user', function () {

    $service = app(UserService::class);

    $user = $service->create([

        'name' => 'John',

        'email' => 'john@example.com',

        'password' => bcrypt('secret'),

    ]);

    expect($user)

        ->toBeInstanceOf(User::class);
});
```

Services should be easy to test.

---

# Good Candidates for Services

Use Services for

- Checkout
- Payments
- Billing
- Registration
- Imports
- Exports
- AI Integrations
- Inventory
- Order Processing
- Subscription Management
- Reporting

---

# When NOT to Create a Service

Avoid creating a Service when

- The controller performs a simple CRUD action.
- The logic is only one or two lines.
- There is no reusable business logic.

Example

```php
return User::findOrFail($id);
```

A dedicated service is unnecessary.

---

# Common Mistakes

Avoid

❌ One giant `AppService`

❌ Hundreds of methods in a single Service

❌ Validation inside Services

❌ Authorization inside Services

❌ Returning HTTP responses

❌ Reading directly from the Request object

❌ Business logic inside Controllers instead of Services

❌ Database queries scattered across multiple Services

---

# Best Practices

Always

- Keep Services focused on one business capability.
- Inject dependencies through the constructor.
- Use transactions for multi-step database operations.
- Dispatch Jobs for slow tasks.
- Dispatch Events for decoupled workflows.
- Return models or DTOs instead of HTTP responses.
- Keep Services framework-agnostic where practical.
- Write Unit Tests for business logic.

---

# Recommended Prompt

When generating Laravel Service classes

- Place business logic inside Services.
- Keep Controllers thin.
- Use constructor dependency injection.
- Use Form Requests for validation.
- Use Policies for authorization.
- Use transactions where appropriate.
- Dispatch Jobs and Events when beneficial.
- Return models or DTOs instead of responses.
- Produce Laravel 12+, PHP 8.4+, PSR-12 compliant, production-ready code.