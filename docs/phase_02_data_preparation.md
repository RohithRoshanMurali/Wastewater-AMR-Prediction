# Phase 2: Data Preparation

## Phase Status

**Status:** Step 1 Complete  
**Phase:** 2, Data Preparation  
**Primary notebook:** `notebooks/phase_02_data_preparation/01_feature_matrix_creation.ipynb`

---

## 1. Objective

The objective of Phase 2 is to transform the processed wastewater antimicrobial resistance data into a reproducible machine-learning-ready representation while preserving the biological structure of the original dataset.

Phase 2 begins with feature construction and validation before metadata integration, exploratory analysis, or machine learning.

The primary task completed in Step 1 was the construction and evaluation of the wastewater sample × antimicrobial resistance gene feature matrix.

---

## 2. Input Datasets

### 2.1 Sample metadata

**File:** `meta.tsv`

Purpose:

- Sample identification
- Sampling location
- Sampling month
- Sampling year
- Month label

Observed structure:

- 447 rows
- 5 columns
- 447 unique samples
- 0 duplicate sample identifiers

Primary identifier:

`sample_code`

---

### 2.2 ARG detection dataset

**File:** `rgi_bowtie.tsv`

Purpose:

Primary biological feature dataset containing antimicrobial resistance gene detections for the wastewater samples.

Observed structure:

- 198,927 rows
- 27 columns
- 447 unique samples
- 3,354 unique ARG features
- 0 missing `fileName` values
- 0 missing `ARO Term` values

Important fields examined:

- `ARO Term`
- `Drug Class`
- `Resistance Mechanism`
- `All Mapped Reads`
- `Average Percent Coverage`
- `fileName`

Primary sample identifier:

`fileName`

Primary ARG identifier:

`ARO Term`

---

### 2.3 Sequencing and read information

**File:** `bacterial_read_df.tsv`

Purpose:

Sample-level sequencing and read information used to evaluate sequencing-depth differences between samples.

Observed structure:

- 447 rows
- 7 columns
- 447 unique samples

Relevant variables:

- `fileName`
- `total_reads`
- `bacterial_reads`
- `total_mapped_reads`
- `eukaryota_reads`
- `archea_reads`
- `viral_reads`

---

## 3. Identifier Matching

The sample identifier relationship was explicitly verified before constructing the feature matrix.

The relationship examined was:

`meta.tsv: sample_code`

against:

`rgi_bowtie.tsv: fileName`

Results:

- Metadata samples: 447
- ARG dataset samples: 447
- Metadata samples missing from ARG dataset: 0
- ARG dataset samples missing from metadata: 0

The identifiers therefore matched exactly.

The same check was performed for the sequencing/read dataset:

- Metadata samples: 447
- ARG samples: 447
- Read-QC samples: 447
- Metadata samples missing from read-QC: 0
- Read-QC samples missing from metadata: 0

No identifier reconciliation or renaming was required.

---

## 4. ARG Measurement Selection

The `rgi_bowtie.tsv` dataset contains multiple biological and quantitative fields.

The main quantitative fields examined were:

- `All Mapped Reads`
- `Average Percent Coverage`

`All Mapped Reads` was selected as the primary ARG signal for feature construction.

This represents the mapped-read measurement associated with each ARG detection.

`Average Percent Coverage` was not selected as the primary feature value because it represents reference-gene coverage rather than the same type of abundance signal as mapped-read counts.

The original mapped-read values were retained in the raw feature matrix.

---

## 5. Sample-ARG Duplicate Check

Before reshaping the data, duplicate combinations of:

`fileName + ARO Term`

were investigated.

Results:

- Rows involved in duplicate sample-ARG combinations: 0
- Sample-ARG combinations containing multiple records: 0

Therefore, no aggregation operation was required.

No summation, averaging, or maximum operation was applied during the long-to-wide transformation.

---

## 6. Long-to-Wide Transformation

The ARG dataset was originally stored in long format.

Conceptually:

| Sample | ARG | All Mapped Reads |
|---|---|---:|
| OSD65 | ARG_A | value |
| OSD65 | ARG_B | value |
| OSD65 | ARG_C | value |

The data were transformed into a sample × ARG feature matrix.

Rows represent wastewater samples.

Columns represent ARG features.

The resulting raw feature matrix contained:

**447 samples × 3,354 ARG features**

The transformation used:

- Row identifier: `fileName`
- Column identifier: `ARO Term`
- Feature value: `All Mapped Reads`

ARGs not detected in a sample were represented as zero.

---

## 7. Raw Feature Matrix Validation

The resulting matrix contained:

- 447 rows
- 3,354 columns
- 1,499,238 total cells
- 198,927 non-zero cells
- 1,300,311 zero cells
- 0 missing values

The number of non-zero matrix cells exactly matched the number of original ARG detection records:

**198,927**

This was expected because no duplicate sample-ARG combinations were present.

The zero fraction was:

**86.73%**

The non-zero fraction was:

