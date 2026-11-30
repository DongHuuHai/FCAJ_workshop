---
title: "Week 6 Worklog"
date: 2026-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Topic:** MCP gateway, legal data pipeline and hybrid RAG (10/19/2026 – 10/23/2026)

### Week 6 Objectives

* Build the MCP gateway exposing read-only tools to Agent 2 and Agent 3.
* Build the legal data pipeline stored in Supabase and Qdrant, running on a schedule.
* Milestone: law lookup returns the right Article.

### Tasks completed this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| 2   | MCP gateway: read-only tools (law lookup, Qdrant, Supabase, S3, Tavily); only the job's own source document can be read | 10/19/2026 | 10/19/2026 | [Model Context Protocol](https://modelcontextprotocol.io/) |
| 3   | Lab: *Credentials Management with AWS Secrets Manager* – create, read and rotate secrets; move the Qdrant, Supabase, Tavily and Langfuse keys into Secrets Manager via the *config* service | 10/20/2026 | 10/20/2026 | [Lab 000096](https://000096.awsfcaj.com/) |
| 4   | *contract-data-collector* collects documents from vanban.chinhphu.vn and stores originals on S3; *contract-data-processor* runs OCR, splits by Article, stores version and effective date | 10/21/2026 | 10/21/2026 | [Vietnam Government legal documents portal](https://vanban.chinhphu.vn/) |
| 5   | Legal tables on Supabase (pgvector); Qdrant collection with 1024-dim dense + sparse vectors; EventBridge Scheduler sends update commands (daily incremental, weekly full) | 10/22/2026 | 10/22/2026 | [Supabase documentation (pgvector)](https://supabase.com/docs/guides/database/extensions/pgvector)<br>[Qdrant documentation (hybrid queries)](https://qdrant.tech/documentation/concepts/hybrid-queries/)<br>[Amazon EventBridge Scheduler User Guide](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) |
| 6   | Hybrid search + CPU reranker with pre-downloaded models running offline, in-force versions only by default; lookup test set (question → expected Article) | 10/23/2026 | 10/23/2026 | [Qdrant documentation (hybrid queries)](https://qdrant.tech/documentation/concepts/hybrid-queries/) |

### Week 6 Achievements

* MCP gateway with read-only tools; no API keys hard-coded anywhere.
* A legal corpus versioned by Article that updates itself on a schedule.
* Hybrid RAG + rerank returns the right Article on the test set (week 6 milestone met).

### References

1. [Credentials Management with AWS Secrets Manager](https://000096.awsfcaj.com/)
2. [Model Context Protocol](https://modelcontextprotocol.io/)
3. [Vietnam Government legal documents portal](https://vanban.chinhphu.vn/)
4. [Supabase documentation (pgvector)](https://supabase.com/docs/guides/database/extensions/pgvector)
5. [Qdrant documentation (hybrid queries)](https://qdrant.tech/documentation/concepts/hybrid-queries/)
6. [Amazon EventBridge Scheduler User Guide](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)
