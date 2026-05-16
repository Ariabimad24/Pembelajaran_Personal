# Laravel Validation Cheat Sheet

Referensi cepat aturan validasi Laravel — dari yang basic sampai advanced. Disusun berdasarkan **kapan dipakai**, bukan abjad.

---

## 1. Dasar yang Wajib Hafal

### Required & Nullable

```php
'title' => 'required',           // wajib ada, nggak boleh null/empty
'note' => 'nullable',             // boleh null (skip rule lain kalau null)
'desc' => 'nullable|string|max:500', // kalau diisi, harus string max 500
```

**Kapan dipakai:** `nullable` wajib buat field opsional yang masih perlu rule lain saat diisi. Tanpa `nullable`, kalau field-nya null tapi ada rule `string`, validasi gagal.

### Tipe Data

```php
'name' => 'string|max:255',
'age' => 'integer',
'price' => 'numeric',         // integer + desimal
'is_active' => 'boolean',     // nerima true/false/1/0/"1"/"0"
'tags' => 'array',
'birthdate' => 'date',
'event_at' => 'date_format:Y-m-d H:i:s', // format spesifik
```

### Range Angka & String

```php
'age' => 'integer|min:17|max:99',
'username' => 'string|min:3|max:20',
'rating' => 'integer|between:1,5',  // shortcut min+max
'tags' => 'array|size:3',           // array harus 3 item
```

`min`/`max` cerdas:
- String → cek panjang karakter
- Integer/numeric → cek nilai
- Array → cek jumlah item
- File → cek ukuran (KB)

---

## 2. String — Format Spesifik

```php
'email' => 'email:rfc',                    // format email valid (RFC)
'email' => 'email:rfc,dns',                // + cek domain beneran (jangan di test)
'website' => 'url',                        // URL valid
'phone' => 'regex:/^08[0-9]{8,11}$/',     // pakai regex
'slug' => 'alpha_dash',                    // huruf, angka, dash, underscore
'username' => 'alpha_num',                 // huruf + angka aja
'name' => 'alpha',                         // huruf doang
'code' => 'uppercase',                     // harus huruf besar semua
'ip' => 'ip',                              // IP address valid
'uuid' => 'uuid',                          // UUID valid
'password' => 'confirmed',                 // butuh field password_confirmation
```

**Cheat code regex umum:**

```php
// Nomor HP Indonesia
'phone' => 'regex:/^(\+62|62|0)8[1-9][0-9]{6,10}$/',

// NIM (contoh: 0110223228)
'nim' => 'regex:/^[0-9]{10}$/',

// Slug URL-friendly
'slug' => 'regex:/^[a-z0-9]+(?:-[a-z0-9]+)*$/',
```

---

## 3. Database — Unique & Exists

### Exists (untuk Foreign Key)

```php
// Basic — paling sering dipakai
'customer_id' => 'required|exists:users,id',

// Dengan kondisi tambahan (misal cuma user role customer)
'customer_id' => [
    'required',
    Rule::exists('users', 'id')->where('role', 'customer'),
],
```

**Wajib import:** `use Illuminate\Validation\Rule;`

### Unique (cegah duplikat)

```php
// Saat CREATE — cek ke seluruh tabel
'email' => 'required|email|unique:users,email',

// Saat UPDATE — exclude record yang lagi di-edit
'email' => [
    'required',
    'email',
    Rule::unique('users', 'email')->ignore($this->user->id),
],

// Soft delete? Tambah whereNull
'email' => [
    Rule::unique('users', 'email')->whereNull('deleted_at'),
],
```

**Cheat code untuk Form Request update:**

```php
// Otomatis ambil ID dari route binding
Rule::unique('users')->ignore($this->route('user')),
```

---

## 4. Authorization & Kepemilikan

Ini bagian penting yang sering kelewat junior. Validasi format ≠ validasi kepemilikan.

### Pattern 1: `exists` dengan kondisi user

Cuma terima ID yang **dimiliki user yang lagi login**:

```php
'book_id' => [
    'required',
    Rule::exists('books', 'id')->where(function ($query) {
        $query->where('user_id', auth()->id());
    }),
],
```

**Kapan dipakai:** user mau update/delete resource. Pastikan dia cuma bisa pegang punyanya sendiri.

### Pattern 2: Form Request `authorize()` method

Cek di lapisan request, sebelum masuk controller:

```php
public function authorize(): bool
{
    // Contoh: cuma owner yang boleh update
    return $this->user()->id === $this->route('book')->user_id;
}
```

Kalau `false` → otomatis 403 "This action is unauthorized."

### Pattern 3: Policy (paling clean buat aturan kompleks)

