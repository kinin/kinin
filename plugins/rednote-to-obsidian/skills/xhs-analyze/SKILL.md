---
name: xhs-analyze
description: Analyze saved Xiaohongshu, XHS, or Rednote Obsidian Markdown notes for summaries, comparisons, recurring themes, high-value posts, topic clusters, and follow-up ideas. Use when the user wants insight from already extracted Xiaohongshu notes.
---

用户希望分析已经保存的小红书笔记，而不是重新抓取网页。

## Defaults

- Default notes directory: `~/Documents/Obsidian Vault/xhs`
- Exclude media directories such as `img/` and `video/`.
- Read Markdown notes only unless the user asks to inspect media.

If the user gives a keyword, path, date range, author, or topic, narrow the analysis to matching notes. If the user gives no filter, analyze the full note collection.

## Workflow

1. Locate the notes directory. If the default directory does not exist, ask the user for the vault path.
2. Load `.md` files directly under the notes directory. Ignore `img/`, `video/`, and other non-note folders.
3. Apply user filters:
   - Keyword: search filenames and note body.
   - Topic: match headings, tags, source metadata, and content.
   - Date: use filename prefix or note metadata.
4. Choose the analysis mode from the request:
   - Tutorials or guides: extract numbered steps, prerequisites, pitfalls, and best next action.
   - Knowledge or research posts: extract claims, evidence, open questions, and reusable concepts.
   - Product, tool, or workflow posts: compare use cases, tradeoffs, and where the user could apply them.
   - Collection overview: cluster themes, high-frequency tags, strongest posts, weak/redundant posts, and recommended deep-dive topics.
5. Output clear Chinese Markdown unless the user asks for another language.

## Output Style

Be decisive. Do not produce a bland archive summary. Favor:

- "最值得回看的是..."
- "这些内容其实分成三类..."
- "重复收藏但价值不高的是..."
- "下一步可以把 X 整理成一个可执行流程..."

When citing notes, include filenames so the user can open the source quickly.
