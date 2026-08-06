# System Architecture

## Overview

```
┌─────────────────────────────────────────────────────┐
│                    CLIENTS                          │
│                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────┐ │
│  │   Web App    │  │  Mobile App  │  │  Tracking │ │
│  │   (Admin)    │  │   (Driver)   │  │   Link    │ │
│  │React+Vite+TW │  │React Native  │  │  (B2B)   │ │
│  └──────┬───────┘  └──────┬───────┘  └─────┬─────┘ │
└─────────┼─────────────────┼────────────────┼────────┘
          │                 │                │
          └─────────────────┼────────────────┘
                            │  HTTPS / REST API
┌───────────────────────────▼────────────────────────┐
│                   BACKEND                          │
│           ASP.NET Core (C#) — Modular Monolith     │
│                                                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐ │
│  │  Auth    │  │Companies │  │    Drivers       │ │
│  └──────────┘  └──────────┘  └──────────────────┘ │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐ │
│  │  Orders  │  │  Routes  │  │    Tracking      │ │
│  └──────────┘  └──────────┘  └──────────────────┘ │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐ │
│  │Notifications│ │ Reports │  │    Imports       │ │
│  └──────────┘  └──────────┘  └──────────────────┘ │
└───────────────────────────┬────────────────────────┘
                            │
┌───────────────────────────▼────────────────────────┐
│                   SUPABASE                         │
│                                                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐ │
│  │PostgreSQL│  │Realtime  │  │    Storage       │ │
│  │  (data)  │  │(tracking)│  │  (POD photos)    │ │
│  └──────────┘  └──────────┘  └──────────────────┘ │
│  ┌──────────┐                                      │
│  │   Auth   │                                      │
│  │  (JWT)   │                                      │
│  └──────────┘                                      │
└────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────┐
│            FILE WATCHER AGENT (Operator PC)        │
│                                                    │
│  Monitors folder → detects Excel change            │
│  Reads data → sends to backend via REST API        │
│  Built in C# — runs as background service          │
└───────────────────────┬────────────────────────────┘
                        │ HTTPS
                        ▼
                   Backend API

┌────────────────────────────────────────────────────┐
│               EXTERNAL SERVICES                    │
│                                                    │
│  ┌──────────────┐  ┌──────────────────────────┐   │
│  │ Google Maps  │  │   SendGrid / Twilio       │   │
│  │  (geocoding  │  │  (emails + WhatsApp/SMS)  │   │
│  │ + navigation)│  └──────────────────────────┘   │
│  └──────────────┘                                  │
└────────────────────────────────────────────────────┘
```

---

## Real-time Data Flow

```
Driver moves
  └── Mobile app sends coordinates to backend (every 10s)
  └── Backend saves to DRIVER_LOCATIONS table
  └── Supabase Realtime notifies all subscribers
  └── Admin map updates automatically
  └── B2B client tracking link updates automatically
```

---

## Multi-tenancy

Each company that subscribes to the SaaS has its own isolated data.
Every table includes a `company_id` foreign key.
The backend validates that every request only accesses data belonging
to the authenticated company.

```
Request → Auth middleware → Extract company_id from JWT
       → All queries filter by company_id automatically
```

---

## Security Layers

```
1. HTTPS everywhere — no plain HTTP
2. JWT authentication — Supabase Auth issues tokens
3. company_id scoping — users can only see their own data
4. Role-based access — admin vs operator vs driver
5. Signed URLs — delivery photos are not publicly accessible
6. API rate limiting — prevents abuse
7. Input validation — all inputs validated before processing
8. Tracking token — B2B tracking links use one-time tokens with expiry
```

---

## Modular Monolith Structure

```
src/api/
├── Modules/
│   ├── Auth/
│   │   ├── Controllers/
│   │   ├── Services/
│   │   ├── Models/
│   │   └── Auth.Module.cs
│   ├── Companies/
│   ├── Drivers/
│   ├── Vehicles/
│   ├── Orders/
│   ├── Routes/
│   ├── Tracking/
│   ├── Notifications/
│   ├── Reports/
│   └── Imports/
├── Shared/
│   ├── Middleware/
│   ├── Exceptions/
│   └── Extensions/
└── Program.cs
```

Each module owns its own:
- Controllers (HTTP endpoints)
- Services (business logic)
- Models (data transfer objects)
- No module reaches into another module's internals — communication via interfaces only.
