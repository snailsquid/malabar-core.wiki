# Plugin API Reference

Quick reference for `plugin.json`, exported handlers, `ctx.*`, and sandbox limits.

## `plugin.json` Schema

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | `string` (required) | 1–32 chars (`a-z`, `0-9`, `-`, `_`) |
| `name` | `string` (required) | Display name |
| `version` | `string` (required) | SemVer (e.g. `"1.0.0"`) |
| `description` | `string` | Shown in `!market` and `!help` |
| `entry` | `string` (required) | Relative path to JS entry file (e.g. `"index.js"`) |
| `room_scope` | `string` | `"any"` (default), `"group_only"`, or `"dm_only"` |
| `commands` | `array` | `{ name, description?, usage?, admin_only? }` |
| `config` | `array` | `{ key, type: "string"\|"number"\|"boolean", description?, required?, secret?, default? }` |
| `requires` | `object` | Capability declarations (see below) |

### `requires` Capabilities

APIs are **only exposed on `ctx`** if declared here and enforced by the Rust host:

- **`platform`:** Array of `"send_text"`, `"reply"`, `"mentions"`, `"reactions"`, `"polls"`, `"media_receive"`, `"media_send"`, `"delete_message"`, `"edit_message"`, `"group_moderation"`, `"dm_initiate"`.
- **`store`:** `true` to enable `ctx.store`.
- **`scheduler`:** `true` to enable `ctx.schedule`.
- **`http`:** Array of allowed hostnames (e.g. `["api.example.com", "*.example.com"]`, or `["*"]` if host policy permits).
- **`hooks`:** Array of `"on_message"`, `"on_member_join"`, `"on_member_leave"`, `"on_reaction"`.

## Exported Module Shape (`export default { ... }`)

| Export | Signature | Trigger |
| :--- | :--- | :--- |
| `commands.<name>` | `(ctx, args, argv)` | `<prefix><name>` or `<prefix><plugin>:<name>` |
| `onReply` | `(ctx, session, message)` | Quoted reply to a message sent via `ctx.replyAndBind` |
| `onSchedule` | `(ctx, job)` | Fired timer or cron job (`job = { id, name, payload }`) |
| `onMemberJoin` | `(ctx, event)` | Member joins room (needs `requires.hooks: ["on_member_join"]`) |
| `onMemberLeave` | `(ctx, event)` | Member leaves room (needs `requires.hooks: ["on_member_leave"]`) |
| `onReaction` | `(ctx, event)` | Emoji reaction (needs `requires.hooks: ["on_reaction"]`) |
| `onMessage` | `(ctx, message)` | Non-command message (needs `requires.hooks: ["on_message"]`) |
| `migrate` | `(ctx, fromVersion)` | Major version upgrade for an enabled room |

## `ctx` Reference

### Always Available
- `ctx.pluginId`, `ctx.roomId`, `ctx.roomKind` (`"group"` | `"dm"`), `ctx.prefix`
- `ctx.sender` — `{ id, name, role, is_admin }` (or `null` in scheduled jobs)
- `ctx.message` — inbound message metadata (or `null`)
- `ctx.config.get(key)` / `ctx.config.all()`
- `ctx.log(message)` — writes to host debug logs

### Platform Actions
- `ctx.reply(text, opts?)` → `messageId` (`send_text`; `opts`: `{ replyTo?, mentions?, media?: { kind, url, filename? } }` require `reply`, `mentions`, `media_send`)
- `ctx.replyAndBind(text, { sessionId, onlyUserId?, singleUse?, ttlSeconds?, mentions? })` → `{ messageId, sessionId }` (`send_text` + `reply`)
- `ctx.react(messageId, emoji)` (`reactions`)
- `ctx.deleteMessage(messageId)` (`delete_message`)
- `ctx.sendPoll(question, options, allowMultiple?)` → `messageId` (`polls`)
- `ctx.sendDm(userId, text)` (`dm_initiate`)

### Store (`requires.store: true`)
- `ctx.store.get(key)` → JSON value or `null`
- `ctx.store.set(key, value, ttlSeconds?)`
- `ctx.store.delete(key)`
- `ctx.store.listKeys(prefix?)` → `string[]`

### Scheduler (`requires.scheduler: true`)
- `ctx.schedule.after(delaySeconds, name, payload?, { maxDelaySeconds? }?)` → `jobId`
- `ctx.schedule.at(isoTimestamp, name, payload?, { maxDelaySeconds? }?)` → `jobId`
- `ctx.schedule.cron(expr, name, payload?)` → `jobId`
- `ctx.schedule.cancel(jobId)` → `boolean`
- `ctx.schedule.list()` → array of active jobs

*Missed-job behavior on restart:* one-shot jobs catch up once if within `maxDelaySeconds` (default 1 hour) or drop cleanly; `cron` jobs advance to the next future tick without burst-replaying.

### HTTP (`requires.http: [...]`)
- `ctx.http.fetch(url, { method?, headers?, body? })` → `{ status, headers, body, json() }`
- `ctx.http.get(url, headers?)` → `{ status, headers, body, json() }`
- `ctx.http.post(url, body, headers?)` → `{ status, headers, body, json() }` *(objects are JSON-stringified)*

## Default Sandbox & Security Limits

Every invocation runs in a **brand-new QuickJS `Runtime` + `Context`** compiled from cached bytecode (~1 ms overhead, zero cross-room heap sharing).

| Limit | Default |
| :--- | :--- |
| Memory per invocation | 16 MB (512 KB stack) |
| CPU interrupt timeout | 2,000 ms |
| Wall-clock timeout | 15,000 ms |
| Max HTTP requests per invocation | 5 |
| HTTP timeout / max body size | 5,000 ms / 512 KB |
| Max outbound platform actions per invocation | 10 |
| SSRF protection | Blocks loopback, RFC1918, link-local, metadata, ULA, and IPv4-mapped IPv6 on literals, DNS resolutions, and redirects |
