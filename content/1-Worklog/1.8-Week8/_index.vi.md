---
title: "Worklog Tuần 8"
date: 2026-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Chủ đề:** Kiểm thử 3 agent với Gemini, học thêm IaC và CloudWatch (02/11/2026 – 06/11/2026)

{{% notice note %}}
Tuần này nhóm web dựng hạ tầng web bằng AWS CDK và GitHub Actions. Phần AI tập trung kiểm thử chất lượng model và học thêm dịch vụ.
{{% /notice %}}

### Mục tiêu tuần 8

* Đo chất lượng và chi phí của luồng 3 agent trên Gemini thật.
* Kiểm thử các trường hợp khó: prompt injection, hợp đồng song ngữ, lỗi 429.
* Học thêm Infrastructure as Code và CloudWatch.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2   | Lab: *Infrastructure as Code with AWS CloudFormation* – template, stack, change set, tham số | 02/11/2026 | 02/11/2026 | [Lab 000037](https://000037.awsfcaj.com/) |
| 3   | Chạy bộ hợp đồng mẫu qua 3 agent: tỉ lệ qua schema, tỉ lệ trích dẫn bị loại, thời gian mỗi job, token vào/ra | 03/11/2026 | 03/11/2026 | [Gemini API – function calling](https://ai.google.dev/gemini-api/docs/function-calling) |
| 4   | Lab: *Cloud Development Kit (AWS CDK) Essentials* – construct, stack, `cdk deploy`; hiểu cách nhóm web dựng hạ tầng | 04/11/2026 | 04/11/2026 | [Lab 000038](https://000038.awsfcaj.com/) |
| 5   | Kiểm thử prompt injection trong nội dung hợp đồng, hợp đồng tiếng Anh và song ngữ, giả lập lỗi 429 để kiểm retry và backoff | 05/11/2026 | 05/11/2026 | [Gemini API – function calling](https://ai.google.dev/gemini-api/docs/function-calling) |
| 6   | Lab: *Monitoring with Amazon CloudWatch* – metric, log group, alarm, dashboard | 06/11/2026 | 06/11/2026 | [Lab 000008](https://000008.awsfcaj.com/) |

### Kết quả đạt được tuần 8

* Có số liệu đầu tiên về token và thời gian mỗi job, dùng cho dự toán chi phí Gemini.
* Prompt injection không làm agent đổi hành vi; retry xử lý được lỗi 429 tạm thời.
* Hiểu CloudFormation và CDK đủ để đọc hạ tầng của nhóm web.

### Tài liệu tham khảo

1. [Infrastructure as Code with AWS CloudFormation](https://000037.awsfcaj.com/)
2. [Cloud Development Kit (AWS CDK) Essentials](https://000038.awsfcaj.com/)
3. [Monitoring with Amazon CloudWatch](https://000008.awsfcaj.com/)
4. [Gemini API – function calling](https://ai.google.dev/gemini-api/docs/function-calling)
