# Phase 2: Data Preparation

## Project

Wastewater-AMR-Prediction

## Project Title

Machine Learning Analysis of Wastewater Antimicrobial Resistance for Environmental Contamination Assessment

## Phase

Phase 2: Data Preparation

## Status

Complete

## Objective

The objective of Phase 2 was to transform the processed antimicrobial resistance gene (ARG) data into a reproducible, sample-level dataset suitable for downstream exploratory analysis and machine learning.

The work focused on:

- constructing the sample × ARG feature matrix
- verifying sample identifiers
- defining the quantitative ARG feature representation
- examining sparsity and ARG prevalence
- accounting for differences in sequencing depth
- applying a log transformation
- merging sample metadata
- validating the resulting dataset
- exporting durable processed datasets to Google Drive

No contamination labels were created during this phase.

---

# 1. Input Datasets

The primary inputs were:

- `meta.tsv`
- `rgi_bowtie.tsv`

`meta.tsv` contains sample-level metadata.

Relevant metadata fields:

- `sample_code`
- `city_state`
- `month`
- `year`
- `month_label`

`rgi_bowtie.tsv` contains ARG detection records.

Relevant fields include:

- `ARO Term`
- `Drug Class`
- `Resistance Mechanism`
- `All Mapped Reads`
- `Average Percent Coverage`
- `fileName`

The project uses the processed ARG dataset rather than raw FASTQ files.

---

# 2. Sample Identifier Verification

Before transforming the ARG data, the sample identifiers in the two input datasets were compared.

The metadata identifier is:

```text
meta.tsv
sample_code
```

The ARG dataset identifier is:

```text
rgi_bowtie.tsv
fileName
```

The identifiers were verified before merging.

Results:

```text
Metadata samples: 447
ARG samples: 447

ARG samples missing from metadata: 0
Metadata samples missing from ARG data: 0

Identifiers match exactly: True
```

Therefore, all 447 ARG samples had corresponding metadata records.

The identifiers were matched explicitly rather than relying on row order.

---

# 3. Long-to-Wide ARG Transformation

The original ARG dataset was stored in long format.

Conceptually:

```text
Sample    ARG       Value
OSD65     ARG_A     value
OSD65     ARG_B     value
OSD65     ARG_C     value
...
```

For downstream machine learning, the ARG data were transformed into a sample × ARG matrix.

The resulting matrix contained:

```text
447 samples
3,354 ARG features
```

Therefore:

```text
447 × 3,354 = 1,499,238 sample-ARG cells
```

Each row represents a wastewater sample.

Each ARG column represents an ARG feature.

---

# 4. ARG Feature Definition

The quantitative feature value was based on:

```text
All Mapped Reads
```

This field represents the mapped sequencing signal assigned to the ARG.

`Average Percent Coverage` was not used as the primary abundance feature because coverage represents a different property from the number of mapped reads.

The project therefore used:

```text
All Mapped Reads
```

as the starting quantitative ARG measurement.

---

# 5. Sample-ARG Duplicate Assessment

Before constructing the feature matrix, sample-ARG combinations were examined to determine whether multiple records required aggregation.

No problematic duplicate sample-ARG combinations requiring an arbitrary sum, mean, or maximum rule were identified.

Therefore, no additional aggregation rule was imposed on the ARG measurements.

---

# 6. Initial Feature Matrix Validation

The resulting matrix contained:

```text
447 samples
3,354 ARG features
1,499,238 total cells
```

The number of non-zero observations was:

```text
198,927
```

This exactly matched the number of ARG records in the original long-format dataset.

Matrix sparsity:

```text
Zero cells: 1,300,311
Zero fraction: 86.73%

Non-zero cells: 198,927
Non-zero fraction: 13.27%
```

The high zero fraction reflects the sparse occurrence of ARGs across wastewater samples.

A zero was treated as a zero in the processed feature matrix. It was not interpreted as proof of absolute biological absence.

---

# 7. ARGs Detected Per Sample

The number of detected ARGs varied substantially between samples.

Results:

```text
Minimum: 87 ARGs/sample
Mean: 445.03 ARGs/sample
Median: 425 ARGs/sample
Maximum: 955 ARGs/sample
```

Additional percentiles:

```text
25%: 353.5
50%: 425
75%: 514
95%: 686.4
99%: 842.12
```

This indicates substantial variation in the number of detected ARGs between wastewater samples.

The variation was not interpreted directly as a contamination measure.

