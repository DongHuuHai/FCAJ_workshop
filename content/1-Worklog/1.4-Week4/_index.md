---
title: "Week 4 Worklog"
date: 2026-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Topic:** SQS/S3/DynamoDB worker and packaging 9 containers (10/05/2026 – 10/09/2026)

### Week 4 Objectives

* Build the worker that takes jobs from SQS, downloads files from S3 and holds a lease in DynamoDB.
* Package the AI services as 9 containers run by Docker Compose.
* Milestone: local end-to-end run against emulated AWS.

### Tasks completed this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| 2   | Worker receives SQS messages (long polling) and downloads from *clean/*; *contract-risk-jobs* and *contract-risk-job-events* tables, leases and sequence numbers via conditional writes | 10/05/2026 | 10/05/2026 | [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)<br>[DynamoDB condition expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| 3   | Extend visibility timeout for long jobs, idempotency keys, delete the message only after writing *results/*; prefix-scoped IAM: read *clean/*, write *results/*, denied on *quarantine/* | 10/06/2026 | 10/06/2026 | [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)<br>[Amazon S3 bucket policy examples](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html) |
| 4   | Lab: *Containerization with Docker* – images, layers, Dockerfiles, volumes, networks | 10/07/2026 | 10/07/2026 | [Lab 000015](https://000015.awsfcaj.com/) |
| 5   | Dockerfiles for the AI services; Docker Compose with 9 containers on the *backend* network; non-root, read-only filesystem, all capabilities dropped, healthchecks | 10/08/2026 | 10/08/2026 | [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)<br>[Docker Compose documentation](https://docs.docker.com/compose/) |
| 6   | Set up local AWS emulation for S3, SQS, DynamoDB; run E2E: analysis message → worker → 3 agents → result on S3 and the result queue | 10/09/2026 | 10/09/2026 | [LocalStack documentation](https://docs.localstack.cloud/) |

### Week 4 Achievements

* The worker writes each result once even when SQS delivers a message twice; messages are deleted only after the result is stored.
* 9 containers start with a single `docker compose up`, all non-root with read-only filesystems.
* Local E2E flow works against emulated AWS (week 4 milestone met).

### References

1. [Containerization with Docker](https://000015.awsfcaj.com/)
2. [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
3. [DynamoDB condition expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)
4. [Amazon S3 bucket policy examples](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html)
5. [Docker Compose documentation](https://docs.docker.com/compose/)
6. [LocalStack documentation](https://docs.localstack.cloud/)
