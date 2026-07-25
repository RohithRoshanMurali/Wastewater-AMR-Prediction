
# Phase 1: Dataset Understanding

**Project:** Machine Learning Analysis of Wastewater Antimicrobial Resistance for Environmental Contamination Assessment

**Phase:** 1 - Dataset Understanding

**Date:** July 2026

---

# 1. Objective

The objective of this phase is to understand the dataset from both scientific and statistical perspectives before performing any preprocessing, exploratory analysis, or machine learning. This includes identifying the origin of the dataset, understanding how it was generated, interpreting the biological meaning of each variable, assessing data quality, and documenting all relevant information required for reproducible research.

---

# 2. Dataset Information

| Item | Information |
|------|-------------|
| Dataset Name | Metagenomic Profiling of Antimicrobial Resistance in Wastewater from Metropolitan Cities of India |
| Publication | Nature Communications |
| Publication Year | 2026 |
| DOI | 10.1038/s41467-026-70702-x |
| Authors | Nitesh Kumar Singh et al. |
| Dataset Type | Shotgun metagenomic wastewater sequencing |
| Country | India |
| Cities | Delhi, Mumbai, Chennai, Kolkata |
| Number of Sampling Locations | 19 |
| Number of Samples | 447 |
| Raw Data Repository | NCBI BioProject (PRJNA1415085) |
| Processed Dataset | Zenodo |
| Analysis Code | GitHub (SowpatiLab/Metro_metagenomics) |

---

# 3. Study Objective

The purpose of this study was to establish a nationwide wastewater surveillance framework for monitoring antimicrobial resistance (AMR) in India.

The authors aimed to:

- Characterize microbial communities present in urban wastewater.
- Identify antimicrobial resistance genes (ARGs).
- Investigate mobile genetic elements (MGEs) responsible for horizontal gene transfer.
- Compare resistome profiles across major metropolitan cities.
- Generate a publicly available resource for wastewater-based AMR surveillance.

---

# 4. Study Area

The study included wastewater samples collected from four metropolitan cities across India.

| City | Sampling Locations |
|------|-------------------:|
| Mumbai | 8 |
| Chennai | 5 |
| Delhi | 4 |
| Kolkata | 2 |

Total sampling locations: **19**

These cities represent geographically distinct urban environments and provide broad coverage of wastewater microbial diversity within India.

---

# 5. Sampling Strategy

## Sample Type

Wastewater collected from open drainage systems.

## Sampling Method

Grab sampling.

## Sample Volume

500 mL

## Sampling Frequency

Monthly.

## Sampling Period

March 2022 to March 2024.

## Sample Storage

Samples were transported at 4°C before laboratory processing.

Sampling was avoided within 24 hours after rainfall to minimize dilution effects.

---

# 6. Laboratory Workflow

The overall workflow followed by the authors is summarized below.

```
Wastewater Collection
        ↓
Sample Concentration (PEG)
        ↓
DNA Extraction
        ↓
Library Preparation
        ↓
Shotgun Metagenomic Sequencing
        ↓
Quality Control
        ↓
Read Processing
        ↓
Taxonomic Profiling
        ↓
ARG Identification
        ↓
MAG Reconstruction
        ↓
MGE Detection
        ↓
Downstream Analysis
```

---

# 7. Sequencing Method

The study employed **shotgun metagenomic sequencing** using the Illumina NovaSeq 6000 platform.

Unlike targeted sequencing methods such as 16S rRNA sequencing, shotgun metagenomics sequences all DNA present within a sample. This enables simultaneous identification of:

- Microbial taxa
- Antimicrobial resistance genes
- Mobile genetic elements
- Metagenome assembled genomes (MAGs)

This approach provides a comprehensive characterization of wastewater microbial communities.

---

# 8. Dataset Structure

Based on the publication, each observation in the dataset represents a single wastewater sample collected from one sampling location during one sampling event.

The dataset is expected to contain:

## Metadata

- Sample ID
- City
- Sampling location
- Collection date

## Biological Features

- Relative abundance of antimicrobial resistance genes
- Relative abundance of microbial taxa
- Mobile genetic element information
- Metagenome assembled genome information

The exact structure will be confirmed after loading the processed dataset during the next step of Phase 1.

---

# 9. Target Variable

The publication does **not** provide an explicit machine learning target variable.

Instead, the dataset is intended as a surveillance resource containing microbial and antimicrobial resistance profiles.

Therefore, the prediction task will be defined later based on the available metadata and the overall research objective.

Potential prediction tasks include:

- City classification
- Sampling location classification
- Resistome pattern discovery
- Unsupervised clustering of wastewater samples

No target variable is defined during this phase.

---

# 10. Author Preprocessing

Before publishing the processed dataset, the authors performed extensive bioinformatics preprocessing.

The major processing steps include:

- Read quality assessment
- Adapter trimming
- Removal of low-quality reads
- Taxonomic classification
- ARG annotation using the CARD database
- Metagenome assembly
- MAG reconstruction
- Mobile genetic element detection
- Genome quality assessment

Consequently, the processed dataset already represents biologically meaningful abundance measurements rather than raw sequencing reads.

---

# 11. Strengths

The dataset has several characteristics that make it suitable for machine learning research.

- Large sample size (447 wastewater samples)
- Two-year sampling campaign
- Four geographically diverse metropolitan cities
- High-resolution shotgun metagenomic sequencing
- Comprehensive resistome characterization
- Publicly available data and analysis pipeline
- High-quality peer-reviewed publication
- Rich biological information including ARGs, microbial taxa, and MGEs

