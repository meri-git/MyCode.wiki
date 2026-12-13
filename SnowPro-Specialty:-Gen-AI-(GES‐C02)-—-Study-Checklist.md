# SnowPro Specialty: Generative AI (GES-C02) — Study Tracker

> **Target exam:** 6 February 2027  
> **Plan window:** 13 December 2026 – 5 February 2027  
> **Starting point:** Day 1 begins with Domain 3.0 — Snowflake Gen AI Governance  
> **Primary source:** SnowPro Specialty: Gen AI Exam Study Guide, last updated 30 April 2026 (uploaded PDF).  

## How to use this tracker
- [ ] Check off a session only after completing the study, lab/scenario, and retrieval practice.
- [ ] Record quiz score and unresolved gaps in the daily notes or your wiki page.
- [ ] Do not mark a topic mastered because it feels familiar: explain the design choice, identify the relevant Snowflake privilege/object, and defend the trade-off.
- [ ] Use the official Snowflake docs linked below as the source of truth for exact syntax, limits, feature lifecycle, and regional availability.
- [ ] Re-check feature status and documentation immediately before the exam; Snowflake AI features and usage views evolve.

## Exam blueprint
| Official domain | Weight | Study allocation emphasis |
|---|---:|---|
| 1.0 Snowflake for Gen AI Overview | 18% | Platform architecture, interfaces, feature selection, model availability |
| 2.0 Snowflake Gen AI Functions | 38% | AI functions, vectors, RAG, Analyst, application patterns, SPCS/Model Registry |
| 3.0 Snowflake Gen AI Governance | 29% | Model access, RBAC/privileges, data safety, costs, usage tracking, observability |
| 4.0 Snowflake Document Processing | 15% | AI_PARSE_DOCUMENT, AI_EXTRACT, file management, pipelines, troubleshooting |

**Planning note:** Domain weights are from the uploaded official guide (page 5). This schedule deliberately starts with Domain 3 at your request, then revisits it during remediation. Domain 2 receives the largest overall practice allocation because it is 38% of the exam.

## Phase gates
### Phase 1 — 13–17 Dec 2026 (about 1 hour/day)
- [ ] Establish baseline across all four domains.
- [ ] Build the Domain 3 governance mental model and learn current model-access/RBAC foundations.
- [ ] Identify weak areas and create an error log.

### Phase 2 — 18 Dec 2026–3 Jan 2027 (2–4 hours/day)
- [ ] Deep-dive Domain 3: access, privileges, security, cost, metering, observability.
- [ ] Cover Domain 2 core functions, vectors, RAG, Analyst, and application patterns.
- [ ] Cover Domain 1 architecture and Domain 4 document processing.
- [ ] Complete at least one integrated governance scenario.

### Phase 3 — 4–25 Jan 2027 (1–2 hours weekdays; 3–4 hours weekends)
- [ ] Remediate weak objectives using targeted drills.
- [ ] Complete multi-feature enterprise scenarios and troubleshooting labs.
- [ ] Practice explaining why distractors are wrong, not just selecting the right answer.

### Phase 4 — 26 Jan–5 Feb 2027 (2–3 hours weekdays; 3–4 hours weekends)
- [ ] Complete timed full-length mock exams and structured reviews.
- [ ] Run rapid-fire troubleshooting across all domains.
- [ ] Finish with a concise error-log and lifecycle/status review; avoid heavy new topics on 5 Feb.

## Daily schedule checklist
> The dates below follow the requested availability. Weekends in Phases 3 and 4 are assigned longer scenario/mock blocks; weekday sessions are shorter. The target exam date, 6 Feb, is intentionally reserved for the exam rather than study.

- [ ] **Day 01 — 2026-12-13 (Sun) — 1 hr**  
  Domain 3 kickoff: governance control-plane mental model; baseline diagnostic; map 3.1–3.4
- [ ] **Day 02 — 2026-12-14 (Mon) — 1 hr**  
  3.1 Model access: feature privilege vs model-level access; current RBAC architecture
- [ ] **Day 03 — 2026-12-15 (Tue) — 1 hr**  
  3.1 Model access lab: SNOWFLAKE.MODELS application roles; least-privilege design
- [ ] **Day 04 — 2026-12-16 (Wed) — 1 hr**  
  3.2 Cortex AI Functions access: USE AI FUNCTIONS, per-function grants, CORTEX_USER / AI_FUNCTIONS_USER
- [ ] **Day 05 — 2026-12-17 (Thu) — 1 hr**  
  3.2 Product-specific access: Cortex Agents, Search, Analyst, embedding and Intelligence privilege matrix
