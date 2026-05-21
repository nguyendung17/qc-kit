# Template: Execution Plan

This is the standard format `qc-automator` uses to present the execution plan to the user before running a multi-step chain.

---

```markdown
# 📋 Kế hoạch điều phối (Execution Plan)

* **Yêu cầu gốc:** "[Nội dung yêu cầu của user]"
* **Mục tiêu xác định:** [Ví dụ: Thiết kế test case cho Use Case UC-101]

---

## 🛠️ Quy trình thực hiện (Workflow Sequence)

Dưới đây là các bước tôi sẽ tự động gọi và điều phối:

| Bước | Skill gọi | File đầu vào | File đầu ra (dự kiến) | Vai trò / Nhiệm vụ |
|---|---|---|---|---|
| **Step 1** | `qc-uc-read` | `docs/BA/UC-101/` | `docs/QC/uc-read/UC-101/` | Audit Use Case, đánh giá điểm sẵn sàng và tìm lỗ hổng yêu cầu. |
| **Step 2** | `qc-func-scenario-design` | Review report (Step 1) | `docs/QC/scenarios/UC-101/` | Thiết kế kịch bản kiểm thử (happy, negative, edge cases). |
| **Step 3** | `qc-func-tc-design` | Scenario (Step 2) | `docs/QC/testcases/UC-101/` | Tự động sinh test case chi tiết và kết xuất Excel (.xlsx). |
| **Step 4** | `qc-dashboard-sync` | Sitemap & artifacts | `docs/qc-lead/qc-dashboard.md` | Cập nhật dashboard tiến độ. |

---

## 🔍 Kiểm tra điều kiện đầu vào (Pre-execution Checklist)

* [ ] **Tài liệu Use Case nguồn:** Đã sẵn sàng tại `docs/BA/UC-101/` [Có / Không]
* [ ] **Quy tắc viết test case:** Đã nạp `testcase-instruction-rules.md` [Có / Không]
* [ ] **Project Context:** Đã có `project-context-master.md` [Có / Không]

---

## 💡 Đề xuất hành động (Suggested Action)

> **[Hành động đề xuất]:** Bạn có đồng ý chạy toàn bộ quy trình này không? (Trả lời **yes** để bắt đầu hoặc **no** để hủy bỏ).
```
