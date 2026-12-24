# CyberGuard — Domain Model

**Version:** 0.3 — Draft

## 1. Purpose

This document describes CyberGuard's main business concepts and their relationships.

It is a conceptual model, not the final Java class diagram or PostgreSQL schema.

## 2. Domain Model

```mermaid
classDiagram
    direction TB

    class User
    class Role
    class EventSource
    class ApiCredential
    class SecurityEvent
    class DetectionRule
    class Alert
    class AlertHistoryEntry

    User "0..*" -- "1..*" Role : has

    User "0..1" <-- "0..*" Alert : assigned to

    EventSource "1" *-- "0..*" ApiCredential : owns
    EventSource "1" --> "0..*" SecurityEvent : sends

    DetectionRule "1" --> "0..*" Alert : triggers
    Alert "0..*" --> "1..*" SecurityEvent : evidence

    Alert "1" *-- "0..*" AlertHistoryEntry : contains
```

## 3. Domain Concepts

| Concept | Responsibility |
|---|---|
| User | Represents a person who accesses CyberGuard. |
| Role | Defines the permissions assigned to users. |
| EventSource | Represents an external application sending security events. |
| ApiCredential | Represents an authentication credential belonging to an EventSource. |
| SecurityEvent | Represents a collected security event. |
| DetectionRule | Defines conditions for identifying suspicious behavior. |
| Alert | Represents a detection result with severity, status, and supporting events. |
| AlertHistoryEntry | Records modifications made to an alert. |

## 4. Business Rules

### Users and Roles

- A User must have at least one Role.
- A Role may be assigned to multiple users.
- The initial MVP includes the `SOC_ANALYST` role.
- Additional roles and permissions will be defined during security design.
- An Alert can have zero or one assigned User.
- A User can be assigned multiple Alerts.

### Event Sources and Credentials

- An EventSource represents a registered external application.
- An EventSource may own multiple API credentials.
- API credentials must be protected and revocable.
- Secrets must never be stored in plaintext.
- Only authenticated and authorized EventSources can submit events.

### Security Events and Detection

- Each SecurityEvent belongs to one EventSource.
- Each SecurityEvent has an external identifier unique within its source.
- DetectionRules evaluate security events.
- An Alert is created when a detection rule is triggered.
- Each Alert references one DetectionRule and at least one SecurityEvent.
- A SecurityEvent may be evidence for multiple Alerts.

### Alert Management

- Alerts start with status `NEW`.
- An authorized user can update the status or review the severity.
- The original severity must be preserved.
- Every successful status or severity modification produces an AlertHistoryEntry.
- An Alert owns its history collection.
- Each history entry records the identifier of the User who performed the modification.
- History entries must not be modified after creation.

## 5. Example Workflow

1. ShopDemo authenticates using its API credential.
2. ShopDemo sends five failed login events to CyberGuard.
3. CyberGuard validates and stores the events.
4. A DetectionRule detects suspicious activity.
5. CyberGuard generates a HIGH-severity Alert.
6. A User with the SOC_ANALYST role opens the Alert.
7. The analyst changes its status to IN_PROGRESS.
8. CyberGuard creates an AlertHistoryEntry recording the change and its author.

## 6. Design Notes

- A SOC Analyst is modeled as a User with the appropriate Role.
- AlertHistoryEntry records the author's user identifier without requiring a direct Java object association with User.
- Permissions are enforced by the backend.
- Authentication and detection services will be detailed in the Java class and architecture diagrams.
- Database constraints and foreign keys will be defined in the ERD.

## 7. Open Decisions

- Final roles and permissions.
- API credential expiration and rotation.
- Alert assignment workflow.
- Full alert status transition rules.
- Security event retention policy.
- Duplicate-alert prevention rules.
