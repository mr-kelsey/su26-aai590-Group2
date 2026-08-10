# Deliverables

PDF renderings of the core notebooks and scripts, one per course element, for
readers who want the code without cloning the repo. The source of truth is
always the file in the repo; these are generated from it.

| PDF | Source | Course element |
|---|---|---|
| `advan_by_the_hour.pdf` | `notebooks/advan_by_the_hour.ipynb` | Exploratory Data Analysis |
| `model_gnn.pdf` | `notebooks/model_gnn.ipynb` | Model Training |
| `build_silver.pdf` | `pipeline/build_silver.py` | Data Cleaning |
| `build_gold.pdf` | `pipeline/build_gold.py` | Model/Pipeline Design and Building |
| `tier1_gbm.pdf` | `src/eia_pipeline/nowcast/models/tier1_gbm.py` | Model Training |
| `tier2_stgnn.pdf` | `src/eia_pipeline/nowcast/models/tier2_stgnn.py` | Model Training and Optimization |
| `run_ablation_seeds.pdf` | `scripts/run_ablation_seeds.py` | Model Optimization |
| `effects.pdf` | `src/eia_pipeline/nowcast/effects.py` | Model/Pipeline Analysis and Discussion |
| `tier3_venue.pdf` | `src/eia_pipeline/nowcast/tier3_venue.py` | Model/Pipeline Analysis and Discussion |
| `game_dollars.pdf` | `src/eia_pipeline/nowcast/game_dollars.py` | Model/Pipeline Analysis and Discussion |

Regenerate the notebook PDFs with `jupyter nbconvert --to webpdf` (needs
`nbconvert` and `playwright` with Chromium installed). The script PDFs are
syntax-highlighted with Pygments and printed to PDF through the same Chromium.
