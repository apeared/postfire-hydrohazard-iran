# Data Sources and Documentation

This document describes the candidate geospatial and environmental datasets for the PostFire HydroHazard Iran project.

The datasets listed below are potential inputs or supporting sources. Their inclusion in the final modeling pipeline will depend on data availability, quality, temporal compatibility, spatial resolution, and licensing conditions.

**Important:** A dataset being listed here does not mean it has already been downloaded, processed, validated, or selected for the final model.

---

## 1. Fire Occurrence and Burned Area

### 1.1 NASA FIRMS

**Provider:** NASA Earthdata / LANCE

**Website:** https://firms.modaps.eosdis.nasa.gov/

**Purpose:**
- Identifying active fire detections.
- Supporting the construction of historical fire-event catalogs.
- Estimating fire occurrence dates and locations.

**Available products:**
- MODIS active fire detections (approximately 1 km).
- VIIRS active fire detections (375 m).

**Important limitations:**
- Active fire detections represent thermal anomalies, not complete burned-area boundaries.
- Cloud cover, observation frequency, and fire characteristics can affect detection.
- Near-real-time products may subsequently be replaced by standard science-quality products.

For scientific analysis, use appropriate archived or standard products and document the product version.

### 1.2 Sentinel-2

**Provider:** European Space Agency (ESA) / Copernicus

**Website:** https://dataspace.copernicus.eu/

**Purpose:**
- Pre-fire and post-fire image acquisition.
- Burn severity estimation.
- Vegetation and surface change analysis.

**Spatial resolution:**
- 10 m: Selected visible and near-infrared bands.
- 20 m: Red-edge and shortwave infrared bands.
- 60 m: Atmospheric and other specialized bands.

**Potential indicators:**
- NBR (Normalized Burn Ratio).
- dNBR (Differenced Normalized Burn Ratio).
- RdNBR (Relative Differenced Normalized Burn Ratio).

**Important limitations:**
- Cloud and cloud-shadow contamination must be addressed.
- Pre-fire and post-fire images should be selected carefully.
- Seasonal vegetation changes may influence spectral differences.
- Burn severity thresholds should be justified and documented.

**Access and use:**

Sentinel data are available under the Copernicus free, full, and open data policy, subject to the applicable legal notice.

Reference: https://dataspace.copernicus.eu/terms-and-conditions

### 1.3 Landsat Collection 2

**Provider:** USGS

**Website:** https://www.usgs.gov/landsat-missions/landsat-collection-2-surface-reflectance

**Purpose:**
- Historical fire analysis.
- Pre-fire and post-fire surface reflectance comparison.
- Burn severity estimation.

**Spatial resolution:** 30 m for Surface Reflectance products.

**Important limitations:**
- The temporal resolution differs from Sentinel-2.
- Cloud and shadow masking are necessary.
- Appropriate scaling factors and quality masks must be applied.

USGS provides Landsat Collection 2 products under its public-domain data policy. Appropriate dataset citations should still be included.

---

## 2. Terrain and Topographic Data

### 2.1 SRTM Digital Elevation Model

**Provider:** NASA / USGS

**Website:** https://www.usgs.gov/faqs/where-can-i-get-global-elevation-data

**Purpose:**
- Watershed and sub-watershed delineation.
- Slope calculation.
- Aspect calculation.
- Flow direction and flow accumulation.
- Topographic feature extraction.

**Spatial resolution:** 1 arc-second, approximately 30 m.

**Potential derivatives:**
- Elevation.
- Slope.
- Aspect.
- Plan curvature.
- Profile curvature.
- Flow accumulation.
- Stream network characteristics.
- Watershed area and relief.

**Important limitations:**
- DEM artifacts and voids may affect hydrological processing.
- Hydrological conditioning may be necessary.
- The DEM acquisition period and source characteristics should be documented.

### 2.2 Copernicus DEM

**Provider:** Copernicus

**Website:** https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM

**Available global products:**
- GLO-30: 30 m.
- GLO-90: 90 m.

**Purpose:**
- Alternative elevation source.
- Terrain analysis.
- Comparison with SRTM-derived terrain features.

**Important limitation:**

Copernicus DEM is a Digital Surface Model (DSM), representing the surface including vegetation and infrastructure. It should not automatically be treated as a bare-earth terrain model.

The applicable product-specific license must be reviewed before redistribution.

---

## 3. Precipitation and Meteorological Data

### 3.1 GPM IMERG

**Provider:** NASA Global Precipitation Measurement Mission

**Website:** https://gpm.nasa.gov/data/imerg

**Purpose:**
- Characterizing rainfall following wildfire events.
- Estimating rainfall intensity and accumulation.
- Identifying potentially important triggering rainfall events.

**Temporal products include:**
- Half-hourly.
- Daily.
- Monthly.

**Potential variables:**
- Rainfall intensity.
- Event accumulation.
- Maximum rainfall over selected time windows.
- Antecedent precipitation.

