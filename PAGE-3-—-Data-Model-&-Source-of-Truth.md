# Data Model & Source of Truth

PrimeDoctors models NPI data into four main entities.

---

## Doctors (`App\Models\Doctor`)
- NPI-1 providers
- Name, NPI, taxonomy, gender
- Organization name
- City, state
- Relationship: Reviews

## Organizations (`App\Models\Organization`)
- NPI-2 entities
- Name, location, phone
- Inferred specialties from linked doctors

## Specialties (`App\Models\Specialty`)
- Taxonomy codes + full descriptions
- Populated during doctor/org imports

## Reviews (`App\Models\Review`)
- Rating, comment, name
- Linked to doctors only

---

## Source of Truth
All data comes from the **NPI Registry API**:

- All entities ingested via custom Artisan commands  
- Data validated, paginated, normalized, and upserted  
- Idempotent refreshes ensure consistency  
