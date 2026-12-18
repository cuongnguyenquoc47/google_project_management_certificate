# Project Schedule

> Tình huống hư cấu. Vai trò, ngân sách, thời gian và số liệu đều là giả định phục vụ học tập.

Tuần dự án theo ngày làm việc Thứ Hai–Thứ Sáu trong mô phỏng. B0 kết thúc 2027-02-26, B1 được duyệt qua CR-01 và kết thúc 2027-03-02. Chuỗi tích hợp → UAT → gate chi phối go-live. Release sau phiên giao dịch, có rollback về BI cũ nếu gate hoặc reconciliation fails.

| Milestone | B0 | B1 | Depends on | Owner |
| --- | --- | --- | --- | --- |
| GATE-01 / sign plan | 2027-01-08 | 2027-01-08 | Charter | Sponsor |
| Integration ready | 2027-02-12 | 2027-02-16 | Feed và access | Data Engineering |
| UAT and QA evidence | 2027-02-24 | 2027-02-26 | Integration | QA |
| GATE-02 / go-live | 2027-02-26 | 2027-03-02 | UAT, Ops, Cybersecurity | Sponsor |

[Phase Index](README.md) · [Reusable Template](../../07-templates/planning/project-schedule.md)
