---
title: "Worklog Tuần 1"
date: 2026-01-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

**Chủ đề:** Làm quen AWS: tài khoản, Budgets, IAM, VPC, EC2 (14/09/2026 – 18/09/2026)

### Mục tiêu tuần 1

* Tạo và bảo vệ tài khoản AWS, đặt cảnh báo chi phí ngay từ đầu.
* Nắm các khái niệm nền tảng: IAM, mạng VPC, máy ảo EC2.
* Nhận đặc tả dự án ContractGuard và làm quen với nhóm.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2   | Lab: *Creating Your First AWS Account* – tạo tài khoản, bật MFA cho root, tạo IAM user quản trị để không dùng root hằng ngày. Nhận đặc tả ContractGuard | 14/09/2026 | 14/09/2026 | [Lab 000001](https://000001.awsfcaj.com/) |
| 3   | Lab: *Managing Costs with AWS Budgets* – tạo cost budget, cảnh báo email ở ngưỡng 50% và 80% credit | 15/09/2026 | 15/09/2026 | [Lab 000007](https://000007.awsfcaj.com/) |
| 4   | Lab: *Access Management with IAM* – user, group, policy, role, switch role; nguyên tắc quyền tối thiểu | 16/09/2026 | 16/09/2026 | [Lab 000002](https://000002.awsfcaj.com/) |
| 5   | Lab: *Networking Essentials with Amazon VPC* – subnet public/private, route table, Internet Gateway, NAT Gateway, Security Group và NACL | 17/09/2026 | 17/09/2026 | [Lab 000003](https://000003.awsfcaj.com/) |
| 6   | Lab: *Compute Essentials with Amazon EC2* – chạy instance, key pair, EBS, user data, start/stop. Đọc phần tổng quan đặc tả ContractGuard | 18/09/2026 | 18/09/2026 | [Lab 000004](https://000004.awsfcaj.com/)<br>Đặc tả ContractGuard (nội bộ) |

### Kết quả đạt được tuần 1

* Tài khoản AWS có MFA, IAM user quản trị và AWS Budgets cảnh báo ở 50%/80% credit.
* Phân biệt được IAM user, role và policy; hiểu vì sao nên dùng role thay vì access key tĩnh.
* Phân biệt public và private subnet: nền tảng để hiểu vì sao worker AI của ContractGuard đặt trong private subnet.
* Biết EBS vẫn tính phí khi EC2 tắt – điểm cần nhớ khi tính chi phí môi trường demo.

### Tài liệu tham khảo

1. [Creating Your First AWS Account](https://000001.awsfcaj.com/)
2. [Managing Costs with AWS Budgets](https://000007.awsfcaj.com/)
3. [Access Management with AWS Identity and Access Management (IAM)](https://000002.awsfcaj.com/)
4. [Networking Essentials with Amazon Virtual Private Cloud (VPC)](https://000003.awsfcaj.com/)
5. [Compute Essentials with Amazon Elastic Compute Cloud (EC2)](https://000004.awsfcaj.com/)
