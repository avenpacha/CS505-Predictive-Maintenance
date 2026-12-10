
# Predictive Maintenance of Industrial Bearings Using NASA IMS Vibration Data

**Course:** CS505 – Data Mining  
**Institution:** Southeast Missouri State University  
**Semester:** Fall 2026

## Viewing the Results

The complete experimental workflow is available in the following notebook:

[CS505_Predictive_Maintenance.ipynb](CS505_Predictive_Maintenance.ipynb)

The notebook includes saved execution outputs, allowing readers to review the analysis without downloading the full raw dataset or rerunning the experiment.

Readers who wish to execute the notebook can download a copy from this repository and upload it to their own Google Colab environment.

## Project Overview

Industrial bearings are important components of rotating machinery, and changes in vibration behavior may indicate changes in equipment condition.

This project compares two unsupervised anomaly detection methods, Isolation Forest and Principal Component Analysis (PCA) reconstruction error, using the NASA IMS Bearings dataset.

The project combines statistical and spectral feature extraction, exploratory vibration analysis, chronological model fitting and calibration, anomaly score visualization, and comparative analysis of monitoring alerts.

## Research Question

How do Isolation Forest and PCA reconstruction-error methods characterize changes in bearing vibration patterns when trained on an early-run reference period?

## Dataset

The original dataset is publicly available through NASA Open Data:

