---
title: "Week 3 Worklog"
date: 2026-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**Topic:** Architecture design, three-agent skeleton and document preprocessing (09/28/2026 – 10/02/2026)

### Week 3 Objectives

* Design the AI side of the two-account architecture, talking to the web over S3 and SQS.
* Build the three-agent skeleton with LangGraph and the PDF/DOCX/OCR preprocessing step.
* Milestone: run the 3-agent flow with a fake model.

### Tasks completed this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| 2   | Analyse the AI-side requirements; define the boundary between the AI and web accounts, the shared S3 prefixes and queues, cross-account IAM | 09/28/2026 | 09/28/2026 | ContractGuard specification (internal)<br>[IAM cross-account access](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html) |
| 3   | Attend AWS Cloud and AI Day Hanoi 2026 (watch party at the AWS office in HCMC) | 09/29/2026 | 09/29/2026 | Event 2 report (section 4.2) |
| 4   | Design the flow Agent 1 classification → merge → Agent 2 scoring (R01–R20) → Agent 3 recommendations; build the LangGraph graph on Python 3.12 with a fake model returning fixed output | 09/30/2026 | 09/30/2026 | [LangGraph documentation](https://langchain-ai.github.io/langgraph/) |
| 5   | Lab: *Building Highly Available Web Applications* – ALB, Auto Scaling, multi-AZ; note the single-machine, single-AZ limit of the AI worker and how to grow past it | 10/01/2026 | 10/01/2026 | [Lab 000101](https://000101.awsfcaj.com/) |
| 6   | *input-processing* service: file checks, PDF/DOCX text extraction, Vietnamese Tesseract OCR, chunks with source positions; run the full 3-agent flow on sample contracts | 10/02/2026 | 10/02/2026 | [Tesseract OCR documentation](https://tesseract-ocr.github.io/) |

### Week 3 Achievements

* The AI-side design and its protocol with the web are agreed with the team.
* The 3-agent flow runs end to end with a fake model (week 3 milestone met).
* Preprocessing reads PDF, DOCX and Vietnamese scans; every chunk keeps its page and position for later citation checks.

### References

1. [Building Highly Available Web Applications](https://000101.awsfcaj.com/)
2. [LangGraph documentation](https://langchain-ai.github.io/langgraph/)
3. [Tesseract OCR documentation](https://tesseract-ocr.github.io/)
4. [IAM cross-account access](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html)
