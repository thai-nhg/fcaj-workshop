---
title: "Worklog Tuần 11"
date: 2026-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Triển khai web lên AWS.
* Hoàn thiện tính năng và bắt đầu viết báo cáo.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Triển khai web lên AWS bằng AWS CDK (viết bằng C#) <br> - CloudFront phục vụ giao diện từ S3 và chuyển `/api` về Application Load Balancer nội bộ; API chạy trên ECS Fargate (ARM64), log đưa lên CloudWatch <br> - Không dùng NAT Gateway để tiết kiệm; security group chỉ cho Load Balancer gọi vào API <br> - Chuỗi kết nối database và khóa Google lưu trong AWS Secrets Manager, không ghi trong code | 23/11/2026 | 23/11/2026 | [AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/home.html), [Amazon ECS on Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html), [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |
| 3 | - Deploy bằng GitHub Actions, không dùng access key <br> - Thêm trang hồ sơ cá nhân | 24/11/2026 | 24/11/2026 | [GitHub Actions OIDC với AWS](https://docs.github.com/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services) |
| 4 | - Cho phép dừng một lượt phân tích đang chạy <br> - Lưu thông tin hợp đồng không tự chạy phân tích, người dùng bấm để bắt đầu <br> - Sửa lỗi luồng upload và phân tích | 25/11/2026 | 25/11/2026 | |
| 5 | - Tô màu điều khoản rủi ro trên file Word, so sánh hai phiên bản hợp đồng, câu hỏi gợi ý cho chatbot <br> - Báo lỗi rõ ràng khi phía AI đang tắt <br> - Cho phép xóa một phiên bản hợp đồng | 26/11/2026 | 26/11/2026 | |
| 6 | - Tìm hiểu quy định báo cáo FCAJ <br> - Bắt đầu viết báo cáo workshop <br> - Làm phần dọn dẹp của workshop: xóa tài nguyên AWS, chụp ảnh từng bước rồi dựng lại | 27/11/2026 | 27/11/2026 | [Yêu cầu Project FCAJ](https://hcm-rules.awsfcaj.com/project) |

### Kết quả đạt được tuần 11:

* Web chạy hoàn toàn trên AWS, deploy tự động.
* Đủ tính năng cho buổi demo.
* Biết dùng AWS CDK để dựng hạ tầng bằng code.
