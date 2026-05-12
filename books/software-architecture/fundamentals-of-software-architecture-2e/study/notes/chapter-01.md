# Chapter 1: Introduction

PDF pages: 25-40

Status: starter notes prepared, not yet completed by learner.

## 1. Key Ideas

- Software architecture is not just "big design"; it combines architecture characteristics, logical components, architecture style, and architecture decisions.
- The architect's work is mostly about significant decisions under constraints, not choosing fashionable technologies.
- Trade-offs are the center of architecture. If a choice appears to have no downside, the downside probably has not been found yet.
- Trade-off analysis is not a one-time meeting. The right answer changes when business context, team capability, technology, cost, or constraints change.
- The architect role includes decision-making, continuous analysis, governance, technical breadth, domain knowledge, interpersonal skill, and political navigation.
- Architecture decisions need compliance mechanisms. A decision that teams routinely bypass is not really governing the system.
- Architecture decays when implementation choices drift away from the qualities the system needs to preserve.
- Business language matters. Architects lose credibility when they can only explain technical mechanisms and cannot connect them to business outcomes.

## 2. Practical Application

For the case study, Chapter 1 should force three early actions:

- Define the top business drivers before choosing any style.
- Write down which decisions are architectural and which are local design decisions.
- Decide how architecture decisions will be communicated and checked.

Example for the fallback learning platform:

- "Use a modular monolith" is architectural because it affects deployment, team boundaries, data ownership, and future migration paths.
- "Use a specific repository pattern inside one module" is usually design-level unless it becomes a cross-system rule.
- "All learning progress writes must go through the Progress component" is architectural if it protects consistency, reporting, and auditability.

## 3. Critical Reading

- The chapter correctly broadens architecture beyond technology, but it can make the architect role sound unrealistically wide. In a small startup, one person cannot deeply own all eight expectations. The practical move is to make gaps explicit.
- "Everything is a trade-off" is a useful law, but it can become lazy if every debate ends with "it depends." Good architecture still needs criteria, weighting, and a decision.
- Governance is presented as necessary, but the hard part is social and operational: teams need lightweight checks that do not become bureaucracy.
- The book frames architecture style as a starting point. This is useful, but dangerous if style selection happens before quality attributes and team constraints are understood.

## 4. Trade-offs

| Decision/Idea | Benefit | Cost | When It Works | When It Fails |
|---|---|---|---|---|
| Strong architecture governance | Preserves important system qualities | Can slow teams or feel bureaucratic | Rules are few, measurable, and tied to risks | Rules are vague or enforced by authority only |
| Broad architect role | Connects tech, business, and people | Creates skill gaps and overload | Gaps are visible and covered by team collaboration | Architect pretends to be expert in everything |
| Early style selection | Gives implementation direction | Can anchor the team too early | Driven by quality attributes and constraints | Driven by fashion or personal preference |
| Keeping architect hands-on | Preserves implementation realism | Can pull architect into local design details | Used to validate feasibility and developer pain | Architect becomes bottleneck or senior coder only |

## 5. Exercise

Create your personal architect skill map:

| Skill Area | Current Level 1-5 | Evidence | Gap | Next Action |
|---|---:|---|---|---|
| Making architecture decisions | TBD | TBD | TBD | TBD |
| Trade-off analysis | TBD | TBD | TBD | TBD |
| Architecture governance | TBD | TBD | TBD | TBD |
| Technical breadth | TBD | TBD | TBD | TBD |
| Business domain understanding | TBD | TBD | TBD | TBD |
| Communication and facilitation | TBD | TBD | TBD | TBD |
| Navigating organizational politics | TBD | TBD | TBD | TBD |

## 6. Self-Test

Answer without notes:

1. What are the four dimensions of software architecture used in this chapter?
2. Why is "microservices are scalable" an incomplete architectural argument?
3. What is the difference between making architecture decisions and ensuring compliance with them?
4. How can architecture decay even when the codebase still compiles and tests pass?
5. Why does business domain knowledge change architecture quality?

## 7. Artifact Updates

After completing the exercise:

- Update `case-study.md` with the selected product.
- Update `glossary.md` with architecture characteristic, logical component, architecture decision, architecture style.
- Add one possible decision to `decision-log.md`.
- Add the main Week 1 weakness to `master-summary.md`.

