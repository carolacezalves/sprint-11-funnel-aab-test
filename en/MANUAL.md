# Execution guide — Funnel and A/A/B test

1. From the repository root, install the dependencies with `python -m pip install -r requirements.txt`.
2. Obtain the original exercise file from an authorised source. Place the tab-delimited `logs_exp_us.csv` in `data/raw/`.
3. Open the [notebook](notebooks/sprint_11_funnel_aab.ipynb) in VS Code or Jupyter, select the project’s Python environment and run all cells.

The funnel distinguishes event reach from chronological progression. Experiment rates are among active users in each group during the observation window. The primary decision rule uses Holm across all 20 tests at α = 0.05.
