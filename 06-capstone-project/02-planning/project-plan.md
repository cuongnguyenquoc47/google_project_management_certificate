# Project Plan

> Tình huống hư cấu. Vai trò, ngân sách, thời gian và số liệu đều là giả định phục vụ học tập.

Mốc B0 bắt đầu 2027-01-04, go-live 2027-02-26. GATE-01 xác nhận charter và plan. GATE-02 kiểm tra QA, business acceptance và operational readiness. PM cập nhật forecast hằng tuần, Sponsor duyệt rebaseline qua Change Control. WBS dưới đây bao phủ pilot; AI chỉ dùng dataset được duyệt, chỉ đọc, có audit và người dùng phải xác minh kết luận trước khi dùng.

| WBS ID | Work package | Owner | Evidence |
| --- | --- | --- | --- |
| 1.1 | Discovery và report catalog | BA | Scope và report inventory |
| 1.2 | Ingestion, quality và reconciliation | Data Engineering | Contract tests và QA-02 |
| 1.3 | SSO, RBAC và dashboard/custom reports | Development | Access matrix và UAT |
| 1.4 | AI-assisted analysis pilot | Development + Cybersecurity | Allowed dataset checklist, human review |
| 1.5 | Release readiness và handover | IT Operations | OPS-01 và rollback rehearsal |

[Phase Index](README.md) · [Reusable Template](../../07-templates/planning/project-management-plan.md)
