# Clickbait Without the Click

English clickbait detection under chronological evaluation on Webis-Clickbait-17. The study asks whether twelve linguistic cues improve macro-F₁ over frozen MiniLM embeddings with the same logistic regression (paired C−B). Systems:

- **A:** word 1–2 and character 3–5 TF–IDF + L2 logistic regression.
- **B:** frozen `all-MiniLM-L6-v2` embeddings (384 dimensions) + the same LR family.
- **C:** B's identical embedding coordinates + twelve train-standardized cues + LR.

All use balanced LR with a shared validation-selected regularization grid. The experiments and deliverables are defined in [docs/report/NLP_Proposal_v5.tex](docs/report/NLP_Proposal_v5.tex).

## Setup

Python 3.11+ and [uv](https://docs.astral.sh/uv/). Dependencies are pinned in `uv.lock`.

```bash
uv sync --locked
uv run --locked python scripts/smoke_config.py
```

Settings (paths, seed, MiniLM revision, LR family, regularization grid) are in `configs/experiment.yaml`.

## Data and audit

Download the public Webis-Clickbait-17 labelled archive (not the restricted challenge test): [Zenodo record 5530410](https://zenodo.org/records/5530410), `clickbait17-train-170630.zip`, CC BY 4.0, about 937 MB. Webis-16 is [Zenodo record 3251557](https://zenodo.org/records/3251557), `corpus-webis-clickbait-16.zip`. The commands below generate data, split manifests and run artifacts in local folders covered by .gitignore.

```bash
mkdir -p data/raw
curl -fL --retry 2 -o data/raw/clickbait17-train-170630.zip \
  https://zenodo.org/api/records/5530410/files/clickbait17-train-170630.zip/content
unzip -j data/raw/clickbait17-train-170630.zip \
  'clickbait17-validation-170630/instances.jsonl' \
  'clickbait17-validation-170630/truth.jsonl' -d data/raw
curl -fL --retry 2 -o data/raw/corpus-webis-clickbait-16.zip \
  https://zenodo.org/api/records/3251557/files/corpus-webis-clickbait-16.zip/content
uv run --locked python scripts/build_audit.py
```

The audit command produces the cleaned table (`data/processed_v5/`), the six split manifests (`data/splits_v5/`) and the audit outputs (`results/audit/`). Details: [docs/data.md](docs/data.md) and [docs/audit.md](docs/audit.md). Publisher IDs are unavailable, so evaluation is chronological.

## Frozen embedding cache

```bash
uv run --locked python scripts/cache_embeddings.py --device cpu
uv run --locked python scripts/cache_embeddings.py --check
```

The first command downloads the pinned MiniLM revision and writes unit-normalized 384-dimensional vectors and encoding metadata to `cache/embeddings/`. To reuse a shared cache, copy `embeddings.npz` and `meta.json` there and run `--check`. IDs, text fingerprints, encoder settings and archive checksums must agree. `--sample-size 64` runs a small training-only encoding check.

## Validation and frozen test runs

```bash
uv run --locked python scripts/train_validation.py --system A --split temporal_main
uv run --locked python scripts/train_validation.py --system B --split temporal_main
uv run --locked python scripts/train_validation.py --system C --split temporal_main
uv run --locked python scripts/evaluate_test.py --split temporal_main
uv run --locked python scripts/evaluate_test.py --split temporal_main --verify
uv run --locked python scripts/plot_phase2.py
```

Each validation run fits vocabulary, IDF, cue scaler and classifier on the manifest's training rows, selects `C` from `[0.01, 0.1, 1, 10, 100]` by validation macro-F₁ (smallest value on ties), refits on training rows only and scores validation only. Nonconvergence aborts the run. Summaries (including hardware and peak RSS) go to `results/validation/`, fitted models and predictions to the gitignored `results/validation/runs/`.

`scripts/evaluate_test.py` verifies the frozen model, validation-prediction, source, manifest, lockfile and embedding-cache SHA-256 hashes before scoring `manifest.test_ids`, exports paired predictions to `results/test/runs/` and writes `results/test/abc_temporal_main_test.json` (primary point estimates, disagreement counts, supplementary validation-tuned threshold and equalized-scaling diagnostics, timing and peak RSS). `--verify` reloads the frozen models and confirms exact prediction reproduction. `scripts/plot_phase2.py` renders the Phase 2 figures to `results/test/figures/`.

## Exploratory data analysis

Execute [notebooks/eda.ipynb](notebooks/eda.ipynb) after staging `data/processed_v5/`:

```bash
uv run --locked --with jupyter nbconvert --to notebook --execute --inplace notebooks/eda.ipynb
```

The notebook cells use only packages pinned in `uv.lock` (`pandas`, `numpy`, `matplotlib`, `pyarrow`). It reproduces the cleaning waterfall, monthly and partition class balance, teaser-length distributions, cross-split leakage audit, Webis-16 comparison (raw and URL-stripped lengths + internal duplicates), context body-length brackets, and exports `results/eda/eda_summary.json` and figures.

Cue definitions: [docs/cues.md](docs/cues.md) (twelve cues in four families, lexicons in `resources/linguistic_cues.json`).

## Tests

```bash
uv run --locked python -m unittest discover -s tests -v
```

Tests cover cue rules, cache alignment, training-only transforms, the selection grid, validation-only training, frozen test scoring and the overlap audit. They need no model download.

## Historical artifacts

Saved summaries and figures for the earlier one-window pilots are in `results/poc/`, `results/*.json` and `results/frozen/`. The deck and speaking script are in `presentation/`. The presentation checkpoint code is available at `6ad2697`. To reproduce that pilot, use that revision and regenerate its data, splits and fitted models with its documented commands.

## Scope

This repository does not predict factual truth or click counts. Planned work beyond the current code: temporal windows and grouped-random runs for all systems, four family ablations, paired uncertainty, calibration and error analysis, DistilBERT, matched teaser–article context models, Jeff-Qwen3.5 (zero-shot, few-shot, LoRA) and Webis-16 scoring. YouTube evaluation is optional. April 2017 was scored in earlier pilots and is not a fresh blind test.

Course repository: [grant-TraDA/NLP-2026W](https://github.com/grant-TraDA/NLP-2026W), GNU GPL v3. Team: Igor Kołodziej, Hubert Kowalski, Adam Kaniasty and Mateusz Iwaniuk. Supervisor: Anna Wróblewska.
