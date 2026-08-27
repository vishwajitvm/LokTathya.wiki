# Data Ingestion & Reconciliation

## Purpose

LokTathya's ingestion system converts heterogeneous public data sources into structured, searchable, auditable civic records.

The ingestion pipeline is designed to support source formats such as:

* HTML
* PDF
* scanned documents
* CSV
* spreadsheets
* GIS data
* other machine-readable public datasets

---

## End-to-End Pipeline

```text
Source Discovery
       ↓
Source Registration
       ↓
Fetch
       ↓
Raw Object Storage
       ↓
Parsing
       ↓
Normalization
       ↓
Entity Resolution
       ↓
Reconciliation
       ↓
Validation
       ↓
Database
       ↓
Search / Analytics / Intelligence
```

---

## 1. Source Discovery

The system first identifies potentially relevant public sources.

Examples:

* government departments
* election authorities
* legislative websites
* official reports
* public portals
* government publications

A source is expected to have an identifiable provenance record.

---

## 2. Fetching

The fetch stage retrieves the raw source.

The system may store:

* URL
* HTTP metadata
* retrieval time
* content type
* file identity
* source identity
* checksum/version information

The raw artifact is stored separately from normalized records.

---

## 3. Raw Storage

MinIO is used for object storage.

Example:

```text
sources/
  election-2024/
    result.pdf
    metadata.json
```

The raw source should be preserved so that later transformations can be audited.

---

## 4. Parsing

The parser transforms raw documents into machine-readable content.

Possible processing paths include:

```text
PDF → Text
PDF → Tables
PDF → OCR
HTML → Structured Content
CSV → Records
XLSX → Records
GIS → Geographic Objects
```

The worker topology explicitly provides queues for HTML, PDF, OCR, tabular, and GIS processing.

---

## 5. Chunking

Documents intended for retrieval can be divided into structured chunks.

Chunk metadata can include:

* document ID
* content version ID
* page number
* section
* chunk index
* token count
* character count

The current chunker is designed around structural rather than arbitrary fixed-size splitting, although the current implementation is still simplified.

---

## 6. Normalization

Raw extracted values are converted into a common internal representation.

Examples:

```text
"Rs. 10,00,000"
        ↓
1000000

"Uttar Pradesh"
        ↓
Canonical State Entity

"Constituency No. 42"
        ↓
Canonical Constituency Record
```

Normalization reduces variation across source systems.

---

## 7. Entity Resolution

The same real-world entity may appear under slightly different names.

Example:

```text
Narendra Modi
Shri Narendra Modi
N. Modi
Narendra Damodardas Modi
```

A resolution layer can determine whether these references represent the same canonical entity.

Potential entities include:

* people
* representatives
* candidates
* parties
* constituencies
* districts
* states
* projects
* government departments

---

## 8. Reconciliation

Reconciliation compares incoming records with existing records.

A simplified model:

```text
Incoming Record
      │
      ▼
Does entity exist?
   ├── No → Create
   │
   └── Yes
        │
        ▼
 Compare fields
        │
        ├── Same → Update / version
        │
        └── Different
              │
              ▼
         Data Conflict
```

Conflicts should not simply disappear.

They should be represented as explicit data-quality events.

---

## 9. Conflict Handling

A conflict can occur when:

* two official sources disagree
* an entity has conflicting attributes
* a duplicate source contains different values
* geographic boundaries differ between versions
* a source contains unexpected values

The architecture supports explicit quality/conflict handling rather than silent overwriting.

---

## 10. Versioning

Civic data is historical.

A representative can change terms.

A constituency can change boundaries.

A financial record can be corrected.

A source can publish a newer version.

Therefore, the platform should preserve historical versions instead of treating the database as a single mutable snapshot.

---

## 11. Quarantine

Records that cannot safely be normalized or reconciled should be isolated.

Possible quarantine reasons:

* malformed document
* invalid schema
* ambiguous entity
* unexpected field
* source conflict
* parsing failure
* suspicious values

This prevents questionable data from immediately contaminating trusted datasets.

---

## 12. Ingestion Observability

Each ingestion operation should ideally be traceable through:

* source ID
* task ID
* document ID
* request ID
* processing timestamps
* worker logs
* processing status
* error information

This makes ingestion failures diagnosable.

---

## Reliability Principle

The ingestion pipeline should prefer:

> **fail loudly over silently corrupting civic data.**

When a source cannot be confidently interpreted, the system should preserve the source and flag the issue instead of pretending the data is correct.
