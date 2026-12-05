# Phase 1 — Custom PHP MVC Library System

A pure PHP 8 + MySQL custom MVC web application (zero external libraries) built for **SENG 494 — Phase 1 (CLO 2.1)**.

## Features
- **MySQL Schema (`database/schema.sql`)**: `books`, `borrowings` (with `FOREIGN KEY (book_id) REFERENCES books(id) ON DELETE CASCADE`), and `users`.
- **Custom MVC Architecture**:
  - Front controller (`public/index.php`) + custom `Router` (`app/Core/Router.php`)
  - Base `Model` (`app/Core/Model.php`) with **PDO prepared statements** throughout
  - Base `Controller` (`app/Core/Controller.php`) with shared `header.php` / `footer.php` layout
  - `BookController` implementing `index`, `show`, `create`, `store`, `edit`, `update`, `delete`
- **Security & Validation**:
  - Server-side validation with error messages and old input preservation
  - Session-based authentication (`AuthController`) protecting `create`, `store`, `edit`, `update`, `delete`
  - CSRF token protection on all `POST` forms
  - Output escaping (`htmlspecialchars`) via `e()` helper everywhere

## Setup Instructions
1. Import `database/schema.sql` into MySQL (via phpMyAdmin or CLI):
   ```bash
   mysql -u root -p < database/schema.sql
   ```
2. Configure database credentials in `config/database.php` (see `config/database.example.php`).
3. Start the built-in PHP server from `public/`:
   ```bash
   php -S localhost:8000 -t public
   ```
4. Open `http://localhost:8000/books` in your browser.

## Demo Credentials
- **Admin**: `admin@library.test` / `password`
- **User**: `user@library.test` / `password`
