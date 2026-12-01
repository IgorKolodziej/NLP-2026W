# Clickbait Without the Click

English clickbait detection on Webis-Clickbait-17 under chronological evaluation.

- **A** uses word and character TF-IDF with logistic regression.
- **B** uses frozen MiniLM embeddings with logistic regression.
- **C** adds twelve linguistic features to the same embeddings and classifier family.

The main comparison is C−B in macro-F1. See the [report](docs/report/NLP_Proposal_v5.pdf), [LaTeX source](docs/report/NLP_Proposal_v5.tex), and [mid-term presentation](presentation/poc.html).

## Setup

Use Python 3.11+ and [uv](https://docs.astral.sh/uv/). Run the commands from this project directory.

```bash
uv sync --locked
uv run --locked python scripts/smoke_config.py
```

Settings and model revisions are in `configs/experiment.yaml`. Dependencies are pinned in `uv.lock`.

## Data

Download the labelled Webis-17 release from [Zenodo 5530410](https://zenodo.org/records/5530410) and Webis-16 from [Zenodo 3251557](https://zenodo.org/records/3251557), both CC BY 4.0. The Webis-17 archive is about 937 MB.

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

The frozen split manifests are tracked in `data/splits_v5/`. The audit command regenerates the cleaned tables, manifests and overlap audit locally. Training uses December–February, validation uses March, and the main test uses April 2017.

## Train and evaluate

```bash
uv run --locked python scripts/cache_embeddings.py --device cpu
uv run --locked python scripts/cache_embeddings.py --check
uv run --locked python scripts/train_validation.py --system A --split temporal_main
uv run --locked python scripts/train_validation.py --system B --split temporal_main
uv run --locked python scripts/train_validation.py --system C --split temporal_main
uv run --locked python scripts/evaluate_test.py --split temporal_main
uv run --locked python scripts/evaluate_test.py --split temporal_main --verify
uv run --locked python scripts/plot_phase2.py
```

March macro-F1 selects regularization from the same five values for all systems. Preprocessing and model fitting use training rows. The test runner checks the saved models and input hashes before scoring.

The [recorded Phase 2 result](results/test/abc_temporal_main_test.json) covers 3,579 April posts.

| System | Macro-F1 |
|---|---:|
| A | 0.748610 |
| B | 0.712834 |
| C | 0.735454 |

C−B is +0.022621. April had also been scored in earlier pilots. Run summaries and figures are in `results/`. Raw datasets, embeddings, fitted models and per-post predictions are generated locally.

## EDA and tests

After building the data, execute the [EDA notebook](notebooks/eda.ipynb).

```bash
uv run --locked --with jupyter nbconvert --to notebook --execute --inplace notebooks/eda.ipynb
uv run --locked python -m unittest discover -s tests -v
```

The notebook exports class balance, length distributions, overlap checks and the Webis-16 comparison. The tests use small fixtures and run without downloading models.

Licensed under [GNU GPL v3](LICENSE).
