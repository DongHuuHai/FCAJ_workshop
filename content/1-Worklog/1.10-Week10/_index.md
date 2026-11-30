---
title: "Week 10 Worklog"
date: 2026-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Topic:** Model integration testing, learning security and operations (11/16/2026 – 11/20/2026)

{{% notice note %}}
This week the web team builds the result pages, chatbot and cancel UI, and SES email. The AI side focuses on testing the model with the web and learning services ahead of the EC2 deployment week.
{{% /notice %}}

### Week 10 Objectives

* Regression-test the model through the real web queues: analysis, chat, cancel.
* Test the scheduled data pipeline.
* Learn KMS, Systems Manager and EC2 right-sizing ahead of the deployment week.

### Tasks completed this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| 2   | Lab: *Encryption with AWS Key Management Service (KMS)* – customer managed keys, key policies, S3 and EBS encryption | 11/16/2026 | 11/16/2026 | [Lab 000033](https://000033.awsfcaj.com/) |
| 3   | Regression tests through the real web queues: analysis, chat, mid-job cancel, broken files; compare Langfuse traces with what the web shows | 11/17/2026 | 11/17/2026 | [Langfuse documentation](https://langfuse.com/docs) |
| 4   | Lab: *Systems Management with AWS Systems Manager* – managed instances, Run Command, Parameter Store | 11/18/2026 | 11/18/2026 | [Lab 000031](https://000031.awsfcaj.com/) |
| 5   | Test the data pipeline: one scheduled incremental and one full run; verify RAG only returns in-force versions | 11/19/2026 | 11/19/2026 | [Amazon EventBridge Scheduler User Guide](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) |
| 6   | Lab: *Right-Sizing with EC2 Resource Optimization* – CloudWatch agent, Compute Optimizer; estimate RAM for the embedding/reranker models to choose *m7i-flex.large* | 11/20/2026 | 11/20/2026 | [Lab 000032](https://000032.awsfcaj.com/) |

### Week 10 Achievements

* Analysis, chat and cancel are stable when running with the web.
* The data pipeline runs on schedule and the legal corpus updates by effective date.
* Picked the EC2 size for the AI worker based on measured RAM (about 3.5 GB for the models).

### References

1. [Encryption with AWS Key Management Service (KMS)](https://000033.awsfcaj.com/)
2. [Systems Management with AWS Systems Manager](https://000031.awsfcaj.com/)
3. [Right-Sizing with EC2 Resource Optimization](https://000032.awsfcaj.com/)
4. [Langfuse documentation](https://langfuse.com/docs)
5. [Amazon EventBridge Scheduler User Guide](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)
