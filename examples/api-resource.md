# API Resource Examples

This document provides examples of how to build consistent, secure, and maintainable API Resources in Laravel.

---

# Basic Resource

```php
namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class UserResource extends JsonResource
{
    /**
     * Transform the resource into an array.
     */
    public function toArray(Request $request): array
    {
        return [
            'id'         => $this->id,
            'name'       => $this->name,
            'email'      => $this->email,
            'created_at' => $this->created_at,
        ];
    }
}
```

Controller

```php
return UserResource::make($user);
```

---

# Resource Collection

```php
return UserResource::collection(
    User::paginate()
);
```

---

# API Resource with Relationships

```php
class OrderResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,

            'total' => $this->total,

            'status' => $this->status,

            'customer' => UserResource::make(
                $this->whenLoaded('customer')
            ),

            'items' => OrderItemResource::collection(
                $this->whenLoaded('items')
            ),
        ];
    }
}
```

Controller

```php
$order = Order::with([
    'customer',
    'items'
])->findOrFail($id);

return OrderResource::make($order);
```

---

# Conditional Attributes

```php
return [

    'id' => $this->id,

    'name' => $this->name,

    'email' => $this->when(
        $request->user()->isAdmin(),
        $this->email
    ),

];
```

---

# Conditional Relationship

```php
'comments' => CommentResource::collection(
    $this->whenLoaded('comments')
),
```

Always eager load relationships.

---

# Count Relationships

Controller

```php
Post::withCount('comments');
```

Resource

```php
'comments_count' => $this->comments_count,
```

---

# Exists Relationship

Controller

```php
User::withExists('subscription');
```

Resource

```php
'has_subscription' => $this->subscription_exists,
```

---

# Aggregate Values

Controller

```php
Product::withSum('orders', 'quantity');
```

Resource

```php
'ordered_quantity' => $this->orders_sum_quantity,
```

---

# Merge Additional Data

```php
return [

    'id' => $this->id,

    $this->mergeWhen(
        auth()->user()?->isAdmin(),
        [
            'internal_notes' => $this->notes,
        ]
    ),

];
```

---

# Meta Information

```php
return UserResource::collection($users)
    ->additional([
        'meta' => [
            'success' => true,
        ],
    ]);
```

---

# Pagination Response

```php
return UserResource::collection(
    User::paginate(20)
);
```

Laravel automatically includes pagination metadata.

---

# Custom Resource Collection

```php
namespace App\Http\Resources;

use Illuminate\Http\Resources\Json\ResourceCollection;

class UserCollection extends ResourceCollection
{
    public function toArray($request): array
    {
        return [

            'data' => UserResource::collection($this->collection),

        ];
    }
}
```

Controller

```php
return new UserCollection(
    User::paginate()
);
```

---

# Hide Sensitive Data

Never expose

```php
password

remember_token

api_token
```

Instead

```php
return [

    'id' => $this->id,

    'name' => $this->name,

];
```

---

# Date Formatting

```php
'created_at' => $this->created_at?->toISOString(),
```

or

```php
'created_at' => $this->created_at?->format(DATE_ATOM),
```

---

# Enum Formatting

```php
'status' => $this->status->value,
```

or

```php
'status' => [

    'value' => $this->status->value,

    'label' => $this->status->label(),

],
```

---

# Value Object Example

```php
'total' => [

    'amount' => $this->total->amount(),

    'currency' => $this->total->currency(),

],
```

---

# API Versioning

```
App\Http\Resources\Api\V1\UserResource

App\Http\Resources\Api\V2\UserResource
```

Avoid breaking old API versions.

---

# Success Response

```json
{
    "data": {
        "id": 1,
        "name": "John Doe"
    }
}
```

---

# Validation Error Response

```json
{
    "message": "The given data was invalid.",
    "errors": {
        "email": [
            "The email field is required."
        ]
    }
}
```

---

# Controller Example

```php
public function show(User $user): UserResource
{
    $user->load([
        'roles',
        'permissions',
    ]);

    return UserResource::make($user);
}
```

---

# Good Practices

Always

- Return API Resources
- Eager load relationships
- Return only required attributes
- Hide sensitive fields
- Keep resource logic simple
- Use `whenLoaded()`
- Use `when()`
- Use `mergeWhen()`
- Use Resource Collections
- Format dates consistently
- Return pagination metadata
- Version APIs

---

# Avoid

❌ Returning raw Eloquent models

❌ Database queries inside Resources

❌ Business logic inside Resources

❌ Returning every database column

❌ Loading relationships inside Resources

❌ Returning passwords, tokens, or secrets

❌ Heavy calculations inside `toArray()`

---

# Recommended Prompt

When generating Laravel API Resources

- Create dedicated Resource classes.
- Use Resource Collections for lists.
- Prevent N+1 queries using eager loading.
- Return only necessary fields.
- Hide sensitive attributes.
- Use conditional relationships with `whenLoaded()`.
- Keep Resources focused on serialization only.
- Produce Laravel 12+, PHP 8.4+, production-ready code.