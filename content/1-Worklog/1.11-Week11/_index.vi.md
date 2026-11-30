---
title: "Worklog Tuần 11"
date: 2026-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Chủ đề:** Dựng hạ tầng EC2, triển khai stack AI và chuẩn bị report (23/11/2026 – 27/11/2026)

### Mục tiêu tuần 11

* Dựng VPC cô lập cho phần AI: private subnet, VPC Endpoints, egress proxy, Session Manager.
* Triển khai stack AI lên EC2 và kiểm với job thật từ web.
* Chuẩn bị report và phần workshop của hệ thống AI.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2   | Dựng VPC AI: private subnet, gateway endpoint S3/DynamoDB, interface endpoint SQS/Secrets Manager/SSM/STS; egress proxy Squid *t3.micro* với allowlist hostname | 23/11/2026 | 23/11/2026 | [AWS PrivateLink and VPC endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)<br>[Squid access controls](https://wiki.squid-cache.org/SquidFaq/SquidAcl) |
| 3   | Lab: *Remote Server Access with Systems Manager Session Manager* – vào EC2 trong private subnet không SSH, không public IP, qua interface endpoint SSM | 24/11/2026 | 24/11/2026 | [Lab 000058](https://000058.awsfcaj.com/) |
| 4   | Triển khai EC2 *m7i-flex.large*: instance role, cài Docker, tải sẵn model, chạy 9 container + 2 service systemd | 25/11/2026 | 25/11/2026 | [Docker Compose documentation](https://docs.docker.com/compose/) |
| 5   | Kiểm job thật từ web qua VPC cô lập, xác minh worker không có route ra Internet trực tiếp; script bật/tắt môi trường; lập estimate trên AWS Pricing Calculator từ lượng dùng thật | 26/11/2026 | 26/11/2026 | [AWS PrivateLink and VPC endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)<br>[AWS Pricing Calculator](https://calculator.aws/) |
| 6   | Chuẩn bị report: viết phần workshop hệ thống AI, cập nhật chi phí thực tế trong proposal, chụp ảnh minh họa; tắt EC2 sau khi kiểm | 27/11/2026 | 27/11/2026 |  |

### Kết quả đạt được tuần 11

* Stack AI chạy trên EC2 trong private subnet, không public IP, không cổng inbound (đạt mốc tuần 11).
* Quản trị EC2 chỉ qua Session Manager; dịch vụ AWS đi qua VPC Endpoints, Internet đi qua proxy allowlist.
* Có estimate chi phí thật và bản nháp report, workshop phần AI.

### Tài liệu tham khảo

1. [Remote Server Access with Systems Manager Session Manager](https://000058.awsfcaj.com/)
2. [AWS PrivateLink and VPC endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)
3. [Squid access controls](https://wiki.squid-cache.org/SquidFaq/SquidAcl)
4. [AWS Pricing Calculator](https://calculator.aws/)
5. Mục 5 – Workshop của báo cáo
