# Phase 3: Exploratory Resistome Analysis
## Complete Progress Record, Findings, Decisions, and Paper-Relevant Notes

Project: Wastewater-AMR-Prediction

Project focus:
Machine Learning Analysis of Wastewater Antimicrobial Resistance for Environmental Contamination Assessment

Phase:
Phase 3, Exploratory Resistome Analysis

Status:
Substantially progressed, not yet complete

Date of record:
31 August 2026

---

# 1. Purpose of Phase 3

Phase 3 is the scientific investigation stage before final machine-learning design.

The purpose is to understand what information exists in the wastewater resistome before selecting a prediction target or model.

The governing workflow is:

```text
Phase 1
Understand the dataset
        ↓
Phase 2
Prepare a reliable ARG abundance matrix
        ↓
Phase 3
Understand the AMR system
        ↓
Define the scientifically defensible prediction problem
        ↓
Phase 4+
Build and evaluate predictive models
```

Phase 3 is not the final ML stage.

Statistical models used here are for association and hypothesis testing, not predictive machine learning.

The central question is:

> What does the wastewater resistome look like, what varies across space and time, which ARGs are unusual, and what structure should the eventual predictive model learn?

---

# 2. Dataset Foundation Entering Phase 3

The validated Phase 2 dataset contains:

```text
447 wastewater samples
3,354 ARG features
1,499,238 possible sample × ARG cells
86.73% zero cells
```

The reference ARG representation is:

```text
All Mapped Reads
        ↓
RPM normalization using total reads
        ↓
log1p(RPM)
```

The reference matrix is:

```text
447 × 3,354
```

Important Phase 2 characteristics carried into Phase 3:

```text
583 ARGs detected in only 1 sample
1,547 ARGs detected in ≤5 samples
367 ARGs detected in ≥50% of samples
```

Sample-level ARG richness:

```text
Minimum = 87
Median  = 425
Mean    = 445.03
Maximum = 955
```

City sample sizes:

```text
Mumbai    189
Chennai   109
Delhi     100
Kolkata    49
```

Year sample sizes:

```text
2022 = 181
2023 = 224
2024 = 42
```

The complete ARG feature set remains available. Rare ARGs have not been permanently removed.

---

# 3. Phase 3 Research Questions

Phase 3 is designed to answer:

1. What does the overall wastewater resistome look like?
2. Do ARG profiles differ spatially?
3. Do ARG profiles differ temporally?
4. Do rare ARGs contain structured biological, spatial, or temporal information?
5. Do ARGs form recognizable co-occurrence or community structures?
6. Are there unusual wastewater resistome profiles?
7. Which observed structures provide a defensible basis for the Phase 4 prediction problem?

The final ML target is intentionally not fixed yet.

This is a deliberate decision.

---

# 4. Rare ARG Definition

## 4.1 Rarity thresholds examined

Several definitions were evaluated:

| Definition | ARGs |
|---|---:|
| Detected in ≤1 sample | 583 |
| Prevalence ≤1% | 1,397 |
| Detected in ≤5 samples | 1,547 |
| Prevalence ≤5% | 2,335 |
| Prevalence ≤10% | 2,590 |

The working definition was selected as:

> Rare ARG = ARG detected in ≤5% of the 447 wastewater samples.

This gives:

```text
2,335 rare ARGs
```

## 4.2 Why this definition matters

The rare-feature space is large.

2,335 of 3,354 ARGs meet the ≤5% prevalence criterion.

Therefore rare ARGs are not a minor edge case. They represent a major part of the feature space.

## 4.3 Rare matrix validation

The rare-ARG matrix was reconstructed independently and checked against the original sample-level data.

Results:

```text
Rare ARG features = 2,335
Samples = 447
Sample IDs matched
ARG richness matched
Maximum difference = 0
```

The rare-ARG definition and matrix construction are internally consistent.

The working definition should remain fixed unless later evidence provides a strong scientific reason to revise it.

---

# 5. Sequencing and Detection Effects

A major Phase 3 question was whether rare-ARG detection is influenced by sequencing or mapping opportunity.

Two relationships were examined.

## 5.1 Rare ARG richness versus mapped reads

```text
Spearman rho = 0.6112
p < 0.001
```

## 5.2 Rare ARG richness versus mapping fraction

```text
Spearman rho = 0.7067
p < 0.001
```

Both relationships are statistically significant.

## Interpretation

