---
title: "Event 4"
date: 2026-01-01
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Event report: "Enterprise AI on AWS Cloud: From Prototype to Production"

| Item | Details |
| --- | --- |
| Event name | Enterprise AI on AWS Cloud: From Prototype to Production |
| Date & time | 09:00–12:00, 11/14/2026 |
| Location | Level 26, Bitexco Financial Tower, Ho Chi Minh City |
| Role | Attendee |
| Speakers | Khang Duong, Phuong Huyen, Bao Nguyen, Khuong Huynh |

### Key takeaways

* The pillars for taking AI from prototype to production: reliability, security, cost and operational monitoring.
* The difference between training and inference, and how to scale inference.
* Architecture patterns for several cooperating agents (multi-agent).

### Check-in photo

![Check-in photo at the event](/images/4-EventParticipated/event4-checkin.png)

### Lessons learned / personal contribution

#### Lessons learned

* **Production is not a prototype:** a prototype only has to work once; production must run reliably every day, stay secure, scale and fit the budget.
* **AI cost is counted in tokens:** longer prompts and answers cost more and run slower. Shorter prompts, capped answer length and caching reduce both.
* **Pick the agent pattern that fits the problem:** agents can run in sequence, in parallel, under a supervisor, or with one agent reviewing another's output.

#### Applying it to the ContractGuard project

* **Security:** the AI runs on EC2 in a private network, reaches the outside only through a proxy and VPC endpoints, and has no inbound port open to the Internet.
* **Reliability and monitoring:** the web app and the AI talk through queues, so a slow AI never freezes the web app; an analysis that stays silent too long reports an error. A progress bar shows users the current step, and the AI team traces every model call with Langfuse.
* **Cost:** the model's output length is capped to cut the time and tokens spent on each contract.
