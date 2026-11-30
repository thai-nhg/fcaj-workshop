---
title: "Worklog Tuần 7"
date: 2026-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Chốt tài liệu yêu cầu.
* Thiết kế kiến trúc hệ thống trên AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Rà lại tài liệu yêu cầu với nhóm <br> - Thu gọn phạm vi cho kịp buổi demo | 26/10/2026 | 26/10/2026 | |
| 3 | - Chốt bản yêu cầu đầu tiên làm căn cứ để code; từ đây muốn sửa yêu cầu phải có phiếu thay đổi được nhóm duyệt <br> - Chốt mục tiêu thời gian: phân tích hợp đồng 20 trang trong khoảng 2 phút, chatbot hiện chữ đầu tiên trong 15 giây <br> - Tạo khung code backend trên repo chung | 27/10/2026 | 27/10/2026 | |
| 4 | - Thiết kế hệ thống: chọn dịch vụ AWS cho từng phần <br> - Ước lượng số người dùng và tải | 28/10/2026 | 28/10/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| 5 | - Ước tính chi phí bằng AWS Pricing Calculator cho từng thành phần: Load Balancer, Fargate, database, địa chỉ IPv4, CloudFront, S3, SQS <br> - Nhận ra khi hệ thống nhỏ, chi phí cố định (Load Balancer, database, IPv4) lớn hơn chi phí theo lượng dùng <br> - Lên phương án tiết kiệm: làm và test trên máy trước, chỉ dựng AWS giai đoạn cuối; đặt cảnh báo AWS Budgets ở mức 50% và 80% | 29/10/2026 | 29/10/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 6 | - Vẽ sơ đồ kiến trúc AWS bằng draw.io <br> - Thể hiện luồng: CloudFront phục vụ giao diện và chuyển API về Load Balancer, API chạy trên ECS Fargate; hợp đồng lưu ở S3, việc phân tích gửi cho AI qua SQS <br> - Đánh dấu trên sơ đồ phần nào do nhóm web, phần nào do nhóm AI phụ trách | 30/10/2026 | 30/10/2026 | [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |

### Kết quả đạt được tuần 7:

* Tài liệu yêu cầu đã chốt, làm căn cứ để code.
* Có sơ đồ kiến trúc AWS và bảng ước tính chi phí.
