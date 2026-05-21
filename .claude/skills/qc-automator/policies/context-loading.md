# Context Loading Policy

This document defines the rules for selective loading of project files and rules to prevent context window explosion and optimize accuracy.

---

## Selective Context Loading Rules

To avoid confusion and preserve model focus, do not load all files in the project. Load files based on the active task:

| Sub-Skill / Task | Context Files to Load | Excluded Files |
|---|---|---|
| **Onboarding & Setup** | `project-config.md`, `path-registry.md` | `project-context-master.md`, Use Cases, Scenarios |
| **Project Context Master** | `docs/qc-lead/high-level-files/*`, `requirement-common-files/*`, `project-config.md` | Use Cases, Scenarios, Test Cases |
| **Site Map & Dashboard Sync**| `project-context-master.md`, `docs/BA/` (file list only) | Full Use Case contents, Test Cases |
| **Use Case Review** | `project-context-master.md`, specific Use Case file `docs/BA/<UC-ID>/`, `global-rules.md` | Other Use Cases, Scenarios, Test Cases |
| **Scenario Design** | `project-context-master.md`, specific UC Review Report, `docs/BA/<UC-ID>/` | Unrelated Use Cases, Test Cases |
| **Test Case Generation** | Specific Scenario file, `testcase-instruction-rules.md`, `Testcase-refer-*` | Unrelated Use Cases, Sitemap, Dashboard |
| **Q&A Support** | `project-context-master.md`, `project-config.md` | Full Test Case files |

---

## Token & Context Size Limits

1. **Do not read directories recursively** unless looking for file names or checking existence.
2. **Limit file sizes:** When referencing long documents, extract only the relevant headers or section ranges (using specific line ranges) rather than loading the whole file.
3. **Reset Context:** After completing a step in a multi-step chain, clear the workspace context of the completed step's specific inputs before loading the next step's inputs.
