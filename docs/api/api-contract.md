# CyberGuard — REST API Contract

**Version:** 0.1 — Draft  
**Base Path:** `/api`

## 1. Purpose

This document defines the REST API contracts used by CyberGuard.

The API supports:

- Analyst authentication.
- Security event ingestion.
- Security alert monitoring.
- Alert investigation.
- Alert status changes.
- Severity reviews.
- Audit history retrieval.

The backend is implemented using Java and Spring Boot. The frontend uses React.

All requests and responses use JSON unless otherwise specified.

## 2. General API Rules

- All endpoints use HTTPS in deployed environments.
- Dates and timestamps use ISO 8601 with UTC.
- Internal entity identifiers use UUID, except EventSource identifiers.
- Request bodies are validated by the backend.
- Authorization is enforced by Spring Security.
- Sensitive credentials must never be returned or logged.
- Unexpected internal errors must not expose stack traces or secrets.

### Main HTTP Status Codes

| Code | Meaning |
|---|---|
| `200 OK` | Successful request |
| `201 Created` | Resource created |
| `204 No Content` | Successful operation without response body |
| `400 Bad Request` | Invalid request |
| `401 Unauthorized` | Missing or invalid authentication |
| `403 Forbidden` | Insufficient permissions |
| `404 Not Found` | Resource not found |
| `409 Conflict` | Duplicate identifier with conflicting data or invalid state transition |
| `500 Internal Server Error` | Unexpected server error |
| `503 Service Unavailable` | Temporary dependency failure |

## 3. Authentication and Security

CyberGuard uses two separate authentication mechanisms.

### Human Users

SOC analysts authenticate with username and password.

For the MVP, the browser uses a server-side session established through a secure HTTP-only cookie.

State-changing browser requests must include CSRF protection.

### External Applications

External applications authenticate using dedicated API credentials.

Proposed headers:

```http
X-CyberGuard-Key-Id: key-identifier
X-CyberGuard-API-Key: secret-api-key
```

The backend must verify:

1. The credential exists.
2. The credential secret is valid.
3. The credential is not expired or revoked.
4. The associated EventSource is active.
5. The credential belongs to the source identified in the request.

API-key authentication is separate from browser sessions.

## 4. Authentication Endpoints

### 4.1 GET /api/auth/csrf

**Purpose:** Obtain the CSRF token required for state-changing browser requests, including login.

**Authentication:** Not required.

Example response:

```json
{
  "headerName": "X-CSRF-TOKEN",
  "token": "example-csrf-token"
}
```

The browser must retain the associated session cookie and include the token in subsequent state-changing requests.

### 4.2 POST /api/auth/login

**Purpose:** Authenticate a SOC analyst.

**Authentication:** Public endpoint with CSRF protection.

#### Request

```json
{
  "username": "analyst01",
  "password": "example-password"
}
```

#### Successful Response — 200 OK

A server-side authenticated session is established.

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "username": "analyst01",
  "roles": ["SOC_ANALYST"]
}
```

The session cookie is supplied through the HTTP response headers and is not included in the JSON body.

#### Possible Errors

- `400` — Missing required fields.
- `401` — Invalid credentials or disabled account.

Authentication failures must use generic messages.

### 4.3 GET /api/auth/me

**Purpose:** Retrieve the currently authenticated user.

**Authentication:** Authenticated browser session.

#### Response — 200 OK

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "username": "analyst01",
  "roles": ["SOC_ANALYST"]
}
```

If the user is not authenticated, return `401`.

### 4.4 POST /api/auth/logout

**Purpose:** End the current authenticated session.

**Authentication:** Authenticated browser session and CSRF protection.

#### Response

`204 No Content`

The backend invalidates the session.

## 5. Security Event Ingestion

### POST /api/events

**Purpose:** Submit a security event from an authorized external application.

**Authentication:** API credential.

**Related Requirements:** RF-09, RF-10, RF-11, RF-16, RF-17.

#### Request

```json
{
  "sourceId": "shopdemo",
  "externalEventId": "login-001",
  "eventType": "LOGIN_FAILED",
  "sourceIp": "203.0.113.15",
  "occurredAt": "2026-12-24T10:30:00Z"
}
```

#### Required Fields

| Field | Type | Description |
|---|---|---|
| `sourceId` | String | Registered external application identifier |
| `externalEventId` | String | Event identifier unique within the source |
| `eventType` | String | Security event type |
| `sourceIp` | String | Valid IP address |
| `occurredAt` | ISO 8601 | Time when the event occurred |

The server generates the internal UUID and reception timestamp.

#### New Event Response — 201 Created

```json
{
  "id": "7c6f892a-c684-4a2d-b7c3-20f4ae75b801",
  "sourceId": "shopdemo",
  "externalEventId": "login-001",
  "created": true
}
```

#### Identical Retry — 200 OK

