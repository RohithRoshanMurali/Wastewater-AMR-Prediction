# Predicting how many rare antibiotic resistance genes are in wastewater

Can the more frequently detected resistance genes in a wastewater sample tell us how many rare ones it contains? This project tested that question using 447 samples from Chennai, Delhi, Kolkata, and Mumbai. Each test trained the model on three cities and measured its performance on the fourth.

The best model was off by about **12 rare genes per sample**, on average across the four city tests. It made its largest errors on samples with especially high counts.

## What are rare resistance genes?

Antibiotic resistance occurs when bacteria survive antibiotics meant to kill them or stop them from growing. Antibiotic resistance genes are pieces of DNA that can help bacteria do this. Wastewater brings together material from many sources, so sampling it offers a way to track patterns in these genes across a city.

In this project, a gene counted as **rare** if it appeared in **5% or fewer** of the 447 samples. Of 3,354 resistance genes in the dataset, 2,335 met this definition. The model estimated how many different genes from this rare group were detected in each sample. The study calls this count **rare gene richness**. For example, a sample with 12 different genes from the rare group has a richness of 12.

## How the model was tested

1. **Prepare and explore the data.** Turn the published records into a table with one row per sample. Adjust gene counts for differences in how much DNA was sequenced, then compare patterns across locations and dates.
2. **Keep inputs and answers separate.** Use the 1,019 more frequently detected genes as inputs. Count detections from the other 2,335 genes to get each sample's observed answer.
3. **Leave one city out at a time.** Train on three cities and test on the fourth. Repeat until each city has served as the test city once.
4. **Compare models and inspect errors.** Check simple guesses and several machine learning models. Then examine where predictions miss and which inputs the selected model relied on.

## What the model found

The best model, a gradient boosting model, reduced average error from **25.06 to 11.95 genes** compared with a baseline that always guessed the median count from the training cities. Those averages give each city equal weight. Average error ranged from **6.30 genes in Chennai** to **18.12 in Delhi**.

![Bar charts showing prediction error and R-squared for Chennai, Delhi, Kolkata, and Mumbai. Chennai has the lowest average count error and Delhi has the highest.](https://raw.githubusercontent.com/RohithRoshanMurali/Wastewater-AMR-Prediction/4862dfacc4c011e27b761b36268d825733a5562d/outputs/phase_04/figures/phase_04_frozen_hgb_log1p_city_performance.png)

The left panel shows how far predictions were from observed counts on average. Shorter bars mean smaller errors. The right panel shows **R²**, a score for how well predictions capture differences between samples. Higher values mean a better fit.

Among the quarter of samples with the most rare genes, the model underestimated the count by about **17 genes on average**. The counts describe genes detected in samples. Measuring health risk or contamination would require separate evidence. The rare-gene list was defined using the full dataset, so the four tests reflect performance across the study cities under that shared definition. An independent test would fix the list before evaluating samples from another study.

## Explore the project

| Start here | What you’ll find |
| --- | --- |
| [Dataset overview](https://github.com/RohithRoshanMurali/Wastewater-AMR-Prediction/blob/main/docs/phase_01_dataset_understanding.md) | Where the data came from and how it is organised |
| [Data preparation](https://github.com/RohithRoshanMurali/Wastewater-AMR-Prediction/blob/main/docs/phase_02_data_preparation.md) and [exploratory analysis](https://github.com/RohithRoshanMurali/Wastewater-AMR-Prediction/blob/main/docs/Phase_3_Progress_and_Paper_Record.md) | How the sample table was built and how gene detections varied |
| [Model results](https://github.com/RohithRoshanMurali/Wastewater-AMR-Prediction/blob/main/outputs/phase_04/final/phase_04_final_model_performance_formatted.csv) and [results by city](https://github.com/RohithRoshanMurali/Wastewater-AMR-Prediction/blob/main/outputs/phase_04/final/phase_04_frozen_hgb_log1p_city_performance.csv) | Exact scores for the model comparisons and the four city tests |
| [Error analysis](https://github.com/RohithRoshanMurali/Wastewater-AMR-Prediction/blob/main/outputs/phase_05/error_analysis/target_range_error_summary.csv) | Which samples the model tended to overestimate or underestimate |
| [Analysis notebooks](https://github.com/RohithRoshanMurali/Wastewater-AMR-Prediction/tree/main/notebooks) | The Python analysis in Google Colab notebooks |

The analysis and error review are complete. Manuscript preparation is in progress.

## Data credit

This project reuses published data collected from 19 wastewater sampling sites between March 2022 and March 2024. [Singh et al., *Nature Communications* (2026)](https://doi.org/10.1038/s41467-026-70702-x).
