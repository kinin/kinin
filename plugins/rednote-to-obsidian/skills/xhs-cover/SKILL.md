---
name: xhs-cover
description: Generate Xiaohongshu or Rednote style cover images from a title or idea by creating HTML and CSS and rendering a 1080x1440 PNG screenshot. Use when the user wants a Chinese social-media cover, thumbnail, post image, or Rednote cover asset.
---

用户希望生成一张小红书风格封面图。默认使用 HTML/CSS 设计，再用 Playwright 或可用浏览器截图导出 PNG。

## Input

Extract from the user request:

- Main title: required, ideally under 30 Chinese characters.
- Optional style: read `--style <name>` if present.
- Optional output path: if absent, save under `~/Documents/Obsidian Vault/xhs/img/` when it exists; otherwise save in the current workspace.

## Styles

- `morandi`: soft, muted, polished. Good for knowledge sharing, methods, lifestyle.
- `academic`: calm blue, professional. Good for papers, research, technical analysis.
- `dark`: high-contrast tech style. Good for AI, programming, open source, deep technical posts.
- `mint`: fresh green. Good for tools, productivity, learning notes.
- `sunset`: warm orange. Good for personal reflections, launches, milestones.
- `bw`: restrained black and white. Good for opinions, debates, deep thinking.

If the user does not choose a style, infer one from the subject. Avoid using one flat hue throughout the image; combine a background, main accent, secondary accent, and dark readable text.

## Design Requirements

- Canvas: 1080 x 1440 px, 3:4 ratio.
- Text should occupy at least 70% of the visual weight.
- Use 2-3 hierarchy levels: main title, subtitle, chips or footer.
- Keep Chinese type bold: `font-weight: 700-900`.
- Keep all text inside the canvas with stable line breaks. If needed, reduce font size or split lines.
- Use no more than three accent colors.
- Do not add explanatory UI text about how the image was made.

## Content Structure

Derive:

- Badge: small label such as `OPEN SOURCE`, `论文解读`, `工具推荐`, or `方法论`.
- Main title: biggest text, core concept or hook.
- Subtitle: 1-2 lines with the insight or promise.
- Chips: three short keywords, each 2-4 Chinese characters.
- Footer: three keywords separated by `·`.

## Rendering Workflow

1. Create an HTML file in the current workspace or OS temp directory. Do not overwrite user files unless they asked for a specific path.
2. Use CSS with a fixed 1080 x 1440 body and `.canvas`.
3. Render with Playwright if available. Use a viewport of 1080 x 1440 and save a PNG.
4. Open or inspect the generated image before finalizing. Check that text is not clipped, overlapping, or too small.
5. Return the absolute PNG path to the user and show the image when the chat client supports it.

## HTML Skeleton

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    width: 1080px;
    height: 1440px;
    overflow: hidden;
    font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", sans-serif;
  }
  .canvas {
    width: 1080px;
    height: 1440px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    gap: 36px;
    padding: 70px;
    position: relative;
  }
</style>
</head>
<body>
  <main class="canvas">
    <!-- Fill with badge, title, subtitle, chips, footer. -->
  </main>
</body>
</html>
```
