# CyberGuard — Use Case Diagram

## MVP interactions

```mermaid
flowchart LR
    SOC["SOC Analyst"]
    APP["External Application"]

    subgraph CG["CyberGuard"]
        direction TB
        UC01(["UC-01 · Authenticate"])
        UC02(["UC-02 · View Security Alerts"])
        UC03(["UC-03 · Investigate Suspicious Events"])
        UC04(["UC-04 · Manage Alerts"])
        UC05(["UC-05 · Submit Security Events"])
    end

    SOC --- UC01
    SOC --- UC02
    SOC --- UC03
    SOC --- UC04
    APP --- UC05
```

| Use case | Observable result | Requirements |
|---|---|---|
| UC-01 · Authenticate | An analyst with an enabled account and valid credentials receives an authenticated session. | RF-01, RF-02 |
| UC-02 · View Security Alerts | The analyst can list, filter, and sort alerts. | RF-03 to RF-05 |
| UC-03 · Investigate Suspicious Events | The analyst sees the detection rule and associated events. The alert keeps its current status. | RF-06 |
| UC-04 · Manage Alerts | An authorized analyst can change the status or revise the severity with a justification. Each successful change is recorded in the alert history. | RF-07, RF-08, RF-14, RF-15 |
| UC-05 · Submit Security Events | An authorized application can submit an event. An identical retry returns the original event identifier. Reusing the identifier for different event data produces a conflict. | RF-09 to RF-11, RF-16, RF-17 |

Analyst authentication is a precondition for UC-02, UC-03, and UC-04. The backend checks permission for each protected operation.

Detection runs inside CyberGuard after valid events are stored. It can create an alert and associate its evidence without an analyst action (RF-12, RF-13, RF-18).

See the [use-case specification](../requirements/use-cases.md) and [functional requirements](../requirements/functional-requirements.md).
