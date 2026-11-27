---
name: videoboost-recreate
description: Make a new version of a finished short video of the user's own (an ad, a reel, 4-30 seconds) with Videoboost (動画ブースト) AI recreate, changing only what the user asks (some words, a price, a product, a person, the setting) and keeping its look, motion, timing and sound. Use when the user asks for "この広告の別バージョン", "価格だけ変えて作り直して", "商品をこの写真に替えて", or shares a short finished video to remake. Not for editing raw footage (videoboost-edit) or revising a video already in Videoboost (videoboost-revise).
---

# Make a new version of a finished video (Videoboost AI recreate)

Videoboost's own reel agent makes the new version; you send the request and the files, then wait. Follow `nextAction` from `get_project` and call tools one at a time.

## Steps

1. Ask the user whether they own the source video or have the owner's permission to use it (e.g. 「この動画は、ご自身で作ったものか、使う許可をもらったものですか？」). Continue only when they say yes. Never assume it.
2. `list_workspaces`, then `create_recreate_project` with:
   - `brief`: only what to change, in the user's words and language. It is not a new script: everything it does not mention stays as in the source. Refer to photos as `(image 1)`, `(image 2)`… in upload order.
   - `rightsConfirmed: true` (only after step 1).
   - `uploads`: exactly one `source_video` (mp4 / mov, 4-30 seconds, up to 1GB) and up to 20 `reference_image` (JPEG / PNG / WebP) with exact byte sizes from `stat`.
   - `castIds` (optional): to replace a person with one of the workspace's own casts, call `list_casts` first and pass up to 3 castIds; refer to them as `(cast 1)`, `(cast 2)`… in that order. A cast with a voice recording (`hasVoice`) also speaks the replaced person's words in that voice; otherwise only the look changes. Casts in a recreate are not yet released for every account: if Videoboost refuses them (`VIDEO_RECREATE_CAST_NOT_RELEASED`), tell the user and ask to leave the casts out (photos of products or places still work).
3. Upload the `source_video` with `start_upload` → `sign_upload_parts` → PUT the parts → `complete_upload` (with the parts). For each `reference_image`, `start_upload` returns one `uploadUrl` and `headers`: PUT the whole file there with those headers, then call `complete_upload` with only `assetId`.
4. Poll `get_project` every few minutes. `wait_analysis` and `wait_edit_session` mean Videoboost is still making it (this takes a while). `begin_revision` means it is ready; `none` means it failed, with the reason to tell the user.
5. Tell the user the new version is ready in the Videoboost app (つくった動画). To change it or get an mp4, use the videoboost-revise skill.

## Rules

- AI recreate needs a plan that includes it (Light or above). If the tool says the plan does not include it, tell the user and stop.
- A clearly filmed real person's face cannot be replaced; if the user asks for that, say so before creating the project.
- One request makes one video, in the source video's orientation.
- If the account cannot use Videoboost, say so and point to https://video-boost.com. Do not retry.
