# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

iTerm2 profile and color settings optimized for running Claude Code CLI with Solarized colors. This is a configuration repo with no build system, tests, or application code.

## Files

- **ClaudeCode-Solari.json** - iTerm2 profile JSON (the core artifact). Import via Profiles > Other Actions > Import JSON Profiles.
- **Solarized-ClaudeCode.png** - Screenshot of the theme in use.
- **README.md** - Setup instructions and full documentation.

## Key Profile Details

- Font: JetBrains Mono Nerd Font 12pt (install: `brew install --cask font-jetbrains-mono-nerd-font`)
- Left Option key must be set to Esc+ (Profiles > Keys > General) for word-jump shortcuts
- Dual light/dark mode colors that auto-switch with macOS appearance
- Status bar: hostname (salmon), git branch (green), working directory (blue), running job (pink)
- Hotkey window on Opt+T (floating, auto-hides)
- xterm-256color, 100k scrollback lines, visual bell
