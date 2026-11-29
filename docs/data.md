# Webis-Clickbait-17 (training release)

Source: Zenodo record [5530410](https://zenodo.org/records/5530410), file `clickbait17-train-170630.zip` (CC BY 4.0). After unzip, labelled JSONL lives under `clickbait17-validation-170630/`; `instances.jsonl` and `truth.jsonl` are copied to `data/raw/`.

## Join

- **Instances** (`instances.jsonl`): `id`, `postText` (list of strings), `postTimestamp`, `targetTitle`, `targetParagraphs`, …
- **Truth** (`truth.jsonl`): `id`, `truthClass` (`clickbait` / `no_clickbait`), `truthJudgments`, `truthMean`, …
- Join on `id` after checking that IDs are unique and both files cover the same set (`src/clickbait/dataset.py`).

The target is the released `truthClass`, which agrees on all 19,538 public rows with the majority of the five ratings after mapping 0 and 1/3 to negative and 2/3 and 1 to positive. `truthJudgments` and `truthMean` are kept for error analysis.

## Cleaning and audit

Cleaning, overlap screening, audited manifests and the Webis-16 check are produced by one command and documented in [audit.md](audit.md).

1. Drop rows with an empty teaser after whitespace normalization (54).
2. Keep the earliest of repeated normalized teasers (411), ordering by timestamp and then post ID.
3. Keep the earliest post per normalized article title (391 repeated titles), with the post ID as fallback key for missing titles.

This leaves 18,682 posts (4,448 positive). The audit then flags later-month members of confirmed duplicate groups (`boundary_excluded`) so that no window has a confirmed cross-boundary repeat. Normalized titles are a conservative proxy for article identity. Publisher IDs and article URLs are not in the archive.

## Splits

Manifests live in `data/splits_v5/` and carry IDs, partition assignments and opaque group keys.

- **Temporal (UTC calendar months):** `temporal_w1_dec_jan_feb`, `temporal_w2_decjan_feb_mar`, and the main window `temporal_main` (train Dec–Feb, validation Mar, test Apr 2017). Each test month needs at least 1,000 rows after the audit.
- **Grouped random:** `random_grouped_seed42`, `_seed43`, `_seed44`. Whole groups (normalized title, merged by confirmed duplicate links) go to one partition, stratified by group majority label with ties to class 0, targeting the W3 shares.

## Other corpora

The official additional Webis-17 challenge test is restricted through TIRA and is not used. Webis-16 (Zenodo record 3251557, CC BY 4.0) is staged and overlap-checked by the audit for descriptive comparison and external scoring. No new personal data is collected or enriched. Posts can contain names, handles and links, so exported examples remain corpus-attributed illustrative records.
