# Quality Gates

This document defines the quality gates and readiness criteria that must be satisfied before transitioning from one phase of the QC pipeline to the next.

---

## 1. Project Init to Site Map Gate
* **Requirements:**
  * `project-config.md` must have all mandatory fields configured (no placeholders like `docs/???` or `[Insert...]`).
  * `project-context-master.md` must be generated and contain the `Sources consolidated` table.
* **Orchestrator Action:** If these requirements are not met, block sitemap generation and report a configuration error.

## 2. Use Case to Scenario Design Gate
* **Requirements:**
  * The Use Case review report must be generated and have a verdict of **Ready** or **Conditionally Ready**.
  * The Use Case **Readiness Score** must be **>= 75%**.
  * The number of **High Severity Gaps** must be **0**.
* **Orchestrator Action:** 
  * If score is **< 75%** or has high-severity gaps, stop execution, move questions to `question-backlog.md`, and suggest the user get answers from BA before continuing.
  * If verdict is **Conditionally Ready** (score between 75% and 85% with only low/medium gaps), show a warning but allow the user to manually proceed to scenario design.

## 3. Scenario to Test Case Design Gate
* **Requirements:**
  * Scenarios must be defined for all major flows (Happy path, Negative flows, and Edge cases).
  * Priority (Critical, High, Medium, Low) must be assigned to each scenario.
  * Expected results must be clearly stated without TBDs or placeholders.
* **Orchestrator Action:** If scenarios are missing description or priorities, request the generator skill to re-run and fix the missing metadata.

## 4. Test Case to Excel Gate
* **Requirements:**
  * Test case Markdown file must contain test step descriptions, data, and expected results.
  * No syntax errors in Markdown tables.
* **Orchestrator Action:** If validation passes, execute the `md_to_xlsx.py` script. If the python script fails, flag the error for formatting correction.
