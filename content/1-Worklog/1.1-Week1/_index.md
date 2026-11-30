---
title: "Week 1 Worklog"
date: 2026-01-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

**Topic:** Getting started with AWS: account, Budgets, IAM, VPC, EC2 (09/14/2026 – 09/18/2026)

### Week 1 Objectives

* Create and secure an AWS account and set cost alerts from day one.
* Learn the core concepts: IAM, VPC networking and EC2 virtual machines.
* Receive the ContractGuard specification and get to know the team.

### Tasks completed this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| 2   | Lab: *Creating Your First AWS Account* – create the account, enable MFA on root, create an admin IAM user so root is not used day to day. Receive the ContractGuard specification | 09/14/2026 | 09/14/2026 | [Lab 000001](https://000001.awsfcaj.com/) |
| 3   | Lab: *Managing Costs with AWS Budgets* – create a cost budget with email alerts at 50% and 80% of the credit | 09/15/2026 | 09/15/2026 | [Lab 000007](https://000007.awsfcaj.com/) |
| 4   | Lab: *Access Management with IAM* – users, groups, policies, roles, switch role; least privilege | 09/16/2026 | 09/16/2026 | [Lab 000002](https://000002.awsfcaj.com/) |
| 5   | Lab: *Networking Essentials with Amazon VPC* – public/private subnets, route tables, Internet Gateway, NAT Gateway, Security Groups and NACLs | 09/17/2026 | 09/17/2026 | [Lab 000003](https://000003.awsfcaj.com/) |
| 6   | Lab: *Compute Essentials with Amazon EC2* – launch instances, key pairs, EBS, user data, start/stop. Read the overview of the ContractGuard specification | 09/18/2026 | 09/18/2026 | [Lab 000004](https://000004.awsfcaj.com/)<br>ContractGuard specification (internal) |

### Week 1 Achievements

* An AWS account with MFA, an admin IAM user and AWS Budgets alerts at 50%/80% of the credit.
* Can tell IAM users, roles and policies apart; understand why roles beat static access keys.
* Understand public vs private subnets: the basis for placing the ContractGuard AI worker in a private subnet.
* Know that EBS is still billed while EC2 is stopped – important when estimating the demo environment cost.

### References

1. [Creating Your First AWS Account](https://000001.awsfcaj.com/)
2. [Managing Costs with AWS Budgets](https://000007.awsfcaj.com/)
3. [Access Management with AWS Identity and Access Management (IAM)](https://000002.awsfcaj.com/)
4. [Networking Essentials with Amazon Virtual Private Cloud (VPC)](https://000003.awsfcaj.com/)
5. [Compute Essentials with Amazon Elastic Compute Cloud (EC2)](https://000004.awsfcaj.com/)
