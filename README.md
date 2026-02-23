# /copy - Claude Code Clipboard Skill

A [Claude Code](https://claude.com/claude-code) skill that copies AI output straight to your clipboard.

## Install

```bash
# Clone into your Claude Code skills folder
cd ~/.claude/skills
git clone https://github.com/adampaulwalker/claude-copy-skill.git copy
```

Restart Claude Code. The `/copy` command is now available.

## Usage

| Command | What it does |
|---------|-------------|
| `/copy` | Copies last output to clipboard as plain text |
| `/copy for whatsapp` | Copies with WhatsApp formatting (`*bold*`, `_italic_`, `~strike~`) |
| "copy that" / "clip that" | Natural language triggers work too |

## WhatsApp Formatting

Automatically converts markdown to WhatsApp's formatting syntax:

| Markdown | WhatsApp |
|----------|----------|
| `**bold**` | `*bold*` |
| `*italic*` | `_italic_` |
| `` `code` `` | `` `code` `` |
| `~~strike~~` | `~strike~` |
| `[text](url)` | `text: url` |

## Why This Exists

The default `printf '%s' | pbcopy` approach breaks on apostrophes (`I'm`, `don't`). This skill uses heredoc (`<<'EOF'`) which handles everything safely - quotes, `$` signs, unicode, emojis, multi-line text.

Tested across 10 content types and 7 paste destinations (textarea, Gmail-style compose, Google Docs-style editor, Slack-style input, code editor, subject line, WhatsApp Web) using Playwright browser automation.

## Requirements

- macOS (uses `pbcopy`)
- [Claude Code](https://claude.com/claude-code)

## License

MIT
