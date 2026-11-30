---
title: "Worklog Tuần 9"
date: 2026-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Làm các tính năng chính của web trong lúc nhóm AI hoàn thiện model.
* Chuyển từ môi trường giả lập sang AWS thật.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Làm trang chủ mới <br> - Sắp xếp lại quy trình kiểm tra tự động trên GitHub Actions | 09/11/2026 | 09/11/2026 | [GitHub Actions](https://docs.github.com/actions) |
| 3 | - Làm trang kết quả phân tích, xuất báo cáo <br> - Làm khung chatbot hỏi đáp về hợp đồng | 10/11/2026 | 10/11/2026 | |
| 4 | - Làm quản lý tổ chức, lời mời thành viên, chia sẻ hợp đồng <br> - Quản lý các phiên bản của một hợp đồng | 11/11/2026 | 11/11/2026 | |
| 5 | - Viết test tự động cho các luồng chính bằng Playwright <br> - Sửa lỗi trang tổ chức, chia sẻ và lời mời tìm ra khi test | 12/11/2026 | 12/11/2026 | [Playwright](https://playwright.dev/docs/intro) |
| 6 | - Tạo bucket S3, hàng đợi SQS trên AWS Console <br> - Nối web với S3, SQS trên AWS thật <br> - Chạy thử trọn luồng phân tích trên AWS cùng nhóm AI | 13/11/2026 | 13/11/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html), [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |

### Kết quả đạt được tuần 9:

* Web có đủ tính năng chính, chỉ còn chờ nối với model AI.
* Web chạy với S3 và SQS trên AWS.
* Có bộ test tự động chạy mỗi lần đẩy code.
* Tham gia sự kiện Enterprise AI on AWS Cloud: From Prototype to Production (xem mục 4).
