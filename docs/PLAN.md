# Implementation plan — Clickbait Without the Click

[NLP Proposal v5](report/NLP_Proposal_v5.tex) defines the experiments and deliverables. The ten tasks below track implementation and review. Use the existing Python 3.11+, `uv`, `uv.lock`, and `src/clickbait/` setup. Use plain artifact filenames within versioned data, manifest, and run directories.

## Current baseline and completed work

The presentation checkpoint was delivered on `feat/poc` and merged in `9af3073`, which is in the local `origin/main` history. The original [v2 proposal](nlp_proposal_v2.tex) and [v4.1 proposal](NLP_Proposal_v4-1.tex) document earlier decisions. Continue from the merged checkpoint and include the v5 proposal and relocated course documents in the next project work. The pilot-only code has since been removed; `src/clickbait/` and `configs/experiment.yaml` now target the v5 data and manifests, and the checkpoint can be restored from `9af3073`. Its artifacts stay under `results/` and `presentation/`.

| Contributor | Completed work and evidence |
|---|---|
| Hubert | Built the locked scaffold and configuration (`7aeac24`), original Webis-17 loader, cleaned table, and split manifests (`f57b5c2`), and v2 cues and System A (`c2fd57b`). Added the supervisor feedback record (`4e73dc0`). |
| Adam | Downloaded the public Webis-17 data for the original run, as recorded in the Task 2 history. His checkpoint commit (`d9a3e38`) contains the revised cues, fixed-grid PoC, exact audit and ID ledger, April results, independent refit record, and presentation materials. He updated the presentation evidence in `a2ea53d` and `971b917` and recorded the v4.1 change log in `d34eeb6`. |
| Igor | Implemented, measured, and shared the full MiniLM cache (`b79a8a2` through `9db2a23`), trained the v2 B/C systems, and froze and scored their April comparison (`e602494` through `bfe5a56`). Updated the deck and script (`0e7f4ad`) and merged the PoC. |
| Mateusz | Independently checked the shared cache and confirmed coverage of 18,682 posts and six manifests, as recorded in `998af38`. The Phase 1 report also records literature review and data scoping. |

Use these records when collecting individual Phase 2 contributions. Each member supplies their completed tasks and actual hours, including work done outside Git.

| Webis-17 `temporal_main/test` | A macro-F₁ | B macro-F₁ | C macro-F₁ | Paired C−B |
|---|---:|---:|---:|---:|
| v2, original cues and randomized selection | 0.752233 | 0.710541 | 0.737422 | +0.026881 |
| Presentation pilot, revised cues and fixed grid (`n = 3,580`) | 0.747911 | 0.711133 | 0.737411 | +0.026278 |
| Phase 2 audited v5 (`n = 3,579`, frozen test runner, clean cache) | 0.748610 | 0.712834 | 0.735454 | +0.022621 |

Both pilots used 3,580 April posts and exposed April outcomes. March was used for model selection. The presentation pilot trained on 11,184 December–February posts and validated on 3,918 March posts. Its saved results are preliminary evidence under the exact-filtered pilot protocol. Preserve both sets of artifacts with their settings and hashes. [V2 A](../results/system_a_temporal_main.json) · [V2 B/C results](../results/bc_temporal_main_test.json) · [V2 frozen protocol](../results/frozen/temporal_main/protocol.json) · [V2 paired predictions](../results/bc_temporal_main_test_predictions.parquet) · [Presentation summary](../results/poc/main/summary.json)

### Presentation checkpoint progress

- [x] P1 — Verified raw ID join, cleaning, 391 repeated-title exclusions, and exact main-split overlap checks. [ID ledger](../results/poc/main/exclusion_ledger.csv) · [Data audit](../results/poc/main/data_audit.json)
- [x] P2 — Twelve revised cues, four families, shared grid, and train-only transforms. [Cue specification](../resources/linguistic_cues.json)
- [x] P3 — Fitted A/B/C on the same main-window IDs and saved the pre-scoring protocol. [Pilot protocol](../results/poc/main/protocol.json)
- [x] P4 — April predictions, metrics, measured compute, and recorded fresh-environment refit and model reload. [Reproduction record](../results/poc/main/reproduction.json)
- [x] P5 — Monthly and result figures, confusion matrices, and five illustrative predictions. [Artifact index](../results/poc/main/artifacts/artifact_manifest.json)
- [x] P6 — Rendered deck and timed two-presenter script. Confirm video submission separately from the repository evidence. [Presentation instructions](../presentation/README.md)

