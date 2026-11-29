---
title: "Blog 2 - Serverless is cheap because of the architecture, not the free tier"
date: 2026-11-27
weight: 2
chapter: false
---

# Blog 2: Serverless is cheap because of the architecture, not the free tier

### Post

- **Community:** AWS Study Group VN (Facebook)
- [**Link:**](https://www.facebook.com/groups/awsstudygroupfcj/posts/2350185095746449)

### Summary

- Prices come from the Price List API, not copied tables: API Gateway 1.25 USD/million requests, Lambda 0.20 USD/million.
- Without any free tier: 1/10/100 users cost about 0.50 / 0.53 / 0.78 USD per month — mostly fixed cost.
- Always-free (Lambda, CloudFront, 10 CloudWatch alarms) versus 12-month free tier (API Gateway, S3).
- Three cost traps: CloudWatch Logs ingest, CloudFront egress, DynamoDB on-demand without request free tier.
- WAF is the largest fixed cost once the app is public: 9 USD/month (ACL + 4 rules), enabled at the right time.
- Cheap is not free, and cheap is not secure.

### What I learned

- Estimates must use real prices and real usage.
- At small scale, fixed costs dominate the bill.
- Adding a security service is a cost decision, not only a technical one.
