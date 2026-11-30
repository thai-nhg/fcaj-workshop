---
title: "Event 5"
date: 2026-01-01
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Bài thu hoạch "AWS Student Community Day Vietnam 2026"

| Mục | Thông tin |
| --- | --- |
| Tên sự kiện | AWS Student Community Day Vietnam 2026 |
| Thời gian | 08:30–11:30 ngày 21/11/2026 |
| Địa điểm | Văn phòng AWS, tầng 26 Bitexco Financial Tower, TP.HCM |
| Vai trò tham gia | Người tham dự |
| Đơn vị tổ chức | Các AWS Student Builder Group của HUFLIT, HCMUTE, PTIT TP.HCM và SGU, trong chương trình FCAJ |

### Nội dung chính tiếp thu

* Hành trình của các nhóm sinh viên khi học và xây dựng trên AWS.
* Bảo mật môi trường cloud trong doanh nghiệp: phân quyền, tách tài khoản, giám sát.
* Chia sẻ dự án từ 4 nhóm sinh viên, minigame kiến thức AWS.

### Hình ảnh check-in

![Ảnh check-in tại sự kiện](/images/4-EventParticipated/event5-checkin.png)

### Bài học rút ra / đóng góp cá nhân

#### Bài học

* **Quyền tối thiểu:** mỗi người, mỗi service chỉ được cấp đúng quyền cần dùng, để một tài khoản bị lộ không kéo theo cả hệ thống.
* **Không để bí mật trong code:** khóa truy cập, mật khẩu phải nằm ở nơi quản lý riêng và đổi được, không nằm trong repository.
* **Biết ai đã làm gì:** hệ thống cần ghi lại thao tác quan trọng để tra cứu khi có sự cố.

#### Áp dụng vào dự án ContractGuard

* **Quyền tối thiểu:** mỗi IAM role chỉ được đọc/ghi đúng S3 bucket và hàng đợi nó cần; phần AI và phần web nằm ở hai tài khoản AWS riêng.
* **Không dùng access key lâu dài:** GitHub Actions đăng nhập AWS bằng OIDC khi deploy; khóa API của phần AI để trong AWS Secrets Manager; file `.env` không bao giờ được commit.
* **Nhật ký thao tác:** web ghi lại các thao tác quan trọng trên hợp đồng như upload, chia sẻ, xóa. Ngoài ra, phần trình bày 20 phút của các nhóm sinh viên giúp tôi chuẩn bị cách demo dự án ngắn gọn.
