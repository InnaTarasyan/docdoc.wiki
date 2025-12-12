# Local Development Guide

This guide explains how to install, run, and build the PrimeDoctors project.

---

## 1. Clone & Install Dependencies
```bash
composer install
cp .env.example .env
php artisan key:generate

2. Database Setup

SQLite is included:

php artisan migrate


Or configure MySQL/PostgreSQL in .env.

3. Frontend Installation
npm install
npm run dev


For production:
npm run build

4. Run the Application

php artisan serve

Vite dev server (auto-refresh):
npm run dev


5. One-Command Bootstrap

composer setup

This performs:

Composer install

Env creation (if missing)

Key generation

Migrations

NPM install + build

6. Testing & Quality Tools

PHPUnit 11

Laravel Pint (formatting)

Laravel Pail (logging/observability)




