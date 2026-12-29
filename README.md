<div align="center">

<img src="assets/vessel.svg" alt="Vessel" width="320">

**A tiny, fast accessibility browser engine for AI agents, written in [Blood](https://github.com/anomalyco/blood).**

[Get started](#get-started) · [How fast](#how-fast) · [MCP server](#mcp-server) · [Benchmarks](GAUNTLET.md) · [Agent skill](skills/vessel/SKILL.md)

</div>

<p align="center">
  <img src="assets/vessel-metrics.jpg" alt="Vessel v1.6.0 metrics" width="100%">
</p>

> [!NOTE]
> Built in [Blood](https://github.com/anomalyco/blood) (`v0.0.25`, pre-alpha) and evolved from [Handrail](https://github.com/ShippaDotZip/Handrail). Compiles to a single **1.39 MB** native binary with zero runtime dependencies — no Python, no Node, no Playwright, no bundled Chromium.

Vessel drives your installed Chrome over raw Chrome DevTools Protocol (CDP) and RFC 6455 WebSockets. Instead of shipping screenshots or megabytes of HTML to a model, it reads Chrome's accessibility tree, scopes `<main>`/`<article>` landmarks ahead of sidebars and footers, assigns stable SHA-1 refs (`e123abc`), streams compact `+`/`-`/`~` diffs, and acts with trusted mouse and keyboard events.

## How fast

Measured head-to-head on **Vessel v1.6.0** against Python **Playwright** (`aria_snapshot()`) on the same installed Chrome binary and local Ollama models (`temperature=0`, `max_steps=8`). [Full methodology, per-task tables, and caveats](GAUNTLET.md).

| | | | |
|---|---|--:|--:|
| **250x smaller** | binary footprint | Playwright + Chromium ~350 MB | **vessel 1.39 MB** |
| **20.8x smaller** | step-1 snapshot across 4 live sites | Playwright `aria_snapshot` 313 KB | **vessel 15.1 KB** |
| **7,117x smaller** | unchanged step-2 observation | Playwright 313 KB | **vessel 44 B** |
| **3.3x faster** | 8-task gauntlet across 2 local LLMs | Playwright 241.6s (9/16 pass) | **vessel 72.5s (15/16 pass)** |
| **5.5x fewer tokens** | page tokens sent across 16 gauntlet runs | Playwright ~50,602 tok | **vessel ~9,281 tok** |

On the live public web (8 real retail, travel, recipe, weather, and reference sites in [GAUNTLET.md](GAUNTLET.md)), `qwen3-coder:30b` scored **6/8 clean 1-step answers + 2/8 honest bot-wall handoffs**, zero wrong answers, and zero crashes. Every result is listed, losses and bot walls included.

## What you get

- **Landmark-scoped snapshots, diffs, and full-tree `find`.** `<main>`, `<article>`, and `<dialog>` rank ahead of `<aside>`, `<nav>`, and `<footer>`. `find` searches all elements in the AX tree beyond the render cap.
- **Cross-origin iframes (OOPIFs).** Automatically attaches flattened CDP sessions (`Target.setAutoAttach`), merges their AX trees, routes `click`/`fill`/`select`/`press_key` into the active iframe, and propagates `block_urls` and `Fetch` route mocks.
- **Actionability & TOCTOU safety.** Pre-click `elementFromPoint` hit-testing rejects clicks blocked by modals (naming the overlay's dismiss button), and TOCTOU identity verification aborts clicks if the target button's label mutated between `observe` and `click`.
- **Prompt-injection & destructive-action defenses.** Strips visually deceptive hidden CSS traps (`opacity: 0`, `font-size <= 1px`, `left < -500`) before the LLM or entity verifier sees them; blocks high-stakes clicks (`Delete Account`, `Place Order`, or generic `Confirm` inside a danger modal) with human `handoff` in default safe mode; refuses cleartext non-loopback `VESSEL_OLLAMA_HOST` unless explicitly opted in.
- **Real-world web plumbing.** Handles JS dialogs (`alert`/`confirm`/`prompt`/`beforeunload`), captures file downloads to disk, dispatches modifier key chords (`Control+K`, `Ctrl+Shift+P`) and drag-and-drop (pointer + HTML5 `DataTransfer`), tracks `target="_blank"` popups, emulates viewports (`--viewport WxH`), exports/imports Playwright-compatible `storage_state` (`cookies` + `localStorage`), and ignores persistent SSE streams during settle.
- **Escape hatches when the AX tree isn't enough.** `click_selector` pierces open Shadow DOM and OOPIFs for unlabeled `<div onclick>` controls, `click_xy` clicks viewport coordinates for `<canvas>`/maps, `capture_ref` captures a clipped element PNG, and `screenshot` takes an on-demand full-viewport PNG.
- **Zero-leak `--ephemeral` sessions & warm `--attach`.** `--ephemeral` runs in a clean-room temp profile and wipes it on graceful `Browser.close`; `vessel serve` keeps a warm Chrome daemon ready for sub-second `--attach` commands.
- **Offline deterministic replay.** Record any agent run (`--record trace.jsonl`) and replay parser, URL guardrail, and currency-aware entity verifier offline (`vessel replay trace.jsonl`) with zero Chrome I/O.
- **No dependencies.** Pure Blood `std`, `0` `blood lint` findings, `24/24` unit tests, `13/13` live Chrome CDP E2E checks.

## Not yet

Firefox and WebKit (Chromium/Chrome CDP only), closed Shadow DOM piercing, automated Cloudflare/PerimeterX/DataDome WAF bypass (use `--handoff-wait` with a headed profile instead), and typed Python/TypeScript SDK bindings. Use Playwright when you need cross-browser CI test suites or a code library rather than a CLI / MCP agent browser.

## Get started

### Quick install (Windows prebuilt binary)

Download `vessel.exe` from [GitHub Releases (`v1.6.0`)](https://github.com/ShippaDotZip/Vessel/releases/latest):

```powershell
powershell -NoProfile -Command "New-Item -ItemType Directory -Force \"$HOME\.vessel\bin\" | Out-Null; $p = \"$HOME\.vessel\bin\vessel.exe\"; Invoke-WebRequest -UseBasicParsing 'https://github.com/ShippaDotZip/Vessel/releases/latest/download/vessel.exe' -OutFile $p; & $p version; Write-Output ('PATH=' + $p)"
```

### Build from source (Windows / macOS / Linux)

Build with [Blood](https://github.com/anomalyco/blood):

```sh
blood check
blood lint
blood test
blood build -o vessel   # or: blood build -o vessel.exe on Windows

# Live Chrome CDP E2E suite (13 checks, Python stdlib only)
python tests/e2e_cdp_suite.py
```

### Agent Skill (Pocket Agent & SKILL.md hosts)

Import `skills/vessel/SKILL.md` directly from GitHub (`github:ShippaDotZip/Vessel/skills/vessel`, or `github:ShippaDotZip/Vessel` in hosts with skill auto-discovery). The skill includes binary download, MCP registration, and the browsing playbook.

Common commands:

```sh
vessel doctor                                                     # verify Chrome, profile, CDP, Ollama
vessel serve --headed                                             # start warm persistent Chrome daemon
vessel probe "https://news.ycombinator.com" --ephemeral --block-ads
vessel agent "When was Marie Curie born?" "https://en.wikipedia.org/wiki/Marie_Curie" qwen3-coder:30b --record trace.jsonl
vessel replay trace.jsonl                                         # deterministic offline replay
vessel bench --attach                                             # 4-site compression & speed benchmark
vessel gauntlet qwen3-coder:30b                                   # 8-task public benchmark
```

## MCP server

Register `vessel` (or `vessel.exe`) directly in Claude Code, Cursor, Antigravity, or OpenCode:

```json
{
  "mcpServers": {
    "vessel": {
      "command": "vessel",
      "args": ["mcp", "--headed", "--attach", "--block-ads"]
    }
  }
}
```

Exposes **26 tools**: `goto`, `observe`, `find`, `click`, `click_selector`, `click_xy`, `hover`, `fill`, `drag`, `upload_file`, `press_key`, `scroll`, `select`, `wait_for`, `back`, `tabs`, `dialog`, `downloads`, `network`, `viewport`, `cookies`, `storage_state`, `extract`, `capture_ref`, `screenshot`, `handoff`.

## Architecture

| File | Role |
|---|---|
| `package.blood` | Package manifest (`vessel` `1.6.0`, entry `vessel.main`) |
| `error.blood` | `VesselError`, UTF-8 truncation, timing formatters, env/home helpers |
| `http_client.blood` | HTTP/1.1 client over `std.sys.Net` (`Content-Length` + chunked) for CDP and Ollama |
| `ws.blood` | RFC 6455 WebSocket client (SHA-1 handshake, masked/fragmented 64 MB frames, Ping/Pong) |
| `cdp.blood` | Raw CDP client: OOPIF auto-attach, popup discovery, JS dialogs, downloads, scoped `Fetch` mocks, age-bounded `inflight`, console/HTTP errors |
| `a11y.blood` | Multi-frame AX tree parsing, ARIA landmark propagation, cookie-banner detection, SHA-1 refs, priority rendering, diffs, full-tree `search_snapshot` |
| `browser.blood` | Warm attach/launch, SSE-immune settle, TOCTOU + hit-tested `click`, hidden CSS trap filter, `hover`/`fill`/`drag`/`press_key` chords/`select`/`upload_file`, Shadow/OOPIF `click_selector`, `click_xy`, `viewport`, `cookies`/`storage_state`, `Browser.close` + `--ephemeral` cleanup |
| `agent.blood` | Ollama `/api/chat` loop, readable step history, accessible-name fallback, currency-aware verifier, context-aware destructive safety gate, cleartext host guard |
| `trace.blood` | JSONL trace recorder and deterministic offline replay engine |
| `mcp.blood` | Stdio JSON-RPC 2.0 MCP server (26 tools, text + PNG image blocks) |
| `gauntlet.blood` | 8-task public benchmark & 4-site scripted `bench` runner |
| `main.blood` | Unified CLI (`mcp`, `serve`, `agent`, `gauntlet`, `bench`, `probe`, `replay`, `doctor`, `version`) |
| `tests/e2e_cdp_suite.py` | 13-check portable live Chrome CDP E2E suite (zero Python deps) |

## Environment variables

Both `VESSEL_*` and legacy `A11Y_*` names are supported:

- `VESSEL_HEADED=1` — visible Chrome window
- `VESSEL_ATTACH=1` — attach to a running warm Chrome daemon on `VESSEL_PORT`
- `VESSEL_EPHEMERAL=1` — fresh clean-room temp Chrome profile (auto-deleted on exit)
- `VESSEL_BLOCK_ADS=1` — block common ad & tracker URLs via CDP `Network.setBlockedURLs`
- `VESSEL_DISMISS_BANNERS=1` — auto-dismiss common cookie/GDPR consent banners on navigation
- `VESSEL_HANDOFF_WAIT=60` — wait up to N seconds for human captcha/login solve and auto-resume
- `VESSEL_RECORD=trace.jsonl` — record agent steps to JSONL
- `VESSEL_CHROME=PATH` — custom Chrome/Chromium executable path
- `VESSEL_PROFILE=DIR` — persistent Chrome profile (default `~/.vessel/agent-profile`)
- `VESSEL_DOWNLOADS=DIR` — download directory (default `~/.vessel/downloads`)
- `VESSEL_PORT=9333` — Chrome CDP debugging port
- `VESSEL_OLLAMA_HOST` / `VESSEL_OLLAMA_PORT` — Ollama endpoint (default `127.0.0.1:11434`; non-loopback requires `VESSEL_ALLOW_INSECURE_OLLAMA=1`)
- `GAUNTLET_MODEL` — default model for `vessel gauntlet`

## License

MIT — see [LICENSE](LICENSE).
