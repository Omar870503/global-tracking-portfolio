# Tracking API Documentation

## Overview

The Tracking module provides real-time GPS location tracking for drivers. It includes:

- **REST endpoints** for reporting and querying locations
- **SignalR WebSocket** for real-time updates
- **Geofencing** for automatic arrival detection

## Authentication

All endpoints require JWT authentication with one of these roles:
- `SuperAdmin` - Full access to all companies
- `Admin` - Access to own company only
- `Driver` - Can only report own location

```
Authorization: Bearer <jwt_token>
```

---

## REST Endpoints

### 1. Report Location

Report a driver's GPS location. Automatically checks geofences and broadcasts via SignalR.

**Endpoint:** `POST /api/tracking/location`

**Authorization:** Driver, Admin, SuperAdmin

**Request Body:**
```json
{
  "driverId": "67dfa57b-35e1-4305-baad-008f8bcbc41d",
  "routeId": "f226a92d-8b72-40fc-8ee9-0761691369af",
  "latitude": -33.4489,
  "longitude": -70.6693,
  "recordedAt": "2026-07-06T10:00:00",
  "speed": 30.5,
  "heading": 180.0,
  "accuracy": 5.0
}
```

**Field Descriptions:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `driverId` | GUID | Yes | Driver's unique identifier |
| `routeId` | GUID | Yes | Active route's unique identifier |
| `latitude` | decimal | Yes | GPS latitude (-90 to 90) |
| `longitude` | decimal | Yes | GPS longitude (-180 to 180) |
| `recordedAt` | DateTime | Yes | When the location was recorded (UTC) |
| `speed` | decimal | No | Speed in km/h |
| `heading` | decimal | No | Direction in degrees (0-360) |
| `accuracy` | decimal | No | GPS accuracy in meters |

**Response (201 Created):**
```json
{
  "id": "8a55cb9c-e6cd-422d-8baf-42cf1108c036",
  "latitude": -33.4489,
  "longitude": -70.6693,
  "recordedAt": "2026-07-06T10:00:00"
}
```

**Response (200 OK - Duplicate):**
```json
{
  "message": "Duplicate location ignored."
}
```

**Error Responses:**

| Status | Condition |
|--------|-----------|
| 400 Bad Request | Route not found, not active, or not in progress |
| 403 Forbidden | Driver trying to report for another driver's route |

**Side Effects:**
1. Saves location to database
2. Broadcasts `LocationUpdated` event via SignalR
3. Checks geofences for all orders on the route
4. If driver enters geofence, marks order as `Arrived` and broadcasts `GeofenceEntered`

---

### 2. Get Current Locations

Get the latest location of all drivers with active routes.

**Endpoint:** `GET /api/tracking/current`

**Authorization:** Admin, SuperAdmin

**Response (200 OK):**
```json
[
  {
    "driverId": "67dfa57b-35e1-4305-baad-008f8bcbc41d",
    "routeId": "f226a92d-8b72-40fc-8ee9-0761691369af",
    "latitude": -33.4495,
    "longitude": -70.6698,
    "speed": 40.0,
    "heading": 195.0,
    "accuracy": 3.5,
    "recordedAt": "2026-07-06T10:15:00"
  }
]
```

**Notes:**
- Returns only the most recent location per driver
- SuperAdmin sees all companies
- Admin sees only their company's drivers

---

### 3. Get Driver's Current Location

Get the latest location of a specific driver.

**Endpoint:** `GET /api/tracking/current/{driverId}`

**Authorization:** Admin, SuperAdmin

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `driverId` | GUID | Driver's unique identifier |

**Response (200 OK):**
```json
{
  "driverId": "67dfa57b-35e1-4305-baad-008f8bcbc41d",
  "routeId": "f226a92d-8b72-40fc-8ee9-0761691369af",
  "latitude": -33.4495,
  "longitude": -70.6698,
  "speed": 40.0,
  "heading": 195.0,
  "accuracy": 3.5,
  "recordedAt": "2026-07-06T10:15:00"
}
```

