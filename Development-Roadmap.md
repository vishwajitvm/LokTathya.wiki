# Development Roadmap

## Roadmap Philosophy

LokTathya should evolve incrementally.

The goal is not to build a generic AI chatbot around government data.

The goal is to build a reliable civic information infrastructure where every major subsystem can be independently verified.

---

# Phase 1 — Core Platform

### Foundation

* [x] Repository structure
* [x] FastAPI backend
* [x] Next.js frontend
* [x] PostgreSQL foundation
* [x] Redis integration
* [x] MinIO integration
* [x] Celery infrastructure
* [x] Alembic migrations
* [x] Basic API routing
* [x] Docker Compose development stack
* [x] TraceNest integration

---

# Phase 2 — Source Infrastructure

### Source Management

* [ ] Improve source discovery
* [ ] Source health monitoring
* [ ] Source prioritization
* [ ] Source version tracking
* [ ] Source availability alerts
* [ ] Automated source validation

---

# Phase 3 — Ingestion

### Document Processing

* [ ] Production PDF extraction
* [ ] OCR pipeline
* [ ] HTML extraction
* [ ] Table extraction
* [ ] Spreadsheet ingestion
* [ ] GIS ingestion
* [ ] Schema normalization
* [ ] Data lineage tracking

---

# Phase 4 — Entity Resolution

### Canonical Entities

* [ ] Representative resolution
* [ ] Candidate resolution
* [ ] Party resolution
* [ ] Constituency resolution
* [ ] District resolution
* [ ] State resolution
* [ ] Project resolution
* [ ] Department resolution

---

# Phase 5 — Data Quality

### Reliability

* [ ] Validation rules
* [ ] Duplicate detection
* [ ] Conflict detection
* [ ] Quarantine workflow
* [ ] Review dashboard
* [ ] Source confidence scoring
* [ ] Historical version comparison
* [ ] Data-quality metrics

---

# Phase 6 — Search

### Hybrid Retrieval

* [ ] PostgreSQL full-text search
* [ ] pgvector semantic search
* [ ] hybrid fusion
* [ ] reranking
* [ ] metadata filtering
* [ ] geographic filtering
* [ ] temporal filtering
* [ ] entity-aware search

The repository already contains the architectural foundation for lexical + vector retrieval, but the current retrieval implementation remains a simplified scaffold.

---

# Phase 7 — Civic AI

### Grounded Intelligence

* [ ] Production query planner
* [ ] deterministic tool execution
* [ ] grounded prompt construction
* [ ] retrieval orchestration
* [ ] citation enforcement
* [ ] unsupported claim detection
* [ ] confidence scoring
* [ ] DATA_NOT_AVAILABLE behavior
* [ ] conversational context

The current chat route is still explicitly marked as not configured for the RAG pipeline.

---

# Phase 8 — Analytics

### Civic Intelligence

* [ ] Election analytics
* [ ] Representative analytics
* [ ] Financial analytics
* [ ] Project analytics
* [ ] Geographic analytics
* [ ] Trend analysis
* [ ] Historical comparisons

---

# Phase 9 — Public APIs

### Developer Ecosystem

* [ ] Stable API contracts
* [ ] API versioning
* [ ] authentication
* [ ] rate limiting
* [ ] API keys
* [ ] usage monitoring
* [ ] developer documentation
* [ ] SDKs

---

# Phase 10 — Production Infrastructure

### Reliability

* [ ] production reverse proxy
* [ ] HTTPS
* [ ] centralized secrets
* [ ] monitoring
* [ ] alerting
* [ ] backup strategy
* [ ] disaster recovery
* [ ] container scanning
* [ ] dependency monitoring
* [ ] deployment automation

---

# Phase 11 — Advanced Intelligence

### Future

* [ ] multi-hop civic reasoning
* [ ] temporal reasoning
* [ ] geographic reasoning
* [ ] cross-source reconciliation
* [ ] multilingual queries
* [ ] Hindi-first experiences
* [ ] source reliability scoring
* [ ] automated anomaly detection
* [ ] research workflows
* [ ] civic knowledge graphs

---

## Long-Term Vision

The long-term direction is:

```text
Public Sources
      ↓
Trusted Data Layer
      ↓
Civic Knowledge Graph
      ↓
Search + Analytics
      ↓
Grounded Intelligence
      ↓
Public Civic Interfaces
```

The ultimate objective is a reusable open civic-data infrastructure layer rather than a single application.
