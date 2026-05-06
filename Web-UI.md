# Web UI (workbench)

GoldenMatch ships a localhost browser workbench as the optional `goldenmatch[web]` extra. Single-process, no auth — for the dev-on-a-laptop case.

```bash
pip install 'goldenmatch[web]'
goldenmatch serve-ui my-project       # opens http://localhost:5050
```

The workbench surfaces the engine's full capability stack as 7 pages.

![Project page](https://raw.githubusercontent.com/benzsevern/goldenmatch/feat/web-ui/packages/python/goldenmatch/docs/screenshots/web/web-home.png)

## Pages

| Page | What you can do |
|---|---|
| **Project** (`/`) | Browse saved runs, auto-run from `data.csv`, see GoldenCheck quality findings as a banner |
| **Workbench** (`/workbench`) | Edit matchkey rules + threshold + standardization + blocking + per-row matchkey type (exact / weighted / probabilistic). Run sampled previews. Save back to `goldenmatch.yml` (atomic write + `.bak`). Auto-configure with optional domain-pack pinning. |
| **Inspector** (`/runs/{name}`) | Cluster table + member view + pair drilldown with field-level diff + one-line NL prose explanation per pair. Label pairs (mirrors to Learning Memory). Unmerge a record or shatter a cluster. F1/precision/recall vs your labels. |
| **Match** (`/match`) | One-to-many target × reference workflow. Different output shape from dedupe — flat target → reference mapping + unmatched targets. |
| **Compare** (`/compare`) | Run A vs B classification (CCMS): unchanged / merged / partitioned / overlapping per cluster, plus the Talburt-Wang Index. No labels needed. |
| **Sensitivity** (`/sensitivity`) | Sweep one parameter, CCMS-compare each point against the baseline. Cluster-count sparkline + most-stable-value report. |
| **Memory** (`/memory`) | Browse the Learning Memory store. Trigger a learn pass. Stored adjustments table. |

## Workbench

![Workbench](https://raw.githubusercontent.com/benzsevern/goldenmatch/feat/web-ui/packages/python/goldenmatch/docs/screenshots/web/web-workbench.png)

Every change validates through the same Pydantic schema the engine uses; 422 errors render inline next to the offending field. Save writes the canonical shape (`matchkey:` singular, the shape `goldenmatch dedupe` reads) and snapshots the prior file to `goldenmatch.yml.bak` before clobbering.

Sections in the rule editor:
- **Threshold** — global match score gate.
- **Matchkeys** — per-row column / type (exact / weighted / probabilistic) / scorer / weight / transforms. Probabilistic rows reveal Fellegi-Sunter controls (levels 2 vs 3, partial threshold, EM iteration cap).
- **Standardization** — column → ordered list of standardizer chips (`name_proper`, `email`, `phone`, …). Applied before matchkey scoring.
- **Blocking** — auto / static / multi_pass mode toggle, per-pass key + transforms, max block size, skip oversized.

## Inspector

![Inspector](https://raw.githubusercontent.com/benzsevern/goldenmatch/feat/web-ui/packages/python/goldenmatch/docs/screenshots/web/web-inspector.png)

Each pair card shows a one-line template explanation above the field breakdown — derived from the field scores via `goldenmatch.core.explain.explain_pair_nl`, no LLM cost. Labels mirror to the same `MemoryStore` the pipeline reads on every run via `apply_corrections`, so the loop closes end-to-end.

The inspector has 4 tabs: clusters (drilldown), review (pairs in a score band, bulk label), labeled (just your labels, scoped to this run), eval (F1 / precision / recall vs your labels).

## Compare runs (CCMS)

![Compare](https://raw.githubusercontent.com/benzsevern/goldenmatch/feat/web-ui/packages/python/goldenmatch/docs/screenshots/web/web-compare.png)

CCMS classification (Talburt et al., arXiv:2601.02824v1, 2026): every cluster from run A is mapped to one of unchanged / merged / partitioned / overlapping with respect to run B. Mismatched row-ID coverage between the two runs surfaces as a clean 400 with the engine's diagnostic intact.

Useful for:
- A/B-testing rule changes (does raising `threshold` from 0.85 to 0.90 just split clusters or move them around?)
- Comparing LLM-boost on/off
- Validating refactors in the rule set

## Sensitivity sweep

![Sensitivity](https://raw.githubusercontent.com/benzsevern/goldenmatch/feat/web-ui/packages/python/goldenmatch/docs/screenshots/web/web-sensitivity.png)

Re-runs the pipeline at each sweep value on a sampled slice (default 500 rows, configurable up to 10K), CCMS-compares each point against the baseline, and surfaces the most-stable value alongside the per-point TWI / cluster-count / case breakdown.

Sweepable parameters:
- `threshold` (all fuzzy matchkeys at once)
- `matchkey.<name>.threshold` (per-matchkey)
- `blocking.max_block_size`

A flat sparkline is itself a useful signal: it means the knob doesn't matter for this dataset, so don't tune it.

## Match (target × reference)

![Match](https://raw.githubusercontent.com/benzsevern/goldenmatch/feat/web-ui/packages/python/goldenmatch/docs/screenshots/web/web-match.png)

Different output shape from dedupe — match has no clusters. Both target and reference paths are resolved under the project root with a path-traversal guard. Auto-configure mode skips the workbench rules and profiles both files together.

## Memory store browser

![Memory](https://raw.githubusercontent.com/benzsevern/goldenmatch/feat/web-ui/packages/python/goldenmatch/docs/screenshots/web/web-memory.png)

Every label you save in the inspector mirrors into the engine's Learning Memory store. The pipeline reads it on every run, so the next dedupe picks up the decision automatically.

Threshold tuning fires at >=10 corrections; weight learning at >=50. Below those bars the learn pass returns no adjustments — the response surfaces that as `adjustments=[]` rather than an error, so the UI can show "not enough data yet" without a separate code path.

## Scripting the same surface

Every page is a thin client on top of REST endpoints. To script the same operations from Python (nightly sensitivity sweep, weekly compare-historical-runs, smoke-testing a deployment):

```python
import requests

BASE = "http://127.0.0.1:5050"

# Auto-configure with a domain hint
rules = requests.post(f"{BASE}/api/v1/autoconfig", params={"domain": "people"}).json()

# Save back to YAML
requests.put(f"{BASE}/api/v1/rules", json=rules)
requests.post(f"{BASE}/api/v1/rules/save")

# CCMS compare two runs
body = requests.post(f"{BASE}/api/v1/compare", json={"run_a": "2026-05-01", "run_b": "2026-05-08"}).json()
print(body["summary"]["twi"])

# Sweep threshold
body = requests.post(f"{BASE}/api/v1/sensitivity", json={
    "field": "threshold", "start": 0.7, "stop": 0.95, "step": 0.05, "sample_n": 500,
}).json()
```

Full walkthrough: [`examples/python/07_web_ui_walkthrough.py`](https://github.com/benzsevern/goldenmatch/blob/main/examples/python/07_web_ui_walkthrough.py) — drives every endpoint with commentary.

## Build and dev

```bash
# Backend tests
pytest packages/python/goldenmatch/tests/web -q     # 100+ tests

# Frontend (Vite + React + TanStack Router/Query, Tailwind)
pnpm -C packages/python/goldenmatch/web/frontend install
pnpm -C packages/python/goldenmatch/web/frontend test
pnpm -C packages/python/goldenmatch/web/frontend build

# Stage build output into the wheel-included static dir
python packages/python/goldenmatch/scripts/build_web.py
```

Frontend source lives **outside** the package at `web/frontend/`; build output lands **inside** the package at `goldenmatch/web/static/` (gitignored except for a `.gitkeep`, included in the wheel via `force-include`). The dev server (`pnpm dev`) proxies `/api/v1/*` to `http://localhost:5050`.

## Endpoints

All under `/api/v1/`:

| Method | Path | Purpose |
|---|---|---|
| GET | `/healthz` | Liveness |
| GET | `/project` | Project root + current rules + saved runs |
| GET, PUT | `/rules` | Read / write in-memory rules |
| POST | `/rules/save` | Atomic write to `goldenmatch.yml` |
| POST | `/preview` | Sampled in-memory run; registers under `preview-<uuid8>` |
| POST | `/run` | Full-data run; writes `_lineage.json` + `_clusters.csv` |
| POST | `/autoconfig?domain=` | Profile data, propose rules; optional domain pin |
| GET | `/domains` | Available rulebooks (electronics, people, …) |
| GET | `/runs/{name}` | Manifest |
| GET | `/runs/{name}/clusters` | Paginated cluster summaries |
| GET | `/runs/{name}/clusters/{id}` | Members + pairs + prose |
| GET | `/runs/{name}/review` | Pairs in `[lo, hi]` score band |
| GET | `/runs/{name}/labels` | Labels intersected with this run |
| GET | `/runs/{name}/evaluation` | F1 / precision / recall vs labels |
| POST | `/runs/{name}/unmerge` | Per-record or shatter-cluster |
| POST | `/labels` | Append a label + mirror to MemoryStore |
| POST | `/match` | Target × reference one-to-many |
| POST | `/compare` | CCMS A vs B |
| POST | `/sensitivity` | Parameter sweep |
| GET | `/memory/corrections` | Learning Memory corrections list |
| GET | `/memory/stats` | Counts + last-learn time + adjustments |
| POST | `/memory/learn` | Trigger a learning pass |
| GET | `/quality` | GoldenCheck scan-only output |
| GET, PUT | `/settings` | Persisted user settings |

## Single-tenant by design

No concurrency guards on `state.rules`, the YAML file, or `labels.jsonl`. If two tabs PUT rules simultaneously, last-write wins. Acceptable for a localhost dev tool. Revisit if/when this surface ever grows past one user — the spec doc tracks open questions for v2.
