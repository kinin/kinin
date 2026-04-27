---
name: xhs
description: Extract a single Xiaohongshu, XHS, or Rednote post from a shared URL into a concise Obsidian Markdown note, including text, images, optional video transcription, cookie setup, and insight-style Chinese writing. Use when the user provides one Xiaohongshu link and wants it saved, summarized, or converted to an Obsidian note.
---

用户希望提取单个小红书帖子，并整理成可以直接放进 Obsidian 的 Markdown 笔记。

## Defaults

- Cookies file: `~/cookies.json`
- Default output directory: `~/Documents/Obsidian Vault/xhs`
- Video transcription: prefer an installed local Whisper-compatible tool. On macOS Apple Silicon, `mlx-whisper` with `mlx-community/whisper-large-v3-turbo` is a good default. On other platforms, use an already installed alternative such as `openai-whisper`, or ask before installing dependencies.
- Media directories: `img/` for images and `video/` for videos under the output directory.

If the user gives a different vault path, output path, note style, or cookie path, follow the user value for this run.

## Workflow

1. Identify the Xiaohongshu URL from the user request. Extract the 24-character hex note ID and keep the original URL, including `xsec_token` when present.
2. Check whether the cookies file exists. If it does not, pause and instruct the user to export cookies:
   - Open Chrome, go to `xiaohongshu.com`, and make sure they are logged in.
   - Open DevTools Console and run:

```javascript
copy(JSON.stringify(document.cookie.split('; ').map(c => {
  const [name, ...rest] = c.split('=');
  return { name, value: rest.join('='), domain: '.xiaohongshu.com', path: '/',
    expires: Date.now()/1000 + 86400*30, size: name.length + rest.join('=').length,
    httpOnly: false, secure: false, session: false, priority: 'Medium',
    sameParty: false, sourceScheme: 'Secure', sourcePort: 443 };
})))
```

   - Save the copied JSON to `~/cookies.json`.
   - Stop and ask the user to rerun the request after saving cookies.
3. Fetch the post page with the cookies and a browser-like User-Agent. Parse `window.__INITIAL_STATE__` from the HTML and load the note object from `data["note"]["noteDetailMap"][key]["note"]`.
4. Extract available fields: `title`, `desc`, `type`, `time`, `user`, `imageList`, `video`, `interactInfo`, `ipLocation`, and topic tags.
5. If the post is a video, locate the first usable video stream, preferring `h264`, then `h265`, then `av1`. Download the video with a Xiaohongshu `Referer`, extract audio with `ffmpeg`, and transcribe with the local Whisper tool. Clean obvious repeated noise and add punctuation.
6. Save a Markdown note to `{output_dir}/{YYYY-MM-DD} {short-title}.md`. Keep the short title under 15 Chinese characters and make it an insight, not a generic summary.

## Fetching Pattern

Use this Python shape as the starting point, adapting paths and URL values:

```python
import json
import re
import ssl
import urllib.request

with open(cookies_path, encoding="utf-8") as f:
    cookies = json.load(f)

cookie_str = "; ".join(f"{c['name']}={c['value']}" for c in cookies)

ctx = ssl.create_default_context()
ctx.check_hostname = False
ctx.verify_mode = ssl.CERT_NONE

req = urllib.request.Request(post_url)
req.add_header("Cookie", cookie_str)
req.add_header("User-Agent", "Mozilla/5.0 AppleWebKit/537.36 Chrome/131 Safari/537.36")

resp = urllib.request.urlopen(req, timeout=15, context=ctx)
html = resp.read().decode("utf-8", errors="ignore")

m = re.search(r"window\.__INITIAL_STATE__\s*=\s*(\{.+?\})\s*</script>", html, re.DOTALL)
if not m:
    raise RuntimeError("Could not find __INITIAL_STATE__; cookies may be expired.")

data = json.loads(m.group(1).replace("undefined", "null"))
```

If the request redirects to an error page, fails to find `__INITIAL_STATE__`, or returns empty note data, tell the user the cookies likely expired and repeat the cookie setup.

## Note Style

Write in Chinese unless the user asks otherwise. The note is a decision tool, not an archive. It should let the user decide quickly whether to dig deeper.

Use available conversation context and user-provided preferences to personalize `与我的关联`. Do not rely on Claude memory paths. If no personal context is available, connect the post to common personal development, tool, research, or project workflow angles.

Use this structure, without YAML frontmatter:

```markdown
# 一句话核心洞察

核心论点，2-3 句话。直接给出判断，最好是“大多数人觉得 X，但其实 Y”。

**与我的关联：** 一句话。

**值得深挖吗：** 是/否。一句话理由。

> [!tip]- 详情
> 结构化整理帖子内容，清理 `#xxx[话题]#` 标记。
> - 保留关键数据、步骤、例子和结论
> - 图片用 `![图N](urlDefault)` 嵌入
> - 视频帖子放整理后的转录内容

> [!info]- 笔记属性
> - **来源**: 小红书 · 作者名
> - **帖子ID**: xxx
> - **链接**: 原始链接
> - **日期**: YYYY-MM-DD
> - **类型**: image/video
> - **互动**: N赞 / N收藏 / N评论
> - **标签**: 标签1, 标签2, ...
```

Keep visible content outside folded blocks to 6 lines or fewer. Use `urlDefault` for images when available.
