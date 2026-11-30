---
title: "Worklog Tuần 10"
date: 2026-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Nối web với model AI.
* Đưa web lên môi trường thử nghiệm (staging) cho cả nhóm dùng.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Cấu hình web chạy với dịch vụ thật: S3, SQS, Amazon SES, Supabase <br> - Chạy test Playwright trong GitHub Actions | 16/11/2026 | 16/11/2026 | [GitHub Actions](https://docs.github.com/actions) |
| 3 | - Thêm đăng nhập bằng Google qua OAuth 2.0, tạo OAuth client trên Google Cloud Console <br> - Email và Google dùng chung một tài khoản nếu trùng email, chỉ gộp khi Google xác nhận email <br> - Chặn trường hợp người khác đăng ký trước bằng email của mình mà chưa xác thực <br> - Người dùng hủy giữa chừng hoặc Google lỗi thì quay lại trang đăng nhập kèm thông báo | 17/11/2026 | 17/11/2026 | [Google OAuth 2.0](https://developers.google.com/identity/protocols/oauth2) |
| 4 | - Chuyển database lên Supabase <br> - Gửi email xác thực bằng Amazon SES sandbox <br> - Thêm vai trò quản trị trong tổ chức, thanh bên thu gọn được | 18/11/2026 | 18/11/2026 | [Supabase](https://supabase.com/docs), [Amazon SES](https://docs.aws.amazon.com/ses/latest/dg/Welcome.html) |
| 5 | - Làm phần web của chatbot: gửi câu hỏi cho AI qua hàng đợi và nhận câu trả lời <br> - Chatbot trả lời bằng model AI thật <br> - Hiện thanh tiến độ khi đang phân tích | 19/11/2026 | 19/11/2026 | [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 6 | - Đưa web lên staging trên Railway <br> - Sửa lỗi thanh tiến độ và giới hạn của model khi chạy thật <br> - Thêm thùng rác, đổi tên hợp đồng, chạy lại phân tích | 20/11/2026 | 20/11/2026 | [Railway](https://docs.railway.com/) |

### Kết quả đạt được tuần 10:

* Web phân tích hợp đồng và trả lời chat bằng model AI thật.
* Có link staging để nhóm cùng thử.
* Biết cấu hình gửi email bằng Amazon SES.
* Tham gia AWS Student Community Day Vietnam 2026 (xem mục 4).
