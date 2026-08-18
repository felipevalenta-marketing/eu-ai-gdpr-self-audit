# Phase 3 - Lawful Basis Assessment

## 1. Scope and Method
This assessment is purpose-by-purpose and evidence-driven. It uses the Phase 1 personal-data inventory, the Phase 2 role map, and the frozen factual architecture documents to separate:

- current educational / development prototype processing;
- provisional future client deployment processing.

This phase assesses Article 6 only. It does not finalize Article 9, Article 22, DPIA, or any broader compliance conclusion.

The repository shows a company-research system, not an evidenced live client deployment. Where a lawful basis would depend on a future operator's real purpose, contract structure, and operating model, the result is `TBD - client/legal review before production`.

## 2. Processing Purpose Map

| Purpose | Personal Data Potential | Current / Future Context |
|---|---|---|
| Receive and interpret a company research request | User-entered free text may contain names, identifiers, or professional information | Current prototype: implemented; future deployment: likely retained as an intake step |
| Resolve the target company | Personal data is incidental, if present at all, in the user input | Current prototype: implemented; future deployment: likely retained as an intake step |
| Collect public filing evidence | SEC filings can contain executives, directors, officers, signatories, and other named individuals | Current prototype: implemented; future deployment: likely retained |
| Collect public news/search evidence | NewsAPI and Tavily content can contain authors, journalists, executives, and other named individuals | Current prototype: implemented; future deployment: likely retained |
| Normalize and structure source material | Personal data may persist in cleaned text, metadata, and derived records | Current prototype: implemented; future deployment: likely retained |
| Create embeddings, index in Pinecone, retrieve evidence | Source text and metadata may persist in vector representations and search records | Current prototype: implemented; future deployment: likely retained |
| Assemble research context and return workflow output | Returned evidence may include named individuals from source material | Current prototype: implemented; future deployment: likely retained |
| Maintain cache, state, output, and logging needed for operation | Logs or output artifacts may contain snippets, names, or other identifiers | Current prototype: partially evidenced; future deployment: likely retained if operational |

## 3. Article 6 Assessment

| Purpose | Proposed Lawful Basis | One-Line Justification | Flag for Legal Review? |
|---|---|---|---|
| Receive and interpret a company research request - current prototype | TBD - legal review | No consent flow, no evidence of a data-subject contract, and no actual production operator is evidenced for the current prototype. | Yes |
| Receive and interpret a company research request - future deployment | Legitimate interests (provisional) | A future operator could have a real business interest in receiving and interpreting research requests, but free-text personal data should be minimized. | Yes |
| Resolve the target company - current prototype | TBD - legal review | The repository shows company resolution logic, but not a production legal basis for incidental personal data that may appear in input text. | Yes |
| Resolve the target company - future deployment | Legitimate interests (provisional) | Company identification is a core research function and can usually be achieved without targeted processing of natural-person data. | Yes |
| Collect public filing evidence - current prototype | TBD - legal review | SEC evidence collection is implemented, but the repository does not evidence a production legal basis for personal data in filings. | Yes |
| Collect public filing evidence - future deployment | Legitimate interests (provisional) | Public-company research may require processing named executives, officers, and signatories as part of the evidence trail. | Yes |
| Collect public news/search evidence - current prototype | TBD - legal review | NewsAPI and Tavily are implemented, but no production legal basis is evidenced for incidental personal data in retrieved text. | Yes |
| Collect public news/search evidence - future deployment | Legitimate interests (provisional) | Company-intelligence research may legitimately rely on public/professional news content, subject to minimization and review. | Yes |
| Normalize and structure source material - current prototype | TBD - legal review | Normalization preserves personal-data-bearing text and metadata, but the repo does not evidence a production legal basis. | Yes |
| Normalize and structure source material - future deployment | Legitimate interests (provisional) | Structuring evidence is necessary to make source material usable while keeping the processing bounded and traceable. | Yes |
| Create embeddings, index in Pinecone, retrieve evidence - current prototype | TBD - legal review | Persistent vector storage and retrieval are implemented, but deletion, retention, and filtering controls are not evidenced well enough for a confident basis. | Yes |
| Create embeddings, index in Pinecone, retrieve evidence - future deployment | Legitimate interests (provisional) | Semantic retrieval can be a legitimate research interest, but it needs a formal balancing test because source text may persist in embeddings and metadata. | Yes |
| Assemble research context and return workflow output - current prototype | TBD - legal review | The repo shows deterministic evidence assembly and JSON output, but not a production legal basis for personal data in the evidence trail. | Yes |
| Assemble research context and return workflow output - future deployment | Legitimate interests (provisional) | Returning source-grounded evidence can be a legitimate research purpose if limited to what is needed for the company question. | Yes |
| Maintain cache, state, output, and logging needed for operation - current prototype | TBD - legal review | Logging and persistence destinations are not evidenced closely enough to justify a confident basis. | Yes |
| Maintain cache, state, output, and logging needed for operation - future deployment | TBD - legal review | The repository does not evidence retention, deletion, or observability configuration for operational caches and logs. | Yes |

