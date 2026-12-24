# CyberGuard — UML Class Diagram

**Version:** 0.2 — Draft

## 1. Purpose

This document defines the main domain classes of CyberGuard, their attributes, behaviors, and relationships.

The objective is to design a maintainable and secure mini-SIEM before implementation.

## 2. UML Class Diagram

```mermaid
classDiagram
    direction TB

    class EventSource {
        +UUID id
        +String name
        +SourceStatus status
        +Instant createdAt
    }

    class SecurityEvent {
        +UUID id
        +UUID sourceId
        +String externalEventId
        +String eventType
        +String sourceIp
        +Instant occurredAt
        +Instant receivedAt
        +String payloadJson
    }

    class DetectionRule {
        +UUID id
        +String name
        +String eventType
        +String groupByField
        +int threshold
        +int windowSeconds
        +Severity initialSeverity
        +boolean enabled
    }

    class Alert {
        +UUID id
        +UUID detectionRuleId
        +UUID assignedAnalystId
        +String description
        +AlertStatus status
        +Severity initialSeverity
        +Severity reviewedSeverity
        +Instant detectedAt
        +List~UUID~ evidenceEventIds
        +List~AlertHistoryEntry~ history
        +changeStatus(newStatus, analystId) void
        +reviewSeverity(newSeverity, justification, analystId) void
    }

    class SOCAnalyst {
        +UUID id
        +String username
        +boolean enabled
    }

    class AlertHistoryEntry {
        +UUID id
        +ChangeType changeType
        +String previousValue
        +String newValue
        +Instant changedAt
        +UUID changedByAnalystId
        +String justification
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

    class ChangeType {
        <<enumeration>>
        STATUS_CHANGE
        SEVERITY_CHANGE
    }

    class SourceStatus {
        <<enumeration>>
        ACTIVE
        DISABLED
    }

    EventSource "1" --> "0..*" SecurityEvent : sends
    SecurityEvent "1..*" -- "0..*" Alert : evidence for
    DetectionRule "1" --> "0..*" Alert : triggers
    SOCAnalyst "0..1" --> "0..*" Alert : assigned to
    Alert "1" *-- "0..*" AlertHistoryEntry : contains
```

## 3. Main Responsibilities

### EventSource

Represents an external application authorized to submit events.

- Can be active or disabled.
- Its requests must be authenticated.
- API credentials must not be stored in plaintext.

### SecurityEvent

Represents an event collected from an external application.

- Preserves the original event information.
- Records both occurrence and reception timestamps.
- Uses an external event identifier to help detect duplicates.
- Must not be silently modified after ingestion.

### DetectionRule

Defines a configurable rule for suspicious activity detection.

Example:

- Event type: `LOGIN_FAILED`
- Threshold: `5`
- Time window: `60 seconds`
- Grouping field: `sourceIp`
- Initial severity: `HIGH`

The rule describes the detection conditions. A separate detection service will evaluate incoming events.

### Alert

Represents the result of a triggered detection rule.

- References the detection rule.
- Identifies the security events used as evidence.
- Stores the initial and reviewed severity separately.
- Tracks investigation status.
- Contains a collection of history entries.
- Enforces allowed status transitions.

### SOCAnalyst

Represents an authenticated analyst who can investigate and manage alerts according to their permissions.

### AlertHistoryEntry

Records an individual modification to an alert.

Each entry contains:

- Type of modification.
- Previous value.
- New value.
- Analyst identifier.
- Modification timestamp.
- Justification when required.

History entries must be preserved and not overwritten.

## 4. Important Design Rules

1. A SecurityEvent can be evaluated by multiple detection rules.
2. An Alert must reference the detection rule that generated it.
3. An Alert must retain references to its supporting events.
4. The initial severity must remain unchanged after analyst review.
5. Every status or severity modification must create an AlertHistoryEntry.
6. AlertHistoryEntry stores the analyst identifier without a direct object association with SOCAnalyst.
7. External applications must be authenticated before their events are accepted.
8. Event identifiers should support duplicate detection within each source.
9. Security-sensitive changes must be recorded with reliable timestamps.
10. Access permissions must be enforced by the backend, not only by the frontend.

## 5. Technical Architecture Considerations

The following components will be introduced in the Spring Boot architecture, but are not core domain entities:

- **EventIngestionService:** Validates and stores incoming events.
- **DetectionEngine:** Evaluates events against enabled detection rules.
- **AlertService:** Manages alert investigation and modifications.
- **Authentication and Authorization:** Protects users and external API access.
- **Repositories:** Handle database persistence.

## 6. Open Design Decisions

- Exact detection rule configuration format.
- Allowed alert status transitions.
- Event retention policy.
- API credential management and rotation.
- Whether alerts can be reassigned to different analysts.
- Handling of concurrent alert modifications.

## 7. Notes

This diagram represents the initial domain-level class design.

It does not yet include Spring controllers, repositories, DTOs, security configuration, or database-specific entities.

The design will be refined during implementation and testing.
