# Workflow: Route Task

This workflow outlines the step-by-step procedure the `qc-automator` follows to analyze, plan, and route a user request.

---

## Steps

### Step 1 — Request Parse & Intent Analysis
1. Analyze the user's natural language input or command.
2. Search for keyword triggers as defined in `registry/routing-rules.md`.
3. If specific identifiers (like a Use Case ID, e.g., `UC-101`) are present, extract them.
4. If the intent is unclear, proceed to **Ambiguity Resolution** in Step 3.

### Step 2 — Configuration & State Inspection
1. Read `.claude/config/path-registry.md` to ensure all key folders are mapped.
2. Read `docs/qc-lead/project-config.md` to get project information.
3. Check the existence of:
   * `project-context-master.md`
   * `qc-site-map.md`
   * `qc-dashboard.md`
4. If config files are missing, force route to **Project Setup Chain** (`qc-project-onboarding`).

### Step 3 — Mapping and Ambiguity Resolution
1. Cross-reference the parsed intent against the `capability-map.md` and `routing-rules.md`.
2. Check if a single-skill or multi-skill chain is requested.
3. **If multiple matches exist:** rank by relevance. If confidence is below 80%, ask the user:
   ```text
   Tôi nhận thấy yêu cầu của bạn có thể khớp với:
   1. [Skill A / Workflow A] — Mô tả ngắn
   2. [Skill B / Workflow B] — Mô tả ngắn
   
   Bạn muốn tôi chạy luồng nào? Vui lòng chọn 1 hoặc 2.
   ```

### Step 4 — Execution Plan Generation
1. Formulate the sequence of skills to invoke.
2. Map the required inputs and expected outputs for each skill in the sequence.
3. Check if all precondition inputs for the first skill in the chain exist on disk.
4. Render the proposed plan using the `templates/execution-plan.md` format.

### Step 5 — Verification & Handover
1. Present the execution plan to the user in chat.
2. If the plan involves destructive changes (overwriting files) or is part of a complex multi-agent chain, prompt the user for approval.
3. Once approved (or automatically if it's a simple lookup/read command), transition to `workflows/execute-chain.md`.