## 4. Article 6 Bases Considered but Not Selected

- Consent: not evidenced. The repository does not show consent capture, granular opt-in, or operational withdrawal handling for incidental personal data. User submission of text is not itself consent.
- Contract: not evidenced for the individuals whose data may appear in filings, news, or search results. The system may have a future client contract, but that is not the same as a contract with the natural person whose data is processed.
- Legal obligation: not evidenced. No specific statutory or regulatory duty to process the incidental personal data was identified in the repository.
- Vital interests: not applicable. The system is a company-research tool, not a life-or-death or emergency protection system.
- Public task: not evidenced. The repository does not show a statutory public-authority function or other public-task mandate.

## 5. Legitimate Interests Assessment

Legitimate interests is the only Article 6 basis that is plausibly supportable for a future production deployment of the company-research workflow, but only if a formal LIA is completed and the deployment is configured to minimize personal data. The current prototype does not evidence enough deployment detail to finalize that conclusion.

### 5.1 Purpose Test
- Concrete interest: provide company-intelligence research, evidence retrieval, and source-grounded workflow output for analysts or business users.
- Beneficiary: the future deploying organization, its users, and the research function itself.
- Character of interest: lawful, specific, and real if the system is actually used for company research.

### 5.2 Necessity Test
- Personal data is relevant only because public filings, news, and search results can contain names and roles that are part of the evidence.
- The company-research purpose could not always be achieved without processing those names, because they are embedded in source material.
- At the same time, personal information appears incidental rather than intentionally targeted.
- Filtering, redaction, and source selection could reduce the amount of personal data processed, especially in free-text requests and retrieved excerpts.
- Persistent vector storage appears operationally useful for retrieval, but the repository does not evidence that long-term persistence is strictly necessary or that deletion controls are adequate.

### 5.3 Balancing Test
- Nature of data: mostly public/professional context, but unstructured source material could still contain personal data and, incidentally, special-category data.
- Source: public filings, public news, public search results, and user-entered text.
- Reasonable expectations: individuals may expect public filings and news to be accessible, but not necessarily embedded, indexed, and retained in a searchable vector store.
- Scale and persistence: embeddings and Pinecone storage increase persistence beyond a one-off reading of public text.
- Safeguards evidenced: company-scoped namespaces, deterministic output, and controlled logging are present; retention, deletion, and filtering controls are not fully evidenced.
- Rights and freedoms: the absence of a defined retention and deletion model creates unresolved rights friction.

### 5.4 Provisional LIA Result
TBD - LEGAL REVIEW / FORMAL LIA REQUIRED

The repository shows enough of a research purpose to make legitimate interests plausible in principle, but not enough on retention, deletion, deployment configuration, and balancing safeguards to claim a finalized pass.

