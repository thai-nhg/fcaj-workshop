---
title: "Event 1"
date: 2026-01-01
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Event report: "FCAJ Buildathon 2026 Kick-off"

| Item | Details |
| --- | --- |
| Event name | FCAJ Buildathon 2026 Kick-off – Code the Future with CMC Global |
| Date & time | 09:00–12:00, 09/26/2026 |
| Location | AWS office, Level 26, Bitexco Financial Tower, Ho Chi Minh City |
| Role | Attendee |
| Organisers | First Cloud AI Journey (FCAJ) with CMC Global |
| Speakers | Thien Lu – PM, FCAJ; Truong Bui – Tech Leader, CMC Global; Phong Pham – PM, FCAJ |

### Key takeaways

* The Buildathon rules, timeline and product requirements.
* A talk on how to think when building a chatbot or AI agent: start from the user's problem, not from the technology.
* Career guidance in Cloud and AI, and a mock interview.

### Check-in photo

![Check-in photo at the event](/images/4-EventParticipated/event1-checkin.jpg)

### Lessons learned / personal contribution

#### Lessons learned

* **Start from the problem, not the technology:** a chatbot or AI agent only has value when it solves a concrete user task. Choosing the model or framework comes later.
* **Keep the scope narrow:** a demo product should do one main flow well rather than many features halfway.
* **Always have a fallback when the AI fails:** the model can be slow or wrong, so the system must report a clear error instead of hanging.

#### Applying it to the ContractGuard project

* **A real problem:** the team chose contract risk review for small and medium businesses, which usually have no legal department.
* **A smaller scope to meet the demo:** two-factor sign-in (MFA) and scanned documents were left out of the first version, to focus on upload → analysis → results.
* **Split the work and agree on the interface early:** three parts (web, AI, security); the web app and the AI share one data format so they can be built in parallel. When the AI is down, the web app reports an error after a timeout instead of leaving the user waiting.
