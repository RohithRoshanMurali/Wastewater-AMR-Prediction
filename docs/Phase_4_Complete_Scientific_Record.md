# PHASE 4: MACHINE LEARNING AND PREDICTIVE TESTING

## Project
**Wastewater-AMR-Prediction**

### Project title
**Machine Learning Analysis of Wastewater Antimicrobial Resistance for Environmental Contamination Assessment**

### Phase status
**PHASE 4 COMPLETE AND FROZEN**

---

# 1. What Phase 4 was supposed to answer

Phase 3 established spatial structure, temporal variation, city-associated ARGs, gene-family differences, rare-common ARG relationships, rare-rare relationships, and unusual rare-ARG samples. Phase 4 tested whether this structure could be predicted.

> **Can information contained in the broader wastewater resistome predict sample-level rare ARG richness?**

The dataset has no validated contamination label, so no contamination classifier was invented. ARG abundance was not treated as a direct measurement of contamination or human-health risk. The goal was a **predictive test of rare-resistome structure**, not a contamination classifier.

# 2. Starting point

```text
447 wastewater samples
3,354 ARG features
447 × 3,354 = 1,499,238 possible cells
approximately 86.73% zeros
n = 447
p = 3,354
p > n
```

# 3. Prediction target

An ARG was rare at prevalence **≤5%**.

```text
2,335 rare ARGs
367 common ARGs
652 intermediate-prevalence ARGs
```

Target:

```text
sample-level rare ARG richness
=
number of rare ARGs detected in each sample
```

Target characteristics:

```text
447 samples
95 unique target values
Zero-richness samples: 2
Positive samples: 445
Median: 15
Mean: 28.0649
Maximum: 309
Skewness: 3.104846
Kurtosis: 12.509575
```

The target was strongly right-skewed and count-like.

# 4. Central leakage-control decision

The target is calculated from rare ARGs. Using those same rare ARGs as predictors would create a circular relationship.

Primary experiment:

```text
X = non-rare ARG features
y = rare ARG richness
```

Therefore the final statement is:

> **The broader non-rare wastewater resistome contains predictive information about sample-level rare ARG richness.**

Rare ARGs themselves were not the primary predictors.

# 5. Frozen feature representation

| Feature definition | Number of ARGs |
| --- | ---: |
| >5% prevalence | **1,019** |
| ≥10% prevalence | **764** |
| ≥20% prevalence | **564** |
| ≥50% prevalence | **367** |

Primary feature set:

```text
ARG_nonrare_5pct
1,019 ARG features
```

Persisted:

```text
outputs/phase_04/feature_sets/ARG_nonrare_5pct_features.csv
```

Verified column name:

```text
ARG
```

not `feature`.

# 6. Validation strategy

**4-fold Leave-One-City-Out validation**

| Held-out city | Samples |
| --- | ---: |
| Chennai | 109 |
| Delhi | 100 |
| Kolkata | 49 |
| Mumbai | 189 |
| **Total** | **447** |

Each model learned from three cities and predicted the fourth unseen city.

# 7. Frozen fold assignments

Persisted:

```text
outputs/phase_04/validation/fold_assignments.csv
```

The file contains:

```text
1,788 rows
447 unique samples
4 rows per sample
```

Each sample has three training assignments and one held-out test assignment.

Final audit verified:

```text
1,788 fold-assignment rows
447 unique samples
4 assignments/sample
one test assignment/sample
```

# 8. Primary reporting convention

Because city sizes are unequal, primary reporting is:

> **Mean ± SD of the four held-out-city fold metrics**

```text
MAE mean ± SD
RMSE mean ± SD
R² mean ± SD
Spearman ρ mean ± SD
```

Pooled OOF performance is secondary descriptive analysis.

# 9. Baselines

### Mean baseline
```text
MAE = 27.1528 ± 7.0852
RMSE = 38.1932 ± 17.0823
R² = -0.6754 ± 0.7185
```

### Median baseline
```text
MAE = 25.0587 ± 14.1181
RMSE = 38.3790 ± 22.4578
R² = -0.4396 ± 0.5197
```

Spearman is undefined for constant predictions.

# 10. Ridge regression

```text
StandardScaler + Ridge
alpha = 1.0
1,019 non-rare ARG features
```

