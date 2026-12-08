# Route Stop Sequencing Contract

This page documents how stop order is decided and how the driver can change it: the two sequence fields, the automatic sequencer, the driver endpoints, and the validation errors. The driver app consumes these endpoints; the contract is enforced by the API.

## Quick path

1. Persist an administrator-fixed slot on `RouteFixedPosition` when the wizard requires a commitment; leave other orders flexible.
2. On route creation, sequence flexible stops with nearest-neighbor + deterministic 2-opt inside fixed-position segments and store the result on `RouteStopPosition`.
3. Driver reads full active order from `GET /api/routes/my-today/{routeId}/detail` and reorders with `PUT /api/routes/my-today/{routeId}/stops/reorder` using complete expected/desired ID lists.

## Sequence fields

| Field | Meaning | Constraint behavior |
|-------|---------|---------------------|
| `Order.Priority` | Imported Excel order metadata | Flexible metadata only. Never a route constraint. Never overwritten by fixed slots or driver reorder. |
| `Order.RouteFixedPosition` | Administrator slot entered in the route wizard (`1..N`) | Exact delivery slot. Never renumbered by reorder. Retained on terminal stops. Cleared on unassign. Absent (`null`) = flexible. |
| `Order.RouteStopPosition` | Effective stop sequence among active stops | Dense `1..N` after each successful driver reorder (or initial sequencer output). Terminal stops keep their last stored value as history until a later successful reorder densifies the remaining active set. Cleared on unassign. |

Unassign clears both route-scoped fields and keeps imported `Priority`.

## Order and route statuses

| Domain | Active (reorderable / listed) | Terminal (out of active list) |
|--------|-------------------------------|-------------------------------|
| Order | `Assigned`, `InProgress`, `Arrived` | `Delivered`, `Failed` |
| Route (driver reorder allowed) | `Pending`, `InProgress` | `Completed`, `Cancelled` → HTTP 400 |

Terminal stops leave the active list but retain history and any `RouteFixedPosition` value.

## Constrained automatic ordering

`RouteStopSequencer` is pure and deterministic (no I/O, no input mutation, Haversine unit-sphere distance, ordinal-ID tie-breaks).

| Case | Behavior |
|------|----------|
| No fixed anchors | Open segment: nearest-neighbor from the smallest ordinal ID seed, then deterministic first-improvement 2-opt. |
| Fixed anchors present | Fixed stops occupy exact `1..N` slots. A global nearest-neighbor tour from the first fixed anchor assigns flexible stops into gap capacities. |
| Segment refinement | Each gap is ordered by nearest-neighbor from its preceding anchor (leading gap: reversed NN from the next fixed anchor), then deterministic first-improvement 2-opt. |
| Invariants | Anchors and segment endpoints never move. 2-opt never relocates fixed stops. |

This is a geographic approximation used to propose a sequence. It does **not** claim an optimal driving-time route. Routing providers receive the already-ordered waypoints; they do not reorder stops.

## Driver endpoints

Both endpoints resolve identity from JWT claims only (`sub`/`NameIdentifier` + `companyId`). A client-supplied `driverId` is never trusted. The route must be assigned to the active driver record for that user and company.

Authorization policy: `DriverOrAdminOrSuperAdmin` (roles `Driver`, `Admin`, `SuperAdmin`).

### `GET /api/routes/my-today/{routeId}/detail`

Returns route summary, geometry when available, and the **full active stop list in effective order with no pagination**.

| Response field | Notes |
|----------------|-------|
| `activeStops[]` | Active stops only, ordered by `routeStopPosition` then `id`. |
| `terminalStopCount` | Count of `Delivered`/`Failed` orders excluded from `activeStops`. |
| `geometry` | `RoutingGeometry` when stored/derived (`coordinates`, `provider`, `distanceMeters`, `durationSeconds`), else `null`. |
| Stop `priority` | Imported Excel metadata exposure only. |
| Stop `routeFixedPosition` / `routeStopPosition` | Fixed slot vs dense active effective position. |
| Stop `clientName` | DTO field name (not `customerName`). |

### `PUT /api/routes/my-today/{routeId}/stops/reorder`

Reorders active flexible stops before or after dispatch. Returns the updated driver detail on success.

