---
title: "Week 8 Worklog"
date: 2026-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Topic:** Testing the 3 agents on Gemini, learning IaC and CloudWatch (11/02/2026 – 11/06/2026)

{{% notice note %}}
This week the web team builds the web infrastructure with AWS CDK and GitHub Actions. The AI side focuses on testing model quality and learning more services.
{{% /notice %}}

### Week 8 Objectives

* Measure quality and cost of the 3-agent flow on real Gemini.
* Test hard cases: prompt injection, bilingual contracts, 429 errors.
* Learn more about Infrastructure as Code and CloudWatch.

### Tasks completed this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| 2   | Lab: *Infrastructure as Code with AWS CloudFormation* – templates, stacks, change sets, parameters | 11/02/2026 | 11/02/2026 | [Lab 000037](https://000037.awsfcaj.com/) |
| 3   | Run the sample contracts through the 3 agents: schema pass rate, rejected-citation rate, time per job, input/output tokens | 11/03/2026 | 11/03/2026 | [Gemini API – function calling](https://ai.google.dev/gemini-api/docs/function-calling) |
| 4   | Lab: *Cloud Development Kit (AWS CDK) Essentials* – constructs, stacks, `cdk deploy`; understand how the web team builds its infrastructure | 11/04/2026 | 11/04/2026 | [Lab 000038](https://000038.awsfcaj.com/) |
| 5   | Test prompt injection inside contract text, English and bilingual contracts, simulated 429 errors to check retry and backoff | 11/05/2026 | 11/05/2026 | [Gemini API – function calling](https://ai.google.dev/gemini-api/docs/function-calling) |
| 6   | Lab: *Monitoring with Amazon CloudWatch* – metrics, log groups, alarms, dashboards | 11/06/2026 | 11/06/2026 | [Lab 000008](https://000008.awsfcaj.com/) |

### Week 8 Achievements

* First numbers on tokens and time per job, used for the Gemini cost estimate.
* Prompt injection does not change agent behaviour; retries handle transient 429 errors.
* Know CloudFormation and CDK well enough to read the web team's infrastructure.

### References

1. [Infrastructure as Code with AWS CloudFormation](https://000037.awsfcaj.com/)
2. [Cloud Development Kit (AWS CDK) Essentials](https://000038.awsfcaj.com/)
3. [Monitoring with Amazon CloudWatch](https://000008.awsfcaj.com/)
4. [Gemini API – function calling](https://ai.google.dev/gemini-api/docs/function-calling)