```text
MAE = 15.4379 ± 5.7811
RMSE = 22.3463 ± 6.9327
R² = 0.3268 ± 0.4020
Spearman ρ = 0.6545 ± 0.2036
```

| City | MAE | RMSE | R² | Spearman |
| --- | ---: | ---: | ---: | ---: |
| Chennai | 9.877 | 14.530 | -0.015 | .377 |
| Delhi | 21.041 | 27.804 | .738 | .868 |
| Kolkata | 19.772 | 28.552 | -.021 | .688 |
| Mumbai | 11.061 | 18.500 | .605 | .685 |

Ridge showed substantial predictive information in the non-rare ARG profile, but strong city heterogeneity.

# 11. Prevalence ablation

| Feature set | ARGs | MAE | RMSE | R² | Spearman |
| --- | ---: | ---: | ---: | ---: | ---: |
| >5% | **1,019** | **15.44** | **22.35** | **.327** | **.654** |
| ≥10% | 764 | 16.30 | 23.41 | .119 | .641 |
| ≥20% | 564 | 21.07 | 28.46 | -.454 | .527 |
| ≥50% | 367 | 31.16 | 42.00 | -2.170 | .454 |

As lower-prevalence non-rare ARGs were removed, performance deteriorated.

> **Lower-prevalence ARGs within the leakage-safe non-rare resistome contribute useful predictive information for rare ARG richness.**

This does not mean rare ARGs themselves were predictive.

# 12. Technical variables versus ARG information

Technical variables:

```text
total_reads
total_mapped_reads
mapping_fraction
```

Compared:

```text
Technical-only
ARG-only
ARG + technical
```

using Ridge and Random Forest.

# 13. Ridge technical comparison

| Predictor set | MAE | RMSE | R² | Spearman |
| --- | ---: | ---: | ---: | ---: |
| Technical-only | 18.11 | 28.28 | .070 | .610 |
| ARG-only | 15.44 | 22.35 | .327 | .654 |
| ARG + technical | **14.53** | **21.06** | **.405** | **.696** |

Technical variables explain some variation, but ARG information adds predictive value. Individual technical coefficients were not biologically interpreted because the variables are strongly related.

# 14. Random Forest

Configuration:

```text
RandomForestRegressor
n_estimators = 500
max_features = "sqrt"
min_samples_leaf = 1
random_state = 42
n_jobs = -1
```

ARG-only:

```text
MAE = 14.3686 ± 7.1452
RMSE = 23.1910 ± 12.2827
R² = 0.4576 ± 0.0375
Spearman ρ = 0.7172 ± 0.1138
```

# 15. Random Forest technical comparison

| Predictor set | MAE | RMSE | R² | Spearman |
| --- | ---: | ---: | ---: | ---: |
| Technical-only | 21.05 | 33.91 | -.353 | .606 |
| ARG-only | **14.37** | **23.19** | **.458** | .717 |
| ARG + technical | 14.53 | 23.27 | .450 | **.720** |

The ARG profile carried more predictive information than technical variables alone. Adding technical variables did not improve RF performance.

# 16. Random Forest complexity

| RF configuration | MAE | RMSE | R² | Spearman |
| --- | ---: | ---: | ---: | ---: |
| Leaf = 5 | 14.63 | 23.76 | .425 | **.727** |
| Leaf = 2 | 14.52 | 23.43 | .442 | .724 |
| Leaf = 1 | **14.37** | **23.19** | **.458** | .717 |

The flexible configuration had the best MAE, RMSE and R² and was frozen as the RF comparison model.

# 17. City-level Ridge versus RF

| City | Ridge R² | RF R² |
| --- | ---: | ---: |
| Chennai | -.015 | **.408** |
| Delhi | **.738** | .450 |
| Kolkata | -.021 | **.485** |
| Mumbai | **.605** | .488 |

Neither model dominated everywhere. Predictive structure was heterogeneous across cities.

# 18. HistGradientBoosting

Configuration:

```text
HistGradientBoostingRegressor
max_iter = 200
learning_rate = 0.05
max_leaf_nodes = 31
l2_regularization = 1.0
random_state = 42
```

Raw-target results:

```text
MAE = 13.1122 ± 5.6310
RMSE = 21.5693 ± 8.1187
R² = 0.4407 ± 0.2579
Spearman ρ = 0.7303 ± 0.1085
```

