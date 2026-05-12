# Learning Library

Personal repository for structured book study, learning plans, notes, architecture exercises, and review artifacts.

## Core Rule

Do not commit copyrighted book files.

This repository stores:

- learning plans;
- chapter notes;
- summaries written in your own words;
- exercises and answers;
- ADRs, diagrams, matrices, and review documents;
- metadata about books and local source-file locations.

This repository does not store:

- PDF, EPUB, MOBI, AZW3, DJVU, or scanned book files;
- long copied excerpts from books;
- generated text dumps of full books.

Book source files live locally in `_sources/`, which is ignored by git.

## Structure

```text
.
├── books/
│   └── <domain>/
│       └── <book-slug>/
│           ├── README.md
│           ├── metadata.yml
│           └── study/
│               ├── progress.md
│               ├── book-map.md
│               ├── case-study.md
│               ├── master-summary.md
│               ├── glossary.md
│               ├── decision-log.md
│               ├── style-matrix.md
│               ├── risk-matrix.md
│               ├── notes/
│               ├── weeks/
│               ├── templates/
│               └── artifacts/
├── docs/
│   └── workflow.md
├── templates/
│   ├── book-metadata-template.yml
│   └── new-book-checklist.md
└── _sources/
    └── <domain>/<book-slug>/<book-file.pdf>
```

## Current Books

| Domain | Book | Study Workspace |
|---|---|---|
| Software Architecture | Fundamentals of Software Architecture, 2nd Edition | `books/software-architecture/fundamentals-of-software-architecture-2e/study/` |

## New Book Workflow

1. Put the source file under `_sources/<domain>/<book-slug>/`.
2. Copy `templates/book-metadata-template.yml` to `books/<domain>/<book-slug>/metadata.yml`.
3. Create `books/<domain>/<book-slug>/README.md`.
4. Create a `study/` folder with progress, book map, notes, and artifacts.
5. Commit only notes, plans, and metadata.
6. Run `git status --ignored` before committing to verify source files are ignored.

## Remote Setup

See `docs/remote-setup.md`.
