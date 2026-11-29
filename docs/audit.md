# v5 overlap audit

Builds the audited Webis-17 table, boundary exclusions, W1/W2/W3 and grouped-random manifests, and the Webis-16 overlap check.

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

## V1 verification (29 November 2026)

- **Determinism & hashes:** Re-running `scripts/build_audit.py` from raw Webis-17 (`instances.jsonl` SHA-256 `88fb4dbb…`, `truth.jsonl` `9ba97792…`) and Webis-16 (`corpus-webis-clickbait-16.zip` `ceb6d5ed…`) reproduced every file in `results/audit/output_hashes.json` and `data/splits_v5/` with zero diff. `scripts/cache_embeddings.py --check` confirmed all 18,682 rows and 6 manifests match the shared MiniLM cache.
- **Body-candidate recall check:** On Dec–Jan (`7,680` rows), 500 seeded probes screened against all `7,680` rows with an unsampled looser search (`sample=1, df_cap=500, min_shared=50`, `529,697` candidates vs. policy `19,735`) missed `0` body-confirmed (`j_body >= 0.80, len >= 1000`) and `0` body-uncertain (`0.50 <= j_body < 0.80`) pairs.
- **Manual inspection of exclusions (frozen policy retained as conservative):**
  - Webis-17 `boundary_exclusions.csv` (3 rows): `816052219783028736` (Jan) is a genuine cross-month duplicate; `826802647114067968` (Feb) and `848609804071444481` (Apr) are unrelated sports articles sharing Bleacher Report page-template boilerplate (`j_teaser <= 0.007, j_body ~ 0.81`). Retained as conservative exclusions (`2/18,682 = 0.01%`, zero leakage).
  - Webis-16 `webis16_pairs.csv` (4 confirmed rows): `609685403788914689` is an exact URL-stripped teaser match; `608723346965061632`, `609529784826220544`, and `609748932042838017` matched only on the 5-character generic title `"CNNgo"` (`j_teaser = 0.0`). Retained as conservative exclusions (`3/2,992 = 0.10%`) to avoid churning frozen v5 hashes before Phase 2.
