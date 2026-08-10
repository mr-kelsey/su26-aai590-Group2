# Group 2 capstone project for AAI-590

This project is a part of the AAI-590 course in the Applied Artificial Intelligence Program at the University of San Diego (USD).

#### Installation

The pipeline is Python, managed with uv.

    git clone https://github.com/venue-economics/su26-aai590-group2.git
    cd su26-aai590-group2
    uv sync --extra model --extra dev --extra charts
    cp .env.example .env
    make test

The tests need no credentials: 60 run green on a fresh clone and 32 skip cleanly
because they check invariants on data artifacts (parquet panels, trained model
files) that live in S3 rather than in git. `make figures` rebuilds the report
figures and `make profile` rebuilds the data profile once the data layer is
configured in `.env`.

The website is an Astro app under `website/`:

    cd website
    npm install
    npm run dev

`npm run dev` expects `src/data/pois.json`, which carries licensed Advan data
and is fetched from S3 at build time (`npm run fetch-data`) rather than
committed. Without S3 access, the deployed site is the way to see it live.

#### Project Intro/Objective

The purpose of this project is to train a spatiotemporal graph neural network to
predict presence as a function of events in the city of San Francisco. Our goal
is to let an end user determine the foot traffic expected near their business on
a specific day, through a front end where they enter an address and a date. The
event schedule comes from a lookup table assembled from historical and announced
events spanning 2016 through 2026, with estimated attendance drawn from the
historical record. Weather enters the model from NOAA's hourly station record,
with hour-matched climatological averages standing in for dates beyond the
observed window.

We are seeking to answer two questions: what is an event actually worth to the
neighborhood around the event? and how does presence ripple outward from a major
event? To test this, we conduct a series of experiments in which we test whether
the dataset we compile is suitable for a spatiotemporal graph neural network.

To do so, we establish a naive baseline, and a gradient boosted machine in order
to determine how a model which is not informed by graph edges performs. We then
compare a series of graph neural networks with varying edge types, using an
ablation strategy to determine the effects of the edges, and comparing the
resulting models to the gradient boosted machine.

#### Partner(s)/Contributor(s)

* [Stephen Farmer](https://github.com/Jungleislander)
* [Johnathan Kelsey](https://github.com/mr-kelsey)
* [Lucas Young](https://github.com/Giant-Leap-ai)

#### Methods Used
* Inferential Statistics
* Machine Learning
* Deep Learning
* Data Visualization
* Cloud Computing
* Graph Neural Networks
* Temporal Disaggregation

#### Technologies
* Python
* PyTorch
* AWS
* DuckDB
* JavaScript
* Claude Code

#### Project Description

We compiled a dataset from a variety of private and public sources: anonymized,
aggregated foot traffic for 17,826 San Francisco points of interest purchased
through Advan (2020 through mid-2026, about 154.5M POI-hours), BART hourly
station arrivals, the Giants' home schedule and attendance, competing-event
calendars, NOAA hourly weather, and California tax receipts as the dollar
anchor. The data lands in a bronze/silver/gold medallion layout on S3 and is
queried locally with DuckDB; the modeling panel and its schema are documented in
`schemas/` and `docs/`.

To measure economic impact at neighborhood grain we divided the city in two
ways: a series of concentric rings around Oracle Park, and a citywide grid of
452 cells of 250m in which points of interest are grouped into their containing
cell. Both models are counterfactuals trained on event-free hours only, so the
residual on a game hour reads as the event's effect rather than a fitted
pattern. Effects are estimated as difference-in-differences with day-clustered
bootstrap inference, checked against a second venue in a crossover design, and
converted to dollars by temporally disaggregating quarterly tax receipts to
daily grain.

Roadblocks worth naming: the vendor foot-traffic panel thins across the window,
which inflates naive year-over-year comparisons and forced the effect estimates
onto the dense years; presence is not people and people are not dollars, so
every conversion factor is calibrated against an anchor rather than assumed; and
the graph structure turned out not to be identifiable at this sample size,
which we report as a finding rather than tuning around it.


#### Repository guide

Where each course element lives. The mapped modules also carry a
`Course element:` line at the top of their docstring, and `deliverables/`
holds a PDF of every file in this table plus both notebooks.

| Course element | Where it lives |
|---|---|
| Data Cleaning | `pipeline/build_silver.py` (Advan bronze to silver), `src/eia_pipeline/ingest/` (BART, CDTFA, MLB, OI, Advan landings), `src/eia_pipeline/transform/spatial_units.py` and `panel.py` (grid and panel assembly) |
| Exploratory Data Analysis | `notebooks/advan_by_the_hour.ipynb`, `src/eia_pipeline/eda/` (inventory, profile, charts), `docs/04_data_exploration.md`, `docs/07_data_profile.md` |
| Model/Pipeline Design and Building | `pipeline/build_gold.py` (gold spine), `src/eia_pipeline/transform/features.py` and `graph.py` (features and edge structures), `src/eia_pipeline/serve/` (deployment layer) |
| Model Training | `notebooks/model_gnn.ipynb`, `src/eia_pipeline/nowcast/models/tier1_gbm.py`, `src/eia_pipeline/nowcast/models/tier2_stgnn.py` |
| Model Optimization | `scripts/run_ablation_seeds.py` (edge ablation across seeds), the feature ablation and early-stopping logic inside the two model modules |
| Model/Pipeline Analysis and Discussion | `src/eia_pipeline/nowcast/effects.py` (difference-in-differences), `tier3_venue.py` (crossover check), `game_dollars.py` (dollar conversion), `docs/PIPELINE.md`, `docs/reports/model_report.html` and the twelve figures |

Layout of the repository:

| Path | What is in it |
|---|---|
| `README.md`, `LICENSE` | This file; GPL-3 |
| `Makefile`, `pyproject.toml`, `uv.lock`, `.env.example` | Environment, targets (`setup`, `test`, `lint`, `figures`, `profile`, `config`), configuration template |
| `config/sources.yaml` | Machine-readable registry of every data source with license and status |
| `schemas/` | The panel schema and the venue-geography crosswalk |
| `pipeline/` | The medallion builders: `build_silver.py`, `build_gold.py`, and their README |
| `src/eia_pipeline/` | The Python package: `ingest/` (source landings), `transform/` (grid, panel, features, graph), `eda/` (inventory, profile, charts), `calibrate/` (BART attendance, spend velocity), `nowcast/` (models, effects, dollars), `serve/` (SageMaker deployment and 2026 serving spine), `settings.py`, `io.py`, `run_all.py` |
| `scripts/` | Runnable entry points for the ablations and tier comparison |
| `tests/` | 92 tests; 60 run without data, 32 verify invariants on data artifacts and skip without them |
| `notebooks/` | The two analysis notebooks, committed with outputs |
| `deliverables/` | PDF renderings of the core notebooks and scripts (see `deliverables/README.md`) |
| `docs/` | The numbered project docs (overview, acquisition, modeling, decisions log, exploration, access, runbook, data profile), `PIPELINE.md` (the end-to-end map), and `reports/` (model report and figures) |
| `tasks/` | The scoped first task and its findings, kept as the project record |
| `website/` | The Astro front end: address and date in, banded foot-traffic forecast out, calling the deployed model |

#### License
GNU GENERAL PUBLIC LICENSE Version 3

#### Acknowledgments

Thanks to our professors in the USD Applied Artificial Intelligence program for
their guidance through the capstone, and to the maintainers of the public data
this project stands on: BART's ridership reports, the CDTFA, Opportunity
Insights, and NOAA.
