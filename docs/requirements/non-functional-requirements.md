# CyberGuard — Non-Functional Requirements

**Version:** 1.0 — Draft

## 1. Security

**NFR-01:** The system shall store user passwords using a secure password-hashing algorithm such as Argon2id or bcrypt.

**NFR-02:** The system shall enforce authentication and role-based authorization for protected operations.

**NFR-03:** The system shall validate all external input and reject invalid requests.

**NFR-04:** The system shall not expose passwords, API keys, or authentication tokens in application logs.

**NFR-05:** The system shall protect network communications using HTTPS in deployed environments.

## 2. Performance

**NFR-06:** Under a test workload of 100 stored alerts and 5 concurrent users, 95% of alert-list requests shall complete within 2 seconds in the reference test environment.

**NFR-07:** Under a test workload of 10 events per second, 95% of valid event-submission requests shall complete within 1 second in the reference test environment.

## 3. Reliability

**NFR-08:** The system shall persist successfully acknowledged security events so they remain available after an application restart.

**NFR-09:** The system shall handle invalid requests without crashing the application.

**NFR-10:** The system shall return appropriate error responses when the database is unavailable.

## 4. Maintainability

**NFR-11:** The backend shall separate API, business logic, and persistence responsibilities.

**NFR-12:** The system shall include automated unit and integration tests for critical functionality.

**NFR-13:** The project shall include documentation explaining installation, configuration, and execution.

## 5. Usability

**NFR-14:** The dashboard shall use consistent visual indicators for alert severity and investigation status.

**NFR-15:** The dashboard shall remain usable on desktop and tablet screen sizes.

## 6. Notes

These requirements define initial quality targets for the CyberGuard MVP.

Performance targets will be validated and adjusted after establishing a reproducible testing environment.

All requirements remain subject to review during system design and implementation.
