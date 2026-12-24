# CyberGuard — Functional Requirements

**Version:** 1.0 — Draft

## 1. Authentication (UC-01)

**RF-01:** The system shall allow SOC analysts to authenticate using valid credentials.

**RF-02:** The system shall deny access when invalid credentials are provided.

## 2. Security Alerts (UC-02)

**RF-03:** The system shall display security alerts with their type, severity, timestamp, and status.

**RF-04:** The system shall allow analysts to filter alerts by severity (LOW, MEDIUM, HIGH).

**RF-05:** The system shall allow analysts to sort alerts by severity in ascending or descending order.

## 3. Investigation (UC-03)

**RF-06:** The system shall display the source IP, event type, timestamp, triggered detection rule, and associated events when investigating an alert.

## 4. Alert Management (UC-04)

**RF-07:** The system shall allow authorized analysts to change alert status between NEW, IN_PROGRESS, and RESOLVED according to defined transition rules.

**RF-08:** The system shall record alert status changes, including the analyst, previous status, new status, and timestamp.

## 5. Event Collection (UC-05)

**RF-09:** The system shall accept security events from authorized external applications.

**RF-10:** The system shall reject events with missing or invalid required fields.

**RF-11:** The system shall store valid security events in the database.

## 6. Automatic Detection

**RF-12:** The system shall analyze collected events using predefined detection rules and generate alerts when those rules are triggered.

**RF-13:** The system shall automatically assign an initial severity level based on the triggered detection rule.

## 7. Analyst Review

**RF-14:** The system shall allow authorized analysts to revise an alert's severity with a justification, while preserving the original severity.

**RF-15:** The system shall record all severity revisions, including the analyst, previous value, new value, justification, and timestamp.

## 8. Open Decisions

Before implementation, define:

- Required security event fields.
- Detection rules and thresholds.
- Permitted alert status transitions.
- User roles and permissions.
- Alert severity review rules.
