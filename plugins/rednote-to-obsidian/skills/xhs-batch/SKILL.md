---
name: xhs-batch
description: Batch extract multiple Xiaohongshu, XHS, or Rednote links into local Obsidian Markdown notes using the same cookie, media, transcription, and note-writing workflow as the xhs skill. Use when the user pastes several links or asks to process Xiaohongshu posts in bulk.
---

用户希望批量提取多个小红书帖子，并保存为本地 Markdown 笔记。

## Defaults

- Cookies file: `~/cookies.json`
- Default output directory: `~/Documents/Obsidian Vault/xhs`
- Delay between posts: 3 seconds, unless the user asks for a different pace.
- Use the same extraction, video transcription, and note style as `$xhs`.

## Workflow

1. Extract every Xiaohongshu URL from the user request. Support multi-line text, spaces, commas, and prose containing links.
2. Deduplicate identical URLs while preserving first-seen order.
3. Check the cookies file once before processing. If it is missing or invalid, follow `$xhs` cookie setup and stop.
4. Process links one by one:
   - Parse note ID and `xsec_token`.
   - Fetch page HTML with cookies.
   - Parse `window.__INITIAL_STATE__`.
   - Download or reference images.
   - Transcribe video posts when a local transcription tool is available.
   - Save each note as `{YYYY-MM-DD} {short-title}.md`.
5. Keep failures isolated. If one link fails, record the reason and continue with the next link unless the failure indicates expired cookies.
6. After each successful network fetch, wait 3 seconds to reduce anti-bot risk.
7. Finish with a compact report:
   - Total links, success count, failure count.
   - For each success: filename and one-sentence insight.
   - For each failure: URL and concrete reason.

If the user asks for a dry run, parse and list the candidate URLs without fetching them.
