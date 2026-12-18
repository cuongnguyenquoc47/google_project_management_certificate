# Change Control

> Kiến thức bổ trợ và bài tập tự soạn. Đối chiếu bài học chính thức trên Coursera.

## 1. Learning Objectives

Giải thích **Change Control** và hoàn thành bài thực hành bằng một dự án IT giả lập.

## 2. Definition

Quy trình đánh giá, phê duyệt và theo dõi thay đổi ảnh hưởng baseline hoặc quyền đã thống nhất.

## 3. Purpose and Business Value

Dùng kết quả của bước **xác minh** làm bằng chứng để đội thống nhất bước kế tiếp và nhận diện tác động đến delivery.

## 4. Key Concepts

- **Change Request**
- **impact assessment**
- **authority**
- **implementation**
- **verification**

## 5. Framework and Methodology

Bắt đầu từ **Ghi request**. Xác định người phụ trách trước khi **phân tích impact**. Kiểm tra lại cách làm khi giả định thay đổi.

## 6. Process and Workflow

1. Ghi request.
2. Phân tích impact.
3. Quyết định.
4. Cập nhật baseline.
5. Xác minh.

```mermaid
flowchart TD
R["Record request"] --> A["Assess impact"]
A --> D{"Approved?"}
D -->|Yes| B["Update baseline and verify"]
D -->|No| X["Record decision"]
```

## 7. Roles and Responsibilities

Requester đề xuất, PM tổng hợp impact, approver quyết theo delegation, team thực hiện.

## 8. Tools and Techniques

[Execution Templates](../../07-templates/execution/README.md). Ghi owner, bằng chứng và ngày kiểm tra để có thể review.

## 9. Practical Example

**Tình huống giả lập.** Yêu cầu thêm API cần đánh giá chi phí và đường găng trước release.

## 10. Application in IT Projects

Thực hành với [Enterprise Data Portal](../../06-capstone-project/project-overview.md). Dùng đầu ra ở mục Process and Workflow để cập nhật [Monitoring and Control](../../06-capstone-project/04-monitoring-and-control/README.md).

## 11. Application in Securities and Banking

Đưa báo cáo mới vào portal cần kiểm tra nguồn dữ liệu và quyền truy cập.

## 12. Common Mistakes

Bắt đầu triển khai khi mới có trao đổi miệng và thiếu quyết định.

## 13. Best Practices

Review bằng chứng cùng người chịu trách nhiệm. Đối chiếu câu hỏi kiểm tra bên dưới với tình huống thực tế của đội.

## 14. Practical Exercise

- [ ] Viết Change Request có phương án trì hoãn và đánh đổi.
- [ ] Ghi giả định, trade-off và cách kiểm tra.

## 15. Knowledge Assessment

Tài liệu nào cập nhật sau khi một thay đổi baseline được duyệt? Viết câu trả lời ngắn rồi đối chiếu Definition, Roles và Practical Example.

## 16. Key Takeaways

Nhớ điểm kiểm tra cuối của workflow và xác định ai chịu trách nhiệm xác minh.

## 17. Related Topics

[Stakeholder Communication](stakeholder-communication.md) · [RAID Log](raid-log.md) · [Module Index](../README.md)

## 18. References

> Chỗ dành cho ghi chú, câu hỏi và liên kết đến bài làm.

## 19. Personal Notes

undefined
