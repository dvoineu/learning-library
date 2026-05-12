# Fundamentals of Software Architecture Study System

Purpose: learn the book as an architecture practice program, not as passive reading.

Source PDF:

`/Users/dvoineu/Documents/StartUP/Learning/_sources/software-architecture/fundamentals-of-software-architecture-2e/Richards M., Ford N. - Fundamentals of Software Architecture - 2025.pdf`

## Operating Rules

Use this loop for every chapter:

1. Read the assigned chapter or page range.
2. Explain the ideas in your own words.
3. Apply them to one product case.
4. Ask Codex for critique of weak reasoning, missing trade-offs, and vague claims.
5. Update the permanent artifacts.

Do not optimize for a large summary. Optimize for architectural judgment.

## File Map

- `progress.md` tracks the 8-week plan and completion state.
- `case-study.md` defines the product used for all exercises.
- `master-summary.md` keeps a compact running synthesis.
- `glossary.md` stores important terms in English with Russian explanations.
- `decision-log.md` records architectural decisions and rejected alternatives.
- `style-matrix.md` compares architecture styles.
- `risk-matrix.md` tracks architecture risks.
- `weeks/week-01.md` starts the first week.
- `templates/` contains repeatable templates for chapter notes, ADRs, style comparisons, and reviews.

## How To Ask Codex During Study

Use one chapter per request:

```text
Разбери главу N из PDF: дай ключевые идеи, практическое применение, критику и задание для моего case-study.
```

After completing an exercise:

```text
Проверь мой ответ критично: где не хватает trade-off, критериев, рисков или архитектурного reasoning?
```

Every 2-3 chapters:

```text
Проведи cumulative review: проверь, что я понял идеи, а не просто записал термины.
```

## Weekly Deliverables

- Week 1: architect skill map, gap list, core glossary.
- Week 2: prioritized quality attributes with trade-offs.
- Week 3: logical component model and boundary disputes.
- Weeks 4-5: architecture style comparison matrix.
- Week 6: architecture recommendation with rejected alternatives.
- Week 7: 3 ADRs, risk matrix, architecture diagrams.
- Week 8: final architecture review document.
