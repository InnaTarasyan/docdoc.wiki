# Public Pages & User Flows

PrimeDoctors provides a fully responsive public-facing healthcare directory with rich search and browsing experiences.

---

## `/` — Home
- Mobile-first hero search with specialty picker
- Desktop autocomplete for quick doctor/org lookup
- Featured doctors and organizations
- Popular specialties grid linking to filtered doctor pages
- Testimonials, articles, offer section, mobile-app promo
- Partner and trust elements

---

## `/search`
- Unified search across doctors, organizations, and specialties
- AJAX-enabled (`ajax-filter-form`)
- Results dynamically injected into `#search-results`
- Querystring preserved for sharable URLs and SEO
- Graceful empty states

---

## `/doctors`
Filters:
- `q` (name, taxonomy, organization)
- `state`
- `city`
- `specialty`
- `gender`

Features:
- AJAX list updates (HTML partials + pagination info)
- JSON responses supported for API-like usage
- Mobile-friendly layout with top and side filters
- Pagination: 20 per page
- Quick-filter chips (e.g., Dermatology, Pediatrics)

---

## `/doctors/{doctor}`
- Full doctor profile: name, taxonomy, gender, NPI, organization, city/state
- Booking and message modals (UI demo)
- Reviews: submit rating + comment via AJAX
- Reviews list refreshes automatically on success
- Related doctors: same specialty + nearby city

---

## `/organizations`
- Directory for NPI-2 entities
- Filters: `q`, state, city, specialty
- AJAX rendering with updated city filter options
- Cards include phone, city/state, specialty affinities

---

## `/organizations/{organization}`
- Organization profile page
- Contact info, location, specialties, gallery
- “Doctors at this organization” list
- Nearby clinics and doctors
- Mobile bottom action bar for quick booking

---

## `/specialties`
- Paginated grid (36 per page)
- Taxonomy codes + descriptions
- Each card links into `/doctors?specialty=...`
- Responsive and tap-friendly for mobile

---

## `/about`
- Owner introduction
- Overview of stack and architecture
- Purpose of project and transparency notes

---

## `/privacy-policy` & `/terms-of-use`
- Fully styled legal documents
- “Last updated” timestamp on each page
- Sections covering data use, rights, cookies, disclaimers
