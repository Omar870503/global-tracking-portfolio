# Geofencing Implementation

## What Was Implemented

Added **automatic arrival detection** using geofencing. When a driver enters a 50-meter radius around a delivery point, the system automatically marks the order as "Arrived".

## Architecture

```
Driver GPS → POST /api/tracking/location → GeofenceService → Order.MarkArrived() → SignalR broadcast
```

## How Geofencing Works

### 1. Distance Calculation (Haversine Formula)
The `GeofenceService` uses the Haversine formula to calculate the great-circle distance between two GPS points on Earth's surface.

```csharp
double distance = geofenceService.CalculateDistanceMeters(
    driverLat, driverLon,
    destinationLat, destinationLon);
```

### 2. Geofence Check
When a location is reported, the system checks if the driver is within 50 meters of any delivery point:

```csharp
var geofenceResult = geofenceService.CheckGeofence(
    request.Latitude, request.Longitude,
    order.Latitude, order.Longitude);

if (geofenceResult.IsInside)
{
    order.MarkArrived();  // Auto-detect arrival
}
```

### 3. SignalR Broadcast
When a driver enters a geofence, a `GeofenceEntered` event is broadcast:

```json
{
  "orderId": "e91d8b78-48ba-46b1-9790-5851190c1abd",
  "clientName": "Electginer Spa",
  "address": "Lo Marcoleta # 580, Santiago",
  "driverId": "58d7eb53-ddc2-48d3-9d9a-4f1f1cb0896f",
  "routeId": "fae7f572-8a2a-4ea8-9b2b-71d861edddcf",
  "driverLatitude": -33.4489,
  "driverLongitude": -70.6693,
  "distanceMeters": 0.0,
  "radiusMeters": 50.0,
  "detectedAt": "2026-07-06T10:00:00Z"
}
```

## Files Changed

### New Files
- `src/api/Modules/Tracking/GlobalTracking.Tracking/Infrastructure/GeofenceService.cs` - Distance calculation and geofence checking

### Modified Files
- `src/api/Modules/Orders/GlobalTracking.Orders/Domain/OrderStatus.cs` - Added `Arrived` status
- `src/api/Modules/Orders/GlobalTracking.Orders/Domain/Order.cs` - Added `MarkArrived()` method
- `src/api/Modules/Tracking/GlobalTracking.Tracking/Api/TrackingEndpoints.cs` - Added geofence check
- `src/api/Modules/Tracking/GlobalTracking.Tracking/Api/TrackingHub.cs` - Added `GeofenceEventDto`
- `src/api/GlobalTracking.Api/Program.cs` - Registered `GeofenceService`

## Order Status Flow

```
Pending → InProgress → Arrived → Delivered
                    ↘ Failed
```

- **Pending**: Order created, waiting for route assignment
- **InProgress**: Driver is on the way
- **Arrived**: Driver entered the geofence (NEW!)
- **Delivered**: Order delivered successfully
- **Failed**: Delivery failed

## Configuration

### Default Geofence Radius
The default radius is **50 meters**. This can be configured per company if needed.

```csharp
public const double DefaultRadiusMeters = 50.0;
```

### Custom Radius
You can pass a custom radius to `CheckGeofence()`:

```csharp
var result = geofenceService.CheckGeofence(
    driverLat, driverLon,
    destLat, destLon,
    radiusMeters: 100.0);  // 100m radius
```

## Testing

### Test 1: Driver Inside Geofence
```powershell
# Driver at exact delivery coordinates
$latitude = -33.4489
$longitude = -70.6693
# Result: Order status → Arrived ✅
```

### Test 2: Driver Outside Geofence
```powershell
# Driver 1.2km away from delivery point
$latitude = -33.4600
$longitude = -70.6800
# Result: Order status → InProgress (unchanged) ✅
```

## Next Steps

1. **Unit Tests** - Test GeofenceService and arrival logic
2. **API Documentation** - Document the geofence feature
3. **Configurable Radius** - Allow per-company geofence radius configuration
