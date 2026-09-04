# SnowPro Specialty: Gen AI (GES-C02) — Study Checklist (v4)
**Exam date: Friday, September 18** *(confirmed reschedule from Aug 27)*
 
Domains & weightings per the GES-C02 study guide:
- Domain 1.0 — Snowflake for Gen AI Overview: **18%**
- Domain 2.0 — Snowflake Gen AI Functions: **38%**
- Domain 3.0 — Snowflake Gen AI Governance: **29%**
- Domain 4.0 — Snowflake Document Processing: **15%**
**Pace:** ~1 hr on weekdays, ~3 hrs on each weekend day.
 
**Note on Domain 2.0:** the `AI_*` function family (task-specific functions) is compressed into a single quiz day since this is already a strength — no need for individual deep-dive days per function.
 
---
 
## Domain 1.0: Overview
`6/6`
 
- [x] **Day 1 (redo):** Cortex ecosystem map refresh — Cortex Models & Functions, Cortex Fine-tuning, Cortex Search, Cortex Analyst, Cortex Agents (`AI_*` renaming)
- [x] **Day 2:** New Domain 1 additions — Cortex Code (Snowsight UI + CLI), Snowflake Copilot Inline, Snowflake Intelligence
- [x] **Tue Aug 25 — Day 3:** Interfaces — AI Studio, SQL, REST API; bringing your own models — Snowflake Model Registry, Snowpark Container Services
- [x] **Wed Aug 26 — Day 4:** Gen AI capabilities — prompting, Cortex AI functions (vector-embedding, context windows), Cortex Search deep-dive (multi-index queries, access control, use cases)
- [x] **Thu Aug 27 — Day 5:** Cortex Analyst deep-dive — Semantic Views, Semantic Views Autopilot, YAML spec, Verified Query, Custom Instructions; Cortex Agents; Snowflake Intelligence
- [x] **Fri Aug 28 — Day 6 (Checkpoint):** Cross-region inference, REST APIs, Model Context Protocol (MCP), Cortex Code CLI commands, Cortex Knowledge Extensions (CKE); **Domain 1.0 mixed review quiz**
## Domain 2.0: Gen AI Functions
`0/8`
 
- [x] **Sat Aug 29 (3h):** **`AI_*` Functions comprehensive quiz** (compressed — strength area) — covers `AI_COMPLETE`, Structured Outputs, `AI_CLASSIFY`, `AI_EXTRACT`, `AI_SENTIMENT`, `AI_SUMMARIZE_AGG`, `AI_TRANSLATE`, `AI_EMBED`, `AI_FILTER`, `AI_AGG`, `AI_SIMILARITY`, `AI_TRANSCRIBE`, `AI_REDACT`, vector functions
- [x] **Sat Aug 29 (3h):** Helper functions (`AI_COUNT_TOKENS`, `TRY_COMPLETE`, `SPLIT_TEXT_RECURSIVE_CHARACTER`, `SPLIT_TEXT_MARKDOWN_HEADER`, `TO_FILE`, `PROMPT`); choosing a model (capability/latency/cost/accuracy/Provisioned Throughput) + Unstructured data analysis (`AI_PARSE_DOCUMENT`, `AI_EXTRACT`, `AI_SIMILARITY`) + Multimodal & structured data (Cortex Analyst VQR, Cortex Search integration, Suggested Questions, `CUSTOM_INSTRUCTIONS`)
- [x] **Sun Aug 30 (3h):** Performance considerations (latency, accuracy, Provisioned Throughput) — build one full RAG pipeline end to end + Build chat interfaces (environment setup, privileges, invoking Cortex functions in Streamlit)
- [x] **Sun Aug 30 (3h):** Chat interfaces continued — multi-turn architecture, messages array parameter, Snowflake Intelligence (hands-on chat app)
- [ ] **Mon Aug 31:** Checkpoint — Cortex functions in data pipelines (SQL interface, extraction/enrichment/augmentation/transformation)
- [ ] **Tue Sep 1:** Third-party models — Snowpark Container Services (env setup, Docker images, spec files, compute pool, image repository) + Model Registry (logging + calling a model)
- [ ] **Tue Sep 1:** **Domain 2.0 mixed review quiz**
## Domain 3.0: Governance
`0/9`
 
