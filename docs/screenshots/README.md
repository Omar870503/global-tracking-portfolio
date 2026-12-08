# Screenshots — pending

Visual evidence for the mobile app is being added. When the images are captured they should land here with these exact names, because `../mobile.md` and the main README reference them.

| File | Screen | What must be visible |
|------|--------|----------------------|
| `01-login.png` | `LoginScreen` | Email/password fields, app name, nothing prefilled |
| `02-today-route.png` | `TodayRouteScreen` | A route card for today with status and stop count |
| `03-route-detail.png` | `RouteDetailScreen` | Stop list in order plus the start-route action |
| `04-visit-closing.png` | `OrderDetailScreen` | Photo slots, comment field, deliver/fail actions |
| `05-failure-reason.png` | `FailureReasonPicker` | The failure catalog open over the visit |
| `06-admin-fleet-map.png` | `AdminFleetMapScreen` | Map with more than one driver marker |
| `07-route-history.png` | `RouteHistoryPlaybackScreen` | Replay of a past route with the timeline |

## Rules before capturing

1. **Fictitious data only** — company, customers, addresses, phone numbers and guide numbers must be invented. No real client data, no real driver position.
2. **Nothing sensitive on screen** — no auth tokens, no URLs with embedded credentials, no real people's emails, no notification previews.
3. Capture at native resolution (phone portrait, roughly 1080×2340) and keep the status bar neutral.
4. Optional but the strongest evidence: a 30–60 s screen recording of the full flow — start route → open visit → capture evidence → close visit — saved as `flow.mp4` here.

Once the files exist, add an image block to `../mobile.md` and to the README section "Mobile app".