---

# 8. ARG Prevalence

ARG prevalence was calculated as the number of samples containing each ARG.

Across the 3,354 ARG features:

```text
Mean samples containing each ARG: 59.31
Median: 7
Maximum: 447
```

Important observations:

```text
ARGs detected in only 1 sample: 583
ARGs detected in ≤5 samples: 1,547
ARGs detected in ≥50% of samples: 367
```

The feature space therefore contains a large number of low-prevalence ARGs.

---

# 9. Prevalence Filtering Assessment

Several prevalence thresholds were examined to understand the effect of filtering rare ARGs.

| Minimum samples | ARGs retained | Features retained |
|---:|---:|---:|
| 1 | 3,354 | 100.00% |
| 2 | 2,771 | 82.62% |
| 5 | 1,957 | 58.35% |
| 10 | 1,448 | 43.17% |
| 20 | 1,077 | 32.11% |
| 50 | 721 | 21.50% |
| 100 | 549 | 16.37% |

A minimum prevalence of 5 samples would remove 1,397 of the 3,354 ARG features.

Therefore, prevalence filtering represents a substantial biological and modelling decision.

No permanent rare-ARG filter was applied during Phase 2.

The complete 3,354-feature matrix was retained as the reference representation.

---

# 10. Sequencing Depth Assessment

Sequencing and read-mapping statistics were examined because differences in sequencing depth can influence raw mapped-read counts.

Across the 447 samples:

## Total reads

```text
Minimum: 2,745,376
Median: 15,547,672
Maximum: 34,642,250
```

## Total mapped reads

```text
Minimum: 1,067,652
Median: 7,160,847
Maximum: 18,562,913
```

The mapping fraction was:

```text
Mean: 0.4603
Median: 0.4336
Minimum: 0.3083
Maximum: 0.8557
```

No missing or zero values were found in the examined sequencing-QC variables.

Metadata and read-QC sample identifiers matched completely:

```text
Metadata samples: 447
Read-QC samples: 447
Missing from either dataset: 0
```

---

# 11. Raw ARG Mapped-Read Distribution

The original non-zero ARG mapped-read observations were strongly right-skewed.

Results:

```text
Number of non-zero observations: 198,927

Minimum: 1
Median: 6
Mean: 51.68
Maximum: 11,565
```

The mean-to-median ratio was:

```text
8.61
```

Total mapped reads and total ARG mapped reads also showed a strong positive relationship:

```text
Correlation: 0.805
```

This supported accounting for sequencing depth when comparing ARG abundance between samples.

---

# 12. RPM Normalization

To account for differences in sequencing effort, ARG mapped reads were converted to reads per million (RPM).

The project representation was:

```text
RPM =
All Mapped Reads / Total Reads × 1,000,000
```

The non-zero RPM distribution remained right-skewed.

Results:

```text
Mean: 3.1688
Median: 0.4245
Maximum: 838.09
```

Mean-to-median ratio:

```text
7.46
```

RPM therefore addressed sequencing-depth differences but did not remove the strong skew in the abundance distribution.

---

# 13. Log Transformation

The RPM values were transformed using:

```text
log1p(RPM)
```

equivalent to:

```text
log(1 + RPM)
```

This transformation preserves zeros:

```text
RPM = 0
log1p(RPM) = 0
```

The resulting matrix retained:

```text
447 samples × 3,354 ARGs
```

No missing values were introduced.

The distribution became substantially less skewed.

Comparison:

| Representation | Mean | Median | Mean/Median | Maximum |
|---|---:|---:|---:|---:|
| Raw mapped reads | 51.68 | 6.00 | 8.61 | 11,565 |
| RPM | 3.17 | 0.425 | 7.46 | 838.09 |
| log1p(RPM) | 0.736 | 0.354 | 2.08 | 6.73 |

The log-transformed RPM representation was therefore retained as the reference analytical representation.

---

# 14. Final Biological Feature Matrix

The reference feature matrix is:

```text
X_reference
```

Dimensions:

```text
447 samples × 3,354 ARG features
```

Representation:

```text
All Mapped Reads
        ↓
RPM using total_reads
        ↓
log1p(RPM)
```

Final value range:

```text
Minimum: 0
Maximum: 6.7323
```

Quality:

```text
Missing values: 0
Non-numeric ARG columns: 0
Infinite values: 0
Negative values: 0
```

The complete ARG feature set was retained.

---

# 15. Metadata Merge

