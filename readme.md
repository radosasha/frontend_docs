# Frontend API Documentation — ShipLocate

This document describes all backend API endpoints available for the web frontend.

- **Base path**: `/api`
- **Authentication**: Most endpoints require an authenticated session (cookie-based). Public endpoints are marked with `@PermitAll`.

## Production Server URLs

The production API server is accessible at:

### Primary Production Server
- **Base URL**: `https://api.shiplocate.com`
- **API Base Path**: `https://api.shiplocate.com/api`
- **Server IP**: `192.99.145.241` (internal infrastructure)

### Access Methods
All API endpoints are accessible via:
- **HTTPS**: `https://api.shiplocate.com/api/{endpoint}`

### Important Notes
- All HTTP requests (port 80) are automatically redirected to HTTPS (port 443)
- The API is served through nginx reverse proxy
- The actual API server runs on port 8082 inside Docker container
- WebSocket connections for `/api/socket` are also supported
- CORS is configured to allow requests from authorized origins

### Example API Calls

```bash
# Health check
curl https://api.shiplocate.com/api/health

# Get server configuration (public endpoint)
curl https://api.shiplocate.com/api/server

# Login (with session cookie)
curl -X POST https://api.shiplocate.com/api/session \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "email=user@example.com&password=secret" \
  -c cookies.txt

# Get loads (requires authentication cookie)
curl https://api.shiplocate.com/api/loads \
  -b cookies.txt
```

### Verification

You can verify the API is accessible by checking the server endpoint:

```bash
curl https://api.shiplocate.com/api/server
```

This should return JSON with server configuration including version, enabled features, etc.

---

---

## Table of Contents