Rare ARG detection is strongly related to the amount of usable sequencing and mapping information.

Therefore a sample with more detected rare ARGs does not automatically represent a biologically higher AMR burden.

Part of the variation reflects technical detection opportunity.

This is a key control for later interpretation.

Mapping-related variables should remain visible in adjusted analyses and sensitivity checks.

---

# 6. Spatial Resistome Structure

The four metropolitan cities were compared:

```text
Mumbai
Chennai
Delhi
Kolkata
```

The spatial analysis focused particularly on rare-ARG composition.

## 6.1 PERMANOVA

Results:

```text
Pseudo-F = 2.0093
R² = 1.35%
p = 0.001
```

This provides evidence that city is associated with differences in rare-ARG community composition.

However, the effect size is modest.

The result does not support a statement such as:

> City strongly determines the resistome.

A defensible interpretation is:

> City is associated with a statistically significant but relatively small component of variation in rare-ARG community composition.

## 6.2 PERMDISP

PERMANOVA can be influenced by differences in within-group dispersion.

Therefore PERMDISP was examined.

Results:

```text
F = 1.0552
p = 0.397
```

The dispersion difference was not statistically significant.

This supports interpreting the PERMANOVA result as evidence of a location-associated compositional difference rather than simply a consequence of unequal within-city dispersion.

## 6.3 PCoA

Principal Coordinates Analysis was used as an exploratory visualization of sample-level resistome composition.

The PCoA was used to investigate:

```text
city
sampling location
year
month
rare-ARG richness
```

within a common resistome compositional space.

PCoA is an exploratory method here.

It is not a final prediction model.

The purpose is to determine whether spatial and temporal metadata correspond to recognizable structure in resistome composition.

---

# 7. Temporal Structure

Temporal variation was examined using:

```text
month
year
month_label
```

## 7.1 ARG richness

Kruskal-Wallis:

```text
p < 0.001
```

## 7.2 Rare ARG richness

Kruskal-Wallis:

```text
p = 0.0026
```

## 7.3 Rare ARG signal

Kruskal-Wallis:

```text
p = 0.0205
```

These results indicate statistically detectable temporal variation.

However, the pairwise results were more specific.

For rare ARG richness:

```text
2023 vs 2024
FDR = 0.009
```

was the reported significant pairwise comparison.

## Interpretation

Do not claim:

> AMR increased over time.

The current evidence does not support a monotonic increase.

The defensible statement is:

> ARG richness, rare-ARG richness, and rare-ARG signal varied across time, with the strongest pairwise evidence for rare-ARG richness occurring between 2023 and 2024.

Temporal effects should be interpreted alongside sampling location and sequencing/mapping differences.

---

# 8. City-Associated Rare ARGs

A large-scale city enrichment analysis was performed across the rare-ARG set.

The number of tests was:

```text
2,335 rare ARGs
×
4 cities
=
9,340 ARG-city tests
```

After multiple-testing correction using FDR:

```text
173 significant associations
```

After separating positive enrichment from depletion:

```text
161 positive enrichment associations
12 significant Mumbai depletion associations
```

Positive enrichment distribution:

```text
Delhi       128
Kolkata      28
Mumbai        5
Chennai       0
```

## Interpretation

The result is much more informative than simply saying that cities differ.

It identifies specific rare ARGs contributing to geographic differences.

The distribution is highly uneven.

Delhi accounts for most positive rare-ARG enrichment associations.

Kolkata has fewer but still substantial enrichment associations.

Mumbai has a small number of positive associations and a separate set of depleted ARGs.

Chennai has no positive associations under the applied significance criteria.

This does not mean Chennai has no AMR.

It means no rare ARG met the criteria for positive city enrichment in Chennai under the analysis used.

The unequal city sample sizes must be acknowledged:

```text
Mumbai    189
Chennai   109
Delhi     100
Kolkata    49
```

These results are associations within this dataset, not causal evidence about the cities.

---

# 9. Resistance Mechanisms of City-Associated Rare ARGs

The significant positive associations were annotated by resistance mechanism.

## Delhi

```text
Antibiotic inactivation = 102
Target protection       =   9
Target alteration       =   8
Efflux                  =   7
Target replacement      =   2
```

## Kolkata

```text
Antibiotic inactivation = 20
Target alteration       =  8
```

## Mumbai

```text
Antibiotic inactivation = 4
Target alteration       = 1
```

The strongest observed pattern is the dominance of antibiotic inactivation among the city-enriched rare ARGs.

