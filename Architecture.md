# Architecture

## System Architecture

LokTathya follows a service-oriented architecture built around a FastAPI backend, Next.js frontend, PostgreSQL, Redis, Celery, and MinIO.

```text
                           INTERNET
                              │
                              ▼
                    ┌───────────────────┐
                    │   Web Browser     │
                    └─────────┬─────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │      Next.js      │
                    │   Frontend :3000  │
                    └─────────┬─────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │      FastAPI      │
                    │   Backend :8000   │
                    └──────┬──────┬─────┘
                           │      │
                ┌──────────┘      └───────────┐
                ▼                             ▼
       ┌─────────────────┐           ┌─────────────────┐
       │   PostgreSQL    │           │      Redis      │
       │ PostGIS + vector│           │ Broker / Queue  │
       └────────┬────────┘           └────────┬────────┘
                │                             │
                │                             ▼
                │                    ┌─────────────────┐
                │                    │ Celery Workers  │
                │                    └────────┬────────┘
                │                             │
                │                             ▼
                │                    ┌─────────────────┐
                └────────────────────│      MinIO      │
                                     │ Object Storage  │
                                     └─────────────────┘
```

---

## Frontend

The frontend is implemented using:

* Next.js 14
* React 18
* TypeScript
* Tailwind CSS

The application exposes the user-facing interface and communicates with the backend API.

---

## Backend

The backend is implemented in FastAPI.

Core responsibilities:

* HTTP APIs
* business logic
* validation
* search
* source management
* civic data access
* ingestion orchestration
* AI orchestration
* data quality
* analytics
* system health
* observability

The application's OpenAPI schema is exposed under:

```text
/api/v1/openapi.json
```

and the API application itself exposes:

```text
/health
```

for health checking.

---

## Database

PostgreSQL is the central structured data store.

The architecture is intended to support:

* relational civic records
* historical records
* geographic entities
* source metadata
* documents
* projects
* financial records
* data-quality records
* vector embeddings

The repository uses SQLAlchemy and Alembic for data modeling and migrations.

---

## PostgreSQL Extensions

### PostGIS

Used for geographic capabilities such as:

* constituency boundaries
* district relationships
* spatial queries
* geographic matching
* location-based analysis

### pgvector

Used as the vector-search foundation for semantic retrieval.

---

## Redis

Redis is used as the messaging and task-broker layer.

Typical flow:

```text
FastAPI
   │
   ▼
Redis Queue
   │
   ▼
Celery Worker
   │
   ▼
Processing
```

Redis allows heavy work to happen outside the synchronous API process.

---

## Celery

LokTathya separates background workloads into different worker categories.

Examples currently represented in the Docker configuration include:

```text
worker_discovery
worker_fetch
worker_parse
scheduler
```

The parsing worker handles queues including:

```text
html
pdf
ocr
tabular
gis
normalization
entity_resolution
reconciliation
```

---

## MinIO

MinIO provides object storage for raw source artifacts.

Typical lifecycle:

```text
Official Source
      ↓
Download
      ↓
MinIO
      ↓
Parse
      ↓
Normalize
      ↓
Database
```

This creates a separation between immutable/raw source artifacts and normalized structured records.

---

## Observability

TraceNest is integrated into the FastAPI service.

A request can therefore be associated with a request identifier and corresponding application logs.

The backend also exposes a TraceNest UI at:

```text
/tracenest
```

---

## Docker Network

All services communicate over:

```text
loktathya_net
```

The Docker deployment uses persistent volumes for:

```text
postgres_data
redis_data
minio_data
```

---

## Architectural Boundaries

A key design principle is to keep responsibilities separate.

### Frontend

Responsible for presentation.

### FastAPI

Responsible for application/API orchestration.

### PostgreSQL

Responsible for structured persistent data.

### Redis

Responsible for queueing.

### Celery

Responsible for background processing.

### MinIO

Responsible for source/object storage.

### AI Layer

Responsible for retrieval, planning, interpretation, and response generation.

This separation makes the system easier to evolve and debug.
