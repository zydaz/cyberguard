# CyberGuard — UML Class Diagram

**Version:** 0.5 — Draft

## 1. Purpose

This document describes CyberGuard's Java-oriented class design, including domain entities, attributes, methods, relationships, and application services.

The design follows the Domain Model v0.3.

## 2. Domain Class Diagram

```mermaid
classDiagram
    direction TB

    class User {
        -UUID id
        -String username
        -String email
        -String passwordHash
        -boolean enabled
        -Set~Role~ roles
        +isEnabled() boolean
        +hasRole(String roleName) boolean
        +getId() UUID
        +getUsername() String
    }

    class Role {
        -UUID id
        -String name
        +getName() String
    }

    class EventSource {
        -String id
        -String name
        -boolean active
        -Instant createdAt
        +enable() void
        +disable() void
        +isActive() boolean
    }

    class ApiCredential {
        -UUID id
        -String sourceId
        -String keyId
        -String secretHash
        -boolean revoked
        -Instant createdAt
        -Instant expiresAt
        +isUsableAt(Instant time) boolean
        +revoke() void
    }

    class SecurityEvent {
        -UUID id
        -String sourceId
        -String externalEventId
        -String eventType
        -String sourceIp
        -Instant occurredAt
        -Instant receivedAt
        +isOfType(String type) boolean
        +getId() UUID
    }

    class DetectionRule {
        -UUID id
        -String name
        -String eventType
        -int threshold
        -int windowSeconds
        -Severity initialSeverity
        -boolean enabled
        +appliesTo(SecurityEvent event) boolean
        +thresholdReached(int count) boolean
        +enable() void
        +disable() void
        +validateConfiguration() void
    }

    class Alert {
        -UUID id
        -UUID detectionRuleId
        -UUID assignedUserId
        -AlertStatus status
        -Severity initialSeverity
        -Severity reviewedSeverity
        -Instant detectedAt
        -Set~UUID~ evidenceEventIds
        -List~AlertHistoryEntry~ history
        +createFromDetection(DetectionRule rule, Set~UUID~ eventIds, Instant time) Alert$
        +effectiveSeverity() Severity
        +changeStatus(AlertStatus target, UUID userId, Instant time) AlertHistoryEntry
        +reviewSeverity(Severity severity, String reason, UUID userId, Instant time) AlertHistoryEntry
        +getHistory() List~AlertHistoryEntry~
        -isValidTransition(AlertStatus target) boolean
    }

    class AlertHistoryEntry {
        -UUID id
        -UUID alertId
        -UUID changedByUserId
        -AlertChangeType changeType
        -String previousValue
        -String newValue
        -String justification
        -Instant changedAt
        +getChangedAt() Instant
        +getChangedByUserId() UUID
        +describeChange() String
    }

    User "0..*" -- "1..*" Role : has
    User "0..1" <-- "0..*" Alert : assigned to
    EventSource "1" *-- "0..*" ApiCredential : owns
    EventSource "1" --> "0..*" SecurityEvent : sends
    DetectionRule "1" --> "0..*" Alert : triggers
    Alert "0..*" --> "1..*" SecurityEvent : evidence
    Alert "1" *-- "0..*" AlertHistoryEntry : contains
```

## 3. Java Enumerations

The following attributes use Java enum types.

```java
public enum AlertStatus {
    NEW,
    IN_PROGRESS,
    RESOLVED
}

public enum Severity {
    LOW,
    MEDIUM,
    HIGH
}

public enum AlertChangeType {
    STATUS_CHANGED,
    SEVERITY_REVIEWED
}
```

## 4. Domain Responsibilities

### User and Role

`User` represents an authenticated human user.

- Stores identity and account information.
- Keeps a securely hashed password.
- Can have multiple roles.
- Can be assigned to multiple alerts.

`Role` represents an authorization role.

For the MVP, the required role is `SOC_ANALYST`.

Spring Security will validate permissions. React will only display the actions available to the user.

### EventSource and ApiCredential

`EventSource` represents an external application.

`ApiCredential` contains the metadata necessary to authenticate that application.

- A source can have multiple credentials.
- Credentials can expire or be revoked.
- The raw secret must not be stored.
- Secret verification belongs to an authentication service.
- A credential cannot authorize requests for another source.

### SecurityEvent

Represents an immutable security event.

Each event belongs to one source and is uniquely identified by:

`(sourceId, externalEventId)`

Identical retries must not generate additional events or alerts.

### DetectionRule

Defines the configuration used to detect suspicious behavior.

The MVP rule evaluates:

- Event type: `LOGIN_FAILED`
- Threshold: `5`
- Time window: `300 seconds`
- Grouping: same source and same IP
- Initial severity: `HIGH`

