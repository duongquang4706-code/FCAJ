---
title: "Week 7"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

# Week 7: Sharing & permissions

### Week 7 Objectives:

- Share notes with viewer/editor roles.
- Enforce permissions on the server, not just hide buttons.
- Clean up access on revoke or delete.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Share model** <br> - Two items: `MEMBER#email` on the note, `SHARE#id` on the user. <br> - Write both in one TransactWrite. | 26/10/2026 | 26/10/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html |
| 2 | **Authorisation** <br> - viewer/editor; viewer write → 403 READ_ONLY. <br> - Only the owner can share and delete. | 27/10/2026 | 27/10/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html |
| 3 | **Share UI** <br> - Share panel, change role, revoke. <br> - "viewer"/"editor" badges; read-only editor for viewers. | 28/10/2026 | 28/10/2026 | https://nextjs.org/docs/app/building-your-application/deploying/static-exports |
| 4 | **Revoke & cleanup** <br> - Unshare removes both items. <br> - Deleting a note clears members and the share index. | 29/10/2026 | 29/10/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |
| 5 | **Testing** <br> - 17-step two-account scenario. <br> - Viewer calling the API directly still gets 403. | 30/10/2026 | 30/10/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html |

### Week 7 Achievements:

- Per-note sharing with instant revoke.
- Viewers cannot write even via Postman.
- Deleting a note leaves no stale permissions.

---

👉 **Outcome:** Sharing and permissions complete: controlled collaboration with server-side authorisation.
