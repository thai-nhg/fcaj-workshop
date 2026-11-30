---
title: "Worklog Tuần 8"
date: 2026-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

* Dựng khung backend, frontend và chạy được luồng chính đầu tiên.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Ba | - Dựng backend ASP.NET Core, frontend React, database PostgreSQL <br> - Upload hợp đồng lên Amazon S3, gửi yêu cầu phân tích cho AI qua Amazon SQS <br> - Giả lập S3, SQS trên máy bằng LocalStack để test <br> - Đăng ký, đăng nhập, xem kết quả phân tích <br> - Đóng gói bằng Docker, kiểm tra tự động bằng GitHub Actions | 03/11/2026 | 03/11/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html), [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html), [LocalStack](https://docs.localstack.cloud/) |

### Kết quả đạt được tuần 8

* Luồng chính chạy được trên máy: upload hợp đồng → gửi cho AI → xem kết quả.
* Hiểu cách dùng S3 và SQS để tách web với phần AI.

### Tài liệu tham khảo

1. [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
2. [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
3. [LocalStack Docs](https://docs.localstack.cloud/)
4. [GitHub Actions](https://docs.github.com/actions)
