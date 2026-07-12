# SnowPro Specialty: Gen AI (GES-C02) — Study Checklist
**Exam date: Thursday, August 27*

Domains & weightings per the GES-C02 study guide (last updated Apr 30, 2026):
- Domain 1.0 — Snowflake for Gen AI Overview: **18%**
- Domain 2.0 — Snowflake Gen AI Functions: **38%**
- Domain 3.0 — Snowflake Gen AI Governance: **29%**
- Domain 4.0 — Snowflake Document Processing: **15%** *(new standalone domain — was folded into Domain 1 under GES-C01)*

**What's genuinely new vs. the old GES-C01 guide:** Cortex Code (Snowsight UI + CLI), Snowflake Copilot Inline, Snowflake Intelligence, Semantic Views + Semantic Views Autopilot, Model Context Protocol (MCP), Cortex Knowledge Extensions (CKE), Provisioned Throughput, the whole `AI_*` function family (`AI_COMPLETE`, `AI_CLASSIFY`, `AI_EXTRACT`, `AI_PARSE_DOCUMENT`, `AI_SENTIMENT`, `AI_SUMMARIZE_AGG`, `AI_TRANSLATE`, `AI_EMBED`, `AI_FILTER`, `AI_AGG`, `AI_SIMILARITY`, `AI_TRANSCRIBE`, `AI_REDACT`), new vector functions (`VECTOR_TRUNCATE`, `VECTOR_NORMALIZE`, `VECTOR_SUM`, `VECTOR_MIN`, `VECTOR_MAX`, `VECTOR_AVG`), new helper functions (`SPLIT_TEXT_MARKDOWN_HEADER`, `TO_FILE`, `PROMPT`), Multi-modal Analytics (audio/image), new governance roles (`CORTEX_USER`, `CORTEX_ANALYST_USER`, `CORTEX_AGENT_USER`, `CORTEX_EMBED_USER`), new usage-history views, and Document Processing as its own domain (OCR/LAYOUT modes, `arctic-extract` fine-tuning).

---

## Week 1 · Jul 10–15 — Domain 1.0: Overview (Days 1–6 of 6)
`0/6`

- [x] **Day 1 - 7/11/26: (redo):** Cortex ecosystem map refresh — Cortex Models & Functions, Cortex Fine-tuning, Cortex Search, Cortex Analyst, Cortex Agents (note the renamed function family, `AI_COMPLETE` etc.)
- [ ] **Day 2:** New Domain 1 additions — Snowflake Cortex Code (Snowsight UI + CLI), Snowflake Copilot Inline, Snowflake Intelligence
- [ ] **Day 3:** Interfaces — AI Studio, SQL, REST API; bringing your own models — Snowflake Model Registry, Snowpark Container Services
- [ ] **Day 4:** Gen AI capabilities — Prompting, Cortex AI functions (vector-embedding, context windows), Cortex Search (multi-index queries, access control requirements, different ways to use Cortex Search)
- [ ] **Day 5:** Cortex Analyst deep-dive — Semantic Views, Semantic Views Autopilot, YAML spec for Semantic Views, Verified Query, Custom Instructions; Cortex Agents; Snowflake Intelligence
- [ ] **Day 6: Checkpoint** — Cross-region inference (`CORTEX_ENABLED_CROSS_REGION`), REST APIs, Model Context Protocol (MCP), Cortex Code CLI commands, Cortex Knowledge Extensions (CKE); Domain 1.0 mixed review quiz

## Week 2–3 · Jul 16–28 — Domain 2.0: Gen AI Functions (Days 7–13 of 13)
`0/13`

- [ ] **Day 7:** `AI_COMPLETE` + Complete Structured Outputs — run both in a worksheet
- [ ] **Day 8:** Task-specific functions round 1 — `AI_CLASSIFY`, `AI_EXTRACT`, `AI_SENTIMENT`
- [ ] **Day 9:** Task-specific functions round 2 — `SUMMARIZE`, `AI_SUMMARIZE_AGG`, `AI_TRANSLATE`
- [ ] **Day 10:** Task-specific functions round 3 — `AI_EMBED`, `AI_FILTER`, `AI_AGG`
- [ ] **Day 11:** Task-specific functions round 4 (new) — `AI_SIMILARITY`, `AI_TRANSCRIBE`, `AI_REDACT`
- [ ] **Day 12: Checkpoint** — mixed quiz across all Cortex AI functions covered so far
- [ ] **Day 13:** Vector functions full set — inner product, L1/L2 distance, cosine similarity, plus new ones: `VECTOR_TRUNCATE`, `VECTOR_NORMALIZE`, `VECTOR_SUM`, `VECTOR_MIN`, `VECTOR_MAX`, `VECTOR_AVG`

## Week 3–4 · Jul 29–Aug 7 *(spills from Domain 2 into Domain 3)*
`0/8`

