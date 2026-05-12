# Learning Repository Workflow

## What Goes Into Git

Commit:

- original notes and summaries;
- learning plans;
- progress trackers;
- generated study prompts;
- personal answers to exercises;
- diagrams written as Mermaid;
- ADRs and architecture artifacts;
- metadata files.

Do not commit:

- book PDFs or ebooks;
- full extracted text from books;
- OCR dumps;
- long copied passages;
- paid course materials.

## Naming Conventions

Domains:

- `software-architecture`
- `distributed-systems`
- `databases`
- `ai-engineering`
- `product-management`
- `leadership`

Book slugs:

```text
lowercase-words-with-hyphens-edition-or-year
```

Examples:

```text
fundamentals-of-software-architecture-2e
designing-data-intensive-applications
team-topologies
```

## Study Folder Convention

Each book should have:

```text
study/
├── README.md
├── progress.md
├── book-map.md
├── master-summary.md
├── glossary.md
├── notes/
├── weeks/
├── templates/
└── artifacts/
```

Use additional files only when the book needs them. For architecture books, ADRs, risk matrices, style matrices, and diagrams are valuable. For other domains, replace them with domain-specific artifacts.

## Remote Repository Policy

Use a private GitHub repository by default.

Recommended repository name:

```text
learning-library
```

Recommended description:

```text
Structured study notes, learning plans, and personal knowledge artifacts.
```

Before first push:

```bash
git status --ignored
```

Confirm that `_sources/` and book files appear as ignored, not staged.

## How To Use With Codex

For a new book:

```text
Создай учебный трек для книги в books/<domain>/<book-slug>/study/. PDF лежит в _sources/<domain>/<book-slug>/.
```

For a chapter:

```text
Разбери следующую главу, обнови book-map/progress при необходимости, но не коммить PDF или длинные цитаты.
```

For review:

```text
Проверь мои заметки критично: где нет reasoning, где слабые trade-offs, где я просто пересказываю книгу.
```

