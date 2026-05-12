# Week 1: Architect Role, Architectural Thinking, Modularity

Chapters: 1-3

Target time: 6-8 hours.

Outcome:

- Personal architect skill map.
- Gap list.
- Core glossary updates.
- First critique exercise on trade-offs and modularity.

## Reading Blocks

| Block | Chapter | Focus | Output |
|---|---|---|---|
| 1 | Chapter 1: Introduction | Definition of architecture, laws, expectations of an architect | Skill map |
| 2 | Chapter 2: Architectural Thinking | Architecture vs design, breadth, trade-offs, business drivers | Trade-off notes |
| 3 | Chapter 3: Modularity | Cohesion, coupling, metrics, connascence, components | Modularity critique |

## Chapter 1 Workflow

### Key Ideas To Extract

- What makes a decision architecturally significant.
- Why architecture is not only structure, but also characteristics, decisions, and principles.
- Why the architect role includes technical, business, interpersonal, and political work.
- Why "why" matters more than "how" when communicating decisions.

### Exercise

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

### Self-Test

1. What makes a decision architectural rather than merely design-level?
2. Why is there rarely a single best architecture?
3. What architect responsibility do developers often underestimate?
4. How does business context change technical architecture choices?
5. What would be a weak architecture decision explanation?

## Chapter 2 Workflow

### Key Ideas To Extract

- Architecture decisions are usually strategic; design decisions are usually tactical.
- Technical breadth matters because architects must compare options across domains.
- Trade-off analysis is the core habit, not a side activity.
- Business drivers constrain technically attractive solutions.
- Architects should stay close enough to code to preserve implementation realism.

### Exercise

For the selected case study, write 3 trade-off statements in this format:

```text
We can improve [quality] by choosing [option], but we pay with [cost/risk].
This is acceptable/unacceptable because [business driver or constraint].
```

Examples of qualities to analyze:

- Faster delivery vs cleaner boundaries.
- Scalability vs operational simplicity.
- Independent deployability vs data consistency.

### Self-Test

1. What is the difference between strategic and tactical technical decisions?
2. Why can an architect with only deep specialization become ineffective?
3. What is a trade-off, and what is not a trade-off?
4. Why should business drivers appear in architecture reasoning?
5. When does hands-on coding help an architect, and when can it hurt?

## Chapter 3 Workflow

### Key Ideas To Extract

- Modularity is a way to control change and complexity.
- Cohesion asks whether things belong together.
- Coupling asks how painful it is to change things independently.
- Connascence gives vocabulary for hidden dependency strength.
- Components are architectural units, not just packaging artifacts.

### Exercise

Pick one workflow from the case study and identify 4-7 candidate components.

For each component:

| Component | Responsibility | Data Owned | Dependencies | Boundary Concern |
|---|---|---|---|---|
| TBD | TBD | TBD | TBD | TBD |

Then answer:

- Which component boundary is most questionable?
- Where is coupling likely to become painful?
- Which responsibilities are not cohesive yet?

### Self-Test

1. How do cohesion and coupling differ?
2. Why can high modularity still fail if boundaries are wrong?
3. What is the difference between modularity and granularity?
4. Why does connascence matter for architecture?
5. When should a module become a component?

## Week 1 Deliverable

Write a short review:

```text
My current architecture weakness is [X].
The most important trade-off in my case study is [Y vs Z].
The first suspicious module/component boundary is [A/B], because [reason].
The concept I can explain clearly now is [term].
The concept I still cannot apply confidently is [term].
```

## Codex Critique Prompt

After filling the exercises, send:

```text
Проверь Week 1 критично. Укажи, где я подменяю trade-off мнением, где нет бизнес-критерия, где границы компонентов слабые, и какие 3 вещи исправить первыми.
```

