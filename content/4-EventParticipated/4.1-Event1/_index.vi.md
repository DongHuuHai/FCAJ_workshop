---
title: "Event 1"
date: 2026-01-01
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch "Buildrathon Kickoff: Code the Future with CMC Global"

### Thông tin sự kiện

| Mục | Thông tin |
| --- | --- |
| Tên sự kiện | Buildrathon Kickoff: Code the Future with CMC Global |
| Thời gian | 09:00 – 12:00, thứ Bảy, 26/09/2026 |
| Địa điểm | Tầng 26, Bitexco Financial Tower, 45 Ngô Đức Kế, phường Bến Nghé, Quận 1, TP. Hồ Chí Minh (văn phòng AWS Việt Nam) |
| Đơn vị tổ chức | Cộng đồng First Cloud AI Journey (FCAJ) và CMC Global |
| Vai trò tham gia | Người tham dự |

### Diễn giả và khách mời

* **Anh Huỳnh Hoàng Long** – dẫn chương trình, quản trị viên cộng đồng FCAJ
* **Các chuyên gia Cloud và AI của CMC Global** – solution architect và trưởng nhóm kỹ thuật
* **Đội ngũ mentor kỹ thuật** – hỗ trợ người tham dự trong phần thực hành

### Bối cảnh

Buổi kickoff diễn ra vào cuối tuần thứ hai của kỳ thực tập. Khi đó nhóm ContractGuard vừa đọc xong đặc tả dự án và
chuẩn bị thiết kế luồng ba agent (phân loại, chấm rủi ro và khuyến nghị). Việc gọi mô hình ngôn ngữ từ code đã quen
thuộc, nhưng còn hai câu hỏi chưa rõ: một "agent" khác một prompt dài ở điểm nào, và doanh nghiệp đưa agent vào chạy
thật ra sao. Sự kiện trả lời đúng những câu hỏi này qua một buổi sáng về Generative AI và agentic AI trên AWS, một talk
show định hướng nghề nghiệp và một thử thách thực hành. Đây cũng là buổi mở màn của Buildrathon, cho thấy mức độ mà các
đội khác đang hướng tới.

### Mục tiêu sự kiện

* Giới thiệu hạ tầng AWS phía sau các kiến trúc Generative AI và agentic AI.
* Hướng dẫn người tham dự xây một AI Agent đầu tiên.
* Chia sẻ định hướng nghề nghiệp từ lãnh đạo CMC Global qua talk show.
* Kết nối sinh viên và lập đội cho các vòng tiếp theo của Buildrathon.

### Các phần chính

#### 1. Generative AI và AI Agent trong bài toán doanh nghiệp

Phần đầu bắt đầu từ hạ tầng: một ứng dụng AI không chỉ là mô hình, mà còn là phần tính toán để chạy nó, nơi lưu dữ
liệu, mạng để cô lập và lớp định danh quyết định ai được gọi gì. Sau đó các diễn giả giải thích sự chuyển dịch từ
**gọi LLM một lần** sang **agentic AI**. Một prompt trả lời một câu hỏi rồi dừng. Một agent nhận mục tiêu, tự lập kế
hoạch nhiều bước, quyết định gọi công cụ hay API nào ở mỗi bước, đọc kết quả và tiếp tục cho tới khi đạt mục tiêu
hoặc phải dừng lại.

CMC Global chia sẻ các case study dùng agent để tự động hóa một phần vận hành doanh nghiệp. Điểm chung của mọi ví dụ là
ranh giới rõ ràng: agent chỉ được đọc một số dữ liệu và gọi một số API nhất định, và con người hoặc một quy tắc kiểm
tra kết quả trước khi nó tác động thật. Agent mạnh, nhưng không bao giờ được thả không giới hạn.

#### 2. Talk show: Phát triển sự nghiệp trong thời đại Cloud và Generative AI

Talk show là phần thẳng thắn nhất của buổi sáng. Khách mời xem AI là công cụ khuếch đại năng lực sẵn có: kỹ sư giỏi
dùng AI sẽ nhanh hơn rất nhiều, còn người thiếu nền tảng chỉ viết code sai nhanh hơn. Kiến thức khoa học máy tính, hiểu
biết về cloud và khả năng đọc, debug một hệ thống vẫn là thứ tạo khác biệt.

Khách mời cũng nêu những điều CMC Global tìm ở thực tập sinh và sinh viên mới ra trường:

* thái độ chủ động – biết hỏi và nhận trách nhiệm thay vì ngồi chờ việc;
* nền tảng cloud và dữ liệu, không chỉ giỏi một framework;
* khả năng thích nghi, vì công cụ thay đổi vài tháng một lần;
* dự án thực tế có thể giải thích sâu khi phỏng vấn.

Cuối cùng, một lộ trình được gợi ý: bắt đầu từ nền tảng (mạng, Linux, một ngôn ngữ lập trình), chuyển sang dịch vụ
cloud và dữ liệu, rồi tới xây dựng và vận hành hệ thống AI trên production.