---

# 12. Limitations

Several limitations should be considered during subsequent analysis.

- No predefined machine learning target variable.
- No physicochemical water quality measurements.
- Limited environmental metadata.
- Dependence on existing reference databases for microbial and ARG annotation.
- Results may vary with future updates to annotation databases.

These limitations should be considered when interpreting machine learning results.

---

# 13. Initial Observations

The dataset appears to be well suited for exploratory analysis and machine learning.

Key observations include:

- Large number of wastewater samples.
- Broad geographic coverage across India.
- Longitudinal sampling over two years.
- Rich antimicrobial resistance information.
- High-dimensional biological feature space.
- Suitable for dimensionality reduction, clustering, feature importance analysis, and supervised classification after an appropriate prediction target has been defined.

---


# 14. Phase 1 Deliverables

At the completion of Phase 1, the following outcomes are expected.

- Complete understanding of the dataset.
- Dataset metadata documentation.
- Understanding of the sampling methodology.
- Understanding of the sequencing workflow.
- Variable dictionary.
- Data quality assessment.
- Identification of potential machine learning objectives.
- Documentation supporting reproducible research.

---

# 15. Dataset Characteristics

The processed antimicrobial resistance dataset contains **447 unique wastewater samples** and **3,354 unique antimicrobial resistance genes (ARGs)**.

The metadata table (`meta.tsv`) contains one record per wastewater sample, while the ARG annotation table (`rgi_bowtie.tsv`) is stored in long format, where each row corresponds to a single antimicrobial resistance gene detected in a particular sample.

For machine learning, the ARG table will be transformed into a **wide-format feature matrix** during Phase 2, with:

- Rows representing wastewater samples (447)
- Columns representing ARG features (3,354)

This indicates a high-dimensional dataset (p >> n), where the number of predictor variables greatly exceeds the number of observations. Such datasets require dimensionality reduction and feature selection before machine learning.

---

# 16. Variable Dictionary

Two primary datasets were identified for the machine learning workflow.

## 16.1 Metadata Dataset (`meta.tsv`)

This dataset contains one record for each wastewater sample collected during the study.

| Column | Description |
|---------|-------------|
| sample_code | Unique identifier for each wastewater sample |
| city_state | Metropolitan city where the wastewater sample was collected |
| month | Sampling month (numeric) |
| year | Sampling year |
| month_label | Month-year label used for temporal grouping |

---

## 16.2 Antimicrobial Resistance Dataset (`rgi_bowtie.tsv`)

This dataset contains antimicrobial resistance gene detections for each wastewater sample.

Each row represents one antimicrobial resistance gene detected in one wastewater sample.

The most important variables include:

- `ARO Term` – Antimicrobial resistance gene name
- `Drug Class` – Antibiotic class associated with resistance
- `Resistance Mechanism` – Mechanism by which resistance occurs
- `All Mapped Reads` – Total mapped sequencing reads
- `Average Percent Coverage` – Coverage of the reference gene
- `fileName` – Sample identifier

The processed dataset contains **3,354 unique ARGs** detected across **447 wastewater samples**.

---

# 17. Data Quality Assessment

## 17.1 Metadata (`meta.tsv`)

| Metric | Result |
|--------|--------|
| Number of Samples | 447 |
| Number of Variables | 5 |
| Missing Values | None |
| Duplicate Records | None |

### Sampling Distribution

| City | Samples |
|------|--------:|
| Mumbai | 189 |
| Chennai | 109 |
| Delhi | 100 |
| Kolkata | 49 |

The metadata table is complete, with no missing values or duplicate records.

---

## 17.2 Antimicrobial Resistance Dataset (`rgi_bowtie.tsv`)

| Metric | Result |
|--------|--------|
| Total ARG Records | 198,927 |
| Unique Samples | 447 |
| Unique ARGs | 3,354 |
| Missing Values | None |
| Duplicate Records | None |

Every sample present in the metadata table is represented in the ARG dataset.

---

## Potential Challenges

Several characteristics of the dataset will influence downstream analysis.

- High-dimensional feature space (3,354 ARG features)
- Number of predictor variables exceeds the number of observations (p >> n)
- Long-format ARG data require reshaping before machine learning
- No predefined supervised learning target variable
- Uneven sampling distribution across metropolitan cities

These challenges will be addressed during Phase 2 (Data Preparation) and Phase 4 (Machine Learning).

---

# 18. Phase 1 Summary

Phase 1 focused on understanding the dataset before any preprocessing or model development.

Major findings include:

- The study contains **447 wastewater samples** collected from four metropolitan cities in India.
- The processed dataset includes **3,354 unique antimicrobial resistance genes**.
- The metadata and ARG datasets are linked through a common sample identifier (`sample_code` and `fileName`).
- No missing values or duplicate records were identified in either primary dataset.
- The ARG dataset is stored in long format and will be transformed into a sample × gene feature matrix during Phase 2.
- The dataset is complete, internally consistent, and suitable for downstream machine learning analysis.

---

# 19. Phase Status

| Task | Status |
|------|--------|
| Dataset Selection | ✅ Completed |
| Literature Review | ✅ Completed |
| Dataset Understanding | ✅ Completed |
| Variable Dictionary | ✅ Completed |
| Data Quality Assessment | ✅ Completed |
| Dataset Inspection | ✅ Completed |
| Phase 1 Documentation | ✅ Completed |
| Phase 1 | ✅ Completed |
