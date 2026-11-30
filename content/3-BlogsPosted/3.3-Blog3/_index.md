---
title: "Blog 3"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AWS Serverless Architecture

&emsp; **Post link:** [https://www.facebook.com/groups/awsstudygroupfcj/permalink/2353172765447682/](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2353172765447682/)

&emsp; **Published on:** 11/29/2026

&emsp; **Topic / AWS service:** AWS Serverless Architecture – URL Shortener using API Gateway, Lambda, and DynamoDB

### Summary

The article describes a hands-on project that builds a working URL Shortener on AWS Serverless in approximately 30 minutes. It demonstrates how to create a scalable, low-cost application without managing servers, making it suitable for beginners learning AWS cloud services.

### Key points

* Architecture: Uses Amazon API Gateway to receive requests, AWS Lambda to process them, and Amazon DynamoDB to store short codes and original URLs.
* Implementation: Lambda uses Python and DynamoDB to retrieve the original URL and returns an HTTP 302 redirect.
* Key Lessons: Simple DynamoDB table design, passing URL parameters through API Gateway, and configuring IAM permissions.
* Cost Optimization: Leverages AWS Free Tier benefits for Lambda and DynamoDB, while recommending AWS Budget Alerts to monitor costs.

### Illustration

![Screenshot of the post](/images/3-BlogsPosted/blog3.png)

### References

1. [AWS Free Tier](https://aws.amazon.com/free/serverless)
2. [Theo dõi Free Tier (AWS Billing)](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/tracking-free-tier-usage.html)
3. [Lambda proxy integration cho HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html)
4. [Boto3 DynamoDB get_item](https://docs.aws.amazon.com/boto3/latest/reference/services/dynamodb/table/get_item.html)
