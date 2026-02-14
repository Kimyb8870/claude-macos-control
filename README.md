# macOS Control for Claude Code

Control your Mac with Claude Code using natural language.

"Turn on dark mode", "Set volume to 30", "What song is playing?", "Open Google in Safari" — just say it.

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

Copy `skills/macos-control/SKILL.md` to:

```
~/.claude/skills/macos-control/SKILL.md
```

## Usage

Just talk to Claude Code naturally:

```
"Set volume to 50"
"Turn on dark mode"
"What's playing on Spotify?"
"Open google.com in Safari"
"What's on my calendar today?"
"Show a notification when the build finishes"
"What Wi-Fi am I connected to?"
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
