Nội dung cốt lõi của các slide này giải thích về cơ chế **Khởi động được bảo vệ (Measured Boot)** sử dụng TPM. Nó giải quyết một bài toán hóc búa của hệ thống: _"Làm sao Hệ điều hành biết được máy tính chưa bị nhiễm virus ngay từ lúc máy vừa bật lên, trước cả khi Hệ điều hành kịp thức dậy?"_

Dưới đây là giải thích ngắn gọn, chia thành 3 phần chính kèm ví dụ thực tế.

### 1. Vấn đề của BIOS truyền thống (Slide 73-74)

Khi bạn bấm nút nguồn, Hệ điều hành (Windows/Linux) không chạy ngay. Kẻ chạy đầu tiên là **BIOS** (chương trình cơ sở của Mainboard).

- BIOS có quyền lực tối thượng, nó kiểm tra phần cứng rồi mới "gọi" Hệ điều hành dậy.
    
- **Lỗ hổng:** Nếu một Hacker hoặc Virus (loại siêu độc hại gọi là Bootkit/Rootkit) lây nhiễm vào BIOS, nó sẽ chạy trước cả Windows và các phần mềm diệt Virus. Nó có thể qua mặt mọi hàng rào bảo vệ, khiến Windows tưởng rằng máy tính vẫn đang an toàn.


> [!NOTE] note
> Bios là thằng chạy đầu tiên
> Sau khi chạy nó sẽ check tính toàn toàn vẹn của hệ thống

### 2. Giải pháp: Chuỗi tin cậy TPM (Slide 75-80)

Để chống lại việc BIOS bị cài cắm mã độc, người ta dùng con chip **TPM** để tạo ra một cơ chế **"Đo lường trước khi chạy"**. Quá trình này diễn ra như một cuộc chạy tiếp sức:

1. **Người đầu tiên (CRTM - Điểm neo an toàn nhất):** Một đoạn mã nhỏ xíu được đúc chết trong chip không thể sửa đổi sẽ chạy trước. Nó quét mã (tính mã băm Hash) của anh chạy thứ 2 (BIOS).
    
2. Nó ném kết quả băm này vào **Thanh ghi PCR** trong chip TPM. (Lưu ý: Thanh ghi PCR chỉ cho phép ghi đè một chiều theo công thức `PCR_mới = Hash(PCR_cũ + Hash_mã_mới)`, không thể tua ngược hay xóa).
    
3. Sau khi quét xong, nó mới cho phép anh thứ 2 (BIOS) chạy.
    
4. Anh thứ 2 (BIOS) lại quét mã anh thứ 3 (Trình nạp OS) ➔ Ghi vào PCR ➔ Cho anh thứ 3 chạy.

5. Cứ thế lặp lại cho đến khi nạp xong Hệ điều hành.
    
- **Kết quả:** Cuối quá trình, TPM sẽ có một mã số PCR tổng hợp (Dấu vân tay của toàn bộ chuỗi khởi động). Chỉ cần 1 byte dữ liệu của bất kỳ đoạn mã nào ở giữa bị Virus sửa đổi, mã băm sẽ sai lệch hoàn toàn. Hệ thống phát hiện ra ngay và lập tức khóa máy, ngừng khởi động.
    

> [!NOTE] note
> Nói chung là quy trình chạy như này
> CRTM trong chip -->tính hash thành phần đầu tiên BIOS --> cộng vào PCR
> 					thành phần 2 chạy, tính hash thành phần 3--> cộng vào PCR
> 					.... lặp lại
> 	Cuối cùng check mã PCR 
> 
 

### 3. Windows áp dụng cơ chế này như thế nào? (Slide 83-84)

Windows chia quá trình khởi động thành nhiều pha (từ lúc kiểm tra phần cứng POST, đến nạp ổ đĩa MBR, rồi gọi Boot Manager...).

Điểm đáng chú ý nhất ở Slide 84 là **WinLoad** (Pha nạp các thành phần lõi của Windows). Trong bước này, thành phần được ưu tiên nạp và chạy **sớm nhất ở chế độ đặc quyền** chính là **ELAM (Early Launch Anti-Malware - Trình phòng chống mã độc nạp sớm)** và Trình điều khiển TPM.

- **Tại sao ELAM phải nạp đầu tiên?** Hãy tưởng tượng ELAM là Đội trưởng đội an ninh. Anh ta phải là người bước vào tòa nhà (Hệ thống) đầu tiên khi tòa nhà vừa được TPM chứng thực là "sạch sẽ". Đội trưởng sẽ đứng ở cửa, chặn và kiểm tra thẻ của tất cả các nhân viên (các Driver âm thanh, card hình, mạng...) trước khi cho họ vào. Nếu để Driver khác nạp trước ELAM, một Driver chứa mã độc có thể kịp thời "ẩn mình" khiến đội an ninh không tìm thấy.
    

