# v5 overlap audit

Builds the audited Webis-17 table, boundary exclusions, W1/W2/W3 and grouped-random manifests, and the Webis-16 overlap check. The pilot files (`data/processed/`, `splits/`, `results/poc/`) are not touched.

## Run

Needs `data/raw/{instances.jsonl,truth.jsonl,clickbait17-train-170630.zip,corpus-webis-clickbait-16.zip}`.

```bash
uv run --locked python scripts/build_audit.py            # about 10 minutes on CPU
uv run --locked python scripts/build_audit.py --verify   # rebuild in a temporary folder, compare output hashes
uv run --locked python -m unittest tests.test_audit
```

`--freeze-policy` screens December and January only and writes `configs/overlap_policy_v5.json`. The default build refuses to run if that file does not match its recorded hash or if the December–January review log changes.

## Method

- Cleaning: 19,538 raw, 54 empty, 411 repeated teasers, 391 repeated normalized titles, 18,682 retained (4,448 positive). Order is timestamp, then post ID. The cleaned table keeps paragraphs, `truthMean` and `truthJudgments`.
- Keys: case- and whitespace-normalized teaser, title and body (joined paragraphs). Exact checks use the normalized strings; Webis-16 comparisons also strip URLs from teasers.
- Approximate matches: character 5-gram Jaccard on teasers, titles and bodies. Candidates come from rare shared hashed 5-grams (document frequency at most 100, at least 3 shared for teasers and titles; 1/8 sampled 5-grams, at least 5 shared for bodies) and every candidate is scored with exact Jaccard.
- Decision rules are in the policy file. A near teaser or title counts only with body corroboration (both bodies at least 1,000 characters). Body Jaccard of 0.80 or more is also confirmed. Other near matches are logged as uncertain and kept.
- Confirmed links and title groups form groups. Group members in a month after the group's earliest month are excluded from the audited pool (`boundary_excluded`), so every partition boundary of W1, W2 and W3 is clean. Posts in the earliest month stay together as one group.
- Webis-16 rows with a confirmed overlap against the cleaned Webis-17 pool are flagged `overlap_excluded` in `webis16.parquet`; Webis-17 is unchanged.
- Grouped-random manifests (seeds 42, 43, 44) use the cleaned pool, groups merged by confirmed links, majority-label stratification (ties to class 0) and the audited W3 train/validation/test shares.

## Outputs

| Path | Content |
|---|---|
| `data/processed_v5/posts.parquet` | cleaned pool with paragraphs, annotator fields, `group_id`, `boundary_excluded` |
| `data/processed_v5/webis16.parquet` | Webis-16 rows with `overlap_excluded` |
| `data/splits_v5/*.json` | six manifests with IDs, assignments and opaque `group_ids` |
| `results/audit/audit_summary.json` | counts per boundary, monthly sizes and class balance, test eligibility, Webis-16 counts |
| `results/audit/exclusion_ledger.csv`, `boundary_exclusions.csv` | cleaning and audit exclusions with representatives |
| `results/audit/dev_review.csv`, `pairs_confirmed.csv`, `pairs_uncertain.csv`, `webis16_pairs.csv` | scored pairs and decisions |
| `results/audit/output_hashes.json` | SHA-256 of every output |
