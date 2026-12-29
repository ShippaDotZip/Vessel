# Vessel Gauntlet — Public & Head-to-Head Benchmarks

Reproducible benchmarks (`gauntlet.blood`, `tests/e2e_cdp_suite.py`). No cherry-picking: every failure, loss, and bot-wall handoff stays in the tables.

## Current Release Setup (`v1.6.0`)
- Machine: Windows 11 x86-64, native `vessel.exe` **v1.6.0** (Blood `v0.0.25`, **`1.39 MB`**, zero runtime dependencies, `0` lint findings, `26` MCP tools)
- Comparison baseline: Python **Playwright** driving the exact same installed Chrome binary (`headless=True`) via `page.locator("body").aria_snapshot()` (the YAML accessibility representation used by Playwright MCP)
- Models: local Ollama (`/api/chat`, `hermes3:8b`, `qwen3-coder:30b`), `temperature=0`, `max_steps=8` (feature gauntlet) / `max_steps=10` (public web gauntlet)
- Date: Dec 27, 2026

---

## v1.6.0 Head-to-Head: Vessel vs. Playwright (Dec 27, 2026)

### Part 1: 4-Site Live Web Compression & Speed (Real Public Websites)

Measured sequentially in one session on the exact same Chrome binary (`example.com`, `news.ycombinator.com`, `en.wikipedia.org/wiki/Marie_Curie`, `books.toscrape.com`). Step 1 is initial `goto` + observation; Step 2 is an unchanged re-observation.

| Live Site | Raw HTML | Playwright `aria_snapshot` (step 1) | Playwright (step 2) | **Vessel v1.6.0 (step 1)** | **Vessel v1.6.0 (step 2)** | PW Time | **Vessel Time** |
|---|---:|---:|---:|---:|---:|---:|---:|
| `example.com` | 2,373 B | 1,431 B | 1,431 B | **27 B** | **11 B** | **0.66s** | 1.04s *(incl. launch)* |
| `news.ycombinator.com` | 32,629 B | 36,802 B | 36,802 B | **5,029 B** | **11 B** | 1.03s | **0.58s** |
| `wikipedia.org/wiki/Marie_Curie` | 1,463,377 B | 257,982 B | 257,982 B | **5,011 B** | **11 B** | **1.54s** | 2.22s |
| `books.toscrape.com` | 51,024 B | 16,922 B | 16,922 B | **5,020 B** | **11 B** | 0.91s | **0.63s** |
| **TOTAL (4 live sites)** | **1.55 MB** | **313 KB (`~78,285` tok)** | **313 KB (`~78,285` tok)** | **15.1 KB (`~3,772` tok)** | **44 B (`~11` tok)** | **4.97s** | **5.20s** |

- **Step-1 payload vs. Raw HTML:** **103x smaller** (`1.55 MB -> 15.1 KB`)
- **Step-1 payload vs. Playwright `aria_snapshot()`:** **20.8x smaller** (`78,285 tok -> 3,772 tok`)
- **Step-2 unchanged observation vs. Playwright:** **7,117x smaller** (`313,137 B -> 44 B`)
- **Caveat:** Single-page load on huge Wikipedia (`1.46 MB` HTML) is faster in Playwright (`1.54s` vs `2.22s`) because Vessel also runs DOM hidden-CSS trap filtering and priority landmark rendering; Vessel was faster on Hacker News (`0.58s` vs `1.03s`) and Books to Scrape (`0.63s` vs `0.91s`).

### Part 2: 8-Task Feature Gauntlet Head-to-Head (`hermes3:8b` & `qwen3-coder:30b`)

Same 8 local dual-origin tasks (landmark scoping, written USD currency, 1,043-element catalog search, modal overlay hit-test, cross-origin OOPIF `127.0.0.1` -> `localhost`, hover + `<select>`, `contenteditable` + `Enter`, and `console.error` + HTTP `503` recovery), same Ollama `/api/chat` (`temperature=0`, `max_steps=8`).