The validated ARG feature matrix was merged with the sample metadata.

The merge used:

```text
ARG identifier: fileName
Metadata identifier: sample_code
```

The merge was performed using an explicit one-to-one relationship.

Initial merged structure:

```text
447 × 3,360
```

This consisted of:

```text
5 metadata columns
1 temporary identifier column
3,354 ARG features
```

The redundant `fileName` column was subsequently removed.

The clean analytical structure contains:

```text
447 samples × 3,359 columns
```

consisting of:

```text
5 metadata fields
+
3,354 ARG features
```

---

# 16. Metadata Quality Checks

Final city distribution:

```text
Mumbai: 189
Chennai: 109
Delhi: 100
Kolkata: 49
```

Total:

```text
447
```

Month values ranged from:

```text
1 to 12
```

Year values:

```text
2022: 181
2023: 224
2024: 42
```

The existing `month_label` variable was checked against the month and year fields.

Results:

```text
Month labels matching month/year: True
Rows with mismatched labels: 0
```

No missing metadata values were found.

---

# 17. Final Dataset Quality Checks

The final merged dataset was checked for:

- sample duplication
- missing values
- non-numeric ARG features
- infinite values
- negative values
- matrix sparsity
- metadata consistency
- duplicate complete ARG profiles

Results:

```text
Rows: 447
Unique sample IDs: 447
Duplicate sample IDs: 0

Missing metadata values: 0
Missing ARG values: 0
Infinite ARG values: 0
Negative ARG values: 0
Non-numeric ARG features: 0

Duplicate complete ARG profiles: 0
```

The ARG matrix retained:

```text
1,499,238 total cells
1,300,311 zero cells
86.73% zero fraction
```

The ARG values were also compared before and after metadata merging.

Result:

```text
ARG feature values preserved: True
Maximum numerical difference: 0.0
```

Therefore, the metadata merge did not alter the biological feature values.

---

# 18. Reference Objects

Two aligned reference objects were created for downstream work.

## Biological feature matrix

```text
X_reference
```

Dimensions:

```text
447 × 3,354
```

Index:

```text
sample_code
```

## Metadata

```text
metadata_reference_aligned
```

Dimensions:

```text
447 × 4
```

Index:

```text
sample_code
```

The sample identifiers were aligned exactly:

```text
Sample identifiers aligned: True
```

The metadata index contains:

```text
city_state
month
year
month_label
```

with `sample_code` serving as the index.

---

# 19. Preprocessing Decisions

The final Phase 2 preprocessing decisions were:

| Component | Decision |
|---|---|
| Abundance measure | All Mapped Reads |
| Normalization | RPM using total_reads |
| Transformation | log1p(RPM) |
| Rare ARG filtering | None at this stage |
| Feature scaling | Deferred to model-specific pipelines |
| Reference representation | Complete 447 × 3,354 log1p(RPM) matrix |

The complete feature matrix was preserved because the dataset contains a large number of rare ARGs.

Feature scaling was not applied permanently because scaling requirements depend on the eventual modelling method.

When scaling is used during machine learning, it should be fitted using training data only and then applied to held-out data.

---

# 20. Exported Processed Data

The processed datasets were saved to Google Drive under:

```text
data/processed/
```

Existing intermediate representations:

```text
arg_feature_matrix_raw.parquet
arg_feature_matrix_rpm.parquet
arg_feature_matrix_log.parquet
```

New exported files:

```text
metadata.csv
wastewater_amr_processed.parquet
```

The final combined Parquet dataset contains:

```text
447 samples × 3,358 columns
```

The 3,358 columns consist of:

```text
4 metadata fields
+
3,354 ARG features
```

`sample_code` is stored as the index.

---

# 21. Export Validation

The exported files were read back from Google Drive after writing.

Metadata:

```text
Shape: 447 × 4
Index: sample_code
Missing values: 0
```

Combined processed dataset:

```text
Shape: 447 × 3,358
Index: sample_code
Missing values: 0
```

Sample alignment:

```text
True
```

ARG feature count:

```text
3,354
```

First sample identifiers:

```text
OSD65
OSD66
OSD102
OSD11
OSD12
```

The read-back validation confirmed that the exported files were successfully written and retained the intended structure.

---

# 22. Scientific Interpretation of Phase 2

The data preparation process established several important characteristics of the wastewater resistome dataset.

The feature space is high-dimensional:

```text
447 samples
3,354 ARG features
```