This moves the interpretation from:

```text
Which cities differ?
```

to:

```text
Which ARGs contribute?
        ↓
What resistance mechanisms do they represent?
```

This biological annotation is important for the eventual paper.

---

# 10. Drug-Class Characterization

The significant city-associated rare ARGs were further characterized by drug class.

Purpose:

Determine whether statistically associated rare ARGs are concentrated in particular antimicrobial resistance categories.

This should be presented as biological characterization of statistically associated environmental ARGs.

It should not be interpreted as evidence that a city has higher clinical resistance to those antibiotics.

The dataset measures environmental ARG signals, not clinical antimicrobial susceptibility.

---

# 11. Adjusted Statistical Association Analysis

Additional statistical models were explored to ask whether city-associated ARG patterns remained after accounting for relevant variables.

A representative formulation was:

```text
ARG detection
    ↑
city
year
mapping fraction
```

These were statistical association models.

They were not predictive ML models.

Their purpose was hypothesis testing:

> Is a geographic association still present after adjustment for other variables?

This distinction should remain clear in the paper.

The mapping-related variables are particularly important because rare ARG richness is strongly related to sequencing and mapping opportunity.

---

# 12. ACT-80 Sparse Feature Result

ACT-80 was examined as an example of an extremely sparse ARG.

Observed detections:

```text
Chennai     1 / 109
Delhi       7 / 100
Kolkata     1 / 49
Mumbai      0 / 189

Total = 9 detections
```

The feature was too sparse for a stable regression-based estimate and produced convergence/separation problems.

This does not indicate a bad dataset.

It indicates that conventional regression is poorly suited to estimating an effect for an almost completely absent binary feature.

The cleaner Fisher/FDR enrichment framework is preferred for such rare binary events.

Do not force unstable regression coefficients into the final paper.

---

# 13. Current Biological Findings

Phase 3 has already established the following.

## Finding 1: The resistome is highly sparse

```text
447 samples
3,354 ARGs
86.73% zero cells
```

## Finding 2: Rare ARGs constitute a large fraction of the feature space

```text
2,335 / 3,354 ARGs
```

meet the ≤5% prevalence definition.

## Finding 3: Rare ARG detection has a technical component

Rare ARG richness is strongly associated with:

```text
mapped reads
mapping fraction
```

with:

```text
rho = 0.6112, p < 0.001
rho = 0.7067, p < 0.001
```

respectively.

## Finding 4: Rare ARG composition has spatial structure

```text
PERMANOVA
Pseudo-F = 2.0093
R² = 1.35%
p = 0.001
```

## Finding 5: The spatial result is not explained by dispersion differences

```text
PERMDISP
F = 1.0552
p = 0.397
```

## Finding 6: Temporal variation exists

```text
ARG richness p < 0.001
Rare ARG richness p = 0.0026
Rare ARG signal p = 0.0205
```

with a reported significant rare-ARG richness comparison:

```text
2023 vs 2024
FDR = 0.009
```

## Finding 7: Specific city-associated rare ARGs can be identified

```text
9,340 ARG-city tests
173 significant associations
161 positive enrichment associations
12 Mumbai depletion associations
```

## Finding 8: Positive enrichment is concentrated in Delhi and Kolkata

```text
Delhi       128
Kolkata      28
Mumbai        5
Chennai       0
```

## Finding 9: Antibiotic inactivation dominates the mechanism annotation

Especially among Delhi-associated rare ARGs.

These findings are observations and statistical associations.

They are not causal conclusions.

---

# 14. What Has Not Been Established

The following statements are not supported at this stage:

```text
Rare ARGs are useful for prediction.
Rare ARGs are noise.
AMR increased over time.
A city is contaminated because it has more ARGs.
ARG abundance equals contamination.
ARG abundance equals human health risk.
The dataset supports supervised contamination classification.
Deep learning will outperform classical ML.
City prediction is the final ML task.
The rare-ARG framework is novel.
```

The project must not assume any of these conclusions.

The remaining analyses should determine which claims, if any, are supportable.

---

# 15. Central Rare-ARG Hypothesis

The main working hypothesis emerging from Phase 2 and Phase 3 is:

> Rare ARGs may contain structured spatial, temporal, co-occurrence, or anomaly-related information that conventional prevalence filtering would remove.

The hypothesis is motivated by:

