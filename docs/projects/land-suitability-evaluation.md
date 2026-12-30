<!--
CHECKLIST FOR THIS PAGE (copy this file for each new project):
- [x] Replace [YOUR PROJECT TITLE] with your project title
- [x] Replace the hero image with your own (add to docs/assets/images/)
- [x] Update the Overview section
- [x] Update the Methods & Tools section (verify parameters & steps match your notebook)
- [ ] Update the Key Findings section with your actual numbers/metrics
- [ ] Update the Links section with your repository and data source URLs
- [ ] Add a card for this project on docs/projects/index.md
- [ ] Add a nav entry in mkdocs.yml
-->

# Soil Parameter: Land Suitability Evaluation for Paddy and Corn

![Interactive map output showing soil parameters and land suitability evaluation in Belu Regency, NTT](../assets/images/project1-cover.png)

## Overview

In this project, I evaluated land suitability for paddy and corn cultivation in Belu Regency, East Nusa Tenggara, by integrating global SoilGrids layers accessed via Google Earth Engine with vector soil data from BRMP SDLP in JupyterLab. Combining both sources in a Python-based geospatial workflow supports more informed, data-driven crop planning through interactive suitability maps.

**Study Area:** Belu Regency (Kabupaten Belu), East Nusa Tenggara (NTT), Indonesia  
**Duration:** January 2025 – December 2025  
**Role:** Solo project  
**Status:** Completed

---

## Methods & Tools

**Data Sources**

- SoilGrids — soil parameter raster layers accessed via Google Earth Engine
- BRMP SDLP — soil shapefile (vector dataset)

**Processing Steps**

1. Set up the analysis environment in JupyterLab and connected Python to Google Earth Engine (GEE).
2. Defined the area of interest for Belu Regency (NTT) and loaded the BRMP SDLP soil shapefile.
3. Retrieved and clipped relevant SoilGrids soil parameter layers over the study area using GEE.
4. Cleaned, reprojected, and harmonized the raster and vector soil datasets to ensure spatial alignment.
5. Integrated SoilGrids parameter values with BRMP SDLP soil attributes to assess land suitability criteria for paddy and corn.
6. Classified the study area into suitability zones separately for paddy and corn based on soil parameter thresholds.
7. Built interactive map outputs in JupyterLab to visualize soil parameter variation and crop suitability across Belu Regency.

**Tools Used**

| Tool | Purpose |
|------|---------|
| Google Earth Engine | Accessing, filtering, and clipping SoilGrids soil parameter layers |
| JupyterLab | Interactive notebook workspace for running code, documenting steps, and previewing maps |
| Python | Data integration, geospatial processing, suitability evaluation, and interactive map generation |

---

## Key Findings

- Produced interactive suitability maps distinguishing priority areas for **paddy** and **corn** across Belu Regency based on combined SoilGrids and BRMP SDLP soil parameters.
- Paddy suitability: `[add your top finding — e.g., X% / X ha classified as suitable or moderately suitable, and dominant soil limiting factor]`.
- Corn suitability: `[add your top finding — e.g., X% / X ha classified as suitable or moderately suitable, and dominant soil limiting factor]`.

---

## Links

[View Code on GitHub](https://github.com/dtjohanes-cmd/dtjohanes-cmd.github.io){ .md-button }
<!-- [View Data Source](https://[DATA-SOURCE-URL]){ .md-button } -->