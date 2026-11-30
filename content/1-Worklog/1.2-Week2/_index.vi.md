---
title: "Worklog Tuần 2"
date: 2026-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Chủ đề:** Dịch vụ lõi cho ContractGuard: IAM Role, S3, SQS, DynamoDB, CLI (21/09/2026 – 25/09/2026)

### Mục tiêu tuần 2

* Học các dịch vụ mà hệ thống AI dùng trực tiếp: instance role, S3, SQS, DynamoDB.
* Thao tác AWS bằng CLI để chuẩn bị cho script bật/tắt môi trường sau này.
* Nắm giao thức trao đổi giữa phần web và phần AI trong đặc tả.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2   | Lab: *Instance Profiling with IAM Roles for EC2* – gắn instance profile, gọi S3 từ EC2 không cần access key | 21/09/2026 | 21/09/2026 | [Lab 000048](https://000048.awsfcaj.com/) |
| 3   | Lab: *Static Website Hosting with Amazon S3* – bucket, bucket policy, versioning, website hosting; liên hệ cách web ContractGuard phục vụ SPA từ S3 | 22/09/2026 | 22/09/2026 | [Lab 000057](https://000057.awsfcaj.com/) |
| 4   | Lab: *Messaging Systems with SQS and SNS* – standard queue, visibility timeout, DLQ, fan-out. Đọc phần giao thức hàng đợi web ↔ AI trong đặc tả | 23/09/2026 | 23/09/2026 | [Lab 000077](https://000077.awsfcaj.com/)<br>Đặc tả ContractGuard (nội bộ) |
| 5   | Lab: *NoSQL Database Essentials with Amazon DynamoDB* – partition/sort key, on-demand, query/scan, ghi có điều kiện | 24/09/2026 | 24/09/2026 | [Lab 000060](https://000060.awsfcaj.com/) |
| 6   | Lab: *Command Line Operations with AWS CLI* – profile, thao tác S3/SQS/DynamoDB bằng lệnh. Ghi chú tổng hợp giao thức web ↔ AI (prefix S3, các queue, định dạng message) | 25/09/2026 | 25/09/2026 | [Lab 000011](https://000011.awsfcaj.com/)<br>Đặc tả ContractGuard (nội bộ) |

### Kết quả đạt được tuần 2

* Dùng instance role cho EC2 thay cho access key tĩnh.
* Hiểu visibility timeout, DLQ và cơ chế giao lại message khi consumer chết giữa chừng.
* Nắm ba prefix *quarantine/*, *clean/*, *results/* và các queue phân tích, kết quả, chat, hủy, cập nhật luật.
* Hoàn thành giai đoạn học nền tảng trước buổi kickoff ngày 26/09/2026.

### Tài liệu tham khảo

1. [Instance Profiling with IAM Roles for EC2](https://000048.awsfcaj.com/)
2. [Static Website Hosting with Amazon S3](https://000057.awsfcaj.com/)
3. [Messaging Systems with SQS and SNS](https://000077.awsfcaj.com/)
4. [NoSQL Database Essentials with Amazon DynamoDB](https://000060.awsfcaj.com/)
5. [Command Line Operations with AWS CLI](https://000011.awsfcaj.com/)
