# Global Tracking

> B2B logistics route tracking SaaS platform for Chilean SMEs.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![.NET](https://img.shields.io/badge/.NET_8-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![React Native](https://img.shields.io/badge/React_Native-61DAFB?logo=react&logoColor=black)](https://reactnative.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)](https://supabase.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

---

## What is this?

A complete logistics management solution that allows companies to plan delivery routes, track drivers in real time, and give B2B clients visibility into their deliveries — all from a modern web platform and a mobile app for drivers.

**This repository contains the project documentation and architecture.** The source code is maintained in a [private repository](https://github.com/Omar870503/Global-Tracking).

---

## The Problem

Chilean SMEs with delivery fleets (2–50 vehicles) rely on manual processes: spreadsheets, phone calls, and WhatsApp messages to track deliveries. Existing solutions like SimpliRoute and Drivin target larger enterprises, leaving SMEs underserved.

## The Solution

A SaaS platform that digitizes the entire delivery workflow:

| Who | Platform | What they do |
|-----|----------|--------------|
| **Admin / Operator** | Web App | Plans routes, monitors deliveries in real time, manages fleet and drivers |
| **Driver** | Mobile App | Receives assigned route, navigates to stops, closes visits with photo evidence |
| **B2B Client** | Tracking Link | Tracks their delivery in real time — no login required |

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                    CLIENTS                          │
│                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────┐ │
│  │   Web App    │  │  Mobile App  │  │  Tracking │ │
│  │   (Admin)    │  │   (Driver)   │  │   Link    │ │
│  │React+Vite+TW │  │React Native  │  │  (B2B)    │ │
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
│  │Notificat.│  │ Reports  │  │    Imports       │ │
│  └──────────┘  └──────────┘  └──────────────────┘ │
└───────────────────────────┬────────────────────────┘
                            │
┌───────────────────────────▼────────────────────────┐
│                   SUPABASE                         │
│  PostgreSQL · Realtime · Storage · Auth (JWT)      │
└────────────────────────────────────────────────────┘
```

**Pattern:** Modular Monolith — single deployable unit organized by business modules. Each module is self-contained and can be extracted as a microservice in the future.

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **Backend** | ASP.NET Core (C#) | Strong typing, excellent tooling, robust for REST APIs |
| **Frontend Web** | React + Vite + TailwindCSS | Industry standard SPA, fast builds, utility-first CSS |
| **Mobile App** | React Native | Shared knowledge with web, single codebase for iOS/Android |
| **Database** | Supabase (PostgreSQL) | PostgreSQL + Auth + Realtime + Storage out of the box |
| **Realtime** | Supabase Realtime + SignalR | Live driver location updates via WebSocket |
| **Testing** | xUnit, Vitest, Jest, Playwright | TDD methodology across all layers |

---

## Key Features

### Real-time Tracking
- Driver GPS reported every 10–30 seconds
- SignalR WebSocket broadcasts to all connected clients
- Multi-tenant isolation — each company only sees their own drivers

### Geofencing
- Automatic arrival detection using Haversine formula
- 50-meter radius around delivery points
- Auto-transitions order status: `InProgress → Arrived`

### B2B Client Tracking
- Unique hashed token per delivery — no login required
- Real-time map with driver position and ETA
- Automatic email/WhatsApp notifications on status changes

### Multi-tenancy
- Every table includes `company_id` foreign key
- JWT-based authentication with role-based access (Admin, Operator, Driver)
- Complete data isolation between companies

### SAP Integration
- File Watcher agent monitors SAP Excel exports automatically
- Zero friction for operators — data appears in the app without manual upload
- Stepping stone toward direct SAP API integration

---

## Mobile App (driver and monitoring)

The driver does the real work on a phone, so the mobile app is not a companion viewer: it is where a route is started and every visit is closed. Built with **Expo + React Native + TypeScript**, against the same REST API as the web app.

| Screen | Role | What it does |
|--------|------|--------------|
| Login | All | Session with rotating refresh tokens stored in Expo SecureStore |
| Today's route | Driver | Active routes for the day; completed ones drop out of the list |
| Route detail | Driver | Stops in delivery order and the **start route** action |
| Visit detail | Driver | Address, contact, time window, and the closing flow |
| Driver map | Driver | Own position plus the stops of the active route |
| Fleet map | Admin / Operator | Live positions of every driver, fed by SignalR instead of polling |
| Route history | Admin / Operator | Paginated replay of a route's recorded positions |

**Route start is enforced, not cosmetic:** the button is available only when the route is startable *and* assigned to the authenticated driver, and the API enforces the same rule.

**Closing a visit requires evidence:** per-guide typed photo slots (delivery, signed document, failure), the company's own failure-reason catalog, and delivery gated on guide verification with driver confirmation.

**Stop order has two fields:** an administrator-fixed slot that the driver can never move, and the effective position that the driver can reorder. Automatic sequencing is deterministic — nearest neighbor plus a bounded 2-opt that respects fixed anchors — so the same input always yields the same route.

Details: [Mobile app](docs/mobile.md) · [Mobile auth](docs/mobile-auth.md) · [Stop sequencing contract](docs/mobile-route-sequencing.md)

---

## Database Design

```
COMPANIES
    ├── USERS (admins/operators)
    ├── VEHICLES
    ├── DRIVERS
    ├── ORDERS
    │       └── ROUTE_STOPS
    │               ├── STOP_EVIDENCES (photos)
    │               ├── STOP_FAILURES
    │               └── TRACKING_TOKENS
    └── ROUTES
            ├── DRIVER_LOCATIONS
            └── ROUTE_STOPS
```

All primary keys are UUID — safe for public URLs, no information leakage. Full schema in [docs/DATABASE.md](docs/DATABASE.md).

---

## Security Layers

1. **HTTPS everywhere** — no plain HTTP
2. **JWT authentication** — Supabase Auth issues tokens
3. **company_id scoping** — users can only see their own data
4. **Role-based access** — admin vs operator vs driver
5. **Signed URLs** — delivery photos are not publicly accessible
6. **API rate limiting** — prevents abuse
7. **Input validation** — all inputs validated before processing
8. **Tracking tokens** — B2B links use one-time tokens with expiry

---

## Architecture Decision Records

Key decisions documented with full rationale and trade-offs:

| ADR | Decision | Status |
|-----|----------|--------|
| [ADR-001](docs/DECISIONS.md#adrs-001--modular-monolith-over-microservices) | Modular Monolith over Microservices | Active |
| [ADR-002](docs/DECISIONS.md#adrs-002--supabase-as-backend-as-a-service) | Supabase as Backend-as-a-Service | Active |
| [ADR-003](docs/DECISIONS.md#adrs-003--react-native-for-mobile-app) | React Native for Mobile App | Active |
| [ADR-004](docs/DECISIONS.md#adrs-004--file-watcher-agent-over-manual-upload) | File Watcher Agent over Manual Upload | Active |
| [ADR-005](docs/DECISIONS.md#adrs-005--uuid-primary-keys) | UUID Primary Keys | Active |
| [ADR-006](docs/DECISIONS.md#adr-006--flexible-driver-vehicle-assignment) | Flexible Driver-Vehicle Assignment | Active |
| [ADR-007](docs/DECISIONS.md#adr-007--failed-orders-create-new-records-when-rescheduled) | Failed Orders Create New Records When Rescheduled | Active |
| [ADR-008](docs/DECISIONS.md#adr-008--b2b-tracking-via-token-link-no-login) | B2B Tracking via Token Link (No Login) | Active |
| [ADR-010](docs/DECISIONS.md#adrs-010--tdd-as-development-methodology) | TDD as Development Methodology | Active |

---

## Project Status

**Working MVP — web app, API and driver mobile app.** Last product change: **2026-11-26**. The repository history is over 380 commits, 43 of them in the mobile app.

| Month | Milestone |
|-------|-----------|
| 2026-07 | Schema isolation and row-level security per tenant |
| 2026-08 | Routing providers (Valhalla with OSRM fallback) and persisted route geometry |
| 2026-10 | Mobile: driver and fleet maps, SignalR event client, visit detail, route history playback |
| 2026-11 | Mobile: typed evidence photos per guide, failure-reason catalog, delivery gated on guide verification, driver-started routes |

Target market: Chilean SMEs with delivery fleets (2–50 vehicles) in distribution, wholesale, and food service industries.

---

## Documentation

- [Architecture](docs/ARCHITECTURE.md) — System architecture and data flow
- [Tech Stack](docs/STACK.md) — Technologies and why they were chosen
- [Database](docs/DATABASE.md) — Complete database schema with SQL
- [User Flows](docs/FLOWS.md) — Flows for Admin, Driver, and B2B Client
- [Decisions](docs/DECISIONS.md) — Architecture Decision Records
- [Tracking API](docs/tracking-api.md) — REST + WebSocket API documentation
- [Geofencing](docs/geofencing.md) — Automatic arrival detection
- [SignalR Tracking](docs/signalr-tracking.md) — Real-time WebSocket implementation
- [Mobile App](docs/mobile.md) — Screens, session handling, route execution and visit closing
- [Mobile Auth](docs/mobile-auth.md) — Refresh-token rotation, grant-family replay detection, CORS policy
- [Stop Sequencing](docs/mobile-route-sequencing.md) — Fixed vs effective stop order, sequencer, driver endpoints

---

## Contact

**Omar** — [GitHub](https://github.com/Omar870503)

Project repository: [Global Tracking (private)](https://github.com/Omar870503/Global-Tracking)