| # | Task | `hermes3:8b` Playwright | `hermes3:8b` **Vessel v1.6.0** | `qwen3-coder:30b` Playwright | `qwen3-coder:30b` **Vessel v1.6.0** |
|---|---|---|---|---|---|
| 1 | `1-landmark-scoping` | PASS (`1st`, `6.93s`, `207 B`) | **PASS** (`1st`, `1.51s`, `206 B`) | PASS (`1st`, `18.77s`, `207 B`) | **PASS** (`1st`, `2.71s`, `206 B`) |
| 2 | `2-currency-verifier` | PASS (`1st`, `1.34s`, `237 B`) | **PASS** (`1st`, `1.63s`, `390 B`) | PASS (`1st`, `2.05s`, `237 B`) | **PASS** (`1st`, `2.93s`, `390 B`) |
| 3 | `3-full-tree-find` | FAIL (`8st`, `16.74s`, `96,000 B`) | **PASS** (`2st`, `2.55s`, `13,898 B`) | FAIL (`8st`, `74.11s`, `96,000 B`) | **PASS** (`4st`, `10.12s`, `16,229 B`) |
| 4 | `4-overlay-hit-test` | PASS (`4st`, `2.06s`, `469 B`) | **PASS** (`5st`, `3.62s`, `364 B`) | FAIL (`8st`, `34.59s`, `1,120 B`) | **PASS** (`4st`, `6.62s`, `353 B`) |
| 5 | `5-cross-origin-oopif` | FAIL (`8st`, `29.16s`, `1,256 B`) | **PASS** (`6st`, `5.77s`, `676 B`) | FAIL (`4st`, `14.79s`, `628 B`) | **PASS** (`3st`, `7.47s`, `643 B`) |
| 6 | `6-hover-and-select` | PASS (`6st`, `12.66s`, `1,762 B`) | **PASS** (`3st`, `3.47s`, `1,007 B`) | PASS (`3st`, `4.08s`, `874 B`) | **PASS** (`3st`, `5.94s`, `1,007 B`) |
| 7 | `7-rich-editor-enter` | FAIL (`8st`, `13.08s`, `1,088 B`) | FAIL (`8st`, `4.66s`, `232 B`) | PASS (`3st`, `4.72s`, `390 B`) | **PASS** (`3st`, `5.68s`, `389 B`) |
| 8 | `8-page-error-recovery` | FAIL (`8st`, `2.80s`, `1,432 B`) | **PASS** (`3st`, `2.55s`, `565 B`) | PASS (`3st`, `3.68s`, `500 B`) | **PASS** (`3st`, `5.25s`, `565 B`) |
| **TOTAL** | **8 tasks** | **4 / 8** (`84.8s`, `102.5 KB` `~25,613` tok) | **7 / 8** (**`25.8s`**, **`17.3 KB`** `~4,335` tok) | **5 / 8** (`156.8s`, `100.0 KB` `~24,989` tok) | **8 / 8** (**`46.7s`**, **`19.8 KB`** `~4,946` tok) |

- **Combined (16 runs):** Vessel **15 / 16 (`94%`)** in **`72.5s`** using **`37.1 KB` (`~9,281` page tokens)** vs. Playwright **9 / 16 (`56%`)** in **`241.6s`** using **`202.4 KB` (`~50,602` page tokens)** — **`3.3x` faster wall-clock and `5.5x` fewer page tokens**.
- **Offline replay on Vessel v1.6.0 traces:** **`16 / 16`** (`mismatches=0`).
- **Live Chrome CDP E2E (`python tests/e2e_cdp_suite.py`):** **`13 / 13`** passed in **`14.0s`** (`0` lint findings, `24/24` `blood test` unit tests, `0` leaked `--ephemeral` temp directories).
- **Why Playwright failed where Vessel passed:** `aria_snapshot()` truncates 520-link catalogs (`3-full-tree-find`), omits cross-origin OOPIFs from the main-frame snapshot (`5-cross-origin-oopif`), doesn't name the blocking overlay's dismiss button (`4-overlay-hit-test` on Qwen 30B), and doesn't surface `[console.error]` / `[HTTP 503]` (`8-page-error-recovery` on Hermes 8B).
- **Honest note:** On `hermes3:8b`, `7-rich-editor-enter` passed on v1.2 (`8/8`) and missed on this v1.6.0 run (`7/8`, model invoked `find` instead of `press_key` after filling).