```json
{
  "id": "7c6f892a-c684-4a2d-b7c3-20f4ae75b801",
  "sourceId": "shopdemo",
  "externalEventId": "login-001",
  "created": false
}
```

The original event identifier is returned.

An identical retry must not:

- Create another SecurityEvent.
- Increase detection counts.
- Generate additional alerts.

#### Possible Errors

- `400` — Invalid event data.
- `401` — Missing or invalid API credential.
- `403` — Credential does not authorize the requested source.
- `409` — Existing event identifiers reused with different event data.
- `503` — Database temporarily unavailable.

### Event Deduplication

The database enforces:

`UNIQUE (source_id, external_event_id)`

The server must compare the submitted event with the existing stored event when these identifiers already exist.

Concurrency must not cause duplicate event creation.

## 6. Security Alert Endpoints

All alert endpoints require an authenticated user with the necessary permissions.

### 6.1 GET /api/alerts

**Purpose:** Retrieve security alerts.

**Related Requirements:** RF-03, RF-04, RF-05.

#### Query Parameters

| Parameter | Type | Description |
|---|---|---|
| `severity` | String | LOW, MEDIUM, HIGH |
| `status` | String | NEW, IN_PROGRESS, RESOLVED |
| `sort` | String | `severity` or `detectedAt` |
| `direction` | String | `asc` or `desc` |
| `page` | Integer | Zero-based page number |
| `size` | Integer | Number of results per page |

Severity filtering and sorting use the effective severity, which is the reviewed severity when present, otherwise the initial severity.

#### Example Request

```http
GET /api/alerts?severity=HIGH&status=NEW&sort=severity&direction=desc&page=0&size=20
```

#### Response — 200 OK

```json
{
  "content": [
    {
      "id": "a61cbe92-5357-40aa-82a8-7156ad1b1af3",
      "type": "REPEATED_LOGIN_FAILURES",
      "status": "NEW",
      "severity": "HIGH",
      "detectedAt": "2026-12-24T10:34:00Z"
    }
  ],
  "page": 0,
  "size": 20,
  "totalElements": 1,
  "totalPages": 1
}
```

The alert type is derived from the triggering detection rule rather than stored as an independent field in the current Alert table.

#### Possible Errors

- `400` — Invalid filter or sort parameter.
- `401` — Not authenticated.
- `403` — Insufficient permissions.

### 6.2 GET /api/alerts/{id}

**Purpose:** Retrieve full alert details and associated security events.

**Related Requirement:** RF-06.

#### Example Request

```http
GET /api/alerts/a61cbe92-5357-40aa-82a8-7156ad1b1af3
```

#### Response — 200 OK

```json
{
  "id": "a61cbe92-5357-40aa-82a8-7156ad1b1af3",
  "type": "REPEATED_LOGIN_FAILURES",
  "status": "NEW",
  "initialSeverity": "HIGH",
  "reviewedSeverity": null,
  "effectiveSeverity": "HIGH",
  "detectedAt": "2026-12-24T10:34:00Z",
  "assignedUserId": null,
  "detectionRule": {
    "id": "6097aefa-7dcd-4be4-a801-edb2ae6992c9",
    "name": "Repeated Failed Logins"
  },
  "evidence": [
    {
      "id": "7c6f892a-c684-4a2d-b7c3-20f4ae75b801",
      "eventType": "LOGIN_FAILED",
      "sourceId": "shopdemo",
      "sourceIp": "203.0.113.15",
      "occurredAt": "2026-12-24T10:30:00Z"
    }
  ]
}
```

The evidence array may contain multiple events; the example shows one entry for readability.

Viewing alert details must not change its status.

#### Possible Errors

- `401` — Not authenticated.
- `403` — Insufficient permissions.
- `404` — Alert not found.

## 7. Alert Management

### 7.1 PATCH /api/alerts/{id}/status

**Purpose:** Change an alert's investigation status.

**Related Requirements:** RF-07, RF-08.

**Authentication:** Authorized browser session with CSRF protection.

#### Request

```json
{
  "status": "IN_PROGRESS"
}
```

#### Response — 200 OK

```json
{
  "id": "a61cbe92-5357-40aa-82a8-7156ad1b1af3",
  "previousStatus": "NEW",
  "status": "IN_PROGRESS",
  "changedAt": "2026-12-24T10:45:00Z"
}
```

The backend must:

1. Verify the authenticated user's permissions.
2. Load the current alert.
3. Validate the requested transition.
4. Update the alert.
5. Create an AlertHistoryEntry.
6. Save both modifications in one transaction.

The analyst's identifier must come from the authenticated backend context, not the request body.

The confirmed MVP transition is `NEW` to `IN_PROGRESS`.

The complete transition table will be finalized before implementation.

#### Possible Errors

