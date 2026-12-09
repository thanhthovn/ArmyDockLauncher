# Army Launcher — handoff

Cập nhật: 2026-12-09

## Dự án

- Thư mục Android Studio: `outputs/ArmyDockLauncher3`.
- Tên project: `ArmyDockLauncher`.
- Application ID / namespace: `com.xin.armydock`.
- Mã nguồn chính: `app/src/main/java/com/xin/armydock/MainActivity.java`.
- Cấu hình: minSdk 26 (Android 8), target/compileSdk 35, AGP 8.7.3, Gradle wrapper 9.6.0, versionCode 47, versionName 1.46.
- Đây là project Army Launcher riêng; không phải repository CleanYourTV.
- Chưa xác nhận bản release mới nhất build thành công hoặc đã được push.

## Tính năng và thao tác hiện tại

- Launcher Android TV nằm ngang, điều khiển bằng remote, giao diện xanh quân đội.
- Thanh trên cùng theo thứ tự: Wi‑Fi, Nguồn vào, Ứng dụng, Cài đặt launcher, Cài đặt TV. Cài đặt TV ở ngoài cùng bên phải; nhấn ngắn mở Cài đặt Android. Nhấn giữ nút này hiện không có thao tác.
- Nút Cài đặt launcher dùng icon thanh trượt và bánh răng; nhấn để mở cài đặt Army Launcher.
- Khi vào launcher, focus được đưa về app đầu tiên trong dock.
- Dock hiển thị tối đa 5 app, danh sách dài có thể cuộn theo chiều ngang; điều hướng trái/phải dừng ở hai đầu.
- Nhấn giữ **Lên** trên app trong dock để vào chế độ di chuyển; dùng **Trái/Phải** để đổi vị trí, nhấn **Xuống** một lần để hoàn tất. Không cần nhấn OK.
- Nhấn giữ **Xuống** trên app mở tùy chọn ẩn app hoặc thêm ứng dụng khác. Sau khi chọn xong, dock trở lại điều khiển bình thường; không cần nhấn Lên.
- App mới cài được cập nhật vào danh sách ứng dụng và danh sách chọn thêm vào dock, nhưng không tự động được thêm vào dock tùy chỉnh.
- Nhấn giữ app trong menu Ứng dụng có lựa chọn thêm vào dock và gỡ cài đặt. Gỡ cài đặt gọi màn xác nhận của Android; app không dùng lệnh ADB uninstall.
- Cài đặt hiển thị có công tắc Vị trí/Thời tiết, Ngày lễ, RAM/ROM, màu chữ và viền số giờ, kích thước cụm ngày giờ, độ trong suốt cụm ngày giờ và các cài đặt hình nền từ URL.
- Cài đặt Dock & Apps có độ trong suốt dock, độ phóng và độ nhấc app khi focus, độ trong suốt menu ứng dụng.
- Vị trí thời tiết mặc định là Phường Phan Thiết; vị trí đã chọn được lưu. Thời tiết dùng Open-Meteo, cập nhật định kỳ 3 giờ và làm mới khi launcher khởi động. RAM/ROM cập nhật mỗi 30 giây. CPU không hiển thị.
- Hình nền mặc định nằm trong `app/src/main/res/drawable-nodpi/vietnampt.webp`; hình nền URL tải xuống được lưu trong vùng dữ liệu riêng của ứng dụng.
- Đồng hồ hiển thị ngày dương/âm, ngày lễ; viền mặc định đỏ, chữ giờ mặc định vàng, năm âm lịch in đậm. Kích thước cụm ngày giờ mặc định 100%, điều chỉnh từ góc trên bên trái.
- HDMI/Nguồn vào chỉ hiện icon; người dùng chọn cổng trong menu nguồn vào.
- Có nút `\.setupwraith` trong bảng Thông tin launcher. Nút chạy lệnh dò package để xác định có package setupwraith và đưa người dùng tới cài đặt ứng dụng Android nếu tìm thấy; không tự ý tắt package.

## Trạng thái thay đổi trong workspace

- Các chỉnh sửa gần đây chưa được xác nhận đã commit/push.
- `MainActivity.java` có thay đổi cho thao tác remote của dock.
- `HANDOFF.md` vừa được viết lại để phản ánh trạng thái hiện tại.
- `app/src/main/res/drawable/ic_launcher_settings.xml` là icon Cài đặt launcher mới.
- Git cũng báo `.idea/caches/deviceStreaming.xml` đang thay đổi; kiểm tra nội dung trước khi commit vì đây là file trạng thái Android Studio.
- Nút Shutdown/Reboot từng được thử thêm nhưng đã gỡ. Không còn menu nguồn giữ, drawable hay lệnh root liên quan; TV không root không thể chạy lệnh ADB từ ứng dụng launcher thông thường.

## Build và vấn đề còn mở

- Người dùng từng gửi log release: `:app:compileReleaseJavaWithJavac` chạy qua, nhưng `:app:lintVitalAnalyzeRelease` thất bại với thông tin `25.0.3`; Gradle cũng báo lỗi dừng LintClassLoaderBuildService. Chưa có stacktrace đầy đủ để xác định nguyên nhân, và chưa xác nhận build release thành công.
- README hiện có một số mô tả cũ, gồm chu kỳ cập nhật thời tiết và hành vi nút cài đặt; HANDOFF này phản ánh trạng thái gần nhất của mã hơn.
- Chưa chạy build hoặc test cho các chỉnh sửa remote mới nhất.

## Lệnh build

Chạy từ thư mục project `outputs/ArmyDockLauncher3`:

```powershell
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:assembleRelease --stacktrace
```

Nếu release tiếp tục lỗi lint, lấy stacktrace/log đầy đủ từ `:app:lintVitalAnalyzeRelease` trước khi đổi cấu hình Gradle. Android Studio có thể dùng JDK/SDK khác terminal; đối chiếu Gradle JDK, JAVA_HOME, SDK path và Build Tools.

