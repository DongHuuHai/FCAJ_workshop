---
title: "Tự đánh giá"
date: 2026-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Phần này đánh giá kỳ thực tập tại **Công ty TNHH Amazon Web Services Việt Nam** (chương trình First Cloud AI Journey)
từ **14/09/2026** đến **14/12/2026**, trong đó thực tập sinh tham gia dự án **ContractGuard – phân tích rủi ro hợp đồng
bằng AI trên AWS** với vai trò xây dựng hệ thống AI (model).

### Tổng quan kỳ thực tập

Khi bắt đầu, điện toán đám mây chủ yếu được hiểu là "một máy chủ ở đâu đó". Đến cuối kỳ, thực tập sinh đã giải thích
được vì sao một hệ thống được chia như vậy, và điều gì sẽ hỏng nếu bỏ đi một phần. ContractGuard gồm hai phần ở hai tài
khoản AWS: ứng dụng web (React trên S3 và CloudFront, API ASP.NET Core trên ECS Fargate) và hệ thống AI với ba agent
chạy trong private subnet. Hai phần không bao giờ gọi trực tiếp nhau; chúng chỉ trao đổi yêu cầu và kết quả qua Amazon
S3 và Amazon SQS với IAM liên tài khoản. Hiểu được lý do của thiết kế này là sợi chỉ xuyên suốt kỳ thực tập.

Quá trình tiến bộ đi qua ba giai đoạn:

1. **Tuần 1–2 – nền tảng.** Học IAM, VPC, EC2, S3, SQS và DynamoDB qua các lab FCAJ, đọc đặc tả ContractGuard và giao
   thức giữa phần web và phần AI.
2. **Tuần 3–10 – xây dựng hệ thống AI.** Công việc gồm thiết kế luồng ba agent, tiền xử lý tài liệu, worker xử lý bất
   đồng bộ qua hàng đợi, phân quyền IAM theo prefix bucket, hàng đợi và bảng, container, pipeline RAG pháp luật, prompt
   và chấm điểm, rồi nối với hàng đợi của ứng dụng web. Những tuần nhóm web làm phần của mình được dùng để kiểm thử
   model và học thêm dịch vụ. Đây là giai đoạn mắc nhiều lỗi nhất và cũng học được nhiều nhất, phần lớn nhờ
   CloudWatch Logs và trace trên Langfuse.
3. **Tuần 11–12 – triển khai và kết thúc.** Dựng VPC cô lập, triển khai stack AI lên EC2, viết report và tài liệu
   workshop song ngữ; nộp report ngày 30/11/2026, sau đó rà soát và dọn dẹp tài nguyên AWS.

Trong suốt kỳ thực tập, nội quy văn phòng được tuân thủ, các sự kiện cộng đồng AWS tại Bitexco được tham gia đầy đủ và
worklog được ghi trung thực mỗi tuần, kể cả những tuần công việc không diễn ra như kế hoạch.

### Bảng tự đánh giá

| STT | Tiêu chí | Tốt | Khá | Trung bình | Nhận xét |
| --- | --- | --- | --- | --- | --- |
| 1 | **Kiến thức và kỹ năng chuyên môn** | ☐ | ✅ | ☐ | Nắm được các dịch vụ AWS chính của dự án; mạng và bảo mật cần sâu hơn |
| 2 | **Khả năng học hỏi** | ✅ | ☐ | ☐ | Tiếp thu nhanh SQS, ECS Fargate, VPC Endpoint và RAG qua lab và tài liệu |
| 3 | **Chủ động** | ☐ | ✅ | ☐ | Tự nhận việc, nhưng đôi khi hỏi hỗ trợ quá muộn |
| 4 | **Tinh thần trách nhiệm** | ✅ | ☐ | ☐ | Hoàn thành việc được giao đúng hạn và tự sửa lỗi phát sinh |
| 5 | **Kỷ luật** | ✅ | ☐ | ☐ | Tuân thủ đều đặn giờ giấc, nội quy và worklog hằng tuần |
| 6 | **Tư duy cầu tiến** | ☐ | ✅ | ☐ | Sẵn sàng nhận góp ý; thiết kế được thay đổi khi nhóm tìm được phương án tốt hơn |
| 7 | **Giao tiếp** | ☐ | ✅ | ☐ | Trao đổi rõ ràng trong nhóm; cần tự tin hơn khi thuyết trình trước đông người |
| 8 | **Hợp tác nhóm** | ✅ | ☐ | ☐ | Phối hợp tốt với thành viên phần web và AI về giao kết S3/SQS giữa hai phần |
| 9 | **Ứng xử chuyên nghiệp** | ✅ | ☐ | ☐ | Tôn trọng mentor và đồng đội; giữ kín dữ liệu hợp đồng |
| 10 | **Kỹ năng giải quyết vấn đề** | ☐ | ✅ | ☐ | Debug lỗi hàng đợi, phân quyền và container qua CloudWatch Logs |
| 11 | **Đóng góp vào dự án/tổ chức** | ☐ | ✅ | ☐ | Đóng góp vào phần triển khai và tài liệu workshop của ContractGuard |
| 12 | **Tổng thể** | ☐ | ✅ | ☐ | Tiến bộ rõ qua kỳ thực tập, còn một số điểm cần phát triển |

