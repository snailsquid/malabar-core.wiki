# Registry & Publishing

[`malabar-registry`](https://github.com/snailsquid/malabar-registry) is the official catalog (`index.json`) powering `!market`. You don't upload code to Malabar—you keep your plugin in your own public Git repository and register a pinned commit in `index.json`.

## How Repos, Plugins, and Commands Map

- **Unit of registration = 1 plugin** — a directory containing `plugin.json` and one self-contained ES module JS file (e.g. `index.js`).
- **1 repo → 1 or many plugins** — host a single plugin at your repo root (omit `subdir`), **or** keep multiple plugins in one repo using `"subdir"`. For example, both official starter plugins (`greeter` and `quickpoll`) live in `malabar-core.git` via `subdir`.
- **1 plugin → 1 or many commands** — a single `plugin.json` can declare as many commands as you want under `"commands"`, plus passive hooks and scheduled jobs.

## Publishing a Plugin (5 Steps)

### 1. Host your plugin in a public HTTPS Git repo

Your plugin directory only needs two files:

```text
my-plugin/
├── plugin.json
└── index.js        # Self-contained ES module (no node_modules at runtime)
```

*(See [[Building a Plugin|Building-a-Plugin]] if you haven't written one yet.)*

### 2. Test it locally with `malabar-cli`

Point `malabar-cli` at the parent folder containing your plugin directory:

```sh
cargo run --bin malabar-cli -- --plugins ./path/to/plugins-parent-dir
```

Enable it with `!enable <id>`, run every command, test config/secrets, and verify edge cases.

### 3. Get the exact 40-character commit SHA

Push your changes and grab the full commit hash:

```sh
git rev-parse HEAD
# e.g. b7fcefc02cf35579c06810f98056428fbc7b3d91
```

> **Why pinned SHAs?** Floating refs like `main` or mutable tags are rejected by both the registry validator and `malabar-core`. Pinning an exact commit SHA prevents silent upstream supply-chain tampering.

### 4. Add your entry to `malabar-registry/index.json`

Fork [`snailsquid/malabar-registry`](https://github.com/snailsquid/malabar-registry) and add an object to the `"plugins"` array in `index.json`:

```json
{
  "id": "my-plugin",
  "name": "My Plugin",
  "version": "1.0.0",
  "description": "Short summary shown in !market.",
  "repo_url": "https://github.com/owner/repo.git",
  "pinned_sha": "0123456789abcdef0123456789abcdef01234567",
  "subdir": "optional/relative/path",
  "categories": ["utility"],
  "verified": false
}
```

| Field | Required | Rules |
| :--- | :--- | :--- |
| `id` | Yes | 1–32 chars, lowercase `a-z`, `0-9`, `-`, `_`. Must match `plugin.json`. |
| `name` | Yes | Human-readable display name. |
| `version` | Yes | Valid SemVer (`1.0.0`). Must match `plugin.json`. |
| `description` | No | Short summary displayed in `!market`. |
| `repo_url` | Yes | Public `https://` Git URL (no `http://`, `git@`, credentials, or private/loopback IPs). |
| `pinned_sha` | Yes | Exact 40-character lowercase hex commit SHA. |
| `subdir` | No | Relative path inside the repo containing `plugin.json` (no `..` or absolute paths). |
| `categories` | No | Searchable tags shown/matched in `!market <query>`. |
| `verified` | No | Set to `false` on submission; maintainers promote reviewed plugins to `true`. |

### 5. Validate locally and open a PR

Before opening your PR, run the exact validator CI uses (zero external Python deps):

```sh
python3 scripts/validate.py --fetch index.json
```

`--fetch` shallow-clones your pinned SHA, verifies `plugin.json` matches `id` and `version`, checks your entry JS exists, and enforces every security constraint. Once it prints `OK`, open your PR.

## Updating an Existing Plugin

To release a new version:

1. Bump `"version"` in your repo's `plugin.json`, commit, and push.
2. Open a PR to `malabar-registry` updating `"version"` and `"pinned_sha"` in `index.json`.

**How upgrades behave in active rooms:**
- **Patch / minor bumps (`1.0.x`, `1.x.0`):** Applied seamlessly when a host reloads/upgrades.
- **Major bumps (`2.0.0`):** Malabar automatically calls `migrate(ctx, fromVersion)` per enabled room. If your plugin doesn't export `migrate`, Malabar pauses it in existing rooms and prompts Room Admins to reset cleanly with `!purge`.

## Verification & Review Checklist

Community submissions start with `"verified": false`. Maintainers review and flip `"verified": true` once checked. Submissions fail validation (or get flagged for extra review) if they hit any of these:

- **Rejected automatically:**
  - Non-HTTPS `repo_url`, embedded credentials, or private/localhost/metadata IPs
  - Short SHA, uppercase SHA, branch name, or tag instead of a 40-char lowercase SHA
  - `id` or `version` mismatch between `index.json` and `plugin.json`
  - Path traversal (`..`) or symlinks escaping the plugin directory
  - `plugin.json` > 256 KB or entry JS > 2 MB
  - A `secret: true` config field with a plaintext `default`
  - Blocked/internal domains in `requires.http`
- **Flagged for closer review:**
  - `requires.http: ["*"]` (wildcard outbound HTTP — emits a warning on `!enable` and may be blocked by host policy)
  - `requires.hooks: ["on_message"]` (receives every room message)

## Skipping the Public Registry (Private / Direct Installs)

You don't have to publish to `malabar-registry` to use a plugin:
- **Direct install in chat:** A `host_admin` can install any HTTPS Git repo + pinned SHA with `!host install <repo_url> <pinned_sha>`.
- **Your own catalog:** Host your own `index.json` anywhere over HTTPS and pass `--marketplace <url>` (or `MALABAR_MARKETPLACE_URL` in `malabar-waha`).
- **Local folder:** Pass `--plugins <dir>` to load plugins straight from disk with live reload.