**13.27%**

The matrix is therefore highly sparse.

---

## 8. ARGs Detected Per Sample

The number of ARG features detected in each wastewater sample was evaluated.

Results:

- Minimum: 87 ARGs
- 25th percentile: 353.5 ARGs
- Median: 425 ARGs
- Mean: 445.03 ARGs
- 75th percentile: 514 ARGs
- 95th percentile: 686.4 ARGs
- Maximum: 955 ARGs

This demonstrates substantial variation in the number of detected ARGs between wastewater samples.

This variation was not interpreted as purely biological because sequencing depth also differs between samples.

---

## 9. ARG Feature Prevalence

Feature prevalence was calculated as the number of wastewater samples in which each ARG was detected.

Results:

- Total ARG features: 3,354
- Mean samples containing an ARG: 59.31
- Median samples containing an ARG: 7
- Minimum: 1 sample
- Maximum: 447 samples

Specific prevalence results:

- 583 ARGs were detected in only 1 sample.
- 1,547 ARGs were detected in 5 or fewer samples.
- 367 ARGs were detected in at least 50% of samples.

The prevalence distribution is highly uneven.

Rare ARGs were not removed during Step 1.

Feature filtering is deferred until the machine-learning objective has been scientifically defined.

---

## 10. Raw ARG Read Distribution

The distribution of non-zero `All Mapped Reads` values was examined.

Results:

- Number of non-zero observations: 198,927
- Minimum: 1
- Median: 6
- Mean: 51.68
- 95th percentile: 231
- 99th percentile: 784
- Maximum: 11,565

The mean was substantially higher than the median.

Mean / median:

**8.61**

This indicates strong right skew in the raw mapped-read measurements.

---

## 11. Sequencing Depth Assessment

Sample-level sequencing information was examined using `bacterial_read_df.tsv`.

### Total reads

- Mean: 16.21 million
- Median: 15.55 million
- Minimum: 2.75 million
- Maximum: 34.64 million

### Total mapped reads

- Mean: 7.48 million
- Median: 7.16 million
- Minimum: 1.07 million
- Maximum: 18.56 million

The sequencing depth therefore varies substantially between samples.

---

## 12. Relationship Between Sequencing Depth and ARG Signal

The relationship between sample-level sequencing quantities and ARG detection was examined using Spearman correlation.

Results:

| Variables | Spearman correlation |
|---|---:|
| `total_reads` vs `total_mapped_reads` | 0.839 |
| `total_reads` vs `total_ARG_mapped_reads` | 0.579 |
| `total_mapped_reads` vs `total_ARG_mapped_reads` | 0.805 |
| `total_reads` vs `ARGs_detected` | 0.396 |
| `total_mapped_reads` vs `ARGs_detected` | 0.612 |
| `total_ARG_mapped_reads` vs `ARGs_detected` | 0.815 |

The correlation between `total_mapped_reads` and `total_ARG_mapped_reads` was strong:

**Spearman ρ = 0.805**

This indicates that raw ARG mapped-read counts are associated with differences in sequencing depth.

Therefore, raw ARG counts alone were not selected as the primary cross-sample analytical representation.

---

## 13. Sequencing-Depth Normalization

The primary ARG signal remained:

`All Mapped Reads`

The sample-level sequencing-depth variable selected for normalization was:

`total_reads`

The normalized feature value was defined as:

`ARG RPM = (All Mapped Reads / total_reads) × 1,000,000`

This produces an ARG read-per-million representation relative to total sequencing reads.

The raw matrix was retained separately.

`total_mapped_reads` was not selected as the primary denominator because using it would express ARG detections relative to mapped reads rather than total sequencing effort.

The normalization choice is an analytical decision for this project. It is not claimed to reproduce the normalization method used by the original study unless explicitly documented by the source.

---

## 14. RPM Feature Matrix

The resulting RPM matrix contained:

- 447 samples
- 3,354 ARG features
- 198,927 non-zero observations

Non-zero RPM distribution:

- Minimum: 0.0289
- Median: 0.4245
- Mean: 3.1688
- 95th percentile: 14.44
- 99th percentile: 47.87
- Maximum: 838.09

Normalization changed the scale but did not remove the strong right skew.

Mean / median:

**7.46**

---

## 15. Log Transformation

A `log1p` transformation was evaluated on the RPM matrix.

Transformation:

`log1p(RPM)`

This transformation preserves zero values:

`log1p(0) = 0`

and compresses large positive values without requiring an arbitrary pseudocount.

The resulting matrix contained:

- 447 samples
- 3,354 ARG features
- 0 missing values
- 198,927 non-zero observations

Non-zero log-RPM distribution:

- Minimum: 0.0285
- Median: 0.3538
- Mean: 0.7365
- 95th percentile: 2.7368
- 99th percentile: 3.8891
- Maximum: 6.7323

---

## 16. Transformation Comparison

The three feature representations were compared.

