---
title: "Chia sẻ, đóng góp ý kiến"
date: 2026-01-01
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

Kỳ thực tập ba tháng tại AWS Việt Nam trong chương trình First Cloud AI Journey (14/09/2026 – 14/12/2026) là một giai
đoạn rất giá trị cho cả việc học lẫn định hướng nghề nghiệp. Phần này tổng hợp các nhận định chính, những điều làm tốt,
những điều có thể cải thiện và một số góp ý cho các khóa sau.

### Cảm nhận về chương trình thực tập FCAJ

#### 1. Môi trường làm việc

Văn phòng tầng 26 Bitexco hiện đại, thoải mái và đủ yên tĩnh cho một ngày làm việc tập trung. Quan trọng hơn khung cảnh
là việc được tiếp cận công cụ thật: tài khoản AWS, credit thực hành và sự tự do tạo, làm hỏng rồi dựng lại tài nguyên. Ở
trường, phần lớn kiến thức cloud đến từ slide và sơ đồ. Tại đây, một lỗi trong IAM policy khiến request thực sự thất bại,
và phải đọc lỗi mới hiểu được vì sao. Phản hồi trực tiếp đó mang lại nhiều bài học hơn bất kỳ bài giảng nào.

#### 2. Mentor và ban tổ chức

Các mentor hiếm khi đưa đáp án trực tiếp. Khi một nhóm bị kẹt, mentor hỏi ngược lại: *Lỗi nói gì? Role nào đang gọi? Log
cho thấy gì?* Cách làm này ban đầu có vẻ chậm, nhưng dần dần đã thay đổi cách debug. Thay vì đoán mò và đổi cấu hình
lung tung, thói quen mới là đọc thông báo lỗi, xem CloudWatch Logs, lần theo request từng bước và tìm ra nguyên nhân gốc.
Ban tổ chức giữ chương trình rất có cấu trúc, với các mốc rõ ràng, các buổi kiểm tra tiến độ đều đặn và những sự kiện
cộng đồng giúp duy trì động lực.

#### 3. Mức độ phù hợp với ngành học

Trước kỳ thực tập, AI chủ yếu được nhìn nhận là một mô hình chạy trên laptop hoặc notebook, huấn luyện trên một bộ dữ
liệu cố định. ContractGuard cho thấy mô hình chỉ là một mảnh nhỏ của một hệ thống lớn hơn nhiều. Một hợp đồng phải được
tải lên an toàn qua signed URL, được kiểm tra và chuyển thành văn bản, tách thành điều khoản, đưa vào hàng đợi, được ba
agent xử lý, kiểm tra trích dẫn bịa, chấm điểm bằng code, lưu lại và hiển thị cho người dùng, trong khi vẫn giữ riêng tư
và khôi phục được sau sự cố. Mỗi bước đó là một bài toán cloud, không phải bài toán mô hình. Đây là bài học quan trọng
nhất mang về trường.

#### 4. Kiến thức và kỹ năng thu được

* **Kỹ năng kỹ thuật:** IAM role và nguyên tắc quyền tối thiểu, VPC và private subnet, VPC Endpoint, S3, SQS với
  dead-letter queue, conditional write trên DynamoDB, ECS Fargate, CloudFront, Secrets Manager, Systems Manager Session
  Manager và CloudWatch Logs.
* **Tư duy kiến trúc:** xem xét một thiết kế qua sáu trụ cột của AWS Well-Architected Framework và giải thích được sự
  đánh đổi phía sau mỗi lựa chọn.
* **Ý thức chi phí:** ước tính chi phí, chọn on-demand và free tier khi có thể, và chỉ bật môi trường demo AWS khi cần.
* **Làm việc nhóm:** thống nhất một giao kết chung giữa phần web và phần AI và giữ nó đồng bộ.
* **Viết tài liệu:** viết hướng dẫn workshop bằng cả tiếng Anh và tiếng Việt để người khác làm theo được từng bước.

#### 5. Đội nhóm và cộng đồng

