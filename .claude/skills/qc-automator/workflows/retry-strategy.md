# Workflow: Retry Strategy

This document defines the recovery, repair, and escalation procedures followed by `qc-automator` when a sub-skill fails or produces invalid output.

---

## Error Classification & Recovery Actions

| Error Type | Detection Condition | Remediation Step | Max Retries |
|---|---|---|:---:|
| **Missing Dependency** | Input file required by sub-skill is missing or placeholder. | Look up sitemap or context for fallback data. If not found, ask user to place the file and pause. | 1 |
| **Output Template Mismatch** | Generated file is missing required headings or metadata. | Run the sub-skill again with the instruction to strictly follow the specific template path. | 2 |
| **Format Conversion Failure** | Markdown to Excel script fails. | Re-run `md_to_xlsx.py` manually via bash command. Check python dependencies if it fails again. | 1 |
| **Below Quality Threshold** | UC readiness score < 70% or critical errors found in validation. | Log the issues to `question-backlog.md`, stop execution of downstream steps, and report blockers to the user. | 0 (requires manual intervention) |
| **AI Interruption** | AI execution cuts off or times out. | Resume from the last saved workflow checkpoint. | 3 |

---

## Escalation Policy

1. **Self-Correction Attempt:** If the error is a format or template issue, the orchestrator will automatically query the sub-skill again, attaching the previous invalid output and highlighting what needs to be fixed.
2. **User Escalation:** If the error persists after the maximum retries, or if the failure is classified as **Requires Manual Intervention**, the orchestrator will:
   * Stop all execution.
   * Highlight the specific line/file causing the error.
   * Provide a list of suggested fixes (e.g., "Hãy sửa file UC ở dòng 20", "Vui lòng nhập đường dẫn hợp lệ vào registry").
   * Wait for user input.
