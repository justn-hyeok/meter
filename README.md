[![Meter — AI usage in your menu bar.](showcase/banner.svg)](https://justn-hyeok.github.io/meter/)

# Meter

**Check your busiest usage window with ⌃⌥M.** · [Interactive tour](https://justn-hyeok.github.io/meter/)

[한국어](README.ko.md)

Meter is an **MIT-licensed macOS menu bar app and CLI** for checking usage and quotas across Codex, Claude, Cursor, DeepSeek API, Command Code GOAT, OpenCode Go, OpenCode Zen, GitHub Copilot, OpenRouter, and custom OpenAI-compatible APIs. It queries providers with your existing sign-ins or keys and keeps usage observations on your Mac. There is no Meter account or hosted Meter service.

[Install](#install) · [CLI](#cli) · [Contribute](CONTRIBUTING.md) · [MIT License](LICENSE)

## Features

- Codex default and model-specific rolling limits
- Claude subscription session and weekly limits, including per-model windows
- Cursor plan usage and on-demand spending
- DeepSeek API balance
- Command Code GOAT monthly credits and rolling limits
- OpenCode Go 5-hour, weekly, and monthly limits
- OpenRouter key spending limit, budgets, and spend this month
- OpenCode Zen and GitHub Copilot usage
- Custom OpenAI-compatible providers you add yourself
- Up to three accounts each for DeepSeek, Command Code, OpenCode Go, OpenCode Zen, and OpenRouter, each on its own card
- Per-provider toggles that persist across launches
- Settings sets the menu's width and height; a wider menu fits more tiles in a row
- Hide a suggestion chip so it does not come back
- Launch at login
- **⌃⌥M** opens and closes the menu from anywhere
- Drag provider tiles to reorder them; the `meter` CLI prints in the same order
- Right-click a tile to stop warning about a window that is full by design: no colour, no alert, not in the menu bar gauge
- Automatic refresh every five minutes and manual refresh from the menu
- Last-good data preserved when a refresh temporarily fails
- A monochrome menu bar gauge drawn like the tiles' arcs, filled to the highest usage
- macOS notifications when a window passes a percent you set (default 25, 50, 75, 80, 85, 90, 95, 97, 99, 100), once at each step, including dollar APIs that report a cap; General, a provider, or a single window can each have its own list; tiles show the fix (copy the sign-in command, open the page)
- A standalone `meter` command for interactive use and automation
- Token usage per model and provider, read from the logs Claude Code, Codex and OpenCode keep on this Mac, in the menu's **Tokens** view and with `meter tokens` / `meter models`
- Hive's credit balance, read from the portal session of a browser signed in to portal.thehive.ai (Chrome, Arc, Dia, Brave, Edge or Aside) and kept alive by Meter's own refreshes. Off until added with **+ Hive**; the first read asks once for the browser's "Safe Storage" keychain item
- An MCP server, `meter mcp`, so AI agents can ask how much of a plan is left and what spent it

## Requirements

- macOS 14 or later
- A local Codex app or Codex CLI login for Codex usage
- A Claude Code login for Claude subscription usage
- The Cursor desktop app, signed in, for Cursor usage
- A DeepSeek API key, pasted into Meter or left in `DEEPSEEK_API_KEY`, for DeepSeek balance
- A Command Code CLI login, or `COMMAND_CODE_API_KEY`, for Command Code usage
- OpenCode Go connected in OpenCode, or a key given with `meter set-key opencode-go`, for OpenCode Go usage
- An OpenRouter API key, pasted into Meter or left in `OPENROUTER_API_KEY`, for OpenRouter usage
- An OpenCode Zen key, pasted into Meter or left in `OPENCODE_API_KEY`, for Zen usage
- A GitHub Copilot CLI login, or `GITHUB_TOKEN`, for Copilot usage
- A base URL and API key in Settings for each custom OpenAI-compatible provider

Cursor, Hive, OpenCode Zen, GitHub Copilot, and custom providers start off. Add them from the chips under the tiles, or with `meter enable`.

Run `meter doctor` to see where each credential comes from and whether it is present. No browser needs to be installed or running for any provider.

## Install

Download `Meter-0.8.2-macos-universal-app.zip` from the [v0.8.2 release](https://github.com/justn-hyeok/meter/releases/tag/v0.8.2), extract it, and move `Meter.app` to `/Applications`. The archive includes the [MIT License](LICENSE) notice.

**Required after downloading:** the release is not notarized, so macOS refuses to launch it until you clear the quarantine flag the browser attached. Run this once after moving the app:

```sh
xattr -dr com.apple.quarantine /Applications/Meter.app
```

Alternatively, try opening the app once and choose **Open Anyway** in System Settings → Privacy & Security.

Building it yourself also skips this, and keeps macOS from re-asking for keychain permission - see [Signing](#signing).

SHA-256 checksums for the app and CLI archives are included in the release notes.

Meter runs only in the menu bar and does not appear in the Dock.

## Provider setup

### Codex

Meter first reads quotas through the official local Codex app-server method `account/rateLimits/read`. This exposes the default limit and model-specific limits such as GPT-5.3-Codex-Spark. If the local app-server is unavailable, Meter falls back to the authenticated `wham/usage` request using the existing `~/.codex/auth.json` session.

No additional Meter login is required. Meter does not log credentials or raw authentication responses.

### Claude

1. Sign in with `claude` (Claude Code) if you have not already.
2. Choose **Always Allow** the first time macOS asks for keychain permission.

Claude Code keeps the subscription OAuth token in the login keychain and refreshes it, so Meter reads that item and calls the account usage endpoint. Windows are read from the response's self-describing `limits` array rather than the codenamed keys beside it, which come and go as plans change.

### Cursor

1. Sign in to the Cursor desktop app.
2. Enable **Cursor** in Meter or run `meter enable cursor`.
3. Choose **Always Allow** the first time macOS asks for keychain permission.

Cursor keeps its WorkOS session in the login keychain and refreshes the token itself, so Meter reads that item and calls the dashboard endpoint directly. No browser is involved.

### DeepSeek API

Paste the key into the DeepSeek card in the Meter menu, or pipe it in:

```sh
meter set-key deepseek
```

`set-key` reads from stdin with terminal echo off, so the key never reaches shell history. It is stored at `~/Library/Application Support/Meter/credentials.json` with mode `0600`, where both the app and the CLI can read it - an app launched from Finder inherits nothing from your shell, which is why the environment variable alone was not enough. `DEEPSEEK_API_KEY` still wins when it is set, so existing setups keep working, and `meter clear-key deepseek` removes a stored key.

The collector uses DeepSeek's official `/user/balance` endpoint. Balance-only data does not affect the menu bar gauge because it has no known spending limit.

### Command Code GOAT

Sign in once with Command Code's own CLI:

```sh
cmd login
```

Meter then calls the same `alpha/billing/credits` and `alpha/usage/summary` routes that CLI uses, with the same API key. It looks for the key in `COMMAND_CODE_API_KEY`, then in a key handed to Meter with `meter set-key command-code`, then in `~/.commandcode/auth.json`. No browser is involved, and nothing needs to be running.

### OpenCode Go

Connect OpenCode Go once in OpenCode (`/connect`, then OpenCode Go). OpenCode keeps the key in `~/.local/share/opencode/auth.json`, and Meter reads only the `opencode-go` entry from that file. It looks for the key in `OPENCODE_GO_API_KEY`, then in a key handed to Meter with `meter set-key opencode-go`, then in OpenCode's file.

OpenCode has no documented usage API for Go. Meter calls `opencode.ai/zen/go/v1/usage`, the route the OpenCode console reads, with that key. It shows the 5-hour, weekly, and monthly windows as percentages.

### OpenRouter

Paste an OpenRouter API key into the OpenRouter card in the Meter menu, or pipe it in with `meter set-key openrouter`. The key is stored the same way as DeepSeek's, `OPENROUTER_API_KEY` wins when it is set, and `meter clear-key openrouter` removes a stored key.

Meter calls OpenRouter's documented `GET /api/v1/key` endpoint, which any API key may call. It shows the key's own spending limit and what is left of it, the budget an organization admin set when that budget is the one that would block requests first, and the key's spend for the current UTC month. All of these are dollar amounts, so they do not move the menu bar gauge. The account's credit balance is not shown: OpenRouter's `/api/v1/credits` endpoint requires a management key, not the key you run models with.

### Multiple accounts

DeepSeek, Command Code, OpenCode Go, and OpenRouter can each hold up to three accounts: the default one described above, plus two named ones. Named accounts are added and removed from the command line only:

```sh
meter set-key deepseek --name work      # reads the key from stdin, like set-key
meter clear-key deepseek --name work
```

Names use letters (in any script), digits, `-`, `_` and `.`, up to 20 characters. Each named account gets its own card, titled like "DeepSeek API · work", with its own checkbox and place in the order. A named account uses only the key stored for it, never the environment variable or the provider CLI's login, which belong to the default account. In the CLI, a provider name covers all of its accounts, and `deepseek#work` selects just one: `meter deepseek#work`, `meter disable deepseek#work`.

Codex, Claude, and Cursor have one account each: whichever one their app or CLI is signed in to on this Mac.

## Privacy and reliability

- Credentials, cookies, and tokens are never written to logs.
- Credentials are read from the local keychain, from files the vendors' own CLIs write, and from keys you give Meter, and are sent only to the service that issued them.
- Meter talks directly to endpoints used by each provider's client. Some are undocumented and may need maintenance when the provider changes them.
- JWTs are read for their `sub` claim only. Meter never verifies, mints, or forwards a token elsewhere.
- A failed refresh keeps the last successful snapshot and marks it stale instead of erasing it.
- Every provider request times out after 15 seconds.

Report suspected vulnerabilities through the [private security channel](SECURITY.md), not a public issue.

## Troubleshooting

- **Codex unavailable:** Sign in through the Codex app or CLI, then refresh Meter.
- **Cursor unavailable:** Sign in to the Cursor app, then refresh Meter.
- **Command Code unavailable:** Run `cmd login`, or give Meter a key with `meter set-key command-code`.
- **OpenCode Go unavailable:** Connect OpenCode Go in OpenCode with `/connect`, or run `meter set-key opencode-go`.
- **OpenRouter unavailable:** Run `meter set-key openrouter`. `OPENROUTER_API_KEY` works in the CLI but is invisible to the app when it is launched from Finder.
- **A keychain prompt on every launch:** the build is ad-hoc signed, so each rebuild is a new identity. See [Signing](#signing).
- **DeepSeek unavailable:** Run `meter set-key deepseek`. `DEEPSEEK_API_KEY` works for the CLI but an app launched from Finder never sees it, which `meter doctor` reports as `blocked`.
- **No Dock icon:** This is expected; use the gauge icon in the menu bar.

## Development

Build and run with Swift Package Manager:

```sh
swift test
./Scripts/build-dev.sh
swift run MeterApp
```

`Scripts/build-dev.sh` builds the debug products and signs them, which is what stops macOS from asking for keychain permission again after every rebuild. `swift Scripts/make-icon.swift` redraws `Resources/AppIcon.icns` with CoreGraphics; the result is committed so a normal build needs nothing extra.

### Signing

Meter reads credentials owned by other applications. macOS ties keychain permission to the app's signing identity, so rebuilding with an ad-hoc signature may prompt for permission again. `Scripts/sign.sh` prefers a Developer ID certificate, then an Apple Development certificate, and falls back to ad-hoc signing when neither is available. Set `METER_SIGN_IDENTITY` to select a certificate. The current release is not notarized.

## Contributing

Bug fixes and provider compatibility improvements are welcome. Open an [issue](https://github.com/justn-hyeok/meter/issues) with a reproduction and environment details, or send a focused pull request. See [CONTRIBUTING.md](CONTRIBUTING.md) for build and test steps and how to report problems without exposing sensitive data.

## CLI

The `meter` CLI uses the same providers and enabled-provider settings as the menu bar app. The app saves observations at startup and every five minutes to `~/Library/Application Support/Meter/usage-cache.json`. By default the CLI reads this file without a network request. It works after the app exits, marking observations older than six minutes as `stale`. If there is no cache, start the app or query directly with `--refresh`.

```sh
swift run meter
swift run meter codex
swift run meter --short
swift run meter --short --all-windows
swift run meter --short --show-reset
swift run meter --short --max-age 10m
swift run meter --refresh
swift run meter watch
swift run meter cache status
swift run meter cursor command-code --json
swift run meter doctor
swift run meter set-key deepseek
swift run meter providers
swift run meter enable cursor
swift run meter disable deepseek
```

With no provider argument, `meter` queries the providers enabled in the shared settings. `meter all` also queries disabled providers, while `meter codex` is shorthand for `meter status codex`. The `providers` command lists the current enabled state.

`--short` prints each account's fullest window on one line, for example `Claude 35% · Codex 27%`. Add `--all-windows` to show every window or `--show-reset` to include the reset countdown. `--max-age 10m` marks observations older than ten minutes stale and exits 1 (`s`, `m`, `h`, or `d`; at most seven days). `meter watch` redraws cached values every five seconds in a terminal; `meter watch --refresh` queries once at startup. `meter cache status` shows the last observation and attempt for each account, including a failure reason. Older cache files remain readable and gain attempt metadata on the next write. The cache stores usage observations, never credentials.

### Tokens and models

`meter tokens` sums the tokens each coding tool logged on this Mac: Claude Code (`~/.claude/projects`, or `CLAUDE_CONFIG_DIR`), Codex (`~/.codex/sessions`, or `CODEX_HOME`) and OpenCode (`~/.local/share/opencode/opencode.db`, or `XDG_DATA_HOME`). Nothing is sent anywhere and no key is needed. `--since` takes `30m`, `24h`, `7d` or `all` (default `7d`); `--by` groups by `model`, `provider`, `tool` or `provider-model` (the default, so the same model bought from two places stays two rows). `meter models` names the model each tool used last and the others it used in the window. Both accept `--json`.

```sh
meter tokens --since 24h --by provider
meter models
```

Input counts fresh input only; cache reads and writes are their own columns, and output includes reasoning. Costs appear only where the tool recorded one (OpenCode); Meter does not estimate prices. Codex compresses finished sessions to `.jsonl.zst`; Meter reads them through `zstd` (`brew install zstd`) and keeps what it read in `~/Library/Caches/com.justn.meter`, so only the first read is slow. Without `zstd` only uncompressed, recent Codex sessions count. The menu's Tokens view leads with tokens excluding cache reads, with cache reads beside it.

### MCP server

`meter mcp` is a Model Context Protocol server on stdio, with three tools:

- `get_limit_warnings`: only what needs attention: windows past 80% or 95% (muted ones left out) and sign-ins that stopped working or are about to end. An empty answer means nothing is close.
- `get_quotas`: plan limits and what is left per account, from Meter.app's last refresh, with each window's level and any sign-in issue. It never queries a provider, so it can never raise a keychain prompt.
- `get_token_usage`: tokens by model, provider or tool over a window, optionally for one tool, with tokens excluding cache reads and a `limit` on rows (default 20).
- `get_current_models`: the model each coding tool used last.

Every tool declares an output schema and is marked read-only. Log reads are shared for 30 seconds, so a burst of calls reads the logs once.

Register it with any MCP client, for example Claude Code:

```sh
claude mcp add meter -- meter mcp
```

The installed `meter` must be on `PATH` for status line integrations. Add these examples to your existing configuration; if a status line already exists, append `meter --short` to its command.

```tmux
# ~/.tmux.conf, when status-right has no existing content
set -g status-right '#(meter --short)'
```

```toml
# ~/.config/starship.toml
[custom.meter]
when = true
command = "meter --short"
require_repo = false
format = "[$output]($style)"
```

Merge this `statusLine` field into the existing `~/.claude/settings.json` object:

```json
{
  "statusLine": { "type": "command", "command": "meter --short", "refreshInterval": 300 }
}
```

See the [tmux manual](https://man.openbsd.org/tmux), [Starship custom modules](https://starship.rs/config/), and [Claude Code status line documentation](https://code.claude.com/docs/en/statusline).

`meter set-key <provider>` stores an API key for the providers whose credential Meter cannot find on the machine, reading it from stdin; `meter clear-key <provider>` removes it. `meter doctor` reports where each credential comes from and whether it is present. It makes no network request and never shows a keychain prompt, so it stays usable when a provider is broken. With `--strict` it exits 1 when an enabled provider has no credential.

The default exit status is 0 when at least one provider has a usable observation. Use `--strict` to exit 1 for stale observations or unavailable providers. The command exits 2 when none has data and 64 for invalid arguments. JSON output wraps `snapshots` in `schemaVersion: 4` and follows menu order or the order of arguments supplied. Named accounts have an `account` field; default accounts do not. Automation should identify entries by `provider` and `account`, not array position.

The v0.8.2 release also includes `meter-0.8.2-macos-universal-cli.zip`. Extract it, move `meter` to a directory on your `PATH`, and clear its quarantine flag the same way (`xattr -d com.apple.quarantine <path>/meter`), or build and install it into `~/.local/bin` from this checkout:

```sh
./Scripts/install-cli.sh
```

Set `PREFIX` to install elsewhere:

```sh
PREFIX=/usr/local ./Scripts/install-cli.sh
```

Build a universal Apple Silicon and Intel app bundle. It uses an available signing certificate, falling back to an ad-hoc signature:

```sh
./Scripts/package-app.sh
```

The bundle is written to `dist/Meter.app`.

Build the versioned app and universal CLI archives together for a GitHub release:

```sh
./Scripts/package-release.sh
```

Optional executable overrides:

- `CODEX_CLI_PATH`: alternate Codex CLI executable
- `METER_SIGN_IDENTITY`: code signing certificate used by the packaging scripts

## License

Licensed under the [MIT License](LICENSE).
