# Hướng dẫn tham gia test app JarvisX (bản SIT/UAT)

Tài liệu dành cho tester bên ngoài nhóm phát triển. Bản test của app JarvisX được gửi qua **Firebase App Distribution**. Muốn cài được app, bạn cần được mời vào danh sách tester trước.

## 1. Gửi email đăng ký làm tester

Gửi email tới **<anhvt21@vpbank.com.vn>** với nội dung:

- **Tiêu đề:** `[JarvisX] Đăng ký tester <SIT | UAT>` hoặc `[VPLife] Đăng ký tester <SIT | UAT>`
- **Nội dung:**
  - Họ tên, đơn vị/công ty.
  - Email nhận lời mời. Phải dùng email gắn với một tài khoản Google, vì bước nhận lời mời sẽ yêu cầu đăng nhập Google.
  - Môi trường cần test: `SIT`, `UAT` hoặc cả hai.
  - Thiết bị và hệ điều hành dùng để test. Ví dụ: `Samsung A54, Android 14` hoặc `Samsung Galaxy Tab Active5, Android 16`. Lưu ý: thiết bị sử dụng chính sau này là `Samsung Galaxy Tab Active5` nên đây sẽ là thiết bị mặc định. Test trên các thiết bị Android khác có thể gặp vấn đề về giao diện.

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

Sau khi được thêm vào danh sách tester, bạn sẽ nhận email mời từ **Firebase App Distribution** (người gửi `firebase-noreply@google.com`). Nếu không thấy email trong hộp thư đến, hãy kiểm tra thư mục Spam/Quảng cáo.

## 2. Cài đặt trên tablet/thiết bị Android

1. Mở email mời trên điện thoại Android, bấm **Get started** (Bắt đầu).
2. Đăng nhập bằng tài khoản Google rồi chấp nhận lời mời.
   - Có thể đăng nhập bằng một tài khoản Google khác với email được mời.
   - Mỗi lời mời chỉ chấp nhận được **một lần**.
3. Firebase gợi ý cài app **Firebase App Tester**. Nên cài, vì app này liệt kê các bản build và báo khi có bản mới.
4. Trong App Tester (hoặc trang web mở ra từ email), chọn **JarvisX**, chọn bản build mới nhất rồi bấm **Download**.
5. Khi Android chặn cài app không đến từ CH Play, mở **Cài đặt** và cho phép **Cài ứng dụng không rõ nguồn gốc** cho App Tester hoặc trình duyệt đang dùng. Sau đó quay lại bấm **Install**.
6. Mở app **JarvisX SIT** hoặc **JarvisX UAT** trên màn hình chính.

## 3. Lưu ý

- **SIT và UAT không cài song song được:** hai bản dùng chung mã ứng dụng, nên cài bản này sẽ ghi đè bản kia trên cùng một máy.
- **Cập nhật bản mới:** mỗi lần có bản mới, Firebase gửi email kèm ghi chú phiên bản (môi trường, nhánh code). Cài đè lên bản cũ theo các bước ở mục 2 hoặc 3.3.
- **Bắt buộc cập nhật:** nếu mở app thấy yêu cầu cập nhật, nghĩa là bản đang cài đã quá cũ. Cài bản mới nhất từ App Tester hoặc App Distribution.
- **Lời mời hết hiệu lực** (đã chấp nhận rồi, hoặc bấm lại link cũ): mở trực tiếp <https://appdistribution.firebase.google.com> và đăng nhập đúng tài khoản Google đã dùng để chấp nhận lời mời.
- **Ngừng tham gia test:** gửi email cho người phụ trách để được gỡ khỏi danh sách tester.

Tham khảo thêm hướng dẫn chính thức của Firebase: [Get set up as a tester](https://firebase.google.com/docs/app-distribution/get-set-up-as-a-tester).
