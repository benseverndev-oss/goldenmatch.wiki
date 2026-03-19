# ⚡ GoldenMatch Wiki

**Deduplicate records, match across sources, and maintain golden records.**

Zero-config mode auto-detects your data. Vertex AI embeddings for 85%+ accuracy without a GPU. Interactive gold-themed TUI.

```bash
pip install goldenmatch
goldenmatch demo          # see it in action
goldenmatch setup         # configure GPU, API keys
goldenmatch dedupe file.csv   # deduplicate your data
```

---

## Getting Started

| Page | What you'll learn |
|------|-------------------|
| [Installation](Installation) | `pip install` with optional extras (embeddings, LLM, Postgres) |
| [Quick Start](Quick-Start) | 5 usage scenarios from zero-config to database sync |
| [Interactive TUI](Interactive-TUI) | Gold-themed terminal UI with keyboard shortcuts |

## Core Concepts

| Page | What it covers |
|------|----------------|
| [Pipeline Overview](Pipeline-Overview) | Ingest → Block → Score → Cluster → Golden Records |
| [Blocking Strategies](Blocking-Strategies) | 7 strategies: static, adaptive, multi-pass, ANN, canopy |

## Advanced Features

| Page | What it does |
|------|-------------|
| [GPU Routing & Vertex AI](GPU-Routing) | Managed embeddings via Google Cloud — no GPU needed |
| [Database Integration](Database-Integration) | Incremental Postgres sync with golden record versioning |
| [LLM Boost](LLM-Boost) | Claude/GPT-4 labeling + fine-tuning for harder datasets |

## Reference

| Page | Details |
|------|---------|
| [Benchmarks](Benchmarks) | Leipzig datasets: 97.4% DBLP-ACM, 84.7% Abt-Buy |
| [Comparison](Comparison) | vs dedupe, Splink, Zingg, Ditto — features and accuracy |
| [Architecture](Architecture) | Project structure, design principles, module map |

## CLI Commands

| Command | Description |
|---------|-------------|
| `goldenmatch demo` | Built-in demo with sample data |
| `goldenmatch setup` | Interactive setup wizard |
| `goldenmatch dedupe FILE [...]` | Deduplicate files |
| `goldenmatch match TARGET --against REF` | Match across files |
| `goldenmatch sync --table TABLE` | Sync against Postgres |
| `goldenmatch watch --table TABLE` | Live stream mode |
| `goldenmatch serve FILE [...]` | REST API server |
| `goldenmatch mcp-serve FILE [...]` | MCP server for Claude Desktop |
