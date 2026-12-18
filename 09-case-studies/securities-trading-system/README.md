# Securities Trading System

> Tình huống hư cấu. Vai trò, ngân sách, thời gian và số liệu đều là giả định phục vụ học tập.

## Context

Công ty chứng khoán giả lập nâng cấp gateway, chỉ có cửa sổ ngoài giờ giao dịch. Load test đạt throughput nhưng p95 latency chưa đạt.

## Options

Tối ưu trước cutover, chạy shadow thêm một kỳ hoặc rollback plan sau pilot hạn chế.

## Analysis Task

Lập stage gate có metric, fail threshold và người quyết định.

## Self-Review

Throughput và latency phản ánh hai đặc tính khác nhau. Ghi evidence test theo load profile và tiêu chí rollback.

## Evidence Checklist

- [ ] Nêu assumption và dấu hiệu cần đổi quyết định.
- [ ] Ghi ít nhất hai lựa chọn, trade-off, decision owner và hạn.
- [ ] Nối outcome hoặc ngưỡng gate với nguồn evidence.

[Related Reading](../../04-project-execution/topics/project-metrics.md) · [Case Study Index](../README.md)
