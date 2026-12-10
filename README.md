# UNSW-NB15-Capstone
Network intrusion detection using machine learning — SDAIA Academy Advanced Machine Learning Capstone Project.
# Network Intrusion Detection Using Machine Learning — UNSW-NB15

This model supports security analysts in identifying malicious network flows and making cost-aware alert decisions.

**Program:** SDAIA Academy — Advanced Machine Learning  
**Course:** Advanced Machine Learning   
**Dataset option:** D — Public Dataset

## 1. Framing

- **Decision:** Security analysts decide whether to investigate a completed network flow based on its predicted attack probability. No fixed analyst capacity was assumed; alert coverage is reported.
- **Target, unit, moment:** `label` (0 = Normal, 1 = Attack); one row represents one network flow; prediction occurs at flow completion.
- **Population:** All 2,540,047 completed flows are eligible. No rows were intentionally excluded.
- **Costs:** $5 per reviewed alert (true or false positive), $100 per missed attack, and zero per true negative. These are illustrative assumptions, not measured operational costs.
- **Columns left out, and why:** Twenty columns were excluded, leaving 28 predictors.

| Excluded columns | Reason |
|---|---|
| attack_cat | Confirmed direct target leakage |
| srcip, dstip | Host memorization and unnecessary identifiers |
| sport, dsport | Mixed protocol-specific representations |
| stime, ltime | Potential temporal shortcuts; ltime retained as split metadata |
| stcpb, dtcpb | Potential capture-specific shortcuts |
| is_ftp_login, ct_ftp_cmd, ct_flw_http_mthd | Data quality and uncertain availability |
| ct_state_ttl | Unverified aggregation scope |
| ct_srv_src, ct_srv_dst, ct_dst_ltm, ct_src_ltm, ct_src_dport_ltm, ct_dst_sport_ltm, ct_dst_src_ltm | Unverified causal availability |

