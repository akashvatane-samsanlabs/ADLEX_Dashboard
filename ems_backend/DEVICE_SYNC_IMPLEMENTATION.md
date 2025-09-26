# Device Synchronization System Implementation

## Overview
This implementation provides a comprehensive device synchronization system for handling telemetry data gaps between ThingsBoard and your local database. The system addresses three main scenarios:

1. **Case 1: Normal Operation** - WebSocket is active and receiving real-time data
2. **Case 2: Server Downtime** - Server was down/restarted, creating gaps in telemetry data
3. **Case 3: New Device Onboarding** - New device has no historical data in local database

## Key Features

### 🔄 Automatic Synchronization
- **Server Startup**: Automatically syncs all devices when server starts (5-second delay)
- **Device Assignment**: Triggers sync when a new device is assigned to a user
- **Periodic Checks**: Runs every 10 minutes to detect and fill gaps

### 📊 Smart Gap Detection
- Detects gaps larger than 5 minutes for immediate sync
- Uses periodic checks for gaps larger than 10 minutes
- Fetches 30 days of history for new devices

### 🛡️ Duplicate Prevention
- Uses `ON DUPLICATE KEY UPDATE` to prevent data collisions
- Handles timestamp-based unique constraints
- Graceful error handling for duplicate entries

## Implementation Details

### Core Functions

#### `getLastSavedTimestamp(deviceId)`
- Queries the `device_logs` table for the most recent timestamp
- Returns timestamp in milliseconds for easy comparison

#### `fetchHistory(deviceId, startTs, endTs, mode)`
- Fetches telemetry history from ThingsBoard HTTP API
- Supports two modes: 'daily' (24-hour chunks) and 'chunked' (6-hour chunks)
- Includes rate limiting to avoid overwhelming ThingsBoard

#### `saveTelemetryHistoryToDB(deviceId, tbData)`
- Processes ThingsBoard telemetry data
- Converts timestamps to MySQL datetime format
- Inserts data with duplicate handling

#### `handleDeviceSync(deviceId)`
- Main synchronization logic
- Determines sync strategy based on last saved timestamp
- Handles all three cases (normal, downtime, new device)

### Database Schema Integration

The system works with your existing database schema:

- **`device_logs`**: Stores historical telemetry data with timestamps
- **`telemetry_device`**: Stores latest telemetry values (no timestamp)
- **`devices`**: Device registry
- **`user_devices`**: Device-to-user mappings

### API Endpoints

#### Manual Sync Endpoints
```
POST /api/device/:tb_device_id/sync
POST /api/sync-all-devices
```

Both endpoints require superadmin or admin authentication.

## Configuration

### Telemetry Keys
The system syncs these telemetry parameters:
- `ERR`, `CFL`, `POS`, `SPD`, `RPM`, `VBUS`, `CUR`, `ID`, `CSQ`, `LAT`, `LNG`
- `TWTIME`, `TWCOUNT`, `DIRCHG`, `DIRCNT`, `TRVTIME`, `DOORA`, `DOORB`, `RDTIME`, `STPCNT`

### Timing Configuration
- **Server startup delay**: 5 seconds
- **Device assignment delay**: 1 second
- **Periodic check interval**: 10 minutes
- **Gap detection threshold**: 5 minutes (immediate), 10 minutes (periodic)
- **New device history**: 30 days

### Chunk Sizes
- **Daily mode**: 24-hour chunks (for new device backfill)
- **Chunked mode**: 6-hour chunks (for gap filling)
- **Rate limiting**: 100ms delay between chunks

## Usage Examples

### Automatic Operation
The system runs automatically:
1. Server starts → All devices synced after 5 seconds
2. Device assigned to user → Device synced after 1 second
3. Every 10 minutes → Check for gaps and sync if needed

### Manual Operation
```javascript
// Sync specific device
POST /api/device/961a8e50-0f92-11f0-86ac-951bbb28eae1/sync

// Sync all devices
POST /api/sync-all-devices
```

## Monitoring and Logging

The system provides comprehensive logging:
- ✅ Success indicators for completed syncs
- 🔄 Progress indicators for ongoing operations
- ❌ Error indicators for failed operations
- 📥 Data fetch indicators with timestamps

## Error Handling

- Graceful handling of ThingsBoard API errors
- Database connection error recovery
- Duplicate entry handling
- Network timeout handling
- Rate limiting compliance

## Performance Considerations

- Chunked data fetching to avoid memory issues
- Rate limiting to prevent ThingsBoard overload
- Delayed execution to avoid startup conflicts
- Efficient database queries with proper indexing

## Integration with Existing System

This implementation seamlessly integrates with your existing:
- WebSocket telemetry bridge
- Device assignment system
- User management system
- Authentication middleware

The system enhances your existing telemetry handling without disrupting current functionality.
