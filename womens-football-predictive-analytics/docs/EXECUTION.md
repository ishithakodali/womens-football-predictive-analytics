# Execution

Use Google Colab (the notebooks contain Colab-specific paths and download calls). Open notebooks in order. Existing outputs are preserved; viewing them does not require retraining. Running all cells will train models again.

1. Person 1: `EDS_Final_Project.ipynb` downloads the live upstream CSV and exports `cleaned_matches.csv`, figures and statistics. For exact historical reproduction, use the privately retained raw snapshot instead of the live URL in a local working copy.
2. Person 2: `05_model_training_corrected.ipynb`: upload the cleaned CSV to `/content/cleaned_matches.csv`. Run in order. It generates `/content/model_features.csv` and evaluation exports. The corrected export cell has no saved execution count; the final empty cell is intentionally empty.
3. Person 3: `Person_3_Experimental_Analysis_Clean.ipynb`: upload the same cleaned CSV and the original privately retained `person 2.zip` to `/content/`. Alternatively construct a ZIP named `person 2.zip` containing the Person 2 generated `model_features.csv` (the reference feature check reads that member). Run in order. Outputs go to `/content/person3_clean_results`.

Dependencies are listed in `requirements.txt` (unpinned compatibility list, not a tested lockfile). Colab supplies `google.colab`. Recorded Person 3 environment: Python 3.13.18, NumPy 2.4.6, pandas 2.2.3, scikit-learn 1.6.1, SciPy 1.16.3, matplotlib 3.10.0, seaborn 0.13.2, statsmodels 0.15.0, as recorded in the prior package. These versions have not been independently installation-tested. Person 3 reports successful Colab execution; a restarted runtime is not established. No notebook was rerun for this packaging pass.
