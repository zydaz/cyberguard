# CyberGuard — Entity Relationship Diagram

## PostgreSQL schema design

```mermaid
erDiagram
    EVENT_SOURCE ||--o{ SECURITY_EVENT : originates
    DETECTION_RULE ||--o{ ALERT : triggers
    ALERT ||--|{ ALERT_EVIDENCE : contains
    SECURITY_EVENT ||--o{ ALERT_EVIDENCE : supports
    SOC_ANALYST |o--o{ ALERT : is_assigned_to
    ALERT ||--o{ ALERT_HISTORY_ENTRY : contains
    SOC_ANALYST ||--o{ ALERT_HISTORY_ENTRY : authors

    EVENT_SOURCE {
        text id PK
        text name
        boolean active
        timestamptz created_at
    }

    SECURITY_EVENT {
        uuid id PK
        text source_id FK
        text external_event_id
        text event_type
        inet source_ip
        timestamptz occurred_at
        timestamptz received_at
    }

    DETECTION_RULE {
        uuid id PK
        text name
        text event_type
        integer threshold
        integer window_seconds
        text initial_severity
        boolean enabled
    }

    ALERT {
        uuid id PK
        uuid detection_rule_id FK
        uuid assigned_analyst_id FK "nullable"
        text status
        text initial_severity
        text reviewed_severity "nullable"
        timestamptz detected_at
    }

    ALERT_EVIDENCE {
        uuid alert_id PK, FK
        uuid event_id PK, FK
    }

    SOC_ANALYST {
        uuid id PK
        text username UK
        text email
        boolean enabled
    }

    ALERT_HISTORY_ENTRY {
        uuid id PK
        uuid alert_id FK
        uuid changed_by_analyst_id FK
        text change_type
        text previous_value
        text new_value
        text justification "nullable for status changes"
        timestamptz changed_at
    }
```

## Required constraints

| Table | Constraint or invariant |
|---|---|
| `security_event` | `UNIQUE (source_id, external_event_id)`. Both columns are required. On conflict, compare the submitted event data with the stored event. An identical retry gets the existing internal ID. Different data produces a conflict. |
| `detection_rule` | `threshold` and `window_seconds` must be positive. Once a rule has triggered an alert, create a new rule record for changes to its detection criteria so existing alerts keep their original rule context. |
| `alert` | `status` is `NEW`, `IN_PROGRESS`, or `RESOLVED`. `initial_severity` and any `reviewed_severity` must be `LOW`, `MEDIUM`, or `HIGH`. `assigned_analyst_id` is optional. |
| `alert_evidence` | Composite primary key `(alert_id, event_id)`. This prevents linking the same event twice to one alert. |
| `alert_history_entry` | `change_type` is `STATUS_CHANGED` or `SEVERITY_REVIEWED`. A severity review requires a nonblank justification. Each row references one alert and one analyst. History entries are append-only. |

## Transaction boundaries

- Acknowledge ingestion only after the event is stored. Schedule or perform detection for newly stored events so an identical retry cannot count as a new failure.
- Create an alert and its evidence rows in one transaction. The application requires at least one evidence row before committing the alert. The foreign keys in the join table enforce that each link references an existing alert and event.
- Save an analyst's change and its history entry in one transaction. Preserve references to the original evidence, triggering rule, and analyst while they are required by the retention policy.

## Query indexes

- `security_event (source_id, event_type, source_ip, occurred_at)` supports the MVP detection query.
- `alert_history_entry (alert_id, changed_at)` supports loading an alert's change history.

The final credential storage and retention model will be documented alongside the database migrations.