| City | MAE | RMSE | R² | Spearman |
| --- | ---: | ---: | ---: | ---: |
| Chennai | 8.111 | 13.938 | .066 | .618 |
| Delhi | 20.606 | 33.020 | .631 | .863 |
| Kolkata | 14.196 | 20.401 | .479 | .769 |
| Mumbai | 9.536 | 18.918 | .587 | .671 |

HGB became the strongest overall candidate.

# 19. Formal model-family comparison

| Model | MAE | RMSE | R² | Spearman |
| --- | ---: | ---: | ---: | ---: |
| Mean baseline | 27.15 ± 7.09 | 38.19 ± 17.08 | -.675 ± .719 | NA |
| Median baseline | 25.06 ± 14.12 | 38.38 ± 22.46 | -.440 ± .520 | NA |
| Ridge | 15.44 ± 5.78 | 22.35 ± 6.93 | .327 ± .402 | .654 ± .204 |
| RF | 14.37 ± 7.15 | 23.19 ± 12.28 | **.458 ± .037** | .717 ± .114 |
| HGB raw | **13.11 ± 5.63** | **21.57 ± 8.12** | .441 ± .258 | **.730 ± .109** |

RF had the highest mean R². HGB had the lowest MAE and RMSE and highest Spearman, with the lowest MAE in every held-out city.

# 20. Raw HGB residual behaviour

The target was highly skewed:

```text
median = 15
mean = 28.06
maximum = 309
skewness = 3.10
```

| Target group | Mean true | Mean predicted | Mean error | MAE |
| --- | ---: | ---: | ---: | ---: |
| Q1 low | 4.48 | 10.23 | **+5.75** | 6.29 |
| Q2 | 11.04 | 15.25 | **+4.20** | 6.70 |
| Q3 | 21.83 | 24.56 | **+2.73** | 8.24 |
| Q4 high | 75.64 | 61.98 | **−13.66** | 27.53 |

Residual-target Spearman:

```text
ρ = -0.374
p < 0.001
```

The raw model overpredicted low-richness samples and underpredicted high-richness samples.

# 21. Feature selection

Feature selection was performed inside each training fold.

Ridge:

| Features | MAE | RMSE | R² | Spearman |
| ---: | ---: | ---: | ---: | ---: |
| 25 | 14.29 | 21.85 | .301 | .679 |
| 50 | 14.77 | 22.03 | .238 | .611 |
| 100 | 15.86 | 22.84 | .207 | .592 |
| 250 | 21.06 | 30.78 | -.359 | .538 |
| 500 | 20.01 | 31.06 | -.447 | .562 |
| 1,019 | 15.44 | 22.35 | **.327** | .654 |

No clear evidence supported aggressive feature reduction.

# 22. Suspicious HGB feature-selection result and correction

The first HGB feature-selection run produced:

```text
MAE ≈ 0.37
R² ≈ 0.998
Spearman ≈ 0.999
```

This was rejected as implausible.

The issue was traced to an implementation mismatch involving the repeated fold-assignment structure.

Corrected results:

| Top-k | MAE | RMSE | R² | Spearman |
| ---: | ---: | ---: | ---: | ---: |
| 25 | 14.24 | 22.94 | .308 | .660 |
| 50 | 14.21 | 22.65 | .273 | .647 |
| 100 | 13.50 | 21.62 | .397 | .679 |
| 250 | 13.55 | 22.20 | .381 | .693 |
| 500 | 13.23 | 22.06 | .403 | .724 |
| Full 1,019 | **13.11** | **21.57** | **.441** | **.730** |

Full HGB remained preferable. This was an important quality-control success.

# 23. What feature selection taught us

> **Predictive information is distributed across a relatively broad portion of the non-rare resistome rather than being concentrated in a tiny handful of ARGs.**

# 24. Log1p target transformation

Tested:

```text
y_train_transformed = log1p(y_train)
prediction_original_scale = expm1(prediction)
clip prediction at zero
```

Everything else stayed fixed:

```text
same 1,019 features
same HGB architecture
same four cities
same frozen folds
same random seed
```

# 25. Raw HGB versus HGB-log1p

Raw HGB:

```text
MAE = 13.1122 ± 5.6310
RMSE = 21.5693 ± 8.1187
R² = 0.4407 ± 0.2579
Spearman = 0.7303 ± 0.1085
```

