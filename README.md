# free-search for GitHub Copilot CLI

[![npm](https://img.shields.io/npm/v/@free-search/mcp?label=mcp%20server)](https://www.npmjs.com/package/@free-search/mcp)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![engines](https://img.shields.io/badge/keyless%20engines-25-blue)](https://github.com/terry2010/free-search-core)
[![llms.txt](https://img.shields.io/badge/llms.txt-agent--readable-purple)](llms.txt)


**Zero-config web search for GitHub Copilot CLI.** 25 keyless engines with failure-aware fallback, cross-engine consensus verification, page fetching, and live engine health probes. No API key. No account. Works with any model. *(Unofficial community plugin, not affiliated with GitHub.)*

## Install

```bash
copilot plugin install terry2010/copilot-free-search
```

Requires Node.js — the MCP server runs via `npx -y @free-search/mcp` (canonical shell). Agent Plugins 1.0 portable format; also installable in any compatible client.


## What you get

| Tool | What it does |
|---|---|
| `search` | Web search across 25 keyless engines. Default: failure-aware fallback chain. Pin one with `engine`, or `engine: "all"` for **parallel fan-out with consensus-ranked results** — URLs confirmed by multiple independent engines rank higher. |
| `fetch` | Fetch any URL → clean markdown of the main content. |
| `probe` | Live probe: per-engine latency, result counts, failure classes (quota/bot-wall/region). |

Plus a bundled **consensus-search skill** teaching the agent when multi-engine verification matters (API signatures, version facts) — and when it's the wrong tool (breaking news: consensus structurally favors established pages).


*Tool names above are the wire names; Copilot CLI renders them as `free-search-<tool>`.*

## Why use this when Claude Code has WebSearch?

- **Consensus** — WebSearch is one backend. It can't answer "how many independent engines agree on this?"
- **Failure transparency** — `probe` shows the live battlefield: which engines are rate-limited, bot-walled or healthy right now.
- **Zero keys forever** — no account, no quota anxiety, no vendor relationship.

## Honest limitations

Consensus favors established pages (new pages can't be multi-indexed yet); index freshness is inherited from public indexes like all search; keyless engines get soft-banned routinely — the fallback chain routes around it, but paid dedicated indexes win on hard queries.

Part of the [free-search family](https://github.com/terry2010/free-search): CLI, MCP servers, opencode/pi plugins. MIT licensed.

## Debug log (optional, off by default)

The server can write a local JSONL evidence log (server starts, every search/fetch call, engine outcomes, timing). It never affects what the model sees — the toggle is entirely server-side.

```bash
# easiest — no install needed, npx just flips a shared config file:
npx @free-search/mcp log on       # prints the log folder (~/.free-search/logs/)
npx @free-search/mcp log status
npx @free-search/mcp log off      # default

# or write the config directly (same mechanism, zero dependencies):
mkdir -p ~/.free-search && echo '{"debugLog": true}' > ~/.free-search/config.json
```

One toggle covers every host (Copilot/Claude/Cursor/opencode/pi/...) — it is read by the server at startup, not per-plugin. Restart your host after toggling.
