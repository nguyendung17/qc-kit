# QC-Kit Skills Index

This document catalogues all active skills in the QC-Kit. `qc-automator` references this index to understand what capabilities are available, how they are triggered, and their dependencies.

---

## 1. Project Management & Onboarding

### `qc-project-onboarding`
* **Trigger Command:** `/qc-project-onboarding`
* **Objective:** Initialize or update the project config and path registry.
* **Input Artifacts:** 
  * `docs/qc-lead/project-config.md`
  * `.claude/config/path-registry.md`
* **Output Artifacts:** Updated configurations.
* **Capabilities:** Onboarding, Configuration, Environment Validation.
* **Dependencies:** None.
* **Auto-triggers Downstream:** `qc-context-master` (upon successful pre-flight check).

### `qc-context-master`
* **Trigger Command:** `/qc-context-master`
* **Objective:** Consolidate high-level project documents into a single context file.
* **Input Artifacts:**
  * `docs/qc-lead/high-level-files/`
  * `docs/qc-lead/project-config.md`
* **Output Artifacts:** `project-context-master.md`
* **Capabilities:** Context Generation, Document Consolidation, Knowledge Mapping.
* **Dependencies:** `qc-project-onboarding` (must be run first).
* **Auto-triggers Downstream:** `qc-site-map` (in Initialization mode).

### `qc-site-map`
* **Trigger Command:** `/qc-site-map`
* **Objective:** Parse sitemap and create screen-to-UC mapping.
* **Input Artifacts:** `project-context-master.md`
* **Output Artifacts:** `qc-site-map.md`
* **Capabilities:** System Mapping, Architecture Diagramming, User Flow Mapping.
* **Dependencies:** `qc-context-master`.
* **Auto-triggers Downstream:** `qc-dashboard-sync` (in Initialization mode).

### `qc-dashboard-sync`
* **Trigger Command:** `/qc-dashboard-sync`
* **Objective:** Keep the project tracking dashboard synchronized with artifacts.
* **Input Artifacts:** `qc-site-map.md`, UC folders in `docs/BA/` and output folders.
* **Output Artifacts:** `qc-dashboard.md`
* **Capabilities:** Tracking, Progress Dashboard, Synchronization.
* **Dependencies:** `qc-site-map`.
* **Auto-triggers Downstream:** None.

---

## 2. Requirement Engineering & Design

### `qc-uc-read`
* **Trigger Command:** `/qc-uc-read` or `review uc <UC-ID>`
* **Objective:** Read and audit a specific Use Case specification. Find gaps and log questions.
* **Input Artifacts:**
  * `docs/BA/<UC-ID>/` (Use Case description)
  * `project-context-master.md`
* **Output Artifacts:**
  * UC audit report (`docs/QC/uc-read/<UC-ID>/`)
  * `question-backlog.md` (updated with BA questions)
* **Capabilities:** Requirement Audit, Gap Analysis, Question backlogging.
* **Dependencies:** `qc-context-master`.
* **Auto-triggers Downstream:** None.

### `qc-func-scenario-design`
* **Trigger Command:** `/qc-func-scenario-design` or `design test scenarios cho <UC-ID>`
* **Objective:** Design test scenarios from a reviewed Use Case.
* **Input Artifacts:**
  * UC audit report (must be Ready or Conditionally Ready)
  * `docs/BA/<UC-ID>/`
* **Output Artifacts:** Scenario Markdown file (`docs/QC/scenarios/<UC-ID>/`)
* **Capabilities:** Scenario Design, Test Analysis, Risk Identification.
* **Dependencies:** `qc-uc-read`.
* **Auto-triggers Downstream:** None.

### `qc-func-tc-design`
* **Trigger Command:** `/qc-func-tc-design` or `generate test cases cho <UC-ID>`
* **Objective:** Translate test scenarios into detailed step-by-step test cases and export to Excel.
* **Input Artifacts:**
  * Scenario Markdown file
  * `testcase-instruction-rules.md`
* **Output Artifacts:**
  * Test case Markdown file (`docs/QC/testcases/<UC-ID>/`)
  * Excel Sheet (`docs/QC/testcases/<UC-ID>/<UC-ID>_Testcases.xlsx`)
* **Capabilities:** Test Case Generation, Step-by-Step Writing, Excel Conversion.
* **Dependencies:** `qc-func-scenario-design`.
* **Auto-triggers Downstream:** None.

---

## 3. Utilities & Support

### `qc-qna`
* **Trigger Command:** `/qc-qna <question>`
* **Objective:** Answer queries about system specifications, rules, or architecture based on loaded context.
* **Input Artifacts:** `project-context-master.md`, `project-config.md`.
* **Capabilities:** Q&A, Spec Lookup, Search.

### `qc-get-work-log`
* **Trigger Command:** `/qc-get-work-log`
* **Objective:** Get or view the current working log of the AI agent.
* **Input Artifacts:** `docs/qc-lead/agent-work-log.md`.
* **Capabilities:** Logging, Progress tracking.
