# Project Life Cycle

> Kiến thức bổ trợ và bài tập tự soạn. Đối chiếu bài học chính thức trên Coursera.

## 1. Learning Objectives

Giải thích **Project Life Cycle** và hoàn thành bài thực hành bằng một dự án IT giả lập.

## 2. Definition

Chuỗi giai đoạn đưa dự án từ ý tưởng đến kết thúc hoặc bàn giao.

## 3. Purpose and Business Value

Dùng kết quả của bước **quyết định đi tiếp** làm bằng chứng để đội thống nhất bước kế tiếp và nhận diện tác động đến delivery.

## 4. Key Concepts

- **Phase**
- **gate**
- **feedback**
- **transition**

## 5. Framework and Methodology

Bắt đầu từ **Xác định phase**. Xác định người phụ trách trước khi **đặt exit criteria**. Kiểm tra lại cách làm khi giả định thay đổi.

## 6. Process and Workflow

1. Xác định phase.
2. Đặt exit criteria.
3. Kiểm tra evidence.
4. Quyết định đi tiếp.

```mermaid
flowchart LR
I["Initiation"] --> P["Planning"]
P --> E["Execution and monitoring"]
E --> C["Closure and handover"]
```

## 7. Roles and Responsibilities

Sponsor duyệt funding, PM điều phối gate, Operations xác nhận readiness.

## 8. Tools and Techniques

[Governance Templates](../../07-templates/governance/README.md). Ghi owner, bằng chứng và ngày kiểm tra để có thể review.

## 9. Practical Example

**Tình huống giả lập.** Prototype trước khi đầu tư tích hợp đầy đủ, nghiệm thu trước hypercare.

## 10. Application in IT Projects

Thực hành với [Enterprise Data Portal](../../06-capstone-project/project-overview.md). Dùng đầu ra ở mục Process and Workflow để cập nhật [Case Study](../../09-case-studies/enterprise-data-portal/README.md).

## 11. Application in Securities and Banking

Yêu cầu reconciliation và rollback evidence tại gate chuyển đổi dữ liệu.

## 12. Common Mistakes

Gộp tên phase với quy trình bắt buộc áp dụng cho mọi dự án.

## 13. Best Practices

Review bằng chứng cùng người chịu trách nhiệm. Đối chiếu câu hỏi kiểm tra bên dưới với tình huống thực tế của đội.

## 14. Practical Exercise

- [ ] Vẽ lifecycle cho portal và ghi hai exit criteria mỗi gate.
- [ ] Ghi giả định, trade-off và cách kiểm tra.

## 15. Knowledge Assessment

Một gate go-live cần evidence gì ngoài việc code đã hoàn thành? Viết câu trả lời ngắn rồi đối chiếu Definition, Roles và Practical Example.

## 16. Key Takeaways

Nhớ điểm kiểm tra cuối của workflow và xác định ai chịu trách nhiệm xác minh.

## 17. Related Topics

[Project Methodologies](project-methodologies.md) · [Project Manager Role](project-manager-role.md) · [Module Index](../README.md)

## 18. References

> Chỗ dành cho ghi chú, câu hỏi và liên kết đến bài làm.

## 19. Personal Notes

undefined
