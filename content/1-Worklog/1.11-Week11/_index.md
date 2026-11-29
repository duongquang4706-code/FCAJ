---
title: "Week 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Week 11: Monitoring, WAF & edge infrastructure

### Week 11 Objectives:

- Monitoring, rate limiting, cost.
- Move the edge layer into CloudFormation, enable WAF.
- Cut over the domain and run final tests.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Monitoring** <br> - 5 alarms, dashboard, 7-day log retention. <br> - Metric filter for unhandled errors. | 23/11/2026 | 23/11/2026 | https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ |
| 2 | **Rate limit & caps** <br> - 10 req/s, burst 20; title 200 chars, content 100 KB. <br> - 60 parallel requests return 503. | 24/11/2026 | 24/11/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-throttling.html |
| 3 | **Cost** <br> - Check the price list, write the cost notes. <br> - Review invoices, set the budget, estimate 1/10/100 users. | 25/11/2026 | 25/11/2026 | https://calculator.aws/ |
| 4 | **WAF & drop allowlist** <br> - Managed rules + per-IP rate limit. <br> - Override `SizeRestrictions_BODY` to Count so large notes pass. | 26/11/2026 | 26/11/2026 | https://docs.aws.amazon.com/waf/latest/developerguide/ |
| 5 | **Edge IaC & cutover** <br> - CloudFormation stack: CloudFront, WAF, function, OAC, key group. <br> - Signed cookies for images, domain cutover, smoke test 33/33. | 27/11/2026 | 27/11/2026 | https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-cloudfront-distribution.html |

### Week 11 Achievements:

- Alerts, rate limiting and WAF in place.
- The whole edge layer is reproducible with CloudFormation.
- Images require a signed cookie; direct S3/API calls are blocked.
- Smoke test 33/33 on the new domain.

---

👉 **Outcome:** A project-grade production system with monitoring, security and infrastructure as code.
