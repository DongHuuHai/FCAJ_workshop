---
title: "Worklog Tuần 4"
date: 2026-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Chủ đề:** Worker SQS/S3/DynamoDB và đóng gói 9 container (05/10/2026 – 09/10/2026)

### Mục tiêu tuần 4

* Xây worker nhận việc từ SQS, tải file từ S3, giữ lease trên DynamoDB.
* Đóng gói các service AI thành 9 container chạy bằng Docker Compose.
* Mốc: E2E local với AWS giả lập.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2   | Worker nhận message SQS (long polling), tải file từ *clean/*; bảng *contract-risk-jobs* và *contract-risk-job-events*, lease và sequence bằng ghi có điều kiện | 05/10/2026 | 05/10/2026 | [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)<br>[DynamoDB condition expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| 3   | Gia hạn visibility timeout cho job dài, idempotency key, chỉ xóa message sau khi đã ghi *results/*; IAM theo prefix: đọc *clean/*, ghi *results/*, bị từ chối ghi *quarantine/* | 06/10/2026 | 06/10/2026 | [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)<br>[Amazon S3 bucket policy examples](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html) |
| 4   | Lab: *Containerization with Docker* – image, layer, Dockerfile, volume, network | 07/10/2026 | 07/10/2026 | [Lab 000015](https://000015.awsfcaj.com/) |
| 5   | Dockerfile cho các service AI; Docker Compose 9 container trên network *backend*; non-root, filesystem chỉ đọc, bỏ mọi capability, healthcheck | 08/10/2026 | 08/10/2026 | [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)<br>[Docker Compose documentation](https://docs.docker.com/compose/) |
| 6   | Dựng AWS giả lập local cho S3, SQS, DynamoDB; chạy E2E: gửi message phân tích → worker → 3 agent → kết quả trên S3 và queue kết quả | 09/10/2026 | 09/10/2026 | [LocalStack documentation](https://docs.localstack.cloud/) |

### Kết quả đạt được tuần 4

* Worker ghi mỗi kết quả đúng một lần dù SQS giao trùng message; message chỉ bị xóa khi kết quả đã lưu.
* 9 container chạy bằng một lệnh `docker compose up`, đều non-root và filesystem chỉ đọc.
* Luồng E2E local chạy thông với AWS giả lập (đạt mốc tuần 4).

### Tài liệu tham khảo

1. [Containerization with Docker](https://000015.awsfcaj.com/)
2. [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
3. [DynamoDB condition expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)
4. [Amazon S3 bucket policy examples](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html)
5. [Docker Compose documentation](https://docs.docker.com/compose/)
6. [LocalStack documentation](https://docs.localstack.cloud/)
