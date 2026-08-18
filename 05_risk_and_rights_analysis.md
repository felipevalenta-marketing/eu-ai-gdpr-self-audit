# Phase 4 - Risk and Rights Analysis

## 1. Scope
This analysis uses the implemented Project 3 repository and the frozen audit files already created in this lab. It focuses on risk, rights friction, and whether the current evidence supports special-category exposure, automated decision-making, and a DPIA screening outcome. It does not perform the final law-stacking review or the final client recommendation.

The current factual baseline remains:
- the system is company-focused;
- personal data can enter incidentally through free-text requests, SEC filings, news, and search results;
- no dedicated person-profile dataset is evidenced;
- no person-level scoring or ranking is evidenced;
- retention periods are not evidenced;
- international transfer status remains unknown where vendor evidence is absent.

## 2. Article 9 - Special-Category Data

### 2.1 Intended Processing
Not evidenced as intended processing. The implemented workflow is a company-research and executive-report generation system. The repository does not evidence a design goal of collecting, classifying, or analyzing special-category data as such.

### 2.2 Incidental Exposure
Potential incidental exposure is plausible through unstructured external content and user free text. SEC filings, news articles, and search results can contain names plus context that may, in edge cases, mention health, politics, religion, union affiliation, or other Article 9-type material. That possibility is evidence of incidental exposure risk, not evidence that the system is intended to process Article 9 data by design.

### 2.3 Preliminary Article 9 Position
NOT EVIDENCED AS INTENDED PROCESSING.

The current evidence supports only a provisional risk statement: special-category content could enter the system incidentally through source documents or user input, but the repository does not show a deliberate Article 9 processing purpose.

### 2.4 Required Production Control
If the production use case does not require special-category data, the safer control is to minimize, filter, or exclude such content where feasible, especially in free-text requests and any retrieval or embedding pipeline that would otherwise preserve it. If a future deployment intentionally processes Article 9 data, that would require a separate legal assessment and a specific Article 9 condition. No Article 9 condition is selected here.

## 3. Article 22 - Automated Decision-Making

### 3.1 Decision
No decision about a natural person is evidenced in the current intended purpose. The system generates research output about companies and company-related evidence, not eligibility, employment, access, or other person-level determinations.

### 3.2 Natural-Person Effect
The outputs may mention natural persons incidentally, such as executives, officers, authors, or signatories, but that is not the same as making a decision about those people.

### 3.3 Sole Automation
The workflow is automated in the sense that it retrieves, enriches, and summarizes data, but there is no evidence of a sole-automated decision about a person. Human users consume the output as research material.

### 3.4 Legal / Similarly Significant Effect
No legal effect or similarly significant effect on a natural person is evidenced in the current company-research use case.

### 3.5 Human Review
The evidence shows user-facing research output and workflow results, which implies human consumption of the report. That is not the same as a formal person-level human review checkpoint, but it does mean the system is not evidenced as making autonomous person-level decisions.

### 3.6 Preliminary Article 22 Position
ARTICLE 22 NOT EVIDENCED ON CURRENT INTENDED PURPOSE.

### 3.7 Future Change-of-Purpose Risk
A future deployer could misuse company research output to support decisions involving individuals, for example by turning executive names, role data, or news context into personnel screening or eligibility decisions. That would be a change-of-purpose or deployment-risk issue, not evidence that current Project 3 already triggers Article 22.

## 4. DPIA Screening

| Criterion | Status | Evidence / Rationale |
|---|---|---|
| 1. Evaluation or scoring of people | Does not appear to apply | The repository shows company research, not a person scoring model. No individual-level scoring is evidenced. |
| 2. Automated decision-making with significant effects | Does not appear to apply | No person-level decision with legal or similarly significant effect is evidenced. |
| 3. Systematic monitoring | Does not appear to apply | The workflow gathers research evidence about companies, not persistent monitoring of identifiable natural persons. |
| 4. Special-category data at scale | UNKNOWN / CONDITIONAL | Incidental special-category content could appear in filings, news, or user text, but intended collection or scale is not evidenced. |
| 5. Large-scale data processing | UNKNOWN / CONDITIONAL | The repository does not evidence volume, number of data subjects, or operational scale. |
| 6. Matching or combining datasets | APPLIES | The system combines user input, SEC material, news/search content, embeddings, and vector retrieval to build a composite research record. |
| 7. Data concerning vulnerable people | Does not appear to apply | No evidence of a vulnerable population use case. |
| 8. Innovative technology | APPLIES | The system uses LLM, embeddings, RAG, vector storage, and agentic workflow orchestration. |
| 9. Cross-border transfer preventing rights exercise | UNKNOWN / CONDITIONAL | Vendor location, hosting geography, and transfer mechanisms are not evidenced well enough to assess this criterion. |

## 5. DPIA Preliminary Conclusion
For the current evidence set, at least two DPIA criteria appear to apply: innovative technology and matching or combining datasets. On that basis, a DPIA is likely required for a real deployment, or at minimum is strongly advisable before production use. The current educational prototype should not be treated as exempt merely because it is a research tool.

