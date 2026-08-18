# Phase 1 - Personal Data Inventory

This inventory is based on the implemented Project 3 repository and the frozen factual documents in `audit/`. It separates corporate/company data from personal data or potential personal data and stays within the evidence currently available.

## Non-Personal / Corporate Data

| Data category | Source | Purpose(s) | Retention period | Crosses EU border? |
|---|---|---|---|---|
| Company name, ticker, CIK | User input; SEC ticker dataset; API/CLI request payload | Validate request; resolve company identity; build company-scoped retrieval namespace; label results | Not evidenced | Yes, if sent to external services during request processing; exact transfer route and geography are unknown |
| Corporate financial metrics | SEC company-facts; Alpha Vantage financial endpoints | Normalize company-level financial data; support financial enrichment and research evidence | Not evidenced | Yes, if exchanged with SEC or Alpha Vantage; exact route and geography are unknown |
| Corporate filings and filing metadata | SEC submissions endpoint; SEC filing HTML; ingestion runner | Collect authoritative company evidence; chunk documents; embed text; index into Pinecone; retrieve evidence | Not evidenced | Yes, if filing text is sent to OpenAI/Pinecone during ingestion or retrieval; exact route and geography are unknown |
| News and market context at company level | NewsAPI; Tavily | Collect current company-related news and market context for research | Not evidenced | Yes, if data is sent to NewsAPI/Tavily/OpenAI/Pinecone; exact route and geography are unknown |
| Vector embeddings and retrieval metadata | OpenAI embeddings; Pinecone vector records and metadata | Create searchable representations of company documents and query text; enable semantic retrieval | Not evidenced | Yes, embeddings and vector data are sent to third-party providers; exact route and geography are unknown |

## Personal Data or Potential Personal Data

| Data category | Source | Purpose(s) | Retention period | Crosses EU border? |
|---|---|---|---|---|
| User-entered free text in the research query | Direct user input via API or CLI | Validate the request; define the research question; generate embeddings; retrieve relevant evidence; assemble JSON output | Not evidenced | Yes, if transmitted to OpenAI for embeddings and to other external services as part of request handling; exact geography is unknown |
| User-entered free text in company/research fields | Direct user input via API or CLI | Validate the request; resolve company identity; normalize workflow input | Not evidenced | Yes, if transmitted to external services during processing; exact geography is unknown |
| Executive, director, officer, signatory, and related names in SEC filings | SEC filing HTML; SEC submissions; downstream ingestion and retrieval | Collect source evidence; chunk, embed, index, and retrieve document passages for research | Not evidenced | Yes, if the filing text is sent to OpenAI and Pinecone during ingestion/retrieval; exact geography is unknown |
| Professional roles and affiliations of named individuals in SEC filings | SEC filing HTML; related public corporate material | Support evidence tracing and company research context | Not evidenced | Yes, if the underlying text is transmitted to external services; exact geography is unknown |
| News author / journalist information | NewsAPI article metadata and content; Tavily result content | Provide source attribution; support news and market-context research | Not evidenced | Yes, if returned through external API calls and embedded/indexed for search; exact geography is unknown |
| Individuals mentioned in external content | SEC filings; NewsAPI; Tavily; other retrieved web content | Support company research; create searchable context; assemble evidence | Not evidenced | Yes, if the content is passed to OpenAI/Pinecone or retrieved from external services; exact geography is unknown |
| Chunk text stored in Pinecone metadata (`text_id`) | Chunking, embedding, vector preparation, and Pinecone indexing | Preserve searchable text context for retrieval and evidence assembly | Not evidenced | Yes, if vectors/metadata are stored in Pinecone; exact geography is unknown |

## Technical / User Metadata

| Data category | Source | Purpose(s) | Retention period | Crosses EU border? |
|---|---|---|---|---|
| API request metadata | Python API request handling | Authenticate `X-API-Key`; validate request; route errors; log request received/failure markers | Not evidenced | Unknown; request may transit to hosting and logging infrastructure, but geography is not evidenced |
| Deployment metadata | Railway environment variables (`RAILWAY_SERVICE_NAME`, `RAILWAY_ENVIRONMENT_NAME`, `RAILWAY_GIT_COMMIT_SHA`) | Add deployment context to logs and deployment-info output | Not evidenced | Unknown; the repo does not evidence where Railway-hosted data is processed |
| Error/log metadata | Application logging | Record stage, error type, and response status without exposing secrets or request body | Not evidenced | Unknown; logging destination is not evidenced |

## Reuse Notes

- Company name, ticker, and CIK are reused across request validation, company resolution, namespace construction, and response labeling.
- Research query text is reused for request validation, embedding generation, retrieval, and evidence assembly.
- SEC filing text is reused across ingestion, chunking, embeddings, Pinecone indexing, retrieval, and evidence assembly.
- News and search content are reused across collection, normalization, and retrieval-oriented research context.
- The same company-level source material may contain personal data incidentally, but the system is not designed as a person-centric dataset.

## Activity Status Snapshot

| Processing activity | Status |
|---|---|
| Research request intake | Implemented |
| Company resolution | Implemented |
| SEC data collection | Implemented |
| Financial-data collection | Implemented in service layers; some paths are not current workflow defaults |
| News collection | Implemented |
| Tavily/search collection | Implemented |
| Filing/document ingestion | Implemented |
| Document chunking | Implemented |
| Embedding generation | Implemented |
| Vector indexing/storage | Implemented |
| Vector retrieval | Implemented |
| Evidence assembly | Implemented |
| Workflow/API response | Implemented |
| Local persistence/cache/output | Implemented as directories and utilities; exact operational use is partly unknown |
| n8n orchestration | Implemented |

## Notes on Retention and EU Transfer

- `RETENTION PERIOD: NOT EVIDENCED` for the categories above unless a separate operational policy exists outside the repository.
- `CROSSES EU BORDER?: UNKNOWN` when the repository does not evidence location, routing, or transfer safeguards.
- The repository shows external requests to third-party services, but it does not evidence server region, hosting geography, SCCs, adequacy, or DPA details.