## 6. User-Entered Personal Data
The system does not need personal data to identify the company. Company identification is driven by company name, ticker, and CIK. However, a user could place unnecessary personal data into the free-text request field.

The repository does not evidence any mechanism that prevents a user from entering names or other personal information. A future deployment could restrict free-text content, but that is not currently evidenced. Consent should not be inferred merely because the user typed the information.

Current prototype: `TBD - legal review`.
Future deployment: legitimate interests may be plausible for the request-intake step if the free-text field is kept minimal and unnecessary personal data is discouraged.

## 7. Public Filing Personal Data
SEC filings can contain executives, directors, officers, signatories, and professional roles. Those people-related details are incidental to the corporate filing context, but they remain personal data where GDPR applies.

For company-level research, those details can be relevant because they identify who is responsible for corporate actions, filings, and governance. At the same time, not every name in a filing is necessary for every research question.

The system should distinguish between relevant corporate evidence and unnecessary person-focused detail. The repository does not evidence a person-filtering stage before embedding or indexing. Current prototype: `TBD - legal review`. Future deployment: legitimate interests may be plausible, subject to minimization and a formal LIA.

## 8. News and Search Personal Data
NewsAPI and Tavily can return article authors, journalists, and other named individuals in source text. The company-research purpose may justify reading this material, but not necessarily retaining every person reference forever.

Public availability does not remove GDPR relevance where GDPR applies. It can matter for reasonable expectations and balancing, but it is not a lawful basis by itself.

The persistence of news or search text in embeddings and vector storage increases the need for review. Current prototype: `TBD - legal review`. Future deployment: legitimate interests may be plausible if the deployment limits personal-data retention and keeps the processing strictly tied to company research.

## 9. Embeddings and Vector Persistence
Embedding and indexing are separate processing operations where personal data from source material may persist in vector representations, metadata, and retrieval results.

The repository evidences:
- query embedding;
- chunk embedding;
- Pinecone namespace construction;
- vector upsert, query, and delete operations;
- deterministic retrieval and evidence assembly.

The repository does not evidence:
- a retention period;
- a deletion schedule;
- a strong personal-data filtering step before embedding;
- a complete production safeguard set for long-term vector persistence.

Current prototype: `TBD - legal review`.
Future deployment: legitimate interests may be plausible, but the LIA remains required and cannot be treated as complete from the repository alone.

## 10. Publicly Available Data Clarification
Publicly available personal data is still personal data. The fact that names or professional information appear in SEC filings, news, or public search results does not remove GDPR applicability where GDPR applies.

Public availability may be relevant to reasonable expectations and balancing, but it is not itself an Article 6 lawful basis.

## 11. Purpose-Limitation / Secondary-Use Issues
The repository shows a secondary-use pattern: data originally published or collected in another context is reused for company research, embedding, retrieval, and evidence assembly.

Open questions remain about:
- source terms;
- compatibility of the new use with the original source context;
- whether less intrusive processing could achieve the same purpose;
- whether a formal source-terms review is needed before production.

Where those questions cannot be answered from the repository, the status remains `TBD - purpose compatibility / source-terms review`.

## 12. Article 9 Boundary
Article 6 and Article 9 are separate layers. Article 6 alone would not authorize processing of Article 9 special-category data if such data enters the system.

If special-category data is encountered, a separate Article 9 condition would also be required unless the data is excluded before processing.

No Article 9 condition is selected in this phase.

## 13. Open Legal Questions
- Is there an actual production controller or deployer, or only the student prototype?
- What contractual terms govern OpenAI, Pinecone, Railway, n8n, and any other service providers?
- Are there retention, deletion, and logging policies that materially change the balancing test?
- Is the future deployment intended for internal research, client delivery, or a different use case?
- Are there source terms or licensing restrictions that affect the reuse of public filings, news, or search results?
- Is personal-data filtering or redaction required before embedding and indexing in a production build?
- Does the operational model require a separate Article 9 exclusion or screening step before production?
