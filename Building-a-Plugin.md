# Building a Plugin

A Malabar plugin is just a folder with two files: **`plugin.json`** (manifest + permissions) and **`index.js`** (a self-contained ES module). No Node.js or npm runtime exists on the host—code executes inside a fresh QuickJS sandbox on every invocation.

> **Using npm packages or TypeScript?** Bundle everything into a single ESM file (e.g. `esbuild src/index.ts --bundle --format=esm --outfile=index.js`) and point `"entry"` at that bundled file.

## Minimal Example

**`my-greeter/plugin.json`**
```json
{
  "id": "my-greeter",
  "name": "My Greeter",
  "version": "1.0.0",
  "description": "Greets members with a customizable message.",
  "entry": "index.js",
  "room_scope": "any",
  "commands": [
    {
      "name": "hello",
      "description": "Say hello to someone",
      "usage": "[name]"
    }
  ],
  "config": [
    {
      "key": "phrase",
      "type": "string",
      "default": "Hello",
      "description": "Greeting word"
    }
  ],
  "requires": {
    "platform": ["send_text"]
  }
}
```

**`my-greeter/index.js`**
```js
export default {
  commands: {
    hello(ctx, args, argv) {
      const phrase = ctx.config.get("phrase") || "Hello";
      const target = (args || "").trim() || ctx.sender?.name || "friend";
      ctx.reply(`${phrase}, ${target}!`);
    },
  },
};
```

> **Note:** All `ctx.*` host calls (`ctx.reply`, `ctx.store.*`, `ctx.http.*`, `ctx.schedule.*`) are **synchronous** inside QuickJS—you don't need `await` for them (though `async` handlers are also supported).

## Common Patterns

### 1. Persistent Per-Room State (`ctx.store`)

Declare `"store": true` in `requires`. Keys are automatically isolated to `(plugin_id, room_id)`.

```js
const count = (ctx.store.get("hits") || 0) + 1;
ctx.store.set("hits", count, 86400); // optional TTL in seconds
ctx.reply(`Used ${count} times today.`);
```

### 2. Interactive Quote-Reply Flows (`ctx.replyAndBind` + `onReply`)

Declare `"platform": ["send_text", "reply"]` in `requires`.

```js
export default {
  commands: {
    ask(ctx) {
      ctx.replyAndBind("Reply to this message with `yes` or `no`.", {
        sessionId: "confirm-" + Date.now(),
        onlyUserId: ctx.sender.id, // omit to let anyone reply
        singleUse: true,
        ttlSeconds: 120,
      });
    },
  },
  onReply(ctx, session, message) {
    ctx.reply(`Got "${message.text}" for session ${session.id}!`);
  },
};
```

### 3. Timers & Cron Jobs (`ctx.schedule` + `onSchedule`)

Declare `"scheduler": true` in `requires`. Jobs survive restarts.

```js
export default {
  commands: {
    remind(ctx, args) {
      ctx.schedule.after(60, "reminder", { text: args || "Time's up!" });
      ctx.reply("Reminder set for 60 seconds.");
    },
  },
  onSchedule(ctx, job) {
    if (job.name === "reminder") {
      ctx.reply(`⏰ ${job.payload.text}`);
    }
  },
};
```

### 4. Calling External HTTP APIs (`ctx.http`)

Allowlist only the exact domains you need in `requires.http` (avoid `"*"` unless truly necessary):

```json
"requires": {
  "platform": ["send_text"],
  "http": ["api.github.com"]
}
```

```js
const resp = ctx.http.get("https://api.github.com/zen", {
  "User-Agent": "malabar-plugin",
});
if (resp.status === 200) {
  ctx.reply(resp.body);
}
```

### 5. Secret Config Keys

Mark API keys with `"secret": true` and **never** set a `"default"`:

```json
{
  "key": "api_key",
  "type": "string",
  "secret": true,
  "required": false,
  "description": "Service API key (set via DM handoff)"
}
```

Read it normally with `ctx.config.get("api_key")`—Malabar decrypts it only inside the sandbox and masks it as `••••` everywhere else.

### 6. Passive Hooks & Major Upgrades

- **Hooks:** Declare in `requires.hooks` (`"on_member_join"`, `"on_member_leave"`, `"on_reaction"`, `"on_message"`) and export the matching camelCase handler (`onMemberJoin`, `onMemberLeave`, `onReaction`, `onMessage`).
- **Migrations:** Export `migrate(ctx, fromVersion)` to transform stored room data cleanly on major SemVer bumps.

For full real-world examples, check [`examples/plugins/greeter`](https://github.com/snailsquid/malabar-core/tree/main/examples/plugins/greeter) and [`examples/plugins/quickpoll`](https://github.com/snailsquid/malabar-core/tree/main/examples/plugins/quickpoll).

## Testing Locally with `malabar-cli`

```sh
cargo run --bin malabar-cli -- --plugins ./my-plugins-folder --memory
```

Simulator meta-commands start with `:`:

| Meta-command | What it simulates |
| :--- | :--- |
| `:room group <name>` / `:room dm` | Switch between group chats and DMs |
| `:user <name> [member\|room_admin\|host_admin]` | Switch active user and role |
| `:reply <msg_id> <text>` | Quote-reply to a bot message (triggers `onReply`) |
| `:join <name>` | Simulate a member joining (triggers `onMemberJoin`) |
| `:who` / `:help` / `:quit` | Inspect current identity, list commands, exit |

When everything works, head to [[Registry & Publishing|Registry-and-Publishing]] to ship it!
