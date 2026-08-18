# Phase 5 - Law Stacking Check

## 1. Scope
This section cross-checks the Project 3 company-intelligence system against the EU AI Act, ePrivacy, and the EU Data Act. It uses the prior AI Act audit files already present in the Project 3 workspace and the implemented repository evidence reviewed in this lab. It does not replace the GDPR analysis and does not move into the final client recommendation.

## 2. EU AI Act Cross-Check
The prior Project 3 AI Act classification in the Project 3 audit workspace is **Minimal Risk**. That prior assessment found no Article 5 prohibited practice, no Annex III high-risk area, and no current Article 50 transparency trigger on the implementation reviewed.

Article 5 cross-check: not implicated on the current evidence. The system is a company-research and evidence-retrieval tool, not a prohibited practice system.

Annex III cross-check: not implicated on the current evidence. The project is not operating in a listed high-risk domain such as employment, education, credit, law enforcement, migration, or justice.

Article 50 cross-check: not evidenced on the current implementation. The repository shows structured research output and evidence retrieval, not a clearly evidenced direct-interaction AI front end or synthetic-content publication workflow.

AI Act obligations distinct from GDPR: AI Act duties focus on the AI system's intended purpose, risk tier, technical documentation, governance, transparency, and human oversight. GDPR duties focus on personal data processing, legal basis, minimisation, rights, retention, and transfer safeguards. The two frameworks overlap in practice but answer different legal questions.

## 3. GDPR / AI Act Boundary
GDPR applicability does not automatically make this system high-risk under the AI Act. The reverse is also true: the current minimal-risk AI Act classification does not remove GDPR obligations where personal data is processed incidentally through requests, filings, news, search results, embeddings, or outputs.

## 4. ePrivacy Check
No current ePrivacy trigger is evidenced from the Project 3 documentation and repository search. There is no evidence of cookies, tracking pixels, advertising identifiers, device fingerprinting, direct marketing tracking, or electronic-communications content processing as a core feature of the system.

REASSESS IF FUTURE DEPLOYMENT ADDS COOKIES, TRACKING, DEVICE-LEVEL COLLECTION OR ELECTRONIC-COMMUNICATION FEATURES.

## 5. Data Act Check
Not material to the current Project 3 scope. The project is a company-intelligence research workflow, not a connected-product, IoT, or product-generated-data system. Ordinary use of cloud APIs or hosting services does not by itself make the Data Act central to this project.

Cloud-switching issues could become relevant only at the infrastructure or contractual layer for a future deployment, not as a core feature of the current company-research processing model.

## 6. Cross-Framework Matrix

| Framework | Current Relevance | Main Trigger | Project 3 Position | Reassessment Trigger |
|---|---|---|---|---|
| GDPR | High | Incidental personal data in requests, filings, news, embeddings, and outputs | Already analyzed in prior phases | New personal-data use, scale, retention, or deletion facts |
| EU AI Act | Low | AI system intended purpose and risk tier | Minimal Risk on prior Project 3 audit | Direct person-facing interaction, high-risk domain use, or consequential decisioning |
| ePrivacy | Low / not evidenced | Cookies, tracking, device-level collection, or electronic-communications content | No current trigger evidenced | Add cookies, trackers, device identifiers, or communications features |
| EU Data Act | Not material to current scope | Connected products, IoT, product-generated data, or cloud switching as a product feature | Not material to current project scope | Add connected-product data, IoT integration, or contractual cloud-switching dependence |

## 7. Key Law-Stacking Interactions
- Personal data plus AI can trigger GDPR independently of AI Act tier.
- AI Act transparency and GDPR transparency overlap in practice but answer different questions.
- AI Act human-oversight concepts are not the same as GDPR Article 22 meaningful human intervention.
- Vendor documentation may matter to both frameworks, but DPAs and transfer safeguards remain GDPR-specific issues.
- A future change from company intelligence to person-level consequential decision-making could change both AI Act and GDPR analysis.

## 8. Reassessment Triggers
- person-level scoring or ranking;
- employment, eligibility, credit, or similar consequential use;
- direct consumer-facing AI interaction;
- intentional special-category processing;
- cookies, tracking, or device-level collection;
- connected-product or IoT integration;
- changed vendor regions or transfer mechanisms;
- automated decisions with legal or similarly significant effects.
