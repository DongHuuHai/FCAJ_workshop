---
title: "Event 3"
date: 2026-01-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch "FCAJ x FPTU: Cloud Mastery 1"

### Thông tin sự kiện

| Mục | Thông tin |
| --- | --- |
| Tên sự kiện | FCAJ x FPTU: Cloud Mastery 1 |
| Thời gian | 09:00 – 12:00, thứ Bảy, 14/11/2026 |
| Địa điểm | Tầng 26, Bitexco Financial Tower, số 2 Hải Triều, phường Bến Nghé, Quận 1, TP. Hồ Chí Minh (văn phòng AWS Việt Nam) |
| Đơn vị tổ chức | First Cloud AI Journey (FCAJ) và Trường Đại học FPT (FPTU) |
| Đăng ký | Qua FPTU Student Portal; số chỗ có hạn và đóng đăng ký khi đủ |
| Vai trò tham gia | Người tham dự / sinh viên FPTU và thực tập sinh |

### Bối cảnh

Cloud Mastery 1 diễn ra vào tuần thứ chín của kỳ thực tập. Lúc này ContractGuard không còn là bản thiết kế trên giấy:
worker đã đọc job từ SQS, pipeline pháp luật đã ghi các Điều vào Supabase và Qdrant, và nhóm đang nối job thật từ hàng
đợi của ứng dụng web. Ở giai đoạn này, câu hỏi đặt ra không còn là "dịch vụ này hoạt động thế nào" mà là "doanh nghiệp
thật có làm như vậy không". Một buổi sáng hỏi đáp mở với chuyên gia AWS là nơi phù hợp để hỏi.

### Mục tiêu sự kiện

* Tạo cơ hội gặp gỡ và kết nối cho sinh viên FPTU.
* Giải thích kiến trúc cloud doanh nghiệp và cách AI vận hành production tại doanh nghiệp.
* Định hướng nghề nghiệp cho sinh viên muốn làm cloud và AI.
* Gắn kết cộng đồng qua minigame và giới thiệu AWS Student Community Day Vietnam 2026.

### Điểm nổi bật

#### 1. Đăng ký và tổ chức

Đây là sự kiện chính thức dành cho sinh viên FPTU, đăng ký qua Student Portal và tổ chức tại văn phòng AWS với số chỗ
giới hạn. Chỗ hết rất nhanh, cho thấy ngày càng nhiều sinh viên quan tâm tới cloud và AI.

#### 2. Không khí tại văn phòng AWS Việt Nam

Phòng kín chỗ, không gian mở giúp dễ trò chuyện với người ở các nhóm và các khóa khác. Nhiều bạn đang làm dự án tương
tự ContractGuard, nên các cuộc nói chuyện giờ nghỉ cũng hữu ích không kém chương trình chính.

#### 3. Phần hỏi đáp không muốn dừng

Hỏi đáp là trung tâm của sự kiện và kéo dài hơn dự kiến rất nhiều. Sinh viên hỏi về:

* **nghề nghiệp và phỏng vấn** – nên ghi gì vào CV, kể về dự án nhóm thế nào, chuẩn bị phỏng vấn kỹ thuật ra sao;
* **chiến lược thực tập** – nên đi sâu một mảng hay học rộng;
* **kiến trúc** – khi nào dùng serverless, khi nào container phù hợp hơn, và triển khai mô hình AI trên production thế nào.

Các diễn giả AWS trả lời bằng ví dụ từ dự án thật thay vì định nghĩa sách vở. Một ý được nhắc nhiều lần là hiếm khi có
một kiến trúc đúng duy nhất: mỗi lựa chọn là sự đánh đổi giữa chi phí, công sức, độ tin cậy và tốc độ, và kỹ sư giỏi là
người giải thích được vì sao mình chọn bên này.

#### 4. Minigame quiz

Sự kiện kết thúc bằng một quiz online với các câu hỏi tình huống. Một câu hỏi cách phân biệt **ứng dụng AI doanh
nghiệp** với **prototype AI học thuật**. Nghe đơn giản, nhưng nó tóm lại cả buổi sáng.

