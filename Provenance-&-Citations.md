# Provenance & Citations

## Why Provenance Matters

LokTathya deals with civic information.

A number without a source is difficult to audit.

A representative record without a source cannot easily be verified.

A financial figure without a document reference is difficult to trust.

Therefore:

> **Every important civic fact should have a path back to its underlying evidence.**

---

## Provenance Chain

The ideal provenance chain is:

```text
Answer
  ↓
Evidence
  ↓
Content Chunk / Record
  ↓
Document
  ↓
Content Version
  ↓
Source
  ↓
Official Publisher
```

---

## Source

A source represents an external origin of information.

Examples:

* Election Commission of India
* Parliament
* State Legislature
* Ministry
* Government Department
* Official Government Portal

A source can maintain metadata such as:

```text
source_id
name
domain
base_url
source_type
status
```

---

## Document

A document represents a concrete source artifact.

Examples:

* PDF
* CSV
* spreadsheet
* HTML page
* government report

A document can maintain:

```text
document_id
source_id
url
retrieved_at
mime_type
checksum
status
```

---

## Content Version

A document may change over time.

Instead of assuming that a URL always represents the same content, LokTathya can maintain content versions.

```text
Document
 ├── Version 1
 ├── Version 2
 └── Version 3
```

This is important for historical reproducibility.

---

## Evidence Chunk

Documents may be split into searchable units.

A chunk should retain its source metadata.

Example:

```json
{
  "chunk_id": "abc123",
  "document_id": "doc456",
  "page": 10,
  "section": "Budget Allocation",
  "text": "..."
}
```

The current retrieval scaffold explicitly attaches citation metadata containing source ID, document ID, and page information to retrieved results.

---

## Citation Requirements

An answer should ideally provide enough information for a user to verify the claim.

Good citation:

```text
Ministry of Finance
Document: Annual Report 2024
Page: 10
```

Better:

```text
Ministry of Finance
Annual Report 2024
Page 10
Source ID: SRC-IN-MOF-001
```

---

## Provenance Rules

### Rule 1

Do not fabricate a source.

### Rule 2

Do not attach a citation to evidence that does not support the claim.

### Rule 3

Do not silently replace conflicting source values.

### Rule 4

Preserve historical source versions where necessary.

### Rule 5

Keep source metadata attached during transformations.

### Rule 6

Prefer first-party authoritative government sources where available.

---

## Conflict Example

Suppose:

```text
Source A:
Project Cost = ₹10 crore

Source B:
Project Cost = ₹12 crore
```

The system should not automatically pretend the correct value is ₹12 crore.

Instead:

```text
DATA_DISCREPANCY

Source A → ₹10 crore
Source B → ₹12 crore
Status → PENDING_REVIEW
```

This maintains transparency.

---

## Privacy

Provenance does not mean reproducing unnecessary personal information.

The project privacy policy explicitly distinguishes legitimate public-interest information from unnecessary personal information and recommends retaining source/provenance metadata where technically feasible.

---

## Provenance Goal

The ideal user experience is:

```text
Question
   ↓
Answer
   ↓
Citation
   ↓
Original source
   ↓
Verification
```

The user's ability to independently verify an answer is a core success criterion for LokTathya.
