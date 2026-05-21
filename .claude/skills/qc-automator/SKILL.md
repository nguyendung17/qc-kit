---
name: qc-automator
description: Intelligent orchestrator and manager for the QC-Kit. Decides which skills to run, loads selective context, executes multi-step chains, validates outputs, and manages recovery strategies. Use when the user request is complex, involves multiple steps, or doesn't map directly to a single known command, or when automated coordination of other skills is needed.
---

# QC Automator Skill

## Purpose

The `qc-automator` is the meta-skill of the QC-Kit. Instead of performing a specific QC task directly (like writing test cases or reviewing a UC), it coordinates, schedules, routes, and validates the work of the other "worker" skills.

It acts as an "operating system" for the QC knowledge agent, providing:
1. **Orchestration & Chaining:** Coordinating multi-skill workflows (e.g., automatically running `qc-context-master` -> `qc-site-map` -> `qc-dashboard-sync`).
2. **Context Management:** Selective loading of references and guidelines to prevent context explosion and token bloat.
3. **Execution Policy Enforcement:** Standardizing quality gates, naming conventions, and validation policies.
4. **Resiliency:** Handling edge cases, failures, and retry loops when sub-skills fail or produce incomplete output.

## Trigger Conditions

* Can be explicitly triggered by the user with `/qc-automator <task>` or `/qc-auto <task>`.
* Auto-triggers when the user inputs a natural language query that requires multiple skills or when the specific skill to invoke is ambiguous.
* Auto-triggers as the master scheduler when any other skill requests a fallback or chain execution that crosses boundaries.

## Inputs

| Input | Path / Logical Name | Purpose |
|---|---|---|
| Skill Index | `registry/skills-index.md` | Catalog of all available worker skills, triggers, and capabilities. |
| Routing Rules | `registry/routing-rules.md` | Rules mapping user keywords/intents to specific skills or chains. |
| Capability Map | `registry/capability-map.md` | Capabilities matrix for dynamic routing. |
| Path Registry | `.claude/config/path-registry.md` | Directory map for all artifacts. |
| Project Configuration | `docs/qc-lead/project-config.md` | General project metadata. |
| Project Context | `project-context-master.md` | Unified project context for routing decisions. |

## Outputs

| Output | Path / Location | Purpose |
|---|---|---|
| Execution Plan | Console / Chat Output | Summary of detected intent, chosen skills, loaded contexts, and proposed execution graph. |
| Orchestrated Outputs | Defined by sub-skills | The final artifacts (e.g., test cases, sitemaps, dashboards) created by the triggered skills. |
| Task Execution Report | Console / Chat Output | Final summary of execution results, quality gate outcomes, and next-step actions. |

## Execution Workflow

`qc-automator` performs execution in five phases:

```
User Request
   ↓
Phase 1: Parse & Route (Identify intent, resolve dependencies, generate Execution Plan)
   ↓
Phase 2: Load Context (Selectively load files according to Context Loading Policy)
   ↓
Phase 3: Execute Chain (Invoke skills sequentially or in parallel, handle handoffs)
   ↓
Phase 4: Validate Output (Run output validation, check quality gates)
   ↓
Phase 5: Report & Wrap-up (Present final results, suggest next steps)
```

### Phase 1 — Parse & Route
* Read user query and analyze intent.
* Match query against `registry/routing-rules.md` and `registry/capability-map.md`.
* Query `registry/skills-index.md` to see what skills are available and active.
* Generate an execution plan following `templates/execution-plan.md`. Show this plan to the user.

### Phase 2 — Context Loading
* Refer to `policies/context-loading.md` to load only the required metadata, guidelines, and reference templates.
* Avoid loading unrelated source documents or massive context files to keep token usage low and focus the AI agent's attention.

### Phase 3 — Execute Chain
* Call the selected skill(s) following `workflows/execute-chain.md`.
* Pass appropriate arguments and intermediate artifacts from one skill to the next (e.g., output of `qc-uc-read` to `qc-func-scenario-design`).
* If a sub-skill fails or returns a warning/not-ready verdict, apply `workflows/retry-strategy.md` and `policies/failover-rules.md`.

### Phase 4 — Validate Output
* Run quality checks defined in `policies/quality-gates.md` and `workflows/validate-output.md` on the generated files.
* Confirm that naming conventions (e.g., `naming-convention.md`), file paths, and structural templates are respected.

### Phase 5 — Report & Wrap-up
* Render the final execution status using `templates/task-report.md`.
* Outline what was created, any issues encountered, and the recommended next step for the QC team.

## Boundaries & Constraints
* `qc-automator` does not write code, test cases, or review requirements directly. It MUST delegate these tasks to the specialized worker skills.
* It must respect all restrictions and validation thresholds set in the individual skills (e.g., if a Use Case is not marked "Ready" in the review report, it must not force the test case generation skill to run unless override is explicitly requested by the user).
* It must not modify original configuration settings in `project-config.md` or `path-registry.md` without running `qc-project-onboarding` or getting explicit user consent.
