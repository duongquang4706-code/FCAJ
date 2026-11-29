---
title: "Week 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

# Week 8: Presence & version history

### Week 8 Objectives:

- Stabilise sharing, handle emails and edge cases.
- Presence polling + version history.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Email normalisation** <br> - Lowercase emails on invite and match. <br> - Invite a user who has never signed in. | 02/11/2026 | 02/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |
| 2 | **Presence design** <br> - `PRESENCE#email` item with a 45s `ttl`. <br> - Poll every 10s, combine write + read in one request. | 03/11/2026 | 03/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |
| 3 | **Presence API** <br> - `POST /presence` returns who has the note open. <br> - `DELETE` on leave; filter `ttl > now`. | 04/11/2026 | 04/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |
| 4 | **Version history** <br> - Write `VER#000012` on each save, keep 30. <br> - Prune old versions when listing. | 05/11/2026 | 05/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ |
| 5 | **Restore & UI** <br> - Restore creates a new version, keeps history. <br> - History panel: preview and restore. | 06/11/2026 | 06/11/2026 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/409 |

### Week 8 Achievements:

- Presence shows who has the note open and expires automatically.
- 30-version history with preview and restore.
- Restoring does not destroy older history.

---

👉 **Outcome:** Presence and history complete: see who is present and restore old versions.
