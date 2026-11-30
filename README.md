# Predictive Analytics in Women's International Football

Historical trends, competitive balance and machine learning-based match outcome prediction. CS5113 — Essentials of Data Science, Mahindra University.

## Overview

We examine historical scoring and competitive balance and predict away wins, draws and home wins using pre-match team history. The study uses 11,816 international matches and chronological training, validation and test partitions (8,290 / 1,778 / 1,748). Features include Elo ratings, recent form, historical win rates and scoring statistics, and neutral venue. Models include a majority baseline, logistic regression and random forest. Extended experiments examine feature ablations, class weighting, draw thresholds, calibration and sensitivity.

## Dataset

**Dataset:** Women's International Football Results  
**Source:** [Mart Jürisoo — Women's International Results](https://github.com/martj42/womens-international-results)  
**Data file:** [results.csv](https://github.com/martj42/womens-international-results/blob/master/results.csv)

The project uses historical women's international football results collected and maintained by Mart Jürisoo. The source repository identifies Wikipedia, FIFA, RSSSF and individual football associations as contributing sources.

The dataset provides match dates, participating teams, full-time scores, tournament names, match locations and neutral-venue indicators.

Our project uses a frozen snapshot containing **11,816 matches**, covering September 1956 to October 2026. We performed preprocessing, exploratory data analysis, statistical testing and historical feature engineering to support match outcome prediction.

**Reproducibility note:** The upstream repository is periodically updated. Downloading its latest version may not reproduce the exact dataset used in our experiments. The exact upstream commit has not been established.

**Attribution and licensing:** Credit for the original dataset belongs to its respective contributors. Public availability does not automatically establish redistribution permission. Consult the source repository and its maintainer regarding reuse conditions.

## Results

| Model | Test accuracy | Macro F1 | Draw recall |
|---|---:|---:|---:|
| Original balanced RF | 62.24% | 0.5397 | 24.01% |
| Balanced subsample RF | 62.01% | 0.5358 | 22.94% |
| Draw-focused RF | 57.95% | 0.5250 | 36.56% |

The draw-focused approach identifies 35 additional draws compared with the original balanced model, at the cost of overall accuracy. The test period was examined during earlier development and is not a newly untouched holdout. Statistical observations are exploratory given repeated teams and tournaments. See the report for methodological limitations and references.

## Repository guide

- [Notebooks](notebooks/): preprocessing, EDA, modelling and extended analysis.
- [Dataset source and provenance](data/README.md)
- [Execution instructions](docs/EXECUTION.md) and [dependencies](requirements.txt)
- [Results](results/) and [figures](figures/)
- [Final report (Download PDF)](https://github.com/ishithakodali/womens-football-predictive-analytics/raw/refs/heads/main/report/Integrated_Project_Report_Final.pdf)

## Demonstration video

https://youtu.be/IcNCHvX35BA
This demonstration covers dataset preprocessing, exploratory data analysis, statistical hypothesis testing, machine learning-based match outcome prediction, feature ablation, class imbalance experiments, probability calibration and sensitivity analysis.

## Contributors

Tanvi Chakravarthy — preprocessing, EDA and statistical analysis.  
Siddharth Cheedi — feature engineering and model development.  
Lakshmi Ishitha Kodali — extended experimental analysis.

## AI-use declaration

Generative AI tools (OpenAI ChatGPT) were used during this project to assist with research planning, code development, literature synthesis and report preparation. The reported results are based on computational experiments conducted using the documented dataset and methodology. The authors assume responsibility for the accuracy, interpretation and integrity of the submitted work.