Văn hóa nhóm cởi mở: ai cũng có thể đề xuất, và ý tưởng tốt được chấp nhận bất kể ai đưa ra. Khi có sự cố, thảo luận tập
trung vào vấn đề thay vì tìm người để trách. Ba sự kiện cộng đồng (Buildrathon Kickoff, watch party Cloud and AI Day và
Cloud Mastery 1) tạo cơ hội gặp gỡ kỹ sư, chuyên gia và sinh viên từ nhiều nơi, và mỗi sự kiện đều gắn trực tiếp với một
giai đoạn của dự án.

#### 6. Chính sách và quyền lợi

Thực tập sinh được vào văn phòng, dùng AWS Skill Builder, có credit thực hành và được mời miễn phí tới các sự kiện ngành.
Những quyền lợi này giúp việc học qua thực hành trở nên khả thi mà không phải lo chi phí cho từng lần thử nghiệm.

### Mức độ hài lòng

| Rất hài lòng | Hài lòng | Bình thường | Chưa hài lòng |
| --- | --- | --- | --- |
| ✅ | ☐ | ☐ | ☐ |

Cột mốc đáng nhớ nhất của kỳ thực tập là hợp đồng đầu tiên đi hết luồng: tải lên từ ứng dụng web, được lấy từ hàng đợi,
được ba agent phân tích, rồi trả về các điều khoản, phát hiện, trích dẫn nguyên văn, nguồn pháp luật và điểm rủi ro, tất
cả chạy trên hạ tầng AWS do nhóm tự triển khai. Sau nhiều tuần làm từng mảnh riêng lẻ, việc thấy chúng chạy cùng nhau
khiến mọi tuần khó khăn đều xứng đáng.

### Những điểm cần cải thiện

Các góp ý dưới đây xuất phát từ khó khăn thực tế trong quá trình làm dự án và có thể hữu ích cho các khóa sau:

* **Lab AI sớm hơn.** Những tuần đầu tập trung vào mạng và tính toán (VPC, EC2), đó là nền tảng đúng. Tuy vậy, một lab
  ngắn vào khoảng tuần 3–4 về gọi dịch vụ AI từ Lambda hoặc container sẽ giúp các nhóm làm AI bắt đầu phần việc cốt lõi
  sớm hơn.
* **Cảnh báo sớm về quota dịch vụ.** Tài khoản AWS mới thường có quota thấp cho một số dịch vụ, và việc xin tăng quota
  có thể mất vài ngày. Một cảnh báo rõ ràng trong những tuần đầu cùng phương án dự phòng gợi ý sẽ giúp các nhóm đỡ chờ đợi.
* **Giờ hỗ trợ định kỳ.** Một buổi online 45–60 phút mỗi tuần cho các lỗi hay gặp như IAM, CORS hoặc mạng sẽ giúp các
  nhóm cùng kẹt một vấn đề.
* **Chia sẻ nhiều hơn giữa các nhóm.** Một buổi ngắn giữa chương trình để các nhóm trình bày kiến trúc cho nhau sẽ giúp
  mọi người học được từ những thiết kế khác nhau.

### Có nên giới thiệu chương trình cho người khác không? Vì sao?

**Có, rất nên.** Chương trình kết hợp thực hành AWS thật, một dự án nhóm trọn vẹn từ thiết kế đến triển khai, những
mentor dạy cách tư duy và một cộng đồng mạnh. Với sinh viên, rất hiếm khi tìm được tất cả những điều đó ở cùng một nơi.
FCAJ cũng đã được giới thiệu tới các bạn sinh viên khóa dưới.

### Hướng đi tiếp theo

Sau kỳ thực tập, AWS Skill Builder sẽ được dùng để chuẩn bị cho chứng chỉ **AWS Certified Cloud Practitioner** và **AWS
Certified AI Practitioner**, đồng thời tiếp tục cải thiện những phần của ContractGuard chưa có tính sẵn sàng cao. Xin gửi
lời cảm ơn chân thành tới ban tổ chức FCAJ, các mentor AWS Việt Nam, nhóm ContractGuard và nhà trường vì cơ hội này.
