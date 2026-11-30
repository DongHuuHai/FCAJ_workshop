---
title: "Week 7 Worklog"
date: 2026-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Topic:** Result schema, 3-agent prompts and scoring (10/26/2026 – 10/30/2026)

### Week 7 Objectives

* Finalise the result schema and validate it in code.
* Write bilingual prompts for the three agents and connect the real Gemini model.
* Score risk with a versioned formula instead of letting the model produce numbers.

### Tasks completed this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| 2   | JSON result schema: clauses, findings, citations, scores for 7 risk groups, recommendations; write the validator | 10/26/2026 | 10/26/2026 | ContractGuard specification (internal) |
| 3   | Bilingual prompts for Agent 1 and Agent 2; connect *gemini-3.5-flash-lite* with function calling; retry on 429/5xx using *retryDelay* | 10/27/2026 | 10/27/2026 | [Gemini API – function calling](https://ai.google.dev/gemini-api/docs/function-calling) |
| 4   | Agent 3 prompt (recommendations, rewritten clauses with sources); check that citations are verbatim substrings, drop bad findings, at most 2 repair attempts | 10/28/2026 | 10/28/2026 | [Gemini API – function calling](https://ai.google.dev/gemini-api/docs/function-calling) |
| 5   | Versioned scoring formula computed in code; run on sample contracts and compare with manual review | 10/29/2026 | 10/29/2026 | ContractGuard specification (internal) |
| 6   | Lab: *Machine Learning with Amazon SageMaker* – extra learning to compare self-hosting a model with calling a model API such as Gemini | 10/30/2026 | 10/30/2026 | [Lab 000200](https://000200.awsfcaj.com/) |

### Week 7 Achievements

* The three agents run on real Gemini and every output passes schema validation.
* Fabricated citations are dropped and never scored.
* Risk scores are reproducible because code computes them from a versioned formula (week 7 milestone met).

### References

1. [Machine Learning with Amazon SageMaker](https://000200.awsfcaj.com/)
2. [Gemini API – function calling](https://ai.google.dev/gemini-api/docs/function-calling)
