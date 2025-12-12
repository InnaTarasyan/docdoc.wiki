# Artisan Import Commands

PrimeDoctors includes production-grade commands that ingest NPI Registry data.

All commands follow:
- Two-filter rule (state + taxonomy OR state + city)
- Max page size = 200
- Skip-based pagination
- 1s delay between pages
- Idempotent upserts

---

## import:doctors

**Example:**
```bash
php artisan import:doctors --state=CA --taxonomy="family medicine,cardiology" --city="Los Angeles" --limit=200