HGB + log1p:

```text
MAE = 11.9485 ± 5.6009
RMSE = 20.1976 ± 8.9631
R² = 0.5642 ± 0.0768
Spearman = 0.7571 ± 0.1153
```

Improvements:

```text
MAE: approximately 8.9% lower
RMSE: approximately 6.4% lower
R²: 0.441 → 0.564
Spearman: 0.730 → 0.757
R² SD: 0.258 → 0.077
```

The transformed model was better and much more consistent across cities.

# 26. Final HGB-log1p city performance

| Held-out city | n | MAE | RMSE | R² | Spearman |
| --- | ---: | ---: | ---: | ---: | ---: |
| Chennai | 109 | 6.30 | 10.07 | .513 | .634 |
| Delhi | 100 | 18.12 | 31.86 | .657 | .900 |
| Kolkata | 49 | 15.15 | 20.17 | .490 | .793 |
| Mumbai | 189 | 8.22 | 18.69 | .597 | .702 |

All four held-out cities had positive R².

# 27. Final log1p bias analysis

Overall:

```text
Mean error = -2.7624
Median error = +1.2464
MAE = 10.7283
RMSE = 21.0739
```

City mean errors:

```text
Chennai = -1.32
Delhi   = -5.09
Kolkata = -9.15
Mumbai  = -0.71
```

| Target group | Mean true | Mean predicted | Mean error | MAE |
| --- | ---: | ---: | ---: | ---: |
| Q1 low | 4.48 | 8.80 | +4.32 | 4.57 |
| Q2 | 11.04 | 12.20 | +1.16 | 4.24 |
| Q3 | 21.83 | 22.04 | +0.22 | 7.32 |
| Q4 high | 75.64 | 58.81 | **−16.83** | 26.94 |

The model still underpredicts the highest-richness samples.

# 28. Final model selection

**HGB + log1p** is the primary model because it provides the lowest MAE and RMSE, highest Spearman, strong R², positive R² in all four cities, lower R² variability, and better handling of the skewed target.

Raw HGB remains a sensitivity/comparator model. RF remains an important nonlinear comparison. Ridge remains the linear baseline.

# 29. Frozen final model specification

```text
HistGradientBoostingRegressor
+
log1p target transformation

max_iter = 200
learning_rate = 0.05
max_leaf_nodes = 31
l2_regularization = 1.0
random_state = 42

Target = sample-level rare ARG richness
Predictors = 1,019 non-rare ARG features
Feature set = ARG_nonrare_5pct
Validation = 4-fold Leave-One-City-Out
Cities = Chennai, Delhi, Kolkata, Mumbai
Primary reporting = mean ± SD across held-out cities
Prediction transformation = expm1
Minimum prediction = 0
```

Persisted specification:

```text
outputs/phase_04/final/phase_04_primary_model_specification.json
```

# 30. Final frozen performance

```text
HGB-log1p

MAE       11.9485 ± 5.6009
RMSE      20.1976 ± 8.9631
R²         0.5642 ± 0.0768
Spearman   0.7571 ± 0.1153

447 samples
4 held-out cities
```

# 31. Pooled OOF performance

```text
MAE = 10.7283
RMSE = 21.0739
Mean prediction = 25.3025
Mean true target = 28.0649
```

Pooled metrics are secondary descriptive statistics.

# 32. Frozen OOF predictions

Persisted:

```text
outputs/phase_04/final/phase_04_frozen_hgb_log1p_oof_predictions.csv
```

Columns:

```text
sample_code
city_state
fold
y_true
y_pred
residual
absolute_error
```

Validation:

```text
447 rows
447 unique samples
```

Phase 5 can perform error analysis and interpretation without retraining Phase 4.

# 33. Observed versus predicted

```text
Observed range: 0 → 309
Predicted range: 2.99 → 143.53
Regression slope: 0.5897
Intercept: 8.7524
```

The slope below 1 reflects compression of extremes, especially high-richness samples.

Figure:

```text
outputs/phase_04/figures/phase_04_frozen_hgb_log1p_observed_vs_predicted.png
```

# 34. Residual diagnostics

```text
Mean residual = -2.7624
Median residual = +1.2464
MAE = 10.7283
RMSE = 21.0739
```

Major limitation:

> **High-richness samples are systematically underpredicted.**

Figure:

