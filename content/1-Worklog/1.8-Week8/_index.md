---
title: "Week 8 Worklog"
date: 2026-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Set up the backend and frontend and get the first main flow working.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Created the first database tables (workspaces, contracts, analysis runs) with EF Core migrations <br> - Emulated S3 and SQS locally with LocalStack <br> - Sent analysis requests to the AI through Amazon SQS and received the results | 11/02/2026 | 11/02/2026 | [EF Core Migrations](https://learn.microsoft.com/ef/core/managing-schemas/migrations/), [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html), [LocalStack](https://docs.localstack.cloud/) |
| 3 | - Wrote a script that imitates the AI side for testing before the model was ready <br> - Wrote automated backend tests <br> - Packaged the API with Docker and ran it with the database and LocalStack via Docker Compose | 11/03/2026 | 11/03/2026 | [Docker](https://docs.docker.com/get-started/) |
| 4 | - Set up the React frontend skeleton <br> - Automated checks with GitHub Actions | 11/04/2026 | 11/04/2026 | [GitHub Actions](https://docs.github.com/actions) |
| 5 | - Reviewed the backend and frontend skeleton and pushed it to the team repository <br> - Sign-up, email verification and sign-in <br> - Separate workspaces for each user and organisation | 11/05/2026 | 11/05/2026 | |
| 6 | - Uploaded contracts to Amazon S3 and started the analysis <br> - Viewed analysis results, viewed and downloaded the original file, chat sidebar <br> - Fixed the automated checks and finished the main flow: upload → send to the AI → view the result | 11/06/2026 | 11/06/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html), [GitHub Actions](https://docs.github.com/actions) |

### Week 8 Achievements:

* The main flow works locally: upload a contract → send it to the AI → view the result.
* Understand how S3 and SQS separate the web app from the AI.
