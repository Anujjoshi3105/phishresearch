# TabTune vs CIC-Trap4Phish (HTML) — Research Notes

This folder contains a **reproducible benchmark** of tabular foundation models (**TabPFNv26, TabICLv2, OrionMSP, Mitra, TabDPT**) on **HTML static features** aligned with the **CIC-Trap4Phish** setting, compared to **paper-reported** Random Forest, XGBoost, and Decision Tree baselines and to **same-split sklearn replications**.

**Primary reference:** Fatemeh Nejati et al., *CIC-Trap4Phish: A Unified Multi-Format Dataset for Phishing and Quishing Attachment Detection* ([arXiv:2602.09015](https://arxiv.org/abs/2602.09015)) — local copy: `Dataset.pdf`.

---

## Is this aligned with the paper?

**Mostly, with one important methodological point to disclose.**

| Aspect | Alignment |
|--------|-----------|
| **Dataset & task** | Yes — same broad family (CIC-Trap4Phish HTML static features), binary phishing vs benign. |
| **Paper baseline numbers** | Yes as *citation* — RF / XGB / DT metrics encoded from the paper (Table XI–style macro metrics for HTML; notebook comments note EF=40, SF=13). |
| **Feature protocol** | **Two explicit modes** in the notebook: (1) **`full`** — all cleaned numeric features (~38) for TabTune; (2) **`paper_top13`** — TabTune restricted to the same **13 columns** as the RF+SHAP consensus list (`TOP_FEATURES`), i.e. same *feature count* as Table XI (SF=13). The **exact13 column names** in the paper may still differ from our data-driven ranking; say so in the manuscript. |
| **Classical baselines on your split** | The notebook adds **Random Forest, XGBoost, Decision Tree** (and RF on top-13) trained on the **same stratified train/test split** as TabTune so you can compare **38f vs 13f** without relying only on cited numbers from a different experimental run. |
| **Train/test protocol** | The notebook uses a **stratified ~70/30** split (`TEST_SIZE=0.30`, `RANDOM_STATE=42`), **5-fold CV on the training portion** for TabTune stability, then a **single held-out test** for reported metrics. If the paper uses a different ratio, repeated splits, or full CV for reporting, **match or cite the difference** for reviewer-proof claims. |

**Claims:** Saying you beat the paper’s RF **on the same task and metric family** is reasonable. Saying **“identical experimental setup to Table XI”** requires either **`paper_top13` for TabTune** plus clear wording on feature *identity*, or comparing against **your** sklearn replications on the same split (which the notebook now supports).

---

## What is in this directory

| File | Purpose |
|------|---------|
| `notebookb40ead848c (2).ipynb` | End-to-end: cleaning, EDA, RF+SHAP ranking, **optional `TABTUNE_FEATURE_MODE`**, TabTune benchmark, **same-split sklearn rows**, leaderboard, figures |
| `leaderboard_vs_paper.csv` | Full table: TabTune runs + **replication** RF/XGB/DT + cited paper rows |
| `01_tabtune_vs_paper.png` … `07_feature_importance.png` | Figures (under each run’s `OUT_DIR` when using timestamped outputs) |
| `Dataset.pdf` | Dataset paper |
| `tabtune_results/<timestamp>/` (local) or `/kaggle/working/tabtune_results/<timestamp>/` | Per-run artifacts: `run_manifest.json`, `results_detailed.json`, checkpoints, `preprocessing_bundle.pkl`, etc. |

**Environment (optional):**

- `TABTUNE_FEATURE_MODE=paper_top13` — TabTune uses only `TOP_FEATURES` (13 columns).
- `TABICL_CUDA_CONTEXT_LIMIT` — cap TabICLv2 inference context size on CUDA (default **1024**; lower further if OOM).
- `TABDPT_INFER_CV_FOLDS` — reduce TabDPT inference CV workload (default **1**; set `0` to skip CV for that step during debugging).
- `MITRA_FT_BATCH` / `TABDPT_FT_BATCH` — cap fine-tuning batch size for those models (default **8** in `merge_tuning_params`; global `finetune_params['batch_size']` is **16**).
- `TABTUNE_FT_MAX_TRAIN_ROWS` — if set to a positive integer, **Mitra** and **TabDPT** fine-tuning subsample the training fold to that many rows (stricter memory saver; disclose if you use it).
- **TabDPT / OrionMSP** now prioritize **CUDA** for both inference and fine-tuning to maximize speed.
- **PEFT (LoRA)** is used for TabDPT and OrionMSP: significantly faster than full fine-tuning with similar or better accuracy.
- **Optimized Params**: `support_size=1024` (larger context) and `n_ensembles=2` (faster inference) are now configured by default in the benchmark scripts.
- **CUDA OOM**: automatic retry on the next device (CPU) remains as a safety measure.

---

## Headline results (illustrative — re-run notebook for your machine)

From a completed GPU run, strong **TabTune** rows included **TabPFNv26 [FT-native]** and **TabICLv2 [FT-meta]** with accuracy/F1/ROC-AUC above the cited **~0.93 / 0.938** RF ballpark when using the **full** feature tensor; exact numbers depend on split, seeds, and hardware.

**Fine-tuning vs inference-only** for the same model family is a consistent theme in the notebook outputs.

---

## Strengths (for the paper narrative)

1. **TabPFNv26 [FT-native]** — strong on accuracy, F1, precision, ROC-AUC, and often competitive FPR among finished runs.
2. **TabICLv2 [FT-meta]** — very strong overall; often best recall / lowest FNR among TabTune rows.
3. **Evaluation depth** — confusion matrices, ROC + PR curves, FPR/FNR, CV summaries, optional Brier/log loss where computed.
4. **Clear story** — fine-tuning &gt; inference-only for the same family on this HTML feature table.
5. **Fairness tooling** — same-split **sklearn** baselines (38 features and top-13 RF) plus optional **TabTune on13 features** reduce the “apples vs oranges” gap vs Table XI.

---

## Limitations (and what to improve)

1. **Mitra [Inference]** — has exhibited collapse to one class; treat as broken until thresholding / API / preprocessing is verified — **not** a fair architectural baseline.
2. **TabDPT / Mitra [FT-meta]** — may fail (kernel / OOM) on some GPUs; fix environment or **exclude from comparative claims** unless runs complete.
3. **Feature identity** — top-13 here is **RF+SHAP on your CSV**, not necessarily the paper’s exact 13 features; disclose when matching SF=13 only by *count*.
4. **Uncertainty** — for stress-testing “beats 0.930”, add **repeated splits** or CIs on test metrics; train CV is not a substitute.
5. **Scope** — results are for **this** HTML feature table; other Trap4Phish modalities are separate claims.

---

## Reproducing

1. Open `notebookb40ead848c (2).ipynb` (paths support **Kaggle** and **local** CSV discovery).
2. Optional: `TABTUNE_FEATURE_MODE=paper_top13` for stricter SF=13 TabTune runs.
3. GPU memory: reduce batch size or skip heavy FT rows if needed.
4. Outputs land under the timestamped `OUT_DIR` printed in the setup cell.
5. **TabTune benchmark** is split into separate cells: run **init** (creates `RESULTS`, `chdir` to `OUT_DIR`), then each **experiment** cell in order (or skip models you do not need), then **finalize** (`save_run_artifacts`, restore cwd). This makes debugging a single model easier than one giant loop.

---

## Suggested wording (Contributions / Discussion)

- *We benchmark fine-tuned tabular foundation models on CIC-Trap4Phish–style HTML features under a stratified hold-out protocol with training-set cross-validation, and we compare against both literature baselines and same-split classical classifiers. Fine-tuning consistently improves over inference-only for the same model family on this task.*
- *Table XI in the source paper reports classical models with SF=13 selected features; we therefore report TabTune under a **full cleaned feature set** (~38) and optionally under a **13-feature** protocol aligned to our RF+SHAP shortlist, and we add **RF/XGB/DT replications** on the identical split to separate gains from feature count from gains from modeling approach.*
- *Strict identity with the paper’s exact feature-selection procedure would require replicating their selection on the same raw pipeline; we disclose any remaining gap.*

---

## Citation (dataset paper — verify in your BibTeX)

Nejati, F., et al. *CIC-Trap4Phish: A Unified Multi-Format Dataset for Phishing and Quishing Attachment Detection.* arXiv:2602.09015 (2026).