```text
3,354 total ARGs
2,335 rare ARGs
86.73% overall matrix sparsity
significant city-level rare-ARG composition
173 significant city-ARG associations
temporal rare-ARG differences
```

However, the hypothesis has not yet been fully tested.

The next analysis must determine whether rare ARGs form recognizable patterns rather than simply reflecting sparse detection.

---

# 16. Current Phase 3 Status

Completed:

```text
✓ Baseline resistome characterization
✓ Rare ARG definition
✓ Rare ARG matrix validation
✓ Sequencing-depth investigation
✓ Mapping-effect investigation
✓ Spatial structure
✓ PERMANOVA
✓ PERMDISP
✓ PCoA
✓ Temporal analysis
✓ City-associated ARG enrichment
✓ FDR correction
✓ Resistance mechanism annotation
✓ Drug-class characterization
✓ Adjusted city-effect exploration
✓ Sparse-feature investigation
```

Not yet completed:

```text
→ ARG co-occurrence
→ Rare-common relationships
→ Rare-rare relationships
→ Network/community structure
→ Sample-level anomaly investigation
→ Final Phase 3 synthesis
→ Final Phase 4 prediction-target decision
```

---

# 17. Next Scientific Block: ARG Co-occurrence

The immediate next question is:

> Do rare ARGs occur independently, or do they systematically co-occur with common and other rare ARGs?

This is important because prevalence alone does not establish whether a rare ARG is meaningful.

Two possible outcomes:

### Scenario A: Mostly isolated rare ARGs

```text
Rare ARG
   ↓
isolated detection
   ↓
no recurring associations
```

This would suggest many rare detections are stochastic or weakly informative.

### Scenario B: Structured rare ARGs

```text
Common ARG
    ├── Rare ARG A
    ├── Rare ARG B
    └── Rare ARG C
```

This would suggest rare ARGs occur within recognizable resistome configurations.

That would strengthen the case for rare-ARG-aware modelling.

---

# 18. Co-occurrence Analysis Plan

The co-occurrence analysis should proceed in stages.

## 18.1 Common ARG co-occurrence

Establish the baseline structure using reasonably prevalent ARGs.

## 18.2 Rare-common relationships

Ask which rare ARGs co-occur with common ARGs.

## 18.3 Rare-rare relationships

Ask whether rare ARGs form recurring groups.

## 18.4 Network/community analysis

Only meaningful, statistically supported relationships should enter a network.

Do not immediately build a 3,354-node network.

The intended sequence is:

```text
Define comparison groups
        ↓
Calculate co-occurrence
        ↓
Multiple-testing correction
        ↓
Measure effect sizes
        ↓
Inspect strongest relationships
        ↓
Build network if justified
        ↓
Community detection
        ↓
Biological annotation
```

For presence/absence relationships, appropriate binary association methods such as Fisher's exact test and/or phi-type association measures are more defensible than blindly applying Pearson correlation.

Abundance-based associations should be treated separately.

---

# 19. Sample-Level Anomaly Investigation

The next major exploratory block is to identify samples with unusual resistome profiles.

Potential signals include:

```text
unusually high ARG richness
unusual rare-ARG composition
unusual resistance-class composition
unusual PCoA position
unusual cluster membership
```

An unusual sample must not automatically be called contaminated.

Preferred terminology:

```text
resistome outlier
potential anomaly
unusual resistome profile
```

For important candidates, inspect:

```text
sample
city
date
ARG richness
rare ARGs
dominant ARGs
drug classes
resistance mechanisms
sequencing depth
mapping fraction
```

The aim is to distinguish:

```text
technical
biological
spatial
temporal
unresolved
```

explanations.

---

# 20. Phase 3 Decision Gate

The final purpose of Phase 3 is not to run statistical tests indefinitely.

It is to decide what Phase 4 should predict.

Candidate targets currently include:

## A. Sampling-location prediction

```text
ARG profile
↓
sampling location
```

Only if location labels are sufficiently complete and balanced.

## B. City prediction

```text
ARG profile
↓
city
```

Useful as a benchmark because city-level structure has been demonstrated.

It should not automatically become the main scientific contribution.

## C. Rare ARG occurrence prediction

```text
broader/common resistome
↓
rare ARG occurrence
```

This directly tests the rare-ARG hypothesis.

## D. Temporal prediction

```text
previous resistome
↓
future resistome state
```

This requires strict temporal validation.

## E. Resistome anomaly detection

```text
normal resistome
↓
model
↓
unusual resistome
```

