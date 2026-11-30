---
title: "Event 1"
date: 2026-01-01
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Event report: "Buildrathon Kickoff: Code the Future with CMC Global"

### Event information

| Item | Details |
| --- | --- |
| Event name | Buildrathon Kickoff: Code the Future with CMC Global |
| Time | 09:00 – 12:00, Saturday, September 26, 2026 |
| Location | 26th Floor, Bitexco Financial Tower, 45 Ngo Duc Ke, Ben Nghe Ward, District 1, Ho Chi Minh City (AWS Vietnam Office) |
| Organizers | First Cloud AI Journey (FCAJ) Community and CMC Global |
| Role | Attendee |

### Speakers and guests

* **Mr. Huynh Hoang Long** – event host, administrator of the FCAJ Community
* **Cloud and AI specialists from CMC Global** – senior solution architects and technical leads
* **Technical mentors** – supported attendees during the hands-on challenge

### Context

The kickoff took place at the end of the second week of the internship. At that point the ContractGuard team had just
finished reading the project specification and was about to design the three-agent flow (classification, risk scoring
and recommendation). Calling a language model from code was already familiar, but two questions were still open: what
makes an "agent" different from a long prompt, and how companies put agents into production. The event addressed
exactly these questions with a morning on Generative AI and agentic AI on AWS, a career talk show and a hands-on
challenge. It was also the official start of the Buildrathon, which gave a view of the level other teams were aiming for.

### Event objectives

* Introduce the AWS infrastructure behind Generative AI and agentic AI architectures.
* Guide attendees through building a first AI Agent prototype.
* Share career advice from CMC Global leaders in a talk show.
* Connect students and form teams for the next Buildrathon stages.

### Key sessions

#### 1. Generative AI and AI Agents in real business scenarios

The first session started from the infrastructure: an AI application is not only a model, but also the compute that
serves it, the storage that holds its data, the network that isolates it and the identity layer that decides who can call
what. The speakers then explained the shift from **single-prompt LLM calls** to **agentic AI**. A single prompt answers
one question and stops. An agent receives a goal, plans several steps, decides which tool or API to call at each step,
reads the result and continues until the goal is reached or it has to give up.

CMC Global shared case studies where agents automate parts of business operations. A common pattern across all the
examples was a clear boundary: the agent could read only certain data and call only certain APIs, and a human or a rule
checked the output before it had any real effect. The agents were powerful, but never left without limits.

#### 2. Talk show: Growing a career in the Cloud and Generative AI era

The talk show was the most candid part of the morning. The guests described AI as an amplifier of existing ability: a
good engineer with AI becomes much faster, while a person without foundations only produces wrong code faster. Computer
science basics, cloud knowledge and the ability to read and debug a system still decide who stands out.

The guests also described what CMC Global looks for in interns and fresh graduates:

* a proactive attitude – asking questions and taking ownership instead of waiting for tasks;
* a foundation in cloud and data, not only in one framework;
* adaptability, because tools change every few months;
* real hands-on projects that can be explained in depth during an interview.

Finally, a roadmap was suggested: start with the fundamentals (networking, Linux, one programming language), move to
cloud services and data, then to building and operating AI systems in production.

#### 3. Hands-on: AI Agent Challenge

In the challenge, attendees built a small AI Agent on AWS during the session. The exercise had three parts:

1. **Prompt engineering:** writing an instruction that defines the agent's role, task and limits.
2. **RAG with a Knowledge Base:** connecting the agent to a set of documents so that it answers from real data
   instead of guessing. Without the knowledge base the agent confidently gave wrong answers; with it, the answers
   pointed to their source.
3. **Action Groups:** describing an API so the agent could decide by itself when to call it and with which parameters.

Mentors moved between the tables and helped debug live. Most problems were not about the model at all, but about
permissions, inaccurate parameter descriptions or a knowledge base that had not finished syncing.

#### 4. Ice-breaking and networking

The last part was networking. Students from different majors and universities talked with engineers from CMC Global
and the FCAJ community, and mixed teams were formed for the next Buildrathon stages.

### Key takeaways

* **AI will not replace people, but people who use AI well and understand the cloud will move ahead faster.** Learning
  should cover not only models but also the system around them.
* **The value of a job is not only the salary.** Networking, practical experience and the chance to work on large
  systems shape a career just as much.
* **A production AI agent is built from a few clear pieces:** a foundation model, a knowledge base, tools it can call
  (function calling) and guardrails that limit what it may do. Each piece can be tested on its own.
* **Structured prompts and RAG make the output more stable.** The model should be asked to answer from evidence, and
  the system should be able to check that evidence.

### Application to the project

The event came at the right time for ContractGuard, and several ideas went directly into the design:

* **One narrow job per agent.** ContractGuard splits the analysis into three agents: Agent 1 splits and classifies
  clauses, Agent 2 checks risk rules and looks up Vietnamese legal grounds, Agent 3 writes recommendations and rewritten
  clauses. The session confirmed that small, focused agents are easier to prompt, test and debug than one large agent.
* **The same prompt structure everywhere.** Every agent prompt follows the same frame: role, instruction, context and
  constraints, in both Vietnamese and English.
* **The model is never trusted blindly.** The demo showed how easily an agent invents an answer without evidence. In
  ContractGuard, code checks that every quote returned by an agent is a verbatim substring of its clause, findings with
  wrong quotes are dropped, and the risk score is calculated by versioned code, never by the model.
* **Tools with limits.** Agents 2 and 3 reach the legal knowledge base only through a read-only MCP gateway, the same
  idea as the Action Groups in the challenge: the agent can call tools, but only those it is allowed to.
* **Continuous practice.** The FCAJ hands-on labs continued before each project milestone so that infrastructure work
  would not slow the team down.

### Assessment of the event

The CMC Global speakers and Mr. Long gave a practical view of how companies use AI agents today, quite different from
typical online demos. Building an agent live with mentors debugging on the spot was the most valuable part of the
morning, since the errors taught more than the parts that worked the first time. The venue on the 26th floor was
comfortable and offered many chances to connect with other students learning cloud and AI. The event left the team
with a clearer picture of what had to be built and why.

### Check-in photo

![Check-in photo at Buildrathon Kickoff](/images/4-EventParticipated/event1-checkin.jpg)
