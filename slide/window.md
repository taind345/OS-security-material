---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'



# MS-Window

---

## ĐÁNH GIÁ AN TOÀN 

**1. Giới thiệu về Microsoft Windows**

Các phiên bản hệ điều hành Windows có thể được chia thành hai nhóm dựa trên khả năng hỗ trợ an toàn và phân quyền. ==Nhóm thứ nhất bao gồm các hệ điều hành đời đầu== dựa trên nền tảng MS-DOS như Windows 3.x, Windows 95, 98 và Me; các phiên bản này không hỗ trợ cơ chế an toàn và phân quyền người dùng. ==Nhóm thứ hai gồm các hệ điều hành được xây dựng trên kiến trúc mới hoàn toàn==, hỗ trợ an toàn và phân quyền, bao gồm Windows NT (workstation, server), Windows 2000, Windows XP, Vista, Windows 7, Windows 8, Windows 10, Windows 11 và các phiên bản máy chủ tương ứng (Server 2000, 2003, 2008, 2012, 2016, 2019).

Ban đầu, ==MS-Windows được thiết kế hướng đến người dùng máy tính cá nhân riêng lẻ, không có kết nối mạng.== Do đó, vấn đề an toàn không được đặt ra; người dùng tự quản trị hệ thống của mình và tự do cài đặt, chạy phần mềm theo nhu cầu==. Sự bùng nổ của dịch vụ Web đã làm thay đổi cục diện: kết nối mạng trở thành dịch vụ cơ bản==, các hoạt động như ==thư điện tử, duyệt Web và tải phần mềm khiến các điểm yếu cố hữu của Windows dễ dàng bị lộ ra,== bởi hệ điều hành không được thiết kế để đối phó với những mối đe dọa này.

Windows ==áp dụng mô hình mở và mềm dẻo,== ==trao quyền tự quản trị cho người dùng.== ==Đặc điểm này khiến nó trở thành mục tiêu tấn công hấp dẫn==. Trong thời gian dài, Microsoft phản ứng khá chậm chạp trước các mối đe dọa. Tuy nhiên, gần đây hãng đã tập trung khắc phục, đạt được một số thành công trong việc giảm thiểu lỗ hổng nhờ các quy định chặt chẽ hơn trong xây dựng mã chương trình, sử dụng công cụ phân tích mã và thiết lập cấu hình hệ thống an toàn hơn.

**2. Các cơ chế đảm bảo an toàn**

==Windows cung cấp mô hình kiểm soát truy cập tùy chọn== (DAC – Discretionary Access Control) để quản lý trạng thái bảo vệ, ==gán nhãn đối tượng== và chuyển đổi miền bảo vệ. ==Hệ thống bảo vệ này có khả năng mở rộng cao, dễ dàng biểu diễn các quyền truy cập cũng như định danh người dùng.== Tuy nhiên, thực tế cho thấy chính sự cải thiện về tính mở rộng và biểu diễn đã có ảnh hưởng tiêu cực đến tính an toàn tổng thể của hệ thống.

*Chủ thể trong Windows:* Tương tự Unix, mỗi tiến trình được gán một thẻ (token) mô tả định danh an ninh của nó. định danh này bao gồm SID (Security Identifier Descriptor) của người dùng, SID của các nhóm mà người dùng thuộc về, SID bí danh (alias) để hoạt động dưới một định danh khác và danh sách các quyền. Định danh trong Windows gắn liền với người dùng, nhưng thẻ của tiến trình do người dùng đó sở hữu có thể được gán bất kỳ tổ hợp quyền nào.

*Đối tượng cần kiểm soát:* Windows quản lý các đối tượng như file và các đối tượng do chương trình người dùng định nghĩa được thêm vào thư mục động (Active Directory). Từ góc độ kiểm soát truy cập, ==mỗi kiểu đối tượng được xác định thông qua tập các thao tác có thể thực hiện trên nó.== Mô hình Windows hỗ trợ một cách nhìn tổng quát về các thao tác mà đối tượng sở hữu, với hơn 30 thao tác cho mỗi kiểu đối tượng (bao gồm cả những thao tác riêng biệt cho từng kiểu dữ liệu). Ngay với đối tượng file, Windows còn định nghĩa thêm các thao tác như truy cập thuộc tính file hay đồng bộ hóa. ==Các ứng dụng có thể thêm kiểu đối tượng mới và tự định nghĩa các thao tác trên đó.==

*Danh sách kiểm soát truy cập (ACL):* Để đảm bảo an toàn, Windows sử dụng ACL gồm tập các mục kiểm soát truy cập ACE (Access Control Entry). Mỗi ACE mô tả các thao tác mà một SID cụ thể được phép hoặc bị từ chối thực hiện trên đối tượng. Các hoạt động trong ACE được diễn giải dựa trên kiểu của đối tượng. Như vậy, trong Windows, một ACE vừa có thể cho phép vừa có thể từ chối bất kỳ truy cập nào.

**3. Cơ chế xác thực**

Yêu cầu xác thực truy cập được xử lý bởi Bộ tham chiếu an toàn (Security Reference Monitor – SRM), một phần mềm chạy trong nhân hệ điều hành. SRM nhận đầu vào là thẻ của tiến trình, SID của đối tượng và tập thao tác yêu cầu; đầu ra là quyết định chấp nhận hoặc từ chối dựa trên ACL tìm thấy. Do sự tồn tại của quyền từ chối, cách SRM xử lý phức tạp hơn Unix.

