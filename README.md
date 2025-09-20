# SCC Health Search — Mini GFS + Batch KPI (Demo)

This is a **minimal, single-machine demo** that mimics the GFS idea (master metadata + chunk replication to folders) and a simple batch job that produces health KPIs from daily search logs.

## Contents
- `gfs/master/master_meta.json` — master metadata (files, chunks, replicas)
- `gfs/chunkservers/cs1|cs2|cs3/` — faux chunkservers with replicated chunk files
- `data/health_searches.csv` — sample generated raw log
- `out/health_kpis.csv` — KPIs (date, keyword, count, ma7, pct_change, anomaly_flag)
- `out/fever_trend.png` — example trend plot
- `code/gfs.py` — minimal GFS client (write/read)
- `code/ingest.py` — splits and writes a file to faux-GFS
- `code/process_kpis.py` — reads from faux-GFS, computes KPIs

## How to run locally
```bash
# 1) Create a virtualenv (optional) and install deps
python -m venv .venv && source .venv/bin/activate
pip install pandas matplotlib

# 2) Ingest (split+replicate) your daily file into faux-GFS
python code/ingest.py data/health_searches.csv raw/2025-09-15/health_searches.csv

# 3) Process KPIs
python code/process_kpis.py raw/2025-09-15/health_searches.csv out/health_kpis.csv

# 4) (Optional) Make a quick plot from the CSV using any plotting tool
```

## Mermaid diagram (architecture sketch)
```mermaid
flowchart LR
  Source[Daily search logs] -->|Ingest| GFS[(GFS Master & Chunkservers)]
  GFS -->|Batch| MR[Map/Reduce-like job]
  MR --> KPIs[(Aggregated KPIs)]
  KPIs --> Dash[Dashboard / CSV / Alerts]
```
