# Data Processing Brief

## 1. System Overview
The Project 3 system is a company intelligence and research-support pipeline. In the implemented runtime path, a user supplies a company name, ticker, CIK, and research query, and the system resolves the company, embeds the query, retrieves matching evidence from Pinecone, normalizes the matches, assembles evidence, and returns a structured JSON response for human review. The repository also contains documentation for executive-report generation, but the current code path reviewed here does not evidence a Markdown/PDF report writer.

## 2. Does the System Process Personal Data?
Yes, potentially. The system is primarily designed for company-level research, so core company identifiers such as company name, ticker, CIK, filings, and financial metrics are not personal data by themselves. However, the system can process information relating to identifiable natural persons when that information appears in unstructured inputs or retrieved content.

The clearest evidenced personal-data touchpoints are:
- NewsAPI article metadata can include an `author` field.
- SEC filing HTML can contain names of executives, directors, officers, signatories, attorneys, or other named persons.
- News, Tavily, and SEC text can mention identifiable individuals in article text, filing text, or search snippets.
- The user query itself may contain personal names or other identifiers if the user enters them.

So the cautious answer is: the system is not a person-profiling tool by design, but it can process personal data incidentally through external source content and user text.

## 3. Personal Data Categories
- `User-entered free text`
  - Source: `/research` request body, CLI input.
  - Purpose: define the research question.
  - Notes: may contain names or other identifiers if the user includes them.

- `Names of executives/directors/officers`
  - Source: SEC filing HTML and related filings.
  - Purpose: support company research, governance, and filing context.
  - Notes: not modeled as a dedicated person dataset, but can appear in retrieved text.

- `Authors/journalists`
  - Source: NewsAPI article metadata and content; Tavily result content.
  - Purpose: news/context retrieval and source attribution.
  - Notes: NewsAPI explicitly exposes `author` in the DTO layer.

- `Public source metadata about identifiable persons`
  - Source: SEC filings, news articles, search snippets.
  - Purpose: evidence tracing and retrieval.
  - Notes: can be embedded in Pinecone `text_id` metadata if present in chunk text.

## 4. Data Sources
Implemented sources evidenced in code:
- Direct user input from the API and CLI.
- SEC company ticker data.
- SEC submissions data and SEC company facts data.
- SEC filing HTML fetched during the ingestion runner.
- OpenAI embeddings service.
- Pinecone vector store.
- Alpha Vantage financial API.
- NewsAPI.
- Tavily.

## 5. Processing Purposes
- Company identity resolution.
- Retrieval of authoritative public-company evidence.
- Retrieval of financial, market, and news context.
- Embedding generation for semantic search.
- Vector preparation and storage in Pinecone.
- Query-time semantic retrieval.
- Evidence selection and serialization for downstream human review.
- Logging of operational events and failures in a redacted form.

## 6. Processing Chain
The main implemented chain is:
1. User submits company name, ticker, CIK, and query.
2. The API validates and normalizes the request.
3. Company resolution consults SEC ticker data.
4. The query is embedded with OpenAI.
5. Pinecone is queried using a company-scoped namespace.
6. Retrieved matches are normalized into `RAGResult` records.
7. Evidence is deterministically selected and bundled.
8. The workflow output is serialized into JSON for external consumers.

Additional collection services exist for SEC, Alpha Vantage, NewsAPI, and Tavily. Those services normalize provider payloads into internal models, but the current reviewed workflow path is primarily SEC plus retrieval/evidence assembly.

## 7. Storage and Processing Locations
What is evidenced:
- Local directories exist for `data/raw`, `data/processed`, `data/cache`, `outputs`, and `reports`.
- Pinecone stores vectors and metadata for retrieval.
- The API and CLI return JSON to the caller.
- `app/utils/files.py` can atomically write text files, but no canonical report-writing path was evidenced in the main runtime flow.

What is not evidenced:
- Specific server regions.
- Specific data residency guarantees.
- Concrete local retention behavior for generated artifacts.

## 8. Decisions Affecting Individuals
The system does not appear to make decisions about individuals. It performs company-level research and evidence retrieval, not hiring, scoring, eligibility, credit, or similar person-level decision-making. Any person-related information is incidental to the source material being researched.

## 9. Retention
Retention is not evidenced in the reviewed code.

- `RETENTION PERIOD: NOT EVIDENCED.`
- No retention schedule or deletion policy is defined in the runtime code.
- Pinecone delete operations exist, but the code does not define a retention regime.
- No canonical report/artifact lifecycle policy was found for the current runtime path.

## 10. Open Questions for GDPR Audit
- Does the deployed version also generate Markdown or PDF reports outside the reviewed code path?
- Are SEC filing texts, news articles, or Tavily results persisted locally or only processed in memory?
- Is Pinecone used with a configured data-retention or deletion policy?
- Are any provider contracts, DPAs, SCCs, or hosting-region assurances in place?
- Does the deployed n8n workflow use the same API path and response contract as the reviewed repository?
- Are there logs, analytics, or monitoring tools outside the repository that capture request payloads or user identifiers?
- Is the ingestion runner used in normal operation or only for demo seeding?