- [ ] **Day 14:** Helper functions — `AI_COUNT_TOKENS`, `TRY_COMPLETE`, `SPLIT_TEXT_RECURSIVE_CHARACTER`, `SPLIT_TEXT_MARKDOWN_HEADER`, `TO_FILE`, `PROMPT`; choosing a model (capability/latency/cost/accuracy/Provisioned Throughput)
- [ ] **Day 15:** Unstructured data analysis — `AI_PARSE_DOCUMENT`, `AI_EXTRACT`, `AI_SIMILARITY`, `AI_COMPLETE`; Cortex Search (recursive split text markdown, chunk sizing, embedding models, semantic reranking)
- [ ] **Day 16:** Multi-modal Analytics (audio & image processing); structured data — `AI_COMPLETE`, Cortex Analyst VQR, integration with Cortex Search, Suggested Questions, `CUSTOM_INSTRUCTIONS`
- [ ] **Day 17:** Performance considerations — choosing a model, latency, accuracy (fine-tuning, reducing hallucinations), model capability, Provisioned Throughput; build one full RAG pipeline end to end
- [ ] **Day 18:** Build chat interfaces — environment setup, required privileges, invoking Cortex functions in Streamlit in Snowflake
- [ ] **Day 19:** Chat interfaces continued — multi-turn architecture, messages array parameter, Snowflake Intelligence (hands-on: small chat app)
- [ ] **Day 20: Checkpoint** — Cortex functions in data pipelines (SQL interface, data extraction/enrichment/augmentation/transformation)
- [ ] **Day 21:** Third-party models — Snowpark Container Services (env setup, Docker images, spec files, compute pool, image repository) + Model Registry (logging + calling a model); **Domain 2.0 mixed review quiz**

## Week 5 · Jul 29–Aug 7 — Domain 3.0: Governance (Days 22–31 of 10)
`0/10`

- [ ] **Day 22:** Model access controls — application roles, RBAC, account-level allowlist parameter
- [ ] **Day 23:** Data safety & security — cross-region inference, guardrails, sensitive data management (`AI_REDACT`), reducing hallucinations/bias
- [ ] **Day 24:** REST API authentication methods; practice permission-trap scenario questions
- [ ] **Day 25:** RBAC & privileges — specific requirements for Analyst/Search/Agents/Snowflake Intelligence; roles: `CORTEX_USER`, `CORTEX_ANALYST_USER`, `CORTEX_AGENT_USER`, `CORTEX_EMBED_USER`
- [ ] **Day 26: Checkpoint** — mixed quiz on access controls & RBAC
- [ ] **Day 27:** Cost monitoring — Cortex Agents (token usage limits), Cortex Search cost types (warehouse, `EMBED_TEXT`, serving, indexing), Cortex Analyst
- [ ] **Day 28:** Cortex AI function costs — minimizing tokens, token cost implications; tracking Snowpark Container Services costs (compute pools)
- [ ] **Day 29:** Usage tracking views — `CORTEX_ANALYST_USAGE_HISTORY`, `CORTEX_AISQL_USAGE_HISTORY`, `CORTEX_SEARCH_DAILY_USAGE_HISTORY`, `CORTEX_REST_API_USAGE_HISTORY`, `CORTEX_PROVISIONED_THROUGHPUT_USAGE_HISTORY`, `METERING_DAILY_HISTORY`, `METERING_HISTORY`, object tagging (hands-on: query these views)
- [ ] **Day 30:** AI observability — evaluation metrics, comparisons, tracing, logging, event tables, TruLens SDK
- [ ] **Day 31: Checkpoint** — Domain 3.0 mixed review quiz + permission-trap scenario practice

## Week 6 · Aug 8–12 — Domain 4.0: Document Processing (Days 32–36 of 5) — NEW DOMAIN
`0/5`

- [ ] **Day 32:** Document parsing functions — `AI_PARSE_DOCUMENT` (OCR mode, LAYOUT mode, `page_split`, `page_limit`)
- [ ] **Day 33:** `AI_EXTRACT` — response format, prompt engineering for extraction
- [ ] **Day 34:** Prepare & manage documents — upload requirements, formats, size limits; implementing extracting workflows
- [ ] **Day 35:** Automated document processing pipelines — orchestration with Streams and Tasks
- [ ] **Day 36: Checkpoint** — troubleshooting/optimizing (extracting query errors, `GET_PRESIGNED_URL`, requirements & privileges, cost/best practices), fine-tuning `arctic-extract` models; Domain 4.0 mixed review quiz

## Week 7 · Aug 13 — Full Cross-Domain Review
`0/1`

- [ ] **Day 37 (Aug 13):** Mixed review across all 4 domains — explain the full current Cortex/Gen AI product landscape from memory, including everything new since GES-C01

## Weeks 7–8 · Aug 14–26 — Mocks, Review, Taper
`0/13`

- [ ] **Day 38 (Aug 14):** Mock Exam 1 — full length
- [ ] **Day 39 (Aug 15):** Review every missed question — doc link + trap to avoid for each
- [ ] **Day 40–41 (Aug 16–17):** Buffer — deep-dive weak topics from Mock 1
- [ ] **Day 42 (Aug 18):** Mock Exam 2
- [ ] **Day 43 (Aug 19):** Review Mock 2 misses
- [ ] **Day 44–47 (Aug 20–23):** Buffer — deep-dive weak topics from Mock 2
- [ ] **Day 48 (Aug 24):** Mock Exam 3 — aim for 85%+
- [ ] **Day 49 (Aug 25):** Review Mock 3 misses + skim full miss-log from all 3 mocks
- [ ] **Day 50 (Aug 26):** Light review only, no new material

## Exam Day
**Thursday, August 27 — 10:15 AM**
