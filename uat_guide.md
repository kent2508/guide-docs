# Hướng dẫn tham gia test app JarvisX (bản UAT)

Tài liệu dành cho tester bên ngoài nhóm phát triển. Bản test của app JarvisX được gửi qua **Firebase App Distribution** và hiện chỉ dùng trên **Android**. Thiết bị mặc định là tablet **Samsung Galaxy Tab Active5**. Test trên thiết bị Android khác có thể gặp lỗi giao diện.

Có 2 cách để tham gia test, chọn 1 trong 2:

| Cách | Khi nào dùng | Mục |
| --- | --- | --- |
| Tự đăng ký qua link mời công khai | Đã nhận được link mời của môi trường cần test | [1](#1-cách-1-tự-đăng-ký-qua-link-mời-công-khai) |
| Gửi email để được mời | Chưa có link mời | [2](#2-cách-2-gửi-email-để-được-mời) |

Sau khi đăng ký xong, cài app theo [mục 3](#3-cài-app-trên-tablet-android).

## 1. Cách 1: Tự đăng ký qua link mời công khai

Link mời của từng môi trường:

| Môi trường | Link mời |
| --- | --- |
| UAT | [https://appdistribution.firebase.dev/i/f4a1320747dd48a4](https://appdistribution.firebase.dev/i/f4a1320747dd48a4) |

1. Mở link mời của môi trường cần test bằng trình duyệt (Chrome) trên tablet.
2. Nhập email để đăng ký, rồi bấm xác nhận.
   - Dùng email gắn với một tài khoản Google, vì bước nhận lời mời sẽ yêu cầu đăng nhập Google.
3. Firebase gửi email mời tới địa chỉ vừa nhập (người gửi `firebase-noreply@google.com`). Nếu không thấy trong hộp thư đến, hãy kiểm tra thư mục Spam/Quảng cáo.
4. Mở email mời rồi làm tiếp theo [mục 3](#3-cài-app-trên-tablet-android).

Không cần gửi email cho người phụ trách khi đăng ký theo cách này.

## 2. Cách 2: Gửi email để được mời

Gửi email tới **<anhvt21@vpbank.com.vn>** với nội dung:

- **Tiêu đề:** `[JarvisX] Đăng ký tester UAT` hoặc `[VPLife] Đăng ký tester UAT`
- **Nội dung:**
  - Họ tên, đơn vị/công ty.
  - Email nhận lời mời. Phải dùng email gắn với một tài khoản Google, vì bước nhận lời mời sẽ yêu cầu đăng nhập Google.
  - Môi trường cần test: `UAT`.
  - Thiết bị và phiên bản Android dùng để test. Ví dụ: `Samsung Galaxy Tab Active5, Android 16`.

Mẫu email:

```
Tiêu đề: [JarvisX] Đăng ký tester UAT
Hoặc
Tiêu đề: [VPLife] Đăng ký tester UAT

Họ tên: Nguyễn Văn A
Đơn vị: Đơn vị A
Email nhận lời mời: nguyenvana@gmail.com
Môi trường: UAT
Thiết bị: Samsung Galaxy Tab Active5, Android 16
```

Sau khi được thêm vào danh sách tester, bạn sẽ nhận email mời từ **Firebase App Distribution** (người gửi `firebase-noreply@google.com`). Nếu không thấy trong hộp thư đến, hãy kiểm tra thư mục Spam/Quảng cáo.

## 3. Cài app trên tablet Android

1. Mở email mời **trên chính tablet cần cài**, bấm **Get started** (Bắt đầu).
2. Đăng nhập bằng tài khoản Google rồi chấp nhận lời mời.
   - Mỗi lời mời chỉ chấp nhận được **một lần**.
   - Nên đăng nhập bằng đúng tài khoản Google của email đã đăng ký. Tuỳ cấu hình của dự án, Firebase có thể từ chối tài khoản khác.
3. Firebase gợi ý cài app **Firebase App Tester**. Nên cài, vì app này liệt kê các bản build và báo khi có bản mới.
4. Trong App Tester (hoặc trang web mở ra từ email), chọn **JarvisX**, chọn bản build mới nhất rồi bấm **Download**.
5. Khi Android chặn cài app không đến từ CH Play, mở **Cài đặt** và cho phép **Cài ứng dụng không rõ nguồn gốc** cho App Tester hoặc trình duyệt đang dùng. Sau đó quay lại bấm **Install**.
6. Mở app **JarvisX UAT** trên màn hình chính.

## 4. Lưu ý

- **SIT và UAT không cài song song được:** hai bản dùng chung mã ứng dụng, nên cài bản này sẽ ghi đè bản kia trên cùng một máy.
- **Cập nhật bản mới:** mỗi lần có bản mới, Firebase gửi email kèm ghi chú phiên bản (môi trường, nhánh code). Mở App Tester, chọn bản mới nhất rồi cài đè lên bản cũ (bước 4 đến 6 ở mục 3).
- **Bắt buộc cập nhật:** nếu mở app thấy yêu cầu cập nhật, nghĩa là bản đang cài đã quá cũ. Cài bản mới nhất từ App Tester.
- **Lời mời hết hiệu lực** (đã chấp nhận rồi, hoặc bấm lại link cũ trong email): mở trực tiếp <https://appdistribution.firebase.google.com> và đăng nhập đúng tài khoản Google đã dùng để chấp nhận lời mời.
- **Đăng ký qua link mời nhưng không nhận được bản build mới:** báo cho người phụ trách ở mục 2 kèm email đã đăng ký.
- **Ngừng tham gia test:** gửi email cho người phụ trách để được gỡ khỏi danh sách tester.

Tham khảo thêm hướng dẫn chính thức của Firebase: [Get set up as a tester](https://firebase.google.com/docs/app-distribution/get-set-up-as-a-tester).

---

DF Mobile Team
