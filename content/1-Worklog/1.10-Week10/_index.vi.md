---
title: "Worklog Tuần 10"
date: 2026-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Chủ đề:** Kiểm thử tích hợp model, học thêm bảo mật và vận hành (16/11/2026 – 20/11/2026)

{{% notice note %}}
Tuần này nhóm web làm trang kết quả, giao diện chatbot, hủy phân tích và email SES. Phần AI tập trung kiểm thử model với web và học thêm dịch vụ chuẩn bị cho tuần triển khai EC2.
{{% /notice %}}

### Mục tiêu tuần 10

* Kiểm thử hồi quy model qua hàng đợi thật của web: phân tích, chat, hủy.
* Kiểm thử data pipeline chạy theo lịch.
* Học thêm KMS, Systems Manager và cách chọn cỡ EC2 cho tuần triển khai.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2   | Lab: *Encryption with AWS Key Management Service (KMS)* – customer managed key, key policy, mã hóa S3 và EBS | 16/11/2026 | 16/11/2026 | [Lab 000033](https://000033.awsfcaj.com/) |
| 3   | Kiểm thử hồi quy qua queue thật của web: phân tích, chat, hủy giữa chừng, file lỗi; đối chiếu trace Langfuse với kết quả hiển thị | 17/11/2026 | 17/11/2026 | [Langfuse documentation](https://langfuse.com/docs) |
| 4   | Lab: *Systems Management with AWS Systems Manager* – managed instance, Run Command, Parameter Store | 18/11/2026 | 18/11/2026 | [Lab 000031](https://000031.awsfcaj.com/) |
| 5   | Kiểm thử data pipeline: một lượt incremental và một lượt full theo lịch; xác minh RAG chỉ trả bản đang có hiệu lực | 19/11/2026 | 19/11/2026 | [Amazon EventBridge Scheduler User Guide](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) |
| 6   | Lab: *Right-Sizing with EC2 Resource Optimization* – CloudWatch agent, Compute Optimizer; ước lượng RAM cho model embedding/reranker để chọn *m7i-flex.large* | 20/11/2026 | 20/11/2026 | [Lab 000032](https://000032.awsfcaj.com/) |

### Kết quả đạt được tuần 10

* Luồng phân tích, chat và hủy ổn định khi chạy cùng web.
* Data pipeline chạy đúng lịch, kho luật cập nhật theo hiệu lực.
* Chọn được cỡ máy EC2 cho worker AI dựa trên mức RAM đo được (khoảng 3,5 GB cho model).

### Tài liệu tham khảo

1. [Encryption with AWS Key Management Service (KMS)](https://000033.awsfcaj.com/)
2. [Systems Management with AWS Systems Manager](https://000031.awsfcaj.com/)
3. [Right-Sizing with EC2 Resource Optimization](https://000032.awsfcaj.com/)
4. [Langfuse documentation](https://langfuse.com/docs)
5. [Amazon EventBridge Scheduler User Guide](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)
