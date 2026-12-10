
# Predictive Maintenance of Industrial Bearings Using NASA IMS Vibration Data

CS505 – Data Mining  
Southeast Missouri State University  
Fall 2026

## Project Overview

This project compares two unsupervised anomaly detection methods, Isolation Forest and Principal Component Analysis (PCA) reconstruction error, to characterize changes in industrial bearing vibration patterns using the NASA IMS Bearings dataset.

The project uses statistical and spectral vibration features, chronological model fitting and calibration, anomaly score visualization, and comparative analysis of monitoring alerts.

## Research Question

How do Isolation Forest and PCA reconstruction-error methods characterize changes in bearing vibration patterns when trained on an early-run reference period?

## Dataset

The original dataset is available through NASA Open Data:

[NASA IMS Bearings Dataset](https://data.nasa.gov/dataset/ims-bearings)

The dataset contains 9,464 timestamped vibration recordings across three experimental runs. For this study, 300 recordings were selected from each run, resulting in 900 recordings for feature extraction and analysis.

The original raw dataset is not included in this repository.

## Methodology

- Chronological recording inventory and data validation
- Extraction of seven statistical and spectral features per sensor channel
- Exploratory visualization of vibration RMS trends
- Bearing-specific Isolation Forest and PCA reconstruction-error models
- Chronological partitioning:
  - 15% model fitting
  - 5% threshold calibration
  - 80% monitoring
- Alert thresholds based on the 99th percentile of calibration scores
- Comparison of alert rates and agreement using the Jaccard coefficient
- Documentation of experimental settings and reproducibility information

## Key Results

| Experimental Run | Isolation Forest Alert Rate | PCA Alert Rate |
|---|---:|---:|
| Set 1 | 49.27% | 63.44% |
| Set 2 | 42.81% | 33.85% |
| Set 3 | 51.67% | 56.15% |

Neither method consistently generated more alerts across all experimental runs.

Bearing-level comparisons also demonstrated that similar alert rates do not necessarily indicate strong agreement between the methods.

The findings suggest that Isolation Forest and PCA reconstruction error may provide complementary information about departures from early-run vibration behavior.

## Getting Started

The complete experimental workflow is available in:

[CS505_Predictive_Maintenance.ipynb](CS505_Predictive_Maintenance.ipynb)

The notebook was developed and executed using Google Colab and Python.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/avenpacha/CS505-Predictive-Maintenance/blob/main/CS505_Predictive_Maintenance.ipynb)

To reproduce the experiment:

1. Download the original NASA IMS Bearings dataset.
2. Open the notebook in Google Colab.
3. Mount Google Drive and configure the project directory.
4. Place the original IMS.zip archive in the project's data/raw directory.
5. Execute the notebook sections in chronological order.

The notebook includes dependency installation instructions and saves processed features, visualizations, comparative results, and experiment metadata to the configured project directory.

## Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- SciPy
- Scikit-learn
- Matplotlib
- Seaborn
- GitHub Actions

## Limitations

The experiment uses a subset of three laboratory test runs and assumes that early-run observations represent reference vibration behavior.

The absence of independently verified recording-level fault labels prevents conclusions about diagnostic accuracy, false-alarm rates, or failure prediction.

The configured waveform sampling frequency also requires further verification against the original dataset documentation.

## Contributors

| Team Member | Project Contributions |
|---|---|
| Frank Hanagan | Experimental reproducibility and data provenance |
| Akram Hussan | Interpretation, limitations, and conclusions |
| Maruthi Jampani | Dataset preparation, feature engineering, exploratory analysis, and literature review |
| Aven Pacha Pinto | Anomaly score visualization, comparative analysis, and repository integration |
| Clayton Jace Roy | Experimental design and anomaly detection models |

## Repository Synchronization

This repository uses GitHub Actions to synchronize approved project files from the team's shared Google Drive environment.
