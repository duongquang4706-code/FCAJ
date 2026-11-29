---
title: "Week 2"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

# Week 2: Core AWS services & architecture

### Week 2 Objectives:

- Learn the core services: S3, CloudFront, API Gateway, Lambda, DynamoDB, Cognito.
- Understand the JWT auth flow and the single-table data model.
- Draw the architecture and draft the proposal.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **S3 & CloudFront** <br> - Private bucket, OAC instead of OAI. <br> - CDN, caching and the default TLS certificate. | 21/09/2026 | 21/09/2026 | https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html |
| 2 | **API Gateway & Lambda** <br> - Compare HTTP API and REST API (price, authorizer). <br> - Lambda Node 22, scale to zero, environment variables. | 22/09/2026 | 22/09/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html |
| 3 | **DynamoDB** <br> - On-demand, PK/SK, GSI1. <br> - Why one table instead of several. | 23/09/2026 | 23/09/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |
| 4 | **Cognito & JWT** <br> - User pool, Hosted UI, authorization code + PKCE. <br> - sub/email claims used as ownerId. | 24/09/2026 | 24/09/2026 | https://docs.aws.amazon.com/cognito/latest/developerguide/ |
| 5 | **Design & proposal** <br> - Draw the architecture and finalise data flows. <br> - Draft the proposal: problem, scope, architecture, cost. | 25/09/2026 | 25/09/2026 | https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/ |

### Week 2 Achievements:

- Clear understanding of each service and why it was chosen.
- First architecture diagram and proposal draft.
- Single-table data model with GSI1 settled.

---

👉 **Outcome:** The architecture and implementation plan are locked for the following weeks.
