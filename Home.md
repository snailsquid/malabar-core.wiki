# Malabar Wiki

**Malabar** is a sandboxed plugin engine for chat groups and DMs (WhatsApp and other messaging platforms). Room admins enable plugins from a public marketplace right inside chat—no bots to host per feature, and every plugin runs in an isolated per-invocation QuickJS sandbox.

## Where to Start

- **New to Malabar in chat?** → [[Using Malabar|Using-Malabar]] (browsing `!market`, enabling plugins, safe DM secrets, aliases)
- **Want to publish a plugin?** → [[Registry & Publishing|Registry-and-Publishing]] (how `malabar-registry` works, repo layout, PR workflow, validation rules)
- **Writing your first plugin?** → [[Building a Plugin|Building-a-Plugin]] (5-minute walkthrough + local testing)
- **Looking up `plugin.json` or `ctx.*`?** → [[Plugin API Reference|Plugin-API-Reference]]
- **Running your own instance or WhatsApp bridge?** → [[Self-Hosting|Self-Hosting]]

## Repositories

Malabar is split into three focused repositories:

| Repo | What it is |
| :--- | :--- |
| [`malabar-core`](https://github.com/snailsquid/malabar-core) | Rust + QuickJS plugin engine, control plane, SQLite persistence, and the `malabar-cli` local simulator |
| [`malabar-registry`](https://github.com/snailsquid/malabar-registry) | Official plugin marketplace catalog (`index.json`) + PR validation script |
| [`malabar-waha`](https://github.com/snailsquid/malabar-waha) | WhatsApp bridge (WAHA HTTP API `PlatformAdapter` + webhook server) |

## Try It Locally in 30 Seconds

Clone [`malabar-core`](https://github.com/snailsquid/malabar-core) and launch the interactive simulator against the live marketplace:

```sh
cargo run --bin malabar-cli -- \
  --marketplace https://raw.githubusercontent.com/snailsquid/malabar-registry/main/index.json
```

Then type right in the prompt:

```text
!market
!enable greeter
!greet team
```