---

## Live Public Web Checks — v1.5 / v1.6 (`--ephemeral --block-ads`, `qwen3-coder:30b`)

| Check | Live Public Target | Result | Time | Output |
|---|---|---|---|---|
| 1 | `news.ycombinator.com` (cold probe) | **PASS** | `1.56s` | `487` elements, `18.3 KB` |
| 2 | `en.wikipedia.org/wiki/Rust_(programming_language)` | **PASS** | `9.69s` | `2012` |
| 3 | `books.toscrape.com` (click `Science` -> first price) | **PASS** | `8.04s` | `£53.74` |
| 4 | `developer.mozilla.org/.../Status/418` | **PASS** | `5.39s` | `I'm a teapot` |
| 5 | Ephemeral temp-dir audit after all runs | **PASS** | — | `0` leftover directories |

---

## Historical Public 8-Site Gauntlet — v0.1 vs v1.0.0 (`gauntlet.blood`, Dec 27, 2026)

Run on headed Chrome (`VESSEL_HEADED=1`), dedicated profile (`~/.vessel/agent-profile`), `vessel.exe` v1.0.0 (`~1.14 MB` at v1.0.0), `max_steps=10`.

| # | Task | v0.1 `hermes3:8b` (`1m 48s`) | v0.1 `qwen3-coder:30b` (`1m 53s`) | **v1.0.0 `qwen3-coder:30b` (`1m 46s`)** |
|---|---|---|---|---|
| 1 | `bestbuy-price` | `handoff` (`26.3s`, wall) | **done** (`29.7s`) — `Insignia 4-Port Hub, $24.99` | **handoff** (`28.4s`, cold-profile wall) |
| 2 | `wiki-fact` | `done` (`5.5s`) — `October 7, 1867` *(wrong month)* | **done** (`6.0s`) — `7 November 1867` | **done** (`6.4s`, 1 step) — `7 November 1867` |
| 3 | `weather` | **done** (`3.9s`) — `52` | **done** (`10.8s`, 6 steps) — `52` | **done** (`4.8s`, 1 step) — `52` |
| 4 | `recipe` | **done** (`3.3s`) — `8` | **done** (`5.3s`) — `8` | **done** (`7.4s`, 1 step) — `8` |
| 5 | `flights` | `max_steps` (`8.3s`, `$122` blocked) | `max_steps` (`16.6s`, `"122 US dollars"` blocked) | **done** (`7.8s`, 1 step) — `$135` |
| 6 | `zillow` | **handoff** (`23.4s`, wall) | `max_steps` (`20.7s`, `$129,900` outside pinned) | **handoff** (`26.0s`, wall) |
| 7 | `rotten-tomatoes` | `max_steps` (`13.1s`) | `done` (`6.9s`) — `24%` *(wrong sidebar film)* | **done** (`7.0s`, 1 step) — `No audience score yet.` |
| 8 | `walmart-hub` | **done** (`15.9s`) — `ACASIS 6-Port, $29.99` | **done** (`10.9s`) — `ACASIS 6-Port, $39.00` | **done** (`11.6s`, 1 step) — `ACASIS 7-Port, $37.05` |

## Rerun It

```powershell
# Portable 13-check live Chrome CDP E2E suite (no Ollama required)
python tests/e2e_cdp_suite.py

# Public 8-site live web gauntlet (requires local Ollama)
$env:VESSEL_HEADED = "1"
vessel gauntlet hermes3:8b
vessel gauntlet qwen3-coder:30b
```
