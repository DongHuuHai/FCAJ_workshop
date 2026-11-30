---
title: "Worklog Tuần 9"
date: 2026-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Chủ đề:** Nối hàng đợi của web, chatbot, hủy job và Langfuse (09/11/2026 – 13/11/2026)

### Mục tiêu tuần 9

* Nối hệ thống AI với hàng đợi thật của ứng dụng web.
* Xây chatbot, hủy job và trạng thái *failed* có mã lỗi.
* Mốc: job thật đi qua hàng đợi của web.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2   | Thống nhất với nhóm web định dạng message và quyền cross-account (role, bucket policy, queue policy) | 09/11/2026 | 09/11/2026 | [IAM cross-account access](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html) |
| 3   | Nối worker với queue thật của web; chạy job thật đầu tiên từ upload trên web đến kết quả; sửa lệch schema giữa hai bên | 10/11/2026 | 10/11/2026 | [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 4   | Lab: *Access Control with IAM Policies and Conditions* – condition key, giới hạn theo prefix và nguồn; siết lại policy cross-account | 11/11/2026 | 11/11/2026 | [Lab 000044](https://000044.awsfcaj.com/) |
| 5   | Chatbot: worker nhận câu hỏi từ queue chat, Agent 3 trả lời chỉ dựa trên điều khoản của hợp đồng đó | 12/11/2026 | 12/11/2026 | Đặc tả ContractGuard (nội bộ) |
| 6   | Hủy job qua queue hủy, job lỗi báo *failed* kèm mã lỗi; container *monitoring* gửi trace từng stage sang Langfuse (không chứa nội dung hợp đồng) | 13/11/2026 | 13/11/2026 | [Langfuse documentation](https://langfuse.com/docs) |

### Kết quả đạt được tuần 9

* Job thật đi từ web qua S3 và SQS sang hệ thống AI và trả kết quả về (đạt mốc tuần 9).
* Chatbot trả lời có trích dẫn từ đúng hợp đồng; hủy job dừng đúng job và chuyển sang hợp đồng kế tiếp.
* Mỗi job có trace trên Langfuse để tìm lỗi theo stage.

### Tài liệu tham khảo

1. [Access Control with IAM Policies and Conditions](https://000044.awsfcaj.com/)
2. [IAM cross-account access](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html)
3. [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
4. [Langfuse documentation](https://langfuse.com/docs)
