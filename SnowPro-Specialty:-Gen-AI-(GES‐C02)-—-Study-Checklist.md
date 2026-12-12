# SnowPro Specialty: Gen AI (GES-C02) — Study Checklist (v3)

**Status:** Restarted Dec 11, 2026 after a failed attempt (662/1000; pass 750).

**Target exam:** Tentatively first week of February 2027 (not booked).

**Availability:** 
* ~1 hr/day Dec 12–17
* 2–4 hrs/day Dec 18–Jan 3
* 2–3 hrs/weekday
* Jan 4–25 (to confirm).

**Source of truth:** SnowProGenAIStudyGuideC02.pdf (Last Updated April 30, 2026, four domains).

## Domains and weights (from the official guide)

| Domain | Weight |
|---|---|
| 1.0 Snowflake for Gen AI Overview | 18% |
| 2.0 Snowflake Gen AI Functions | 38% |
| 3.0 Snowflake Gen AI Governance | 29% |
| 4.0 Snowflake Document Processing | 15% |

## Verify before relying on these

- [x] Current guide in project (SnowProGenAIStudyGuideC02.pdf, April 30, 2026, four domains). Old three-domain guide removed.
- [ ] Confirm the account-level allowlist parameter name in the docs. The guide describes it without naming it; `CORTEX_MODELS_ALLOWLIST` comes from an older guide.
- [ ] Re-check every mock exam answer against the Snowflake docs before trusting it. Mock 3 cites Reddit-sourced tips, and the Day 1 quiz's owner's-rights claim is unverified.
- [ ] Confirm the exam format on the official page (55 questions, 85 min, 750/1000 pass per third-party sources).
- [ ] The guide lists legacy names (`COMPLETE`, `SUMMARIZE`, `SENTIMENT`) next to `AI_*` names. Study the `AI_*` names first and know each legacy equivalent.

## Missed objectives from the September score report (official wording)

Mark "Re-studied" when you've covered it, and "Re-tested" when you've got it right in a quiz.

| Objective | Official topic | Re-studied | Re-tested |
|---|---|---|---|
| 1.1 | Define Snowflake's Gen AI principles and features: Cortex Models and Functions, fine-tuning, Cortex Search (RAG and unstructured use cases), Cortex Analyst (text-to-SQL), Cortex Agents, Cortex Code (Snowsight and CLI), Copilot Inline, Snowflake Intelligence, AI Studio / SQL / REST interfaces, Model Registry and SPCS for your own models | [ ] | [ ] |
| 1.2 | Outline Gen AI capabilities: prompting, vector embeddings and context windows, Cortex Search (multi-index queries, access control, usage patterns), Cortex Analyst (Semantic Views, Autopilot, YAML spec, Verified Queries, Custom Instructions), Agents, Snowflake Intelligence, cross-region inference (`CORTEX_ENABLED_CROSS_REGION`), REST APIs, MCP, Cortex Code CLI, Cortex Knowledge Extensions | [ ] | [ ] |
| 2.1 | Apply AI functions: `AI_COMPLETE` and `COMPLETE`, structured outputs, task functions (`AI_CLASSIFY`, `AI_EXTRACT`, `AI_PARSE_DOCUMENT`, `AI_SENTIMENT`, `SUMMARIZE`, `AI_SUMMARIZE_AGG`, `AI_TRANSLATE`, `AI_EMBED`, `AI_FILTER`, `AI_AGG`, `AI_SIMILARITY`, `AI_TRANSCRIBE`, `AI_REDACT`), vector functions, helper functions (`AI_COUNT_TOKENS`, `TRY_COMPLETE`, `SPLIT_TEXT_*`, `TO_FILE`, `PROMPT`), choosing a model | [ ] | [ ] |
| 2.2 | Data analysis use cases: unstructured data (`AI_PARSE_DOCUMENT`, `AI_EXTRACT`, `AI_SIMILARITY`, `AI_COMPLETE`, Cortex Search chunking, embeddings, semantic reranking, multi-modal audio/image) and structured data (`AI_COMPLETE`, Cortex Analyst VQR, Search integration, Suggested Questions, `CUSTOM_INSTRUCTIONS`), plus performance (model choice, latency, accuracy, Provisioned Throughput) | [ ] | [ ] |
| 2.3 | Build or interact with chat interfaces: required privileges, invoking Cortex functions in Streamlit in Snowflake, multi-turn architecture, messages array for conversation history, Snowflake Intelligence | [ ] | [ ] |
| 2.5 | Run third-party models in Snowflake: Snowpark Container Services (environment setup, Docker images, spec files, compute pool, image repository) and Snowflake Model Registry (logging and calling the model) | [ ] | [ ] |
| 3.1 | Set up model access controls: restricting which models can be used, application roles, RBAC, the account-level allowlist parameter; data safety (cross-region inference, guardrails, `AI_REDACT`, reducing hallucinations and bias); REST API authentication methods | [ ] | [ ] |
| 3.2 | Grant and revoke RBAC and privileges: specific requirements for Cortex Analyst, Search, Agents, and Snowflake Intelligence; roles `CORTEX_USER`, `CORTEX_ANALYST_USER`, `CORTEX_AGENT_USER`, `CORTEX_EMBED_USER` | [ ] | [ ] |
| 3.3 | Manage, monitor, and optimize costs: Agent token limits, Search cost types (warehouse, `EMBED_TEXT`, serving, indexing), Analyst costs, AI function token minimization, SPCS compute pools, usage quotas, usage-history views, object tagging | [ ] | [ ] |
| 3.4 | Use AI observability: evaluation metrics, comparisons, tracing, logging, event tables; TruLens SDK | [ ] | [ ] |
| 4.4 | Troubleshoot and optimize document processing: extracting query errors and `GET_PRESIGNED_URL`, requirements and privileges, cost and best practices, fine-tuning `arctic-extract` models | [ ] | [ ] |