This is attractive because the dataset lacks a direct contamination label.

## F. Combined spatial-temporal prediction

Consider only if Phase 3 demonstrates sufficient structure and sample coverage.

---

# 21. Criteria for Selecting the Phase 4 Target

The final target must satisfy:

```text
1. Biological meaning
2. Available labels or a defensible unsupervised formulation
3. Adequate sample size
4. Manageable class balance
5. Low leakage risk
6. Reproducibility
7. External-validation feasibility
8. Relevance to aquatic AMR surveillance
```

Do not choose the target because it gives the highest accuracy.

The target should emerge from the scientific evidence produced in Phase 3.

---

# 22. Literature Framework Relevant to the Paper

Three key papers currently inform the project design.

## 22.1 Ren et al., Bioinformatics, 2022

Focus:

Whole-genome sequencing → ML → phenotypic AMR prediction.

Their study compared multiple biological representations and ML architectures and used independent validation.

Methodological lessons:

```text
biological representation
        ↓
multiple models
        ↓
controlled comparison
        ↓
independent validation
        ↓
biological interpretation
```

Important distinction:

Their target was phenotypic resistance in bacterial isolates.

Our dataset is wastewater metagenomic ARG data and does not contain an equivalent resistance phenotype.

Therefore their methodology is a precedent, not a direct template.

---

## 22.2 Xu et al., BMC Genomic Data, 2025

Focus:

WGS-derived SNP features → multiple ML algorithms → feature selection → SHAP → independent validation.

Methodological lessons:

```text
controlled feature selection
+
multiple algorithms
+
random feature controls
+
SHAP
+
external validation
```

Critical lesson:

Feature selection must occur inside the training process.

Do not select predictive features using the full dataset before validation.

Their random-feature control also provides a useful idea for our eventual study.

---

## 22.3 2026 Aquatic-AMR AI Perspective

Focus:

Moving aquatic AMR surveillance from descriptive monitoring toward AI-supported prediction and early warning.

The conceptual framework integrates:

```text
resistome
+
spatial information
+
temporal information
+
environmental context
        ↓
AI / ML
        ↓
prediction
+
early warning
```

This is highly relevant to our environmental setting.

However, it is a Perspective rather than an experimental validation study.

It supports the research direction but does not demonstrate a model on our dataset.

---

# 23. Emerging Research Gap

The literature provides strong examples of:

```text
Clinical / genomic AMR
        ↓
WGS
        ↓
ML
        ↓
resistance phenotype
```

and a broader conceptual framework for:

```text
Aquatic AMR
        ↓
resistome + environmental context
        ↓
AI
        ↓
prediction / early warning
```

Our project sits between these areas:

```text
Indian wastewater
        ↓
shotgun metagenomic ARG resistome
        ↓
447 samples
        ↓
3,354 ARGs
        ↓
high sparsity
        ↓
spatial + temporal structure
        ↓
AI / ML
```

The potential contribution is not simply:

> Apply Random Forest to wastewater ARG data.

A stronger methodological question is:

> How does feature representation affect what machine learning can learn from a sparse wastewater resistome, particularly when a large proportion of ARG features are rare?

This remains a proposed direction until Phase 3 is completed.

---

# 24. Potential Experimental Framework for Phase 4

If Phase 3 supports the rare-ARG hypothesis, controlled feature representations could include:

```text
A. Full 3,354 ARGs

B. ARGs present in ≥5 samples

C. ARGs present in ≥10 samples

D. ARGs present in ≥20 samples

E. Common ARGs

F. Rare ARGs
```

Exact thresholds should be finalized using Phase 3 evidence.

The central comparison would be:

> Does removing rare ARGs improve generalization, or does it remove useful predictive information?

Possible outcomes:

```text
Filtering improves performance
→ rare ARGs may add noise.

Filtering reduces performance
→ rare ARGs contain predictive information.

Filtering changes little
→ rare ARGs may not matter for the selected task.
```

All three outcomes are scientifically informative.

---

# 25. Candidate Phase 4 Model Families

The current model hierarchy is:

## Baselines

```text
Logistic Regression
Elastic Net
```

## Tree-based models

```text
Random Forest
Extra Trees
Gradient Boosting
XGBoost or equivalent
```

## Optional representation learning

Only if justified:

```text
regularized neural network
sparse neural network
autoencoder
denoising autoencoder
```

Deep learning is not assumed to be superior.

