---
title: "Event 2"
date: 2026-01-01
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Event report: "AWS Cloud & AI Day Vietnam 2026"

| Item | Details |
| --- | --- |
| Event name | AWS Cloud & AI Day Vietnam 2026 (watch party) |
| Date & time | 09/29/2026 |
| Location | AWS office, Level 26, Bitexco Financial Tower, Ho Chi Minh City; live stream of the main stage in Hanoi |
| Role | Attendee |
| Organiser | Amazon Web Services |
| Speakers | Dr. Werner Vogels – VP & CTO, Amazon.com, with speakers from AWS and businesses |

### Key takeaways

* Agentic AI in software development: AI does not only suggest code but carries out several steps on its own.
* Data must be ready for AI: clean, governed and retrievable (RAG).
* Keeping model costs under control on AWS.

### Check-in photo

![Check-in photo at the event](/images/4-EventParticipated/event2-checkin.png)

### Lessons learned / personal contribution

#### Lessons learned

* **Agentic AI changes how software is built:** AI does not only suggest but carries out several steps, so builders need to split the problem into clear, checkable steps.
* **Data decides AI quality:** a good model with dirty or unsearchable data still gives wrong answers. Data must be cleaned, governed and retrievable (RAG).
* **Cost is a design requirement:** the number of model calls, the answer length and the machine hours all cost money, so they must be planned from the start.

#### Applying it to the ContractGuard project

* **Analysis split into steps:** the system uses three agents in sequence: classify clauses, score risks, suggest rewrites. Each step has its own output, so it is easy to check.
* **A dedicated legal data store:** the AI team prepared a store of Vietnamese legal texts with semantic search, so every risk can cite its legal basis.
* **Saving AWS cost:** the AI machine runs only when the web app runs; the AWS demo environment runs only for a few days around the presentation.
