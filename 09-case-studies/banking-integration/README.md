# Banking Integration

> Tình huống hư cấu. Vai trò, ngân sách, thời gian và số liệu đều là giả định phục vụ học tập.

## Context

Ngân hàng giả lập cần kết nối hệ thống onboarding với core. Vendor đổi API contract hai tuần trước UAT. Hai đội chia sẻ một integration environment.

## Options

Tích hợp lại toàn bộ, thêm adapter có contract tests, hoặc dời một phần pilot.

## Analysis Task

Vẽ dependency và vendor acceptance, tạo CR kèm impact.

## Self-Review

Ưu tiên data consistency, kiểm tra reconciliation và xác nhận ai chấp nhận residual risk.

## Evidence Checklist

- [ ] Nêu assumption và dấu hiệu cần đổi quyết định.
- [ ] Ghi ít nhất hai lựa chọn, trade-off, decision owner và hạn.
- [ ] Nối outcome hoặc ngưỡng gate với nguồn evidence.

[Related Reading](../../03-project-planning/topics/procurement-management.md) · [Case Study Index](../README.md)