- [ ] **Day 06 — 2026-12-18 (Fri) — 2–4 hrs**  
  3.1/3.2 REST API identity and authorization; PAT/OAuth/key-pair/session context; active role
- [ ] **Day 07 — 2026-12-19 (Sat) — 2–4 hrs**  
  3.2 Agent data access: warehouse, agent object, database/schema USAGE; row/masking policies; secondary roles
- [ ] **Day 08 — 2026-12-20 (Sun) — 2–4 hrs**  
  3.1 Cross-region inference: availability, governance, latency, residency trade-offs
- [ ] **Day 09 — 2026-12-21 (Mon) — 2–4 hrs**  
  3.1 Sensitive-data controls: AI_REDACT, guardrails, PII lifecycle and prompt/data exposure
- [ ] **Day 10 — 2026-12-22 (Tue) — 2–4 hrs**  
  3.1 Hallucination and bias risk controls; evaluation, grounding, human review trade-offs
- [ ] **Day 11 — 2026-12-23 (Wed) — 2–4 hrs**  
  3.3 Cost model: AI Functions tokens, warehouse compute, Cortex Search indexing/serving/embedding
- [ ] **Day 12 — 2026-12-24 (Thu) — 2–4 hrs**  
  3.3 Cortex Agents and Analyst cost drivers; token minimization and workload design
- [ ] **Day 13 — 2026-12-25 (Fri) — 2–4 hrs**  
  3.3 SPCS compute-pool/model-serving cost tracking and quota concepts
- [ ] **Day 14 — 2026-12-26 (Sat) — 2–4 hrs**  
  3.3 Usage views: Analyst, AISQL/AI Functions, Search, REST API, provisioned throughput and metering
- [ ] **Day 15 — 2026-12-27 (Sun) — 2–4 hrs**  
  3.3 Cost attribution: object tags, cost exploration, query/user/warehouse linkage and caveats
- [ ] **Day 16 — 2026-12-28 (Mon) — 2–4 hrs**  
  3.4 AI Observability: traces, events, evaluations, metrics, comparisons and logging
- [ ] **Day 17 — 2026-12-29 (Tue) — 2–4 hrs**  
  3.4 TruLens SDK: custom application instrumentation, evaluation and RAG triad metrics
- [ ] **Day 18 — 2026-12-30 (Wed) — 2–4 hrs**  
  Domain 3 integrated architecture lab: access + privacy + cost + observability
- [ ] **Day 19 — 2026-12-31 (Thu) — 2–4 hrs**  
  Domain 2.1 AI_COMPLETE / COMPLETE: current function families, structured outputs, model choice
- [ ] **Day 20 — 2027-01-01 (Fri) — 2–4 hrs**  
  Domain 2.1 Task-specific AI functions: classify, extract, sentiment, summarize, translate, redact
- [ ] **Day 21 — 2027-01-02 (Sat) — 2–4 hrs**  
  Domain 2.1 Embeddings and vector functions: dimensions, similarity/distance and practical selection
- [ ] **Day 22 — 2027-01-03 (Sun) — 2–4 hrs**  
  Domain 2.2 Cortex Search RAG: chunking, embeddings, reranking, hybrid retrieval and cost
- [ ] **Day 23 — 2027-01-04 (Mon) — 1–2 hrs**  
  Domain 2.2 Cortex Analyst: Semantic Views, verified queries, custom instructions and evaluation
- [ ] **Day 24 — 2027-01-05 (Tue) — 1–2 hrs**  
  Domain 1.1 Cortex platform map: Search, Analyst, Agents, AI functions, interfaces and model registry
- [ ] **Day 25 — 2027-01-06 (Wed) — 1–2 hrs**  
  Domain 1.2 Agents, MCP, Snowflake Intelligence, cross-region inference and REST interfaces
- [ ] **Day 26 — 2027-01-07 (Thu) — 1–2 hrs**  
  Domain 4.1 AI_PARSE_DOCUMENT: OCR/LAYOUT, page splitting, page limits and output shape
- [ ] **Day 27 — 2027-01-08 (Fri) — 1–2 hrs**  
  Domain 4.1/4.2 AI_EXTRACT: response format, prompt design, file staging and scoped URLs
- [ ] **Day 28 — 2027-01-09 (Sat) — 3–4 hrs**  
  Domain 4.3/4.4 Document pipelines: Streams/Tasks orchestration, errors, privileges and cost
- [ ] **Day 29 — 2027-01-10 (Sun) — 3–4 hrs**  
  Domain 3 remediation: model access, RBAC, function grants and REST caller identity
