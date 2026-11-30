---
title: "Event 2"
date: 2026-01-01
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch "AWS Cloud & AI Day Vietnam 2026"

| Mục | Thông tin |
| --- | --- |
| Tên sự kiện | AWS Cloud & AI Day Vietnam 2026 (watch party) |
| Thời gian | Ngày 29/09/2026 |
| Địa điểm | Văn phòng AWS, tầng 26 Bitexco Financial Tower, TP.HCM; xem trực tiếp sân khấu chính tại Hà Nội |
| Vai trò tham gia | Người tham dự |
| Đơn vị tổ chức | Amazon Web Services |
| Diễn giả | Dr. Werner Vogels – VP & CTO, Amazon.com, cùng các diễn giả của AWS và doanh nghiệp |

### Nội dung chính tiếp thu

* Agentic AI trong phát triển phần mềm: AI không chỉ gợi ý code mà tự thực hiện nhiều bước.
* Dữ liệu phải sẵn sàng cho AI: sạch, có quản trị, truy xuất được (RAG).
* Kiểm soát chi phí khi dùng model trên AWS.

### Hình ảnh check-in

![Ảnh check-in tại sự kiện](/images/4-EventParticipated/event2-checkin.png)

### Bài học rút ra / đóng góp cá nhân

#### Bài học

* **Agentic AI thay đổi cách làm phần mềm:** AI không chỉ gợi ý mà tự thực hiện nhiều bước, nên người làm cần chia bài toán thành các bước rõ ràng, có thể kiểm tra.
* **Dữ liệu quyết định chất lượng AI:** model tốt mà dữ liệu bẩn hoặc không tra cứu được thì kết quả vẫn sai. Dữ liệu cần được làm sạch, quản lý và truy xuất được (RAG).
* **Chi phí là một yêu cầu thiết kế:** số lần gọi model, độ dài câu trả lời và thời gian máy chạy đều thành tiền, nên phải tính từ đầu.

#### Áp dụng vào dự án ContractGuard

* **Chia việc phân tích thành nhiều bước:** hệ thống dùng ba agent nối tiếp: phân loại điều khoản, chấm điểm rủi ro, đề xuất sửa đổi. Mỗi bước có đầu ra riêng nên dễ kiểm tra.
* **Kho dữ liệu pháp luật riêng:** nhóm AI chuẩn bị kho văn bản pháp luật Việt Nam có tìm kiếm theo ngữ nghĩa, để mỗi rủi ro đều dẫn được căn cứ pháp lý.
* **Tiết kiệm chi phí AWS:** máy chạy AI chỉ bật khi web bật; môi trường demo trên AWS chỉ chạy vài ngày quanh buổi trình bày.