- [ ] **Wed Sep 2:** Model access controls — application roles, RBAC, account-level allowlist parameter
- [ ] **Thu Sep 3:** Data safety & security — cross-region inference, guardrails, sensitive data management (`AI_REDACT`), reducing hallucinations/bias
- [ ] **Fri Sep 4:** REST API authentication methods; practice permission-trap scenario questions
- [ ] **Sat Sep 5 (3h):** RBAC & privileges — specific requirements for Analyst/Search/Agents/Snowflake Intelligence; roles: `CORTEX_USER`, `CORTEX_ANALYST_USER`, `CORTEX_AGENT_USER`, `CORTEX_EMBED_USER`
- [ ] **Sat Sep 5 (3h):** Checkpoint — mixed quiz on access controls & RBAC
- [ ] **Sat Sep 5 (3h):** Cost monitoring — Cortex Agents (token usage limits), Cortex Search cost types (warehouse, `EMBED_TEXT`, serving, indexing), Cortex Analyst
- [ ] **Sun Sep 6 (3h):** Cortex AI function costs — minimizing tokens, token cost implications; tracking Snowpark Container Services costs (compute pools)
- [ ] **Sun Sep 6 (3h):** Usage tracking views — `CORTEX_ANALYST_USAGE_HISTORY`, `CORTEX_AISQL_USAGE_HISTORY`, `CORTEX_SEARCH_DAILY_USAGE_HISTORY`, `CORTEX_REST_API_USAGE_HISTORY`, `CORTEX_PROVISIONED_THROUGHPUT_USAGE_HISTORY`, `METERING_DAILY_HISTORY`, `METERING_HISTORY`, object tagging (hands-on)
- [ ] **Sun Sep 6 (3h):** AI observability (evaluation metrics, comparisons, tracing, logging, event tables, TruLens SDK) + **Domain 3.0 mixed review quiz + permission-trap practice**
## Domain 4.0: Document Processing (NEW DOMAIN)
`0/5`
 
- [ ] **Mon Sep 7:** Document parsing functions — `AI_PARSE_DOCUMENT` (OCR mode, LAYOUT mode, `page_split`, `page_limit`)
- [ ] **Tue Sep 8:** `AI_EXTRACT` — response format, prompt engineering for extraction
- [ ] **Wed Sep 9:** Prepare & manage documents — upload requirements, formats, size limits; implementing extraction workflows
- [ ] **Thu Sep 10:** Automated document processing pipelines — orchestration with Streams and Tasks
- [ ] **Fri Sep 11 (Checkpoint):** Troubleshooting/optimizing (extraction query errors, `GET_PRESIGNED_URL`, requirements & privileges, cost/best practices), fine-tuning `arctic-extract` models; **Domain 4.0 mixed review quiz**
## Cross-Domain Review, Mocks, Taper
`0/7`
 
- [ ] **Sat Sep 12 (3h):** Full cross-domain review — explain the full current Cortex/Gen AI product landscape from memory, including everything new since GES-C01
- [ ] **Sat Sep 12 (3h):** **Mock Exam 1** — full length
- [ ] **Sun Sep 13 (3h):** Review every Mock 1 missed question — doc link + trap to avoid for each
- [ ] **Sun Sep 13 (3h):** **Mock Exam 2**
- [ ] **Mon Sep 14:** Review Mock 2 misses; build a combined miss-log across both mocks
- [ ] **Tue Sep 15:** Buffer — deep-dive weak topics flagged by the miss-log
- [ ] **Wed Sep 16:** **Mock Exam 3** — condensed, timed drill on weak areas + mixed review, aim for 85%+
- [ ] **Thu Sep 17:** Light review only, no new material
## Exam Day
**Friday, September 18 — confirm your scheduled time**