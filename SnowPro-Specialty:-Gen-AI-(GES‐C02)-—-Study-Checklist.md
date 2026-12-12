# SnowPro Specialty: Gen AI (GES-C02) — Study Checklist (v3)

**Target exam:** Tentatively first week of February 2027 (not booked).
**Availability:** ~1 hr/day Dec 12–17 · 2–4 hrs/day Dec 18–Jan 3 · 2–3 hrs/weekday Jan 4–25 (to confirm).

## Domains and weights (per GES-C02 structure in my notes; verify against the official guide)

| Domain | Weight |
|---|---|
| 1.0 Snowflake for Gen AI Overview | 18% |
| 2.0 Snowflake Gen AI Functions | 38% |
| 3.0 Snowflake Gen AI Governance | 29% |
| 4.0 Snowflake Document Processing | 15% |

## Before we start: verify these

- [ ] Download the current GES-C02 study guide from the official certification page. The guide in the project is dated April 3, 2026 and lists three domains at 30/44/26%, which doesn't match the four-domain structure above.
- [ ] Re-check every mock exam answer against the Snowflake docs before trusting it. Mock 3 cites Reddit-sourced tips, and the Day 1 quiz's owner's-rights claim is unverified.
- [ ] Confirm the exam format on the official page (55 questions, 85 min, 750/1000 pass per third-party sources).

## Missed objectives from the September score report

Mark "Re-studied" when you've covered it, and "Re-tested" when you've got it right in a quiz.

| Objective | Topic (from study guide) | Re-studied | Re-tested |
|---|---|---|---|
| 1.1 | Domain 1 objective (paste wording from score report) | [ ] | [ ] |
| 1.2 | Domain 1 objective (paste wording from score report) | [ ] | [ ] |
| 2.1 | Gen AI and LLM functions | [ ] | [ ] |
| 2.2 | Data analysis use cases: fully managed LLMs, RAG, text-to-SQL | [ ] | [ ] |
| 2.3 | Chat interfaces: privileges, Streamlit, multi-turn | [ ] | [ ] |
| 2.5 | Domain 2 objective (paste wording from score report) | [ ] | [ ] |
| 3.1 | Model access controls, `CORTEX_MODELS_ALLOWLIST`, REST auth | [ ] | [ ] |
| 3.2 | Guardrails (Cortex Guard), hallucination and bias, error conditions | [ ] | [ ] |
| 3.3 | Cost monitoring and usage-history views | [ ] | [ ] |
| 3.4 | AI observability: evaluation, tracing, logging, event tables, TruLens | [ ] | [ ] |
| 4.4 | Domain 4 objective (paste wording from score report) | [ ] | [ ] |

## Phase 1 · Dec 12–17 · Rebuild foundations (~1 hr/day)

- [ ] **Sat 12/12:** Get the current official guide. Paste the full score report. Map each missed objective to the official wording.
- [ ] **Sun 12/13:** Access control, part 1. Build a role table covering `USE AI FUNCTIONS`, `AI_FUNCTIONS_USER`, `CORTEX_USER`, and the feature-specific roles.
- [ ] **Mon 12/14:** Access control, part 2. Model allowlist, per-function privileges, and opting out.
- [ ] **Tue 12/15:** Function picker, part 1. `AI_COMPLETE`, `AI_CLASSIFY`, `AI_EXTRACT`, `AI_SUMMARIZE_AGG`, `AI_SENTIMENT`, `AI_TRANSLATE`.
- [ ] **Wed 12/16:** Function picker, part 2. `AI_EMBED`, `AI_SIMILARITY`, `AI_FILTER`, `AI_AGG`, `AI_PARSE_DOCUMENT`, `AI_REDACT`, `AI_TRANSCRIBE`, `AI_COUNT_TOKENS`.
- [ ] **Thu 12/17:** 15-question scenario gap check. Re-queue weak objectives.

## Phase 2 · Dec 18–Jan 3 · Domains 2 and 3 (2–4 hrs/day)

- [ ] **Fri 12/18** (3 hrs): D2 · `AI_COMPLETE`, structured output, guardrails option, prompt objects, `TO_FILE`
- [ ] **Sat 12/19** (4 hrs): D2 · Task functions: `AI_CLASSIFY`, `AI_EXTRACT`, `AI_SENTIMENT`, `SUMMARIZE`
- [ ] **Sun 12/20** (3 hrs): D2 · `AI_EMBED`, vector functions, `AI_SIMILARITY`, `AI_AGG`
- [ ] **Mon 12/21** (2 hrs): D1 · Cortex Analyst, Semantic Views, Agents, Snowflake Intelligence, MCP
- [ ] **Tue 12/22** (3 hrs): D2 · Cortex Search, RAG chunking (`SPLIT_TEXT_*`), `AI_COUNT_TOKENS`, `TRY_COMPLETE`
- [ ] **Wed 12/23** (2 hrs): D2 · Chat interfaces (2.3): Streamlit, multi-turn architecture
- [ ] **Thu 12/24** (2 hrs): Mixed D1/D2 quiz (lighter day)
- [ ] **Fri 12/25** (optional, 1 hr): Holiday. Flashcard-style recall only.
- [ ] **Sat 12/26** (4 hrs): D3 · Model access (3.1), allowlist, REST auth, data safety
- [ ] **Sun 12/27** (4 hrs): **Mock Exam 2**, timed 85 min. Then review every miss with its doc link.
- [ ] **Mon 12/28** (3 hrs): D3 · Cost monitoring (3.3): usage-history views, token cost, Snowpark Container Services compute costs. Run the queries in your trial account.
- [ ] **Tue 12/29** (3 hrs): D3 · Guardrails (3.2): Cortex Guard, hallucination and bias, PII handling
- [ ] **Wed 12/30** (3 hrs): D4 · `AI_PARSE_DOCUMENT` (OCR vs LAYOUT), `page_split`, `AI_EXTRACT` on documents, file limits
- [ ] **Thu 12/31** (2 hrs): D4 · Troubleshooting, `GET_PRESIGNED_URL`, Streams and Tasks pipelines, `arctic-extract` fine-tuning
- [ ] **Fri 1/1** (1 hr): Holiday. Review the distinctions sheet.
- [ ] **Sat 1/2** (3 hrs): D3 · AI observability (3.4): evaluation, tracing, event tables, TruLens
- [ ] **Sun 1/3** (2 hrs): 15-question gap check. Update this checklist.

## Phase 3 · Jan 4–25 · Coverage and scenarios (2–3 hrs/weekday, to confirm)

- [ ] **Jan 4–8:** D1 interfaces: Model Registry, Snowpark Container Services. Re-study 1.1 and 1.2.
- [ ] **Jan 9–12:** D2 · 2.5 and the remaining weak objectives. Objective drills.
- [ ] **Jan 13–16:** D4 scenario drills. Document-processing troubleshooting sets.
- [ ] **Sat 1/17:** **Mock Exam 3**, timed 85 min. Then review every miss.
- [ ] **Jan 18–25:** Buffer on misses from Mock 3. Mixed scenario sets.

## Phase 4 · Jan 26–Feb 1 · Taper

- [ ] **Jan 26–28:** Finish the one-page distinctions sheet (AI_COMPLETE vs task functions; Cortex Search vs Analyst vs Agents; model access vs roles).
- [ ] **Jan 29 (optional):** One final mock. Only if it fits the schedule.
- [ ] **Jan 30–Feb 1:** Light review only. No new material.
- [ ] **Book the exam** once Mock 3 is 80%+ with no repeated misses. Target: Feb 2–6.

## Progress log

| Date | Activity | Score | Notes |
|---|---|---|---|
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
