# Golden Suite

This repository is now the **monorepo** for the entire Golden Suite — five Python packages, five TypeScript packages, a Rust extension, a dbt package, a GitHub Action, plus a master MCP aggregator. Folded in on **2026-05-01** via `git filter-repo` so every commit's history is preserved.

**Headline package**: GoldenMatch (entity resolution). Most existing wiki pages cover GoldenMatch — they still apply. The pages below cover the suite-wide additions.

## Suite at a glance

| Package | What | Wiki page | Install |
|---|---|---|---|
| **goldenmatch** | Zero-config entity resolution | [Home](Home) | `pip install goldenmatch` · `npm i goldenmatch` |
| **goldencheck** | Data-quality scanning | [GoldenCheck](GoldenCheck) | `pip install goldencheck` |
| **goldenflow** | Transforms & standardizers | [GoldenFlow](GoldenFlow) | `pip install goldenflow` |
| **goldenpipe** | Orchestrator (Check → Flow → Match) | [GoldenPipe](GoldenPipe) | `pip install goldenpipe` |
| **infermap** | Schema mapping engine | [InferMap](InferMap) | `pip install infermap` · `npm i infermap` |
| **goldensuite-mcp** | Master MCP server (every Suite tool) | [Master MCP Aggregator](Master-MCP-Aggregator) | `pip install goldensuite-mcp` |
| **goldenmatch-extensions** | Postgres pgrx + DuckDB UDFs | — | source build |

## New surfaces

- [Containers](Containers) — 7 multi-arch ghcr.io images, tag policy, anonymous pull
- [Airflow DAGs](Airflow-DAGs) — 12 drop-in DAGs grouped by lifecycle stage
- [Master MCP Aggregator](Master-MCP-Aggregator) — `goldensuite-mcp` design + first-wins behaviour

## Repo layout

See [the monorepo README](https://github.com/benzsevern/goldenmatch#repository-layout). Each package's deep docs live in its own README:

- [`packages/python/goldenmatch`](https://github.com/benzsevern/goldenmatch/tree/main/packages/python/goldenmatch)
- [`packages/python/goldencheck`](https://github.com/benzsevern/goldenmatch/tree/main/packages/python/goldencheck)
- [`packages/python/goldenflow`](https://github.com/benzsevern/goldenmatch/tree/main/packages/python/goldenflow)
- [`packages/python/goldenpipe`](https://github.com/benzsevern/goldenmatch/tree/main/packages/python/goldenpipe)
- [`packages/python/infermap`](https://github.com/benzsevern/goldenmatch/tree/main/packages/python/infermap)
- [`packages/typescript/goldenmatch`](https://github.com/benzsevern/goldenmatch/tree/main/packages/typescript/goldenmatch)
- [`packages/rust/extensions`](https://github.com/benzsevern/goldenmatch/tree/main/packages/rust/extensions)
