# Task Dependencies

> Kiến thức bổ trợ và bài tập tự soạn. Đối chiếu bài học chính thức trên Coursera.

## 1. Learning Objectives

Giải thích **Task Dependencies** và hoàn thành bài thực hành bằng một dự án IT giả lập.

## 2. Definition

Quan hệ logic quy định thời điểm một hoạt động có thể bắt đầu hoặc kết thúc.

## 3. Purpose and Business Value

Dùng kết quả của bước **gán owner** làm bằng chứng để đội thống nhất bước kế tiếp và nhận diện tác động đến delivery.

## 4. Key Concepts

- **Finish-to-Start**
- **Start-to-Start**
- **Finish-to-Finish**
- **Start-to-Finish**
- **lag**

## 5. Framework and Methodology

Bắt đầu từ **Liệt kê task**. Xác định người phụ trách trước khi **chọn loại dependency**. Kiểm tra lại cách làm khi giả định thay đổi.

## 6. Process and Workflow

1. Liệt kê task.
2. Chọn loại dependency.
3. Kiểm tra cycle.
4. Gán owner.

## 7. Roles and Responsibilities

Lead xác nhận quan hệ kỹ thuật, PM quản lý dependency bên ngoài.

## 8. Tools and Techniques

[Planning Templates](../../07-templates/planning/README.md). Ghi owner, bằng chứng và ngày kiểm tra để có thể review.

## 9. Practical Example

**Tình huống giả lập.** Integration test bắt đầu sau khi test environment sẵn sàng.

## 10. Application in IT Projects

Thực hành với [Enterprise Data Portal](../../06-capstone-project/project-overview.md). Dùng đầu ra ở mục Process and Workflow để cập nhật [Planning workspace](../../06-capstone-project/02-planning/README.md).

## 11. Application in Securities and Banking

UAT đối soát cần dữ liệu snapshot đã được Data Engineering xác nhận.

## 12. Common Mistakes

Dùng lag để che thời gian chờ chưa có quy trình và owner.

## 13. Best Practices

Review bằng chứng cùng người chịu trách nhiệm. Đối chiếu câu hỏi kiểm tra bên dưới với tình huống thực tế của đội.

## 14. Practical Exercise

- [ ] Vẽ mạng sáu task và đánh dấu dependency ngoài team.
- [ ] Ghi giả định, trade-off và cách kiểm tra.

## 15. Knowledge Assessment

Khi nào Start-to-Start có ý nghĩa hơn Finish-to-Start? Viết câu trả lời ngắn rồi đối chiếu Definition, Roles và Practical Example.

## 16. Key Takeaways

Nhớ điểm kiểm tra cuối của workflow và xác định ai chịu trách nhiệm xác minh.

## 17. Related Topics

[Milestone Planning](milestone-planning.md) · [Work Breakdown Structure](work-breakdown-structure.md) · [Module Index](../README.md)

## 18. References

> Chỗ dành cho ghi chú, câu hỏi và liên kết đến bài làm.

## 19. Personal Notes

undefined
