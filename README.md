# free-search for GitHub Copilot CLI

**Zero-config web search for GitHub Copilot CLI.** 25 keyless engines with failure-aware fallback, cross-engine consensus verification, page fetching, and live engine health probes. No API key. No account. Works with any model. *(Unofficial community plugin, not affiliated with GitHub.)*

## Install

```bash
copilot plugin install terry2010/copilot-free-search
```

Requires Node.js — the MCP server runs via `npx -y free-mcp-search`. Agent Plugins 1.0 portable format; also installable in any compatible client.


## What you get

| Tool | What it does |
|---|---|
| `free_search` | Web search across 25 keyless engines. Default: failure-aware fallback chain. Pin one with `engine`, or `engine: "all"` for **parallel fan-out with consensus-ranked results** — URLs confirmed by multiple independent engines rank higher. |
| `free_fetch` | Fetch any URL → clean markdown of the main content. |
| `free_search_test` | Live probe: per-engine latency, result counts, failure classes (quota/bot-wall/region). |

Plus a bundled **consensus-search skill** teaching the agent when multi-engine verification matters (API signatures, version facts) — and when it's the wrong tool (breaking news: consensus structurally favors established pages).

## Why use this when Claude Code has WebSearch?

- **Consensus** — WebSearch is one backend. It can't answer "how many independent engines agree on this?"
- **Failure transparency** — `free_search_test` shows the live battlefield: which engines are rate-limited, bot-walled or healthy right now.
- **Zero keys forever** — no account, no quota anxiety, no vendor relationship.

## Honest limitations

Consensus favors established pages (new pages can't be multi-indexed yet); index freshness is inherited from public indexes like all search; keyless engines get soft-banned routinely — the fallback chain routes around it, but paid dedicated indexes win on hard queries.

Part of the [free-search family](https://github.com/terry2010/free-search): CLI, MCP servers, opencode/pi plugins. MIT licensed.
