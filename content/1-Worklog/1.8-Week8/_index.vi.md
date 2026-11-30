---
title: "Worklog Tuần 8"
date: 2026-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Dựng khung backend, frontend và chạy được luồng chính đầu tiên.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tạo các bảng dữ liệu đầu tiên (không gian làm việc, hợp đồng, lượt phân tích) bằng EF Core migration <br> - Giả lập S3, SQS trên máy bằng LocalStack <br> - Gửi yêu cầu phân tích cho AI qua Amazon SQS và nhận kết quả trả về | 02/11/2026 | 02/11/2026 | [EF Core Migrations](https://learn.microsoft.com/ef/core/managing-schemas/migrations/), [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html), [LocalStack](https://docs.localstack.cloud/) |
| 3 | - Viết script giả lập phía AI để test khi model chưa xong <br> - Viết test tự động cho backend <br> - Đóng gói API bằng Docker, chạy cùng database và LocalStack bằng Docker Compose | 03/11/2026 | 03/11/2026 | [Docker](https://docs.docker.com/get-started/) |
| 4 | - Dựng khung frontend React <br> - Kiểm tra tự động bằng GitHub Actions | 04/11/2026 | 04/11/2026 | [GitHub Actions](https://docs.github.com/actions) |
| 5 | - Rà lại khung backend, frontend và đẩy lên repo chung của nhóm <br> - Đăng ký, xác thực email, đăng nhập <br> - Không gian làm việc riêng cho từng người dùng và tổ chức | 05/11/2026 | 05/11/2026 | |
| 6 | - Upload hợp đồng lên Amazon S3 và bắt đầu phân tích <br> - Xem kết quả phân tích, xem và tải file gốc, thanh bên chat <br> - Sửa lỗi kiểm tra tự động, hoàn tất luồng chính: upload → gửi cho AI → xem kết quả | 06/11/2026 | 06/11/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html), [GitHub Actions](https://docs.github.com/actions) |

### Kết quả đạt được tuần 8:

* Luồng chính chạy được trên máy: upload hợp đồng → gửi cho AI → xem kết quả.
* Hiểu cách dùng S3 và SQS để tách web với phần AI.
