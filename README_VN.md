# Phân tích chi tiết mã nguồn Rpc-Project (iOS Focus)

**Rpc-Project** là một bộ công cụ "Swiss Army Knife" (dao đa năng) mạnh mẽ, được thiết kế để điều khiển và tương tác sâu với hệ điều hành của thiết bị mục tiêu (iOS, macOS, Linux) từ xa thông qua ngôn ngữ Python.

## 1. Kiến trúc hệ thống
Dự án bao gồm hai thành phần hoạt động phối hợp:
*   **Server (C):** Chạy trên thiết bị mục tiêu (ví dụ: iPhone). Nó phơi bày một giao thức cho phép thực thi các hàm C và Objective-C nguyên bản (native) của hệ thống thông qua mạng.
*   **Client (Python):** Chạy trên máy tính điều khiển, cung cấp các API cấp cao để người dùng tương tác với Server một cách dễ dàng, giúp tự động hóa các tác vụ phức tạp mà không cần viết mã C.

---

## 2. Các chức năng chi tiết trên iOS
Dựa trên phân tích mã nguồn, các chức năng nổi bật trên iOS bao gồm:

*   **Gọi hàm Native & Thao tác bộ nhớ:** Đây là cốt lõi của dự án. Bạn có thể gọi bất kỳ hàm nào từ các Framework hệ thống iOS (như `UIKit`, `Foundation`, `CoreFoundation`...) trực tiếp từ Python. Công cụ hỗ trợ khởi tạo đối tượng Objective-C, gọi selector, và đọc/ghi bộ nhớ (`peek`/`poke`) của các tiến trình.
*   **Tự động hóa giao diện (Accessibility):**
    *   Tìm kiếm các phần tử UI (nút bấm, nhãn chữ) theo tên hiển thị (label).
    *   Thực hiện thao tác: Nhấn (press), nhấn giữ (long press), nhập liệu văn bản, cuộn màn hình.
    *   Vẽ khung (highlight) quanh phần tử đang tương tác trên màn hình điện thoại để dễ dàng theo dõi.
*   **Quản lý tiến trình & Trích xuất ứng dụng:**
    *   Liệt kê, khởi chạy hoặc dừng (kill) các ứng dụng qua `SpringBoard` hoặc `BackBoardServices`.
    *   **Dump Decrypted App:** Cho phép giải mã và trích xuất tệp `.ipa` của ứng dụng đang chạy từ bộ nhớ. Đây là tính năng đặc biệt dành cho những người nghiên cứu bảo mật.
*   **Truy xuất thông tin thiết bị (MobileGestalt):** Lấy các thông số phần cứng nhạy cảm như: Số Serial, Chip ID, địa chỉ Bluetooth/WiFi, trạng thái pin, thông tin Baseband, và các tính năng phần cứng được hỗ trợ.
*   **Điều khiển hệ thống:**
    *   **Backlight:** Điều chỉnh độ sáng màn hình.
    *   **SpringBoard:** Kiểm tra trạng thái khóa màn hình (lock) và mật khẩu (passcode).
    *   **AMFI:** Bật/tắt chế độ Developer Mode.
    *   **Lockdown:** Quản lý các bản ghi ghép nối (pair records) của thiết bị.
*   **Giao tiếp & Mạng:**
    *   **WiFi:** Quét các mạng xung quanh, kết nối hoặc ngắt kết nối WiFi.
    *   **Telephony:** Thực hiện cuộc gọi, gửi tin nhắn SMS, và quản lý các giao dịch cuộc gọi qua `CallKit`.
*   **Chụp ảnh màn hình:** Chụp ảnh màn hình thiết bị và gửi về máy tính dưới định dạng PNG.

---

## 3. Các ứng dụng thực tế
Mã nguồn này thường được áp dụng trong các lĩnh vực:

1.  **Kiểm thử tự động (QA Automation):**
    *   Xây dựng kịch bản kiểm thử UI tự động trên thiết bị thật với quyền hạn cao hơn hẳn các công cụ chuẩn như Appium/XCUITest (ví dụ: tự động nhấn vào các thông báo hệ thống hoặc thay đổi cài đặt phần cứng).
    *   Kiểm tra sự ổn định của ứng dụng trong các điều kiện mạng và pin khác nhau.

2.  **Nghiên cứu bảo mật & Reverse Engineering:**
    *   Phân tích hành vi của các API hệ thống.
    *   Giải mã ứng dụng (App dumping) để phân tích mã nguồn và tìm kiếm lỗ hổng.
    *   Can thiệp vào dữ liệu trong bộ nhớ của các tiến trình đang chạy.

3.  **Phát triển và Thử nghiệm nhanh:**
    *   Thử nghiệm các hàm API của iOS/macOS bằng Python ngay lập tức mà không cần viết, biên dịch và cài đặt ứng dụng qua Xcode.

4.  **Điều gia số (Digital Forensics):**
    *   Truy xuất các thông tin chi tiết về phần cứng, lịch sử kết nối mạng, và các báo cáo lỗi (crash reports) từ thiết bị.

---

## 4. Cách triển khai và kết nối (Không dùng USB)
Mặc dù việc sử dụng USB thông qua `usbmuxd` (tunneling) là cách phổ biến và ổn định nhất, bạn hoàn toàn có thể kết nối **không dây** thông qua mạng WiFi:

### Yêu cầu:
1.  **Cùng mạng nội bộ:** Máy tính chạy Client và iPhone chạy Server phải kết nối cùng một mạng WiFi.
2.  **Địa chỉ IP:** Bạn cần biết địa chỉ IP của iPhone (vào Cài đặt > WiFi > Nhấn vào chữ (i) bên cạnh mạng đang kết nối).
3.  **Quyền truy cập mạng:** iPhone phải được Jailbreak để chạy `rpcserver`.

### Cách thực hiện:
1.  **Chạy Server trên iPhone:**
    Mở Terminal trên iPhone (qua SSH hoặc ứng dụng terminal như NewTerm) và chạy:
    ```bash
    ./rpcserver -p 5910 -o stdout
    ```
2.  **Kết nối từ Client (Python):**
    Thay vì kết nối tới `127.0.0.1`, bạn hãy nhập địa chỉ IP thực của iPhone:
    ```python
    from rpcclient.client_manager import ClientManager
    mgr = ClientManager()
    p = mgr.create(hostname="192.168.1.x", port=5910) # Thay x bằng IP của bạn
    ```
    Hoặc qua command line:
    ```bash
    python3 -m rpcclient 192.168.1.x
    ```

### Ưu điểm của kết nối không dây:
*   Không cần cáp vật lý.
*   Tiện lợi khi thiết bị ở xa hoặc đặt trong các hộp thử nghiệm kín.

### Nhược điểm và lưu ý:
*   **Độ trễ:** Kết nối WiFi có thể chậm hơn và kém ổn định hơn so với cáp USB.
*   **Tường lửa (Firewall):** Hãy đảm bảo mạng WiFi của bạn không chặn các cổng nội bộ (như 5910).
*   **Bảo mật:** Bất kỳ ai trong cùng mạng WiFi đều có thể kết nối tới Server nếu họ biết IP và Port, vì Server mặc định không có lớp xác thực mật khẩu.

---
## Lưu ý quan trọng
Để sử dụng toàn bộ sức mạnh của công cụ này trên iOS, thiết bị mục tiêu thường cần được **Jailbreak**.
