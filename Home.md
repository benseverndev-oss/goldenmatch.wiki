# GoldenMatch Wiki

**Find duplicate records in 30 seconds. No rules to write, no models to train.**

```bash
pip install goldenmatch
goldenmatch dedupe customers.csv
```

> **🟡 Now part of the Golden Suite monorepo.** This repo also hosts GoldenCheck, GoldenFlow, GoldenPipe, InferMap, the Rust extensions, the dbt package, and the GitHub Action — see **[Golden Suite](Golden-Suite)**, **[Containers](Containers)**, **[Airflow DAGs](Airflow-DAGs)**, and **[Master MCP Aggregator](Master-MCP-Aggregator)** for the suite-wide additions.

## Getting Started

| Page | What you'll learn |
|------|-------------------|
| [Installation](Installation) | pip install with optional extras |
| [Quick Start](Quick-Start) | 6 usage scenarios from zero-config to evaluation |
| [Configuration](Configuration) | Full YAML config reference |
| [Verification](Verification) | *New in v1.5.* Preflight + postflight safety net around auto-config |
| [CLI Reference](CLI-Reference) | All 21+ CLI commands |

## Core Concepts

| Page | What it covers |
|------|----------------|
| [Pipeline Overview](Pipeline-Overview) | Ingest, Block, Score, Cluster, Golden Records |
| [Blocking Strategies](Blocking-Strategies) | 8+ strategies: static, adaptive, multi-pass, ANN, canopy, learned |
| [Scoring](Scoring) | 10+ scorers: exact, Jaro-Winkler, ensemble, embedding, probabilistic |
| [Python API](Python-API) | `import goldenmatch as gm` — 101 exports |

## AI Integration

| Page | What it does |
|------|-------------|
| [MCP Server](MCP-Server) | 30 tools for Claude Desktop, Claude Code, any MCP client |
| [ER Agent (A2A)](ER-Agent) | 10 skills for autonomous agent-to-agent workflows |
| [LLM Boost](LLM-Boost) | LLM scoring for borderline pairs ($0.04/dataset) |

## Advanced Features

| Page | What it does |
|------|-------------|
| [PPRL](PPRL) | Privacy-preserving record linkage (92.4% F1) |
| [Domain Packs](Domain-Packs) | 7 built-in rulebooks (healthcare, finance, electronics, ...) |
| [Streaming](Streaming) | Incremental / CDC record matching |
| [Database Integration](Database-Integration) | Incremental Postgres sync with golden record versioning |
| [GPU Routing & Vertex AI](GPU-Routing) | Managed embeddings via Google Cloud |
| [REST API](Rest-Api) | HTTP API for real-time matching |
| [Interactive TUI](Interactive-TUI) | Gold-themed terminal UI with keyboard shortcuts |
| [Evaluation](Evaluation) | Precision/recall/F1 against ground truth |

## Reference

| Page | Details |
|------|---------|
| [Benchmarks](Benchmarks) | 97.2% DBLP-ACM, 72.2% Abt-Buy, 92.4% PPRL FEBRL4 |
| [Comparison](Comparison) | vs Splink, dedupe, RecordLinkage, Zingg |
| [Architecture](Architecture) | Internal module structure |

---

**Part of the Golden Suite:** [GoldenCheck](https://github.com/benzsevern/goldencheck) (validate) | [GoldenFlow](https://github.com/benzsevern/goldenflow) (transform) | [GoldenMatch](https://github.com/benzsevern/goldenmatch) (deduplicate) | [GoldenPipe](https://github.com/benzsevern/goldenpipe) (orchestrate)
