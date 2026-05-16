# Factory & Seeder — Cheat Sheet

## Bikin Data dengan Factory

```php
// 1 record
User::factory()->create();

// Banyak record
User::factory()->count(5)->create();

// Override field tertentu saat bikin
User::factory()->create(['email' => 'admin@test.com']);

// Bikin tanpa simpan ke DB (buat unit test)
User::factory()->make();
```

---

## State — Variasi Data Tanpa Bikin Factory Baru

**Masalah:** Kamu butuh user dengan `role = 'admin'`, tapi cuma beda 1 kolom dari user biasa. Bikin `AdminUserFactory` baru terasa berlebihan.

**Solusi:** State. Method di factory yang nge-override field tertentu dari `definition()` default.

```php
class UserFactory extends Factory
{
    public function definition(): array
    {
        return [
            'name' => fake()->name(),
            'email' => fake()->unique()->safeEmail(),
            'role' => 'user',
            'is_active' => true,
        ];
    }

    public function admin(): static
    {
        return $this->state(fn () => ['role' => 'admin']);
    }

    public function customer(): static
    {
        return $this->state(fn () => ['role' => 'customer']);
    }

    public function inactive(): static
    {
        return $this->state(fn () => ['is_active' => false]);
    }

    public function unverified(): static
    {
        return $this->state(fn () => ['email_verified_at' => null]);
    }
}
```

**Pemakaian — bisa di-chain:**

```php
User::factory()->admin()->create();
User::factory()->customer()->count(5)->create();
User::factory()->admin()->inactive()->create(); // gabung beberapa state
```

**Kapan pakai state vs factory baru:**
- **State** → bedanya cuma override beberapa field, logic bikin datanya sama.
- **Factory baru** → bedanya jauh, perlu logic setup lain (auto-bikin record di tabel relasi, dll).

---

## State Pakai Data Dinamis dari Field Lain

Kalau state butuh data dari field yang udah dihitung di `definition()`:

```php
public function premium(): static
{
    return $this->state(fn (array $attributes) => [
        'subscription_ends_at' => now()->addYear(),
        'username' => strtolower($attributes['name']) . '_premium',
    ]);
}
```

Parameter `$attributes` itu hasil dari `definition()` yang udah dijalanin duluan.

---

## Bikin Data dengan Relasi

```php
// 1 user, otomatis bikin 3 transaksi miliknya
User::factory()
    ->has(Transaction::factory()->count(3))
    ->create();

// Versi terbalik — bikin transaksi, otomatis bikin user-nya
Transaction::factory()
    ->for(User::factory())
    ->create();
```

`has()` untuk relasi `hasMany`/`hasOne`, `for()` untuk `belongsTo`.

---

## Seeder — Jalan Berurutan

```php
class DatabaseSeeder extends Seeder
{
    public function run(): void
    {
        // Bikin 1 admin spesifik
        User::factory()->admin()->create([
            'email' => 'admin@booksales.test',
        ]);

        // Bikin 10 customer
        User::factory()->customer()->count(10)->create();

        // Lanjut seeder lain
        $this->call([
            BookSeeder::class,
            TransactionSeeder::class,
        ]);
    }
}
```

**Jalankan:**

```bash
php artisan db:seed                    # jalanin DatabaseSeeder
php artisan db:seed --class=BookSeeder # jalanin seeder spesifik
php artisan migrate:fresh --seed       # reset DB + migrate + seed
```

---

## Trik Performa — Hash Sekali, Pakai Banyak

Ini yang ada di `UserFactory` default Laravel:

```php
protected static ?string $password;

public function definition(): array
{
    return [
        // ...
        'password' => static::$password ??= Hash::make('password'),
    ];
}
```

`Hash::make()` mahal (bcrypt sengaja lambat). Trik `static::$password ??=` bikin hashing cuma jalan sekali walau kamu seed 1000 user. Semua user hasilnya punya hash sama — aman buat testing, **jangan dipake di production**.

---

## Sequence — Variasi Berurutan

Kalau butuh data berbeda secara berurutan (bukan random):

```php
use Illuminate\Database\Eloquent\Factories\Sequence;

User::factory()
    ->count(6)
    ->state(new Sequence(
        ['role' => 'admin'],
        ['role' => 'customer'],
    ))
    ->create();
// Hasilnya: admin, customer, admin, customer, admin, customer
```

Berguna buat memastikan dataset punya proporsi yang jelas, bukan sekadar random.