## Phase 1 · Dec 12–17 · Rebuild foundations (~1 hr/day)

- [x] **Sat 12/12:** Current guide in project. Missed objectives mapped to official wording (table above).
- [ ] **Sun 12/13:** Roles and privileges (3.2). Build a table: `USE AI FUNCTIONS`, `AI_FUNCTIONS_USER`, `CORTEX_USER`, `CORTEX_ANALYST_USER`, `CORTEX_AGENT_USER`, `CORTEX_EMBED_USER`, and what each one unlocks.
- [ ] **Mon 12/14:** Model access (3.1, access part). Account-level allowlist, per-function privileges, opting out. Work through the two questions you remembered (model A/B/C scenario; safe-response functions).
- [ ] **Tue 12/15:** Function picker, part 1 (2.1). `AI_COMPLETE`, `AI_CLASSIFY`, `AI_EXTRACT`, `AI_SUMMARIZE_AGG`, `AI_SENTIMENT`, `AI_TRANSLATE`, `SUMMARIZE`. Note which ones support guardrails.
- [ ] **Wed 12/16:** Function picker, part 2 (2.1). `AI_EMBED`, `AI_SIMILARITY`, `AI_FILTER`, `AI_AGG`, `AI_PARSE_DOCUMENT`, `AI_REDACT`, `AI_TRANSCRIBE`, `AI_COUNT_TOKENS`.
- [ ] **Thu 12/17:** 15-question gap check. Include the guide's five official sample questions as a warm-up. Re-queue weak objectives.

## Phase 2 · Dec 18–Jan 3 · Domains 2, 3, and remaining D1/D4 gaps (2–4 hrs/day)

- [ ] **Fri 12/18** (3 hrs): 2.1 · `AI_COMPLETE`, structured outputs, guardrails option, prompt objects, `TO_FILE`
- [ ] **Sat 12/19** (4 hrs): 2.1 · Task functions: `AI_CLASSIFY`, `AI_EXTRACT`, `AI_SENTIMENT`, `SUMMARIZE`, `AI_SUMMARIZE_AGG`, `AI_TRANSLATE`
- [ ] **Sun 12/20** (3 hrs): 2.1 · `AI_EMBED`, `AI_SIMILARITY`, `AI_FILTER`, `AI_AGG`, vector functions (inner product, L1/L2, cosine, truncate, normalize, sum/min/max/avg)
- [ ] **Mon 12/21** (2 hrs): 1.1 and 1.2 · Cortex Code (Snowsight and CLI), Copilot Inline, Snowflake Intelligence, Cortex Knowledge Extensions, MCP, REST APIs
- [ ] **Tue 12/22** (3 hrs): 2.2 · Cortex Search: multi-index queries, access control requirements, recursive markdown splitting, chunk sizing, embedding models, semantic reranking. Plus `AI_COUNT_TOKENS` and `TRY_COMPLETE`.
- [ ] **Wed 12/23** (2 hrs): 2.3 · Chat interfaces: required privileges, Streamlit in Snowflake, multi-turn architecture, messages array, Snowflake Intelligence
- [ ] **Thu 12/24** (2 hrs): 1.2 · Cortex Analyst: Semantic Views, Autopilot, YAML spec, Verified Queries, Custom Instructions. Compare with Search and Agents.
- [ ] **Fri 12/25** (optional, 1 hr): Holiday. Flashcard-style recall only.
- [ ] **Sat 12/26** (4 hrs): 3.1 · Model access and data safety: allowlist, application roles, cross-region inference, guardrails, `AI_REDACT`, hallucination and bias, REST authentication
- [ ] **Sun 12/27** (4 hrs): **Mock Exam 2**, timed 85 min. Then review every miss with its doc link.
- [ ] **Mon 12/28** (3 hrs): 3.2 · RBAC and privileges per feature: Analyst, Search, Agents, Snowflake Intelligence, and the four `CORTEX_*_USER` roles
- [ ] **Tue 12/29** (3 hrs): 3.3 · Costs: Agent token limits, Search cost types, token minimization for AI functions, usage-history views, object tagging. Run the usage queries in your trial account.
- [ ] **Wed 12/30** (3 hrs): 2.5 · SPCS and Model Registry: environment setup, Docker images, spec files, compute pool, image repository, logging and calling a model. Include SPCS compute costs.
- [ ] **Thu 12/31** (2 hrs): 3.4 · AI observability: evaluation metrics, comparisons, tracing, logging, event tables, TruLens SDK
- [ ] **Fri 1/1** (1 hr): Holiday. Review the distinctions sheet.
- [ ] **Sat 1/2** (3 hrs): 4.4 · Troubleshooting document processing: `GET_PRESIGNED_URL`, requirements and privileges, cost and best practices, `arctic-extract` fine-tuning. Refresh 4.1–4.3: `AI_PARSE_DOCUMENT` OCR and LAYOUT modes, `page_split` and `page_limit`, `AI_EXTRACT` response formats, Streams and Tasks.
- [ ] **Sun 1/3** (2 hrs): 15-question gap check. Update this checklist.