### Cơ sở đánh giá

**Các tiêu chí đạt mức "Tốt".**

* **Khả năng học hỏi.** Phần lớn dịch vụ trong ContractGuard là mới ở thời điểm bắt đầu. Mỗi dịch vụ được học theo cùng
  một trình tự: làm lab trước, đọc tài liệu chính thức cho những phần lab bỏ qua, rồi áp dụng vào dự án. Ví dụ, SQS ban
  đầu chỉ được dùng như một hàng đợi đơn giản; về sau mới hiểu rõ visibility timeout, dead-letter queue và nguyên tắc
  chỉ xóa tin nhắn sau khi kết quả đã được lưu an toàn.
* **Trách nhiệm và kỷ luật.** Việc được giao luôn hoàn thành đúng hạn và lỗi phát sinh không bị để lại cho người khác.
  Worklog ghi cả tiến độ lẫn khó khăn, vì một worklog chỉ toàn thành công thì ít giá trị.
* **Hợp tác nhóm.** Phần web và phần AI của ContractGuard phụ thuộc vào một giao kết chung: định dạng tin nhắn trên hàng
  đợi, các prefix S3 (*quarantine/*, *clean/*, *results/*) và các trạng thái job. Giữ giao kết này nhất quán đòi hỏi
  trao đổi liên tục giữa hai bên, và phần này được thực hiện tốt.
* **Ứng xử chuyên nghiệp.** Hợp đồng là dữ liệu nhạy cảm. Hợp đồng thử nghiệm không bị lọt vào log và trace, không có
  secret nào trong code, và Secrets Manager cùng IAM role được dùng thay cho access key tĩnh.

**Các tiêu chí đạt mức "Khá".**

* **Kiến thức chuyên môn.** Các dịch vụ trong kiến trúc đã được sử dụng và giải thích được, nhưng kiến thức về mạng và
  bảo mật còn nông. Một thiết kế VPC có sẵn có thể làm theo; tự thiết kế từ đầu thì chưa vững.
* **Chủ động và giải quyết vấn đề.** Vấn đề thường được tự xử lý trước, đó là điểm tích cực, nhưng đôi lúc mất quá nhiều
  thời gian với một lỗi phân quyền hay giới hạn quota trước khi hỏi mentor.
* **Giao tiếp.** Trao đổi bằng văn bản và trong nhóm nhỏ rõ ràng, nhưng trình bày kiến trúc trước đông người và trả lời
  câu hỏi chi tiết tại chỗ vẫn còn lúng túng.
* **Đóng góp và tổng thể.** Có đóng góp thực sự cho dự án, nhưng thiết kế AI cốt lõi là công sức chung do các thành
  viên khác dẫn dắt, nên mức "Khá" là đánh giá trung thực hơn.

### Điểm cần cải thiện và kế hoạch hành động

| Lĩnh vực | Nhận định | Hành động dự kiến |
| --- | --- | --- |
| **Mạng và bảo mật AWS** | VPC, subnet, endpoint và security group chủ yếu được cấu hình theo các bước trong lab | Vẽ lại mạng của ContractGuard không dùng tài liệu, rồi học thiết kế VPC và IAM permission boundary trên AWS Skill Builder |
| **Trình bày kỹ thuật** | Giải thích tốt bằng văn bản nhưng kém hơn khi nói trước đông người | Luyện trình bày kiến trúc trong năm phút và chuẩn bị trước câu trả lời cho các câu hỏi hay gặp |
| **Chi phí ngay từ đầu** | Nhóm chỉ xem xét chi phí nghiêm túc sau khi thiết kế xong | Ước tính bằng AWS Pricing Calculator và đặt AWS Budgets ngay khi bắt đầu mỗi dự án mới |
| **Hỏi hỗ trợ sớm hơn** | Một số vướng mắc kéo dài lâu hơn cần thiết | Đặt giới hạn: kẹt quá một giờ thì ghi lại những gì đã thử và hỏi mentor |
| **Tính sẵn sàng cao** | Một số phần của hệ thống AI vẫn chạy trên một máy trong một Availability Zone | Tìm hiểu thiết kế nhiều AZ cho các thành phần này và thêm CloudWatch Alarm cho tuổi tin nhắn trong hàng đợi và DLQ |

### Kết luận

Kết quả quan trọng nhất của kỳ thực tập không phải là danh sách dịch vụ, mà là một cách tư duy: mỗi phần của hệ thống
phải có lý do tồn tại, ranh giới rõ ràng và cách để lỗi một cách an toàn. Khoảng cách tới trình độ của một kỹ sư cloud
chuyên nghiệp vẫn còn, nhưng con đường để rút ngắn khoảng cách đó giờ đã rõ ràng.
