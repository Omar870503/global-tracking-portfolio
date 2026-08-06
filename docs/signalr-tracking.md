# SignalR Real-Time Tracking Implementation

## What Was Implemented

Added **SignalR WebSocket support** for real-time GPS location updates. When a driver reports their location, all connected clients receive the update instantly via WebSocket.

## Architecture

```
Driver App → POST /api/tracking/location → Server → SignalR Hub → All Connected Clients
                                    ↓
                              Database (SQLite)
```

## Files Changed

### New Files
- `src/api/Modules/Tracking/GlobalTracking.Tracking/Api/TrackingHub.cs` - SignalR Hub
- `src/api/GlobalTracking.Api/wwwroot/signalr-test.html` - Browser test client
- `tests/SignalRTestClient/Program.cs` - C# test client
- `tests/test-signalr.ps1` - PowerShell test script

### Modified Files
- `src/api/Modules/Tracking/GlobalTracking.Tracking/Api/TrackingEndpoints.cs` - Added SignalR broadcast
- `src/api/GlobalTracking.Api/Program.cs` - Registered SignalR services

## How It Works

### 1. Client Connects
```javascript
const connection = new signalR.HubConnectionBuilder()
    .withUrl("/hubs/tracking")
    .build();

connection.on("LocationUpdated", (update) => {
    console.log("New location:", update);
});

await connection.start();
```

### 2. Server Broadcasts
When a location is reported via `POST /api/tracking/location`:
1. Location is saved to database
2. SignalR broadcasts to company group: `company-{companyId}`
3. Also broadcasts to global group: `all-companies` (for SuperAdmin)

### 3. Multi-Tenant Security
- Clients are automatically joined to their company group on connection
- SuperAdmin clients join the global group
- Each client only receives updates for their company's drivers

## Testing

### Option 1: Browser Test Page
1. Open `http://localhost:5000/signalr-test.html`
2. The page connects to the hub automatically
3. Report a location via API or Swagger
4. Watch the update appear in real-time

### Option 2: PowerShell Script
```powershell
.\tests\test-signalr.ps1
```

### Option 3: C# Test Client
```bash
cd tests/SignalRTestClient
dotnet run
```

## API Endpoint

**POST /api/tracking/location** now returns the same response but also broadcasts via SignalR:

```json
{
  "id": "8a55cb9c-e6cd-422d-8baf-42cf1108c036",
  "latitude": -33.4489,
  "longitude": -70.6693,
  "recordedAt": "2026-07-06T10:00:00"
}
```

## SignalR Event

**Event Name:** `LocationUpdated`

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

## Next Steps

1. **Geofencing** - Detect when driver arrives at delivery location
2. **Unit Tests** - Test the TrackingHub and broadcast logic
3. **API Documentation** - Document the SignalR endpoint
