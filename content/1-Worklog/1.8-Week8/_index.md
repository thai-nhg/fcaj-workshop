---
title: "Week 8 Worklog"
date: 2026-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives

* Set up the backend and frontend and get the first main flow working.

### Tasks completed this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Tuesday | - Set up the ASP.NET Core backend, React frontend and PostgreSQL database <br> - Uploaded contracts to Amazon S3 and sent analysis requests to the AI through Amazon SQS <br> - Emulated S3 and SQS locally with LocalStack for testing <br> - Sign-up, sign-in and viewing analysis results <br> - Packaged with Docker, automated checks with GitHub Actions | 11/03/2026 | 11/03/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html), [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html), [LocalStack](https://docs.localstack.cloud/) |

### Week 8 Achievements

* The main flow works locally: upload a contract → send it to the AI → view the result.
* Understand how S3 and SQS separate the web app from the AI.

### References

1. [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
2. [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
3. [LocalStack Docs](https://docs.localstack.cloud/)
4. [GitHub Actions](https://docs.github.com/actions)
