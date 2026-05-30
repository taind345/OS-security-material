**CHƯƠNG 3: AN TOÀN CÁC DỊCH VỤ CƠ BẢN CỦA HỆ ĐIỀU HÀNH**
**MÔ-ĐUN AN TOÀN CHO LINUX (LSM – LINUX SECURITY MODULES)**

## **1. Giới thiệu**
### -Kiến trúc 2 phần (Giao tiếp & Mô-đun)

LSM không tự mình quy định các luật lệ bảo mật. Nó đóng vai trò là một **"Bộ giám sát tham chiếu" (Reference Monitor)** linh hoạt, được chia làm 2 phần:

- **Giao tiếp bộ giám sát (LSM Hooks<mark style="background:#d3f8b6">):** Đây là các "trạm kiểm soát" được đặt sẵn tại các điểm yết hầu của Kernel.</mark> Bất cứ khi nào một phần mềm muốn mở file, tạo kết nối mạng hay sửa bộ nhớ, nó <mark style="background:#d3f8b6">đều phải đi qua trạm kiểm soát này.</mark>
    
- **Các Mô-đun (LSM Modules):** <mark style="background:#d3f8b6">Đây là các "nhân viên bảo vệ" giữ cuốn sổ nội quy</mark>. Khi phần mềm đi qua trạm kiểm soát, Kernel sẽ đưa thông tin cho nhân viên bảo vệ này để quyết định xem hành vi đó có bị cấm hay không. Các mô-đun nổi tiếng nhất hiện nay là **SELinux** và **AppArmor**.
    

### - Ba mục tiêu thiết kế cốt lõi

- **Tính khái quát (Plug-and-play):** LSM cho phép quản trị viên <mark style="background:#d3f8b6">tự do "tháo lắp" các mô hình an toàn khác nhau.</mark> Bạn thích dùng AppArmor hay SELinux thì chỉ việc nạp mô-đun đó vào, không cần phải đập đi xây lại toàn bộ nhân Linux.
    
- **Đơn giản và hiệu năng cao:** Các trạm kiểm soát (hook)<mark style="background:#d3f8b6"> phải cực kỳ tối ưu.</mark> Chúng <mark style="background:#d3f8b6">không được làm chậm quá trình xử lý </mark>hàng triệu gói tin hay file đang diễn ra liên tục trên hệ thống.
    
- **Hỗ trợ chuẩn POSIX.1e (Capabilities):** Đây là<mark style="background:#d3f8b6"> cơ chế chia nhỏ quyền lực</mark>. <mark style="background:#d3f8b6">Thay vì cấp toàn quyền Root</mark> cho một công cụ kiểm tra mạng, LSM hỗ trợ <mark style="background:#d3f8b6">cấp đúng một "Năng lực"  nhỏ bé</mark>, ví dụ chỉ cho phép phần mềm đó tạo gói tin mạng thô (`CAP_NET_RAW`), hạn chế tối đa rủi ro nếu ứng dụng bị khai thác lỗ hổng.
## **2. Triển khai**

### -Định nghĩa giao tiếp (Tạo ra các "Đường dây nóng" - LSM Hooks)

- **Bản chất:** Giao tiếp LSM thực chất là một danh sách hơn 150 **con trỏ hàm (function pointers)**.
    
- **Ví dụ dễ hiểu:** Hãy tưởng tượng đây là một "Danh bạ điện thoại nội bộ" ==gồm hơn 150 số đường dây nóng== (gọi là các **LSM Hooks**). ==Mỗi số điện thoại phụ trách một tình huống an ninh khác nhau:== số để xin phép mở file, số để xin phép kết nối mạng, số để xin đổi nhãn bảo mật... Khi có bất kỳ ứng dụng nào muốn làm các việc trên, Kernel sẽ tự động bốc máy gọi vào đường dây nóng tương ứng để hỏi ý kiến mô-đun an ninh.
    

### -Bố trí giao tiếp (Xây trạm kiểm soát ở đâu cho khỏi lọt lới?)

