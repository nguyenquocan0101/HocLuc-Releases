# HocLuc

Kho này chỉ dùng để phát hành file cài đặt của app **HocLuc** cho Android và iPhone (bản thử). Mã nguồn của app được giữ trong một kho riêng tư, không nằm ở đây.

## HocLuc là gì

HocLuc là app học tập dành cho học sinh có tài khoản [HocLuc](https://hocluc.com):

- Hai máy tính khoa học chạy ngay trên điện thoại, không cần mạng.
- Trang chủ, Học tập, Công cụ (đồ thị hàm số, biểu đồ số liệu), Hồ sơ và Thành tích theo tài khoản HocLuc của bạn.

Bạn cần đăng nhập bằng tài khoản HocLuc. Sau khi đăng nhập, máy tính vẫn dùng được khi mất mạng.

Yêu cầu: Android 9 trở lên (máy 64-bit), hoặc iPhone chạy iOS 15 trở lên. HocLuc là app riêng, cài song song với app HocLuc Calculator cũ (nếu có) chứ không thay thế nó.

## Android: tải về

Bản mới nhất luôn ở đường dẫn cố định:

**<https://github.com/nguyenquocan0101/HocLuc-Releases/releases/latest/download/hocluc.apk>**

Ghi chú thay đổi của từng bản: xem mục [Releases](https://github.com/nguyenquocan0101/HocLuc-Releases/releases).

## Android: cài đặt lần đầu

HocLuc không phát hành qua Google Play, nên Android cần bạn cho phép cài app từ file APK:

1. Mở đường dẫn ở trên bằng trình duyệt trên điện thoại (ví dụ Chrome) và tải `hocluc.apk`.
2. Mở file vừa tải (chạm vào thông báo tải xong hoặc vào mục Tải xuống).
3. Nếu Android báo không được phép cài ứng dụng không rõ nguồn gốc, chọn **Cài đặt** rồi bật **Cho phép từ nguồn này** cho trình duyệt (hoặc trình quản lý file) bạn vừa dùng, sau đó quay lại.
4. Chọn **Cài đặt**. Nếu Google Play Protect cảnh báo về ứng dụng chưa quen, chọn xem chi tiết rồi **Vẫn cài đặt**.
5. Mở HocLuc và đăng nhập bằng tài khoản HocLuc.

Tên các mục có thể hơi khác tùy hãng điện thoại.

## Android: cập nhật

Bạn chỉ cần cài thủ công một lần. Sau đó app tự kiểm tra bản mới khi được mở và có mạng:

- Khi có bản mới, app hiện thông báo kèm ghi chú thay đổi; app chỉ tải bản mới khi bạn bấm cập nhật.
- Lần đầu cập nhật, Android hỏi bạn có cho phép HocLuc cài ứng dụng không; mỗi lần cài, Android đều hỏi xác nhận. App không bao giờ tự cài khi chưa hỏi bạn.
- Bản mới cài đè lên bản cũ và giữ nguyên dữ liệu trong app.
- Máy tính vẫn dùng được khi không có mạng; chỉ việc kiểm tra và tải bản cập nhật mới cần mạng.

## iPhone: cài bản thử bằng SideStore

HocLuc chưa có trên App Store. Bản thử cài qua [SideStore](https://sidestore.io), dùng một Apple ID miễn phí. Cần máy tính Windows, macOS hoặc Linux cho lần cài đầu; các lần sau làm ngay trên iPhone.

**Cài SideStore (một lần)**

1. Trên iPhone, cài [LocalDevVPN](https://apps.apple.com/app/localdevvpn/id6755608044) từ App Store, mở app, chọn kết nối và cho phép thêm cấu hình VPN.
2. Trên máy tính Windows, cài iTunes, rồi tải và cài [iloader](https://iloader.app).
3. Cắm iPhone vào máy tính bằng cáp, chọn **Tin cậy** trên iPhone và nhập mật mã.
4. Mở iloader, đăng nhập Apple ID, chọn iPhone của bạn rồi bấm **Install SideStore (Stable)**.
5. Trên iPhone, vào **Cài đặt > Cài đặt chung > VPN & Quản lý thiết bị**, chọn Apple ID vừa dùng rồi **Tin cậy**. Nếu iPhone yêu cầu, bật **Chế độ nhà phát triển** trong **Quyền riêng tư & Bảo mật** và khởi động lại máy.
6. Mở SideStore, đăng nhập cùng Apple ID đó.

Hướng dẫn gốc bằng tiếng Anh: <https://docs.sidestore.io>.

**Cài HocLuc**

1. Bật LocalDevVPN.
2. Mở liên kết sau bằng Safari (dán vào thanh địa chỉ) để thêm nguồn HocLuc vào SideStore:

   ```
   sidestore://source?url=https://github.com/nguyenquocan0101/HocLuc-Releases/releases/latest/download/sidestore.json
   ```

3. Chọn HocLuc trong nguồn vừa thêm và cài đặt.
4. Mở HocLuc và đăng nhập bằng email và mật khẩu. Bản iPhone chưa có đăng nhập Google và chưa có thông báo đẩy.

**Cập nhật và gia hạn**

- Khi có bản mới, HocLuc hiện thông báo kèm ghi chú thay đổi. Bật LocalDevVPN, bấm **Cập nhật**, rồi làm tiếp trong SideStore.
- Apple chỉ cho app cài bằng Apple ID miễn phí chạy trong 7 ngày. Trước khi hết hạn, bật LocalDevVPN, mở SideStore, vào **My Apps** và chạm vào số ngày còn lại để gia hạn. Quá hạn thì app không mở được cho tới khi bạn gia hạn.
- Mỗi Apple ID miễn phí chỉ giữ được 3 app cùng lúc, tính cả SideStore.

## An toàn

- Mỗi bản phát hành kèm file `update.json` ghi mã SHA-256 và kích thước của `hocluc.apk`, dùng để kiểm tra file tải về có đúng bản đã phát hành không.
- Mọi bản đều ký bằng cùng một chứng chỉ, vân tay SHA-256: `c077fb8f94d9e48167b6052c86bb5dfcc5869dd309ab21423c01bf8399f4dec2`. Android từ chối cài đè bản ký bằng khoá khác.
- Bản iPhone kèm `sidestore.json` ghi mã SHA-256 của `hocluc.ipa`; SideStore đối chiếu mã này trước khi cài.
- Chỉ tải HocLuc từ đường dẫn trên trang này.

© 2026 hocluc.com
