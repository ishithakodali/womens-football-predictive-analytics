# Predictive Analytics in Women's International Football

Historical trends, competitive balance and machine learning-based match outcome prediction. CS5113 — Essentials of Data Science, Mahindra University.

## Overview

We examine historical scoring and competitive balance and predict away wins, draws and home wins using pre-match team history. The study uses 11,816 international matches and chronological training, validation and test partitions (8,290 / 1,778 / 1,748). Features include Elo ratings, recent form, historical win rates and scoring statistics, and neutral venue. Models include a majority baseline, logistic regression and random forest. Extended experiments examine feature ablations, class weighting, draw thresholds, calibration and sensitivity.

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
- [Final report (PDF)](report/Integrated_Project_Report_Final.pdf)

## Demonstration video

Pending recording and public upload. Replace this sentence with the direct public video link before submission.

## Contributors

Tanvi Chakravarthy — preprocessing, EDA and statistical analysis.  
Siddharth Cheedi — feature engineering and model development.  
Lakshmi Ishitha Kodali — extended experimental analysis.

## AI-use declaration

Generative AI tools (OpenAI ChatGPT) were used during this project to assist with research planning, code development, literature synthesis and report preparation. The reported results are based on computational experiments conducted using the documented dataset and methodology. The authors assume responsibility for the accuracy, interpretation and integrity of the submitted work.

## Attribution and limitations

Dataset credited to Mart Jürisoo; see dataset documentation and report bibliography. Exact upstream snapshot and redistribution licence remain unresolved. External code attribution requires contributor confirmation. No licence is asserted for this repository pending team review.
