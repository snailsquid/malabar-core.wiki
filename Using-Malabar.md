# Using Malabar

Everything you do as a chat member or room admin happens directly in chat with `!` commands (or whatever prefix your room sets).

## Rooms & Roles

Every group chat and every DM is its own isolated **room**—plugins, settings, and saved data never leak between rooms.

| Role | Who has it | What they can do |
| :--- | :--- | :--- |
| **`member`** | Any group member | Run enabled plugin commands, `!help`, `!market` |
| **`room_admin`** | Group admins (and **you** automatically in a DM) | `!enable`, `!disable`, `!purge`, `!config`, `!alias`, `!prefix`, and `admin_only` plugin commands |
| **`host_admin`** | Server operators | `!host` commands (registry reloads, custom Git installs, upgrades, audit log) |

## Quick Workflow

```text
!market                      # Browse available plugins (or: !market poll)
!help quickpoll              # Inspect a plugin's commands and config keys
!enable quickpoll            # Turn it on for this room (room_admin)
!help                        # See all enabled commands in this room
```

## Configuring Plugins & Secrets

View or update a plugin's per-room settings:

```text
!config greeter                       # Show current settings
!config greeter greeting Howdy        # Set a value
!config greeter excited true          # Booleans & numbers are type-checked
!config greeter greeting --unset      # Reset to default
```

### Setting Secrets Safely (DM Handoff)

Secret fields (like API keys or tokens) are **never accepted in a group chat**. Instead, Malabar runs a one-time DM handoff:

1. In the group chat, a Room Admin runs:
   ```text
   !config greeter vip_token
   ```
   Malabar refuses plaintext input in the group and replies with a short-lived one-time code (e.g. `ABCD1234`).
2. In a **DM** with the bot, send:
   ```text
   !secret ABCD1234 my-real-secret-value
   ```
3. Malabar encrypts the secret at rest (**AES-256-GCM**) bound to that room + plugin + key. Running `!config greeter` in the group will only ever show `••••`.

## Prefixes, Collisions & Aliases

- **Change room prefix:** `!prefix /` (1–3 non-whitespace characters, e.g. `!`, `/`, `.`, `?`).
- **Disambiguate commands:** If two plugins both define `roll`, you can always call `!dice:roll` or `!rpg:roll`.
- **Remap bare commands:** Room admins can choose which plugin owns the short name:
  ```text
  !alias roll dice:roll
  !alias remove roll
  ```
- **Quoted replies:** Some plugins (like `quickpoll`) ask you to quote-reply to a bot message (e.g. replying `1` to a poll). Malabar routes that reply straight to the right plugin without capturing normal chat messages.

## Disable vs. Purge

- **`!disable <plugin>`** — Pauses commands, hooks, and scheduled jobs, but **keeps** all room config and stored data so you can `!enable` later.
- **`!purge <plugin>`** — Permanently deletes all config, KV store data, reply sessions, scheduled jobs, and aliases for that plugin in this room.

> **Auto-pause protection:** If a plugin crashes or times out 5 times in a row within 5 minutes, Malabar automatically pauses it **in that room only**, posts a single notice, and logs an audit entry. A Room Admin can resume it with `!enable <plugin>` once fixed.

## Command Cheat Sheet

| Command | Role | Purpose |
| :--- | :--- | :--- |
| `!help [plugin]` | Anyone | List enabled commands or inspect a specific plugin |
| `!market [query]` | Anyone | Search plugins in the configured registry |
| `!enable <id>` | `room_admin` | Enable or resume a plugin in this room |
| `!disable <id>` | `room_admin` | Pause a plugin while keeping its room data |
| `!purge <id>` | `room_admin` | Remove a plugin and wipe all its room data |
| `!config <id> [key] [val\|--unset]` | `room_admin` | View or change plugin settings (secrets trigger DM handoff) |
| `!secret <CODE> <value>` | DM only | Complete a DM secret handoff |
| `!alias [cmd plugin:cmd \| remove cmd]` | `room_admin` | View, set, or remove bare-command aliases |
| `!prefix [new]` | `room_admin` | View or change the room command prefix |
| `!host <status\|reload\|install\|upgrade\|audit>` | `host_admin` | Manage host registries, installs, upgrades, and audit logs |
