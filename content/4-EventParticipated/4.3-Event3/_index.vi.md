---
title: "Event 3"
date: 2026-01-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch "Fireside Chat with Dr. Werner Vogels"

| Mục | Thông tin |
| --- | --- |
| Tên sự kiện | Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam |
| Thời gian | 08:30–12:00 ngày 02/10/2026 |
| Địa điểm | Tầng 26 Bitexco Financial Tower, TP.HCM |
| Vai trò tham gia | Người tham dự |
| Diễn giả | Dr. Werner Vogels – VP & CTO, Amazon.com |

### Nội dung chính tiếp thu

* Câu chuyện AWS ra đời từ nhu cầu nội bộ của Amazon và bài học xây hệ thống ở quy mô lớn.
* "Renaissance Developer": lập trình viên cần hiểu cả kinh doanh, hệ thống và con người, không chỉ viết code.
* Dùng AI để làm mẫu (prototype) nhanh, nhưng người làm vẫn chịu trách nhiệm về kết quả.

### Hình ảnh check-in

![Ảnh check-in tại sự kiện](/images/4-EventParticipated/event3-checkin.png)

### Bài học rút ra / đóng góp cá nhân

#### Bài học

* **Mọi thứ đều có thể hỏng:** ở quy mô lớn, lỗi là chuyện bình thường. Hệ thống tốt là hệ thống tự phục hồi được và không mất dữ liệu khi một phần gặp sự cố.
* **Lập trình viên cần nhìn rộng hơn code:** hiểu người dùng, hiểu hệ thống, biết giao tiếp và tự quyết định có trách nhiệm ("Renaissance Developer").
* **AI giúp làm nhanh, không thay người chịu trách nhiệm:** code do AI viết vẫn phải được đọc, test và kiểm tra bảo mật trước khi dùng.

#### Áp dụng vào dự án ContractGuard

* **Thiết kế cho lỗi:** việc phân tích đi qua hàng đợi Amazon SQS, lỗi thì thử lại tối đa 3 lần rồi chuyển sang hàng đợi lỗi riêng. Người dùng có thể dừng một lượt đang chạy và chạy lại mà không mất kết quả cũ.
* **Không merge code chưa kiểm tra:** mỗi pull request đều chạy test tự động trên GitHub Actions; tôi dùng AI hỗ trợ viết code nhưng tự review trước khi merge.
* **Ghi lại quyết định:** mỗi quyết định thiết kế được ghi kèm các phương án và lý do chọn, để cả nhóm hiểu và người sau đọc được.