- [ ] **Day 30 — 2027-01-11 (Mon) — 1–2 hrs**  
  Domain 3 remediation: PII, cross-region inference, guardrails, hallucination/bias controls
- [ ] **Day 31 — 2027-01-12 (Tue) — 1–2 hrs**  
  Domain 3 remediation: usage history, spend attribution, tags, quotas and budgets
- [ ] **Day 32 — 2027-01-13 (Wed) — 1–2 hrs**  
  Domain 3 remediation: observability surfaces, evaluation metrics, traces and TruLens
- [ ] **Day 33 — 2027-01-14 (Thu) — 1–2 hrs**  
  Domain 2 remediation: AI functions syntax and function selection under scenario constraints
- [ ] **Day 34 — 2027-01-15 (Fri) — 1–2 hrs**  
  Domain 2 remediation: vector operations, chunking, embeddings and Cortex Search trade-offs
- [ ] **Day 35 — 2027-01-16 (Sat) — 3–4 hrs**  
  Domain 2 remediation: Analyst, Semantic Views, VQR, Agents and multi-turn workflows
- [ ] **Day 36 — 2027-01-17 (Sun) — 3–4 hrs**  
  Domain 1 remediation: Cortex architecture, feature selection, model availability and interfaces
- [ ] **Day 37 — 2027-01-18 (Mon) — 1–2 hrs**  
  Domain 4 remediation: document parsing/extraction, file access and orchestration
- [ ] **Day 38 — 2027-01-19 (Tue) — 1–2 hrs**  
  Mixed scenario lab: secure enterprise RAG with cost attribution and observability
- [ ] **Day 39 — 2027-01-20 (Wed) — 1–2 hrs**  
  Mixed scenario lab: governed Cortex Agent + Analyst + Search design and failure analysis
- [ ] **Day 40 — 2027-01-21 (Thu) — 1–2 hrs**  
  Mixed scenario lab: document intelligence pipeline with downstream retrieval
- [ ] **Day 41 — 2027-01-22 (Fri) — 1–2 hrs**  
  Mixed scenario lab: model choice, fine-tuning/SPCS, serving and governance trade-offs
- [ ] **Day 42 — 2027-01-23 (Sat) — 3–4 hrs**  
  Timed domain-weighted quiz; error log and targeted remediation
- [ ] **Day 43 — 2027-01-24 (Sun) — 3–4 hrs**  
  Cross-domain troubleshooting: privilege denied, model denied, region/model unavailable
- [ ] **Day 44 — 2027-01-25 (Mon) — 1–2 hrs**  
  Cross-domain troubleshooting: cost spike, missing usage rows, duplicated Search embedding costs
- [ ] **Day 45 — 2027-01-26 (Tue) — 2–3 hrs**  
  Cross-domain troubleshooting: poor retrieval, hallucinations, evaluation regression, trace gaps
- [ ] **Day 46 — 2027-01-27 (Wed) — 2–3 hrs**  
  Full-length mock exam 1 (timed); classify every miss by objective
- [ ] **Day 47 — 2027-01-28 (Thu) — 2–3 hrs**  
  Mock 1 review: explain correct answer and why each distractor fails
- [ ] **Day 48 — 2027-01-29 (Fri) — 2–3 hrs**  
  Full-length mock exam 2 (timed); strict exam conditions
- [ ] **Day 49 — 2027-01-30 (Sat) — 3–4 hrs**  
  Mock 2 review: weak-area drills and SQL/privilege recall
- [ ] **Day 50 — 2027-01-31 (Sun) — 3–4 hrs**  
  Rapid-fire Domain 3: access-control and cost-governance decision tree
- [ ] **Day 51 — 2027-02-01 (Mon) — 2–3 hrs**  
  Rapid-fire Domain 2: functions, vectors, RAG and Analyst scenarios
- [ ] **Day 52 — 2027-02-02 (Tue) — 2–3 hrs**  
  Rapid-fire Domain 1 + 4: architecture and document-processing scenarios
- [ ] **Day 53 — 2027-02-03 (Wed) — 2–3 hrs**  
  Final consolidated review: status/lifecycle traps, quotas, privileges, usage views
- [ ] **Day 54 — 2027-02-04 (Thu) — 2–3 hrs**  
  Light final pass: error log, memory aids, exam logistics; stop heavy study
- [ ] **Day 55 — 2027-02-05 (Fri) — 2–3 hrs**  
  Exam readiness checkpoint: mixed-domain 30-minute rapid recall and final weak-point triage

## Domain-level completion checklist