1. [Public Endpoints](#public-endpoints)
2. [Authentication & Session](#authentication--session)
3. [Loads (Devices)](#loads-devices)
4. [Positions](#positions)
5. [Events](#events)
6. [Users](#users)
7. [Groups](#groups)
8. [Geofences](#geofences)
9. [Notifications](#notifications)
10. [Commands](#commands)
11. [Calendars](#calendars)
12. [Drivers](#drivers)
13. [Carriers](#carriers)
14. [Locations](#locations)
15. [Orders](#orders)
16. [Maintenance](#maintenance)
17. [Attributes](#attributes)
18. [Permissions](#permissions)
19. [Route Reports](#route-reports)
20. [Server](#server)

---

## Public Endpoints

These endpoints do not require authentication (marked with `@PermitAll`).

### Health Check

#### `GET /api/health`
- **Auth**: Public
- **Response**: `200 OK` with body `"OK"` if healthy, `500` if unhealthy
- **Source**: `HealthResource.java`

### Server Configuration

#### `GET /api/server`
- **Auth**: Public
- **Response**: JSON `Server` object with feature flags (emailEnabled, textEnabled, geocoderEnabled, openIdEnabled, etc.)
- **Source**: `ServerResource.java`

### Session & Authentication

#### `GET /api/session`
- **Auth**: Public
- **Query params**:
  - `token` (optional): Token for token-based login
- **Response**: JSON `User` object or `404` if no session
- **Source**: `SessionResource.java`

#### `POST /api/session`
- **Auth**: Public
- **Content-Type**: `application/x-www-form-urlencoded`
- **Form params**:
  - `email` (string, required)
  - `password` (string, required)
  - `code` (integer, optional): TOTP code
- **Response**: JSON `User` object on success
- **Errors**:
  - `401` with header `WWW-Authenticate: TOTP` if TOTP code required
  - `401` on invalid credentials
- **Source**: `SessionResource.java`

#### `GET /api/session/openid/auth`
- **Auth**: Public
- **Response**: `303 See Other` redirect to OpenID provider
- **Source**: `SessionResource.java`

#### `GET /api/session/openid/callback`
- **Auth**: Public
- **Response**: `303 See Other` redirect after OpenID callback
- **Source**: `SessionResource.java`

### Password Management

#### `POST /api/password/reset`
- **Auth**: Public
- **Content-Type**: `application/x-www-form-urlencoded`
- **Form params**:
  - `email` (string, required)
- **Response**: `200 OK` (always returns success, even if email not found)
- **Source**: `PasswordResource.java`

#### `POST /api/password/update`
- **Auth**: Public
- **Content-Type**: `application/x-www-form-urlencoded`
- **Form params**:
  - `token` (string, required): Password reset token
  - `password` (string, required): New password
- **Response**: `200 OK` on success, `404` if token invalid
- **Source**: `PasswordResource.java`

### User Registration

#### `POST /api/users`
- **Auth**: Public (if registration enabled) or Authenticated
- **Content-Type**: `application/json`
- **Body**: JSON `User` object
- **Response**: JSON `User` object with generated `id`
- **Notes**: 
  - Public if server registration is enabled and no users exist (first user becomes admin)
  - Otherwise requires authentication
- **Source**: `UserResource.java`

#### `POST /api/users/totp`
- **Auth**: Public
- **Response**: JSON string with TOTP key
- **Source**: `UserResource.java`

### Address Autocomplete

#### `POST /api/location/autocomplete`
- **Auth**: Public
- **Content-Type**: `application/json`
- **Body**: JSON `AddressAutocompleteRequest`:
  ```json
  {
    "text": "search query",
    "countries": ["US", "CA"],
    "limit": 10
  }
  ```
- **Response**: JSON array of `AddressSuggestion` objects
- **Source**: `AddressAutocompleteResource.java`

### Logs Upload

#### `POST /api/logs/upload`
- **Auth**: Public
- **Content-Type**: `multipart/form-data`
- **Form params**:
  - `clientId` (string, required): 8-200 characters, alphanumeric with dots, dashes, underscores
  - `archive` (file, required): ZIP, TAR, or TAR.GZ file, max 50MB
- **Response**: JSON `{"success": true, "message": "..."}`
- **Source**: `LogsResource.java`

#### `POST /api/logs/upload-files`
- **Auth**: Public
- **Content-Type**: `multipart/form-data`
- **Form params**:
  - `clientId` (string, required): 8-200 characters
  - `files` (file[], required): Array of log files, max 50MB each
- **Response**: JSON `{"success": true, "message": "..."}`
- **Source**: `LogsResource.java`

---

## Authentication & Session

### Session Management

#### `GET /api/session`
- **Auth**: Public (see Public Endpoints section)

#### `POST /api/session`
- **Auth**: Public (see Public Endpoints section)

#### `DELETE /api/session`
- **Auth**: Authenticated
- **Response**: `204 No Content`
- **Source**: `SessionResource.java`

#### `GET /api/session/{id}`
- **Auth**: Authenticated
- **Path params**:
  - `id` (long): User ID
- **Response**: JSON `User` object
- **Source**: `SessionResource.java`

#### `POST /api/session/token`
- **Auth**: Authenticated
- **Content-Type**: `application/x-www-form-urlencoded`
- **Form params**:
  - `expiration` (Date, optional): Token expiration date
- **Response**: JSON string with token
- **Source**: `SessionResource.java`

---

## Loads (Devices)

All endpoints require authentication and permission to access the load.

### List Loads

#### `GET /api/loads`
- **Auth**: Authenticated
- **Query params**:
  - `all` (boolean, optional): Get all loads (admin only)
  - `userId` (long, optional): Filter by user ID
  - `uniqueId` (string[], optional): Filter by unique IDs
  - `id` (long[], optional): Filter by load IDs
  - `excludeAttributes` (boolean, optional): Exclude attributes from response
  - `includeStops` (boolean, optional): Include stops in response
  - `search` (string, optional): Search in uniqueId, phone, description
  - `sortBy` (string, optional): Sort field (uniqueId, phone, loadStatus, createdAt, description)
  - `sortOrder` (string, optional): "asc" or "desc" (default: "asc")
  - `delivered` (boolean, optional): Filter by delivered status
- **Response**: JSON array of `Load` objects
- **Source**: `LoadResource.java`

### Get Single Load

#### `GET /api/loads/{id}`
- **Auth**: Authenticated
- **Path params**:
  - `id` (long): Load ID
- **Response**: JSON `Load` object with stops and current location
- **Source**: `LoadResource.java`

### Create Load

#### `POST /api/loads`
- **Auth**: Authenticated
- **Content-Type**: `application/json`
- **Body**: JSON `Load` object (with optional `stops` array)
- **Response**: JSON `Load` object with generated `id`
- **Notes**: 
  - Automatically sets status to `ASSIGNED` if phone provided, `NOT_ASSIGNED` otherwise
  - Sends push notification if phone number exists
- **Source**: `LoadResource.java`

### Update Load

#### `PUT /api/loads/{id}`
- **Auth**: Authenticated
- **Content-Type**: `application/json`
- **Body**: JSON `Load` object (with optional `stops` array)
- **Response**: JSON `Load` object
- **Notes**: 
  - Updates stops if provided
  - Sends push notifications on phone changes
  - Updates status based on phone presence
- **Source**: `LoadResource.java`

### Delete Load

#### `DELETE /api/loads/{id}`
- **Auth**: Authenticated
- **Path params**:
  - `id` (long): Load ID
- **Response**: `204 No Content`
- **Source**: `LoadResource.java`

### Load Actions

#### `POST /api/loads/{id}/unlink`
- **Auth**: Authenticated
- **Response**: JSON `Load` object with phone set to null and status `NOT_ASSIGNED`
- **Notes**: Sends push notification if load was in transit
- **Source**: `LoadResource.java`

#### `POST /api/loads/{id}/send-silent-push`
- **Auth**: Authenticated
- **Response**: JSON `{"status": "ok", "message": "Silent push sent successfully"}`
- **Notes**: Requires load to have phone number
- **Source**: `LoadResource.java`

#### `POST /api/loads/{id}/restart-device`
- **Auth**: Authenticated
- **Response**: JSON `{"status": "ok", "message": "Restart device notification sent successfully"}`
- **Notes**: Requires load to have phone number
- **Source**: `LoadResource.java`

#### `POST /api/loads/{id}/deliver`
- **Auth**: Authenticated
- **Response**: JSON `Load` object with status set to `DELIVERED`
- **Source**: `LoadResource.java`

### Load Accumulators

#### `PUT /api/loads/{id}/accumulators`
- **Auth**: Authenticated
- **Content-Type**: `application/json`
- **Body**: JSON `LoadAccumulators` object:
  ```json
  {
    "loadId": 123,
    "totalDistance": 1000.5,
    "hours": 8.5
  }
  ```
- **Response**: `204 No Content`
- **Source**: `LoadResource.java`

### Load Image

#### `POST /api/loads/{id}/image`
- **Auth**: Authenticated
- **Content-Type**: `image/*` (jpeg, png, gif, webp, svg)
- **Body**: Binary image data (max 500KB)
- **Response**: JSON string with filename (e.g., `"device.jpg"`)
- **Source**: `LoadResource.java`

### Share Load

#### `POST /api/loads/share`
- **Auth**: Authenticated
- **Content-Type**: `application/x-www-form-urlencoded`
- **Form params**:
  - `loadId` (long, required)
  - `expiration` (Date, required)
- **Response**: JSON string with share token/URL
- **Source**: `LoadResource.java`

### Load Notes

#### `POST /api/loads/{id}/notes`
- **Auth**: Authenticated
- **Content-Type**: `application/json`
- **Body**: JSON object:
  ```json
  {
    "note": "Note text"
  }
  ```
- **Response**: JSON `LoadNote` object
- **Source**: `LoadResource.java`

### Load Messages

#### `POST /api/loads/{id}/messages`
- **Auth**: Authenticated
- **Content-Type**: `application/json`
- **Body**: JSON object:
  ```json
  {
    "message": "Message text"
  }
  ```
- **Response**: JSON `ChatMessage` object
- **Notes**: Sends push notification to driver
- **Source**: `LoadResource.java`

### Load Activity

#### `GET /api/loads/{id}/activity`
- **Auth**: Authenticated
- **Response**: JSON array of activity objects:
  ```json
  [
    {
      "title": "Load created",
      "description": "Load created",
      "type": "StatusChanged",
      "isystem": true,
      "createdAt": "2025-01-01T00:00:00Z"
    }
  ]
  ```
- **Notes**: Returns status changes, notes, messages, and completed stops
- **Source**: `LoadResource.java`

---

## Positions

### Get Positions

#### `GET /api/positions`
- **Auth**: Authenticated
- **Query params**:
  - `loadId` (long, optional): Filter by load ID
  - `id` (long[], optional): Get specific positions by ID
  - `geofenceId` (long, optional): Filter by geofence
  - `from` (Date, optional): Start date (requires `to`)
  - `to` (Date, optional): End date (requires `from`)
- **Response**: JSON array of `Position` objects
- **Notes**: 
  - If `loadId` provided without `from`/`to`, returns latest positions
  - If `from`/`to` provided, returns positions in range
  - If no params, returns latest positions for all accessible loads
- **Source**: `PositionResource.java`

### Delete Position

#### `DELETE /api/positions/{id}`
- **Auth**: Authenticated (requires non-readonly user)
- **Path params**:
  - `id` (long): Position ID
- **Response**: `204 No Content`
- **Source**: `PositionResource.java`

#### `DELETE /api/positions`
- **Auth**: Authenticated (requires non-readonly user)
- **Query params**:
  - `loadId` (long, required)
  - `from` (Date, required)
  - `to` (Date, required)
- **Response**: `204 No Content`
- **Source**: `PositionResource.java`

---

## Events

### Get Event

#### `GET /api/events/{id}`
- **Auth**: Authenticated
- **Path params**:
  - `id` (long): Event ID
- **Response**: JSON `Event` object
- **Source**: `EventResource.java`

---

## Users

### List Users

#### `GET /api/users`
- **Auth**: Authenticated
- **Query params**:
  - `all` (boolean, optional): Get all users (admin only)
  - `userId` (long, optional): Filter by user ID
  - `loadId` (long, optional): Filter by load ID
  - `excludeAttributes` (boolean, optional): Exclude attributes
- **Response**: JSON array of `User` objects
- **Source**: `UserResource.java`

### Get Single User

#### `GET /api/users/{id}`
- **Auth**: Authenticated (inherited from `BaseObjectResource`)
- **Path params**:
  - `id` (long): User ID
- **Response**: JSON `User` object
- **Source**: `UserResource.java` (inherited)

### Create User

#### `POST /api/users`
- **Auth**: Public (if registration enabled) or Authenticated (see Public Endpoints)
- **Content-Type**: `application/json`
- **Body**: JSON `User` object
- **Response**: JSON `User` object with generated `id`
- **Source**: `UserResource.java`

### Update User

#### `PUT /api/users/{id}`
- **Auth**: Authenticated (inherited from `BaseObjectResource`)
- **Content-Type**: `application/json`
- **Body**: JSON `User` object
- **Response**: JSON `User` object
- **Source**: `UserResource.java` (inherited)

### Delete User

#### `DELETE /api/users/{id}`
- **Auth**: Authenticated (inherited from `BaseObjectResource`)
- **Path params**:
  - `id` (long): User ID
- **Response**: `204 No Content`
- **Notes**: If deleting own user, session is cleared
- **Source**: `UserResource.java`

---

## Groups

All endpoints inherit from `SimpleObjectResource` with standard CRUD operations.

### List Groups

#### `GET /api/groups`
- **Auth**: Authenticated
- **Query params**:
  - `all` (boolean, optional)
  - `userId` (long, optional)
  - `excludeAttributes` (boolean, optional)
- **Response**: JSON array of `Group` objects (sorted by name)
- **Source**: `GroupResource.java`

### Get Single Group

#### `GET /api/groups/{id}`
- **Auth**: Authenticated
- **Response**: JSON `Group` object
- **Source**: `GroupResource.java` (inherited)

### Create Group

#### `POST /api/groups`
- **Auth**: Authenticated
- **Content-Type**: `application/json`
- **Body**: JSON `Group` object
- **Response**: JSON `Group` object
- **Source**: `GroupResource.java` (inherited)

### Update Group

#### `PUT /api/groups/{id}`
- **Auth**: Authenticated
- **Content-Type**: `application/json`
- **Body**: JSON `Group` object
- **Response**: JSON `Group` object
- **Source**: `GroupResource.java` (inherited)

### Delete Group

#### `DELETE /api/groups/{id}`
- **Auth**: Authenticated
- **Response**: `204 No Content`
- **Source**: `GroupResource.java` (inherited)

---

## Geofences

All endpoints inherit from `ExtendedObjectResource` with standard CRUD operations.

### List Geofences

#### `GET /api/geofences`
- **Auth**: Authenticated
- **Query params**:
  - `all` (boolean, optional)
  - `userId` (long, optional)
  - `groupId` (long, optional)
  - `loadId` (long, optional)
  - `excludeAttributes` (boolean, optional)
- **Response**: JSON array of `Geofence` objects (sorted by name)
- **Source**: `GeofenceResource.java`

### Get Single Geofence

#### `GET /api/geofences/{id}`
- **Auth**: Authenticated
- **Response**: JSON `Geofence` object
- **Source**: `GeofenceResource.java` (inherited)

### Create Geofence

#### `POST /api/geofences`
- **Auth**: Authenticated
- **Content-Type**: `application/json`
- **Body**: JSON `Geofence` object
- **Response**: JSON `Geofence` object
- **Source**: `GeofenceResource.java` (inherited)

### Update Geofence

#### `PUT /api/geofences/{id}`
- **Auth**: Authenticated
- **Content-Type**: `application/json`
- **Body**: JSON `Geofence` object
- **Response**: JSON `Geofence` object
- **Source**: `GeofenceResource.java` (inherited)

### Delete Geofence

#### `DELETE /api/geofences/{id}`
- **Auth**: Authenticated
- **Response**: `204 No Content`
- **Source**: `GeofenceResource.java` (inherited)

---

## Notifications

### List Notifications

#### `GET /api/notifications`
- **Auth**: Authenticated
- **Query params**:
  - `all` (boolean, optional)
  - `userId` (long, optional)
  - `groupId` (long, optional)
  - `loadId` (long, optional)
  - `excludeAttributes` (boolean, optional)
- **Response**: JSON array of `Notification` objects (sorted by description)
- **Source**: `NotificationResource.java`

### Get Event Types

#### `GET /api/notifications/types`
- **Auth**: Authenticated
- **Response**: JSON array of `Typed` objects with event type names
- **Source**: `NotificationResource.java`

### Get Notificators

#### `GET /api/notifications/notificators`
- **Auth**: Authenticated
- **Query params**:
  - `announcement` (boolean, optional): Filter announcement-compatible notificators
- **Response**: JSON array of `Typed` objects with notificator types
- **Source**: `NotificationResource.java`

### Test Notification

#### `POST /api/notifications/test`
- **Auth**: Authenticated
- **Response**: `204 No Content`
- **Notes**: Sends test notification via all notificators
- **Source**: `NotificationResource.java`

#### `POST /api/notifications/test/{notificator}`
- **Auth**: Authenticated
- **Path params**:
  - `notificator` (string): Notificator type
- **Response**: `204 No Content`
- **Source**: `NotificationResource.java`

### Send Notification

#### `POST /api/notifications/send/{notificator}`
- **Auth**: Authenticated (requires manager role)
- **Path params**:
  - `notificator` (string): Notificator type
- **Query params**:
  - `userId` (long[], optional): Target user IDs (empty = all accessible users)
- **Content-Type**: `application/json`
- **Body**: JSON `NotificationMessage` object
- **Response**: `204 No Content`
- **Source**: `NotificationResource.java`

### Standard CRUD

#### `GET /api/notifications/{id}`
- **Auth**: Authenticated
- **Response**: JSON `Notification` object
- **Source**: `NotificationResource.java` (inherited)

#### `POST /api/notifications`
- **Auth**: Authenticated
- **Content-Type**: `application/json`
- **Body**: JSON `Notification` object
- **Response**: JSON `Notification` object
- **Source**: `NotificationResource.java` (inherited)

#### `PUT /api/notifications/{id}`
- **Auth**: Authenticated
- **Content-Type**: `application/json`
- **Body**: JSON `Notification` object
- **Response**: JSON `Notification` object
- **Source**: `NotificationResource.java` (inherited)

#### `DELETE /api/notifications/{id}`
- **Auth**: Authenticated
- **Response**: `204 No Content`
- **Source**: `NotificationResource.java` (inherited)

---

## Commands

### List Commands

#### `GET /api/commands`
- **Auth**: Authenticated
- **Query params**:
  - `all` (boolean, optional)
  - `userId` (long, optional)
  - `groupId` (long, optional)
  - `loadId` (long, optional)
  - `excludeAttributes` (boolean, optional)
- **Response**: JSON array of `Command` objects (sorted by description)
- **Source**: `CommandResource.java`

### Get Available Commands

#### `GET /api/commands/send`
- **Auth**: Authenticated
- **Query params**:
  - `loadId` (long, required)
- **Response**: JSON array of `Command` objects available for the load
- **Notes**: Filters commands based on device protocol support
- **Source**: `CommandResource.java`

### Send Command

#### `POST /api/commands/send`
- **Auth**: Authenticated
- **Query params**:
  - `groupId` (long, optional): Send to all loads in group
- **Content-Type**: `application/json`
- **Body**: JSON `Command` object
- **Response**: 
  - `202 Accepted` with `QueuedCommand` object if queued
  - `200 OK` with `Command` object if sent immediately
- **Source**: `CommandResource.java`

### Get Command Types

#### `GET /api/commands/types`
- **Auth**: Authenticated
- **Query params**:
  - `loadId` (long, optional): Filter by load (returns protocol-specific types)
  - `textChannel` (boolean, optional): Filter text channel commands
- **Response**: JSON array of `Typed` objects with command type names
- **Source**: `CommandResource.java`

### Standard CRUD

#### `GET /api/commands/{id}`
- **Auth**: Authenticated
- **Response**: JSON `Command` object
- **Source**: `CommandResource.java` (inherited)

#### `POST /api/commands`
- **Auth**: Authenticated
- **Content-Type**: `application/json`
- **Body**: JSON `Command` object
- **Response**: JSON `Command` object
- **Source**: `CommandResource.java` (inherited)

#### `PUT /api/commands/{id}`
- **Auth**: Authenticated
- **Content-Type**: `application/json`
- **Body**: JSON `Command` object
- **Response**: JSON `Command` object
- **Source**: `CommandResource.java` (inherited)

#### `DELETE /api/commands/{id}`
- **Auth**: Authenticated
- **Response**: `204 No Content`
- **Source**: `CommandResource.java` (inherited)

---

## Calendars

All endpoints inherit from `SimpleObjectResource` with standard CRUD operations.

### List Calendars

#### `GET /api/calendars`
- **Auth**: Authenticated
- **Query params**:
  - `all` (boolean, optional)
  - `userId` (long, optional)
  - `excludeAttributes` (boolean, optional)
- **Response**: JSON array of `Calendar` objects (sorted by name)
- **Source**: `CalendarResource.java`

### Standard CRUD

#### `GET /api/calendars/{id}`
#### `POST /api/calendars`
#### `PUT /api/calendars/{id}`
#### `DELETE /api/calendars/{id}`
- **Auth**: Authenticated
- **Source**: `CalendarResource.java` (inherited)

---

## Drivers

All endpoints inherit from `ExtendedObjectResource` with standard CRUD operations.

### List Drivers

#### `GET /api/drivers`
- **Auth**: Authenticated
- **Query params**:
  - `all` (boolean, optional)
  - `userId` (long, optional)
  - `groupId` (long, optional)
  - `loadId` (long, optional)
  - `excludeAttributes` (boolean, optional)
- **Response**: JSON array of `Driver` objects (sorted by name)
- **Source**: `DriverResource.java`

### Standard CRUD

#### `GET /api/drivers/{id}`
#### `POST /api/drivers`
#### `PUT /api/drivers/{id}`
#### `DELETE /api/drivers/{id}`
- **Auth**: Authenticated
- **Source**: `DriverResource.java` (inherited)

---

## Carriers

### List Carriers

#### `GET /api/carriers`
- **Auth**: Authenticated
- **Query params**:
  - `all` (boolean, optional)
  - `userId` (long, optional)
  - `excludeAttributes` (boolean, optional)
- **Response**: JSON array of `Carrier` objects (sorted by name)
- **Source**: `CarrierResource.java`

### Search Carriers

#### `GET /api/carriers/search`
- **Auth**: Authenticated
- **Query params**:
  - `query` (string, optional): Search in name, dot, mc, phone, email
  - `limit` (int, optional, default: 10, max: 25): Result limit
- **Response**: JSON array of `Carrier` objects matching search
- **Source**: `CarrierResource.java`

### Duplicate Carrier

#### `POST /api/carriers/{id}/duplicate`
#### `POST /api/carriers/duplicate/{id}`
- **Auth**: Authenticated
- **Path params**:
  - `id` (long): Carrier ID to duplicate
- **Response**: JSON `Carrier` object (new duplicate)
- **Source**: `CarrierResource.java`

### Delete Carrier (POST)

#### `POST /api/carriers/{id}/delete`
- **Auth**: Authenticated
- **Response**: `204 No Content`
- **Source**: `CarrierResource.java`

### Standard CRUD

#### `GET /api/carriers/{id}`
#### `POST /api/carriers`
#### `PUT /api/carriers/{id}`
#### `DELETE /api/carriers/{id}`
- **Auth**: Authenticated
- **Source**: `CarrierResource.java` (inherited)

---

## Locations

### List Locations

#### `GET /api/locations`
- **Auth**: Authenticated
- **Query params**:
  - `all` (boolean, optional)
  - `userId` (long, optional)
  - `excludeAttributes` (boolean, optional)
- **Response**: JSON array of `Location` objects (sorted by name)
- **Source**: `LocationResource.java`

### Search Locations

#### `GET /api/locations/search`
- **Auth**: Authenticated
- **Query params**:
  - `query` (string, optional): Search in name, address
  - `limit` (int, optional, default: 10, max: 25): Result limit
- **Response**: JSON array of `Location` objects matching search
- **Source**: `LocationResource.java`

### Duplicate Location

#### `POST /api/locations/{id}/duplicate`
#### `POST /api/locations/duplicate/{id}`
#### `POST /api/locations/duplicate?id={id}`
- **Auth**: Authenticated
- **Path/Query params**:
  - `id` (long): Location ID to duplicate
- **Response**: JSON `Location` object (new duplicate)
- **Source**: `LocationResource.java`

### Delete Location (POST)

#### `POST /api/locations/{id}/delete`
- **Auth**: Authenticated
- **Response**: `204 No Content`
- **Source**: `LocationResource.java`

### Standard CRUD

#### `GET /api/locations/{id}`
#### `POST /api/locations`
#### `PUT /api/locations/{id}`
#### `DELETE /api/locations/{id}`
- **Auth**: Authenticated
- **Source**: `LocationResource.java` (inherited)

---

## Orders

All endpoints inherit from `SimpleObjectResource` with standard CRUD operations.

### List Orders

#### `GET /api/orders`
- **Auth**: Authenticated
- **Query params**:
  - `all` (boolean, optional)
  - `userId` (long, optional)
  - `excludeAttributes` (boolean, optional)
- **Response**: JSON array of `Order` objects (sorted by description)
- **Source**: `OrderResource.java`

### Standard CRUD

#### `GET /api/orders/{id}`
#### `POST /api/orders`
#### `PUT /api/orders/{id}`
#### `DELETE /api/orders/{id}`
- **Auth**: Authenticated
- **Source**: `OrderResource.java` (inherited)

---

## Maintenance

All endpoints inherit from `ExtendedObjectResource` with standard CRUD operations.

### List Maintenance

#### `GET /api/maintenance`
- **Auth**: Authenticated
- **Query params**:
  - `all` (boolean, optional)
  - `userId` (long, optional)
  - `groupId` (long, optional)
  - `loadId` (long, optional)
  - `excludeAttributes` (boolean, optional)
- **Response**: JSON array of `Maintenance` objects (sorted by name)
- **Source**: `MaintenanceResource.java`

### Standard CRUD

#### `GET /api/maintenance/{id}`
#### `POST /api/maintenance`
#### `PUT /api/maintenance/{id}`
#### `DELETE /api/maintenance/{id}`
- **Auth**: Authenticated
- **Source**: `MaintenanceResource.java` (inherited)

---

## Attributes

### List Attributes

#### `GET /api/attributes/computed`
- **Auth**: Authenticated
- **Query params**:
  - `all` (boolean, optional)
  - `userId` (long, optional)
  - `groupId` (long, optional)
  - `loadId` (long, optional)
  - `excludeAttributes` (boolean, optional)
- **Response**: JSON array of `Attribute` objects (sorted by description)
- **Source**: `AttributeResource.java`

### Test Attribute

#### `POST /api/attributes/computed/test`
- **Auth**: Authenticated (admin only)
- **Query params**:
  - `loadId` (long, required)
- **Content-Type**: `application/json`
- **Body**: JSON `Attribute` object
- **Response**: Computed attribute value (number, boolean, or string)
- **Source**: `AttributeResource.java`

### Standard CRUD

#### `GET /api/attributes/computed/{id}`
#### `POST /api/attributes/computed`
#### `PUT /api/attributes/computed/{id}`
#### `DELETE /api/attributes/computed/{id}`
- **Auth**: Authenticated (admin only for POST/PUT/DELETE)
- **Source**: `AttributeResource.java` (inherited)

---

## Permissions

### Add Permission

#### `POST /api/permissions`
- **Auth**: Authenticated (non-readonly)
- **Content-Type**: `application/json`
- **Body**: JSON object with permission fields:
  ```json
  {
    "ownerClass": "User",
    "ownerId": 1,
    "propertyClass": "Load",
    "propertyId": 123
  }
  ```
- **Response**: `204 No Content`
- **Source**: `PermissionsResource.java`

### Add Permissions (Bulk)

#### `POST /api/permissions/bulk`
- **Auth**: Authenticated (non-readonly)
- **Content-Type**: `application/json`
- **Body**: JSON array of permission objects
- **Response**: `204 No Content`
- **Source**: `PermissionsResource.java`

### Remove Permission

#### `DELETE /api/permissions`
- **Auth**: Authenticated (non-readonly)
- **Content-Type**: `application/json`
- **Body**: JSON object with permission fields
- **Response**: `204 No Content`
- **Source**: `PermissionsResource.java`

### Remove Permissions (Bulk)

#### `DELETE /api/permissions/bulk`
- **Auth**: Authenticated (non-readonly)
- **Content-Type**: `application/json`
- **Body**: JSON array of permission objects
- **Response**: `204 No Content`
- **Source**: `PermissionsResource.java`

---

## Route Reports

### Get Route Report

#### `GET /api/reports/route`
- **Auth**: Authenticated
- **Query params**:
  - `deviceId` (long[], optional): Load IDs (at least one of deviceId or groupId required)
  - `groupId` (long[], optional): Group IDs (at least one of deviceId or groupId required)
  - `from` (Date, optional): Start date (requires `to`)
  - `to` (Date, optional): End date (requires `from`)
- **Response**: JSON array of `Position` objects (sorted by fixTime)
- **Errors**:
  - `400` if both `deviceId` and `groupId` are empty
  - `400` if only one of `from`/`to` is provided
- **Source**: `RouteReportResource.java`

---

## Server

### Get Server Configuration

#### `GET /api/server`
- **Auth**: Public (see Public Endpoints section)

### Update Server Configuration

#### `PUT /api/server`
- **Auth**: Authenticated (admin only)
- **Content-Type**: `application/json`
- **Body**: JSON `Server` object
- **Response**: JSON `Server` object
- **Source**: `ServerResource.java`

### Geocode

#### `GET /api/server/geocode`
- **Auth**: Authenticated
- **Query params**:
  - `latitude` (double, required)
  - `longitude` (double, required)
- **Response**: JSON string with address
- **Errors**: `500` if geocoding not enabled
- **Source**: `ServerResource.java`

### Get Timezones

#### `GET /api/server/timezones`
- **Auth**: Authenticated
- **Response**: JSON array of timezone ID strings
- **Source**: `ServerResource.java`

### Upload File

#### `POST /api/server/file/{path}`
- **Auth**: Authenticated (admin only)
- **Content-Type**: `*/*`
- **Body**: Binary file data
- **Path params**:
  - `path` (string): File path relative to web root
- **Response**: `200 OK`
- **Source**: `ServerResource.java`

### Garbage Collection

#### `GET /api/server/gc`
- **Auth**: Authenticated (admin only)
- **Response**: `200 OK`
- **Notes**: Triggers Java garbage collection
- **Source**: `ServerResource.java`

### Get Cache Status

#### `GET /api/server/cache`
- **Auth**: Authenticated (admin only)
- **Response**: JSON string with cache status
- **Source**: `ServerResource.java`

### Reboot Server

#### `POST /api/server/reboot`
- **Auth**: Authenticated (admin only)
- **Response**: `200 OK` (then server exits with code 130)
- **Source**: `ServerResource.java`

---

## Common Patterns

### Standard CRUD Operations

Most resources extend `BaseObjectResource` or `SimpleObjectResource`/`ExtendedObjectResource`, which provide standard CRUD operations:

- **GET** `/api/{resource}` - List all (with query params for filtering)
- **GET** `/api/{resource}/{id}` - Get single
- **POST** `/api/{resource}` - Create
- **PUT** `/api/{resource}/{id}` - Update
- **DELETE** `/api/{resource}/{id}` - Delete

### Query Parameters

Common query parameters across list endpoints:

- `all` (boolean): Get all items (admin only, otherwise filtered by permissions)
- `userId` (long): Filter by user ID
- `groupId` (long): Filter by group ID (ExtendedObjectResource only)
- `loadId` (long): Filter by load ID (ExtendedObjectResource only)
- `excludeAttributes` (boolean): Exclude attributes from response

### Authentication

- Most endpoints require an authenticated session (cookie-based)
- Public endpoints are marked with `@PermitAll` in the source code
- Some endpoints require admin privileges (noted in documentation)

### Error Responses

- `400 Bad Request`: Invalid request parameters
- `401 Unauthorized`: Authentication required or failed
- `403 Forbidden`: Insufficient permissions
- `404 Not Found`: Resource not found
- `500 Internal Server Error`: Server error

---

## Source Files

All API resources are located in:
- `src/main/java/com/shiplocate/api/resource/*.java`
- Base classes: `src/main/java/com/shiplocate/api/BaseResource.java`, `BaseObjectResource.java`, etc.
