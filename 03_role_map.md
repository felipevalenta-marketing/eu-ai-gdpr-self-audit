# Phase 2 - Role Map

This role map is based on the implemented Project 3 repository and the frozen factual documents in `audit/`. It separates the current educational/development context from a provisional future client deployment context.

## 1. Deployment Context

### Current Educational / Development Context
- The repository shows Felipe Carlos Valencia as the student/developer building and running the Project 3 prototype.
- The code and docs show Felipe choosing the system purpose, source set, workflow structure, and runtime entrypoints.
- No actual client organization is evidenced in the repository.

### Provisional Future Client Deployment Context
- The repository describes how the system could be deployed to a future user or client organization.
- That future deployer is not evidenced as existing today.
- Any role assessment for that future deployment is provisional and depends on the eventual contract, configuration, and operational use.

## 2. Role Principles Used
- A software dependency is not automatically a processor.
- A data source is not automatically a processor.
- Vendor identity alone does not determine legal role.
- Where evidence is absent, the appropriate status is `TBD - contractual / deployment review`.

## 3. Role Map Table

| Entity | Processing activity | Current project role | Provisional future deployment role | DPA evidence | International transfer / mechanism evidence | Notes |
|---|---|---|---|---|---|---|
| Felipe / student developer | Chooses purpose, sources, workflow, and runtime behavior; runs the prototype | Likely controller-like decision maker for the current prototype processing context | Could remain controller if he independently deploys/operates a service; otherwise role depends on deployment structure | Not evidenced | Not applicable as a vendor transfer recipient | The repository shows Felipe controlling the system design and execution flow |
| Future client organization / deployer | Would decide operational use, users, retention, access, and business purpose in a real deployment | Not evidenced | Likely controller for deployed business use, if it determines purposes and essential means | TBD - contractual / deployment review | TBD - contractual / deployment review | No actual client is evidenced in the repository |
| OpenAI | Embedding generation for queries and chunk text | Vendor / external service that receives text to generate embeddings; processor status not evidenced from repo alone | Likely processor if used under a customer account to process data only on instructions; otherwise TBD | TBD - contractual / configuration review | HTTPS API call is evidenced; processing region not evidenced | Personal data could appear incidentally in query text or filing text |
| Pinecone | Vector storage, query, upsert, delete | Vendor / external technical service; processor status not evidenced from repo alone | Likely processor if used to store and retrieve customer-controlled vector data; otherwise TBD | TBD - contractual / configuration review | HTTPS API call is evidenced; region not evidenced | Embeddings, chunk text metadata, and company-scoped namespace data may be stored |
| SEC EDGAR / SEC | Company ticker data, submissions, company facts, and filing HTML | Public source / external data source; not evidenced as processor | Generally not a processor; could be an independent source/controller for public filings | Not evidenced | HTTPS requests to SEC endpoints are evidenced | The system uses SEC as authoritative public-company evidence |
| Alpha Vantage | Financial data retrieval | External data provider / source; processor status not evidenced | TBD - contractual / deployment review | TBD - contractual / configuration review | HTTPS API call evidenced; region not evidenced | Used for company-level financial metrics |
| NewsAPI | News retrieval | External data provider / source; processor status not evidenced | TBD - contractual / deployment review | TBD - contractual / configuration review | HTTPS API call evidenced; region not evidenced | Article authors and names in content may be personal data |
| Tavily | Search/research retrieval | External data provider / source; processor status not evidenced | TBD - contractual / deployment review | TBD - contractual / configuration review | HTTPS API call evidenced; region not evidenced | Search results may contain personal data incidentally |
| n8n | Orchestration and HTTP calling of the Python API | External orchestration layer used by Felipe; role depends on who operates the workflow and what it sends | Likely controller for the workflow configuration if a deployer sets the purpose and fields | Not evidenced | HTTP POST to Railway-backed API is evidenced | The workflow prepares demo and webhook request data before calling the Python service |
| Railway host | Hosts the Python API endpoint referenced by n8n | Deployment target / infrastructure provider; role not evidenced from repo alone | Likely processor or hosting sub-processor in a future deployment, but this is TBD | TBD - contractual / deployment review | HTTPS endpoint is evidenced in n8n workflow source; region not evidenced | The repository only evidences the deployment target URL, not the contract or region |

## 4. Entity-Specific Notes

### Felipe / current project context
- Felipe selects the purpose of the project.
- Felipe selected the sources in the repository.
- Felipe selected the workflow architecture and outputs.
- Felipe controls whether the prototype is run, demoed, or shared.
- On the evidence available, Felipe is the primary decision-maker for the current prototype processing context.

### Future client deployment
- A future client organization would likely determine the business purpose, internal users, report use, and operational retention.
- The repository does not evidence that such a client already exists.
- Therefore, any future client role is provisional only.

### OpenAI
- Implemented code sends text to the embeddings endpoint.
- The text can include query text and chunk text.
- The repo does not evidence the account terms, DPA, sub-processor list, region, or transfer safeguards.
- Role status: `TBD - contractual / configuration review`.

### Pinecone
- Implemented code sends vectors and metadata to Pinecone for storage and query.
- Metadata can include chunk text and company/document identifiers.
- The repo does not evidence the account terms, DPA, sub-processor list, region, or transfer safeguards.
- Role status: `TBD - contractual / configuration review`.

### n8n and Railway
- n8n is evidenced as the external workflow layer that prepares request data and posts to the Python API.
- The workflow source references a Railway-hosted API URL.
- The repository does not evidence who operates the deployment, what contract governs it, or what region hosts it.
- Role status: `TBD - contractual / deployment review`.

## 5. DPA / Transfer Status Summary

| Entity | DPA evidence | Transfer evidence | Transfer mechanism evidenced |
|---|---|---|---|
| OpenAI | Not evidenced | Yes, if configured and called by the code | HTTPS API call |
| Pinecone | Not evidenced | Yes, if configured and called by the code | HTTPS API call |
| SEC EDGAR | Not evidenced | Yes, if requests are made from the code | HTTPS request to SEC endpoints |
| Alpha Vantage | Not evidenced | Yes, if requests are made from the code | HTTPS API call |
| NewsAPI | Not evidenced | Yes, if requests are made from the code | HTTPS API call |
| Tavily | Not evidenced | Yes, if requests are made from the code | HTTPS API call |
| n8n | Not evidenced | Yes, n8n posts to the Python API | HTTP POST |
| Railway | Not evidenced | Yes, through the public endpoint referenced by n8n | HTTPS endpoint call |

Where the repository does not evidence a contract or configuration detail, the status remains `TBD - contractual / deployment review`.

## 6. Sub-Processor Uncertainty
- OpenAI sub-processors: not evidenced in the repository.
- Pinecone sub-processors: not evidenced in the repository.
- Railway hosting chain: not evidenced in the repository.
- n8n workflow hosting chain: not evidenced in the repository.
- For all of the above, sub-processor status is `TBD - contractual / deployment review`.

## 7. Current vs Future Role Boundaries
- Current project role is driven by Felipe's design and operation of the prototype.
- Future deployment role will depend on the eventual client/operator relationship.
- The repository does not establish an existing external controller, processor, or joint-controller arrangement for a live client deployment.
