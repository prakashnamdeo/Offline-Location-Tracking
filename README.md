# Offline Location Sync – Android Assignment

## Project Overview

This project implements a **robust offline-first live location tracking system** for Android.  
It ensures **zero loss of location data** by storing all location updates locally when the device is offline and automatically syncing them to a remote server once network connectivity is restored.

The solution is designed to work reliably in **background, offline, and poor network conditions**, following Android best practices.

---

## Key Features

- Foreground service for continuous background location tracking
- Offline storage using Room database
- Automatic sync using WorkManager when network is available
- FIFO (first-in, first-out) ordered data syncing
- Retry and backoff handling for sync failures
- Runtime permission handling
- Crash-safe and production-ready design

---

## Architecture

The project follows a **clean layered architecture**:

MainActivity (UI)
↓
ViewModel
↓
Repository
↓
Room Database (Offline Cache)
↑
Foreground Service (Location Collection)
↓
WorkManager (Network-aware Sync)
↓
Remote API (Mock Server)


---

## Component Breakdown

### MainActivity
- Requests runtime location permission
- Starts and stops the foreground service
- Displays basic tracking controls

### Foreground Service
- Uses `FusedLocationProviderClient`
- Runs as a foreground service with persistent notification
- Collects location at regular intervals
- Saves all location updates locally (online or offline)

### Room Database
Stores each location entry with:
- Latitude
- Longitude
- Accuracy
- Speed
- Timestamp
- Sync status (`isSynced`)

Ensures **no data loss** during offline periods.

### Repository
- Acts as the single source of truth
- Manages database access and sync logic
- Preserves FIFO order

### WorkManager (Sync Worker)
- Executes only when network is available
- Uploads unsynced records in order
- Retries automatically on failure
- Marks records as synced after successful upload

---

## Offline Handling Flow

Location Update
↓
Saved to Room (isSynced = false)
↓
Device Offline → continues saving
↓
Network Available
↓
WorkManager Triggered
↓
FIFO Sync to Server
↓
Records Marked as Synced


---

## Failure Handling

- **Network failure:** WorkManager retries automatically
- **Partial sync failure:** Remaining records retried later
- **Permission denial:** User notified, service not started
- **Location unavailable:** Gracefully logged without crash
- **App background / screen off:** Foreground service keeps running

---

## Permissions Used

- `ACCESS_FINE_LOCATION`
- `ACCESS_COARSE_LOCATION`
- `FOREGROUND_SERVICE`
- `FOREGROUND_SERVICE_LOCATION`
- `INTERNET`

---

## Foreground Notification

- Required for Android 8+
- Prevents system from killing the service
- Displays tracking status to the user

---

## API Data Format (Mock)

```json
{
  "employeeId": "EMP001",
  "latitude": 28.6139,
  "longitude": 77.2090,
  "accuracy": 8.5,
  "speed": 1.2,
  "timestamp": 1712230429000
}
