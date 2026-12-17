# PostFire HydroHazard Iran

**A GeoAI Research Project for Rainfall-Triggered Post-Fire Debris-Flow Initiation Prediction**

## Project Overview

Wildfires can significantly alter the hydrological and geomorphological characteristics of watersheds. After a fire, changes in vegetation cover, soil properties, and surface conditions may increase runoff and sediment mobilization during subsequent rainfall events.

This project aims to develop a geospatial artificial intelligence (GeoAI) framework for estimating the likelihood of **rainfall-triggered post-fire debris-flow initiation** at the watershed and sub-watershed scale.

The initial geographical focus is Iran, with particular attention to mountainous and fire-prone regions where suitable historical fire, rainfall, terrain, and hydrological data can be identified.

The project combines remote sensing, terrain analysis, precipitation data, soil information, and machine learning to investigate post-fire hydrological hazards.

## Research Objective

The primary research question is:

> Can geospatial and environmental variables be used to estimate the likelihood of debris-flow initiation in burned watersheds during subsequent rainfall events?

The proposed framework will investigate the relationship between:

- Rainfall characteristics and accumulation.
- Burn severity and vegetation loss.
- Terrain morphology and watershed characteristics.
- Soil properties.
- Historical post-fire debris-flow observations.

## Project Scope

### Included

- Identification and characterization of burned watersheds.
- Burn severity estimation using satellite imagery.
- Extraction of terrain and hydrological characteristics.
- Integration of rainfall and soil information.
- Watershed-level feature engineering.
- Machine learning-based debris-flow initiation likelihood estimation.
- Spatial and temporal model evaluation.
- Geospatial visualization of model outputs.

### Outside the Initial Scope

The initial version focuses on **debris-flow initiation likelihood**.

It does not attempt to directly predict:

- Debris-flow runout paths.
- Flood inundation extent.
- Flow depth or velocity.
- Discharge hydrographs.
- Exact locations of future debris-flow initiation.

These are separate modeling problems that require additional data and specialized methods.

## Methodology

The proposed workflow consists of the following stages:

1. **Data Collection:** Acquire fire, satellite imagery, precipitation, terrain, soil, and historical event data.

2. **Watershed Delineation:** Derive watershed and sub-watershed boundaries using digital elevation models (DEMs).

3. **Burn Severity Analysis:** Use pre-fire and post-fire satellite imagery to calculate burn severity indicators such as dNBR.

4. **Feature Engineering:** Extract and aggregate environmental variables at the watershed level.

5. **Label Preparation:** Build an event inventory distinguishing observed, modeled, and uncertain records.

6. **Model Development:** Train and compare CPU-friendly machine learning models.

7. **Model Evaluation:** Assess predictive performance using appropriate spatial and temporal validation strategies.

8. **Geospatial Outputs:** Generate watershed-level likelihood estimates and supporting maps.

## Data Sources

Potential data sources include:

| Data Category | Candidate Sources |
|---|---|
| Active Fire Detection | NASA FIRMS |
| Burn Severity | Sentinel-2, Landsat |
| Digital Elevation Models | SRTM, Copernicus DEM |
| Precipitation | GPM IMERG, CHIRPS, ERA5-Land |
| Soil Properties | SoilGrids |
| Debris-Flow Observations | USGS Post-Fire Debris-Flow Inventory |
| Flood Event Context | Global Flood Database |

For detailed information about data access, spatial and temporal characteristics, limitations, and licensing, see [DATA_SOURCES.md](docs/DATA_SOURCES.md).

## Machine Learning Approach

The project will prioritize interpretable and computationally efficient models that can run on standard CPUs.

Candidate models include:

- Logistic Regression
- Random Forest
- Extra Trees
- Gradient Boosting
- XGBoost or LightGBM, subject to availability and computational requirements

Model selection will depend on data availability, label quality, validation results, and predictive performance.

## Project Structure

```text
postfire-hydrohazard-iran/
│
├── configs/
├── data/
│   ├── raw/
│   ├── interim/
│   ├── processed/
│   ├── labels/
│   ├── sample/
│   └── metadata/
│
├── notebooks/
│
├── src/
│   └── postfire_hydrohazard/
│       ├── data/
│       ├── features/
│       ├── models/
│       ├── evaluation/
│       ├── geospatial/
│       └── visualization/
│
├── scripts/
├── models/
├── outputs/
├── docs/
└── tests/
```

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/postfire-hydrohazard-iran.git
cd postfire-hydrohazard-iran
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it:

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

Install project dependencies:

```bash
pip install -r requirements.txt
```

The dependency list and executable pipeline will be finalized during development.

## Data Management

Due to the size of geospatial datasets, raw and processed data files should not be committed directly to Git.

The repository will contain:

- Data source documentation.
- Data schemas and metadata.
- Small sample datasets where redistribution is permitted.
- Processing scripts and reproducible workflows.

Each dataset must be accompanied by its source, version, acquisition date, coordinate reference system, spatial resolution, and applicable usage terms.

## Evaluation Strategy

Evaluation will consider:

- Classification performance.
- Precision and recall.
- F1-score.
- ROC-AUC and PR-AUC, where appropriate.
- Probability calibration.
- Spatial generalization.
- Temporal generalization.

Random train/test splitting alone will not be considered sufficient evidence of geographic generalization.

The project will explicitly investigate spatial and temporal data leakage and the limitations of transferring models trained on geographically different regions.

## Current Status

**Development Stage: Early Research and Data Audit**

The project is currently focused on:

- Assessing the availability and quality of historical event labels.
- Identifying a suitable pilot region in Iran.
- Collecting and preparing geospatial datasets.
- Designing the feature extraction pipeline.
- Establishing a reproducible modeling workflow.

No validated predictive performance for Iranian watersheds is claimed at this stage.

## Limitations and Responsible Use

This project is intended for scientific research and methodological exploration.

Its outputs should not be interpreted as operational disaster warnings or substitutes for official hazard assessments.

Model predictions will depend on the quality, completeness, spatial resolution, and representativeness of the available data.

In particular, the absence of a recorded debris-flow event does not automatically establish that no debris flow occurred. Negative labels must be supported by sufficiently documented observations.

## Team

This project is developed by a four-member research team.

- Project Lead: Research coordination, scientific review, and quality control.
- Data & Labels: Fire-event inventory and hydrological labels.
- Spatial Data: Remote sensing, terrain analysis, and environmental features.
- Modeling & Engineering: Machine learning, pipeline development, evaluation, and GitHub maintenance.

## License

The source code in this repository is distributed under the MIT License.

Third-party datasets may be subject to separate licenses and usage conditions. See [DATA_SOURCES.md](docs/DATA_SOURCES.md) before using or redistributing any data.

## Acknowledgements

We acknowledge the scientific communities, research institutions, and public data providers whose open datasets and research contributions make this project possible.