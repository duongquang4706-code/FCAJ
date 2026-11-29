---
title: "Week 3"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

# Week 3: DynamoDB & CRUD API

### Week 3 Objectives:

- Create the DynamoDB table and the CRUD API.
- Write the Lambda router and input validation.
- Get it running locally before deploying.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Table design** <br> - Finalise PK/SK (`NOTE#id`, `META`) and GSI1 (`OWNER#sub`). <br> - Declare the on-demand table with SAM. | 28/09/2026 | 28/09/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |
| 2 | **Lambda router** <br> - Split the handler, add a `json()` helper, read claims from the event. <br> - Switch on routeKey. | 29/09/2026 | 29/09/2026 | https://docs.aws.amazon.com/lambda/latest/dg/ |
| 3 | **POST/GET notes** <br> - Create a note with ownerId from `sub`, validate the title. <br> - List notes via GSI1, newest first. | 30/09/2026 | 30/09/2026 | https://docs.aws.amazon.com/lambda/latest/dg/ |
| 4 | **PUT/DELETE** <br> - Update a note, bump `version`, soft delete. <br> - Enforce ownership on the server. | 01/10/2026 | 01/10/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html |
| 5 | **Run locally** <br> - DynamoDB Local in Docker + sam local start-api. <br> - Test CRUD with curl, fix Windows encoding issues. | 02/10/2026 | 02/10/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html |

### Week 3 Achievements:

- DynamoDB table and CRUD API working locally.
- Every query scoped by ownerId, no scans.
- Learned the Windows encoding pitfalls.

---

👉 **Outcome:** Backend foundation done, ready to deploy and connect the frontend.
