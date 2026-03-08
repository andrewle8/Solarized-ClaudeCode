# Solarized for Claude Code

An iTerm2 profile with Solarized colors, tuned for [Claude Code](https://claude.ai/code) on macOS.

![Screenshot](Solarized-ClaudeCode.png)

## Setup

Install the font first:

```sh
brew install --cask font-jetbrains-mono-nerd-font
```

Then import the profile in iTerm2 at **Profiles > Other Actions > Import JSON Profiles** and select `ClaudeCode-Solari.json`.

After importing, verify that **Left Option key** is set to **Esc+** in Profiles > Keys > General. This makes Option+B/F word-jump work instead of producing special characters.

## What you get

- Full Solarized palette with auto light/dark mode switching (follows macOS appearance)
- JetBrains Mono Nerd Font 12pt, bold and italic on
- Status bar with hostname, git branch, working directory, and running job
- 100k lines of scrollback
- Opt+T hotkey window (floating, auto-hides on focus loss)
- Visual bell on, audio bell off
- xterm-256color, shell integration

## Shortcuts

| Shortcut | Action |
|----------|--------|
| Option+B / Option+F | Word jump back/forward |
| Ctrl+A / Ctrl+E | Line start/end |
| Ctrl+U | Delete line before cursor |
| Ctrl+R | Search history |
| Cmd+D | Split vertical |
| Cmd+Shift+D | Split horizontal |
| Opt+Cmd+B | Instant Replay |

## Tested on

macOS (Apple Silicon), iTerm2, Claude Code CLI
