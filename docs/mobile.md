# Mobile App

The driver-facing application. Built with **Expo + React Native + TypeScript**, it lets a driver see the route assigned to them, start it, navigate stop by stop, and close each visit with evidence — photo, comment, or a failure reason.

A second role lives in the same binary: administrators and operators get a read-only fleet map, so the app doubles as a monitoring client when nobody is at a desk.

> This page documents behavior that is implemented in the private source repository (`src/mobile`). It is not a mockup or a roadmap.

---

## Screens

| Screen | Role | What it does |
|--------|------|--------------|
| `LoginScreen` | All | Email/password against the API; stores the session and routes by role |
| `TodayRouteScreen` | Driver, Admin | Lists today's active routes; `Completed` routes drop out of the list |
| `RouteDetailScreen` | Driver | Stops in delivery order, the **start route** action, and the reorder entry point |
| `OrderDetailScreen` | Driver | One visit: address and geolocation, contact data, time window, and the closing flow |
| `DriverMapScreen` | Driver | Map with the driver's own position and the stops of the active route |
| `AdminFleetMapScreen` | Admin, Operator | Live positions of every driver in the company, fed by SignalR events |
| `RouteHistoryPlaybackScreen` | Admin, Operator | Paginated replay of a route's recorded positions after the fact |

Shared components: `PhotoCapture` (camera or gallery, per-slot) and `FailureReasonPicker` (the company's own failure catalog).

---

## Session and authentication

Mobile sessions are not a copy of the web session; the API was extended for them:

| Token | Storage | Lifetime | Rotation |
|-------|---------|----------|----------|
| Access token (JWT) | Process memory | `Jwt:ExpirationHours` (default 8 h) | Re-issued by `POST /api/auth/refresh` |
| Refresh token | Expo SecureStore | `Jwt:RefreshTokenExpirationHours` (default 168 h) | One-time use; every rotation consumes the old token |

Each refresh token belongs to a **grant family**. Presenting a consumed token again is treated as a replay and revokes every token in that family, which is the OAuth 2.1 rotation recommendation rather than plain expiry. The API also refuses wildcard CORS origins, because credentialed requests with `Authorization` headers do not work with `*`.

Details and the full sequence: [`mobile-auth.md`](mobile-auth.md).

---

## Route execution

### Starting a route

The driver starts their own assigned route from `RouteDetailScreen`. The button is only enabled when the route is in a startable status **and** belongs to the authenticated driver; the rule is enforced in the UI and by the API, not by convention. Starting sets the route to `InProgress` and the app returns to the detail view.

### Stop order

Stops are not a free-form list. There are two fields, and the difference matters:

| Field | Set by | Behavior |
|-------|--------|----------|
| `RouteFixedPosition` | Administrator, in the route wizard | Exact delivery slot. Never renumbered, never moved by the driver. |
| `RouteStopPosition` | Sequencer, then the driver | Effective order among active stops. Dense `1..N` after each successful reorder. |

Automatic sequencing is deterministic and pure — nearest neighbor plus a bounded 2-opt that never crosses a fixed anchor — so the same input always produces the same route. Terminal stops (`Delivered`, `Failed`) leave the active list but keep their history.

The full contract, including the reorder endpoint and validation: [`mobile-route-sequencing.md`](mobile-route-sequencing.md).

### Closing a visit

Closing is per guide and requires evidence:

- Photo slots are typed (`delivery_photo`, `signed_doc`, `failure_photo`) and uploaded per slot, not as one blob.
- A failed visit requires a reason from the company's own catalog, not a free-text field.
- Delivery is gated on **guide verification with driver confirmation**: the app asks the driver to confirm the guide before it marks the order `Delivered`.

Every closing path clears its pending state before returning to the list, so a partially completed flow cannot leave a stop in a half-closed state.

---

## Real-time monitoring

- `src/services/locationReporter.ts` reports driver GPS while a route is in progress; the API stores the history in `driver_locations`.
- A SignalR events client (`trackingEvents`) feeds the map screens, so the fleet map does not poll.
- Because every query is scoped by `company_id`, an admin only ever sees their own fleet.

---

## Testing

The mobile app is tested, not just built:

| Layer | Runner |
|-------|--------|
| Screens and components | Jest + React Native Testing Library |
| Services (auth, routes, photos, tracking events) | Jest |

Screen tests assert behavior, not snapshots: whether the start button is available for the current status, whether the delivery call receives the evidence payload, whether a completed route disappears from today's list.

---

## Status

Implemented and exercised on device: login and session rotation, today's routes, route start, stop detail, evidence capture, visit closing, live fleet map, and history playback.

Not part of this repository: the store distribution and pilot onboarding are tracked separately from the code.
