## Overview

* **Target Audience:** Experienced Snowflake Data Engineer
* **Experience Level:** Snowflake hands-on since 2021
* **Estimated Duration:** 4–5 weeks
* **Time Commitment:** 6–8 hours per week
* **Exam Focus:** Architecture decisions, trade-offs, performance, security

---

## Week 0 (Optional) – Exam Alignment & Core Refresh

**Estimated Time:** 2–3 hours

=== Objectives ===

* Align expectations with DEA-C02 exam structure
* Refresh SnowPro Core concepts at an advanced depth
* Identify early knowledge gaps

[Exam Details](https://learn.snowflake.com/en/certifications/snowpro-advanced-dataengineer-C02/?pdf_name=SnowProDataEngineerStudyGuide)

=== Activities ===

* Read DEA-C02 Exam Guide end-to-end
* Review Snowflake documentation:

  * Virtual warehouses and scaling
  * Query execution and profiling
  * Time Travel vs Fail-safe
* Take a short diagnostic practice test (20–30 questions)

=== Expected Outcome ===

* Clear understanding of exam emphasis
* Early identification of weak domains

---

## Week 1 – Data Movement & Ingestion

**Estimated Time:** 6–7 hours

=== Focus Areas ===

* COPY INTO vs Snowpipe vs Snowpipe Streaming
* Internal vs external stages
* Error handling and idempotency
* Load performance and cost trade-offs

=== Key Decision Questions ===

* When is Snowpipe not appropriate?
* How should late-arriving data be handled?
* How do retries impact duplicates and cost?

=== Recommended Activities ===

* Review Snowpipe and ingestion internals in Snowflake docs
* Practice scenario-based questions only (avoid memorization)

---

## Week 2 – Transformation, Streams & Tasks

**Estimated Time:** 6–8 hours

=== Focus Areas ===

* Streams (standard vs append-only)
* Stream consumption semantics
* Task scheduling, DAGs, and retries
* Snowpark vs SQL decision-making

=== Common Exam Traps ===

* Misunderstanding stream offsets
* Assuming task failures roll back upstream tasks
* Overusing Snowpark unnecessarily

=== Hands-On Practice ===

* Build a multi-task DAG with dependencies
* Implement incremental transformations using Streams
* Review TASK_HISTORY and stream metadata

---

## Week 3 – Performance Optimization

**Estimated Time:** 7–8 hours

=== Focus Areas ===

* Clustering keys and pruning behavior
* Automatic vs manual clustering
* Warehouse sizing and multi-cluster configuration
* Query Profile interpretation

=== Exam Emphasis ===

* Diagnosing slow queries
* Choosing the least disruptive optimization
* Improving performance without increasing cost

=== Required Reading ===

* Query Profile documentation
* Micro-partition pruning rules
* Result cache vs warehouse cache behavior

---

## Week 4 – Storage, Security & Governance

**Estimated Time:** 6–7 hours

=== Focus Areas ===

* Time Travel, Fail-safe, and cloning
* RBAC hierarchy and least privilege
* Masking policies vs secure views
* Row access policies and governance design

=== You Should Be Able to Explain ===

* When masking policies are preferable to secure views
* How cloning interacts with Time Travel
* How to design clean, scalable RBAC models

=== Activities ===

* Review Snowflake security architecture documentation
* Complete domain-specific practice questions

---

## Week 5 – Final Review & Exam Readiness

**Estimated Time:** 4–6 hours

=== Activities ===

* Take 2 full-length timed practice exams
* Review every incorrect answer:

  * Why the chosen answer was incorrect
  * Why the correct answer is optimal per Snowflake design

=== Readiness Criteria ===

* Consistent practice scores ≥ 75–80%
* Errors are conceptual, not factual

---

## Adjustment Guidelines

=== Accelerated 3-Week Plan ===

* Skip Week 0
* Combine Weeks 1 and 2
* Prioritize:

  * Streams and Tasks
  * Performance optimization
  * Security and governance

=== Extended 6-Week Plan ===

* Add hands-on labs to every week
* Split Performance and Security across two weeks

---

## Final Notes

* Prefer native Snowflake features
* Optimize for cost, simplicity, and governance
* Expect scenario-based questions, not syntax recall

---

If you want, I can next:

* Convert this into **Markdown or Confluence-ready markup**
* Add **direct links to Snowflake doc sections per week**
* Create a **wiki page for the cheat sheet + trick questions**

Tell me which format you plan to use.
