# Gantt Chart

## Instructions

Đổi mốc ngày và ID trong bảng lẫn biểu đồ. Giữ dependency nhất quán.

## Document Control

**Project** `[Tên dự án]` · **Owner** `[Vai trò]` · **As of** `[YYYY-MM-DD]` · **Version** `[vX.Y]`

```mermaid
gantt
    title Example Project Schedule
    dateFormat YYYY-MM-DD
    section Delivery
    Build prototype :build, 2027-01-04, 10d
    Validate prototype :verify, after build, 5d
```

## Working Template

| Task ID | Activity | Start or predecessor | Duration | Owner |
| --- | --- | --- | --- | --- |
| [Task ID] | [Activity] | [Start or predecessor] | [Duration] | [Owner] |

## Worked Example

> Tình huống hư cấu. Vai trò, ngân sách, thời gian và số liệu đều là giả định phục vụ học tập.

| Task ID | Activity | Start or predecessor | Duration | Owner |
| --- | --- | --- | --- | --- |
| build | Build prototype | 2027-01-04 | 10d | Dev Lead |

## Review

**Reviewer / Approver** `[Vai trò]` · **Decision / Next action** `[Kết quả và hạn]` · **Evidence** `[Link]`

[Category Index](README.md)
