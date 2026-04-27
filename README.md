# Rednote to Obsidian for Codex

Codex port of [`chenxiachan/xhs-claude-skills`](https://github.com/chenxiachan/xhs-claude-skills).

This package provides Codex skills for working with Xiaohongshu / XHS / Rednote posts:

- `$xhs`: extract one post into an Obsidian Markdown note
- `$xhs-batch`: batch extract several links
- `$xhs-analyze`: analyze saved XHS notes
- `$xhs-cover`: generate a Xiaohongshu-style cover image

## Install Locally

Copy the skill folders into your Codex skills directory:

```powershell
Copy-Item .\plugins\rednote-to-obsidian\skills\xhs* $env:USERPROFILE\.codex\skills\ -Recurse
```

For a full plugin package, copy `plugins/rednote-to-obsidian` into your Codex plugins directory.

## Notes

This Codex version removes Claude Code slash-command metadata and keeps only Codex-compatible `SKILL.md` frontmatter plus `agents/openai.yaml` UI metadata.

The extraction skills expect Xiaohongshu cookies at `~/cookies.json` by default and save notes to `~/Documents/Obsidian Vault/xhs` unless a different path is requested.
