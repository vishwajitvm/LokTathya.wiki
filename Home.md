<html><head></head><body><h1>🇮🇳 LokTathya</h1><h2>National Civic Data &amp; Grounded Intelligence Platform</h2><p><strong>LokTathya (लोक तथ्य)</strong> is an open-source civic intelligence platform designed to make India's public-interest information more accessible, searchable, auditable, and understandable.</p><p>The platform brings together structured civic records, government publications, election information, representative data, geographic information, projects, financial records, and source documents into a common platform.</p><p>The long-term objective is simple:</p><blockquote><p><strong>Make civic information easier to discover, easier to understand, and easier to verify.</strong></p></blockquote><hr><h2>What Problem Does LokTathya Solve?</h2><p>India's public information ecosystem is highly fragmented.</p><p>Important information may exist across:</p><ul><li><p>Election Commission publications</p></li><li><p>Candidate affidavits</p></li><li><p>Parliament and legislative records</p></li><li><p>Government department portals</p></li><li><p>Government reports</p></li><li><p>PDFs and scanned documents</p></li><li><p>Geographic and constituency datasets</p></li><li><p>Public project and financial records</p></li><li><p>Historical government publications</p></li></ul><p>The information may be public, but that does not automatically make it easy to:</p><ol><li><p>Find</p></li><li><p>Search</p></li><li><p>Compare</p></li><li><p>Understand</p></li><li><p>Validate</p></li><li><p>Trace back to the original source</p></li></ol><p>LokTathya attempts to solve this fragmentation by creating a common data and intelligence layer.</p><hr><h2>Core Principles</h2><h3>1. Public Data First</h3><p>LokTathya is designed around publicly available civic and government information.</p><h3>2. Provenance Over Guessing</h3><p>A civic answer should be traceable to the underlying source whenever possible.</p><h3>3. Structured Data Over Raw Documents</h3><p>Government documents are converted into structured records that applications and search systems can use.</p><h3>4. Deterministic Operations</h3><p>Critical civic operations should use explicit backend tools and database operations rather than allowing an AI model to freely generate database queries.</p><h3>5. Data Quality Is a First-Class Concern</h3><p>Conflicting, duplicate, incomplete, or suspicious records should be detected and surfaced rather than silently overwritten.</p><h3>6. Privacy-Conscious Public Data Processing</h3><p>Public availability does not mean every piece of personal information should automatically be reproduced.</p><h3>7. Open Source</h3><p>The project is released under the MIT License and is intended to be developed transparently through GitHub.</p><hr><h2>What the Platform Covers</h2><p>The project is designed around multiple civic-data domains.</p>
Domain | Purpose
-- | --
Elections | Election results, candidates, constituencies and related records
Representatives | Public representatives and terms of office
Geography | Constituencies, districts, states and geographic relationships
Documents | Government documents and source publications
Projects | Public projects and associated information
Finance | Allocation, expenditure and financial records
Sources | Government and authoritative source tracking
Data Quality | Validation, conflicts and data-health monitoring
Intelligence | Search and AI-assisted interpretation
Discovery | Finding and registering relevant sources
Historical Data | Historical changes to geographic and civic entities

<hr><h2>High-Level Architecture</h2><p>LokTathya uses a decoupled architecture.</p><pre><code class="language-text">                    ┌──────────────────────┐
                    │     Web Browser      │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │      Next.js         │
                    │     Frontend         │
                    │      :3000           │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │      FastAPI         │
                    │     Backend API      │
                    │      :8000           │
                    └───────┬───────┬──────┘
                            │       │
                ┌───────────┘       └──────────────┐
                ▼                                  ▼
        ┌──────────────┐                   ┌──────────────┐
        │ PostgreSQL   │                   │    Redis     │
        │ + PostGIS    │                   │ Queue/Broker │
        │ + pgvector   │                   └──────┬───────┘
        └──────────────┘                          │
                                                  ▼
                                         ┌─────────────────┐
                                         │ Celery Workers  │
                                         └────────┬────────┘
                                                  │
                                                  ▼
                                         ┌─────────────────┐
                                         │     MinIO       │
                                         │ Raw Documents   │
                                         └─────────────────┘
