# Stretch - Data Protection by Design Checklist

## 1. Processing Activity
The selected flow is the highest-risk privacy path in the project: external or unstructured content enters the system, is ingested, chunked, embedded, stored in Pinecone, retrieved, and assembled into output. This flow was selected because incidental personal data can enter through public filings, news, search results, or free-text requests, and then persist in derived representations.

## 2. Design Checklist

| Design Principle | Current State of the System | Status | Required Change |
|---|---|---|---|
| Data minimisation | The repository shows company-scoped research, but also shows unrestricted free-text intake and ingestion of full source passages into chunking, embedding, and retrieval. No technical filter for unnecessary personal or special-category data is evidenced. | FAIL | Add pre-ingestion personal-data detection, redaction of unnecessary identifiers, allowlisted source fields, and purpose-based chunk filtering before embedding or indexing. |
| Purpose binding | The vector layer is used for company research, but the evidence does not show a technical prohibition against reuse for people search, profiling, employee screening, or model training. | FAIL | Enforce purpose-scoped namespaces, retrieval rules, and change-control for any new purpose; block unrelated reuse by policy and configuration. |
| Access controls | The project shows API-key authentication and service credentials, but not role-based, need-to-know access to personal-data-bearing vectors or outputs. | FAIL | Add least-privilege roles, explicit admin/user separation, restricted vector-store credentials, and audit logging for sensitive retrieval. |
| Retention enforcement | Retention periods are not evidenced, and there is no documented automated deletion or anonymisation mechanism for source artifacts, chunks, embeddings, cached items, or outputs. | FAIL | Define retention by layer, automate TTL/deletion jobs, and verify propagation to vectors, caches, and generated outputs. |
| Subject rights workflow | The audit shows rights friction and no end-to-end mechanism to locate, export, erase, or verify propagation across source documents, chunks, embeddings, vector records, and outputs. | FAIL | Build DSAR search/export/erase workflows with person-level lookup, deletion verification, and propagation checks. |
| Incident response | Logging and error handling are evidenced, but a documented GDPR breach-response process, 72-hour decision path, and notification ownership are not. | FAIL | Create a breach procedure with detection, escalation owner, incident register, severity triage, and notification decision steps. |

## 3. Highest-Risk Design Weaknesses
The strongest design weakness is persistence without lifecycle control: once external content is chunked and embedded, the repository does not evidence a way to limit unnecessary personal data, enforce retention, or delete derived artifacts reliably. The second weakness is weak rights operability, because the architecture is not person-centric and does not evidence retrieval or deletion across source, vector, cache, and output layers. The third weakness is purpose leakage, because the same stored representations could be reused for person search or profiling without a technical barrier.

## 4. Recommended Privacy-by-Design Target State
EXTERNAL CONTENT  
-> Minimise on intake with personal-data and special-category filtering.

MINIMISATION / PERSONAL-DATA FILTER  
-> Pass only purpose-approved excerpts and metadata.

PURPOSE-APPROVED CONTENT  
-> Chunk only necessary passages with source traceability.

CHUNKING  
-> Strip unnecessary identifiers before embedding.

EMBEDDING  
-> Store only purpose-scoped vectors and metadata.

PURPOSE-SCOPED VECTOR STORAGE  
-> Restrict retrieval by service credentials, namespace, and approved purpose.

AUTHORISED RETRIEVAL  
-> Return only necessary evidence for company research.

OUTPUT  
-> Avoid unnecessary personal detail in reports unless needed for the research question.

RETENTION / RIGHTS / DELETION CONTROLS  
-> Apply TTL, deletion propagation, DSAR search/export, and verification logging.

## 5. Remediation Priorities

### P0 - Before Production
- Implement intake minimisation, special-category filtering, and a formal retention/deletion design.
- Define purpose-scoped access to vectors and outputs.
- Build a DSAR and erasure workflow that covers source data, chunks, embeddings, caches, and outputs.

### P1 - Before Scale-Up
- Add automated orphan-vector cleanup, deletion verification logs, and periodic rights-test exercises.
- Tighten role-based access and admin separation as the user base grows.
- Review whether retrieved excerpts can be narrowed without harming research utility.

### P2 - Ongoing Governance
- Reassess the design whenever purpose, vendors, scale, or output use changes.
- Track incident trends, rights requests, and deletion failures.
- Revalidate minimisation and retention as the corpus and vendor stack evolve.

## 6. Residual Risk
Even after remediation, some residual risk remains because unstructured public content can still contain personal or special-category data, and third-party/vector storage may never be perfectly reversible in practice. Future purpose drift toward person-level use would also reintroduce privacy risk and require a fresh review.
