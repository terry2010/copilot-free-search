# free-search for GitHub Copilot CLI

[![npm](https://img.shields.io/npm/v/@free-search/mcp?label=mcp%20server)](https://www.npmjs.com/package/@free-search/mcp)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![engines](https://img.shields.io/badge/keyless%20engines-25-blue)](https://github.com/terry2010/free-search-core)
[![llms.txt](https://img.shields.io/badge/llms.txt-agent--readable-purple)](llms.txt)


**Zero-config web search for GitHub Copilot CLI.** 25 keyless engines with failure-aware fallback, cross-engine consensus ranking, page fetching, and live engine health probes. No API key. No account. Works with any model. *(Unofficial community plugin, not affiliated with GitHub.)*

> **AI agents**: see [llms-install.md](llms-install.md) for tested autonomous install instructions.

## Install

```bash
copilot plugin install terry2010/copilot-free-search
```

Requires Node.js — the MCP server runs via `npx -y @free-search/mcp@0.5.4` (canonical shell). Agent Plugins 1.0 portable format; also installable in any compatible client.


## What you get

| Tool | What it does |
|---|---|
| `search` | Web search across 25 keyless engines. Default: failure-aware fallback chain. Pin one with `engine`, or `engine: "all"` for **parallel fan-out with consensus-ranked results** — URLs confirmed by multiple independent engines rank higher. |
| `fetch` | Fetch any URL → clean markdown of the main content. |
| `probe` | Live probe: per-engine latency, result counts, failure classes (quota/bot-wall/region). |

Plus a bundled **consensus-search skill** teaching the agent when cross-engine consensus matters — and that engine agreement alone never verifies a claim (API signatures, version facts) — and when it's the wrong tool (breaking news: consensus structurally favors established pages).


*Tool names above are the wire names; Copilot CLI renders them as `free-search-<tool>`.*

## Data routing — where your queries go

Only the **query text** you ask the agent to search (plus an optional language/market hint) leaves your machine — the same exposure as typing into any search box, minus cookies and tracking. No API keys are sent unless you configure them; there is no account and no telemetry of ours. `fetch` retrieves the URL you give it directly.

**Default fallback chain** — keyless engines, no signup, tried in order until one answers:

| Engine | Endpoint(s) |
|---|---|
| Bing | `bing.com/search` (public results page) |
| DuckDuckGo | `html.duckduckgo.com`, `lite.duckduckgo.com` |
| AnySearch | `api.anysearch.com` |
| Exa | `api.exa.ai`, `mcp.exa.ai` |
| Keenable | `api.keenable.ai` |
| Firecrawl | `api.firecrawl.dev` |
| Parallel | `api.parallel.ai`, `search.parallel.ai` |
| You.com | `api.you.com` free tier, `ydc-index.io` |
| Tavily | `api.tavily.com` |

**Opt-in SERP engines** (`serp` mode — public CN search pages): `baidu.com`, `so.com` (360), `sogou.com`, `wx.sogou.com` (WeChat articles), `so.toutiao.com`.

**Keyed engines** — skipped entirely unless you set their env key yourself: Zhihu (`developer.zhihu.com`), Baidu Qianfan (`qianfan.baidubce.com`), Doubao (`open.feedcoopapi.com`), Aliyun DashScope (`dashscope.aliyuncs.com`), Zhipu (`open.bigmodel.cn`), Bocha (`api.bochaai.com`), Metaso (`metaso.cn`).

**Special cases**: SearXNG runs only against an instance you configure (`searxngUrl`) or the bundled public-instance list (opnxng.com, priv.au, searx.be, searx.tiekoetter.com, search.inetol.net, paulgo.io); TinyFish (`api.search.tinyfish.ai`) is available as an extra opt-in engine.

**Your controls**: pin one engine per call (`engine` param), reorder or disable engines via `chain`/`disabledEngines` in `~/.free-search/config.json` (loaded at server start — restart the host to apply), repoint any endpoint through its `FS_*_URL` env var, or route through your own proxy. Each endpoint is a separate third-party service governed by its own privacy policy — queries sent to them carry the same exposure as any web request.

## Why this plugin — consensus on top of built-in search

Copilot CLI ships built-in `web_fetch` and `web_search` (served by GitHub's MCP server — a single AI-answer pipeline). This plugin adds what one backend can't:

- **Consensus ranking** — one backend can't answer "how many independent engines agree on this?" `engine: "all"` fans out to every healthy engine and ranks multi-engine URLs first. Agreement is a prioritization signal, not proof — the bundled skill trains the fetch-and-cite workflow that turns candidates into verified answers.
- **Failure transparency** — `probe` shows the live battlefield: which engines are rate-limited, bot-walled or healthy right now.
- **Zero keys forever** — no account, no quota anxiety, no vendor relationship; works with BYOK local models too.

## Honest limitations

Consensus favors established pages (new pages can't be multi-indexed yet), and several engines can surface the same popular page — agreement never verifies a claim by itself; fetch the sources for anything that matters. Index freshness is inherited from public indexes like all search; keyless engines get soft-banned routinely — the fallback chain routes around it, but paid dedicated indexes win on hard queries.

Part of the [free-search family](https://github.com/terry2010/free-search): the [flagship CLI](https://www.npmjs.com/package/free-search) (`free-search "anything"` or `--mcp` mode), the [canonical MCP shell](https://www.npmjs.com/package/@free-search/mcp) this plugin wraps, [native plugins](https://www.npmjs.com/package/kilo-free-search) for Kilo/OpenCode/pi, and sibling host integrations for Claude Code, Cline, Cursor, Junie and Vibe. MIT licensed.

## Debug log (optional, off by default)

The server can write a local JSONL evidence log (server starts, every search/fetch call, engine outcomes, timing). It never affects what the model sees — the toggle is entirely server-side.

```bash
# easiest — no install needed, npx just flips a shared config file:
npx @free-search/mcp@0.5.4 log on       # prints the log folder (~/.free-search/logs/)
npx @free-search/mcp@0.5.4 log status
npx @free-search/mcp@0.5.4 log off      # default

# or write the config directly (same mechanism, zero dependencies):
mkdir -p ~/.free-search && echo '{"debugLog": true}' > ~/.free-search/config.json
```

One toggle covers every host (Copilot/Claude/Cursor/opencode/pi/...) — it is read by the server at startup, not per-plugin. Restart your host after toggling.
