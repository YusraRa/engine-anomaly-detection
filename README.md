# Early Fault Detection in Turbofan Engines (NASA C-MAPSS)

Unsupervised anomaly detection on run-to-failure sensor data from 100 simulated turbofan engines. The goal is to flag sustained degradation before failure while ignoring single-cycle sensor noise.

> Course project, Big Data (Dr. Louis Shekhtman), MA in Information Science, Bar-Ilan University, 2024/25. Group project. See [Team and contributions](#team-and-contributions).

## Data

NASA C-MAPSS turbofan degradation data, subset **FD001** (training file `train_FD001.txt`): 100 engines, 20,631 engine-cycles, 3 operating settings and 21 sensors per cycle. FD001 has one operating condition and one fault mode. Each engine runs until failure (128–362 cycles).

Source: A. Saxena and K. Goebel (2008), *Turbofan Engine Degradation Simulation Data Set*, NASA Ames Prognostics Data Repository. Catalog entry: <https://catalog.data.gov/dataset/cmapss-jet-engine-simulated-data>. Put the file in `data/train_FD001.txt`; it is not included in this repository.

## Method

1. **Sensor selection.** 6 constant or near-constant sensors (std < 1% of the median sensor std) were dropped, leaving 15.
2. **Time-aware features.** For each engine and sensor:
   - deviation from the engine's own healthy baseline (its first 10% of cycles, z-scored);
   - 10-cycle rolling mean;
   - cycle-to-cycle rate of change.

   This gives 45 features, plus the 15 raw sensors, for 60 standardized features in total.
3. **Detectors.** Isolation Forest (36 configurations) and Local Outlier Factor (9 configurations) were compared. An earlier version without time features (PCA + Isolation Forest / DBSCAN) flagged isolated spikes. DBSCAN flagged almost everything, so it was dropped.
4. **Sustained-anomaly filter.** Raw per-cycle flags are kept only when they form runs of at least 3 anomalous cycles (gaps of up to 2 cycles allowed) in the second half of an engine's life.
5. **Unsupervised scoring.** A weighted score (rewarding early detection, penalising alert volume above 15% of cycles and engine coverage above 50%) was used to select the model. A separate validation check asked whether anomalies become more frequent later in an engine's life.

## Results

| | |
|---|---|
| Selected model | LOF, `n_neighbors=20`, `contamination=0.12` |
| Engines flagged | 37 of 100 |
| Anomalies in first half of life | 0 (by construction, see the filter) |
| Mean position of flagged cycles | 0.69 of engine life |
| Selection score / validation score | 0.52 / 0.72 |

![LOF results summary](figures/lof_results_summary.png)
![Engine 2 timeline with flagged cycles](figures/engine2_timeline.png)

## Limitations and next steps

These matter for interpreting the numbers above:

- **Hindsight in the filter and metrics.** "Position in engine life" divides by each engine's final (failure) cycle, which is only known after the engine fails. The filter and scores are therefore a retrospective analysis and cannot run as-is on live data. A deployable version would use cycles since start, or drift from the engine's own baseline.
- **Coverage.** Every FD001 engine runs to failure, so flagging 37 of 100 means 63 failing engines got no sustained warning. The scoring function penalises flagging more than half the engines, which pushes model selection toward fewer alerts.
- **Labels are available.** Because the training engines run to failure, remaining useful life (RUL) can be computed exactly for every cycle. The natural next step is to evaluate against it (detection lead time, false-alarm rate on early-life cycles) instead of relying on a hand-built unsupervised score.
- Scaler and detectors were fit on all 100 engines, with no held-out engines. Only FD001 (one condition, one fault mode) was used.

## Report

The full project report is [report.pdf](report.pdf). It was written from an earlier run, so some numbers differ (for example LOF with 15 neighbors, a 0.63 validation score, and 12 sensors removed where the code removes 6). The notebook's numbers above are final.ject report is [report.pdf](report.pdf). It was written from an earlier run, so some numbers differ (for example LOF with 15 neighbors, a 0.63 validation score, and 12 sensors removed where the code removes 6). The notebook's numbers above are final.

## How to run

Python 3 with `numpy`, `pandas`, `scikit-learn`, `matplotlib` (see `requirements.txt`). Place the data file as above and run `engine_anomaly_detection.ipynb` top to bottom (CPU, a few minutes).

## Team

Team project by **Haya Abo Salook**, **Shahd Jaber** and **Yusra Rayyan**. All three contributed to the code, the analysis and the report.