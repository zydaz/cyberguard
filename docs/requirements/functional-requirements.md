# CyberGuard — Functional Requirements

**Version:** 1.0 — Draft

## 1. Authentication (UC-01)

**RF-01:** The system shall allow SOC analysts with enabled accounts to authenticate using valid credentials.

**RF-02:** The system shall deny authentication when credentials are invalid or the account is disabled.

## 2. Security Alerts (UC-02)

**RF-03:** The system shall display each alert's identifier, type, severity, detection timestamp, and status.

**RF-04:** The system shall allow analysts to filter alerts by severity (LOW, MEDIUM, HIGH) and by status (NEW, IN_PROGRESS, RESOLVED).

**RF-05:** The system shall allow analysts to sort alerts by severity in ascending or descending order.

## 3. Investigation (UC-03)

**RF-06:** The system shall display the alert's detection rule and associated events, including each event's source IP, event type, and timestamp. Viewing an alert shall leave its status unchanged.

## 4. Alert Management (UC-04)

**RF-07:** The backend shall verify that the authenticated analyst is authorized to update an alert and validate the requested status transition. Starting an investigation shall move the alert from NEW to IN_PROGRESS.

**RF-08:** The system shall save the status change and its history entry in the same transaction. The entry shall record the authenticated analyst, previous status, new status, and timestamp.

## 5. Event Collection (UC-05)

**RF-09:** The system shall accept security events only from authenticated external applications authorized to submit events for the supplied `sourceId`.

**RF-10:** The system shall reject events with missing or invalid required fields. The MVP event format requires `sourceId`, `externalEventId`, `sourceIp`, `eventType`, and `occurredAt`.

**RF-11:** The system shall store valid events with a unique `(sourceId, externalEventId)` pair and return the internal event identifier after storage succeeds. This uniqueness shall hold for concurrent requests.

**RF-16:** When an application resubmits the same event with the same identifiers, the system shall return the original internal event identifier. The retry shall leave the stored event, detection counts, and alerts unchanged.

**RF-17:** When an application submits different event data using the same identifiers, the system shall return a conflict and preserve the original event.

## 6. Automatic Detection

**RF-12:** The system shall analyze stored events using predefined detection rules and generate alerts when those rules are triggered.

**RF-13:** The system shall assign an initial severity based on the triggered rule and create the alert in the NEW state.

**RF-18:** For the MVP demonstration, five distinct `LOGIN_FAILED` events from the same `sourceId` and `sourceIp` shall trigger one HIGH-severity alert when less than five minutes separate the earliest and latest `occurredAt` timestamps. The alert shall link to all five events as evidence.

## 7. Analyst Review

**RF-14:** The system shall allow authorized analysts to revise an alert's severity with a justification, while preserving the original severity.

**RF-15:** The system shall record all severity revisions, including the analyst, previous value, new value, justification, and timestamp.

## 8. Open Decisions

Before implementation, define:

- Supported event types beyond `LOGIN_FAILED` and optional event fields.
- The full set of permitted alert status transitions.
- Which analyst roles can view, update, and review alerts.
- Additional detection rules and when a rule can generate another alert after its first one.
- Any additional severity review rules.
