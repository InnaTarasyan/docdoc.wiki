# Architecture & Tech Stack

PrimeDoctors is built for fast ingestion and fast search, using a reactive Laravel + Livewire stack.

---

## Backend
- Laravel 12 (PHP 8.2)
- Eloquent ORM
- Controllers + JSON endpoints
- SQLite/MySQL/PostgreSQL support

## Reactive UI
- Livewire 3 components:
  - `app/Livewire/DoctorsDirectory.php`
  - `app/Livewire/OrganizationsDirectory.php`
- Server-driven reactivity for filters, search, pagination

## Frontend
- Vite 7
- Tailwind CSS 4
- Alpine.js for lightweight interactions
- Axios for AJAX submissions

## Build System
- `npm run dev` — Vite dev server
- `npm run build` — production assets
- `composer setup` — full project bootstrap

## Styling
- Tailwind utility-first approach
- Custom gradients & cards
- Mobile-first responsive design
- Accessible controls and navigation

## Data Source
- NPI Registry API v2.1 (CMS/HHS)
- Enforced two-filter rule (state + taxonomy or state + city)
- Automatic pagination and deduplication

## Quality Tools
- PHPUnit 11
- Laravel Pint
- Laravel Pail (logging/observability)
