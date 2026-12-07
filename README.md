# Meteorological Station Data Quality Assessment

## Authors

- Deniss Palgi
- Ellinor Usai
- Tarmo Treial

## Project overview

This project explores automated methods for identifying suspicious measurements in meteorological station data, specifically temperature data across Estonia's 25 weather stations. Our goal is to improve the usability of weather observations by detecting missing, physically implausible, and anomalous temperature measurements. 

## Dataset

We use hourly meteorological observations from 25 Estonian weather stations, focusing on air temperature measurements from 2023 to 2025.

Data source: Estonian Environment Agency https://www.ilmateenistus.ee/kliima/ajaloolised-ilmaandmed/

## Methods

Our system currently utilises three types of quality checks:

- **Baseline checks:** Identify missing temperature values and temperatures outside the range of −40°C to +40°C.
- **Isolated-spike detection:** Compare a measurement with its neighboring observations to detect sudden anomalies.
- **Persistent-offset detection:** Identify periods of suspicious temperature measurements bounded by large changes in opposite directions.

The system's methods were evaluated by injecting artificial errors into our dataset of existing observations and calculating precision, recall and F1-scores.

## Files

- `IDS2026_HW10.ipynb` — Data preparation, detection methods, experiments, evaluation and visualizations.
- `experiments_extended.ipynb` — Further work refining the methods
- `f_kliima_tund20261129205537.csv` — Original meteorological observations (must be obtained [separately](https://www.ilmateenistus.ee/kliima/ajaloolised-ilmaandmed/) if not included in the repository).
- `final_analysis.ipnyb` — Final analysis on how the system works 

## Reproducing the analysis

1. Obtain the meteorological dataset from the data source and save it in the same directory as the notebook, using the filename above.
2. Install Python, Jupyter Notebook or JupyterLab, and the required libraries: pandas, NumPy and Matplotlib.
3. Open `IDS2026_HW10.ipynb` in Jupyter.
4. Restart the kernel and run all cells in order to reproduce the data preparation, experiments, evaluation and figures.
5. Do the same for the other notebooks.

## Current results and limitations

The combined method successfully identifies most simulated large temperature spikes and larger persistent offsets. The system however struggles when it comes to smaller spikes and drifts, as they can blend into the natural variation. 

As our evaluation uses artificial errors rather than verified real sensor faults, so the results do not guarantee equivalent performance on real faulty measurements.

## Future plans

There would be value in expanding the the system to other variables such as windspeed, so it could eventually serve as a control system for all the measurements gotten from the stations. Additionally expanding the pairing of stations from just one reference station to multiple nearby reference stations would make it harder for one faulty reference station to trigger large amounts of false alarms. Making the thresholds adaptive, to fit the specific seasons would also be a major help, to prevent false alarms in seasons with more volatile weather.
We plan to improve the detection of smaller errors and gradual drift, expand the evaluation to additional error scenarios, and prepare the final project poster.
