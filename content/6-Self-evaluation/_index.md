---
title: "Self-evaluation"
date: 2026-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

This section evaluates the internship at **Amazon Web Services Vietnam Company Limited** (First Cloud AI Journey
program) from **14/09/2026** to **14/12/2026**, during which the intern took part in the **ContractGuard – AI contract
risk analysis on AWS** project, building the AI system (model).

### Overview of the internship

At the start of the internship, cloud computing was understood mainly as "a server somewhere else". By the end, the
intern could explain why a system is split the way it is and what would break if one part were removed. ContractGuard
consists of two parts in two AWS accounts: a web application (React on S3 and CloudFront, an ASP.NET Core API on ECS
Fargate) and an AI system with three agents running in a private subnet. The two parts never call each other
directly; they exchange requests and results only through Amazon S3 and Amazon SQS with cross-account IAM.
Understanding the reasons behind this design was the main thread of the internship.

Progress went through three stages:

1. **Weeks 1–2 – foundations.** IAM, VPC, EC2, S3, SQS and DynamoDB were learned through the FCAJ labs, alongside
   reading the ContractGuard specification and the protocol between the web and AI parts.
2. **Weeks 3–10 – building the AI system.** The work covered the three-agent flow, document preprocessing, an
   asynchronous worker on queues, IAM permissions split by bucket prefix, queue and table, containers, the legal RAG
   pipeline, prompts and scoring, and finally the connection to the web application's queues. The weeks when the web
   team worked on its own part were used for model testing and learning more services. This stage brought the most
   mistakes and the most learning, largely through CloudWatch Logs and Langfuse traces.
3. **Weeks 11–12 – deployment and wrap-up.** The isolated VPC was built, the AI stack was deployed to EC2, and the
   report and bilingual workshop guide were written; the report was submitted on 11/30/2026, followed by a review and
   cleanup of the AWS resources.

Throughout the internship, office rules were followed, the AWS community events at Bitexco were attended and the
worklog was written honestly every week, including the weeks when work did not go as planned.

### Self-assessment table

| No. | Criterion | Good | Fair | Average | Comment |
| --- | --- | --- | --- | --- | --- |
| 1 | **Professional knowledge & skills** | ☐ | ✅ | ☐ | Solid grasp of the core AWS services in the project; networking and security still need more depth |
| 2 | **Ability to learn** | ✅ | ☐ | ☐ | SQS, ECS Fargate, VPC Endpoints and RAG were picked up quickly through labs and documentation |
| 3 | **Proactiveness** | ☐ | ✅ | ☐ | Tasks were taken on independently, but help was sometimes requested too late |
| 4 | **Sense of responsibility** | ✅ | ☐ | ☐ | Assigned tasks were finished on time and own bugs were fixed |
| 5 | **Discipline** | ✅ | ☐ | ☐ | Office hours, rules and the weekly worklog were followed consistently |
| 6 | **Progressive mindset** | ☐ | ✅ | ☐ | Open to feedback; designs were changed when the team found a better option |
| 7 | **Communication** | ☐ | ✅ | ☐ | Clear in team chats; presenting to large groups still needs more confidence |
| 8 | **Teamwork** | ✅ | ☐ | ☐ | Good coordination with web and AI members on the S3/SQS contract between the two parts |
| 9 | **Professional conduct** | ✅ | ☐ | ☐ | Respectful with mentors and teammates; contract data kept private |
| 10 | **Problem-solving skills** | ☐ | ✅ | ☐ | Queue, permission and container errors were debugged through CloudWatch Logs |
| 11 | **Contribution to project/team** | ☐ | ✅ | ☐ | Contributed to the deployment and workshop guide of ContractGuard |
| 12 | **Overall** | ☐ | ✅ | ☐ | Clear progress over the internship, with defined areas still to grow |

### Basis for the assessment

**Criteria rated "Good".**

* **Ability to learn.** Most services in ContractGuard were new at the start. Each one was learned in the same order:
  the lab first, then the official documentation for the parts the lab skipped, then application in the project. SQS,
  for example, was first used as a simple queue; only later did visibility timeouts, dead-letter queues and the rule of
  deleting a message only after the result is safely stored become clear.
* **Responsibility and discipline.** Assigned tasks were completed on time and bugs were not left for others to fix.
  The worklog records both progress and problems, since a worklog that only shows success is of little use.
* **Teamwork.** The web and AI parts of ContractGuard depend on a shared contract: the message format on the queues,
  the S3 prefixes (*quarantine/*, *clean/*, *results/*) and the job states. Keeping this contract consistent required
  constant communication between both sides, and this was handled well.
* **Professional conduct.** Contracts are sensitive data. Test contracts were kept out of logs and traces, no secrets
  were placed in code, and Secrets Manager and IAM roles were used instead of static access keys.

**Criteria rated "Fair".**

* **Professional knowledge.** The services in the architecture can be used and explained, but knowledge of networking
  and security is still shallow. An existing VPC design can be followed; designing one from scratch is not yet
  comfortable.
* **Proactiveness and problem-solving.** Problems were usually attacked independently first, which is positive, but
  at times too much time was spent on a permission error or a quota limit before asking a mentor.
* **Communication.** Written and small-group communication is clear, but presenting the architecture to a larger
  audience and answering detailed questions on the spot still causes hesitation.
* **Contribution and overall.** Real work was contributed to the project, but the core AI design was a team effort
  led by other members, so "Fair" is the more honest rating.

### Areas to improve and action plan

| Area | Observation | Planned action |
| --- | --- | --- |
| **AWS networking and security** | VPC, subnets, endpoints and security groups were mostly configured by following lab steps | Redraw the ContractGuard network without notes, then study VPC design and IAM permission boundaries on AWS Skill Builder |
| **Presenting technical work** | Explanations are strong in writing but weaker when speaking to a large group | Practise a five-minute architecture presentation and prepare answers to the most likely questions |
| **Cost from the start** | The team only looked at cost seriously after the design was finished | Estimate cost with the AWS Pricing Calculator and set AWS Budgets at the start of every new project |
| **Asking for help earlier** | Some blockers lasted longer than necessary | Apply a time limit: after one hour stuck, write down what was tried and ask a mentor |
| **High availability** | Parts of the AI system still run on one machine in one Availability Zone | Study multi-AZ designs for these components and add CloudWatch Alarms on queue age and the DLQ |

### Conclusion

The most important outcome of the internship is not a list of services but a way of thinking: every part of a system
should have a reason to exist, a clear boundary and a way to fail safely. There is still a gap to the level of a
professional cloud engineer, but the path to close it is now clear.