</code></pre><p>The current Docker Compose configuration defines PostgreSQL, Redis, MinIO, FastAPI backend, multiple specialized Celery workers, a scheduler, and the Next.js frontend.</p><hr><h2>Technology Stack</h2><h3>Backend</h3><ul><li><p>Python</p></li><li><p>FastAPI</p></li><li><p>SQLAlchemy</p></li><li><p>Alembic</p></li><li><p>Pydantic</p></li><li><p>Celery</p></li><li><p>Redis</p></li><li><p>GeoAlchemy</p></li><li><p>pgvector</p></li><li><p>LangChain</p></li><li><p>LangGraph</p></li><li><p>LangSmith</p></li><li><p>TraceNest</p></li></ul><h3>Frontend</h3><ul><li><p>Next.js</p></li><li><p>React</p></li><li><p>TypeScript</p></li><li><p>Tailwind CSS</p></li></ul><h3>Data</h3><ul><li><p>PostgreSQL</p></li><li><p>PostGIS</p></li><li><p>pgvector</p></li><li><p>MinIO</p></li></ul><p>The current backend dependency set includes FastAPI, SQLAlchemy, Alembic, GeoAlchemy2, pgvector, Celery, Redis, LangChain, LangGraph, LangSmith, PDF tooling, BeautifulSoup, pandas, and related components.</p><hr><h2>Current Implementation Status</h2><p>LokTathya is an active development project.</p><p>The repository already contains substantial backend routing, data models, migrations, ingestion infrastructure, worker queues, source management, geography modules, project and finance modules, observability integration, and AI-related components.</p><p>However, not every planned feature is fully implemented.</p><p>For example, the current Civic AI chat endpoint explicitly reports that the RAG pipeline is not yet configured and returns a placeholder response.</p><p>Therefore this wiki distinguishes between:</p><ul><li><p><strong>Implemented</strong></p></li><li><p><strong>In Progress</strong></p></li><li><p><strong>Planned</strong></p></li><li><p><strong>Experimental</strong></p></li></ul><p>This distinction is intentional.</p><hr><h2>Repository</h2><p>GitHub:</p><p><a href="https://github.com/vishwajitvm/LokTathya">https://github.com/vishwajitvm/LokTathya</a></p><p>License:</p><p><strong>MIT License</strong></p><hr><h2>Documentation</h2><p>Start here:</p><ol><li><p><a href="https://chatgpt.com/c/01-Project-Overview">Project Overview</a></p></li><li><p><a href="https://chatgpt.com/c/02-Architecture">Architecture</a></p></li><li><p><a href="https://chatgpt.com/c/03-Data-Architecture">Data Architecture</a></p></li><li><p><a href="https://chatgpt.com/c/04-Data-Ingestion-Reconciliation">Data Ingestion &amp; Reconciliation</a></p></li><li><p><a href="https://chatgpt.com/c/05-Civic-AI-RAG">Civic AI &amp; RAG</a></p></li><li><p><a href="https://chatgpt.com/c/06-Provenance-Citations">Provenance &amp; Citations</a></p></li><li><p><a href="https://chatgpt.com/c/07-Data-Quality">Data Quality</a></p></li><li><p><a href="https://chatgpt.com/c/08-API-Reference">API Reference</a></p></li><li><p><a href="https://chatgpt.com/c/09-Local-Development">Local Development</a></p></li><li><p><a href="https://chatgpt.com/c/13-Contributing">Contributing</a></p></li></ol><hr><h2>Vision</h2><p>LokTathya is intended to evolve from a civic-data aggregation platform into a broader <strong>civic intelligence infrastructure layer for India</strong>.</p><p>The long-term vision includes:</p><ul><li><p>richer historical civic datasets</p></li><li><p>stronger source discovery</p></li><li><p>automated ingestion</p></li><li><p>entity resolution</p></li><li><p>geographic intelligence</p></li><li><p>reliable hybrid search</p></li><li><p>grounded AI</p></li><li><p>transparent citations</p></li><li><p>data-quality observability</p></li><li><p>reusable public APIs</p></li><li><p>research-oriented analytics</p></li><li><p>open civic-data tooling</p></li></ul><blockquote><p><strong>The goal is not to make AI sound intelligent. The goal is to make civic information verifiable.</strong></p></blockquote></body></html># 🇮🇳 LokTathya

## National Civic Data & Grounded Intelligence Platform

**LokTathya (लोक तथ्य)** is an open-source civic intelligence platform designed to make India's public-interest information more accessible, searchable, auditable, and understandable.

The platform brings together structured civic records, government publications, election information, representative data, geographic information, projects, financial records, and source documents into a common platform.

The long-term objective is simple:

> **Make civic information easier to discover, easier to understand, and easier to verify.**

---

## What Problem Does LokTathya Solve?

India's public information ecosystem is highly fragmented.

Important information may exist across:

* Election Commission publications
* Candidate affidavits
* Parliament and legislative records
* Government department portals
* Government reports
* PDFs and scanned documents
* Geographic and constituency datasets
* Public project and financial records
* Historical government publications

The information may be public, but that does not automatically make it easy to:

1. Find
2. Search
3. Compare
4. Understand
5. Validate
6. Trace back to the original source

LokTathya attempts to solve this fragmentation by creating a common data and intelligence layer.

---

## Core Principles

### 1. Public Data First

LokTathya is designed around publicly available civic and government information.

### 2. Provenance Over Guessing

A civic answer should be traceable to the underlying source whenever possible.

### 3. Structured Data Over Raw Documents

Government documents are converted into structured records that applications and search systems can use.

### 4. Deterministic Operations

Critical civic operations should use explicit backend tools and database operations rather than allowing an AI model to freely generate database queries.

### 5. Data Quality Is a First-Class Concern

Conflicting, duplicate, incomplete, or suspicious records should be detected and surfaced rather than silently overwritten.

### 6. Privacy-Conscious Public Data Processing

