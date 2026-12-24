# CyberGuard — Domain Model

## Domain relationships

```mermaid
classDiagram
    direction LR

    class EventSource
    class SecurityEvent
    class DetectionRule
    class Alert
    class SOCAnalyst
    class AlertHistoryEntry

    EventSource "1" -- "0..*" SecurityEvent : originates
    DetectionRule "1" -- "0..*" Alert : triggers
    Alert "0..*" -- "1..*" SecurityEvent : cites as evidence
    SOCAnalyst "0..1" -- "0..*" Alert : is assigned to
    Alert "1" *-- "0..*" AlertHistoryEntry : contains
    SOCAnalyst "1" -- "0..*" AlertHistoryEntry : authors
```

## Concepts

| Concept | Meaning |
|---|---|
| EventSource | A registered external application that can submit events when authorized. |
| SecurityEvent | A recorded occurrence from one source, such as a failed login. |
| DetectionRule | A criterion used to evaluate stored events and determine an alert's initial severity. |
| Alert | A detection result that records the triggering rule, its supporting events, and its investigation state. |
| SOCAnalyst | A person who investigates alerts and performs authorized changes. |
| AlertHistoryEntry | An immutable record of a successful change made by an analyst. |

## Business rules

- An event belongs to exactly one source. The pair `(sourceId, externalEventId)` identifies one event. An identical retry returns the original event identifier and leaves the detection count unchanged. Reusing the pair with different data produces a conflict.
- Every alert references exactly one detection rule and at least one evidence event. An event can support more than one alert.
- An alert starts in `NEW`. Viewing it leaves its status unchanged. Starting an investigation moves it to `IN_PROGRESS` after CyberGuard checks the analyst's permission.
- An alert's effective severity is its reviewed severity when present. Otherwise, it is the initial severity assigned by the rule. A review preserves the initial severity and requires a justification.
- Each successful status or severity change records its author, previous value, new value, and time. The change and its history entry are saved together.
- An alert may have an assigned analyst. Each history entry identifies the analyst who performed that specific change. The workflow for assigning alerts remains open.

## MVP example

1. ShopDemo submits four distinct failed login events from one IP address in less than five minutes.
2. ShopDemo resends the fourth event after a timeout. CyberGuard still has four distinct failures and this rule has generated zero alerts.
3. ShopDemo submits a fifth distinct failure. If the five events span less than five minutes, CyberGuard creates a `HIGH` alert in `NEW` and links all five events as evidence.
4. An analyst opens the alert and reviews the five events. The alert stays in `NEW`.
5. The analyst starts the investigation. CyberGuard moves the alert to `IN_PROGRESS` and records the change in its history.

See the [class diagram](class-diagram.md) for the Java design and the [ERD](erd.md) for persistence.
