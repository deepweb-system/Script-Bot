<div align="center">

<img src="https://files.catbox.moe/6629iv.jpg" alt="Special Script Bot" width="420"/>

# Special Script Bot

**A private, owner-controlled WhatsApp automation bot built with Node.js and Baileys.**

Direct WebSocket connection • No Selenium • Lightweight • Modular

**Created & maintained by Muaz**

</div>

---

## Overview

**Special Script Bot** is a personal WhatsApp automation project designed for one owner. It combines message recovery, media utilities, group tools and YouTube audio downloading in a small Node.js application.

The bot connects directly to WhatsApp through Baileys and runs well on a Linux VPS such as Katabump.

> ⚠️ Baileys is an unofficial WhatsApp client library. Use the project responsibly and only with accounts and groups you are authorized to manage.

## Features

- 🗑️ **Anti-Delete** — temporarily caches messages and can recover deleted content.
- 👁️ **View-Once Capture** — retrieve supported view-once media with a reply command.
- 📖 **Status Capture** — temporarily stores supported WhatsApp status updates.
- 🖼️ **Profile Picture Fetch** — fetch a user's current profile picture.
- 🎵 **YouTube Audio** — search YouTube and deliver audio directly in the requested chat.
- 📣 **Tag All** — mention every other member of a group, one mention per line, with automatic country flags when useful.
- 📈 **Most Activity** — show the most active group members over a selected number of days.
- 📉 **Least Activity** — show the least active group members over a selected number of days.
- 🧹 **Cache Cleanup** — remove temporary media and rebuildable Baileys session state without deleting `creds.json`.

---

## Commands

### Basic commands

| Command | Purpose |
|---|---|
| `/menu` | Show the command menu. |
| `/help` | Show command explanations. |
| `/owner` | Show owner/bot information. |
| `/clear` | Clear temporary files and rebuildable session state. |

### Message & privacy tools

| Command | Usage |
|---|---|
| `/a-del on` | Enable Anti-Delete for the current group/person scope. |
| `/a-del off` | Disable Anti-Delete for the current group/person scope. |
| `/reset-antidelete` | Reset Anti-Delete settings from the owner's DM. |
| `/wow` | Reply to a view-once photo/video to capture it. |
| `/hmm` | Reply to a supported cached status/story. |
| `/OK` | Reply to or mention someone to fetch their profile picture. |

### Music

```text
/song <song name>
🎵 <song name>
```

The bot searches YouTube, obtains an audio stream through the configured downloader chain and sends the audio file to the chat where the owner requested it.

Search/progress/failure information stays in the owner's private chat; the recipient chat receives the audio only.

### Group tools

These commands work **inside a WhatsApp group** and replace the command message with the generated result when WhatsApp accepts the edit.

#### `/tagall`

Mentions every group member except the owner who issued the command.

Example:

```text
🔊 Hello Everyone:

@Member 1 🇧🇩
@Member 2 🇸🇦
@Member 3 🇺🇸
```

Each person is placed on a separate line. The flag is derived from the member's WhatsApp phone number. If all detected countries in the group are the same, individual flags are omitted to keep the message clean.

#### `/m-activity <dayCount>`

Shows the highest message activity first.

```text
/m-activity 7
```

Example:

```text
💬 Most Activity by Person:

@jack (381 messages)
@rahul (156 messages)
@poplol (143 messages)
@muaz (32 messages)
```

#### `/l-activity <dayCount>`

Shows the lowest activity first.

```text
/l-activity 30
```

The list includes current group members, including members with **0 messages** during the selected period.

Activity counts normal incoming group messages, including text, audio, video, documents/files, images, stickers and other message types that reach the bot. The three activity/tag commands themselves are excluded from the activity counter.

Activity is stored per group in `data/group-activity.json` with a rolling 180-day history.

---

## Project structure

