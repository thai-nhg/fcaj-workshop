---
title: "Event 3"
date: 2026-01-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event report: "Fireside Chat with Dr. Werner Vogels"

| Item | Details |
| --- | --- |
| Event name | Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam |
| Date & time | 08:30–12:00, 10/02/2026 |
| Location | Level 26, Bitexco Financial Tower, Ho Chi Minh City |
| Role | Attendee |
| Speaker | Dr. Werner Vogels – VP & CTO, Amazon.com |

### Key takeaways

* How AWS grew out of Amazon's internal needs, and lessons from building systems at large scale.
* The "Renaissance Developer": a developer should understand business, systems and people, not just write code.
* Use AI to prototype quickly, but the builder stays responsible for the result.

### Check-in photo

![Check-in photo at the event](/images/4-EventParticipated/event3-checkin.png)

### Lessons learned / personal contribution

#### Lessons learned

* **Everything fails eventually:** at scale, failure is normal. A good system recovers on its own and loses no data when one part breaks.
* **Developers need to see beyond code:** understand users and systems, communicate, and make responsible decisions (the "Renaissance Developer").
* **AI speeds things up but does not take responsibility:** AI-written code must still be read, tested and checked for security before use.

#### Applying it to the ContractGuard project

* **Design for failure:** analysis jobs go through Amazon SQS; a failing job is retried up to 3 times and then moved to a separate dead-letter queue. Users can stop a running analysis and re-run it without losing earlier results.
* **No unchecked code is merged:** every pull request runs automated tests on GitHub Actions; I use AI to help write code but review it myself before merging.
* **Decisions are written down:** each design decision is recorded with its options and the reason for the choice, so the whole team and later readers understand it.
