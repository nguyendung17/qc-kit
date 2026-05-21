# Conventions

This document specifies the formatting standards, naming conventions, and output localization preferences enforced by `qc-automator` across all sub-skills.

---

## 1. Naming Conventions

* **Use Case Folder / File:** `docs/BA/<UC-ID>/` (e.g. `docs/BA/UC-101/`)
* **Review Report:** `docs/QC/uc-read/<UC-ID>/<UC-ID>_audit_report.md`
* **Scenarios Markdown:** `docs/QC/scenarios/<UC-ID>/<UC-ID>_scenarios.md`
* **Test Cases Markdown:** `docs/QC/testcases/<UC-ID>/<UC-ID>_testcases.md`
* **Test Cases Excel:** `docs/QC/testcases/<UC-ID>/<UC-ID>_Testcases.xlsx`
* **Backlog File:** `docs/qc-lead/question-backlog.md`
* **Dashboard File:** `docs/qc-lead/qc-dashboard.md`

## 2. Formatting & Output Standards

* **Language:**
  * User-facing terminal responses and final reports MUST be in **Vietnamese** by default.
  * Internal SKILL.md files and configurations MUST be in **English**.
  * Generated test cases MUST follow the language specified in `testcase-instruction-rules.md`.
* **Markdown Standard:**
  * Must use GitHub Flavored Markdown (GFM) for tables, code blocks, and check-lists.
  * All code snippets, configurations, and file names mentioned in report outputs must be formatted as markdown links when possible, or backticks otherwise.
* **Excel Standard:**
  * Must contain columns: `Test Case ID`, `Title`, `Preconditions`, `Steps`, `Expected Result`, `Test Data`, `Priority`.
  * Grid lines must be visible. Column widths must be auto-adjusted to avoid text clipping.