| Body field | Requirement |
|------------|-------------|
| `expectedActiveOrderIds` | Complete list matching the current active effective order exactly (optimistic stale-state guard). |
| `desiredActiveOrderIds` | Complete, duplicate-free permutation of the active stops that preserves fixed anchors. |
| `currentGpsLatitude` / `currentGpsLongitude` / `recordedAt` | Optional geometry origin. omits these; backend fallback applies. |

Origin resolution order:

1. Fresh GPS: both coordinates valid WGS84 (`lat ∈ [-90, 90]`, `lon ∈ [-180, 180]`), `recordedAt` UTC (`Unspecified` treated as UTC), not in the future, at most 1 minute old.
2. Last completed stop coordinates (`Delivered`/`Failed` with coordinates; highest stored `RouteStopPosition`, then `createdAt`, then `id`).
3. Company distribution center coordinates.
4. No valid origin → HTTP 400 **before** any sequence mutation.

Reorder processing order:

1. Validate identity, route assignment, route status, expected list, desired permutation, and fixed-anchor segment invariants.
2. Resolve geometry origin and geocode missing active coordinates.
3. Recompute routing geometry for the requested active order (waypoint order preserved).
4. Only after routing succeeds, set `RouteStopPosition` dense `1..N` among active stops. Fixed slots stay unchanged.
5. If `GetRouteAsync` throws, the request exits before sequence or geometry mutation. A returned `null` geometry is a separate result: the service accepts the requested order and stores geometry as `null` (for example, when there are too few waypoints).

### `GET /api/routes/my-today/{routeId}/orders/{orderId}`

Driver-scoped order detail per stop (mobile "detalle de ruta/órdenes"). Same identity rules as above: JWT claims only, a client-supplied `driverId` is never trusted.

- `Driver`: the route must be assigned to that driver's active record and the order must belong to that route.
- `Admin`/`SuperAdmin`: company scope only. `Ruteador` is not granted (`DriverOrAdminOrSuperAdmin`).
- Out-of-scope and nonexistent ids return the same `404 { "error": "Orden no encontrada." }` — no existence leak.
- Minimal response: orderId, routeId, referenceId, clientName, address, contact (name/phone/email), loadDescription, serviceTimeMinutes, notes, scheduledDate, visitType, priority, status, failureReason, failureComment, deliveredAt, and `photos` as signed URLs (1h expiry). No audit user ids, no unassign data, no raw storage paths. Read-only.

### Concurrency and persistence limits

- Stale `expectedActiveOrderIds`, duplicates/missing/extra IDs in `desiredActiveOrderIds`, or fixed-anchor violations return HTTP 400 `{ error }` with **no sequence mutation**.
- Concurrency guard is the expected-ID check only (no DB row lock/version column).
- `OrdersDbContext` and `RoutesDbContext` have **no shared transaction**. Do not promise cross-context atomic commit. Validation/routing failures run before tracked sequence values change; that ordering is the mutation boundary, not a two-context ACID guarantee.

## Request/response examples

Shapes follow backend DTOs serialized with camelCase and string enums (`JsonStringEnumConverter`). Values are illustrative; IDs and coordinates are placeholders.

### Driver detail

```http
GET /api/routes/my-today/11111111-1111-1111-1111-111111111111/detail
Authorization: Bearer <jwt>
```