| Representation | Mean | Median | Mean / Median | Maximum |
|---|---:|---:|---:|---:|
| Raw mapped reads | 51.68 | 6.00 | 8.61 | 11,565 |
| RPM | 3.17 | 0.425 | 7.46 | 838.09 |
| log1p(RPM) | 0.736 | 0.354 | 2.08 | 6.73 |

The mean-to-median ratio decreased from:

**8.61 → 7.46 → 2.08**

The log transformation therefore substantially reduced the influence of extreme values.

---

## 17. Selected Feature Representation

For the current Phase 2 workflow, the primary analytical feature matrix is:

`log1p(RPM)`

where:

`RPM = (All Mapped Reads / total_reads) × 1,000,000`

The three representations are conceptually retained:

1. Raw mapped-read matrix
2. RPM matrix
3. log1p(RPM) matrix

The log-RPM matrix is the current primary analytical representation.

---

## 18. Feature Filtering Decision

No ARG features were removed during Step 1.

The complete 3,354-feature matrix is retained as the biological master feature set.

Prevalence analysis showed the consequences of possible filtering thresholds:

| Minimum samples | ARGs retained | Percentage retained |
|---:|---:|---:|
| 1 | 3,354 | 100.0% |
| 2 | 2,771 | 82.62% |
| 5 | 1,957 | 58.35% |
| 10 | 1,448 | 43.17% |
| 20 | 1,077 | 32.11% |
| 50 | 721 | 21.50% |
| 100 | 549 | 16.37% |

At a 5% prevalence threshold, corresponding to 23 of 447 samples:

- 1,019 ARGs would remain
- 30.38% of the original features would be retained

Because the final machine-learning objective has not yet been defined, applying an arbitrary prevalence threshold at this stage was considered inappropriate.

Rare-feature filtering is therefore deferred.

If feature filtering is later required for a specific machine-learning task, the threshold will be justified separately and applied without allowing test-set information to influence the preprocessing decision.

---

## 19. Target Variable

No contamination target was created.

The dataset does not provide a predefined contaminated/uncontaminated label.

The absence of such a label was identified during Phase 1.

Therefore:

- No contamination classification target was invented.
- No binary contamination label was assigned.
- No supervised learning target was created during Phase 2.

The eventual machine-learning objective will be defined after further examination of the processed feature matrix and available metadata.

---

## 20. Current Phase 2 Data Objects

The main analytical objects created during Step 1 are:

`arg_matrix_raw`

Raw ARG mapped-read matrix.

`arg_matrix_rpm`

Sequencing-depth-normalized ARG RPM matrix.

`arg_matrix_log`

Log-transformed RPM matrix.

The current primary analytical representation is:

`arg_matrix_log`

---

## 21. Step 1 Limitations

Several limitations remain relevant:

1. The dataset is highly sparse, with 86.73% zero entries.
2. ARG prevalence is highly uneven.
3. Sequencing depth varies substantially between samples.
4. Raw ARG mapped reads are strongly right-skewed.
5. The selected RPM normalization is an analytical project decision rather than an assertion about the original authors' normalization procedure.
6. No contamination label exists in the primary dataset.
7. Rare-feature filtering has not yet been performed.
8. The final machine-learning target has not yet been defined.

These limitations will be considered in later phases.

---

## 22. Phase 2 Step 1 Summary

The processed ARG detection table was successfully transformed from long format into a validated sample × ARG feature matrix.

The transformation produced:

**447 samples × 3,354 ARG features**

The resulting matrix contained no missing values and preserved all 198,927 original ARG detection records.

Sequencing-depth variation was demonstrated and was associated with ARG mapped-read totals.

The ARG signal was therefore normalized using total sequencing reads and expressed as reads per million.

The normalized matrix remained strongly right-skewed, so `log1p(RPM)` was evaluated and substantially reduced the influence of extreme values.

The resulting `447 × 3,354` log-RPM matrix is the current primary analytical feature representation.

No rare ARG features were removed, and no contamination target was invented.

---

## 23. Phase Status

### Phase 2: Data Preparation

**Step 1: Feature Matrix Creation — COMPLETE**

Completed:

- [x] Load primary datasets
- [x] Inspect identifiers
- [x] Verify sample matching
- [x] Inspect ARG quantitative fields
- [x] Investigate sample-ARG duplicates
- [x] Construct raw feature matrix
- [x] Validate matrix dimensions
- [x] Validate missing values
- [x] Quantify sparsity
- [x] Assess ARG prevalence
- [x] Assess sequencing depth
- [x] Evaluate sequencing-depth relationship
- [x] Normalize ARG signal
- [x] Evaluate log transformation
- [x] Compare feature representations
- [x] Decide feature-filtering strategy
- [x] Document analytical decisions

### Next

**Step 2: Metadata Merge**

Planned notebook:

`notebooks/phase_02_data_preparation/02_metadata_merge.ipynb`

The next step will attach sample metadata to the validated biological feature matrix without changing the biological feature values.
