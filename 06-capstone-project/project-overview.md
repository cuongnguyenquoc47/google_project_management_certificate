# Enterprise Data Portal

> Tình huống hư cấu. Vai trò, ngân sách, thời gian và số liệu đều là giả định phục vụ học tập.

## Business Context

Công ty chứng khoán giả lập dùng BI legacy và bảng tính rời rạc. Portal pilot tập trung 12 business reports cho 30 analyst. Tích hợp data platform, SSO, authorization và RBAC. Cung cấp dashboard, custom reports và AI-assisted analysis chỉ đọc dữ liệu đã duyệt. Nhóm đánh giá data lineage, truy vết access, compliance theo các policy giả lập, support và rollback trước go-live.

## Scope Boundaries

Pilot thay workflow BI của nhóm được chọn. Order entry, thay data warehouse, AI tự động giao dịch và triển khai toàn công ty nằm ngoài phạm vi. Giữ BI làm fallback cho đến quyết định retire riêng.

## Success and Governance

Sponsor kiểm soát scope, gate và trần 1,2 tỷ VND. Go-live B0 2027-02-26, B1 2027-03-02 sau CR-01. Business Owner đo adoption ≥80% và median prep time ≤45 phút tại D+30. QA, Cybersecurity và Operations chuẩn bị evidence trước go-live. [Stakeholder Register](01-initiation/stakeholder-register.md)

## Project Timeline

```mermaid
timeline
    title Enterprise Data Portal pilot
    2027-01 : Charter and plan approved
    2027-02 : Integration and UAT : CR-01 approved
    2027-03 : Go-live and handover : Hypercare closure
    2027-04 : D plus 30 benefits review
```

## Evidence Chain

- [OBJ-01 to OBJ-03](01-initiation/project-charter.md)
- [WBS and controls](02-planning/project-plan.md)
- [CR-01](03-execution/change-request.md)
- [QA-02](04-monitoring-and-control/quality-assessment.md)
- [GATE-02](04-monitoring-and-control/stage-gate-review.md)
- [ACPT-01](05-closure/project-acceptance.md)
- [D+30 outcomes](06-lessons-learned/post-implementation-review.md)

[Capstone Index](README.md)