**Error Responses:**

| Status | Condition |
|--------|-----------|
| 404 Not Found | No location found for this driver |

---

### 4. Get Route History

Get all locations for a specific route, ordered by time.

**Endpoint:** `GET /api/tracking/history/{routeId}`

**Authorization:** Admin, SuperAdmin

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `routeId` | GUID | Route's unique identifier |

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | int | 1 | Page number |
| `pageSize` | int | 100 | Items per page |

**Response (200 OK):**
```json
{
  "routeId": "f226a92d-8b72-40fc-8ee9-0761691369af",
  "total": 4,
  "page": 1,
  "pageSize": 100,
  "totalPages": 1,
  "locations": [
    {
      "latitude": -33.4489,
      "longitude": -70.6693,
      "speed": 30.5,
      "heading": 180.0,
      "accuracy": 5.0,
      "recordedAt": "2026-07-06T10:00:00"
    },
    {
      "latitude": -33.4490,
      "longitude": -70.6694,
      "speed": 25.0,
      "heading": 185.0,
      "accuracy": 4.5,
      "recordedAt": "2026-07-06T10:05:00"
    }
  ]
}
```

**Notes:**
- Locations are ordered by `recordedAt` ascending
- Default page size is 100 (about 50 minutes at 30-second intervals)
- Pagination helps manage large datasets (8-hour route = ~960 points)

---

## SignalR WebSocket

### Connection

Connect to the SignalR hub for real-time location updates.

**URL:** `wss://localhost:5000/hubs/tracking`

**JavaScript Example:**
```javascript
const connection = new signalR.HubConnectionBuilder()
    .withUrl("/hubs/tracking", {
        accessTokenFactory: () => jwtToken
    })
    .withAutomaticReconnect()
    .build();

await connection.start();
```

**C# Example:**
```csharp
var connection = new HubConnectionBuilder()
    .WithUrl("https://localhost:5000/hubs/tracking", options =>
    {
        options.AccessTokenProvider = () => Task.FromResult(jwtToken);
    })
    .WithAutomaticReconnect()
    .Build();

await connection.StartAsync();
```

### Events

#### LocationUpdated

Fired when a driver reports a new location.

**Payload:**
```json
{
  "driverId": "67dfa57b-35e1-4305-baad-008f8bcbc41d",
  "routeId": "f226a92d-8b72-40fc-8ee9-0761691369af",
  "latitude": -33.4489,
  "longitude": -70.6693,
  "speed": 30.5,
  "heading": 180.0,
  "accuracy": 5.0,
  "recordedAt": "2026-07-06T10:00:00",
  "receivedAt": "2026-07-06T10:00:00.123Z"
}
```

**JavaScript Listener:**
```javascript
connection.on("LocationUpdated", (update) => {
    console.log(`Driver ${update.driverId} at (${update.latitude}, ${update.longitude})`);
    updateMapMarker(update.driverId, update.latitude, update.longitude);
});
```

#### GeofenceEntered

Fired when a driver enters a delivery point's geofence (50m radius).

**Payload:**
```json
{
  "orderId": "e91d8b78-48ba-46b1-9790-5851190c1abd",
  "clientName": "Electginer Spa",
  "address": "Lo Marcoleta # 580, Santiago",
  "driverId": "67dfa57b-35e1-4305-baad-008f8bcbc41d",
  "routeId": "f226a92d-8b72-40fc-8ee9-0761691369af",
  "driverLatitude": -33.4489,
  "driverLongitude": -70.6693,
  "distanceMeters": 0.0,
  "radiusMeters": 50.0,
  "detectedAt": "2026-07-06T10:00:00Z"
}
```

**JavaScript Listener:**
```javascript
connection.on("GeofenceEntered", (event) => {
    console.log(`Driver arrived at ${event.clientName}`);
    showNotification(`Driver arrived at ${event.address}`);
    updateOrderStatus(event.orderId, "Arrived");
});
```

