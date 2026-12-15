# Dengue outbreaks and climate in Minas Gerais

Final project for the Data Mining course (Information Systems, Federal University of Uberlândia).

The question: do weekly climate variables help predict dengue outbreaks in the municipalities of Minas Gerais, beyond what recent cases and the time of year already tell? Two random forest classifiers are compared, with and without climate variables, and the gain is measured separately for three climate groups.

The paper (in Portuguese) is in `paper/`.

## Main result

On the test period (2022–2024), predicting whether a municipality will be in an outbreak 4 weeks ahead:

| Model | Average precision |
|---|---|
| Persistence baseline | 0.560 |
| Random forest without climate | 0.813 |
| Random forest with climate | 0.821 |

The climate gain is small but positive in all three climate groups, and largest in the tropical one (+0.018).

## Data

The project uses the public dataset from the Infodengue-Mosqlimate Dengue Forecasting Sprint 2024 (CC BY 4.0):

> Mosqlimate Project. *Full dataset for dengue forecasting in Brazil for Infodengue-Mosqlimate sprint 2024*. Zenodo, 2024. https://zenodo.org/records/13328231

Download `infodengue_sprint_24-25.zip`, extract it and place these files in `data/raw/`:

- `dengue.csv.gz`
- `climate.csv.gz`
- `environ_vars.csv.gz`
- `IBGE_POPTCU.csv.gz`

The `data/` folder is not tracked by git.

## How to run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then run the notebooks in order:

1. `notebooks/01_data_prep.ipynb` – cleaning, merging and checks; saves `data/processed/dengue_mg.parquet`
2. `notebooks/02_eda.ipynb` – exploratory analysis and figures
3. `notebooks/03_model.ipynb` – outbreak definition, features, hyperparameter analysis, models and bootstrap

`notebooks/00_exploration.ipynb` is the first exploration of the data, kept as a record.

All random steps use a fixed seed (42), so the results should match the paper.

## Structure

```
data/raw/          raw files (not tracked)
data/processed/    processed dataset (not tracked)
figures/           figures used in the paper
notebooks/         analysis notebooks
paper/             paper (PDF, in Portuguese)
```