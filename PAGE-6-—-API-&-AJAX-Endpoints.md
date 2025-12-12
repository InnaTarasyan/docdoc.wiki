# API & AJAX Endpoints

PrimeDoctors exposes lightweight, high-performance API endpoints used for autocomplete, filtering, and AJAX-based rendering.

---

## Autocomplete

### Doctors autocomplete

GET /api/search/doctors

Returns up to 10 relevant matches (boosting exact/prefix matches).

---

### Unified autocomplete


GET /api/search/autocomplete

Returns mixed results:
- doctors  
- organizations  
- specialties  

Each item includes:
- label
- type (doctor/org/specialty)
- URL

---

## Directory Rendering (JSON)

These endpoints provide HTML partials + metadata for AJAX filtering.


GET /search
GET /doctors
GET /organizations


Return structure:
- `html` — rendered list/partial  
- `cities` — updated city options (dependent on filters)  
- `pagination` — current/total page info  
- `canonical_url` — clean shareable URL  

---

## Reviews

POST /doctors/{doctor}/reviews


Payload:
- rating  
- comment  
- name  

Response:
- updated reviews HTML  
- success message  
