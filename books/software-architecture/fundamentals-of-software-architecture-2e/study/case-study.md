# Case Study

Use one product case for the whole book. A real product is best. If no real product is available, use the default below until you replace it.

## Selected Product

Name: TBD

Type: TBD

Users:

- TBD

Business goal:

- TBD

Primary workflows:

- TBD

Constraints:

- Budget: TBD
- Team size: TBD
- Time-to-market: TBD
- Compliance/security: TBD
- Operational maturity: TBD

## Default Fallback Case

Use this only until a real product is chosen:

Product: B2B learning platform for technical teams.

Users:

- Learners complete courses, exercises, and assessments.
- Team leads track skill progress.
- Admins manage courses, users, and reporting.

Business drivers:

- Fast feature delivery for early customers.
- Reliable progress tracking and reporting.
- Moderate scale at first, with room to grow.
- Low operational overhead for a small team.

Initial architectural bias:

- Start as a modular monolith unless a clear quality attribute forces distribution.
- Keep module boundaries explicit to preserve a migration path.
- Avoid microservices until team topology, deployment maturity, and data ownership justify the cost.

## Product Questions To Answer

- What is the most important business outcome?
- Which workflow cannot fail?
- What data is most valuable or risky?
- Where is change expected most often?
- What must be fast: user response, development, deployment, recovery, analytics, or integration?
- What is the realistic team and operations capability?

