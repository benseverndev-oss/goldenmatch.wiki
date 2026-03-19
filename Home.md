# GoldenMatch Wiki

**Deduplicate records, match across sources, and maintain golden records.**

```bash
pip install goldenmatch
goldenmatch demo
goldenmatch setup
```

## Getting Started

| Page | What you'll learn |
|------|-------------------|
| [Installation](Installation) | pip install with optional extras |
| [Quick Start](Quick-Start) | 5 usage scenarios from zero-config to database sync |
| [Interactive TUI](Interactive-TUI) | Gold-themed terminal UI with keyboard shortcuts |

## Core Concepts

| Page | What it covers |
|------|----------------|
| [Pipeline Overview](Pipeline-Overview) | Ingest, Block, Score, Cluster, Golden Records |
| [Blocking Strategies](Blocking-Strategies) | 7 strategies: static, adaptive, multi-pass, ANN, canopy |

## Advanced Features

| Page | What it does |
|------|-------------|
| [GPU Routing & Vertex AI](GPU-Routing) | Managed embeddings via Google Cloud |
| [Database Integration](Database-Integration) | Incremental Postgres sync with golden record versioning |
| [LLM Boost](LLM-Boost) | Claude/GPT-4 labeling + fine-tuning |

## Reference

| Page | Details |
|------|---------|
| [Benchmarks](Benchmarks) | 97.4% DBLP-ACM, 84.7% Abt-Buy, 8,200 rec/s |
| [Comparison](Comparison) | vs dedupe, Splink, Zingg, Ditto |
| [Architecture](Architecture) | Project structure and module map |

## CLI Commands

| Command | Description |
|---------|-------------|
| `goldenmatch demo` | Built-in demo with sample data |
| `goldenmatch setup` | Interactive setup wizard |
| `goldenmatch dedupe FILE [...]` | Deduplicate files |
| `goldenmatch match TARGET --against REF` | Match across files |
| `goldenmatch sync --table TABLE` | Sync against Postgres |
| `goldenmatch watch --table TABLE` | Live stream mode |
| `goldenmatch schedule --every 1h FILE` | Scheduled runs |
| `goldenmatch serve FILE [...]` | REST API server |
| `goldenmatch mcp-serve FILE [...]` | MCP server (Claude Desktop) |
| `goldenmatch rollback RUN_ID` | Undo a previous run |
| `goldenmatch runs` | List run history |

## Key Dedupe Flags

| Flag | Description |
|------|-------------|
| `--anomalies` | Detect fake/suspicious records |
| `--preview` | Show what will change before writing |
| `--diff` / `--diff-html` | Before/after change report |
| `--dashboard` | Data quality dashboard (HTML) |
| `--html-report` | Detailed match report with charts |
| `--chunked` | Large dataset mode |
| `--llm-boost` | LLM-powered accuracy boost |
| `s3://` / `gs://` / `az://` | Cloud storage ingest |
