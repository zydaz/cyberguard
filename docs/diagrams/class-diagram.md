
# CyberGuard — UML Class Diagram

**Version:** 0.1 — Draft

## 1. Introduction

This document presents the initial UML class diagram for CyberGuard.

It defines the main classes, their attributes, methods, and relationships before Java implementation.

## 2. UML Class Diagram

```mermaid
classDiagram
    direction TB

    class EventSource {
        +UUID id
        +String name
        +boolean authorized
    }

    class SecurityEvent {
        +UUID id
        +String eventType
        +String sourceIp
        +LocalDateTime occurredAt
        +LocalDateTime receivedAt
    }

    class DetectionRule {
        +UUID id
        +String name
        +String condition
        +Severity initialSeverity
        +boolean enabled
        +matches(events) boolean
    }

    class Alert {
        +UUID id
        +AlertStatus status
        +Severity initialSeverity
        +Severity reviewedSeverity
        +LocalDateTime detectedAt
        +List~AlertHistoryEntry~ history
        +changeStatus(newStatus, analystId) void
        +reviewSeverity(newSeverity, justification, analystId) void
    }

    class SOCAnalyst {
        +UUID id
        +String username
    }

    class AlertHistoryEntry {
        +UUID id
        +ChangeType changeType
        +String previousValue
        +String newValue
        +LocalDateTime changedAt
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

    EventSource "1" --> "0..*" SecurityEvent : sends
    SecurityEvent "1..*" -- "0..*" Alert : evidence for
    DetectionRule "1" --> "0..*" Alert : triggers
    SOCAnalyst "0..1" --> "0..*" Alert : assigned to
    Alert "1" *-- "0..*" AlertHistoryEntry : contains

    Alert --> AlertStatus
    Alert --> Severity
    DetectionRule --> Severity
    AlertHistoryEntry --> ChangeType
```

## 3. Class Responsibilities

### EventSource

Represents an external application sending security events.

### SecurityEvent

Represents a security event collected by CyberGuard.

### DetectionRule

Defines the conditions used to detect suspicious activities.

### Alert

Represents a detected security threat.

An Alert maintains its current state and a collection of history entries.

### SOCAnalyst

Represents an analyst responsible for investigating security alerts.

### AlertHistoryEntry

Records modifications to an alert, including the previous value, new value, timestamp, and analyst identifier.

## 4. Enumerations

- **AlertStatus:** NEW, IN_PROGRESS, RESOLVED.
- **Severity:** LOW, MEDIUM, HIGH.
- **ChangeType:** STATUS_CHANGE, SEVERITY_CHANGE.

## 5. Design Notes

- Alert contains a list of AlertHistoryEntry objects.
- SOCAnalyst is associated with Alert.
- AlertHistoryEntry stores the analyst identifier without a direct object association.
- SecurityEvent and DetectionRule are associated with Alert.
- Initial severity must be preserved when severity is reviewed.
- Methods and attribute types are preliminary and may evolve during implementation.
- Business services, repositories, controllers, and database entities will be designed separately.

## 6. Next Steps

Review class responsibilities, methods, and relationships before implementing the Java backend.