### Post-checkpoint cleanup and audit

- [x] C1 — Removed the pilot runner, pilot audit and artifact code, the legacy loader and 70/15/15 splitter, the old processed table and manifests, and unused lexicon files. Config now points to `data/processed_v5`, `data/splits_v5` and `results/validation`. A, B and C share `scripts/train_validation.py` (validation only, no test scoring). Appendix A conformance of `cues.py` was checked.
- [x] C2 — Built the v5 audit: cleaned table with paragraphs and annotator fields, frozen overlap policy, audited W1/W2/W3 and grouped-random manifests, Webis-16 check. Run `scripts/build_audit.py`; see [audit.md](audit.md). Test months are eligible; W3 is 11,182 / 3,918 / 3,579.
- [x] V1 — Adam verified the audit (29 Nov; Igor co-sign optional): raw JSONL & Webis-16 hashes verified, `build_audit.py` reproduced `output_hashes.json` bit-for-bit, 500-probe unsampled Dec–Jan body-recall check missed 0 confirmed/uncertain pairs, and the 3 Webis-17 boundary exclusions (1 genuine + 2 Bleacher Report boilerplate) and 3 Webis-16 `"CNNgo"` generic-title rows were inspected and retained under the frozen conservative policy; see [audit.md](audit.md#v1-verification-29-november-2026).

The checkpoint source files, configuration, and committed data and manifest hashes match `d9a3e38`. The `git_revision` in its run record predates that commit. Match the recorded input hashes when reproducing the checkpoint. [Pilot protocol](../results/poc/main/protocol.json)

## Start here — Phase 2 due 2 December

**Hubert owns the Phase 2 package.** Mateusz runs the PoC and owns the evaluation evidence. Adam supplies data and the audit. Igor checks model, cache, and run provenance. These steps can proceed in parallel where inputs are available.

1. **Verify the audit and stage inputs.** Adam and Igor complete V1. Adam checks the raw JSONL hashes against the pilot, and Igor checks the shared MiniLM cache against the audited table (the cache covers the same 18,682 posts). [README data and cache instructions](../README.md#data-and-audit) · [Audit](audit.md) · [Cache summary](../results/embedding_cache.json) · [CPU measurement](../results/embedding_cache_time.txt)
2. **Produce the Phase 2 result from the README.** Phase 2 uses the audited W3 manifest. Task 7 adds the frozen test-scoring runner on top of `scripts/train_validation.py`. Record the fresh run's results, hardware, package versions, and thread limits, and verify the saved models and predictions. Any reported differences belong to the run and environment that produced them. [README validation runs](../README.md#validation-runs)
3. **Complete the EDA notebook.** Mateusz uses the existing ledger and exact audit to report counts, class and length distributions, duplicates, and leakage across the pilot boundaries. Adam supplies Webis-16 and the descriptive comparison inputs or documents the specific local obstacle. Label what the pilot audit checked and which approximate and cross-corpus checks are pending. Task 3 gives the notebook acceptance criteria.
4. **Assemble the Phase 2 submission.** Hubert coordinates the updated report, revised literature presentation, EDA notebook, source and one reproducible result in the course merge request. Include measured training and inference time, hardware, and peak memory. Explain the one-window PoC scope and give settings for the full experiment plan. Quote and answer every supervisor remark and meeting #8 question as fixed, rejected, or deferred, with checkable report locations. Include the completed-work contribution table, LLM-use declaration, and data statement. Use the original milestone folder `Kolodziej_Kowalski_Kaniasty_Iwaniuk`. [Project rules](<../course-rules/Project rules 2026-27.docx>) · [Assessment criteria](<../course-rules/Assessment criteria 2026-27.docx>) · [Reviewer feedback](nlp-proposal-feedback.md) · [Audience questions](project-presentation-questions.txt)

Run from the repository root after staging the inputs. Use a fresh output basename for each fit.

```bash
uv sync --locked
uv run --locked python scripts/smoke_config.py
uv run --locked python scripts/build_audit.py --verify
uv run --locked python scripts/cache_embeddings.py --check
uv run --locked python scripts/train_validation.py --system A --split temporal_main
uv run --locked python scripts/train_validation.py --system B --split temporal_main
uv run --locked python scripts/train_validation.py --system C --split temporal_main
uv run --locked python scripts/evaluate_test.py --split temporal_main
uv run --locked python scripts/evaluate_test.py --split temporal_main --verify
```

The frozen test-scoring runner (`scripts/evaluate_test.py`) verifies input/model hashes and exports `results/test/abc_temporal_main_test.json`.

The Phase 2 PoC covers W3 A/B/C on the audited data and reports point estimates. Apply any changes from V1 before the full suite. The other windows, grouped-random diagnostics, inference on paired effects, ablations, DistilBERT, context, and all three Jeff runs belong to the full project.

## Scientific contract

Predict the released binary `truthClass` from the teaser `postText`. The Webis-17 labels agree on all 19,538 public rows with majority vote after mapping each of the five ratings to negative (0, 1/3) or positive (2/3, 1). This agrees with `truthMedian >= 0.5` in the release. Retain `truthJudgments` and `truthMean` for analysis. The public archive lacks publisher IDs and original article URLs. Claims concern chronological evaluation of the available tweets.

| Question | Comparison and evidence |
|---|---|
| H1 | Paired C−B macro-F₁ on identical W3 April test rows, with its point estimate and 95% interval. |
| H2 | Check whether the estimated difference is positive in each eligible chronological test window. Report each effect and interval, plus the grouped-random diagnostic. |
| RQ3 | Estimate each cue family's contribution conditional on the remaining features. Compare full C with four leave-one-family-out variants and relate the differences to feature frequencies and paired errors. |
| H4 | Test D_ctx−C_ctx on identical complete-case rows. Report C_ctx−B_ctx, coverage, and same-row teaser controls. |

D1 delivers audited data, an exclusion ledger, and immutable split manifests. D2 delivers A/B/C across eligible temporal and grouped-random splits, four family ablations, main-window DistilBERT, matched context models, and Jeff-Qwen3.5 zero-shot, few-shot, and LoRA. D3 delivers paired uncertainty, drift, calibration, error and compute analysis, the report, and the presentation. Webis-16 is ready for descriptive EDA and eligible for external scoring after compatibility and overlap checks. Recency, add-one cue families, A+cue, lead length, and YouTube are supplementary checks as described in v5.

Document the cue sources, development data consulted, rule-file hash, and both April exposures in the Phase 2 report. Freeze the final model selection, audit decisions, and analysis settings using development data before scoring the full suite. Keep the two April pilots in the experiment history.

## Ownership and progress

| Workstream | Accountable | Support or reviewer |
|---|---|---|
| Data and protocol | Adam | Igor reviews. Hubert supports loader and split migration. |
| Classical NLP and cues | Hubert | Adam reviews exact cues, System A, and family ablations. |
| Neural NLP and hybrid | Igor | Mateusz reviews MiniLM, B/C, DistilBERT, context, and Jeff. |
| Evaluation and analysis | Mateusz | Hubert reviews analysis and supplies ablation runs. Adam supports EDA. |

Each checkbox covers v5 acceptance. Completed pilot evidence is listed above. Mark a task complete when its remaining outputs meet the criteria below and are merged.

- [x] **Task 1** — Scope pilot and final settings, documentation, and provenance (Hubert, Adam review).
- [x] **Task 2** — Extend the existing ledger and splits to audited v5 data and manifests (Adam, Igor review). Built (C2) and verified (V1); see [audit.md](audit.md#v1-verification-29-november-2026).
- [x] **Task 3** — Deliver the Phase 2 EDA notebook and refresh its final split/context summaries (Mateusz, Adam support). Executed `notebooks/eda.ipynb` on audited v5 Webis-17 and Webis-16, exporting `results/eda/eda_summary.json` and figures.
- [x] **Task 4** — Verify Appendix A and share the current System A training path (Hubert, Adam review). Cues verified; A/B/C share `scripts/train_validation.py` and frozen test scoring (`scripts/evaluate_test.py`).
- [x] **Task 5** — Validate reuse of the completed MiniLM cache against the final inputs (Igor, Mateusz review). `scripts/cache_embeddings.py --check` verified all 18,682 rows and 6 v5 manifests.
- [x] **Task 6** — Reuse the existing B/C trainer on audited manifests with frozen scoring (Igor, Mateusz review). Validation models frozen with SHA-256 checks, hardware/peak RSS, and System C cue weights.
- [x] **Task 7** — Reuse the merged runner for Phase 2 evidence and verify the reported pilot (Mateusz, Igor review). `scripts/evaluate_test.py --split temporal_main` produced `results/test/abc_temporal_main_test.json` and passed `--verify` exact reload check.
- [ ] **Task 8** — Run the full A/B/C suite, DistilBERT, and matched context (Igor, Mateusz review).
- [ ] **Task 9** — Deliver ablations, paired uncertainty, drift, calibration, and errors (Mateusz, Hubert review).
- [ ] **Task 10** — Deliver required Jeff runs, external diagnostics, independent reproduction, and final package (Igor leads final delivery, Adam owns external data and reproduction, Mateusz reviews Jeff).

The Phase 2 path uses the merged pilot and Tasks 3 and 7 with Adam's data inputs. For the full project, Task 1 isolates final configuration and outputs. Start cue checks and training-path changes in Tasks 4 and 6 during Adam's audit work. Once Task 2 freezes the manifests, validate the cache and training paths on those inputs before Task 8. Start Task 9 after the primary A/B/C runs and add context interpretation after the context runs. Check Jeff on training data early, then freeze its settings before test scoring. Do the final independent reproduction once the documented artifacts are ready.

## Shared data and evaluation protocol

### Webis-17 and overlap audit

1. Use the public `clickbait17-train-170630.zip` archive and validate matching unique IDs before joining instances and truth. The 18,979-post challenge test is restricted and excluded. Preserve teaser case in model inputs and use UTC timestamps.
2. The recorded exact-cleaning stages are 19,538 raw, 54 empty teasers, 411 repeated teasers, 391 repeated normalized titles, and 18,682 retained (4,448 positive). Retain each excluded ID, stage, reason, and representative. For v5 use timestamp then post ID as the deterministic order. Treat normalized title as a conservative article proxy and report any changes to eligible row counts. [Ledger](../results/audit/exclusion_ledger.csv) · [Audit summary](../results/audit/audit_summary.json) · [Pilot ledger](../results/poc/main/exclusion_ledger.csv)
3. For every partition boundary and external comparison check IDs and case/whitespace-normalized teaser, title, and available body hashes. Also check teasers with web addresses removed across corpora. Use character five-gram Jaccard similarity on teasers, titles, and bodies for approximate matches. Require corroboration from an available stable article ID, exact body match, or substantial shared body text to treat a near match as the same article. Similar coverage of the same event is insufficient.
4. Adam reviews December–January candidates with Igor and records the candidate retrieval method, thresholds, evidence for corroboration, treatment of uncertain pairs, and handling of repeats within a partition. Freeze the policy and review sample before screening later months. Log uncertain pairs. Exclude confirmed repeats across chronological boundaries from the later partition, retaining the earliest occurrence. Exclude confirmed external overlaps from the external corpus with the Webis-17 training rows fixed.
5. Save audit counts per boundary, rule and data checksums, and manifests containing IDs, assignments, and opaque group keys. Keep raw data and large caches in documented shared or local storage.

### Splits

| Manifest | Train | Validation | Test | Exact-filtered pilot sizes |
|---|---|---|---|---|
| W1 · `temporal_w1_dec_jan_feb` | Dec 2016 | Jan 2017 | Feb 2017 | 3,832 / 3,848 / 3,504 |
| W2 · `temporal_w2_decjan_feb_mar` | Dec–Jan | Feb 2017 | Mar 2017 | 7,680 / 3,504 / 3,918 |
| W3 · `temporal_main` | Dec–Feb | Mar 2017 | Apr 2017 | 11,184 / 3,918 / 3,580 |

Use calendar months in UTC. Apply the 1,000-row test minimum after the audit. Drop ineligible windows with their size and reason and report the effect on planned comparisons.

For grouped-random diagnostics use the exact-cleaned pool, seeds 42, 43, and 44, the normalized title with a namespaced ID fallback, and merged groups for confirmed duplicate links. Split whole groups stratified by majority official label with ties assigned to class 0. Target the final W3 train/validation/test proportions and report achieved row and group counts and class balance. Save enough group information to reproduce the bootstrap. Keep the old 70/15/15 manifests with their original results.

### Training, metrics, and evidence

- **A** uses word 1–2 and character 3–5 TF–IDF with sublinear term frequency and minimum document frequency 2. **B** uses the pinned, unit-normalized 384-dimensional MiniLM cache. **C** concatenates exactly B's vectors with Appendix A's twelve cues, standardized using training statistics.
- For all logistic-regression models use balanced L2, `lbfgs`, seed 42, and at most 1,000 iterations. Fit vocabulary, IDF, scalers, and classifiers on training only. Select `C` from `[0.01, 0.1, 1, 10, 100]` on that window's validation macro-F₁, with the smallest value on ties. Refit on training only. Predict positive when `predict_proba` for clickbait exceeds 0.5. Record nonconvergence and apply any solver changes uniformly before scoring.
- Report macro-F₁ and paired C−B. For each temporal window use 2,000 paired group-bootstrap draws, seed 42, and a 95% percentile interval. Sample confirmed article or duplicate groups and singleton posts as units. Compare the mean grouped-random C−B with W3 and report across-seed spread separately from temporal variation.
- Report per-class precision, recall and F₁, predicted-positive rate, confusion matrices, average precision with test prevalence, Brier score, and reliability plots with ten equal-width bins and counts. Fit any supplementary recalibration on unweighted validation rows and report it separately.
- Freeze inputs and selected models before test scoring. Save aligned IDs, predictions and scores, all validation candidates, model and input hashes, commands, seeds, package and model revisions, and hardware. Measure feature extraction, encoding, model training and inference separately and name the scope of peak memory. The pilot peak host RSS is for the shared process.

## Task 1 — Configuration and protocol records

**Hubert implements. Adam reviews.** **Done.** The locked scaffold and fixed LR grid work. The YAML now carries only v5 paths and settings, the 70/15/15 random proportions and pilot status are gone, and the pilot verifier was removed with the pilot code.

- Put final data, manifests, caches, and result paths behind explicit configuration and keep pilot runs reproducible using their recorded inputs and source. Reuse the current configuration loader, run outputs, and hash checks. When different paths or settings are needed, pass them through the entry points and store them in the run record. Use fresh run IDs so pilot outputs and historical models remain available.
- Document the stage and data, cue, and protocol versions used by each command. Align README, data and split documentation as changes land. Repair root-level references to `docs/PLAN.md` and the `course-rules/` paths.

**Done when** the locked configuration smoke check passes and a reviewer can identify exactly which configuration and artifacts a pilot or final command reads.

## Task 2 — Reconcile, audit, and freeze manifests

**Adam implements. Igor reviews. Hubert supports the loader and splitter.** **Built; verification (V1) pending.** `audit_clean.py` produces the cleaned rows and the ledger in one pass and keeps paragraphs and annotator fields. `splits.py` builds audited temporal and grouped-random manifests with majority-label stratification. The remaining bullets describe what the build covers.

- Extend the loader and pilot audit so the v5 processed table retains article paragraphs and annotator fields. Reuse the raw join, validation, cleaning keys, and pilot ledger rules. Share the exact filtering logic between v5 processed rows and the ledger, including deterministic tie-breaking. [Dataset loader](../src/clickbait/dataset.py) · [Audit cleaning](../src/clickbait/audit_clean.py)
- Add the audited duplicate groups and boundary exclusions to [the split generator](../src/clickbait/splits.py). Reuse manifest I/O. Generate distinct audited outputs, compute grouped-random proportions from final W3, and report achieved sizes and overlap counts. Expose audit and eligibility outcomes to the suite and EDA.
- Stage Webis-16 for the descriptive check in Task 3 and use the same applicable overlap checks for any external scoring in Task 10.

**Done when** a repeat build from the same raw inputs and frozen policy produces the same ledger, group assignments, and manifest hashes, and every boundary reports the required checks and exclusions.

## Task 3 — EDA and data readiness

**Mateusz implements. Adam supplies data and reviews counts.** Reuse the pilot figures, ledger, and partition summary for `notebooks/eda.ipynb` and an exported summary. Show the label and whitespace-token length distributions, duplicate stages, and leakage counts for every checked split boundary. Compare Webis-16 label share, teaser length, and duplicates or state the precise local obstacle.

For the final refresh, include audited sizes and class balance by month and partition, title and lead coverage, and monthly word frequencies on a fixed December vocabulary and cue frequencies. Use the final manifest version in the notebook and captions. Add locked notebook dependencies if needed.

**Done when** someone can execute the notebook from documented inputs and verify the counts, audit status, and comparison. Complete the pilot notebook for Phase 2 and refresh it as the final audit lands.

## Task 4 — Appendix A cues, fixed grid, and System A

**Hubert implements. Adam reviews.** The checkpoint already has [the twelve-cue extractor](../src/clickbait/cues.py), [exact lexicons](../resources/linguistic_cues.json), System A, and fixed-grid tests. Verify the four families, column order, Unicode and token boundaries, numbered promises, punctuation, and anchor rules against v5 Appendix A. Record rule sources and hashes. Reuse these features wherever conformance holds.

A, B and C now share `scripts/train_validation.py`, which fits on training rows and scores validation only. Add test scoring on explicitly frozen artifacts (Task 7) and reuse the same fitting in the full suite. Reuse the vectorizer for A_ctx and the same grid selector for context models and ablations. [Fixed-grid selector](../src/clickbait/tuning.py)

**Done when** Appendix A's rule order and edge cases agree with the implemented features and all A paths use the same train-only transforms, grid, and frozen evaluation procedure.

## Task 5 — Reuse the MiniLM cache

**Igor implements. Mateusz reviews.** The [cache loader](../src/clickbait/embeddings.py) already selects vectors by ID and verifies the text and archive hashes. First test audited subsets against the shared cache. Reuse vectors when IDs, text, and model settings match. Encode missing or changed inputs and record any new measurement separately. Preserve the original cache metadata.

Use Appendix C's pinned revision, batch size 32, 256 wordpieces, and normalized float32 vectors. Context and lead encodings use distinct caches for their retained text.

**Done when** every required teaser has a finite compatible 384-dimensional vector in manifest order and B and C load identical embedding coordinates.

## Task 6 — Train and freeze B/C under the audited protocol

**Igor implements. Mateusz reviews.** Reuse [the B/C trainer](../src/clickbait/models/neural.py), its training-fitted cue scaler, and the existing probability and metric functions. Pass audited partitions and compatible cache inputs into the same fitting path as the suite. Split validation/checkpoint selection from test scoring. Keep the historical frozen B/C evaluator usable with its recorded source and inputs.

**Done when** B/C save models, scaler and feature order, candidate histories, and aligned validation predictions, and frozen scoring checks the model and input hashes and ID order. Refit for the audited manifests even when the teaser vectors can be reused.

## Task 7 — Reproduce the Phase 2 A/B/C PoC

**Mateusz runs and assembles evidence. Igor verifies protocol and outputs. Hubert owns submission.** The pilot runner was removed in the cleanup (restorable from `9af3073`). Build the frozen test-scoring and verification step on `scripts/train_validation.py` and the audited W3 manifest, and compare with the [pilot metrics](../results/poc/main/summary.json), which keep their pilot population. Use a fresh run and record its own input hashes and measured cost.

**Done when** a README-only run yields a verifiable real-data A/B/C result with the split, population, macro-F₁, C−B, and measured cost, and the reported outputs match that run. Collect the Phase 2 EDA and rebuttal separately through the milestone checklist.

## Task 8 — Full primary suite, DistilBERT, and matched context

**Igor implements. Mateusz reviews. Adam checks context coverage. Hubert supports relation features.** After the audited inputs are frozen, reuse the shared training, evaluation, and export functions in a suite runner. Generalize the W3-specific pilot audit path to consume the recorded eligible manifests. Keep training-only functions independent of the test labels and share A/B/C scoring, candidate histories, and measurement records.

- **Primary suite, 10–16 December.** Run A/B/C on each eligible temporal window and all three grouped-random manifests. Export aligned predictions and measured costs. Report temporal effects individually and random-seed spread separately. Report at least three runs with spread or justify the deterministic exception.
- **Main-window DistilBERT, 10–16 December.** Use the same W3 IDs and teaser input and the model and tokenizer revision pinned in Appendix C. Fine-tune the encoder with a binary classification head using AdamW, 0.01 weight decay, and cross-entropy weighted by training class counts. Use seed 42, batch size 16, and 128 wordpieces including special tokens. Train three epochs at each constant learning rate, 2e-5 and 5e-5. Select by March macro-F₁, then earlier epoch and lower learning rate. Predict the highest-scoring class on April and log truncation and compute.
- **Matched context, 24–30 December.** Within each eligible temporal partition, select rows with usable teaser, title, and lead. Take the first 96 whitespace-delimited words from ordered nonempty paragraphs. Serialize `Teaser`, `Title`, and `Lead` and count the pinned MiniLM tokenizer's wordpieces including special tokens. If over 256, trim whole words from the lead first, then title, then teaser. Keep at least one word per field and exclude rows whose minimum still exceeds the budget.
- Fit A_ctx with TF–IDF, B_ctx with frozen MiniLM, C_ctx with the twelve retained-teaser cues, and D_ctx with three additional relations on the same retained fields. Use Appendix B's content-word overlap, fraction of teaser entities missing from the lead (PERSON, ORG, GPE, LOC, PRODUCT), and rescaled MiniLM cosine similarity. Pin the stop list and spaCy model, apply the defined empty-set rules, and scale scalar features on training rows. Fit and tune teaser-only controls on the same complete-case train and validation IDs using the retained teaser. Report coverage, class balance, and clipping counts with C_ctx−B_ctx and D_ctx−C_ctx.

**Done when** the primary and DistilBERT predictions and metrics are frozen, the context variants share the retained fields, and the teaser controls use the same retained teaser on those rows. All run records include reproducible settings and measured costs. Deliver primary outputs to Task 9 before the context runs.

## Task 9 — Ablations, uncertainty, drift, calibration, and errors

**Mateusz leads analysis. Hubert implements the family ablations and reviews analysis. Adam reviews ablations.** Begin with frozen primary predictions in the 17–23 December slot. Keep the same partitions, grid, and fit rules when retraining C with each three-cue family removed. Report the effect conditional on the remaining features. Use the paired group bootstrap and calibration settings above. Relate monthly results to class balance, lengths, fixed-vocabulary word frequencies, and cue frequencies. Discuss co-occurring changes in training size and composition.

Report counts and error rates for 3–2 and 4–1/5–0 binary-vote agreement strata. Categorize at least 20 misclassified posts across B errors corrected by C, errors introduced by C, and shared errors. Include A's predictions where useful to compare with the lexical baseline. Interpret coefficient signs conditional on fitted features and regularization. Add matched context contrasts and errors when Task 8's context outputs arrive.

If resources permit, run the equal-size, class-matched December versus February recency diagnostic with seed 42 and common March/April evaluation, add each cue family to B on W3, compare A with the same standardized cues added, or check lead-length sensitivity.

**Done when** the eligible runs provide estimates and interpretation for H1, H2, RQ3, and H4, with any ineligible windows and null or mixed results documented. Figures and tables identify the data and partition, and the analysis records procedures, uncertainty, error counts, and measured cost.

## Task 10 — Jeff, external scoring, reproduction, and final delivery

**Igor owns Jeff and final delivery. Mateusz reviews Jeff. Adam owns Webis-16 and independent reproduction, with Igor verifying. Hubert owns Phase 2 report integration.**

- **Jeff is required.** Run zero-shot, few-shot, and LoRA on the same W3 teasers and test IDs as A/B/C. Check checkpoint, hardware, and runtime compatibility on training examples early. Pin a shared base and runtime, class descriptions and option order, prompts, demonstration count and seeded selection, LoRA settings, score extraction, and handling of ties, abstentions, and failed predictions. Use balanced training examples for demonstrations and train the adapter on training IDs. Select its checkpoint by validation macro-F₁. Assign the class with the higher native answer score. If evaluating further chronological windows, use demonstrations and a separately trained adapter from each window's training data. Report metrics and measured costs for all variants on each evaluated split.
- **Webis-16.** Use Zenodo record 3251557 and `corpus-webis-clickbait-16.zip` version 1, recorded as retrieved 28 November 2026 in v5. Record the checksum and CC BY 4.0 attribution. Join the tweet text and `majority.csv` by ID and check released labels, text compatibility, and overlap. Use frozen main-window A/B/C after external exclusions. If scoring is infeasible, report the descriptive comparison and reason.
- **Optional YouTube.** Use YTClickbait21K version 2 `Final_data.csv` and eligible English titles uploaded after April 2017. Apply the external audit, record the date filter and class balance, and interpret platform and annotation differences.
- **Reproduction and presentation.** Adam follows the README from a clean environment. Igor checks protocol hashes, matched IDs, and metrics. Document exact locked commands, data/cache provenance, model access, and measurement procedures. Use split-labelled scores and self-contained captions. Verify published sources and give the task, dataset, partition, and metric averaging for each SOTA score. Connect the literature to the PoC and explain the matched 384-coordinate comparison with Michaluk et al. Preserve the course template credit. Record actual contributions and hours, LLM use, and the data statement in every phase report.

**Done when** all three Jeff variants have reproducible W3 evidence, Webis-16 has a scored result or documented compatibility outcome, at least one result reproduces from the README, and the required reports, rebuttals, and presentation deliverables are complete.

## Calendar and course submissions

| Period | Accountable lead | Output |
|---|---|---|
| 4–18 November | Igor | Source and feedback audit, PoC and cue specification, mid-term presentation materials. |
| 19–25 November | Adam | Monthly EDA, pilot ledger and article checks, and individual meeting #8 Q&A. |
| 26 November–2 December | Hubert | Phase 2 package using the W3 A/B/C pilot. |
| 3–9 December | Adam | Verification of the audit policy and manifests (build done, V1). |
| 10–16 December | Igor | Temporal and grouped-random A/B/C runs and W3 DistilBERT. |
| 17–23 December | Mateusz | Family ablations, primary uncertainty, calibration, and errors. |
| 24–30 December | Igor | Matched context and all three Jeff variants. Adam owns the external evaluation check. |
| 31 December–6 January | Hubert | Independent reproduction and review. Adam runs the README workflow and Igor verifies. |
| 7–13 January 2027 | Igor | Final report, source and course merge request, presentation video, and Q&A. |

- [ ] **Phase 2, 2 December — Hubert.** Verify the full package in the Phase 2 checklist above, including the report's revised SOTA and rebuttals. Record any audit work deferred to the final protocol.
- [ ] **Phase 3, 13 January — Igor.** Verify the complete D1–D3 evidence, cross-method interpretation, named errors, uncertainty or justified exception, and rebuttals through meeting #13. Include the contribution table, LLM-use declaration, and data statement. Deliver the extended report, reproducible source and model access, and the final presentation in the milestone folder. [Project rules](<../course-rules/Project rules 2026-27.docx>) · [Assessment criteria](<../course-rules/Assessment criteria 2026-27.docx>)

Interpret findings within the five-month historical sample, with the two April pilots, incomplete publisher metadata, subjective labels, and unknown pretraining exposure. Context findings cover available leads and matched rows. The project scope is teaser classification and the separately defined lead comparison.
