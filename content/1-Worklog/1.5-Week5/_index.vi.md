---
title: "Worklog Tuần 5"
date: 2026-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5

* Học các dịch vụ compute, database và serverless để chuẩn bị thiết kế hệ thống.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | - Tìm hiểu Amazon EC2: <br>&emsp; + Instance type, AMI, EBS, EBS snapshot <br>&emsp; + Key pair, user data, Elastic IP <br> - Tìm hiểu Elastic Load Balancing, target group và EC2 Auto Scaling, launch template | 12/10/2026 | 12/10/2026 | [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html), [EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html) |
| Thứ Tư | - Tìm hiểu Amazon RDS: kết nối, backup và restore <br> - Tìm hiểu AWS Lambda: handler, execution role, cold start, concurrency, Function URL <br> - Tìm hiểu Amazon CloudWatch (logs, metrics, alarms) và AWS CloudFormation | 14/10/2026 | 14/10/2026 | [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html), [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |

### Kết quả đạt được tuần 5

* Hiểu kiến trúc web cơ bản trên AWS: ALB + Auto Scaling Group + RDS.
* So sánh được EC2 và Lambda, biết khi nào chọn serverless.
* Biết dùng CloudWatch để theo dõi và CloudFormation để mô tả hạ tầng bằng template.

### Tài liệu tham khảo

1. [Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
2. [Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
3. [Amazon RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
4. [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
5. [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
