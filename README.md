# Forecasting PM2.5 Across Beijing with Recurrent Neural Networks

ADTA 5560: Recurrent Neural Networks for Sequence Data, final project (Fall 2026)

Team: Bhawana Timalsina, Sagar Rana, Todd Hesson, Mohana Sai Chiratla, David Jikong

## Goal

Forecast hourly PM2.5 concentrations at Beijing's 12 monitoring stations with RNN models (SimpleRNN, LSTM, GRU), and find out whether weather, other pollutants and neighboring stations improve the forecast.

## Research questions

1. **Horizon:** How accurately can an RNN forecast hourly PM2.5 1, 24, 48 and 72 hours ahead, and at what horizon does it stop beating a simple persistence forecast?
2. **Heavy-pollution alerts:** How well do the models flag heavy pollution days (daily mean above 150 µg/m³) 24 to 72 hours ahead, and how often do they raise false alarms?
3. **Inputs:** Do pollutant, weather and neighboring-station inputs improve accuracy beyond PM2.5's own history?
4. **Drift:** Does a model trained on 2013–2016 hold its accuracy in the 2016–2017 winter?

## Data

Beijing Multi-Site Air Quality data set, UCI Machine Learning Repository (Chen, 2017), DOI [10.24432/C5RK5G](https://doi.org/10.24432/C5RK5G), CC BY 4.0.

- 420,768 hourly rows (35,064 per station), March 1, 2013 to February 28, 2017
- 12 stations, 18 columns, about 2.1% of PM2.5 missing

The data files are not committed to git (see `.gitignore`). See [data/README.md](data/README.md) for how to get them.

## Project layout

```
beijing-pm25-rnn-forecasting/
├── data/
│   ├── raw/            UCI zip, plus Individual/ with the 12 station CSVs
│   └── processed/      Beijing_PM25_Combined.csv and anything you derive
├── docs/               proposal, roadmap (NEXT_STEPS.md)
├── notebooks/          numbered notebooks, run in order
├── src/                reusable Python code (functions you'll import into notebooks)
└── results/
    ├── figures/        saved plots for the report
    ├── models/         saved model weights (not committed)
    └── predictions/    test-set forecasts per model (committed, shared)
```

## Notebooks and owners

Run in order: each one uses files saved by the one before. The file formats passed between them are in [docs/TEAM_HANDOFFS.md](docs/TEAM_HANDOFFS.md).

| Notebook | Owner | Covers |
|---|---|---|
| `01_intro_descriptive_stats.ipynb` | Member 1 | Descriptive statistics, initial plots |
| `02_data_preparation.ipynb` | Member 2 | Combining, cleaning, scaling, sequences, splits |
| `03_baseline_rnn_lstm.ipynb` | Member 3 | Persistence baseline, Simple RNN, LSTM |
| `04_gru_evaluation.ipynb` | Member 4 | GRU, MAE/RMSE comparison by horizon (RQ1) |
| `05_heavy_pollution_inputs_winter.ipynb` | Member 5 | Heavy-pollution alerts (RQ2), inputs (RQ3), winter drift (RQ4) |

## Getting started

```powershell
cd beijing-pm25-rnn-forecasting
pip install -r requirements.txt
```

Then open your notebook in `notebooks/` in VS Code or Jupyter.

The plan of work is in [docs/NEXT_STEPS.md](docs/NEXT_STEPS.md).
