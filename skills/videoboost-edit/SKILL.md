---
name: videoboost-edit
description: Make a finished short or long video from the user's own footage with Videoboost (動画ブースト). Use when the user wants their recorded talk, clips or screen recording turned into an edited video (captions, cuts, BGM, sound effects), asks to "動画を編集して", "この素材で動画を作って", or hands over mp4/mov files or a Google Drive link to edit, including "このリールみたいなスタイルで編集して" with a reference reel / TikTok / YouTube Short, or "いつものスタイルで" with a saved editing style. Not for generating video from a script without footage.
---

# Make a video from footage (Videoboost)

Videoboost is the editing hand: it analyzes the footage, prepares it, applies the editing style and renders.
You (Claude) are the editing head: you decide what to cut and how, through the Videoboost MCP tools.
Every tool result tells you what to call next (`nextAction`, `next`). Follow it. Call tools one at a time.

## Before you start

- The user needs a Videoboost workspace. If `list_workspaces` is empty or a tool answers that the account cannot use Videoboost, say so and point them to https://video-boost.com. Do not retry.
- Ask only what the tools need and the user has not said: which footage, the target length (optional), portrait or landscape, and anything they want on screen. Do not ask about settings the tools do not take.
- The editing style (captions, cuts, sound effects) is decided in one of three ways, as in the app's "どんな雰囲気にしますか？" step. If the user has not said, ask once, showing all three, with "おまかせ" as the default:
  - **おまかせ**: Videoboost leaves it to you; you decide it from the footage. Pass nothing.
  - **リールから**: copy the style of a video they want to imitate (a public Instagram reel, TikTok or YouTube Short link, or the video file).
  - **スタイルを選ぶ**: one of the styles saved in their workspace.
  - If they already gave a reference link or file, use リールから without asking. If they named a style ("いつものスタイルで", "〇〇のスタイルで"), call `list_editing_styles` (with `query` set to the name they said): use it if exactly one matches, otherwise list the names and let them pick. If they have no saved style, offer リールから or おまかせ.

## Steps

1. `list_workspaces`, then pick the workspace (ask if there are several).
2. `create_project` with `mode: "edit"`, the user's request as `brief` in their own words, and either `uploads` (one entry per local file, exact byte size from `stat`) or `sourceDriveUrl` (a Google Drive share link, when you cannot read local files).
   - スタイルを選ぶ: pass the chosen style's `editingStyleId` from `list_editing_styles`.
   - リールから: pass the link as `styleReferenceUrl` (a public Instagram reel or post, TikTok video or YouTube Short). If the user has the reference as a file instead (for example a private reel they saved), pass `styleReferenceFile` (`fileName`, `mimeType`, exact `fileSize`). Videoboost reads how it places captions and cuts, saves it as a style in the workspace and puts it in the input of your first edit. Remember the returned `styleReference.styleReferenceId`. Pass only one of `styleReferenceUrl`, `styleReferenceFile` and `editingStyleId`.
3. For each uploaded asset: `start_upload` → `sign_upload_parts` → PUT the parts with `curl` as the tool describes → `complete_upload`. Keep every ETag. With `styleReferenceFile`, also PUT the whole file to `styleReference.upload.uploadUrl` with its headers and call `complete_style_reference_upload`.
4. Poll `get_project` until `nextAction` is `begin_initial_edit` (analysis takes a few minutes; wait between polls, do not spin). With a style reference, `nextAction` is `wait_style_reference` while it is read (a few minutes to 15 minutes): tell the user once, then poll every few minutes. If the file cannot be sent (the upload URL expired, the PUT failed) or the user no longer wants to wait for the reference, call `skip_style_reference` to go on without it.
   - When `nextAction` becomes `begin_initial_edit`, check `editingStyle` in `get_project`. If it is missing although you passed a reference, the reading failed: call `get_style_reference` with the `styleReferenceId` from `create_project`, tell the user its `errorMessage` (a private or login-only video cannot be read by link), and ask whether to edit without the style. If they would rather send the reference as a file, it takes a new `create_project` with `styleReferenceFile` (the footage is sent again).
5. `begin_initial_edit`, then poll `get_edit_session` until `phase` is `editing`. Read the returned `guide` and `input` fully: the guide is the editing method, the input is the current version and the footage. With a style (from a reference or a saved one), the input describes it: follow it.
6. Edit with the editing tools (`search_transcript`, `read_timeline`, `look_at_frames`, `apply_timeline_ops`, ...) passing `editSessionId`, one call at a time. For long videos the input lists chapters; edit chapter by chapter from the last one, staying inside each range.
7. `finish_edit_session` with a short summary for the user (their language). Videoboost then applies the style, captions, sound effects and BGM; poll `get_edit_session` until `status` is `done`.
8. Tell the user the project is ready in the Videoboost app. If they want the file, follow the videoboost-revise skill's export steps (`request_export` → `get_export`).

## Rules

- Never call editing tools in parallel. Never call `finish_edit_session` before the last editing tool has returned.
- The preparation step is charged when it finishes, even if the session is cancelled later. Say so if the user asks about cost.
- If a session is dropped (no tool call for 15 minutes) or fails, `get_project` says what to do; usually `begin_initial_edit` again.
- Do not promise features the tools do not have: AI video generation, scheduling to social media and asset registration happen in the Videoboost app.
