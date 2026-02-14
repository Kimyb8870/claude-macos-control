# macOS Control for Claude Code

Control your Mac with Claude Code using natural language.

"Turn on dark mode", "Set volume to 30", "Open Google in Chrome", "What apps are running?" — just say it.

## What's inside

A single skill file with 6 patterns for macOS control:

| Pattern | What it does | Examples |
|---------|-------------|----------|
| **Tell Application** | Send commands to apps | Spotify play/pause, Safari open URL, Finder reveal file |
| **System Events** | Keyboard/menu automation | Keystroke, menu click, window info |
| **Notifications** | Alert the user | Display notification, dialog, file picker |
| **System Properties** | OS-level settings | Volume, dark mode, clipboard |
| **Shell Bridge** | Network control | Wi-Fi status, VPN connect/disconnect |
| **CDP** | Control Chromium apps internally | Spotify search, Slack navigation, Figma, Notion |

## Install

### Option 1: Plugin marketplace (recommended)

In Claude Code:

```
/plugin marketplace add Kimyb8870/claude-macos-control
/plugin install macos-control@claude-macos-control
```

### Option 2: Manual

Copy `plugins/macos-control/skills/macos-control/SKILL.md` to:

```
~/.claude/skills/macos-control/SKILL.md
```

## Usage

Just talk to Claude Code naturally:

```
"Turn on dark mode"
"Set volume to 50"
"Open google.com in Chrome"
"Open the Downloads folder"
"Show a notification when the build finishes"
"What apps are running right now?"
```

### CDP (Chromium apps)

For deeper control of Chromium-based apps (Spotify, Slack, Notion, Figma, etc.), the skill uses Chrome DevTools Protocol:

```
"Search for jazz on Spotify and play it"
"Go to #general channel in Slack"
```

CDP requires launching the app with a debug port:

```bash
open -a "Spotify" --args --remote-debugging-port=9223
```

The skill handles this automatically.

## Requirements

- macOS
- Claude Code v1.0.33+
- For keyboard/UI automation: grant accessibility permission to your terminal app
  (System Settings > Privacy & Security > Accessibility)

## License

MIT
