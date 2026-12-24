# CyberGuard — Software Architecture

**Version:** 0.1 — Draft

## 1. Overview

CyberGuard is a web-based security event monitoring and threat detection application.

The application follows a **modular monolithic architecture**, using a React frontend, a Java Spring Boot backend, and a PostgreSQL database.

The architecture aims to provide:

- Secure event collection.
- Rule-based threat detection.
- Alert investigation and management.
- Role-based authorization.
- Auditability and maintainability.
- Automated testing.

## 2. High-Level Architecture

```mermaid
flowchart TB
    A["SOC Analyst"]
    B["External Application — ShopDemo"]

    subgraph Frontend["Frontend — React"]
        UI["SOC Dashboard"]
    end

    subgraph Backend["Backend — Spring Boot"]
        API["REST Controllers"]
        SEC["Spring Security"]
        ING["Event Ingestion Service"]
        DET["Detection Engine"]
        ALT["Alert Service"]
        AUTH["Authentication Services"]
        REP["Spring Data Repositories"]
    end

    DB[("PostgreSQL")]

    A --> UI
    UI -->|"HTTPS / REST"| SEC
    B -->|"HTTPS / Events API"| SEC
    SEC --> API

    API --> ING
    API --> ALT
    API --> AUTH

    ING --> DET
    ING --> REP
    DET --> REP
    ALT --> REP
    AUTH --> REP

    REP --> DB
```

## 3. Frontend Layer

**Technology:** React, JavaScript, CSS

The frontend provides the analyst interface.

### Responsibilities

- User login.
- Security alert dashboard.
- Alert filtering and sorting.
- Alert investigation details.
- Alert status management.
- Severity review with justification.
- Displaying alert modification history.

The frontend communicates with the backend through REST APIs.

All authorization decisions must be enforced by the backend.

## 4. Backend Layer

**Technology:** Java and Spring Boot

The backend is organized into several responsibilities.

### 4.1 REST Controllers

Controllers receive HTTP requests, validate request formats, and return appropriate responses.

Planned controllers:

- `AuthController`
- `SecurityEventController`
- `AlertController`

Controllers must not contain complex business logic.

### 4.2 Application Services

#### EventIngestionService

Responsible for:

- Processing authorized event submissions.
- Validating submitted events.
- Handling identical retries.
- Rejecting conflicting event identifiers.
- Persisting new events.
- Initiating detection.

#### DetectionEngine

Responsible for:

- Loading enabled detection rules.
- Evaluating new events.
- Applying event thresholds and time windows.
- Creating alerts when detection conditions are satisfied.
- Linking alerts to supporting events.

#### AlertService

Responsible for:

- Retrieving alerts.
- Filtering and sorting alerts.
- Changing alert status.
- Reviewing alert severity.
- Enforcing business rules.
- Saving alert modifications and history atomically.

#### EventSourceAuthService

Responsible for:

- Authenticating external applications.
- Verifying API credentials.
- Checking credential expiration and revocation.
- Ensuring that a credential is authorized for the requested EventSource.

### 4.3 Domain Layer

The domain layer contains the principal business classes:

- `User`
- `Role`
- `EventSource`
- `ApiCredential`
- `SecurityEvent`
- `DetectionRule`
- `Alert`
- `AlertHistoryEntry`

Domain objects implement business rules independently of HTTP controllers and frontend components.

## 5. Persistence Layer

**Technology:** PostgreSQL and Spring Data JPA

The database stores users, roles, external application credentials, security events, detection rules, alerts, and audit history.

Repository interfaces provide persistence operations.

Database changes will be managed through versioned migrations.

The database structure is documented in:

`docs/diagrams/erd.md`

## 6. Security Architecture

### Analyst Authentication

Analysts authenticate using Spring Security.

The MVP will evaluate server-side sessions using secure cookies.

The security implementation must include:

- Secure password hashing.
- HTTPS in deployment.
- Secure session handling.
- CSRF protection when cookie-based authentication is used.
- Backend authorization checks.
- Protection against unauthorized requests.

### External Application Authentication

External applications authenticate independently of human users.

API credentials must:

- Be associated with a registered EventSource.
- Be verified securely.
- Be revocable.
- Support expiration.
- Never be logged or stored as plaintext secrets.

### Authorization

The MVP requires the `SOC_ANALYST` role.

Permissions will be explicitly defined before implementing protected operations.

React may hide unavailable actions for usability, but backend authorization remains mandatory.

## 7. Event Ingestion Workflow

```mermaid
sequenceDiagram
    participant App as External Application
    participant API as Spring Boot API
    participant Auth as Source Authentication
    participant Ingestion as EventIngestionService
    participant DB as PostgreSQL
    participant Engine as DetectionEngine

    App->>API: Submit security event
    API->>Auth: Verify source credentials
    Auth-->>API: Authorized source
    API->>Ingestion: Validate and process event
    Ingestion->>DB: Check or insert unique event

    alt Identical event retry
        DB-->>Ingestion: Existing event ID
        Ingestion-->>API: Existing event ID
    else New event
        DB-->>Ingestion: New event
        Ingestion->>Engine: Evaluate new event
        Engine->>DB: Read matching events and rules
        opt Detection rule triggered
            Engine->>DB: Store alert and evidence
        end
        Ingestion-->>API: New event ID after commit
    end

    API-->>App: Response
```