#### 5. Giới thiệu AWS Student Community Day Vietnam 2026

Ban tổ chức giới thiệu AWS Student Community Day Vietnam 2026, một workshop cloud sắp tới dành cho sinh viên.

### Nội dung chính tiếp thu

* **AI doanh nghiệp và AI học thuật giải những bài toán khác nhau.** AI học thuật thường cố đạt độ chính xác cao nhất
  trên một bộ benchmark cố định. AI doanh nghiệp phải giải bài toán kinh doanh trên dữ liệu liên tục thay đổi, và phải
  sẵn sàng, an toàn, mở rộng được, hợp lý về chi phí và giải thích được. Tăng một chút độ chính xác không quan trọng
  bằng một hệ thống khi lỗi thì lỗi an toàn.
* **Kiến trúc là tập hợp các đánh đổi.** Giải thích được vì sao chọn một thiết kế cũng quan trọng như chính thiết kế đó.
* **Gặp cộng đồng trực tiếp giúp hiểu nhà tuyển dụng thực sự cần gì.** Câu hỏi của các bạn sinh viên khác cũng làm lộ ra
  những khía cạnh chưa từng được tính tới.
* **Đặt câu hỏi lấp được khoảng trống mà tự học không lấp được.** Tài liệu giải thích dịch vụ hoạt động thế nào, nhưng
  không phải lúc nào cũng nói khi nào nên dùng hoặc thực tế hay hỏng ở đâu.

### Áp dụng vào dự án

Sự khác biệt giữa AI doanh nghiệp và AI học thuật trở thành một checklist để rà lại ContractGuard:

* **Đầu vào thật, không phải dataset sạch.** Hợp đồng đến dưới dạng PDF, DOCX hoặc ảnh chụp điện thoại. Dịch vụ
  input-processing kiểm tra file, trích văn bản và chạy OCR tiếng Việt trước khi agent nào nhìn thấy.
* **Lỗi rõ ràng thay vì treo.** SQS chuyển tin nhắn sang dead-letter queue sau ba lần nhận thất bại, job lỗi được báo
  cho người dùng là *failed* kèm mã lỗi, và người dùng có thể hủy một phân tích đang chạy.
* **Đúng cả khi tin nhắn bị giao trùng.** SQS có thể giao một tin nhắn hai lần, nên worker giữ lease trong DynamoDB và
  dùng conditional write cùng idempotency key để kết quả này không bao giờ ghi đè kết quả khác.
* **Kết quả giải thích được.** Mỗi phát hiện đi kèm trích dẫn nguyên văn và nguồn pháp luật, điểm số do code có phiên
  bản tính ra. Người dùng thấy được vì sao một điều khoản bị đánh dấu rủi ro.
* **Riêng tư mặc định.** Hợp đồng là dữ liệu nhạy cảm: telemetry không chứa nội dung hợp đồng và quyền IAM được chia
  theo prefix bucket, hàng đợi và bảng.
* **Luôn nghĩ đến chi phí.** Môi trường demo trên AWS chỉ chạy quanh buổi showcase, môi trường staging hằng ngày chạy ở
  nơi khác để tiết kiệm credit.

AWS Student Community Day Vietnam 2026 là bước tiếp theo đã được lên kế hoạch để tiếp tục học sau kỳ thực tập.

### Đánh giá sự kiện

Trong ba sự kiện, đây là dịp thuận lợi nhất để đặt câu hỏi, vì lúc này đã có một dự án thật để hỏi. Việc chuyên gia AWS
bàn cởi mở về các đánh đổi giúp khẳng định một số lựa chọn của nhóm và đặt lại câu hỏi với những lựa chọn khác, nhất là
các phần của ContractGuard vẫn chạy trên một máy duy nhất trong một Availability Zone. Sau sự kiện, nhóm có một danh sách
cải tiến cụ thể và hình dung rõ hơn về cách trình bày dự án.

### Hình ảnh check-in

![Ảnh check-in tại Cloud Mastery 1](/images/4-EventParticipated/event3-checkin.jpg)