### Domain 1.0 — Snowflake for Gen AI Overview (18%)
- [ ] Map Cortex platform components and choose among AI Functions, Cortex Search, Analyst, Agents, Snowflake Intelligence, and interfaces.
- [ ] Explain prompting, context windows, embeddings, multi-index Search, access requirements, Semantic Views, VQR, custom instructions.
- [ ] Explain cross-region inference and CORTEX_ENABLED_CROSS_REGION considerations; validate current behavior in docs.
- [ ] Explain REST APIs, MCP, Cortex Code, Cortex Knowledge Extensions, Model Registry, and Snowpark Container Services at exam depth.

### Domain 2.0 — Snowflake Gen AI Functions (38%)
- [ ] Select and apply general, task-specific, helper, and vector functions; verify exact signatures and argument types.
- [ ] Explain model selection trade-offs: latency, accuracy, capability, context, cost, and provisioned throughput.
- [ ] Design RAG pipelines: document normalization, chunking, embeddings, retrieval, reranking, and grounding.
- [ ] Design Cortex Analyst workflows with Semantic Views, Verified Query Repository, custom instructions, and evaluations.
- [ ] Build multi-turn interfaces and understand REST/Streamlit application privilege requirements.
- [ ] Explain Snowpark Container Services and Model Registry model deployment/invocation lifecycle.

### Domain 3.0 — Snowflake Gen AI Governance (29%)
- [ ] Control model access with model-level RBAC/application roles; understand legacy CORTEX_MODELS_ALLOWLIST behavior and lifecycle.
- [ ] Distinguish account-level USE AI FUNCTIONS / per-function grants from SNOWFLAKE database roles.
- [ ] Grant/revoke feature-specific privileges for Cortex Analyst, Search, Agents, embeddings, and Snowflake Intelligence.
- [ ] Explain REST API authentication and how caller identity, active role, secondary roles, object USAGE, and warehouse USAGE affect authorization.
- [ ] Evaluate cross-region inference, sensitive-data handling, AI_REDACT, guardrails, hallucination and bias controls.
- [ ] Identify cost components for Agents, Search, Analyst, AI Functions, and SPCS; distinguish token/AI service charges from warehouse and compute-pool costs.
- [ ] Use the correct Account Usage history views, understand their coverage/latency/retention/deprecation caveats, and avoid double counting.
- [ ] Use object tags/cost attribution, quotas/budgets where supported, and explain enforcement/monitoring trade-offs.
- [ ] Distinguish native Snowflake observability from custom-app TruLens instrumentation; explain traces, events, evaluations, metrics, and comparisons.

### Domain 4.0 — Snowflake Document Processing (15%)
- [ ] Use AI_PARSE_DOCUMENT OCR and LAYOUT modes; explain page splitting/page limits and output structure.
- [ ] Use AI_EXTRACT with appropriate response formats and prompt design.
- [ ] Prepare/upload staged documents and use supported file URL patterns and privileges.
- [ ] Orchestrate document workflows with Streams and Tasks; troubleshoot errors and optimize cost.
- [ ] Explain Arctic-Extract fine-tuning at the level required by the current guide/docs.