### Multi-Tenant Isolation

- Clients are automatically joined to their company group on connection
- Each client only receives updates for their company's drivers
- SuperAdmin clients receive updates from all companies

### Reconnection

The client should handle reconnection gracefully:

```javascript
connection.onclose(async () => {
    console.log("Disconnected. Reconnecting...");
    await new Promise(resolve => setTimeout(resolve, 5000));
    await connection.start();
});

connection.onreconnected((connectionId) => {
    console.log(`Reconnected. Connection ID: ${connectionId}`);
});
```

---

## Geofencing

### How It Works

1. Driver reports location via `POST /api/tracking/location`
2. System checks if driver is within 50 meters of any delivery point
3. If yes, order status changes from `InProgress` to `Arrived`
4. `GeofenceEntered` event is broadcast via SignalR

### Distance Calculation

Uses the **Haversine formula** to calculate great-circle distance between two GPS points on Earth's surface.

```csharp
double distance = geofenceService.CalculateDistanceMeters(
    driverLat, driverLon,
    destinationLat, destinationLon);
```

### Default Radius

The default geofence radius is **50 meters**. This can be configured per company if needed.

### Order Status Flow

```
Pending → InProgress → Arrived → Delivered
                    ↘ Failed
```

- **Pending**: Order created, waiting for route assignment
- **InProgress**: Driver is on the way
- **Arrived**: Driver entered the geofence (auto-detected)
- **Delivered**: Order delivered successfully
- **Failed**: Delivery failed

---

## Error Handling

### Common Error Responses

| Status | Description | Example |
|--------|-------------|---------|
| 400 Bad Request | Invalid input | Route not found, coordinates out of range |
| 401 Unauthorized | Missing or invalid token | No JWT token provided |
| 403 Forbidden | Insufficient permissions | Driver reporting for another driver |
| 404 Not Found | Resource not exist | Driver or route not found |
| 409 Conflict | Duplicate resource | Duplicate location (handled silently) |

### Error Response Format

```json
{
  "error": "Route not found, not active, or not in progress."
}
```

---

## Rate Limiting

- Location reporting: No hard limit, but recommended every 30 seconds
- Duplicate detection: Same driver + timestamp = ignored silently
- History queries: Paginated to prevent large responses

---

## Examples

### Complete Tracking Flow

```javascript
// 1. Connect to SignalR
const connection = new signalR.HubConnectionBuilder()
    .withUrl("/hubs/tracking", { accessTokenFactory: () => token })
    .build();

connection.on("LocationUpdated", update => updateMap(update));
connection.on("GeofenceEntered", event => showNotification(event));
await connection.start();

// 2. Report location every 30 seconds
setInterval(async () => {
    const position = await getCurrentPosition();
    await fetch("/api/tracking/location", {
        method: "POST",
        headers: { "Authorization": `Bearer ${token}` },
        body: JSON.stringify({
            driverId: driverId,
            routeId: routeId,
            latitude: position.latitude,
            longitude: position.longitude,
            recordedAt: new Date().toISOString()
        })
    });
}, 30000);

// 3. Get current locations for admin dashboard
const response = await fetch("/api/tracking/current", {
    headers: { "Authorization": `Bearer ${token}` }
});
const drivers = await response.json();
drivers.forEach(d => updateMapMarker(d));
```

---

## Testing

### Browser Test Page

Open `http://localhost:5000/signalr-test.html` to test SignalR connection.

### PowerShell Test Script

```powershell
.\tests\test-signalr.ps1
```

### C# Test Client

```bash
cd tests/SignalRTestClient
dotnet run
```

---

## Related Documentation

- [SignalR Implementation](signalr-tracking.md)
- [Geofencing Implementation](geofencing.md)
- [Unit Tests](../tests/GlobalTracking.Tracking.Tests/README.md)
