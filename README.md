# Meteorological Station Data Quality Assessment

## Authors

- Deniss Palgi
- Ellinor Usai
- Tarmo Treial

## Project overview

This project explores automated methods for identifying suspicious measurements in meteorological station data. Our goal is to improve the usability of weather observations by detecting missing, physically implausible, and anomalous temperature measurements.

## Dataset

We use hourly meteorological observations from 25 Estonian weather stations, focusing on air temperature measurements from 2023 to 2025.

Data source: Estonian Environment Agency.

## Methods

We currently use three types of quality checks:

- **Baseline checks:** Identify missing temperature values and temperatures outside the range of −40°C to +40°C.
- **Isolated-spike detection:** Compare a measurement with its neighboring observations to detect sudden anomalies.
- **Persistent-offset detection:** Identify periods of suspicious temperature measurements bounded by large changes in opposite directions.

We evaluate the methods by introducing artificial errors into existing observations and calculating precision, recall and F1-score.

## Files

- `IDS2026_HW10.ipynb` — Data preparation, detection methods, experiments, evaluation and visualizations.
- `f_kliima_tund20261129205537.csv` — Original meteorological observations (must be obtained separately if not included in the repository).

## Reproducing the analysis

1. Obtain the meteorological dataset from the data source and save it in the same directory as the notebook, using the filename above.
2. Install Python, Jupyter Notebook or JupyterLab, and the required libraries: pandas, NumPy and Matplotlib.
3. Open `IDS2026_HW10.ipynb` in Jupyter.
4. Restart the kernel and run all cells in order to reproduce the data preparation, experiments, evaluation and figures.

## Current results and limitations

The combined method successfully identifies most simulated large temperature spikes and persistent offsets. However, it struggles with smaller spikes and gradual sensor drift.

Our evaluation uses artificial errors rather than verified real sensor faults, so the results do not guarantee equivalent performance on real faulty measurements.

## Future work

We plan to improve the detection of smaller errors and gradual drift, expand the evaluation to additional error scenarios, and prepare the final project poster.