### Ingestion Rules

- Only authenticated applications can submit events.
- Each event is uniquely identified by `(sourceId, externalEventId)`.
- Identical retries return the existing internal event identifier.
- Conflicting event data using the same identifiers is rejected.
- Events must be validated before acceptance.
- An event must be committed before successful ingestion is acknowledged.

For the initial implementation, event storage and synchronous detection are planned within a controlled database transaction. Concurrency behavior and recovery must be verified with integration tests.

## 8. Detection Workflow

The MVP supports the following detection scenario:

**Rule:** Repeated failed login attempts.

- Event type: `LOGIN_FAILED`
- Grouping: Same EventSource and source IP.
- Threshold: 5 distinct events.
- Time window: Less than 5 minutes between the earliest and latest event timestamps.
- Severity: HIGH.

When triggered, CyberGuard creates an alert and associates the supporting events.

The detection engine must avoid producing duplicate alerts for the same detection occurrence.

The precise rule for repeated occurrences and late-arriving events remains an open design decision.

## 9. Alert Management Workflow

```mermaid
sequenceDiagram
    participant Analyst as SOC Analyst
    participant React
    participant Security as Spring Security
    participant Service as AlertService
    participant Alert
    participant DB as PostgreSQL

    Analyst->>React: Change alert status
    React->>Security: Authenticated API request
    Security->>Service: Authorized operation
    Service->>DB: Load current alert
    DB-->>Service: Alert
    Service->>Alert: changeStatus(...)
    Alert-->>Service: History entry
    Service->>DB: Save alert and history atomically
    DB-->>Service: Committed
    Service-->>React: Updated alert
    React-->>Analyst: Display updated state
```

Every successful status or severity change must have a corresponding history entry.

The identity of the analyst must come from the authenticated backend context rather than a user-supplied identifier.

## 10. Initial REST API Design

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/login` | Authenticate an analyst |
| POST | `/api/auth/logout` | End an authenticated session |
| GET | `/api/alerts` | List, filter, and sort alerts |
| GET | `/api/alerts/{id}` | View alert details and evidence |
| PATCH | `/api/alerts/{id}/status` | Change alert status |
| PATCH | `/api/alerts/{id}/severity` | Review alert severity |
| GET | `/api/alerts/{id}/history` | View modification history |
| POST | `/api/events` | Submit external security events |

These endpoints are provisional.

Request and response DTOs, error handling, authentication details, and HTTP status codes will be specified before implementation.

## 11. Recommended Backend Package Structure

```text
com.cyberguard
├── auth
├── user
├── source
├── event
├── detection
├── alert
├── security
├── config
└── common
```

Each feature package may contain its own controllers, services, repositories, DTOs, and domain classes.

This structure avoids putting all application classes into a single large package.

## 12. Reliability and Data Integrity

CyberGuard must ensure that:

- Duplicate submissions do not increase detection counts.
- Alert creation and evidence persistence are atomic.
- Alert modifications and history entries are saved in one transaction.
- Concurrent alert updates cannot silently overwrite one another.
- Invalid input produces controlled error responses.
- Database failures do not produce false success responses.
- Sensitive information is excluded from logs.

Database transactions alone do not automatically solve every concurrency issue. Detection and alert deduplication require dedicated tests.

## 13. Testing Strategy

### Unit Tests

- Alert status transitions.
- Severity reviews.
- Detection rule validation.
- API credential state validation.

### Integration Tests

- PostgreSQL constraints.
- Event ingestion and identical retries.
- Concurrent event submissions.
- Detection and alert creation.
- Alert and history transactions.
- Authentication and authorization.

### Frontend Tests

- Login behavior.
- Alert filtering.
- Investigation views.
- Error handling.

## 14. Deployment Architecture

The planned deployment uses:

- React frontend.
- Spring Boot backend.
- PostgreSQL database.
- Docker containers.
- Environment-based configuration.
- GitHub Actions for automated checks.

HTTPS termination, secret management, network isolation, backups, and monitoring must be configured before production deployment.

## 15. Open Decisions

The following must be resolved during implementation planning:

1. Exact user roles and permissions.
2. Final analyst authentication/session strategy.
3. Allowed alert status transitions.
4. Alert assignment workflow.
5. API credential rotation.
6. Repeated-alert prevention.
7. Late-arriving event processing.
8. Concurrent event detection strategy.
9. Database backup and retention policies.
10. Final API contracts and error responses.

## 16. Conclusion

CyberGuard uses a modular monolithic architecture to keep the initial system manageable while maintaining clear boundaries between security, event collection, detection, alert management, and persistence.

The architecture is intended to support a secure, testable, and maintainable mini-SIEM MVP.