#### 3. Thực hành: AI Agent Challenge

Trong phần thử thách, người tham dự xây một AI Agent nhỏ trên AWS ngay tại chỗ. Bài tập gồm ba phần:

1. **Prompt engineering:** viết chỉ dẫn xác định vai trò, nhiệm vụ và giới hạn của agent.
2. **RAG với Knowledge Base:** nối agent với một bộ tài liệu để nó trả lời từ dữ liệu thật thay vì đoán. Khi chưa có
   knowledge base, agent trả lời sai mà rất tự tin; khi có, câu trả lời chỉ ra được nguồn.
3. **Action Group:** mô tả một API để agent tự quyết định khi nào gọi và truyền tham số gì.

Các mentor đi quanh các bàn và hỗ trợ debug trực tiếp. Phần lớn lỗi không nằm ở mô hình mà ở phân quyền, mô tả tham
số chưa chính xác hoặc knowledge base chưa đồng bộ xong.

#### 4. Ice-breaking và networking

Phần cuối là kết nối. Sinh viên từ nhiều ngành và nhiều trường trò chuyện với kỹ sư CMC Global và cộng đồng FCAJ, các
đội đa lĩnh vực được hình thành cho những vòng tiếp theo của Buildrathon.

### Nội dung chính tiếp thu

* **AI không thay thế con người, nhưng người biết dùng AI và hiểu cloud sẽ tiến nhanh hơn.** Việc học cần bao quát
  không chỉ mô hình mà cả hệ thống xung quanh nó.
* **Giá trị của một công việc không chỉ là lương.** Mối quan hệ, kinh nghiệm thực tế và cơ hội làm hệ thống lớn cũng
  định hình sự nghiệp không kém.
* **Một AI agent chạy production gồm vài thành phần rõ ràng:** foundation model, knowledge base, công cụ mà nó gọi
  được (function calling) và guardrails giới hạn những gì nó được làm. Mỗi thành phần có thể kiểm thử riêng.
* **Prompt có cấu trúc và RAG giúp kết quả ổn định hơn.** Mô hình cần được yêu cầu trả lời dựa trên bằng chứng, và hệ
  thống phải kiểm tra được bằng chứng đó.

### Áp dụng vào dự án

Sự kiện đến đúng lúc với ContractGuard, và nhiều ý tưởng được đưa thẳng vào thiết kế:

* **Mỗi agent một việc hẹp.** ContractGuard chia việc phân tích cho ba agent: Agent 1 tách và phân loại điều khoản,
  Agent 2 đối chiếu quy tắc rủi ro và tra căn cứ pháp luật Việt Nam, Agent 3 viết khuyến nghị và điều khoản sửa lại.
  Buổi chia sẻ khẳng định agent nhỏ, tập trung thì dễ viết prompt, dễ kiểm thử và dễ debug hơn một agent lớn.
* **Cùng một khung prompt.** Prompt của mọi agent được viết theo cùng một khung: vai trò, chỉ dẫn, ngữ cảnh và ràng
  buộc, bằng cả tiếng Việt và tiếng Anh.
* **Không tin mô hình một cách mù quáng.** Phần demo cho thấy agent bịa câu trả lời dễ thế nào khi thiếu bằng chứng.
  Trong ContractGuard, code kiểm tra mọi trích dẫn agent trả về phải là chuỗi con nguyên văn của điều khoản, phát
  hiện trích sai bị loại bỏ, và điểm rủi ro do code có phiên bản tính ra, không bao giờ do mô hình.
* **Công cụ có giới hạn.** Agent 2 và 3 chỉ truy cập kho pháp luật qua một MCP gateway chỉ đọc, giống ý tưởng Action
  Group trong buổi thực hành: agent được gọi công cụ, nhưng chỉ những công cụ được phép.
* **Luyện tập liên tục.** Các lab của FCAJ tiếp tục được thực hiện trước mỗi mốc dự án để phần hạ tầng không làm chậm nhóm.

### Đánh giá sự kiện

Phần chia sẻ của các diễn giả CMC Global và anh Long mang lại góc nhìn thực tế về cách doanh nghiệp đang dùng AI agent,
khác hẳn các demo thường thấy trên mạng. Phần tự xây agent tại chỗ, có mentor debug cùng, là phần giá trị nhất của buổi
sáng, vì các lỗi gặp phải mang lại nhiều bài học hơn những phần chạy được ngay lần đầu. Không gian tầng 26 thoải mái và
tạo nhiều cơ hội kết nối với sinh viên cùng học cloud và AI. Sau sự kiện, nhóm có hình dung rõ hơn về thứ cần xây và lý
do phải xây như vậy.

### Hình ảnh check-in

![Ảnh check-in tại Buildrathon Kickoff](/images/4-EventParticipated/event1-checkin.jpg)
