---
title: "Week 9 Worklog"
date: 2026-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Topic:** Web queues, chatbot, job cancellation and Langfuse (11/09/2026 – 11/13/2026)

### Week 9 Objectives

* Connect the AI system to the real web queues.
* Build the chatbot, job cancellation and a *failed* state with error codes.
* Milestone: a real job flows through the web queues.

### Tasks completed this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| 2   | Agree with the web team on the message format and cross-account permissions (role, bucket policy, queue policy) | 11/09/2026 | 11/09/2026 | [IAM cross-account access](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html) |
| 3   | Connect the worker to the real web queues; run the first real job from web upload to result; fix schema mismatches | 11/10/2026 | 11/10/2026 | [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 4   | Lab: *Access Control with IAM Policies and Conditions* – condition keys, limits by prefix and source; tighten the cross-account policies | 11/11/2026 | 11/11/2026 | [Lab 000044](https://000044.awsfcaj.com/) |
| 5   | Chatbot: the worker takes questions from the chat queue and Agent 3 answers only from that contract's clauses | 11/12/2026 | 11/12/2026 | ContractGuard specification (internal) |
| 6   | Job cancellation via the cancel queue, failed jobs report *failed* with an error code; *monitoring* container sends per-stage traces to Langfuse (no contract content) | 11/13/2026 | 11/13/2026 | [Langfuse documentation](https://langfuse.com/docs) |

### Week 9 Achievements

* A real job flows from the web through S3 and SQS to the AI system and back (week 9 milestone met).
* The chatbot answers with citations from the right contract; cancelling stops the right job and moves on to the next.
* Every job has a Langfuse trace for finding errors per stage.

### References

1. [Access Control with IAM Policies and Conditions](https://000044.awsfcaj.com/)
2. [IAM cross-account access](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html)
3. [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
4. [Langfuse documentation](https://langfuse.com/docs)