The dataset has only 447 samples, so high-capacity neural networks carry substantial overfitting risk.

---

# 26. Random Feature Controls

Where appropriate, compare biological features with random controls.

Example:

```text
100 selected real ARGs
vs.
100 randomly selected ARGs
```

Potentially also compare against randomized feature values.

Purpose:

Determine whether predictive performance reflects real biological structure rather than arbitrary high-dimensional statistical variation.

This is especially useful if feature selection becomes part of the paper.

---

# 27. Feature Selection and Leakage

Any learned feature selection must occur within the training data.

Correct:

```text
training fold
↓
feature selection
↓
model fitting
↓
validation fold
```

Incorrect:

```text
full dataset
↓
select top features
↓
train/test split
```

The incorrect approach leaks information from the test data.

The same principle applies to:

```text
scaling
dimensionality reduction
feature selection
hyperparameter tuning
```

when these operations learn parameters from the data.

---

# 28. Validation Strategy for Phase 4

Wastewater samples may be related through:

```text
location
city
time
repeated sampling
```

Ordinary random splitting may therefore overestimate predictive performance.

Depending on the final target, candidate strategies include:

```text
GroupKFold
StratifiedGroupKFold
time-based validation
leave-location-out validation
```

The final strategy must be selected after the target is defined.

The validation design should reflect the scientific question.

---

# 29. External Validation

The Musi River dataset remains reserved for external validation.

It must not be mixed into the primary dataset during model development.

Before use, verify:

```text
ARG database/version
ARG naming
abundance calculation
normalization
feature compatibility
sampling structure
metadata
```

If compatible:

```text
Primary dataset
↓
model development
↓
locked model
↓
Musi River
↓
external evaluation
```

If incompatible, report the incompatibility rather than forcing an invalid external validation.

---

# 30. Interpretation Framework for the Final Paper

The eventual final model should be interpreted using:

```text
SHAP
```

or another appropriate feature-attribution method.

Then move from:

```text
important ARG
```

to:

```text
Drug Class
Resistance Mechanism
spatial distribution
temporal distribution
rare/common status
MGE or microbial context where available
```

The goal is to convert model feature importance into biological interpretation.

The final analysis should distinguish:

```text
Observed
Model-derived
Biologically interpreted
Hypothesized
```

These categories should not be conflated.

---

# 31. Environmental Interpretation Limits

The project measures environmental ARG signals.

Therefore:

```text
ARG abundance ≠ contamination
ARG abundance ≠ human infection risk
ARG abundance ≠ clinical resistance
```

The final paper should distinguish:

```text
environmental resistome pattern
```

from:

```text
human health risk
```

unless suitable exposure, health, or environmental chemistry data are added.

The original project dataset also lacks a direct contamination label.

Therefore, no contaminated/uncontaminated classification target should be invented.

---

# 32. Paper-Relevant Numerical Results to Preserve

Unless later validation changes them, preserve these values in the research record:

```text
447 wastewater samples
3,354 ARG features
1,499,238 possible sample × ARG cells
86.73% matrix sparsity

2,335 rare ARGs, prevalence ≤5%

583 ARGs detected in only 1 sample
1,547 ARGs detected in ≤5 samples
367 ARGs detected in ≥50% of samples

Rare ARG richness vs mapped reads:
Spearman rho = 0.6112
p < 0.001

Rare ARG richness vs mapping fraction:
Spearman rho = 0.7067
p < 0.001

Rare-ARG PERMANOVA:
Pseudo-F = 2.0093
R² = 1.35%
p = 0.001

PERMDISP:
F = 1.0552
p = 0.397

Temporal:
ARG richness p < 0.001
Rare ARG richness p = 0.0026
Rare ARG signal p = 0.0205

Rare ARG richness:
2023 vs 2024
FDR = 0.009

City enrichment:
2,335 rare ARGs × 4 cities = 9,340 tests
173 significant associations
161 positive enrichment associations
12 significant Mumbai depletion associations

Positive enrichment:
Delhi = 128
Kolkata = 28
Mumbai = 5
Chennai = 0
```

These are high-value research-record results.

---

# 33. Paper-Relevant Biological Interpretation

The current evidence supports a cautious narrative:

