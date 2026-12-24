# ADR-001 — Technology Stack and Architecture

**Status:** Proposed  
**Date:** 2026-12-24  
**Project:** CyberGuard

## 1. Context

CyberGuard is a mini-SIEM designed to collect security events from external applications, detect suspicious activity, and allow SOC analysts to investigate security alerts.

The technology stack must support:

- Secure authentication and authorization.
- Reliable event storage and processing.
- Rule-based detection.
- Audit trails and data integrity.
- A responsive web dashboard.
- Automated tests and reproducible deployment.

The initial goal is to deliver a maintainable MVP rather than an enterprise-scale SIEM.

## 2. Architectural Decision

CyberGuard will use a **modular monolithic architecture**.

The application will consist of:

- A React frontend.
- A Java Spring Boot backend.
- A PostgreSQL database.

The backend will be organized into independent functional modules while remaining a single deployable application.

### Rationale

A modular monolith offers:

- Simpler development and debugging.
- Fewer infrastructure dependencies.
- Easier database transactions.
- Lower deployment complexity.
- Clear separation of responsibilities.

Microservices are not justified by the current MVP requirements.

## 3. Backend Technology

### Java

**Decision:** Use Java with a supported LTS JDK.

Java provides strong typing, object-oriented programming, and a mature ecosystem.

### Spring Boot

**Decision:** Use Spring Boot for the backend application.

Main responsibilities:

- REST API development.
- Dependency injection.
- Application configuration.
- Validation and error handling.
- Business service coordination.

### Spring Security

**Decision:** Use Spring Security for authentication and authorization.

The backend must enforce permissions independently of React.

For the initial design:

- Human users authenticate with username and password.
- Passwords are securely hashed.
- Browser authentication uses server-side sessions and secure cookies.
- Session-based requests receive appropriate CSRF protection.
- External applications authenticate with separate API credentials.
- Disabled users, sources, and credentials are rejected.

The initial role is `SOC_ANALYST`. Additional roles will be introduced only when required.

## 4. Database Technology

### PostgreSQL

**Decision:** Use PostgreSQL as the primary relational database.

Rationale:

- Strong relational integrity.
- Transaction support.
- Unique constraints and foreign keys.
- Indexing for event queries.
- Support for timestamps and IP address types.

### Spring Data JPA

**Decision:** Use Spring Data JPA for standard persistence operations.

Complex detection queries may use custom SQL when appropriate.

### Flyway

**Decision:** Use Flyway for versioned database migrations.

Database changes must be reproducible and tracked in Git.

The database schema is described in:

`docs/diagrams/erd.md`

## 5. Frontend Technology

### React

**Decision:** Use React for the SOC dashboard.

The dashboard will support:

- Analyst login.
- Alert listing and filtering.
- Investigation details.
- Alert status updates.
- Severity reviews.
- Modification history.

### JavaScript and CSS

**Decision:** Use JavaScript and CSS for the initial frontend.

TypeScript may be considered later, but it is not required for the MVP.

The frontend will communicate with Spring Boot through JSON REST APIs.

Frontend visibility controls must not replace backend authorization checks.

## 6. Detection Engine

**Decision:** Implement a rule-based detection engine inside Spring Boot.

The first detection rule will identify five distinct `LOGIN_FAILED` events from the same source and IP address within a five-minute window.

The detection engine will:

1. Load enabled detection rules.
2. Evaluate newly stored events.
3. Query relevant historical events.
4. Check thresholds and time windows.
5. Generate alerts when rules trigger.
6. Associate alerts with supporting evidence.

The initial implementation will favor synchronous processing for simplicity.

Concurrency, duplicate-alert prevention, and recovery after failures must be tested before treating this implementation as reliable.

Message brokers such as Kafka are outside the initial MVP scope.

## 7. API Design

**Decision:** Use REST over HTTPS with JSON request and response bodies.

The API will expose operations for:

- Analyst authentication.
- Security event ingestion.
- Alert listing and investigation.
- Alert status management.
- Severity reviews.
- Alert history retrieval.

Request validation will be performed on the backend using dedicated DTOs.

The API must use appropriate HTTP status codes and consistent error responses.

Detailed API contracts will be documented separately.

## 8. Testing Strategy

### Backend

- JUnit for unit and integration tests.
- Mockito for isolated unit tests.
- Spring Boot Test for application integration.
- Testcontainers for integration testing against PostgreSQL.

### Frontend

- Component and interaction testing using a React-compatible testing framework.

### Security and Reliability

Tests must cover:

- Authentication and authorization.
- Invalid input.
- Duplicate event submissions.
- Concurrent event ingestion.
- Detection thresholds.
- Alert status transitions.
- Severity review history.
- Transaction rollback.
- Concurrent alert modifications.

## 9. Development and Deployment

### Docker

**Decision:** Use Docker and Docker Compose for a reproducible local environment.

Planned components:

- React frontend.
- Spring Boot backend.
- PostgreSQL database.

### GitHub Actions

**Decision:** Use GitHub Actions for continuous integration.

The CI pipeline will eventually:

1. Compile the backend.
2. Run automated tests.
3. Build the frontend.
4. Report failures.

Secrets must not be committed to the repository.

## 10. Alternatives Considered

| Technology | Decision | Reason |
|---|---|---|
| Spring Boot | Selected | Mature Java ecosystem |
| Node.js backend | Not selected | Java is the preferred backend language |
| PostgreSQL | Selected | Relational integrity and transaction support |
| MongoDB | Not selected | Relational data and audit constraints are central to the MVP |
| React | Selected | Component-based dashboard development |
| Microservices | Deferred | Unnecessary initial complexity |
| Kafka | Deferred | Not required for the first detection engine |
| Kubernetes | Deferred | Too much operational complexity for the MVP |

## 11. Consequences and Trade-offs

### Advantages

- Relatively simple local development.
- Strong transactional data model.
- Clear security boundaries.
- Automated testing support.
- Maintainable modular structure.

### Limitations

- A monolith cannot independently scale every internal module.
- Synchronous detection may increase ingestion latency.
- Java and Spring Security require careful configuration.
- Detection queries must be optimized as event volume grows.

These limitations are acceptable for the initial MVP but must be measured and reviewed.

## 12. Open Technical Decisions

The following decisions remain open:

- Exact supported Java and Spring Boot versions.
- Final permissions for analyst roles.
- API credential generation and rotation.
- Session deployment and cookie configuration.
- Detection concurrency and duplicate-alert strategy.
- Event retention and database backups.
- Production hosting and HTTPS termination.
- Logging, metrics, and operational monitoring.

## 13. Conclusion

CyberGuard will initially use:

**Java + Spring Boot + Spring Security + PostgreSQL + React + Docker + GitHub Actions.**

This stack provides a practical foundation for a secure, testable, and maintainable mini-SIEM.

The decision will be reviewed if project requirements significantly change.
