# Phase 2 — Laravel Library Management System

Built with **Laravel 11** for **SENG 494 — Phase 2 (CLO 2.2)**.

## Features
- **Migrations, Seeders & Eloquent Relationships**:
  - `Book` `hasMany(Borrowing::class)`
  - `Borrowing` `belongsTo(Book::class)` and `belongsTo(User::class)`
  - `User` `hasMany(Borrowing::class)` with `role` (`admin` / `user`)
  - `DatabaseSeeder` seeds admin & user accounts, 12 books, and sample borrowings
- **Resource Controllers & Validation**:
  - `BookController` and `BorrowingController` registered with `Route::resource(...)`
  - Form Request validation: `StoreBookRequest`, `UpdateBookRequest`, `StoreBorrowingRequest`, `UpdateBorrowingRequest`
  - Pagination on both Books (`paginate(8)`) and Borrowings (`paginate(10)`)
- **Blade Layouts & Components**:
  - Shared layout `resources/views/layouts/app.blade.php`
  - 3 reusable Blade components: `<x-book-card>`, `<x-alert>`, `<x-status-badge>`
  - All forms include `@csrf`, `@method(...)`, and `old()` input preservation
- **Authentication, Roles & File Upload**:
  - Laravel Breeze-style session authentication (`login`, `register`, `logout`)
  - `AdminMiddleware` (`admin`) protecting book `create`, `store`, `edit`, `update`, `destroy` routes
  - Book cover image upload stored via `Storage::disk('public')` (`covers/`) with automatic cleanup on update/delete
- **Bonus (+0.5) AJAX Live Search**:
  - Instant search on `/books` using `fetch()` against `GET /books/search?q=...` without page reload

## Setup Instructions
```bash
cd phase2-laravel
composer install
cp .env.example .env
php artisan key:generate
php artisan storage:link
php artisan migrate --seed
php artisan serve
```
Open `http://127.0.0.1:8000`.

## Demo Credentials
- **Admin**: `admin@library.test` / `password`
- **User**: `user@library.test` / `password`