## Daily evidence / score log
| Date | Session | Quiz score | Scenario defended? | Weak objective / follow-up |
|---|---|---:|---|---|
| 2026-12-13 | Day 01 |  |  |  |
| 2026-12-14 | Day 02 |  |  |  |
| 2026-12-15 | Day 03 |  |  |  |
| 2026-12-16 | Day 04 |  |  |  |
| 2026-12-17 | Day 05 |  |  |  |
| 2026-12-18 | Day 06 |  |  |  |
| 2026-12-19 | Day 07 |  |  |  |
| 2026-12-20 | Day 08 |  |  |  |
| 2026-12-21 | Day 09 |  |  |  |
| 2026-12-22 | Day 10 |  |  |  |
| 2026-12-23 | Day 11 |  |  |  |
| 2026-12-24 | Day 12 |  |  |  |
| 2026-12-25 | Day 13 |  |  |  |
| 2026-12-26 | Day 14 |  |  |  |
| 2026-12-27 | Day 15 |  |  |  |
| 2026-12-28 | Day 16 |  |  |  |
| 2026-12-29 | Day 17 |  |  |  |
| 2026-12-30 | Day 18 |  |  |  |
| 2026-12-31 | Day 19 |  |  |  |
| 2027-01-01 | Day 20 |  |  |  |
| 2027-01-02 | Day 21 |  |  |  |
| 2027-01-03 | Day 22 |  |  |  |
| 2027-01-04 | Day 23 |  |  |  |
| 2027-01-05 | Day 24 |  |  |  |
| 2027-01-06 | Day 25 |  |  |  |
| 2027-01-07 | Day 26 |  |  |  |
| 2027-01-08 | Day 27 |  |  |  |
| 2027-01-09 | Day 28 |  |  |  |
| 2027-01-10 | Day 29 |  |  |  |
| 2027-01-11 | Day 30 |  |  |  |
| 2027-01-12 | Day 31 |  |  |  |
| 2027-01-13 | Day 32 |  |  |  |
| 2027-01-14 | Day 33 |  |  |  |
| 2027-01-15 | Day 34 |  |  |  |
| 2027-01-16 | Day 35 |  |  |  |
| 2027-01-17 | Day 36 |  |  |  |
| 2027-01-18 | Day 37 |  |  |  |
| 2027-01-19 | Day 38 |  |  |  |
| 2027-01-20 | Day 39 |  |  |  |
| 2027-01-21 | Day 40 |  |  |  |
| 2027-01-22 | Day 41 |  |  |  |
| 2027-01-23 | Day 42 |  |  |  |
| 2027-01-24 | Day 43 |  |  |  |
| 2027-01-25 | Day 44 |  |  |  |
| 2027-01-26 | Day 45 |  |  |  |
| 2027-01-27 | Day 46 |  |  |  |
| 2027-01-28 | Day 47 |  |  |  |
| 2027-01-29 | Day 48 |  |  |  |
| 2027-01-30 | Day 49 |  |  |  |
| 2027-01-31 | Day 50 |  |  |  |
| 2027-02-01 | Day 51 |  |  |  |
| 2027-02-02 | Day 52 |  |  |  |
| 2027-02-03 | Day 53 |  |  |  |
| 2027-02-04 | Day 54 |  |  |  |
| 2027-02-05 | Day 55 |  |  |  |

## High-priority official Snowflake references
- [Governance and availability](https://docs.snowflake.com/en/user-guide/snowflake-cortex/governance-and-availability)
- [Model access control](https://docs.snowflake.com/en/user-guide/snowflake-cortex/governance-and-availability/model-access-control)
- [Cortex AI Functions privileges and model access](https://docs.snowflake.com/en/user-guide/snowflake-cortex/aisql-privileges-and-access)
- [Cortex Agents access control and authentication](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-setup)
- [AI cost management and governance](https://docs.snowflake.com/en/user-guide/snowflake-cortex/governance-and-availability/ai-cost-management-and-governance)
- [AI Observability](https://docs.snowflake.com/en/user-guide/snowflake-cortex/ai-observability)
- [Cortex Search costs](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-search/cortex-search-costs)
- [Cortex Analyst](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst)
- [Cortex AI SQL](https://docs.snowflake.com/en/user-guide/snowflake-cortex/aisql)
- [AI_PARSE_DOCUMENT](https://docs.snowflake.com/en/sql-reference/functions/ai_parse_document)
- [AI_EXTRACT](https://docs.snowflake.com/en/sql-reference/functions/ai_extract)
- [Streams](https://docs.snowflake.com/en/user-guide/streams-intro)
- [Tasks](https://docs.snowflake.com/en/user-guide/tasks-intro)

## Version and source-control notes
- Official uploaded study guide is dated **30 April 2026** and is the basis for the exam objectives and weights in this tracker.
- The companion URL pack includes current documentation links and a supplementary third-party GES-C02 change-analysis article. Use the official Snowflake guide/docs ahead of the article.
- **Lifecycle trap:** the guide lists the account-level model allowlist parameter under Domain 3. Current Snowflake docs describe model-level RBAC as the recommended mechanism and identify CORTEX_MODELS_ALLOWLIST as legacy/deprecated. Learn the exam-guide term, but use current RBAC behavior when designing a new production control.
- **Usage-view trap:** do not assume every view listed in the guide remains the preferred current source. Confirm current view names, coverage windows, deprecation dates, and double-counting notes in the live cost-governance documentation.
- No leaked exam questions or dumps are used. Practice questions in the daily modules are original scenario-based questions.

## Exam-day checklist — 6 Feb 2027
- [ ] Confirm exam appointment, identification, environment, and check-in requirements.
- [ ] Review only the error log and high-value memory aids.
- [ ] Read each scenario for the actual constraint: least privilege, region, latency, privacy, cost, evaluation, or operational ownership.
- [ ] Eliminate answers that grant broader access, conflate usage telemetry with traces, or rely on deprecated controls without acknowledging migration.

---
*Tracker generated 13 December 2026. Re-validate Snowflake feature status and documentation before the exam.*