```text
Special Script Bot/
├── index.js                 # WhatsApp connection, authentication & reconnects
├── handlers.js              # Commands, message capture and group utilities
├── menu.js                  # /menu and /help text
├── settings.js              # Bot configuration
├── package.json             # Dependencies and start scripts
├── lib/
│   ├── cmd.js               # Single source of truth for command names
│   ├── store.js             # Message cache, feature settings & activity history
│   └── song.js              # YouTube search/audio downloader
├── session/                 # WhatsApp authentication state
├── data/                    # Persistent feature/activity data
└── tmp_media/               # Temporary media cache
```

### Editing commands

All command names are defined in:

```text
lib/cmd.js
```

For example:

```js
tagAll: '/tagall',
mostActivity: '/m-activity',
leastActivity: '/l-activity'
```

Change the command there instead of hard-coding it in `handlers.js` or `menu.js`.

---

## Installation

### Requirements

- Node.js **18 or newer**
- A WhatsApp account that can be linked as a companion device
- Linux VPS or another Node.js-capable environment

### Setup

```bash
npm install
npm start
```

Set the owner number in `settings.js` before first pairing:

```js
ownerNumber: '966XXXXXXXXX'
```

The bot uses WhatsApp's phone-number pairing flow when a fresh session is detected.

---

## Baileys & message reliability

The project currently stays on the **6.7.x legacy line** rather than jumping to the 7.x release candidates. Baileys 7.x introduces breaking changes, while the 6.7.x line remains a practical compatibility choice for this codebase. Current upstream package information lists 6.7.24 as the latest legacy release and 7.0.0-rc14 as the current release candidate. [Baileys on npm](https://www.npmjs.com/package/@whiskeysockets/baileys)

The bot also keeps recently sent message payloads in memory so Baileys can answer message-retry requests when possible. A known upstream class of Baileys/Signal-session problems can still produce WhatsApp's **“Waiting for this message. This may take a while.”** placeholder; this is not always caused by the bot's command code. Baileys issue reports document this behavior around stale Signal sessions and pre-key bundles.

For that reason, `/clear` preserves `session/creds.json` but removes rebuildable session state only when explicitly requested. If the account is already linked, deleting those files does not intentionally delete the linked-device credentials.

---

## YouTube audio architecture

The project no longer depends on `youtube-dl-exec`/yt-dlp for `/song`.

`lib/song.js` currently uses:

1. `yt-search` for YouTube search.
2. A fallback chain of configured YouTube-to-audio APIs.
3. `axios` to retrieve the returned audio data.
4. Buffer/signature checks before sending the audio to WhatsApp.

This avoids shipping a separate yt-dlp binary and keeps the bot's music command self-contained. Third-party downloader endpoints can change or disappear, so `/song` is inherently dependent on their availability.

---

## Configuration

Main settings are in `settings.js`:

```js
botName: 'Special Script Bot',
ownerNumber: '966XXXXXXXXX',
antideleteEnabled: true,
viewOnceForwardEnabled: true,
autoStatusCapture: true,
maxStoredMessages: 500,
mediaMaxAgeMs: 24 * 60 * 60 * 1000
```

### Important session files

```text
session/creds.json
```

This file contains the linked-device authentication credentials. **Never publish it, commit it to GitHub, or share it with anyone.**

Recommended `.gitignore` entries:

```gitignore
session/
data/
tmp_media/
node_modules/
```

---

## Hosting

The bot is designed for a lightweight Linux VPS. Katabump is supported as the original hosting environment, but any compatible Node.js host can run it.

Recommended start command:

```bash
npm start
```

For a memory-limited host:

```bash
npm run start:optimized
```

---

## Credits

**Special Script Bot** is created and maintained by **Ahsan Habib Muaz**.

Telegram: https://t.me/ahsanhabibmuaz

```text
©2026 - All Rights Reserved by Muaz.
```

---

<div align="center">

**Special Script Bot — private, lightweight, and built for Muaz's own workflow.**

</div>
