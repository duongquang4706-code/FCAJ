---
title: "Week 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

# Week 6: Editor, autosave, conflicts

### Week 6 Objectives:

- Tiptap editor, autosave, conflict handling in the UI.
- Keep typing smooth without cursor jumps.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Tiptap** <br> - Install the editor, `immediatelyRender: false` for static export. <br> - Toolbar needs `shouldRerenderOnTransaction`. | 19/10/2026 | 19/10/2026 | https://tiptap.dev/docs |
| 2 | **Autosave** <br> - 800ms debounce, saving/saved/error states. <br> - A "Save now" button when needed. | 20/10/2026 | 20/10/2026 | https://react.dev/reference/react/useEffect |
| 3 | **Conflict UI** <br> - On 409 show a banner and load the latest copy. <br> - Let the user keep their own version. | 21/10/2026 | 21/10/2026 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/409 |
| 4 | **Cursor fix** <br> - Do not call setContent after every autosave. <br> - Reload only when `docKey` changes. | 22/10/2026 | 22/10/2026 | https://tiptap.dev/docs |
| 5 | **Editor polish** <br> - Full toolbar, CSS for note content. <br> - Two-tab test, no silent overwrite. | 23/10/2026 | 23/10/2026 | https://tiptap.dev/docs |

### Week 6 Achievements:

- Smooth editor with autosave after 0.8s.
- Conflicts are visible; no data loss.
- Cursor no longer jumps after saving.

---

👉 **Outcome:** Editor and autosave complete: typing and data safety are usable.