Because scale, user population, persistence, and vendor geography are not fully evidenced, the safest refinement is:
- Current prototype: DPIA screening already indicates material privacy risk and should not be closed out as low-risk.
- Future deployment: repeat the DPIA screening once actual volume, persistence, hosting, and user population are known.

## 6. Data Subject Rights Analysis

Article 15 access is only partially supported by the current design. The system can return research output, but it is not evidenced to provide a per-person search across source documents, chunks, embeddings, vector records, caches, and generated outputs. Access to derived artifacts is therefore a major friction point.

Article 16 rectification is also only partially supported. The system could probably update some local records or regenerate outputs, but it cannot correct external SEC or news sources, and the repository does not evidence a robust local rectification workflow for derived artifacts.

Article 17 erasure is not evidenced as end-to-end supported. Even if a source item could be removed, the repository does not evidence propagation of deletion through chunks, embeddings, Pinecone records, cached material, and generated outputs.

Article 18 restriction is not evidenced. There is no clear mechanism showing how one person's data could be isolated or paused while the broader company research workflow continues.

Article 20 portability is likely of limited relevance here. The main dataset is not clearly a data-subject-provided dataset, and the research outputs are derived from third-party public sources plus operational enrichment. Any portability question would need a separate factual and legal review.

Article 21 objection is potentially relevant if future deployment relies on legitimate interests for incidental personal data. However, the repository does not evidence an operational objection-handling workflow or a way to suppress a specific person's data across source, chunk, embedding, and output layers.

Article 22 rights are not currently triggered on the evidence available, because no Article 22-type decision is evidenced.

## 7. Rights Support Matrix

| Right | Likely Relevance | Current Design Support | Main Friction |
|---|---|---|---|
| Article 15 - Access | Partial | PARTIAL | No evidenced person-indexed retrieval across source text, chunks, embeddings, caches, and outputs. |
| Article 16 - Rectification | Partial | PARTIAL | Can likely update local artifacts in some cases, but external sources and derived embeddings are not rectified by default. |
| Article 17 - Erasure | High if personal data is retained | NOT EVIDENCED | No end-to-end deletion propagation is evidenced for vector records, cached artifacts, or generated outputs. |
| Article 18 - Restriction | Conditional | NOT EVIDENCED | No isolated restriction workflow is evidenced for one individual while broader research continues. |
| Article 20 - Portability | Low / conditional | NOT CURRENTLY APPLICABLE | Data does not clearly originate from the data subject, and outputs are derived research artifacts. |
| Article 21 - Objection | Conditional, if legitimate interests is used | NOT EVIDENCED | No objection intake or suppression workflow is evidenced across the full processing chain. |
| Article 22 rights | Not currently applicable on current evidence | NOT CURRENTLY APPLICABLE | No Article 22-type decision is evidenced in the current intended purpose. |

## 8. Highest Privacy Risks

| Risk | Severity | Evidence / Reason |
|---|---|---|
| Incidental ingestion of unnecessary personal data in free text, filings, or news | HIGH | User text and unstructured external sources can contain names and other personal details even though the system is company-focused. |
| Persistent embeddings or vector records retaining personal-data-bearing text | HIGH | The repository evidences embedding and Pinecone indexing, but not a full retention or deletion model. |
| Inability to locate one person's data across source, chunk, vector, and output layers | HIGH | The processing chain is distributed across retrieval, chunking, embeddings, and generated output, with no evidenced person-centric retrieval map. |
| Inability to propagate erasure or rectification through derived artifacts | HIGH | No end-to-end deletion or correction workflow is evidenced for vector storage and generated outputs. |
| Incidental special-category content entering via unstructured external sources | MEDIUM | Not intended, but theoretically possible in filings, news, or free-text requests. |
| Unclear vendor processing locations and transfer mechanisms | MEDIUM | Third-party services are evidenced, but hosting geography and transfer safeguards are not evidenced. |
| Reuse of public-source information in a new research context | MEDIUM | Public availability does not remove GDPR relevance where personal data is processed in a new structured workflow. |

## 9. Accountability Evidence Observations
The repository itself evidences some technical controls and operational structure: API authentication, modular service separation, workflow orchestration, embedding and retrieval logic, and logging hooks. Those are project evidence, not compliance documentation.

The repository does not evidence the following as implemented governance artifacts: privacy notice, record of processing activities, retention schedule, deletion workflow, DSAR process, DPIA, LIA, transfer assessment, DPA documentation, access-control policy, or incident-response documentation.

The audit files created in this lab are new self-audit documentation. They must not be confused with evidence that those controls existed in Project 3 at build time.

## 10. Open Questions for Phase 5+
- What actual production context, if any, will use the system?
- What is the real user population and processing scale?
- Which vendor regions and contractual transfer mechanisms apply?
- Is there any operational deletion path for source, chunk, embedding, cache, and output layers?
- Is there any DSAR workflow or person-level search capability?
- Could the system ever be repurposed for personnel screening or another person-impacting use case?
- Are there formal privacy notices, retention rules, or vendor agreements outside the repository?
