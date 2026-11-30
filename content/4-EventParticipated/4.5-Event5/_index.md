---
title: "Event 5"
date: 2026-01-01
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Event report: "AWS Student Community Day Vietnam 2026"

| Item | Details |
| --- | --- |
| Event name | AWS Student Community Day Vietnam 2026 |
| Date & time | 08:30–11:30, 11/21/2026 |
| Location | AWS office, Level 26, Bitexco Financial Tower, Ho Chi Minh City |
| Role | Attendee |
| Organisers | The AWS Student Builder Groups of HUFLIT, HCMUTE, PTIT HCMC and SGU, as part of FCAJ |

### Key takeaways

* How student groups learn and build on AWS.
* Securing an enterprise cloud environment: permissions, separate accounts, monitoring.
* Project talks from 4 student groups and an AWS quiz.

### Check-in photo

![Check-in photo at the event](/images/4-EventParticipated/event5-checkin.png)

### Lessons learned / personal contribution

#### Lessons learned

* **Least privilege:** every person and service gets only the permissions it needs, so one leaked account does not expose the whole system.
* **No secrets in code:** access keys and passwords belong in a dedicated, rotatable store, never in the repository.
* **Know who did what:** the system should record important actions so incidents can be traced.

#### Applying it to the ContractGuard project

* **Least privilege:** each IAM role can read or write only the S3 bucket and queues it needs; the AI and the web app live in two separate AWS accounts.
* **No long-lived access keys:** GitHub Actions signs in to AWS with OIDC when deploying; the AI's API keys live in AWS Secrets Manager; `.env` files are never committed.
* **Audit log:** the web app records important actions on contracts such as upload, sharing and deletion. The 20-minute student project talks also helped me plan a short project demo.
