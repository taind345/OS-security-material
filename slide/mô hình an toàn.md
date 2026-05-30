Đoạn tài liệu này giới thiệu khái niệm nền tảng trong thiết kế An toàn thông tin: **Mô hình an toàn (Security Model)**.

Bản chất của các slide này là làm rõ sự khác biệt và mối liên hệ giữa 3 khái niệm: **Chính sách (Policy) -> Mô hình (Model) -> Hệ thống thực tế (System)**.

Để bạn dễ hình dung nhất, hãy tưởng tượng việc bảo mật một hệ điều hành giống hệt như việc **xây dựng hệ thống an ninh cho một Ngân hàng**. Dưới đây là giải thích chi tiết:

### 1. Phân biệt Chính sách và Mô hình (Slide 3 & 4)

- **Chính sách an toàn (Security Policy) = "Nghị quyết của Giám đốc"**
    
    - Nó là những mục tiêu **trừu tượng**, viết bằng ngôn ngữ con người.
        
    - _Ví dụ:_ "Khách hàng không được phép đi vào kho tiền", "Chỉ Giám đốc mới được xem sổ sách mật".
        
- **Mô hình an toàn (Security Model) = "Bản vẽ kỹ thuật của Kỹ sư"**
    
    - Máy tính không hiểu được các câu nói trừu tượng của Giám đốc. Mô hình an toàn ra đời để làm **cầu nối**. Nó<u> dịch "Nghị quyết" thành các biểu tượng toán học, quy tắc logic và cấu trúc dữ liệu.</u>
        
    - _Ví dụ:_ Nó biến câu nói trên thành quy tắc: `NẾU [User_Role = "Khách"] VÀ [Resource = "Kho_Tiền"] THÌ [Action = Bị_Từ_Chối]`.
        
- **Quy trình biến đổi:** Ý tưởng <u>(Chính sách)</u> ➔ Ký hiệu toán học/Quy tắc logic (Mô hình) ➔ Sơ đồ hệ thống ➔ Dòng code lập trình thực tế.

**NOTE**
- [ ] <u>chính sách an toàn</u>: là lý thuyết 
	- [ ] ==> <u>mô hình an toàn</u> áp rule cho máy tính sao cho nó khớp với chính sách trên
	- [ ] 

### 2. Hai mục tiêu bảo vệ và Phân loại Mô hình (Slide 5)

Mô hình an toàn thường sinh ra để bảo vệ 2 thứ cốt lõi:

1. **Tính bí mật (Confidentiality):** Không cho người trái phép _đọc_ được dữ liệu.
    
2. **Tính toàn vẹn (Integrity):** Không cho người trái phép _sửa/xóa_ dữ liệu.
    

Tùy vào độ nghiêm ngặt, người ta chia làm 2 loại mô hình:

- **Mô hình chính tắc (Formal):** Dùng toán học cực kỳ chặt chẽ để chứng minh hệ thống không có lỗ hổng (Ví dụ: Mô hình _Bell-LaPadula_ chuyên dùng cho Quân đội, tình báo).
    
- **Mô hình phi chính tắc (Informal):** Dùng các khung quy tắc linh hoạt, tập trung vào quy trình thực tế hơn là chứng minh toán học (Ví dụ: Mô hình _Clark-Wilson_ thường dùng cho Ngân hàng, Doanh nghiệp).

**NOTE**
- [ ] có 2 loại mô hình
	- [ ] formal
		- [ ] chứng minh toán học chặt chẽ
	- [ ] informal
		- [ ] gắn với thực tế,sai thì sửa

### 3. Bốn "Tiêu chuẩn vàng" của một Mô hình an toàn (Slide 6 - 9)

Một bản thiết kế (mô hình) được coi là tốt nếu nó thỏa mãn 4 đặc trưng sau:

- **1. Chính xác và rõ ràng:** Bản vẽ không được phép mập mờ. Với hệ thống tối mật, nó phải được diễn giải bằng Toán học. Với hệ thống dân sự thông thường, có thể dùng lời văn, nhưng tuyệt đối không được gây hiểu nhầm.
    
- **2. Đơn giản, khái quát và dễ hiểu:** Đây là tiêu chí cực kỳ quan trọng. Nếu bản vẽ quá phức tạp, lập trình viên sẽ code sai, và người dùng cuối cũng không hiểu để mà tuân thủ. Một mô hình toán học siêu phàm nhưng không ai hiểu được thì cũng là đồ bỏ đi.
    
- **3. Căn bản/Cơ sở:** Tính năng bảo mật không được làm "tê liệt" hệ thống. (Ví dụ: Bạn muốn bảo vệ công ty nên lắp 10 lớp cửa thép, khiến nhân viên mất 2 tiếng mỗi sáng chỉ để mở cửa vào làm việc ➔ Mô hình này đã vi phạm tính "cơ bản" vì nó hạn chế chức năng hoạt động bình thường một cách thái quá).
    
- **4. Thể hiện rõ ràng chính sách:** Bản vẽ kỹ thuật phải bám sát 100% Nghị quyết ban đầu của Giám đốc. Không được tự ý thêm thắt các luật lệ thừa thãi, cũng không được bỏ sót bất kỳ yêu cầu thiết yếu nào.

**NOTE**
- [ ] yêu cầu của mô hình an toàn:
	- [ ] rõ ràng, chính xác: chứng minh bằng toán học...
	- [ ] càng đơn giản, càng tốt..
	- [ ] các tính năng ko được gây ảnh hưởng tới các thành phần hệ thống
		- [ ] tính năng xác thức quá nhiều bước, xử lý quá nhiều khiến hệ thống chậm
	- [ ] Bám sát cái <u>chính sách an toàn</u>

