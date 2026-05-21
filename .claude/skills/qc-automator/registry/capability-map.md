# Capability Map

This matrix maps each skill in the QC-Kit to its core capabilities, actions, and artifact types. `qc-automator` uses this mapping to quickly resolve which skill can handle a specific user request.

| Skill Name | Onboard / Config | Audit / Review | Design Scenarios | Generate Test Cases | Track / Dashboard | Lookup / Support |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| `qc-project-onboarding` | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `qc-context-master` | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |
| `qc-site-map` | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| `qc-dashboard-sync` | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| `qc-uc-read` | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `qc-func-scenario-design` | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| `qc-func-tc-design` | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |
| `qc-qna` | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| `qc-get-work-log` | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |

---

## Capabilities Definition

* **Onboard / Config:** Handles project initialization, setting environment configurations, folder paths, and credentials registry.
* **Audit / Review:** Performs static testing and auditing of requirements, use cases, and design specifications. Identifies gaps, omissions, and inconsistencies.
* **Design Scenarios:** Identifies test scope and creates high-level test scenarios based on flows, requirements, and edge cases.
* **Generate Test Cases:** Produces low-level test cases (steps, preconditions, data, expected results) and formats them into deliverable files (Excel `.xlsx` / Markdown `.md`).
* **Track / Dashboard:** Summarizes progress, tracks completion statuses of artifacts, and maps requirements to system coverage.
* **Lookup / Support:** General system utility functions including Q&A, querying specifications, and activity log retrievals.
