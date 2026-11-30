---
title: "Worklog Tuần 6"
date: 2026-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Chủ đề:** MCP gateway, data pipeline pháp luật và RAG hybrid (19/10/2026 – 23/10/2026)

### Mục tiêu tuần 6

* Xây MCP gateway cung cấp tool chỉ đọc cho Agent 2 và Agent 3.
* Xây data pipeline pháp luật lưu trên Supabase và Qdrant, chạy theo lịch.
* Mốc: tra cứu luật trả đúng Điều.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2   | MCP gateway: tool chỉ đọc (tra luật, Qdrant, Supabase, S3, Tavily); chỉ cho đọc tài liệu gốc của chính job | 19/10/2026 | 19/10/2026 | [Model Context Protocol](https://modelcontextprotocol.io/) |
| 3   | Lab: *Credentials Management with AWS Secrets Manager* – tạo, đọc, xoay vòng secret; đưa key Qdrant, Supabase, Tavily, Langfuse vào Secrets Manager qua service *config* | 20/10/2026 | 20/10/2026 | [Lab 000096](https://000096.awsfcaj.com/) |
| 4   | *contract-data-collector* thu thập văn bản từ vanban.chinhphu.vn, lưu bản gốc lên S3; *contract-data-processor* OCR, tách theo Điều, lưu phiên bản và ngày hiệu lực | 21/10/2026 | 21/10/2026 | [Cổng văn bản Chính phủ](https://vanban.chinhphu.vn/) |
| 5   | Schema bảng pháp luật trên Supabase (pgvector); collection Qdrant dense 1024 chiều + sparse; EventBridge Scheduler gửi lệnh cập nhật (incremental hằng ngày, full hằng tuần) | 22/10/2026 | 22/10/2026 | [Supabase documentation (pgvector)](https://supabase.com/docs/guides/database/extensions/pgvector)<br>[Qdrant documentation (hybrid queries)](https://qdrant.tech/documentation/concepts/hybrid-queries/)<br>[Amazon EventBridge Scheduler User Guide](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) |
| 6   | Hybrid search + reranker chạy CPU, model tải sẵn và chạy offline, mặc định chỉ trả bản đang có hiệu lực; bộ câu hỏi kiểm tra (câu hỏi → Điều mong đợi) | 23/10/2026 | 23/10/2026 | [Qdrant documentation (hybrid queries)](https://qdrant.tech/documentation/concepts/hybrid-queries/) |

### Kết quả đạt được tuần 6

* MCP gateway với tool chỉ đọc; không còn API key hard-code trong code.
* Kho pháp luật có phiên bản theo Điều, tự cập nhật theo lịch.
* RAG hybrid + rerank trả đúng Điều trên bộ câu hỏi kiểm tra (đạt mốc tuần 6).

### Tài liệu tham khảo

1. [Credentials Management with AWS Secrets Manager](https://000096.awsfcaj.com/)
2. [Model Context Protocol](https://modelcontextprotocol.io/)
3. [Cổng văn bản Chính phủ](https://vanban.chinhphu.vn/)
4. [Supabase documentation (pgvector)](https://supabase.com/docs/guides/database/extensions/pgvector)
5. [Qdrant documentation (hybrid queries)](https://qdrant.tech/documentation/concepts/hybrid-queries/)
6. [Amazon EventBridge Scheduler User Guide](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)