```text
outputs/phase_04/figures/phase_04_frozen_hgb_log1p_residual_diagnostics.png
```

# 35. Final city-level diagnostics

Persisted:

```text
outputs/phase_04/final/phase_04_frozen_hgb_log1p_city_performance.csv
```

| City | n | MAE | RMSE | R² | Spearman |
| --- | ---: | ---: | ---: | ---: | ---: |
| Chennai | 109 | 6.3018 | 10.0663 | .5128 | .6337 |
| Delhi | 100 | 18.1228 | 31.8633 | .6565 | .8998 |
| Kolkata | 49 | 15.1461 | 20.1731 | .4902 | .7928 |
| Mumbai | 189 | 8.2233 | 18.6876 | .5971 | .7022 |

Figure:

```text
outputs/phase_04/figures/phase_04_frozen_hgb_log1p_city_performance.png
```

# 36. SHAP interpretation

The goal was to determine which non-rare ARGs contribute most strongly to model predictions.

Persisted OOF SHAP analysis covered:

```text
447 samples
1,019 features
0 missing samples
0 missing SHAP values
SHAP reconstruction MAE = 0
maximum absolute reconstruction error = 0
```

Important caveat: the early persisted SHAP ranking was generated before the final log1p freeze and should not automatically be labelled frozen-model SHAP without verification.

# 37. Earlier raw-HGB top SHAP features

| Rank | ARG | Mean absolute SHAP |
| ---: | --- | ---: |
| 1 | **acrB** | 5.1196 |
| 2 | **mdtC** | 3.2367 |
| 3 | **msbA** | 3.0191 |
| 4 | **K. pneumoniae acrA** | 1.8110 |
| 5 | **PmrF** | 1.4896 |
| 6 | **oqxB** | 1.4327 |
| 7 | **MOX-13** | 1.0072 |
| 8 | **acrD** | .9673 |
| 9 | **adeK** | .8606 |
| 10 | **adeJ** | .7707 |

Treat these as earlier raw-HGB interpretation unless the final frozen-model SHAP artifact is explicitly verified.

# 38. SHAP mechanism composition

Top 50 predictive features were mapped to RGI/CARD-derived resistance mechanism annotations.

```text
50 / 50 annotated
0 unmatched
```

| Resistance mechanism | n | % |
| --- | ---: | ---: |
| Antibiotic efflux | **21** | **42%** |
| Antibiotic inactivation | **14** | **28%** |
| Target protection | 6 | 12% |
| Target replacement | 5 | 10% |
| Target alteration | 3 | 6% |
| Alteration + replacement | 1 | 2% |

Efflux + inactivation:

```text
35 / 50 = 70%
```

Safe interpretation:

> **Efflux-associated and antibiotic-inactivation ARGs were prominent among the highest-ranked predictive features.**

This is not a causal biological conclusion.

# 39. SHAP dependence analysis

Top features examined:

```text
acrB
mdtC
msbA
K. pneumoniae acrA
oqxB
```

Approximate abundance-SHAP Spearman:

```text
acrB = 0.028
mdtC = 0.030
msbA = 0.021
K. pneumoniae acrA = 0.032
oqxB = 0.089
```

Relationships were not simply monotonic. No biological thresholds or causal effects were inferred.

# 40. Fold-wise SHAP stability

Particularly stable features:

**acrB**
```text
mean rank = 3.25
worst rank = 7
top-10 in 4/4 folds
top-50 in 4/4
```

**mdtC**
```text
mean rank = 4.25
worst rank = 6
top-10 in 4/4 folds
top-50 in 4/4
```

Other repeatedly important features included `msbA` and `oqxB`. `K. pneumoniae acrA` was less stable.

# 41. SHAP overlap across held-out cities

```text
Top 5: 0 common features
Top 10: 2 common
Top 20: 5 common
Top 50: 9 common
```

> **The predictive signal is reproducible at the broader level, but the exact ARGs contributing most strongly vary by city.**

# 42. Final model interpretation

> **SHAP analysis indicated that predictive information was distributed across multiple ARGs rather than being attributable to a single feature. acrB and mdtC showed particularly strong cross-city stability, ranking within the top 10 features in all four city-held-out validation folds, while msbA and oqxB were also repeatedly highly ranked. However, the limited overlap among fold-specific top-ranked features indicated substantial city-dependent heterogeneity in feature importance.**

