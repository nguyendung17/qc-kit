# Workflow: Validate Output

This workflow defines the quality checks and validations `qc-automator` performs after invoking sub-skills.

---

## Steps

### Step 1 — Check File Existence & Path Registry Alignment
1. Resolve the target path for each expected output artifact using `.claude/config/path-registry.md`.
2. Check if the files have been written successfully to the local disk.
3. If files are missing, raise a `Missing Output` error and route to `workflows/retry-strategy.md`.

### Step 2 — Structure & Template Validation
1. Read the generated markdown or config file.
2. Verify that all required sections from the standard template are present.
   * *Example:* For Use Case review report, ensure the sections `Verdict`, `Ready Score`, `Gap list`, and `Q&A Backlog` exist.
   * *Example:* For Test cases, verify that the `Steps` and `Expected Results` columns are filled.
3. For Excel files (`.xlsx`), ensure that the sheet is valid and not empty.

### Step 3 — Naming Convention Compliance
1. Check the file name against the rules defined in `rules/naming-convention.md`.
2. Ensure the ID format match (e.g., `UC-XXX`, `TC-XXX`, `SC-XXX`).
3. If naming is non-compliant, automatically rename the file or prompt the user for correction.

### Step 4 — Quality Gate Check
1. Read the readiness/quality scores within the generated report.
2. Apply the rules in `policies/quality-gates.md`.
3. If the score is below the threshold and is a blocker, mark the task as **Halted / Requires Manual Intervention** and report it to the user.

### Step 5 — Finalize Execution Status
1. Update the dashboard via `qc-dashboard-sync` to lock in the new states.
2. Prepare the task summary following `templates/task-report.md`.