```json
{
  "id": "11111111-1111-1111-1111-111111111111",
  "companyId": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa",
  "driverId": "bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb",
  "vehicleId": null,
  "name": "Ruta Santiago Norte",
  "scheduledDate": "2026-10-05T12:00:00Z",
  "status": "InProgress",
  "notes": null,
  "createdAt": "2026-10-05T08:00:00Z",
  "updatedAt": "2026-10-05T09:15:00Z",
  "createdBy": "cccccccc-cccc-cccc-cccc-cccccccccccc",
  "driverName": "Ana Pérez",
  "vehiclePlateNumber": "AB12CD",
  "geometry": {
    "coordinates": [[-33.4500, -70.6600], [-33.4510, -70.6610], [-33.4520, -70.6620]],
    "provider": "mapbox",
    "distanceMeters": 4200.5,
    "durationSeconds": 720.25
  },
  "eligibleForRecomputation": true,
  "activeStops": [
    {
      "id": "dddddddd-dddd-dddd-dddd-dddddddddddd",
      "referenceId": "OV-1001",
      "clientName": "Cliente Uno",
      "address": "Av. Providencia 123",
      "contactName": "Contacto Uno",
      "contactPhone": "+56900000001",
      "contactEmail": null,
      "latitude": -33.4505,
      "longitude": -70.6605,
      "status": "Assigned",
      "priority": 3,
      "routeFixedPosition": null,
      "routeStopPosition": 1
    },
    {
      "id": "ffffffff-ffff-ffff-ffff-ffffffffffff",
      "referenceId": "OV-1003",
      "clientName": "Cliente Tres",
      "address": "Av. Las Condes 789",
      "contactName": null,
      "contactPhone": null,
      "contactEmail": null,
      "latitude": -33.4515,
      "longitude": -70.6615,
      "status": "Assigned",
      "priority": 5,
      "routeFixedPosition": null,
      "routeStopPosition": 2
    },
    {
      "id": "eeeeeeee-eeee-eeee-eeee-eeeeeeeeeeee",
      "referenceId": "OV-1002",
      "clientName": "Cliente Dos",
      "address": "Av. Apoquindo 450",
      "contactName": null,
      "contactPhone": null,
      "contactEmail": null,
      "latitude": -33.4530,
      "longitude": -70.6640,
      "status": "Assigned",
      "priority": 9,
      "routeFixedPosition": 3,
      "routeStopPosition": 3
    }
  ],
  "terminalStopCount": 1
}
```

Notes on the example: `priority` on both stops is imported metadata. Only the second stop is administrator-fixed. `routeStopPosition` is the dense active order, not a claim that `priority` ordered the route.

### Driver reorder

```http
PUT /api/routes/my-today/11111111-1111-1111-1111-111111111111/stops/reorder
Authorization: Bearer <jwt>
Content-Type: application/json
```

```json
{
  "expectedActiveOrderIds": [
    "dddddddd-dddd-dddd-dddd-dddddddddddd",
    "eeeeeeee-eeee-eeee-eeee-eeeeeeeeeeee",
    "ffffffff-ffff-ffff-ffff-ffffffffffff"
  ],
  "desiredActiveOrderIds": [
    "dddddddd-dddd-dddd-dddd-dddddddddddd",
    "ffffffff-ffff-ffff-ffff-ffffffffffff",
    "eeeeeeee-eeee-eeee-eeee-eeeeeeeeeeee"
  ]
}
```

A mobile-shaped success body omits GPS keys entirely. Optional GPS, when a client sends it and it passes freshness checks, is used only as the geometry origin.

## Error table

HTTP statuses below are evidenced by endpoint/service behavior in this codebase. Error bodies use `{ "error": "<message>" }` where the endpoint or service throws `InvalidOperationException`.

| Condition | HTTP | Body / effect |
|-----------|------|----------------|
| Unauthenticated request | 401 | Standard auth challenge |
| Role outside `DriverOrAdminOrSuperAdmin` (for example `Ruteador` only) | 403 | Policy denial |
| Missing/invalid JWT identity claims (`sub`/`NameIdentifier`, `companyId`) | 400 | `{ "error": "..." }`; no sequence change |
| No active driver record, or route not assigned to authenticated driver, or route/company not found | 404 | No disclosure of other drivers' routes |
| Reorder body missing `expectedActiveOrderIds` or `desiredActiveOrderIds` | 400 | `{ "error": "Se requieren expectedActiveOrderIds y desiredActiveOrderIds." }` |
| Route status not `Pending`/`InProgress` | 400 | `{ "error": "Solo se pueden reordenar paradas de rutas pendientes o en progreso." }` |
| `expectedActiveOrderIds` ≠ current active order | 400 | Stale-guard message; no mutation |
| `desiredActiveOrderIds` not a complete duplicate-free permutation | 400 | Permutation message; no mutation |
| Fixed stop added/removed from active sequence via reorder | 400 | Fixed-anchor message; no mutation |
| Flexible stop crosses an active fixed anchor | 400 | Segment message; no mutation |
| No valid geometry origin (no fresh GPS, no completed-stop coords, no company DC) | 400 | Origin-resolution message; no mutation |
| Routing call throws after validation | No status is asserted here | Exception propagates; sequence and geometry remain unchanged because routing runs before mutation |
| Routing call returns `null` geometry | 200 OK when the operation otherwise succeeds | Requested active order is applied; route geometry is stored as `null` |
