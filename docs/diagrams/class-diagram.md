# CyberGuard — UML Class Diagram

## Java domain design

```mermaid
classDiagram
    direction TB

    class EventSource {
        -String id
        -String name
        -boolean active
        -Instant createdAt
        +isActive() boolean
    }

    class SecurityEvent {
        -UUID id
        -String sourceId
        -String externalEventId
        -String eventType
        -String sourceIp
        -Instant occurredAt
        -Instant receivedAt
    }

    class DetectionRule {
        -UUID id
        -String name
        -String eventType
        -int threshold
        -int windowSeconds
        -Severity initialSeverity
        -boolean enabled
        +appliesTo(String eventType) boolean
    }

    class Alert {
        -UUID id
        -UUID detectionRuleId
        -UUID assignedAnalystId
        -AlertStatus status
        -Severity initialSeverity
        -Severity reviewedSeverity
        -Instant detectedAt
        -Set~UUID~ evidenceEventIds
        +effectiveSeverity() Severity
        +changeStatus(AlertStatus target, UUID analystId, Instant changedAt) AlertHistoryEntry
        +reviewSeverity(Severity severity, String justification, UUID analystId, Instant changedAt) AlertHistoryEntry
    }

    class SOCAnalyst {
        -UUID id
        -String username
        -String email
        -boolean enabled
        +isEnabled() boolean
    }

    class AlertHistoryEntry {
        -UUID id
        -UUID alertId
        -UUID changedByAnalystId
        -AlertChangeType changeType
        -String previousValue
        -String newValue
        -String justification
        -Instant changedAt
    }

    class AlertStatus {
        <<enumeration>>
        NEW
        IN_PROGRESS
        RESOLVED
    }

    class Severity {
        <<enumeration>>
        LOW
        MEDIUM
        HIGH
    }

    class AlertChangeType {
        <<enumeration>>
        STATUS_CHANGED
        SEVERITY_REVIEWED
    }

    EventSource "1" -- "0..*" SecurityEvent : originates
    DetectionRule "1" -- "0..*" Alert : triggers
    Alert "0..*" -- "1..*" SecurityEvent : cites as evidence
    SOCAnalyst "0..1" -- "0..*" Alert : is assigned to
    Alert "1" *-- "0..*" AlertHistoryEntry : contains
    SOCAnalyst "1" -- "0..*" AlertHistoryEntry : authors
```

## Responsibilities

- **React** displays alert data and available actions. It sends the requested operation to the API.
- **The backend application service** obtains the analyst identifier from the authenticated session, checks permission, and supplies the time of the operation. It saves the alert and the resulting history entry in one transaction. Concurrent updates to the same alert must be serialized or checked for conflicts so each history entry reflects the actual previous value.
- **`Alert`** validates status transitions and severity reviews. It returns a history entry for each successful change. The documented starting transition is `NEW` to `IN_PROGRESS`. The full transition table remains a design decision.
- **`SOCAnalyst`** represents an analyst account. Spring Security handles authentication and access checks. Credential storage and the final permission model are defined in the security design.
- **The detection service** evaluates stored, distinct events. For the MVP rule, it groups events by source and IP and measures the time window using `occurredAt`. New alerts start in `NEW` with the triggering rule and evidence attached.

## Modeling notes

- The string `EventSource.id` is the registered value supplied as `sourceId`, for example `shopdemo`. `SecurityEvent.id` is the separate internal UUID returned by CyberGuard.
- `SecurityEvent` and `AlertHistoryEntry` are immutable after creation.
- `reviewedSeverity` is optional. `effectiveSeverity()` returns `reviewedSeverity` when present and `initialSeverity` otherwise. A severity history entry records the effective value before and after the review.
- `assignedAnalystId` and the justification for a status change are optional. A severity review requires a nonblank justification.
- The diagram shows the history relationship. The service can load history separately when displaying it.
