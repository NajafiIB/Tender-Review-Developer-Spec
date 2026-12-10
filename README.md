# Tender Review Developer Spec

Developer repository for the tools, AI and chatbot that run bid/no-bid decision making in the company CRM.

## Start here

`docs/AI-Tender-Review-Specification-v2.md` is the guideline for developers. It defines what the AI must produce when it reviews a tender, RFQ or CTR request, and how the CRM must handle sign-off.

## What the specification covers

| Part | Section | What developers build |
|---|---|---|
| Four independent AI outputs | 5, 6, 7, 11 | Gating check, 6C questionnaire (19 questions, weighted score), Must Win analysis, clarifications and red flags with a client clarification Excel. Run as four separate AI calls |
| Reconciliation note | 11.3 | A short run that describes divergences between outputs without changing any of them |
| Reviewer corrections and change notes | 9 | Reviewers correct factual inputs, never scores. The AI adds a change note with the reviewer's name |
| Fixed CRM logic (code, not AI) | 10 | Votes, 66% threshold, 48-hour deadline with the Monday 5 pm GMT rule, deemed sign-off, daily reminder emails, executive review trigger, Win Strategy Form reminder |
| Output 5, indicative price estimate | 13 | Internal ballpark range with the mandatory disclaimer. No margin or contingency |
| Structured output format | 14 | JSON shape for writing results back to the CRM |
| Calibration | 12, Appendices A to C | Reviewer preferences, rules learned from corrections, past decisions, pricing reference data |

## Status of the specification

- Section 16 lists proposals that are **not active** until the owner approves them. Do not implement them yet.
- Section 15 lists assumptions that still need confirmation.
- Section 17 lists information still needed from the business.

## Data sensitivity

Appendices B and C contain company rates, prices, past bid decisions and client names. Review access and publication require the owner’s approval. Do not copy those appendices into prompts, logs, client-facing documents or the clarification Excel's client sheet.

## Related repository

The separate service-line knowledge base holds the service-line categorisation knowledge. It is loaded whole into each categorisation call, so do not put prompts, workflow or this specification there.