Sự khác biệt chủ yếu nằm ở thứ tự duyệt các mục ACE: SRM duyệt lần lượt danh sách ACE cho đến khi gặp một ACE chấp thuận hoặc từ chối. Nếu tìm thấy ACE chấp thuận chứa thao tác cần thiết, yêu cầu được cho phép. Tuy nhiên, nếu gặp một ACE từ chối có chứa thao tác được yêu cầu, toàn bộ yêu cầu sẽ bị từ chối ngay lập tức. Ví dụ, một tiến trình có thể chỉ được phép đọc chứ không được ghi nếu thao tác ghi nằm trong mục bị từ chối.

Các bộ quản lý đối tượng (Object Managers) chịu trách nhiệm ngăn chặn truy cập trái phép. Chúng chạy trong nhân nhưng là những thực thể độc lập, tạo thuận lợi cho việc mô-đun hóa nhưng lại gây khó khăn trong việc đảm bảo tính toàn vẹn của quá trình ngăn chặn. Lý tưởng thì mỗi bộ quản lý đối tượng phải chặn mọi thao tác và xác định chính xác quyền tương ứng, nhưng trong Windows không có quy trình nào đảm bảo điều này một cách chặt chẽ.

Nền tảng tính toán tin cậy của Windows bao gồm toàn bộ dịch vụ hệ thống và các tiến trình chạy dưới định danh đặc quyền như Administrator. Windows cung cấp cơ chế tương tự setuid của Unix/Linux cho phép các dịch vụ chạy với đặc quyền tối thiểu được định trước. Tuy nhiên, lỗ hổng trong các dịch vụ này có thể dẫn đến leo thang đặc quyền. Hơn nữa, do tính phức tạp của mô hình kiểm soát truy cập tùy chọn và thói quen cài đặt phần mềm dễ dàng, người dùng thường xuyên sử dụng tài khoản Administrator, làm tăng nguy cơ mất an toàn.

Ở các phiên bản sau, Microsoft đã mở rộng mô hình để ngăn chặn các chương trình tải từ Internet tự động cập nhật vào hệ thống, bất kể định danh người dùng. Cải tiến này đảm bảo một mức độ toàn vẹn nhất định nhưng chưa thể bảo vệ hoàn toàn. Nó không ngăn được các lời gọi hàm có mục đích xấu hay việc giả mạo các đoạn mã an toàn được nhúng trong các tệp có mức toàn vẹn thấp.

**4. Đánh giá về an toàn của Windows**

*Ưu điểm của mô hình kiểm soát truy cập:* linh hoạt và có khả năng biểu diễn tốt các quyền truy cập. *Nhược điểm:* khó quản trị và nhìn chung kém an toàn hơn so với Unix/Linux.

Việc ngăn chặn truy cập trái phép được giao cho các bộ quản lý đối tượng, nhưng vì Windows là mã đóng nên không thể biết chính xác cơ chế ngăn chặn được thực hiện ở đâu. Hơn nữa, Windows cho phép mở rộng các bộ quản lý đối tượng, dẫn đến nguy cơ tạo thêm những thành phần không an toàn.

Vấn đề phát sinh từ chính cơ chế kiểm soát truy cập tùy chọn (DAC): các tiến trình không tin cậy của người dùng có thể tùy ý sửa đổi quyền truy cập đến dữ liệu của chính người dùng đó. Do đó, không thể thiết lập mục tiêu an toàn thực sự cho dữ liệu người dùng. Thêm vào đó, thói quen dùng tài khoản Administrator khiến mọi khía cạnh của hệ thống bảo vệ đều có thể bị sửa đổi.

Các biện pháp bảo vệ nhân còn nhiều hạn chế. Nhân Windows có thể bị sửa đổi thông qua các mô-đun của nhân. Mặc dù cơ chế đóng dấu đoạn mã có thể dùng để chứng thực mô-đun, nhưng người đóng dấu không nhất thiết là người viết mã, và trách nhiệm tin cậy đổ lên người quản trị – người thường thiếu hiểu biết về các vấn đề an toàn. Nhân cũng không xác định các cách bảo vệ lời gọi hệ thống.

Nền tảng tính toán tin cậy của Windows không thực sự chặt chẽ. Hầu như bất kỳ chương trình nào cũng có thể trở thành một phần của nền tảng tin cậy; các tiến trình khởi chạy từ chúng có thể sửa đổi những chương trình tin cậy khác, làm mất hiệu lực của toàn bộ nền tảng.

Về giao diện lập trình ứng dụng (API), Windows cung cấp các hàm như `CreateRemoteThread`, `OpenProcess`, `WriteProcessMemory` cho phép một tiến trình xâm nhập tiến trình khác (khởi tạo luồng từ xa hoặc chèn mã). Dù các hàm này yêu cầu đặc quyền và có mục đích hợp lệ như gỡ lỗi tiến trình, chúng vẫn có thể bị lợi dụng để phá vỡ cơ chế chống xâm nhập của cơ sở tính toán tin cậy.

Tóm lại, các cơ sở của tính đúng đắn trong Windows không chính tắc. Nền tảng tính toán tin cậy quá lớn và không bị giới hạn, nhân có khả năng mở rộng khiến cho việc đánh giá chính tắc khó đạt kết quả. Mô hình bảo vệ khái quát cho phép mô tả nhiều tổ hợp quyền nhưng lại thiếu những mục tiêu an toàn cụ thể, do đó khó có thể khẳng định hệ thống có an toàn hay không. Nhìn chung, mô hình Windows phức tạp hơn Unix và khả năng mở rộng tùy ý khiến cho việc kiểm chứng an toàn trở nên khó khăn hơn rất nhiều.
# Excalidraw Data

## Text Elements
## Element Links
aXxTCnr9: [[slide/window.md#MS-Window]]

## Embedded Files
beda373caa9ee4dd053b4f4da8ee437d354b3c26: [[Pasted Image 20260527191321_584.png]]

%%
## Drawing
```compressed-json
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

cCwTebUqUMpwhkTKiVIAA===
```
%%