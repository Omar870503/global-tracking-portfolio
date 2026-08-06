# Tech Stack

## Backend — ASP.NET Core (C#)

**Why:** Developer has intermediate C# experience. .NET is robust, well-documented,
and has excellent tooling for building REST APIs. Strong typing helps catch errors early.

**Pattern:** Modular Monolith — single deployable unit organized by business modules.
Each module is self-contained and can be extracted as a microservice in the future.

**Modules:**
- `Auth` — authentication and authorization
- `Companies` — multi-tenant company management
- `Drivers` — driver management
- `Vehicles` — fleet management
- `Orders` — order management and Excel import
- `Routes` — route planning and dispatching
- `Tracking` — real-time location tracking
- `Notifications` — email and WhatsApp notifications
- `Reports` — report generation
- `Imports` — File Watcher agent communication

---

## Frontend Web — React + Vite + TailwindCSS

**Why React:** Industry standard for SPAs. Large ecosystem, great community support.
Shares knowledge with React Native (mobile app).

**Why Vite:** Much faster than Create React App. Better developer experience,
faster hot reload, optimized production builds.

**Why TailwindCSS:** Utility-first CSS. Fast to write, consistent design system,
no context switching between CSS files and components.

---

## Mobile App — React Native

**Why:** Developer will already know React from the web app.
Code sharing between web and mobile (hooks, services, utilities).
Single codebase for iOS and Android.

---

## Database — Supabase (PostgreSQL)

**Why Supabase:** Provides PostgreSQL + Auth + Realtime + Storage out of the box.
Eliminates the need to build these features from scratch.

**Why PostgreSQL:** Developer wants to learn PostgreSQL specifically.
Powerful, open source, industry standard for relational data.

**Supabase features used:**
- `PostgreSQL` — main relational database
- `Realtime` — live driver location updates pushed to frontend
- `Storage` — delivery proof photos (POD)
- `Auth` — user authentication (JWT tokens)

---

## File Watcher Agent — C#

**Why C#:** Same language as the backend. Runs as a lightweight background service
on the operator's PC. Monitors the SAP-exported Excel file and sends data to the
backend API automatically.

**Future:** Will be replaced by a direct SAP integration when the client is ready.

---

## External Services

| Service | Purpose | Cost model |
|---|---|---|
| Google Maps API | Geocoding + map display + navigation | Pay per use |
| SendGrid | Transactional emails (delivery notifications) | Free up to 100/day |
| Twilio | WhatsApp / SMS notifications | Pay per use |

---

## Testing — TDD (Red → Green → Refactor)

**Methodology:** Test-Driven Development — tests are written BEFORE production code.
No production code is written without a failing test that justifies it.

**Cycle:**
```
1. RED    → write the test first (it fails — the code doesn't exist yet)
2. GREEN  → write the minimum code to make the test pass
3. REFACTOR → improve the code without breaking the test
```

| Layer | Runner | Purpose |
|---|---|---|
| Unit — Backend (C#) | xUnit | Business logic, services, domain rules |
| Mocking — Backend (C#) | Moq | Simulate dependencies (DB, external services) |
| Integration — Backend (C#) | xUnit + WebApplicationFactory | HTTP endpoints, real database |
| Unit — Frontend (React) | Vitest + React Testing Library | Component behavior |
| Unit — Mobile (React Native) | Jest + React Native Testing Library | Component and hook logic |
| E2E | Playwright | Full user flows (Admin, Driver, B2B Client) |

---

## Hosting

| Component | Platform | Cost |
|---|---|---|
| Backend API | Railway | ~$10 USD/month |
| Frontend Web | Vercel | Free |
| Database | Supabase | Free tier → $25/month |
| Mobile App | App Store + Google Play | $99/year + $25 one-time |
