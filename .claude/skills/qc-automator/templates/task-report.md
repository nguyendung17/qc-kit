# Template: Task Report

This is the standard format `qc-automator` uses to present the execution report to the user upon completing a multi-step workflow.

---

```markdown
# 🏁 Báo cáo kết quả điều phối (Execution Report)

* **Trạng thái:** [Thành công / Thất bại / Hoàn thành một phần]
* **Thời gian thực hiện:** [Thời gian]

---

## 📊 Chi tiết các bước thực hiện

| Bước | Skill | Trạng thái | Artifact sinh ra | Kết quả Quality Gate | Ghi chú |
|---|---|:---:|---|---|---|
| **1** | `qc-uc-read` | ✅ | `docs/QC/uc-read/UC-101/` | Ready (85%) | Tìm thấy 2 gap nhẹ |
| **2** | `qc-func-scenario-design` | ✅ | `docs/QC/scenarios/UC-101/` | Pass | Thiết kế 12 kịch bản |
| **3** | `qc-func-tc-design` | ✅ | `docs/QC/testcases/UC-101/` | Pass | Sinh 35 test cases (Excel) |
| **4** | `qc-dashboard-sync` | ✅ | `docs/qc-lead/qc-dashboard.md` | Pass | Đã cập nhật trạng thái UC |

---

## 📂 Danh sách các Artifacts mới tạo/cập nhật

* 📑 **Báo cáo audit UC:** [UC-101_audit_report.md](file:///path/to/report.md)
* 📜 **Kịch bản test:** [UC-101_scenarios.md](file:///path/to/scenarios.md)
* 📊 **File Excel Test Case:** [UC-101_Testcases.xlsx](file:///path/to/testcases.xlsx)

---

## ⚠️ Gaps & Câu hỏi tồn đọng (Nếu có)

> **[Gap / Câu hỏi]:** Đã tự động cập nhật 2 câu hỏi chưa làm rõ về nghiệp vụ vào backlog:
> * *Q1:* [Nội dung câu hỏi 1] (Đã ghi vào [question-backlog.md](file:///path/to/backlog.md))

---

## 📋 Đề xuất bước tiếp theo (Next Action)

1. [ ] **QC Lead:** Review lại file Excel test case vừa sinh ra tại thư mục `docs/QC/testcases/UC-101/`.
2. [ ] **BA Team:** Trả lời các câu hỏi trong backlog tại `question-backlog.md`.
```