```php
// app/Policies/BookPolicy.php
public function update(User $user, Book $book): bool
{
    return $user->id === $book->user_id || $user->role === 'admin';
}

// Di controller
public function update(Request $request, Book $book)
{
    $this->authorize('update', $book);
    // ...
}
```

**Kapan pakai apa:**

| Kebutuhan | Pakai |
|-----------|-------|
| Validasi field input (FK + ownership) | `Rule::exists` with condition |
| Cek per request (sebelum logic) | Form Request `authorize()` |
| Aturan kompleks reusable | Policy |
| Cek role saja | Middleware `role` |

---

## 5. Conditional Rules

Validasi yang berubah tergantung field lain.

### `required_if` family

```php
// Wajib kalau field lain bernilai tertentu
'reason' => 'required_if:status,rejected',

// Wajib kalau field lain TIDAK bernilai tertentu
'reason' => 'required_unless:status,approved',

// Wajib kalau field lain ADA
'shipping_address' => 'required_with:product_id',

// Wajib kalau SEMUA field lain ada
'a' => 'required_with_all:b,c',

// Wajib kalau field lain TIDAK ada
'guest_name' => 'required_without:user_id',
```

**Contoh nyata:** form pembatalan order

```php
'status' => 'required|in:pending,paid,cancelled',
'cancel_reason' => 'required_if:status,cancelled|string|min:10',
```

### `sometimes` (validasi cuma kalau field-nya ada)

```php
'avatar' => 'sometimes|image|max:2048',
```

Beda sama `nullable`:
- `nullable` → field harus ada di request, boleh null
- `sometimes` → field boleh nggak ada sama sekali

---

## 6. List Pilihan

```php
'status' => 'in:pending,paid,cancelled',     // harus salah satu
'status' => 'not_in:banned,deleted',         // tidak boleh nilai ini
'role' => Rule::in(['admin', 'customer']),   // versi Rule class
```

**Cheat:** kalau pilihannya datang dari enum/constant, pakai Rule:

```php
'status' => ['required', Rule::in(OrderStatus::values())],
```

---

## 7. Array & Nested Validation

### Validasi tiap item array

```php
'tags' => 'required|array|min:1',
'tags.*' => 'string|max:20',  // tiap item array
```

### Array of object (nested)

```php
'items' => 'required|array|min:1',
'items.*.book_id' => 'required|exists:books,id',
'items.*.quantity' => 'required|integer|min:1',
'items.*.price' => 'required|numeric|min:0',
```

**Contoh nyata:** order dengan banyak item

```json
{
  "items": [
    {"book_id": 1, "quantity": 2, "price": 50000},
    {"book_id": 5, "quantity": 1, "price": 75000}
  ]
}
```

### `distinct` (mencegah duplikat dalam array)

```php
'items.*.book_id' => 'distinct',  // book_id nggak boleh duplikat
```

---

## 8. File Upload

```php
'avatar' => 'required|file|max:2048',          // max 2MB
'avatar' => 'required|image|max:2048',         // wajib gambar
'avatar' => 'required|image|mimes:jpg,png,webp|dimensions:min_width=100,max_width=2000',
'document' => 'required|mimes:pdf,docx|max:5120',
```

**Cheat code combo umum:**

```php
// Avatar/profile picture
'avatar' => 'nullable|image|mimes:jpg,jpeg,png,webp|max:2048',

// Dokumen (KTP, ijazah)
'document' => 'required|file|mimes:pdf,jpg,png|max:5120',

// Multiple file
'photos' => 'required|array|max:5',
'photos.*' => 'image|mimes:jpg,png|max:2048',
```

---

## 9. Tanggal & Waktu

```php
'event_date' => 'required|date',
'event_date' => 'required|date|after:today',         // setelah hari ini
'event_date' => 'required|date|after:tomorrow',
'event_date' => 'required|date|before:2026-12-31',
'end_date' => 'required|date|after_or_equal:start_date', // bandingin field

// Format spesifik
'event_at' => 'date_format:Y-m-d H:i:s',
```

**Cheat code booking system:**

```php
'check_in' => 'required|date|after_or_equal:today',
'check_out' => 'required|date|after:check_in',
```

---

## 10. Password (Laravel 9+)

```php
use Illuminate\Validation\Rules\Password;

'password' => ['required', 'confirmed', Password::defaults()],

// Custom rules
'password' => ['required', Password::min(8)
    ->letters()
    ->mixedCase()
    ->numbers()
    ->symbols()
    ->uncompromised(), // cek di pwned password DB
],
```

**Cheat code production:**

```php
// Set sekali di AppServiceProvider boot()
Password::defaults(function () {
    return Password::min(8)->letters()->numbers();
});

// Lalu di mana-mana cukup:
'password' => ['required', 'confirmed', Password::defaults()],
```

