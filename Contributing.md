# Contributing to LokTathya

## Welcome

LokTathya is intended to be developed as an open civic-data infrastructure project.

Contributions are welcome across:

* backend engineering
* frontend engineering
* data engineering
* GIS
* search
* AI/RAG
* testing
* security
* documentation
* data-source research
* civic-data analysis

---

## Before Starting

First understand:

1. The project architecture
2. The relevant subsystem
3. Existing issues
4. Existing pull requests
5. Data provenance requirements
6. Security requirements

Avoid implementing duplicate functionality without checking the issue tracker first.

---

## Development Workflow

```text
Issue
  ↓
Design / Discussion
  ↓
Implementation
  ↓
Tests
  ↓
Code Review
  ↓
Merge
```

---

## Branches

Prefer focused feature branches.

Example:

```bash
git checkout -b feature/source-ingestion
```

Bug:

```bash
git checkout -b fix/citation-validation
```

Documentation:

```bash
git checkout -b docs/wiki-architecture
```

---

## Commit Messages

Use descriptive commits.

Good:

```text
Add source reconciliation status tracking
```

Better:

```text
Add conflict status tracking for source reconciliation
```

Avoid:

```text
fix stuff
updates
changes
final
```

---

## Code Quality

### Backend

Use:

* type hints
* Pydantic validation
* SQLAlchemy models
* explicit service boundaries
* testable functions
* clear exception handling

### Frontend

Use:

* TypeScript
* reusable components
* predictable state management
* accessible UI
* clear API boundaries

---

## Data Integrity

When changing ingestion or normalization logic, consider:

* duplicate records
* historical versions
* conflicting sources
* entity resolution
* provenance
* source timestamps
* rollback behavior

Never treat civic data as ordinary disposable application data.

---

## AI Changes

When modifying the AI layer, document:

* retrieval behavior
* ranking behavior
* prompt changes
* tool changes
* evidence handling
* citation behavior
* failure behavior
* evaluation metrics

AI changes should not be evaluated only on whether the response "sounds good."

---

## Security

Never commit:

* passwords
* API keys
* access tokens
* private credentials
* production `.env` files
* private certificates

The project's security policy explicitly requires secrets to remain out of the repository and recommends private reporting for vulnerabilities.

---

## Pull Requests

A good PR should explain:

### What changed?

Describe the implementation.

### Why?

Explain the problem.

### How?

Describe the architecture or algorithm.

### Testing

Explain what was tested.

### Risks

Explain migration, compatibility, data-quality, or security implications.

---

## Data Changes

For database changes, include:

* migration
* model changes
* data compatibility considerations
* rollback considerations
* test coverage

---

## Documentation Changes

Documentation is part of the feature.

When adding a significant subsystem, consider updating:

```text
Architecture
API Reference
Data Architecture
Development Guide
FAQ
Roadmap
```

---

## Contribution Principle

The project prioritizes:

> **Correctness > Traceability > Maintainability > Convenience**

A contribution that is slightly slower but preserves data integrity is generally preferable to one that produces faster but untraceable results.
