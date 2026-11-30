---
title: "Event 2"
date: 2026-01-01
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Event report: "AWS Cloud and AI Day Hanoi 2026 (HCMC Watch Party)"

### Event information

| Item | Details |
| --- | --- |
| Event name | AWS Cloud and AI Day Hanoi 2026 |
| Time | 07:30 – 17:00 (UTC+7), Tuesday, September 29, 2026 |
| Format | Free one-day in-person event in Hanoi; the keynote and selected sessions were streamed to a watch party in Ho Chi Minh City |
| Location | AWS Vietnam Office, 26th Floor Bitexco, Ho Chi Minh City (watch party) |
| Role | Attendee (followed the live streams at the HCMC watch party) |
| Event page | [aws.amazon.com/vi/events/cloud-day-hanoi](https://aws.amazon.com/vi/events/cloud-day-hanoi/) |

### Context

Cloud and AI Day is one of the largest AWS events in Vietnam each year. It took place in the third week of the
internship, only a few days after the Buildrathon Kickoff. The kickoff had shown how a single agent is built; this event
offered the bigger picture: how large companies in Vietnam actually run AI in production, and which parts of the system
they consider the hardest. The HCMC watch party let interns follow the main sessions together at the AWS office.

### Event objectives

* Show how cloud and AI help builders turn ideas into products running in production.
* Introduce agentic AI for software development, legacy modernization and cloud security.
* Share case studies from enterprises in Vietnam.
* Connect the builder community in Vietnam.

### Keynote speakers

* **H.E. Jennifer Wicks** – U.S. Ambassador to Vietnam
* **Dr. Werner Vogels** – CTO, Amazon.com
* **Eric Yeo** – Country General Manager, Malaysia, Vietnam, Indochina, AWS
* **Mai Le** – Director of Product Management, Katalon
* **Dr. Jens Lottner** – CEO, Techcombank

### Sessions followed at the HCMC watch party

| Time | Session |
| --- | --- |
| 09:00 | Keynote: "Why not make every idea possible?" |
| 11:00 | Building Software Like Never Before with Agentic AI |
| 14:00 | Building an AI-Ready Data Foundation and Migration at Scale with AWS Transform |

### Key technical highlights

#### 1. Keynote: making every idea possible

The keynote focused on giving builders the tools to turn an idea into a working product quickly. Techcombank and
Katalon shared how they transformed their products and operations with cloud and AI. The central message of the
keynote was that the technology is no longer the main barrier; the hard part is choosing the right problem and building
a system that people can trust. Agentic AI was the main theme of the whole day.

#### 2. Building software with agentic AI

This session described how AI in software development is moving from **code completion** to **agents** that:

* break a requirement down into smaller tasks;
* write the code for each task;
* generate unit tests and run them;
* read the errors and fix the code in a loop until the tests pass.

As a result, developers spend less time typing code and more time as **architects and reviewers**: defining the
problem clearly, setting the boundaries and checking what the agent produced. A developer who cannot judge whether the
generated code is correct, secure and efficient gains very little from these tools.

#### 3. An AI-ready data foundation

The afternoon session repeated one idea many times: **a model is only as good as its data**. Before building AI,
companies need a pipeline that ingests data, cleans it, catalogues it so people can find it, and governs who can access
it. Managed services such as Amazon S3, AWS Glue and Amazon OpenSearch Service were presented as the usual building
blocks. A good model on top of messy, outdated or unauthorised data produces results that nobody should trust.

#### 4. Migration at scale with AWS Transform

The last session showed AWS Transform using AI agents to automate code transformation, database schema conversion and
the modernization of large monolithic systems. This was interesting because it is not "new" AI work: it is agents
applied to the slow, risky work of moving old systems to the cloud.

### Key takeaways

* **AI is already in production in Vietnam.** Banks and software companies here are using it in real products, not
  only in experiments.
* **Sustainable AI rests on three things:** a solid data foundation on the cloud, clear identity and security
  boundaries, and observability so that the team can see what the system is doing.
* **Cloud skills and AI skills have to grow together.** Knowing only models or only infrastructure is no longer
  enough for an engineer who wants to build AI products.
* **The developer's role is changing.** Writing code becomes cheaper; understanding the system and reviewing its
  output becomes more valuable.

### Application to the project

* **Data first in ContractGuard.** The idea of an AI-ready data foundation closely matches the project's legal data
  pipeline.
  Amazon EventBridge Scheduler triggers law collection from vanban.chinhphu.vn, the original documents are kept on S3,
  and each Article is stored with its version and validity dates in Supabase and Qdrant. Because of this, RAG returns
  only provisions that are in force by default. If this step were weak, all three agents would give wrong legal grounds
  no matter how good the prompts were.
* **Security boundaries.** The AI worker runs in a private subnet with no public IP and no inbound rule. It reaches AWS
  services through VPC Endpoints and the Internet only through an allowlist proxy. The two AWS accounts exchange data
  only through S3 and SQS with cross-account IAM. The event framed these choices as part of making AI
  trustworthy, not as extra work.
* **Observability.** Each AI stage sends a trace to Langfuse, and API logs go to CloudWatch Logs, so that a failed
  analysis can be explained instead of guessed.
* **Managed services where possible.** S3, SQS, DynamoDB on-demand and ECS Fargate let the team spend time on the AI
  logic instead of servers.
* **Using AI assistants carefully.** AI assistants are used for boilerplate code and documentation, while
  architecture, IAM policies and cost decisions are always reviewed by hand.

### Assessment of the event

The event was followed together with other interns at the AWS office. Even though it was a live stream, the
atmosphere was lively, and the sessions were discussed during the breaks. The talks linked directly to the daily labs
(S3, IAM, CloudWatch, queues and containers), which made the content easy to follow. Seeing the CTO of Amazon and the
CEO of a large Vietnamese bank discuss the same problems faced in a student project made the work feel more real.

### Check-in photo

![Check-in photo at the HCMC watch party](/images/4-EventParticipated/event2-checkin.jpg)
