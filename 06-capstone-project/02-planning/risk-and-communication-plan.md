# Risk And Communication Plan

> Tình huống hư cấu. Vai trò, ngân sách, thời gian và số liệu đều là giả định phục vụ học tập.

Chấm P và I từ 1–5, điểm ≥10 review mỗi tuần. Báo ngay critical access defect hoặc sai lệch dữ liệu trọng yếu cho PM, QA, Cybersecurity và Business Owner. PM xin quyết định Sponsor ngay trong ngày khi ảnh hưởng gate. Biên bản và báo cáo lưu tại workspace giả lập.

| Risk ID | Cause, event and effect | P × I | Trigger | Response | Owner |
| --- | --- | --- | --- | --- | --- |
| R-01 | Schema đổi có thể làm UAT trễ | 3 × 4 | Contract check fail | Mitigate bằng contract test, fallback snapshot | Data Engineering |
| R-02 | Role mappings sai có thể làm lộ báo cáo | 2 × 5 | Negative access test fail | Chặn release và sửa mapping | Cybersecurity |
| R-03 | Analyst thiếu đào tạo có thể làm adoption thấp | 3 × 3 | Tuần pilot dưới 70% | Cử champion và hỗ trợ | Business Owner |

[Phase Index](README.md) · [Reusable Template](../../07-templates/planning/risk-register.md)
