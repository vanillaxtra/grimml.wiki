# Training

The `training/` folder is a Python package (`grimml-train`) that turns `.gmlml` recordings into LightGBM models.

## Setup

```bash
cd training
pip install -e ".[dev]"
cp config.example.yaml config.yaml   # set your recordings and output folders
pytest -q
```

## Pipeline

`decode` → `inventory` → `label` → `features` → `train` → `eval` → `export`

```bash
grimml-train --config config.yaml ingest --dry-run
grimml-train --config config.yaml ingest
grimml-train --config config.yaml label --bulk
grimml-train --config config.yaml inventory
grimml-train --config config.yaml sample
```

Or run everything with `grimml-train --config config.yaml pipeline`.

- Ingest can resume: finished files are listed in `done.txt` and skipped next run.
- Broken files go to `errors.csv` and don't stop the batch. Ctrl+C is safe.

## Quick trial models

`prestige_quick.py` trains one model per module from staff-marked sessions.

| Flag | What it does |
|---|---|
| `--match-activity` | balances cheat and legit by how busy each window is, so the model can't cheat by counting attacks |
| `--loco --train-clients a,b --test-client c` | trains on some clients and tests on an unseen one |
| `--bulk-processed <dir>` | adds legit windows from an earlier ingest |
| `--drop-ids a,b,c` | leaves out mark ids for one run |

Each run writes `<out>/models/<module>.txt` (the model) and `<module>.json` (features, window threshold, fight line, held-out AUC), plus a `report.txt`.

**Read the report's shortcut-only line first.** If it is high, the model is learning something other than the cheat and the main score can't be trusted.

## Publishing to the detector

```bash
python publish_models.py out_quick/<run> --enable "Kill Aura,Silent Aim"
python export_parity.py
cd .. && mvn clean package
```

- `publish_models.py` copies the models into `models/`, sets each fight alert line above every held-out legit fight, writes `manifest.json` with sha256 sums, and turns on only the listed modules.
- `export_parity.py` refreshes the test fixture; the Maven build fails if Java and Python features disagree.
- Commit and push `models/`. Running detectors pick it up on their next check.

The repo is public, so published models and thresholds are public too.
