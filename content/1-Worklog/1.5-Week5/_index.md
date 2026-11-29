---
title: "Week 5"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

# Week 5: Caching, Cognito & JWT

### Week 5 Objectives:

- Finish caching and invalidation.
- Cognito, PKCE, JWT authorizer.
- Isolate data between two users.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Cache & invalidation** <br> - HTML no-cache, hashed assets immutable. <br> - `s3 sync` skips unchanged files, so metadata is not updated. | 12/10/2026 | 12/10/2026 | https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html |
| 2 | **Cognito** <br> - Create the user pool, a secret-less app client and the Hosted UI domain. <br> - Register callbacks with and without a trailing slash. | 13/10/2026 | 13/10/2026 | https://docs.aws.amazon.com/cognito/latest/developerguide/ |
| 3 | **PKCE login** <br> - Generate verifier/challenge, redirect to Hosted UI. <br> - Exchange the code, store tokens in sessionStorage, refresh. | 14/10/2026 | 14/10/2026 | https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html |
| 4 | **JWT authorizer** <br> - Attach the authorizer to the HTTP API, use `sub` as ownerId. <br> - Test 401 with a missing/invalid token. | 15/10/2026 | 15/10/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html |
| 5 | **User isolation** <br> - Fix CORS and callback mismatches. <br> - Test two accounts: neither can read the other's notes. | 16/10/2026 | 16/10/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html |

### Week 5 Achievements:

- Cognito login working end-to-end.
- API returns 401 before Lambda when the token is missing.
- Two users cannot see each other's data.

---

👉 **Outcome:** Authentication and data isolation complete, the base for later features.
