# Delivery Backlog

> Tình huống hư cấu. Vai trò, ngân sách, thời gian và số liệu đều là giả định phục vụ học tập.

Product Goal: analyst pilot có thể chuẩn bị báo cáo nhanh hơn trên portal, trong phạm vi dữ liệu được cấp. Sprint Goal mẫu: analyst dùng SSO để mở report đầu tiên đúng quyền. DoD pilot gồm code review, test luồng chính và negative access, cập nhật evidence. QA ghi test ID theo item.

| Item | Outcome | Acceptance | Dependency |
| --- | --- | --- | --- |
| PB-01 | SSO và RBAC | 20/20 negative access tests tại gate | Identity provider |
| PB-02 | Dashboard chuẩn | 20 trường trọng yếu khớp nguồn chuẩn | Feed đã xác minh |
| PB-03 | Custom reports | Filter, preview và export trong quyền hiện có | PB-01, PB-02 |
| PB-04 | AI-assisted analysis | Chỉ đọc dataset được duyệt, ghi audit, có human review | PB-01, Cybersecurity |
| PB-05 | Bàn giao | Runbook, alert và rollback rehearsal | PB-01 đến PB-04 |

[Phase Index](README.md) · [Reusable Template](../../07-templates/agile/product-backlog.md)
