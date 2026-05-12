# C4 Container Diagram

Audience: developers, architects, and operations.

Status: draft placeholder.

```mermaid
flowchart TB
    Browser["Browser / Mobile Client"]
    API["Application API"]
    Worker["Background Worker"]
    DB["Database"]
    Queue["Queue"]
    Cache["Cache"]
    Observability["Logs / Metrics / Traces"]

    Browser --> API
    API --> DB
    API --> Cache
    API --> Queue
    Queue --> Worker
    Worker --> DB
    API --> Observability
    Worker --> Observability
```

Replace containers with the chosen architecture after Week 6.

