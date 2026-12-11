
# Palisades and Eaton Fires: Fire Burn Scars and Housing Cost Burden

![Figure 1. Palisades Fire. Source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Palisades_Playa_Vista.jpg)](images/palisades_mt.jpg){width=90%}

## Purpose

This repository contains a spatial analysis of the January 2025 Palisades and Eaton fires in Los Angeles County, California. Landsat 8 satellite imagery is used to visualize burn scars, and Environmental Justice Index (EJI) data is used to compare housing cost burden across census tracts intersecting the fire perimeters. This analysis explores potential differences in community vulnerability and wildfire recovery needs.

## Data

**Data Access**

Landsat 8 Collection 2 Level-2 surface reflectance data was originally retrieved from the [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2). The imagery was collected on February 23, 2025, and clipped to the study area. The modified dataset was accessed through the EDS 220 course shared data Google Drive.

County of Los Angeles Enterprise GIS. (2025, January 21). Palisades and Eaton dissolved fire perimeters [Data set]. Accessed November 20, 2026. https://egis-lacounty.hub.arcgis.com/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about

The 2024 Environmental Justice Index (EJI) dataset for California was downloaded from the [CDC/ATSDR Environmental Justice Index website](https://atsdr.cdc.gov/place-health/php/eji/eji-data-download.html). The [EJI data dictionary](https://eji.cdc.gov/eji_data_download.html) was used to identify and interpret social vulnerability variables.

**Data Organization**

```
palisades-eaton-eji/
├── .gitignore
├── data
│   ├── eaton_perimeter_20250121.geojson
│   ├── landsat8-2025-02-23-palisades-eaton.nc
│   ├──palisades_perimeter_20250121.geojson
│   └── EJI_2024_California
│       ├── EJI_DATADICTIONARY_2024.csv
│       └── EJI_DATADICTIONARY_2024.xlsx
├── false-color-burn-scars.ipynb
├── housing-cost-burden-eji.ipynb
├── images
├── palisades-eaton-blog-post.qmd
└── README.md
```



**Libraries**

```python
import os
import pandas as pd
import matplotlib.pyplot as plt
import geopandas as gpd
import xarray as xr
import rioxarray
import matplotlib.patheffects as pe
import matplotlib.patches as mpatches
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

[1] Rinehart, W. (2025). [A Flammable Landscape](https://ctse.aei.org/a-flammable-landscape/). The Dispatch.

[2] U.S. Geological Survey, Office of Communications. (2025). [The Good, the Bad, the Ugly: How Wildfires Reshape Landscapes](https://www.usgs.gov/news/featured-story/good-bad-ugly-how-wildfires-reshape-landscapes).

[3] Riebeek, H. (2014). [Why Is That Forest Red and That Cloud Blue? How to Interpret a False-Color Satellite Image](https://science.nasa.gov/earth/earth-observatory/how-to-interpret-a-false-color-satellite-image/). NASA Earth Observatory.

[4] County of Los Angeles. (n.d.). [Key Facts About the Eaton and Palisades Fires](https://file.lacounty.gov/SDSInter/lac/1199046_Eaton_Palisades_Fires_Anniversary_Fact_Sheet.pdf).

[5] Masri, S., Scaduto, E., Jin, Y., & Wu, J. (2021). [Disproportionate Impacts of Wildfires among Elderly and Low-Income Communities in California from 2000–2020](https://doi.org/10.3390/ijerph18083921). International Journal of Environmental Research and Public Health, 18(8), 3921.

[6] Busch, L. (2022). [Study Finds Wildfires Disproportionately Impact Lower-Income Families](https://lamag.com/news/study-finds-wildfires-disproportionately-impact-lower-income-families/). Los Angeles Magazine.

[7] Centers for Disease Control and Prevention & Agency for Toxic Substances and Disease Registry. (2024). [2024 Environmental Justice Index: California](https://atsdr.cdc.gov/place-health/php/eji/eji-data-download.html).

[8] Centers for Disease Control and Prevention & Agency for Toxic Substances and Disease Registry. (2024). [2024 Environmental Justice Index Data Dictionary](https://eji.cdc.gov/eji_data_download.html).

[9] United Nations Office for Outer Space Affairs. (n.d.). [Normalized Burn Ratio (NBR)](https://un-spider.org/advisory-support/recommended-practices/recommended-practice-burn-severity/in-detail/normalized-burn-ratio). UN-SPIDER Knowledge Portal.

## Resources

- Earth Resources Observation and Science (EROS) Center. (2020). [Landsat 8–9 Operational Land Imager / Thermal Infrared Sensor Level-2, Collection 2](https://doi.org/10.5066/P9OGBGM6). U.S. Geological Survey. Imagery collected February 23, 2025, accessed through the Microsoft Planetary Computer.

- County of Los Angeles Enterprise GIS. (2025). [Palisades and Eaton Dissolved Fire Perimeters](https://egis-lacounty.hub.arcgis.com/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about).

- Centers for Disease Control and Prevention & Agency for Toxic Substances and Disease Registry. (2024). [Technical Documentation for the 2024 Environmental Justice Index](https://atsdr.cdc.gov/place-health/media/pdfs/2024/10/EJI_2024_Technical_Documentation.pdf).

- Esri. (n.d.). [World Imagery](https://services.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer). Satellite imagery basemap.

- Galaz García, C. (2026). [EDS 220: Working with Environmental Datasets](https://meds-eds-220.github.io/MEDS-eds-220-course/). Bren School of Environmental Science & Management, University of California, Santa Barbara.


## Image Attributions

Figure 1. Palisades Fire: FireEditorHomiee (2025). Palisades Fire from Playa Vista. Wikimedia Commons, CC0 1.0.

Figure 2. Eaton Fire burn scar: Grigory Heaton (2025). Eaton Fire burn scar near Chaney Trail in Altadena, California. Wikimedia Commons, CC BY-SA 4.0.

Figure 3. Eaton home engulfed in flames: Pacific Southwest Forest Service, USDA (2025). Eaton Fire initial attack. Wikimedia Commons, Public Domain.

Figure 4. Eaton Fire wreckage: stevelyon (2025). Eaton Fire. Wikimedia Commons, CC BY-SA 2.0.
