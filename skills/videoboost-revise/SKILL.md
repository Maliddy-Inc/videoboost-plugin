---
name: videoboost-revise
description: Revise a finished Videoboost (動画ブースト) cut and export it as mp4. Use when the user wants changes to a video that already exists in Videoboost ("テロップを直して", "最初の10秒を切って", "BGM を落ち着いたものに", "英語字幕にして"), wants an older version back, or asks to download or export the finished video. Works on cuts made in the Videoboost app too.
---

# Revise a cut and export it (Videoboost)

A revision is an edit session: it starts, you edit with tools, it ends. While it is open, the Videoboost app shows "Claude で編集中" on that cut and the user can stop it from the app.

## Find the cut

1. `list_workspaces` → `list_projects` (newest first; ask the user if the title is ambiguous) → `get_project`. Each cut has a `cutId`, its current version and export.
2. If `get_project` says an edit is in progress (`nextAction` `wait_edit_session`), poll `get_edit_session` until it ends. Do not start another one.

## Revise

3. `begin_revision` with `cutId` and the user's request in their own words. It returns `editSessionId`, `guide` and `input`. Read both.
4. Edit with the tools the guide names (`search_transcript`, `read_timeline`, `look_at_frames`, `apply_timeline_ops`, `find_assets`, ...), passing `editSessionId`, one call at a time. Re-read the range after `apply_timeline_ops` on long cuts.
5. `finish_edit_session` with a summary of what you changed and what you could not, in the user's language. It appears as your reply in the app's chat. If `outcome` is `unchanged`, no version was added.
6. If the user changes their mind mid-way, `cancel_edit_session` throws the draft away.

## Export

7. `request_export` with the `cutId`. The first export of a cut counts toward the plan's monthly limit. It cannot run while an edit session is open.
8. Poll `get_export` until `export.isCurrentVersion` is true, then give the user the `url`. Long-form URLs expire; call `get_export` again for a fresh one.

## Rules

- Projects made with AI generation cannot be revised from here; send the user to the Videoboost app.
- A session is dropped after 15 minutes without a tool call. Finish or cancel before you stop working.
- Undo lives in the app's chat ("元に戻す"); you can also bring back parts of an earlier version with `read_version` + `apply_timeline_ops` when the guide lists them.