[NASA IMS Bearings Dataset](https://data.nasa.gov/dataset/ims-bearings)

The dataset contains 9,464 timestamped vibration recordings across three experimental runs. For this study, 300 recordings were selected at evenly spaced chronological indices from each run, resulting in 900 recordings for feature extraction and analysis.

| Experimental Run | Source Recordings | Selected Recordings | Sensor Channels |
|---|---:|---:|---:|
| Set 1 | 2,156 | 300 | 8 |
| Set 2 | 984 | 300 | 4 |
| Set 3 | 6,324 | 300 | 4 |
| **Total** | **9,464** | **900** | — |

The original raw dataset is not included in this repository due to its size. The processed feature dataset is provided.

## Methodology

### Data Preparation and Feature Engineering

The original vibration recordings were organized chronologically, and selected recordings were checked for valid numerical values and sensor channel configurations.

Seven statistical and spectral features were extracted for each available sensor channel:

- Root mean square (RMS)
- Standard deviation
- Peak-to-peak amplitude
- Crest factor
- Skewness
- Pearson kurtosis
- Spectral centroid

### Experimental Design

Separate anomaly detection models were fitted for each bearing within each experimental run.

The first 20% of each run was treated as an assumed reference period, with the remaining 80% reserved for monitoring.

| Experimental Partition | Percentage | Recordings per Run |
|---|---:|---:|
| Model fitting | 15% | 45 |
| Threshold calibration | 5% | 15 |
| Monitoring | 80% | 240 |

Feature standardization was fitted using only the model-fitting observations and applied to the calibration and monitoring observations.

### Anomaly Detection Models

**Isolation Forest**

- 500 trees per model
- Random seed of 42
- Anomaly scores calculated by negating the scikit-learn `score_samples()` output
- Higher anomaly scores indicate greater abnormality

**PCA Reconstruction Error**

- Retains at least 95% of the variance in the fitting data
- Uses mean squared reconstruction error as the anomaly score

Bearing- and model-specific alert thresholds were established using the 99th percentile of calibration scores.

The models were compared using temporal anomaly score patterns, monitoring alert rates, and alert agreement measured by the Jaccard coefficient.

## Key Results

Each experimental run contained 960 bearing-level monitoring observations per method.

| Experimental Run | Isolation Forest Alerts | Isolation Forest Rate | PCA Alerts | PCA Rate |
|---|---:|---:|---:|---:|
| Set 1 | 473 | 49.27% | 609 | 63.44% |
| Set 2 | 411 | 42.81% | 325 | 33.85% |
| Set 3 | 496 | 51.67% | 539 | 56.15% |

PCA reconstruction error generated higher alert rates in Sets 1 and 3, while Isolation Forest generated a higher alert rate in Set 2.

Neither method consistently generated more alerts across all experimental runs.

### Bearing-Level Comparison

![Comparison of anomaly alert rates by experimental run and bearing](results/figures/comparative_alert_rates.png)

Similar alert rates did not necessarily indicate strong agreement between the models. For example, in Set 3, Bearing 1, Isolation Forest and PCA produced alert rates of 37.92% and 37.50%, respectively, but their Jaccard coefficient was only 0.3212.

The findings suggest that the two methods may provide complementary information about departures from early-run vibration behavior.

Higher alert rates do not necessarily indicate better anomaly detection performance, and agreement between the models does not establish the presence of actual bearing faults.

## Repository Structure

| File or Directory | Description |
|---|---|
| `CS505_Predictive_Maintenance.ipynb` | Complete experimental workflow, documentation, and saved execution outputs |
| `data/processed/ims_features_limit_300.csv` | Processed statistical and spectral vibration features |
| `results/figures/` | Exploratory RMS plots, anomaly score visualizations, and comparative alert-rate chart |
| `results/descriptive_model_comparison.csv` | Run-level anomaly detection comparison |
| `results/bearing_model_comparison.csv` | Bearing-level anomaly detection comparison |
| `results/model_alert_agreement.csv` | Alert overlap and Jaccard coefficients |
| `results/experiment_manifest.json` | Experiment settings, software versions, dataset provenance, and saved artifact checksums |
| `.github/workflows/sync-google-drive.yml` | Automated Google Drive synchronization workflow |
| `.gitignore` | Repository file exclusion rules |
| `README.md` | Project overview and execution instructions |

## Getting Started

The generated figures and comparative analysis tables are available in the [results](results/) directory.

### Reproducing the Experiment

The notebook was developed and executed using Python and Google Colab.

1. Download the original [NASA IMS Bearings Dataset](https://data.nasa.gov/dataset/ims-bearings).
2. Create a project folder in Google Drive.
3. Create a `data/raw/` subdirectory within the project folder.
4. Upload the original `IMS.zip` archive to `data/raw/`.
5. Download a copy of the notebook from this repository and upload it to your own Google Colab environment.
6. Update the project directory (`ROOT`) in Section 1 and the processed feature file path (`PROC_DATA_PATH`) in Section 7 to match your Google Drive location.
7. Execute Sections 1–10 sequentially.
8. Review the interpretation, limitations, and conclusions in Section 11.

The notebook includes dependency installation instructions and generates the processed features, figures, comparative analysis tables, and experiment manifest.

## Notebook Organization

| Section | Description |
|---|---|
| 1 | Connect Google Drive and initialize the environment |
| 2 | Locate and verify the original NASA dataset |
| 3 | Extract and inventory the source recordings |
| 4 | Inspect recording timestamps and sensor channels |
| 5 | Engineer time-domain and frequency-domain features |
| 6 | Explore vibration trends |
| 7 | Fit unsupervised anomaly detection models |
| 8 | Visualize anomaly scores over time |
| 9 | Compare anomaly alert behavior |
| 10 | Save experiment settings and reproducibility information |
| 11 | Interpretation, limitations, and final project integration |

## Technologies Used

- Python
- Google Colab
- Google Drive
- NumPy
- Pandas
- SciPy
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib
- GitHub Actions

## Experimental Reproducibility

The experiment manifest records information supporting experimental reproducibility, including:

- Original dataset source
- Dataset archive filename and SHA-256 checksum
- Experiment settings
- Random seed
- Software environment versions at manifest generation
- Saved result file sizes and SHA-256 checksums
- Manifest generation timestamp

The manifest is available at:

[experiment_manifest.json](results/experiment_manifest.json)

Git commit identification is supported when the manifest code is executed within a Git repository. Execution in Google Colab may instead record an untracked session.

## Strengths and Limitations

The chronological experimental design separates model fitting, threshold calibration, and monitoring, allowing both anomaly detection methods to be compared using the same monitoring observations.

The main limitations of the study include:

- The analysis uses a sampled subset of 900 recordings rather than the full dataset.
- Early-run observations are assumed to represent reference behavior but are not independently verified as healthy.
- Subsampling may miss short-duration changes.
- The configured waveform sampling frequency requires further verification against the original dataset documentation.
- Verified recording-level fault labels are unavailable.
- Results from laboratory experiments may not generalize directly to industrial equipment.

Consequently, the study characterizes changes in vibration patterns and anomaly alert behavior rather than establishing diagnostic accuracy, failure prediction, or remaining useful life.

## Future Work

Future research could extend this study by:

- Analyzing the complete dataset.
- Evaluating sensitivity to reference periods and alert thresholds.
- Verifying the waveform sampling frequency.
- Validating alerts against documented fault events.
- Evaluating the methods on independent bearing datasets and operating conditions.

## Contributors

| Team Member | Contributions |
|---|---|
| Frank Hanagan | Experimental reproducibility, data provenance, and artifact tracking |
| Akram Hussan | Interpretation, strengths and limitations, conclusions, and project integration |
| Maruthi Jampani | Environment setup, dataset preparation, feature engineering, exploratory analysis, and literature review |
| Aven Pacha Pinto | Anomaly score visualization, comparative model analysis, and repository integration |
| Clayton Jace Roy | Experimental design, Isolation Forest, and PCA reconstruction-error models |

All team members contributed to the final project report and recorded presentation.

## Repository Synchronization

This repository uses GitHub Actions to automatically synchronize selected project files from the team's shared Google Drive environment.

The synchronization workflow supports maintaining an up-to-date repository containing the project notebook, processed features, experimental figures, comparative analysis tables, and reproducibility documentation.

## Acknowledgments

The original IMS Bearings dataset was developed by the University of Cincinnati and is available through NASA Open Data.

This project was completed as part of CS505 – Data Mining at Southeast Missouri State University.
