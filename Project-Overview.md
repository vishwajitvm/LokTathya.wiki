# Project Overview

## What Is LokTathya?

LokTathya is an open-source civic intelligence platform focused on making Indian public-interest information discoverable, structured, searchable, and auditable.

The project combines traditional data engineering with modern search and AI techniques.

Instead of treating government information as a collection of unrelated documents, LokTathya attempts to build a connected data model across:

```text
Source
   ↓
Document
   ↓
Content
   ↓
Entity
   ↓
Geography
   ↓
Election / Representative / Project / Finance
   ↓
Search / Analytics / Intelligence
```

---

## Design Philosophy

LokTathya is intentionally different from a generic AI chatbot.

A conventional chatbot may answer:

> "Who won this constituency?"

LokTathya aims to answer the same question while also being able to determine:

* Which election?
* Which constituency definition?
* Which geographic version?
* Which official source?
* Which source document?
* Which page?
* Which record?
* When was that source retrieved?
* Was the data conflicted?
* Was the record manually reviewed?
* Can another user verify the answer?

This distinction is fundamental to the platform.

---

## Core System Layers

### Presentation Layer

The frontend provides the user-facing experience.

Responsibilities include:

* civic search
* geographic exploration
* representative exploration
* election exploration
* project and finance views
* data-quality views
* source views
* AI-assisted interactions

The frontend is implemented using Next.js, React, TypeScript, and Tailwind CSS.

---

### API Layer

FastAPI acts as the primary application gateway.

The backend currently registers routers covering:

* sources
* analytics
* search
* geography
* chat
* data quality
* elections
* representatives
* coverage
* ingestion
* intelligence
* historical geography
* web pages
* documents
* discovery
* quarantine
* entities
* location
* projects
* finance
* system health
* source history
* datasets

The main application reports 23 registered API routers.

---

### Data Layer

PostgreSQL acts as the primary relational store.

The architecture also incorporates:

* PostGIS for geospatial capabilities
* pgvector for vector search
* relational tables for civic entities
* migration management through Alembic

---

### Object Storage Layer

MinIO provides object storage for raw source material such as:

* PDFs
* CSV files
* downloaded documents
* source artifacts
* intermediate ingestion objects

The Docker deployment exposes MinIO's API and console while keeping it on the internal project network.

---

### Asynchronous Processing

Long-running work is handled through Celery workers and Redis.

Queues currently cover workloads such as:

* source discovery
* fetching
* HTML processing
* PDF processing
* OCR
* tabular processing
* GIS processing
* normalization
* entity resolution
* reconciliation

The compose configuration separates these workloads into specialized worker processes.

---

## Why This Architecture?

Government-data processing is not normally a single-request operation.

A source may need to be:

1. discovered
2. fetched
3. stored
4. parsed
5. normalized
6. reconciled
7. validated
8. indexed
9. linked to entities
10. made searchable

Doing all of this synchronously inside one HTTP request would create unnecessary latency and operational coupling.

LokTathya therefore separates:

```text
User Request
     │
     ▼
FastAPI
     │
     ├── Read existing structured data
     │
     └── Dispatch background work
                   │
                   ▼
                 Redis
                   │
                   ▼
                Celery
                   │
                   ▼
         Processing Pipeline
```

---

## Observability

LokTathya integrates TraceNest into the FastAPI application.

The current application:

* registers TraceNest middleware
* automatically traces HTTP requests
* exposes a TraceNest UI at `/tracenest`
* adds request-oriented logging
* records startup and shutdown events

This creates a foundation for correlating requests with backend processing and operational events.

---

## Data Governance Principles

LokTathya treats source provenance and data integrity as core system concerns.

A source record should ideally retain information such as:

* source identity
* source URL
* retrieval timestamp
* document identity
* content version
* processing status
* provenance metadata
* quality status
* conflict information

The project's privacy policy similarly emphasizes source references, retrieval timestamps, processing metadata, record provenance, and version information where technically feasible.

---

## Architectural Status

Some parts of the architecture are production-oriented foundations while other components are still under development.

The wiki should therefore avoid language such as:

> "The AI never hallucinates."

Instead, use:

> "The architecture is designed to constrain AI responses to verified evidence and reject unsupported claims."

This distinction is important because the current AI validator and retrieval implementations are still simplified scaffolding.