---

## 11. Custom Error Messages

### Per field (di dalam Form Request)

```php
public function messages(): array
{
    return [
        'email.required' => 'Email wajib diisi bro.',
        'email.email' => 'Format email salah.',
        'customer_id.exists' => 'Customer tidak ditemukan.',
        'items.*.book_id.exists' => 'Salah satu buku tidak valid.',
    ];
}

public function attributes(): array
{
    return [
        'customer_id' => 'pelanggan',
        'book_id' => 'buku',
    ];
}
```

---

## 12. Form Request — Pattern Lengkap

Template lengkap yang sering dipakai:

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class StoreTransactionRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->role === 'customer';
    }

    public function rules(): array
    {
        return [
            'order_number' => ['required', 'string', 'unique:transactions'],
            'book_id' => [
                'required',
                Rule::exists('books', 'id')->where('is_available', true),
            ],
            'quantity' => ['required', 'integer', 'min:1', 'max:100'],
            'shipping_address' => ['required', 'string', 'max:500'],
            'notes' => ['nullable', 'string', 'max:1000'],
        ];
    }

    public function messages(): array
    {
        return [
            'book_id.exists' => 'Buku tidak tersedia atau sudah habis.',
        ];
    }

    // BONUS: manipulasi data sebelum validasi
    protected function prepareForValidation(): void
    {
        $this->merge([
            'order_number' => 'ORD-' . strtoupper(uniqid()),
            'customer_id' => auth()->id(),
        ]);
    }
}
```

---

## 13. Cheat Code Lanjutan

### `bail` — stop di error pertama

```php
'email' => 'bail|required|email|unique:users',
// Kalau required gagal, nggak lanjut cek email & unique
```

Berguna buat hemat query DB di field yang berat.

### `prohibited_*` — kebalikan `required_*`

```php
'admin_note' => 'prohibited_unless:role,admin', // cuma admin yang boleh isi
'discount' => 'prohibited_if:status,cancelled',
```

### Validate nested dari controller

```php
$validated = $request->validate([
    'user.name' => 'required|string',
    'user.email' => 'required|email',
]);
```

### Get cuma field tertentu setelah validasi

```php
$data = $request->validated();           // semua field tervalidasi
$data = $request->only(['name', 'email']); // pilih field
$data = $request->safe()->except(['password']); // exclude
```

---

## 14. Cheat Code Anti-Bug Junior

| Bug | Solusi |
|-----|--------|
| Validation lewat tapi DB tetap bug | Tambah foreign key di migration, jangan andalkan `exists` doang |
| `email:dns` gagal di test | Pakai `email:rfc` di test, `email:rfc,dns` di production |
| Update validation `unique` selalu gagal | Pakai `Rule::unique()->ignore($id)` |
| Lupa import `Rule::` | `use Illuminate\Validation\Rule;` |
| Form Request 403 misterius | Cek `authorize()` — default-nya `false` |
| `nullable` vs `sometimes` ketuker | `nullable` = field ada tapi null OK; `sometimes` = field boleh nggak ada |
| `numeric` buat ID | Pakai `integer` — `numeric` nerima desimal |
| Validasi ownership cuma di controller | Pindah ke Policy biar reusable |

---

## 15. Quick Reference — Combo Sering Dipakai

```php
// User registration
'name' => 'required|string|max:255',
'email' => 'required|email:rfc|unique:users,email',
'password' => ['required', 'confirmed', Password::min(8)],

// Update profile
'name' => 'required|string|max:255',
'email' => ['required', 'email', Rule::unique('users')->ignore($this->user()->id)],
'avatar' => 'nullable|image|max:2048',

// Foreign key + ownership
'category_id' => [
    'required',
    Rule::exists('categories', 'id')->where('user_id', auth()->id()),
],

// Money / harga
'price' => 'required|numeric|min:0|max:999999999',
'discount' => 'nullable|integer|between:0,100',

// Pagination param
'per_page' => 'integer|between:1,100',
'page' => 'integer|min:1',

// Search
'q' => 'nullable|string|max:100',
'sort' => 'nullable|in:newest,oldest,popular',
```

---

## Penutup

**Aturan emas:**

1. Selalu validate di **Form Request**, bukan controller (cleaner & reusable).
2. Selalu pakai **`Rule::class`** untuk validasi yang dinamis (`exists`, `unique`).
3. Untuk **kepemilikan**, pisahin: format pakai `exists`, otorisasi pakai Policy.
4. Buat **API**, selalu set `Accept: application/json` di client biar dapet error JSON yang rapi.

Cheat sheet ini cover ~95% kebutuhan validasi di project Laravel real. Sisanya custom rule — tapi itu cerita lain.
