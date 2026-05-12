# Architecture Style Matrix

Fill this gradually during Weeks 4-6.

| Style | Best Fit | Avoid When | Data Topology Pressure | Team Topology Pressure | Operational Cost | Key Trade-offs | Product Fit |
|---|---|---|---|---|---|---|---|
| Layered | Simple CRUD/business apps with stable workflows | Domain complexity or deployability pressure is high | Usually centralized database | Works for small teams, can slow cross-layer ownership | Low | Simplicity vs flexibility and change isolation | TBD |
| Modular Monolith | Small/medium teams needing explicit boundaries without distributed cost | Independent deployment is required across many teams | Central DB possible, boundaries must be protected | Good for one or a few teams | Low-medium | Boundary clarity vs runtime independence | TBD |
| Pipeline | Sequential transformation workflows | Complex interactive workflows dominate | Usually stream/file/message oriented | Teams can own stages | Medium | Composability vs global workflow visibility | TBD |
| Microkernel | Core platform with plug-ins/extensions | Core domain changes constantly or plug-in contracts are unstable | Core plus plug-in data policies | Platform team plus extension owners | Medium | Extensibility vs contract governance | TBD |
| Service-Based | Coarse-grained domain services with moderate independence | Service boundaries are unclear or team cannot operate services | Service-owned or shared data depending maturity | Multiple teams can own services | Medium | Deployability vs distributed complexity | TBD |
| Event-Driven | Asynchronous workflows, decoupled reactions, high throughput | Strong consistency and simple traceability dominate | Event payload and ownership are critical | Teams can own event producers/consumers | Medium-high | Responsiveness/decoupling vs debugging and consistency | TBD |
| Space-Based | Extreme scalability and high concurrency | Data consistency and simplicity matter more | In-memory/data-grid pressure | Requires strong ops expertise | High | Scalability vs complexity and consistency | TBD |
| Orchestration-Driven SOA | Enterprise integration with centralized workflow control | Autonomy and bounded contexts matter more | Often shared enterprise data | Central governance-heavy | High | Reuse/governance vs coupling | TBD |
| Microservices | Many teams, independent deployment, strong domain boundaries | Small team, weak DevOps, unclear domains, shared database | Service-owned data is essential | Team independence is a driver | High | Autonomy/deployability vs ops, latency, consistency | TBD |