<mark style="background:#d3f8b6">Đây là khâu đau đầu nhất của những người tạo ra LSM</mark>==: Xác định xem phải đặt các "trạm kiểm soát" (Hook) ở dòng code nào trong lõi Kernel.==

- **Vấn đề phức tạp:** Đoạn văn lấy ví dụ về việc mở file. Khi bạn muốn mở file `/etc/ssh/config`, thao tác này không phải diễn ra trong 1 bước. Hệ thống phải lần mò: Mở thư mục gốc `/` ➔ Mở thư mục `etc/` ➔ Mở thư mục `ssh/` ➔ Kiểm tra xem nó có phải là đường dẫn ảo (symlink) không ➔ Mở file `config`.
    
- **Giải pháp:** Nếu chỉ đặt một chốt bảo vệ ở cửa cuối cùng thì hacker có thể lợi dụng các bước trung gian (như tráo symlink ở thư mục `/tmp` như bài học TOCTTOU ở phần trước). Do đó, các lập trình viên Linux phải **đặt móc (hook) thủ công bằng tay (inline)** vào từng khâu, ==từng bước nhỏ một trong mã nguồn của Kernel để đảm bảo không có bất kỳ kẽ hở nào==.
    

### - Triển khai bộ giám sát (Thuê "Đội bảo vệ" - LSM Modules)

Sau khi đã đi dây và lắp đặt xong các Trạm kiểm soát (Hooks), bạn cần nạp các Mô-đun (Modules - đóng vai trò là lực lượng bảo vệ) vào để hệ thống hoạt động. Tùy nhu cầu mà bạn chọn loại mô-đun:

- **AppArmor:** * _Đặc điểm:_ Chuyên trị các mối đe dọa từ môi trường Internet.
    
    - _Cách hoạt động:_ Nó mặc định coi Internet là nguồn độc hại duy nhất.<mark style="background:#d3f8b6"> Nó sẽ mặc cho các dịch vụ mạng (như Web Server, Mail Server) một chiếc "áo khoác bó"</mark> (chính sách hạn chế). Kể cả khi Web Server bị hacker chiếm quyền (do tràn bộ đệm), hacker cũng chỉ quậy phá được trong phạm vi cái áo khoác đó, không thể làm sập toàn bộ máy chủ.
        
- **SELinux (Security-Enhanced Linux):**
    
    - _Đặc điểm:_ "Trùm cuối", cực kỳ mạnh mẽ, khắt khe và chi tiết. Đây chính là lý do lớn nhất khiến khung LSM được sinh ra.
        
    - _Cách hoạt động:_ <mark style="background:#d3f8b6">Kiểm soát truy cập bắt buộc (MAC) cực sâu</mark>. Quản lý theo từng Vai trò (RBAC) và Mức độ bảo mật.<mark style="background:#d3f8b6"> Nó ép tất cả các tiến trình phải tuân thủ nguyên tắc "Đặc quyền tối thiểu" (chỉ được cấp quyền vừa đủ để làm việc, không hơn).</mark>
        
- **IDS (Hệ thống phát hiện xâm nhập):** * Tập trung vào việc giám sát và chặn truy cập dựa trên danh sách các file được phép.
    
- **Danh sách năng lực POSIX (POSIX Capabilities):**
    
    - _Bối cảnh:_ Thay vì dùng quyền "Root" (toàn quyền sinh sát) cực kỳ nguy hiểm<mark style="background:#d3f8b6">, Linux chia nhỏ quyền Root ra thành hàng chục "Năng lực" (Capabilities) nhỏ bé</mark>.
        
    - _Sự cải tiến:_ Trước đây, chức năng này bị hàn cứng vào lõi Linux. Nhờ có LSM, người ta đã tách nó ra thành một mô-đun riêng biệt. Giờ đây, nếu bạn không thích dùng, bạn có thể "rút phích cắm" tháo nó ra khỏi Kernel một cách nhẹ nhàng.
## **3. Đánh giá**

### -Tính ngăn chặn đầy đủ (Complete Mediation) – "Có bỏ sót cái lỗ hổng nào không?"

