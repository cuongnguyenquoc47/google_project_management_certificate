# Critical Path Method

> Kiến thức bổ trợ và bài tập tự soạn. Đối chiếu bài học chính thức trên Coursera.

## 1. Learning Objectives

Giải thích **Critical Path Method** và hoàn thành bài thực hành bằng một dự án IT giả lập.

## 2. Definition

Tính đường có tổng duration dài nhất trong mạng dependency để xác định thời điểm hoàn thành sớm nhất theo giả định lịch.

## 3. Purpose and Business Value

Dùng kết quả của bước **kiểm tra đường găng** làm bằng chứng để đội thống nhất bước kế tiếp và nhận diện tác động đến delivery.

## 4. Key Concepts

- **Forward pass**
- **backward pass**
- **total float**
- **multiple critical paths**

## 5. Framework and Methodology

Bắt đầu từ **Tính ES và EF**. Xác định người phụ trách trước khi **tính LS và LF**. Kiểm tra lại cách làm khi giả định thay đổi.

## 6. Process and Workflow

1. Tính ES và EF.
2. Tính LS và LF.
3. Float bằng LS trừ ES.
4. Kiểm tra đường găng.

```mermaid
flowchart LR
A["A: 2 days"] --> B["B: 5 days"]
A --> C["C: 3 days"]
B --> D["D: 1 day"]
C --> D
```

## 7. Roles and Responsibilities

PM cập nhật network, lead xác nhận duration và ràng buộc.

## 8. Tools and Techniques

[Planning Templates](../../07-templates/planning/README.md). Ghi owner, bằng chứng và ngày kiểm tra để có thể review.

## 9. Practical Example

**Tình huống giả lập.** A 2 ngày → B 5 ngày → D 1 ngày dài 8 ngày. Nhánh A → C 3 ngày → D dài 6 ngày, C có 2 ngày total float.

## 10. Application in IT Projects

Thực hành với [Enterprise Data Portal](../../06-capstone-project/project-overview.md). Dùng đầu ra ở mục Process and Workflow để cập nhật [Planning workspace](../../06-capstone-project/02-planning/README.md).

## 11. Application in Securities and Banking

Delay UAT trên đường găng có thể đẩy ngày mở portal, kể cả khi task song song đúng lịch.

## 12. Common Mistakes

Cộng tất cả duration hoặc dùng đường găng cũ sau khi đổi dependency.

## 13. Best Practices

Review bằng chứng cùng người chịu trách nhiệm. Đối chiếu câu hỏi kiểm tra bên dưới với tình huống thực tế của đội.

## 14. Practical Exercise

- [ ] Tính lại mạng mẫu khi C tăng thêm 3 ngày và dự báo ngày kết thúc.
- [ ] Ghi giả định, trade-off và cách kiểm tra.

## 15. Knowledge Assessment

Có thể tồn tại hai critical paths cùng lúc khi nào? Viết câu trả lời ngắn rồi đối chiếu Definition, Roles và Practical Example.

## 16. Key Takeaways

Nhớ điểm kiểm tra cuối của workflow và xác định ai chịu trách nhiệm xác minh.

## 17. Related Topics

[Effort Estimation](effort-estimation.md) · [Project Scheduling](project-scheduling.md) · [Module Index](../README.md)

## 18. References

> Chỗ dành cho ghi chú, câu hỏi và liên kết đến bài làm.

## 19. Personal Notes

undefined
