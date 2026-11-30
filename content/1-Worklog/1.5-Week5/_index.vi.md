---
title: "Worklog Tuần 5"
date: 2026-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Học các dịch vụ compute, database và serverless để chuẩn bị thiết kế hệ thống.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon EC2: <br>&emsp; + Instance type, AMI, EBS, EBS snapshot <br>&emsp; + Key pair, user data, Elastic IP | 12/10/2026 | 12/10/2026 | [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) |
| 3 | - Tìm hiểu Elastic Load Balancing và target group <br> - Tìm hiểu EC2 Auto Scaling và launch template | 13/10/2026 | 13/10/2026 | [Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html), [EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html) |
| 4 | - Tìm hiểu Amazon RDS: các engine hỗ trợ, instance class, dung lượng lưu trữ <br> - Thực hành tạo database PostgreSQL và kết nối từ máy qua security group <br> - Tìm hiểu backup tự động, snapshot và restore; phân biệt Multi-AZ với read replica | 14/10/2026 | 14/10/2026 | [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) |
| 5 | - Tìm hiểu AWS Lambda: handler, execution role, cold start, concurrency, Function URL <br> - So sánh EC2 và Lambda | 15/10/2026 | 15/10/2026 | [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| 6 | - Tìm hiểu Amazon CloudWatch: logs, metrics, alarms <br> - Tìm hiểu AWS CloudFormation: mô tả hạ tầng bằng template | 16/10/2026 | 16/10/2026 | [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html), [AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |

### Kết quả đạt được tuần 5:

* Hiểu kiến trúc web cơ bản trên AWS: ALB + Auto Scaling Group + RDS.
* So sánh được EC2 và Lambda, biết khi nào chọn serverless.
* Biết dùng CloudWatch để theo dõi và CloudFormation để mô tả hạ tầng bằng template.
