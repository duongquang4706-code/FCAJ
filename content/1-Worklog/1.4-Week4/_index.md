---
title: "Week 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

# Week 4: Conflict control & static frontend

### Week 4 Objectives:

- Finish the API: prevent overwrites with `version`.
- Static frontend on S3 + CloudFront.
- Handle the first CloudFront 403 errors.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Conflict control** <br> - `expectedVersion` + ConditionExpression in DynamoDB. <br> - Stale version returns 409 with the latest copy. | 05/10/2026 | 05/10/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html |
| 2 | **Backend testing** <br> - Test helpers with `node --test`. <br> - curl suite for the routes with correct status codes. | 06/10/2026 | 06/10/2026 | https://nodejs.org/api/test.html |
| 3 | **Next.js static export** <br> - Scaffold the app, `output: "export"`, `trailingSlash: true`. <br> - Build into `out/`. | 07/10/2026 | 07/10/2026 | https://nextjs.org/docs/app/building-your-application/deploying/static-exports |
| 4 | **S3 + CloudFront** <br> - Sync `out/` to a private bucket, create the distribution + OAC. <br> - Bucket policy limited to the distribution. | 08/10/2026 | 08/10/2026 | https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html |
| 5 | **Fix the 403** <br> - `/notes/` failed without `index.html`; add a rewrite function. <br> - Hit the DEVELOPMENT/LIVE stage and ETag issue. | 09/10/2026 | 09/10/2026 | https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cloudfront-functions.html |

### Week 4 Achievements:

- 409 works when two tabs edit the same note.
- Static frontend served through CloudFront.
- Understood the function lifecycle and publishing.

---

👉 **Outcome:** API complete and static frontend working; first contact with OAC and CloudFront Functions.
