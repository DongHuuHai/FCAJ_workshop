---
title: "Event 3"
date: 2026-01-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event report: "FCAJ x FPTU: Cloud Mastery 1"

### Event information

| Item | Details |
| --- | --- |
| Event name | FCAJ x FPTU: Cloud Mastery 1 |
| Time | 09:00 – 12:00, Saturday, November 14, 2026 |
| Location | 26th Floor, Bitexco Financial Tower, No. 2 Hai Trieu, Ben Nghe Ward, District 1, Ho Chi Minh City (AWS Vietnam Office) |
| Organizers | First Cloud AI Journey (FCAJ) and FPT University (FPTU) |
| Registration | Through the FPTU Student Portal; seats were limited and registration closed once full |
| Role | Attendee / FPTU student and intern |

### Context

Cloud Mastery 1 came in the ninth week of the internship. By then ContractGuard was no longer a design on paper: the
worker read jobs from SQS, the legal pipeline wrote Articles into Supabase and Qdrant, and the team was connecting real
jobs from the web application's queues. At this stage the open questions were less about "how does this service work"
and more about "is this how a real company would do it". A morning of open Q&A with AWS specialists was a good place to
ask them.

### Event objectives

* Give FPTU students a place to meet and network.
* Explain enterprise cloud architecture and how AI runs in production at companies.
* Offer career orientation for students who want to work in cloud and AI.
* Build community spirit through a quiz and introduce AWS Student Community Day Vietnam 2026.

### Highlights

#### 1. Registration and organization

This was an official event for FPTU students, registered through the Student Portal and held at the AWS office with a
limited number of seats. Seats ran out quickly, which showed how many students are now interested in cloud and AI.

#### 2. Atmosphere at the AWS Vietnam office

The room was full, and the open space made it easy to talk with people from other teams and other cohorts. Many
students were working on projects similar to ContractGuard, so the conversations during the breaks were as useful as the
official program.

#### 3. A Q&A that kept going

The Q&A was the centre of the event and ran much longer than planned. Students asked about:

* **careers and interviews** – what to put on a CV, how to talk about a team project, how to prepare for technical
  interviews;
* **internship strategy** – how to choose between going deep in one area or learning broadly;
* **architecture** – when to use serverless, when containers are a better fit, and how to serve AI models in
  production.

The AWS speakers answered with examples from real projects instead of textbook definitions. A point that came up
several times was that there is rarely one right architecture: each choice is a trade-off between cost, effort,
reliability and speed, and a good engineer can explain why they chose one side.

#### 4. Minigame quiz

The event ended with an online quiz built on practical scenarios. One question asked how to tell an **enterprise AI
application** from an **academic AI prototype**. It sounded simple, but it summed up the whole morning.

#### 5. Teaser for AWS Student Community Day Vietnam 2026

The organizers introduced AWS Student Community Day Vietnam 2026, an upcoming cloud workshop for students.

### Key takeaways

* **Enterprise AI and academic AI solve different problems.** Academic AI usually tries to reach the highest accuracy
  on a fixed benchmark dataset. Enterprise AI has to solve a business problem on data that keeps changing, and it must
  be available, secure, scalable, affordable and explainable. A small gain in accuracy matters less than a system that
  fails safely.
* **Architecture is a set of trade-offs.** Being able to explain why a design was chosen is as important as the design.
* **Meeting the community in person shows what employers really expect.** The questions raised by other students also
  revealed aspects that had not yet been considered.
* **Asking questions fills gaps that self-study cannot.** Documentation explains how a service works, but not always
  when to use it or what goes wrong in practice.

### Application to the project

The difference between enterprise and academic AI became a checklist for reviewing ContractGuard:

* **Real inputs, not clean datasets.** Contracts arrive as PDF, DOCX or phone photos. The input-processing service
  checks files, extracts text and runs Vietnamese OCR before any agent sees them.
* **Fail clearly instead of hanging.** SQS sends a message to the dead-letter queue after three failed receives, a
  failed job is reported to the user as *failed* with an error code, and users can cancel a running analysis.
* **Correct under duplicate delivery.** SQS can deliver the same message twice, so the worker holds a lease in
  DynamoDB and uses conditional writes and idempotency keys so that one result never overwrites another.
* **Explainable results.** Every finding comes with a verbatim quote and a legal source, and the score is computed by
  versioned code. A user can see why a clause was marked as risky.
* **Private by default.** Contracts are sensitive data: telemetry carries no contract content and IAM permissions are
  split by bucket prefix, queue and table.
* **Cost in mind.** The AWS demo environment only runs around the showcase, and daily staging runs elsewhere to save
  credit.

AWS Student Community Day Vietnam 2026 is the next planned step to continue learning after the internship.

### Assessment of the event

Of the three events, this one offered the best opportunity to ask questions, since by then there was a real project
to ask about. The open discussion of trade-offs by AWS specialists confirmed some of the team's choices and raised
doubts about others, especially the parts of ContractGuard that still run on a single machine in one Availability
Zone. The event produced a concrete list of improvements for the team and a clearer idea of how to present the project.

### Check-in photo

![Check-in photo at Cloud Mastery 1](/images/4-EventParticipated/event3-checkin.jpg)
