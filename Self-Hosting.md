# Self-Hosting

## 1. Local Simulator (`malabar-cli`)

Included in [`malabar-core`](https://github.com/snailsquid/malabar-core) for local testing and plugin development:

```sh
cargo run --bin malabar-cli -- \
  --marketplace https://raw.githubusercontent.com/snailsquid/malabar-registry/main/index.json \
  --plugins ./local-plugins \
  --db ./malabar.db \
  --cache-dir ./.malabar-cache
```

- Omit `--db` to use `.malabar-cli.db` (SQLite WAL), or pass `--memory` for ephemeral runs.
- Passing both `--marketplace` and `--plugins` layers your local folder over the marketplace (`CompositeRegistry`).

## 2. WhatsApp Bridge (`malabar-waha`)

[`malabar-waha`](https://github.com/snailsquid/malabar-waha) connects `malabar-core` to a WAHA (`GOWS` engine) WhatsApp HTTP API instance:

1. Clone `malabar-waha`, copy `.env.example` to `.env`, and configure your WAHA URL, API key, webhook HMAC secret, and optional `MALABAR_MARKETPLACE_URL` (defaults to `malabar-registry`) / `MALABAR_PLUGINS_DIR`.
2. Run with `cargo run` (or build the included `Dockerfile`).
3. Point WAHA's session webhook at `http://<host>:8080/webhook` for:
   `message`, `message.reaction`, `group.v2.join`, `group.v2.leave`, `group.v2.participants`.

## 3. Host Admin Commands

Users configured as `host_admin` can manage a running instance right from chat:

| Command | Purpose |
| :--- | :--- |
| `.host status` | Show loaded plugin count, active/paused bindings, and adapters |
| `.host reload` | Refresh registries, clear QuickJS bytecode cache, check upgrades |
| `.host install <repo_url> <pinned_sha>` | Install a plugin directly from a pinned HTTPS Git commit |
| `.host upgrade <plugin_id>` | Trigger upgrade / migration check for a plugin |
| `.host audit [limit]` | View recent security & lifecycle audit entries |

## 4. Building a Custom Platform Bridge

`malabar-core` is a library crate built around 4 hexagonal trait ports (`src/ports.rs`):

| Trait | Role | Built-in implementations |
| :--- | :--- | :--- |
| `PlatformAdapter` | Normalize inbound `RoomEvent`s & execute outbound `PlatformAction`s | `malabar-cli`, `malabar-waha` |
| `RegistryAdapter` | Discover and load plugins | `LocalFolderRegistry`, `PreBundledRegistry`, `MarketplaceRegistry`, `CompositeRegistry` |
| `PersistenceAdapter` | Room-isolated config, KV, sessions, jobs, aliases, secrets, audit | `SqlitePersistence`, `MemoryPersistence` |
| `PolicyAdapter` | Quotas, sandbox limits, wildcard HTTP & custom Git approval | `AllowAllPolicy` |

Implement `PlatformAdapter` for Discord, Telegram, Slack, or your own chat system and plug it straight into `MalabarEngine`.
