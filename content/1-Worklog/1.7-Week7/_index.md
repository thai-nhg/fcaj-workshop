---
title: "Week 7 Worklog"
date: 2026-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Finalise the requirements.
* Design the system architecture on AWS.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Reviewed the requirements with the team <br> - Narrowed the scope to fit the demo | 10/26/2026 | 10/26/2026 | |
| 3 | - Finalised the first version of the requirements as the basis for coding; from now on changes need a change request approved by the team <br> - Set time targets: analyse a 20-page contract in about 2 minutes, first chatbot words within 15 seconds <br> - Created the backend code skeleton in the team repository | 10/27/2026 | 10/27/2026 | |
| 4 | - Designed the system: chose the AWS service for each part <br> - Estimated users and load | 10/28/2026 | 10/28/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| 5 | - Estimated the cost of each part with the AWS Pricing Calculator: Load Balancer, Fargate, database, IPv4 addresses, CloudFront, S3, SQS <br> - Learned that for a small system, fixed costs (Load Balancer, database, IPv4) outweigh usage costs <br> - Planned savings: build and test locally first, set up AWS only near the end; AWS Budgets alerts at 50% and 80% | 10/29/2026 | 10/29/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 6 | - Drew the AWS architecture diagram in draw.io <br> - Showed the flow: CloudFront serves the UI and forwards API calls to the Load Balancer, the API runs on ECS Fargate; contracts are stored in S3 and analysis jobs go to the AI through SQS <br> - Marked which parts belong to the web team and which to the AI team | 10/30/2026 | 10/30/2026 | [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |

### Week 7 Achievements:

* The requirements are final and serve as the basis for coding.
* An AWS architecture diagram and a cost estimate.
