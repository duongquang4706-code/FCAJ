---
title: "Week 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

# Week 9: Image attachments

### Week 9 Objectives:

- Finish presence in the UI.
- Image attachments via private S3.
- Control file size and type.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Presence UI** <br> - Badges for open users, ✎ while typing. <br> - Stop polling and clear presence on leave. | 09/11/2026 | 09/11/2026 | https://developer.mozilla.org/en-US/docs/Web/API/setInterval |
| 2 | **Image presign** <br> - `POST /images` returns a 5-minute PUT URL. <br> - Reject > 2 MB and unknown content types. | 10/11/2026 | 10/11/2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html |
| 3 | **Serve images** <br> - `GET /images/{file}` 302 to a signed URL. <br> - Re-check size with HeadObject. | 11/11/2026 | 11/11/2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html |
| 4 | **Editor image** <br> - 🖼 button, hidden file input, uploading state. <br> - Insert `<img>` into content; autosave stores HTML. | 12/11/2026 | 12/11/2026 | https://tiptap.dev/docs |
| 5 | **Image testing** <br> - Upload → 302 → correct bytes. <br> - Direct S3 403; lifecycle expires orphans after 1 year. | 13/11/2026 | 13/11/2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html |

### Week 9 Achievements:

- Images insert into notes and upload directly to S3.
- Private bucket; no data exposed via S3.
- 2 MB and file-type limits enforced server-side.

---

👉 **Outcome:** Image support complete without bloating DynamoDB.