Dataset source: [UNSW-NB15](https://research.unsw.edu.au/projects/unsw-nb15-dataset).

## 2.Baseline

| **Baseline** | **Ranking score (AP)** | **Decision score (cost per 1,000 flows)** |
|---|---:|---:|
| No Action | 0.288396 | $28,839.64 |
| Decision Stump | 0.932316 | $1,546.67 |

Both ranking and decision scores are measured on the same model-selection validation window containing 138,750 network flows.

The No Action baseline generates no alerts. The Decision Stump learns a single numerical feature split from training data and uses a fixed probability threshold of 0.5.

The Decision Stump achieves an estimated cost reduction of 94.64% compared with the No Action baseline, under the assumed decision costs.

## 3. Pipeline and validation

- **Preparation:** Numerical median imputation, standard scaling, categorical most-frequent imputation and one-hot encoding are implemented inside pipelines. The stump uses numerical imputation only. Preprocessing is fitted on training data.
- **Leakage test:** A contingency table confirmed that attack_cat missingness perfectly revealed the training target. A controlled stump comparison quantified score inflation.
- **Validation scheme:** Chronological splitting simulates learning from past traffic and predicting future traffic. Three expanding-window folds were used within training data.
- **Test block:** Flows completed on or after 18 February 2015 at 09:00 UTC. Reserved for final evaluation after model and threshold selection. Evaluation date: [insert actual execution date].

| Split | Flows | Percentage |
|---|---:|---:|
| Training | 1,578,347 | 62.14% |
| Validation | 521,427 | 20.53% |
| Test | 440,273 | 17.33% |

Training ends at 05:00 UTC on 18 February 2015; validation covers 05:00–09:00 UTC.

| Validation window | Records | Purpose |
|---|---:|---|
| 05:00–06:00 | 138,750 | Model selection |
| 06:00–07:00 | 113,673 | Probability calibration |
| 07:00–09:00 | 269,004 | Threshold selection and error analysis |

## 4. Leakage audit

| Leak | How it was found | Score before (AP) | Score after (AP) |
|---|---|---:|---:|
| attack_cat | Missingness perfectly revealed the training target | 1.000000 | 0.896717 |

All 1,462,570 normal training flows had missing attack categories, while all 115,777 malicious training flows had populated attack categories. Removing this feature reduced AP by 10.33 percentage points using the same stump configuration. Other exclusions are precautionary, not confirmed leaks.

## 5. Models

| Model | Mean AP over folds | Spread (SD) |
|---|---:|---:|
| No Action | 0.1871 | 0.0569 |
| Decision Stump | 0.8424 | 0.0883 |
| Regularised Logistic Regression | 0.9587 | 0.0377 |
| Gradient-boosted trees (XGBoost) | 0.9913 | 0.0113 |

XGBoost achieved the highest mean AP and lowest spread across three chronological folds. Logistic Regression uses L2 regularization; XGBoost uses 300 boosting rounds and maximum tree depth six.

## 6. Metrics and threshold

### Precision-recall curve

![Precision-recall curve](figures/precision_recall.png)

### Calibration plot

![Calibration plot](figures/calibration.png)

Isotonic regression calibrates model probabilities. Thresholds minimize the validation cost:

**Total cost = 5 × (TP + FP) + 100 × FN**

| Model | Threshold | Alert coverage | Cost per 1,000 flows |
|---|---:|---:|---:|
| Decision Stump | 0.8368 | 23.17% | $1,181.99 |
| Logistic Regression | 0.1523 | 22.67% | $1,224.15 |
| XGBoost | 0.1500 | 22.56% | $1,128.83 |

### Selected model: Logistic Regression

| Held-out test metric | Result |
|---|---:|
| Average Precision | 0.9809 |
| ROC-AUC | 0.9966 |
| Accuracy | 97.94% |
| Precision | 91.06% |
| Recall | 99.60% |
| F1-score | 0.9514 |
| Brier score | 0.0131 |
| Alert coverage | 22.09% |
| False positives | 8,698 |
| False negatives | 353 |
| Cost per 1,000 flows | $1,184.59 |
| Estimated cost reduction against no action | 94.13% |

Cost reduction is based on illustrative assumptions, not verified financial savings.

## 7. Errors by slice

Attack-category slices were evaluated on the threshold-selection validation window.

| Slice | n | Attack rate | Recall | False alarms | Ranking inside slice |
|---|---:|---:|---:|---|---|
| Generic | 39,822 | 100% | 99.97% | N/A | N/A |
| Exploits | 6,598 | 100% | 97.61% | N/A | N/A |
| Fuzzers | 3,507 | 100% | 99.52% | N/A | N/A |

These slices contain only attacks; false-alarm rates and meaningful binary ranking comparisons cannot be estimated within them.

**Worst slice:** Exploits, with 158 missed attacks and 97.61% recall during 07:00–09:00 UTC on 18 February 2015. Mean calibrated attack probability was 0.7823.

**Change tested:** Reduced the threshold from 0.1523 to 0.0762. This is a decision-policy change, not the feature or data change specified in the README template; trainer confirmation is needed.

**Effect on every slice:**

| Slice | Missed before | Missed after | Recall before | Recall after |
|---|---:|---:|---:|---:|
| Generic | 12 | 12 | 99.97% | 99.97% |
| Exploits | 158 | 158 | 97.61% | 97.61% |
| Fuzzers | 17 | 17 | 99.52% | 99.52% |

No slice improved or declined in recall. Overall false positives increased from 5,231 to 5,254, false negatives remained 244, and cost increased from $1,224.15 to $1,224.57 per 1,000 flows. The original threshold was retained.

## 8. Comparison

XGBoost was compared against Logistic Regression on matched test rows using a paired five-minute time-block bootstrap with 500 repetitions.

| Measure | Result |
|---|---:|
| Validation AP difference | 0.009818 |
| Test AP difference | 0.017490 |
| 95% confidence interval | [0.010963, 0.026711] |
| Predefined minimum worthwhile effect | 0.010000 |

The adoption protocol requires both validation AP gain and the lower confidence bound on test gain to meet the minimum worthwhile effect. The test criterion passed, but the validation criterion narrowly failed.

**Verdict: Keep Logistic Regression under the predefined adoption protocol.** XGBoost achieved higher test AP and lower estimated cost, making it a promising candidate for further independent evaluation.

## 9. Who is harmed, and limits

- **A missed case harms:** Organizations and network users because malicious activity may remain undetected.
- **A false alarm harms:** Analysts through unnecessary investigations, increased workload and alert fatigue.
- **This validation does not show:** Equivalent performance on modern production networks, unseen environments or future attack types.

UNSW-NB15 is a historical controlled benchmark. Chronological splitting and block bootstrapping only partially address temporal dependence. Aggregate dataset exploration occurred before splitting. The test block was not used for model fitting or threshold optimization. Only three attack-category slices were evaluated. Costs are illustrative. The system supports human analysts rather than automatically blocking traffic.

## 10. Reproduce

```bash
git clone [PUBLIC_REPOSITORY_URL]
cd UNSW-NB15-Capstone
python -m pip install -r requirements-lock.txt
```

Open `UNSW_NB15_Capstone_Final.ipynb` in Google Colab or a compatible Jupyter environment. Configure the accessible dataset source in Cell 1 and run all cells sequentially. The notebook currently uses Colab paths; other environments may require path adjustments.

The fixed seed is defined in Cell 2:

```python
SEED = 42
np.random.seed(SEED)
```

**Environment:** Package versions are recorded in `requirements-lock.txt`. Important dependencies include Python, NumPy, pandas, scikit-learn, XGBoost, Matplotlib and gdown. Exact key versions will be added after the current run.

Results are stored in `results/`. Required plots will be stored in `figures/` and execution evidence in `logs/`. Raw datasets are not included in the repository.

Clean-clone reproducibility and reviewer access to the dataset must be verified before submission.
