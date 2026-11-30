---
title: "Week 5 Worklog"
date: 2026-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Topic:** Testing preprocessing and the worker, learning more services (10/12/2026 – 10/16/2026)

{{% notice note %}}
This week the web team builds the application skeleton (React, ASP.NET Core API, Google sign-in, signed-URL upload). The AI side focuses on testing what was built and learning more services.
{{% /notice %}}

### Week 5 Objectives

* Test document preprocessing and the worker's fault tolerance.
* Learn more services relevant to the AI side: advanced DynamoDB, VPC endpoints for S3, CloudFront.

### Tasks completed this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| 2   | Lab: *Building Advanced Applications with Amazon DynamoDB* – conditional writes, transactions, table design patterns; review the worker's lease design | 10/12/2026 | 10/12/2026 | [Lab 000039](https://000039.awsfcaj.com/) |
| 3   | Test *input-processing* on the sample contract set (scanned PDF, DOCX, bilingual): count OCR errors, clause-splitting errors and wrong page numbers | 10/13/2026 | 10/13/2026 | [Tesseract OCR documentation](https://tesseract-ocr.github.io/) |
| 4   | Lab: *Private Access to S3 with VPC Endpoints* – gateway endpoints, endpoint policies; groundwork for a worker with no Internet route | 10/14/2026 | 10/14/2026 | [Lab 000111](https://000111.awsfcaj.com/) |
| 5   | Worker fault-tolerance tests: kill the container mid-job, send duplicate messages, bad messages reach the DLQ after 3 receives; fix leases expiring too early | 10/15/2026 | 10/15/2026 | [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 6   | Lab: *Content Delivery with Amazon CloudFront* – distributions, origins, cache behaviors; understand the web entry point that the AI side will get jobs from | 10/16/2026 | 10/16/2026 | [Lab 000094](https://000094.awsfcaj.com/) |

### Week 5 Achievements

* A list of preprocessing bugs fixed; clause splitting is more stable on scanned contracts.
* The worker survives sudden stops and duplicate messages; the DLQ works as intended.
* Know how S3 gateway endpoints work, for use in the EC2 deployment week.

### References

1. [Building Advanced Applications with Amazon DynamoDB](https://000039.awsfcaj.com/)
2. [Private Access to S3 with VPC Endpoints](https://000111.awsfcaj.com/)
3. [Content Delivery with Amazon CloudFront](https://000094.awsfcaj.com/)
4. [Tesseract OCR documentation](https://tesseract-ocr.github.io/)
5. [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
