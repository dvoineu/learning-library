# C4 Context Diagram

Audience: executives, product stakeholders, and senior engineers.

Status: draft placeholder.

```mermaid
flowchart LR
    User["Primary User"]
    Admin["Admin"]
    System["Product System"]
    Payment["External Payment Provider"]
    Email["Email Provider"]
    Analytics["Analytics / BI"]

    User --> System
    Admin --> System
    System --> Payment
    System --> Email
    System --> Analytics
```

Replace external systems and users with the selected case-study context during Week 7.

