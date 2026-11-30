---
title: "Worklog Tuần 5"
date: 2026-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Chủ đề:** Kiểm thử tiền xử lý và worker, học thêm dịch vụ (12/10/2026 – 16/10/2026)

{{% notice note %}}
Tuần này nhóm web dựng khung ứng dụng (React, API ASP.NET Core, đăng nhập Google, upload signed URL). Phần AI tập trung kiểm thử những gì đã xây và học thêm dịch vụ.
{{% /notice %}}

### Mục tiêu tuần 5

* Kiểm thử tiền xử lý tài liệu và khả năng chịu lỗi của worker.
* Học thêm các dịch vụ sẽ dùng cho phần AI: DynamoDB nâng cao, VPC Endpoint cho S3, CloudFront.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2   | Lab: *Building Advanced Applications with Amazon DynamoDB* – ghi có điều kiện, transaction, mẫu thiết kế bảng; rà lại thiết kế lease của worker | 12/10/2026 | 12/10/2026 | [Lab 000039](https://000039.awsfcaj.com/) |
| 3   | Kiểm thử *input-processing* trên bộ hợp đồng mẫu (PDF scan, DOCX, song ngữ): đếm lỗi OCR, lỗi tách điều khoản, sai số trang | 13/10/2026 | 13/10/2026 | [Tesseract OCR documentation](https://tesseract-ocr.github.io/) |
| 4   | Lab: *Private Access to S3 with VPC Endpoints* – gateway endpoint, endpoint policy; chuẩn bị cho worker không có đường Internet | 14/10/2026 | 14/10/2026 | [Lab 000111](https://000111.awsfcaj.com/) |
| 5   | Kiểm thử chịu lỗi của worker: dừng container giữa job, gửi trùng message, message lỗi vào DLQ sau 3 lần nhận; sửa lỗi lease hết hạn sớm | 15/10/2026 | 15/10/2026 | [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 6   | Lab: *Content Delivery with Amazon CloudFront* – distribution, origin, cache behavior; hiểu điểm vào của web mà phần AI sẽ nhận job từ đó | 16/10/2026 | 16/10/2026 | [Lab 000094](https://000094.awsfcaj.com/) |

### Kết quả đạt được tuần 5

* Danh sách lỗi tiền xử lý đã sửa; tách điều khoản ổn định hơn trên hợp đồng scan.
* Worker chịu được dừng đột ngột và message trùng; DLQ hoạt động đúng.
* Nắm gateway endpoint cho S3 để dùng ở tuần triển khai EC2.

### Tài liệu tham khảo

1. [Building Advanced Applications with Amazon DynamoDB](https://000039.awsfcaj.com/)
2. [Private Access to S3 with VPC Endpoints](https://000111.awsfcaj.com/)
3. [Content Delivery with Amazon CloudFront](https://000094.awsfcaj.com/)
4. [Tesseract OCR documentation](https://tesseract-ocr.github.io/)
5. [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
