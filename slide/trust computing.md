---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'



# trust computing

Dưới góc độ An toàn thông tin, các slide này đang trình bày sự chuyển dịch từ một **"Hệ thống mở nhưng thiếu an toàn"** sang một **"Hệ thống đóng nhưng tin cậy"** (Trusted Computing).

Dưới đây là giải thích ngắn gọn, trực quan về toàn bộ nội dung lý thuyết này:

### 1. Sơ đồ tư duy tổng quan (Visual Summary)


```
TÍNH TOÁN TIN CẬY (TRUSTED COMPUTING)
├── 1. Vấn đề của máy tính cũ (Kiến trúc mở)
│   ├── Ai cũng có quyền can thiệp, cài cắm phần mềm
│   └── Hậu quả: Dễ nhiễm mã độc, đe dọa mạng lưới, vi phạm bản quyền
├── 2. Giải pháp (Tính toán tin cậy)
│   ├── Kết hợp chặt chẽ giữa Phần cứng (Chip) + Phần mềm
│   └── Ép hệ thống chỉ được phép chạy những hành vi đã được định nghĩa
├── 3. Sáu trụ cột công nghệ
│   ├── Khóa chứng thực (Gắn chết ID vào phần cứng)
│   ├── Vào/ra an toàn (Chống đọc trộm bàn phím/màn hình)
│   ├── Bảo vệ bộ nhớ (Các tiến trình không được nhìn lén nhau)
│   ├── Lưu trữ niêm phong (Chỉ mở khóa dữ liệu khi máy tính an toàn)
│   ├── Chứng thực từ xa (Báo cáo tình trạng an toàn cho server)
│   └── Bên thứ 3 tin cậy (Bảo lãnh tính hợp lệ)
└── 4. Triển khai thực tế
    ├── Thách thức PC: Quá nhiều hãng sản xuất, người dùng hay táy máy
    └── Thành công Mobile: iOS/Android làm rất tốt vì bị khóa chặt từ đầu
```

### 2. Giải thích chi tiết & Ví dụ thực tế

**Vấn đề gốc rễ:**

Máy tính truyền thống (Windows PC) cho bạn quyền làm _Admin_. Bạn có thể tải bất kỳ file `.exe` nào trên mạng về chạy, có thể dùng công cụ can thiệp sâu vào RAM. Điều này rất tuyệt để vọc vạch hệ thống, nhưng lại là thảm họa bảo mật vì mã độc cũng có quyền tương tự.

**Tính toán tin cậy (Trusted Computing) là gì?**

Thay vì chỉ dùng phần mềm diệt virus (rất dễ bị vượt mặt), các nhà thiết kế *nhúng các con chip bảo mật vật lý* (như chip TPM - Trusted Platform Module) thẳng vào bo mạch chủ. Máy tính lúc này sẽ hoạt động theo quy tắc: _"Chỉ những gì được hệ thống chứng nhận là an toàn từ cấp độ phần cứng mới được phép chạy"_.

**Sáu công nghệ chính hoạt động như thế nào? (Ví dụ qua App Ngân hàng)**

Giả sử bạn cài App Ngân hàng lên điện thoại. Trusted Computing bảo vệ bạn bằng cách:

- **Chứng thực từ xa:** Khi bạn mở App, điện thoại tự động gửi một bản báo cáo phần cứng lên Server của Ngân hàng để chứng minh: _"Máy này chưa bị Root/Jailbreak"_.
    
- **Bảo vệ bộ nhớ / Màn che bộ nhớ:** Đảm bảo rằng dù máy bạn vô tình dính mã độc, đoạn mã độc đó cũng không thể rò rỉ vào không gian RAM mà App Ngân hàng đang dùng để trích xuất mật khẩu.
    
- **Vào/ra an toàn:** Khi bạn gõ mật khẩu trên bàn phím ảo, mã phím được truyền trực tiếp bằng một luồng mã hóa an toàn, ngăn chặn mọi ứng dụng Keylogger (ghi lại thao tác phím) chạy ngầm.
    
- **Lưu trữ niêm phong:** Token đăng nhập của bạn được khóa cứng lại. Nó chỉ giải mã nếu điện thoại khởi động lên đúng hệ điều hành gốc, không bị gắn cáp can thiệp bootloader.
    

**Tại sao Thiết bị di động (Mobile) lại làm tốt hơn PC?**

Trên PC, *các linh kiện đến từ hàng trăm hãng khác nhau* (Mainboard Asus, RAM Kingston, Card Nvidia...) *nên rất khó tạo ra một chuẩn bảo mật chung*. Hơn nữa, người dùng PC thường tự ý tắt Windows Defender hoặc tải crack.

Ngược lại, smartphone (như iPhone) là một khối thống nhất. Apple kiểm soát cả phần cứng lẫn hệ điều hành. Người dùng chỉ được tải App từ kho chính chủ và không có quyền Admin can thiệp vào file hệ thống. Do đó, Mobile trở thành ví dụ hoàn hảo và thành công nhất của khái niệm "Tính toán tin cậy".
# Excalidraw Data

## Text Elements
trust computing
 ^wZGjd1Ki

trust system ^lBpO4Ura

hệ thống để thực thi 1 chính sách bảo mật cụ thể ^A4NwZfhf

thực thi bởi ^tJbRHXpP

[[TPM-module nền tảng tính toán tin cậy]] ^J0o4I6dW

## Element Links
80xI1ZId: [[trust computing]]

%%
## Drawing
```compressed-json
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=
```
%%