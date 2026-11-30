---
title: "Week 2 Worklog"
date: 2026-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Topic:** Core services for ContractGuard: IAM roles, S3, SQS, DynamoDB, CLI (09/21/2026 – 09/25/2026)

### Week 2 Objectives

* Learn the services the AI system uses directly: instance roles, S3, SQS, DynamoDB.
* Operate AWS from the CLI to prepare for the environment start/stop scripts later on.
* Understand the protocol between the web part and the AI part in the specification.

### Tasks completed this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| 2   | Lab: *Instance Profiling with IAM Roles for EC2* – attach an instance profile and call S3 from EC2 without access keys | 09/21/2026 | 09/21/2026 | [Lab 000048](https://000048.awsfcaj.com/) |
| 3   | Lab: *Static Website Hosting with Amazon S3* – buckets, bucket policies, versioning, website hosting; relate it to how the ContractGuard web serves its SPA from S3 | 09/22/2026 | 09/22/2026 | [Lab 000057](https://000057.awsfcaj.com/) |
| 4   | Lab: *Messaging Systems with SQS and SNS* – standard queues, visibility timeout, DLQ, fan-out. Read the web ↔ AI queue protocol in the specification | 09/23/2026 | 09/23/2026 | [Lab 000077](https://000077.awsfcaj.com/)<br>ContractGuard specification (internal) |
| 5   | Lab: *NoSQL Database Essentials with Amazon DynamoDB* – partition/sort keys, on-demand capacity, query/scan, conditional writes | 09/24/2026 | 09/24/2026 | [Lab 000060](https://000060.awsfcaj.com/) |
| 6   | Lab: *Command Line Operations with AWS CLI* – profiles, S3/SQS/DynamoDB from the command line. Write a summary of the web ↔ AI protocol (S3 prefixes, queues, message format) | 09/25/2026 | 09/25/2026 | [Lab 000011](https://000011.awsfcaj.com/)<br>ContractGuard specification (internal) |

### Week 2 Achievements

* Use an instance role on EC2 instead of static access keys.
* Understand visibility timeout, DLQ and message redelivery when a consumer dies mid-way.
* Know the three prefixes *quarantine/*, *clean/*, *results/* and the analysis, result, chat, cancel and law-update queues.
* Finished the foundation phase before the kickoff on 26/09/2026.

### References

1. [Instance Profiling with IAM Roles for EC2](https://000048.awsfcaj.com/)
2. [Static Website Hosting with Amazon S3](https://000057.awsfcaj.com/)
3. [Messaging Systems with SQS and SNS](https://000077.awsfcaj.com/)
4. [NoSQL Database Essentials with Amazon DynamoDB](https://000060.awsfcaj.com/)
5. [Command Line Operations with AWS CLI](https://000011.awsfcaj.com/)
