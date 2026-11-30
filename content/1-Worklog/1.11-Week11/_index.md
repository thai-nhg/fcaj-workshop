---
title: "Week 11 Worklog"
date: 2026-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Deploy the web app on AWS.
* Finish the features and start writing the report.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Deployed the web app on AWS with the AWS CDK (written in C#) <br> - CloudFront serves the UI from S3 and forwards `/api` to an internal Application Load Balancer; the API runs on ECS Fargate (ARM64) with logs in CloudWatch <br> - No NAT Gateway to save cost; the security group only lets the Load Balancer reach the API <br> - The database connection string and Google keys are kept in AWS Secrets Manager, not in the code | 11/23/2026 | 11/23/2026 | [AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/home.html), [Amazon ECS on Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html), [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |
| 3 | - Deployment with GitHub Actions, no access keys <br> - Added a profile page | 11/24/2026 | 11/24/2026 | [GitHub Actions OIDC with AWS](https://docs.github.com/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services) |
| 4 | - Users can stop a running analysis <br> - Saving contract details no longer starts the analysis; the user starts it <br> - Fixed bugs in the upload and analysis flow | 11/25/2026 | 11/25/2026 | |
| 5 | - Highlighted risky clauses in Word files, compared two contract versions, added suggested chatbot questions <br> - Showed a clear error when the AI side is off <br> - Users can delete a contract version | 11/26/2026 | 11/26/2026 | |
| 6 | - Read the FCAJ report rules <br> - Started the workshop report <br> - Did the workshop clean-up part: deleted the AWS resources, took screenshots of each step, then rebuilt them | 11/27/2026 | 11/27/2026 | [FCAJ project requirements](https://hcm-rules.awsfcaj.com/project) |

### Week 11 Achievements:

* The web app runs entirely on AWS with automatic deployment.
* All features needed for the demo are done.
* Can use the AWS CDK to build infrastructure as code.
