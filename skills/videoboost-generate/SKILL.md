---
name: videoboost-generate
description: Generate a short video with AI and no footage (Videoboost / 動画ブースト AI generation): Videoboost writes the script and makes the cast, scenes, music and captions from a brief, a page URL and a few photos. Use when the user asks to "AIで動画を作って", "撮影せずにお店の紹介動画を", "このページの商品を紹介するショートを作って", or wants a video without having footage. Not for editing footage (videoboost-edit), clipping a long video (videoboost-clip) or changing a finished video (videoboost-revise).
---

# Generate a video with AI (Videoboost)

Videoboost writes the script and makes the video; you take the user's request, show them the script when there is one to check, and export the result. Follow `nextAction` from `get_project` and call tools one at a time.

## Steps

1. `list_workspaces`, then `list_generate_options` (needs the Light plan or above; if it refuses, tell the user and stop).
2. Ask the user, in plain words, one thing at a time:
   - What to introduce: a sentence or two (`brief`), a page URL (`pageUrl`), up to 3 photos (`photos`) and 1 mood image (`moodImage`). All are optional except that a brief or an example structure is needed.
   - An example structure from `sceneTemplates` (`sceneTemplateKey`), or none.
   - How to show it: people appear (`cast`, up to 3 casts from `casts` / `castTemplates`, or none to leave it to Videoboost; their mouths do not move), a narrator (`narration`, 1 cast for the voice or none), or text and music only (`captions`).
   - The length (15, 30 or 60 seconds) and the shape (portrait 9:16 or landscape 16:9).
3. `create_generated_video`. If it returns assets, send each photo (`start_upload` returns one `uploadUrl`: PUT the whole file there with the returned headers, then `complete_upload` with only `assetId`). Without access to local files, leave photos out.
4. Poll `get_project` every minute or two:
   - `wait_generation`: Videoboost is writing the script (`stage: script`) or making the video (`stage: video`, this takes a while).
   - `review_script` (narration and captions only): `get_script`, then show the user every line (one line is one scene) and the scene image links. Change it only as the user asks with `edit_script` (rewrite or remove lines; lines cannot be added). If an image failed, `retry_scene_image`. When the user agrees and `canStartProduction` is true, `start_production` with the `versionId` of the script the user saw (if it is refused because the script changed, show the new script again).
   - `request_export`: the video is ready. `request_export` with the cut from `get_project`, then poll `get_export` until `export.isCurrentVersion` is true, and give the user the URL.
   - `none`: it failed, part of the video could not be made, or it was stopped in the app; tell the user the reason (it says what to do in the app).

## Rules

- Never call `start_production` before the user has seen the script and agreed. It uses AI credits and cannot be undone.
- To change a finished AI generated video, the user does it in the Videoboost app (Claude cannot revise generated cuts).
- If the account cannot use Videoboost, say so and point to https://video-boost.com. Do not retry.
