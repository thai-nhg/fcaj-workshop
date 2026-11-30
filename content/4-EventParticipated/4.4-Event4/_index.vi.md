---
title: "Event 4"
date: 2026-01-01
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Bài thu hoạch "Enterprise AI on AWS Cloud: From Prototype to Production"

| Mục | Thông tin |
| --- | --- |
| Tên sự kiện | Enterprise AI on AWS Cloud: From Prototype to Production |
| Thời gian | 09:00–12:00 ngày 14/11/2026 |
| Địa điểm | Tầng 26 Bitexco Financial Tower, TP.HCM |
| Vai trò tham gia | Người tham dự |
| Diễn giả | Khang Dương, Phương Huyền, Bảo Nguyễn, Khương Huỳnh |

### Nội dung chính tiếp thu

* Các trụ cột để đưa AI từ bản mẫu lên production: độ tin cậy, bảo mật, chi phí, theo dõi vận hành.
* Khác biệt giữa huấn luyện (training) và suy luận (inference), và cách scale phần suy luận.
* Các mẫu kiến trúc nhiều agent phối hợp (multi-agent).

### Hình ảnh check-in

![Ảnh check-in tại sự kiện](/images/4-EventParticipated/event4-checkin.png)

### Bài học rút ra / đóng góp cá nhân

#### Bài học

* **Production khác bản mẫu:** bản mẫu chỉ cần chạy đúng một lần; production phải chạy ổn định mỗi ngày, an toàn, mở rộng được và trong ngân sách.
* **Chi phí AI tính theo token:** câu hỏi và câu trả lời càng dài thì càng tốn tiền và càng chậm. Rút gọn prompt, giới hạn độ dài câu trả lời và dùng cache giúp giảm cả hai.
* **Chọn mẫu phối hợp agent theo bài toán:** có thể chạy nối tiếp, song song, có agent điều phối, hoặc có agent kiểm tra lại kết quả của agent khác.

#### Áp dụng vào dự án ContractGuard

* **Bảo mật:** phần AI chạy trên EC2 trong mạng riêng, chỉ ra ngoài qua proxy và VPC endpoint, không mở cổng nào vào từ Internet.
* **Độ tin cậy và theo dõi:** web và AI nói chuyện qua hàng đợi nên AI chậm cũng không làm treo web; lượt phân tích im lặng quá lâu sẽ tự báo lỗi. Thanh tiến độ cho người dùng biết đang ở bước nào, nhóm AI theo dõi từng lời gọi model bằng Langfuse.
* **Chi phí:** giới hạn độ dài đầu ra của model để giảm thời gian và token cho mỗi hợp đồng.