1. The wastewater resistome is highly sparse and high-dimensional.
2. Rare ARGs constitute most of the ARG feature count under the ≤5% definition.
3. Rare ARG richness is strongly related to sequencing/mapping opportunity.
4. Rare ARG composition nevertheless shows a statistically significant city-associated signal.
5. The city effect explains only a small fraction of total rare-ARG compositional variation.
6. The city result is not explained by significant differences in dispersion.
7. ARG richness and rare-ARG measures vary over time.
8. Specific rare ARGs show statistically supported city associations.
9. Antibiotic inactivation is the dominant resistance mechanism among the positive city-associated rare ARGs.
10. Extremely sparse ARGs such as ACT-80 demonstrate the limits of conventional regression.
11. The evidence is sufficient to justify further investigation of rare ARG structure.
12. The evidence is not yet sufficient to claim that rare ARGs improve prediction.

---

# 34. Important Negative Findings and Cautions

These are also valuable for the paper.

A statistically significant p-value does not imply a large biological effect.

For example:

```text
PERMANOVA R² = 1.35%
```

Therefore city explains only a modest component of rare-ARG compositional variation.

Temporal significance does not establish a monotonic trend.

City enrichment does not establish causality.

The absence of significant enrichment in Chennai does not establish absence of AMR.

Sparse features can create separation and unstable regression estimates.

Rare ARG richness is partly influenced by sequencing/mapping opportunity.

These points should be retained in the final discussion.

---

# 35. Current Scientific Story

The current potential story is:

```text
Indian wastewater resistome
        ↓
447 samples
        ↓
3,354 ARGs
        ↓
highly sparse feature space
        ↓
2,335 rare ARGs
        ↓
technical detection effects
        ↓
spatial structure
        ↓
temporal structure
        ↓
city-associated rare ARGs
        ↓
resistance mechanism / drug-class interpretation
        ↓
co-occurrence analysis
        ↓
anomaly investigation
        ↓
define predictive target
        ↓
controlled ML
        ↓
feature representation comparison
        ↓
biological interpretation
        ↓
external validation if compatible
```

The central research question remains open until the remaining Phase 3 analyses are complete.

---

# 36. What Must Not Be Done

Do not:

```text
❌ Invent a contamination label
❌ Treat ARG abundance as direct contamination
❌ Treat ARG abundance as human health risk
❌ Treat environmental ARG signal as clinical resistance
❌ Permanently remove rare ARGs before testing their value
❌ Select final predictive features using the full dataset
❌ Use random train/test splits when grouping or temporal leakage is present
❌ Claim rare ARGs are useful before testing
❌ Claim rare ARGs are noise before testing
❌ Assume deep learning is superior
❌ Build a huge network without first establishing meaningful associations
❌ Continue adding statistical tests without a scientific question
❌ Treat association as causation
❌ Present unstable ACT-80 regression estimates as robust evidence
```

---

# 37. Phase 3 End-State

Phase 3 will be complete when we have:

```text
✓ Baseline resistome description
✓ Rare ARG definition and validation
✓ Spatial analysis
✓ Temporal analysis
✓ City-associated ARG analysis
✓ Resistance mechanism characterization
✓ Drug-class characterization
✓ Co-occurrence analysis
✓ Rare-common analysis
✓ Rare-rare analysis
✓ Community/network assessment where justified
✓ Sample-level anomaly assessment
✓ Final biological synthesis
✓ Final Phase 4 prediction-target decision
```

Only then should the project move into final predictive ML experiments.

---

# 38. Current Next Action

The next notebook/work block is:

```text
02_ARG_cooccurrence_analysis.ipynb
```

Suggested structure:

```text
1. Load processed data
2. Define rare ARGs
3. Define common ARGs
4. Convert to presence/absence
5. Calculate rare-common associations
6. Correct for multiple testing
7. Calculate effect sizes
8. Identify strongest relationships
9. Analyze rare-rare relationships
10. Build network only if justified
11. Detect communities
12. Annotate biological meaning
13. Save outputs
14. Write scientific conclusions
```

Do not start final ML yet.

---

# 39. Final Position as of 31 August 2026

Phase 3 has already produced meaningful evidence.

The most important result is not one p-value.

It is the combination of:

```text
high-dimensional resistome
+
extreme sparsity
+
large rare-ARG space
+
technical detection effects
+
spatial structure
+
temporal variation
+
specific city-associated rare ARGs
+
biological annotation
```

This gives the project a scientifically meaningful problem to investigate:

> How much useful structure is present in the sparse and rare portion of a wastewater resistome, and how should that information be represented for later predictive modelling?

The project should now test that question rather than assume the answer.

