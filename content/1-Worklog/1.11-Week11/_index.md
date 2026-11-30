---
title: "Week 11 Worklog"
date: 2026-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Topic:** Building the EC2 infrastructure, deploying the AI stack and preparing the report (11/23/2026 – 11/27/2026)

### Week 11 Objectives

* Build the isolated VPC for the AI side: private subnet, VPC Endpoints, egress proxy, Session Manager.
* Deploy the AI stack to EC2 and check it with real jobs from the web.
* Prepare the report and the AI-system part of the workshop.

### Tasks completed this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| 2   | Build the AI VPC: private subnet, S3/DynamoDB gateway endpoints, SQS/Secrets Manager/SSM/STS interface endpoints; Squid egress proxy on *t3.micro* with a hostname allowlist | 11/23/2026 | 11/23/2026 | [AWS PrivateLink and VPC endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)<br>[Squid access controls](https://wiki.squid-cache.org/SquidFaq/SquidAcl) |
| 3   | Lab: *Remote Server Access with Systems Manager Session Manager* – reach EC2 in a private subnet without SSH or a public IP, through SSM interface endpoints | 11/24/2026 | 11/24/2026 | [Lab 000058](https://000058.awsfcaj.com/) |
| 4   | Deploy EC2 *m7i-flex.large*: instance role, install Docker, pre-load models, run 9 containers + 2 systemd services | 11/25/2026 | 11/25/2026 | [Docker Compose documentation](https://docs.docker.com/compose/) |
| 5   | Check real jobs from the web through the isolated VPC, confirm the worker has no direct Internet route; environment start/stop scripts; AWS Pricing Calculator estimate from real usage | 11/26/2026 | 11/26/2026 | [AWS PrivateLink and VPC endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)<br>[AWS Pricing Calculator](https://calculator.aws/) |
| 6   | Prepare the report: write the AI-system workshop section, update the real cost in the proposal, take screenshots; stop EC2 after checking | 11/27/2026 | 11/27/2026 |  |

### Week 11 Achievements

* The AI stack runs on EC2 in a private subnet with no public IP and no inbound ports (week 11 milestone met).
* EC2 is administered only through Session Manager; AWS calls go through VPC Endpoints, Internet traffic through the allowlist proxy.
* A real-usage cost estimate and a draft of the report and the AI workshop section.

### References

1. [Remote Server Access with Systems Manager Session Manager](https://000058.awsfcaj.com/)
2. [AWS PrivateLink and VPC endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)
3. [Squid access controls](https://wiki.squid-cache.org/SquidFaq/SquidAcl)
4. [AWS Pricing Calculator](https://calculator.aws/)
5. Section 5 – Workshop of the report
