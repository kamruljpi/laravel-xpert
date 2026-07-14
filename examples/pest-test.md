# Pest Testing Examples

This document contains common Pest testing examples for modern Laravel applications.

Unless specified otherwise, assume

- Laravel 12+
- PHP 8.4+
- Pest
- PHPUnit 12
- RefreshDatabase

---

# Basic Feature Test

```php
use App\Models\User;

it('returns the home page', function () {
    $this->get('/')
        ->assertOk();
});
```

---

# Authentication Test

```php
use App\Models\User;

it('allows authenticated users to access dashboard', function () {
    $user = User::factory()->create();

    $this->actingAs($user)
        ->get('/dashboard')
        ->assertOk();
});
```

---

# Guest Access

```php
it('redirects guests to login', function () {
    $this->get('/dashboard')
        ->assertRedirect(route('login'));
});
```

---

# Validation Test

```php
it('requires a name', function () {
    $this->post('/users', [

        'name' => '',

    ])->assertSessionHasErrors([
        'name',
    ]);
});
```

---

# JSON Validation Test

```php
it('validates api request', function () {
    $this->postJson('/api/v1/users', [])

        ->assertStatus(422)

        ->assertJsonValidationErrors([
            'name',
            'email',
        ]);
});
```

---

# API Success Test

```php
use App\Models\User;

it('returns user details', function () {
    $user = User::factory()->create();

    $this->getJson("/api/v1/users/{$user->id}")

        ->assertOk()

        ->assertJsonPath('data.id', $user->id)

        ->assertJsonPath('data.email', $user->email);
});
```

---

# Database Assertion

```php
it('creates a user', function () {

    $this->post('/users', [

        'name' => 'John',

        'email' => 'john@example.com',

        'password' => 'Password123!',

    ]);

    $this->assertDatabaseHas('users', [

        'email' => 'john@example.com',

    ]);
});
```

---

# Database Missing

```php
it('deletes a user', function () {

    $user = User::factory()->create();

    $this->delete("/users/{$user->id}");

    $this->assertDatabaseMissing('users', [

        'id' => $user->id,

    ]);
});
```

---

# Soft Delete Assertion

```php
use App\Models\Post;

it('soft deletes a post', function () {

    $post = Post::factory()->create();

    $this->delete("/posts/{$post->id}");

    $this->assertSoftDeleted($post);
});
```

---

# Factory Example

```php
$user = User::factory()->create();

$users = User::factory()

    ->count(10)

    ->create();
```

---

# Factory State

```php
$user = User::factory()

    ->admin()

    ->create();
```

---

# Acting As User

```php
$user = User::factory()->create();

$this->actingAs($user);
```

---

# Authorization Test

```php
use App\Models\User;
use App\Models\Post;

it('prevents unauthorized updates', function () {

    $owner = User::factory()->create();

    $other = User::factory()->create();

    $post = Post::factory()

        ->for($owner)

        ->create();

    $this->actingAs($other)

        ->put("/posts/{$post->id}", [

            'title' => 'Updated',

        ])

        ->assertForbidden();
});
```

---

# Policy Test

```php
use App\Models\Post;
use App\Models\User;

it('allows owner to update post', function () {

    $user = User::factory()->create();

    $post = Post::factory()

        ->for($user)

        ->create();

    expect(

        $user->can('update', $post)

    )->toBeTrue();
});
```

---

# API Authentication

```php
use App\Models\User;

it('requires authentication', function () {

    $this->getJson('/api/v1/profile')

        ->assertUnauthorized();
});
```

---

# Queue Fake

```php
use Illuminate\Support\Facades\Queue;

Queue::fake();

$this->post('/orders');

Queue::assertPushed(
    ProcessOrder::class
);
```

---

# Mail Fake

```php
use Illuminate\Support\Facades\Mail;

Mail::fake();

$this->post('/register');

Mail::assertSent(
    WelcomeMail::class
);
```

---

# Notification Fake

```php
use Illuminate\Support\Facades\Notification;

Notification::fake();

$user = User::factory()->create();

$this->post('/invite');

Notification::assertSentTo(
    $user,
    InvitationNotification::class
);
```

---

# Event Fake

```php
use Illuminate\Support\Facades\Event;

Event::fake();

$this->post('/orders');

Event::assertDispatched(
    OrderCreated::class
);
```

---

# Storage Fake

```php
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;

Storage::fake();

$this->post('/avatar', [

    'avatar' => UploadedFile::fake()->image('avatar.jpg'),

]);

Storage::disk()

    ->assertExists(...);
```

---

# Bus Fake

```php
use Illuminate\Support\Facades\Bus;

Bus::fake();

$this->post('/reports');

Bus::assertDispatched(
    GenerateReport::class
);
```

---

# HTTP Fake

```php
use Illuminate\Support\Facades\Http;

Http::fake([

    '*' => Http::response([

        'status' => 'ok',

    ], 200),

]);
```

---

# Time Travel

```php
use Illuminate\Support\Carbon;

Carbon::setTestNow(

    now()->addDay()

);
```

or

```php
$this->travel(5)->days();
```

---

# Exception Test

```php
it('throws exception', function () {

    expect(fn () => throw new RuntimeException())

        ->toThrow(RuntimeException::class);
});
```

---

# Mock Example

```php
$service = Mockery::mock(
    PaymentGateway::class
);

$service

    ->shouldReceive('charge')

    ->once()

    ->andReturnTrue();
```

---

# API Resource Assertion

```php
$this->getJson('/api/v1/users/1')

    ->assertJsonStructure([

        'data' => [

            'id',

            'name',

            'email',

        ],

    ]);
```

---

# Pagination Test

```php
$this->getJson('/api/v1/users')

    ->assertOk()

    ->assertJsonStructure([

        'data',

        'links',

        'meta',

    ]);
```

---

# File Upload

```php
Storage::fake();

$file = UploadedFile::fake()

    ->image('photo.jpg');

$this->post('/photos', [

    'photo' => $file,

]);

Storage::assertExists(...);
```

---

# Refresh Database

```php
uses(
    RefreshDatabase::class
);
```

---

# Good Practices

Always

- Test behavior
- Use factories
- Use RefreshDatabase
- Fake external services
- Test authorization
- Test validation
- Test success cases
- Test failure cases
- Test API responses
- Test queues
- Test notifications
- Test mail
- Test events

---

# Avoid

❌ Hardcoded IDs

❌ Sleeping during tests

❌ Real HTTP requests

❌ Real email delivery

❌ Real file storage

❌ Testing implementation details

❌ Large setup methods

❌ Shared state between tests

❌ Depending on test execution order

---

# Recommended Prompt

When generating Pest tests

- Use Pest syntax.
- Use Laravel Factories.
- Use RefreshDatabase.
- Fake queues, mail, events, notifications, storage, and HTTP requests.
- Test both success and failure scenarios.
- Prefer expressive assertions.
- Produce Laravel 12+, PHP 8.4+, production-ready test code.