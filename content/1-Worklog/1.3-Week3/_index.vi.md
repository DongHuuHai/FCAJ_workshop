---
title: "Worklog Tuần 3"
date: 2026-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**Chủ đề:** Thiết kế kiến trúc, khung 3 agent và tiền xử lý tài liệu (28/09/2026 – 02/10/2026)

### Mục tiêu tuần 3

* Thiết kế phần AI trong kiến trúc hai tài khoản, trao đổi với web qua S3 và SQS.
* Dựng khung ba agent bằng LangGraph và bước tiền xử lý PDF/DOCX/OCR.
* Mốc: chạy được luồng 3 agent với model giả.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2   | Phân tích yêu cầu phần AI; xác định ranh giới tài khoản AI với tài khoản web, các prefix S3 và queue dùng chung, IAM cross-account | 28/09/2026 | 28/09/2026 | Đặc tả ContractGuard (nội bộ)<br>[IAM cross-account access](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html) |
| 3   | Tham dự AWS Cloud and AI Day Hanoi 2026 (watch party tại văn phòng AWS TP.HCM) | 29/09/2026 | 29/09/2026 | Bài thu hoạch Event 2 (mục 4.2) |
| 4   | Thiết kế luồng Agent 1 phân loại → tổng hợp → Agent 2 chấm điểm (R01–R20) → Agent 3 khuyến nghị; dựng graph LangGraph trên Python 3.12 với model giả trả output cố định | 30/09/2026 | 30/09/2026 | [LangGraph documentation](https://langchain-ai.github.io/langgraph/) |
| 5   | Lab: *Building Highly Available Web Applications* – ALB, Auto Scaling, multi-AZ; ghi nhận hạn chế một máy, một AZ của worker AI và hướng mở rộng | 01/10/2026 | 01/10/2026 | [Lab 000101](https://000101.awsfcaj.com/) |
| 6   | Service *input-processing*: kiểm file, trích text PDF/DOCX, OCR Tesseract tiếng Việt, chia chunk có vị trí nguồn; chạy toàn luồng 3 agent trên hợp đồng mẫu | 02/10/2026 | 02/10/2026 | [Tesseract OCR documentation](https://tesseract-ocr.github.io/) |

### Kết quả đạt được tuần 3

* Thiết kế phần AI và giao thức với web được nhóm thống nhất.
* Luồng 3 agent chạy end-to-end với model giả (đạt mốc tuần 3).
* Tiền xử lý đọc được PDF, DOCX và ảnh scan tiếng Việt; mỗi chunk giữ trang và vị trí gốc để kiểm trích dẫn về sau.

### Tài liệu tham khảo

1. [Building Highly Available Web Applications](https://000101.awsfcaj.com/)
2. [LangGraph documentation](https://langchain-ai.github.io/langgraph/)
3. [Tesseract OCR documentation](https://tesseract-ocr.github.io/)
4. [IAM cross-account access](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html)