Public availability does not mean every piece of personal information should automatically be reproduced.

### 7. Open Source

The project is released under the MIT License and is intended to be developed transparently through GitHub.

---

## What the Platform Covers

The project is designed around multiple civic-data domains.

| Domain          | Purpose                                                          |
| --------------- | ---------------------------------------------------------------- |
| Elections       | Election results, candidates, constituencies and related records |
| Representatives | Public representatives and terms of office                       |
| Geography       | Constituencies, districts, states and geographic relationships   |
| Documents       | Government documents and source publications                     |
| Projects        | Public projects and associated information                       |
| Finance         | Allocation, expenditure and financial records                    |
| Sources         | Government and authoritative source tracking                     |
| Data Quality    | Validation, conflicts and data-health monitoring                 |
| Intelligence    | Search and AI-assisted interpretation                            |
| Discovery       | Finding and registering relevant sources                         |
| Historical Data | Historical changes to geographic and civic entities              |

---

## High-Level Architecture

LokTathya uses a decoupled architecture.

```text
                    ┌──────────────────────┐
                    │     Web Browser      │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │      Next.js         │
                    │     Frontend         │
                    │      :3000           │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │      FastAPI         │
                    │     Backend API      │
                    │      :8000           │
                    └───────┬───────┬──────┘
                            │       │
                ┌───────────┘       └──────────────┐
                ▼                                  ▼
        ┌──────────────┐                   ┌──────────────┐
        │ PostgreSQL   │                   │    Redis     │
        │ + PostGIS    │                   │ Queue/Broker │
        │ + pgvector   │                   └──────┬───────┘
        └──────────────┘                          │
                                                  ▼
                                         ┌─────────────────┐
                                         │ Celery Workers  │
                                         └────────┬────────┘
                                                  │
                                                  ▼
                                         ┌─────────────────┐
                                         │     MinIO       │
                                         │ Raw Documents   │
                                         └─────────────────┘
```

The current Docker Compose configuration defines PostgreSQL, Redis, MinIO, FastAPI backend, multiple specialized Celery workers, a scheduler, and the Next.js frontend.

---

## Technology Stack

### Backend

* Python
* FastAPI
* SQLAlchemy
* Alembic
* Pydantic
* Celery
* Redis
* GeoAlchemy
* pgvector
* LangChain
* LangGraph
* LangSmith
* TraceNest

### Frontend

* Next.js
* React
* TypeScript
* Tailwind CSS

### Data

* PostgreSQL
* PostGIS
* pgvector
* MinIO

The current backend dependency set includes FastAPI, SQLAlchemy, Alembic, GeoAlchemy2, pgvector, Celery, Redis, LangChain, LangGraph, LangSmith, PDF tooling, BeautifulSoup, pandas, and related components.

---

## Current Implementation Status

LokTathya is an active development project.

The repository already contains substantial backend routing, data models, migrations, ingestion infrastructure, worker queues, source management, geography modules, project and finance modules, observability integration, and AI-related components.

However, not every planned feature is fully implemented.

For example, the current Civic AI chat endpoint explicitly reports that the RAG pipeline is not yet configured and returns a placeholder response.

Therefore this wiki distinguishes between:

* **Implemented**
* **In Progress**
* **Planned**
* **Experimental**

This distinction is intentional.

---

## Repository

GitHub:

https://github.com/vishwajitvm/LokTathya

License:

**MIT License**

---

## Documentation

Start here:

1. [[Project Overview](https://chatgpt.com/c/01-Project-Overview)](01-Project-Overview)
2. [[Architecture](https://chatgpt.com/c/02-Architecture)](02-Architecture)
3. [[Data Architecture](https://chatgpt.com/c/03-Data-Architecture)](03-Data-Architecture)
4. [[Data Ingestion & Reconciliation](https://chatgpt.com/c/04-Data-Ingestion-Reconciliation)](04-Data-Ingestion-Reconciliation)
5. [[Civic AI & RAG](https://chatgpt.com/c/05-Civic-AI-RAG)](05-Civic-AI-RAG)
6. [[Provenance & Citations](https://chatgpt.com/c/06-Provenance-Citations)](06-Provenance-Citations)
7. [[Data Quality](https://chatgpt.com/c/07-Data-Quality)](07-Data-Quality)
8. [[API Reference](https://chatgpt.com/c/08-API-Reference)](08-API-Reference)
9. [[Local Development](https://chatgpt.com/c/09-Local-Development)](09-Local-Development)
10. [[Contributing](https://chatgpt.com/c/13-Contributing)](13-Contributing)

---

## Vision

LokTathya is intended to evolve from a civic-data aggregation platform into a broader **civic intelligence infrastructure layer for India**.

The long-term vision includes:

* richer historical civic datasets
* stronger source discovery
* automated ingestion
* entity resolution
* geographic intelligence
* reliable hybrid search
* grounded AI
* transparent citations
* data-quality observability
* reusable public APIs
* research-oriented analytics
* open civic-data tooling

> **The goal is not to make AI sound intelligent. The goal is to make civic information verifiable.**