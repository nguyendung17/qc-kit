# Failover Rules

This document specifies the fallback policies and procedures to follow when paths cannot be resolved, tools are unavailable, or execution errors occur.

---

## 1. Directory Path Failover
* **Symptom:** A path specified in `path-registry.md` does not exist or cannot be written to.
* **Fallback Procedure:**
  1. Attempt to create the directory using standard shell commands (e.g., `mkdir -p`).
  2. If permission is denied, fallback to creating a temporary directory under `docs/QC/temp/` and warn the user.
  3. Log the issue in the worklog and ask the user to adjust permissions or path mappings after execution completes.

## 2. Dependency Missing / Tool Failure
* **Symptom:** A sub-skill is missing or throws an executable execution error (e.g., python environment missing for Excel converter).
* **Fallback Procedure:**
  1. If `md_to_xlsx.py` fails due to Python dependencies (e.g., missing `pandas` or `openpyxl`), fallback to providing only the Markdown (`.md`) version of the test cases.
  2. Output a warning to the user with the command to install the missing python dependencies:
     ```bash
     pip install pandas openpyxl
     ```
  3. Do not halt the entire pipeline; finish writing the Markdown test cases and mark the task status as `Succeeded (MD only)`.

## 3. Version Divergence / Conflict
* **Symptom:** The file on disk has modifications that are newer than the state tracked in the orchestrator.
* **Fallback Procedure:**
  1. Do not overwrite without user verification.
  2. Create a backup of the local file on disk (e.g., `<filename>_backup_YYYYMMDD_HHMMSS`) before writing the new version.
  3. Log the backup creation in the final report.
