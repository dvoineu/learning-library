# Component Model

Audience: developers and technical stakeholders.

Status: draft placeholder.

```mermaid
flowchart LR
    User["User"]
    Web["Web/App UI"]
    Auth["Identity / Access"]
    Core["Core Domain"]
    Reporting["Reporting"]
    Notifications["Notifications"]
    Data["Primary Data Store"]

    User --> Web
    Web --> Auth
    Web --> Core
    Core --> Data
    Core --> Reporting
    Core --> Notifications
```

Replace the placeholder components with case-study-specific components during Week 3.

