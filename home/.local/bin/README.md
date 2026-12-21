# claude-hybrid tools — quick doc

Full guide: https://github.com/Ak1Ena/dotfiles/blob/main/docs/claude-hybrid.md

## claude-hybrid

One-command launcher for Claude Code running on a self-hosted gateway:

```sh
claude-hybrid                                   # main model via the router
claude-hybrid -p "Reply with exactly: ok"       # headless smoke test
claude-hybrid --model qwen4-35b-a3b-raw         # extra claude flags pass through
```

- Main model runs on your Qwen gateway; everything else passes through to Anthropic with your own claude.ai login.
- Sandboxed config dir `/tmp/cc-hybrid` (self-healing; credentials copied only if the sandbox has none, so an in-sandbox `/login` survives).
- Auto-starts `hybrid-router` when port 8318 does not answer; refuses a user-passed `--settings`.

## hybrid-router

Loopback-only Anthropic-API router (python3 stdlib), normally started by `claude-hybrid`:

- Models matching `qwen*` → your gateway (`HYBRID_GATEWAY_URL`, else `model.baseUrl` from `~/.qwen/settings.json`; gateway key injected at startup; client auth is never forwarded to the gateway).
- Everything else → `https://api.anthropic.com`, verbatim with your login.
- Env vars: `PORT` (8318), `HYBRID_BIND` (127.0.0.1 — keep loopback), `HYBRID_GATEWAY_URL`, `HYBRID_MODEL_PREFIX` (qwen), `HYBRID_TIMEOUT` (600s), `HYBRID_CA_BUNDLE` (/etc/ssl/cert.pem).
- Gateway URL/key are read once at startup — restart the router after rotating credentials.
- Log: `~/.cache/hybrid-router.log` (never contains auth values or bodies).
- Stop: `pkill -f hybrid-router` (no boot autostart; `claude-hybrid` restarts it on next run).

## Quick checks

```sh
claude-hybrid -p "Reply with exactly: ok"                          # expect: ok
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8318/v1/models   # expect: 401
```