- **Vấn đề:** Ở phần trước, chúng ta biết các "trạm kiểm soát" (LSM Hook) được lập trình viên **đặt thủ công** vào mã nguồn. Mà làm thủ công thì rất dễ bỏ sót (quên đặt chốt ở một ngách nhỏ nào đó).
    
- **Kiểm chứng:** Để chắc chắn, họ đã dùng các công cụ tự động quét toàn bộ mã nguồn xem có dữ liệu nhạy cảm nào lọt ra ngoài mà không qua LSM Hook không.
    
- **Kết quả:** Các lỗi bỏ sót đã được tìm thấy và vá lại. Một tin mừng là từ khi triển khai ổn định đến nay, cộng đồng chưa phát hiện thêm bất kỳ cánh cửa nào bị "quên khóa" nữa.
    

### -Tính đúng đắn (Correctness) – "Các chốt chặn có hoạt động đúng 100% không?"

- **Sự thật phũ phàng:** Đảm bảo mọi cửa đều có bảo vệ là một chuyện, nhưng bảo vệ có làm đúng quy trình không lại là chuyện khác. Việc chứng minh lõi Linux không có bug là **bất khả thi**.
    
- **Nguyên nhân:** Lõi Linux (Kernel) quá khổng lồ, được viết bằng ngôn ngữ C (ngôn ngữ không an toàn về mặt bộ nhớ) và do hàng chục ngàn người cùng viết.
    
- **Tiêu chuẩn EAL4:** Linux từng đạt chứng chỉ EAL4 (một chuẩn bảo mật quốc tế rất uy tín). Tuy nhiên, chứng chỉ này chỉ đánh giá dựa trên **bản vẽ thiết kế** (tài liệu cấp thấp). Còn việc ép hàng triệu dòng code thực tế chạy chuẩn xác 100% như bản vẽ là điều không ai dám khẳng định.
    

### -Chính sách SELinux – "Cuốn luật lệ thép nhưng cẩn thận giao nhầm quyền"

- **Sức mạnh:** SELinux <mark style="background:#d3f8b6">cung cấp một bộ luật khắt khe, định nghĩa chính xác ai được làm gì, luồng dữ liệu chảy từ đâu đến đâu</mark>. Nó<mark style="background:#d3f8b6"> chia hệ thống thành nhiều mức độ an toàn</mark> (Multi-level security).
    
- **Điểm yếu ở con người:** Hệ thống do SELinux quản lý rất an toàn, <mark style="background:#d3f8b6">nhưng nó có một tử huyệt:</mark> **Mã tin cậy (Trusted code)**. <u>Nếu người quản trị hệ thống quá tin tưởng, cấp đặc quyền cho một phần mềm mà phần mềm đó lại được viết quá cẩu thả, hệ thống vẫn sẽ bị thủng từ bên trong</u>.
    

### 💡 Ví dụ thực tế: An ninh của một Ngân hàng Quốc gia

- **Tính ngăn chặn đầy đủ:** Ngân hàng rà soát lại bản vẽ, đảm bảo **mọi lối ra vào** (cửa chính, cửa sổ, ống thông gió) đều có nhân viên an ninh đứng gác. Đã test kỹ, không sót một lỗ hổng vật lý nào.
    
- **Tính đúng đắn:** Liệu các nhân viên an ninh có bao giờ ngủ gật, nhận hối lộ hay nhầm lẫn nghiệp vụ không? Rất khó đảm bảo 100% vì hệ thống do con người vận hành. Ngân hàng có được cấp chứng chỉ "Đạt chuẩn an ninh ISO" (như EAL4) thì rủi ro sai sót thực tế vẫn luôn tồn tại.
    
- **Chính sách SELinux:** Quy định ngân hàng ghi rõ: _"Nhân viên quầy không được vào kho tiền"_. Luật rất chặt. Nhưng nếu Tổng giám đốc lại giao "Thẻ VIP vượt mọi cửa" (Trusted code) cho một nhân viên biến chất, ngân hàng vẫn bị trộm tiền như thường. Lỗi lúc này không do hệ thống cửa, mà do người quản lý đã tin nhầm đối tượng.