---
title: "Worklog Tuần 7"
date: 2026-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Chủ đề:** Schema kết quả, prompt 3 agent và chấm điểm (26/10/2026 – 30/10/2026)

### Mục tiêu tuần 7

* Chốt schema kết quả và kiểm schema bằng code.
* Viết prompt song ngữ cho ba agent, nối model Gemini thật.
* Chấm điểm rủi ro bằng công thức có phiên bản, không để model tự đưa số.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2   | Schema kết quả JSON: điều khoản, finding, trích dẫn, điểm 7 nhóm rủi ro, khuyến nghị; viết validator | 26/10/2026 | 26/10/2026 | Đặc tả ContractGuard (nội bộ) |
| 3   | Prompt song ngữ cho Agent 1 và Agent 2; nối *gemini-3.5-flash-lite* có function calling; retry theo *retryDelay* cho lỗi 429/5xx | 27/10/2026 | 27/10/2026 | [Gemini API – function calling](https://ai.google.dev/gemini-api/docs/function-calling) |
| 4   | Prompt Agent 3 (khuyến nghị, đoạn sửa lại kèm nguồn); kiểm trích dẫn là chuỗi con nguyên văn, loại finding sai, yêu cầu sửa tối đa 2 lần | 28/10/2026 | 28/10/2026 | [Gemini API – function calling](https://ai.google.dev/gemini-api/docs/function-calling) |
| 5   | Công thức chấm điểm có phiên bản, do code tính; chạy thử trên bộ hợp đồng mẫu và so với đánh giá thủ công | 29/10/2026 | 29/10/2026 | Đặc tả ContractGuard (nội bộ) |
| 6   | Lab: *Machine Learning with Amazon SageMaker* – tìm hiểu thêm để so sánh hướng tự host model với gọi API model như Gemini | 30/10/2026 | 30/10/2026 | [Lab 000200](https://000200.awsfcaj.com/) |

### Kết quả đạt được tuần 7

* Ba agent chạy với Gemini thật, output luôn qua kiểm schema.
* Trích dẫn "bịa" bị loại và không được tính điểm.
* Điểm rủi ro tái lập được vì do code tính theo công thức có phiên bản (đạt mốc tuần 7).

### Tài liệu tham khảo

1. [Machine Learning with Amazon SageMaker](https://000200.awsfcaj.com/)
2. [Gemini API – function calling](https://ai.google.dev/gemini-api/docs/function-calling)
