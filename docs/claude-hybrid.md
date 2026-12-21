# claude-hybrid — Claude Code on your own model gateway

`claude-hybrid` launches a Claude Code session whose **main model runs on a self-hosted gateway** (e.g. a LAN Qwen gateway), while **everything else passes through to Anthropic with your own claude.ai login** — so `claude-*` model names and account-tied features (Artifacts, connectors) are intended to keep working through the official endpoint. This pass-through is not verified end-to-end; see Pitfalls below.

## How it works

```
claude-hybrid
  └─ claude --settings ~/.claude/hybrid-settings.json   (sandboxed: CLAUDE_CONFIG_DIR=/tmp/cc-hybrid)
       └─ ANTHROPIC_BASE_URL=http://127.0.0.1:8318
            └─ hybrid-router  (loopback-only, python3 stdlib, no dependencies)
                 ├─ model "<prefix>*"  → your gateway  (gateway key injected at startup;
                 │                                      client auth is NEVER forwarded here)
                 └─ everything else    → https://api.anthropic.com
                                          (your login forwarded verbatim)
```

- The sandbox config dir (`/tmp/cc-hybrid`) keeps experimental sessions away from your live `~/.claude` state. Credentials are copied in **only if the sandbox has none**, so a `/login` done inside the sandbox is never overwritten. The dir self-heals (macOS clears `/tmp` on reboot).
- The router binds `127.0.0.1` only and has **no client authentication** in v1 — any process running as your user can use it. Do not change the bind without adding auth.
- Streaming (SSE) is relayed as it arrives for chunked upstreams (both supported backends use chunked framing, verified); a connection-close-framed SSE response may buffer instead. Upstream TLS is fully verified (macOS system CA bundle; override with `HYBRID_CA_BUNDLE`). Requests are logged without auth values or bodies.

## Requirements

- macOS (CA bundle path is macOS-specific — set `HYBRID_CA_BUNDLE` on Linux), python3 (stdlib only), Claude Code.
- An Anthropic-compatible gateway serving your models. With **Qwen Code** already configured, everything is picked up automatically from `~/.qwen/settings.json`:
  - gateway URL: `model.baseUrl` (trailing `/v1` is stripped — the gateway must serve the Anthropic Messages API at its root)
  - gateway key: `env.QWEN_GATEWAY_API_KEY`

  Without Qwen Code, set `HYBRID_GATEWAY_URL` and place your key where the script expects it (or adjust the `QWEN_SETTINGS` constant).
- A claude.ai login in your Claude Code (`claude` → `/login`). The gateway-routing + login combination was verified working headlessly as of 2026-12; Anthropic can change subscription-auth behavior at any time.

## Install

From a clone of this repo:

```sh
./install.sh   # copies home/ per paths.txt; replaced files are backed up
```

Or copy the three files by hand:

```sh
cp home/.local/bin/hybrid-router home/.local/bin/claude-hybrid ~/.local/bin/
cp home/.claude/hybrid-settings.json ~/.claude/
chmod +x ~/.local/bin/hybrid-router ~/.local/bin/claude-hybrid
```

## Run

```sh
claude-hybrid                                  # main model from ~/.claude/hybrid-settings.json
claude-hybrid --model <your-gateway-model>     # any extra claude flags pass through
claude-hybrid -p "Reply with exactly: ok"      # headless smoke test
```

The wrapper starts `hybrid-router` automatically when `127.0.0.1:8318` does not answer. A user-passed `--settings` is rejected (it would replace the hybrid settings). The first run shows a one-time folder-trust prompt for `/tmp/cc-hybrid` — expected.

Inside the session, verify both halves: `/status` should show the gateway model, a trivial question proves the gateway brain, and asking for an Artifact proves the Anthropic pass-through with your login.

## Feature coverage — what works with a gateway model

Rule of thumb: **client-side and account-side features work; model-tied features are gateway-dependent.**

| Layer | Examples | Status |
|---|---|---|
| Client-side (Claude Code machinery) | tools (Bash/Edit/Read…), hooks, agents/subagents, MCP servers, skills, plugins, permissions | ✅ works — these run inside the CLI, not the model |
| Account-side (Anthropic pass-through with your login) | Artifacts, connectors | ✅ by design — verify once per setup (see Run) |
| Model routing | `qwen*` → your gateway; `claude-*` → real Anthropic with your login | ✅ verified headlessly 2026-12 |
| Model-tied behavior | thinking format, accepted effort levels, context window, tool-use quality, structured outputs | ⚠️ whatever your gateway/model supports — expect quality differences vs Claude |
| Anthropic-only | fast mode, priority tier, server tools (code execution, computer use), Claude in Chrome / claude.ai itself | ❌ not available on the gateway route |

Notes:

- Prompts and skills tuned for Claude models may behave differently on a gateway model — the brain, not the plumbing, changed.
- Agent definitions must avoid `effort: medium` if your gateway rejects it (see Pitfalls).
- You can still call `claude-*` models in the same session (`--model claude-sonnet-5-5`): those requests pass through to Anthropic with your login and spend subscription quota.

## Router configuration (env vars)

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | `8318` | listen port |
| `HYBRID_BIND` | `127.0.0.1` | bind address — keep it loopback |
| `HYBRID_GATEWAY_URL` | `model.baseUrl` from `~/.qwen/settings.json` | gateway base URL (trailing `/v1` stripped) |
| `HYBRID_MODEL_PREFIX` | `qwen` | model-name prefix routed to the gateway |
| `HYBRID_TIMEOUT` | `600` | upstream timeout, seconds |
| `HYBRID_CA_BUNDLE` | `/etc/ssl/cert.pem` | CA bundle for Anthropic TLS verification |

Gateway URL and key are read **once at startup** — restart the router after rotating credentials (`pkill -f hybrid-router`, then run `claude-hybrid` again).

## Pitfalls

- **`effort: medium` agent definitions fail on some gateways** — e.g. Qwen4 behind litellm rejects `reasoning_effort: "medium"` (accepts `low`/`high`/`xhigh`/`off`) with HTTP 400. Keep `effort:` in `~/.claude/agents/*.md` away from `medium`.
- **Shell-exported `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_BASE_URL` override the sandbox login and base URL.** Launch `claude-hybrid` from a clean shell.
- The router does **not autostart at boot**; `claude-hybrid` starts it on demand. Log: `~/.cache/hybrid-router.log`.
- Benign noise: `[claude-code:unrecognized_model]` telemetry for gateway model ids, and "claude.ai connectors are disabled…" whenever an API-key auth source is present.
- Account features (Artifacts, connectors) depend on Anthropic's hosted services and your subscription. Routing model traffic through a third-party gateway is unsupported territory — use your own login, and if a feature breaks after a Claude Code update, the pass-through assumption may have changed.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `connection refused` on 8318 | Router down — `claude-hybrid` starts it; else check `~/.cache/hybrid-router.log` |
| `401 authentication_error` on `claude-*` models | Your login did not reach Anthropic — `/login` inside the sandbox session |
| `400` mentioning `reasoning_effort` | Gateway rejects that effort level — see Pitfalls |
| Gateway 4xx/5xx on `qwen*` models | Check `model.baseUrl` + `QWEN_GATEWAY_API_KEY` in `~/.qwen/settings.json` |
| Model answers but slowly / wrong model | `HYBRID_MODEL_PREFIX` may not match your model names |

## Uninstall

```sh
pkill -f hybrid-router
rm ~/.local/bin/hybrid-router ~/.local/bin/claude-hybrid ~/.claude/hybrid-settings.json
rm -rf /tmp/cc-hybrid
```