> **The highest-ranked predictive ARGs were predominantly associated with antibiotic efflux and antibiotic inactivation mechanisms.**

These are model-interpretation findings, not causal biological findings.

# 43. Final model-performance figures

```text
outputs/phase_04/figures/

phase_04_final_performance_mae.png
phase_04_final_performance_rmse.png
phase_04_final_performance_r2.png
phase_04_final_performance_spearman_rho.png
phase_04_final_model_performance_combined.png
```

Generated from the persisted final model-comparison table.

# 44. Final statistical summary

```text
outputs/phase_04/final/phase_04_final_statistical_summary.csv
outputs/phase_04/final/phase_04_final_model_performance.csv
outputs/phase_04/final/phase_04_final_model_performance_formatted.csv
```

# 45. Phase 4 artifact structure

```text
outputs/phase_04/
├── validation/
│   └── fold_assignments.csv
├── feature_sets/
│   └── ARG_nonrare_5pct_features.csv
├── tables/
│   └── target_rare_arg_richness.csv
├── predictions/
│   ├── ridge_ARG_nonrare_5pct_predictions.csv
│   ├── rf_complexity_predictions.csv
│   ├── histgradientboosting_ARG_nonrare_5pct_predictions.csv
│   ├── hgb_log1p_ARG_nonrare_5pct_predictions.csv
│   └── ...
├── metrics/
│   ├── baseline_fold_metrics.csv
│   ├── ridge_ARG_nonrare_5pct_fold_metrics.csv
│   ├── rf_complexity_fold_metrics.csv
│   ├── histgradientboosting_ARG_nonrare_5pct_fold_metrics.csv
│   ├── hgb_log1p_ARG_nonrare_5pct_fold_metrics.csv
│   ├── hgb_feature_selection_fold_metrics.csv
│   └── ...
├── interpretation/
│   └── shap/
├── final/
│   ├── phase_04_frozen_hgb_log1p_oof_predictions.csv
│   ├── phase_04_final_model_performance.csv
│   ├── phase_04_final_statistical_summary.csv
│   ├── phase_04_primary_model_specification.json
│   ├── phase_04_model_selection_record.csv
│   └── phase_04_frozen_hgb_log1p_city_performance.csv
└── figures/
    ├── phase_04_final_model_performance_combined.png
    ├── phase_04_frozen_hgb_log1p_observed_vs_predicted.png
    ├── phase_04_frozen_hgb_log1p_residual_diagnostics.png
    └── phase_04_frozen_hgb_log1p_city_performance.png
```

Exact SHAP filenames should be retrieved from the persisted directory rather than guessed in Phase 5.

# 46. Reproducibility rules

- Never depend on notebook memory.
- Create → save to Google Drive → next notebook loads the file.
- Google Drive is the persistent source of truth.
- Preserve sample IDs and validate 447 unique sample IDs.
- Never silently regenerate frozen fold assignments.
- Use random seed 42 for stochastic procedures.
- Reload and validate important persisted outputs.
- Do not use `globals()` to recover missing state.
- Do not guess variables or schemas. Inspect actual persisted artifacts.

Repository:

```text
/content/drive/MyDrive/My_Projects/Repositories/Wastewater-AMR-Prediction
```

# 47. Important debugging lessons

1. **Fold-assignment expectation:** the audit initially expected 447 rows, but the intended four-record-per-sample design produces 1,788 rows. The audit was corrected and passed.
2. **Suspicious HGB feature-selection result:** the initial near-perfect result was rejected, diagnosed and corrected.
3. **SHAP feature column mismatch:** the feature-set file used `ARG`, not `feature`.
4. **Incorrect ARG matrix path:** the actual persisted Phase 2 matrix was `data/processed/arg_feature_matrix_log.parquet`, not a guessed path.
5. **Pooled versus fold-level metrics:** primary = mean ± SD across held-out cities; secondary = pooled OOF.

# 48. What Phase 4 definitively established

1. The broader non-rare wastewater resistome contains predictive information about rare ARG richness.
2. The result is not explained simply by sequencing/mapping variables.
3. Lower-prevalence non-rare ARGs contribute useful predictive information.
4. Predictive information is distributed across many ARG features.
5. Nonlinear models outperform the simple linear baseline overall.
6. HGB with a log1p target transformation provides the strongest overall predictive performance.
7. The final model generalizes to all four held-out cities with positive R².
8. The model remains imperfect at extreme richness and underpredicts high-richness samples.
9. Top predictive ARGs are biologically diverse, with efflux and inactivation prominent.
10. Exact feature importance is city-dependent.

