# Civic AI & RAG

## Overview

LokTathya is designed to use AI as an interpretation layer over verified civic data rather than as an unrestricted source of facts.

The intended architecture combines:

* retrieval
* deterministic backend tools
* structured civic data
* source documents
* citations
* response validation

---

## Intended Flow

```text
User Question
      ↓
Question Analysis
      ↓
Query Planning
      ↓
Tool Selection
      ↓
Structured Data Retrieval
      ↓
Document Retrieval
      ↓
Evidence Assembly
      ↓
LLM Response Generation
      ↓
Citation Validation
      ↓
Final Response
```

---

## Why RAG?

A general LLM may have incomplete, outdated, or incorrect knowledge about a specific constituency, election, project, or financial record.

RAG allows the system to retrieve relevant evidence before generating the answer.

The principle is:

```text
Question
   +
Relevant Evidence
   ↓
Grounded Generation
```

---

## Hybrid Retrieval

The current retrieval module defines a hybrid search architecture combining:

1. Lexical search
2. Semantic/vector search
3. Result fusion

The implementation describes PostgreSQL full-text search combined with pgvector and a fusion stage.

Conceptually:

```text
                    Query
                      │
             ┌────────┴────────┐
             ▼                 ▼
      PostgreSQL FTS       pgvector
        lexical             semantic
             │                 │
             └────────┬────────┘
                      ▼
                 Result Fusion
                      │
                      ▼
               Top-K Evidence
```

---

## Embedding Registry

The AI layer includes an embedding registry concept with model status values:

```text
PRIMARY
FALLBACK
EXPERIMENTAL
```

The current scaffold identifies `bge-m3` as the primary embedding model with 1024 dimensions.

This architecture allows future model replacement without tightly coupling the retrieval system to one model.

---

## Deterministic Civic Tools

The AI tools layer is intentionally designed to expose predefined operations instead of letting the language model directly generate arbitrary SQL.

Examples include:

```text
get_financial_summary(...)
search_documents(...)
get_geography(...)
```

The repository describes these tools as deterministic interfaces intended to prevent raw SQL generation by the model.

---

## Query Planning

The planner is intended to analyze a natural-language question and select the appropriate tools.

Example:

```text
Question:
"How much was allocated and spent on Project X?"

Planner:
    ↓
get_financial_summary
    +
search_documents
```

The current planner contains simple keyword-based routing and should therefore be treated as an initial implementation rather than a production-grade reasoning engine.

---

## Evidence

The system should maintain an evidence set for every answer.

An evidence item can include:

* source ID
* document ID
* page
* text
* metadata
* retrieval score

This allows the generated response to remain linked to its supporting material.

---

## Citation Validation

The architecture contains a citation-validation stage intended to ensure generated responses are supported by retrieved evidence.

The current validator is a simplified implementation and currently returns a successful validation result without performing full factual verification.

Therefore this should currently be understood as:

> **validation architecture exists; full validation logic is still being developed.**

---

## DATA_NOT_AVAILABLE

One of the most important product principles is:

```text
No Evidence
    ↓
DATA_NOT_AVAILABLE
```

The system should not invent an answer merely because the model expects one.

For civic intelligence, refusing to answer is often more trustworthy than generating an unsupported statistic.

---

## Current Status

The AI architecture is present in the repository, but not all components are fully wired together.

Most importantly, the current `/api/v1/chat/` endpoint explicitly logs:

```text
Civic AI RAG pipeline NOT YET CONFIGURED
```

and returns a placeholder response.

The wiki should therefore distinguish the **target RAG architecture** from the **currently implemented production behavior**.

---

## Future AI Capabilities

Planned evolution can include:

* semantic query understanding
* multi-step query planning
* hybrid retrieval
* reranking
* entity-aware retrieval
* temporal reasoning
* geographic reasoning
* source prioritization
* citation verification
* unsupported-claim detection
* answer confidence scoring
* structured answer blocks
* conversational context
* multilingual civic queries