- `400` — Invalid status value.
- `401` — Not authenticated.
- `403` — Insufficient permissions.
- `404` — Alert not found.
- `409` — Invalid status transition or concurrent modification.

### 7.2 PATCH /api/alerts/{id}/severity

**Purpose:** Review an alert's severity.

**Related Requirements:** RF-14, RF-15.

**Authentication:** Authorized browser session with CSRF protection.

#### Request

```json
{
  "severity": "MEDIUM",
  "justification": "Investigation indicates limited impact."
}
```

#### Response — 200 OK

```json
{
  "id": "a61cbe92-5357-40aa-82a8-7156ad1b1af3",
  "initialSeverity": "HIGH",
  "reviewedSeverity": "MEDIUM",
  "effectiveSeverity": "MEDIUM",
  "reviewedAt": "2026-12-24T11:00:00Z"
}
```

The backend must:

- Preserve `initialSeverity`.
- Validate the new severity.
- Require a nonblank justification.
- Identify the authenticated analyst.
- Create an AlertHistoryEntry.
- Save the alert and history entry atomically.

#### Possible Errors

- `400` — Invalid severity or missing justification.
- `401` — Not authenticated.
- `403` — Insufficient permissions.
- `404` — Alert not found.
- `409` — Concurrent modification conflict.

## 8. Alert History

### GET /api/alerts/{id}/history

**Purpose:** Retrieve the modification history of an alert.

**Authentication:** Authorized browser session.

#### Response — 200 OK

```json
{
  "alertId": "a61cbe92-5357-40aa-82a8-7156ad1b1af3",
  "entries": [
    {
      "id": "90e198d0-a576-468a-8218-d8e932695e18",
      "changeType": "STATUS_CHANGED",
      "previousValue": "NEW",
      "newValue": "IN_PROGRESS",
      "changedByUserId": "550e8400-e29b-41d4-a716-446655440000",
      "justification": null,
      "changedAt": "2026-12-24T10:45:00Z"
    },
    {
      "id": "6a772f93-11ec-4222-8d37-4ca979cc0981",
      "changeType": "SEVERITY_REVIEWED",
      "previousValue": "HIGH",
      "newValue": "MEDIUM",
      "changedByUserId": "550e8400-e29b-41d4-a716-446655440000",
      "justification": "Investigation indicates limited impact.",
      "changedAt": "2026-12-24T11:00:00Z"
    }
  ]
}
```

History entries are read-only.

The API must not provide endpoints allowing users to edit or delete individual history entries.

## 9. Standard Error Response

All API errors should follow a consistent structure.

Example:

```json
{
  "timestamp": "2026-12-24T11:10:00Z",
  "status": 400,
  "code": "VALIDATION_ERROR",
  "message": "The provided event data is invalid.",
  "path": "/api/events"
}
```

Recommended error codes:

| Code | Description |
|---|---|
| `VALIDATION_ERROR` | Invalid request body or parameters |
| `AUTHENTICATION_FAILED` | Invalid authentication |
| `ACCESS_DENIED` | Insufficient permissions |
| `RESOURCE_NOT_FOUND` | Requested resource not found |
| `EVENT_ID_CONFLICT` | Event identifier reused with different data |
| `INVALID_STATUS_TRANSITION` | Invalid alert state change |
| `CONCURRENT_MODIFICATION` | Conflicting update |
| `INTERNAL_ERROR` | Unexpected server error |

Error messages must not disclose passwords, API keys, session identifiers, stack traces, or sensitive configuration.

## 10. API Security Requirements

### Browser Requests

- Use secure HTTP-only session cookies.
- Send CSRF tokens on state-changing requests.
- Use appropriate cookie SameSite policies.
- Validate permissions in Spring Boot.
- Never trust user identifiers or roles supplied by React.
- Configure credentialed CORS only for trusted frontend origins if frontend and backend use different origins.

### External Application Requests

- Use HTTPS.
- Validate API credentials before accepting events.
- Check the owning EventSource.
- Reject revoked and expired credentials.
- Do not expose credentials in error responses or logs.
- Do not allow arbitrary origins or browser sessions to bypass ingestion authentication.

## 11. API Endpoint Summary

| Method | Endpoint | Access |
|---|---|---|
| GET | `/api/auth/csrf` | Public |
| POST | `/api/auth/login` | Public + CSRF |
| GET | `/api/auth/me` | Authenticated user |
| POST | `/api/auth/logout` | Authenticated user + CSRF |
| POST | `/api/events` | Authorized external application |
| GET | `/api/alerts` | Authorized analyst |
| GET | `/api/alerts/{id}` | Authorized analyst |
| PATCH | `/api/alerts/{id}/status` | Authorized analyst + CSRF |
| PATCH | `/api/alerts/{id}/severity` | Authorized analyst + CSRF |
| GET | `/api/alerts/{id}/history` | Authorized
