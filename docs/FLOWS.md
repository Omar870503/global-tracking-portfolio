# User Flows

## Roles

| Role | Platform | Description |
|---|---|---|
| Admin / Operator | Web App | Plans routes, monitors deliveries, manages fleet |
| Driver | Mobile App | Executes route, closes visits with photo evidence |
| B2B Client | Tracking link (no login) | Views delivery status in real time |

---

## Admin / Operator Flow (Web App)

### 1. Onboarding
```
Register company
  └── Company name, RUT, logo
  └── Admin name and email
  └── Password

Configure fleet
  └── Add vehicles: plate, type, capacity

Add drivers
  └── Name, phone, email
  └── No fixed vehicle assignment — assigned at route level
```

### 2. Daily Operations
```
File Watcher Agent (background, automatic)
  └── Detects Excel change in monitored folder
  └── Reads orders from SAP export
  └── Sends to backend via API
  └── Orders appear automatically in the web app

Operator creates a route
  └── Selects orders (all or specific ones)
  └── Assigns a driver
  └── Assigns a vehicle
  └── OR assigns an external transport (intermediate delivery point)
  └── Confirms and dispatches route
  └── Driver receives notification on mobile app

Manual order entry (for rescheduled failed deliveries)
  └── Operator manually enters: client name, address, reference ID
  └── Assigns to existing or new route
```

### 3. Real-time Monitoring
```
Map view
  └── Each active driver has a unique color for their route
  └── Live driver positions update every 10 seconds
  └── Delivery status per stop:
      🟡 Pending
      🔵 In progress
      🟢 Delivered
      🔴 Failed

Side panel
  └── Total deliveries per route
  └── Delivered / pending / failed count
  └── Estimated time of completion

Stop detail (click on any stop)
  └── Client data
  └── Arrival time
  └── Completion time
  └── Photos (delivery + signed doc)
  └── Failure reason (if failed)
```

### 4. End of Day
```
Daily summary
  └── Total orders
  └── Successfully delivered
  └── Failed (with reasons)
  └── Pending (not visited)

Per driver breakdown
  └── Deliveries completed
  └── Time on route
  └── Km traveled

Export report
  └── PDF or Excel

Failed delivery handling
  Option A: Reschedule automatically
    └── Appears in next Excel with new reference ID
    └── Agent imports automatically
  Option B: Reschedule manually
    └── Operator creates manual order in the app
  Option C: Cancelled
    └── Remains recorded as failed in history
    └── No further action
```

### 5. Configuration
```
Failure reasons
  └── Admin defines the list (e.g. Client absent, Wrong address, Rejected)
  └── Drivers only see this list — no free text allowed

External transports catalog
  └── Name, address, phone

Company settings
  └── Logo, name, RUT
```

---

## Driver Flow (Mobile App)

### 1. Start of Day
```
Login with credentials
  └── View assigned route for the day
  └── List of stops in suggested order
  └── Map with full route overview
  └── Total deliveries for the day
```

### 2. Route Execution
```
Reorder stops (optional)
  └── Drag and drop in stop list
  └── Driver can reorder based on local knowledge

Select next stop
  └── Open navigation (Google Maps / Waze)
  └── Navigate to client

Arrive at client
  └── Tap "I arrived"
  └── Arrival time recorded automatically
```

### 3. Close Visit
```
SUCCESSFUL DELIVERY
  └── Take photo 1 → delivered load
  └── Take photo 2 → signed document
  └── Confirm delivery
  └── Completion time recorded automatically
  └── Moves to next stop

FAILED DELIVERY
  └── Take photo → evidence of failure
  └── Select reason from predefined list
  └── Confirm failure
  └── Moves to next stop
```

### 4. End of Day
```
Complete all stops
  └── Mark end of route
  └── View day summary:
      └── Successful deliveries
      └── Failed deliveries with reasons
```

---

## B2B Client Flow (Tracking link — no login required)

### 1. Notification
```
Receives email or WhatsApp automatically
  └── Triggered when route is dispatched
  └── Message includes unique tracking link
  └── No registration or app installation required
```

### 2. Tracking
```
Opens link → sees simple web page
  └── Current delivery status:
      🟡 Pending — not yet on the way
      🔵 In progress — map with live driver position + ETA
      🟢 Delivered — time and photos
      🔴 Failed — reason for failure
  └── Order information:
      └── Reference ID (guide / invoice number)
      └── Carrier name
```

### 3. Delivery Confirmation
```
Receives notification when delivery is completed
  └── Exact delivery time
  └── Photos as proof of delivery
```

---

## Notification Emails

| Event | Recipient | Channel |
|---|---|---|
| Route dispatched | B2B client contact email | Email |
| Driver en route | B2B client contact email | Email |
| Delivery completed | B2B client contact email | Email + WhatsApp (future) |
| Delivery failed | Internal team | Email |

> Note: Currently the contact email field in the Excel contains internal company emails
> (sales reps, admin). Direct client emails will be added to the SAP export in a future iteration.
