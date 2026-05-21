# Routing Rules

This document specifies the routing policy used by `qc-automator` to map user queries to specific skills or multi-step execution chains.

---

## 1. Single-Skill Routing Rules

When a user request matches specific keywords and triggers, route it to the corresponding single skill:

| Intent Keywords | Detected Action / Target | Triggered Skill |
|---|---|---|
| "onboarding", "bắt đầu dự án", "cấu hình dự án", "setup project", "onboard" | Setup project configurations and parameters | `qc-project-onboarding` |
| "context", "tổng hợp dự án", "tri thức dự án", "consolidate", "brief", "prd" | Aggregate project documents | `qc-context-master` |
| "sitemap", "bản đồ", "screen list", "flow", "màn hình", "luồng" | Draw screen map and UC mapping | `qc-site-map` |
| "dashboard", "tiến độ", "progress", "sync", "trạng thái", "status" | Update project progress | `qc-dashboard-sync` |
| "review uc", "đọc uc", "audit uc", "kiểm tra uc", "check uc", "lỗi uc", "review" | Analyze a specific Use Case file | `qc-uc-read` |
| "scenario", "kịch bản", "test scenario", "thiết kế kịch bản", "design scenario" | Create test scenarios for a UC | `qc-func-scenario-design` |
| "testcase", "test case", "viết testcase", "sinh testcase", "xuất excel", "tc" | Write step-by-step cases and export | `qc-func-tc-design` |
| "hỏi", "qna", "specs là gì", "nghiệp vụ", "luật", "rule" | Search specifications and rules | `qc-qna` |
| "log", "nhật ký", "worklog", "tiến trình", "agent-work-log" | Read agent activity logs | `qc-get-work-log` |

---

## 2. Multi-Step Chain Routing Rules

When the user requests an end-to-end task, chain multiple skills sequentially. The orchestrator will handle the execution and passing of intermediate states.

### Chain A: Project Setup Chain
* **User Trigger Phrases:** "setup dự án từ đầu", "onboard dự án mới", "bắt đầu dự án từ A đến Z", "init project".
* **Execution Sequence:**
  1. `qc-project-onboarding` (interview user and write config).
  2. `qc-context-master` (build context from high-level-files).
  3. `qc-site-map` (draw sitemap).
  4. `qc-dashboard-sync` (initialize progress dashboard).

### Chain B: UC Review to Test Design Chain
* **User Trigger Phrases:** "làm test case cho UC-XXX", "viết test từ đầu cho UC-XXX", "xử lý UC-XXX", "run pipeline cho UC-XXX".
* **Execution Sequence:**
  1. `qc-uc-read` (audit Use Case and check readiness score).
  2. If verdict is **Ready** or **Conditionally Ready** -> run `qc-func-scenario-design` (generate scenarios).
  3. If scenarios generated -> run `qc-func-tc-design` (generate test cases and Excel export).
  4. `qc-dashboard-sync` (update dashboard with new statuses).

### Chain C: Update Project Context Chain
* **User Trigger Phrases:** "cập nhật tài liệu dự án", "update context", "update spec chung".
* **Execution Sequence:**
  1. `qc-context-master` (run version preflight and update context file).
  2. If changes are written -> run `qc-site-map` (regenerate sitemap).
  3. Run `qc-dashboard-sync` (update tracking dashboard).

---

## 3. Ambiguity Resolution Policy

If a request contains mixed keywords or is highly ambiguous:
1. **Analyze available files:** Check if a project context master exists. If not, prioritize the **Project Setup Chain**.
2. **Read dashboard state:** If the request is just "làm việc tiếp theo", check `qc-dashboard.md` to find the first UC that is not completed and suggest running the **UC Review to Test Design Chain** for that UC.
3. **Ask for Clarification:** Present the top 2 matching options and ask the user to confirm.
