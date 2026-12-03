
# Palisades and Eaton Fires: Fire Burn Scars and Housing Cost Burden

## Purpose

This repository contains a spatial analysis of the January 2025 Palisades and Eaton fires in Los Angeles County, California. Landsat 8 satellite imagery is used to visualize burn scars, and Environmental Justice Index (EJI) data is used to compare housing cost burden across census tracts intersecting the fire perimeters. This analysis explores potential differences in community vulnerability and wildfire recovery needs.

## Data

**Data Access**

Landsat 8 Collection 2 Level-2 surface reflectance data was originally retrieved from the [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2). The imagery was collected on February 23, 2025, and clipped to the study area. The modified dataset was accessed through the EDS 220 course shared data Google Drive.

Fire perimeter data for the Palisades and Eaton fires was retrieved from the [NASA/JPL AVIRIS Data Portal](https://popo.jpl.nasa.gov/mmgis-aviris/?mission=LA_Fires). Fire perimeters are from January 12, 2025, prior to containment. Data was accessed November 15, 2026.

The 2024 Environmental Justice Index (EJI) dataset for California was downloaded from the [CDC/ATSDR Environmental Justice Index website](https://atsdr.cdc.gov/place-health/php/eji/eji-data-download.html). The [EJI data dictionary](https://eji.cdc.gov/eji_data_download.html) was used to identify and interpret social vulnerability variables.

**Data Organization**

```
palisades-eaton-eji/
├── README.md
├── [analysis file]
├── .gitignore
└── data/                                      
    ├── fire_perimeters.geojson
    ├── landsat8-2025-02-23-palisades-eaton.nc
    └── EJI_2024_California/
        ├── [EJI geodatabase].gdb/
        └── [EJI data dictionary].csv
```

**Libraries**

```python
import os
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import geopandas as gpd
import xarray as xr
import rioxarray
import matplotlib.patheffects as pe
import contextily as ctx
```

**Project Variables**

- Red spectral band (`red`)

- Green spectral band (`green`)

- Blue spectral band (`blue`)

- Near-infrared spectral band (`nir08`)

- Shortwave infrared spectral band (`swir22`)

- Palisades and Eaton fire perimeter geometries

- Housing cost burden (`E_HOUBDN`): percentage of households with an annual income below $75,000 that spend more than 30% of their monthly income on housing expenses.

**Data Cleaning**

Fire perimeter datasets were concatenated and column names were converted to lowercase for consistency. Spatial information was restored to the Landsat dataset, missing values were converted to zero for visualization, and spectral bands were combined to produce true-color and false-color imagery.

Fire perimeters were reprojected to match the Landsat CRS (EPSG:32611) for plotting. EJI census tract data was reprojected to match the original fire perimeter CRS (EPSG:4326). Census tracts were spatially joined and clipped to each fire perimeter to visualize and compare housing cost burden. 

## Author

Veronica Moran

Master of Environmental Data Science (MEDS), UC Santa Barbara

## References

[1] Earth Resources Observation and Science (EROS) Center. (2020). *Landsat 8–9 Operational Land Imager / Thermal Infrared Sensor Level-2, Collection 2* [Data set]. U.S. Geological Survey. (https://doi.org/10.5066/P9OGBGM6). Imagery collected February 23, 2025, and accessed through the Microsoft Planetary Computer.

[2] NASA Jet Propulsion Laboratory. (2025). *AVIRIS Data Portal: Los Angeles fires* [Data set]. (https://popo.jpl.nasa.gov/mmgis-aviris/?mission=LA_Fires) [Accessed November 15, 2026]

[3] Riebeek, H. (2014, March 14). *Why is that forest red and that cloud blue? How to interpret a false-color satellite image.* NASA Earth Observatory. (https://science.nasa.gov/earth/earth-observatory/how-to-interpret-a-false-color-satellite-image/)

[4] Galaz García, C. (2026). *EDS 220: Working with environmental datasets.* Bren School of Environmental Science & Management, University of California, Santa Barbara. (https://meds-eds-220.github.io/MEDS-eds-220-course/)

[5] Centers for Disease Control and Prevention & Agency for Toxic Substances and Disease Registry. (2024). *2024 Environmental Justice Index: California* [Data set]. (https://atsdr.cdc.gov/place-health/php/eji/eji-data-download.html)

[6] Centers for Disease Control and Prevention & Agency for Toxic Substances and Disease Registry. (2024). *2024 Environmental Justice Index data dictionary.* (https://eji.cdc.gov/eji_data_download.html)

[7] Centers for Disease Control and Prevention & Agency for Toxic Substances and Disease Registry. (2024). *Technical documentation for the 2024 Environmental Justice Index.* (https://atsdr.cdc.gov/place-health/media/pdfs/2024/10/EJI_2024_Technical_Documentation.pdf)

[8] Esri. (n.d.). *World Imagery* [Satellite imagery basemap]. (https://services.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer)

[9] United Nations Office for Outer Space Affairs. (n.d.). *Normalized burn ratio (NBR).* UN-SPIDER Knowledge Portal. (https://un-spider.org/advisory-support/recommended-practices/recommended-practice-burn-severity/in-detail/normalized-burn-ratio)

[10] County of Los Angeles. (n.d.). *Key facts about the Eaton and Palisades fires* [Fact sheet]. (https://file.lacounty.gov/SDSInter/lac/1199046_Eaton_Palisades_Fires_Anniversary_Fact_Sheet.pdf)

[11] Masri, S., Scaduto, E., Jin, Y., & Wu, J. (2021). Disproportionate impacts of wildfires among elderly and low-income communities in California from 2000–2020. *International Journal of Environmental Research and Public Health, 18*(8), 3921. (https://doi.org/10.3390/ijerph18083921)

[12] Busch, L. (2022, August 4). Study finds wildfires disproportionately impact lower-income families. *Los Angeles Magazine*. (https://lamag.com/news/study-finds-wildfires-disproportionately-impact-lower-income-families/)

## Image Attributions

- FireEditorHomiee (2025). *Palisades Fire from Playa Vista.* Wikimedia Commons, CC0 1.0.

- Pacific Southwest Forest Service, USDA (2025). *Eaton Fire initial attack.* Wikimedia Commons, Public Domain.

- stevelyon (2025). *Eaton Fire.* Wikimedia Commons, CC BY-SA 2.0.