## Phase 3 · Jan 4–25 · Coverage and scenarios (2–3 hrs/weekday, to confirm)

- [ ] **Jan 4–8:** 2.4 (Cortex functions in data pipelines: SQL interface, extraction, enrichment, augmentation, transformation). Scenario drills on 2.2 structured vs unstructured.
- [ ] **Jan 9–12:** 1.1 and 1.2 scenario drills: which Snowflake capability fits a business requirement (Cortex Code, Intelligence, MCP, interfaces, BYO models).
- [ ] **Jan 13–16:** Objective drills across all 11 missed objectives. Prioritize anything that missed twice in quizzes.
- [ ] **Sat 1/17:** **Mock Exam 3**, timed 85 min. Then review every miss.
- [ ] **Jan 18–25:** Buffer on misses from Mock 3. Mixed scenario sets.

## Phase 4 · Jan 26–Feb 1 · Taper

- [ ] **Jan 26–28:** Finish the one-page distinctions sheet: `AI_COMPLETE` vs task functions; Cortex Search vs Analyst vs Agents; model access controls vs RBAC roles; SPCS vs Model Registry; `AI_EXTRACT` vs `AI_PARSE_DOCUMENT`.
- [ ] **Jan 29 (optional):** One final mock. Only if it fits the schedule.
- [ ] **Jan 30–Feb 1:** Light review only. No new material.
- [ ] **Book the exam** once Mock 3 is 80%+ with no repeated misses. Target: Feb 2–6.

## Official sample questions (guide pages 14–15)

Use these as warm-ups, not as the main practice set:
1. Credit consumption for AI services (metering history views).
2. Role of memory in a multi-turn chat with Cortex Analyst.
3. Structuring a workflow for invoices (fields) vs legal contracts (Markdown with tables).
4. Chatbot over PDFs (answer: Cortex Search).
5. Lesson plan generation (answer: `AI_COMPLETE`).

## Progress log

| Date | Activity | Score | Notes |
|---|---|---|---|
| 12/12 | Guide verified, missed objectives mapped | — | Old three-domain guide removed |
| | | | |

## Reference links (verified Dec 12, 2026)

- AI_COMPLETE: https://docs.snowflake.com/en/sql-reference/functions/ai_complete
- AI_COMPLETE single-string syntax and guardrails option: https://docs.snowflake.com/en/sql-reference/functions/ai_complete-single-string
- Cortex AI Functions overview: https://docs.snowflake.com/user-guide/snowflake-cortex/aisql
- Privileges and model access for AI Functions: https://docs.snowflake.com/user-guide/snowflake-cortex/aisql-privileges-and-access
- Cortex Analyst access control: https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst
- Cortex Agents access control: https://docs.snowflake.com/user-guide/snowflake-cortex/cortex-agents-setup
- Opt out of Snowflake AI features: https://docs.snowflake.com/en/user-guide/snowflake-cortex/opting-out
- Cortex Guard GA release note (Jul 24, 2024): https://docs.snowflake.com/en/release-notes/2024/other/2024-07-24-cortex-llm-updates
- USE AI FUNCTIONS privilege (Feb 20, 2026): https://docs.snowflake.com/En/release-notes/2026/other/2026-02-20-use-ai-functions-privilege
- AI_FUNCTIONS_USER role (Apr 2, 2026): https://docs.snowflake.com/release-notes/2026/other/2026-04-02-ai-functions-user-db-role
- Cortex AI guardrails: https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-ai-guardrails
- Official certification page: https://learn.snowflake.com/en/certifications/snowpro-GenAI-C02/

Guide resources without verified URLs yet (look up on docs.snowflake.com when each session starts): Control Model Access, Cortex LLM Allowlist, Snowflake Database Roles, AI_REDACT, AI Observability, Cortex Search costs, Arctic-Extract Fine-tuning, Parsing Documents (AI_PARSE_DOCUMENT), Model Registry Overview, Snowpark Container Services Overview.