Actual event aggregation belongs to `DetectionEngine`.

### Alert

Represents the result of a detection rule.

- Preserves its initial severity.
- Tracks its current investigation status.
- References the supporting events.
- Can have an assigned user.
- Maintains a collection of history entries.
- Validates status transitions.
- Records successful modifications.

### AlertHistoryEntry

Represents an immutable audit record.

It stores `changedByUserId`, not a direct Java reference to a User object.

Each entry records the previous value, new value, timestamp, change type, and justification when required.

## 5. Application Service Diagram

Application services coordinate operations between the domain classes, repositories, and authentication mechanisms.

```mermaid
classDiagram
    direction TB

    class EventSourceAuthService {
        +authenticate(String sourceId, String keyId, String secret) void
    }

    class EventIngestionService {
        +ingest(SecurityEvent event) UUID
        -validate(SecurityEvent event) void
        -checkDuplicate(SecurityEvent event) boolean
    }

    class DetectionEngine {
        +process(SecurityEvent event) List~Alert~
        -findApplicableRules(SecurityEvent event) List~DetectionRule~
        -countMatchingEvents(DetectionRule rule, SecurityEvent event) int
        -createAlert(DetectionRule rule, Set~UUID~ evidenceIds) Alert
    }

    class AlertService {
        +getAlert(UUID alertId) Alert
        +changeStatus(UUID alertId, AlertStatus target, UUID userId) Alert
        +reviewSeverity(UUID alertId, Severity severity, String reason, UUID userId) Alert
    }

    class EventSourceRepository {
        <<interface>>
    }

    class ApiCredentialRepository {
        <<interface>>
    }

    class SecurityEventRepository {
        <<interface>>
    }

    class DetectionRuleRepository {
        <<interface>>
    }

    class AlertRepository {
        <<interface>>
    }

    EventSourceAuthService ..> EventSourceRepository : verifies source
    EventSourceAuthService ..> ApiCredentialRepository : verifies credential

    EventIngestionService ..> SecurityEventRepository : stores events
    EventIngestionService ..> DetectionEngine : triggers detection

    DetectionEngine ..> SecurityEventRepository : reads events
    DetectionEngine ..> DetectionRuleRepository : loads rules
    DetectionEngine ..> AlertRepository : stores alerts

    AlertService ..> AlertRepository : manages alerts
```

## 6. Application Workflow

### Event Ingestion

1. An external application authenticates using its API credential.
2. CyberGuard verifies that the credential belongs to the source.
3. EventIngestionService validates the submitted event.
4. The service checks whether the event was already stored.
5. A new valid event is persisted.
6. DetectionEngine evaluates the event against enabled rules.
7. Triggered rules generate alerts with supporting evidence.

Duplicate event retries do not restart detection.

### Alert Investigation

1. An analyst authenticates.
2. React requests alert information from Spring Boot.
3. Spring Security verifies the required permission.
4. AlertService loads the requested alert.
5. The analyst requests a status or severity change.
6. Alert validates the modification.
7. An AlertHistoryEntry is generated.
8. The alert and its history entry are persisted in the same transaction.

## 7. Business and Security Constraints

- Passwords and API secrets must never be stored in plaintext.
- User identity must be derived from the authenticated session, not trusted from a client-supplied user identifier.
- Only authorized users may manage alerts.
- Every alert must reference a detection rule.
- Every alert must reference at least one supporting security event.
- An alert starts with status `NEW`.
- Reading an alert must not modify its status.
- Severity reviews require a justification.
- The initial severity must remain unchanged.
- Alert history entries are append-only.
- Concurrent updates must not silently overwrite each other.
- New events must have unique source and external event identifiers.
- Event retries must not increase detection counts.
- Alert creation and evidence persistence must be atomic.

## 8. Implementation Notes

- Java identifiers use `UUID`, except EventSource identifiers, which are strings such as `shopdemo`.
- Timestamps use `Instant` to represent UTC instants.
- Java enums restrict status, severity, and change types.
- Domain attributes are private.
- Business methods are public when called from application services.
- The application layer handles transactions and authorization.
- Repository interfaces will use Spring Data JPA.
- REST controllers and request/response DTOs will be defined during API design.
- Database mappings will be synchronized with the ERD.

## 9. Remaining Decisions

- Exact role permissions.
- Alert assignment and reassignment behavior.
- Full status transition table.
- Rules for avoiding duplicate alerts.
- Handling late-arriving security events.
- Credential expiration and rotation.
- Concurrency strategy for alert updates.
- Event and alert retention periods.

These decisions will be finalized before the corresponding features are implemented.
