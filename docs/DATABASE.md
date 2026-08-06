# Database Design

## Engine: PostgreSQL via Supabase

---

## Entity Relationship Overview

```
COMPANIES
    │
    ├── USERS (admins/operators)
    ├── VEHICLES
    ├── DRIVERS
    ├── EXTERNAL_TRANSPORTS
    ├── FAILURE_REASONS
    ├── ORDERS
    │       │
    │       └── ROUTE_STOPS
    │               │
    │               ├── STOP_EVIDENCES (photos)
    │               ├── STOP_FAILURES
    │               └── TRACKING_TOKENS
    └── ROUTES
            ├── DRIVER_LOCATIONS
            └── ROUTE_STOPS
```

---

## Tables

### COMPANIES
Companies that subscribe to the SaaS platform.

```sql
CREATE TABLE companies (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        TEXT NOT NULL,
    rut         TEXT NOT NULL UNIQUE,
    logo_url    TEXT,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

### USERS
Administrators and operators belonging to a company.

```sql
CREATE TABLE users (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id  UUID NOT NULL REFERENCES companies(id),
    name        TEXT NOT NULL,
    email       TEXT NOT NULL UNIQUE,
    role        TEXT NOT NULL CHECK (role IN ('admin', 'operator')),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

### VEHICLES
Company-owned fleet vehicles.

```sql
CREATE TABLE vehicles (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id  UUID NOT NULL REFERENCES companies(id),
    plate       TEXT NOT NULL,
    type        TEXT,
    capacity    NUMERIC,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

### DRIVERS
Drivers belonging to a company. Vehicle assignment is flexible — done at route level.

```sql
CREATE TABLE drivers (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id  UUID NOT NULL REFERENCES companies(id),
    name        TEXT NOT NULL,
    phone       TEXT,
    email       TEXT,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

### EXTERNAL_TRANSPORTS
Third-party transport companies used as intermediate delivery points.

```sql
CREATE TABLE external_transports (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id  UUID NOT NULL REFERENCES companies(id),
    name        TEXT NOT NULL,
    address     TEXT NOT NULL,
    phone       TEXT,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

### FAILURE_REASONS
Predefined failure reasons configured by the company admin.

```sql
CREATE TABLE failure_reasons (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id  UUID NOT NULL REFERENCES companies(id),
    description TEXT NOT NULL,
    active      BOOLEAN NOT NULL DEFAULT true,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

### ORDERS
Orders imported from the SAP Excel export.

```sql
CREATE TABLE orders (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id),
    reference_id        TEXT NOT NULL,          -- guide/invoice/sale order number
    client_name         TEXT NOT NULL,
    address             TEXT NOT NULL,
    latitude            NUMERIC,
    longitude           NUMERIC,
    contact_name        TEXT,
    contact_phone       TEXT,
    contact_email       TEXT,
    load                NUMERIC,
    load_2              NUMERIC,
    load_3              NUMERIC,
    notes               TEXT,
    priority            INTEGER DEFAULT 0,
    scheduled_date      DATE,
    time_window_start   TIME,
    time_window_end     TIME,
    visit_type          TEXT,
    status              TEXT NOT NULL DEFAULT 'pending'
                        CHECK (status IN ('pending', 'assigned', 'delivered', 'failed', 'cancelled')),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

### ROUTES
Delivery routes created by the operator.

```sql
CREATE TABLE routes (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id              UUID NOT NULL REFERENCES companies(id),
    driver_id               UUID REFERENCES drivers(id),
    vehicle_id              UUID REFERENCES vehicles(id),
    external_transport_id   UUID REFERENCES external_transports(id),
    date                    DATE NOT NULL,
    status                  TEXT NOT NULL DEFAULT 'draft'
                            CHECK (status IN ('draft', 'dispatched', 'in_progress', 'completed')),
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

### ROUTE_STOPS
Individual stops within a route. Each stop corresponds to one order.

```sql
CREATE TABLE route_stops (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    route_id        UUID NOT NULL REFERENCES routes(id),
    order_id        UUID NOT NULL REFERENCES orders(id),
    sequence        INTEGER NOT NULL,           -- driver can reorder
    status          TEXT NOT NULL DEFAULT 'pending'
                    CHECK (status IN ('pending', 'in_progress', 'delivered', 'failed')),
    arrived_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

### STOP_EVIDENCES
Photos captured by the driver when closing a visit.

```sql
CREATE TABLE stop_evidences (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    route_stop_id   UUID NOT NULL REFERENCES route_stops(id),
    type            TEXT NOT NULL
                    CHECK (type IN ('delivery_photo', 'signed_doc', 'failure_photo')),
    photo_url       TEXT NOT NULL,              -- Supabase Storage URL
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

### STOP_FAILURES
Failure record for a stop that could not be completed.

```sql
CREATE TABLE stop_failures (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    route_stop_id       UUID NOT NULL REFERENCES route_stops(id),
    failure_reason_id   UUID NOT NULL REFERENCES failure_reasons(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

### TRACKING_TOKENS
Unique tokens for B2B client tracking links. One per route stop.

```sql
CREATE TABLE tracking_tokens (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    route_stop_id   UUID NOT NULL REFERENCES route_stops(id),
    token           TEXT NOT NULL UNIQUE,       -- hashed unique token
    expires_at      TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

### DRIVER_LOCATIONS
Real-time location history of drivers while on route.

```sql
CREATE TABLE driver_locations (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    driver_id   UUID NOT NULL REFERENCES drivers(id),
    route_id    UUID NOT NULL REFERENCES routes(id),
    latitude    NUMERIC NOT NULL,
    longitude   NUMERIC NOT NULL,
    recorded_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Key Design Decisions

- All primary keys are **UUID** — avoids exposing sequential IDs in public URLs.
- All tables have `company_id` — enforces multi-tenant data isolation.
- `orders` and `routes` are separate — an order exists independently before being assigned to a route.
- A single order can only belong to one active route — reprogramming creates a new order.
- Driver-vehicle assignment is at the **route level**, not the driver level — maximum flexibility.
- `tracking_tokens` use a unique hash — B2B clients access tracking without authentication.
- `driver_locations` stores full history — enables replay and analytics in the future.
