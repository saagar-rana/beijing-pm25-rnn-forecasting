# Roadmap

This is a map, not a solution. Each phase names the notebook and team member it belongs to; file formats passed between members are in [TEAM_HANDOFFS.md](TEAM_HANDOFFS.md). Each phase lists what to build, the questions you should be able to answer before moving on, and the traps to watch for. Write the code yourself; bring questions to Claude when you're stuck.

Tick the boxes as you go.

---

## Phase 1: Understand the data (`01_intro_descriptive_stats.ipynb`, Member 1)

- [ ] Load `Beijing_PM25_Combined.csv`, check shape, dtypes, and that `datetime` is a real datetime
- [ ] Count missing values per column and per station
- [ ] Plot PM2.5 over time for one station, then compare a few stations
- [ ] Look at seasonality: average PM2.5 by month, and by hour of day
- [ ] Look at the distribution of PM2.5 (is it skewed? what does that mean for your loss function?)
- [ ] Check correlations between PM2.5 and the other variables
- [ ] Count how many days have a daily mean above 150 µg/m³ (this is RQ2's "heavy pollution" event)

**You should be able to answer:** Which months are worst? Are missing values scattered or in long gaps? How rare are heavy pollution days? Which inputs look most related to PM2.5?

---

## Phase 2: Clean and prepare (`02_data_preparation.ipynb`, Member 2)

- [ ] Decide how to fill missing values (look up: forward fill vs. linear interpolation, and why you must do it *per station*)
- [ ] Turn `wd` (text) into numbers. Think about why 16 one-hot columns or sin/cos of the angle might each be reasonable
- [ ] Consider cyclical time features (hour, month) with sin/cos
- [ ] Split **by time**, not randomly. Proposal implies train on 2013–2016, test on the 2016–2017 winter (RQ4). Pick the exact cut dates and write them down
- [ ] Scale features. Fit the scaler on the **training set only**

**Traps:**
- Random train/test split on time series leaks the future into training
- Fitting the scaler on all data also leaks
- Interpolating across station boundaries mixes two different time series

---

## Phase 3: Windows and a baseline (`03_baseline_rnn_lstm.ipynb`, Member 3)

- [ ] Write a function that turns a series into (input window, target) pairs. Inputs: the past *N* hours. Target: PM2.5 at *t + h* for h in {1, 24, 48, 72}
- [ ] Make sure no window crosses from one station into another
- [ ] Build the **persistence baseline**: "the forecast for t + h is the value at t." Compute its MAE and RMSE for each horizon
- [ ] (Optional) a second baseline: same hour yesterday

**You should be able to answer:** What shape is your X array, and what does each axis mean? How bad is persistence at 72 h compared with 1 h?

This baseline is the bar every RNN has to clear (RQ1).

---

## Phase 4: RNN models (SimpleRNN + LSTM: `03`, Member 3 · GRU: `04_gru_evaluation.ipynb`, Member 4)

Start small: one station, PM2.5 history only.

- [ ] SimpleRNN → LSTM → GRU, same window and horizon, compare
- [ ] Use a validation set and `EarlyStopping`
- [ ] Plot training vs. validation loss: is it overfitting?
- [ ] Inverse-transform predictions back to µg/m³ before computing errors
- [ ] Compare each model's error at each horizon with persistence

Then scale up: all stations, more horizons.

**Decision to make:** one model per horizon, or one model that outputs all four horizons at once? Both are defensible. Pick one and justify it in the report.

---

## Phase 5: Answer the research questions (RQ1: `04`, Member 4 · RQ2–RQ4: `05_heavy_pollution_inputs_winter.ipynb`, Member 5)

- [ ] **RQ1:** Table and plot of error vs. horizon for each model and persistence. Where do the lines cross?
- [ ] **RQ2:** Turn forecasts into daily "heavy / not heavy" calls. Build a confusion matrix; report hit rate (recall) and false alarm rate
- [ ] **RQ3:** Ablation: train the same model with (a) PM2.5 only, (b) + pollutants, (c) + weather, (d) + neighboring stations. Compare
- [ ] **RQ4:** Error on the 2016–2017 winter vs. error on an earlier validation period

---

## Phase 6: Report (each member writes their section; Member 5 integrates)

- [ ] Save final figures to `results/figures/`
- [ ] Write up methods, results per RQ, limitations
- [ ] Clean notebooks so they run top to bottom

---

## Team code

Put shared helper functions (loading, windowing, metrics) in `src/` as `.py` files once they're stable, so every notebook imports the same version instead of copy-pasting.