**Important limitations:**
- Satellite precipitation estimates contain uncertainty.
- Complex mountainous terrain can affect rainfall estimation.
- Product runs (Early, Late, and Final) have different latency and processing characteristics.

The selected product and processing version must be recorded for each experiment.

### 3.2 CHIRPS

**Provider:** Climate Hazards Center, University of California, Santa Barbara

**Website:** https://www.chc.ucsb.edu/data

**Purpose:**
- Historical rainfall characterization.
- Antecedent precipitation analysis.
- Long-term precipitation context.

**CHIRPS v3 characteristics:**
- Quasi-global coverage between 60°N and 60°S.
- Spatial resolution of 0.05°.
- Long-term rainfall record beginning in 1981.
- Daily and other temporal products.

**Important limitations:**
- Daily rainfall data cannot fully represent short-duration rainfall intensity.
- Satellite and gauge-based estimates may have biases in complex terrain.
- CHIRPS should not be treated as a substitute for local high-frequency rain-gauge measurements.

**Version note:**

CHIRPS v3 is available. CHIRPS v2 production is scheduled to end after December 2026. New workflows should prioritize v3 and document the selected version.

### 3.3 ERA5-Land

**Provider:** ECMWF / Copernicus Climate Change Service

**Website:** https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land

**Purpose:**
- Complementary meteorological information.
- Antecedent soil and surface-condition analysis.
- Rainfall and temperature context.

**Characteristics:**
- Global coverage.
- Approximately 9 km native grid spacing.
- 0.1° distributed grid.
- Hourly temporal resolution.
- Data record beginning in 1950.

**Potential variables:**
- Total precipitation.
- 2 m temperature.
- Soil water content.
- Surface and soil-related variables.

**Important limitations:**
- ERA5-Land is a land-surface reanalysis, not direct ground observation.
- Its spatial resolution may be too coarse to represent localized rainfall variability in mountainous watersheds.
- Accumulated variables must be interpreted using the product documentation and time conventions.

---

## 4. Soil Properties

### 4.1 SoilGrids

**Provider:** ISRIC - World Soil Information

**Website:** https://isric.org/explore/soilgrids/

**Purpose:**
- Representing soil characteristics.
- Supporting analysis of runoff and sediment-related conditions.
- Adding soil-related predictors to watershed-level feature tables.

**Characteristics:**
- Global coverage.
- 250 m spatial resolution.
- Multiple soil depth intervals.
- Fourteen soil properties.

**Potential variables:**
- Soil texture.
- Sand content.
- Silt content.
- Clay content.
- Soil organic carbon.
- Bulk density.
- Total nitrogen.
- Soil pH.

**Important limitations:**
- SoilGrids provides spatial predictions rather than direct measurements at every pixel.
- Its uncertainty estimates should be considered.
- Its resolution may be too coarse for some local hillslope processes.

**License:** CC BY 4.0.

Attribution is required when using or redistributing SoilGrids data.

---

## 5. Debris-Flow Observations and Event Labels

### 5.1 USGS Runoff-Generated Post-Fire Debris-Flow Inventory

**Provider:** U.S. Geological Survey

**Website:** https://www.usgs.gov/data/usgs-runoff-generated-postfire-debris-flow-inventory

**DOI:** https://doi.org/10.5066/P1R9VXC4

**Purpose:**
- Studying observed post-fire debris-flow responses.
- Developing baseline models.
- Testing feature-engineering approaches.
- Benchmarking model performance.

**Inventory characteristics:**

The USGS inventory published in August 2026 contains:
- 8,981 observations.
- 80 wildfire-burned areas.
- 1,140 observed debris-flow records.
- Study areas across eight western U.S. states.

The inventory includes observations associated with recorded rainstorms and distinguishes between observed debris-flow occurrence and non-occurrence.

**Critical limitations:**

1. The inventory covers the western United States, not Iran.

2. Its records should not be treated as direct evidence of model performance in Iranian watersheds.

3. A response value of zero indicates that a true debris flow was not observed. It does not necessarily mean that no hydrological response or sediment transport occurred.

4. Geographic, climatic, geological, and land-cover differences may limit direct model transfer to Iran.

**Recommended use:**

Use this inventory as a potential external benchmark and a source for methodological development.

Any use of USGS records for model training or transfer learning must clearly document their geographic origin and the limitations of cross-region generalization.

The original observation sources should also be retained when available.

### 5.2 USGS Post-Fire Debris-Flow Hazard Assessments

**Provider:** U.S. Geological Survey

**Website:** https://www.usgs.gov/programs/landslide-hazards/science/postfire-debris-flow-hazard-assessment-data

**Purpose:**
- Reviewing existing post-fire hazard assessment methods.
- Understanding rainfall thresholds.
- Comparing modeled hazard estimates with independent observations where appropriate.

