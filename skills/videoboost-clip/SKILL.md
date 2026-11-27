---
name: videoboost-clip
description: Cut short highlight clips out of one long video (a seminar, webinar, interview or talk) with Videoboost (動画ブースト). Use when the user asks to "切り抜いて", "この動画からショートを作って", wants N clips of a given length from a long recording, or shares a long mp4/mov or a Google Drive link to clip. Not for editing short footage into one video.
---

# Cut highlight clips from a long video (Videoboost)

You choose the highlights; Videoboost cuts, captions and renders each one. Follow `nextAction` from `get_project` and call tools one at a time.

## Steps

1. `list_workspaces`, then `create_project` with `mode: "clip"`, the user's request as `brief`, `clipCount` and `clipLengthSec` if the user said how many and how long (defaults: 3 clips of 30–60 seconds), and exactly one source video via `uploads` or `sourceDriveUrl`.
2. Upload the file (`start_upload` → `sign_upload_parts` → PUT → `complete_upload`) unless you passed a Drive link.
3. Poll `get_project` until `nextAction` is `get_highlight_brief` (analysis of a long video can take a while; wait between polls).
4. `get_highlight_brief`. Read its `guide` (how to choose) and `input` (the request, the clip count and length, the BGM tracks, the transcript outline).
5. Investigate with `search_transcript`, `read_transcript`, `look_at_frames` and `find_visual_moments`, passing `projectId`. Prefer what is said over what is shown; use `find_visual_moments` only when the request depends on the picture.
6. Hand in all highlights at once with `propose_highlights`. If it returns errors, nothing was saved: fix them and hand in everything again. Do what `next` in the result says.
7. Tell the user how many clips were made and that they are ready in the Videoboost app. Each clip is a cut; to change or export one, use the videoboost-revise skill.

## Rules

- `propose_highlights` can be called successfully only once per project. Choose carefully before handing in.
- Each clip must be a self-contained moment: a hook, a point, an ending. Follow the guide's rules on length and overlap.
- If the account cannot use Videoboost, say so and point to https://video-boost.com. Do not retry.
