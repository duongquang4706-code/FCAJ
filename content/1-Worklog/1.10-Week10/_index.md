---
title: "Week 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

# Week 10: Shared groups

### Week 10 Objectives:

- Shared groups (team workspace).
- Fix issues found with older data.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Group model** <br> - `GROUP#gid/META`, `MEMBER#email`, `NOTE#id`. <br> - Reverse index `USER#email/GROUP#gid`. | 16/11/2026 | 16/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |
| 2 | **Group access** <br> - Notes hold `groupRoles {gid: role}`. <br> - resolveAccess: owner → member → group, highest role wins. | 17/11/2026 | 17/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |
| 3 | **Group API** <br> - Create/delete groups, add/remove members. <br> - gid is 32 hex chars (no UUID). | 18/11/2026 | 18/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html |
| 4 | **Nested map fix** <br> - `SET groupRoles.gid` fails when the map is missing. <br> - Read first, choose `SET #m.#g` or `SET #m`, retry. | 19/11/2026 | 19/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html |
| 5 | **Group cleanup & UI** <br> - Remove indexes on delete to avoid ghost groups. <br> - Group panel: create, add members, share notes. | 20/11/2026 | 20/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |

### Week 10 Achievements:

- Groups work: new members see shared notes immediately.
- No permission fan-out or drift.
- Legacy data still handled.

---

👉 **Outcome:** Shared groups complete: group sharing without per-note grants.