**Available information may include:**
- Estimated debris-flow likelihood.
- Estimated volume.
- Rainfall thresholds.
- Assessment results for selected burned areas.

**Critical limitation:**

These products are hazard assessments and model outputs. They are not equivalent to independently observed debris-flow events.

They must be stored and documented separately from observed labels.

---

## 6. Flood Event Data

### 6.1 Global Flood Database

**Provider:** Cloud to Street / Dartmouth Flood Observatory

**Website:** https://developers.google.com/earth-engine/datasets/catalog/GLOBAL_FLOOD_DB_MODIS_EVENTS_V1

**Purpose:**
- Identifying documented flood events.
- Providing supplementary information for flood-event context.
- Supporting comparisons with satellite-derived surface-water observations.

**Characteristics:**
- 913 flood event maps.
- Event period: 2000–2018.
- Approximately 250 m spatial resolution.
- Derived from MODIS imagery.

**Important limitations:**

The database represents flood extent and related event information. It does not specifically identify post-fire debris flows.

A mapped flood event cannot automatically be attributed to a preceding wildfire.

Therefore, this dataset should be treated as supplementary flood-event information, not as a direct debris-flow initiation label.

---

## 7. Data Labeling Principles

Label quality is a critical part of this research.

Each event record should distinguish between evidence type and event response.

### Evidence Categories

| Category | Description |
|---|---|
| Observed | Supported by direct observations or sufficiently documented event evidence |
| Modeled | Derived from a simulation, model, or hazard assessment |
| Uncertain | Evidence is incomplete or insufficient for a confident classification |

### Response Categories

| Label | Description |
|---|---|
| Positive | Debris-flow initiation was observed or sufficiently documented |
| Negative | A relevant rainfall event and watershed response were monitored, with no debris flow observed |
| Unknown | Available evidence is insufficient to determine the response |

**Important:** An event that was not reported must not automatically be labeled as negative.

Unknown observations must remain separate from positive and negative labels.

Modeled assessments must not be silently converted into observed labels.

---

## 8. Dataset Metadata Requirements

Every dataset used in the project should have a metadata record containing, where applicable:

| Field | Description |
|---|---|
| dataset_id | Unique dataset identifier |
| dataset_name | Dataset name |
| provider | Data provider |
| product_version | Product or collection version |
| source_url | Original source URL |
| access_date | Date of data access |
| temporal_coverage | Available date range |
| spatial_coverage | Geographical coverage |
| spatial_resolution | Pixel size or grid spacing |
| temporal_resolution | Observation frequency |
| crs | Coordinate reference system |
| units | Measurement units |
| license | Applicable license or terms |
| processing_history | Applied processing steps |
| citation | Required data citation |
| checksum | File integrity identifier, where applicable |

Metadata should be stored under:

```text
data/metadata/
```

---

## 9. Data Storage and Redistribution Policy

The repository should not contain large raw satellite imagery, DEM collections, or other heavy datasets.

Recommended repository contents:

- Dataset documentation.
- Metadata files.
- Data schemas.
- Small sample datasets where redistribution is permitted.
- Download and preprocessing scripts.

Raw and processed datasets should remain outside Git unless their size and license make repository storage appropriate.

The repository's MIT License applies to the project's own code. It does not override third-party dataset licenses.

Before publishing any dataset or derived product, review its original access, attribution, redistribution, and derivative-use conditions.

---

## 10. Data Selection Status

All sources in this document are currently considered candidate sources.

Final dataset selection will depend on:

1. Availability of usable historical wildfire events in the selected Iranian pilot region.
2. Availability of sufficiently documented debris-flow observations and non-occurrence records.
3. Temporal consistency between fire, rainfall, and hydrological observations.
4. Spatial compatibility between input datasets.
5. Data quality and uncertainty.
6. Usage and redistribution permissions.

The selected datasets, product versions, preprocessing decisions, and known limitations will be updated here as the project develops.

---

## References

- NASA FIRMS: https://firms.modaps.eosdis.nasa.gov/
- Copernicus Data Space: https://dataspace.copernicus.eu/
- USGS Landsat: https://www.usgs.gov/landsat-missions
- USGS Elevation Data: https://www.usgs.gov/faqs/where-can-i-get-global-elevation-data
- NASA GPM IMERG: https://gpm.nasa.gov/data/imerg
- Climate Hazards Center: https://www.chc.ucsb.edu/data
- ERA5-Land: https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land
- ISRIC SoilGrids: https://isric.org/explore/soilgrids/
- USGS Post-Fire Debris-Flow Inventory: https://www.usgs.gov/data/usgs-runoff-generated-postfire-debris-flow-inventory
- USGS Post-Fire Hazard Assessments: https://www.usgs.gov/programs/landslide-hazards/science/postfire-debris-flow-hazard-assessment-data
- Global Flood Database: https://developers.google.com/earth-engine/datasets/catalog/GLOBAL_FLOOD_DB_MODIS_EVENTS_V1