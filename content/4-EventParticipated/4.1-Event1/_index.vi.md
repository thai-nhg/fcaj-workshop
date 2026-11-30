---
title: "Event 1"
date: 2026-01-01
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch "Kick-off FCAJ Buildathon 2026"

| Mục | Thông tin |
| --- | --- |
| Tên sự kiện | Kick-off FCAJ Buildathon 2026 – Code the Future with CMC Global |
| Thời gian | 09:00–12:00 ngày 26/09/2026 |
| Địa điểm | Văn phòng AWS, tầng 26 Bitexco Financial Tower, TP.HCM |
| Vai trò tham gia | Người tham dự |
| Đơn vị tổ chức | First Cloud AI Journey (FCAJ) cùng CMC Global |
| Diễn giả | Thiên Lữ – PM, FCAJ; Trường Bùi – Tech Leader, CMC Global; Phong Phạm – PM, FCAJ |

### Nội dung chính tiếp thu

* Thể lệ, mốc thời gian và yêu cầu sản phẩm của Buildathon.
* Talkshow về cách suy nghĩ khi xây một chatbot/AI agent: bắt đầu từ bài toán của người dùng, không bắt đầu từ công nghệ.
* Định hướng nghề nghiệp trong mảng Cloud và AI, phỏng vấn thử.

### Hình ảnh check-in

![Ảnh check-in tại sự kiện](/images/4-EventParticipated/event1-checkin.jpg)

### Bài học rút ra / đóng góp cá nhân

#### Bài học

* **Bắt đầu từ bài toán, không bắt đầu từ công nghệ:** một chatbot hay AI agent chỉ có giá trị khi giải được việc cụ thể của người dùng. Chọn model hay framework là bước sau.
* **Giữ phạm vi hẹp:** sản phẩm demo nên làm tốt một luồng chính thay vì làm dở nhiều tính năng.
* **Luôn có đường lui khi AI lỗi:** model có thể chậm hoặc trả kết quả sai, nên hệ thống phải báo lỗi rõ ràng thay vì treo.

#### Áp dụng vào dự án ContractGuard

* **Chọn bài toán thật:** nhóm chọn rà soát rủi ro hợp đồng cho doanh nghiệp vừa và nhỏ, vốn thường không có bộ phận pháp chế.
* **Thu hẹp phạm vi cho kịp demo:** bỏ đăng nhập hai lớp (MFA) và hỗ trợ bản scan khỏi bản đầu tiên, tập trung vào luồng upload → phân tích → xem kết quả.
* **Chia việc và thống nhất cách giao tiếp sớm:** chia ba phần web, AI, bảo mật; web và AI dùng chung một định dạng dữ liệu để làm song song. Khi phần AI không chạy, web báo lỗi sau một khoảng thời gian chứ không để người dùng chờ mãi.
