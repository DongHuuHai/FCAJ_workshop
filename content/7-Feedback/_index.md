---
title: "Sharing and Feedback"
date: 2026-01-01
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

The three-month internship at AWS Vietnam in the First Cloud AI Journey program (14/09/2026 – 14/12/2026) was a highly
valuable stage of academic and professional development. This section summarizes the main impressions, what worked
well, what could be improved, and suggestions for future cohorts.

### Impressions of the FCAJ internship program

#### 1. Working environment

The office on the 26th floor of Bitexco is modern, comfortable and quiet enough for a full day of focused work. More
important than the setting was access to real tools: AWS accounts, hands-on credits and the freedom to create, break
and rebuild resources. At university, most cloud knowledge comes from slides and diagrams. Here, a mistake in an IAM
policy made a request actually fail, and the error had to be read to understand why. That direct feedback taught more
than any lecture.

#### 2. Mentors and organizers

The mentors rarely gave answers directly. When a team was stuck, they asked questions back: *What does the error say?
Which role is making the call? What do the logs show?* This approach felt slow at first, but over time it changed the
way problems were debugged. Instead of guessing and changing random settings, the habit became reading the error,
checking CloudWatch Logs, following the request step by step and finding the root cause. The organizers kept the
program well structured, with clear milestones, regular check-ins and community events that kept motivation high.

#### 3. Relevance to academic studies

Before the internship, AI was mostly seen as a model running on a laptop or in a notebook, trained on a fixed dataset.
ContractGuard showed that the model is only one piece of a much larger system. A contract has to be uploaded safely
through a signed URL, checked and converted to text, split into clauses, queued, processed by three agents, checked for
invented quotes, scored by code, stored and shown back to the user, all while staying private and recoverable after a
crash. Each of those steps is a cloud problem, not a model problem. This is the most important lesson carried back to
university.

#### 4. Knowledge and skills gained

* **Technical skills:** IAM roles and least privilege, VPC and private subnets, VPC Endpoints, S3, SQS with
  dead-letter queues, DynamoDB conditional writes, ECS Fargate, CloudFront, Secrets Manager, Systems Manager Session
  Manager and CloudWatch Logs.
* **Architecture thinking:** reviewing a design through the six pillars of the AWS Well-Architected Framework and
  explaining the trade-off behind each choice.
* **Cost awareness:** estimating cost, choosing on-demand and free tiers where possible, and running the AWS demo
  environment only when needed.
* **Teamwork:** agreeing on a shared contract between the web and AI parts and keeping it in sync.
* **Documentation:** writing a workshop guide in both English and Vietnamese that others can follow step by step.

#### 5. Team and community

The team culture was open: anyone could propose an idea, and a good idea was accepted regardless of who suggested it.
When something failed, the discussion focused on the problem rather than on blame. The three community events
(Buildrathon Kickoff, the Cloud and AI Day watch party and Cloud Mastery 1) provided contact with engineers,
specialists and students from many backgrounds, and each event connected directly to a stage of the project.

#### 6. Policies and benefits

Interns had office access, AWS Skill Builder, hands-on credits and free invitations to industry events. These benefits
made learning by doing possible without concern for the cost of every experiment.

### Satisfaction level

| Very satisfied | Satisfied | Neutral | Not satisfied |
| --- | --- | --- | --- |
| ✅ | ☐ | ☐ | ☐ |

The most rewarding milestone of the internship was the first contract that went through the whole flow: uploaded from
the web application, picked up from the queue, analysed by the three agents, and returned with clauses, findings,
verbatim quotes, legal sources and risk scores, all on AWS infrastructure deployed by the team. After weeks of work on
separate pieces, seeing them run together justified every difficult week.

### Areas for improvement

The following suggestions come from real difficulties during the project and may help future cohorts:

* **Earlier AI labs.** The first weeks focus on networking and compute (VPC, EC2), which is the right foundation.
  Still, a short lab around weeks 3–4 on calling an AI service from Lambda or a container would help AI-focused teams
  start their core work sooner.
* **Early warning about service quotas.** New AWS accounts often start with low quotas for some services, and quota
  increases can take days. A clear warning in the first weeks, together with a suggested fallback plan, would save
  teams significant waiting time.
* **Regular office hours.** A weekly 45–60 minute online session for common blockers, such as IAM errors, CORS or
  networking issues, would help teams stuck on the same problems.
* **More sharing between teams.** A short mid-program session where teams present their architecture to each other
  would let everyone learn from different designs.

### Would the program be recommended to others? Why?

**Yes, strongly.** The program combines real AWS practice, a complete team project from design to deployment, mentors
who teach how to think, and a strong community. It is rare for students to find all of this in one place. FCAJ has
already been recommended to junior students.

### Next steps

After the internship, AWS Skill Builder will be used to prepare for the **AWS Certified Cloud Practitioner** and
**AWS Certified AI Practitioner** certifications, and work will continue on the parts of ContractGuard that are not
yet highly available. Sincere thanks go to the FCAJ organizers, the AWS Vietnam mentors, the ContractGuard team and the
university for this opportunity.