The matrix is highly sparse:

```text
86.73% zero cells
```

ARG prevalence is highly uneven:

```text
583 ARGs occur in only one sample
1,547 occur in five or fewer samples
```

Sequencing depth varies substantially between samples.

Raw ARG mapped-read counts are strongly associated with total mapped sequencing depth.

RPM normalization followed by log1p transformation provides the current reference representation.

These characteristics should be considered when designing the eventual machine learning experiments.

---

# 23. Rare ARG Research Direction

The large number of rare ARGs motivated a possible future research direction.

The current observation is:

```text
3,354 total ARGs
583 detected in only one sample
1,547 detected in ≤5 samples
```

A potential research question is:

> Does prevalence filtering improve modelling by removing noisy features, or does it remove useful information contained in rare ARGs?

A possible future study could compare:

```text
Full feature set
vs.
Prevalence-filtered feature sets
vs.
Rare-ARG-focused approaches
```

This is currently a research hypothesis, not a confirmed result.

Rare ARGs have therefore been retained in the reference dataset rather than removed prematurely.

---

# 24. Future Machine Learning Considerations

The dataset does not contain a predefined contaminated/uncontaminated target.

Therefore, no contamination classification target was created during Phase 2.

The eventual modelling task will be selected after further examination of the biological and metadata structure.

Possible future directions include:

- geographic prediction
- sampling-location prediction
- temporal prediction
- rare ARG occurrence prediction
- anomaly detection
- other scientifically defensible tasks supported by the available data

The eventual modelling strategy should be selected after the prediction problem has been defined.

Conventional machine learning and neural-network approaches should be compared based on their suitability for the research question and dataset size rather than model complexity alone.

The current dataset contains only 447 samples, so uncontrolled high-capacity neural models would carry a substantial overfitting risk.

If neural methods are used, regularization and leakage-safe validation will be important.

---

# 25. Validation and Data Leakage Considerations

The wastewater samples were collected repeatedly across sampling locations and time.

Therefore, random sample splitting may produce overly optimistic results if related samples from the same location or time period appear in both training and test sets.

Future modelling experiments should consider:

- sampling location
- city
- time
- repeated measurements

when designing validation strategies.

Any model-specific scaling, feature selection, dimensionality reduction, or other learned preprocessing should be fitted using training data only.

The independent Musi River dataset in Hyderabad remains reserved for later external validation.

It was not incorporated into the Phase 2 primary dataset.

---

# 26. Limitations

Phase 2 has several limitations.

First, the processed dataset represents detected ARG evidence rather than raw sequencing data. Raw FASTQ files were not incorporated into this workflow.

Second, the dataset does not provide a direct contamination label. Therefore, contamination classification is not currently a supported supervised-learning target.

Third, the feature matrix is highly sparse and contains many rare ARGs.

Fourth, sequencing depth varies between samples. RPM normalization was used to reduce this effect, but normalization does not eliminate every source of technical variation.

Fifth, the current analysis uses All Mapped Reads as the ARG quantitative measurement. Alternative representations may be investigated later if scientifically justified.

Sixth, the correct prevalence threshold for modelling remains unresolved. No permanent rare-ARG filter was therefore applied.

Seventh, the final machine learning target and validation strategy have not yet been selected.

---

# 27. Phase Summary

Phase 2 transformed the processed ARG detection data into a validated sample-level analytical dataset.

The final reference representation is:

```text
447 wastewater samples
×
3,354 ARG features
```

using:

```text
All Mapped Reads
        ↓
RPM normalization
        ↓
log1p transformation
```

The dataset was merged with validated sample metadata and checked for structural, numerical, temporal, and duplication problems.

No missing values, duplicate sample IDs, infinite values, negative ARG values, or duplicate complete ARG profiles were found.

The complete ARG feature space was retained to avoid prematurely removing rare features.

The processed datasets were exported to Google Drive and successfully read back for validation.

---

# 28. Phase Status

```text
Phase 2: Data Preparation

Step 1: Feature Matrix Creation      ✅ Complete
Step 2: Metadata Merge               ✅ Complete
Step 3: Quality Checks               ✅ Complete
Step 4: Feature Preprocessing        ✅ Complete
Step 5: Export Processed Dataset     ✅ Complete
```

Phase 2 is complete.

The project is ready to proceed to:

```text
Phase 3: Exploratory Data Analysis
```

The final modelling target remains intentionally open until the biological and metadata structure has been examined in Phase 3.