
# CLI Reference

GoldenMatch provides 23 CLI commands via `goldenmatch <command>`. All commands support `--help`.

```bash
pip install goldenmatch
goldenmatch --version
```


## match

Match a target file against reference files.

```bash
goldenmatch match targets.csv --against reference.csv --config config.yaml --output-all
```


## tui / interactive

Launch the interactive terminal UI.

```bash
goldenmatch interactive customers.csv
goldenmatch interactive customers.csv --config config.yaml
```


## incremental

Match new CSV records against an existing base dataset.

```bash
goldenmatch incremental base.csv --new new_records.csv --config config.yaml
```

Handles exact matchkeys via Polars join and fuzzy matchkeys via `match_one` brute-force.


## label

Build ground truth by labeling record pairs interactively. Type `y` (match), `n` (no match), or `s` (skip).

```bash
goldenmatch label customers.csv --config config.yaml --gt ground_truth.csv
```


## mcp-serve

Start the MCP server for Claude Desktop integration.

```bash
goldenmatch mcp-serve --file customers.csv --config config.yaml
```

See [MCP](mcp) for tool details.


## explain

Explain why two records matched.

```bash
goldenmatch explain ID_A ID_B --run-dir results/
```


## rollback

Undo a previous merge run.

```bash
goldenmatch rollback RUN_ID --run-dir results/
```

### runs

List previous runs available for rollback.

```bash
goldenmatch runs --run-dir results/
```


## anomaly

Detect fake emails, placeholder data, and suspicious records.

```bash
goldenmatch anomaly customers.csv
```


## dashboard

Generate a before/after data quality dashboard.

```bash
goldenmatch dashboard --run-dir results/ --output dashboard.html
```


## watch

Watch a database table and match new records continuously.

```bash
goldenmatch watch --table customers --connection-string "$DATABASE_URL" --interval 30

# Daemon mode with health endpoint and PID file
goldenmatch watch --table customers --connection-string "$DATABASE_URL" --daemon
```


## Common flags

| Flag | Available On | Description |
|------|-------------|-------------|
| `--config`, `-c` | dedupe, match | Path to YAML config file |
| `--output-all` | dedupe, match | Write golden, dupes, unique, lineage |
| `--output-dir` | dedupe, match | Output directory |
| `--llm-scorer` | dedupe | Enable LLM scoring for borderline pairs |
| `--llm-boost` | dedupe | LLM-labeled training + fine-tuning |
| `--backend ray` | dedupe, match | Use Ray distributed backend |
| `--preview` | dedupe | Show merge preview before writing |
| `--anomalies` | dedupe | Run anomaly detection |
| `--dashboard` | dedupe | Generate HTML dashboard |
| `--html-report` | dedupe | Generate HTML match report |
| `--diff` | dedupe | Generate diff report |
| `--chunked` | dedupe | Process in chunks for large files |
