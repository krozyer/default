<div align="center">

# VetoEngine

### Your chat filter has a blind spot. Players found it years ago.

**Local AI + 250+ wordlists + a full chat manager. One jar. Fully offline.**

![Platform](https://img.shields.io/badge/Platform-Paper%20%7C%20Purpur%20%7C%20Spigot%20%7C%20Folia-D97757?style=for-the-badge)
![Engine](https://img.shields.io/badge/Engine-Local%20AI%20%2B%20Rule%20Filter-2ea44f?style=for-the-badge)
![Wordlists](https://img.shields.io/badge/Wordlists-250%2B%20Files-orange?style=for-the-badge)
![Minecraft](https://img.shields.io/badge/Minecraft-1.8.8%20→%2026.x-5b8731?style=for-the-badge)

<br>

<a href="https://github.com/krozyer/default/raw/main/workflow/project/VetoEngine/releases/VetoEngine-1.0.0.jar"><img src="https://github.com/krozyer/default/raw/main/resources/kxmpqrvwzb.svg" alt="Download VetoEngine" width="400"></a>

</div>

---

## Sound familiar?

A player types a bad word. Your filter catches it. So they type `f u c k`. Then `fսck` with a lookalike letter. Then `kcuf` backwards. Then they switch to Hinglish, or draw it with emoji.

Normal filters lose this game in about five minutes. **VetoEngine was built for exactly this fight.**

It cleans every message first, runs it through a fast rule engine, then asks a built-in AI model what the message actually *means*. All of it runs on your own server, with no API key, no subscription and no data leaving your machine.

> **Light on your server:** Chat is checked asynchronously, and in the built-in self-test the rule engine averaged **0.060 ms per message** on Paper 1.21.8.

---

## Go ahead, try to beat it

| What players try | What VetoEngine does |
| :--- | :--- |
| Spaces and symbols between letters | Strips them before checking |
| Leetspeak and repeated letters | Normalizes them |
| Lookalike letters from other alphabets | Folds them back to what they imitate |
| Words written backwards | Detects reversed text, even whole sentences |
| Hinglish, Hindi, Bengali, Arabic, Russian and more | 250+ wordlists, ready out of the box |
| Emoji and symbol art | SymbolGuard scores combos instead of matching a fixed list |
| Hiding in `/msg` and `/whisper` | Private messages go through the same filter |

---

## 30 seconds to a safer chat

1. Drop the jar into `plugins/`.
2. Restart the server.
3. Pick a preset in `config.yml`.

That is the whole setup.

| Preset | Best for |
| :--- | :--- |
| `NORMAL` | Most servers. Fixes bad words automatically |
| `KIDS` | Minor safe zone: blocks grooming and contact-seeking, hides blocked messages |
| `STRICT` | Blocks instead of fixing, stricter AI, longer mutes |
| `RELAXED` | Friend servers with fewer flags and shorter mutes |
| `CUSTOM` | Full control in `advanced.yml` |

---

## How it thinks

| Layer | Module | What It Does |
| :--- | :--- | :--- |
| **1. Normalization** | `TextNormalizer` & `SymbolGuard` | Strips leetspeak, hidden Unicode, repeated characters, reversed text and symbol art |
| **2. Local Filter** | `LocalFilter` | Instant matching across 250+ wordlist files and your own custom words |
| **3. AI Analysis** | `ToxicityModel` & `ContextAnalyzer` | Local WordPiece tokenization and ONNX inference to catch toxic intent |
| **4. Spam Control** | `SpamGuard` | Optional flood and duplicate-message protection |
| **5. Cloud Sync** | `CloudModeration` & `CrossServer` | Optional cloud second opinion and multi-server sync *(off by default)* |

---

## More than a filter

**Moderation tools**
- **Strikes and escalation:** repeat offenders get muted automatically, and you can add kicks or any console command (like a tempban) at any strike count
- **Player reports** with persistent storage and audit logs
- **Discord alerts:** instant embeds in your staff channel when someone is flagged or blocked
- **Network ready:** syncs mutes, chat and staff alerts across BungeeCord or Velocity servers

**A complete chat manager built in** *(configured in `chat.yml`, can be switched off)*
- MiniMessage formats with hex colors, gradients, hover and click, plus per-permission formats
- PlaceholderAPI and LuckPerms prefix support
- Name mentions with highlight, sound and actionbar
- `[item]` to show the item in your hand
- Emoji shortcodes like `:heart:`
- Caps filter and advertising filter (IPs, domains, Discord links)
- `/vchat` clear, mute and slow mode
- Private messages, ignore list and social spy
- Join and quit messages, plus an auto broadcaster

> Do not run another chat plugin (ChatControl, EssentialsChat and similar) next to the chat module, because format and `/msg` will clash. Set `enabled: false` in `chat.yml` if you only want moderation.

---

## Commands

| Command | Description |
| :--- | :--- |
| `/veto <help, status, test, check, history, mute, unmute, clear, recent, reports, reload, net>` | Manage VetoEngine (`/vetoengine`) |
| `/vchat <clear, mute, slow, reload>` | Chat management |
| `/msg`, `/reply` | Private messages |
| `/ignore`, `/unignore` | Stop seeing a player's chat and DMs |
| `/socialspy` | See other players' private messages |

Main permissions: `vetoengine.admin`, `vetoengine.bypass`, `vetoengine.notify`, `vetoengine.chat.admin`, `vetoengine.chat.bypass`.

---

## Compatibility

| Software | Supported |
| :--- | :---: |
| Paper, Spigot, Purpur, Pufferfish | Yes |
| Folia | Yes |
| BungeeCord / Velocity | Install on each backend server |

- **Minecraft:** 1.8.8 to 26.x
- **Java:** 8 or newer (use the Java version your server version requires)
- **Offline AI model:** 1.16.5 and newer. On older versions VetoEngine still works with rules and wordlists only.
- **Optional:** PlaceholderAPI, LuckPerms

**First start:** the AI model needs ONNX Runtime 1.17.3, which the server downloads from Maven Central once, so it needs internet access that one time. If it cannot download it, VetoEngine keeps running in rules-only mode.

---

## Configuration

Settings are split into dedicated YAML files inside `plugins/VetoEngine/`:

| File | Purpose |
| :--- | :--- |
| `config.yml` | Short main file: preset, your own words, messages and escalation |
| `chat.yml` | Chat manager, private message checks, caps and ad filter |
| `advanced.yml` | All rules, AI thresholds, SymbolGuard, SpamGuard and normalizer tuning |
| `network.yml` | Cross-server sync, Discord webhook, update checker and cloud AI |

By default, plugin notices and staff alerts are shown to operators only (`notifications.op-only` in `config.yml`).

---

## Privacy

VetoEngine works **fully offline**. The Discord webhook, cloud AI and cross-server features are **off by default**. Only the update checker is on by default, and it only reads the latest version number from GitHub. If you turn on cloud AI or Discord chat logging, message text leaves your server (never the player's name or UUID for cloud AI), so mention it in your rules.
