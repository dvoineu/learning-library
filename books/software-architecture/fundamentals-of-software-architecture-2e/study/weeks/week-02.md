# Week 2: Architecture Characteristics

Chapters: 4-6

Target time: 6-8 hours.

Outcome:

- Prioritized quality attribute table.
- Trade-offs for the selected product.
- First fitness function ideas.

## Reading Blocks

| Block | Chapter | Focus | Output |
|---|---|---|---|
| 1 | Chapter 4 | What architectural characteristics are | Candidate quality attributes |
| 2 | Chapter 5 | How to identify them from domain concerns | Prioritized attributes |
| 3 | Chapter 6 | How to measure and govern them | Fitness function candidates |

## Exercise: Quality Attribute Table

Fill this for the case study:

| Attribute | Priority 1-5 | Business Driver | Architectural Implication | Trade-off | Measurement Idea |
|---|---:|---|---|---|---|
| Availability | TBD | TBD | TBD | TBD | TBD |
| Scalability | TBD | TBD | TBD | TBD | TBD |
| Security | TBD | TBD | TBD | TBD | TBD |
| Maintainability | TBD | TBD | TBD | TBD | TBD |
| Deployability | TBD | TBD | TBD | TBD | TBD |
| Observability | TBD | TBD | TBD | TBD | TBD |
| Performance | TBD | TBD | TBD | TBD | TBD |

## Critical Check

Reject vague attributes unless they are measurable or tied to a business driver.

Weak:

```text
The system should be scalable.
```

Stronger:

```text
The system must support 5x normal enrollment traffic during customer onboarding windows without manual operational intervention.
```

## Week 2 Deliverable

Update:

- `glossary.md`
- `master-summary.md`
- `risk-matrix.md`

Then ask Codex:

```text
Проверь мои architecture characteristics: какие слишком общие, какие конфликтуют, где нет измерения, и какие 3 стоит оставить как главные.
```