# 49. What Phase 4 did NOT establish

Phase 4 does not establish:

- causality
- contamination
- human-health risk
- biological mechanism
- universal ARG predictors
- universal model performance
- clinical AMR prediction
- rare ARG causation

> **The model predicts rare ARG richness from non-rare ARGs. It does not show that rare ARGs themselves drive the prediction.**

# 50. Final scientific interpretation

> **The broader wastewater resistome contains reproducible predictive information about sample-level rare ARG richness. Using 1,019 leakage-safe non-rare ARG features and four-fold Leave-One-City-Out validation, HistGradientBoosting with a log1p-transformed target achieved a mean MAE of 11.95, RMSE of 20.20, R² of 0.564, and Spearman ρ of 0.757 across the four held-out cities. Predictive performance was substantially better than naive baselines and remained positive in every held-out city. Prevalence ablation indicated that lower-prevalence ARGs within the non-rare resistome contribute useful information, while training-fold feature selection showed that predictive information is distributed across a relatively broad feature set. SHAP analysis further indicated that multiple ARGs contributed to predictions, with antibiotic efflux and antibiotic inactivation mechanisms predominating among highly ranked features. However, feature importance varied between cities, and the final model retained a tendency to underpredict the highest-richness samples. These results support predictive association between the broader wastewater resistome and rare ARG richness, but do not establish biological causality, contamination events, or human-health risk.**

# 51. Scientific story from Phase 3 → Phase 4

```text
SPARSE WASTEWATER RESISTOME
          ↓
RARE ARG COMPONENT
          ↓
RARE ARGs SHOW STRUCTURE
          ↓
BROADER NON-RARE RESISTOME
          ↓
PREDICTIVE INFORMATION
          ↓
HGB + log1p
          ↓
R² ≈ 0.56
Spearman ≈ 0.76
          ↓
REPRODUCIBLE ACROSS 4 HELD-OUT CITIES
```

Phase 3 established that rare ARGs were not simply random low-prevalence noise. Phase 4 tested whether the broader resistome could predict that rare-ARG structure and found evidence supporting predictive association under strict city-held-out validation.

# 52. Phase 4 final frozen record

| Item | Frozen value |
| --- | --- |
| Dataset | 447 samples, 3,354 ARGs |
| Target | Rare ARG richness |
| Rare definition | ARG prevalence ≤5% |
| Primary predictors | 1,019 non-rare ARGs |
| Validation | 4-fold Leave-One-City-Out |
| Cities | Chennai, Delhi, Kolkata, Mumbai |
| Primary model | HistGradientBoostingRegressor + log1p |
| MAE | **11.9485 ± 5.6009** |
| RMSE | **20.1976 ± 8.9631** |
| R² | **0.5642 ± 0.0768** |
| Spearman ρ | **0.7571 ± 0.1153** |
| Limitations | High-richness underprediction; city-dependent feature importance; four-city Indian dataset; association, not causation; no direct contamination label; no direct health-risk inference |
| Status | **PHASE 4 COMPLETE** |

Final closure audit:

```text
Critical artifacts checked: 13
Missing: 0
447 OOF predictions
447 unique samples
1,788 fold-assignment records
447 unique samples
4 records/sample
Frozen model specification readable
Final performance validated
Final statistical summary validated
City-level performance validated
STATUS: PHASE 4 COMPLETE
```

# 53. One-sentence Phase 4 takeaway

> **Using 1,019 non-rare ARG features, a leakage-safe four-city Leave-One-City-Out framework showed that the broader wastewater resistome can predict sample-level rare ARG richness, with frozen HGB-log1p achieving MAE 11.95 ± 5.60, RMSE 20.20 ± 8.96, R² 0.564 ± 0.077, and Spearman ρ 0.757 ± 0.115, while SHAP revealed distributed and city-dependent predictive contributions dominated by efflux and antibiotic-inactivation mechanisms.**

That is the complete Phase 4 scientific record.

**Phase 5 should start from the persisted artifacts, not from notebook variables or by rerunning Phase 4.**
