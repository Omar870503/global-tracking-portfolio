# Architecture Decisions

This file records every significant decision made during the project.
The goal is to understand WHY each decision was made, not just what was decided.

---

## ADR-001 — Modular Monolith over Microservices

**Date:** 2026-06-20
**Status:** Active

**Decision:** Use a Modular Monolith architecture instead of Microservices.

**Why:**
- Single developer, limited budget — microservices require multiple servers and devops complexity.
- MVP phase — the system needs to be validated with real customers before investing in distributed infrastructure.
- A modular monolith allows future extraction of modules into microservices without rewriting business logic.

**Trade-offs:**
- Pro: Faster to build, cheaper to host, easier to debug.
- Con: Scaling individual components is harder (accepted risk for MVP stage).

**Revisit when:** The platform exceeds 10 active paying clients or a specific module becomes a clear performance bottleneck.

---

## ADR-002 — Supabase as Backend-as-a-Service

**Date:** 2026-06-20
**Status:** Active

**Decision:** Use Supabase for PostgreSQL, Auth, Realtime, and Storage.

**Why:**
- Provides four critical infrastructure pieces out of the box: database, auth, realtime, and file storage.
- Eliminates the need to build auth and realtime from scratch, saving weeks of development.
- Developer specifically wants to learn PostgreSQL — Supabase is a direct PostgreSQL instance.
- Free tier is sufficient for MVP validation.

**Trade-offs:**
- Pro: Massive reduction in boilerplate. Real-time subscriptions with zero configuration.
- Con: Dependency on a third-party service. If Supabase changes pricing, migration is needed.

**Revisit when:** Monthly active users require the Pro plan ($25/month) — still acceptable.

---

## ADR-003 — React Native for Mobile App

**Date:** 2026-06-20
**Status:** Active

**Decision:** Use React Native for the driver mobile app.

**Why:**
- Developer will learn React for the web frontend first. React Native shares the same mental model, component system, and JavaScript/TypeScript knowledge.
- Single codebase covers both iOS and Android.
- Hooks, services, and utility functions can be shared between the web app and mobile app.

**Trade-offs:**
- Pro: Knowledge reuse, single codebase, large community.
- Con: Performance is slightly below native for complex animations (not relevant for this use case).

---

## ADR-004 — File Watcher Agent over Manual Upload

**Date:** 2026-06-20
**Status:** Active

**Decision:** Build a lightweight C# agent that runs on the operator's PC and automatically
detects changes to the SAP-exported Excel file, then sends the data to the backend API.

**Why:**
- The operator currently exports a query from SAP and pastes data into an Excel file.
- Manual upload (drag & drop) adds friction to an already manual process.
- The Excel is always in the same folder — monitoring it is more reliable and seamless.
- The agent is a natural stepping stone toward a direct SAP API integration in the future.

**Trade-offs:**
- Pro: Zero friction for the operator — data appears automatically in the app.
- Con: Requires the operator's PC to be on. Requires installing the agent.

**Revisit when:** The client is ready to connect directly to SAP — the agent is then replaced
by a server-side SAP integration and becomes obsolete.

---

## ADR-005 — UUID Primary Keys

**Date:** 2026-06-20
**Status:** Active

**Decision:** Use UUID for all primary keys instead of sequential integers.

**Why:**
- Sequential IDs expose business information (e.g. `order/1`, `order/2` reveals total order count).
- UUIDs are safe to use in public URLs (B2B tracking links, API endpoints).
- Tracking tokens and reference links must not be guessable.

**Trade-offs:**
- Pro: No information leakage, safe for public URLs.
- Con: Slightly larger storage footprint than integers (negligible at this scale).

---

## ADR-006 — Flexible Driver-Vehicle Assignment

**Date:** 2026-06-20
**Status:** Active

**Decision:** Driver-vehicle assignment is done at the route level, not stored on the driver record.

**Why:**
- In real operations, any driver can use any available vehicle on any given day.
- Fixing a vehicle to a driver creates unnecessary constraints and manual reassignment work.
- The operator decides which driver takes which vehicle when creating each route.

**Trade-offs:**
- Pro: Maximum operational flexibility.
- Con: No "default vehicle" shortcut — always requires selection when creating a route (acceptable).

---

## ADR-007 — Failed Orders Create New Records When Rescheduled

**Date:** 2026-06-20
**Status:** Active

**Decision:** When a failed delivery is rescheduled (same or new reference ID), a new order
record is created. The original failed order remains unchanged in the database.

**Why:**
- Preserves complete audit history — every delivery attempt is traceable.
- Avoids mutating historical records which complicates reporting.
- Aligns with how SAP handles it: a cancelled guide becomes a new document.

**Trade-offs:**
- Pro: Full traceability, clean history, simple reporting.
- Con: Slightly more data volume (negligible).

---

## ADR-008 — B2B Tracking via Token Link (No Login)

**Date:** 2026-06-20
**Status:** Active

**Decision:** B2B clients access delivery tracking via a unique hashed token in a URL.
No account creation or login is required.

**Why:**
- B2B clients are not users of the system — they should not need to manage credentials.
- Frictionless experience is a core product differentiator.
- Token has an expiration date — limits exposure if the link is forwarded unintentionally.

**Trade-offs:**
- Pro: Zero friction for the end client. No support burden from forgotten passwords.
- Con: Link can be forwarded to unintended recipients (accepted — delivery info is not sensitive).

---

## ADR-010 — TDD as Development Methodology

**Date:** 2026-06-20
**Status:** Active

**Decision:** Adopt Test-Driven Development (TDD) as the mandatory development methodology.
No production code is written without a failing test first.

**Cycle:** Red → Green → Refactor

**Testing stack:**
- Backend: xUnit + Moq + WebApplicationFactory
- Frontend: Vitest + React Testing Library
- Mobile: Jest + React Native Testing Library
- E2E: Playwright

**Why:**
- Developer is recently graduated with no real project experience — TDD forces thinking
  about behavior and contracts before implementation details.
- Tests serve as living documentation — they describe what the code is supposed to do.
- Prevents regression bugs as the project grows in complexity.
- Industry best practice for production-quality software.

**Trade-offs:**
- Pro: Higher code quality, living documentation, confident refactoring, fewer regressions.
- Con: Slower initial development (accepted — learning is the priority, not speed).

**Revisit when:** Never — TDD is a permanent practice for this project.

**Date:** 2026-06-20
**Status:** Active

**Decision:** Launch in Chile only, targeting SMEs with 2–50 delivery vehicles.

**Why:**
- Focused market reduces complexity: single currency, single language, single regulatory context.
- SimpliRoute and Drivin (main competitors) are Chilean — market is proven and receptive.
- Easier to get first customers through local networks.
- SMEs are underserved by complex enterprise solutions.

**Revisit when:** First 5 paying clients are stable — evaluate expansion to other LatAm markets.
