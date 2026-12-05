# Team handoffs

Each notebook depends on files the previous one saves. Agree on these formats **early**. If a format changes, update this page and tell the team.

Anything marked **TEAM DECISION** is still open. Fill it in once the team agrees.

## Who owns what

| Notebook | Owner | Report section | Reads | Writes |
|---|---|---|---|---|
| `01_intro_descriptive_stats.ipynb` | Member 1 | Introduction, references | raw combined CSV | figures |
| `02_data_preparation.ipynb` | Member 2 | Data understanding & preprocessing | raw combined CSV | prepared datasets (below) |
| `03_baseline_rnn_lstm.ipynb` | Member 3 (Todd) | Methodology | prepared datasets | predictions: persistence, SimpleRNN, LSTM |
| `04_gru_evaluation.ipynb` | Member 4 | Results & discussion | prepared datasets, all predictions | GRU predictions, metrics table, comparison charts |
| `05_heavy_pollution_inputs_winter.ipynb` | Member 5 | Abstract, conclusions, limitations | prepared datasets, all predictions | RQ2–RQ4 tables and figures |

---

## Handoff 1: Member 2 → Members 3, 4, 5 (prepared datasets)

Saved in `data/processed/`. Because `data/` is gitignored, every member re-runs notebook 02 locally to create these files. That keeps everyone on identical data.

**TEAM DECISIONS:**

| Decision | Choice |
|---|---|
| Train period | `____` to `____` |
| Validation period | `____` to `____` |
| Test period (must contain the Dec 2016 – Feb 2017 winter for RQ4) | `____` to `____` |
| Lookback window (hours of history per sample) | `____` |
| Horizons | 1, 24, 48, 72 h |
| Missing-value method | `____` |
| Scaler (MinMax / Standard), fit on train only | `____` |
| Features in the "full" input set | `____` |
| One model for all stations, or one per station? | `____` |

**Files** (suggested; edit if the team prefers something else):

- `data/processed/sequences_<featureset>.npz`, containing:
  - `X_train, X_val, X_test`: shape `(samples, lookback, n_features)`
  - `y_train, y_val, y_test`: shape `(samples, 4)` = PM2.5 at t+1, t+24, t+48, t+72 (scaled)
  - `meta_test`: for each test sample, its station and issue time *t* (needed to line predictions up with dates)
  - `<featureset>` is e.g. `pm25only`, `full`. Member 5 needs at least two of these for RQ3.
- `data/processed/scaler_pm25.pkl`: the scaler for PM2.5 only, so models can convert predictions back to µg/m³.

Rule: windows must never cross from one station into another, or across a split boundary.

---

## Handoff 2: Members 3 & 4 → Members 4 & 5 (predictions)

One CSV per model in `results/predictions/`, all in **µg/m³ (unscaled)**, **test set only**, same rows for every model.

`results/predictions/<model>.csv`, where `<model>` is `persistence`, `simplernn`, `lstm` or `gru`:

| column | meaning |
|---|---|
| `station` | station name |
| `issue_time` | time *t* the forecast is made |
| `horizon` | 1, 24, 48 or 72 |
| `target_time` | `issue_time + horizon` hours |
| `y_true` | actual PM2.5 at `target_time` |
| `y_pred` | forecast PM2.5 |

These are small enough to commit, so others can pull them without retraining.

---

## Handoff 3: Member 4 → Member 5 (metrics)

`results/metrics.csv` with columns: `model, horizon, MAE, RMSE`.
